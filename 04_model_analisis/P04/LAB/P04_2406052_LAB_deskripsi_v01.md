# Use Case Description LAB-UC11

| Elemen | Keterangan |
|---|---|
| **ID dan Nama** | LAB-UC11: Catat Pengembalian Peralatan[cite: 64] |
| **Sumber Kebutuhan** | LAB-R09 dan LAB-R10[cite: 65] |
| **Tujuan** | Pengembalian tercatat, status peminjaman, dan kondisi peralatan terbarui[cite: 65] |
| **Aktor Utama** | Petugas Laboratorium[cite: 65] |
| **Pemicu** | Petugas memilih fungsi pencatatan pengembalian dan menentukan peminjaman[cite: 65] |
| **Prasyarat** | Petugas telah terautentikasi; peminjaman terpilih berstatus Dipinjam[cite: 65] |
| **Pascakondisi Berhasil**| Pengembalian tercatat (tanggal dan kondisi); status menjadi Selesai[cite: 65] |
| **Pascakondisi Gagal** | Tidak ada pengembalian baru tercatat; status peminjaman tidak berubah[cite: 65] |
| **Include** | LAB-UC12: Periksa Kondisi Peralatan[cite: 65] |
| **Collaboration** | LAB-CO02: Catat Pengembalian Peralatan[cite: 65] |

**Alur Utama:**
1. **(Petugas)** Memilih peminjaman -> **(Sistem)** Menampilkan data & status[cite: 65].
2. **(Petugas)** Mengonfirmasi alat & jumlah -> **(Sistem)** Menampung konfirmasi[cite: 65].
3. **(Sistem)** Memeriksa status peminjaman harus "Dipinjam"[cite: 65].
4. **(Sistem)** Menjalankan LAB-UC12 (Periksa Kondisi Peralatan)[cite: 65].
5. **(Petugas)** Menyimpan pencatatan -> **(Sistem)** Menyimpan tanggal & kondisi, ubah status ke Selesai[cite: 65].
6. **(Petugas)** Melihat konfirmasi -> **(Sistem)** Menampilkan ringkasan pengembalian[cite: 65].

**Alur Alternatif:**
- **A1**: Status bukan Dipinjam (langkah 3): Sistem menolak pencatatan (Pascakondisi gagal)[cite: 65].
- **A2**: Kondisi Rusak Ringan/Berat (langkah 4): Sistem tetap menyimpan, menandai kondisi, tidak otomatis denda[cite: 65].
- **A3**: Jumlah alat tidak sesuai (langkah 2): Sistem meminta koreksi sebelum bisa disimpan[cite: 66].