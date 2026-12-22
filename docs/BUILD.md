# Panduan Build dan Publikasi

## 1. Upload ke GitHub

1. Buat repository baru di GitHub (misalnya `masak-apa-hari-ini`).
2. Upload seluruh isi folder ini ke repository tersebut, atau push dengan Git:

```bash
git init
git add .
git commit -m "Masak Apa Hari Ini v1.0.0"
git branch -M main
git remote add origin https://github.com/USERNAME/masak-apa-hari-ini.git
git push -u origin main
```

Ganti `USERNAME` dengan username GitHub kamu.

## 2. Aktifkan GitHub Pages (versi web/PWA gratis)

1. Di repository, buka **Settings > Pages**.
2. Pada **Build and deployment > Source**, pilih **GitHub Actions**.
3. Push ke branch `main` akan menjalankan workflow `.github/workflows/pages.yml` dan menerbitkan folder `www/`.
4. Alamat aplikasi akan muncul di Settings > Pages dan di tab Actions.

Versi PWA ini bisa diinstal di iPhone lewat Safari > Share > Add to Home Screen, dan di Android lewat Chrome > Install app. Setelah terinstal dan pernah dibuka, aplikasi bisa dipakai offline berkat service worker.

## 3. Build APK Android

### Otomatis di GitHub Actions

1. Buka tab **Actions** di repository.
2. Pilih workflow **Build Android APK (debug)**, lalu **Run workflow** (workflow ini juga jalan otomatis setiap push ke `main`).
3. Setelah selesai, unduh artifact `masak-apa-hari-ini-debug-apk` yang berisi `app-debug.apk`.

APK debug cocok untuk dicoba dan dibagikan untuk pengujian. Untuk rilis resmi yang bisa di-update terus, gunakan APK/AAB release yang ditandatangani dengan keystore milikmu.

### Lokal dengan Android Studio

```bash
npm install
npm run add:android   # sekali saja
npm run sync
npm run android
```

Lalu build dari Android Studio, atau:

```bash
cd android
./gradlew assembleDebug
```

### Tanda tangan rilis (signing)

- Buat keystore sendiri dan simpan file serta password-nya di tempat aman, terpisah dari repository.
- **Jangan pernah commit file keystore (`*.jks` / `*.keystore`) atau password ke GitHub.** File `.gitignore` di repo ini sudah mengabaikannya.
- Kalau keystore hilang, aplikasi rilis berikutnya tidak bisa dianggap update dari aplikasi yang sama, jadi buat cadangan keystore di dua tempat aman.
- Untuk build rilis di GitHub Actions, simpan keystore sebagai GitHub Actions secret (misalnya base64) dan password sebagai secret terpisah, jangan ditulis di file workflow.

## 4. iOS: dua pilihan

### Pilihan gratis: PWA

Bagikan alamat GitHub Pages, lalu pengguna iPhone membuka di Safari > Share > Add to Home Screen. Tidak perlu akun developer, tidak perlu App Store, dan update aplikasi cukup dengan push ke GitHub.

### Pilihan native: Capacitor + Xcode

```bash
npm install
npm run add:ios   # sekali saja, perlu macOS
npm run sync
npm run ios       # membuka Xcode
```

Build dan jalankan dari Xcode. Distribusi ke pengguna lain lewat TestFlight atau App Store memerlukan akun Apple Developer berbayar, sertifikat, dan provisioning profile dari Apple.

## 5. Data pengguna

Riwayat, favorit, bahan tambahan, dan pilihan bahasa tersimpan di perangkat masing-masing pengguna. Repository ini hanya berisi kode aplikasi dan database resep, bukan data pengguna mana pun. Tidak ada server, akun, atau kunci layanan berbayar yang dibutuhkan agar aplikasi berjalan.
