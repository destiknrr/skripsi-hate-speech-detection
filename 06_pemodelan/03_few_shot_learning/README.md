# 03 — Few-Shot Learning (SetFit)

> Status: **PROVISIONAL** — `[PERLU DIKONFIRMASI DOSEN]`

## Fungsi

Implementasi few-shot learning dengan SetFit untuk perbandingan pada jumlah data berlabel terbatas.

## Rencana Komponen

| Komponen | Rencana | Status |
|---|---|---|
| Library | SetFit — `[PERLU DIVERIFIKASI versi]` | PROVISIONAL |
| Sentence Transformer | Checkpoint Bahasa Indonesia `[PERLU DIVERIFIKASI]` | PROVISIONAL |
| Few-shot sampling | Sesuai proporsi label 5%/10%/20% `[PROVISIONAL]` | PERLU DIKONFIRMASI DOSEN |
| Jumlah labeled samples | `[BELUM DIISI]` (contoh: K per kelas) | PROVISIONAL |
| Pair generation | positive/negative pairs dari contoh berlabel | PROVISIONAL |
| Training | Sentence-pair fine-tuning + classifier head | PROVISIONAL |
| Evaluasi | Macro-F1 & metrik pendukung | PERLU DIKONFIRMASI DOSEN |

## Jenis file

- [notebooks](notebooks/README.md): inspeksi sampel & pair.
- [src](src/README.md): training/evaluasi.
- [configuration](configuration/README.md): YAML sampling & hyperparameter.

## Workflow

1. Tentukan sampel berlabel dari [../../05_dataset/README.md](../../05_dataset/README.md) dengan seed tercatat.
2. Verifikasi checkpoint sentence transformer yang sesuai Bahasa Indonesia.
3. Bangun pair generation; simpan aturan di konfigurasi.
4. Latih & evaluasi; simpan hasil ke [../06_experiment_results/README.md](../06_experiment_results/README.md).

## Referensi

Kode referensi paper: [../01_reference_implementation/setfit_tunstall_2022/README.md](../01_reference_implementation/setfit_tunstall_2022/README.md) — **belum diverifikasi**.

## Aturan

- Jangan memakai test set untuk few-shot sampling.
- Catat K per kelas dan seed di setiap log eksperimen.
- Jangan commit checkpoint.
