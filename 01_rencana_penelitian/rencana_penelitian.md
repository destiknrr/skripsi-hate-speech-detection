# **RENCANA PENELITIAN TUGAS AKHIR**

> Status: **DRAFT INTERNAL** — detail yang memerlukan persetujuan ditandai `[PERLU DIKONFIRMASI]` atau `[PERLU DIVERIFIKASI]`.

Nama : Desti Karmini Nurdatillah NPM : 237006001

Dosen Pembimbing 1 : Dr. Ir. Aradea, S.T., M.T.

Dosen Pembimbing 2 : Siti Yuliyanti, S.T., M.Kom.

# **Judul sementara:**

Analisis Komparatif Strategi Pembelajaran pada Deteksi Hate Speech Bahasa Indonesia dalam

Kondisi Low-Resource

**Bidang:** Natural Language Processing (NLP)

**Topik:** Deteksi _Hate Speech_ Bahasa Indonesia

# **Fokus Penelitian:**

1. IndoBERT sebagai supervised learning.

2. SetFit sebagai few-shot learning.

3. IndoBERT dengan pseudo-labeling sebagai semi-supervised learning.

4. Skenario data berlabel 5%, 10%, dan 20%.

5. Pengujian tiga random seed.

6. Macro-F1 sebagai metrik evaluasi utama.

# **A. Latar Belakang**

Perkembangan media sosial meningkatkan kemudahan masyarakat dalam menyampaikan pendapat, tetapi juga membuka peluang penyebaran ujaran kebencian (_hate speech_) secara luas. Kondisi ini mendorong perlunya sistem otomatis untuk mendeteksi hate speech agar proses identifikasi dapat dilakukan secara lebih efisien.

Dalam pengembangan sistem deteksi hate speech berbahasa Indonesia, salah satu tantangan yang dihadapi adalah keterbatasan data berlabel. Pendekatan _supervised learning_ membutuhkan data berlabel dalam jumlah memadai, sedangkan proses anotasi data teks membutuhkan waktu dan sumber daya. Selain itu, karakteristik bahasa informal, penggunaan slang, serta variasi konteks dapat memengaruhi kemampuan model dalam mengenali hate speech (Saifullah & Dreżewski, 2026; Pardede et al., 2026).

Beberapa pendekatan dapat digunakan untuk mengatasi keterbatasan tersebut, di antaranya _supervised learning_, _few-shot learning_, dan _semi-supervised learning_. Ketiganya memiliki mekanisme pembelajaran yang berbeda dalam memanfaatkan data berlabel maupun tidak berlabel. SetFit, misalnya, dirancang untuk klasifikasi dengan sedikit data berlabel melalui fine-tuning Sentence Transformer secara contrastive tanpa prompt (Tunstall et al., 2022). Sementara itu, pseudo-labeling memanfaatkan data tidak berlabel melalui seleksi prediksi yang dianggap reliabel; karakteristik data tidak berlabel dan strategi seleksinya dapat memengaruhi hasil (Ludwig et al., 2024; Saifullah et al., 2024). Oleh karena itu, diperlukan penelitian komparatif untuk mengetahui pendekatan yang lebih efektif dalam kondisi ketersediaan data berlabel yang berbeda.

# **B. Referensi Utama Penelitian**

**Judul paper:** _A Hybrid Feature-Enhanced IndoBERT Framework with Controlled Semi-Supervised Learning for Low-Resource Indonesian Hate Speech Detection_

**Penulis:** Shoffan Saifullah dan Rafał Dreżewski

**Tahun:** 2026

**Jurnal:** Applied Sciences, 16(13), 6478. **DOI:** 10.3390/app16136478

**Indeksasi:** Scopus (Q2) — `[PERLU DIVERIFIKASI]`

**Ringkasan Penelitian:**

Paper tersebut mengembangkan pendekatan deteksi _hate speech_ Bahasa Indonesia menggunakan IndoBERT yang dikombinasikan dengan fitur linguistik dan _controlled semi-supervised learning_. Penelitian menguji skenario keterbatasan data berlabel sebesar 5%, 10%, dan 20%.

**Temuan paper tersebut, bukan hasil penelitian yang direncanakan:** pendekatan yang diusulkan memperoleh Macro-F1 sebesar 0,7946 pada skenario 5%, 0,8232 pada skenario 10%, dan 0,8633 pada skenario 20% (Saifullah & Dreżewski, 2026). Paper ini memberikan dasar untuk mengembangkan penelitian lanjutan melalui perbandingan dengan pendekatan _few-shot learning_ dan evaluasi kestabilan hasil menggunakan beberapa random seed.

# **C. Research Gap**

| Kelompok Penelitian | Referensi | Temuan |
|---|---|---|
| Few-Shot Learning | Tunstall et al. (2022) | SetFit dikembangkan untuk klasifikasi dengan sedikit data berlabel menggunakan Sentence Transformer dan pembelajaran kontrastif tanpa prompt. |
| Pembelajaran alternatif untuk hate speech Indonesia | Pardede et al. (2026) | MAML dibandingkan dengan supervised learning pada klasifikasi multilabel HSAL berbahasa Indonesia. |
| Semi-Supervised Learning | Saifullah et al. (2024); Ludwig et al. (2024) | Strategi pseudo-labeling dan karakteristik data tidak berlabel memengaruhi hasil deteksi. |
| Low-resource hate speech Indonesia | Saifullah & Dreżewski (2026) | IndoBERT + controlled SSL dievaluasi pada 5%, 10%, dan 20% data berlabel, tetapi memiliki keterbatasan evaluasi multi-seed dan belum menyertakan baseline SetFit. |

Research gap utama:

Penelitian sebelumnya telah mengembangkan berbagai pendekatan untuk deteksi hate speech, termasuk supervised learning, meta-learning, dan semi-supervised learning. Pada konteks bahasa Indonesia, penelitian terbaru telah menerapkan controlled semi-supervised learning untuk mengatasi keterbatasan data berlabel. Namun, sumber yang tersedia menunjukkan bahwa baseline SetFit belum dimasukkan dan evaluasi kestabilan masih terbatas karena menggunakan satu random seed (Saifullah & Dreżewski, 2026). Oleh karena itu, penelitian ini diarahkan untuk membandingkan pendekatan supervised learning, few-shot learning, dan semi-supervised learning pada beberapa proporsi data berlabel, disertai pengujian berulang untuk menganalisis efektivitas dan kestabilan setiap pendekatan. Status gap ini masih `[PERLU DIVERIFIKASI]` melalui tinjauan literatur lanjutan dan `[PERLU DIKONFIRMASI DOSEN]`.

# **D. Rumusan Masalah**

1. Bagaimana perbandingan performa _supervised learning_, _few-shot learning_, dan _semi-supervised learning_ dalam mendeteksi hate speech bahasa Indonesia pada kondisi keterbatasan data berlabel?

2. Bagaimana pengaruh perubahan proporsi data berlabel sebesar 5%, 10%, dan 20% terhadap performa masing-masing pendekatan?

3. Pendekatan manakah yang menghasilkan performa paling efektif dan stabil berdasarkan hasil pengujian tiga random seed?

# **E. Tujuan Penelitian**

1. Membandingkan performa pendekatan _supervised learning_, _few-shot learning_, dan _semi-supervised learning_ pada deteksi hate speech bahasa Indonesia.

2. Menganalisis pengaruh proporsi data berlabel terhadap performa masing-masing pendekatan.

3. Mengidentifikasi pendekatan yang paling efektif dan stabil berdasarkan kondisi ketersediaan data berlabel.

# **F. Metode Penelitian**

Penelitian direncanakan menggunakan pendekatan eksperimen komparatif dengan membandingkan tiga strategi pembelajaran.

| **Pendekatan** | **Metode yang diusulkan** | **Penjelasan** |
|---|---|---|
| Supervised Learning | IndoBERT | Model dilatih menggunakan data berlabel pada setiap skenario proporsi. |
| Few-Shot Learning | SetFit | Model dilatih menggunakan sejumlah kecil data berlabel dengan pendekatan contrastive learning dan classification head. |
| Semi-Supervised Learning | IndoBERT + Pseudo-Labeling | Model memanfaatkan data berlabel dan data tidak berlabel melalui pemberian label otomatis pada sampel yang memenuhi kriteria seleksi. |

Konfigurasi pseudo-labeling yang digunakan dalam penelitian ini, misalnya ambang kepercayaan dan kuota per kelas, masih `[PERLU DIKONFIRMASI]`; acuan dari Saifullah & Dreżewski (2026) tidak serta-merta diadopsi tanpa keputusan dosen.

# **G. Dataset dan Perangkat Penelitian**

**Dataset kandidat:**

1. IDHSD (_Indonesian Hate Speech Detection Dataset_).

2. HS-572.

3. RE (_Racism and Ethnic-related dataset_).

4. IndoToxic2024 sebagai kandidat dataset tambahan untuk pengujian eksternal, jika label dan karakteristik datanya sesuai. `[PERLU DIVERIFIKASI]`

Dataset utama perlu ditentukan setelah pemeriksaan ketersediaan, lisensi, format label, distribusi kelas, dan kemungkinan duplikasi.

**Skenario eksperimen:**

| **Skenario** | **Data berlabel** | **Data tidak berlabel** |
|---|---|---|
| 1 | 5% | 95% |
| 2 | 10% | 90% |
| 3 | 20% | 80% |

Setiap pendekatan akan diuji menggunakan pembagian data dan data pengujian yang sama. Pengujian direncanakan menggunakan tiga random seed agar hasil tidak hanya bergantung pada satu pembagian data. Nilai konkret ketiga seed masih `[PERLU DIKONFIRMASI]`.

# **H. Evaluasi dan Analisis Hasil**

Metrik evaluasi yang direncanakan:

1. Macro-F1 Score: metrik utama untuk mengukur performa dengan memperhatikan setiap kelas.

2. Accuracy: mengukur ketepatan prediksi secara keseluruhan.

3. Precision: mengukur ketepatan prediksi pada suatu kelas.

4. Recall: mengukur kemampuan model mengenali sampel dari suatu kelas.

5. Confusion Matrix: melihat pola kesalahan klasifikasi.

6. Mean dan Standard Deviation: mengukur rata-rata performa dan kestabilan antar-random seed.

Analisis akan difokuskan pada:

1. Perbandingan performa ketiga pendekatan pada setiap proporsi data berlabel.

2. Perubahan performa ketika jumlah data berlabel bertambah.

3. Konsistensi performa model pada tiga random seed.

4. Kelebihan dan keterbatasan setiap pendekatan dalam kondisi _low-resource_.

# **I. Kontribusi yang Diharapkan**

Kontribusi akademis:

1. Memberikan hasil evaluasi komparatif tiga strategi pembelajaran untuk deteksi hate speech bahasa Indonesia.

2. Memberikan gambaran pengaruh jumlah data berlabel terhadap efektivitas setiap pendekatan.

3. Menambahkan analisis kestabilan hasil eksperimen melalui tiga random seed.

Kontribusi praktis:

1. Memberikan pertimbangan pemilihan strategi pembelajaran ketika data berlabel terbatas.

2. Menjadi referensi dalam pengembangan sistem deteksi hate speech bahasa Indonesia pada kondisi _low-resource_.

# **J. Referensi**

- Ludwig, F., Alves Pinto, A., Dolos, K., & Zesch, T. (2024). _Unraveling the Dynamics of Semi-Supervised Hate Speech Detection: The Impact of Unlabeled Data Characteristics and Pseudo-Labeling Strategies_. Findings of EACL 2024, 1974–1986.

- Pardede, J., Irawadi, G. J., & Milenio, R. M. (2026). _Improving multilabel classification of hate speech and abusive language in Indonesian using MAML_. TELKOMNIKA, 24(2), 549–563. https://doi.org/10.12928/TELKOMNIKA.v24i2.27332

- Saifullah, S., & Dreżewski, R. (2026). _A Hybrid Feature-Enhanced IndoBERT Framework with Controlled Semi-Supervised Learning for Low-Resource Indonesian Hate Speech Detection_. Applied Sciences, 16(13), 6478. https://doi.org/10.3390/app16136478

- Saifullah, S., Dreżewski, R., Dwiyanto, F. A., Aribowo, A. S., Fauziah, Y., & Cahyana, N. H. (2024). _Automated Text Annotation Using a Semi-Supervised Approach with Meta Vectorizer and Machine Learning Algorithms for Hate Speech Detection_. Applied Sciences, 14, 1078. https://doi.org/10.3390/app14031078

- Tunstall, L., Reimers, N., Jo, U. E. S., Bates, L., Korat, D., Wasserblat, M., & Pereg, O. (2022). _Efficient Few-Shot Learning Without Prompts_. NeurIPS 2022.
