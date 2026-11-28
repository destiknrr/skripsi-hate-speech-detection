# 02 — Matriks Literatur

## Fungsi

Pusat kegiatan tinjauan literatur: matriks ekstraksi artikel, review paper prioritas, dan pemetaan komponen penelitian.

## Jenis file

- `matriks_literatur/`: satu baris per artikel pada tabel ekstraksi.
- `review_paper/`: satu file Markdown per artikel prioritas.
- `komponen_penelitian/`: pemetaan variabel, metode, indikator, dan hipotesis.

## Workflow

1. Tambahkan artikel ke [matriks_literatur/README.md](matriks_literatur/README.md).
2. Untuk paper prioritas, isi template di [review_paper/README.md](review_paper/README.md).
3. Ringkas perbandingan metode di [komponen_penelitian/perbandingan_metode.md](komponen_penelitian/perbandingan_metode.md).
4. Gunakan temuan untuk memverifikasi [../01_rencana_penelitian/research_gap.md](../01_rencana_penelitian/research_gap.md).
5. Daftarkan referensi terverifikasi di [../07_referensi/daftar_referensi.md](../07_referensi/daftar_referensi.md).

## Status

Kerangka tersedia; seluruh metadata artikel **belum diverifikasi**.

## Aturan penyimpanan

- Satu paper = satu file review; jangan menggabungkan beberapa paper dalam satu file review.
- Nama file: `NN_penulis_tahun.md` (snake_case).
- Jangan mengarang DOI, URL, metrik hasil, atau nomor halaman. Gunakan `[PERLU DIVERIFIKASI]`.
- Bedakan fakta dari artikel dengan interpretasi sendiri.
