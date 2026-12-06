# Dokumen Kebutuhan SILAKAN

## 1. Latar Belakang
Di kampus sering ada fasilitas rusak: lampu mati, keran bocor, kursi patah,
Wi-Fi putus. Selama ini mahasiswa melapor secara lisan sehingga laporan mudah
terlupa dan pelapor tidak tahu apakah kerusakan sudah ditangani. SILAKAN
(Sistem Laporan Kerusakan Fasilitas) dibuat agar laporan tercatat rapi dan
statusnya bisa dipantau.

## 2. Pengguna
| Pengguna | Keterangan | Perlu login? |
|---|---|---|
| Pelapor | Mahasiswa, dosen, atau staf yang menemukan kerusakan | Tidak |
| Admin | Petugas sarana prasarana yang menindaklanjuti laporan | Ya |

## 3. Cerita Pengguna (User Story)
| Kode | Sebagai... | Saya ingin... | Agar... |
|---|---|---|---|
| CP-01 | pelapor | mengisi formulir laporan kerusakan | kerusakan tercatat dan ditangani |
| CP-02 | pelapor | menerima kode laporan dan mencetak buktinya | saya punya bukti telah melapor |
| CP-03 | pelapor | mengecek status laporan dengan kode | saya tahu perkembangan perbaikan |
| CP-04 | admin | masuk dengan username dan password | data laporan hanya dikelola petugas |
| CP-05 | admin | melihat ringkasan dan daftar laporan, menyaring, dan mencari | saya bisa memprioritaskan pekerjaan |
| CP-06 | admin | mengubah status dan menghapus laporan | status selalu sesuai keadaan sebenarnya |
| CP-07 | admin | mengekspor laporan ke CSV | data bisa diolah di Excel untuk laporan bulanan |

## 4. Daftar Halaman
| No | Halaman | Berkas Tahap 2 | Berkas Tahap 3 | Cerita Pengguna |
|---|---|---|---|---|
| 1 | Beranda | index.html | index.php | - |
| 2 | Buat Laporan | lapor.html | lapor.php | CP-01 |
| 3 | Bukti Laporan | bukti.html | bukti.php, cetak_pdf.php | CP-02 |
| 4 | Cek Status | cek.html | cek.php | CP-03 |
| 5 | Masuk Admin | login.html | login.php | CP-04 |
| 6 | Dasbor Admin | dasbor.html | dasbor.php, ubah_status.php, hapus.php, ekspor.php | CP-05, CP-06, CP-07 |

## 5. Alur Navigasi
```
Pelapor: Beranda -> Buat Laporan -> (valid) -> Bukti Laporan -> Cek Status
                                -> (tidak valid) -> kembali ke Buat Laporan + pesan galat
Admin  : Masuk Admin -> (benar) -> Dasbor -> Ubah status / Hapus / Ekspor CSV -> Keluar
                     -> (salah) -> kembali ke Masuk Admin + pesan galat
```
Lihat juga gambar `gambar/alur-navigasi.png`.

## 6. Aturan Isian Formulir
| Isian | Jenis | Aturan |
|---|---|---|
| Nama Pelapor | teks | wajib, minimal 3 huruf |
| Email | email | wajib, format email sah |
| Kategori | pilihan | wajib, salah satu dari: Listrik, Air dan Sanitasi, Furnitur, Komputer dan Jaringan, Kebersihan, Lainnya |
| Lokasi | teks | wajib |
| Uraian | teks panjang | wajib, minimal 10 karakter |
| Persetujuan | kotak centang | harus dicentang agar tombol Kirim aktif |

## 7. Komponen Aktif-Nonaktif Sesuai Alur
| Komponen | Keadaan |
|---|---|
| Tombol Kirim Laporan | nonaktif (abu-abu) sampai kotak persetujuan dicentang |
| Menu navbar | pengunjung: Beranda, Buat Laporan, Cek Status, Masuk Admin; admin: Dasbor, Keluar |
| Halaman Dasbor | hanya bisa dibuka setelah login; bila belum, dialihkan ke Masuk Admin |
| Tombol Hapus | meminta konfirmasi sebelum data benar-benar dihapus |
