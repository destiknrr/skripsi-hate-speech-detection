# Matriks Literatur Terpilih (*Literature Matrix*, Kelompok A–F)

Dokumen ini merangkum **24 paper terpilih (*shortlist*)** dari total 40 kandidat pada [literature_longlist.csv](./literature_longlist.csv). Pemilihan mempertimbangkan kedalaman metodologis, kualitas terbitan (2022–2026 sebesar 70,8%, ditambah 7 **Referensi Fundamental** sebelum 2022), ketersediaan verifikasi DOI/indeks, serta keterwakilan seimbang di enam kelompok (`A–F`).

> [!IMPORTANT]
> **Pemisahan Tingkat Pemeriksaan:**
> - **Full-text lokal (5 paper):** **P01**, **P13**, **P18**, **P25**, dan **P26** diperiksa penuh baris demi baris dari berkas lokal di `07_referensi/`.
> - **Abstrak & metadata terverifikasi (19 paper):** Detail model, ukuran dataset, angka metrik, dan keterbatasan dicatat sebatas apa yang terverifikasi pada halaman penerbit, ACL Anthology, OpenReview/arXiv, atau ringkasan indeks resmi; atribut yang tidak tersedia ditandai eksplisit sebagai *tidak dilaporkan pada abstrak yang diakses*.

---

## Ringkasan Sebaran 24 Paper Terpilih

| Kelompok Fokus | ID Paper Terpilih | Jumlah | Terbit 2022–2026 | Referensi Fundamental (<2022) |
| :--- | :--- | :---: | :---: | :---: |
| **A. Indonesian Hate Speech Detection** | P01, P02, P03, P04, P05, P06, P07 | 7 | 5 | 2 (P02, P03) |
| **B. Supervised Learning & Transformer** | P11, P12, P13, P14 | 4 | 2 | 2 (P11, P12) |
| **C. Few-Shot Learning & SetFit** | P18, P20, P21, P22 | 4 | 4 | 0 *(P18 tahun 2022 sekaligus fondasi SetFit)* |
| **D. Semi-Supervised Learning** | P25, P26, P27, P28 | 4 | 4 | 0 |
| **E. Low-Resource NLP** | P31, P32 *(+ lintas-kelompok P01, P13, P14, P20–P22, P27)* | 2 *(primer)* | 2 | 0 |
| **F. Evaluation, Imbalance & Stability** | P36, P38, P39 *(+ lintas-kelompok P06, P13, P26, P28)* | 3 *(primer)* | 0 *(primer)* | 3 (P36, P38, P39) |
| **Total Shortlist** | **P01–P39 (24 pilihan)** | **24** | **17 (70,8%)** | **7 (29,2%)** |

---

## A. Indonesian Hate Speech Detection (7 Paper)

| ID | Penulis & Tahun | Venue & Indeks Terverifikasi | Basis Periksa | Dataset, Bahasa, & Skema | Metode & Skenario | Hasil Utama Dilaporkan | Keterbatasan & Catatan Kritis |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **P01** | Saifullah & Dreżewski (2026) | *Applied Sciences* 16(13), 6478 (`Scopus Q2`) | Full-text lokal | Gabungan IDHSD+HS-572+RE -> 14.184 deduplikasi (ID); Biner | `indobert-base-p1` + 11 indikator + TF-IDF-SVD + Controlled SSL; label 5%/10%/20%, *seed* `42` | Macro-F1 Full: `0,7946` (5%), `0,8232` (10%), `0,8633` (20%; Acc `0,8654`, AUC `0,9334`); tanpa SSL pada 5% meraih `0,7990`; IndoBERT saja `0,7799`/`0,8030`/`0,8285` (Tabel 6) | *Seed* tunggal; belum membandingkan *SetFit* (saran Bagian 5.8 & 6); audit lokal repo mencatat angka CSV `0,8435` dan 107 duplikat `clean_text` |
| **P02** | Ibrohim & Budi (2019) `[Fundamental]` | *ALW3 @ ACL* (`ACL Anthology OA`; Scopus induk ACL) | Metadata & rujukan lokal | 13.169 tweet Indonesia; 12 kelas multi-label HSAL + kamus alay | SVM, NB, RFDT + transformasi BR, LP, CC (validasi silang) | RFDT+LP unggul akurasi multi-label & waktu; F1 biner *abusive* >83–90% | LP gagal memprediksi kombinasi tak terlihat; sub-label minoritas sangat timpang |
| **P03** | Alfina et al. (2017) `[Fundamental]` | *IEEE ICACSIS* (`Scopus & IEEE` per UI) | Metadata & catatan lokal | IDHSD 713 tweet konsensus 100% dari 1.100 mentah (ID); Biner (260/453) | RFDT, NB, SVM + word/char n-gram (10-fold CV) | F-measure hingga `93,5%` (RFDT + word n-gram) | Ukuran sangat kecil; membuang 35% tweet ambigu sehingga bias ke ujaran eksplisit |
| **P04** | Ibrohim & Budi (2023) | *Heliyon* 9(8) (`Scopus`, `OA`) | Abstrak/PMC | Sintesis 27 studi terpilih dari 172 artikel HSAL Indonesia | Systematic Literature Review (Kitchenham) | Memetakan dominasi Twitter dan peralihan ML klasik ke IndoBERT/IndoBERTweet | Menyoroti bias sarkasme/implisit, kelas timpang, dan dinamika slang cepat |
| **P05** | Susanto et al. (2025) | *Findings ACL 2025* (`ACL Anthology OA`) | Abstrak/HF | **IndoDiscourse** 28.477 teks (ID, multi-platform); toksisitas, polarisasi, demografi | IndoBERTweet vs LLM *zero-shot*; multi-tugas polarisasi + profil anotator | BERT *fine-tuned* mengungguli LLM *zero-shot*; konteks polarisasi membantu toksisitas | Bias domain pemilu 2024 dan subjektivitas mayoritas; evolusi resmi *IndoToxic2024* |
| **P06** | Alkaff et al. (2026) | *Jurnal RESTI* 10(3) (`Scopus Q3`, `SINTA 2`, `OA`) | Abstrak/IAII | Indonesian HS Superset 14.306 (ID); Biner timpang moderat tanpa *resampling* | *Soft-voting* IndoBERTweet + IndoRoBERTa; multi-*seed* + uji berpasangan | Macro-F1 `0,898 ± 0,003` & Macro-Recall `0,899 ± 0,003`; setara *stacking* tanpa meta-latih | Butuh inferensi 2 *backbone*; hanya skenario *supervised* penuh, bukan label 5–20% / SetFit |
| **P07** | Pamungkas & Chiril (2025) | *Lang. Resour. Eval.* 59 (`Scopus Q1`) | Abstrak Springer | Korpus media sosial campur kode Indonesia-Jawa & Indonesia-Sunda | IndoBERT vs ML & terjemahan mesin (*full-text* berbayar) | Transformer lokal jauh lebih andal daripada terjemahan mesin untuk dialek daerah | Keterbatasan anotasi campur kode; tidak membandingkan SetFit atau SSL |

---

## B. Supervised Learning & Transformer Bahasa Indonesia (4 Paper)

| ID | Penulis & Tahun | Venue & Indeks Terverifikasi | Basis Periksa | Dataset & Tugas | Metode & Skenario | Hasil Utama Dilaporkan | Keterbatasan & Catatan Kritis |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **P11** | Wilie et al. (2020) `[Fundamental]` | *AACL-IJCNLP* (`ACL Anthology OA`) | Abstrak/ACL | Korpus pra-latih Indo4B (~4 miliar kata) & 12 tugas IndoNLU (ID) | Arsitektur dasar **IndoBERT** (*p1/p2*) vs mBERT, XLM-R, klasik | Menetapkan standar tolok ukur NLU Bahasa Indonesia dan merilis bobot publik | Tidak menguji khusus korpus ujaran kebencian media sosial atau rezim *few-shot* |
| **P12** | Koto et al. (2021) `[Fundamental]` | *EMNLP 2021* (`ACL Anthology OA`) | Abstrak/ACL | 7 korpus Twitter Indonesia termasuk `HS1` (713) & `HS2` (13.169) | **IndoBERTweet** dengan inisialisasi subkata rata-rata vs IndoBERT & mBERT | Pra-latih 5× lebih cepat; F1 `HS1` ~76,0–79,0 & `HS2` ~88,4–88,8 (mengungguli IndoBERT ~73,3; ~86,8) | Potensi *domain mismatch* di luar teks gaya Twitter serta belum menguji label terbatas 5–20% |
| **P13** | Pardede et al. (2026) | *TELKOMNIKA* 24(2) (`Scopus`, `SINTA 1`, `OA`) | Full-text lokal | 13.169 tweet 13 label HSAL+PS (80/10/10) + lintas domain | IndoBERTweet-BiGRU (Konvensional vs MAML) + SMOTE; *seed* tunggal `99` + Wilcoxon | Conv_1 Macro-F1 `0,7797` (`Micro 0,8402`); MAML_4 `Micro 0,8412` (`Macro 0,7685`, `HS_Gender 0,6667` vs `0,6000`); memori lebih hemat namun waktu 2–3,5× | *Seed* tunggal (`99`); hanya 1 dari 6 uji Wilcoxon signifikan ($p=0,026$ ke Konvensional); uji lintas domain tanpa *ground truth* |
| **P14** | Kaunang et al. (2026) | *J. Minfo Polgan* 15(2) (`SINTA 3`, `OA`) | Abstrak/OJS | Instagram (572->1.144 via *back-translation*), Twitter, & berita (ID); Biner | PEFT **IndoBERT + LoRA** dengan *downsampling* berstrata lintas 3 domain | F1 `0,83` (Instagram), `0,83` (Twitter), dan `0,81` (portal berita) | Bergantung pada *back-translation*; belum dibandingkan dengan SetFit maupun *pseudo-labeling* pada label terbatas |

---

## C. Few-Shot Learning & SetFit (4 Paper)

| ID | Penulis & Tahun | Venue & Indeks Terverifikasi | Basis Periksa | Dataset & Bahasa | Metode & Skenario | Hasil Utama Dilaporkan | Keterbatasan & Catatan Kritis |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **P18** | Tunstall et al. (2022) `[Metode Fundamental]` | *ENLSP-II @ NeurIPS / arXiv* (`OA`) | Full-text lokal | 6 tolok ukur sentimen/topik + RAFT + MARC (Inggris & Multibahasa, non-ID) | **SetFit** (Siamese *contrastive* + Logistic Regression), $N=8$ & $N=64$/kelas, 10 *random splits* | `SETFIT_MPNET` rata-rata `62,3 ± 4,9` ($N=8$) vs `FINETUNE` `43,0 ± 5,2`; dan `75,3 ± 1,3` ($N=64$) vs `69,7 ± 7,8` | Tidak memanfaatkan data tak berlabel dan belum dievaluasi pada Bahasa Indonesia maupun klasifikasi ujaran kebencian formal |
| **P20** | Pannerselvam et al. (2024) | *DravidianLangTech @ EACL* (`ACL Anthology OA`) | Abstrak/ACL | Percakapan media sosial campur kode Tamil-Inggris (konten ofensif) | **SetFit** + Logistic Regression vs mBERT, LSTM, BERT, IndicBERT, LaBSE | SetFit mencapai akurasi `89,72%`, mengungguli seluruh baseline yang diuji | Rentan ejaan transliterasi tak baku dan sarkasme; abstrak melaporkan *Accuracy* tanpa rincian Macro-F1 atau multi-*seed* |
| **P21** | Bates & Gurevych (2024) | *EACL 2024* (`ACL Anthology OA`) | Abstrak/ACL | Dataset moderasi konten (Jigsaw, Hate Speech Offensive, multibahasa) | **LaGoNN** (penambahan konteks tetangga terdekat di atas SetFit tanpa parameter tambahan) | Konsisten meningkatkan F1 dibanding vanilla SetFit pada data tak seimbang dan bergeser domain | Menambah *latency* pencarian tetangga saat inferensi serta peka terhadap contoh latih yang bising |
| **P22** | Hatvani & Yang (2025) | *Ann. Math. Inform.* 61 (`Scopus Q4`, `OA REAL`) | Abstrak/MTA | Korpus komentar toksik Hungaria (655 sampel + augmentasi data) | **huBERT-SetFit** (PLM monolingual lokal dipadukan kerangka SetFit) | Mencapai F1-score `93,7%` (`0,937`) pada korpus berukuran mini | Ukuran korpus sangat kecil (655) dan hanya pada domain komentar politik Hungaria |

---

## D. Semi-Supervised Learning & Pseudo-Labeling (4 Paper)

| ID | Penulis & Tahun | Venue & Indeks Terverifikasi | Basis Periksa | Dataset & Bahasa | Metode & Skenario | Hasil Utama Dilaporkan | Keterbatasan & Catatan Kritis |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **P25** | Saifullah et al. (2024) | *Applied Sciences* 14(3), 1078 (`Scopus Q2`, `OA`) | Full-text lokal | 13.169 komentar YouTube Indonesia (VNH, NH, NonH) | Meta-vectorizer (TF-IDF + Word2Vec) + ensemble ML, *self-learning* 5%/10%/20% vs 80% *unlabeled* | *Accuracy* tertinggi `97,1%` (DT-TF-IDF 5%:80%:0,9); anomali kenaikan akurasi saat label turun ke 5% | Hanya melaporkan *Accuracy* tanpa Macro-F1 atau skor per kelas; belum memakai Transformer atau multi-*seed* |
| **P26** | Ludwig et al. (2024) | *Findings EACL 2024* (`ACL Anthology OA`) | Full-text lokal | 31.453 korpus ujaran kebencian Kennedy (YouTube/Twitter/Reddit, Inggris) | `XLM-R + LoRA`, 200 sampel berlabel awal vs 200–20k tanpa label, *threshold* ($\tau=0,80$) vs *ratio* ($r=0,1$) | Baseline F1 `0,69` (*metric*) vs `0,67` (*std*), batas atas `0,76`; *threshold* unggul di domain sama, *ratio* lebih tahan pergeseran domain/rasio | Ambang $\tau$ dan rasio $r$ bersifat tetap; belum menguji metode SSL penyeimbang (*CREST/DebiasedPL*) atau bahasa Indonesia |
| **P27** | Zia et al. (2022) | *AAAI ICWSM* 16(1) (`OA AAAI/PMC`) | Abstrak/AAAI | Korpus ujaran kebencian multibahasa (Inggris -> target non-Inggris) | XLM-R lintas bahasa memberi *pseudo-label* untuk *fine-tuning* PLM monolingual target | Menaikkan rata-rata Macro-F1 secara konsisten dibanding baseline *zero-shot* | Kualitas iterasi awal sangat menentukan tingkat propagasi bias (*confirmation bias*) |
| **P28** | Gui et al. (2024) | *Machine Learning* 113 (`Scopus Q1`) | Abstrak Springer | Survei metode & tolok ukur *class-imbalanced SSL* (*long-tailed/step*) | Taksonomi kontrol ambang, penyeimbang kuota, *consistency regularization*, & *re-weighting* | Merumuskan mengapa ambang kepercayaan tetap menghasilkan *pseudo-label* bias ke kelas mayoritas | Survei umum lintas domain; tidak menguji korpus kebencian Indonesia atau perbandingan SetFit |

---

## E. Low-Resource NLP & Titik Temu Paradigma (2 Paper Primer + Lintas Kelompok)

| ID | Penulis & Tahun | Venue & Indeks Terverifikasi | Basis Periksa | Dataset & Bahasa | Metode & Skenario | Hasil Utama Dilaporkan | Keterbatasan & Catatan Kritis |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **P31** | Huang et al. (2023) | *EMNLP 2023* (`ACL Anthology OA`) | Abstrak/ACL | 17 tolok ukur *few-shot* termasuk MTEB (utama Inggris) | **AdaSent** (adapter terpisah DAPT + SEPT + *self-training* pada encoder bergaya SetFit) | DAPT tak terawasi menaikkan akurasi *few-shot* hingga `+8,4` poin dengan biaya jauh lebih hemat | Diuji pada klasifikasi kalimat umum Inggris, belum diuji pada deteksi kebencian Indonesia tidak seimbang |
| **P32** | Hashmi et al. (2025) | *Complex & Intell. Syst.* 11(4) (`Scopus Q1`) | Abstrak penerbit | Korpus ujaran kebencian Norwegia (*low-resource*) dan Inggris | `Nor-BERT + LSTM + MAML` pada rezim intra-bahasa, lintas-bahasa, *zero-shot*, & *few-shot* | Mencapai F1 `79%` (*zero-shot*) dan `90%` (*few-shot*) | Bergantung meta-learning episodik transfer; belum membandingkan SetFit atau *pseudo-labeling* |

*Catatan lintas-kelompok:* Studi **P01** (5/10/20% IndoBERT vs SSL), **P13** (MAML Indonesia), **P14** (LoRA lintas domain), **P20–P22** (SetFit di bahasa rendah sumber daya/toksisitas), dan **P27** (*pseudo-labeling* target monolingual) juga berkontribusi langsung pada kelompok E.

---

## F. Evaluation, Imbalance & Stability (3 Paper Primer + Lintas Kelompok)

| ID | Penulis & Tahun | Venue & Indeks Terverifikasi | Basis Periksa | Fokus Kajian & Data | Metode & Skenario | Temuan Kritis Utama | Relevansi ke Desain Tugas Akhir |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **P36** | Mosbach et al. (2021) `[Fundamental]` | *ICLR 2021* (`OpenReview/arXiv OA`) | Abstrak/arXiv | Stabilitas *fine-tuning* BERT di sub-set GLUE lintas banyak *random seed* | Pengukuran gradien, *learning rate warmup*, & jumlah epoch | Akar variansi tinggi antar-*seed* ialah *vanishing gradients* awal akibat optimasi kurang tepat, bukan sekadar *forgetting* | Menjadi dasar wajib pengulangan eksperimen IndoBERT dengan beberapa *random seed* |
| **P38** | Dror et al. (2019) `[Fundamental]` | *ACL 2019* (`ACL Anthology OA`; Scopus induk ACL) | Abstrak/ACL | Ratusan pasangan perbandingan skor multi-*seed* model NLP neural | Uji statistik **Almost Stochastic Order (ASO)** vs *Stochastic Dominance* | Mampu menentukan keunggulan model secara andal berdasar distribusi penuh multi-*seed* saat uji titik gagal | Acuan metode uji signifikansi antar-model berbasis multi-*seed* (melampaui batas uji *seed* tunggal) |
| **P39** | Yin & Zubiaga (2021) `[Fundamental]` | *PeerJ Computer Science* 7 (`Scopus Q2`, `OA/PMC`) | Abstrak/PMC | Tinjauan hambatan generalisasi deteksi ujaran kebencian lintas korpus | Analisis bias leksikal, perbedaan skema label, dan pergeseran domain | Menunjukkan turunnya kinerja lintas-korpus akibat bias dataset/kata kunci; menganjurkan Macro-F1 & evaluasi lintas domain | Mengharuskan pemeriksaan duplikat data (*data leakage*) serta kehati-hatian membandingkan skor antar-dataset |

*Catatan lintas-kelompok:* Studi **P06** (multi-*seed* + uji berpasangan di Indonesia), **P13** (uji Wilcoxon berpasangan meski pada 1 *seed*), **P26** (kalibrasi & bias *teacher*), dan **P28** (bias kelas mayoritas SSL) melengkapi perspektif evaluasi dan ketidakseimbangan kelas.

---

## Matriks Perbandingan Dimensi Metodologis Studi Empiris Utama

| ID | Bahasa & Ranah | Proporsi Data Berlabel | Paradigma yang Dibandingkan Langsung | Multi-*Seed* | Macro-F1 & Per-Kelas | Uji Statistik |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **P01** (2026) | Indonesia (HS gabungan) | **5%, 10%, 20%** | Supervised (IndoBERT/ML/DL) vs Controlled SSL *(tanpa SetFit)* | Tidak (*seed* `42`) | Macro-F1 ya; per-kelas terbatas | Tidak |
| **P06** (2026) | Indonesia (HS Superset) | 100% latih (standar) | Supervised ensemble (IndoBERTweet+IndoRoBERTa) vs tunggal *(tanpa SetFit/SSL)* | **Ya** | Macro-F1 & Macro-Recall | **Ya** (*paired*) |
| **P13** (2026) | Indonesia (13 label HSAL) | 80/10/10 penuh | Supervised konvensional vs MAML *(tanpa SetFit/SSL)* | Tidak (*seed* `99`) | Ya (Macro/Micro & per-label) | **Ya** (Wilcoxon) |
| **P14** (2026) | Indonesia (3 domain) | Penuh + *back-translation* | Supervised PEFT (IndoBERT+LoRA) *(tanpa SetFit/SSL)* | Tidak dilaporkan | F1-score | Tidak |
| **P25** (2024) | Indonesia (YouTube HS) | **5%, 10%, 20%** vs 80% | Semi-Supervised ML klasik *(tanpa Transformer/SetFit)* | Tidak | Tidak (*Accuracy* saja) | Tidak |
| **P18** (2022) | Inggris/Multibahasa (umum) | **N=8, N=64 / kelas** | Few-Shot SetFit vs Fine-tune / PET / T-FEW *(tanpa SSL & non-HS)* | **Ya** (10 *splits*) | Accuracy *(utama)* | Tidak |
| **P20** (2024) | Tamil-Inggris (ofensif) | *Few-shot* rendah sumber daya | SetFit vs mBERT/BERT/IndicBERT/LaBSE *(tanpa SSL)* | Tidak dilaporkan | Accuracy *(di abstrak)* | Tidak |
| **P22** (2025) | Hungaria (toksik) | 655 sampel + augmentasi | `huBERT-SetFit` *(tanpa perbandingan SSL/multi-proporsi)* | Tidak dilaporkan | F1-score | Tidak |
| **P26** (2024) | Inggris (Kennedy HS) | 200 berlabel vs 200–20k | Semi-Supervised *threshold* vs *ratio* *(tanpa SetFit)* | Tidak dilaporkan | Macro-F1 & ROC-AUC | Tidak |
