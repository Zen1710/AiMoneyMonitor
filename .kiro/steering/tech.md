# Tech

Keputusan stack dan alasannya ada di `docs/adr/`. Versi library dibaca dari `package.json`, bukan dari file ini.

## Stack

| Bagian    | Pilihan                                                              | Alasan singkat                                                          |
| --------- | -------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Framework | SvelteKit (Svelte 5, TypeScript), pnpm                               | Sudah dikuasai, ringkas untuk app kecil (ADR 0002)                      |
| Hosting   | Vercel Hobby, region `sin1`                                          | SSR + streaming AI tanpa batas CPU ketat (ADR 0002)                     |
| Database  | Postgres Neon Free, region Singapura; branch `dev` untuk development | Gratis, branch database (ADR 0002)                                      |
| ORM       | Drizzle + drizzle-kit (migrasi di-commit)                            | Schema di TypeScript, ringan di serverless                              |
| Auth      | Better Auth, login Google, sesi di database                          | Sesi bisa dicabut saat email dihapus dari Daftar Undangan               |
| AI        | Anthropic API lewat `@anthropic-ai/sdk`                              | Strict tool use, prompt caching, data tidak dipakai training (ADR 0003) |
| Test      | Vitest + PGlite                                                      | Postgres asli di memori, tanpa Neon/internet                            |

## Perintah (direncanakan, dikonfirmasi setelah scaffolding)

- `pnpm dev --port 3100`: development (port 3100 supaya tidak bentrok dengan project lain).
- `pnpm check`: svelte-check (typecheck). `pnpm lint`: ESLint + Prettier. `pnpm test`: Vitest.
- `pnpm db:generate` / `pnpm db:migrate`: migrasi drizzle-kit.
- `pnpm undangan tambah|hapus|daftar <email>`: kelola Daftar Undangan; selalu mencetak database tujuan sebelum jalan.

CI GitHub Actions menjalankan `check`, `lint`, dan `test` di setiap push/PR ke `develop`.

## Deploy

- Hanya `develop` yang di-deploy, ke production di domain bawaan `*.vercel.app`. Preview deploy dimatikan: URL preview berubah-ubah sehingga redirect Google OAuth tidak cocok. Branch `feat/...` dites lokal.
- Database: production memakai branch Neon `main`, lokal memakai `dev`.
- Migrasi ke production dijalankan manual (`pnpm db:migrate` dengan `DATABASE_URL` production) sebelum fitur yang butuh perubahan skema di-deploy.
- Redirect URL Google OAuth: `http://localhost:3100` dan domain production saja.

## Aturan teknis

- **Isolasi per Pengguna:** setiap query data domain difilter `pengguna_id`; setiap `load`, form action, dan endpoint memastikan sesi Pengguna dulu. Layout tidak menjaga action, jadi pengecekan ada di tiap handler.
- **Uang:** Nominal disimpan sebagai integer Rupiah utuh, tidak pernah float. Tanggal Transaksi disimpan sebagai tanggal (tanpa jam) menurut WIB.
- **Asisten:**
  - Nama model di satu konstanta; model dipilih lewat eval sebelum design `asisten-chat`. Budget $1-3/bulan, spend limit di Anthropic Console.
  - Kewenangan dicek di kode tool, bukan di prompt.
  - Angka jawaban berasal dari query, model hanya menyusun kalimat.
  - Jatah Harian (50) dan panjang pesan (500) adalah konstanta.
- **Test:**
  - Aturan data dites terhadap PGlite.
  - Asisten dites dengan client model palsu, tanpa memanggil Anthropic API.
  - Kualitas model diukur dengan skrip eval terpisah yang dijalankan manual, di luar `pnpm test`.
  - Tanpa E2E di rilis 1; cek browser manual di akhir tiap spec.
- **Rahasia** (`DATABASE_URL`, kredensial Google OAuth, `BETTER_AUTH_SECRET`, `ANTHROPIC_API_KEY`) hanya di `.env` dan Vercel; `.env.example` di-commit dalam keadaan kosong.
- Uji Asisten dengan data contoh sampai Pengguna lain diberi tahu bahwa isi chat dikirim ke Anthropic.
