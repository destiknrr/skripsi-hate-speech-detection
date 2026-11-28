# Splits — Validation

## Fungsi

Menyimpan data validation untuk tuning hyperparameter danearly stopping.

## Jenis file

- File split validation (diabaikan Git jika besar).
- `split_manifest.md` `[BELUM DIISI]`.

## Workflow

1. Hasilkan bersama train/test menurut [../../documentation/data_split_protocol.md](../../documentation/data_split_protocol.md).
2. Gunakan untuk model selection pada semua strategi.
3. Jangan gunakan validation sebagai test set.

## Status

Belum ada split — `[BELUM DIISI]`.

## Aturan

- Simpan proporsi dan seed yang sama dengan train/test.
- Catat perubahan split di log revisi.
