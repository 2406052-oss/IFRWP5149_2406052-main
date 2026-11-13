# Use Case Description (SIA)

### SIA-UC03: Ajukan KRS
- **Tujuan:** Menyimpan data pengajuan KRS mahasiswa.
- **Aktor Utama:** Mahasiswa.
- **Pemicu:** Mahasiswa memilih menu pengajuan KRS.
- **Prasyarat:** Mahasiswa telah *login*; data mata kuliah tersedia.
- **Include:** SIA-UC04 (Validasi KRS)[cite: 49].
- **Extend:** SIA-UC05 (Unduh bukti pengajuan) jika [mahasiswa memilih unduh][cite: 49].
- **Extension Point:** Bukti KRS tersedia pada langkah konfirmasi[cite: 49].
- **Pascakondisi Berhasil:** KRS tersimpan dengan status "Menunggu persetujuan dosen wali"[cite: 48].
- **Pascakondisi Gagal:** Pengajuan tidak tersimpan di database sistem[cite: 48].
- **Alur Utama:** Mahasiswa membuka form -> Sistem menampilkan daftar matkul -> Mahasiswa memilih matkul dan *submit* -> Sistem memanggil SIA-UC04 -> Validasi berhasil, sistem menyimpan KRS -> Sistem menampilkan halaman konfirmasi -> Mahasiswa melihat konfirmasi.
- **Alur Alternatif:** Jika langkah pemanggilan SIA-UC04 menghasilkan validasi gagal (misal jadwal bentrok), sistem menampilkan pesan *error* dan KRS ditolak (tidak tersimpan)[cite: 48, 50].

### SIA-UC04: Validasi KRS
- **Tujuan:** Memeriksa keabsahan dan kelengkapan pengajuan KRS.
- **Pemicu:** Selalu dipanggil oleh SIA-UC03 saat *submit* KRS[cite: 48].
- **Alur Utama:** Sistem memeriksa kelengkapan data, mengecek prasyarat mata kuliah, dan memeriksa apakah ada benturan jadwal kelas[cite: 48].

### SIA-UC05: Unduh Bukti Pengajuan KRS
- **Tujuan:** Menyediakan *file* bukti pengajuan KRS untuk mahasiswa.
- **Pemicu:** Mahasiswa mengklik tombol unduh pada halaman konfirmasi SIA-UC03[cite: 48].
- **Alur Utama:** Sistem meng- *generate* bukti PDF pengajuan KRS -> Mahasiswa mengunduh *file* tersebut.

### SIA-UC06: Proses Keputusan KRS
- **Tujuan:** Menetapkan persetujuan atau penolakan pengajuan KRS mahasiswa.
- **Aktor Utama:** Dosen Wali.
- **Pemicu:** Dosen wali membuka daftar pengajuan KRS mahasiswa perwaliannya.
- **Alur Utama:** Dosen wali memilih mahasiswa -> Meninjau detail KRS -> Memberikan persetujuan atau penolakan beserta catatan -> Sistem memperbarui status KRS menjadi "Disetujui" atau "Ditolak"[cite: 48].