# Identifikasi Masalah

> Status: **DRAFT INTERNAL** — `[PERLU DIKONFIRMASI DOSEN]`

## 1. Konteks

Deteksi hate speech Bahasa Indonesia menghadapi tantangan karena teks media sosial bersifat informal, mengandung slang, singkatan, campuran bahasa, dan variasi ejaan. Karakteristik tersebut menyulitkan model ketika hanya tersedia sedikit data berlabel (Saifullah & Dreżewski, 2026). Pada dataset HSAL berbahasa Indonesia, ketidakseimbangan kelas juga menjadi masalah, terutama untuk label minoritas (Pardede et al., 2026).

Penelitian terdahulu telah menggunakan pendekatan supervised, semi-supervised, dan meta-learning. Saifullah & Dreżewski (2026) menguji skenario 5%, 10%, dan 20% data berlabel pada korpus gabungan yang setelah penghapusan duplikat berisi 14.184 sampel. Saifullah et al. (2024) juga menggunakan proporsi 5%, 10%, dan 20% dalam anotasi semi-supervised berbasis self-learning. Temuan tersebut menjadi konteks, bukan hasil dari penelitian yang direncanakan.

## 2. Masalah Utama

Masalah utama adalah bagaimana memilih strategi pembelajaran yang efektif ketika data berlabel untuk deteksi hate speech Bahasa Indonesia sangat terbatas. Secara lebih spesifik:

1. Proses anotasi manual membutuhkan waktu, biaya, dan konsistensi penilaian; keterbatasan ini menjadi motivasi penggunaan pendekatan semi-supervised dan few-shot (Saifullah et al., 2024; Tunstall et al., 2022).
2. Model supervised konvensional berpotensi mengalami penurunan kinerja ketika jumlah label kecil dan distribusi kelas tidak seimbang (Saifullah & Dreżewski, 2026; Pardede et al., 2026).
3. Pseudo-labeling dapat memanfaatkan data tidak berlabel, tetapi hasilnya bergantung pada karakteristik data dan strategi seleksi pseudo-label (Ludwig et al., 2024).
4. SetFit menawarkan alternatif few-shot tanpa prompt, namun belum menjadi baseline dalam paper utama yang tersedia (Tunstall et al., 2022; Saifullah & Dreżewski, 2026).

Angka proporsi 5%, 10%, dan 20% berasal dari protokol paper yang tersedia. Dataset final untuk penelitian ini masih `[PERLU DIKONFIRMASI]`.

## 3. Dampak

Jika strategi pembelajaran dipilih tanpa perbandingan yang adil, hasil deteksi dapat bias terhadap kelas mayoritas, tidak stabil antar pembagian data, atau hanya optimal pada satu tingkat ketersediaan label. Dalam konteks moderasi konten, false negative dapat menyebabkan ujaran berbahaya tidak terdeteksi, sedangkan false positive dapat menyebabkan konten normal tertindas. Oleh karena itu, Macro-F1 dijadikan metrik utama karena memberikan bobot yang sama pada setiap kelas.

## 4. Penyebab yang Diduga

`[HIPOTESIS — PERLU DIVERIFIKASI]` Perubahan kecil pada subset data berlabel dapat memengaruhi batas keputusan model dalam kondisi low-resource, sehingga hasil dari satu random seed tidak cukup untuk menggambarkan kestabilan pendekatan. Hipotesis ini selaras dengan catatan Saifullah & Dreżewski (2026) bahwa eksperimen mereka menggunakan satu random seed dan disarankan untuk diperluas dengan evaluasi berulang.

`[HIPOTESIS — PERLU DIVERIFIKASI]` Keunggulan suatu strategi mungkin bergantung pada proporsi label: pendekatan berbasis statistik atau embedding dapat lebih stabil pada label sangat sedikit, sedangkan pendekatan dengan lebih banyak komponen memerlukan supervisi minimum sebelum keunggulannya muncul. Pola ini dilaporkan sebagai temuan paper utama, bukan sebagai hasil penelitian ini.

## 5. Pertanyaan Penunjang

- Apakah kinerja supervised menurun tajam saat label sangat sedikit? `[HIPOTESIS — PERLU DIVERIFIKASI]`
- Apakah SetFit lebih stabil pada sampel kecil dibandingkan fine-tuning supervised? `[HIPOTESIS — PERLU DIVERIFIKASI]`
- Apakah pseudo-labeling memberi perbaikan pada proporsi label yang sama? `[HIPOTESIS — PERLU DIVERIFIKASI]`
- Apakah peringkat strategi tetap konsisten pada tiga random seed? `[HIPOTESIS — PERLU DIVERIFIKASI]`

## 6. Batasan Identifikasi

- Domain dan platform data: `[PERLU DIVERIFIKASI]`
- Skema label final: biner atau multilabel `[PERLU DIKONFIRMASI DOSEN]`
- Definisi operasional hate speech: `[PERLU DIKONFIRMASI DOSEN]`
- Nilai random seed dan prosedur pemilihan seed: `[PERLU DIKONFIRMASI]`

## Aturan

Setiap pernyataan masalah harus memiliki referensi di [../07_referensi/daftar_referensi.md](../07_referensi/daftar_referensi.md) atau ditandai sebagai hipotesis.
