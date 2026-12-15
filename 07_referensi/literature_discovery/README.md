# Literature Discovery — Deteksi Ujaran Kebencian Bahasa Indonesia pada Kondisi Data Berlabel Terbatas

Direktori ini berisi hasil penelusuran, seleksi, verifikasi metadata, pemetaan matriks, serta analisis kesenjangan literatur untuk mendukung penyusunan Usulan Penelitian (*proposal skripsi*) deteksi ujaran kebencian Bahasa Indonesia dalam skenario *low-resource labeled data*.

> [!NOTE]
> Seluruh rancangan metode tugas akhir (perbandingan IndoBERT, SetFit, dan *pseudo-labeling* pada proporsi label 5%, 10%, dan 20%, metrik Macro-F1, serta multi-*seed*) masih berstatus `[PROVISIONAL]`. Basis literatur ini disusun secara objektif tanpa mengklaim atau menetapkan keputusan metodologi final sebelum pembimbingan.

## Ringkasan Proses Penelusuran

- **Tanggal Penelusuran:** 15 Desember 2026 (`2026-12-15`).
- **Paper Jangkar (*Primary Anchor*):** Shoffan Saifullah dan Rafał Dreżewski (2026), *"A Hybrid Feature-Enhanced IndoBERT Framework with Controlled Semi-Supervised Learning for Low-Resource Indonesian Hate Speech Detection"*, *Applied Sciences*, 16(13), 6478, DOI: `10.3390/app16136478`.
- **Sumber Penelusuran:**
  - Pemeriksaan *full-text* lokal terhadap 5 dokumen yang telah tersedia di `07_referensi/` (`paper_utama/` dan `paper_pendukung/`) serta daftar referensi *backward* (termasuk 93 referensi dari paper jangkar).
  - Penelusuran web terstruktur (*search grounding*) mencakup indeks dan penerbit: Google Scholar, Semantic Scholar, Crossref/DOI, OpenAlex/ACL Anthology, IEEE Xplore, SpringerLink, ScienceDirect, MDPI, PeerJ, AAAI/ICWSM, OpenReview/ICLR/NeurIPS, arXiv, DOAJ, portal resmi **SINTA Kemdiktisaintek**, dan **SCImago Journal & Country Rank (SJR)** untuk verifikasi indeks Scopus.
- **Total Kandidat (*Longlist*):** 40 paper terverifikasi dalam `literature_longlist.csv`.
- **Total Paper Lolos Seleksi (*Shortlist*):** 24 paper inti dalam `literature_matrix.md`.

## Kata Kunci Utama

1. `"Hybrid Feature-Enhanced IndoBERT" Saifullah Drezewski`
2. `"Indonesian hate speech detection" IndoBERT OR IndoBERTweet OR IndoRoBERTa`
3. `"SetFit" ("hate speech" OR "toxic" OR "offensive" OR "abusive")`
4. `"SetFit" ("Indonesian" OR "Bahasa Indonesia" OR "IndoBERT")`
5. `"SetFit" ("pseudo-labeling" OR "self-training" OR "semi-supervised")`
6. `"semi-supervised" "hate speech" ("pseudo-labeling" OR "self-training" OR "class imbalance")`
7. `"few-shot" "hate speech" (MAML OR meta-learning OR low-resource)`
8. `"fine-tuning BERT" stability "random seed" OR "Deep Dominance" OR "Macro F1"`

## Kriteria Inklusi dan Eksklusi

### Kriteria Inklusi
1. Artikel jurnal ilmiah, prosiding konferensi/lokakarya terkemuka (ACL, EMNLP, EACL, AACL, ICWSM, ICLR, NeurIPS, IEEE), atau pracetak resmi fundamental yang relevan secara metodologis dan dapat diverifikasi DOI/ID arXiv-nya.
2. Prioritas terbitan **2022–2026** (mencapai 29/40 paper atau 72,5% pada *longlist*, dan 17/24 paper atau 70,8% pada *shortlist*).
3. Paper sebelum tahun 2022 hanya diterima apabila berperan sebagai **Referensi Fundamental** (dataset baku IDHSD/RE-13169, arsitektur dasar IndoBERT/IndoBERTweet/SBERT, stabilitas *fine-tuning* BERT, signifikansi statistik multi-*seed*, atau formulasi Macro-F1) dan diberi label eksplisit.
4. Relevan dengan salah satu dari enam kelompok tematik (`A` Indonesian Hate Speech, `B` Supervised Learning/Transformers, `C` Few-Shot/SetFit, `D` Semi-Supervised/Pseudo-Labeling, `E` Low-Resource NLP, `F` Evaluation & Stability).

### Kriteria Eksklusi
1. Artikel blog, tulisan populer, skripsi/tesis repositori mahasiswa yang belum melalui penelaahan sejawat (*peer review*), serta sumber tanpa identitas publikasi yang jelas.
2. Referensi dengan DOI atau atribusi kepengarangan yang tidak konsisten (misalnya anomali hasil penelusuran DOI `10.63158/journalisi.v8i2.1587` yang tercatat atas nama penulis berbeda dari klaim kueri awal).
3. Duplikasi karya yang sama dari indeks berbeda.
4. Paper yang hanya memiliki kemiripan kata kunci permukaan tanpa kontribusi metodologis atau empiris pada klasifikasi teks/ujaran kebencian/evaluasi.

## Daftar Berkas pada Direktori Ini

| Berkas | Fungsi |
| :--- | :--- |
| [README.md](./README.md) | Ringkasan alur kerja, cakupan sumber, kriteria seleksi, dan panduan isi direktori. |
| [search_log.md](./search_log.md) | Log audit penelusuran lokal dan kueri web per kelompok beserta keputusan inklusi/eksklusi. |
| [literature_longlist.csv](./literature_longlist.csv) | Tabel lengkap 40 kandidat paper beserta 21 atribut wajib dan basis pemeriksaan (*full-text* vs abstrak/metadata). |
| [literature_matrix.md](./literature_matrix.md) | Matriks perbandingan 24 paper terpilih yang dikelompokkan ke dalam kategori A–F. |
| [research_gap_analysis.md](./research_gap_analysis.md) | Sintesis kritis persamaan, perbedaan, keterbatasan, temuan replikabilitas lokal, dan kandidat *research gap* berbasis bukti. |
| [verified_references.bib](./verified_references.bib) | Entri BibTeX terverifikasi untuk seluruh 40 paper dengan DOI/ID arXiv yang telah diperiksa. |
| [reading_priority.md](./reading_priority.md) | Peta urutan baca terstruktur (Paper Utama, Pendukung Metode, Dataset, dan Evaluasi). |
