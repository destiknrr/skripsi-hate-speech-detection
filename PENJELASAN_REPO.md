# Penjelasan Dataset dan Source Code Repository Skripsi

Dokumen ini dibuat sebagai file **baru**. Tidak ada file existing yang diubah, dihapus, atau di-commit saat penyusunannya. Seluruh angka di bawah berasal dari pembacaan lokal dan komputasi statistik tanpa menampilkan teks tweet/komentar mentah.

**Notasi baris:** untuk file `.md`, `.yaml`, `.py`, dan `.csv`, nomor baris mengacu ke baris file tersebut. Untuk `.ipynb`, nomor baris mengacu ke baris dalam `source` cell kode (`src_line`), bukan baris JSON notebook; cell ditandai sebagai `cell[0]`, `cell[1]`, dst.

---

## 1. Ringkasan eksekutif

1. Repository memuat tiga sumber data utama: IDHSD 713 tweet, HS-572 572 komentar Instagram, dan `re_dataset.csv` 13.169 tweet multi-label; semuanya dipetakan ke label biner `0 = Non-HS`, `1 = HS` untuk pipeline paper.
2. Gabungan tiga sumber menghasilkan 14.454 baris sebelum deduplikasi dan 14.184 baris setelah deduplikasi teks mentah, sama dengan angka yang dilaporkan paper utama (`07_referensi/paper_utama/paper rujukan.md:339`).
3. Setelah normalisasi teks, masih ditemukan 107 baris duplikat `clean_text`; 38 grup duplikat bersentuhan lintas split dengan total 90 baris, sehingga masih ada risiko leakage jika split dibuat sebelum deduplikasi teks ternormalisasi.
4. Source code paper berupa 4 notebook utama, 11 notebook baseline, satu config YAML, serta utilitas evaluasi di `src/evaluation/`; notebook menyimpan hampir seluruh logika preprocessing dan training secara duplikatif.
5. Notebook 01 adalah pipeline lengkap: load data, bersihkan teks, split 80/10/10, sampel 5%/10%/20% label dari train, baseline klasik, IndoBERT/XLM-R, pseudo-labeling kesepakatan dua model, metrik, plot, dan error analysis.
6. Notebook 02-04 bertahap menambah fitur hibrida: TF-IDF + weighted sampler, lalu handcrafted features, lalu handcrafted yang diperluas plus TF-IDF–SVD.
7. Terdapat ketidaksesuaian parameter antara `configs/default.yaml`, notebook, dan paper: epochs, ukuran TF-IDF, dimensi SVD, jumlah fitur handcrafted, dimensi proyeksi, dan threshold SSL tidak identik.
8. Semua notebook dan config memakai seed 42, sementara dokumen perencanaan skripsi masih merencanakan tiga seed yang nilainya belum ditetapkan.
9. Kode tidak menyediakan implementasi SetFit; `requirements.txt` juga tidak memuat `setfit`, sehingga strategi few-shot yang direncanakan harus ditulis sendiri atau dengan library tambahan setelah disetujui.
10. File dataset lokal tidak boleh dibagikan atau dikirim ke layanan eksternal; khususnya `src/evaluation/llm_eval.py` mengirim teks ke OpenAI berbayar dan tidak boleh dijalankan dalam batasan tugas ini.

---

## 2. Penjelasan dataset

### 2.1 Tabel ringkas file data

| File | Format / kolom utama | Baris data | Label / nilai | Catatan singkat |
|---|---|---:|---|---|
| `05_dataset/original/id-hsd-riomulia-master/IDHSD_RIO_unbalanced_713_2017.txt` | TSV/teks tab, header `Label`, `Tweet` | 713 | `Non_HS`, `HS` | Dataset tweet Bahasa Indonesia Alfina et al. (2017). |
| `05_dataset/original/dataset-hate-speech-instagram-master/572-hate-speech-dataset.csv` | CSV, `comment_text`, `class` | 572 | `HS`, `Not_HS` | Komentar Instagram; README hanya 3 baris, lisensi perlu verifikasi. |
| `05_dataset/original/id-multi-label-hate-speech-and-abusive-language-detection-master/re_dataset.csv` | CSV, `Tweet` + 12 kolom label biner | 13.169 | `0`/`1` pada tiap label | SumberHS biner diambil dari kolom `HS`; label lain tetap ada untuk analisis multi-label. |
| `05_dataset/original/id-multi-label-hate-speech-and-abusive-language-detection-master/new_kamusalay.csv` | CSV, 2 kolom: slang/typo → formal | 15.167 pasangan tanpa header | bukan label | Kamus normalisasi; kode `header="infer"` memuat 15.166 pasangan. |
| `05_dataset/original/id-multi-label-hate-speech-and-abusive-language-detection-master/abusive.csv` | CSV, 1 kolom leksikon | 125 entri setelah header | bukan label | Dipakai sebagai fitur `abusive_count`, bukan sebagai label. |
| `citation.bib`, tiga PDF, dan README di folder RE | BibTeX/PDF/Markdown | bukan data training | — | Sumber definisi label, prosedur annotation, dan sitasi Ibrohim & Budi (2019). |

Dataset `.csv`/`.txt` memang sengaja diabaikan Git: `05_dataset/**/*.csv` di `.gitignore:36`, `05_dataset/**/*.txt` di `.gitignore:43`, dan pola lainnya di `.gitignore:35-58`.

### 2.2 Detail per file

#### 2.2.1 IDHSD 713

- Path: `05_dataset/original/id-hsd-riomulia-master/IDHSD_RIO_unbalanced_713_2017.txt`.
- Format: dua kolom dipisah tab. Kode membaca dengan `sep="\t"` di notebook 01 `cell[0] src_line 129-135`; pembacaan dengan comma salah dan memicu `ParserError`, sehingga separator harus eksplisit.
- Kolom: `Label` dan `Tweet`; setelah rename menjadi `raw_label`, `text`, lalu `label`, `source`.
- Makna label: `Non_HS` = bukan ujaran kebencian, `HS` = ujaran kebencian (`05_dataset/original/id-hsd-riomulia-master/README.md:4-7`).
- Distribusi: `Non_HS` 453 (63,45%), `HS` 260 (36,41%); total 713 setelah header (`README.md:9-13`).
- Kualitas lokal: missing 0; duplikat baris 10; duplikat teks 10; panjang teks dalam kata mean 14,21, min 3, max 30, median 14.
- Lisensi/ketentuan: README menyatakan boleh dipakai gratis dan wajib sitasi, tetapi melarang membuat salinan dan membagikannya secara publik tanpa izin (`README.md:19-21`). File `LICENSE` berisi GNU GPL v3 (`05_dataset/original/id-hsd-riomulia-master/LICENSE:1-4`). Hubungan antara dua pernyataan ini **perlu verifikasi**.

#### 2.2.2 HS-572

- Path: `05_dataset/original/dataset-hate-speech-instagram-master/572-hate-speech-dataset.csv`.
- Format: CSV comma-separated, encoding terdeteksi UTF-8.
- Kolom: `comment_text` (teks komentar) dan `class` (label).
- Label: `HS` dan `Not_HS`; kode menormalkan keduanya ke `1` dan `0` melalui `normalize_binary_label` (`notebooks/main/01...ipynb cell[0] src_line 102-116`, `138-154`).
- Distribusi: `HS` 286 (50,00%), `Not_HS` 286 (50,00%).
- Kualitas lokal: missing 0 pada kedua kolom; duplikat baris 2; duplikat teks 2; panjang teks mean 14,79, min 1, max 55, median 11.
- Sumber: README hanya menyebutkan dataset ini dipakai dalam studi “Hate Speech Detection on Indonesian Instagram Comments using FastText Approach” (`05_dataset/original/dataset-hate-speech-instagram-master/README.md:1-3`).
- Lisensi: tidak ditemukan di folder lokal; **perlu verifikasi**.

#### 2.2.3 RE / multi-label

- Path: `05_dataset/original/id-multi-label-hate-speech-and-abusive-language-detection-master/re_dataset.csv`.
- Format: CSV comma-separated, encoding terdeteksi `cp1252`.
- Kolom teks: `Tweet`. Kolom label: `HS`, `Abusive`, `HS_Individual`, `HS_Group`, `HS_Religion`, `HS_Race`, `HS_Physical`, `HS_Gender`, `HS_Other`, `HS_Weak`, `HS_Moderate`, `HS_Strong`.
- Nilai: `1` = yes (tweet termasuk label), `0` = no (`README.md:18`).
- Definisi label mengikuti README folder tersebut (`:4-16`). Terdapat kemungkinan typo di README baris 13: `HS_Gender` ditulis ulang untuk “invective/slander”, tetapi kolom aktual di CSV adalah `HS_Other`.
- Karena Twitter/X melarang hydrated tweet, username dan URL sudah diganti menjadi `USER` dan `URL` (`README.md:20`).
- Kualitas lokal: missing 0 di semua kolom; duplikat baris 125; duplikat teks 146; panjang tweet mean 17,28, min 1, max 52, median 15.
- Lisensi: README menyatakan CC BY-NC-SA 4.0 (`README.md:37-38`) dan sitasi wajib Ibrohim & Budi (2019) (`:32-35`, `citation.bib:1-13`). Ini berarti penggunaan non-komercial dan share-alike perlu diperhatikan.

Distribusi lengkap 12 label biner pada 13.169 baris:

| Label | `1` | `1` (%) | `0` | `0` (%) |
|---|---:|---:|---:|---:|
| `HS` | 5.561 | 42,23% | 7.608 | 57,77% |
| `Abusive` | 5.043 | 38,29% | 8.126 | 61,71% |
| `HS_Individual` | 3.575 | 27,15% | 9.594 | 72,85% |
| `HS_Group` | 1.986 | 15,08% | 11.183 | 84,92% |
| `HS_Religion` | 793 | 6,02% | 12.376 | 93,98% |
| `HS_Race` | 566 | 4,30% | 12.603 | 95,70% |
| `HS_Physical` | 323 | 2,45% | 12.846 | 97,55% |
| `HS_Gender` | 306 | 2,32% | 12.863 | 97,68% |
| `HS_Other` | 3.740 | 28,40% | 9.429 | 71,60% |
| `HS_Weak` | 3.383 | 25,69% | 9.786 | 74,31% |
| `HS_Moderate` | 1.705 | 12,95% | 11.464 | 87,05% |
| `HS_Strong` | 473 | 3,59% | 12.696 | 96,41% |

#### 2.2.4 Kamus dan leksikon

- `new_kamusalay.csv`: 15.167 pasangan slang/typo → formal, dua kolom, missing 0, duplikat kunci 0, duplikat nilai formal 6.528. Baris pertama bukan header, tetapi `safe_read_csv(..., header="infer")` di notebook 01 `cell[0] src_line 91-99` memakannya sebagai header, sehingga kamus yang termuat hanya 15.166 entri. Hal ini perlu verifikasi/diperbaiki jika jumlah mapping penting.
- `abusive.csv`: 1 kolom leksikon, 125 entri setelah header, missing 0, duplikat 0. Di notebook 01 dipakai untuk menghitung `abusive_count` (`cell[0] src_line 270`, `285-287`); di notebook 03/04 dipakai dalam fitur handcrafted.
- Keduanya berasal dari repo RE yang sama; README menyatakan sumber daya tambahan dapat dipakai gratis dengan sitasi (`README.md:22-27`, `:32-38`), tetapi lisensi file-level terpisah tidak ditemukan.

### 2.3 Dataset gabungan seperti paper

Pipeline gabungan di notebook 01:

1. Baca tiga dataset dan kamus/leksikon (`cell[0] src_line 268-274`).
2. Harmonisasi label menjadi `0`/`1` (`102-116`, `129-182`).
3. Gabungkan, trim teks, buang teks kosong, deduplikasi **teks mentah** dengan `drop_duplicates(subset=["text"])` (`185-190`).
4. Bersihkan teks: lowercase, hapus `\\n`, normalisasi `\\/`, reduksi karakter berulang, hapus URL/mention, pisahkan hashtag, hapus non-alfanumerik, rapikan spasi (`228-251`).
5. Normalisasi slang via kamus dan filter `clean_text` dengan panjang > 2 karakter (`254-265`, `282-283`).
6. Tambah fitur `abusive_count`, `length_words`, `length_chars` (`285-290`).

Statistik yang terverifikasi:

| Tahap | Jumlah | Komposisi | Label |
|---|---:|---|---|
| Sebelum dedup | 14.454 | IDHSD 713 + HS_572 572 + RE 13.169 | — |
| Setelah dedup teks mentah | 14.184 | `RE_13169` 12.911, `IDHSD_713` 703, `HS_572` 570 | `0` 8.251 (58,17%), `1` 5.933 (41,83%) |
| Setelah `clean_text` dan filter panjang > 2 | 14.184 | sama | sama |

Split dengan seed 42 dan stratifikasi label (`cell[0] src_line 302-317`):

| Split | Baris | `0` | `1` | `RE_13169` | `IDHSD_713` | `HS_572` |
|---|---:|---:|---:|---:|---:|---:|
| Train akhir | 10.212 | 5.941 | 4.271 | 9.263 | 526 | 423 |
| Validation | 1.135 | 660 | 475 | 1.037 | 59 | 39 |
| Test | 2.837 | 1.650 | 1.187 | 2.611 | 118 | 108 |

Deduplikasi tambahan setelah normalisasi:

- 91 grup duplikat `clean_text`, dengan 107 baris berlebih dan 198 baris total dalam grup duplikat.
- 38 grup duplikat memiliki anggota di lebih dari satu split, melibatkan 90 baris.
- Artinya, dedup hanya dilakukan pada teks mentah **sebelum** normalisasi dan **sebelum** split, sehingga normalisasi slang/regex dapat menciptakan duplikat baru yang tidak tersaring.

---

## 3. Penjelasan source code

### 3.1 Struktur direktori

Path akar source code: `06_pemodelan/01_reference_implementation/paper_utama_saifullah_2026/`.

```text
configs/default.yaml
notebooks/main/01_data_preparation_and_main_pipeline.ipynb
notebooks/main/02_hybrid_feature_experiments.ipynb
notebooks/main/03_hybrid_indobert_experiment.ipynb
notebooks/main/04_extended_hybrid_experiment.ipynb
notebooks/baselines/                 (11 notebook baseline)
scripts/04_run_llm_eval.py
src/evaluation/metrics.py
src/evaluation/llm_eval.py
results/tables/                      (3 CSV hasil/template)
README.md, requirements.txt, LICENSE, GENERATIVE_AI_DECLARATION.md
```

README paket menyatakan struktur ini di `06_pemodelan/01_reference_implementation/paper_utama_saifullah_2026/README.md:20-33` dan daftar file raw yang diharapkan di `:35-47`. Lisensi kode paket adalah MIT (`LICENSE:1-5`), berbeda dari lisensi dataset.

### 3.2 Peta fungsi/kelas per notebook

#### Notebook 01 — pipeline utama

File: `notebooks/main/01_data_preparation_and_main_pipeline.ipynb`, 2 cell, hampir seluruh kode ada di `cell[0]`.

| Baris | Fungsi/kelas | Peran |
|---:|---|---|
| 91 | `safe_read_csv` | Mencoba UTF-8, UTF-8-SIG, latin1, cp1252. |
| 102 | `normalize_binary_label` | Memetakan label ke `0`/`1`; fallback `NaN`. |
| 119 | `print_dataset_summary` | Ringkasan shape, kolom, distribusi label. |
| 129 | `load_idhsd_dataset` | Load TSV IDHSD, tambah `source = IDHSD_713`. |
| 138 | `load_572_dataset` | Deteksi kolom teks/label, `source = HS_572`. |
| 157 | `load_re_dataset` | Ambil `Tweet` + `HS`, `source = RE_13169`. |
| 185 | `merge_datasets` | Gabung dan dedup teks mentah. |
| 204 | `load_kamusalay_dict` | Kamus slang → formal. |
| 219 | `load_abusive_lexicon` | Leksikon abusive. |
| 228 | `reduce_repeated_chars` | Reduksi karakter berulang. |
| 232 | `split_hashtag` | Pisahkan token hashtag. |
| 237 | `basic_clean_text` | Lowercase, regex cleanup, whitespace. |
| 254 | `slang_normalize` | Token-wise mapping kamus. |
| 260 | `preprocess_text` | `basic_clean_text` + slang normalization. |
| 268 | `prepare_full_dataset` | Orkestrasi load, merge, clean, fitur turunan. |
| 302 | `make_train_val_test_split` | Stratified 80/10/10 dengan seed 42. |
| 320 | `make_low_label_split` | Sampel 5/10/20% berlabel dari train. |
| 330 | `oversample_minority_df` | Oversampling minoritas pada train berlabel. |
| 350 | `TfidfFusionClassifier` | Word+char TF-IDF → LinearSVC/LogReg/NB + threshold. |
| 439 | `build_classical_models` | Bangun model `fusion_svm`, `fusion_logreg`, `fusion_nb`. |
| 451 | `evaluate_predictions` | Accuracy, macro F1/P/R, ROC-AUC opsional. |
| 471 | `print_evaluation` | `classification_report` + confusion matrix. |
| 480 | `tune_threshold_from_probs` | Grid threshold 0,20–0,80 langkah 0,02. |
| 504 | `run_classical_baselines` | Training klasik + ensemble rata-rata probabilitas. |
| 573 | `TextDataset` | Dataset PyTorch untuk tokenizer. |
| 595 | `WeightedTrainer` | Trainer HF dengan weighted cross-entropy. |
| 615 | `compute_metrics_for_trainer` | Metrik HF eval. |
| 629 | `get_class_weights` | Bobot kelas `total/(n_classes*count)`. |
| 641 | `run_transformer_model` | Fine-tuning IndoBERT/XLM-R + threshold tuning. |
| 734 | `predict_transformer_probs` | Probabilitas untuk data unlabeled. |
| 742 | `agreement_pseudo_label` | Pseudo-label jika dua model setuju dan yakin. |
| 780 | `run_ssl_transformer_round` | Satu putaran SSL dua model. |
| 865 | `export_error_analysis` | Excel FP/FN ke `OUTPUT_DIR`. |
| 885-1010 | `plot_*` | Grafik label, sumber, perbandingan, threshold, learning curve, CM, ROC. |
| 1017 | `run_full_paper_pipeline` | Entry point seluruh pipeline. |

#### Notebook 02 — hybrid feature experiments

File: `notebooks/main/02_hybrid_feature_experiments.ipynb`, 3 cell; kode utama di `cell[1]`.

Fungsi utama: `set_seed` (70), loader/preprocessor (83-265), `TfidfFusionClassifier` (316), metrik/threshold (384-414), `TokenizedTextDataset` (416), `build_weighted_sampler` (434), `get_class_weights` (444), `WeightedTrainer` dengan `get_train_dataloader` (458-489), `run_transformer_model_improved` (507), `predict_transformer_probs` (618), `select_balanced_pseudo_labels` (623), `run_ssl_transformer_round_improved` (671), `run_full_fixed_pipeline` (765).

Perubahan penting dibanding 01: trainer memakai weighted sampler, pseudo-label selection dibatasi per kelas dan per putaran, serta SSL berjalan 2 putaran dengan threshold adaptif `0,92 → 0,70`.

#### Notebook 03 — hybrid IndoBERT

File: `notebooks/main/03_hybrid_indobert_experiment.ipynb`, 1 cell.

Fungsi utama: `set_seed` (66), loader/preprocessor (79-253), fitur handcrafted `uppercase_ratio`, `repeated_char_count`, `laughter_count`, `build_handcrafted_features` (256-286), `prepare_full_dataset` (292), split (314, 331), `HybridDataset` (344), `HybridCollator` (364), `build_weighted_sampler` (386), `get_class_weights` (396), `HybridIndoBERTClassifier` (410), `WeightedHybridTrainer` (476), metrik/threshold (525-554), `build_scaled_features` (557), `run_hybrid_indobert_model` (575), `predict_hybrid_probs` (699), `select_balanced_pseudo_labels` (704), `run_hybrid_ssl` (742), `run_hybrid_pipeline` (823).

Arsitektur: embedding IndoBERT (pooler/`[CLS]`) dikonkatenasi dengan representasi fitur numerik, lalu classifier 2 lapis dengan dropout (`src_line 410-470`).

#### Notebook 04 — extended hybrid

File: `notebooks/main/04_extended_hybrid_experiment.ipynb`, 1 cell.

Fungsi utama: sama seperti 03 hingga preprocessing, lalu perluasan fitur di `295-372`: `count_tokens_in_lexicon`, `elongated_token_count`, `all_caps_token_count`, `punctuation_ratio`, serta `build_handcrafted_features` dengan 19 fitur. `build_tfidf_svd_features` (378) membangun word TF-IDF 30.000 + char TF-IDF 20.000 lalu SVD 64+64. `build_full_numeric_features` (706) menggabungkan fitur handcrafted dan SVD lalu `StandardScaler`. Model dan SSL mengikuti pola 03; entry point `run_hybrid_pipeline_plus` (991).

#### Notebook baseline

Semua 11 notebook baseline memakai pola yang mirip: `safe_read_csv`, `normalize_binary_label`, preprocessing, load/merge dataset, split stratified seed 42, loop 5%/10%/20%, threshold tuning pada validation, lalu tabel hasil.

| Notebook | Model | Detail utama |
|---|---|---|
| `SVM-TFIDF.ipynb` | LinearSVC + word TF-IDF | `max_features=50000`, `class_weight="balanced"`, `max_iter=5000`, `ngram_range=(1,2)`. |
| `LR-TFIDF.ipynb` | Logistic Regression + word TF-IDF | `max_features=50000`, `class_weight="balanced"`, `max_iter=400`. |
| `DT-TFIDF.ipynb` | Decision Tree + word TF-IDF | `max_features=50000`, `max_depth=None`, `class_weight="balanced"`. |
| `RF-TFIDF.ipynb` | Random Forest + word TF-IDF | `n_estimators=300`, `max_depth=None`, `class_weight="balanced"`. |
| `CNN-text-Classifier.ipynb` | CNN dari scratch | vocab dari train, `MAX_LEN=128`, `embed_dim=128`, 3 kernel Conv1d, dropout 0,3, batch 32, 50 epochs, Adam lr 1e-3, weighted CE. |
| `LSTM-text-Classifier.ipynb` | BiLSTM dari scratch | `embed_dim=128`, `hidden_dim=128`, dropout 0,3, batch 32, 10 epochs, Adam lr 1e-3, weighted CE. |
| `IndoBERT-text-Classifier.ipynb` | IndoBERT | `indobenchmark/indobert-base-p1`, `MAX_LEN=128`, batch 8, 5 epochs, lr 2e-5, seed 42. |
| `mBERT-text-Classifier.ipynb` | mBERT | `bert-base-multilingual-cased`, konfigurasi sama seperti IndoBERT. |
| `XLM-RoBERTa-text-Classifier.ipynb` | XLM-R | `xlm-roberta-base`, konfigurasi sama seperti IndoBERT. |
| `IndoBERTweet-or-XLM-IndoBERT-text-Classifier.ipynb` | IndoBERTweet | Model di notebook sudah tetap `indolem/indobertweet-base-uncased`, meski nama file menyebut “or-XLM”. |
| `Naive-PseudoLabeling-text-Classifier.ipynb` | IndoBERT + naive pseudo-label | Stage 1 3 epochs, threshold 0,90, stage 2 5 epochs; tidak ada class balancing pada pemilihan pseudo-label. |

Tabel hasil paper-package ada di `results/tables/sota_baseline_comparison.csv:1-13` dan `results/tables/internal_variant_results.csv:1-16`; `results/tables/llm_evaluation_results_TEMPLATE.csv:1-2` masih template kosong.

### 3.3 Alur notebook 01 dari awal sampai evaluasi

```text
safe_read_csv + normalize_binary_label + load_idhsd/load_572/load_re
        (cell[0] src_line 91-182)
  ↓
merge_datasets: trim + buang kosong + dedup teks mentah
        (185-190)
  ↓
prepare_full_dataset: kamus slang + leksikon abusive
        (268-296)
  ↓
preprocess_text: lowercase, regex, hashtag, slang, filter panjang > 2
        (228-265, 282-283)
  ↓
fitur turunan: abusive_count, length_words, length_chars
        (285-290)
  ↓
make_train_val_test_split: stratified 80/10/10, seed 42
        (302-317)
  ↓
untuk frac ∈ {0.05, 0.10, 0.20}:
    make_low_label_split(train_df, frac)
        (320-327)
    ↓
    labeled_df → oversample_minority_df
        (330-344, 509-510)
    ↓
    classical: TF-IDF word/char → SVM/LogReg/NB + threshold validation
        (350-567)
    ↓
    transformer: IndoBERT & XLM-R + weighted CE + early stopping
        (573-728)
    ↓
    unlabeled_df → agreement_pseudo_label → tambah pseudo-label → retrain
        (734-859, dipanggil di 1082-1093 dengan max_rounds=1)
    ↓
    kumpulkan hasil val/test + label_fraction
  ↓
final_results.csv + plot + confusion matrix + ROC + error analysis
        (1132-1167)
```

Test set tidak dipakai untuk threshold tuning maupun pseudo-labeling; keduanya memakai validation/labeled-train.

### 3.4 Detail teknis

#### Preprocessing dan normalisasi

- Label normalization menerima string `hs`, `hate`, `hate_speech`, `1`, `true`, `yes` → `1`; `non_hs`, `non-hs`, `not_hs`, `0`, `false`, `no` → `0`; numerik apa pun diubah ke `int` (`cell[0] src_line 102-116`).
- Regex: URL `http\S+|www\S+|https\S+`, mention `@\w+`, hashtag `#(\w+)`, non-alfanumerik `[^a-zA-Z0-9\s]`, multi-spasi, dan karakter berulang `(.)\1{2,}` menjadi dua karakter (`196-201`).
- `basic_clean_text` menurunkan huruf, menghapus `\\n`, mengganti `\\/` dengan `/`, lalu menerapkan regex di atas (`237-251`).
- Slang normalization dilakukan per token setelah cleaning (`254-265`).
- Notebook 02-04 menambahkan `normalize_special_tokens` yang tidak ada di notebook 01.

#### Split, low-label sampling, dan imbalance

- Split utama: `train_test_split(data, test_size=0.2, stratify=label, random_state=42)`, lalu validation 10% dari train dengan strategi sama (`302-317`).
- Skenario 5%/10%/20% diambil dari **train** dengan `train_size=labeled_fraction`, stratifikasi label, seed 42; sisanya menjadi `unlabeled_df` (`320-327`).
- Classical dan transformer di notebook 01 melakukan oversampling hanya pada data berlabel (`509-510`, `656`).
- Model klasik memakai `class_weight="balanced"`; transformer memakai weighted cross-entropy (`595-612`); notebook 02-04 menambah weighted sampler (`434-489`).
- Threshold dipilih pada validation dengan grid `np.arange(0.20, 0.81, 0.02)` dan metrik default macro-F1 (`480-498`), lalu diterapkan ke test.

#### Hyperparameter dan perbandingan konfigurasi

| Aspek | Notebook utama | `configs/default.yaml` | Paper utama |
|---|---|---|---|
| Seed | 42 di semua notebook | 42 (`:1`) | 42 (`paper rujukan.md:854`) |
| Split | 0,20 test + 0,10 dari train (`:302-317`) | 0,20 + 0,10 (`:14-15`) | konsisten secara konseptual |
| Label fractions | `[0.05, 0.10, 0.20]` (`:1026`) | `[0.05, 0.10, 0.20]` (`:16`) | 5%, 10%, 20% |
| Transformer epochs | 50 dengan early stopping patience 2 (`:648`, `:701`) | `epochs_transformer: 5`, `epochs_deep: 10` (`:24-25`) | hybrid dilaporkan 3 epochs (`:835`) |
| Batch / lr / max_len | 8 / 2e-5 / 128 (`:649-650`, `:801-820`) | 8 / 2e-5 / 128 (`:22-26`) | 2e-5, warm-up 10% (`:837-839`) |
| TF-IDF notebook 01 | 30.000 word + 20.000 char (`:357-358`) | 50.000 word + 30.000 char (`:28-29`) | 20.000 + 20.000 = 40.000 (`:342-344`, `:847`) |
| SVD notebook 04 | 64 + 64 = 128 (`:383-384`, `:717-718`) | 64 + 64 (`:30-31`) | 200 (`:349-350`, `:849`) |
| Fitur handcrafted | notebook 03: 8 fitur; notebook 04: 19 fitur (`:274-286`, `:330-372`) | tidak didefinisikan | 9 di `:844`, 11 di `:859` |
| Proyeksi numerik | hidden 32, fusion hidden 256, dropout 0,2 (`:416-418`) | tidak didefinisikan | proyeksi 128 unit (`:843`) |
| SSL notebook 01 | agreement IndoBERT+XLM-R, threshold `max(0.80, tuned_thr)`, 1 round (`:742-859`, `:1089`) | — | — |
| SSL notebook 02-04 | `max(0.70, 0.92-(r-1)*0.05)`, 2 rounds (`:628-632`, `:677-679`) | rounds 2, tau0 0,92, tau_min 0,70, decay 0,05 (`:32-36`) | tau0 0,95, tau_min 0,85, delta 0,05, 3 iterasi (`:851-852`) |

#### Mekanisme pseudo-labeling

- **Notebook 01:** IndoBERT dan XLM-R dilatih pada `current_labeled`. Untuk `unlabeled_df`, keduanya memprediksi probabilitas kelas `1`; prediksi biner memakai 0,5. Sampel diterima jika prediksi keduanya sama dan keduanya berada di luar zona tidak yakin terhadap threshold masing-masing. Threshold awal berasal dari threshold validasi tiap model, dibatasi minimal 0,80 (`cell[0] src_line 742-777`, `825-833`). Tidak ada kuota per kelas.
- **Notebook 02:** masih agreement dua model, tetapi threshold turun tiap putaran dari 0,92 dengan decay 0,05 hingga minimum 0,70. Kandidat diurutkan berdasarkan `confidence_margin`, lalu dibatasi 50/50 HS:Non-HS dan maksimal `max_add_per_round`; sisa kuota diisi kandidat paling yakin (`623-669`).
- **Notebook 03/04:** hanya satu Hybrid IndoBERT yang memberi probabilitas. Filter confidence memakai threshold adaptif yang sama, kuota per kelas 50/50, dan `max_add_per_round` default 1.500 atau `max(1000, 2*len(current_labeled))` di pipeline (`704-740`, `789-795`).
- Semua notebook 02-04 menghapus duplikat `clean_text` dari `current_labeled` setelah menambah pseudo-label (`757`, `815`, `983`).
- Baseline naive memakai satu model IndoBERT, threshold tetap 0,90, tanpa kuota kelas, dengan stage 1 3 epochs dan stage 2 5 epochs.

#### Perbedaan notebook 01-04

| Notebook | Fokus | Model/fitur utama | SSL | Output |
|---|---|---|---|---|
| 01 | Reproduksi pipeline paper dasar | TF-IDF word/char fusion + IndoBERT + XLM-R | Agreement dua model, 1 putaran | `./paper_outputs` |
| 02 | Perbaikan fitur dan sampling | Weighted sampler + balanced pseudo-label | Dua model, 2 putaran | `./paper_outputs_experiment2` |
| 03 | Hybrid IndoBERT | 8 fitur handcrafted + embedding IndoBERT | Satu model hybrid, 2 putaran | `./paper_outputs_hybrid` |
| 04 | Extended hybrid | 19 fitur handcrafted + TF-IDF–SVD 64+64 | Satu model hybrid, 2 putaran | `./paper_outputs_hybrid_plus` |

#### `src/evaluation` dan script LLM

- `src/evaluation/metrics.py:4-15`: `evaluate_predictions` mengembalikan `accuracy`, `macro_f1`, `macro_precision`, `macro_recall`, dan `roc_auc` jika `y_prob` tersedia; error ROC-AUC diubah menjadi `NaN`.
- `src/evaluation/llm_eval.py:7-15`: prompt berbahasa Inggris untuk teks Indonesia dengan dua label. `:17-23`: parser mengembalikan `0` jika respons mengandung “non” dan “hate”, `1` jika hanya “hate”, dan `0` untuk respons lain. `:25-43`: memanggil OpenAI `gpt-4o-mini`, `temperature=0`, `max_tokens=10`, lalu menyimpan `raw_response`.
- `scripts/04_run_llm_eval.py:8-20`: default input `data/processed/test.csv`, `max_samples=500`, sampling `random_state=42`, hasil ditulis ke `results/tables/llm_{model}_metrics.csv` dan `..._predictions.csv`.
- Script ini **tidak boleh dijalankan** di sini: mengirim teks ke API berbayar dan menyimpan respons mentah.

#### Kode reusable vs kustom

- `src/` hanya berisi utilitas evaluasi; tidak ada modul reusable untuk loading, preprocessing, split, training, atau pseudo-labeling.
- Logika load/preprocess/split diulang di 15 notebook dengan variasi kecil.
- Tidak ada implementasi SetFit di repository. `requirements.txt:1-18` memuat `transformers`, `datasets`, `torch`, dll., tetapi tidak memuat `setfit`.
- Pipeline pseudo-labeling di notebook adalah kustom; mirip konsep dengan Ludwig et al. (2024) dan Saifullah et al. (2024), tetapi tidak diimpor sebagai library.

---

## 4. Temuan kritis dan risiko

### 4.1 Path hardcoded yang perlu diganti

Semua notebook mengarah ke path HPC `/net/pr2/projects/plgrid/plggman01/HateSpeech`, bukan ke folder lokal `05_dataset/original/` atau `data/raw/` seperti di config.

| File | Baris | Yang perlu diganti |
|---|---:|---|
| `notebooks/main/01_data_preparation_and_main_pipeline.ipynb` | `cell[0] src_line 75`, `76`, `79-83` | `DATA_DIR`, `OUTPUT_DIR`, lima `PATH_*` |
| `notebooks/main/02_hybrid_feature_experiments.ipynb` | `cell[1] src_line 54`, `55`, `58-62` | `DATA_DIR`, `OUTPUT_DIR`, lima `PATH_*` |
| `notebooks/main/03_hybrid_indobert_experiment.ipynb` | `cell[0] src_line 50`, `51`, `54-58` | `DATA_DIR`, `OUTPUT_DIR`, lima `PATH_*` |
| `notebooks/main/04_extended_hybrid_experiment.ipynb` | `cell[0] src_line 50`, `51`, `54-58` | `DATA_DIR`, `OUTPUT_DIR`, lima `PATH_*` |
| `notebooks/baselines/CNN-text-Classifier.ipynb` | `cell[0] src_line 25`, `27-30` | `DATA_DIR`, empat `PATH_*` |
| `notebooks/baselines/DT-TFIDF.ipynb` | `cell[0] src_line 23`, `25-28` | idem |
| `notebooks/baselines/IndoBERT-text-Classifier.ipynb` | `cell[0] src_line 31`, `33-36` | idem |
| `notebooks/baselines/IndoBERTweet-or-XLM-IndoBERT-text-Classifier.ipynb` | `cell[0] src_line 31`, `33-36` | idem |
| `notebooks/baselines/LR-TFIDF.ipynb` | `cell[0] src_line 31`, `33-36` | idem |
| `notebooks/baselines/LSTM-text-Classifier.ipynb` | `cell[0] src_line 25`, `27-30` | idem |
| `notebooks/baselines/mBERT-text-Classifier.ipynb` | `cell[0] src_line 31`, `33-36` | idem |
| `notebooks/baselines/Naive-PseudoLabeling-text-Classifier.ipynb` | `cell[0] src_line 31`, `33-36` | idem |
| `notebooks/baselines/RF-TFIDF.ipynb` | `cell[0] src_line 31`, `33-36` | idem |
| `notebooks/baselines/SVM-TFIDF.ipynb` | `cell[0] src_line 30`, `32-35` | idem |
| `notebooks/baselines/XLM-RoBERTa-text-Classifier.ipynb` | `cell[0] src_line 31`, `33-36` | idem |

Output juga bukan ke `results/tables/` seperti yang dijanjikan README, melainkan ke empat folder `./paper_outputs*`; perlu diselaraskan jika hasil skripsi ingin tersimpan rapi.

### 4.2 Inkonsistensi parameter

- `06_pemodelan/01_reference_implementation/paper_utama_saifullah_2026/configs/default.yaml:28-31` memakai TF-IDF 50k/30k dan SVD 64/64, sedangkan paper memakai 20k/20k dan SVD 200 (`paper rujukan.md:342-350`). Notebook 01 memakai 30k/20k; notebook 04 memakai 30k/20k + 64/64.
- `configs/default.yaml:24-25` epochs 5/10, notebook 01-04 epochs 50, paper hybrid 3 epochs (`paper rujukan.md:835`).
- Jumlah fitur handcrafted tidak konsisten: notebook 03 menghasilkan 8 fitur, notebook 04 menghasilkan 19 fitur + 128 komponen SVD = 147 fitur numerik, sedangkan paper menyebut 9 fitur di satu tempat dan 11 di tempat lain, dengan total 211 (`paper rujukan.md:844`, `:859`).
- Dimensi proyeksi notebook 32/256 (`03_hybrid_indobert_experiment.ipynb cell[0] src_line 416-418`), paper 128 (`paper rujukan.md:843`).
- SSL notebook 02-04 mengikuti config (0,92/0,70/0,05/2 putaran), paper memakai 0,95/0,85/0,05/3 iterasi (`paper rujukan.md:851-852`).
- Notebook 01 pseudo-labeling memakai threshold validasi model dengan minimum 0,80 dan hanya 1 putaran; ini berbeda dengan config dan paper.
- `configs/_template.yaml:13` di root repository masih `seed: 0` dengan komentar `[BELUM DIISI]`, `:24` data_proportion 0,05 `[PERLU DIKONFIRMASI DOSEN]`, dan `:39` `primary_metric: macro_f1` `[PERLU DIKONFIRMASI DOSEN]`.
- Dokumen perencanaan menargetkan tiga random seed, misalnya `01_rencana_penelitian/metodologi_penelitian.md:53-54` dan `rencana_penelitian.md:124`, tetapi nilai konkretnya belum ditetapkan; seluruh kode paper memakai 42.
- `README.md:90-93` memberi contoh `python scripts/04_run_llm_eval.py --config configs/default.yaml ...`, tetapi script hanya menerima `--model`, `--input_csv`, `--text_col`, `--label_col`, `--max_samples` (`scripts/04_run_llm_eval.py:7-13`); argumen `--config` akan error.

### 4.3 Potensi leakage dan duplikasi

- Dedup hanya pada teks mentah (`merge_datasets`, `cell[0] src_line 185-190`) sebelum normalisasi. Setelah normalisasi masih ada 107 baris duplikat `clean_text`.
- Split dibuat setelah dedup teks mentah, tetapi sebelum deduplikasi `clean_text`; 38 grup duplikat lintas split dengan 90 baris dapat membuat informasi yang sama tampil di train dan test.
- Rekomendasi teknis: tentukan kebijakan eksplisit, misalnya dedup berdasarkan `clean_text` sebelum split, atau grupkan duplikat agar seluruh anggota grup berada di satu split. Ini harus dicatat di `05_dataset/documentation/data_split_protocol.md`.

### 4.4 Temuan lain

- `new_kamusalay.csv` kehilangan satu pasangan karena header inference; perbaiki dengan `header=None` jika baris pertama memang data.
- `re_dataset.csv` terdeteksi `cp1252`; pastikan encoding eksplisit di script skripsi agar tidak bergantung pada fallback `safe_read_csv`.
- `sota_baseline_comparison.csv:13` dan `internal_variant_results.csv:16` mencatat Macro-F1 20% untuk model usulan sebesar **0,8435**, sedangkan paper berulang kali menyebut **0,8633** (`paper rujukan.md:25`, `:962`, `:1040`, `:1077`). Ini perbedaan 0,0198 dan perlu diverifikasi sebelum dipakai sebagai angka skripsi.
- `LLM` evaluator mengirim teks mentah ke OpenAI dan menyimpan `raw_response`; jangan dijalankan atau dibagikan tanpa izin dan tanpa persetujuan etik.
- Semua file dataset lokal berada di luar Git via `.gitignore`; ini sesuai dengan batasan privasi, tetapi reproducibility harus memakai manifest hash, bukan commit data.
- `05_dataset/documentation/*.md` masih berisi placeholder: `dataset_sources.md:3-22`, `dataset_description.md:3-47`, `label_mapping.md:3-24`, `preprocessing.md:3-42`, `data_split_protocol.md:3-34`.
- `GENERATIVE_AI_DECLARATION.md:1-3` menyatakan AI digunakan untuk penyusunan awal dan perbaikan bahasa; ini perlu dicantumkan jika kode/doc diadaptasi.

---

## 5. Rekomendasi urutan membaca file bagi pemula

1. `06_pemodelan/01_reference_implementation/paper_utama_saifullah_2026/README.md:1-111` — gambaran paket, struktur, dan daftar data.
2. `05_dataset/original/id-hsd-riomulia-master/README.md:1-24`, `dataset-hate-speech-instagram-master/README.md:1-3`, dan `id-multi-label.../README.md:1-38` — arti label dan lisensi sumber.
3. `07_referensi/paper_utama/paper rujukan.md:334-356` dan `:835-859` — konfigurasi TF-IDF/SVD dan hyperparameter paper.
4. `notebooks/main/01_data_preparation_and_main_pipeline.ipynb` — baca bagian globals (`:62-90`), loader (`:91-190`), preprocessing (`:196-296`), split (`:298-344`), lalu pipeline (`:1013-1184`).
5. `configs/default.yaml:1-40` — bandingkan dengan notebook; jangan langsung dipercaya sebagai sumber kebenaran.
6. `notebooks/main/02_hybrid_feature_experiments.ipynb` — pahami weighted sampler dan balanced pseudo-label sebelum masuk ke model hybrid.
7. `notebooks/main/03_hybrid_indobert_experiment.ipynb` — pahami fitur handcrafted dan arsitektur `HybridIndoBERTClassifier`.
8. `notebooks/main/04_extended_hybrid_experiment.ipynb` — lihat perluasan fitur dan TF-IDF–SVD; bandingkan dengan paper karena banyak beda angka.
9. `notebooks/baselines/` — baca satu per kategori: TF-IDF, deep dari scratch, transformer, naive pseudo-label.
10. `src/evaluation/metrics.py`, `src/evaluation/llm_eval.py`, `scripts/04_run_llm_eval.py`, lalu `results/tables/*.csv` — metrik, batasan LLM, dan angka hasil yang perlu diverifikasi.

---

## 6. Daftar hal yang belum bisa diverifikasi

- Nilai konkret tiga random seed yang direncanakan skripsi; dokumen hanya menuliskan `[PERLU DIKONFIRMASI]`.
- Apakah lisensi IDHSD yang mengikat adalah interpretasi README (bebas pakai dengan sitasi, tanpa publikasi salinan) atau GPL-3.0 pada file `LICENSE`; keduanya perlu ditanyakan ke pembimbing/sumber.
- Lisensi dan sitasi resmi HS-572; README lokal hanya 3 baris dan tidak menyebut lisensi, penulis, tahun, atau DOI.
- Apakah lisensi CC BY-NC-SA pada repo RE juga berlaku tanpa pengecualian untuk `new_kamusalay.csv` dan `abusive.csv`.
- Angka Macro-F1 20% model usulan: 0,8435 di CSV paket kode versus 0,8633 di paper; perlu ditetapkan mana yang dipakai.
- Apakah hasil 0,8633 berasal dari konfigurasi 3 iterasi/SVD 200/11 fitur seperti paper, sementara notebook yang tersimpan memakai 2 putaran/SVD 64+64/19 fitur.
- Kebijakan final deduplikasi: apakah dedup cukup pada teks mentah atau harus pada `clean_text`, dan bagaimana perlakuan grup duplikat lintas split.
- Apakah `new_kamusalay.csv` baris pertama benar-benar data; jika iya, 1 mapping hilang saat dibaca dengan `header="infer"`.
- Detail implementasi SetFit yang direncanakan: versi library, backbone sentence-transformer, jumlah iterasi, dan konvensi few-shot; tidak ada di repository.
- Apakah argumen `--config` pada perintah README `04_run_llm_eval.py` harus ditambahkan ke script atau perintah README yang harus diubah.
- Apakah output notebook perlu dipindahkan ke `results/tables/` dan `results/figures/` agar sesuai struktur README, atau dibiarkan di `./paper_outputs*`.
- Informasi hardware/genesis kode untuk keperluan reproducibility skripsi: paper menyebut HPC dan A100, tetapi lingkungan lokal tidak diverifikasi.
- Kemungkinan near-duplicate selain duplikat eksak; analisis ini hanya menghitung duplikat teks mentah dan `clean_text` eksak, bukan similarity fuzzy.
