# Aturan Penulisan & Integritas Akademik (Workspace `skripsi-hate-speech-detection`)

Aturan ini berlaku saat menyusun, merevisi, atau memformat dokumen akademik menggunakan skill `academic-docs`:

1. **Acuan Tertinggi:** Seluruh dokumen Usulan Penelitian (UP), Laporan Tugas Akhir, dan Artikel Ilmiah wajib mengikuti `00_pedoman/pedoman tugas akhir.pdf` dan `00_pedoman/CHECKLIST_DAN_VERIFIKASI_PEDOMAN_TA.md`.
2. **Privasi Identitas di Repository Publik:** Jangan menuliskan nama lengkap mahasiswa, NPM/NIM, kontak pribadi, atau path lokal mesin ke dalam file konfigurasi, template, maupun draft publik yang di-commit ke Git. Gunakan placeholder resmi (`[NAMA LENGKAP MAHASISWA]`, `[NPM]`) kecuali saat men-generate berkas ekspor lokal di luar Git atas permintaan pengguna.
3. **Pelestarian Status Provisional:** Jangan mengubah penanda `[PROVISIONAL]`, `[BELUM DIISI]`, `[PERLU DIVERIFIKASI]`, `[PERLU DIKONFIRMASI DOSEN]`, atau `[HIPOTESIS]` menjadi keputusan final tanpa bukti persetujuan tertulis dari pengguna/catatan bimbingan di `04_bimbingan/`.
4. **Larangan Fabrikasi:** Jangan mengarang sitasi, DOI, hasil eksperimen, metrik evaluasi, konfigurasi hyperparameter, atau klaim literatur. Rujukan dan angka hanya boleh berasal dari berkas terverifikasi di `07_referensi/`, `05_dataset/`, dan `06_pemodelan/`.
5. **Integritas Ruang Kerja:** Jangan mengubah substansi penelitian di `01_rencana_penelitian/`, dataset di `05_dataset/`, atau kode eksperimen di `06_pemodelan/` saat mengerjakan tugas dokumentasi akademik.
