# SOGREENSITE SCHOOL

Website sekolah statis dengan HTML, CSS, dan JavaScript.

## Struktur proyek

```text
sgreensite-school/
├── index.html
├── admin.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    └── js/
        ├── app.js
        └── admin.js
```

## Menjalankan website

1. Ekstrak folder proyek.
2. Buka `index.html` di browser, atau jalankan server lokal sederhana.
3. Buka `admin.html` untuk mencoba dashboard.

Login demo:
- Username: `admin`
- Password: `sekolah123`

## Fitur prototipe

- Halaman beranda responsif biru-putih.
- Bagian profil, program, berita, kontak.
- Dashboard admin demo.
- Tambah, edit, dan hapus berita.
- Data berita disimpan pada `localStorage` browser.

## Batasan keamanan yang wajib diketahui

Ini adalah prototipe frontend untuk demonstrasi. Login demo dilakukan di JavaScript dan data disimpan di browser pengunjung. Karena itu:
- Password dapat dilihat dari kode sumber.
- Setiap browser/perangkat memiliki data masing-masing.
- Pengunjung yang memahami browser dapat memanipulasi data lokal.
- Ini **belum aman untuk dipasang sebagai dashboard admin publik** dan tidak menyediakan sinkronisasi antar pengguna.

Untuk operasional sekolah, gunakan backend/API dengan autentikasi server-side, password hashing, session/cookie aman, validasi input, database, HTTPS, backup, dan pembatasan hak akses. HTML/CSS/JS frontend ini dapat dipertahankan; backend dapat ditambahkan kemudian (misalnya PHP + MySQL pada hosting Hostinger).
