# Configuration — Few-Shot Learning

## Fungsi

Konfigurasi sampel berlabel, sentence transformer, pair generation, dan training SetFit.

## Jenis file

`fewshot_label05.yaml`, `fewshot_label10.yaml`, `fewshot_label20.yaml` — `[BELUM DIISI, BELUM FINAL]`.

## Field yang Direncanakan

```yaml
experiment_id: "[BELUM DIISI]"
method: "setfit"
sentence_transformer: "[PERLU DIVERIFIKASI]"
labeled_samples_per_class: 0   # [BELUM DIISI]
sampling_seed: 0               # [BELUM DIISI]
pair_sampling: "[BELUM DIISI]"
data_proportion: 0.05          # contoh; belum final
num_iterations: 0              # [BELUM DIISI]
```

Gunakan [../../../configs/_template.yaml](../../../configs/_template.yaml).

## Status

`[PERLU DIKONFIRMASI DOSEN]` — sampel per kelas dan checkpoint belum ditetapkan.

## Aturan

- Satu file per konfigurasi eksperimen.
- Jangan mengisi angka karangan; gunakan placeholder.
