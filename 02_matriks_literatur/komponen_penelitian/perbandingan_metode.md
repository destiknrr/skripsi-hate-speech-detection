# Perbandingan Metode

> Status: **PROVISIONAL** — [PERLU DIKONFIRMASI DOSEN]. Deskripsi berikut adalah rencana, bukan hasil perbandingan.

| Aspek | Supervised (IndoBERT) | Few-shot (SetFit) | Semi-supervised (Pseudo-labeling) |
|---|---|---|---|
| Ide utama | Fine-tuning pretrained transformer | Sentence-pair training + classifier head | Model label data unlabeled berdasar confidence |
| Data berlabel | Proporsi 5%/10%/20% `[PROVISIONAL]` | Sampel per kelas `[BELUM DIISI]` | Proporsi awal `[PROVISIONAL]` |
| Data unlabeled | Tidak direncanakan `[PROVISIONAL]` | Tidak direncanakan `[PROVISIONAL]` | `[BELUM DIISI]` |
| Parameter kunci | LR, epoch, batch size `[BELUM DIISI]` | K per class, encoder, epoch `[BELUM DIISI]` | Threshold, iterasi, class balancing `[BELUM DIISI]` |
| Risiko | Overfitting pada label sedikit | Sensitivitas pemilihan sampel | Confirmation bias/error propagation |
| Kontrol evaluasi | Split & seed sama | Split & seed sama | Split & seed sama |

## Yang Belum Dibandingkan

- `[HIPOTESIS — PERLU DIVERIFIKASI]` Kinerja pada proporsi label identik.
- `[HIPOTESIS — PERLU DIVERIFIKASI]` Stabilitas terhadap random seed.
- `[HIPOTESIS — PERLU DIVERIFIKASI]` Perilaku pada distribusi kelas tidak seimbang.

## Sumber

- [../review_paper/01_saifullah_drezewski_2026.md](../review_paper/01_saifullah_drezewski_2026.md)
- [../review_paper/02_tunstall_2022.md](../review_paper/02_tunstall_2022.md)
- [../review_paper/03_ludwig_2024.md](../review_paper/03_ludwig_2024.md)
- [../review_paper/04_pardede_2026.md](../review_paper/04_pardede_2026.md)

## Aturan

Jangan menuliskan metode mana yang "terbaik" sebelum eksperimen dan analisis selesai.
