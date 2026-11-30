# Musthofa Frozen

Aplikasi pencatatan operasional Frozen Food Musthofa.

## Modul versi awal
- Ringkasan harian dengan tanggal otomatis zona waktu Asia/Jakarta.
- Pesanan manual.
- Pendapatan: EDC DKI, EDC BCA, TF, QRIS, BP, Uang Keluar.
- Uang Keluar dengan rincian dan total tersendiri.
- Persediaan sesuai daftar awal; stok dan catatan tidak direset saat pergantian hari.
- Catatan toko.
- Ringkasan BRILINK (Transfer, Setor, Topup dompet digital).
- Arsip harian lokal dan ekspor backup JSON.

## Rumus penting
**Total Pendapatan = EDC DKI + EDC BCA + TF + QRIS + BP + Uang Keluar.** Ini memang penjumlahan semua nilai di tab Pendapatan, bukan laba bersih. Total pada tab Uang Keluar dihitung terpisah.

## Menjalankan secara lokal
```bash
npm install
npm run dev
```

## Status penyimpanan dan sinkronisasi
Versi awal ini menyimpan data di `localStorage` browser/perangkat. Arsip pergantian hari juga berlangsung di perangkat yang sedang membuka aplikasi. **Belum ada sinkronisasi Supabase lintas perangkat, login, atau backup cloud otomatis.**

Supabase project sudah disiapkan, tetapi akses database perlu kebijakan RLS dan alur autentikasi/pembuatan owner yang aman sebelum sinkronisasi diaktifkan. Jangan pernah memasukkan service-role/secret key ke frontend.

Salin `.env.example` menjadi `.env.local` saat integrasi Supabase mulai diaktifkan.