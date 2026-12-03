# Laporan Praktikum API: Menu Restoran

| Keterangan | Detail |
|---|---|
| **Nama** | IRA AGUSTIN |
| **NIM** | 362558302014 |
| **Kelas** | 2E TRPL |
| **Mata Kuliah** | Interoperabilitas |
| **Dosen Pengampu** | Ahmad Ripaldi, S.Kom. |
| **Proyek** | Menu Restoran RESTful API (`menu-restoran`) |

---

## Ringkasan Pemenuhan Kriteria Praktikum

| No | Kriteria | Status | Ringkasan Implementasi |
|---|---|---|---|
| 1 | Autentikasi | Terpenuhi | Laravel Sanctum dengan endpoint `/api/register`, `/api/login`, `/api/profile`, `/api/logout` dan middleware `auth:sanctum`. |
| 2 | Otorisasi | Terpenuhi | Pembatasan hak akses token (token abilities) dan pengecekan kepemilikan data (ownership). |
| 3 | CRUD (BREAD) | Terpenuhi | Browse, Read, Edit, Add, Delete pada data menu restoran melalui `MenuController`. |
| 4 | Validasi | Terpenuhi | Validasi input pada register, login, tambah dan ubah menu, dengan respons `422` berformat JSON. |
| 5 | Unit Testing | Terpenuhi | Pengujian fungsi pengecekan kepemilikan pada `tests/Unit`. |
| 6 | Integration Testing | Terpenuhi | Pengujian alur API lengkap pada `tests/Feature`. |

---

## 1. Tujuan Praktikum

- Memahami konsep REST API
- Mengimplementasikan autentikasi dan otorisasi pada API menggunakan Laravel Sanctum
- Membuat API CRUD menggunakan Laravel
- Menerapkan validasi input dan penanganan error berformat JSON
- Menguji API secara manual menggunakan HTTPie dan secara otomatis menggunakan unit test dan integration test

## 2. Landasan Teori

### 2.1 REST API
API (Application Programming Interface) adalah perantara yang memungkinkan dua aplikasi saling bertukar data. REST (Representational State Transfer) adalah gaya arsitektur API yang memanfaatkan protokol HTTP, dengan data umumnya dikirim dalam format JSON. Method HTTP yang dipakai:

| Method | Fungsi |
|---|---|
| `GET` | Mengambil data |
| `POST` | Menambah data baru |
| `PUT` | Mengubah data |
| `DELETE` | Menghapus data |

Setiap respons membawa status code, misalnya `200` (berhasil), `201` (berhasil dibuat), `401` (belum login), `403` (tidak punya izin), `404` (data tidak ditemukan), dan `422` (input tidak valid).

### 2.2 Laravel
Laravel adalah framework PHP yang menggunakan pola MVC (Model, View, Controller). Model mewakili tabel database, Controller berisi logika aplikasi, dan Route menentukan alamat endpoint. Laravel menyediakan Eloquent ORM sehingga database dapat diakses lewat object PHP tanpa menulis query SQL manual.

### 2.3 Autentikasi dan Otorisasi
Autentikasi adalah proses memastikan identitas pengguna (siapa dia), sedangkan otorisasi adalah proses menentukan apa yang boleh dilakukan pengguna tersebut. Laravel Sanctum menerbitkan token yang dikirim pengguna lewat header `Authorization: Bearer <token>`. Token dapat dibatasi hak aksesnya (abilities), dan data dapat dibatasi agar hanya bisa diakses oleh pemiliknya.

### 2.4 Pengujian (Testing)
- **Unit Test** menguji satu bagian kecil kode secara terpisah, misalnya satu fungsi.
- **Integration (Feature) Test** menguji beberapa bagian yang bekerja bersama, misalnya request ke endpoint API sampai respons dan perubahan di database.

Pengujian otomatis penting agar perubahan kode tidak merusak fitur yang sudah berjalan, dan hasilnya dapat diulang kapan saja dengan satu perintah.

## 3. Alat dan Bahan

| Alat | Keterangan |
|------|-------|
| Bahasa | PHP |
| Package manager | Composer |
| Framework | Laravel |
| Autentikasi | Laravel Sanctum |
| Database | SQLite |
| Testing | Pest / PHPUnit (`php artisan test`) |
| Pengujian manual | HTTPie (aplikasi) |
| Code editor | VS Code |

## 4. Langkah Kerja

### 4.1 Setup Project

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Server berjalan di `http://localhost:8000`.

### 4.2 Migration dan Struktur Database

Tabel utama yang digunakan:

| Tabel | Fungsi |
|---|---|
| `users` | Menyimpan data pengguna |
| `menus` | Menyimpan data menu restoran, dengan kolom `user_id` sebagai pemilik |
| `personal_access_tokens` | Menyimpan token Sanctum beserta abilities |

Relasi: satu `user` memiliki banyak `menu` (One-to-Many).

### 4.3 Model
Model `User` memakai trait `HasApiTokens` dari Sanctum. Model `Menu` memiliki relasi `belongsTo` ke `User` dan `$fillable` untuk melindungi mass assignment.

### 4.4 Controller
- `AuthController`: menangani `register`, `login`, `profile`, `logout`.
- `MenuController`: menangani Browse, Read, Add, Edit, Delete.

### 4.5 Route API dan Middleware

| Method | URI | Keterangan |
|---|---|---|
| `POST` | `/api/register` | Daftar akun (publik) |
| `POST` | `/api/login` | Login dan mendapat token (publik) |
| `GET` | `/api/profile` | Profil pengguna (butuh token) |
| `POST` | `/api/logout` | Logout dan mencabut token (butuh token) |
| `GET` | `/api/menus` | Browse semua menu |
| `POST` | `/api/menus` | Tambah menu |
| `GET` | `/api/menu/{id}` | Detail satu menu |
| `PUT` | `/api/menu/{id}` | Ubah menu |
| `DELETE` | `/api/menu/{id}` | Hapus menu |

Endpoint yang terproteksi memakai middleware `auth:sanctum`, dan endpoint menu juga dibatasi oleh middleware `abilities`.


```mermaid
flowchart LR
    Client["Client (HTTPie)"] -->|"register / login"| Auth["AuthController"]
    Auth -->|"Token Bearer"| Client
    Client -->|"Authorization: Bearer token"| Sanctum["auth:sanctum"]
    Sanctum -->|"Token tidak valid"| E401["401 Unauthorized"]
    Sanctum -->|"Token valid"| Abilities["abilities"]
    Abilities -->|"Ability tidak sesuai"| E403["403 Forbidden"]
    Abilities -->|"Ability sesuai"| Ctrl["MenuController"]
    Ctrl --> Owner["Cek kepemilikan"]
    Owner -->|"Bukan pemilik"| E403
    Owner -->|"Pemilik"| DB[("Database")]
```


## 5. Pembahasan Implementasi

### 5.1 Autentikasi (Laravel Sanctum)
- **register**: memvalidasi input, meng-hash password, menyimpan user, dan mengembalikan `201 Created`.
- **login**: memeriksa email dan password. Jika benar, API menerbitkan token Bearer. Jika salah, API mengembalikan error validasi.
- **profile**: mengembalikan data pengguna yang sedang login.
- **logout**: mencabut token yang sedang dipakai, sehingga token tersebut tidak bisa dipakai lagi (`401`).

### 5.2 Otorisasi
Otorisasi diterapkan dalam dua lapis:
1. **Token abilities**: hak akses token dibatasi (misalnya hanya boleh membaca, atau boleh mengelola penuh). Token yang hanya boleh membaca akan ditolak dengan `403` saat mencoba menambah, mengubah, atau menghapus data.
2. **Ownership**: hanya pemilik menu yang boleh membaca, mengubah, atau menghapus menu miliknya. Pengguna lain yang mencoba mengaksesnya akan ditolak dengan `403`.

### 5.3 CRUD (BREAD)
- **Browse**: menampilkan seluruh data menu.
- **Read**: menampilkan detail satu menu (`404` jika tidak ditemukan).
- **Add**: menyimpan menu baru, dengan `user_id` terisi otomatis dari pengguna yang login (`201`).
- **Edit**: mengubah data menu milik sendiri (`200`).
- **Delete**: menghapus menu milik sendiri (`200`).

### 5.4 Validasi Input
Input dari client divalidasi sebelum diproses. Jika tidak valid, API mengembalikan `422 Unprocessable Entity` dengan rincian error per field dalam format JSON.

| Endpoint | Contoh aturan validasi |
|---|---|
| `POST /api/register` | `name` wajib, `email` wajib dan unik, `password` minimal 8 karakter dan harus dikonfirmasi |
| `POST /api/login` | `email` dan `password` wajib diisi |
| `POST /api/menus` | `nama`, `harga`, dan `kategori` wajib diisi |
| `PUT /api/menu/{id}` | Field yang dikirim divalidasi (opsional) |

## 6. Hasil Pengujian

### 6.1 Pengujian Manual dengan HTTPie

Server dijalankan dengan `php artisan serve`, dan semua request memakai header `Accept: application/json`.

**a. CRUD (BREAD)**

| No | Endpoint | Method | Body | Hasil yang diharapkan | Status | Bukti |
|----|----------|--------|------|-----------------------|--------|-------|
| 1 | `/api/menus` | GET | - | Daftar semua menu | 200 | ![GET](./BUKTI/CRUD/GET.png) |
| 2 | `/api/menu/1` | GET | - | Detail satu menu | 200 | ![GET ID](./BUKTI/CRUD/GET_ID.png) |
| 3 | `/api/menus` | POST | JSON | Menu baru tersimpan | 201 | ![POST](./BUKTI/CRUD/POST.png) |
| 4 | `/api/menu/1` | PUT | JSON | Data menu terubah | 200 | ![PUT](./BUKTI/CRUD/PUT.png) |
| 5 | `/api/menu/1` | DELETE | - | Menu terhapus | 200 | ![DELETE](./BUKTI/CRUD/DELETE.png) |

Contoh body JSON untuk POST:

```json
{
  "nama": "Nasi Goreng Spesial",
  "harga": 25000,
  "kategori": "Makanan Utama"
}
```

**b. Autentikasi**

| No | Endpoint | Method | Hasil yang diharapkan | Status | Bukti |
|----|----------|--------|-----------------------|--------|-------|
| 1 | `/api/register` | POST | Akun terdaftar | 201 | ![Register](./BUKTI/AUTENTIKASI/REGISTER.png) |
| 2 | `/api/login` | POST | Mendapat token Bearer | 200 | ![Login](./BUKTI/AUTENTIKASI/LOGIN.png) |
| 3 | `/api/profile` | GET | Menampilkan profil | 200 | ![Profile](./BUKTI/AUTENTIKASI/PROFILE.png) |

**c. Otorisasi dan Validasi (skenario error)**

Skenario error (401 tanpa token, 403 karena ability atau kepemilikan, 422 validasi, dan 404 data tidak ditemukan) diuji secara otomatis melalui integration test pada bagian 6.3.

### 6.2 Unit Testing

Unit test berada di folder `tests/Unit` dan menguji fungsi pengecekan kepemilikan menu. Skenario yang diuji:

| Skenario | Hasil diharapkan |
|---|---|
| User adalah pemilik menu | Diizinkan (`true`) |
| User bukan pemilik menu | Ditolak (`false`) |
| Menu tidak memiliki pemilik | Ditolak (`false`) |

### 6.3 Integration Testing

Integration test berada di folder `tests/Feature` dan menguji alur API secara lengkap, meliputi:
1. Tambah menu (`201`) dan data tersimpan di database
2. Browse daftar menu
3. Lihat detail menu milik sendiri
4. Ubah menu milik sendiri
5. Hapus menu milik sendiri
6. Alur autentikasi: register, login, profile, logout
7. Otorisasi negatif: tanpa token (`401`), ability tidak sesuai (`403`), dan bukan pemilik (`403`)
8. Validasi input yang menghasilkan `422`

### 6.4 Hasil Pengujian Otomatis

```bash
php artisan test
```

![php artisan test](./BUKTI/php-artisan-test.png)

## 7. Pembahasan

Seluruh endpoint berjalan sesuai rancangan. Autentikasi dengan Sanctum memastikan hanya pengguna yang sudah login yang dapat mengakses data menu. Otorisasi berlapis (token abilities dan ownership) memastikan setiap pengguna hanya dapat melakukan aksi sesuai haknya dan hanya pada data miliknya. Validasi input menjaga data yang masuk tetap benar dan memberi pesan error yang jelas dalam format JSON. Pengujian otomatis membantu memastikan seluruh fitur tetap berjalan setelah kode diubah.

Perbedaan dengan contoh dari dosen terletak pada tema, yaitu pengelolaan menu restoran (nama menu, harga, dan kategori), sedangkan alur autentikasi, otorisasi, validasi, dan pengujiannya mengikuti struktur yang sama.

## 8. Kesimpulan

Pada praktikum ini API Menu Restoran berhasil dibangun menggunakan Laravel dengan fitur autentikasi (Sanctum), otorisasi (token abilities dan ownership), CRUD, dan validasi input. Pengujian dilakukan secara manual menggunakan HTTPie dan secara otomatis melalui unit test dan integration test, sehingga tujuan praktikum tercapai.

## 9. Link Repository

[https://github.com/iraagustin889/menu-restoran](https://github.com/iraagustin889/menu-restoran)