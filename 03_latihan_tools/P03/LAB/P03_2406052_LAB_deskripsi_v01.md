# Use Case Description (LAB)

| Elemen | Keterangan LAB-UC03 Ajukan Peminjaman |
|---|---|
| **Tujuan** | Menghasilkan pengajuan peminjaman yang tersimpan[cite: 45] |
| **Aktor utama** | Mahasiswa[cite: 45] |
| **Sumber kebutuhan**| LAB-R03 dan LAB-R04[cite: 45] |
| **Pemicu** | Mahasiswa memilih fungsi pengajuan peminjaman[cite: 45] |
| **Prasyarat** | Mahasiswa telah terautentikasi; data peralatan tersedia[cite: 45] |
| **Pascakondisi berhasil** | Pengajuan tersimpan dengan nomor dan status Menunggu keputusan[cite: 45] |
| **Pascakondisi gagal** | Tidak ada pengajuan baru yang berhasil tersimpan[cite: 45] |
| **Include** | LAB-UC04 Periksa ketersediaan[cite: 45] |
| **Extension point** | Bukti pengajuan tersedia, pada langkah 6[cite: 45] |
| **Extend** | LAB-UC05 jika [mahasiswa memilih cetak][cite: 45] |

**Alur Utama:**
1. **(Mahasiswa)** Membuka pengajuan -> **(Sistem)** Menampilkan formulir[cite: 45]
2. **(Mahasiswa)** Memilih alat, jumlah, rentang waktu, dan tujuan -> **(Sistem)** Menampung isian[cite: 45]
3. **(Mahasiswa)** Mengirim pengajuan -> **(Sistem)** Memeriksa kelengkapan data[cite: 45]
4. **(Sistem)** Menjalankan LAB-UC04 (Include)[cite: 45]
5. **(Sistem)** Jika tersedia, menyimpan pengajuan dan memberikan nomor[cite: 45]
6. **(Mahasiswa)** Melihat konfirmasi -> **(Sistem)** Menampilkan nomor dan status; mencapai *extension point*[cite: 45]
7. **(Mahasiswa)** Mengakhiri pengajuan -> **(Sistem)** Menutup proses pengajuan[cite: 45]