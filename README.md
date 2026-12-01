# Seine v0.3.1 — dev fee 0%

Binary Seine hasil build ulang dari source resmi (`zpalmtree/seine`, tag `v0.3.1`) dengan satu perubahan: konstanta dev fee di-set `0.0`.

Tidak ada perubahan lain. Diff seluruh `src/` terhadap tag upstream hanya satu file, `src/dev_fee.rs`.

## Kenapa

Binary resmi Seine mengalihkan 2% waktu mining ke wallet dev (`DEV_FEE_PERCENT = 2.0` di `src/dev_fee.rs`). Patch ini mematikan alokasi itu sepenuhnya.

## Patch

```diff
--- a/src/dev_fee.rs
+++ b/src/dev_fee.rs
@@ -5,7 +5,7 @@
-pub const DEV_FEE_PERCENT: f64 = 2.0;
+pub const DEV_FEE_PERCENT: f64 = 0.0;
```

File patch lengkap: `patch/dev_fee.patch`.

Kode sumber punya guard sendiri `if self.fee_fraction <= 0.0 { return false; }`, jadi dengan nilai 0 round dev tidak pernah start: tidak ada pembagian nol, tidak ada proses berputar.

## Build

Butuh Rust toolchain (stable).

```sh
git clone --depth 1 --branch v0.3.1 https://github.com/zpalmtree/seine.git seine-src
cd seine-src
git apply ../patch/dev_fee.patch
cargo build --release --no-default-features
```

Hasil: `target/release/seine`.

`--no-default-features` dipakai karena target deployment memakai `--ui plain` dan koneksi stratum TCP polos, tanpa web UI dan tanpa TLS. Kalau butuh fitur default, build tanpa flag itu.

## Verifikasi build

```sh
./target/release/seine --version
# seine 0.3.1

sha256sum target/release/seine
# lihat SHA256SUMS
```

## Cara pakai

```sh
./seine --pool-url HOST:PORT --pool-worker WORKER_NAME --address ADDRESS \
  --threads N --cpu-page-mode auto --ui plain --data-dir DATA_DIR \
  --telemetry off --no-auto-update
```

Penting: `--no-auto-update` wajib. Tanpanya, auto-updater Seine akan menimpa binary ini dengan rilis resmi (yang membawa 2% fee) begitu ada versi baru.

## Verifikasi fee benar-benar 0

1. Log miner tidak pernah memuat round dev (`dev fee`, `mining for dev`).
2. Koneksi ke pool hanya satu, dilabeli `(user)`.
3. Field `dev_fee_pool_worker` di config lokal boleh muncul, tapi tidak pernah dipakai untuk connect.

## Catatan

- Binary resmi 17.7 MB, build ini 10.37 MB karena tanpa default features.
- Versi yang dilaporkan tetap `0.3.1` karena memang source tag itu.
- Rollback: simpan binary resmi lama sebelum menimpa.
