# 06 — Pemodelan

## Fungsi

Pusat implementasi eksperimen: persiapan data, kode referensi paper, tiga strategi pembelajaran, evaluasi, dan penyimpanan hasil.

## Alur Pemodelan

```text
00_data_preparation → 01_reference_implementation (verifikasi kode paper)
        ↓
02_supervised_learning (IndoBERT)
03_few_shot_learning (SetFit)
04_semi_supervised_learning (Pseudo-labeling)
        ↓
05_evaluation → 06_experiment_results
```

## Struktur

| Direktori | Fungsi |
|---|---|
| [00_data_preparation](00_data_preparation/README.md) | Notebook & skrip persiapan data |
| [01_reference_implementation](01_reference_implementation/README.md) | Kode referensi paper penulis lain (terpisah) |
| [02_supervised_learning](02_supervised_learning/README.md) | IndoBERT supervised |
| [03_few_shot_learning](03_few_shot_learning/README.md) | SetFit few-shot |
| [04_semi_supervised_learning](04_semi_supervised_learning/README.md) | Pseudo-labeling |
| [05_evaluation](05_evaluation/README.md) | Metrik & evaluasi |
| [06_experiment_results](06_experiment_results/README.md) | Log, metrik, figur, tabel, ringkasan |

KONFIGURASI: [../configs/README.md](../configs/README.md).

## Status

Semua strategi **PROVISIONAL** — `[PERLU DIKONFIRMASI DOSEN]`. Belum ada kode eksperimen.

## Aturan penyimpanan

- Pisahkan kode sendiri dari kode referensi; jangan klaim kode penulis lain sebagai kode sendiri.
- Setiap eksperimen harus memiliki konfigurasi YAML dan entri log hasil.
- Jangan commit checkpoint, weight besar, atau dataset ke Git; lihat [../.gitignore](../.gitignore).
- Gunakan random seed dan versi library yang tercatat.
