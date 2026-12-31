# HARPRO Intelligence UIT JBB — V1
Dashboard statis untuk monitoring pemeliharaan proteksi. Dibangun dengan HTML, CSS dan JavaScript tanpa server/database. **Siap diunggah ke GitHub Pages, belum dipublikasikan.**

## Mulai cepat
1. Ekstrak ZIP. Buka `index.html` di browser untuk melihat mode demo (seluruh angka/lokasi sintetis).
2. Untuk GitHub Pages, buat repository baru sesuai kebijakan organisasi, misalnya `harpro-intelligence`. Unggah isi folder ini (index.html, assets/, README.md dan .nojekyll) ke root branch `main`.
3. Di GitHub, buka Settings → Pages. Pilih Deploy from a branch → main → / (root), kemudian Save. URL akan ditampilkan oleh GitHub setelah deployment.
4. Buka URL HTTPS tersebut. Gunakan menu **Sumber data** untuk memuat spreadsheet.

## Sumber data yang dipetakan
- **Monitoring Harpro UITJBB:** 19 tab I–XIX sesuai nama dan header yang diperiksa pada spreadsheet yang ada.
- **Lead Measure Harpro 2025_2026:** tab *LM ULTG 2026*. Pasangan Target–Real per ULTG diurai dari tiga baris header. Kolom subtotal UPT dan total UIT tidak dihitung ulang.

Tidak ada ID spreadsheet, token, ataupun data operasi nyata yang disertakan di dalam paket. Salin URL sumber langsung dari Drive ketika konfigurasi. Skema kolom berada di `assets/config.js`. Jika nama tab, header atau urutan kolom diubah, sesuaikan mapping tersebut. Data sumber tidak ditulis, dihapus atau dibagikan ulang.

## Koneksi Google Sheets privat (disarankan)
Koneksi memakai Google Identity Services OAuth 2.0 dengan scope `https://www.googleapis.com/auth/spreadsheets.readonly`. Pengguna tetap membutuhkan izin baca pada spreadsheet.

Administrator Google Cloud/IT yang berwenang perlu:
1. Membuat atau memilih project Google Cloud yang disetujui organisasi.
2. Mengaktifkan Google Sheets API.
3. Mengonfigurasi Google Auth Platform / OAuth consent screen. Bila tersedia, gunakan tipe Internal dan aturan akses organisasi. Untuk mode External/Testing, tambahkan akun penguji yang berwenang sesuai ketentuan Google.
4. Membuat OAuth Client ID tipe **Web application**. Masukkan origin website GitHub Pages, misalnya `https://NAMA-AKUN.github.io` (tanpa nama repository dan tanpa path) pada Authorized JavaScript origins. Jangan membuat atau memasukkan client secret di website.
5. Buka dashboard, tekan **Sumber data**, isi OAuth Client ID, URL spreadsheet Monitoring Harpro UITJBB, serta URL Lead Measure jika diperlukan.
6. Tekan **Masuk dengan Google & muat data**, pilih akun yang berhak, lalu setujui akses read-only. Tekan **Segarkan** untuk membaca ulang data. Jika token kedaluwarsa, hubungkan ulang akun.

Catatan: link/ID dan token hanya di memori halaman. Token tidak ditulis ke localStorage dan tidak dimasukkan ke repo. Hanya preferensi tema disimpan lokal. OAuth dan pengambilan live belum bisa diuji terhadap akun riil sampai tersedia client ID dan origin deployment yang diizinkan. Pengaturan konsol Google dapat berubah; ikuti panduan resmi administrator.

## Alternatif tanpa OAuth
Ekspor tab yang diinginkan dari Google Sheets sebagai CSV. Di dashboard, klik **Sumber data**, pilih modul dan file, lalu **Impor CSV**. CSV harus memuat header asli. Data berada di memori halaman; impor ulang diperlukan setelah memuat ulang halaman. Impor beberapa modul secara berurutan untuk membangun satu ringkasan. Jangan mengunggah CSV berisi data nyata ke repo.

## Fitur
- Ringkasan 19 modul, jumlah baris, nama GI unik, dan distribusi per UPT.
- Filter bertingkat UPT, ULTG, GI, Bay; pencarian, filter status, pagination.
- Visualisasi distribusi kategori asli dari sheet, bukan pengubahan kategori menjadi skor kesiapan tanpa definisi.
- Lead Measure per program–ULTG dan indikator ketercapaian target > 0.
- Salin ringkasan untuk WhatsApp dan ekspor CSV hasil filter.
- Tampilan responsif dan tema terang/gelap; data demo dan aktual dipisahkan.
- Jumlah baris lintas modul **bukan jumlah aset unik**. Baris dengan lokasi GI terisi dipertahankan; UPT yang kosong tampil sebagai belum diisi dalam distribusi. Kolom Realisasi pada CB Defect dinilai terisi/belum terisi, bukan otomatis dinyatakan selesai.

## Struktur
```
index.html
assets/
  style.css
  config.js       # mapping tab, kolom lokasi, parameter
  app.js          # filter, parsing, UI, OAuth read-only dan ekspor
README.md
.nojekyll
```

## Keamanan dan batasan
- Mintalah persetujuan keamanan informasi PLN sebelum deployment. GitHub Pages publik membuat source code, nama modul/header, dan UI dapat dilihat publik; jika ini tidak diizinkan, gunakan hosting internal yang disetujui.
- Jangan gunakan Publish to web atau Anyone with the link pada spreadsheet berisi informasi internal hanya agar dashboard dapat mengambil data.
- Koneksi Google hanya mengizinkan pengguna yang sudah memiliki hak baca atas spreadsheet. Jangan mencantumkan client secret atau access token di source code.
- Salin WA dan CSV hanya kepada penerima yang berwenang.
- V1 mengutamakan Monitoring Harpro dan Lead Measure; PFI, ABO 2027, AHI relai, Security Index dan DFR merupakan perluasan setelah sumber dan definisi KPI dikonfirmasi.
