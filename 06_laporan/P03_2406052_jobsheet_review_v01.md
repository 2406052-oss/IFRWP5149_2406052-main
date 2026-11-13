# Laporan Review & Uji Konsistensi (Modul P03)

## A. Uji Konsistensi Model SIA (Langkah 7)

Berdasarkan pengujian keselarasan antara Diagram dan Use Case Description untuk kasus SIA (KRS), didapatkan hasil sebagai berikut:

1. [x]Validasi berhasil dan mahasiswa tidak mengunduh bukti: Konsisten. Diagram dan deskripsi menunjukkan SIA-UC04 berjalan, pengajuan tersimpan, dan SIA-UC05 (Unduh bukti) tidak terpanggil karena bersifat opsional (extend).
2. [x]Validasi gagal: Konsisten. Sesuai deskripsi alur alternatif, jika SIA-UC04 (Validasi KRS) gagal (misal jadwal bentrok), maka pengajuan dibatalkan dan tidak tersimpan.
3. [x]Validasi berhasil dan mahasiswa memilih mengunduh bukti: Konsisten. Sistem menyimpan pengajuan lalu mencapai extension point, kemudian memicu fungsi SIA-UC05 karena kondisi terpenuhi.

## B. Checklist Validasi Artefak

Saya telah memeriksa kelengkapan dan kebenaran seluruh deliverable untuk kasus LAB maupun SIA dengan hasil berikut:

- [☑️]Setiap aktor mempunyai interaksi yang jelas.
- [☑️]Use case sesuai kebutuhan dan berada di dalam batas sistem.
- [☑️]Relasi `<<include>>` mengarah ke perilaku yang disertakan (Arah panah dari Base ke Included).
- [☑️]Relasi `<<extend>>` mengarah ke use case dasar (Arah panah dari Extending ke Base).
- [☑️]Extension point dicatat/diletakkan pada use case dasar.
- [☑️]Kondisi extend tercantum secara eksplisit dalam diagram/catatan dan deskripsi.
- [☑️]Pengajuan dipastikan tetap berhasil meskipun tanpa perilaku tambahan (extend).
- [☑️]Prasyarat (seperti harus login) dibedakan dari perilaku `<<include>>`.
- [☑️]Alur alternatif dalam deskripsi telah menjelaskan skenario kegagalan dan hasil akhirnya.
- [☑️]Diagram dan deskripsi memakai nama serta ID yang konsisten (sama).
- [☑️]Berkas sumber (`.drawio`) dapat dibuka kembali dan disunting.
- [☑️]Hasil ekspor gambar (`.png`) sesuai dengan versi sumber terkini.