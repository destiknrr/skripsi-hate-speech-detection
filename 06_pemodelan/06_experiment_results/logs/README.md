# Logs — Experiment Results

## Fungsi

Menyimpan log teks training/evaluasi per experiment ID.

## Jenis file

`<experiment_id>.log` atau `<experiment_id>_train.log` — `[BELUM DIISI]`.

## Isi Minimal

- Tanggal & waktu mulai/selesai
- Config path & seed
- Ringkasan epoch/step
- Versi library & hardware
- Status (sukses/gagal)

## Status

Belum ada log — `[BELUM DIISI]`.

## Aturan

- Jangan commit log yang mengandung credential/path sensitif.
- Log besar sebaiknya diabaikan Git; simpan ringkasan di [../experiment_summary/README.md](../experiment_summary/README.md).
