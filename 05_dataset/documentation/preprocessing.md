# Preprocessing

> Status: `[BELUM DIISI]` — prosedur **PROVISIONAL**, `[PERLU DIKONFIRMASI DOSEN]`.

## Alur

```text
Original Data → Cleaning → Deduplication → Label Harmonization → Train/Validation/Test Split → Experimental Scenarios
```

## 1. Cleaning

| Langkah | Aturan | Tool/fungsi | Status |
|---|---|---|---|
| Normalisasi teks | `[BELUM DIISI]` | `[BELUM DIISI]` | PROVISIONAL |
| Penanganan missing value | `[BELUM DIISI]` | `[BELUM DIISI]` | PROVISIONAL |
| Penanganan URL/mention/hashtag | `[BELUM DIISI]` | `[BELUM DIISI]` | PROVISIONAL |
| Case handling | `[BELUM DIISI]` | `[BELUM DIISI]` | PROVISIONAL |

Output: [../processed/cleaned/README.md](../processed/cleaned/README.md).

## 2. Deduplication

- Kriteria: `[BELUM DIISI]`
- Pertimbangan near-duplicate: `[BELUM DIISI]`
- Output: [../processed/deduplicated/README.md](../processed/deduplicated/README.md).

## 3. Label Harmonization

- Gunakan [label_mapping.md](label_mapping.md).
- Output: [../processed/harmonized/README.md](../processed/harmonized/README.md).

## 4. Data Split

- Gunakan [data_split_protocol.md](data_split_protocol.md).

## Informasi Reproducibility

- Versi skrip: `[BELUM DIISI]`
- Versi library: `[BELUM DIISI]`
- Random seed: `[BELUM DIISI]`
- Hash data sebelum/sesudah: `[BELUM DIISI]`

## Aturan

- Simpan kode preprocessing di [../../06_pemodelan/00_data_preparation/src/README.md](../../06_pemodelan/00_data_preparation/src/README.md).
- Jangan melakukan preprocessing yang berbeda antar strategi tanpa alasan tercatat.
- Catat perubahan prosedur di [../../04_bimbingan/log_revisi.md](../../04_bimbingan/log_revisi.md).
