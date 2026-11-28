# Processed — Cleaned

## Fungsi

Menyimpan data setelah tahap cleaning (normalisasi teks, penanganan missing value, dll.) sesuai [../../documentation/preprocessing.md](../../documentation/preprocessing.md).

## Jenis file

- File data hasil cleaning (diabaikan Git jika besar).
- `cleaning_report.md` `[BELUM DIISI]` berisi aturan dan jumlah perubahan.

## Workflow

1. Ambil dari `05_dataset/original/` yang sudah diverifikasi.
2. Jalankan skrip di [../../../06_pemodelan/00_data_preparation/src/README.md](../../../06_pemodelan/00_data_preparation/src/README.md).
3. Simpan output dan catat versi data di `cleaning_report.md`.
4. Lanjut ke [../deduplicated/README.md](../deduplicated/README.md).

## Status

Belum ada data — `[BELUM DIISI]`.

## Aturan

- Simpan versi data; jangan menimpa hasil sebelumnya.
- Setiap aturan cleaning harus dapat direproduksi dari kode.
