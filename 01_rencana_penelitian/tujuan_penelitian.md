# Tujuan Penelitian

> Status: **DRAFT INTERNAL** — `[PERLU DIKONFIRMASI DOSEN]`

## Tujuan Umum

Membandingkan efektivitas dan kestabilan tiga strategi pembelajaran, yaitu supervised learning dengan IndoBERT, few-shot learning dengan SetFit, dan semi-supervised learning dengan IndoBERT + pseudo-labeling, untuk deteksi hate speech Bahasa Indonesia pada kondisi data berlabel terbatas.

## Tujuan Khusus (Rencana)

1. Mendokumentasikan kandidat dataset, lisensi, format label, dan keputusan akhir dataset yang digunakan. `[PERLU DIKONFIRMASI]`

2. Membangun protokol preprocessing, harmonisasi label, dan train/validation/test split yang dapat direproduksi. `[PROVISIONAL]`

3. Mengimplementasikan supervised learning dengan IndoBERT pada skenario 5%, 10%, dan 20% data berlabel. `[PROVISIONAL]`

4. Mengimplementasikan few-shot learning dengan SetFit pada konfigurasi sampel berlabel yang setara dengan ketiga skenario tersebut. `[PROVISIONAL]`

5. Mengimplementasikan semi-supervised learning dengan IndoBERT + pseudo-labeling menggunakan data tidak berlabel yang tersisa. `[PROVISIONAL]`

6. Membandingkan kinerja ketiga strategi menggunakan Macro-F1 sebagai metrik utama, dengan accuracy, precision, recall, dan confusion matrix sebagai pendukung. `[PROVISIONAL]`

7. Menganalisis konsistensi Macro-F1 pada tiga random seed melalui mean dan standard deviation. `[PERLU DIKONFIRMASI]`

8. Mengidentifikasi pendekatan yang paling efektif dan stabil pada setiap proporsi data berlabel. `[PROVISIONAL]`

## Manfaat (Rencana)

- Akademik: melengkapi perbandingan strategi supervised, few-shot, dan semi-supervised untuk hate speech Bahasa Indonesia dalam satu protokol eksperimen, serta menambahkan analisis variasi seed yang masih menjadi keterbatasan pada paper utama (Saifullah & Dreżewski, 2026).
- Praktis: memberikan pertimbangan pemilihan strategi ketika biaya anotasi tinggi dan data berlabel hanya tersedia dalam proporsi 5%, 10%, atau 20%.

## Aturan

- Setiap tujuan harus dapat diukur dari artefak di repository (kode, konfigurasi, tabel hasil, atau dokumen).
- Revisi tujuan dicatat di [../04_bimbingan/log_revisi.md](../04_bimbingan/log_revisi.md).
- Hindari pernyataan yang menyiratkan bahwa eksperimen telah selesai dilakukan.
