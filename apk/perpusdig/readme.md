# PERPUSTAKAAN DIGITAL SEKOLAH
## README Instalasi dan Penggunaan

Versi ini menggunakan **frontend HTML yang di-host sendiri**, **Google Apps Script sebagai backend/API**, dan **Google Spreadsheet sebagai database online**.

> **Pemisahan penting:** `index.html`, `admin.html`, `config.js`, dan `scanner.html` dipasang pada hosting sekolah. Hanya `code.gs`, `bridge.html`, dan `appsscript.json` yang dimasukkan ke proyek Google Apps Script.

---

## 1. Isi paket

```text
perpustakaan_digital/
├── index.html              # Beranda publik dan Dashboard Pribadi Siswa
├── admin.html              # Panel Admin dan Petugas
├── config.js               # URL deployment GAS dan URL Scanner
├── scanner.html            # Pemindai QR Code/barcode menggunakan kamera
├── readme.md               # Panduan instalasi dan penggunaan
└── gas/
    ├── code.gs             # Backend, autentikasi, API, dan database
    ├── bridge.html         # Penghubung aman frontend ke google.script.run
    └── appsscript.json     # Manifest/proyek Apps Script
```

### Fungsi halaman

| File | Dipakai oleh | Fungsi |
|---|---|---|
| `index.html` | Siswa/publik | Katalog, pencarian, login siswa, dashboard pribadi, pemesanan buku |
| `admin.html` | Admin/Petugas | Data buku, anggota, transaksi, inventaris, laporan, pengaturan |
| `scanner.html` | Petugas | Scan QR/barcode dengan kamera |
| `config.js` | Semua halaman | Menghubungkan frontend dengan URL GAS |

---

## 2. Persiapan sebelum instalasi

Siapkan:

1. Akun Google milik sekolah atau pengelola perpustakaan.
2. Hosting yang dapat menyajikan file HTML/JavaScript melalui **HTTPS**.
3. Akses untuk mengubah file pada hosting.
4. Browser modern seperti Chrome atau Edge.
5. Koneksi internet.
6. Kamera HP/laptop atau scanner barcode USB (opsional, untuk pemindaian).

Tentukan terlebih dahulu alamat website, misalnya:

`https://perpus.namasekolah.sch.id`

Alamat tersebut menjadi **origin frontend**. Origin adalah gabungan protokol dan nama host, tanpa path halaman dan tanpa garis miring terakhir.

Contoh:

- Benar: `https://perpus.namasekolah.sch.id`
- Bukan origin: `https://perpus.namasekolah.sch.id/admin.html`
- `https://www.namasekolah.sch.id` berbeda dengan `https://namasekolah.sch.id`.

---

# BAGIAN A — MEMASANG BACKEND GOOGLE APPS SCRIPT

## 3. Membuat proyek Apps Script

1. Buka [Google Apps Script](https://script.google.com/) menggunakan akun Google sekolah/pengelola.
2. Klik **New project / Projek baru**.
3. Beri nama, misalnya `Perpustakaan Digital Sekolah`.
4. Pada file bawaan `Code.gs`, gunakan menu tiga titik → Rename, lalu ubah namanya menjadi `code` (editor akan menampilkan `code.gs`). Setelah itu, hapus kode contoh.
5. Buka file `gas/code.gs` dari paket ini, salin seluruh isinya, lalu tempelkan ke `code.gs` pada Apps Script.
6. Simpan dengan `Ctrl + S`.

## 4. Membuat file bridge.html

1. Di panel **Files**, klik tombol **+**.
2. Pilih **HTML**.
3. Ketik nama file: `bridge` (huruf kecil, tanpa mengetik `.html`).
4. Buka file `gas/bridge.html` dari paket.
5. Salin seluruh isinya ke file `bridge` pada Apps Script.
6. Simpan.

Nama file di editor Apps Script harus terlihat sebagai `bridge.html`. Nama ini harus cocok dengan pemanggilan `createTemplateFromFile('bridge')` dalam `code.gs`.

## 5. Memasukkan appsscript.json

1. Pada Apps Script, buka **Project Settings / Setelan Project**.
2. Aktifkan **Show `appsscript.json` manifest file in editor**.
3. Kembali ke **Editor**.
4. Klik file `appsscript.json` (namanya memang seluruhnya huruf kecil).
5. Ganti isinya dengan seluruh isi file `gas/appsscript.json` dari paket.
6. Simpan.

Isi manifest pada paket:

```json
{
  "timeZone": "Asia/Makassar",
  "dependencies": {},
  "exceptionLogging": "STACKDRIVER",
  "runtimeVersion": "V8",
  "oauthScopes": [
    "https://www.googleapis.com/auth/spreadsheets",
    "https://www.googleapis.com/auth/drive.file"
  ]
}
```

Jangan menaruh tanda koma setelah elemen terakhir dalam JSON. File manifest harus valid agar proyek dapat disimpan dan di-deploy. Lihat dokumentasi Google tentang [manifest Apps Script](https://developers.google.com/apps-script/concepts/manifests).

## 6. Mengatur Script Properties untuk origin hosting

Bridge hanya menerima pesan dari origin frontend yang didaftarkan. Pengaturan ini wajib.

1. Buka **Project Settings**.
2. Gulir ke bagian **Script Properties**.
3. Klik **Add script property**.
4. Isi:

   | Property | Value |
   |---|---|
   | `PERPUS_ALLOWED_ORIGINS` | `https://perpus.namasekolah.sch.id` |

5. Ganti contoh domain tersebut dengan origin hosting yang sebenarnya.
6. Klik **Save script properties**.

Jika frontend memang dibuka dari beberapa origin, tulis semuanya dalam satu nilai dan pisahkan dengan koma, tanpa wildcard `*`.

Contoh:

```text
https://perpus.namasekolah.sch.id,https://namasekolah.github.io
```

Untuk uji lokal saja, origin `http://localhost:5500` atau `http://127.0.0.1:5500` dapat ditambahkan sementara. Hapus origin lokal setelah pengujian selesai.

Origin harus cocok persis. Protokol, subdomain, dan port diperhitungkan. Dokumentasi: [Apps Script Properties Service](https://developers.google.com/apps-script/guides/properties).

## 7. Deploy sebagai Web App

1. Pastikan `code.gs`, `bridge.html`, dan `appsscript.json` sudah disimpan.
2. Klik **Deploy → New deployment**.
3. Klik ikon pengaturan jenis deployment, lalu pilih **Web app**.
4. Atur:

   | Pengaturan | Pilihan |
   |---|---|
   | Description | `Perpustakaan Digital Backend` |
   | Execute as | `Me` / akun yang memasang aplikasi |
   | Who has access | Akses yang mengizinkan pengunjung frontend menjalankan Bridge |

5. Karena siswa dapat membuka katalog tanpa login Google, pilih opsi akses publik/anonim jika kebijakan akun sekolah mengizinkan. Nama opsi yang tampil dapat berbeda menurut jenis akun atau kebijakan Google Workspace.
6. Klik **Deploy**.
7. Ikuti proses otorisasi Google. Tinjau izin yang diminta dan setujui menggunakan akun pengelola yang memang akan memiliki database.
8. Salin **Web app URL** yang berakhiran `/exec`.

Contoh format (bukan URL yang dapat digunakan):

```text
https://script.google.com/macros/s/ID_DEPLOYMENT/exec
```

**Jangan gunakan URL `/dev` untuk penggunaan umum.** Gunakan URL deployment `/exec`.

Bila akun Google Workspace tidak menyediakan opsi akses anonim, hubungi administrator Workspace atau gunakan konfigurasi akses yang sesuai dengan akun sekolah. Jangan menganggap aplikasi telah publik sebelum uji coba berhasil dari browser tanpa sesi Google.

Dokumentasi resmi: [Deploy a script as a web app](https://developers.google.com/apps-script/guides/web).

## 8. Kapan Google Spreadsheet dibuat?

Google Spreadsheet database **tidak dibuat secara manual**. Backend membuat file bernama `Database Perpustakaan Digital Sekolah` secara otomatis ketika Admin pertama kali dibuat dari halaman `admin.html`.

ID Spreadsheet disimpan oleh backend pada Script Properties dengan nama `PERPUS_SPREADSHEET_ID`. Jangan menghapus atau mengganti property ini setelah database berisi data.

---

# BAGIAN B — MEMASANG FRONTEND PADA HOSTING SENDIRI

## 9. Mengisi config.js

1. Buka file `config.js` dari paket.
2. Ganti `GANTI_DENGAN_URL_GAS` dengan URL Web App `/exec` yang diperoleh pada langkah 7.
3. Pertahankan `SCANNER_PAGE_URL` jika file `scanner.html` berada satu folder dengan halaman lainnya.

Contoh:

```javascript
window.PERPUS_CONFIG = {
  GAS_WEB_APP_URL: 'https://script.google.com/macros/s/ID_DEPLOYMENT/exec',
  SCANNER_PAGE_URL: './scanner.html'
};
```

Ganti `ID_DEPLOYMENT` dengan alamat asli. Jangan menambahkan `?bridge=1`; frontend menambahkan parameter tersebut secara otomatis.

## 10. Upload file frontend

Buat satu folder pada hosting, misalnya `public_html/perpustakaan/`, lalu unggah empat file berikut:

```text
perpustakaan/
├── index.html
├── admin.html
├── config.js
└── scanner.html
```

Jangan mengunggah folder `gas/` ke hosting sebagai pengganti backend. Folder `gas/` digunakan di editor Apps Script.

Contoh alamat setelah upload:

- `https://perpus.namasekolah.sch.id/index.html` — beranda siswa.
- `https://perpus.namasekolah.sch.id/admin.html` — panel Admin/Petugas.

Nama halaman utama paket ini sudah `index.html` (huruf kecil). Atur `index.html` sebagai default document pada panel hosting, atau buka langsung `https://domain-anda/index.html`.

Pastikan semua file frontend berada pada folder/origin yang sama, kecuali bila Anda sengaja mengatur alamat berbeda dan memperbarui konfigurasi.

**Jika Anda memperbarui instalasi versi lama:** hapus/ganti file lama bernama `Index.html`, `Admin.html`, dan `Scanner.html` setelah mengunggah `index.html`, `admin.html`, dan `scanner.html`. Hosting Linux membedakan huruf besar dan kecil, jadi tautan ke nama lama tidak akan otomatis dialihkan.

## 11. Pastikan HTTPS aktif

Buka kedua alamat halaman melalui HTTPS. Kamera browser tidak dapat digunakan secara normal pada halaman HTTP yang bukan localhost.

Jika memakai pemindai kamera, browser akan meminta izin kamera. Pilih **Allow / Izinkan**.

---

# BAGIAN C — UJI KONEKSI SEBELUM MEMBUAT DATA

## 12. Uji URL backend

Buka URL `/exec` deployment GAS langsung pada tab baru. Seharusnya muncul halaman informasi bahwa backend Google Apps Script aktif.

Kemudian Bridge dipanggil oleh frontend melalui URL yang sama dengan parameter `?bridge=1`. Bridge dimuat di iframe tersembunyi; halaman putih/kosong pada URL Bridge bukan tampilan aplikasi yang perlu dipakai pengguna.

## 13. Uji frontend

1. Buka `https://domain-anda/index.html`. Katalog mencoba memuat data publik dari GAS.
2. Buka `https://domain-anda/admin.html`.
3. Jika koneksi berhasil dan database belum dibuat, halaman Admin menampilkan formulir **Buat Admin Pertama**.
4. Jika halaman Admin menampilkan pesan **Koneksi Bridge GAS tidak merespons**, periksa urutan berikut:
   - `config.js` sudah menggunakan URL `/exec` yang benar, bukan URL contoh.
   - URL deployment dapat dibuka dari browser.
   - Deployment terbaru berjenis Web app.
   - Akses deployment mengizinkan browser pengguna menjalankan Bridge.
   - Script Property `PERPUS_ALLOWED_ORIGINS` berisi origin frontend persis.
   - Nama file Apps Script adalah `bridge.html`, bukan nama lain.
   - Kode `doGet(e)` pada `code.gs` memuat Bridge ketika parameter `bridge=1`.
   - Jika masih gagal, buka Developer Tools browser (`F12` → Console) dan periksa pesan error iframe atau jaringan.

**Penting:** `PERPUS_ALLOWED_ORIGINS` harus cocok dengan alamat halaman frontend. Contoh `https://www.namasekolah.sch.id` tidak sama dengan `https://namasekolah.sch.id`.

## 14. Periksa daftar file GAS jika koneksi gagal

Di editor Apps Script harus ada:

```text
code.gs
bridge.html
appsscript.json
```

Di hosting harus ada:

```text
index.html
admin.html
config.js
scanner.html
```

Jangan memasukkan `index.html` atau `admin.html` ke Apps Script. Jangan memasukkan `code.gs` ke hosting.

---

# BAGIAN D — SETUP PERTAMA DAN PENGISIAN DATA

## 15. Membuat Admin pertama

Setelah Bridge terhubung:

1. Buka `admin.html`.
2. Isi **Nama Admin**.
3. Isi **Username Admin** (4–30 karakter; huruf kecil, angka, titik, garis bawah, atau tanda hubung).
4. Isi password minimal 10 karakter.
5. Klik **Buat Database & Akun Admin**.
6. Tunggu sampai proses selesai. Backend membuat Google Spreadsheet dan sheet database secara otomatis.
7. Setelah muncul konfirmasi Admin berhasil dibuat, login dengan username dan password tadi.

Pembuatan Admin pertama hanya tersedia ketika belum ada akun pada database. Catat kredensial Admin dan simpan secara aman.

## 16. Membuat akun Petugas

1. Login sebagai Admin.
2. Buka **Pengaturan & Backup**.
3. Pada bagian akun Petugas, pilih **Tambah Petugas**.
4. Isi nama, username, dan password sesuai validasi formulir.
5. Simpan.
6. Petugas login melalui halaman `admin.html` dengan akun yang dibuat.

Menu Pengaturan & Backup hanya ditampilkan kepada Admin. Petugas menjalankan kegiatan operasional melalui akun masing-masing.

## 17. Mengisi data buku

1. Buka **Katalog Buku**.
2. Klik **Tambah Buku**.
3. Isi judul, penulis, kategori, ISBN, tahun terbit, dan jumlah stok awal.
4. Simpan.
5. Backend membuat identitas katalog dan data eksemplar berdasarkan stok awal.
6. Buka **Inventaris & Stok Opname**, periksa daftar eksemplar dan cetak label masing-masing buku.

### Perbedaan kode katalog dan eksemplar

- `BK-...` adalah kode satu judul/katalog.
- `CP-...` adalah kode satu eksemplar buku fisik.

Gunakan barcode `CP-...` untuk transaksi per eksemplar, pengembalian dengan scan eksemplar, dan stok opname. Satu judul yang memiliki 5 buku fisik harus mempunyai 5 kode `CP-` yang berbeda.

## 18. Mengisi data anggota

1. Buka **Data Anggota**.
2. Klik **Tambah Anggota**.
3. Isi nama, kelas/jabatan, nomor telepon, dan email bila tersedia.
4. Isi PIN akses siswa enam angka jika siswa akan menggunakan Dashboard Pribadi.
5. Simpan.
6. Cetak kartu anggota. Kartu membawa ID anggota pada QR/barcode; jangan mencetak PIN pada kartu.
7. Sampaikan ID anggota dan PIN kepada siswa melalui cara yang aman.

Jika anggota sudah ada, buka Edit Anggota untuk mengisi/mengganti PIN. Jangan isi PIN pada kartu anggota.

---

# BAGIAN E — PROSEDUR PENGGUNAAN HARIAN

## 19. Beranda siswa dan katalog publik

Siswa membuka `index.html`. Tanpa login, siswa dapat:

- mencari buku menurut judul, penulis, ISBN, atau kategori;
- memfilter kategori dan ketersediaan;
- melihat detail buku dan stok yang tersedia;
- membaca panduan peminjaman.

Halaman publik tidak menampilkan nama anggota atau riwayat pinjaman perorangan.

## 20. Dashboard Pribadi Siswa

1. Siswa membuka `index.html`.
2. Pilih **Login Siswa**.
3. Masukkan ID anggota dan PIN enam angka.
4. Klik **Masuk ke Dashboard**.
5. Siswa dapat melihat pinjaman aktif, tanggal jatuh tempo, status terlambat, riwayat peminjaman, serta status pemesanan sendiri.
6. Tekan **Perbarui** untuk memuat data terbaru.
7. Tekan **Keluar** setelah selesai memakai perangkat bersama.

Siswa tidak dapat membuat transaksi pinjam/kembali sendiri. Peminjaman dan pengembalian tetap diproses Petugas.

## 21. Peminjaman di meja perpustakaan

1. Petugas login ke `admin.html`.
2. Buka **Peminjaman** → **Peminjaman Baru**.
3. Pilih tombol **Scan Kartu Anggota + Barcode Buku**.
4. Scan QR/barcode kartu anggota terlebih dahulu.
5. Scan barcode eksemplar buku (`CP-...`) berikutnya.
6. Periksa nama siswa, judul buku, tanggal pinjam, dan batas pengembalian.
7. Klik **Simpan**.
8. Cetak bukti peminjaman bila diperlukan.

Tanggal batas pengembalian awal diset 7 hari setelah tanggal pinjam. Petugas dapat memeriksa dan mengubah tanggal sebelum menyimpan.

Jika scanner tidak tersedia, petugas dapat memilih anggota dan buku melalui formulir secara manual.

## 22. Pengembalian

1. Buka menu **Peminjaman**.
2. Cari transaksi aktif atau gunakan menu scan pengembalian jika tersedia pada panel.
3. Untuk scan, arahkan kamera/scanner ke kode eksemplar `CP-...` yang sama dengan buku fisik.
4. Cocokkan transaksi yang ditemukan.
5. Konfirmasi pengembalian.
6. Pastikan transaksi berstatus dikembalikan dan status eksemplar kembali tersedia.

Jangan mengonfirmasi pengembalian sebelum buku fisik diterima dan diperiksa.

## 23. Pemesanan buku online

### Dari sisi siswa

1. Siswa login ke Dashboard Pribadi.
2. Buka katalog dan pilih detail buku.
3. Klik **Ajukan Pemesanan Buku**.
4. Periksa konfirmasi pengajuan.
5. Pantau statusnya melalui Dashboard Saya.

Batas aktif adalah maksimal 3 pemesanan per siswa dan tidak boleh ada pemesanan aktif ganda untuk judul yang sama. Pengajuan bukan berarti buku langsung boleh dibawa pulang.

### Dari sisi Petugas

1. Buka menu **Pemesanan Buku**.
2. Tinjau permintaan siswa.
3. Klik **Setujui** jika eksemplar tersedia. Sistem menahan satu eksemplar.
4. Klik **Siapkan** dan tentukan batas pengambilan 1–14 hari (default 3 hari).
5. Ketika siswa datang, verifikasi identitasnya.
6. Klik **Proses Diambil**, atur batas pengembalian, lalu simpan. Sistem membuat transaksi peminjaman resmi.

Siswa dapat membatalkan pemesanan sebelum buku diambil. Pemesanan siap diambil yang melewati tenggat akan kedaluwarsa ketika dashboard/panel memuat data berikutnya dan eksemplar yang ditahan dilepas. Versi ini belum mengirim notifikasi WhatsApp, SMS, atau email otomatis.

## 24. Inventaris dan buku masuk/keluar

Menu **Inventaris & Stok Opname** mencatat setiap buku fisik sebagai eksemplar sendiri.

- **Buku Masuk:** menambah eksemplar; isi judul, jumlah, lokasi, dan alasan pengadaan.
- **Buku Keluar:** mengeluarkan eksemplar yang memenuhi syarat dari koleksi; isi alasan. Riwayat tidak dihapus.
- **Ubah kondisi/status:** catat kondisi rusak, diperbaiki, hilang, tersedia, atau dikeluarkan sesuai pilihan aplikasi.
- **Cetak barcode:** cetak label QR/CODE128 untuk setiap `CP-...` dan tempelkan pada buku yang benar.

Jangan memakai barcode kode judul `BK-...` sebagai pengganti kode eksemplar ketika melakukan stok opname.

## 25. Stok opname

1. Pastikan setiap buku fisik memiliki barcode `CP-...` yang terbaca.
2. Buka **Inventaris & Stok Opname**.
3. Klik **Mulai Stok Opname** dan isi nama/periode pemeriksaan.
4. Scan satu per satu barcode eksemplar yang secara fisik ditemukan.
5. Periksa jumlah diharapkan, jumlah dipindai, dan daftar yang belum ditemukan.
6. Periksa ulang selisih di rak, meja layanan, ruang kelas, atau catatan peminjaman.
7. Pilih penyelesaian tanpa mengubah status, atau konfirmasi penandaan eksemplar yang benar-benar tidak ditemukan sebagai hilang.

Sistem menggunakan snapshot daftar eksemplar pada awal sesi. Eksemplar yang statusnya berubah menjadi dipinjam selama sesi tidak otomatis dianggap hilang. Jangan menandai hilang sebelum pemeriksaan fisik dan catatan selesai.

## 26. Riwayat dan laporan

- **Riwayat:** cari transaksi lama berdasarkan data yang tersedia di tabel.
- **Laporan Bulanan:** pilih bulan dan tahun.
- **Laporan Tahunan:** pilih tahun.
- **Cetak Laporan:** buka dialog cetak browser; pilih printer atau **Save as PDF**.
- **Ekspor CSV:** unduh riwayat untuk dibuka melalui Excel atau aplikasi spreadsheet.

Laporan berfokus pada transaksi peminjaman/pengembalian. Periksa hasil laporan sebelum digunakan sebagai dokumen resmi sekolah.

## 27. Backup dan restore

### Backup

1. Login sebagai Admin.
2. Buka **Pengaturan & Backup**.
3. Klik **Unduh Backup JSON**.
4. Simpan file ke folder khusus yang aman dan beri nama/tanggal yang jelas.
5. Lakukan backup berkala, misalnya setiap minggu atau setelah perubahan data besar.

Backup berisi data buku, anggota, transaksi, eksemplar, mutasi, stok opname, dan pemesanan. Backup juga membawa hash dan salt PIN Portal Siswa agar akses siswa dapat dipulihkan; data tersebut tetap sensitif. Kredensial akun Admin/Petugas pada sheet `Users` tidak disertakan dalam backup.

### Restore

1. Login sebagai Admin.
2. Buka **Pengaturan & Backup**.
3. Pilih file backup JSON.
4. Klik **Pulihkan Database**.
5. Pastikan file benar dan baca peringatannya.
6. Konfirmasikan hanya bila memang ingin mengganti data saat ini.

**Restore mengganti data buku, anggota, transaksi, eksemplar, inventaris, stok opname, dan pemesanan dengan data dalam file backup.** Lakukan backup kondisi terbaru sebelum restore. Akun Admin/Petugas tetap dipertahankan.

---

# BAGIAN F — PEMBARUAN APLIKASI DAN MIGRASI DATABASE

## 28. Jika hanya mengubah frontend

Jika yang diperbarui hanya `index.html`, `admin.html`, `config.js`, atau `scanner.html`:

1. Simpan salinan file lama.
2. Upload file baru ke hosting, timpa file yang bersangkutan.
3. Pertahankan URL GAS yang benar pada `config.js`.
4. Muat ulang browser dengan hard refresh (`Ctrl + Shift + R`) atau hapus cache jika tampilan lama masih muncul.

## 29. Jika mengubah backend GAS

Jika `code.gs`, `bridge.html`, atau manifest diperbarui:

1. Ganti file terkait pada proyek Apps Script.
2. Simpan.
3. Pilih **Deploy → Manage deployments**.
4. Klik ikon pensil pada deployment Web App yang digunakan.
5. Pilih **New version**.
6. Klik **Deploy**.
7. Pertahankan URL deployment yang sama bila mengedit deployment yang sama.
8. Jika membuat deployment baru, perbarui `GAS_WEB_APP_URL` pada `config.js` dengan URL `/exec` yang baru.
9. Uji koneksi lagi dari `index.html` dan `admin.html`.

Mengedit kode tanpa men-deploy versi baru dapat membuat URL `/exec` tetap menjalankan versi sebelumnya. Panduan resmi: [Web Apps Apps Script](https://developers.google.com/apps-script/guides/web).

## 30. Migrasi dari database versi sebelumnya

Jika memakai database dari versi aplikasi terdahulu, gunakan backend dan frontend yang berasal dari satu paket versi yang sama. Setelah backend baru di-deploy, buka aplikasi dan login kembali.

Backend versi ini menyiapkan sheet yang dibutuhkan dan melakukan inisialisasi eksemplar dari stok katalog lama jika migrasi inventaris belum dilakukan. Sebelum memperbarui:

1. Unduh backup dari versi yang sedang digunakan.
2. Simpan salinan file backend/frontend lama.
3. Perbarui GAS dan deploy **New version**.
4. Perbarui file frontend.
5. Login dan periksa buku, anggota, pinjaman aktif, dan data inventaris.
6. Cetak barcode `CP-...` untuk ditempel pada buku fisik.
7. Lakukan stok opname awal untuk mencocokkan data digital dengan koleksi fisik.

Jangan menghapus sheet atau Script Properties database secara manual.

---

# BAGIAN G — PEMECAHAN MASALAH

| Gejala | Hal yang perlu diperiksa |
|---|---|
| Pesan `URL GAS belum diisi` | `config.js` masih memakai `GANTI_DENGAN_URL_GAS`; isi URL deployment `/exec`. |
| `Koneksi Bridge GAS tidak merespons` | Periksa URL, status deployment, akses Web App, `bridge.html`, dan origin. |
| `Origin hosting belum diizinkan` | Samakan `PERPUS_ALLOWED_ORIGINS` dengan origin persis dari browser. |
| `Metode API tidak diizinkan` | Pastikan `bridge.html` berasal dari paket yang sama dengan `code.gs`. |
| Database belum dapat dibuka | Periksa otorisasi akun deployer dan Script Properties/Spreadsheet. |
| Katalog tidak muncul | Periksa koneksi internet, deployment GAS, `config.js`, dan Console browser. |
| Login Admin gagal | Periksa username/password dan pastikan akun tidak dinonaktifkan. |
| Siswa tidak bisa login | Pastikan anggota ada, PIN enam angka sudah diatur, dan ID benar. |
| Kamera tidak terbuka | Gunakan HTTPS, izinkan kamera, pastikan perangkat memiliki kamera, dan pastikan library scanner termuat. |
| Kamera terbuka tetapi kode tidak terbaca | Bersihkan lensa, tambah pencahayaan, fokuskan kode, dan pastikan label tidak rusak. |
| Barcode tidak ditemukan | Pastikan memindai kode eksemplar yang terdaftar dan tidak tertukar. |
| Perubahan backend tidak tampak | Deploy ulang sebagai **New version**. |

### Langkah pemeriksaan Bridge

1. Buka URL `/exec` secara langsung. Seharusnya muncul informasi `Backend Google Apps Script aktif`.
2. Periksa bahwa deployment mengarah ke versi terbaru.
3. Periksa Script Property `PERPUS_ALLOWED_ORIGINS`.
4. Buka halaman frontend, tekan `F12`, pilih **Console**, dan baca error yang muncul.
5. Jika browser menampilkan error iframe atau izin, sesuaikan akses deployment dan kebijakan Google Workspace.

---

# BAGIAN H — KEAMANAN DAN BATASAN PENGGUNAAN

1. Gunakan akun Google sekolah/pengelola sebagai pemilik deployment dan database.
2. Gunakan HTTPS pada semua halaman frontend.
3. Daftarkan origin yang tepat pada `PERPUS_ALLOWED_ORIGINS`; jangan gunakan wildcard `*`.
4. Gunakan password Admin/Petugas yang kuat dan jangan berbagi akun.
5. Jangan membagikan Spreadsheet ke semua pengguna jika mereka cukup memakai aplikasi web.
6. Jangan menaruh PIN siswa pada kartu anggota. ID anggota saja tidak digunakan sebagai pengganti PIN untuk Dashboard Pribadi.
7. Logout dari perangkat bersama setelah selesai.
8. Simpan file backup di tempat terbatas karena berisi data anggota dan hash/salt PIN siswa.
9. Batasi akses hosting dan akun Google sesuai kebijakan sekolah.
10. Lakukan backup dan pengujian pemulihan secara berkala.

### Batasan versi ini

- Aplikasi belum terhubung otomatis ke akun Google atau hosting sekolah; pemilik harus melakukan deployment dan konfigurasi sendiri.
- Database bersama bergantung pada layanan Google Apps Script dan Google Spreadsheet, termasuk kuota/limit akun Google.
- Notifikasi WhatsApp, SMS, dan email otomatis belum tersedia.
- Kamera memerlukan HTTPS, izin browser, dan koneksi untuk memuat library scanner eksternal.
- Laporan cetak dapat disimpan sebagai PDF melalui dialog cetak browser; ekspor riwayat tersedia dalam CSV.
- Uji operasional nyata perlu dilakukan sebelum digunakan untuk seluruh warga sekolah.

---

## Tautan dokumentasi resmi

- [Google Apps Script — Web Apps dan deployment](https://developers.google.com/apps-script/guides/web)
- [Google Apps Script — Manifest](https://developers.google.com/apps-script/concepts/manifests)
- [Google Apps Script — Properties Service](https://developers.google.com/apps-script/guides/properties)
- [Google Apps Script — XFrameOptionsMode](https://developers.google.com/apps-script/reference/html/x-frame-options-mode)

**Akhir README — Perpustakaan Digital Sekolah**
