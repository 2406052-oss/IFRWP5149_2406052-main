# Use Case Description SIA-UC08 & SIA-UC09

### SIA-UC08: Input Nilai Mata Kuliah
- **Tujuan**: Menyimpan nilai akhir mata kuliah mahasiswa ke dalam sistem.
- **Aktor Utama**: Dosen (Khusus pengampu matkul)[cite: 70, 72].
- **Pemicu**: Dosen membuka halaman penilaian kelas yang diampunya.
- **Prasyarat**: Dosen terautentikasi dan merupakan pengampu resmi mata kuliah tersebut[cite: 72].
- **Collaboration**: SIA-CO01 (Input Nilai Mata Kuliah)[cite: 72].
- **Pascakondisi Berhasil**: Nilai mahasiswa tersimpan dalam sistem.
- **Pascakondisi Gagal**: Nilai tidak tersimpan ke dalam database.
- **Alur Utama**: Dosen memilih kelas -> Sistem menampilkan daftar mahasiswa -> Dosen memasukkan nilai -> Sistem memvalidasi rentang nilai -> Sistem menyimpan nilai -> Sistem menampilkan konfirmasi.
- **Alur Alternatif**: Jika nilai yang diinput di luar rentang sah (misal huruf X atau angka >100), sistem menolak dan menampilkan pesan error (Pascakondisi gagal)[cite: 72].

### SIA-UC09: Lihat KHS (Kartu Hasil Studi)
- **Tujuan**: Menampilkan KHS mahasiswa untuk semester tertentu.
- **Aktor Utama**: Mahasiswa[cite: 70].
- **Prasyarat**: Nilai pada semester tersebut sudah dipublikasikan secara resmi oleh akademik[cite: 70, 71].
- **Collaboration**: SIA-CO02 (Lihat KHS)[cite: 72].
- **Alur Utama**: Mahasiswa memilih menu KHS -> Memilih semester -> Sistem mengecek status publikasi -> Sistem menampilkan nilai KHS.