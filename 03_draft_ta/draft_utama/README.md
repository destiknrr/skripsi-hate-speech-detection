# Draft Utama

## Fungsi

Menyimpan naskah skripsi gabungan dan hasil ekspor ke Word/PDF.

## Jenis file

- `skripsi_draft_vNN.md` — naskah gabungan Markdown.
- `skripsi_draft_vNN.docx` — versi Word untuk bimbingan.
- `skripsi_final_vNN.docx`, `skripsi_final_vNN.pdf` — naskah final.
- `catatan_konversi.md` — catatan tooling/format jika diperlukan.

## Workflow

1. Gabungkan Bab I–V dari direktori bab menjadi satu file Markdown.
2. Ekspor ke `.docx` untuk dibimbing; simpan sebagai versi bernomor.
3. Setelah disetujui, hasilkan `.pdf` final.
4. Catat setiap perubahan versi di [../../04_bimbingan/log_revisi.md](../../04_bimbingan/log_revisi.md).

## Status

`[BELUM DIISI]` — belum ada naskah.

## Aturan penyimpanan

- Gunakan penomoran versi `v01`, `v02`, ...; jangan menimpa versi sebelumnya tanpa izin.
- Jangan commit file besar yang tidak diperlukan untuk kolaborasi.
- Jangan memasukkan identitas pribadi/NIM pada file yang akan dipublikasikan.
