# Rumusan Masalah

> Status: **DRAFT INTERNAL** — `[PERLU DIKONFIRMASI DOSEN]`

## Pertanyaan Utama

Bagaimana performa dan kestabilan strategi supervised learning, few-shot learning, dan semi-supervised learning dalam deteksi hate speech Bahasa Indonesia ketika hanya tersedia 5%, 10%, dan 20% data berlabel?

## Sub-Pertanyaan (Rencana)

1. Bagaimana kinerja IndoBERT sebagai supervised learning untuk deteksi hate speech Bahasa Indonesia dengan 5%, 10%, dan 20% data berlabel? `[PROVISIONAL]`

2. Bagaimana kinerja SetFit sebagai few-shot learning pada konfigurasi sampel berlabel yang setara dengan ketiga proporsi tersebut? `[PROVISIONAL]`

3. Bagaimana pengaruh IndoBERT + pseudo-labeling terhadap kinerja pada proporsi label yang sama? `[PROVISIONAL]`

4. Apakah peringkat strategi tetap konsisten ketika diuji dengan tiga random seed dan dievaluasi menggunakan Macro-F1? `[PROVISIONAL]`

5. Apakah perbedaan antarstrategi perlu diuji secara statistik? `[PERLU DIKONFIRMASI DOSEN]`

## Definisi Operasional

| Istilah | Definisi sementara | Status |
|---|---|---|
| Hate speech | Kategori yang ditandai sebagai hate speech pada dataset final yang digunakan; skema label biner/multilabel masih harus ditetapkan. | `[PERLU DIKONFIRMASI DOSEN]` |
| Data berlabel terbatas | Proporsi 5%, 10%, dan 20% dari subset data latih yang digunakan untuk membangun model. | PROVISIONAL |
| Data tidak berlabel | Sisa data latih yang tidak diberikan label selama training awal dan dapat digunakan oleh strategi semi-supervised. | PROVISIONAL |
| Kinerja | Nilai Macro-F1 sebagai metrik utama; accuracy, precision, recall, dan confusion matrix sebagai pendukung. | PROVISIONAL |
| Kestabilan | Konsistensi Macro-F1 pada tiga random seed, diringkas dengan mean dan standard deviation. | `[PERLU DIKONFIRMASI]` |

## Aturan

- Gunakan kalimat tanya yang dapat dijawab dengan eksperimen.
- Hindari klaim hasil sebelum eksperimen dijalankan.
- Selaraskan dengan [identifikasi_masalah.md](identifikasi_masalah.md), [research_gap.md](research_gap.md), dan [tujuan_penelitian.md](tujuan_penelitian.md).
