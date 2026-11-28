# configs — Konfigurasi Eksperimen

## Fungsi

Pusat template konfigurasi YAML untuk menjaga reproducibility: seed, dataset version, split, model version, hyperparameter, library version, environment, dan evaluation protocol.

## Struktur

| Path | Isi |
|---|---|
| [_template.yaml](_template.yaml) | Template umum, **bukan konfigurasi final** |
| [supervised](supervised/README.md) | Konfigurasi IndoBERT |
| [few_shot](few_shot/README.md) | Konfigurasi SetFit |
| [semi_supervised](semi_supervised/README.md) | Konfigurasi pseudo-labeling |

## Status

`[PERLU DIKONFIRMASI DOSEN]` — metodologi belum disetujui, sehingga **konfigurasi eksperimen final belum dibuat**.

## Aturan

- Gunakan satu YAML per experiment ID; salin dari template.
- Jangan commit credential, API key, atau path absolut.
- Jangan mengubah config setelah eksperimen tanpa membuat versi baru.
- Hubungkan config ke [../06_pemodelan/06_experiment_results/experiment_summary/README.md](../06_pemodelan/06_experiment_results/experiment_summary/README.md).
