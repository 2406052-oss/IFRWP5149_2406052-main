# Skenario & Kebutuhan LAB

## 1. Skenario
Mahasiswa mengajukan peminjaman peralatan dengan memilih alat, jumlah, dan rentang waktu. Sistem memeriksa ketersediaan. Jika tersedia dan data lengkap, sistem menyimpan pengajuan berstatus menunggu keputusan. Pada tampilan konfirmasi, mahasiswa dapat memilih mencetak bukti pengajuan. Petugas mengelola data peralatan serta menyetujui atau menolak pengajuan. Kepala laboratorium melihat laporan peminjaman[cite: 43].

## 2. Kebutuhan & Aturan Bisnis
- LAB-R01: Mahasiswa dapat melihat ketersediaan peralatan[cite: 43].
- LAB-R02: Petugas dapat mengelola data peralatan[cite: 43].
- LAB-R03: Mahasiswa dapat mengajukan peminjaman; sistem memeriksa ketersediaan sebelum menyimpan pengajuan[cite: 43].
- LAB-R04: Mahasiswa dapat mencetak bukti pada konfirmasi pengajuan jika memilihnya[cite: 43].
- LAB-R05: Petugas dapat menetapkan persetujuan atau penolakan pengajuan[cite: 43].
- LAB-R06: Kepala lab dapat melihat laporan peminjaman[cite: 43].
- **Batas Sistem:** Sistem mencatat informasi; perpindahan fisik alat tidak terjadi di dalam perangkat lunak[cite: 43].
- **Asumsi:** Pengajuan yang diterima berstatus "Menunggu keputusan", bukan otomatis "Disetujui"[cite: 43].

## 3. Katalog & Relasi Use Case
| ID | Nama Use Case | Aktor | Keterangan Relasi |
|---|---|---|---|
| LAB-UC01 | Lihat ketersediaan peralatan | Mahasiswa | Fungsi utama mahasiswa[cite: 44] |
| LAB-UC02 | Kelola data peralatan | Petugas Lab | Fungsi utama petugas[cite: 44] |
| LAB-UC03 | Ajukan peminjaman | Mahasiswa | Fungsi utama. **Include:** LAB-UC04. **Extend:** LAB-UC05[cite: 44, 45] |
| LAB-UC04 | Periksa ketersediaan | (Sistem) | Bagian validasi pengajuan (selalu dipanggil oleh UC03)[cite: 44, 45] |
| LAB-UC05 | Cetak bukti pengajuan | Mahasiswa | Perilaku tambahan (hanya jika mahasiswa memilih cetak pada UC03)[cite: 44, 45] |
| LAB-UC06 | Proses keputusan peminjaman | Petugas Lab | Fungsi utama petugas[cite: 44] |
| LAB-UC07 | Lihat laporan peminjaman | Kepala Lab | Fungsi utama kepala lab[cite: 44] |