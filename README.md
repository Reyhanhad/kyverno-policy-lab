# Kubernetes Policy as Code with Kyverno

Lab untuk memahami cara menerapkan guardrail Kubernetes sebagai kode. Kyverno
menerima permintaan resource dari Kubernetes API server, mengevaluasi policy,
lalu melaporkan atau menolak resource sesuai mode policy.

## Tujuan

Lab ini menerapkan tiga guardrail di namespace `policy-lab`:

1. Tolak image tanpa tag atau dengan tag `:latest`; izinkan tag versi eksplisit
   atau digest.
2. Tolak Pod jika container biasa atau init container-nya tidak punya CPU dan
   memory request serta memory limit.
3. Tolak container `privileged` dan container yang tidak mengatur `runAsNonRoot`
   menjadi `true`. Nilai pada container yang eksplisit mengesampingkan nilai
   dari Pod security context.

Semua policy memakai mode `Deny`. Policy resource sebelumnya diuji dalam mode
`Audit` untuk melihat pelanggaran di PolicyReport sebelum request mulai ditolak.

Policy hanya mencocokkan namespace `policy-lab`. Namespace dan policy latihan
ini tidak mengubah konfigurasi aplikasi lain.

## Stack dan alasan

- **MicroK8s**: cluster lokal yang sudah tersedia, tanpa membuat tagihan cloud.
- **Kyverno**: policy Kubernetes ditulis sebagai YAML dan CEL, jadi aturan
  tersimpan bersama kode serta bisa direview lewat Git.
- **Helm**: memasang Kyverno dengan versi chart yang dipatok agar instalasi
  dapat diulang.
- **Kyverno CLI + GitHub Actions**: menguji hasil evaluasi policy pada contoh
  manifest di setiap push dan pull request, tanpa cluster di runner CI.
- **Git**: menyimpan perubahan policy dan riwayat review.

## Alur request

```text
kubectl apply Pod
       |
       v
Kubernetes API server --admission request--> Kyverno
      |                                      |
      |<---------- evaluasi policy ----------|
      v
Deny: request yang melanggar ditolak sebelum Pod dibuat
```

## Prasyarat

- MicroK8s berjalan dan perintah `microk8s kubectl` dapat mengakses cluster.
- Akses internet untuk mengambil Helm chart Kyverno.
- Helm MicroK8s tersedia sebagai `microk8s helm3`.

Di mesin ini, bila `microk8s` belum ada di `PATH`, tambahkan lokasi Snap:

```bash
export PATH="/var/lib/snapd/snap/bin:$PATH"
```

## Instalasi lab

Perintah ini memasang controller Kyverno ke namespace khusus `kyverno` dan
membuat namespace kerja `policy-lab`.

```bash
microk8s helm3 repo add kyverno https://kyverno.github.io/kyverno/
microk8s helm3 repo update
microk8s helm3 install kyverno kyverno/kyverno \
  --version 3.10.0 \
  --namespace kyverno \
  --create-namespace \
  --wait \
  --timeout 5m

microk8s kubectl create namespace policy-lab
microk8s kubectl apply -f policies/
```

Chart `3.10.0` memasang Kyverno `v1.20.0` menurut dokumentasi resmi saat lab
ini disusun. Jangan memasang ulang release jika `kyverno` sudah ada; cek dulu
dengan `microk8s helm3 list -n kyverno`.

Tunggu admission controller siap:

```bash
microk8s kubectl -n kyverno rollout status deployment/kyverno-admission-controller
```

## Coba policy

Pod `bad` memakai `nginx:latest`, `pod-untagged` memakai `nginx` tanpa tag,
sedangkan Pod `good` memakai versi yang dipatok. Dalam konfigurasi sekarang,
dua Pod bad seharusnya ditolak dan Pod good seharusnya dibuat:

```bash
microk8s kubectl apply -f examples/pod-bad.yaml
microk8s kubectl apply -f examples/pod-untagged.yaml
microk8s kubectl apply -f examples/pod-good.yaml
```

Lihat Pod yang berhasil dibuat dan hasil PolicyReport:

```bash
microk8s kubectl get pods -n policy-lab
microk8s kubectl get policyreport -n policy-lab
microk8s kubectl describe policyreport -n policy-lab
```

Untuk uji resource, buat Pod dengan image versi tetap tetapi tanpa requests atau
limits:

```bash
microk8s kubectl apply -f examples/pod-no-resource-budget.yaml
microk8s kubectl get policyreport -n policy-lab
```

Policy resource sekarang memakai mode Deny, jadi perintah untuk Pod tersebut
seharusnya ditolak. Saat policy sebelumnya masih Audit, Pod dibuat dan
PolicyReport menunjukkan satu pelanggaran resource; itulah tahap observasi
sebelum enforcement diaktifkan.

Untuk policy image, dua contoh bad ditolak oleh admission. Pod `good` lulus dan
tercatat di PolicyReport. Karena Pod yang ditolak tidak pernah dibuat,
PolicyReport tidak selalu menyimpan hasil untuk Pod bad dalam mode `Deny`.

Uji guardrail keamanan dengan tiga manifest berikut:

```bash
microk8s kubectl apply -f examples/security-good.yaml
microk8s kubectl apply -f examples/security-privileged.yaml
microk8s kubectl apply -f examples/security-root.yaml
```

`security-good` seharusnya diterima. Dua contoh lain seharusnya ditolak: satu
meminta mode privileged, dan satu lagi mencoba mengesampingkan pengaturan Pod
`runAsNonRoot: true` dengan `runAsNonRoot: false` pada container.

Untuk kembali ke mode Audit, ubah `validationActions` di policy resource menjadi
`Audit` lalu terapkan ulang. Dalam mode Audit, API server menerima Pod dan
Kyverno mencatat pelanggarannya.

## Validasi di lokal dan CI

Test suite menentukan hasil yang diharapkan untuk setiap pasangan policy dan
Pod contoh. Kyverno CLI mengevaluasi policy secara lokal; GitHub Actions
menjalankan perintah yang sama pada setiap push dan pull request. Test keamanan
berada di `tests/container-security/` dan menguji satu kasus lolos serta dua
kasus yang seharusnya ditolak.

Pasang Kyverno CLI `v1.20.0` di komputer, lalu jalankan:

```bash
kyverno test . --require-tests --detailed-results
```

Konfigurasi test berada di `kyverno-test.yaml`. `tests/values.yaml` memberi
Kyverno CLI label namespace latihan agar selektor namespace di policy dievaluasi
seperti saat policy terpasang di cluster.

Bersihkan contoh Pod setelah latihan. Pod yang ditolak mungkin memang tidak ada,
jadi `--ignore-not-found=true` menjaga perintah cleanup tetap berhasil:

```bash
microk8s kubectl delete --ignore-not-found=true \
  -f examples/pod-bad.yaml \
  -f examples/pod-untagged.yaml \
  -f examples/pod-good.yaml \
  -f examples/pod-no-resource-budget.yaml \
  -f examples/security-good.yaml \
  -f examples/security-privileged.yaml \
  -f examples/security-root.yaml
```

## Batasan aturan pertama

Kyverno CEL image helper menafsirkan image tanpa tag sebagai `latest`. Policy
menerima referensi dengan tag eksplisit selain `latest` atau digest. Tag versi
masih bisa dipindah oleh publisher; digest memberi identitas konten yang lebih
kuat untuk deployment yang membutuhkan image immutable.

## Referensi

- [Kyverno installation](https://kyverno.io/docs/installation/installation/)
- [Kyverno policy types](https://kyverno.io/docs/policy-types/overview/)
- [Kyverno ValidatingPolicy](https://kyverno.io/docs/policy-types/validating-policy/)
