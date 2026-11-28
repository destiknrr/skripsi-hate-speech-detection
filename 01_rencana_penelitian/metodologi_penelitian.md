# Metodologi Penelitian

> Status: **DRAFT INTERNAL** — `[PERLU DIKONFIRMASI DOSEN]`

## 1. Jenis Penelitian

Penelitian direncanakan sebagai eksperimen kuantitatif komparatif. Perbandingan dilakukan terhadap tiga strategi pembelajaran, yaitu supervised learning dengan IndoBERT, few-shot learning dengan SetFit, dan semi-supervised learning dengan IndoBERT + pseudo-labeling. Seluruh strategi direncanakan menggunakan split data, preprocessing, dan metrik evaluasi yang sama. Penelitian ini belum dilaksanakan; seluruh prosedur di bawah adalah usulan metodologis.

## 2. Alur Penelitian

```text
Studi literatur
  → Penetapan definisi label & dataset final [PERLU DIKONFIRMASI]
  → Pemeriksaan lisensi, format label, duplikasi, & distribusi kelas
  → Preprocessing → deduplication → label harmonization → train/val/test split
  → Sampling proporsi label (5% / 10% / 20%) dengan stratified sampling
  → Training per strategi: IndoBERT | SetFit | IndoBERT + pseudo-labeling
  → Pengulangan pada tiga random seed [PERLU DIKONFIRMASI nilainya]
  → Evaluasi: Macro-F1 (utama), accuracy, precision, recall, confusion matrix
  → Ringkasan mean ± standard deviation & analisis komparatif
```

## 3. Dataset dan Preprocessing

- Kandidat dataset utama: IDHSD, HS-572, dan RE. Saifullah & Dreżewski (2026) menggunakan ketiga korpus ini dalam korpus gabungan biner; setelah penghapusan duplikat, korpus mereka berisi 14.184 sampel.
- Kandidat tambahan: IndoToxic2024 untuk pengujian eksternal jika lisensi, format label, dan karakteristik datanya sesuai. `[PERLU DIVERIFIKASI]`
- Dataset lain yang disebut dalam literatur: Pardede et al. (2026) menggunakan 13.169 tweet dengan 13 label (12 kategori HSAL + PS); Saifullah et al. (2024) menggunakan 13.169 komentar YouTube. Keduanya menjadi konteks, bukan pengganti keputusan dataset final.
- Skema label final untuk penelitian ini, apakah biner atau multilabel, masih `[PERLU DIKONFIRMASI DOSEN]`.
- Protokol teknis: [../05_dataset/README.md](../05_dataset/README.md) dan [../05_dataset/documentation/preprocessing.md](../05_dataset/documentation/preprocessing.md).
- Jangan mengunduh dataset sebelum lisensi dan kebijakan penyimpanan diverifikasi.

## 4. Strategi Pembelajaran

| Strategi | Model/library/anchor | Ringkasan | Status |
|---|---|---|---|
| Supervised | IndoBERT | Fine-tuning IndoBERT untuk klasifikasi teks menggunakan subset berlabel pada masing-masing proporsi. | PROVISIONAL |
| Few-shot | SetFit | Fine-tuning Sentence Transformer dengan pasangan teks berlabel secara kontrastif, lalu melatih classification head; tanpa prompt/verbalizer (Tunstall et al., 2022). | PROVISIONAL |
| Semi-supervised | IndoBERT + pseudo-labeling | Melatih teacher pada data berlabel, memprediksi data tidak berlabel, memilih pseudo-label yang memenuhi kriteria, lalu melatih ulang model. | PROVISIONAL |

Catatan acuan dari literatur:

- Pada SetFit, Tunstall et al. (2022) menggunakan _R_ = 20 pasangan per kelas dan classification head berupa logistic regression. Nilai _K_ sampel per kelas dan konfigurasi akhir untuk penelitian ini masih `[PERLU DIKONFIRMASI]`.
- Pada paper utama, controlled SSL menggunakan ambang awal 0,95, ambang minimum 0,85, penurunan 0,05 per iterasi, tiga iterasi, dan kuota seimbang HS:Non-HS (Saifullah & Dreżewski, 2026). Konfigurasi ini adalah acuan paper, bukan konfigurasi final penelitian ini; detail implementasi masih `[PERLU DIKONFIRMASI]`.
- Pemilihan pseudo-label juga perlu mempertimbangkan karakteristik data tidak berlabel dan strategi seleksi karena keduanya dapat memengaruhi hasil (Ludwig et al., 2024).

Detail pemodelan: [../06_pemodelan/README.md](../06_pemodelan/README.md).

## 5. Skenario Eksperimen

- Proporsi data berlabel: 5%, 10%, dan 20% dari subset latih; sisanya 95%, 90%, dan 80% diperlakukan sebagai data tidak berlabel untuk strategi semi-supervised. `[PERLU DIKONFIRMASI DOSEN]`
- Sampling berlabel direncanakan secara stratified untuk menjaga proporsi kelas, mengikuti prosedur Saifullah & Dreżewski (2026).
- Split train/validation/test dan preprocessing yang sama digunakan untuk semua strategi agar perbandingan adil.
- Random seed: tiga nilai seed. Nilai konkretnya belum ditetapkan. `[PERLU DIKONFIRMASI]`
- Paper utama menggunakan satu random seed 42 dan menyebutkan evaluasi multi-seed sebagai pekerjaan lanjutan (Saifullah & Dreżewski, 2026).
- Hyperparameter: `[PERLU DIKONFIRMASI]` — template di [../configs/README.md](../configs/README.md).

## 6. Protokol Evaluasi

- Metrik utama: Macro-F1. `[PERLU DIKONFIRMASI DOSEN]`
- Metrik pendukung: accuracy, precision, recall, dan confusion matrix. `[PROVISIONAL]`
- Ringkasan hasil: mean dan standard deviation Macro-F1 pada tiga random seed. `[PERLU DIKONFIRMASI]`
- Analisis tambahan: membandingkan perubahan performa saat proporsi label meningkat dari 5% ke 10% dan 20%. `[PROVISIONAL]`
- Uji signifikansi: `[PERLU DIKONFIRMASI DOSEN]`

## 7. Reproducibility

Lihat [README utama](../README.md#9-reproducibility) dan [experiment_summary](../06_pemodelan/06_experiment_results/experiment_summary/README.md). Konfigurasi final, versi library, nilai seed, dan skrip evaluasi perlu dicatat agar eksperimen dapat diulang.

## 8. Instrumen dan Etika

- Instrumen: kode, konfigurasi, dan dokumentasi dalam repository ini. `[PROVISIONAL]`
- Etika data dan anonimisasi: `[PERLU DIVERIFIKASI]`
- Lisensi dataset: `[PERLU DIVERIFIKASI]`
- Identitas pribadi dan data sensitif tidak boleh dicantumkan dalam artefak yang dipublikasikan.
