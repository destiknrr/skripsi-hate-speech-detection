# Configs — Semi-Supervised

## Fungsi

Konfigurasi eksperimen pseudo-labeling yang disalin dari [../_template.yaml](../_template.yaml).

## Nama file

`semisup_label05.yaml`, `semisup_label10.yaml`, `semisup_label20.yaml` — `[BELUM DIISI]`.

## Field yang Harus Diisi

- `experiment.id`, `reproducibility.seed`
- `data.unlabeled_source` `[BELUM DIISI]`
- Confidence threshold `[BELUM DIISI]`
- Filtering rule & class balancing `[BELUM DIISI]`
- Jumlah iterasi `[BELUM DIISI]`

## Status

`[PERLU DIKONFIRMASI DOSEN]` — belum ada konfigurasi final.

## Aturan

- Jangan memakai test set sebagai data unlabeled. `[PROVISIONAL]`
- Catat jumlah pseudo-label yang dipakai per iterasi di log.
- Hubungkan ke [../../06_pemodelan/04_semi_supervised_learning/README.md](../../06_pemodelan/04_semi_supervised_learning/README.md).
