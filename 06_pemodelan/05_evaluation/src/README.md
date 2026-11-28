# Src — Evaluation

## Fungsi

Kode perhitungan metrik dan pembuatan laporan evaluasi.

## Jenis file

`compute_metrics.py`, `classification_report.py`, `confusion_matrix.py`, `aggregate_seeds.py` — `[BELUM DIISI]`.

## Workflow

1. Terima prediction & ground truth dari hasil eksperimen.
2. Hitung metrik sesuai [../README.md](../README.md).
3. Tulis ringkasan ke [../metrics/README.md](../metrics/README.md).
4. Catat versi library metrik di log eksperimen.

## Status

Belum ada kode — `[BELUM DIISI]`.

## Aturan

- Satu implementasi metrik dipakai bersama oleh semua strategi.
- Jangan commit prediction file besar.
