# Ringkasan Penimpaan Format Resmi UNSIL terhadap Default Academic Docs

Dokumen ini menjadi rujukan cepat bagi skill `academic-docs` saat menyusun dokumen pada repository `skripsi-hate-speech-detection`. Semua aturan di bawah bersumber langsung dari [pedoman tugas akhir.pdf](../../../../00_pedoman/pedoman%20tugas%20akhir.pdf) (`FT.IF-AKD-F.A.05.3`, Revisi 2026) dan [CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md](../../../../00_pedoman/CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md).

## 1. Matriks Penimpaan Aturan (*Override*)

| Komponen | Default Bawaan `academic-docs` | Aturan Wajib UNSIL (Menimpa Default) | Sumber Pedoman |
|---|---|---|---|
| **Identitas penulis** | Nama penulis *hardcoded* pada arsip skill asli | **Dihapus.** Repo publik wajib memakai placeholder (`[NAMA LENGKAP MAHASISWA]`, `[NPM]`). Identitas asli hanya diisi saat ekspor lokal atas instruksi pengguna. | Kebijakan repo & S-7.1–S-7.4 |
| **Lokasi pedoman & checklist** | `01-UP(...)/Pedoman Tugas Akhir.pdf` | `00_pedoman/pedoman tugas akhir.pdf` dan `00_pedoman/CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md` | Struktur repo |
| **Lokasi referensi** | `referensi/` di root workspace | `07_referensi/` (`daftar_referensi.md`, `daftar_pustaka.bib`, `paper_utama/`, `paper_metode/`, `paper_pendukung/`) | Struktur repo |
| **Lokasi draft & output** | Root workspace & `diagram/` | Draft UP → `03_draft_ta/proposal/`; Draft TA → `03_draft_ta/skripsi/`; Diagram → `08_output/diagram/`; Ekspor → `08_output/docx/` & `08_output/pdf/` | Struktur repo |
| **Gaya sitasi** | IEEE (`[1]`) | **APA edisi ke-7** (`(Penulis, Tahun)`, `dkk.`) untuk **UP dan Laporan TA**; **IEEE** (`[1]`) hanya untuk **Artikel Ilmiah (Jurnal VANIA)** | Bag. 4.1, 4.3, 4.6 (hlm. 22–28) |
| **Minimal jumlah rujukan** | 5–10 (dokumen besar) / 3–5 (kecil) | **UP:** ≥ 15 rujukan (≥ 70% 5 tahun terakhir + tabel *state of the art*). **Laporan TA:** ≥ 25 rujukan jurnal bereputasi (nonilmiah ≤ 10%). **Artikel VANIA:** ≥ 25 rujukan (≥ 80% 5 tahun terakhir). | Bag. 4.1, 4.6, S-6.4.2 (hlm. 22, 26, 53) |
| **Spasi isi** | `1,5` | **2 spasi** untuk isi UP & Laporan TA; **1 spasi** untuk kutipan > 5 baris, judul tabel/gambar > 1 baris, isi tabel, abstrak, dan Daftar Pustaka (1 baris kosong antarentri). Artikel VANIA: 1 spasi 2 kolom 10 pt. | Tabel 4.1 & S-6.4.3 (hlm. 23, 53) |
| **Indentasi paragraf** | `1 cm` | **1 tab (1,27 cm)** | Tabel 4.1 (hlm. 23) |
| **Poin & subbab** | Level 5 memakai `-`; subbab `1.1`, `1.1.1` | Subbab: `1.1`, `1.1.1`, lalu `a.`, `1)`, `a)`. **Hindari butir simbol (*bullet*)** pada isi laporan; gunakan huruf atau angka. | Tabel 4.1 (hlm. 23) |
| **Penomoran halaman** | Awal `i, ii`; isi angka Arab `1, 2, 3` | Awal: `i, ii, iii` (bawah tengah). Inti Bab I–V: **`I-1, I-2, II-1`** (kanan atas; awal bab di bawah tengah). Daftar Pustaka: `1, 2, 3`. Lampiran: label `Lampiran 1` kiri atas, halaman **`L1-1`** kanan atas. | Bag. 4.4.1 (hlm. 24) |
| **Penomoran tabel & gambar** | `Tabel X. Judul` / `Gambar X. Judul` | Berbasis bab: **`Tabel X.Y Judul tabel`** (di atas, rata tengah, **bold**, tanpa titik akhir, sambungan `(lanjutan)`); **`Gambar X.Y Judul gambar`** (di bawah, rata tengah, **bold**, tanpa titik akhir). | Bag. 4.4.3–4.4.4 (hlm. 24–25) |
| **Persamaan** | `(1)`, rujukan `"Persamaan (1)"` | Nomor bab–urutan **`(3.2)`** rata kanan, huruf pertama dimulai 10 spasi dari kiri, dirujuk `"Persamaan 3.2"`. | Bag. 4.4.2 (hlm. 24) |
| **Kode & algoritma** | `"Kode X. Judul"` (> 30 baris ke lampiran) | Potongan kode penting (`≤ 1 halaman`) dalam *listing* bernomor (Courier New/Consolas 10 pt); algoritma dalam kotak bernomor baris `01, 02, ...`. | Tabel 4.1 & Bag. 4.4.5 (hlm. 24–26) |
| **Lampiran** | `Lampiran A`, `Lampiran B` | `Lampiran 1`, `Lampiran 2` (angka Arab), diurutkan sesuai Bag. 4.8.4 & Tabel 4.2. | Bag. 4.8.1–4.8.4 (hlm. 28–32) |
| **Penulisan angka teks** | `1–10` ditulis huruf | **`1–9`** ditulis huruf dalam kalimat (kecuali satuan, data, persentase). | Bag. 4.5 (hlm. 26) |
| **Sistematika bab UP & TA** | 5 bab default (`Tinjauan Pustaka`, `Penutup`) | **UP:** Bab I–III (`1.1`–`1.6`, `BAB II LANDASAN TEORI`, `BAB III METODOLOGI`). **TA Jalur A:** Bagian awal (S-7.2–S-7.4, `F-07`, Abstrak EN & ID `≤ 250 kata`) + `BAB I`–`BAB V KESIMPULAN DAN SARAN`. | Bag. 4.1–4.2 (hlm. 22–23) |

## 2. Catatan Khusus Jalur & Status Penelitian

- Keputusan jalur TA (`Jalur A: Riset` vs `Jalur C: Publikasi`), dataset final, skema label, tiga nilai *random seed*, parameter SetFit & pseudo-labeling, serta uji signifikansi saat ini masih berstatus **`[PROVISIONAL]` / `[PERLU DIKONFIRMASI DOSEN]`** di repository.
- Skill dilarang mengubah status tersebut menjadi keputusan final sebelum ada konfirmasi eksplisit pada dokumen bimbingan atau dari pengguna.
