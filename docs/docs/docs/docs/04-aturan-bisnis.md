# Aturan Bisnis (POS, COGS, Produksi)

## Channel per outlet (data/channel.csv)
- PYK: Langsung, WhatsApp, GoFood, GrabFood, Maxim
- PKU: Langsung, ShopeeFood, GoFood, GrabFood, Maxim

## Harga online (dari harga dasar outlet)
- GoFood / GrabFood = harga / 0,75 + 1.000
- ShopeeFood = harga / 0,70
- Maxim = sama dengan harga langsung (tanpa komisi)
- Semua dibulatkan KE ATAS ke kelipatan Rp 500
- Harga dasar bisa berbeda per outlet (lihat referensi/menu chiwings.xlsx)

## Struktur menu
Produk dasar + rasa (Spicy / Honey / Mix / Ori). Kategori: Mini, Main, Carbo, Sauce, Drinks.
Daftar minuman berbeda per outlet. Add-on: tambah saus, pisah saus, es kosong, nasi.

## Komposisi untuk papan produksi (dihitung dalam PORSI ayam)
| Menu | Ayam | Kentang | Nasi |
|---|---|---|---|
| Chiwings (4-5 pt) / Strips (3-4 pt) / Boneless (5-7 pt) | 1 porsi | - | - |
| Mini | 1/2 porsi | - | - |
| Chipot / Stripot / Bonespot | 1 porsi | 150 g | - |
| Mini Chipot | 1/2 porsi wings | 100 g | - |
| Nasiwings / Nasistrips / Nasibons | 1 porsi | - | 1 kotak |
| Big Fries | - | 250 g | - |
Saus tidak dimasak; ayam polos bisa dipakai untuk rasa apa saja.

## Kapasitas goreng (1 batch = 15 menit, data/outlet.csv)
- PYK: 14 box Chiwings (angka aman), 9 Strips, 9 Boneless
  (deep fryer double 8-10, teflon besar 4, teflon kecil 2; kentang pakai teflon)
- PKU: 7 Chiwings, 6 Strips/Boneless (kompor double)

## Papan produksi
Butuh = total porsi dari pesanan belum selesai
Sudah siap = dicatat dapur per batch (contoh tombol +14)
Goreng lagi = Butuh - Sudah siap (minimal 0)
Ditampilkan per jenis ayam + kentang (gram) + nasi (kotak), realtime.

## Pre-order & tambah pesanan
- Pre-order: nama pemesan (pesantren/kurir), jam jemput, isi pesanan
- Tombol "Tambah Pesanan" pada kartu yang sama; dapur hanya melihat tambahan, ditandai warna mencolok
- Riwayat setiap tambahan + jamnya tersimpan
- Jam mulai masak = jam jemput - (pembulatan ke atas(porsi / kapasitas) x 15 menit) - 30 menit cadangan
- Tanda peringatan jika tambahan masuk < 1 jam sebelum jemput

## Status pesanan
Baru -> Dimasak -> Siap -> Diambil/Diantar

## Bahan khusus (COGS)
- Nasi: 915 g beras = 12 kotak (~76 g/kotak); beras Rp 170.000/10 kg
- Kertas nasi: 100 lembar/pak; menu ayam pakai 1/2 lembar
- Kotak saus: Rp 16.500 / 50 pcs; Kantong: Rp 9.000 / 50 pcs
- Parsley: Rp 25.000 / 100 g, 0,05 g per porsi
- Madu: Rp 87.000 / 910 g; Saus Korea: Rp 13.324 / 250 g
- Laba kotor ("Diluar HPP" di laporan lama) = harga jual - HPP
- Format laporan bulanan mengikuti referensi/PKU Nov 2026.xlsx
