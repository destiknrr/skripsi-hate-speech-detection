# 06 — Experiment Results

## Fungsi

Menyimpan seluruh artefak hasil eksperimen: log mentah, metrik ringkas, figur, tabel, dan ringkasan per experiment ID.

## Subdirektori

| Direktori | Isi |
|---|---|
| [logs](logs/README.md) | Log training/evaluasi per eksperimen |
| [metrics](metrics/README.md) | Ringkasan metrik per eksperimen |
| [figures](figures/README.md) | Grafik dan visualisasi |
| [tables](tables/README.md) | Tabel komparasi |
| [experiment_summary](experiment_summary/README.md) | Ringkasan & daftar lengkap eksperimen |

## Format Experiment Log

Salin ke `experiment_summary/<experiment_id>.md` — `[BELUM DIISI]`:

```markdown
# [Experiment ID]

- Tanggal: `[BELUM DIISI]`
- Model: `[BELUM DIISI]`
- Dataset (versi): `[BELUM DIISI]`
- Data proportion: `[BELUM DIISI]`
- Random seed: `[BELUM DIISI]`
- Hyperparameters: `[BELUM DIISI]` (tautkan config YAML)
- Environment: `[BELUM DIISI]` (Python, library, CPU/GPU)
- GPU: `[BELUM DIISI]`
- Hasil: `[BELUM DIISI]` (Macro-F1 dll)
- Catatan: `[BELUM DIISI]`
- Path output: `[BELUM DIISI]`
```

## Status

Belum ada eksperimen — `[BELUM DIISI]`.

## Aturan

- Setiap eksperimen harus memiliki ID unik dan file ringkasan.
- Jangan commit checkpoint atau file berukuran besar.
- Jangan menulis hasil sebelum dijalankan dan diverifikasi.
- Ringkasan hasil final untuk naskah: [../../03_draft_ta/bab_4_hasil_dan_pembahasan/README.md](../../03_draft_ta/bab_4_hasil_dan_pembahasan/README.md).
