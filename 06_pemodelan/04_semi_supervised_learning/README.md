# 04 — Semi-Supervised Learning (Pseudo-Labeling)

> Status: **PROVISIONAL** — `[PERLU DIKONFIRMASI DOSEN]`

## Fungsi

Implementasi pseudo-labeling dengan data berlabel terbatas dan data unlabeled.

## Rencana Komponen

| Komponen | Rencana | Status |
|---|---|---|
| Labeled dataset | Proporsi 5%/10%/20% | PROVISIONAL |
| Unlabeled dataset | Sumber & jumlah `[BELUM DIISI]` | PERLU DIKONFIRMASI DOSEN |
| Pseudo-label generation | Model guru dari data berlabel | PROVISIONAL |
| Confidence threshold | `[BELUM DIISI]` | PERLU DIKONFIRMASI DOSEN |
| Filtering | `[BELUM DIISI]` | PROVISIONAL |
| Class balancing | `[BELUM DIISI]` | PROVISIONAL |
| Iterative training | Jumlah iterasi `[BELUM DIISI]` | PROVISIONAL |
| Evaluasi | Macro-F1 pada test set | PERLU DIKONFIRMASI DOSEN |

## Jenis file

- [notebooks](notebooks/README.md): distribusi confidence, inspeksi pseudo-label.
- [src](src/README.md): pipeline pseudo-labeling & training.
- [configuration](configuration/README.md): threshold, iterasi, seed.

## Workflow

1. Latih model awal pada data berlabel.
2. Hasilkan pseudo-label untuk data unlabeled; simpan confidence.
3. Filter berdasarkan threshold & aturan balancing yang tercatat.
4. Latih ulang; ulangi sesuai jumlah iterasi.
5. Evaluasi dengan [../05_evaluation/README.md](../05_evaluation/README.md).

## Referensi

- [../01_reference_implementation/paper_utama_saifullah_2026/README.md](../01_reference_implementation/paper_utama_saifullah_2026/README.md)
- [../../02_matriks_literatur/review_paper/03_ludwig_2024.md](../../02_matriks_literatur/review_paper/03_ludwig_2024.md)

## Aturan

- Jangan memakai test set sebagai data unlabeled. `[PROVISIONAL]`
- Catat threshold, iterasi, dan jumlah pseudo-label yang dipakai pada tiap log.
- Jangan commit file pseudo-label berukuran besar.
