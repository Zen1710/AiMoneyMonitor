# Requirements: Fondasi dan Akses

## Introduction

Fondasi AiMoneyMonitor: skema data untuk Pengguna, Daftar Undangan, Kategori, dan Transaksi, login Google yang hanya menerima email di Daftar Undangan, kerangka tampilan (sidebar di desktop, Tab Bar di mobile) yang dipakai semua halaman berikutnya, dan deploy pertama ke production. Setelah spec ini selesai, Pengguna yang diundang bisa login di production, mendapat Kategori awal, dan berpindah antarhalaman yang masih kosong; orang lain tidak bisa masuk sama sekali.

## Out of scope

- Isi halaman Chat, Dashboard, Transaksi, dan Kategori (spec masing-masing), termasuk UI tambah, ubah, dan hapus Kategori atau Transaksi.
- Penyimpanan Percakapan dan hitungan Jatah Harian (spec `asisten-chat`).
- Halaman atau peran admin; Daftar Undangan hanya dikelola lewat CLI.
- Metode login selain Google.
- Domain custom dan preview deploy.
- Uji otomatis login dengan akun Google sungguhan (dicek manual).

## Requirements

### Requirement 1: Masuk dengan Google, terbatas pada Daftar Undangan

**User Story:** Sebagai Pengguna yang diundang, saya ingin masuk dengan akun Google dan tetap masuk selama saya rutin memakai aplikasi, supaya saya tidak perlu password dan bisa langsung mencatat dari HP.

#### Acceptance Criteria

1. WHEN pengunjung tanpa sesi membuka halaman Chat, Dashboard, Transaksi, atau Kategori THE SYSTEM SHALL mengarahkannya ke halaman Masuk.
2. WHEN seseorang menyelesaikan login Google dengan email yang ada di Daftar Undangan THE SYSTEM SHALL membuat sesi untuk Pengguna dengan email itu dan mengarahkannya ke Chat.
3. IF email dari login Google tidak ada di Daftar Undangan THEN THE SYSTEM SHALL tidak membuat Pengguna maupun sesi, dan mengarahkan ke halaman Ditolak yang menampilkan email tersebut.
4. THE SYSTEM SHALL mencocokkan email dengan Daftar Undangan tanpa membedakan huruf besar-kecil.
5. WHEN Pengguna yang memiliki sesi membuka halaman Masuk THE SYSTEM SHALL mengarahkannya ke Chat.
6. WHEN orang di halaman Ditolak memilih "Masuk dengan akun lain" THE SYSTEM SHALL memulai login Google yang meminta pemilihan akun.
7. IF sebuah request membawa sesi milik Pengguna yang emailnya tidak lagi ada di Daftar Undangan THEN THE SYSTEM SHALL menolak request itu, mencabut sesinya, dan mengarahkan ke halaman Ditolak.
8. IF email dari login Google belum terverifikasi oleh Google THEN THE SYSTEM SHALL menolak login itu dengan cara yang sama seperti email yang tidak ada di Daftar Undangan.
9. WHEN Pengguna dengan sesi aktif membuka aplikasi THE SYSTEM SHALL memperpanjang masa berlaku sesinya menjadi 30 hari sejak saat itu, paling sering sekali sehari.
10. IF sesi tidak dipakai lebih dari 30 hari THEN THE SYSTEM SHALL menganggap sesi itu berakhir dan mengarahkan ke halaman Masuk.

### Requirement 2: Mengelola Daftar Undangan lewat CLI

**User Story:** Sebagai pemilik aplikasi, saya ingin menambah dan menghapus email undangan dari terminal, supaya saya bisa mengatur siapa yang boleh masuk tanpa halaman admin.

#### Acceptance Criteria

1. WHEN `pnpm undangan tambah <email>` dijalankan dengan email valid THE SYSTEM SHALL menyimpan email itu dalam huruf kecil di Daftar Undangan dan melaporkan bahwa email ditambahkan.
2. IF email yang ditambahkan sudah ada di Daftar Undangan THEN THE SYSTEM SHALL tidak membuat entri ganda dan melaporkan bahwa email sudah terdaftar.
3. IF email yang diberikan ke `pnpm undangan tambah` tidak berformat email THEN THE SYSTEM SHALL tidak menyimpan apa pun dan keluar dengan pesan galat serta kode keluar bukan nol.
4. WHEN `pnpm undangan hapus <email>` dijalankan THE SYSTEM SHALL menghapus email itu dari Daftar Undangan dan mencabut semua sesi Pengguna dengan email tersebut.
5. WHEN email dihapus dari Daftar Undangan THE SYSTEM SHALL tetap menyimpan Pengguna, Kategori, dan Transaksi milik email itu.
6. WHEN email yang pernah dihapus ditambahkan kembali lalu login THE SYSTEM SHALL memakai Pengguna yang sama beserta Kategori dan Transaksinya.
7. WHEN `pnpm undangan daftar` dijalankan THE SYSTEM SHALL menampilkan semua email di Daftar Undangan beserta tanda apakah email itu sudah pernah login.
8. WHEN perintah `pnpm undangan` apa pun dijalankan THE SYSTEM SHALL mencetak database tujuan (host dan nama branch, tanpa password) sebelum mengubah atau membaca data.

### Requirement 3: Pengguna baru mendapat Kategori awal

**User Story:** Sebagai Pengguna baru, saya ingin langsung punya daftar Kategori yang umum, supaya Transaksi pertama saya bisa langsung dikelompokkan.

#### Acceptance Criteria

1. WHEN Pengguna baru dibuat THE SYSTEM SHALL membuat enam Kategori miliknya: Makan, Transport, Tagihan, Belanja, Gaji, dan Lainnya.
2. THE SYSTEM SHALL menandai Kategori Lainnya milik setiap Pengguna sebagai Kategori bawaan, dan lima Kategori lainnya sebagai bukan bawaan.
3. IF pembuatan Kategori awal gagal THEN THE SYSTEM SHALL membatalkan pembuatan Pengguna, sehingga tidak ada Pengguna tanpa Kategori awal.
4. WHEN Pengguna yang sudah ada login lagi THE SYSTEM SHALL tidak membuat Kategori awal tambahan.

### Requirement 4: Aturan data Kategori

**User Story:** Sebagai Pengguna, saya ingin daftar Kategori saya rapi dan Lainnya selalu tersedia, supaya setiap Transaksi selalu punya Kategori yang jelas.

#### Acceptance Criteria

1. IF Kategori disimpan dengan nama yang sama dengan Kategori lain milik Pengguna yang sama, tanpa membedakan huruf besar-kecil THEN THE SYSTEM SHALL menolak penyimpanan itu.
2. WHEN dua Pengguna berbeda menyimpan Kategori dengan nama yang sama THE SYSTEM SHALL menerima keduanya.
3. IF Kategori bawaan dihapus THEN THE SYSTEM SHALL menolak penghapusan itu.
4. IF nama Kategori bawaan diubah THEN THE SYSTEM SHALL menolak perubahan itu.
5. THE SYSTEM SHALL mengizinkan Kategori apa pun dipakai untuk Transaksi berjenis Masuk maupun Keluar.

### Requirement 5: Aturan data Transaksi

**User Story:** Sebagai Pengguna, saya ingin setiap Transaksi tersimpan dengan data yang valid, supaya Arus Bulanan yang dihitung dari Transaksi selalu bisa dipercaya.

#### Acceptance Criteria

1. IF Nominal Transaksi bukan bilangan bulat atau kurang dari 1 THEN THE SYSTEM SHALL menolak penyimpanan Transaksi itu.
2. WHEN Transaksi disimpan dengan Nominal Rp5.000.000.000 THE SYSTEM SHALL menyimpan dan membacanya kembali tanpa perubahan nilai.
3. IF Jenis Transaksi bukan Masuk atau Keluar THEN THE SYSTEM SHALL menolak penyimpanan Transaksi itu.
4. IF Transaksi disimpan dengan Kategori milik Pengguna lain atau tanpa Kategori THEN THE SYSTEM SHALL menolak penyimpanan Transaksi itu.
5. IF Deskripsi kosong setelah spasi di awal dan akhir dibuang, atau lebih dari 100 karakter THEN THE SYSTEM SHALL menolak penyimpanan Transaksi itu.
6. WHEN Transaksi disimpan tanpa Tanggal THE SYSTEM SHALL memakai tanggal hari ini menurut WIB (Asia/Jakarta), termasuk saat tanggal UTC masih hari sebelumnya.
7. IF Sumber Transaksi bukan Asisten atau Koreksi Manual THEN THE SYSTEM SHALL menolak penyimpanan Transaksi itu.
8. WHEN Transaksi dibuat atau diubah THE SYSTEM SHALL mencatat waktu dibuat dan waktu terakhir diubah.
9. THE SYSTEM SHALL menyimpan setiap Transaksi sebagai milik tepat satu Pengguna, dan pembacaan Transaksi untuk seorang Pengguna tidak pernah mengembalikan Transaksi milik Pengguna lain.

### Requirement 6: Kerangka tampilan dan keluar dari akun

**User Story:** Sebagai Pengguna, saya ingin navigasi yang sama di HP dan laptop serta cara keluar dari akun, supaya saya bisa berpindah halaman dan mengakhiri sesi dengan mudah.

#### Acceptance Criteria

1. WHILE Pengguna memiliki sesi dan lebar layar desktop THE SYSTEM SHALL menampilkan sidebar berisi menu Chat, Dashboard, Transaksi, dan Kategori, serta nama Pengguna dan tombol "Keluar dari akun".
2. WHILE Pengguna memiliki sesi dan lebar layar mobile THE SYSTEM SHALL menampilkan Tab Bar berisi menu Chat, Dashboard, Transaksi, dan Kategori.
3. THE SYSTEM SHALL menandai menu halaman yang sedang dibuka sebagai aktif, di sidebar maupun Tab Bar.
4. WHEN Pengguna di Chat mobile menekan tombol avatar THE SYSTEM SHALL menampilkan bottom sheet berisi nama, email, dan tombol "Keluar dari akun".
5. WHEN Pengguna menekan "Keluar dari akun" THE SYSTEM SHALL mengakhiri sesinya dan mengarahkannya ke halaman Masuk.
6. WHEN Pengguna membuka Chat, Dashboard, Transaksi, atau Kategori THE SYSTEM SHALL menampilkan kerangka halaman dengan judulnya, sementara isinya menunggu spec masing-masing.
7. THE SYSTEM SHALL menampilkan halaman Masuk, halaman Ditolak, dan bottom sheet akun sesuai frame yang disetujui di `design/aimoneymonitor.fig`.

### Requirement 7: Siap dipakai di production

**User Story:** Sebagai pemilik aplikasi, saya ingin setiap perubahan di `develop` dicek otomatis dan aplikasi bisa dibuka di production, supaya setiap spec berikutnya langsung bisa dicoba dengan data asli.

#### Acceptance Criteria

1. WHEN commit di-push atau PR dibuka ke `develop` THE SYSTEM SHALL menjalankan typecheck, lint, dan test, dan menandai commit itu gagal bila salah satunya gagal.
2. IF pengecekan CI untuk sebuah commit di `develop` gagal THEN THE SYSTEM SHALL tidak menjadikan commit itu versi production.
3. WHEN commit di `develop` lolos CI THE SYSTEM SHALL men-deploy-nya ke production di domain `*.vercel.app` dengan database production.
4. WHEN Pengguna yang diundang login di production THE SYSTEM SHALL berperilaku seperti Requirement 1, dengan redirect Google OAuth ke domain production.
5. THE SYSTEM SHALL tidak membuat preview deploy untuk branch selain `develop`.
