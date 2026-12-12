# Component Diagram SIA: Sistem Informasi Akademik

Sumber: SIA-R01 s.d. SIA-R12, use case SIA-UC01 s.d. SIA-UC13, class diagram P08, activity diagram P06 SIA.

## Komponen dan antarmuka

| Komponen | Antarmuka disediakan | Antarmuka dibutuhkan | Use case / sumber |
|---|---|---|---|
| Portal Mahasiswa | - | IKalenderAkademik, IJadwalKuliah, IKRS, IKHS | UC01, UC03, UC05, UC07, UC09 |
| Portal Dosen | - | IKalenderAkademik, INilai, IKRS | UC06, UC07, UC08 |
| Portal Admin Akademik | - | IJadwalKuliah, IDataMahasiswa, INilai | UC02, UC10 s.d. UC13, P06 (pengesahan nilai) |
| Layanan Kalender Akademik | IKalenderAkademik | IAksesData | UC07 |
| Layanan Jadwal dan Mata Kuliah | IJadwalKuliah, IMataKuliah | IAksesData | UC01, UC02 |
| Layanan KRS | IKRS | IJadwalKuliah, IMataKuliah, IAksesData | UC03 s.d. UC06 (validasi, bukti, keputusan) |
| Layanan Nilai | INilai | IKRS, IMataKuliah, INotifikasi, IAksesData | UC08, P06 |
| Layanan KHS | IKHS | INilai, IAksesData | UC09 |
| Layanan Data Mahasiswa | IDataMahasiswa | IKRS, IAksesData | UC10 s.d. UC13 |
| Layanan Notifikasi | INotifikasi | - | P06 (pemberitahuan hasil studi) |
| Basis Data SIA | IAksesData | - | Penyimpanan data |

## Catatan
- Pembagian komponen mengikuti kelompok kelas pada class diagram P08.
- Layanan KHS hanya mengambil nilai berstatus Dipublikasikan melalui INilai.
- Layanan Data Mahasiswa memakai IKRS untuk memeriksa data akademik aktif sebelum penghapusan.
- Autentikasi di luar cakupan (asumsi P04: pengguna sudah login); skema basis data tidak dibahas.
- Dependensi semua layanan ke IAksesData digambar sebagai satu panah dari Lapisan Layanan agar diagram terbaca.
