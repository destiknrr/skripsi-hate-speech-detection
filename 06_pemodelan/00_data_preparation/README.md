# 00 — Data Preparation

## Fungsi

Menyiapkan data dari [../../05_dataset/README.md](../../05_dataset/README.md) sebelum pemodelan: loading, cleaning, deduplication, harmonization, split, dan sampling proporsi label.

## Jenis file

- `notebooks/`: notebook eksplorasi (EDA), validasi manual.
- `src/`: skrip Python yang reproducible (dipakai pipeline, bukan notebook).

## Workflow

1. Verifikasi sumber data dan lisensi.
2. Tulis/jalankan skrip dari `src/` dengan konfigurasi terverifikasi.
3. Simpan ringkasan proses (bukan data besar) di dokumentasi dataset.
4. Pastikan output menjadi input bagi ketiga strategi pemodelan.

## Status

`[BELUM DIISI]` — belum ada skrip. Prosedur: [../../05_dataset/documentation/preprocessing.md](../../05_dataset/documentation/preprocessing.md).

## Aturan

- Satu transformasi = satu fungsi yang dapat diuji.
- Catat seed dan hash data di log.
- Jangan hardcode path absolut.
