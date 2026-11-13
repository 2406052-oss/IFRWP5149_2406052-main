# Laporan Perbaikan Modul 2 (P02): Perbaikan Notasi Diagram

**Mata Kuliah:** Analisis dan Desain Berorientasi Objek  
**Topik:** Evaluasi dan Perbaikan Notasi Diagram Use Case  

---

Berdasarkan hasil peninjauan terhadap diagram yang telah dibuat, ditemukan beberapa kesalahan notasi dan logika sistem. Berikut adalah rincian perbaikan beserta alasannya:

### 1. Kesalahan Simbol pada "Lihat Jadwal Kuliah"
- **Temuan Kesalahan:** Fungsi "Lihat jadwal kuliah" digambarkan menggunakan simbol kotak biasa.
- **Alasan Perbaikan:** "Lihat jadwal kuliah" merupakan sebuah aktivitas (interaksi pengguna dengan sistem) yang berkedudukan sebagai *use case*. Menggambarkannya dengan kotak biasa akan membingungkan pembaca dan menyalahi standar konsistensi notasi UML. *Use case* harus selalu digambarkan menggunakan simbol oval/elips.

### 2. Kesalahan Relasi Aktor "Mahasiswa"
- **Temuan Kesalahan:** Terdapat garis penghubung (asosiasi) antara aktor "Mahasiswa" dengan *use case* "Kelola jadwal kuliah".
- **Alasan Perbaikan:** Proses pengelolaan jadwal melibatkan banyak pihak terkait serta terikat dengan berbagai aturan bisnis institusi akademik. Memberikan hak akses "kelola jadwal" kepada mahasiswa adalah sebuah kesalahan logika sistem. Aktor yang berwenang dan seharusnya terhubung dengan fungsi tersebut adalah **Petugas Akademik**. 

### 3. Kesalahan Identitas/Judul Diagram
- **Temuan Kesalahan:** Identitas diagram diberi judul "Sistem Laboratorium".
- **Alasan Perbaikan:** Penamaan judul tersebut sama sekali tidak selaras dengan konteks sistem yang sedang dibuat. Karena sistem yang dimodelkan berfokus pada penjadwalan akademik, maka judul diagram harus diubah menjadi **"Sistem Jadwal Kuliah"** agar relevan dan tidak melenceng dari batasan masalah.