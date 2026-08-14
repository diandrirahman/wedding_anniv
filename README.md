# Wedding Anniversary — Ayah & Ibu

Website single-page Vue + Tailwind untuk merayakan ulang tahun pernikahan orang tua.

## Menjalankan project

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
```

## Mengganti foto dan teks

Semua isi utama berada di `src/data/anniversary.js`.

1. Simpan foto di folder `public/photos/`, misalnya `public/photos/hero.webp`.
2. Isi path foto menggunakan path dari root situs, misalnya `heroPhoto: '/photos/hero.webp'`.
3. Untuk galeri, isi setiap properti `src` dengan path foto yang sesuai.
4. Ubah nama, cerita, timeline, ucapan, dan footer langsung pada object yang sama.

Rasio yang disarankan:

- Hero: portrait atau landscape lebar, minimal 1600 px pada sisi terpanjang.
- Cerita: rasio 4:3.
- Galeri: rasio 4:5.
- Gunakan WebP atau AVIF agar halaman tetap ringan.

## Deploy ke Vercel

1. Push project ke GitHub/GitLab/Bitbucket.
2. Import repository di Vercel.
3. Vercel akan mengenali Vite secara otomatis.
4. Gunakan build command `npm run build` dan output directory `dist` jika diminta.

Project ini tidak membutuhkan environment variable, backend, atau database.
