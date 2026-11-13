Laporan Praktikum Modul 6: Activity Diagram

Mata Kuliah: Analisis dan Desain Berorientasi Objek

Modul: Pertemuan 6 - Activity Diagram: Dari Skenario ke Alur Aktivitas

A. Tujuan Pembelajaran

Menyusun alur utama activity diagram dari Skenario Normal dengan tepat satu initial node dan activity final node.

Mengubah Skenario Alternative menjadi cabang decision dengan guard yang lengkap dan mengembalikan cabang melalui merge.

Menggunakan fork dan join untuk proses yang berjalan paralel.

Mengelompokkan action ke dalam swimlane sesuai dengan aktor pada tabel skenario.

Menelusurkan setiap action pada activity diagram ke langkah tabel skenario Pertemuan 5.

B. Hasil Pengerjaan Studi Kasus (LAB)

Telah diselesaikan 7 activity diagram utama berdasarkan skenario Pertemuan 5:

LAB-UC01 (Lihat Ketersediaan): Alur baca tanpa perubahan data (swimlane Peminjam dan Sistem).

LAB-UC02 (Kelola Data): Percabangan 3 varian pengelolaan data yaitu tambah, ubah, dan hapus.

LAB-UC03 (Peminjaman): Alur peminjaman dengan langkah wajib (include) pemeriksaan ketersediaan.

LAB-UC05 (Cetak Bukti): Alur extend untuk pencetakan bukti pengajuan.

LAB-UC06 (Proses Keputusan): Tugas mandiri yang dikerjakan menggunakan swimlane Petugas Laboratorium dan Sistem.

LAB-UC11 (Pengembalian): Memuat proses baru dengan fork dan join untuk pemeriksaan fisik dan aksesori secara paralel.

LAB-UC07 (Lihat Laporan): Alur laporan fungsional dengan aktor Kepala Laboratorium.

Catatan: Seluruh berkas disimpan dengan format P06_<NIM>_LAB_<ARTEFAK>_v01 (.drawio dan .png) di dalam folder 04_model_analisis/P06/LAB/.

C. Hasil Tugas Mandiri (SIA)

Telah dibuat 1 activity diagram untuk proses Input Nilai Mata Kuliah sampai Lihat KHS:

Menggunakan 4 swimlane: Dosen, Sistem, Admin Akademik, Mahasiswa.

Memuat decision kelengkapan nilai dengan guard [lengkap] dan [belum lengkap].

Memuat fork dan join saat proses penerbitan KHS dan pengiriman pemberitahuan berjalan paralel.

Catatan: Berkas disimpan pada folder 04_model_analisis/P06/SIA/.

D. Checklist Kelengkapan Diagram

[☑️] Terdapat tepat satu initial node dan minimal satu activity final node.

[☑️] Setiap cabang decision memiliki guard bersyarat yang saling lepas.

[☑️] Pasangan fork selalu disatukan kembali oleh join.

[☑️] Setiap action ditempatkan pada swimlane aktor yang sesuai dengan tabel skenario.

[☑️] Keterlacakan terjaga: tidak ada fitur tambahan di luar tabel skenario Pertemuan 5.