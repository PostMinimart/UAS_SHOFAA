# 05. DOKUMENTASI PERBAIKAN DAN DEMONSTRASI

## 5.1 Pendahuluan

Dokumentasi ini berisi penjelasan mengenai proses perbaikan source code aplikasi POS Minimart berdasarkan hasil pemeriksaan pada tahap Code Review.

Perbaikan difokuskan pada beberapa bagian yang memiliki potensi kelemahan, khususnya pengelolaan session, koneksi database, keamanan konfigurasi, dan penanganan kesalahan.

Dokumentasi ini juga menjelaskan perubahan kode sebelum dan sesudah perbaikan serta langkah-langkah demonstrasi yang dapat digunakan untuk menunjukkan hasil pekerjaan.

## 5.2 Daftar Perbaikan

Berikut merupakan daftar bagian source code yang menjadi fokus perbaikan.

| No. | File | Bagian yang Diperbaiki | Tujuan |
|---|---|---|---|
| 1 | login.php | Pengelolaan session setelah login | Meningkatkan keamanan autentikasi. |
| 2 | config/database.php | Penanganan exception database | Mengurangi risiko kebocoran informasi. |
| 3 | config/config.php | Konfigurasi cookie session | Meningkatkan perlindungan session. |
| 4 | config/database.php | Pengelolaan konfigurasi database | Mempermudah pengelolaan konfigurasi. |

## 5.3 Dokumentasi Sebelum Perbaikan

Sebelum dilakukan perubahan, beberapa bagian source code memiliki kekurangan yang telah dijelaskan pada dokumen Code Review.

Bagian yang menjadi perhatian meliputi:

1. Belum adanya regenerasi session ID setelah login berhasil.
2. Pesan exception database ditampilkan secara langsung.
3. Pengaturan keamanan cookie session belum terlihat secara eksplisit.
4. Konfigurasi database masih dituliskan secara langsung dalam source code.

**Dokumentasi:**

Tambahkan screenshot source code sebelum perbaikan pada bagian ini.

Lokasi penyimpanan:

`DOKUMENTASI/screenshot_bug/`

## 5.4 Dokumentasi Sesudah Perbaikan

Perbaikan dilakukan dengan menerapkan beberapa perubahan pada source code.

Perubahan tersebut meliputi:

1. Menambahkan fungsi `session_regenerate_id(true)` setelah autentikasi berhasil.
2. Menggunakan `error_log()` untuk mencatat kesalahan database.
3. Menambahkan konfigurasi cookie session seperti `HttpOnly`, `Secure`, dan `SameSite`.
4. Memisahkan informasi konfigurasi database menggunakan environment variable.

**Dokumentasi:**

Tambahkan screenshot source code setelah perbaikan pada bagian ini.

Lokasi penyimpanan:

`DOKUMENTASI/screenshot_perbaikan/`

## 5.5 Langkah Demonstrasi Perbaikan

Demonstrasi dilakukan untuk memperlihatkan bagian source code yang diperiksa dan perubahan yang direkomendasikan.

Tahapan demonstrasi meliputi:

### A. Demonstrasi Perbaikan Login

1. Membuka file `login.php`.
2. Menunjukkan proses autentikasi pengguna.
3. Menjelaskan kekurangan pengelolaan session sebelumnya.
4. Menunjukkan penambahan fungsi `session_regenerate_id(true)`.
5. Menjelaskan manfaat perubahan terhadap keamanan session.

### B. Demonstrasi Perbaikan Database

1. Membuka file `config/database.php`.
2. Menunjukkan bagian penanganan exception.
3. Menjelaskan risiko menampilkan detail kesalahan database.
4. Menunjukkan penggunaan fungsi `error_log()`.
5. Menjelaskan manfaat pencatatan kesalahan secara internal.

### C. Demonstrasi Konfigurasi Session

1. Membuka file `config/config.php`.
2. Menunjukkan penggunaan `session_start()`.
3. Menjelaskan konfigurasi cookie session.
4. Menunjukkan perubahan pengaturan keamanan cookie.
5. Menjelaskan fungsi setiap konfigurasi yang ditambahkan.

### D. Demonstrasi Konfigurasi Database

1. Membuka file `config/database.php`.
2. Menunjukkan konfigurasi database sebelumnya.
3. Menjelaskan risiko penulisan kredensial langsung dalam source code.
4. Menunjukkan penggunaan environment variable.
5. Menjelaskan manfaat pemisahan konfigurasi.

## 5.6 Pemeriksaan Setelah Perbaikan

Setelah perubahan source code diterapkan, diperlukan pemeriksaan ulang untuk memastikan tidak terdapat kesalahan baru.

Pemeriksaan yang perlu dilakukan meliputi:

| No. | Bagian | Pemeriksaan yang Diperlukan |
|---|---|---|
| 1 | Login | Memastikan autentikasi tetap berjalan dengan benar. |
| 2 | Session | Memastikan session ID diperbarui setelah login. |
| 3 | Database | Memastikan koneksi database tetap berjalan. |
| 4 | Error Handling | Memastikan detail exception tidak ditampilkan kepada pengguna. |
| 5 | Konfigurasi | Memastikan aplikasi dapat membaca konfigurasi database. |

Pengujian ulang diperlukan sebelum perubahan dinyatakan berhasil.

## 5.7 Dokumentasi Pendukung

Dokumentasi pendukung dikelompokkan berdasarkan proses pemeriksaan dan perbaikan.

Struktur folder dokumentasi:

```text
DOKUMENTASI/
│
├── screenshot_pengujian/
│
├── screenshot_bug/
│
└── screenshot_perbaikan/
```

Setiap screenshot diberi nama sesuai bagian yang didokumentasikan agar mudah ditemukan dan diperiksa.

## 5.8 Kesimpulan

Dokumentasi perbaikan ini menjelaskan perubahan source code yang direkomendasikan berdasarkan hasil Code Review terhadap aplikasi POS Minimart.

Perubahan difokuskan pada peningkatan keamanan session, penanganan kesalahan database, dan pengelolaan konfigurasi aplikasi.

Melalui dokumentasi ini, proses identifikasi masalah dan solusi perbaikan dapat dijelaskan secara sistematis sehingga mempermudah proses evaluasi dan demonstrasi.
