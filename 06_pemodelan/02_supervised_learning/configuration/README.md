# Configuration — Supervised Learning

## Fungsi

Konfigurasi eksperimen IndoBERT: checkpoint model, hyperparameter, seed, dan path data.

## Jenis file

`supervised_label05.yaml`, `supervised_label10.yaml`, `supervised_label20.yaml` — `[BELUM DIISI, BELUM FINAL]`.

## Field yang Direncanakan

```yaml
experiment_id: "[BELUM DIISI]"
model_name: "indobert-base-p1"  # [PERLU DIVERIFIKASI]
data_proportion: 0.05            # contoh; belum final
seed: 0                          # [BELUM DIISI]
epochs: 0                        # [BELUM DIISI]
learning_rate: 0.0               # [BELUM DIISI]
batch_size: 0                    # [BELUM DIISI]
max_length: 0                    # [BELUM DIISI]
```

Gunakan [../../../configs/_template.yaml](../../../configs/_template.yaml) sebagai dasar.

## Status

`[PERLU DIKONFIRMASI DOSEN]` — metodologi belum disetujui; jangan anggap konfigurasi di atas final.

## Aturan

- Satu file YAML per eksperimen.
- Jangan menyimpan credential atau path absolut.
