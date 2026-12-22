<div align="center">

<img src="www/icons/icon-192.png" width="96" alt="Ikon Masak Apa Hari Ini">

# 🍳 Masak Apa Hari Ini

**Pusing mau masak apa? Pilih bahan di kulkas, aplikasi susun menunya.**

[![GitHub Pages](https://img.shields.io/badge/Web-GitHub%20Pages-2ea44f)](https://rqstudio.github.io/masak-apa-hari-ini/)
[![Android](https://img.shields.io/badge/Android-APK-3ddc84)](#download)
[![iPhone](https://img.shields.io/badge/iPhone-Add%20to%20Home%20Screen-black)](#download)
[![Bahasa](https://img.shields.io/badge/Bahasa-ID%20%7C%20EN-blue)](#fitur)

**[▶ Buka Aplikasi](https://rqstudio.github.io/masak-apa-hari-ini/)**

</div>

## Download

| Perangkat | Cara download / instal |
|---|---|
| 🌐 Web / PC | Buka https://rqstudio.github.io/masak-apa-hari-ini/ |
| 📱 Android | Buka link web di Chrome → menu ⋮ → **Install app**, atau unduh APK dari tab **Actions** → workflow Android → Artifacts |
| 🍎 iPhone | Buka link web di **Safari** → **Share** → **Add to Home Screen** |

Setelah terinstal, aplikasi berjalan **offline**, gratis, tanpa akun, dan data tersimpan di perangkat masing-masing.


Aplikasi panduan memasak untuk orang yang pusing memikirkan hari ini dan besok mau masak apa. Pilih bahan yang sudah ada di kulkas atau di rumah, lalu aplikasi menyusun menu hari ini, besok, dan rencana 7 hari dari database resep lokal.

Dibuat oleh **@rqstudio**.

## Fitur

- 82 resep rumahan Indonesia yang berjalan lokal di perangkat
- Menu hari ini, besok, dan rencana 7 hari tanpa menu berulang
- Pilih bahan dari daftar, preset cepat, atau tambahkan bahan sendiri
- Mode bahan "pakai dulu", mode sisa makanan, mode hemat, dan mode untuk anak
- Atur porsi, level pedas, waktu masak, vegetarian, dan tanpa seafood
- Daftar belanja gabungan yang bisa dicentang dan disalin untuk WhatsApp
- Mode masak langkah demi langkah dengan timer dan tombol dengarkan langkah
- Riwayat, favorit, dan tab sudah dimasak
- Bahasa Indonesia (default) dan English
- Tampilan aurora gradien

## Gratis dan privat

Aplikasi ini gratis untuk semua orang, di mana pun. Tidak perlu server, tidak perlu akun, dan tidak perlu kunci layanan berbayar. Riwayat, favorit, bahan tambahan, dan pilihan bahasa tersimpan di perangkat masing-masing pengguna, jadi data tiap pengguna tidak tercampur dan tidak dikirim ke mana-mana.

## Menjalankan di komputer

Buka file `www/index.html` di browser, atau jalankan server lokal sederhana:

```bash
npx serve www
```

## Publikasi ke GitHub Pages (gratis, bisa diinstal di iPhone dan Android)

1. Upload isi folder ini ke repository GitHub kamu.
2. Di GitHub, buka **Settings > Pages**, lalu pada **Build and deployment** pilih **GitHub Actions**.
3. Workflow `.github/workflows/pages.yml` akan menerbitkan folder `www/` setiap ada push ke branch `main`.
4. Bagikan alamat GitHub Pages yang muncul ke pengguna.

### Instal di iPhone

1. Buka alamat GitHub Pages aplikasi ini di **Safari**.
2. Ketuk tombol **Share** (Bagikan).
3. Pilih **Add to Home Screen** (Tambahkan ke Layar Utama).
4. Aplikasi muncul seperti aplikasi biasa dan bisa dibuka dari layar utama.

### Instal di Android

1. Buka alamat GitHub Pages aplikasi ini di **Chrome**.
2. Ketuk menu titik tiga, lalu **Install app** / **Add to Home screen**.
3. Atau download file APK dari hasil build GitHub Actions (lihat di bawah).

## Build APK Android dan aplikasi iOS dengan Capacitor

Kode web yang sama di folder `www/` bisa dibungkus menjadi aplikasi Android dan iOS memakai Capacitor:

```bash
npm install
npm run add:android   # sekali saja
npm run add:ios       # sekali saja, perlu macOS + Xcode
npm run sync
npm run android       # membuka Android Studio
npm run ios           # membuka Xcode
```

Workflow `.github/workflows/android.yml` juga bisa membangun APK debug otomatis di GitHub Actions; hasilnya bisa diunduh dari tab **Actions** sebagai artifact.

Catatan iOS: instalasi PWA lewat Safari di atas gratis dan tidak perlu akun developer. Distribusi lewat App Store atau TestFlight memerlukan akun Apple Developer berbayar dan proses build di macOS/Xcode.

Panduan lengkap ada di [docs/BUILD.md](docs/BUILD.md).

## Lisensi

Copyright (c) 2026 @rqstudio. All rights reserved. Pemilik repo dapat mengganti lisensi ini kapan saja, misalnya ke lisensi open source, dengan mengubah file `LICENSE`.

---

## English summary

**Masak Apa Hari Ini** ("What should I cook today?") helps people decide today's, tomorrow's, and the next 7 days' menus from ingredients already at home, using a local Indonesian recipe database. It is free for everyone, works on each user's device with no server, account, or paid service key, and keeps history on the user's own phone. Install it on iPhone via Safari > Share > Add to Home Screen, on Android via Chrome or the APK, or build native Android/iOS apps from the same `www/` code with Capacitor. Made by @rqstudio.
