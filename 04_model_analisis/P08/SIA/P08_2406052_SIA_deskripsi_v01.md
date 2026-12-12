# Class Diagram SIA (P08): Sistem Informasi Akademik

Sumber: SIA-R01 s.d. SIA-R12, skenario P03 s.d. P05, activity diagram P06.

| Kelas | Peran | Sumber |
|---|---|---|
| CivitasAkademika (abstrak) | Generalisasi Mahasiswa dan Dosen; melihat kalender akademik | SIA-R07 |
| Mahasiswa | Lihat jadwal, ajukan KRS, unduh bukti, lihat KHS | SIA-R01, R03, R05, R09 |
| Dosen | Input nilai; sebagai dosen wali memutuskan KRS; mengampu mata kuliah | SIA-R06, R08 |
| AdminAkademik | Kelola jadwal dan data mahasiswa (tambah, ubah, hapus); mengesahkan nilai | SIA-R02, R10, R11, P06 |
| KalenderAkademik | Kegiatan dan tanggal akademik | SIA-R07 |
| MataKuliah | Data mata kuliah, dosen pengampu, prasyarat | SIA-R04, R08 |
| JadwalKuliah | Hari, jam, ruang; periksaBentrok untuk validasi KRS | SIA-R01, R02, R04 |
| KRS dan DetailKRS | Pengajuan KRS, validasi, status, bukti, keputusan | SIA-R03 s.d. R06 |
| Nilai | Nilai per mata kuliah mahasiswa; status Tersimpan atau Dipublikasikan | SIA-R08 |
| KHS | Hasil studi per semester, hanya nilai terpublikasi | SIA-R09 |
| StatusKRS, StatusNilai | Enumerasi | SIA-R06, R08, R09 |

Asumsi dan catatan:
- Dosen wali dimodelkan sebagai peran Dosen (relasi Dosen ke KRS), bukan kelas terpisah.
- Pengesahan dan publikasi nilai oleh Admin Akademik diambil dari activity diagram P06 SIA.
- Pembayaran dan perancangan basis data di luar cakupan (batas sistem P04).
