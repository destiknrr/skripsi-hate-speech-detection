# Prioritas Urutan Baca (*Reading Priority Roadmap*)

Dokumen ini menyusun urutan membaca literatur hasil seleksi agar penyusunan Usulan Penelitian (*Bab I–III*) bertumpu pada pemahaman penuh atas paper utama, landasan metodologi, korpus Indonesia, dan standar evaluasi statistik.

> [!NOTE]
> Seluruh tautan lokal mengacu pada berkas yang sudah tersedia di `07_referensi/`. Untuk paper daring *open access*, utamakan membaca *full-text PDF* resmi sebelum mengutip detail teknis maupun angka hasil.

---

## 1. Prioritas 1 — Paper Utama (*Primary Anchor*, Baca Penuh Pertama)

| Urutan | ID | Penulis & Tahun | Judul & Venue | Fokus Bacaan Utama | Status Akses |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **1** | **P01** | Saifullah & Dreżewski (2026) | *A Hybrid Feature-Enhanced IndoBERT Framework with Controlled Semi-Supervised Learning...* (*Applied Sciences*, 16(13), 6478) | Pahami desain korpus gabungan (14.184 teks), skema rasio label 5%/10%/20%, kontrol ambang & kuota SSL (`1:1`), hasil Macro-F1 (Tabel 5–6), serta keterbatasan eksplisit Bagian 5.8 & 6 (absennya *SetFit* dan *seed* tunggal `42`). Cocokkan juga catatan audit `PENJELASAN_REPO.md` mengenai angka CSV `0,8435` vs `0,8633` dan 107 duplikat `clean_text`. | **Tersedia lokal (Full-text)**: `../paper_utama/paper rujukan.md` |

---

## 2. Prioritas 2 — Paper Dataset & Lanskap Ujaran Kebencian Indonesia

| Urutan | ID | Penulis & Tahun | Fokus Utama & Kontribusi ke Rancangan | Status Akses |
| :---: | :---: | :--- | :--- | :--- |
| **2** | **P02** | Ibrohim & Budi (2019) | Memahami korpus standar multi-label 13.169 tweet Indonesia, kamus normalisasi slang, serta tantangan ketimpangan kelas sub-label. | *Open Access* ACL Anthology (`W19-3506.pdf`) + dataset lokal di `05_dataset/original/` |
| **3** | **P03** | Alfina et al. (2017) | Memahami desain korpus awal IDHSD (713 tweet konsensus 100%) beserta bias anotasi yang membuang kasus implisit/sarkasme. | IEEE Xplore (`10.1109/ICACSIS.2017.8355039`) |
| **4** | **P04** | Ibrohim & Budi (2023) | Memperoleh peta sistematis 27 studi HSAL Indonesia dari ML klasik hingga Transformer sebagai landasan Bab I–II. | *Open Access* Elsevier *Heliyon* / PMC |
| **5** | **P05** | Susanto et al. (2025) | Memeriksa pembaruan dataset **IndoDiscourse** (28.477 teks; evolusi dari *IndoToxic2024*) untuk memvalidasi kelayakan kandidat dataset uji eksternal di rencana penelitian. | *Open Access* ACL Anthology (`2025.findings-acl.966.pdf`) |
| **6** | **P07** | Pamungkas & Chiril (2025) | Memahami kendala campur kode bahasa daerah (Jawa/Sunda) sebagai batas generalisasi korpus Bahasa Indonesia standar. | Berbayar penerbit Springer (*LRE* `10.1007/s10579-025-09810-x`) |

---

## 3. Prioritas 3 — Paper Pendukung Metode (*Supervised*, *Few-Shot SetFit*, & *Semi-Supervised*)

### 3A. Pendekatan *Supervised* IndoBERT & Pembanding Mutakhir Indonesia

| Urutan | ID | Penulis & Tahun | Fokus Utama & Kontribusi ke Metode | Status Akses |
| :---: | :---: | :--- | :--- | :--- |
| **7** | **P11** | Wilie et al. (2020) | Memahami arsitektur dasar `indobert-base-p1`, korpus pra-latih Indo4B, dan tolok ukur IndoNLU. | *Open Access* ACL Anthology (`2020.aacl-main.85.pdf`) |
| **8** | **P12** | Koto, Lau, & Baldwin (2021) | Memahami keunggulan adaptasi kosakata media sosial pada IndoBERTweet di tugas uji `HS1` dan `HS2`. | *Open Access* ACL Anthology (`2021.emnlp-main.833.pdf`) |
| **9** | **P13** | Pardede, Irawadi, & Milenio (2026) | Mempelajari perbandingan langsung Supervised konvensional vs MAML pada IndoBERTweet-BiGRU, ketimpangan kelas ekstrem, serta penerapan uji statistik Wilcoxon. | **Tersedia lokal (Full-text)**: `../paper_pendukung/Improving multilabel classification.md` |
| **10** | **P06** | Alkaff et al. (2026) | Mempelajari protokol evaluasi *multi-seed* + uji signifikansi berpasangan serta kalibrasi probabilitas ensemble Transformer pada Superset Indonesia (`N=14.306`). | *Open Access* Jurnal RESTI (`10.29207/resti.v10i3.7681`) |
| **11** | **P14** | Kaunang, Hakim, & Thenata (2026) | Membandingkan *parameter-efficient fine-tuning* (IndoBERT+LoRA) lintas domain Instagram, Twitter, dan berita. | *Open Access* Jurnal Minfo Polgan (`10.33395/jmp.v15i2.16581`) |

### 3B. Pendekatan *Few-Shot* (SetFit & Turunannya)

| Urutan | ID | Penulis & Tahun | Fokus Utama & Kontribusi ke Metode | Status Akses |
| :---: | :---: | :--- | :--- | :--- |
| **12** | **P18** | Tunstall et al. (2022) | Memahami mekanisme dua tahap SetFit (*contrastive Siamese tuning* + Logistic Regression), parameter $R=20$ pasangan, dan protokol 10 *random splits*. | **Tersedia lokal (Full-text)**: `../paper_pendukung/Efficient Few-Shot Learning Without Prompts.md` |
| **13** | **P20** | Pannerselvam et al. (2024) | Menelaah penerapan SetFit pada deteksi konten ofensif bahasa campur kode ber-sumber daya terbatas (Tamil-Inggris). | *Open Access* ACL Anthology (`2024.dravidianlangtech-1.6.pdf`) |
| **14** | **P22** | Hatvani & Yang (2025) | Mempelajari pemaduan BERT monolingual lokal (`huBERT`) ke dalam kerangka SetFit pada korpus toksisitas berukuran mini. | *Open Access* Repositori MTA REAL (`real.mtak.hu/id/eprint/228838/`) |
| **15** | **P21** | Bates & Gurevych (2024) | Memahami keterbatasan SetFit pada moderasi konten berketimpangan tinggi dan perluasan *nearest-neighbor* (LaGoNN). | *Open Access* ACL Anthology (`2024.eacl-long.17.pdf`) |
| **16** | **P31** | Huang et al. (2023) | Memahami titik temu antara adaptasi *sentence embedding* bergaya SetFit (*AdaSent*) dan *self-training* pada data tak berlabel. | *Open Access* ACL Anthology (`2023.emnlp-main.208.pdf`) |

### 3C. Pendekatan *Semi-Supervised* (*Pseudo-Labeling* & *Imbalanced SSL*)

| Urutan | ID | Penulis & Tahun | Fokus Utama & Kontribusi ke Metode | Status Akses |
| :---: | :---: | :--- | :--- | :--- |
| **17** | **P26** | Ludwig et al. (2024) | Memahami dinamika gagal-berhasilnya *pseudo-labeling* (*threshold* vs *ratio*, bias *teacher* ke kelas normal, pergeseran topik/rasio kebencian). | **Tersedia lokal (Full-text)**: `../paper_pendukung/Unraveling the Dynamics of Semi-Supervised Hate Speech Detection.md` |
| **18** | **P25** | Saifullah et al. (2024) | Memahami evolusi karya terdahulu penulis P01 (skema 5%/10%/20%) sekaligus celah metrik *Accuracy* tanpa Macro-F1. | **Tersedia lokal (Full-text)**: `../paper_pendukung/Automated Text Annotationt.md` |
| **19** | **P27** | Zia et al. (2022) | Mempelajari strategi *pseudo-label fine-tuning* untuk mengadaptasi Transformer monolingual target pada deteksi ujaran kebencian rendah label. | *Open Access* AAAI ICWSM / PMC (`10.1609/icwsm.v16i1.19402`) |
| **20** | **P28** | Gui et al. (2024) | Memetakan mekanisme kontrol bias kelas mayoritas pada algoritma SSL tidak seimbang (*long-tailed/step imbalance*). | Berbayar penerbit Springer (*Machine Learning* `10.1007/s10994-023-06344-7`) |

---

## 4. Prioritas 4 — Paper Evaluasi, Stabilitas *Random Seed*, & Generalisasi

| Urutan | ID | Penulis & Tahun | Fokus Utama & Kontribusi ke Protokol Evaluasi | Status Akses |
| :---: | :---: | :--- | :--- | :--- |
| **21** | **P36** | Mosbach, Andriushchenko, & Klakow (2021) | Justifikasi empiris mengapa *fine-tuning* BERT pada data kecil membutuhkan jadwal optimasi tepat dan beberapa *random seed*. | *Open Access* arXiv (`2006.04884.pdf`) |
| **22** | **P38** | Dror, Shlomov, & Reichart (2019) | Acuan uji perbandingan statistik berbasis distribusi skor multi-*seed* (*Almost Stochastic Order*) untuk menghindari bias skor tunggal. | *Open Access* ACL Anthology (`P19-1266.pdf`) |
| **23** | **P39** | Yin & Zubiaga (2021) | Acuan risiko kebocoran/bias korpus, pergeseran lintas-dataset, dan standar pelaporan Macro-F1 pada deteksi kebencian. | *Open Access* PeerJ CS / PMC (`10.7717/peerj-cs.598`) |
| **24** | **P32** | Hashmi, Yayilgan, & Abomhara (2025) | Referensi pembanding mutakhir *low-resource* lintas-paradigma (MAML vs *few-shot* pada bahasa Norwegia). | Belum terverifikasi OA terbuka (`10.1007/s40747-025-01808-w`) |

> [!TIP]
> **Rekomendasi Bahan Tambahan dari Cadangan Longlist (*Baca Opsional Bab II–III*):**
> - **P37** (Zhang et al., 2021) untuk rincian stabilisasi optimasi *few-sample BERT*.
> - **P40** (Opitz & Burst, 2019) untuk memperjelas definisi matematis Macro-F1 (*arithmetic mean of per-class F1*) dalam naskah Bab III.
> - **P29** (d'Sa et al., 2020) untuk hasil negatif embedding beku pada SSL ujaran kebencian.
