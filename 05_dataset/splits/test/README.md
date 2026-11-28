# Splits — Test

## Fungsi

Menyimpan data test yang hanya dipakai untuk evaluasi akhir.

## Jenis file

- File split test (diabaikan Git jika besar).
- `split_manifest.md` `[BELUM DIISI]`.

## Workflow

1. Hasilkan bersama train/validation menurut [../../documentation/data_split_protocol.md](../../documentation/data_split_protocol.md).
2. Evaluasi akhir di [../../../06_pemodelan/05_evaluation/README.md](../../../06_pemodelan/05_evaluation/README.md).
3. Jangan gunakan test untuk tuning atau pseudo-labeling. `[PROVISIONAL]`

## Status

Belum ada split — `[BELUM DIISI]`.

## Aturan

- Akses test set harus tercatat di log eksperimen.
- Jangan mengubah test set setelah eksperimen dimulai.
