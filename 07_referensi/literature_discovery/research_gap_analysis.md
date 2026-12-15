# Analisis Kritis dan Kesenjangan Penelitian (*Research Gap Analysis*)

Analisis ini menyintesis temuan **40 kandidat literatur (*longlist*)** dan **24 paper terpilih (*shortlist*)** untuk menjawab delapan pertanyaan kritis penelitian tanpa melebih-lebihkan klaim di luar bukti yang terverifikasi.

> [!IMPORTANT]
> **Prinsip Pembacaan Bukti & Status Provisional:**
> 1. Seluruh kutipan angka kinerja dalam dokumen ini diambil langsung dari *full-text* lokal (**P01, P13, P18, P25, P26**) atau abstrak/ringkasan indeks terverifikasi lainnya sebagaimana tercatat di [literature_longlist.csv](./literature_longlist.csv).
> 2. Klaim kesenjangan dipilah ketat menjadi tiga kategori: **(a) Belum ditemukan dalam penelusuran**, **(b) Belum dibahas oleh paper tertentu**, dan **(c) Terbukti menjadi celah eksplisit dalam cakupan literatur yang diperiksa**.
> 3. Implikasi terhadap rencana tugas akhir tetap berstatus `[PROVISIONAL]` sampai ditetapkan bersama dosen pembimbing.

---

## 1. Sintesis Komparatif Berdasarkan Pertanyaan Kritis

### 1.1 Pendekatan Paling Dominan untuk Indonesian Hate Speech Detection
Berdasarkan sintesis sistematis Ibrohim & Budi (**P04**, *Heliyon* 2023) dan studi empiris 2021–2026:
- **Fase awal (2017–2020):** Didominasi pembelajaran mesin klasik (RFDT, SVM, Naive Bayes) berbasis n-gram, fitur leksikal, dan kamus normalisasi slang (`new_kamusalay.csv`) seperti pada **P03** (Alfina et al., 2017) dan **P02** (Ibrohim & Budi, 2019).
- **Fase kontemporer (2021–2026):** Bergeser ke *fine-tuning* **Transformer pra-latih bahasa Indonesia** terutama **IndoBERT** (**P11**), **IndoBERTweet** (**P12**), dan **IndoRoBERTa** — baik secara langsung maupun melalui kombinasi hibrida BiLSTM/BiGRU (**P13, P15**), *parameter-efficient fine-tuning* LoRA (**P14**), ensemble *soft-voting* (**P06**), dan integrasi fitur + *semi-supervised* (**P01**).

### 1.2 Strategi Penanganan Keterbatasan Data Berlabel (*Low-Resource*)
Literatur yang diperiksa menempuh empat jalur utama, masing-masing dengan keterbatasan tersendiri:
1. **Augmentasi Data Sintetis & Terjemahan Balik:** Kaunang et al. (**P14**) memakai *back-translation* pada domain kecil Instagram (572 menjadi 1.144 sampel), sedangkan Pamungkas et al. (**P08**) memakai parafrase GPT pada tweet campur kode (`JV-ID`, `SN-ID`). Keduanya rentan terhadap pergeseran semantik dan ketergantungan pada model generatif.
2. **Semi-Supervised Learning / Pseudo-Labeling:** Saifullah et al. (**P25**) menerapkan *self-learning* ML klasik, disusul Saifullah & Dreżewski (**P01**) dengan *controlled SSL* berbasis peluruhan ambang ($\tau_0=0,95 \to \tau_{min}=0,85$) dan kuota seimbang `1:1`. Sementara itu, Ludwig et al. (**P26**) dan Gui et al. (**P28**) memperlihatkan bahwa *pseudo-labeling* sensitif terhadap bias *teacher* ke kelas mayoritas dan pergeseran rasio kebencian antara data berlabel dan tak berlabel.
3. **Meta-Learning (MAML / Proto-MAML):** Mozafari et al. (**P24**), Awal et al. (**P35**), Hashmi et al. (**P32**), dan Pardede et al. (**P13**) mengeksplorasi *meta-learning* untuk adaptasi cepat/kelas minoritas. Menariknya, **P13** justru membuktikan pada korpus Indonesia bahwa MAML belum tentu mengungguli pelatihan konvensional secara keseluruhan (Macro-F1 `0,7685` vs `0,7797`, waktu latih 2–3,5× lebih lama).
4. **Contrastive Few-Shot Sentence Embeddings (SetFit):** Tunstall et al. (**P18**) memperkenalkan SetFit pada $N=8$ dan $N=64$ sampel per kelas, kemudian diterapkan pada konten ofensif Tamil-Inggris (**P20**), komentar toksik Hungaria (**P22**, `huBERT-SetFit`), dan moderasi konten berbahasa Inggris (**P21**).

### 1.3 Apakah Supervised, Few-Shot, dan Semi-Supervised Pernah Dibandingkan Secara Langsung?
- **Dalam cakupan literatur ujaran kebencian Indonesia yang diperiksa:** **Belum ditemukan** studi *peer-reviewed* yang membandingkan ketiga paradigma tersebut (**Supervised IndoBERT**, **Few-Shot SetFit**, dan **Semi-Supervised Pseudo-Labeling**) secara langsung di atas dataset, pemisahan data, dan protokol evaluasi yang identik.
  - **P01** membandingkan *Supervised* (IndoBERT/ML/DL/LLM) melawan *Semi-Supervised* (`Controlled SSL`) pada rasio 5%, 10%, dan 20%, **tetapi tanpa menyertakan baseline SetFit**.
  - **P13** membandingkan *Supervised* konvensional melawan MAML, **tetapi pada split penuh 80/10/10 dan tanpa SSL maupun SetFit**.
  - **P06** membandingkan arsitektur *Supervised* tunggal vs ensemble, **tanpa menguji rezim minim label**.
- **Di luar ranah ujaran kebencian Indonesia:** Di ranah klasifikasi kalimat umum Inggris, **AdaSent** (**P31**, EMNLP 2023) dan **HAST** (**P33**, EMNLP 2024) telah menelaah titik temu antara *sentence embedding* bergaya SetFit dan *self-training*/*active learning*. Namun keduanya tidak mengevaluasi tugas ujaran kebencian Indonesia berketimpangan kelas maupun membandingkan ketiga paradigma murni pada rezim persentase berlabel 5%/10%/20%.

### 1.4 Status Penerapan SetFit pada Hate Speech Bahasa Indonesia
Penting untuk membedakan tingkat kepastian klaim:
- **Terbukti belum dibahas pada paper utama (P01):** Pada Bagian 5.8 (baris 1348 *full-text* lokal) dan Bagian 6 (baris 1372), Saifullah & Dreżewski (2026) secara eksplisit menyatakan bahwa integrasi atau pembandingan dengan metode *few-shot* berbasis *sentence-embedding* seperti **SetFit** (dengan rujukan model seperti `all-nusabert-large-v4` atau `indo-sentence-bert-large`) belum dilakukan dalam kerangka mereka dan direkomendasikan sebagai riset lanjutan.
- **Belum ditemukan dalam penelusuran jurnal/prosiding terverifikasi:** Pencarian terstruktur di ACL Anthology, IEEE Xplore, SpringerLink, ScienceDirect, Google Scholar/Semantic Scholar, serta portal SINTA **belum menemukan** publikasi artikel jurnal atau prosiding konferensi terverifikasi yang menguji SetFit khusus pada ujaran kebencian Bahasa Indonesia. *(Catatan: Penelusuran web sempat mendeteksi kecocokan kata kunci SetFit + IndoBERT pada domain repositori tugas akhir universitas Indonesia, tetapi bukan artikel jurnal/prosiding tertelaah sejawat sehingga dieksklusi sesuai kriteria kualitas).*
- **Sudah terbukti diterapkan pada bahasa non-Indonesia:** SetFit telah berhasil diujikan pada konten ofensif Tamil-Inggris (**P20**), komentar toksik Hungaria (**P22**), dan moderasi konten bahasa Inggris/multibahasa (**P21**). Artinya, celah riset terletak pada **penerapan dan pembandingan empirisnya di korpus Bahasa Indonesia berketimpangan kelas**, bukan ketiadaan metode SetFit di domain toksisitas secara global.

### 1.5 Evaluasi Pengaruh Proporsi Data Berlabel
- **P01** (2026) dan **P25** (2024) secara eksplisit memvariasikan rasio label **5%, 10%, dan 20%**. Menariknya, kedua temuan menunjukkan dinamika non-trivial: pada **P25**, akurasi ML justru tampak lebih tinggi pada 5% dibanding 20%, sedangkan pada **P01** (Tabel 5–6), pada kondisi sangat terbatas **5%**, varian `IndoBERT + TF-IDF-SVD` tanpa SSL (`0,7990`) sedikit melampaui `Full Hybrid + SSL` (`0,7946`). Hal ini membuktikan bahwa **manfaat *pseudo-labeling* pada rasio berlabel amat kecil (5%) tidak otomatis positif** karena risiko bias guru awal (*confirmation bias*, sejalan dengan analisis **P26** dan **P28**).
- Sebagian besar penelitian Indonesia lain (**P06, P13, P15–P17**) masih memakai porsi latih penuh, sedangkan **P18** (SetFit) memakai jumlah sampel mutlak per kelas ($N=8, N=64$) alih-alih rasio proporsional dari korpus timpang.

### 1.6 Penggunaan Multi-*Seed*, Analisis Stabilitas, dan Ketidaksetaraan Perbandingan
- **Penggunaan *random seed* tunggal masih dominan di Indonesia:** **P01** memakai `seed=42` tunggal dan **P13** memakai `seed=99` tunggal (meski **P13** menambahkan uji Wilcoxon antar-6 konfigurasi pada *seed* yang sama). Hanya **P06** (*Jurnal RESTI* 2026) di antara studi HS Indonesia yang telah melaporkan rata-rata + deviasi baku lintas *seed* (`0,898 ± 0,003`) dan uji berpasangan, itu pun pada porsi data latih penuh.
- **Kerentanan stabilitas pada rezim data sedikit:** **P36** (Mosbach et al., 2021) dan **P37** (Zhang et al., 2021) membuktikan bahwa *fine-tuning* BERT pada data kecil mengalami variansi besar antar-*seed* akibat masalah optimasi awal, sedangkan **P38** (Dror et al., 2019) menegaskan bahwa membandingkan model neural dari satu skor tunggal berisiko menyesatkan. Di ranah SetFit sendiri, **P18** membuktikan perlunya 10 *random splits* dengan deviasi standar besar (`±4,9` pada $N=8$).
- **Ketidaksetaraan dataset, label, definisi metrik, dan temuan audit lokal:**
  1. *Perbedaan korpus dan skema label:* **P03** (713 biner 100%-konsensus), **P02/P13** (13.169 multi-label 12–13 kelas), **P25** (13.169 YouTube 3 kelas), **P01** (14.184 gabungan biner hasil deduplikasi), **P06** (Superset 14.306 biner), dan **P05** (IndoDiscourse 28.477 multi-aspek) tidak dapat dibandingkan langsung skor mentahnya tanpa penyelarasan split dan skema label (**P39**).
  2. *Perbedaan metrik dan rumus:* **P25** hanya melaporkan *Accuracy* tanpa Macro-F1; **P13** menunjukkan `MAML_4` unggul tipis pada Micro-F1 (`0,8412` vs `0,8402`) tetapi tertinggal pada Macro-F1 (`0,7685` vs `0,7797`); sementara **P40** (Opitz & Burst, 2019) membuktikan bahwa definisi Macro-F1 yang berbeda dapat membalik peringkat pengklasifikasi pada kelas timpang.
  3. *Temuan audit replikabilitas lokal pada P01:* Catatan lokal `PENJELASAN_REPO.md` di repositori ini mengidentifikasi bahwa berkas `sota_baseline_comparison.csv` pendamping **P01** mencatat Macro-F1 20% sebesar `0,8435` (berbeda dari `0,8633` di teks artikel) serta menemukan `107` duplikat `clean_text` (`38` kelompok lintas *split*). Temuan ini memperkuat urgensi pembersihan duplikasi/kebocoran sebelum evaluasi lintas-paradigma (**P39**).

---

## 2. Pemetaan Kandidat *Research Gap* Berbasis Bukti

| Kode | Kandidat *Research Gap* | Bukti Pendukung Literatur | Klasifikasi Klaim |
| :---: | :--- | :--- | :--- |
| **G1** | **Belum adanya perbandingan empiris terkontrol antara Supervised (IndoBERT), Few-Shot (SetFit), dan Semi-Supervised (*Pseudo-Labeling*) pada deteksi ujaran kebencian Bahasa Indonesia dengan kondisi data, pemecahan split, dan rasio label rendah yang seragam.** | **P01** hanya membandingkan Supervised vs Controlled SSL (5%/10%/20%) tanpa SetFit (diakui eksplisit pada Bagian 5.8 & 6). **P18, P20–P22** membuktikan efektivitas SetFit di bahasa lain tanpa SSL atau Bahasa Indonesia. | *Belum ditemukan dalam penelusuran* pada studi HS Indonesia; *terbukti belum dibahas* pada **P01**. |
| **G2** | **Ketiadaan bukti empiris kinerja dan perilaku SetFit menggunakan *sentence transformer* Bahasa Indonesia pada data ujaran kebencian tidak seimbang.** | **P20** (Tamil-Inggris), **P22** (`huBERT-SetFit`), dan **P21** (moderasi Inggris) memberi indikasi awal keberhasilan SetFit, namun **P01** menegaskan SetFit dengan model kalimat lokal Indonesia belum dievaluasi. | *Belum ditemukan dalam penelusuran* pada jurnal/prosiding terverifikasi. |
| **G3** | **Minimnya analisis stabilitas multi-*random seed* (rata-rata, simpangan baku, variasi antar-*seed*, dan uji statistik berpasangan/ASO) pada rezim *low-resource* 5%–20% di Indonesia.** | **P01** memakai 1 *seed* (`42`), **P13** memakai 1 *seed* (`99`), **P25** tanpa multi-*seed*. Padahal **P36, P37, P38** dan **P18** membuktikan variansi tinggi antar-*seed* di data sedikit, dan **P06** baru menerapkannya pada data latih penuh. | *Terbukti belum dibahas* pada **P01, P13, P25**; *belum ditemukan* pada studi HS Indonesia rasio 5%–20%. |
| **G4** | **Ketidakkonsistenan efek *pseudo-labeling* pada rasio berlabel sangat kecil (5%) vs menengah (20%) saat berhadapan dengan ketidakseimbangan kelas dan potensi kebocoran duplikat korpus gabungan.** | Pada **P01** (Tabel 6), di rasio 5% varian tanpa SSL (`0,7990`) mengungguli Full Hybrid+SSL (`0,7946`). **P26** dan **P28** menjelaskan mekanisme kegagalan akibat bias *teacher* dan pergeseran distribusi. Audit lokal mencatat 107 duplikat `clean_text`. | *Didukung temuan empiris langsung* pada *full-text* **P01**, **P26**, dan **P39**. |
| **G5** | **Evaluasi lintas-paradigma sering membandingkan skor di korpus/skema berbeda tanpa penyelarasan metrik (Macro-F1 rata-rata per kelas, F1 kelas minoritas HS, dan uji pada dataset eksternal independen seperti *IndoDiscourse*).** | **P25** memakai *Accuracy* saja; **P01** belum menguji pada korpus eksternal di luar korpus gabungan (Bagian 5.8); **P05** (*IndoDiscourse*, evolusi *IndoToxic2024*) menyediakan 28.477 teks eksternal baru namun belum dipakai sebagai uji lintas-korpus SSL/SetFit. | *Terbukti menjadi keterbatasan eksplisit* pada **P01** dan **P25**; diperkuat kerangka **P39 & P40**. |

---

## 3. Implikasi terhadap Rancangan Penelitian `[PROVISIONAL]`

Berangkat dari bukti literatur tanpa menetapkan metodologi final secara sepihak, implikasi yang relevan untuk didiskusikan pada tahap bimbingan adalah:
1. **Kesetaraan Kondisi Eksperimen:** Jika rancangan komparatif tiga paradigma (**Supervised IndoBERT**, **Few-Shot SetFit**, dan **Semi-Supervised *Pseudo-Labeling***) dijalankan pada proporsi 5%, 10%, dan 20%, seluruh paradigma sebaiknya berbagi *train/val/test split*, definisi Macro-F1 per kelas (**P40**), dan pembersihan duplikat (*deduplication*) yang identik guna menghindari bias kebocoran (**P39**).
2. **Evaluasi Multi-*Seed* dan Statistik:** Penambahan beberapa *random seed* disertai pelaporan *mean ± std*, skor per kelas (`HS` vs `Non-HS`), serta uji signifikansi non-parametrik atau ASO (**P06, P13, P38**) langsung menjawab keterbatasan utama **P01** dan **P36–P37**.
3. **Kewaspadaan Pemilihan *Backbone* & SetFit:** Mengingat **P01** menyarankan model kalimat lokal untuk SetFit dan **P12/P06** menunjukkan kekuatan `IndoBERTweet` di teks media sosial Indonesia, pemilihan *backbone* SetFit maupun perbandingan tambahan dengan `IndoBERTweet` perlu dikonfirmasi lebih lanjut pada tahap perencanaan eksperimen final.
4. **Pemutakhiran Rujukan Korpus Eksternal:** Penyebutan *IndoToxic2024* pada dokumen rencana penelitian awal perlu diselaraskan dengan publikasi resminya sebagai **IndoDiscourse** (**P05**, *Findings of ACL 2025*).
