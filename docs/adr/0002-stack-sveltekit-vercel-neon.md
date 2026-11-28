# SvelteKit di Vercel Hobby, Postgres Neon, Drizzle, dan Better Auth

App dibangun dengan SvelteKit (Svelte 5, TypeScript, pnpm), di-hosting di Vercel Hobby dengan Postgres Neon Free, keduanya di region Singapura, dan branch Neon `dev` untuk development. Akses database lewat Drizzle + drizzle-kit; login Google lewat Better Auth dengan sesi di database, supaya sesi bisa langsung dicabut saat email dihapus dari Daftar Undangan.

## Considered Options

- Next.js: stack v1; SvelteKit dipilih karena sudah dikuasai dan lebih ringkas untuk app sekecil ini.
- Cloudflare Workers: batas CPU 10ms per request di paket gratis terlalu mepet untuk SSR + auth + query.
- Supabase: auth bawaannya tidak dipakai dan project gratis di-pause setelah 7 hari tidak aktif.
- Auth.js: default JWT, sesi tidak bisa dicabut tanpa pindah ke sesi database. Lucia: tidak dirawat lagi.
