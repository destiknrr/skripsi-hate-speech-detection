# Protokol Data Split

> Status: `[BELUM DIISI]` — **PROVISIONAL**, `[PERLU DIKONFIRMASI DOSEN]`.

## Split Utama

| Bagian | Proporsi | Jumlah sampel | Status |
|---|---|---|---|
| Train | `[BELUM DIISI]` | `[BELUM DIISI]` | PROVISIONAL |
| Validation | `[BELUM DIISI]` | `[BELUM DIISI]` | PROVISIONAL |
| Test | `[BELUM DIISI]` | `[BELUM DIISI]` | PROVISIONAL |

## Aturan Split

- Metode: `[BELUM DIISI]` (mis. stratified split) — `[PERLU DIKONFIRMASI DOSEN]`
- Random seed: `[BELUM DIISI]`
- Stratifikasi berdasarkan: `[BELUM DIISI]`
- Pencegahan leakage duplikat lintas split: `[BELUM DIISI]`
- Versi split/manifest: `[BELUM DIISI]`

## Skenario Proporsi Data Berlabel

| Skenario | Proporsi label dari train | Contoh absolut | Status |
|---|---|---|---|
| S1 | 5% | `[BELUM DIISI]` | PROVISIONAL |
| S2 | 10% | `[BELUM DIISI]` | PROVISIONAL |
| S3 | 20% | `[BELUM DIISI]` | PROVISIONAL |

Metode sampling: `[BELUM DIISI]` — `[PERLU DIKONFIRMASI DOSEN]`.

## Data Unlabeled (Semi-Supervised)

- Sumber: `[BELUM DIISI]`
- Apakah berasal dari train yang labelnya disembunyikan? `[BELUM DIISI]` — `[PERLU DIKONFIRMASI DOSEN]`

## Manifest

Simpan di masing-masing folder [../splits/train/README.md](../splits/train/README.md), [../splits/validation/README.md](../splits/validation/README.md), [../splits/test/README.md](../splits/test/README.md) berupa daftar indeks sampel dan hash.

## Aturan

- Split yang sama dipakai untuk semua strategi.
- Test set tidak boleh dipakai untuk tuning atau pseudo-labeling. `[PROVISIONAL]`
- Setiap perubahan split dicatat di [../../04_bimbingan/log_revisi.md](../../04_bimbingan/log_revisi.md).
