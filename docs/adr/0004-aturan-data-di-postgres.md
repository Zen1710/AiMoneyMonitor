# Aturan data dijaga Postgres, tanpa transaksi aplikasi

Aturan yang tidak boleh dilanggar (Nominal positif, nama Kategori unik tanpa beda huruf, Lainnya terkunci, Kategori harus milik Pengguna yang sama, Kategori awal dibuat bersama Pengguna) dijaga dengan constraint dan trigger Postgres, bukan hanya di kode aplikasi. Asisten, Koreksi Manual, CLI, dan nanti bot Telegram menulis ke tabel yang sama, jadi satu jalur yang lupa validasi tidak bisa merusak data. Aplikasi memakai driver `neon-http` tanpa transaksi; perubahan yang harus atomik ditulis sebagai satu statement (trigger, `INSERT ... SELECT`, CTE).

## Consequences

- Trigger ditulis sebagai migrasi custom drizzle-kit dan hanya teruji lewat PGlite yang menjalankan migrasi asli.
- Kategori awal dibuat oleh trigger `AFTER INSERT` pada tabel `user` Better Auth, karena hook `after` Better Auth berjalan di luar statement pembuatan Pengguna.
