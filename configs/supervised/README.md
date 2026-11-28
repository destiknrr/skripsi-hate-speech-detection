# Configs — Supervised

## Fungsi

Konfigurasi eksperimen supervised IndoBERT yang disalin dari [../_template.yaml](../_template.yaml).

## Nama file

`supervised_label05.yaml`, `supervised_label10.yaml`, `supervised_label20.yaml` — `[BELUM DIISI]`.

## Field yang Harus Diisi

- `experiment.id`, `reproducibility.seed`
- `reproducibility.model_name_or_path` & revision (checkpoint IndoBERT, `[PERLU DIVERIFIKASI]`)
- Hyperparameter: learning rate, batch size, epoch, max length `[BELUM DIISI]`
- `data.data_proportion` & sampling
- `evaluation.protocol`

## Status

`[PERLU DIKONFIRMASI DOSEN]` — belum ada konfigurasi final.

## Aturan

- Satu file per proporsi label/seed.
- Jangan commit path absolut atau credential.
- Hubungkan ke log hasil: [../../06_pemodelan/06_experiment_results/experiment_summary/README.md](../../06_pemodelan/06_experiment_results/experiment_summary/README.md).
