# Panduan Deploy Netlify — Master Template Undangan

Project ini menggunakan TanStack Start + Nitro (SSR). Deploy sebagai aplikasi Netlify Functions, bukan dengan drag-and-drop folder source ke area deploy manual.

## A. Persiapan sebelum undangan dipublikasikan

Project ini sekarang adalah **master template**, bukan undangan final untuk pasangan tertentu. Sebelum dipakai client, edit `src/lib/invitation-data.ts` dan ganti seluruh placeholder dengan data yang sudah disetujui client:

- Nama lengkap dan nama panggilan kedua mempelai serta nama orang tua.
- Tanggal ISO, label tanggal, jam, nama gedung, alamat, dan `mapsQuery`.
- Cerita perjalanan pasangan.
- Nomor rekening dan nama pemilik rekening (jika digunakan).
- Alamat pengiriman hadiah (jika digunakan).
- URL video (jika digunakan).
- Ganti foto template di `src/assets/hero.jpg` dan `g1.jpg`–`g4.jpg` dengan aset milik client / yang sudah mendapat izin.
- Ganti musik `public/audio/music.mp3` hanya dengan audio yang penggunaannya diizinkan.

Bagian video dan hadiah digital otomatis disembunyikan jika datanya kosong. RSVP dan buku ucapan tetap tampil, tetapi baru dapat mengirim/menampilkan data setelah Supabase dikonfigurasi.

## B. Siapkan Supabase (untuk RSVP dan buku ucapan)

1. Buat atau pilih project Supabase milik undangan ini.
2. Buka **SQL Editor** di dashboard Supabase.
3. Jalankan seluruh SQL dari `drizzle/migrations/0000_migration.sql`.
4. Dari **Project Settings → API**, salin Project URL dan publishable key.
5. Pastikan tabel `public.rsvps` dan `public.wishes` sudah terbentuk.

Catatan keamanan: migrasi memberi akses publik untuk mengirim RSVP/ucapan dan membaca ucapan. Jangan memasukkan data pribadi sensitif ke kolom ucapan. Publishable key memang digunakan di browser; jangan pernah menaruh `service_role` atau secret key pada variabel `VITE_`.

## C. Deploy melalui GitHub (disarankan)

1. Ekstrak ZIP, lalu unggah isi folder project (folder `undangan`) ke repository GitHub.
2. Netlify → **Add new site → Import an existing project** → hubungkan repository.
3. Jika repository berisi folder lain di luar project, set **Base directory** ke folder project. Jika isi project berada di root repository, kosongkan Base directory.
4. Build command: `npm run build`.
5. Publish directory: `dist` (sudah diatur di `netlify.toml`).
6. Tambahkan Environment Variables di **Site configuration → Environment variables**:
   - `VITE_SUPABASE_URL` = Project URL Supabase
   - `VITE_SUPABASE_PUBLISHABLE_KEY` = publishable key Supabase
   - `SUPABASE_URL` = Project URL Supabase yang sama
   - `SUPABASE_PUBLISHABLE_KEY` = publishable key Supabase yang sama
7. Deploy. Setelah mengubah environment variables, jalankan deploy ulang.

Node.js versi 22 sudah ditetapkan melalui `netlify.toml`.

## D. Deploy melalui Netlify CLI

```bash
npm install
npm install --save-dev netlify-cli
npx netlify login
npx netlify init
npx netlify deploy --build --prod
```

Atur environment variables pada site Netlify sebelum menjalankan deploy produksi.

## E. Uji setelah deploy

- Buka link Netlify di ponsel dan desktop.
- Coba buka undangan melalui `?to=Nama%20Tamu`.
- Uji navigasi, countdown, galeri, peta, musik, dan tombol salin.
- Kirim RSVP percobaan dan pastikan baris masuk ke tabel `rsvps`.
- Kirim ucapan percobaan dan pastikan tampil serta masuk ke tabel `wishes`.
- Hapus data percobaan sebelum link dibagikan ke tamu.
- Periksa metadata dan preview link di aplikasi chat.

## Catatan

Build yang berhasil tidak otomatis berarti integrasi Supabase atau isi undangan sudah benar. Verifikasi seluruh data dan lakukan pengujian pada URL produksi sebelum menyerahkan link kepada client.
