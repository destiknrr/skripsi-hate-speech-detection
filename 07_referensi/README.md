# 07 — Referensi

## Fungsi

Mengelola metadata bibliografi, daftar referensi terorganisir, dan berkas paper pendukung penelitian.

## Struktur

| File/Direktori | Isi |
|---|---|
| [daftar_pustaka.bib](daftar_pustaka.bib) | Entri BibTeX; saat ini hanya template terkomen |
| [daftar_referensi.md](daftar_referensi.md) | Daftar artikel terkelompok |
| [paper_utama](paper_utama/README.md) | Paper utama (Saifullah & Dreżewski 2026) |
| [paper_metode](paper_metode/README.md) | Paper metode (mis. SetFit/Tunstall 2022) |
| [paper_pendukung](paper_pendukung/README.md) | Paper semi-supervised, multilabel, dan pendukung lain |

## Sistem Penamaan File PDF

Pola: `penulis_tahun_kata_kunci.pdf` (lowercase, snake_case, tanpa aksara khusus).

Contoh — `[CONTOH SAJA, BELUM DIISI]`:

- `saifullah_drezewski_2026_low_resource_hate_speech.pdf`
- `ludwig_2024_semi_supervised_hate_speech.pdf`

## Workflow

1. Verifikasi identitas artikel dari sumber resmi (DOI/publisher).
2. Simpan PDF dengan nama sesuai pola di folder kategori yang tepat.
3. Tambahkan entri BibTeX terverifikasi ke `daftar_pustaka.bib`.
4. Perbarui `daftar_referensi.md` dan matriks di [../02_matriks_literatur/matriks_literatur/README.md](../02_matriks_literatur/matriks_literatur/README.md).
5. Gunakan `citation key` yang sama di naskah [../03_draft_ta/README.md](../03_draft_ta/README.md).

## Status

`[BELUM DIISI]` — metadata bibliografi **belum diverifikasi**; tidak ada PDF yang disimpan.

## Aturan penyimpanan

- Jangan mengarang DOI, halaman, penerbit, atau tahun.
- Jangan commit PDF yang melanggar lisensi/hak cipta.
- Satu paper hanya di satu folder kategori.
- Gunakan relative link dari dokumen Markdown.
