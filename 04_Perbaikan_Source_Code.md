# 04. PERBAIKAN SOURCE CODE

## 4.1 Pendahuluan

Setelah dilakukan pemeriksaan terhadap source code aplikasi POS Minimart, ditemukan beberapa bagian yang masih dapat ditingkatkan, khususnya dalam aspek keamanan, pengelolaan session, konfigurasi database, dan penanganan kesalahan.

Perbaikan dilakukan berdasarkan hasil Code Review dengan tujuan meningkatkan kualitas source code serta mengurangi potensi masalah pada aplikasi.

Dokumen ini menjelaskan bagian kode yang menjadi perhatian, penyebab permasalahan, serta rekomendasi perubahan yang dapat diterapkan.

## 4.2 Perbaikan Sistem Login

**File:** `login.php`

### Permasalahan

Pada proses login, aplikasi telah melakukan autentikasi menggunakan username dan password. Namun, setelah pengguna berhasil login, aplikasi langsung menyimpan informasi pengguna ke dalam session tanpa melakukan regenerasi session ID.

Kondisi tersebut berpotensi menimbulkan risiko session fixation.

### Kode Sebelum Perbaikan

```php
if ($user->login($username, $password)) {
    $_SESSION['user_id'] = $user->id;
    $_SESSION['username'] = $user->username;
    $_SESSION['nama_lengkap'] = $user->nama_lengkap;
    $_SESSION['user_role'] = $user->role;
    $_SESSION['email'] = $user->email;

    header('Location: dashboard.php');
    exit();
}
```

### Kode Setelah Perbaikan

```php
if ($user->login($username, $password)) {

    // Regenerasi session ID setelah login berhasil
    session_regenerate_id(true);

    $_SESSION['user_id'] = $user->id;
    $_SESSION['username'] = $user->username;
    $_SESSION['nama_lengkap'] = $user->nama_lengkap;
    $_SESSION['user_role'] = $user->role;
    $_SESSION['email'] = $user->email;

    header('Location: dashboard.php');
    exit();
}
```

### Penjelasan Perbaikan

Penambahan fungsi `session_regenerate_id(true)` bertujuan untuk membuat session ID baru setelah proses autentikasi berhasil.

Dengan demikian, session ID sebelumnya tidak lagi digunakan sehingga dapat membantu mengurangi risiko session fixation.

## 4.3 Perbaikan Koneksi Database

**File:** `config/database.php`

### Permasalahan

Berdasarkan pemeriksaan source code, pesan exception database ditampilkan secara langsung menggunakan fungsi `echo`.

Hal tersebut berpotensi memperlihatkan informasi teknis database kepada pengguna.

### Kode Sebelum Perbaikan

```php
catch(PDOException $exception) {
    echo "Connection error: " . $exception->getMessage();
}
```

### Kode Setelah Perbaikan

```php
catch(PDOException $exception) {

    // Mencatat kesalahan ke log server
    error_log(
        "Database Connection Error: " .
        $exception->getMessage()
    );

    // Tidak menampilkan detail error kepada pengguna
    $this->conn = null;
}
```

### Penjelasan Perbaikan

Perubahan dilakukan dengan mengganti penampilan pesan exception secara langsung menjadi pencatatan kesalahan menggunakan `error_log()`.

Informasi teknis tetap dapat diperiksa oleh pengembang melalui log server, sedangkan pengguna tidak mendapatkan informasi konfigurasi database.

Apabila koneksi database gagal, bagian aplikasi yang membutuhkan database juga perlu menangani kondisi koneksi bernilai `null`.

## 4.4 Perbaikan Pengaturan Session

**File:** `config/config.php`

### Permasalahan

Aplikasi menggunakan fungsi `session_start()` untuk mengelola session pengguna.

Namun, belum ditemukan konfigurasi cookie session secara eksplisit untuk meningkatkan perlindungan session.

### Kode Sebelum Perbaikan

```php
// Konfigurasi session
session_start();
```

### Kode Setelah Perbaikan

```php
// Konfigurasi keamanan session
if (session_status() === PHP_SESSION_NONE) {

    session_set_cookie_params([
        'lifetime' => 0,
        'path' => '/',
        'secure' => !empty($_SERVER['HTTPS'])
            && $_SERVER['HTTPS'] !== 'off',
        'httponly' => true,
        'samesite' => 'Lax'
    ]);

    session_start();
}
```

### Penjelasan Perbaikan

Penambahan konfigurasi cookie session bertujuan meningkatkan keamanan penyimpanan informasi session.

Keterangan:

- `lifetime`: Session cookie berlaku selama sesi browser.
- `secure`: Cookie hanya dikirim melalui HTTPS apabila aplikasi menggunakan HTTPS.
- `httponly`: Cookie tidak dapat diakses melalui JavaScript.
- `samesite`: Membantu mengurangi risiko pengiriman cookie lintas situs.

Konfigurasi harus dilakukan sebelum session dimulai.

## 4.5 Rekomendasi Pengelolaan Konfigurasi Database

**File:** `config/database.php`

### Permasalahan

Informasi konfigurasi database masih dituliskan secara langsung di dalam source code, seperti hostname, nama database, username, dan password.

### Contoh Kode Sebelum Perbaikan

```php
private $host = 'localhost';
private $db_name = 'pos_minimart';
private $username = 'root';
private $password = '';
```

### Rekomendasi Kode Setelah Perbaikan

```php
private $host;
private $db_name;
private $username;
private $password;

public function __construct() {
    $this->host = getenv('DB_HOST') ?: 'localhost';
    $this->db_name = getenv('DB_NAME') ?: 'pos_minimart';
    $this->username = getenv('DB_USER') ?: 'root';
    $this->password = getenv('DB_PASS') ?: '';
}
```

### Penjelasan Perbaikan

Konfigurasi database dipisahkan menggunakan environment variable agar informasi koneksi tidak perlu dituliskan langsung pada bagian utama source code.

Nilai default tetap disediakan untuk mendukung lingkungan pengembangan lokal.

Untuk penerapan produksi, environment variable harus dikonfigurasi secara aman dan tidak menggunakan kredensial bawaan pengembangan.

## 4.6 Ringkasan Perbaikan

| No. | File | Permasalahan | Solusi |
|---|---|---|---|
| 1 | login.php | Session ID belum diperbarui setelah login. | Menambahkan session_regenerate_id(true). |
| 2 | config/database.php | Detail exception ditampilkan langsung. | Menggunakan error_log(). |
| 3 | config/config.php | Pengaturan cookie session belum eksplisit. | Menambahkan konfigurasi keamanan session. |
| 4 | config/database.php | Konfigurasi database ditulis langsung dalam source code. | Menggunakan environment variable. |

## 4.7 Dampak Perbaikan

Perbaikan yang direkomendasikan diharapkan memberikan beberapa manfaat:

1. Meningkatkan keamanan pengelolaan session pengguna.
2. Mengurangi risiko kebocoran informasi teknis database.
3. Mempermudah pengelolaan konfigurasi aplikasi.
4. Meningkatkan kualitas dan pemeliharaan source code.
5. Membantu mengurangi potensi masalah keamanan aplikasi.

## 4.8 Kesimpulan

Perbaikan source code dilakukan berdasarkan hasil pemeriksaan terhadap aplikasi POS Minimart.

Beberapa aspek yang menjadi fokus perbaikan meliputi autentikasi pengguna, pengelolaan session, koneksi database, dan pengelolaan konfigurasi.

Dengan adanya perubahan tersebut, aplikasi diharapkan memiliki struktur kode yang lebih baik dan tingkat keamanan yang lebih optimal.

Pengujian ulang tetap diperlukan untuk memastikan setiap perubahan tidak menimbulkan kesalahan baru dan seluruh fungsi aplikasi tetap berjalan sesuai kebutuhan.
