# Structure

Struktur yang direncanakan; di-refresh setelah scaffolding selesai.

## Folder

| Folder                    | Isi                                                                                                                                                   |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/routes/`             | Halaman dan endpoint. Grup `(app)/` untuk halaman yang butuh login (`chat`, `dashboard`, `transaksi`, `kategori`); `masuk` dan `ditolak` di luar grup |
| `src/hooks.server.ts`     | Memasang handler Better Auth dan memuat sesi ke `locals`                                                                                              |
| `src/lib/server/db/`      | Schema Drizzle dan koneksi database                                                                                                                   |
| `src/lib/server/`         | Modul domain per istilah glossary (`transaksi`, `kategori`, `arus-bulanan`, `undangan`, ...)                                                          |
| `src/lib/server/asisten/` | Modul Asisten: prompt, tool, aturan kewenangan, Jatah Harian                                                                                          |
| `src/lib/components/`     | Komponen Svelte reusable (Kartu Aksi, Tab Bar, ...)                                                                                                   |
| `scripts/`                | CLI pemilik, mis. `undangan.ts`                                                                                                                       |
| `drizzle/`                | Migrasi hasil drizzle-kit                                                                                                                             |
| `evals/`                  | Skrip eval kualitas model dengan contoh chat Indonesia (manual)                                                                                       |
| `design/`                 | `aimoneymonitor.fig` (OpenPencil), acuan visual semua layar                                                                                           |
| `docs/adr/`               | Keputusan arsitektur                                                                                                                                  |
| `.kiro/specs/`            | Spec per fitur (requirements, design, tasks)                                                                                                          |

## Konvensi

- **Bahasa nama:**
  - Istilah domain memakai bahasa Indonesia sesuai `GLOSSARY.md`, istilah teknis tetap Inggris. Contoh: tabel `transaksi`, kolom `pengguna_id`, fungsi `catatTransaksi()`, `requirePengguna()`.
  - Komentar kode dan commit message bahasa Inggris.
- **Modul domain:** fungsi menerima `db` sebagai argumen pertama lalu `penggunaId`, dan tidak mengimpor dari `$app/*` atau Svelte. Route, CLI, test (PGlite), dan nanti bot Telegram memberi `db` masing-masing tanpa mock modul.
- **Asisten terpisah dari UI:**
  - `src/lib/server/asisten/` tidak mengimpor dari `src/routes/`, `$app/*`, atau komponen Svelte, supaya bot Telegram (rilis 2) memakai modul yang sama.
  - Client model masuk lewat parameter/interface, jadi test bisa memakai client palsu.
- **Kode hanya di server:** semua akses database dan API key ada di `src/lib/server/`, sehingga SvelteKit menolak kalau kode itu terimpor ke browser.

## Alur data

- **Halaman (Pengguna → database):**
  1. Halaman → `+page.server.ts` (`load` / form action)
  2. → `requirePengguna()`
  3. → fungsi modul domain
  4. → Drizzle → Postgres
- **Chat (Pengguna → Asisten → database):**
  1. Pesan chat → endpoint chat
  2. → modul Asisten
  3. → model Claude memilih tool
  4. → tool memanggil fungsi modul domain yang sama
  5. → hasilnya jadi Kartu Aksi dan jawaban
