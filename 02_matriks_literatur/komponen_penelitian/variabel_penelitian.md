# Variabel Penelitian

> Status: **PROVISIONAL** — [PERLU DIKONFIRMASI DOSEN]

## Variabel Independen

| Variabel | Operasionalisasi | Level/Nilai | Status |
|---|---|---|---|
| Strategi pembelajaran | Strategi yang dilatih | Supervised IndoBERT; SetFit; Pseudo-labeling | PROVISIONAL |
| Proporsi data berlabel | Persentase training label yang dipakai | 5%, 10%, 20% | PERLU DIKONFIRMASI DOSEN |

## Variabel Dependen

| Variabel | Operasionalisasi | Status |
|---|---|---|
| Kinerja klasifikasi | Macro-F1 pada test set | PERLU DIKONFIRMASI DOSEN |
| Stabilitas (opsional) | Rata-rata & standar deviasi antar seed | BELUM DIISI |

## Variabel Kontrol

| Variabel | Rencana kontrol | Status |
|---|---|---|
| Dataset & versi | Versi/sumber dicatat | PROVISIONAL |
| Train/val/test split | Split identik antar strategi | PROVISIONAL |
| Preprocessing | Protokol yang sama | PROVISIONAL |
| Random seed | `[BELUM DIISI]` | Perlu ditetapkan |
| Environment | Versi library & hardware dicatat | PROVISIONAL |
| Protokol evaluasi | Metrik dan implementasi yang sama | PROVISIONAL |

## Variabel Perancu (Potensial)

- `[HIPOTESIS]` Ketidakseimbangan kelas.
- `[HIPOTESIS]` Perbedaan panjang teks.
- `[HIPOTESIS]` Overlap antar sumber dataset.

## Aturan

- Setiap variabel harus muncul di konfigurasi eksperimen atau log hasil.
- Jangan mengubah definisi variabel di tengah eksperimen tanpa catatan di [../../04_bimbingan/log_revisi.md](../../04_bimbingan/log_revisi.md).
