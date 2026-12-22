# BAB III: PERANCANGAN ARSITEKTUR SISTEM

Website Informasi dan Profil SDN 1 Trusmi Wetan dirancang sebagai aplikasi web monolitik (monolith) berbasis **Next.js 15 (App Router)** dengan **SQLite (LibSQL/Turso)** sebagai basis data. Arsitektur ini dipilih untuk kesederhanaan pengembangan, deployment, dan pemeliharaan oleh satu pengembang serta satu super admin sekolah.

---

## 3.1 Diagram Arsitektur Sistem

Arsitektur sistem menggambarkan hubungan antara dua kelompok pengguna, aplikasi web (frontend + backend terpadu), dan basis data. Batas cakupan sistem adalah hingga pengelolaan konten oleh super admin; publik mengakses informasi tanpa autentikasi.

```mermaid
flowchart LR
    %% Actors
    Public(["Pengunjung Publik<br/>(Calon Wali Murid,<br/>Orang Tua, Masyarakat)"])
    Admin(["Super Admin<br/>(Pak Niko Rindi Mulyana)"])

    %% System Boundary
    subgraph Sistem["Website SDN 1 Trusmi Wetan"]
        direction TB
        
        subgraph Frontend["Frontend (Next.js App Router)"]
            PublicPages["Halaman Publik<br/>(Beranda, Profil, Prestasi,<br/>Kegiatan, SPMB, Galeri, dst.)"]
            AdminPages["Dashboard Admin<br/>(Login, Kelola Konten,<br/>Pengaturan, Audit Log)"]
        end

        subgraph Backend["Backend (Next.js Server Components<br/>+ API Routes + Server Actions)"]
            Auth["Autentikasi<br/>(JWT + HttpOnly Cookie)"]
            ContentAPI["Content API<br/>(CRUD: Berita, Prestasi,<br/>Kegiatan, Galeri, dll.)"]
            SettingsAPI["Settings API<br/>(Identitas, Jam Operasional,<br/>SPMB, Kontak, Misi, dll.)"]
            MediaAPI["Media API<br/>(Upload, Kompresi,<br/>Placeholder)"]
            AuditAPI["Audit Log API"]
        end

        subgraph Database["Database (SQLite / LibSQL)"]
            DB[(school.db<br/>22 Tabel Relasional)]
        end
    end

    %% Relationships
    Public -->|HTTPS GET (Tanpa Login)| PublicPages
    Admin -->|HTTPS GET/POST (Login Required)| AdminPages
    
    PublicPages -->|Server Components + fetch()| ContentAPI
    PublicPages -->|Server Components + fetch()| SettingsAPI
    
    AdminPages -->|Server Actions + API Routes| Auth
    AdminPages -->|Server Actions + API Routes| ContentAPI
    AdminPages -->|Server Actions + API Routes| SettingsAPI
    AdminPages -->|Server Actions + API Routes| MediaAPI
    AdminPages -->|Server Actions + API Routes| AuditAPI
    
    Auth -->|Query users| DB
    ContentAPI -->|CRUD Tables| DB
    SettingsAPI -->|CRUD Tables| DB
    MediaAPI -->|CRUD media| DB
    AuditAPI -->|INSERT audit_logs| DB
```

**Penjelasan Diagram:**
- **Pengunjung Publik**: Mengakses halaman publik melalui browser tanpa autentikasi. Data diambil via Server Components (SSR/SSG) yang memanggil fungsi query database langsung atau melalui API internal.
- **Super Admin**: Satu-satunya pengguna backend. Login via `/admin/login` (JWT di HttpOnly Cookie, expired 30 menit). Mengelola seluruh konten melalui dashboard (`/admin/*`).
- **Frontend**: Next.js App Router dengan React Server Components (RSC) untuk halaman publik, Client Components untuk interaktivitas (slider, dropdown, modal). Styling dengan Tailwind CSS.
- **Backend**: Terpadu dalam Next.js — API Routes (`/api/*`) untuk operasi CRUD, Server Actions untuk mutasi dari dashboard, Middleware untuk proteksi rute admin.
- **Database**: SQLite (`data/school.db`) diakses via `@libsql/client` dengan raw SQL parameterized queries. 22 tabel relasional (lihat ERD pada bagian 3.4).

---

## 3.2 Penjelasan Arsitektur Frontend, Backend, dan Database

### 3.2.1 Frontend (Lapisan Presentasi)

Frontend dibangun dengan **Next.js 15 App Router**, **React 19**, **Tailwind CSS 4**, dan **TypeScript**. Dua mode rendering digunakan:

| Halaman | Mode Rendering | Alasan |
|---------|----------------|--------|
| Publik (Beranda, Profil, Prestasi, Kegiatan, SPMB, Galeri, Berita, Hubungi Kami) | **Server Components (SSR)** | SEO optimal, keamanan (tidak ekspos API key), performa awal cepat, data fresh via `force-dynamic` atau `revalidate` |
| Dashboard Admin (`/admin/*`) | **Client Components + Server Actions** | Interaktivitas tinggi (form, modal, tabel, drag-drop), mutasi data via Server Actions, proteksi via middleware |
| Hero Slider, Dropdown Mobile, Modal Konfirmasi | **Client Components (`use client`)** | Butuh state browser, event listener |

**Struktur Utama:**
- `src/app/` — Routing berbasis file (App Router). Layout root (`layout.tsx`) menyediakan header, footer, font (Inter + Merriweather), global CSS.
- `src/components/` — Komponen reusable: `HeroSlider`, `ImageWithFallback`, `AdminLayout`, `DataTable`, `MediaUploader`, `StatusBadge`, `Pagination`, dsb.
- `src/lib/db.ts` — Fungsi `query()`, `queryOne()` untuk akses database dari Server Components.
- `public/` — Aset statis (logo, placeholder SVG, favicon).

**Responsivitas & Aksesibilitas:** Mobile-first breakpoints Tailwind (`sm:`, `md:`, `lg:`, `xl:`). Semantic HTML (`<header>`, `<main>`, `<section>`, `<footer>`, `<nav>`, `<article>`). Label form, alt image, kontras warna WCAG AA.

### 3.2.2 Backend (Lapisan Aplikasi)

Backend **terpadu** dalam Next.js (tidak terpisah sebagai service terpisah). Pola: **Modified MVC** — Model = fungsi query di `src/lib/db.ts` + raw SQL, View = React Components, Controller = API Routes (`src/app/api/*/route.ts`) + Server Actions.

**Komponen Utama:**

| Komponen | Lokasi | Tanggung Jawab |
|----------|--------|----------------|
| **Autentikasi** | `src/lib/auth.ts`, `src/app/api/auth/*/route.ts` | Login, logout, ganti kata sandi, rate limiting (5× gagal → lock 15 menit), JWT HS256 di HttpOnly Cookie, middleware proteksi `/admin/*` |
| **Content API** | `src/app/api/news/`, `achievements/`, `activities/`, `gallery/`, `extracurriculars/`, `facilities/`, `staff/`, `classes/`, `brochures/` | CRUD konten publik (GET publik, POST/PUT/DELETE butuh auth super_admin) |
| **Settings API** | `src/app/api/settings/`, `spmb/*`, `missions/`, `contact/`, `pengguna/`, `jam-operasional/`, `identitas/`, `profil/` | CRUD pengaturan tunggal & koleksi (identitas sekolah, jam operasional, sambutan, visi, misi, SPMB, kontak, media sosial) |
| **Media API** | `src/app/api/upload/route.ts`, `src/app/api/media/[id]/route.ts` | Upload multipart/form-data → kompresi Sharp (max 1200px, quality 80, WebP), simpan ke `public/uploads/` + metadata ke tabel `media`, hapus file & record |
| **Audit Log** | `src/app/api/audit-logs/route.ts`, `src/lib/audit.ts` | Pencatatan otomatis setiap mutasi (aksi, modul, entitas_id, ringkasan, user_id, waktu) |
| **Dashboard Stats** | `src/app/api/dashboard/stats/route.ts` | Ringkasan jumlah konten per modul untuk dashboard admin |

**Keamanan:**
- Password: bcryptjs (cost 10).
- Session: JWT 30 menit, HttpOnly, Secure (production), SameSite=Lax.
- Rate Limit: 5 percobaan gagal → lock akun 15 menit (tabel `users.failed_attempts`, `locked_until`).
- Upload: Validasi MIME (`image/*`, `application/pdf`), max 5 MB, rename file unik (timestamp + random), kompresi gambar.
- XSS: Output escaping otomatis React, `dangerouslySetInnerHTML` hanya untuk konten teks bersih (sambutan, visi) yang dikelola admin tepercaya.
- CSSS: SameSite=Lax cookie, Server Actions dengan `POST` + origin check.

### 3.2.3 Database (Lapisan Data)

**Engine:** SQLite via `@libsql/client` (driver LibSQL/Turso). File fisik: `data/school.db` (termasuk di repo, gitignored saat production). Migrasi: DDL di `initDb()` pada `src/lib/db.ts` (idempotent `CREATE TABLE IF NOT EXISTS` + `ALTER TABLE` untuk kolom baru).

**Skema Relasional:** 22 tabel (detail lengkap lihat ERD DBML di bagian 3.4). Kelompok tabel:

| Kelompok | Tabel | Keterangan |
|----------|-------|------------|
| **Autentikasi & Audit** | `users`, `audit_logs` | Satu akun super_admin, log aktivitas mutasi |
| **Media** | `media` | File upload (foto, dokumen PDF), metadata + base64 thumbnail |
| **Identitas & Profil Sekolah** | `school_identity`, `operating_hours`, `school_profile`, `site_settings`, `hero_slides`, `contact_info`, `missions` | Data tunggal (single-row) & koleksi (slides, misi) |
| **SPMB** | `spmb_settings`, `spmb_requirements`, `spmb_schedules`, `brochures` | Status pendaftaran, persyaratan, jadwal, pamflet |
| **Konten Publik (Koleksi)** | `news`, `achievements`, `activities`, `gallery_albums`, `gallery_items`, `extracurriculars`, `facilities`, `staff`, `classes` | CRUD penuh, status `terbit`/`draf`, urutan tampil, relasi ke `media` |
| **Relasi Kunci** | FK: `media_id` → `media.id`, `wali_kelas_id` → `staff.id`, `album_id` → `gallery_albums.id`, `logo_media_id`/`foto_kepsek_media_id`/`sejarah_media_id`/`hero_media_id`/`academic_media_id`/`media_id` → `media.id` | Integritas referensial via aplikasi (SQLite FK not enforced by default) |

**Strategi Placeholder:** Tabel `media` kolom `data_base64` menyimpan thumbnail WebP ≤ 200px (base64) untuk tampilan cepat tanpa request tambahan. Jika `media_id` null, komponen `ImageWithFallback` render SVG placeholder dari `/images/placeholder.svg`.

---

## 3.3 Alur Komunikasi Antarbagian Sistem

Komunikasi berlangsung via **HTTP(S) Request-Response** dan **Server Actions (POST ke endpoint internal Next.js)**. Berikut alur bisnis utama:

### 3.3.1 Alur Akses Halaman Publik (Contoh: Beranda)

| Langkah | Dari → Ke | Isi Komunikasi |
|---------|-----------|----------------|
| 1 | Browser → Next.js Server | `GET /` (HTML request) |
| 2 | Server Component (`page.tsx`) | `query()` ke `school_identity`, `site_settings`, `hero_slides`, `news`, `achievements`, `activities` |
| 3 | `src/lib/db.ts` → SQLite | `SELECT` multi-tabel (parallel `Promise.all`) |
| 4 | SQLite → Server Component | Rows array (plain object) |
| 5 | Server Component → Browser | HTML streamed (RSC payload + Client Components hydrasi) |
| 6 | Browser → Public/uploads | `GET /uploads/<file>.webp` (gambar hero, thumbnail berita, dll.) |

### 3.3.2 Alur Login Super Admin

| Langkah | Dari → Ke | Isi Komunikasi |
|---------|-----------|----------------|
| 1 | Browser → `POST /api/auth/login` | JSON `{ username, password }` |
| 2 | API Route → `src/lib/auth.ts` | `verifyPassword()`, cek `users` by username |
| 3 | `src/lib/auth.ts` → SQLite | `SELECT id, username, nama, password_hash, role, failed_attempts, locked_until FROM users WHERE username = ?` |
| 4 | SQLite → Auth | Row user |
| 5 | Auth | Bcrypt compare, cek lock, update `last_login_at`, reset `failed_attempts` |
| 6 | Auth → API Route | JWT token (HS256, 30 min) |
| 7 | API Route → Browser | `Set-Cookie: admin_session=<jwt>; HttpOnly; Secure; SameSite=Lax; Max-Age=1800` + JSON `{ success: true, user: {...} }` |
| 8 | Browser → `GET /admin/beranda` | Cookie dikirim otomatis |
| 9 | Middleware (`src/middleware.ts`) | `jwtVerify()`, validasi role `super_admin`, allow/redirect ke `/admin/login` |

### 3.3.3 Alur Super Admin Membuat Berita Baru (Server Action)

| Langkah | Dari → Ke | Isi Komunikasi |
|---------|-----------|----------------|
| 1 | Browser (Admin) → Server Action `createNewsAction(formData)` | `FormData` (judul, isi, tanggal, media_id, status) |
| 2 | Server Action → `getSession()` | Cek cookie, `jwtVerify()`, query `users` untuk role |
| 3 | Server Action → `initDb()` + `db.execute()` | `INSERT INTO news (judul, slug, isi, tanggal, media_id, status) VALUES (?, ?, ?, ?, ?, ?)` |
| 4 | Server Action → `logAudit()` | `INSERT INTO audit_logs (user_id, aksi, modul, entitas_id, ringkasan) VALUES (?, 'CREATE', 'news', ?, 'Membuat berita: <judul>')` |
| 5 | Server Action → `revalidatePath('/berita')` + `revalidatePath('/')` | Purge cache Next.js (ISR) |
| 6 | Server Action → Browser | JSON `{ success: true, data: { id, ... } }` |
| 7 | Browser (Admin UI) | Toast sukses, redirect ke `/admin/berita` |

### 3.3.4 Alur Upload Foto (Media API)

| Langkah | Dari → Ke | Isi Komunikasi |
|---------|-----------|----------------|
| 1 | Browser (Admin) → `POST /api/upload` | `multipart/form-data` (file, alt opsional) |
| 2 | API Route → Sharp | Baca buffer, `resize({ width: 1200, withoutEnlargement: true }).webp({ quality: 80 })` |
| 3 | API Route → Filesystem | Simpan ke `public/uploads/<timestamp>-<random>.webp` |
| 4 | API Route → Sharp (thumb) | `resize({ width: 200 }).webp({ quality: 60 }).toBuffer()` → base64 |
| 5 | API Route → SQLite | `INSERT INTO media (file_path, original_name, mime_type, size_bytes, width, height, data_base64) VALUES (?, ?, ?, ?, ?, ?, ?)` |
| 6 | API Route → Browser | JSON `{ success: true, data: { id, file_path, width, height, data_base64 } }` |

---

## 3.4 Diagram UML

### 3.4.1 Use Case Diagram

```mermaid
flowchart LR
    %% Actors
    Public([Pengunjung Publik])
    Admin([Super Admin])

    %% System Boundary
    subgraph Sistem["Website SDN 1 Trusmi Wetan"]
        direction TB
        
        %% Public Use Cases
        UC1((Lihat Beranda & Slider))
        UC2((Lihat Profil Sekolah))
        UC3((Lihat Identitas & Akreditasi))
        UC4((Lihat Kelas & Guru))
        UC5((Lihat Ekstrakurikuler))
        UC6((Lihat Sarana & Prasarana))
        UC7((Lihat Kegiatan & Rutin))
        UC8((Lihat Prestasi))
        UC9((Lihat Berita & Pengumuman))
        UC10((Lihat Galeri Foto))
        UC11((Lihat Informasi SPMB))
        UC12((Lihat Hubungi Kami & Peta))
        
        %% Admin Use Cases
        UC13((Login / Logout))
        UC14((Ubah Kata Sandi))
        UC15((Lihat Dashboard Ringkasan))
        UC16((Kelola Berita & Pengumuman))
        UC17((Kelola Prestasi))
        UC18((Kelola Kegiatan))
        UC19((Kelola Galeri & Album))
        UC20((Kelola Ekstrakurikuler))
        UC21((Kelola Fasilitas))
        UC22((Kelola Guru & Tenaga Kependidikan))
        UC23((Kelola Kelas / Rombel))
        UC24((Kelola Identitas Sekolah))
        UC25((Kelola Jam Operasional))
        UC26((Kelola Profil Kepala Sekolah))
        UC27((Kelola Visi, Misi, Tujuan))
        UC28((Kelola Pengaturan Beranda))
        UC29((Kelola Kontak & Media Sosial))
        UC30((Kelola SPMB: Status, Persyaratan, Jadwal, Pamflet))
        UC31((Kelola Misi))
        UC32((Kelola Media: Upload, Hapus, Placeholder))
        UC33((Lihat Audit Log))
    end

    %% Relationships
    Public --> UC1
    Public --> UC2
    Public --> UC3
    Public --> UC4
    Public --> UC5
    Public --> UC6
    Public --> UC7
    Public --> UC8
    Public --> UC9
    Public --> UC10
    Public --> UC11
    Public --> UC12

    Admin --> UC13
    Admin --> UC14
    Admin --> UC15
    Admin --> UC16
    Admin --> UC17
    Admin --> UC18
    Admin --> UC19
    Admin --> UC20
    Admin --> UC21
    Admin --> UC22
    Admin --> UC23
    Admin --> UC24
    Admin --> UC25
    Admin --> UC26
    Admin --> UC27
    Admin --> UC28
    Admin --> UC29
    Admin --> UC30
    Admin --> UC31
    Admin --> UC32
    Admin --> UC33

    %% Include relationships (implicit in CRUD)
    UC16 -. include .-> UC32
    UC17 -. include .-> UC32
    UC18 -. include .-> UC32
    UC19 -. include .-> UC32
    UC20 -. include .-> UC32
    UC21 -. include .-> UC32
    UC22 -. include .-> UC32
    UC23 -. include .-> UC32
    UC24 -. include .-> UC32
    UC26 -. include .-> UC32
    UC28 -. include .-> UC32
    UC30 -. include .-> UC32
```

**Keterangan:** Pengunjung Publik hanya memiliki akses baca (read-only) ke seluruh halaman informasi. Super Admin memiliki akses penuh (CRUD) ke semua modul konten, pengaturan, media, dan audit log. Use case `Kelola Media` di-include oleh hampir semua use case kelola konten karena foto bersifat opsional tapi terintegrasi.

---

### 3.4.2 Activity Diagram

#### Activity Diagram: Akses Halaman Publik (Swimlane: Pengunjung & Server)

```mermaid
flowchart TD
    Start([Mulai])
    End([Selesai])

    subgraph Pengunjung["Pengunjung Publik"]
        P1[Buka URL halaman\n(Beranda/Profil/Prestasi/dst.)]
        P2[Tampilkan Konten\nHTML + Gambar]
    end

    subgraph Server["Server Next.js"]
        S1[Terima Request GET]
        S2{Server Component\natau Client Component?}
        S3[Server Component:\nJalankan query()\nke SQLite (parallel)]
        S4[Client Component:\nFetch API Route\n/data/...]
        S5[SQLite Eksekusi\nSELECT]
        S6[Kembalikan Rows\nPlain Object]
        S7[Render RSC Payload\n+ Hydrasi Client Components]
        S8[Stream HTML ke Browser]
        S9[Static File Server\n/public/uploads/*.webp]
    end

    Start --> P1
    P1 --> S1
    S1 --> S2
    S2 -->|Server Component| S3
    S2 -->|Client Component| S4
    S3 --> S5
    S4 -->|GET /api/...| S5
    S5 --> S6
    S6 --> S7
    S7 --> S8
    S8 --> P2
    P2 -->|Jika butuh gambar| S9
    S9 -->|File Gambar| P2
    P2 --> End
```

#### Activity Diagram: Login Super Admin

```mermaid
flowchart TD
    Start([Mulai])
    End([Selesai])

    subgraph Admin["Super Admin"]
        A1[Buka /admin/login]
        A2[Isi Username & Password]
        A3[Klik Masuk]
        A4{Login Berhasil?}
        A5[Tampilkan Error\n& Coba Lagi]
        A6[Masuk Dashboard\n/admin/beranda]
    end

    subgraph Server["Server Next.js"]
        S1[GET /admin/login\nRender Form Login]
        S2[POST /api/auth/login\nTerima JSON]
        S3[Cek Rate Limit\n& Locked Until]
        S4[Query users\nWHERE username = ?]
        S5[Bcrypt Verify\nPassword]
        S6{Valid & Tidak Lock?}
        S7[Update last_login_at\nReset failed_attempts]
        S8[Generate JWT\nHS256 30 min]
        S9[Set-Cookie\nHttpOnly Secure Lax]
        S10[Return JSON\n{success, user}]
        S11[Middleware\njwtVerify + Role Check]
        S12[Allow /admin/*]
    end

    Start --> A1
    A1 --> S1
    S1 --> A2
    A2 --> A3
    A3 --> S2
    S2 --> S3
    S3 -->|Locked| A5
    S3 -->|Not Locked| S4
    S4 --> S5
    S5 --> S6
    S6 -->|Tidak Valid| A5
    S6 -->|Valid| S7
    S7 --> S8
    S8 --> S9
    S9 --> S10
    S10 --> A4
    A4 -->|Gagal| A5
    A4 -->|Sukses| A6
    A6 --> S11
    S11 --> S12
    S12 --> End
    A5 --> A2
```

#### Activity Diagram: Super Admin Membuat/Mengubah Konten (Contoh: Berita)

```mermaid
flowchart TD
    Start([Mulai])
    End([Selesai])

    subgraph Admin["Super Admin"]
        A1[Buka /admin/berita]
        A2[Klik Tambah / Edit]
        A3[Isi Form:\nJudul, Isi, Tanggal,\nStatus, Foto (opsional)]
        A4[Klik Simpan]
        A5{Validasi\nClient-side OK?}
        A6[Tampilkan Error Form]
        A7[Loading...]
        A8{Server Response\nSukses?}
        A9[Tampilkan Toast Error]
        A10[Toast Sukses\nRedirect ke Daftar]
    end

    subgraph Server["Server Next.js (Server Action)"]
        S1[getSession()\nValidasi JWT + Role]
        S2{Auth OK?}
        S3[Return 401 Unauthorized]
        S4[Jika Upload Foto:\nPOST /api/upload\n→ media_id]
        S5[initDb()\nDB Execute INSERT/UPDATE\nnews table]
        S6[logAudit()\nINSERT audit_logs]
        S7[revalidatePath()\nPurge Cache ISR]
        S8[Return JSON\n{success, data}]
    end

    Start --> A1
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 -->|Tidak| A6
    A6 --> A3
    A5 -->|Ya| A7
    A7 --> S1
    S1 --> S2
    S2 -->|Tidak| S3
    S3 --> A9
    A9 --> A3
    S2 -->|Ya| S4
    S4 --> S5
    S5 --> S6
    S6 --> S7
    S7 --> S8
    S8 --> A8
    A8 -->|Gagal| A9
    A9 --> A3
    A8 -->|Sukses| A10
    A10 --> End
```

---

### 3.4.3 Sequence Diagram

#### Sequence Diagram: Akses Halaman Publik (Beranda)

```mermaid
sequenceDiagram
    actor User as Pengunjung
    participant Browser
    participant NextJS as Next.js Server
    participant DB as SQLite (school.db)
    participant FS as File System\n(public/uploads)

    User->>Browser: Klik link / buka beranda
    Browser->>NextJS: GET /
    activate NextJS
    NextJS->>NextJS: Server Component page.tsx
    par Parallel Queries
        NextJS->>DB: SELECT * FROM school_identity LIMIT 1
        NextJS->>DB: SELECT * FROM site_settings LIMIT 1
        NextJS->>DB: SELECT * FROM hero_slides WHERE status='terbit' ORDER BY urutan
        NextJS->>DB: SELECT n.*, m.file_path FROM news n LEFT JOIN media m ... WHERE n.status='terbit' ORDER BY tanggal DESC LIMIT 3
        NextJS->>DB: SELECT a.*, m.file_path FROM achievements a LEFT JOIN media m ... WHERE a.status='terbit' ORDER BY tahun DESC LIMIT 4
        NextJS->>DB: SELECT act.*, m.file_path FROM activities act LEFT JOIN media m ... WHERE act.status='terbit' AND act.is_rutin=1 LIMIT 4
    end
    DB-->>NextJS: Rows (Plain Objects)
    NextJS->>NextJS: Render RSC Payload + Client Components
    NextJS-->>Browser: Stream HTML (RSC + Hydration Script)
    deactivate NextJS
    Browser->>Browser: Hydrate Client Components (HeroSlider, dll.)
    par Lazy Load Images
        Browser->>FS: GET /uploads/hero-slide-1.webp
        Browser->>FS: GET /uploads/news-1.webp
        Browser->>FS: GET /uploads/achievement-1.webp
    end
    FS-->>Browser: Image Binary (WebP)
    Browser-->>User: Tampilkan Halaman Lengkap
```

#### Sequence Diagram: Login Super Admin

```mermaid
sequenceDiagram
    actor Admin as Super Admin
    participant Browser
    participant LoginAPI as POST /api/auth/login
    participant AuthLib as src/lib/auth.ts
    participant DB as SQLite (school.db)
    participant Middleware as Next.js Middleware

    Admin->>Browser: Buka /admin/login
    Browser->>NextJS: GET /admin/login
    NextJS-->>Browser: HTML Form Login
    Admin->>Browser: Isi username, password, klik Masuk
    Browser->>LoginAPI: POST /api/auth/login {username, password}
    activate LoginAPI
    LoginAPI->>AuthLib: verifyPassword + getSession logic
    activate AuthLib
    AuthLib->>DB: SELECT id, username, nama, password_hash, role, failed_attempts, locked_until FROM users WHERE username = ?
    DB-->>AuthLib: Row User
    AuthLib->>AuthLib: Check locked_until > now?
    alt Locked
        AuthLib-->>LoginAPI: {locked: true, remainingMinutes}
        LoginAPI-->>Browser: 429 {success: false, message: "Akun terkunci..."}
    else Not Locked
        AuthLib->>AuthLib: bcrypt.compare(password, password_hash)
        alt Password Salah
            AuthLib->>DB: UPDATE users SET failed_attempts = failed_attempts + 1, locked_until = ? WHERE id = ?
            AuthLib-->>LoginAPI: {success: false, message: "Kata sandi salah"}
        else Password Benar
            AuthLib->>DB: UPDATE users SET failed_attempts = 0, locked_until = NULL, last_login_at = ? WHERE id = ?
            AuthLib->>AuthLib: SignJWT({id, username, nama, role}, HS256, 30m)
            AuthLib-->>LoginAPI: JWT Token
            LoginAPI->>Browser: Set-Cookie: admin_session=<jwt>; HttpOnly; Secure; SameSite=Lax; Max-Age=1800
            LoginAPI-->>Browser: 200 {success: true, user: {id, username, nama, role}}
        end
    end
    deactivate AuthLib
    deactivate LoginAPI
    Browser->>Browser: Simpan Cookie, Redirect ke /admin/beranda
    Browser->>NextJS: GET /admin/beranda (Cookie dikirim)
    activate Middleware
    Middleware->>AuthLib: jwtVerify(cookie)
    AuthLib->>DB: SELECT username, nama, role FROM users WHERE id = ?
    DB-->>AuthLib: Row User
    AuthLib-->>Middleware: {id, username, nama, role}
    alt Role != super_admin
        Middleware-->>Browser: 307 Redirect /admin/login
    else Role == super_admin
        Middleware-->>NextJS: NextResponse.next()
        NextJS-->>Browser: HTML Dashboard
    end
    deactivate Middleware
```

#### Sequence Diagram: Super Admin Membuat Berita (Server Action)

```mermaid
sequenceDiagram
    actor Admin as Super Admin
    participant Browser
    participant Action as Server Action\ncreateNewsAction()
    participant AuthLib as src/lib/auth.ts
    participant UploadAPI as POST /api/upload
    participant DB as SQLite (school.db)
    participant AuditLib as src/lib/audit.ts
    participant Cache as Next.js Cache\n(revalidatePath)

    Admin->>Browser: Buka /admin/berita, klik Tambah
    Browser->>Browser: Render Form (Client Component)
    Admin->>Browser: Isi Judul, Isi, Tanggal, Pilih Foto, Status=terbit
    Admin->>Browser: Klik Simpan
    Browser->>Action: Server Action createNewsAction(formData)
    activate Action
    Action->>AuthLib: getSession()
    activate AuthLib
    AuthLib->>DB: SELECT ... FROM users WHERE id = ? (dari JWT)
    DB-->>AuthLib: Row User (role=super_admin)
    AuthLib-->>Action: {id, username, nama, role}
    deactivate AuthLib
    
    alt Foto Dipilih
        Action->>UploadAPI: POST /api/upload (multipart/form-data)
        activate UploadAPI
        UploadAPI->>UploadAPI: Sharp resize 1200px, WebP quality 80
        UploadAPI->>FS: Write public/uploads/<timestamp>.webp
        UploadAPI->>UploadAPI: Sharp thumb 200px, base64
        UploadAPI->>DB: INSERT INTO media (...) VALUES (...)
        DB-->>UploadAPI: media_id
        UploadAPI-->>Action: {success: true, data: {id: media_id}}
        deactivate UploadAPI
    else Tidak Ada Foto
        Action->>Action: media_id = NULL
    end
    
    Action->>Action: slug = slugify(judul) + unique suffix
    Action->>DB: INSERT INTO news (judul, slug, isi, tanggal, media_id, status) VALUES (?, ?, ?, ?, ?, ?)
    DB-->>Action: lastInsertRowid (news_id)
    Action->>AuditLib: logAudit(user_id, 'CREATE', 'news', news_id, 'Membuat berita: <judul>')
    AuditLib->>DB: INSERT INTO audit_logs (...) VALUES (...)
    DB-->>AuditLib: OK
    Action->>Cache: revalidatePath('/berita'), revalidatePath('/')
    Cache-->>Action: OK
    Action-->>Browser: {success: true, data: {id: news_id, ...}}
    deactivate Action
    Browser->>Browser: Toast Sukses, Router.push('/admin/berita')
```

---

## 3.5 Entity Relationship Diagram (ERD) — DBML

ERD berikut merepresentasikan skema database **sebenarnya** dari `src/lib/db.ts` (22 tabel). Sintaks DBML valid untuk [dbdiagram.io](https://dbdiagram.io).

```dbml
// ============================
// ENUM DEFINITIONS
// ============================
Enum user_role {
  super_admin
  admin
}

Enum content_status {
  draf
  terbit
}

Enum media_mime_category {
  image
  pdf
}

Enum spmb_registration_status {
  dibuka
  ditutup
}

Enum spmb_schedule_stage {
  pendaftaran
  daftar_ulang
}

Enum audit_action {
  CREATE
  UPDATE
  DELETE
  LOGIN
  LOGOUT
  PASSWORD_CHANGE
}

Enum activity_type {
  rutin
  non_rutin
}

// ============================
// TABLE DEFINITIONS
// ============================

Table users {
  id integer [pk, increment]
  username varchar(100) [not null, unique]
  nama varchar(200) [not null]
  password_hash varchar(255) [not null]
  role user_role [not null, default: 'admin']
  failed_attempts integer [not null, default: 0]
  locked_until datetime
  last_login_at datetime
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Satu akun super_admin (Pak Niko). Kolom role ditambah via ALTER TABLE.'
}

Table media {
  id integer [pk, increment]
  file_path varchar(500) [not null]
  original_name varchar(255)
  mime_type varchar(100) [not null]
  size_bytes integer [not null]
  width integer
  height integer
  data_base64 text
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'File disimpan di public/uploads/. data_base64 = thumbnail 200px WebP base64 untuk placeholder cepat.'
  indexes {
    created_at
  }
}

Table school_identity {
  id integer [pk, increment]
  nama_sekolah varchar(200) [not null, default: 'SDN 1 Trusmi Wetan']
  npsn varchar(20) [default: '20215577']
  status_sekolah varchar(50) [default: 'Negeri']
  akreditasi varchar(10) [default: 'A']
  alamat text [default: 'Desa Trusmi Wetan, Kec. Plered, Kabupaten Cirebon, Jawa Barat 45154']
  maps_url varchar(500) [default: 'https://maps.google.com/?q=SDN+1+Trusmi+Wetan+Cirebon']
  logo_media_id integer
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Single-row table (hanya 1 record). logo_media_id → media.id'
}

Table operating_hours {
  id integer [pk, increment]
  hari varchar(20) [not null, unique]
  jam_buka varchar(10)
  jam_tutup varchar(10)
  is_libur integer [not null, default: 0]
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: '7 record (Senin–Minggu). jam_buka/jam_tutup format HH:MM. Minggu is_libur=1.'
}

Table school_profile {
  id integer [pk, increment]
  nama_kepala_sekolah varchar(200) [default: 'Hj. Marpuah, S.Pd.']
  sambutan text
  foto_kepsek_media_id integer
  sejarah text
  sejarah_media_id integer
  visi text
  tujuan text
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Single-row table. FK ke media: foto_kepsek_media_id, sejarah_media_id'
}

Table site_settings {
  id integer [pk, increment]
  hero_title varchar(200) [default: 'Membentuk Generasi Berkarakter, Cerdas, dan Berbudaya']
  hero_subtitle varchar(500) [default: 'Selamat Datang di Website Resmi SDN 1 Trusmi Wetan, Wadah Pembelajaran Ramah Anak dan Berprestasi.']
  hero_media_id integer
  intro_text text
  stat_siswa integer [default: 312]
  stat_guru integer [default: 16]
  stat_rombel integer [default: 12]
  stat_prestasi integer [default: 20]
  academic_badge varchar(100) [default: 'AKADEMIK & KEUNGGULAN']
  academic_title varchar(200) [default: 'Belajar, Berkembang, Berprestasi.']
  academic_media_id integer
  academic_card_title varchar(100) [default: 'Pendidikan Karakter Holistik']
  academic_card_subtitle varchar(200) [default: 'Religi • Prestasi • Budi Pekerti']
  academic_features text
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Single-row table. academic_features = JSON array fitur akademik. FK ke media: hero_media_id, academic_media_id'
}

Table hero_slides {
  id integer [pk, increment]
  badge varchar(100)
  title varchar(200) [not null]
  subtitle varchar(500)
  primary_btn_text varchar(100) [default: 'PENDAFTARAN SPMB']
  primary_btn_href varchar(200) [default: '/spmb']
  secondary_btn_text varchar(100) [default: 'JELAJAHI PROFIL']
  secondary_btn_href varchar(200) [default: '/profil']
  media_id integer
  urutan integer [not null, default: 0]
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Carousel hero beranda. status: terbit/draf. FK media_id → media.id'
  indexes {
    urutan
    status
  }
}

Table contact_info {
  id integer [pk, increment]
  telepon_publik varchar(50) [default: '(0231) 321890']
  email_publik varchar(200) [default: 'sdn1trusmiwetan@gmail.com']
  whatsapp varchar(20) [default: '6281234567890']
  instagram_url varchar(500) [default: 'https://instagram.com/sdn1trusmiwetan']
  tiktok_url varchar(500) [default: 'https://tiktok.com/@sdn1trusmiwetan']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Single-row table. Kontak publik & media sosial di footer.'
}

Table spmb_settings {
  id integer [pk, increment]
  status_pendaftaran spmb_registration_status [not null, default: 'ditutup']
  teks_pengantar text
  info_pip_kip text
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Single-row table. Status: dibuka/ditutup.'
}

Table spmb_requirements {
  id integer [pk, increment]
  nama_dokumen varchar(200) [not null]
  keterangan text
  urutan integer [not null, default: 0]
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Persyaratan SPMB (AKta Kelahiran, KK, KTP, Pas Foto, Ijazah TK, KIP).'
  indexes {
    urutan
    status
  }
}

Table spmb_schedules {
  id integer [pk, increment]
  tahap spmb_schedule_stage [not null]
  tanggal_mulai date [not null]
  tanggal_selesai date
  keterangan text
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Tahap: pendaftaran / daftar_ulang.'
  indexes {
    tahap
    status
  }
}

Table brochures {
  id integer [pk, increment]
  judul varchar(200) [not null]
  media_id integer [not null]
  tahun integer [default: 2026]
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Pamflet SPMB (PDF/gambar). FK media_id → media.id'
  indexes {
    tahun
    status
  }
}

Table missions {
  id integer [pk, increment]
  poin_misi text [not null]
  urutan integer [not null, default: 0]
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: '5 poin misi sekolah. Urutan menentukan tampil.'
  indexes {
    urutan
    status
  }
}

Table news {
  id integer [pk, increment]
  judul varchar(300) [not null]
  slug varchar(350) [not null, unique]
  isi text [not null]
  tanggal date [not null]
  media_id integer
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Berita & pengumuman. slug unik untuk URL /berita/<slug>. FK media_id → media.id'
  indexes {
    status
    tanggal
    slug
  }
}

Table achievements {
  id integer [pk, increment]
  nama_prestasi varchar(300) [not null]
  peraih varchar(200)
  tingkat varchar(100)
  tahun integer
  media_id integer
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Prestasi siswa/sekolah. ~20 record target. FK media_id → media.id'
  indexes {
    status
    tahun
  }
}

Table activities {
  id integer [pk, increment]
  judul varchar(300) [not null]
  slug varchar(350) [not null, unique]
  deskripsi text
  tanggal date
  is_rutin integer [not null, default: 0]
  media_id integer
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Kegiatan sekolah. is_rutin: 1=rutin (Salat Duha, Senam Sabtu, Upacara Senin), 0=non-rutin. FK media_id → media.id'
  indexes {
    status
    is_rutin
    tanggal
    slug
  }
}

Table gallery_albums {
  id integer [pk, increment]
  nama_album varchar(200) [not null]
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Album galeri (Kegiatan Belajar, Prestasi, Upacara, Fasilitas).'
}

Table gallery_items {
  id integer [pk, increment]
  media_id integer [not null]
  keterangan text
  album_id integer
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Item foto di galeri. FK media_id → media.id, FK album_id → gallery_albums.id'
  indexes {
    album_id
    status
  }
}

Table extracurriculars {
  id integer [pk, increment]
  nama varchar(200) [not null]
  deskripsi text
  pembina varchar(200)
  jadwal varchar(200)
  urutan integer [not null, default: 0]
  media_id integer
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Ekstrakurikuler (Pramuka, Karate, Drumband, Tenis Meja, Tari Batik, Voli Mini). FK media_id → media.id'
  indexes {
    urutan
    status
  }
}

Table facilities {
  id integer [pk, increment]
  nama varchar(200) [not null]
  deskripsi text
  jumlah integer
  kondisi varchar(50)
  media_id integer
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Sarana & prasarana (Ruang Kelas, Perpustakaan, Lab Chromebook, Lapangan, UKS, Musholla). FK media_id → media.id'
  indexes {
    status
  }
}

Table staff {
  id integer [pk, increment]
  nama varchar(200) [not null]
  jabatan varchar(200) [not null]
  mata_pelajaran varchar(200)
  urutan integer [not null, default: 0]
  media_id integer
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Guru & tenaga kependidikan (12 orang: Kepala Sekolah, 10 Guru Kelas/Mapel, 1 Operator). FK media_id → media.id'
  indexes {
    urutan
    status
  }
}

Table classes {
  id integer [pk, increment]
  nama_rombel varchar(50) [not null]
  wali_kelas_id integer
  jumlah_siswa integer
  urutan integer [not null, default: 0]
  status content_status [not null, default: 'terbit']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: '12 Rombel (Kelas 1A–6B). FK wali_kelas_id → staff.id'
  indexes {
    urutan
    status
  }
}

Table audit_logs {
  id integer [pk, increment]
  user_id integer
  aksi audit_action [not null]
  modul varchar(100) [not null]
  entitas_id integer
  ringkasan text
  waktu datetime [not null, default: `CURRENT_TIMESTAMP`]

  Note: 'Log aktivitas mutasi data. user_id → users.id (nullable untuk sistem).'
  indexes {
    user_id
    modul
    waktu
  }
}

// ============================
// RELATIONSHIPS (REFERENCES)
// ============================

// Media references (polymorphic via media_id)
Ref: school_identity.logo_media_id > media.id
Ref: school_profile.foto_kepsek_media_id > media.id
Ref: school_profile.sejarah_media_id > media.id
Ref: site_settings.hero_media_id > media.id
Ref: site_settings.academic_media_id > media.id
Ref: hero_slides.media_id > media.id
Ref: spmb_requirements.media_id > media.id  // not used currently, but reserved
Ref: spmb_schedules.media_id > media.id    // not used currently, but reserved
Ref: brochures.media_id > media.id
Ref: news.media_id > media.id
Ref: achievements.media_id > media.id
Ref: activities.media_id > media.id
Ref: gallery_items.media_id > media.id
Ref: extracurriculars.media_id > media.id
Ref: facilities.media_id > media.id
Ref: staff.media_id > media.id

// Gallery album relation
Ref: gallery_items.album_id > gallery_albums.id

// Staff - Classes relation
Ref: classes.wali_kelas_id > staff.id

// Audit log relation
Ref: audit_logs.user_id > users.id

// Note: SQLite foreign keys not enforced by default; integritas dijaga di lapisan aplikasi.
// Gunakan `PRAGMA foreign_keys = ON;` jika ingin enforce di level DB.
```

---

## Catatan Perubahan (Mapping Referensi → Project)

| Aspek | Referensi (SIPANDU SOSIAL - JAMKESDA) | Project Saat Ini (SDN 1 Trusmi Wetan) | Catatan |
|-------|----------------------------------------|----------------------------------------|---------|
| **Nama Sistem** | SIPANDU SOSIAL (JAMKESDA Kabupaten Cirebon) | Website Informasi & Profil SDN 1 Trusmi Wetan | Berbeda domain: layanan administrasi kesehatan vs. profil sekolah |
| **Arsitektur** | Laravel 11/12 (MVC terpisah), MySQL 8.0 | Next.js 15 App Router (Monolith), SQLite (LibSQL) | Next.js fullstack menggabungkan frontend+backend; SQLite untuk kesederhanaan |
| **Aktor** | 4: Masyarakat, Admin Puskesos, Admin Dinas Sosial, Super Admin | 2: Pengunjung Publik (tanpa login), Super Admin (1 akun) | Tidak ada multi-role admin, tidak ada registrasi publik |
| **Use Case Utama** | Registrasi, Pengajuan JAMKESDA, Verifikasi Bertahap, Surat Otomatis (4 jenis), QR Code | CRUD Konten Publik (12 modul), CRUD Pengaturan (9 modul), Upload Media, Audit Log | Fokus: manajemen informasi statis, bukan alur kerja administratif berkas |
| **Database** | 8 tabel (users, desa, profil_desa, pengajuan, dokumen_pengajuan, template_surat, surat, riwayat_status) | 22 tabel (users, media, school_identity, operating_hours, school_profile, site_settings, hero_slides, contact_info, spmb_settings, spmb_requirements, spmb_schedules, brochures, missions, news, achievements, activities, gallery_albums, gallery_items, extracurriculars, facilities, staff, classes, audit_logs) | Lebih banyak tabel untuk konten CMS fleksibel; tabel `media` sentral untuk semua upload |
| **Autentikasi** | Laravel Auth + Middleware Role + Session | JWT HS256 (30 min) + HttpOnly Cookie + Middleware + Rate Limit (5× lock 15 min) | Lebih ketat: lockout, bcrypt cost 10, dummy hash timing attack prevention |
| **Surat Otomatis** | 4 jenis (Permohonan Desa, SKTM, SPTJM, Rekomendasi Dinsos) + QR Code | **Tidak ada** | Di luar cakupan (website informasi saja) |
| **SPMB** | Tidak ada | Modul lengkap: Settings, Persyaratan, Jadwal, Pamflet, Status Dibuka/Ditutup | Khusus kebutuhan sekolah |
| **Media/Upload** | Dokumen persyaratan (KTP, KK, dll.) | Foto konten (hero, berita, prestasi, kegiatan, galeri, fasilitas, guru, pamflet PDF) + Thumbnail Base64 | Kompresi Sharp otomatis, placeholder SVG sistem |
| **Activity Diagram** | 4 diagram: Registrasi/Login, Pengajuan, Pemeriksaan Puskesos, Verifikasi Dinsos | 3 diagram: Akses Publik, Login Admin, CRUD Konten Admin | Disederhanakan sesuai alur sistem |
| **Sequence Diagram** | Laravel Controller → Service → Repository → MySQL | Server Action → AuthLib → DB → AuditLib → Cache Revalidate | Pola Next.js Server Actions + direct SQL |
| **ERD Notasi** | Crow's Foot, 8 entitas | DBML, 22 tabel, polymorphic media_id | `media` menjadi hub sentral (polymorphic association via aplikasi) |
| **Deployment Target** | Laragon/XAMPP Windows, MySQL | Vercel/Node.js + SQLite file (atau Turso remote) | SQLite file-based memudahkan deployment gratis |

---

## Asumsi (ASUMSI)

1. **[ASUMSI]** Deployment production menggunakan Vercel dengan SQLite file (`data/school.db`) di *read-only filesystem* — maka migrasi `initDb()` dijalankan saat *build* atau via script terpisah, atau migrasi ke **Turso (LibSQL remote)** untuk *write* capability. Saat ini `school.db` di-commit untuk development lokal.
2. **[ASUMSI]** Hanya **satu super admin** (username `admin`, nama `Pak Niko Rindi Mulyana`). Tidak ada fitur "Lupa Password" — reset manual via database oleh developer.
3. **[ASUMSI]** Gambar placeholder (`/images/placeholder.svg`) disediakan oleh developer dan digunakan secara seragam di seluruh modul saat `media_id` null.
4. **[ASUMSI]** Foreign key SQLite **tidak di-enforce** (`PRAGMA foreign_keys = OFF` default). Integritas referensial dijaga di lapisan aplikasi (validasi sebelum delete media yang masih dipakai).
5. **[ASUMSI]** `audit_logs` mencatat hanya mutasi via dashboard admin (CREATE/UPDATE/DELETE). Query publik (SELECT) tidak dilog untuk performa.
6. **[ASUMSI]** `site_settings.academic_features` disimpan sebagai JSON string (array of objects `{title, desc}`) — parsing aman di `page.tsx` dengan `try/catch`.
7. **[ASUMSI]** SPMB **tidak** menyediakan pendaftaran online. Halaman SPMB hanya menampilkan persyaratan, jadwal, pamflet, dan info PIP/KIP.
8. **[ASUMSI]** Semua konten publik (berita, prestasi, kegiatan, galeri, fasilitas, ekstrakurikuler, guru, kelas) memiliki status `terbit`/`draf`. Hanya `terbit` yang tampil di frontend.
9. **[ASUMSI]** Kompresi gambar via Sharp: `max-width 1200px`, `quality 80`, format `WebP`. Thumbnail 200px base64 disimpan di `media.data_base64` untuk *lazy-load* cepat tanpa request tambahan.
10. **[ASUMSI]** Rate limit login (5× gagal → lock 15 menit) berlaku per username. Tidak ada IP-based rate limiting tambahan.

---

*Dokumen ini dihasilkan ulang dari struktur Bab III referensi "Perancangan Arsitektur Sistem" (SIPANDU SOSIAL) dengan memetakan ke kondisi project **Website Informasi & Profil SDN 1 Trusmi Wetan** per **5 Desember 2026**.*