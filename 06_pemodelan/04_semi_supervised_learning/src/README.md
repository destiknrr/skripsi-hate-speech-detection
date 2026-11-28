# Src — Semi-Supervised Learning

## Fungsi

Kode pelatihan awal, pseudo-label generation, filtering, balancing, dan iterative training.

## Jenis file

`train_teacher.py`, `generate_pseudo_labels.py`, `filter_pseudo_labels.py`, `train_student.py` — `[BELUM DIISI]`.

## Workflow

1. Latih teacher dari data berlabel pada split yang sudah ditetapkan.
2. Prediksi data unlabeled; simpan confidence & label.
3. Filter dan seimbangkan kelas sesuai konfigurasi.
4. Latih student; iterasi sesuai config.
5. Evaluasi & catat hasil.

## Status

Belum ada kode — `[BELUM DIISI]`.

## Aturan

- Simpan ringkasan (jumlah label, threshold, iterasi), bukan file pseudo-label besar.
- Catat seed dan versi library di log.
