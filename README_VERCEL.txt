PANDUAN DEPLOY FRONTEND VERCEL (REKRUTMEN TIM MEDIA MAS HANDY)
===============================================================

PENTING: Folder vercel/ ini adalah halaman pembungkus statis (iframe) untuk
menampilkan formulir publik dari Google Apps Script di domain Vercel gratis
(mis. rekrutmen-mas-handy.vercel.app) atau domain kustom Anda.

PRASYARAT
1. Pastikan seluruh file di folder gas/ sudah terpasang di Google Apps Script
   dan fungsi setupSystem() serta ADMIN_KEY sudah dikonfigurasi.
2. Pastikan gas/Code.gs (v4) sudah disimpan lalu deploy:
   Deploy > Manage deployments > Edit > Version: New version > Deploy.
   Salin URL Web App yang berakhiran /exec.
3. Buka file vercel/index.html, cari baris:
     const GAS_WEB_APP_URL = "https://script.google.com/macros/s/GANTI_DENGAN_DEPLOYMENT_ID_ANDA/exec";
   Ganti URL tersebut dengan URL /exec Anda, lalu simpan.
   Catatan: jangan menambahkan ?page=admin pada URL ini.

CARA DEPLOY 1 — PALING MUDAH (GITHUB + VERCEL)
1. Buat repository baru di GitHub (boleh public atau private).
2. Upload isi FOLDER vercel/ (index.html, vercel.json, .gitignore) langsung ke
   root repository GitHub tersebut.
3. Login ke https://vercel.com menggunakan akun GitHub.
4. Klik Add New > Project, lalu pilih repository tadi dan klik Import.
5. Pada pengaturan project:
   - Framework Preset : Other
   - Build Command    : (kosongkan)
   - Output Directory : . (atau biarkan default)
   - Jika Anda mengupload seluruh ZIP (bukan hanya isi vercel/), set Root
     Directory ke: vercel
6. Klik Deploy. Dalam beberapa detik situs tayang di *.vercel.app (HTTPS aktif).
7. Setiap kali Anda mengubah index.html di GitHub, Vercel otomatis deploy ulang.

CARA DEPLOY 2 — TANPA GITHUB (VERCEL DROP)
1. Buka https://vercel.com/drop di browser.
2. Drag & drop folder vercel/ (yang sudah berisi URL /exec Anda).
3. Situs langsung tayang; klaim project ke akun Vercel Anda sebelum link
   sementara kedaluwarsa agar situs tetap aktif.

CARA DEPLOY 3 — VERCEL CLI
1. Di dalam folder vercel/, jalankan:
     npx vercel --prod
2. Ikuti instruksi login dan nama project di terminal.

MENAMBAHKAN DOMAIN KUSTOM / SUBDOMAIN GRATIS
1. Di dashboard Vercel project Anda, buka Settings > Domains.
2. Masukkan domain Anda (mis. rekrutmen.namadomain.my.id atau subdomain gratis).
3. Ikuti instruksi DNS (A record / CNAME) yang ditampilkan Vercel pada panel
   DNS domain Anda.

CATATAN KEAMANAN & LISENSI VERCEL
- Dashboard Admin (?page=admin) sengaja TIDAK diizinkan tampil di iframe
  (tetap mode X-Frame-Options DEFAULT di gas/Code.gs). Selalu akses halaman
  admin langsung melalui:
    https://script.google.com/macros/s/DEPLOYMENT_ID_ANDA/exec?page=admin
- Paket Vercel Hobby ($0) hanya ditujukan untuk proyek personal/non-komersial.
  Jika situs digunakan untuk kebutuhan komersial/bisnis resmi, syarat Vercel
  mewajibkan paket Pro ($20/bulan).
- Batas utama Hobby (data Desember 2026): 100 GB Fast Data Transfer/bulan,
  10 GB Fast Origin Transfer/bulan, 1.000.000 CDN Requests/bulan, 100 deploy/hari,
  50 domain per project.
- Karena formulir tetap berjalan di dalam iframe Google Apps Script, sebagian
  browser mobile dengan proteksi pelacakan ketat kadang membatasi sesi iframe.
  Tersedia bilah fallback "Buka langsung" di bagian bawah apabila formulir
  belum termuat dalam 6,5 detik.
