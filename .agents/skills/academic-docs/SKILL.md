---
name: academic-docs
description: "Use when writing, formatting, or verifying Indonesian academic documents (.docx, Usulan Penelitian/proposal, laporan Tugas Akhir, artikel ilmiah VANIA) in this repository with verified citations (APA 7 for UP/TA, IEEE for journal articles), UNSIL Informatics guidelines, and formal EYD V/KBBI styling."
---

# Academic Docs (Konfigurasi Workspace UNSIL)

Skill ini digunakan saat menyusun, memformat, atau memverifikasi dokumen akademik dan ilmiah berbahasa Indonesia (`.docx`, Usulan Penelitian/proposal, laporan Tugas Akhir, maupun artikel ilmiah) pada repository `skripsi-hate-speech-detection`.

> **ATURAN WAJIB UTAMA (PEDOMAN PERTAMA):**
> Sebelum menyusun atau memverifikasi dokumen apa pun, **wajib baca dan patuhi**:
> 1. [00_pedoman/pedoman tugas akhir.pdf](../../../00_pedoman/pedoman%20tugas%20akhir.pdf) (`FT.IF-AKD-F.A.05.3`, Revisi 2026)
> 2. [00_pedoman/CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md](../../../00_pedoman/CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md)
> 3. [references/UNSIL_FORMAT_OVERRIDES.md](./references/UNSIL_FORMAT_OVERRIDES.md)
>
> Seluruh aturan bawaan (*fallback*) di dalam skill ini hanya berlaku untuk bagian yang tidak diatur di dalam pedoman resmi Universitas Siliwangi. Jika terdapat perbedaan, **pedoman resmi wajib didahulukan dan menimpa seluruh aturan default**.

---

## Pemetaan Direktori Repository (Wajib Dipatuhi)

Jangan membuat folder duplikat seperti `referensi/` atau `diagram/` di root workspace, dan jangan mengubah struktur utama `00_`–`08_`:

| Keperluan | Lokasi Resmi di Repository |
|---|---|
| Pedoman resmi & checklist | `00_pedoman/` (`pedoman tugas akhir.pdf`, `CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md`) |
| Bahan rencana & metodologi | `01_rencana_penelitian/`, `02_matriks_literatur/`, `05_dataset/documentation/`, `configs/` |
| Referensi, BibTeX, & naskah paper | `07_referensi/` (`daftar_referensi.md`, `daftar_pustaka.bib`, `paper_utama/`, `paper_metode/`, `paper_pendukung/`) |
| Draft naskah proposal (UP) | `03_draft_ta/proposal/` |
| Draft naskah laporan TA (Bab I–V) | `03_draft_ta/skripsi/` |
| Arsip versi/revisi naskah | `03_draft_ta/arsip_revisi/` |
| Sumber & hasil render diagram/grafik | `08_output/diagram/` (`src/`, `.build/`, `png/`, `build.sh`) |
| Hasil ekspor `.docx` | `08_output/docx/` |
| Hasil ekspor `.pdf` | `08_output/pdf/` |
| Hasil eksperimen aktual | `06_pemodelan/06_experiment_results/` (dan `06_pemodelan/01_reference_implementation/` khusus baseline paper utama) |

---

## Aturan Prioritas (Berlaku untuk Semua Bagian)

1. **Dahulukan Pedoman Resmi UNSIL:** Ikuti format halaman, sistematika bab, gaya sitasi (`APA 7` untuk UP/Laporan TA; `IEEE` untuk Artikel VANIA), batas rujukan, dan ketentuan AI generatif (`F-07`) pada `00_pedoman/CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md`.
2. **Dilarang Mengarang & Menjaga Status Provisional:**
   - Dilarang mengarang referensi, kutipan, DOI, angka metrik, jumlah data, hasil eksperimen, langkah kerja, versi software, nama pembimbing/pejabat, atau isi screenshot.
   - Seluruh bagian penelitian yang di repository masih bertanda **`[PROVISIONAL]`**, **`[BELUM DIISI]`**, **`[PERLU DIVERIFIKASI]`**, **`[PERLU DIKONFIRMASI DOSEN]`**, atau **`[HIPOTESIS]`** **wajib dipertahankan status tentatifnya**. Dilarang menyulap rancangan atau baseline paper rujukan menjadi klaim hasil penelitian sendiri.
   - Jika bahan belum tersedia, gunakan placeholder resmi yang dicetak **BOLD**: `[REF: ...]`, `[KUTIPAN: ...]`, `[DATA: ...]`, atau pertahankan penanda `[PROVISIONAL]` / `[PERLU DIKONFIRMASI DOSEN]` bila berasal dari dokumen perencanaan.
3. **Identitas Penulis (Privasi Repository Publik):**
   - Pada seluruh file konfigurasi, template, dan draft yang disimpan di repository publik, **gunakan placeholder** (`[NAMA LENGKAP MAHASISWA]`, `[NPM]`, `[TAHUN]`). Jangan melakukan *hardcode* nama penulis mana pun.
   - Nama dan NPM lengkap hanya boleh diisikan saat men-generate dokumen ekspor lokal (`.docx` / `.pdf` untuk bimbingan/sidang) atas permintaan eksplisit pengguna.
4. **Monochrome & Okabe-Ito:** Teks, heading, hyperlink, dan tabel memakai hitam, putih, atau abu-abu. Diagram dan grafik ilmiah memakai palet warna Okabe-Ito dan harus tetap terbedakan saat dicetak hitam-putih. Foto atau screenshot asli dari pengguna disisipkan apa adanya dengan warna aslinya.
5. **Tanpa Em Dash (`—`) dan En Dash (`–`):** Dilarang memakai karakter `—` dan `–` di dokumen hasil generate (termasuk judul, keterangan gambar, tabel, header, dan footer). Gunakan koma, titik dua, tanda kurung, kata `"sampai"`, `"s.d."`, atau tanda hubung biasa `-`.
6. **Font:** File `.docx` memakai **Times New Roman** (12 pt isi; 10 pt catatan kaki, tabel padat, dan sumber; **Courier New** atau **Consolas** 10 pt untuk kode program). Diagram TikZ memakai font default LaTeX (Computer Modern).

---

## Kebutuhan Dokumen & Penentuan Otomatis

Ambil konteks dokumen dari pesan pengguna dan berkas di `01_rencana_penelitian/`, `02_matriks_literatur/`, `05_dataset/`, `06_pemodelan/`, dan `07_referensi/`:

- **Jenis dokumen:** Usulan Penelitian (UP), Laporan Tugas Akhir (Jalur A: Riset — `[PROVISIONAL]`), Artikel Ilmiah (Jurnal VANIA), atau dokumen teknis pendukung.
- **Judul:** Ambil dari pengguna atau tandai `[PROVISIONAL]` bila mengacu pada judul sementara di `01_rencana_penelitian/`.
- **Spasi isi:** **2 spasi** untuk UP dan Laporan TA (Tabel 4.1 Pedoman UNSIL); **1 spasi** untuk abstrak, kutipan langsung > 5 baris, isi tabel, judul tabel/gambar > 1 baris, dan Daftar Pustaka (1 baris kosong antarentri); **1 spasi** dua kolom 10 pt untuk Artikel VANIA.
- **Gaya sitasi:** **APA edisi ke-7** untuk UP dan Laporan TA (`(Penulis, Tahun)`, `dkk.` untuk ≥ 3 pengarang); **IEEE** untuk Artikel Ilmiah VANIA.
- **Struktur bab:**
  - UP: Bagian Awal (`S-7.1`, lembar persetujuan, daftar isi/tabel/gambar) + `BAB I PENDAHULUAN` (`1.1`–`1.6`) + `BAB II LANDASAN TEORI` (penelitian terkait ≥ 15 rujukan + tabel *state of the art* + dasar teori) + `BAB III METODOLOGI` + Daftar Pustaka + Lampiran (`F-05` wajib).
  - Laporan TA Jalur A: Bagian Awal (8 komponen urut Bag. 4.2.1, termasuk `F-07` & abstrak EN/ID `≤ 250 kata`) + `BAB I`–`BAB V KESIMPULAN DAN SARAN` + Daftar Pustaka (≥ 25 rujukan jurnal bereputasi) + Lampiran berurutan (Bag. 4.8.4).

---

## Langkah Kerja (Wajib Urut)

### 0. Persiapan
- Baca [00_pedoman/CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md](../../../00_pedoman/CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md) dan pastikan aturan UNSIL diterapkan.
- Periksa ketersediaan tool di lingkungan kerja saat ini:
  - Untuk `.docx`: gunakan library `docx` (npm) atau `python-docx` (Python) bila tersedia, dengan mematuhi seluruh aturan di skill ini dan Pedoman UNSIL.
  - Untuk diagram: cek `pdflatex` (`tikz.sty`, `pgfplots.sty`, `standalone.cls`), `pdftoppm`, `dot`, serta `matplotlib` (Python). Jika `pdflatex` atau paket TeX belum terpasang, **dilarang** memasang paket sistem tanpa persetujuan pengguna; gunakan cadangan `matplotlib` / Graphviz dan laporkan di pesan akhir.
  - Untuk verifikasi visual `.docx`: cek `soffice` (LibreOffice) dan `pdftoppm`. Jika belum tersedia di mesin lokal, laporkan jujur di pesan akhir bahwa pratinjau halaman PNG tidak dapat dijalankan otomatis.

### 1. Tulis Isi Dokumen
- Baca seluruh bahan relevan terlebih dahulu (`01_rencana_penelitian/`, `02_matriks_literatur/`, `05_dataset/documentation/`, `06_pemodelan/06_experiment_results/`, `07_referensi/`).
- Tiap bagian harus bersumber langsung dari bahan repository. Jika bahan belum tersedia atau masih provisional (misalnya hasil eksperimen di `06_pemodelan/` yang belum dijalankan), jangan mengarang isi; tulis ruang lingkup rencana sesuai statusnya atau gunakan placeholder resmi.
- Simpan draft Markdown per tahap di `03_draft_ta/proposal/` (untuk UP) atau `03_draft_ta/skripsi/` (untuk Laporan TA), dan simpan versi sebelumnya di `03_draft_ta/arsip_revisi/` bila merevisi.

### 2. Verifikasi dan Pengelolaan Referensi di `07_referensi/`
- Gunakan `07_referensi/` sebagai lokasi referensi resmi (jangan membuat `referensi/` baru di root).
- Prioritaskan paper yang sudah ada di `07_referensi/paper_utama/`, `07_referensi/paper_metode/`, dan `07_referensi/paper_pendukung/`.
- Jika perlu menambah rujukan untuk memenuhi batas pedoman (≥ 15 untuk UP, ≥ 25 untuk TA/VANIA):
  - Cari hanya dari sumber akses terbuka sah (arXiv, PubMed Central, DOAJ, jurnal open access, repositori institusi, tautan PDF resmi penulis). Dilarang melewati *paywall*.
  - Verifikasi metadata (penulis, tahun, judul, jurnal/prosiding, DOI/URL) dari halaman sumber asli, bukan dari ingatan.
  - Simpan catatan entri di `07_referensi/daftar_referensi.md` dan `07_referensi/daftar_pustaka.bib`. Nama file PDF mengikuti pola `07_referensi/README.md` (`penulis_tahun_kata_kunci.pdf`).
  - Sitasi hanya boleh memuat klaim yang benar-benar terbaca pada naskah sumber. Jika sumber berbayar/gagal diunduh dan klaim tidak terbaca, pakai placeholder **`[KUTIPAN: ...]`**.

### 3. Render Diagram & Grafik ke `08_output/diagram/`
- Simpan seluruh aset diagram di `08_output/diagram/`:
  - `08_output/diagram/src/palette.tex` (palet warna Okabe-Ito: biru `#0072B2`, oranye `#E69F00`, hijau `#009E73`, merah-oranye `#D55E00`, ungu `#CC79A7`, biru langit `#56B4E9`, hitam, abu-abu)
  - `08_output/diagram/src/NN-nama-diagram.tex` (`\documentclass[border=10pt]{standalone}`, Computer Modern, `\pgfplotsset{compat=newest}`)
  - `08_output/diagram/build.sh` (kompilasi ke `08_output/diagram/.build/` lalu konversi ke `08_output/diagram/png/` via `pdftoppm -png -r 300 -singlefile`, latar putih)
  - `08_output/diagram/png/NN-nama-diagram.png`
- Grafik data hanya boleh memakai data terverifikasi dari `05_dataset/` atau `06_pemodelan/`. Jika belum ada data eksperimen, jangan membuat grafik hasil fiktif.
- Jika `pdflatex`/`pdftoppm` belum tersedia, gunakan `matplotlib` (dengan font serif, palet Okabe-Ito, 300 dpi, latar putih, terbedakan saat hitam-putih) dan simpan PNG ke `08_output/diagram/png/`.

### 4. Susun & Ekspor Dokumen ke `08_output/docx/` dan `08_output/pdf/`
- Terapkan seluruh aturan format UNSIL pada `00_pedoman/CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md`:
  - Margin A4: kiri 4 cm, atas 4 cm, kanan 3 cm, bawah 3 cm (lebar area teks 14 cm).
  - Spasi isi **2**, indentasi paragraf pertama **1,27 cm**, perataan *justify*.
  - Heading bab: `BAB I PENDAHULUAN` (14 pt bold kapital rata tengah, halaman baru); subbab `1.1`, `1.1.1`, `a.`, `1)`, `a)` memakai style Heading/multilevel list Word asli dengan *hanging indent* yang rapi. Hindari *bullet* pada isi laporan.
  - Penomoran halaman: awal `i, ii, iii` (bawah tengah); inti `I-1, I-2, ...` (kanan atas, awal bab di bawah tengah); Daftar Pustaka `1, 2, 3`; Lampiran `L1-1, L1-2, ...` (kanan atas) dengan label `Lampiran 1` di kiri atas.
  - Nomor & judul objek berbasis bab: `Tabel 3.1 Judul tabel` (di atas, rata tengah, bold, tanpa titik akhir, sambungan `(lanjutan)`), `Gambar 3.2 Judul gambar` (di bawah, rata tengah, bold, tanpa titik akhir, *keep with next*), persamaan `(3.2)` dengan OMML dirujuk `"Persamaan 3.2"`.
  - Logo Universitas Siliwangi (± 4×4 cm pada sampul S-7.1/S-7.2) hanya disisipkan jika file logo resmi tersedia dari pengguna; dilarang menggambar logo sendiri.
- Simpan file `.docx` akhir di `08_output/docx/` dan hasil ekspor `.pdf` di `08_output/pdf/`.

### 5. Foto dan Screenshot Asli
- Jangan pernah mengarang atau menggambar ulang screenshot sistem/terminal.
- Jika belum ada foto/screenshot asli dari pengguna, sisipkan kotak bingkai abu terang `#f2f2f2` dengan border hitam tipis berisi deskripsi spesifik dan keterangan `Gambar X.Y ...` agar pengguna tinggal menggantinya.
- Jika screenshot/foto asli diberikan pengguna, sisipkan apa adanya dengan warna asli (tanpa *grayscale*), rasio aspek terjaga, batas lebar 14 cm dan tinggi 18 cm.

### 6. Verifikasi Hasil (Wajib Sebelum Diserahkan)
- Periksa seluruh butir pada `00_pedoman/CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md`, termasuk:
  - Tidak ada kode mentah LaTeX/TikZ tertinggal; semua gambar terbaca dan beresolusi 300 dpi.
  - Font Times New Roman di seluruh isi, tabel, header, footer, nomor halaman (kecuali kode program Courier New/Consolas 10 pt).
  - Tidak ada karakter `—` atau `–` pada teks yang dihasilkan.
  - Istilah asing yang belum diserap ke KBBI dicetak *miring* di setiap kemunculannya.
  - Angka `1–9` dalam kalimat ditulis huruf (kecuali satuan, data, persentase); desimal memakai koma (`3,5`) dan ribuan memakai titik (`12.500`) di teks.
  - Seluruh sitasi APA 7 di teks cocok 1-ke-1 dengan Daftar Pustaka (atau IEEE jika menyusun Artikel VANIA).
  - Tidak ada placeholder non-resmi (`TBD`, `"silakan isi"`), komentar revisi, atau identitas salah/karangan.
  - Jika `soffice` dan `pdftoppm` tersedia, konversi `.docx` ke PDF lalu PNG (80–100 dpi) dan periksa visual tiap halaman. Jika tidak tersedia, laporkan secara eksplisit pada pesan akhir.

---

## Format Pesan Penutup Saat Menjalankan Skill

Saat menyerahkan hasil dokumen akademik kepada pengguna, laporkan secara ringkas:
1. Path file `.docx` / `.pdf` / sumber diagram di `08_output/` dan draft Markdown di `03_draft_ta/`.
2. Daftar diagram/grafik yang terpasang dan sumber datanya.
3. Status referensi di `07_referensi/` (terpenuhi atau kurang dari batas minimal 15/25 rujukan UNSIL).
4. Daftar butir yang masih `[PROVISIONAL]` atau placeholder (`[REF]`, `[KUTIPAN]`, `[DATA]`, kotak screenshot).
5. Hasil verifikasi checklist pedoman UNSIL beserta keterbatasan pemeriksaan lokal (misalnya bila `soffice`/`pdflatex`/`pdftoppm` belum terpasang).
