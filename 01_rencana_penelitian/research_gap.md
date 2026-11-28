# Research Gap — Hipotesis Awal

> **PENTING:** Seluruh isi di bawah adalah **HIPOTESIS GAP** yang belum diverifikasi. Dilarang menyajikannya sebagai novelty definitif sebelum tinjauan literatur selesai dan disetujui dosen.

## 1. Hipotesis Gap 1 — Komparasi Tiga Strategi

`[HIPOTESIS — PERLU DIVERIFIKASI LANJUT]` Belum ditemukan studi yang membandingkan IndoBERT (supervised), SetFit (few-shot), dan IndoBERT + pseudo-labeling (semi-supervised) dalam satu protokol eksperimen yang sama untuk hate speech Bahasa Indonesia.

**Bukti pendukung yang tersedia:** Saifullah & Dreżewski (2026) membandingkan model lexical, neural dangkal, transformer, naive pseudo-labeling, dan baseline LLM, tetapi secara eksplisit menyebutkan bahwa baseline SetFit-style belum dimasukkan dan disarankan untuk penelitian lanjutan. Tunstall et al. (2022) memberikan dasar metode SetFit yang dapat dijadikan pembanding.

**Bukti penentang yang dicari:** studi lain yang sudah menggabungkan ketiga strategi tersebut pada korpus Bahasa Indonesia dengan protokol identik.

**Status verifikasi:** `[PERLU DIVERIFIKASI]`

## 2. Hipotesis Gap 2 — Proporsi Data Berlabel

`[HIPOTESIS — PERLU DIVERIFIKASI]` Perbandingan kinerja pada proporsi label 5%/10%/20% belum banyak dieksplorasi secara sistematis untuk komparasi tiga strategi yang direncanakan.

**Bukti pendukung:** Saifullah & Dreżewski (2026) dan Saifullah et al. (2024) menggunakan proporsi 5%, 10%, dan 20%, tetapi tidak membandingkan SetFit dengan IndoBERT supervised dan pseudo-labeling dalam satu protokol.

**Bukti penentang:** proporsi 5%/10%/20% sendiri sudah digunakan dalam literatur yang tersedia, sehingga klaim "belum dieksplorasi" tidak dapat dipertahankan tanpa pembatasan yang jelas.

**Status verifikasi:** `[PERLU DIVERIFIKASI]`

## 3. Hipotesis Gap 3 — Protokol Evaluasi

`[HIPOTESIS — PERLU DIVERIFIKASI]` Evaluasi pada penelitian terkait belum konsisten menggunakan Macro-F1 dan analisis variasi seed.

**Bukti pendukung:** Saifullah & Dreżewski (2026) menjadikan Macro-F1 sebagai metrik utama, tetapi eksperimennya menggunakan satu random seed dan merekomendasikan evaluasi multi-seed serta uji signifikansi. Tunstall et al. (2022) menggunakan 10 random training splits dan melaporkan rata-rata serta standar deviasi, menunjukkan bahwa pelaporan variasi dapat dilakukan.

**Bukti penentang yang dicari:** studi hate speech Bahasa Indonesia lain yang sudah melaporkan rata-rata, standar deviasi, dan uji signifikansi lintas seed.

**Kaitan dengan rencana ini:** penelitian yang direncanakan menggunakan tiga random seed dan merangkum Macro-F1 sebagai mean ± standard deviation.

**Status verifikasi:** `[PERLU DIVERIFIKASI]`

## 4. Cara Verifikasi

1. Lengkapi [../02_matriks_literatur/matriks_literatur/README.md](../02_matriks_literatur/matriks_literatur/README.md).
2. Review paper prioritas di [../02_matriks_literatur/review_paper/README.md](../02_matriks_literatur/review_paper/README.md).
3. Catat kutipan/bukti dan bandingkan dengan hipotesis di atas.
4. Ajukan rumusan gap final ke dosen; catat keputusan di [../04_bimbingan/riwayat_bimbingan.md](../04_bimbingan/riwayat_bimbingan.md).

## 5. Status Akhir

`[PERLU DIKONFIRMASI DOSEN]`
