# Roadmap Penelitian

> Status: **DRAFT INTERNAL** — tanggal dan target `[PERLU DIKONFIRMASI DOSEN]`

| Fase | Kegiatan | Output | Target | Status |
|---|---|---|---|---|
| 0 | Setup repository | Struktur dan template dokumen | Selesai | Done |
| 1 | Pengajuan judul | [outline_pengajuan_judul.md](outline_pengajuan_judul.md) | Judul disetujui dosen `[PERLU DIKONFIRMASI]` | Draft siap bimbingan |
| 2 | Studi literatur | [../02_matriks_literatur/README.md](../02_matriks_literatur/README.md) | Matriks literatur terisi dari paper yang tersedia | Not started |
| 3 | Verifikasi gap | [research_gap.md](research_gap.md) | Daftar gap final yang disetujui dosen `[PERLU DIKONFIRMASI]` | Not started |
| 4 | Penetapan dataset | [../05_dataset/documentation/dataset_sources.md](../05_dataset/documentation/dataset_sources.md) | Dataset final, lisensi, skema label, dan hasil deduplication `[PERLU DIKONFIRMASI]` | Not started |
| 5 | Implementasi referensi | [../06_pemodelan/01_reference_implementation/README.md](../06_pemodelan/01_reference_implementation/README.md) | Implementasi acuan IndoBERT dan pseudo-labeling sesuai paper utama | Not started |
| 6 | Eksperimen 3 strategi | [../06_pemodelan/README.md](../06_pemodelan/README.md) | Hasil IndoBERT, SetFit, dan IndoBERT + pseudo-labeling pada 5%/10%/20% serta tiga random seed | Not started |
| 7 | Evaluasi & analisis | [../06_pemodelan/05_evaluation/README.md](../06_pemodelan/05_evaluation/README.md) | Tabel Macro-F1 mean ± std, metrik pendukung, dan confusion matrix | Not started |
| 8 | Penulisan Bab I–V | [../03_draft_ta/README.md](../03_draft_ta/README.md) | Draft naskah yang selaras dengan [rencana_penelitian.md](rencana_penelitian.md) | Not started |
| 9 | Revisi & finalisasi | [../04_bimbingan/README.md](../04_bimbingan/README.md) | Naskah final sesuai catatan bimbingan | Not started |

## Milestone Penting

- `[PERLU DIKONFIRMASI]` — seminar proposal.
- `[PERLU DIKONFIRMASI]` — ujian akhir.

## Rencana Eksperimen Ringkas

| Strategi | Proporsi data berlabel | Random seed | Metrik utama |
|---|---|---|---|
| IndoBERT supervised | 5%, 10%, 20% | tiga random seed `[PERLU DIKONFIRMASI]` | Macro-F1 |
| SetFit few-shot | 5%, 10%, 20% | tiga random seed `[PERLU DIKONFIRMASI]` | Macro-F1 |
| IndoBERT + pseudo-labeling | 5%, 10%, 20% | tiga random seed `[PERLU DIKONFIRMASI]` | Macro-F1 |

## Aturan

- Perbarui tabel setelah bimbingan; catat perubahan di [../04_bimbingan/log_revisi.md](../04_bimbingan/log_revisi.md).
- Jangan mengisi target dengan tanggal karangan.
- Jangan menandai fase sebagai selesai sebelum artefaknya tersedia di repository.
