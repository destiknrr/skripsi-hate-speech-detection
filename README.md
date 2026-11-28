# Analisis Komparatif Strategi Pembelajaran pada Deteksi Hate Speech Bahasa Indonesia dengan Keterbatasan Data Berlabel

> **Status:** PROVISIONAL — seluruh judul, pendekatan, skenario, dan metrik belum disetujui dosen pembimbing.

Landing page repository skripsi: rencana penelitian, tinjauan literatur, draft naskah, bimbingan, dataset, pemodelan, hasil eksperimen, dan referensi.

## 1. Informasi Umum

| Item | Isi |
|---|---|
| Bidang | Natural Language Processing (NLP), text classification |
| Topik | Deteksi hate speech Bahasa Indonesia dengan data berlabel terbatas |
| Judul | Analisis Komparatif Strategi Pembelajaran pada Deteksi Hate Speech Bahasa Indonesia dengan Keterbatasan Data Berlabel — `[PROVISIONAL]` |
| Metrik utama | Macro-F1 — `[PERLU DIKONFIRMASI DOSEN]` |
| Status rancangan | Perencanaan awal |

## 2. Deskripsi Penelitian

Penelitian ini merencanakan perbandingan tiga strategi pembelajaran untuk deteksi hate speech Bahasa Indonesia ketika jumlah data berlabel sangat terbatas: supervised learning dengan IndoBERT, few-shot learning dengan SetFit, dan semi-supervised learning berbasis pseudo-labeling. Perbandingan direncanakan pada beberapa proporsi data berlabel (5%, 10%, 20%) dengan Macro-F1 sebagai metrik utama.

Seluruh detail di atas bersifat sementara dan dapat berubah setelah bimbingan serta verifikasi literatur.

## 3. Research Objective (Sementara)

- Mengidentifikasi masalah keterbatasan data berlabel pada deteksi hate speech Bahasa Indonesia.
- Membandingkan kinerja IndoBERT, SetFit, dan pseudo-labeling pada proporsi label yang sama. — `[PROVISIONAL]`
- Menganalisis pengaruh proporsi data berlabel terhadap kinerja tiap strategi. — `[PROVISIONAL]`
- Mendokumentasikan protokol evaluasi yang reproducible. — `[PROVISIONAL]`

## 4. Pendekatan yang Direncanakan

| Strategi | Model / Metode | Catatan |
|---|---|---|
| Supervised Learning | IndoBERT | `[PROVISIONAL]` |
| Few-Shot Learning | SetFit | `[PROVISIONAL]` |
| Semi-Supervised Learning | Pseudo-labeling | `[PROVISIONAL]` |

Proporsi data berlabel: 5%, 10%, 20% — `[PERLU DIKONFIRMASI DOSEN]`.

## 5. Gambaran Metodologi

```text
Literatur & gap (hipotesis)
  → Dataset (original → cleaning → deduplication → harmonization → split)
  → Skenario proporsi label (5% / 10% / 20%)
  → Pemodelan (supervised | few-shot | semi-supervised)
  → Evaluasi (Macro-F1, per-class, seed variation)
  → Analisis & dokumentasi hasil
```

Detail: [metodologi_penelitian.md](01_rencana_penelitian/metodologi_penelitian.md) dan [06_pemodelan/README.md](06_pemodelan/README.md).

## 6. Struktur Direktori

| Direktori | Fungsi |
|---|---|
| [01_rencana_penelitian](01_rencana_penelitian/README.md) | Rencana, rumusan masalah, metodologi, roadmap |
| [02_matriks_literatur](02_matriks_literatur/README.md) | Matriks literatur, review paper, komponen penelitian |
| [03_draft_ta](03_draft_ta/README.md) | Draft skripsi Bab I–V dan naskah akhir |
| [04_bimbingan](04_bimbingan/README.md) | Riwayat bimbingan, catatan, dan log revisi |
| [05_dataset](05_dataset/README.md) | Dataset mentah/olahan, split, dan dokumentasi |
| [06_pemodelan](06_pemodelan/README.md) | Kode, konfigurasi, eksperimen, dan evaluasi |
| [07_referensi](07_referensi/README.md) | BibTeX, daftar referensi, dan PDF paper |
| [configs](configs/README.md) | Template konfigurasi eksperimen YAML |

## 7. Progress Penelitian

- [x] Setup struktur repository dan templat dokumentasi
- [ ] Verifikasi judul dan ruang lingkup dengan dosen pembimbing
- [ ] Finalisasi latar belakang, masalah, dan tujuan
- [ ] Pengumpulan dan verifikasi literatur prioritas
- [ ] Verifikasi hipotesis research gap
- [ ] Penetapan dataset final dan lisensinya — `[PERLU DIKONFIRMASI DOSEN]`
- [ ] Protokol preprocessing dan split data
- [ ] Verifikasi keberadaan source code referensi
- [ ] Implementasi tiga pendekatan pemodelan
- [ ] Evaluasi dan analisis hasil
- [ ] Penulisan draft Bab I–V
- [ ] Revisi dan finalisasi naskah

## 8. Teknologi yang Direncanakan

| Kategori | Rencana | Status |
|---|---|---|
| Bahasa | Python 3.10+ | `[PROVISIONAL]` |
| Model | IndoBERT, SetFit / Sentence Transformer | `[PROVISIONAL]` |
| ML framework | PyTorch + Transformers, scikit-learn | `[PROVISIONAL]` |
| Notebook | Jupyter | `[PROVISIONAL]` |
| Tracking | Logging JSON/CSV atau WandB opsional | `[PROVISIONAL]` |
| Environment | pip `requirements.txt` / Conda `environment.yml` | `[PROVISIONAL]` |

Dependensi final belum ditetapkan; lihat [requirements.txt](requirements.txt).

## 9. Reproducibility

Prinsip yang direncanakan:

- Catat random seed, versi dataset, strategi split, versi model, hyperparameter, versi library, dan environment pada setiap eksperimen. — lihat [experiment_summary/README.md](06_pemodelan/06_experiment_results/experiment_summary/README.md)
- Simpan konfigurasi eksperimen dalam YAML; gunakan template di [configs](configs/README.md). Konfigurasi final belum dibuat karena metodologi belum disetujui.
- Jangan commit dataset berlisensi terbatas, model weight besar, credential, atau cache Hugging Face. Lihat [.gitignore](.gitignore).
- Pisahkan kode referensi penulis lain dari kode eksperimen sendiri di [01_reference_implementation](06_pemodelan/01_reference_implementation/README.md).

## 10. Catatan Penting

Seluruh rancangan bersifat **PROVISIONAL**. Metafora "gap" yang tertulis merupakan **hipotesis gap** dan harus diverifikasi terhadap literatur sebelum diklaim sebagai kontribusi. File bertanda `[BELUM DIISI]`, `[PERLU DIVERIFIKASI]`, `[PERLU DIKONFIRMASI DOSEN]`, dan `[PROVISIONAL]` sengaja disiapkan sebagai template.
