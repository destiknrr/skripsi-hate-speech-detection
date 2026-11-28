# Indikator Evaluasi

> Status: **PROVISIONAL** — [PERLU DIKONFIRMASI DOSEN]

## Metrik Utama

| Metrik | Definisi singkat | Status |
|---|---|---|
| Macro-F1 | Rata-rata F1 per kelas tanpa pembobotan | Metrik utama; `[PERLU DIKONFIRMASI DOSEN]` |

## Metrik Pendukung

| Metrik | Fungsi | Status |
|---|---|---|
| Accuracy | Ringkasan overall; sensitif pada ketidakseimbangan | PROVISIONAL |
| Precision | Mengukur false positive | PROVISIONAL |
| Recall | Mengukur false negative | PROVISIONAL |
| Micro-F1 | Relevan jika multilabel/aggregate | `[PERLU DIVERIFIKASI]` |
| Confusion matrix | Analisis kesalahan per kelas | PROVISIONAL |
| Classification report | Ringkasan per kelas | PROVISIONAL |

## Protokol

1. Gunakan test set yang tidak dipakai dalam training/tuning. `[PROVISIONAL]`
2. Hitung metrik dengan implementasi yang sama untuk ketiga strategi. `[PROVISIONAL]`
3. Ulangi eksperimen dengan beberapa random seed: `[BELUM DIISI]`.
4. Laporkan rata-rata dan dispersi. `[BELUM DIISI]`
5. Uji signifikansi: `[BELUM DIISI]` — `[PERLU DIKONFIRMASI DOSEN]`.

## Penempatan Hasil

- Kode: [../../06_pemodelan/05_evaluation/README.md](../../06_pemodelan/05_evaluation/README.md)
- Tabel: [../../06_pemodelan/06_experiment_results/tables/README.md](../../06_pemodelan/06_experiment_results/tables/README.md)
- Ringkasan: [../../06_pemodelan/06_experiment_results/experiment_summary/README.md](../../06_pemodelan/06_experiment_results/experiment_summary/README.md)

## Aturan

Jangan menulis angka target atau klaim "lebih baik" sebelum hasil tersedia.
