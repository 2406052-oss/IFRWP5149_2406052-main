# Skenario & Kebutuhan SIA (KRS)

## 1. Skenario
Mahasiswa mengajukan KRS dengan memilih mata kuliah. Setiap pengajuan menjalankan validasi KRS yang memeriksa kelengkapan, prasyarat mata kuliah, dan benturan jadwal. Jika validasi berhasil, sistem menyimpan pengajuan berstatus menunggu persetujuan dosen wali. Pada konfirmasi penyimpanan, mahasiswa dapat memilih mengunduh bukti pengajuan. Dosen wali menyetujui atau menolak KRS dan memberikan catatan keputusan[cite: 48].

## 2. Kebutuhan & Aturan Bisnis
- SIA-R03: Mahasiswa dapat mengajukan KRS[cite: 48].
- SIA-R04: Sistem memvalidasi KRS sebagai bagian pengajuan[cite: 48].
- SIA-R05: Mahasiswa dapat mengunduh bukti jika memilihnya pada konfirmasi pengajuan[cite: 48].
- SIA-R06: Dosen wali dapat memproses persetujuan atau penolakan KRS[cite: 48].
- **Asumsi:** Pengguna telah terautentikasi. Data matkul dan prasyarat tersedia. Validasi gagal berarti KRS tidak tersimpan. KRS tersimpan belum tentu disetujui[cite: 48].

## 3. Katalog & Relasi Use Case
| ID | Nama Use Case | Aktor | Keterangan Relasi |
|---|---|---|---|
| SIA-UC03 | Ajukan KRS | Mahasiswa | Fungsi pengajuan. **Include:** SIA-UC04. **Extend:** SIA-UC05[cite: 49] |
| SIA-UC04 | Validasi KRS | (Sistem) | Bagian mutlak dari validasi pengajuan (Include dari UC03)[cite: 49] |
| SIA-UC05 | Unduh bukti pengajuan | Mahasiswa | Perilaku tambahan opsional (Extend dari UC03)[cite: 49] |
| SIA-UC06 | Proses keputusan KRS | Dosen Wali | Fungsi utama Dosen Wali untuk verifikasi KRS[cite: 49] |