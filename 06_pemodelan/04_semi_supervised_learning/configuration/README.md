# Configuration — Semi-Supervised Learning

## Fungsi

Konfigurasi data berlabel/unlabeled, threshold, filtering, balancing, dan iterasi.

## Jenis file

`semisup_label05.yaml`, `semisup_label10.yaml`, `semisup_label20.yaml` — `[BELUM DIISI, BELUM FINAL]`.

## Field yang Direncanakan

```yaml
experiment_id: "[BELUM DIISI]"
method: "pseudo_labeling"
data_proportion: 0.05            # contoh; belum final
unlabeled_source: "[BELUM DIISI]"
confidence_threshold: 0.0        # [BELUM DIISI]
filtering_rule: "[BELUM DIISI]"
class_balancing: "[BELUM DIISI]"
max_iterations: 0                # [BELUM DIISI]
seed: 0                          # [BELUM DIISI]
```

Gunakan [../../../configs/_template.yaml](../../../configs/_template.yaml).

## Status

`[PERLU DIKONFIRMASI DOSEN]` — threshold dan sumber unlabeled belum ditetapkan.

## Aturan

- Jangan mengubah config tanpa entri di [../../../04_bimbingan/log_revisi.md](../../../04_bimbingan/log_revisi.md).
- Jangan mengisi angka hasil eksperimen di sini.
