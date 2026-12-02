# Homel Real Estate Management

Aplikasi manajemen properti (real estate) sederhana.

## 🔗 URL

- **Production (InfinityFree):** https://homeland.infinityfree.io/
- **Local (development):** http://localhost/ci-homeland

## 🛠 Tech Stack

- **Backend:** CodeIgniter 4 (PHP)
- **Auth:** CodeIgniter Shield
- **Database:** MySQL (MariaDB)
- **Frontend:** Bootstrap + template Colorlib "Homeland"

## 📋 Fitur

- Daftar properti (beli/sewa)
- Pencarian properti (tipe, harga, lokasi, jenis rumah)
- Detail properti + galeri
- Simpan properti favorit
- Kirim permintaan properti
- Admin panel (CRUD properti, home type, galeri, admins)

## 🚀 Menjalankan Secara Lokal

1. Clone repo
2. `composer install`
3. Copy `.env.example` → `.env`, isi kredensial database
4. Import `SQL_FILE/ci-homeland.sql` ke database
5. Jalankan `php spark serve`

## 🔐 Akun Admin (default)

- Email: `admin.first@yahoo.com`
- Password: (lihat dump SQL / reset via `password_hash`)

## 📁 Struktur

```
app/       # Controller, Model, View, Filter, Config
public/    # Front controller + aset (css/js/gambar)
writable/  # Session, logs, cache
system/    # Framework CodeIgniter
vendor/    # Library PHP (Composer)
```
