# Tugas Pertemuan 10 - Pemrograman Web 2

Nama : Indri Oktavia Ramadani
NIM : 60324078
Matkul : Pemweb II (B)

## Deskripsi
Project ini merupakan aplikasi Perpustakaan berbasis Laravel yang digunakan untuk implementasi: 
- Migration & Seeder (normalisasi database kategori)
- Accessor & Scope pada Model Buku dan Anggota
- Testing Eloquent ORM menggunakan route


### Tugas 1
Membuat tabel kategori untuk normalisasi data buku agar tidak disimpan langsung di tabel buku.
Struktur Tabel kategori
- id (bigint, primary key, auto increment)
- nama_kategori (string 50, unique, not null)
- deskripsi (text, nullable)
- icon (string 50, nullable)
- warna (string 20, nullable)
- created_at
- updated_at

Command yang digunakan
php artisan make:migration create_kategori_table
php artisan make:model Kategori
php artisan make:seeder KategoriSeeder
php artisan migrate
php artisan db:seed

Data Seeder Kategori
- Programming (code-slash, primary)
- Database (database, success)
- Web Design (palette, info)
- Networking (wifi, warning)
- Data Science (graph-up, danger)

Screenshot Tugas 1
![tugas 1](screenshots/kategori.png)

![tugas 1](screenshots/buku.png)

![tugas 1](screenshots/anggota.png)

### Tugas 2
Mengimplementasikan Accessor dan Scope pada Model Buku dan Anggota menggunakan Eloquent Laravel.
MODEL BUKU
Accessor
1. Status Stok Badge
Menampilkan badge berdasarkan stok:
- 0 → Habis (danger)
- 1–5 → Menipis (warning)
- 6–15 → Sedang (info)
- 15 → Aman (success)

2. Tahun Label
- ≥ 2024 → Buku Baru
- < 2024 → Buku Lama


Scope
1. stokMenipis()
- Filter buku dengan stok < 5
2. hargaRange($min, $max)
- Filter buku berdasarkan rentang harga
3. terbaru()
- Filter buku dengan tahun_terbit ≥ 2024

MODEL ANGGOTA
Accessor
1. Status Badge
- Aktif → badge success
- Nonaktif → badge secondary
2. Kategori Usia
- < 20 → Remaja
- 20–50 → Dewasa
- 50 → Senior

Scope
1. jenisKelamin($jk)
- Filter berdasarkan jenis kelamin
2. terdaftarBulanIni()
- Filter anggota yang terdaftar bulan ini

Screenshot Tugas 2
![tugas 1](screenshots/test-accessor-scope.png)


TESTING ROUTE
Route Testing yang dibuat:
- /buku → list buku
- /buku/{id} → detail buku
- /anggota → list anggota
- /anggota/{id} → detail anggota
- /test-query → testing scope Eloquent
- /test-accessor-scope → testing accessor & scope

