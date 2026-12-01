# Seine v0.3.1 — dev fee 0% (build + tutorial)

Panduan build dan pakai binary Seine dengan dev fee dimatikan. Semua contoh di repo ini memakai placeholder (`HOST:PORT`, `WORKER_NAME`, `ADDRESS`, `DATA_DIR`) dan tidak memuat host, IP, address, atau kredensial milik siapa pun.

Repo isi 5 file:

- `README.md` — dokumen ini (tutorial)
- `patch/dev_fee.patch` — satu-satunya perubahan source
- `bin/seine-v0.3.1-devfee0` — hasil build siap pakai
- `SHA256SUMS` — checksum binary
- `LICENSE` — lisensi upstream

## Latar belakang

Binary Seine resmi mengalokasikan 2% total waktu mining ke wallet dev, hardcoded sebagai `DEV_FEE_PERCENT = 2.0` di `src/dev_fee.rs`. Nilainya konstanta compile-time, jadi tidak ada flag CLI untuk mematikannya. Untuk mematikannya, source harus di-patch lalu di-build ulang.

Source upstream: `zpalmtree/seine`, tag `v0.3.1`.

## Patch

Satu file berubah, satu baris:

```diff
--- a/src/dev_fee.rs
+++ b/src/dev_fee.rs
@@ -5,7 +5,7 @@
-pub const DEV_FEE_PERCENT: f64 = 2.0;
+pub const DEV_FEE_PERCENT: f64 = 0.0;
```

Kode upstream punya guard sendiri di jalur pembayaran fee:

```rust
if self.fee_fraction <= 0.0 { return false; }
```

Jadi dengan nilai 0 round dev tidak pernah start. Tidak ada pembagian nol, tidak ada thread nganggur, tidak ada crash.

## Build dari nol

Prasyarat: Rust stable (`rustup`), `git`, `cargo`.

```sh
git clone --depth 1 --branch v0.3.1 https://github.com/zpalmtree/seine.git seine-src
cd seine-src
git apply /path/ke/patch/dev_fee.patch
cargo build --release --no-default-features
```

Hasil: `target/release/seine`.

`--no-default-features` dipakai kalau target cuma butuh `--ui plain` dan koneksi stratum TCP polos, tanpa web UI dan tanpa TLS. Hasilnya lebih kecil (10.37 MB vs 17.7 MB versi resmi). Kalau butuh web UI/TLS, build tanpa flag itu, patch tetap sama.

Estimasi waktu build: 5-12 menit tergantung CPU.

## Pakai binary yang sudah di-build

```sh
chmod +x seine-v0.3.1-devfee0
./seine-v0.3.1-devfee0 --version
sha256sum seine-v0.3.1-devfee0   # cocokkan dengan SHA256SUMS
```

Jalankan:

```sh
./seine-v0.3.1-devfee0 \
  --pool-url HOST:PORT \
  --pool-worker WORKER_NAME \
  --address ADDRESS \
  --threads N \
  --cpu-page-mode auto \
  --ui plain \
  --data-dir DATA_DIR \
  --telemetry off \
  --no-auto-update
```

Aturan praktis:

- `--threads` ikut kapasitas CPU box, jangan lebih dari jumlah core fisik.
- Satu proses butuh sekitar 2 GiB RAM per lane. Box 4 GB aman untuk 1 lane.
- `--data-dir` harus persisten supaya statistik dan state tidak hilang saat restart.

## `--no-auto-update` wajib

Auto-updater Seine menimpa binary yang sedang dipakai dengan rilis resmi begitu ada versi baru. Rilis resmi membawa `DEV_FEE_PERCENT = 2.0` lagi, jadi patch hilang tanpa error apa pun. Selalu jalankan dengan `--no-auto-update` dan simpan binary ini terpisah (`/opt/seine/seine`), jangan ditimpa updater.

Rollback: simpan binary resmi lama sebelum mengganti apa pun.

## Verifikasi fee benar-benar 0

Tiga cek, semuanya harus lolos:

1. Log miner tidak pernah memuat round dev: tidak ada baris `dev fee`, `mining for dev`, atau switch pool mendadak.
2. Hanya ada satu koneksi pool aktif, dilabeli `(user)`. Kalau ada koneksi kedua dengan label lain, patch tidak terpakai.
3. `seine.config.json` di `--data-dir` boleh masih memuat field `dev_fee_pool_worker`. Field itu sisa template config dan tidak pernah dipakai untuk connect saat fee 0.

Cara paling cepat: pantau log 20-30 menit. Dengan fee 2%, round dev muncul setelah grace 10 menit (sekitar 20 detik tiap ~16,7 menit, total panjang round dev sekitar 30 menit per hari). Kalau 30 menit bersih, patch aktif.

## Catatan teknis

- Versi yang dilaporkan tetap `0.3.1` karena memang itu tag source-nya.
- Ukuran build `--no-default-features`: 10.37 MB. Resmi: 17.7 MB.
- Perbedaan dengan upstream murni satu konstanta, tidak ada perubahan algoritma, tidak ada backdoor, tidak ada telemetry tambahan.
- Binary ini statis terhadap fitur default yang dimatikan: tidak ada web dashboard, tidak ada TLS stratum. Pool harus mendukung stratum TCP polos.
