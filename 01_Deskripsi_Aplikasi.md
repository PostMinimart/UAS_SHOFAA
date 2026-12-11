# 01. DESKRIPSI APLIKASI POS MINIMART

## 1.1 Latar Belakang

Point of Sale (POS) merupakan sistem yang digunakan untuk membantu proses transaksi penjualan dan pengelolaan operasional suatu usaha. Dalam kegiatan operasional minimarket, pengelolaan barang, stok, transaksi penjualan, pembelian, serta laporan merupakan bagian penting yang perlu dikelola dengan baik.

Aplikasi POS Minimart merupakan aplikasi berbasis web yang dikembangkan untuk membantu pengelolaan aktivitas operasional minimarket secara terkomputerisasi. Aplikasi ini menyediakan beberapa fitur untuk mengelola data barang, kategori, pelanggan, vendor, transaksi pembelian, transaksi penjualan, serta laporan transaksi.

Melalui kegiatan Code Review, aplikasi POS Minimart akan diperiksa untuk mengetahui apakah setiap fungsi berjalan sesuai dengan kebutuhan, serta mengidentifikasi kemungkinan kesalahan atau kekurangan pada source code maupun fungsionalitas aplikasi.

## 1.2 Tujuan Aplikasi

Aplikasi POS Minimart memiliki beberapa tujuan, yaitu:

1. Membantu pengelolaan data barang dan kategori barang.
2. Mempermudah pencatatan transaksi penjualan.
3. Membantu pengelolaan transaksi pembelian barang dari vendor.
4. Memantau jumlah persediaan dan stok minimum barang.
5. Mengelola informasi pelanggan dan vendor.
6. Menyediakan laporan transaksi penjualan dan pembelian.
7. Mengatur hak akses pengguna berdasarkan peran masing-masing.

## 1.3 Teknologi yang Digunakan

Berdasarkan pemeriksaan source code, aplikasi POS Minimart menggunakan beberapa teknologi berikut:

| No. | Teknologi | Keterangan |
|---|---|---|
| 1 | PHP | Bahasa pemrograman utama aplikasi. |
| 2 | MySQL | Sistem manajemen basis data. |
| 3 | PDO | Digunakan untuk menghubungkan PHP dengan database. |
| 4 | HTML | Digunakan untuk membangun struktur halaman aplikasi. |
| 5 | CSS | Digunakan untuk mengatur tampilan antarmuka. |
| 6 | JavaScript | Digunakan untuk mendukung interaksi pada halaman aplikasi. |
| 7 | Apache | Web server untuk menjalankan aplikasi secara lokal. |

## 1.4 Fitur Utama Aplikasi

Berdasarkan struktur source code yang tersedia, aplikasi POS Minimart memiliki beberapa fitur utama.

### A. Login dan Autentikasi

Fitur ini digunakan untuk mengatur proses masuk pengguna ke dalam aplikasi menggunakan username dan password.

File terkait:
- `login.php`
- `logout.php`
- `config/config.php`
- `models/User.php`

### B. Dashboard

Dashboard merupakan halaman utama yang menampilkan informasi dan ringkasan aktivitas aplikasi.

File terkait:
- `dashboard.php`

### C. Manajemen Barang

Fitur ini digunakan untuk mengelola informasi barang, seperti kode barang, nama barang, kategori, satuan, harga beli, harga jual, diskon, dan jumlah stok.

File terkait:
- `barang.php`
- `models/Barang.php`

### D. Manajemen Kategori

Fitur ini digunakan untuk mengelola kategori barang agar data barang dapat dikelompokkan berdasarkan jenisnya.

File terkait:
- `kategori.php`
- `models/KategoriBarang.php`

### E. Manajemen Customer

Fitur ini digunakan untuk mengelola informasi pelanggan yang tercatat dalam sistem.

File terkait:
- `customer.php`
- `models/Customer.php`

### F. Manajemen Vendor

Fitur ini digunakan untuk mengelola informasi vendor atau pemasok barang.

File terkait:
- `vendor.php`
- `models/Vendor.php`

### G. Transaksi Pembelian

Fitur ini digunakan untuk mencatat pembelian barang dari vendor. Data pembelian disimpan dalam sistem dan memiliki status transaksi.

File terkait:
- `pembelian.php`
- `models/Pembelian.php`

### H. Transaksi Penjualan

Fitur ini digunakan untuk mencatat transaksi penjualan barang kepada pelanggan. Sistem juga menyediakan pengelolaan detail transaksi, perhitungan pembayaran, dan informasi kembalian.

File terkait:
- `penjualan.php`
- `models/Penjualan.php`

### I. Manajemen Stok

Fitur ini digunakan untuk memantau dan mengelola persediaan barang, termasuk informasi stok dan stok minimum.

File terkait:
- `stok.php`

### J. Laporan Transaksi

Aplikasi menyediakan laporan untuk melihat informasi transaksi pembelian dan penjualan.

File terkait:
- `laporan_pembelian.php`
- `laporan_penjualan.php`

### K. Manajemen Pengguna

Fitur ini digunakan untuk mengelola akun pengguna yang dapat mengakses aplikasi.

File terkait:
- `users.php`
- `models/User.php`

### L. Pengaturan Aplikasi

Fitur ini digunakan untuk mengelola konfigurasi aplikasi, termasuk informasi toko dan pengaturan PPN.

File terkait:
- `pengaturan.php`
- `models/Pengaturan.php`

## 1.5 Struktur Source Code

Berikut merupakan struktur utama source code aplikasi POS Minimart:

```text
pos_minimart/
│
├── assets/
│   └── css/
│       ├── dynamic.php
│       └── style.css
│
├── config/
│   ├── config.php
│   └── database.php
│
├── database/
│   ├── pos_minimart.sql
│   └── schema.sql
│
├── models/
│   ├── Barang.php
│   ├── Customer.php
│   ├── KategoriBarang.php
│   ├── Pembelian.php
│   ├── Pengaturan.php
│   ├── Penjualan.php
│   ├── User.php
│   └── Vendor.php
│
├── barang.php
├── customer.php
├── dashboard.php
├── index.php
├── install.php
├── kategori.php
├── laporan_pembelian.php
├── laporan_penjualan.php
├── login.php
├── logout.php
├── pembelian.php
├── pengaturan.php
├── penjualan.php
├── sidebar.php
├── stok.php
├── struk.php
├── unauthorized.php
├── users.php
└── vendor.php
```

## 1.6 Gambaran Umum Alur Kerja Aplikasi

Secara umum, alur penggunaan aplikasi POS Minimart dapat dijelaskan sebagai berikut:

1. Pengguna membuka aplikasi melalui browser.
2. Pengguna melakukan login menggunakan akun yang terdaftar.
3. Sistem memeriksa informasi autentikasi dan hak akses pengguna.
4. Pengguna masuk ke halaman dashboard.
5. Pengguna mengakses fitur sesuai dengan kebutuhan dan hak aksesnya.
6. Data yang dimasukkan atau diperbarui akan diproses dan disimpan ke dalam database.
7. Pengguna dapat melihat informasi transaksi melalui halaman laporan.

## 1.7 Ruang Lingkup Code Review

Code Review dilakukan terhadap source code dan fungsionalitas aplikasi POS Minimart.

Pemeriksaan mencakup beberapa aspek berikut:

1. Kesesuaian fungsi aplikasi dengan kebutuhan.
2. Validasi data masukan pengguna.
3. Proses penyimpanan, perubahan, dan penghapusan data.
4. Proses transaksi pembelian dan penjualan.
5. Pengelolaan persediaan barang.
6. Pengaturan autentikasi dan hak akses.
7. Pengelolaan koneksi database.
8. Penanganan kesalahan pada aplikasi.

## 1.8 Kesimpulan

Aplikasi POS Minimart merupakan aplikasi berbasis web yang menyediakan berbagai fungsi untuk mendukung pengelolaan operasional minimarket.

Berdasarkan pemeriksaan awal terhadap struktur source code, aplikasi memiliki beberapa modul utama yang saling terhubung dengan database.

Oleh karena itu, diperlukan pengujian lebih lanjut untuk memastikan setiap fitur berjalan dengan baik, menemukan kemungkinan kesalahan, serta melakukan perbaikan terhadap kekurangan yang ditemukan selama proses Code Review.
