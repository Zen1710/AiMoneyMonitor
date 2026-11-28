# Implementation Plan

- [ ] 1. Scaffolding dan setup layanan (manual: Naufal; Claude memberi checklist dan me-review)
  - `pnpm dlx sv create`: SvelteKit + TypeScript, ESLint, Prettier, Vitest; `pnpm dev --port 3100` jalan
  - Install Drizzle + drizzle-kit, `@neondatabase/serverless`, Better Auth + `@better-auth/drizzle-adapter`, PGlite, `@anthropic-ai/sdk`, `@sveltejs/adapter-vercel`
  - Neon: project region Singapura, branch `main` (production) dan `dev`
  - Vercel: project terhubung ke repo, preview deploy mati, promote production menunggu GitHub checks
  - Google OAuth Client: redirect `http://localhost:3100/api/auth/callback/google` (domain production ditambah di task 4)
  - Anthropic: API key + spend limit bulanan
  - `.env` terisi, `.env.example` kosong di-commit, `.gitignore` menutup `.env*`
  - Review Claude: struktur folder, config, `.gitignore`, `git diff --staged` bebas rahasia
  - _Requirements: (prefactor)_

- [ ] 2. Fondasi database dan aturan data, teruji di PGlite
  - `buatDb(url)` (`neon-http`) dan `buatDbTest()` (PGlite + semua migrasi) di `src/lib/server/db/`
  - Schema Better Auth (`npx auth@latest generate`) + tabel `daftar_undangan`, `kategori`, `transaksi` beserta constraint
  - Migrasi custom: trigger `user_kategori_awal`, `kategori_bawaan_terkunci`, `transaksi_diubah_pada`
  - Test tiap kriteria terhadap PGlite: Kategori awal dan atomisitasnya, unik tanpa beda huruf, Lainnya terkunci, Nominal/Jenis/Deskripsi/Sumber/Tanggal WIB, FK Kategori milik Pengguna yang sama
  - Migrasi dijalankan ke Neon `dev`
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 4.1, 4.2, 4.3, 4.4, 4.5, 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8, 5.9_

- [ ] 3. CLI Daftar Undangan
  - `src/lib/server/undangan.ts` (`tambahUndangan`, `hapusUndangan` satu CTE, `daftarUndangan`) dan `jalankanCli(argv, db, tulis)`
  - `scripts/undangan.ts` mencetak database tujuan tanpa password, lalu menjalankan perintah; script `pnpm undangan`
  - Test PGlite: lowercase, tanpa duplikat, email tidak valid → kode keluar 1, hapus mencabut sesi tapi data tetap, diundang lagi memakai Pengguna yang sama, `daftar` menandai pernah login
  - Coba manual ke Neon `dev`
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8_

- [ ] 4. CI dan deploy pertama ke production
  - `.github/workflows/ci.yml`: `check`, `lint`, `test` untuk push/PR ke `develop`
  - `adapter-vercel` region `sin1`, `vercel.json` hanya men-deploy `develop`
  - Migrasi ke Neon `main`, env production di Vercel, domain production ditambahkan ke redirect Google OAuth
  - Cek: commit yang CI-nya merah tidak menjadi production; halaman awal tampil di `*.vercel.app`
  - _Requirements: 7.1, 7.2, 7.3, 7.5_

- [ ] 5. Desain layar Masuk, Ditolak, dan bottom sheet akun di `design/aimoneymonitor.fig`
  - Buka `design/aimoneymonitor.pen` di OpenPencil, simpan sebagai `design/aimoneymonitor.fig`, hapus `.pen` dari repo
  - Gambar Masuk, Ditolak (desktop + mobile) dan bottom sheet akun (mobile) dengan komponen dan token yang ada
  - Naufal review dan edit; Claude membaca ulang perubahannya
  - _Requirements: 6.7_

- [ ] 6. Login Google dengan Daftar Undangan, end to end
  - Spike dulu: cookie `amm_ditolak` dari `before` hook sampai ke `/ditolak`, dan adapter Drizzle jalan di `neon-http`; kalau gagal, Naufal memutuskan revisi 1.3
  - `auth.ts` (Google `select_account` + `requireEmailVerification`, sesi 30 hari, `databaseHooks`, `errorURL`, `sveltekitCookies`) dan `akses.ts` (`cekAkses`, `requirePengguna`)
  - `hooks.server.ts`: `svelteKitHandler`, `locals.pengguna`, sesi milik email yang dihapus dicabut lalu redirect ke `/ditolak`
  - Halaman `/masuk` dan `/ditolak` sesuai `.fig`; `/` mengarah ke `/chat` atau `/masuk`
  - Test: `cekAkses` (tidak diundang, beda huruf besar-kecil, email belum terverifikasi), `requirePengguna`, penolakan sesi, nilai konfigurasi auth
  - Coba manual: login lokal dengan email diundang dan tidak diundang, lalu di production
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 1.10, 6.7, 7.4_

- [ ] 7. Kerangka tampilan dan keluar dari akun
  - Font JetBrains Mono + Geist dan token warna dari `.fig`
  - `(app)/+layout`: sidebar (desktop) dan Tab Bar (mobile < 768px) dengan menu aktif; form action `?/keluar`
  - Kerangka Chat (tombol avatar + bottom sheet akun di mobile), Dashboard, Transaksi, Kategori; tiap `+page.server.ts` memanggil `requirePengguna`
  - Cek manual tampilan vs `.fig` di lebar 390 dan 1440
  - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7_

- [ ] 8. Penutup spec
  - Cek manual seluruh alur di production (login, ditolak, navigasi, keluar, CLI hapus → sesi tercabut)
  - `pnpm check`, `pnpm lint`, `pnpm test` hijau; skill `code-review` dijalankan, temuannya diperbaiki atau dilaporkan
  - Refresh steering: `structure.md` dan perintah di `tech.md` sesuai kode nyata
  - _Requirements: 1.2, 1.7, 2.4, 6.5, 7.3, 7.4_
