# 05 — Evaluation

## Fungsi

Menghitung dan mendokumentasikan metrik evaluasi secara konsisten untuk ketiga strategi.

## Metrik yang Direncanakan

| Metrik | Status |
|---|---|
| Accuracy | PROVISIONAL |
| Precision | PROVISIONAL |
| Recall | PROVISIONAL |
| Macro-F1 | Metrik utama — `[PERLU DIKONFIRMASI DOSEN]` |
| Micro-F1 | `[PERLU DIVERIFIKASI]` (relevan jika multilabel) |
| Confusion matrix | PROVISIONAL |
| Classification report | PROVISIONAL |
| Hasil per kelas | PROVISIONAL |
| Variasi random seed | `[BELUM DIISI]` |
| Statistical significance | `[BELUM DIISI]` — `[PERLU DIKONFIRMASI DOSEN]` |

## Struktur

- [notebooks](notebooks/README.md): analisis & visualisasi.
- [src](src/README.md): kode perhitungan metrik.
- [metrics](metrics/README.md): ringkasan metrik dalam bentuk teks/JSON kecil.

## Protokol

1. Evaluasi hanya pada test set yang ditetapkan di [../../05_dataset/documentation/data_split_protocol.md](../../05_dataset/documentation/data_split_protocol.md).
2. Gunakan implementasi metrik yang sama untuk semua strategi.
3. Simpan prediction file/ringkasan kecil di `metrics/`; jangan commit file besar.
4. Isi tabel & ringkasan di [../06_experiment_results/README.md](../06_experiment_results/README.md).

## Status

Belum ada evaluasi — `[BELUM DIISI]`.

## Aturan

- Jangan menulis angka metrik sebelum eksperimen.
- Jangan melakukan tuning pada test set.
