# Configs — Few-Shot

## Fungsi

Konfigurasi eksperimen SetFit yang disalin dari [../_template.yaml](../_template.yaml).

## Nama file

`fewshot_label05.yaml`, `fewshot_label10.yaml`, `fewshot_label20.yaml` — `[BELUM DIISI]`.

## Field yang Harus Diisi

- `experiment.id`, `reproducibility.seed`
- Sentence transformer/checkpoint `[PERLU DIVERIFIKASI]`
- Jumlah labeled samples per kelas `[BELUM DIISI]`
- Pair generation & iterations `[BELUM DIISI]`
- `data.data_proportion` & sampling

## Status

`[PERLU DIKONFIRMASI DOSEN]` — belum ada konfigurasi final.

## Aturan

- Catat K per kelas dan seeding sampling.
- Jangan memakai test set untuk sampling.
- Hubungkan ke [../../06_pemodelan/03_few_shot_learning/README.md](../../06_pemodelan/03_few_shot_learning/README.md).
