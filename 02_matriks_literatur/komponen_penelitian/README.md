# Komponen Penelitian

## Fungsi

Memetakan komponen eksperimen—mulai dari input, dataset, model, variabel, hingga indikator evaluasi—agar rencana penelitian, kode, dan naskah skripsi konsisten.

## File

| File | Isi |
|---|---|
| [perbandingan_metode.md](perbandingan_metode.md) | Perbandingan supervised, few-shot, semi-supervised |
| [komponen_penelitian.md](komponen_penelitian.md) | Input → output → preprocessing → model → skenario |
| [variabel_penelitian.md](variabel_penelitian.md) | Variabel independen, dependen, kontrol |
| [indikator_evaluasi.md](indikator_evaluasi.md) | Metrik dan prosedur evaluasi |

## Workflow

1. Isi pemetaan komponen berdasarkan metodologi di [../../01_rencana_penelitian/metodologi_penelitian.md](../../01_rencana_penelitian/metodologi_penelitian.md).
2. Verifikasi dengan review paper di [../review_paper/README.md](../review_paper/README.md).
3. Terjemahkan ke konfigurasi YAML di [../../configs/README.md](../../configs/README.md).
4. Pastikan setiap variabel memiliki artefak hasil di [../../06_pemodelan/06_experiment_results/README.md](../../06_pemodelan/06_experiment_results/README.md).

## Status

Semua komponen bersifat **PROVISIONAL** — `[PERLU DIKONFIRMASI DOSEN]`.

## Aturan penyimpanan

- Gunakan istilah yang sama di seluruh dokumen (mis. "data proportion", bukan campuran "rasio"/"persentase" tanpa definisi).
- Jangan mengisi nilai metrik sebelum eksperimen.
