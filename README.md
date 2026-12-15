# VideoBelajar

Platform pembelajaran video berbasis web. Project ini dibuat untuk mission ReactJS (Harisenin): menambahkan sisi interaktif pada website VideoBelajar dengan `useState` dan CRUD berbasis array of object.

## Fitur

- **Homepage** dengan daftar video course dan operasi CRUD yang tampil langsung di view:
  - **Read**: daftar course, filter kategori, dan pencarian judul/tutor
  - **Create**: tombol "Tambah Course" membuka form dengan validasi
  - **Update**: tombol "Edit" pada setiap kartu
  - **Delete**: tombol "Hapus" dengan dialog konfirmasi
- **Login** dan **Register** dengan validasi form (autentikasi masih simulasi, tanpa backend)
- Responsif untuk mobile, tablet, dan desktop
- Warna, tipografi (Poppins + DM Sans), ukuran, dan tombol mengikuti design system Figma

## Tech stack

React, React Router (HashRouter), Vite, CSS biasa dengan design token (`src/styles/tokens.css`).

## Menjalankan project

```bash
npm install
npm run dev       # development
npm run build     # production build ke folder dist
npm run preview   # cek hasil build
```

## Struktur folder

```
src/
  components/   Navbar, Footer, Hero, CourseCard, CourseFormModal, ...
  pages/        HomePage, LoginPage, RegisterPage
  data/         data awal course (array of object)
  utils/        helper format harga dan validasi
  styles/       design token, base style, style komponen umum
```

## Catatan implementasi

- State `courses` berada di `HomePage` (parent) dan diteruskan ke komponen anak lewat props beserta handler `onEdit` dan `onDelete`.
- Data tidak disimpan permanen, sehingga kembali ke data awal saat halaman di-refresh.
- `HashRouter` dipakai agar routing tetap jalan di hosting statis (GitHub Pages, Netlify, Vercel) tanpa konfigurasi tambahan.

## Deploy

Hubungkan repository ke Vercel atau Netlify dengan build command `npm run build` dan output directory `dist`.
