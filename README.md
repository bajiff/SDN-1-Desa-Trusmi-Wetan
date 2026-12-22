# Website Profil dan Portal Informasi SDN 1 Trusmi Wetan

Repository ini berisi aplikasi website resmi **SD Negeri 1 Trusmi Wetan**, Kecamatan Plered, Kabupaten Cirebon, Jawa Barat. Aplikasi menyediakan halaman profil sekolah untuk publik serta panel administrasi untuk mengelola konten.

## Identitas Sekolah

| Parameter | Keterangan |
|---|---|
| Nama sekolah | SDN 1 Trusmi Wetan |
| NPSN | 20215577 |
| Status | Negeri |
| Akreditasi | A |
| Kepala sekolah | Hj. Marpuah, S.Pd. |
| Alamat | Desa Trusmi Wetan, Kecamatan Plered, Kabupaten Cirebon, Jawa Barat 45154 |
| Email | sdn1trusmiwetan@gmail.com |
| Jam operasional awal | Senin-Kamis: 07.00-12.10; Jumat: 07.00-11.00; Sabtu: 07.00-11.30 WIB |

## Teknologi

- Next.js 16.4.6 dengan App Router
- React 19.3 dan TypeScript 5
- Tailwind CSS 4.3.3
- Turso / LibSQL melalui `@libsql/client`
- SQLite file lokal sebagai fallback pengembangan
- Jose untuk sesi JWT dan Bcryptjs untuk password
- Sharp untuk pemrosesan dan konversi gambar
- Lucide React untuk ikon
- pnpm 12.10.1
- ESLint 9

## Status Fitur Saat Ini

### Website publik

- Beranda dengan hero slide, profil singkat, unggulan sekolah, berita, kegiatan, prestasi, dan SPMB.
- Profil sekolah: kepala sekolah, sambutan, sejarah, visi, misi, dan tujuan.
- Identitas sekolah dan tautan Google Maps.
- Informasi kelas, rombel, guru, ekstrakurikuler, serta sarana dan prasarana.
- Daftar dan detail kegiatan sekolah.
- Daftar dan detail prestasi siswa.
- Daftar dan detail berita atau pengumuman.
- Galeri foto berdasarkan album.
- Informasi status SPMB, persyaratan, jadwal, brosur, dan bantuan PIP/KIP.
- Halaman kontak dengan email, WhatsApp, media sosial, jam operasional, dan lokasi.

### Panel administrasi

Panel tersedia di `/admin` setelah autentikasi. Modul pengelolaan meliputi:

- Identitas, profil, visi dan misi sekolah
- Pengaturan beranda dan hero slide
- Jam operasional dan informasi kontak
- Berita, kegiatan, prestasi, serta galeri
- Guru, rombel kelas, ekstrakurikuler, dan fasilitas
- Status, jadwal, persyaratan, dan pamflet SPMB
- Pengguna, perubahan kata sandi, dan catatan aktivitas
- Ringkasan statistik pada dashboard
- Tur atau panduan penggunaan admin

Autentikasi menggunakan cookie sesi HttpOnly, token JWT kedaluwarsa 30 menit, pembatasan 5 percobaan gagal, dan penguncian akun selama 15 menit.

## Rute Utama

| Jenis | Rute |
|---|---|
| Beranda | `/` |
| Profil | `/profil` |
| Identitas | `/identitas` |
| Kelas dan guru | `/kelas-guru` |
| Ekstrakurikuler | `/ekstrakurikuler` |
| Sarana prasarana | `/sarana-prasarana` |
| Kegiatan | `/kegiatan` dan `/kegiatan/[slug]` |
| Prestasi | `/prestasi` dan `/prestasi/[id]` |
| Berita | `/berita` dan `/berita/[slug]` |
| Galeri | `/galeri` |
| SPMB | `/spmb` |
| Kontak | `/hubungi-kami` |
| Login admin | `/admin/login` |
| Dashboard admin | `/admin` |

## Struktur Direktori

```text
.
├── public/                 # Aset statis dan berkas unggahan
├── src/
│   ├── app/
│   │   ├── admin/          # Halaman panel administrasi
│   │   ├── api/            # Route handler API
│   │   ├── beranda dan halaman publik/
│   │   └── layout.tsx
│   ├── components/         # Komponen header, footer, slider, galeri, dan admin
│   └── lib/                # Database, autentikasi, audit, format, dan utilitas
├── data/
│   └── school.db           # Database SQLite lokal saat DATABASE_URL tidak disetel
├── docs/                   # Dokumen pendukung
├── next.config.ts
├── package.json
├── pnpm-lock.yaml
└── pnpm-workspace.yaml
```

## Persyaratan

- Node.js 20.9 atau lebih baru
- pnpm 12.x
- Database Turso atau SQLite lokal

## Instalasi Lokal

1. Kloning repository:

   ```bash
   git clone https://github.com/bajiff/SDN-1-Desa-Trusmi-Wetan.git
   cd SDN-1-Desa-Trusmi-Wetan
   ```

2. Pasang dependensi:

   ```bash
   pnpm install
   ```

3. Buat file `.env.local`:

   ```env
   DATABASE_URL="file:./data/school.db"
   DATABASE_AUTH_TOKEN=""
   JWT_SECRET="ganti-dengan-kunci-rahasia-lokal"
   NEXT_PUBLIC_SITE_URL="http://localhost:3000"
   ```

   Jika `DATABASE_URL` tidak disetel, aplikasi otomatis memakai `data/school.db`.

4. Jalankan server pengembangan:

   ```bash
   pnpm dev
   ```

5. Buka `http://localhost:3000`.

## Konfigurasi Turso

Untuk produksi atau data cloud, setel variabel berikut:

```env
DATABASE_URL="libsql://<nama-database>-<region>.turso.io"
DATABASE_AUTH_TOKEN="<auth-token-turso>"
JWT_SECRET="<kunci-rahasia-panjang-dan-acak>"
NEXT_PUBLIC_SITE_URL="https://domain-sekolah.example"
```

- `DATABASE_URL` wajib untuk memakai database Turso. Format tanpa prefix `file:` akan diproses sebagai LibSQL.
- `DATABASE_AUTH_TOKEN` diperlukan untuk database Turso yang dilindungi token.
- `JWT_SECRET` digunakan untuk menandatangani sesi admin. Gunakan nilai unik untuk setiap lingkungan.
- `NEXT_PUBLIC_SITE_URL` digunakan sebagai metadata base URL.

Database akan membuat tabel yang dibutuhkan secara otomatis saat pertama kali diakses. Jika tabel pengguna masih kosong, aplikasi membuat akun super admin bawaan `admin` beserta data identitas dan jam operasional awal.

## Akun Administrasi

Login admin tersedia di `/admin/login`. Akun bawaan dibuat hanya ketika tabel pengguna kosong:

- Nama akun: `Pak Niko Rindi Mulyana`
- Username: `admin`
- Password: ditentukan oleh seed awal aplikasi

Karena repository harus aman dipublikasikan, jangan menyalin atau menyertakan password produksi di README atau variabel lingkungan. Segera ubah password bawaan melalui menu **Ubah Kata Sandi** setelah instalasi awal.

## Perintah Pengembangan

```bash
pnpm dev       # Jalankan Next.js development server
pnpm build     # Buat build produksi
pnpm start     # Jalankan hasil build produksi
pnpm lint      # Jalankan pemeriksaan ESLint
```

## Deployment

1. Pasang repository sebagai proyek Next.js pada platform deployment.
2. Setel `DATABASE_URL`, `DATABASE_AUTH_TOKEN`, `JWT_SECRET`, dan `NEXT_PUBLIC_SITE_URL` pada environment variables produksi.
3. Gunakan database Turso untuk data yang harus bertahan lintas redeploy atau platform serverless.
4. Jalankan `pnpm build`.
5. Pastikan login admin dan rute `/api/media/[id]` berfungsi setelah deployment.

Media yang diunggah diproses menjadi WebP dengan batas ukuran hingga 1600 piksel dan disimpan melalui mekanisme aplikasi/database sesuai konfigurasi penyimpanan.

## Lisensi

Repository ini dikembangkan untuk kepentingan profil dan pengelolaan informasi **SD Negeri 1 Trusmi Wetan**. Konten identitas, foto, berita, prestasi, dan aset sekolah harus digunakan sesuai izin pihak sekolah.
