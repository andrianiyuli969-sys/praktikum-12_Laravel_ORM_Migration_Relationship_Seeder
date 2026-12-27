# Praktikum 12: Laravel ORM, Migration, Relationship, dan Seeder

Proyek *ecommerce* sederhana berbasis Laravel dengan pengelolaan hak akses menggunakan Spatie Laravel Permission.

**Nama:** Yuli Andriani  
**NIM:** 2511501042  
**Mata Kuliah:** PFS

## Fitur
- Autentikasi (registrasi, login, logout) dengan Laravel Breeze
- CRUD kategori dan produk
- Relasi kategori dan produk (one-to-many)
- Role `admin` dan `user`
- Tambah, ubah, dan hapus data hanya untuk admin

## Cara Menjalankan
```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan db:seed --class=RolePermissionSeeder
php artisan db:seed --class=UserSeeder
npm run dev
```

Lalu jalankan di terminal lain:
```bash
php artisan serve
```

## Akun Percobaan
| Role  | Email             | Password |
|-------|-------------------|----------|
| Admin | admin@example.com | password |
| User  | user@example.com  | password |

## Pengujian
Login sebagai `user@example.com`, lalu buka `/categories/create`. Halaman akan menampilkan `403 USER DOES NOT HAVE THE RIGHT ROLES`.
