# AiMoneyMonitor

Monitor keuangan pribadi untuk kelompok kecil orang, dengan pencatatan utama lewat chat ke Asisten.

## Language

**Pengguna**:
Orang yang punya akun dan data keuangan sendiri, terpisah dari Pengguna lain.
_Avoid_: User, member, akun

**Daftar Undangan**:
Daftar email yang boleh menjadi Pengguna, dikelola oleh pemilik aplikasi.
_Avoid_: Whitelist, allowlist

**Transaksi**:
Satu catatan uang masuk atau keluar milik seorang Pengguna.
_Avoid_: Catatan, record, entri

**Jenis**:
Arah uang sebuah Transaksi: Masuk atau Keluar.
_Avoid_: Tipe, arah

**Nominal**:
Jumlah uang sebuah Transaksi dalam Rupiah utuh, selalu positif; Masuk atau Keluar ditentukan oleh Jenis.
_Avoid_: Jumlah, amount, harga

**Deskripsi**:
Teks singkat tentang isi sebuah Transaksi.
_Avoid_: Keterangan, catatan, note

**Sumber**:
Asal sebuah Transaksi: dicatat Asisten atau lewat Koreksi Manual.
_Avoid_: Origin, channel

**Kategori**:
Label pengelompokan Transaksi dari daftar milik seorang Pengguna, tidak terikat ke Jenis. Nama Kategori unik per Pengguna tanpa membedakan huruf besar-kecil.
_Avoid_: Tag, label

**Lainnya**:
Kategori bawaan setiap Pengguna yang selalu ada, tidak bisa dihapus atau diganti namanya, dan menampung Transaksi yang tidak cocok ke Kategori lain atau yang Kategorinya dihapus.
_Avoid_: Umum, misc, tanpa kategori

**Arus Bulanan**:
Total uang masuk, total uang keluar, dan selisihnya dari seluruh Transaksi seorang Pengguna dalam satu bulan.
_Avoid_: Saldo

**Asisten**:
AI yang mencatat dan mengelola Transaksi Pengguna lewat percakapan.
_Avoid_: Bot, AI, chatbot

**Percakapan**:
Rangkaian pesan antara seorang Pengguna dan Asisten, satu per Pengguna, beserta Kartu Aksi di dalamnya.
_Avoid_: Thread, sesi chat, room

**Kartu Aksi**:
Ringkasan di chat atas apa yang dilakukan atau diusulkan Asisten pada satu Transaksi, berisi tombol Batal untuk pencatatan baru atau tombol konfirmasi untuk perubahan dan penghapusan.
_Avoid_: Bubble, notifikasi, konfirmasi

**Jatah Harian**:
Jumlah pesan maksimal yang boleh dikirim seorang Pengguna ke Asisten dalam satu hari WIB.
_Avoid_: Kuota, rate limit, limit

**Koreksi Manual**:
Penambahan, perubahan, atau penghapusan Transaksi yang dilakukan Pengguna sendiri tanpa melewati Asisten.
_Avoid_: Edit manual, override
