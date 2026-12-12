# Class Diagram LAB (P08): Peminjaman dan Pengembalian Peralatan Laboratorium

Sumber: LAB-R01 s.d. LAB-R11, skenario P03 s.d. P05, activity diagram P06.

| Kelas | Peran | Sumber |
|---|---|---|
| Peminjam (abstrak) | Generalisasi Mahasiswa dan Dosen; lihat ketersediaan dan ajukan peminjaman | LAB-R01, R03, R07 |
| Mahasiswa | Peminjam; mencetak bukti pengajuan | LAB-R04 |
| Dosen | Peminjam | LAB-R07 |
| PetugasLaboratorium | Mengelola peralatan, memutuskan pengajuan, mencatat pengembalian | LAB-R02, R05, R08, R09 |
| KepalaLaboratorium | Melihat laporan peminjaman | LAB-R06 |
| Peralatan | Data peralatan, ketersediaan, kondisi; operasi periksaKetersediaan | LAB-R01, R02, R08 |
| Peminjaman | Pengajuan: nomor, tanggal, keperluan, status | LAB-R03 |
| DetailPeminjaman | Peralatan dan jumlah pada satu pengajuan | LAB-R03 (alat dan jumlah) |
| Pengembalian | Tanggal, jumlah, kondisi saat kembali; periksaKondisi | LAB-R09, R10 |
| KondisiPeralatan, StatusPeminjaman | Enumerasi | LAB-R10, skenario P05 |

Asumsi dan catatan:
- Status Disetujui ditambahkan ke StatusPeminjaman (skenario P04: peminjaman disetujui lalu alat diambil).
- DetailPeminjaman dan jumlahDikembalikan adalah keputusan desain agar satu pengajuan dapat memuat beberapa alat dan jumlah.
- Draf lama memberi nama enumerasi status sebagai StatusPeralatan; di sini diganti StatusPeminjaman.
- Atribut dan operasi di luar kebutuhan (mis. lihatRiwayatPeminjaman) tidak dimasukkan demi keterlacakan.
