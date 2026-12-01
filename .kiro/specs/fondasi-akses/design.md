# Design: Fondasi dan Akses

## Overview

Spec ini memasang empat hal yang dipakai semua spec berikutnya:

1. Skema Postgres beserta aturan datanya.
2. Better Auth dengan login Google yang dijaga Daftar Undangan.
3. CLI pemilik untuk Daftar Undangan.
4. Kerangka tampilan, plus jalur CI dan deploy ke production.

Aturan data dijaga oleh Postgres (constraint dan trigger), bukan hanya oleh kode aplikasi. Alasannya ada di `docs/adr/0004-aturan-data-di-postgres.md`. Stack mengikuti `docs/adr/0002-stack-sveltekit-vercel-neon.md`.

## Architecture

```
Browser ─▶ hooks.server.ts ─▶ Better Auth handler (/api/auth/*)
              │  getSession → cekAkses → locals.pengguna
              ▼
        (app)/+layout.server.ts, +page.server.ts ─▶ requirePengguna(locals)
              ▼
        src/lib/server/* (modul domain, menerima db) ─▶ Drizzle ─▶ Postgres (Neon / PGlite)

scripts/undangan.ts ─▶ src/lib/server/undangan.ts ─▶ Drizzle ─▶ Postgres
```

- Satu factory `buatDb(url)` di `src/lib/server/db/index.ts`:
  - Production dan dev memakai driver `neon-http`.
  - Test memakai `drizzle-orm/pglite` dengan migrasi yang sama, termasuk trigger.
- Modul domain menerima `db` sebagai argumen pertama, lalu `penggunaId`. Jadi test, CLI, dan nanti bot Telegram bisa memberi database sendiri tanpa mock modul.
- Aplikasi tidak memakai transaksi database (driver `neon-http`). Setiap perubahan yang harus atomik dibuat menjadi satu statement: trigger, `INSERT ... SELECT`, atau CTE.

## Components and Interfaces

### `src/lib/server/auth.ts`: konfigurasi Better Auth

- **`database`:** `drizzleAdapter(db, { provider: "pg" })`.
- **`socialProviders.google`:**
  - `prompt: "select_account"`. Pemilihan akun selalu muncul, sehingga tombol "Masuk dengan akun lain" (1.6) memakai alur yang sama dengan tombol Masuk.
  - `requireEmailVerification: true` (1.8).
- **`session`:**
  - `expiresIn: 60 * 60 * 24 * 30`: berlaku 30 hari.
  - `updateAge: 60 * 60 * 24`: diperpanjang paling sering sekali sehari (1.9, 1.10).
- **`databaseHooks`:**
  - `user.create.before`: memanggil `cekAkses(db, email, emailVerified)`. Kalau ditolak, hook melempar `APIError`, sehingga Pengguna tidak pernah dibuat (1.3).
  - `session.create.before`: memanggil pengecekan yang sama untuk Pengguna lama yang emailnya sudah dihapus dari Daftar Undangan (1.3, 1.7).
- **`onAPIError.errorURL: "/ditolak"`.**
- **`plugins: [sveltekitCookies(getRequestEvent)]`**, ditaruh paling akhir supaya `signOut` dari form action bisa menghapus cookie.

**Risiko yang belum terjawab docs:** bagaimana email yang ditolak sampai ke halaman Ditolak (1.3). Docs tidak menjelaskan redirect dan query param saat `before` hook menolak di tengah callback OAuth.

- Rencananya: hook menulis cookie pendek `amm_ditolak` (email, httpOnly, 5 menit) lewat `ctx`, lalu halaman Ditolak membaca dan menghapusnya.
- Ini dibuktikan dengan spike di awal task login. Kalau tidak andal, Naufal memutuskan revisi 1.3: halaman Ditolak tanpa email.
- Docs juga tidak menyebut apakah adapter Drizzle memakai transaksi. Spike yang sama memastikan adapter jalan di `neon-http`.

### `src/lib/server/akses.ts`: aturan akses

```ts
type HasilAkses = { boleh: true } | { boleh: false; alasan: "tidak_diundang" | "email_belum_terverifikasi" };
cekAkses(db, email: string, emailVerified: boolean): Promise<HasilAkses>
requirePengguna(locals): Pengguna            // redirect 303 ke /masuk bila tanpa sesi (1.1)
```

- `cekAkses` mencocokkan `lower(email)` dengan `daftar_undangan` (1.4).
- `hooks.server.ts` memasang `locals.pengguna` dari `auth.api.getSession` (`svelteKitHandler` tidak mengisinya otomatis).
- Kalau ada sesi tapi `cekAkses` menolak, hook mencabut semua sesi Pengguna itu, menulis cookie `amm_ditolak`, lalu redirect ke `/ditolak` (1.7). Biayanya satu query indeks per request, dan itu wajar untuk 5 Pengguna.

### `src/lib/server/undangan.ts` + `scripts/undangan.ts`: Daftar Undangan

```ts
tambahUndangan(db, email): Promise<"ditambahkan" | "sudah_ada">     // email dinormalisasi lowercase (2.1, 2.2)
hapusUndangan(db, email): Promise<"dihapus" | "tidak_ada">          // satu CTE: hapus undangan + sesi (2.4, 2.5)
daftarUndangan(db): Promise<{ email: string; pernahLogin: boolean }[]>  // (2.7)
jalankanCli(argv, db, tulis): Promise<number>                       // kode keluar; validasi email (2.3)
```

- `scripts/undangan.ts` membaca `DATABASE_URL`, mencetak host + nama branch Neon tanpa password (2.8), lalu memanggil `jalankanCli`. Dijalankan lewat `pnpm undangan`.
- Data Pengguna tidak pernah dihapus. Karena `user.email` tetap ada, email yang diundang lagi otomatis tersambung ke Pengguna yang sama (2.5, 2.6).

### Routes dan tampilan

| Route                                      | Isi                                                                                                                          |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `/masuk`                                   | Tombol "Masuk dengan Google" (`signIn.social`, `callbackURL: "/chat"`). Kalau sudah ada sesi, redirect ke `/chat` (1.2, 1.5) |
| `/ditolak`                                 | Email dari cookie `amm_ditolak` + tombol "Masuk dengan akun lain" (1.3, 1.6)                                                 |
| `/`                                        | Redirect ke `/chat` atau `/masuk`                                                                                            |
| `(app)/+layout`                            | Sidebar (desktop) / Tab Bar (mobile, < 768px): Chat, Dashboard, Transaksi, Kategori; menu aktif dari `page.url` (6.1-6.3)    |
| `(app)/chat`                               | Kerangka + tombol avatar (mobile) yang membuka bottom sheet akun (6.4)                                                       |
| `(app)/dashboard`, `transaksi`, `kategori` | Kerangka dengan judul (6.6)                                                                                                  |
| form action `?/keluar` di layout           | `auth.api.signOut`, lalu redirect ke `/masuk` (6.5)                                                                          |

Setiap `+page.server.ts` di `(app)` memanggil `requirePengguna`. Tampilan mengikuti frame di `design/aimoneymonitor.fig` (6.7): token warna dan font JetBrains Mono + Geist dari canvas itu.

### CI dan deploy

- `.github/workflows/ci.yml`: `pnpm install --frozen-lockfile`, `pnpm check`, `pnpm lint`, `pnpm test` untuk setiap push dan PR ke `develop` (7.1). Test tidak butuh secret karena memakai PGlite.
- `@sveltejs/adapter-vercel` dengan `regions: ["sin1"]`.
- `vercel.json` `git.deploymentEnabled` hanya untuk `develop` (7.3, 7.5).
- Promote ke production menunggu GitHub checks (7.2). Ini diatur di Vercel dan masuk checklist manual.
- Env production: `DATABASE_URL` (Neon `main`), `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` (7.4).

## Data Models

Tabel Better Auth (`user`, `session`, `account`, `verification`) dibuat dengan `npx auth@latest generate`, memakai nama bawaannya. **Pengguna = satu baris `user`.** Tabel domain:

```sql
create table daftar_undangan (
  email text primary key check (email = lower(email)),
  dibuat_pada timestamptz not null default now()
);

create type jenis as enum ('masuk', 'keluar');
create type sumber as enum ('asisten', 'koreksi_manual');

create table kategori (
  id uuid primary key default gen_random_uuid(),
  pengguna_id text not null references "user"(id),
  nama text not null check (char_length(btrim(nama)) between 1 and 30),
  bawaan boolean not null default false,
  unique (id, pengguna_id)
);
create unique index kategori_nama_unik on kategori (pengguna_id, lower(nama));   -- 4.1, 4.2

create table transaksi (
  id uuid primary key default gen_random_uuid(),
  pengguna_id text not null references "user"(id),
  kategori_id uuid not null,
  tanggal date not null default (now() at time zone 'Asia/Jakarta')::date,       -- 5.6
  jenis jenis not null,                                                          -- 5.3
  nominal bigint not null check (nominal >= 1),                                  -- 5.1, 5.2
  deskripsi text not null check (char_length(btrim(deskripsi)) between 1 and 100), -- 5.5
  sumber sumber not null,                                                        -- 5.7
  dibuat_pada timestamptz not null default now(),
  diubah_pada timestamptz not null default now(),                                -- 5.8 (trigger)
  foreign key (kategori_id, pengguna_id) references kategori (id, pengguna_id)  -- 5.4, 5.9
);
```

Trigger, ditulis sebagai migrasi custom drizzle-kit:

- `user_kategori_awal`: `AFTER INSERT` pada `user`, mengisi 6 Kategori dengan Lainnya `bawaan = true`. Karena trigger ikut statement insert, gagal mengisi Kategori berarti Pengguna tidak dibuat (3.1-3.4).
- `kategori_bawaan_terkunci`: `BEFORE DELETE OR UPDATE OF nama` pada `kategori`, menolak kalau `bawaan` (4.3, 4.4).
- `transaksi_diubah_pada`: `BEFORE UPDATE`, mengisi `diubah_pada = now()` (5.8).

Kategori tidak punya kolom Jenis (4.5). Nominal dibaca Drizzle sebagai `bigint` mode `number`, aman sampai 2^53 (5.2). Batas 30 karakter nama Kategori adalah usulan baru di design ini.

## Error Handling

- Pelanggaran constraint atau trigger muncul sebagai error Postgres. Modul domain menerjemahkannya ke pesan Indonesia, dan itu dibangun di spec yang punya form.
- Login ditolak: `APIError` dari hook, lalu redirect ke `/ditolak`. Login tidak pernah gagal diam-diam.
- CLI: email tidak valid atau `DATABASE_URL` tidak ada berarti pesan galat + kode keluar 1.

## Testing Strategy

Seam yang dipakai, diurutkan dari yang paling tinggi:

| Seam                                                  | Cara                                                                                                                              | Kriteria                     |
| ----------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| Database PGlite + migrasi asli                        | Test Vitest memanggil `buatDbTest()` yang menjalankan semua migrasi (termasuk trigger), lalu insert/update langsung lewat Drizzle | 3.1-3.4, 4.1-4.5, 5.1-5.9    |
| Modul `undangan` + `jalankanCli`                      | Memanggil fungsi dengan db PGlite dan `tulis` palsu, lalu memeriksa output + kode keluar                                          | 2.1-2.8                      |
| Modul `akses`                                         | `cekAkses` dengan db PGlite; `requirePengguna` dengan `locals` buatan; hook penolakan sesi dipanggil langsung                     | 1.1, 1.3, 1.4, 1.5, 1.7, 1.8 |
| Konfigurasi auth                                      | Test membaca `auth.options` untuk `session.expiresIn`/`updateAge`, `prompt`, `requireEmailVerification`                           | 1.6, 1.9, 1.10               |
| Manual di browser (akhir spec, lokal lalu production) | Login Google sungguhan, layar vs `.fig`, logout, CI merah tidak tayang                                                            | 1.2, 6.1-6.7, 7.1-7.5        |
