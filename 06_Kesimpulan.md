# 06. KESIMPULAN DAN SARAN

## 6.1 Kesimpulan

Berdasarkan kegiatan Code Review terhadap aplikasi POS Minimart, dapat disimpulkan bahwa aplikasi telah memiliki berbagai fitur yang mendukung kegiatan operasional minimarket, seperti pengelolaan barang, kategori, pelanggan, vendor, transaksi pembelian, transaksi penjualan, serta laporan transaksi.

Pemeriksaan terhadap source code menunjukkan bahwa aplikasi telah menggunakan beberapa praktik pemrograman yang baik, seperti pemisahan model dan konfigurasi, penggunaan PDO untuk koneksi database, prepared statement, serta password hashing untuk pengelolaan autentikasi pengguna.

Meskipun demikian, masih terdapat beberapa aspek yang perlu ditingkatkan, terutama dalam pengelolaan session, penanganan kesalahan database, pengamanan informasi konfigurasi, dan validasi data.

Melalui kegiatan Code Review ini, beberapa potensi kekurangan berhasil diidentifikasi dan diberikan rekomendasi perbaikan sebagai upaya meningkatkan kualitas source code aplikasi.

## 6.2 Ringkasan Temuan

Berdasarkan hasil pemeriksaan source code, berikut merupakan ringkasan temuan yang menjadi perhatian:

| No. | Bagian | Temuan | Rekomendasi |
|---|---|---|---|
| 1 | Login | Session ID belum diperbarui setelah login berhasil. | Menggunakan session_regenerate_id(true). |
| 2 | Database | Detail exception ditampilkan langsung. | Menggunakan error logging. |
| 3 | Session | Konfigurasi keamanan cookie belum eksplisit. | Menambahkan pengaturan cookie session. |
| 4 | Konfigurasi | Informasi database ditulis langsung dalam source code. | Menggunakan environment variable. |
| 5 | Pengelolaan pengguna | Validasi data dan pembatasan role perlu diperhatikan. | Memperkuat validasi input dan hak akses. |

## 6.3 Evaluasi Aplikasi

Berdasarkan pemeriksaan yang telah dilakukan, aplikasi POS Minimart memiliki struktur program yang cukup terorganisasi dan menyediakan fitur utama untuk mendukung pengelolaan operasional minimarket.

Penggunaan pemisahan file model, konfigurasi, dan halaman aplikasi mempermudah proses pemeliharaan source code.

Namun, peningkatan masih diperlukan pada aspek keamanan dan penanganan kesalahan agar aplikasi lebih siap digunakan dalam lingkungan operasional.

## 6.4 Saran Pengembangan

Beberapa saran yang dapat diberikan untuk pengembangan aplikasi POS Minimart adalah:

1. Meningkatkan keamanan proses autentikasi dan pengelolaan session.
2. Memisahkan konfigurasi sensitif dari source code utama.
3. Memperbaiki mekanisme penanganan kesalahan aplikasi.
4. Memperkuat validasi data pada seluruh fitur.
5. Meningkatkan pengelolaan hak akses berdasarkan role pengguna.
6. Melakukan pengujian secara berkala untuk memastikan seluruh fitur berjalan dengan baik.
7. Menambahkan dokumentasi teknis agar proses pengembangan dan pemeliharaan aplikasi lebih mudah dilakukan.

## 6.5 Penutup

Kegiatan Code Review Individu ini memberikan pemahaman mengenai pentingnya pemeriksaan kualitas source code dalam pengembangan perangkat lunak.

Melalui proses pemeriksaan, identifikasi kekurangan, pemberian kritik, dan penyusunan rekomendasi perbaikan, diharapkan kualitas aplikasi POS Minimart dapat terus ditingkatkan.

Code Review tidak hanya bertujuan menemukan kesalahan dalam program, tetapi juga membantu pengembang menghasilkan perangkat lunak yang lebih terstruktur, aman, dan mudah dipelihara.
