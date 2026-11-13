# Laporan Review & Uji Konsistensi (Modul P03)

## A. Uji Konsistensi Model SIA (Langkah 7)
Berdasarkan pengujian keselarasan antara Diagram dan Use Case Description untuk kasus SIA (KRS), didapatkan hasil sebagai berikut:
1. **Validasi berhasil dan mahasiswa tidak mengunduh bukti:** Konsisten. Diagram dan deskripsi menunjukkan SIA-UC04 berjalan, pengajuan tersimpan, dan SIA-UC05 (Unduh bukti) tidak terpanggil karena bersifat opsional (extend)[cite: 48, 49, 50].
2. **Validasi gagal:** Konsisten. Sesuai deskripsi alur alternatif, jika SIA-UC04 (Validasi KRS) gagal (misal jadwal bentrok), maka pengajuan dibatalkan dan tidak tersimpan[cite: 48, 49, 50].
3. **Validasi berhasil dan mahasiswa memilih mengunduh bukti:** Konsisten. Sistem menyimpan pengajuan lalu mencapai *extension point*, kemudian memicu fungsi SIA-UC05 karena kondisi terpenuhi[cite: 48, 49, 50].

## B. Checklist Validasi Artefak
Saya telah memeriksa kelengkapan dan kebenaran seluruh *deliverable* untuk kasus LAB maupun SIA dengan hasil berikut:
- [x] Setiap aktor mempunyai interaksi yang jelas[cite: 50].
- [x] Use case sesuai kebutuhan dan berada di dalam batas sistem[cite: 50].
- [x] Relasi `<<include>>` mengarah ke perilaku yang disertakan (Arah panah dari *Base* ke *Included*)[cite: 50].
- [x] Relasi `<<extend>>` mengarah ke use case dasar (Arah panah dari *Extending* ke *Base*)[cite: 50].
- [x] *Extension point* dicatat/diletakkan pada use case dasar[cite: 50].
- [x] Kondisi *extend* tercantum secara eksplisit dalam diagram/catatan dan deskripsi[cite: 50].
- [x] Pengajuan dipastikan tetap berhasil meskipun tanpa perilaku tambahan (*extend*)[cite: 50].
- [x] Prasyarat (seperti harus *login*) dibedakan dari perilaku `<<include>>`[cite: 50].
- [x] Alur alternatif dalam deskripsi telah menjelaskan skenario kegagalan dan hasil akhirnya[cite: 50].
- [x] Diagram dan deskripsi memakai nama serta ID yang konsisten (sama)[cite: 50].
- [x] Berkas sumber (`.drawio`) dapat dibuka kembali dan disunting[cite: 50].
- [x] Hasil ekspor gambar (`.png`) sesuai dengan versi sumber terkini[cite: 50].