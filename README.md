# Web Manager Chiwings

Sistem manajemen internal + customer platform untuk Chiwings (F&B, ayam goreng saus).
Outlet: Payakumbuh (PYK) dan Pekanbaru (PKU).

## Tujuan
1. Mengontrol tugas karyawan (absensi, checklist kebersihan) dari HP/tablet
2. Semua perhitungan otomatis: penjualan, HPP, laba kotor, stok, selisih kas
3. Laporan otomatis (termasuk ekspor ke Google Sheets)
4. Mengatur antrian dapur & produksi ayam saat hari ramai (300–400 box)

## Struktur website
- Customer Platform (publik): menu per outlet, pesan online, pre-order
- Login internal:
  - Web Master (Owner): semua modul
  - Kasir: POS
  - Karyawan: sesuai peran
- Modul: POS & Sales, Inventory, Finance, COGS, HR Management, Analytics

## Urutan pengerjaan
1. HR Management (uji coba Desember 2026, pemakaian penuh 2027)
2. POS & Sales (pre-order, layar dapur, papan produksi)
3. COGS + Inventory
4. Finance + Analytics
5. Customer Platform

## Dokumen
- docs/01-gambaran-sistem.md
- docs/02-peran-dan-akses.md
- docs/03-modul-hr.md
- docs/04-aturan-bisnis.md
- data/ : data awal (CSV) untuk diisi ke database
- referensi/ : file Excel asli dari owner

## Saran teknologi (boleh disesuaikan developer)
- Frontend: Next.js (responsif, nyaman di tablet & HP)
- Backend & database: Supabase (PostgreSQL + login + realtime + penyimpanan foto)
- Realtime wajib untuk layar dapur & papan produksi
- Zona waktu: Asia/Jakarta (WIB)
- Bahasa tampilan: Indonesia

## Catatan keamanan
- Repository PRIVATE
- Jangan commit file .env, password, atau API key
- Nomor HP karyawan tidak disimpan di repository
