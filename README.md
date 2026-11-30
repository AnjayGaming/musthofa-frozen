# Musthofa Frozen

Aplikasi operasional Frozen Food Musthofa berbasis React + Vite.

## Fitur
- Login email dan password via Supabase Auth.
- Data aplikasi tersimpan ke akun toko pada Supabase dan disinkronkan lintas perangkat setelah login.
- Ringkasan harian, pesanan, pendapatan, uang keluar, persediaan, catatan, BRILINK, arsip, dan ekspor backup JSON.
- Zona waktu Asia/Jakarta.
- Data harian diarsipkan saat tanggal berganti; stok dan catatan tidak ikut reset.

## Rumus yang disepakati
**Total Pendapatan = EDC DKI + EDC BCA + TF + QRIS + BP + Uang Keluar.** Semua nilai di tab Pendapatan dijumlahkan. Ini bukan laba bersih. Total pada tab Uang Keluar dihitung terpisah.

## Menjalankan lokal
```bash
npm install
cp .env.example .env.local
npm run dev
```

Isi `.env.local` dengan URL dan publishable key project Supabase Musthofa Frozen. Jangan pernah memasukkan service-role/secret key ke frontend.

## Catatan teknis
Versi awal menyimpan satu dokumen keadaan aplikasi pada `shop_settings.app_state` untuk sinkronisasi MVP. Tabel relasional lain tetap tersedia untuk pemisahan transaksi/inventaris lebih lanjut. Pencadangan manual tersedia melalui ekspor JSON; backup terjadwal/Telegram belum diimplementasikan.

## Deployment
Build production menggunakan Netlify dengan `npm run build` dan direktori publikasi `dist`. Environment variables Supabase harus tersedia pada konteks build.

<!-- Netlify redeploy trigger: Supabase environment variables configured. -->
