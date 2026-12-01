# Modul HR Management (Prioritas 1)

## 1. Data karyawan & shift
Lihat data/karyawan.csv dan data/shift.csv.
Preparation (Rifqi, Fajran) jam kerja bebas: tetap absen, tidak dihitung terlambat.

## 2. Absensi
- Absen masuk & pulang: foto selfie wajib + lokasi GPS
- Hanya bisa absen dalam radius 100 m dari outlet (bisa diubah owner)
- Jam & lokasi diisi otomatis, karyawan tidak bisa mengubah
- Terlambat jika lewat 10 menit dari jam masuk shift (bisa diubah owner)

## 3. Checklist kebersihan
Semua tugas wajib foto sebelum bisa dicentang. Tercatat: siapa, jam berapa, foto.

### a. Harian (data/tugas_harian.csv)
- Wajib selesai sebelum jam pulang shift
- Pengingat ke karyawan 30 menit sebelum batas
- Jika lewat batas & belum selesai -> notifikasi ke owner

### b. 2 Mingguan (data/tugas_2mingguan.csv)
- Siklus 14 hari, mulai Senin 7 Desember 2026
- Kamis & Minggu = hari ramai, tidak ada jadwal
- Hari_saran hanya saran; boleh digeser asal selesai sebelum Sabtu minggu ke-2
- Sabtu minggu ke-2 = hari cadangan & batas akhir; lewat -> notifikasi owner
- Tugas dapur dikerjakan kedua tim kitchen bersama

### c. Toilet & musholla mingguan (data/giliran_toilet.csv)
- Dikerjakan Selasa atau Jumat, batas akhir Jumat
- PYK: bergiliran 4 orang sesuai urutan, dihitung otomatis per minggu sejak tanggal mulai siklus
- PKU: Amina setiap minggu

## 4. Halaman
- Karyawan: "Tugas Saya Hari Ini", Absen, Riwayat saya
- Owner: dashboard status checklist kedua outlet (selesai/terlambat/belum + foto),
  rekap absensi, rekap kinerja bulanan per karyawan, kelola karyawan/shift/tugas

## 5. Pengaturan yang bisa diubah owner
Tanggal mulai siklus, toleransi telat, waktu pengingat, radius absen, hari ramai.
