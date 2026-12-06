# Rancangan Basis Data SILAKAN

Nama basis data: **db_silakan** (MySQL/MariaDB, karakter utf8mb4).

## Tabel `laporan`
| No | Kolom | Tipe Data | Keterangan |
|---|---|---|---|
| 1 | id | INT UNSIGNED, AUTO_INCREMENT | Kunci utama (PRIMARY KEY) |
| 2 | kode | VARCHAR(20), UNIQUE | Kode laporan, misalnya LPR-261206-482 |
| 3 | nama | VARCHAR(100) | Nama pelapor |
| 4 | email | VARCHAR(100) | Email pelapor |
| 5 | kategori | VARCHAR(30) | Salah satu kategori kerusakan |
| 6 | lokasi | VARCHAR(100) | Lokasi kerusakan |
| 7 | deskripsi | TEXT | Uraian kerusakan |
| 8 | status | ENUM('Baru','Diproses','Selesai'), bawaan 'Baru' | Status penanganan |
| 9 | dibuat_pada | DATETIME | Waktu laporan dibuat |

## Tabel `admin`
| No | Kolom | Tipe Data | Keterangan |
|---|---|---|---|
| 1 | id | INT UNSIGNED, AUTO_INCREMENT | Kunci utama |
| 2 | username | VARCHAR(50), UNIQUE | Nama pengguna untuk login |
| 3 | password | VARCHAR(255) | Hash password (password_hash), BUKAN password asli |

## Hubungan Antartabel
Kedua tabel berdiri sendiri (tidak saling berelasi). Ini sengaja dibuat
sederhana untuk pemula. Pengembangan lanjutan: tabel `kategori` terpisah yang
dihubungkan ke `laporan` dengan kunci tamu (foreign key).

## Kesesuaian dengan Data Dummy Tahap 2
Nama kolom tabel `laporan` sama dengan nama properti objek di
`assets/js/data-dummy.js` (kode, nama, kategori, lokasi, deskripsi, status,
dibuat_pada). Dengan begitu, saat Tahap 3 kita tinggal "mengganti sumber
data" dari array JavaScript ke tabel basis data.
