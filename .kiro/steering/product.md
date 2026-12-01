# Product

AiMoneyMonitor adalah web app monitor keuangan pribadi yang pencatatannya lewat chat ke Asisten. Pengguna cukup menulis "makan siang 25rb, bensin 30rb" dan Transaksi langsung tercatat. Hipotesis yang diuji: mencatat lewat chat terasa lebih cepat daripada form, dan tetap cukup akurat untuk data uang.

Istilah domain wajib mengikuti #[[file:GLOSSARY.md]], di UI, kode, dan dokumen.

## Pengguna

- Pemilik aplikasi plus maksimal 4 orang yang diundang (total 5). Masuk dengan akun Google, hanya email di Daftar Undangan.
- Data tiap Pengguna terpisah total dari Pengguna lain.
- Dipakai di HP (sering, sesaat setelah belanja) dan laptop. UI bahasa Indonesia. Semua Pengguna dianggap di zona WIB.

## Prinsip

1. Mencatat lewat chat harus lebih cepat dari form. Halaman pertama setelah login adalah Chat.
2. Angka (Arus Bulanan, total per Kategori) selalu dihitung dari database, tidak pernah dikarang AI.
3. Pengguna selalu bisa membatalkan atau mengoreksi apa yang dilakukan Asisten. Koreksi Manual tetap jalan saat Jatah Harian habis.
4. Tampilan sederhana: satu Pengguna, satu bulan, satu pertanyaan, "uangku ke mana".

## Fitur rilis 1

- **Akses:** login Google + Daftar Undangan yang dikelola pemilik lewat CLI. Email dihapus dari daftar berarti sesinya langsung dicabut, datanya tetap; diundang lagi, data lama kembali.
- **Transaksi:** Tanggal (hari, WIB), Jenis, Nominal (Rupiah utuh, positif), satu Kategori, Deskripsi wajib (maks 100 karakter). Arus uang saja, tanpa dompet (`docs/adr/0001-arus-uang-tanpa-dompet.md`).
- **Kategori:** per Pengguna, 6 Kategori awal (Makan, Transport, Tagihan, Belanja, Gaji, Lainnya). Lainnya terkunci. Menghapus Kategori memindahkan Transaksinya ke Lainnya.
- **Asisten** (kewenangan dicek di server, di dalam tool, bukan hanya di prompt):

  | Tindakan                  | Aturan                                                                                         |
  | ------------------------- | ---------------------------------------------------------------------------------------------- |
  | Catat Transaksi baru      | Langsung tersimpan; Kartu Aksi dengan tombol Batal yang berlaku selama Transaksi itu masih ada |
  | Ubah/hapus satu Transaksi | Jalan setelah Pengguna mengonfirmasi di Kartu Aksi                                             |
  | Hapus massal              | Tidak bisa; arahkan ke Koreksi Manual                                                          |
  | Menjawab pertanyaan       | Selalu boleh, angka dari query database                                                        |
  | Memilih Kategori          | Hanya dari daftar Pengguna, yang tidak cocok ke Lainnya                                        |
  | Info kurang/ambigu        | Bertanya balik, tidak menebak                                                                  |

- **Jatah Harian:** 50 pesan per Pengguna per hari, reset 00:00 WIB; pesan maksimal 500 karakter.
- **Percakapan** disimpan: tampil 50 pesan terakhir + "Muat lebih lama"; konteks ke model hanya pesan hari ini, maksimal 20.
- **Halaman:** Chat (dengan ringkasan Arus Bulanan), Dashboard (Arus Bulanan, Keluar per Kategori, tren Masuk/Keluar 6 bulan, Transaksi terbaru), Transaksi (filter Jenis/Kategori, Koreksi Manual), Kategori. Dashboard dan Transaksi punya pemilih bulan.

## Di luar rilis 1

- Dompet/saldo, mata uang lain, utang/cicilan.
- Foto struk, anggaran, pengingat, Transaksi berulang.
- Bot Telegram: rilis 2, memakai modul Asisten yang sama.
- Hapus akun, hapus riwayat Percakapan, halaman admin.
- Pencarian teks, export CSV, grafik lain, PWA/offline, aplikasi native, pengaturan zona waktu.

Ide baru yang muncul di tengah jalan dicatat sebagai saran atau rilis 2, tidak masuk ke spec yang sedang berjalan.

## Urutan spec

`fondasi-akses` → `asisten-chat` → `koreksi-manual-transaksi` → `kategori` → `dashboard-arus-bulanan` → `telegram` (rilis 2). Status tiap spec ada di `.kiro/specs/<nama>/tasks.md`.
