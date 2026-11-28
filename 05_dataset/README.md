# 05 — Dataset

## Fungsi

Menyimpan dokumentasi dataset dan artefak data pada berbagai tahap pemrosesan, dari data original hingga split eksperimen.

## Alur Workflow

```text
Original Data
  → Cleaning
  → Deduplication
  → Label Harmonization
  → Train / Validation / Test Split
  → Experimental Scenarios (5% / 10% / 20% label) [PROVISIONAL]
```

## Struktur

| Direktori | Isi |
|---|---|
| [original](original/idhsd/README.md) | Data mentah dari sumber resmi; jangan dimodifikasi |
| [processed](processed/cleaned/README.md) | Data hasil cleaning, deduplication, harmonization |
| [splits](splits/train/README.md) | Train/validation/test sesuai protokol |
| [documentation](documentation/dataset_sources.md) | Sumber, deskripsi, label, preprocessing, split |

## Status

- Kandidat dataset: IDHSD, HS_572, `[BELUM DIISI]`.
- **Dataset final belum ditetapkan** — `[PERLU DIKONFIRMASI DOSEN]`.
- Belum ada data yang diunduh atau dibuat otomatis.

## Aturan penyimpanan

- Jangan commit dataset berukuran besar atau berlisensi terbatas; pola ignore ada di [../.gitignore](../.gitignore).
- Simpan metadata, checksum, dan skrip preprocessing, bukan file data mentah, kecuali diizinkan.
- Setiap perubahan data harus dicatat di [documentation/preprocessing.md](documentation/preprocessing.md) dan [../04_bimbingan/log_revisi.md](../04_bimbingan/log_revisi.md).
- Jangan mengarang jumlah data, distribusi kelas, atau lisensi.
