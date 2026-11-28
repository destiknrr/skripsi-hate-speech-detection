# Splits — Train

## Fungsi

Menyimpan data training dan turunannya untuk tiap skenario proporsi label.

## Jenis file

- File split train (diabaikan Git jika besar).
- `split_manifest.md` `[BELUM DIISI]`: seed, indeks, jumlah sampel.
- Subfolder opsional per skenario: `label_05/`, `label_10/`, `label_20/` `[PROVISIONAL]`.

## Workflow

1. Jalankan protokol di [../../documentation/data_split_protocol.md](../../documentation/data_split_protocol.md).
2. Simpan manifest agar split dapat direproduksi.
3. Gunakan split yang sama untuk ketiga strategi pemodelan.

## Status

Belum ada split — `[BELUM DIISI]`.

## Aturan

- Jangan menyimpan duplikat data train di direktori eksperimen.
- Catat random seed di manifest.
