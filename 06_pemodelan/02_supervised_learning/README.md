# 02 — Supervised Learning (IndoBERT)

> Status: **PROVISIONAL** — `[PERLU DIKONFIRMASI DOSEN]`

## Fungsi

Implementasi fine-tuning IndoBERT untuk klasifikasi hate speech Bahasa Indonesia pada skenario proporsi data berlabel 5%/10%/20% `[PROVISIONAL]`.

## Jenis file

- [notebooks](notebooks/README.md): EDA, inspeksi tokenisasi, error analysis.
- [src](src/README.md): training/validation script.
- [configuration](configuration/README.md): YAML hyperparameter & versi model.

## Rencana Komponen

| Komponen | Rencana | Status |
|---|---|---|
| Model | IndoBERT — `[PERLU DIVERIFIKASI checkpoint resmi]` | PROVISIONAL |
| Tokenizer | Mengikuti checkpoint model | PROVISIONAL |
| Training | Fine-tuning supervised | PROVISIONAL |
| Validation | Model selection / early stopping `[BELUM DIISI]` | PROVISIONAL |
| Hyperparameter | LR, batch size, epoch, max length — `[BELUM DIISI]` | PROVISIONAL |
| Checkpoint | Disimpan di luar Git; catat path & metrik | PROVISIONAL |
| Reproducibility | Seed, versi library, split, config YAML | PROVISIONAL |

## Workflow

1. Ambil split & sampel berlabel dari [../../05_dataset/README.md](../../05_dataset/README.md).
2. Isi konfigurasi di `configuration/` dari template [../../configs/README.md](../../configs/README.md).
3. Latih dengan skrip di `src/`, simpan log ke [../06_experiment_results/logs/README.md](../06_experiment_results/logs/README.md).
4. Evaluasi via [../05_evaluation/README.md](../05_evaluation/README.md).
5. Ringkas di [../06_experiment_results/experiment_summary/README.md](../06_experiment_results/experiment_summary/README.md).

## Aturan

- Jangan commit checkpoint/model weight.
- Gunakan konfigurasi yang sama untuk semua proporsi label, kecuali dicatat.
- Jangan melaporkan hasil sebelum eksperimen dijalankan.
