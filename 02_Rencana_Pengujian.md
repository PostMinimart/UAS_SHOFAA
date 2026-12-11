# 02. RENCANA PENGUJIAN (TEST PLAN)

## 2.1 Tujuan Pengujian

Pengujian aplikasi POS Minimart dilakukan untuk mengetahui apakah setiap fitur yang tersedia dapat berjalan sesuai dengan fungsi yang diharapkan.

Pengujian ini juga bertujuan untuk mengidentifikasi kesalahan pada sistem, memeriksa validasi data, serta mengevaluasi respons aplikasi terhadap berbagai kondisi input.

Hasil pengujian akan digunakan sebagai dasar dalam proses identifikasi bug dan perbaikan source code.

## 2.2 Metode Pengujian

Metode pengujian yang digunakan meliputi:

### A. Black Box Testing

Pengujian dilakukan dengan memberikan input tertentu ke dalam aplikasi, kemudian mengamati output yang dihasilkan tanpa memeriksa struktur internal program.

### B. White Box Testing

Pengujian dilakukan dengan memeriksa source code, alur logika, kondisi percabangan, proses pengolahan data, dan interaksi dengan database.

### C. Functional Testing

Pengujian dilakukan untuk memastikan setiap fitur aplikasi dapat menjalankan fungsi sesuai dengan tujuan pembuatannya.

### D. Negative Testing

Pengujian dilakukan dengan memberikan input yang tidak valid atau kondisi yang tidak sesuai untuk mengetahui bagaimana sistem menangani kesalahan.

## 2.3 Lingkungan Pengujian

Pengujian direncanakan menggunakan lingkungan berikut:

| Komponen | Lingkungan |
|---|---|
| Sistem Operasi | Windows |
| Web Server | Apache (Laragon) |
| Bahasa Pemrograman | PHP |
| Database | MySQL |
| Browser | Google Chrome |
| Editor | Visual Studio Code |
| Aplikasi | POS Minimart |

## 2.4 Persiapan Pengujian

Sebelum melakukan pengujian, beberapa persiapan yang perlu dilakukan adalah:

1. Menyiapkan source code aplikasi POS Minimart.
2. Menjalankan Apache dan MySQL melalui Laragon.
3. Membuat database sesuai dengan file SQL yang disediakan.
4. Mengonfigurasi koneksi database pada aplikasi.
5. Menjalankan aplikasi melalui browser.
6. Menyiapkan akun pengguna untuk proses pengujian.
7. Menyiapkan data barang, kategori, pelanggan, dan vendor sebagai data pengujian.
8. Memastikan database dapat menerima dan menyimpan perubahan data.

## 2.5 Skenario Pengujian

Pengujian dilakukan terhadap beberapa modul utama aplikasi POS Minimart.

### A. Pengujian Login dan Autentikasi

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-001 | Login menggunakan username dan password yang benar | Pengguna berhasil masuk ke dashboard. |
| TC-002 | Login menggunakan password yang salah | Sistem menolak proses login. |
| TC-003 | Login dengan username kosong | Sistem menampilkan validasi. |
| TC-004 | Login dengan password kosong | Sistem menampilkan validasi. |
| TC-005 | Mengakses halaman internal tanpa login | Sistem mengarahkan pengguna ke halaman login atau menolak akses. |

### B. Pengujian Dashboard

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-006 | Membuka halaman dashboard setelah login | Dashboard berhasil ditampilkan. |
| TC-007 | Memeriksa informasi ringkasan dashboard | Data ditampilkan sesuai kondisi database. |
| TC-008 | Mengakses menu navigasi dashboard | Pengguna dapat membuka halaman sesuai hak akses. |

### C. Pengujian Manajemen Barang

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-009 | Menambahkan barang dengan data lengkap | Barang berhasil disimpan. |
| TC-010 | Menambahkan barang tanpa nama | Sistem menolak data yang tidak lengkap. |
| TC-011 | Menambahkan barang dengan kode barang yang sudah digunakan | Sistem menangani duplikasi kode barang. |
| TC-012 | Mengubah informasi barang | Data barang berhasil diperbarui. |
| TC-013 | Menghapus data barang | Data barang terhapus atau sistem menolak penghapusan jika masih memiliki keterkaitan transaksi. |
| TC-014 | Memasukkan harga atau stok bernilai negatif | Sistem menolak nilai yang tidak valid. |

### D. Pengujian Manajemen Kategori

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-015 | Menambahkan kategori baru | Kategori berhasil disimpan. |
| TC-016 | Menambahkan kategori tanpa nama | Sistem menolak input kosong. |
| TC-017 | Mengubah nama kategori | Data kategori berhasil diperbarui. |
| TC-018 | Menghapus kategori | Sistem memproses penghapusan sesuai keterkaitan data barang. |

### E. Pengujian Manajemen Customer

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-019 | Menambahkan pelanggan baru | Data pelanggan berhasil disimpan. |
| TC-020 | Menambahkan pelanggan tanpa nama | Sistem menolak input kosong. |
| TC-021 | Memasukkan format email tidak valid | Sistem menolak format email yang salah. |
| TC-022 | Mengubah informasi pelanggan | Data pelanggan berhasil diperbarui. |
| TC-023 | Menghapus data pelanggan | Data pelanggan berhasil dihapus atau sistem menangani keterkaitan transaksi. |

### F. Pengujian Manajemen Vendor

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-024 | Menambahkan vendor baru | Data vendor berhasil disimpan. |
| TC-025 | Menambahkan vendor tanpa nama | Sistem menolak input kosong. |
| TC-026 | Memasukkan format email tidak valid | Sistem menolak format email yang salah. |
| TC-027 | Mengubah informasi vendor | Data vendor berhasil diperbarui. |
| TC-028 | Menghapus data vendor | Data vendor berhasil dihapus atau sistem menangani keterkaitan transaksi. |

### G. Pengujian Manajemen Stok

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-029 | Melihat daftar stok barang | Sistem menampilkan informasi persediaan. |
| TC-030 | Melakukan penyesuaian stok positif | Jumlah stok bertambah sesuai nilai penyesuaian. |
| TC-031 | Melakukan penyesuaian stok negatif | Jumlah stok berkurang sesuai nilai penyesuaian. |
| TC-032 | Mengurangi stok melebihi jumlah persediaan | Sistem menolak penyesuaian yang menyebabkan stok negatif. |
| TC-033 | Memeriksa filter stok minimum | Sistem menampilkan barang dengan stok rendah. |
| TC-034 | Memeriksa filter barang kedaluwarsa | Sistem menampilkan barang yang sudah kedaluwarsa. |

### H. Pengujian Transaksi Pembelian

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-035 | Membuat transaksi pembelian dengan data lengkap | Transaksi pembelian berhasil dibuat. |
| TC-036 | Membuat transaksi tanpa memilih vendor | Sistem menolak transaksi yang tidak lengkap. |
| TC-037 | Menambahkan beberapa barang dalam satu transaksi | Sistem menghitung subtotal dan total pembelian dengan benar. |
| TC-038 | Menyelesaikan transaksi pembelian | Status transaksi berubah dan stok diperbarui sesuai ketentuan sistem. |
| TC-039 | Menyelesaikan transaksi yang sudah selesai | Sistem mencegah pemrosesan ganda. |

### I. Pengujian Transaksi Penjualan

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-040 | Mencari barang berdasarkan nama atau kata kunci | Sistem menampilkan barang yang sesuai. |
| TC-041 | Menambahkan barang ke keranjang | Barang berhasil dimasukkan ke keranjang. |
| TC-042 | Mengubah jumlah barang dalam keranjang | Sistem memperbarui subtotal dan total transaksi. |
| TC-043 | Menghapus barang dari keranjang | Barang berhasil dihapus dari keranjang. |
| TC-044 | Melakukan transaksi dengan stok mencukupi | Transaksi berhasil diproses. |
| TC-045 | Melakukan transaksi dengan stok tidak mencukupi | Sistem menolak transaksi atau jumlah yang melebihi stok. |
| TC-046 | Memasukkan jumlah pembayaran kurang dari total belanja | Sistem menolak pembayaran yang tidak mencukupi. |
| TC-047 | Memasukkan jumlah pembayaran lebih dari total belanja | Sistem menghitung uang kembalian dengan benar. |
| TC-048 | Melakukan transaksi dengan diskon | Sistem menghitung nilai diskon dan total pembayaran dengan benar. |

### J. Pengujian Laporan Transaksi

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-049 | Membuka laporan penjualan | Sistem menampilkan data laporan penjualan. |
| TC-050 | Membuka laporan pembelian | Sistem menampilkan data laporan pembelian. |
| TC-051 | Memfilter laporan berdasarkan tanggal | Sistem menampilkan transaksi sesuai rentang tanggal. |
| TC-052 | Memeriksa laporan ketika tidak ada transaksi | Sistem menampilkan informasi bahwa data tidak tersedia. |

### K. Pengujian Manajemen Pengguna

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-053 | Menambahkan pengguna baru | Akun pengguna berhasil dibuat. |
| TC-054 | Menambahkan pengguna tanpa username | Sistem menolak input yang tidak lengkap. |
| TC-055 | Mengubah informasi pengguna | Data pengguna berhasil diperbarui. |
| TC-056 | Mengubah password pengguna | Password berhasil diperbarui dan dapat digunakan untuk login. |
| TC-057 | Menghapus pengguna | Akun pengguna berhasil dihapus atau sistem menolak tindakan yang tidak diperbolehkan. |
| TC-058 | Mengakses fitur menggunakan akun dengan hak akses berbeda | Sistem membatasi akses sesuai role pengguna. |

### L. Pengujian Pengaturan Aplikasi

| ID | Skenario Pengujian | Hasil yang Diharapkan |
|---|---|---|
| TC-059 | Mengubah nama toko | Informasi nama toko berhasil diperbarui. |
| TC-060 | Mengubah informasi alamat dan kontak toko | Data pengaturan berhasil disimpan. |
| TC-061 | Mengubah persentase PPN | Nilai PPN berhasil diperbarui sesuai input yang valid. |
| TC-062 | Memasukkan nilai PPN di luar batas yang diperbolehkan | Sistem menolak nilai yang tidak valid. |

## 2.6 Kriteria Keberhasilan Pengujian

Setiap skenario pengujian akan diberikan status berdasarkan hasil pelaksanaan.

| Status | Keterangan |
|---|---|
| PASS | Fitur berjalan sesuai hasil yang diharapkan. |
| FAIL | Fitur tidak berjalan sesuai hasil yang diharapkan. |
| BLOCKED | Pengujian tidak dapat dilakukan karena terdapat kendala tertentu. |
| NOT TESTED | Pengujian belum dilaksanakan. |

## 2.7 Dokumentasi Pengujian

Setiap pengujian akan didokumentasikan menggunakan screenshot atau bukti pendukung lainnya.

Dokumentasi meliputi:

1. Tampilan sebelum pengujian.
2. Proses pemberian input.
3. Hasil yang ditampilkan aplikasi.
4. Bukti kesalahan apabila ditemukan.
5. Bukti hasil perbaikan setelah dilakukan pengujian ulang.

## 2.8 Penutup

Rencana pengujian ini menjadi pedoman dalam pelaksanaan Software Testing dan Code Review terhadap aplikasi POS Minimart.

Seluruh skenario akan diuji secara bertahap untuk mengetahui kondisi aktual aplikasi. Hasil pengujian akan dicatat dan dianalisis sebagai dasar identifikasi serta perbaikan kesalahan pada source code.
