# Komponen Penelitian — Pemetaan

> Status: **PROVISIONAL** — [PERLU DIKONFIRMASI DOSEN]

| Komponen | Rencana | Status / Catatan |
|---|---|---|
| Input | Teks berbahasa Indonesia (postingan/komentar) | Domain `[PERLU DIVERIFIKASI]` |
| Output | Prediksi kelas hate speech | Skema label `[PERLU DIKONFIRMASI DOSEN]` |
| Dataset | Kandidat: IDHSD, HS_572, `[BELUM DIISI]` | Dataset final `[PERLU DIKONFIRMASI DOSEN]` |
| Preprocessing | Cleaning → deduplication → label harmonization → split | [../../05_dataset/documentation/preprocessing.md](../../05_dataset/documentation/preprocessing.md) |
| Model | IndoBERT; SetFit; pseudo-labeling | `[PROVISIONAL]` |
| Skenario | Proporsi label 5%/10%/20% × 3 strategi | `[PERLU DIKONFIRMASI DOSEN]` |
| Variabel independen | Strategi pembelajaran; proporsi data berlabel | `[PROVISIONAL]` |
| Variabel dependen | Kinerja klasifikasi (Macro-F1) | `[PERLU DIKONFIRMASI DOSEN]` |
| Variabel kontrol | Split, seed, preprocessing, evaluator | `[PROVISIONAL]` |
| Metrik evaluasi | Macro-F1 (utama), metrik pendukung | [indikator_evaluasi.md](indikator_evaluasi.md) |
| Hipotesis awal | Lihat di bawah | `[HIPOTESIS — BELUM DIVERIFIKASI]` |

## Hipotesis Awal

1. `[HIPOTESIS]` Penurunan proporsi label menurunkan Macro-F1 pada semua strategi.
2. `[HIPOTESIS]` SetFit lebih stabil daripada supervised pada proporsi label kecil.
3. `[HIPOTESIS]` Pseudo-labeling meningkatkan kinerja bila threshold dan filtering tepat.

Semua hipotesis di atas **belum** diuji dan **belum** disetujui.

## Alur Ketergantungan

```text
Input → Preprocessing → Dataset split → Sampling label → Model → Prediksi → Evaluasi
                              ↑ kontrol: seed, versi data, konfigurasi
```
