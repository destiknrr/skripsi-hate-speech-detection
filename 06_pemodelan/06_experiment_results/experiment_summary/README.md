# Experiment Summary

## Fungsi

Indeks seluruh eksperimen dan ringkasan reproducibility untuk setiap experiment ID.

## Format File per Eksperimen

`experiment_summary/<experiment_id>.md`:

```markdown
# [Experiment ID]

- Tanggal: `[BELUM DIISI]`
- Model: `[BELUM DIISI]`
- Dataset (versi): `[BELUM DIISI]`
- Data proportion: `[BELUM DIISI]`
- Random seed: `[BELUM DIISI]`
- Hyperparameters: `[BELUM DIISI]` — config: `[BELUM DIISI]`
- Environment: Python `[BELUM DIISI]`, library `[BELUM DIISI]`
- GPU/CPU: `[BELUM DIISI]`
- Hasil (Macro-F1): `[BELUM DIISI]`
- Catatan: `[BELUM DIISI]`
- Path output: log `[BELUM DIISI]`, metrik `[BELUM DIISI]`, figure `[BELUM DIISI]`
```

## Indeks Eksperimen

| Experiment ID | Strategi | Proporsi label | Seed | Status |
|---|---|---|---|---|
| `[BELUM DIISI]` | `[BELUM DIISI]` | `[BELUM DIISI]` | `[BELUM DIISI]` | `[BELUM DIISI]` |

## Checklist Reproducibility

- [ ] Random seed tercatat
- [ ] Versi dataset & hash tercatat
- [ ] Data split/manifest tercatat
- [ ] Versi model/checkpoint tercatat
- [ ] Hyperparameter & config YAML tersimpan
- [ ] Versi library tercatat
- [ ] Environment GPU/CPU tercatat
- [ ] Protokol evaluasi tercatat

## Status

Belum ada eksperimen — `[BELUM DIISI]`.

## Aturan

- Satu eksperimen = satu file ringkasan.
- Jangan menimpa ringkasan lama; buat entri baru.
- Ringkasan dipakai Bab IV: [../../../03_draft_ta/bab_4_hasil_dan_pembahasan/README.md](../../../03_draft_ta/bab_4_hasil_dan_pembahasan/README.md).
