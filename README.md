# Kana Days

Aplikasi flashcard Hiragana dan Katakana berbasis PWA. Dibuat dengan HTML, CSS, dan JavaScript murni agar mudah diedit lewat vscode.dev.

## Fitur
- 46 Hiragana dan 46 Katakana dasar
- Flashcard dengan tap untuk membalik
- Tandai karakter sudah hafal atau perlu review
- Shuffle dan navigasi kartu
- Progress tersimpan di localStorage
- Quick quiz 10 soal
- Tampilan responsif untuk smartphone dan tablet
- Service worker untuk cache offline setelah kunjungan pertama

## Jalankan lokal
Buka `index.html` di browser untuk preview dasar. Untuk menguji PWA dan offline, jalankan melalui server lokal atau deploy ke GitHub Pages. Service worker membutuhkan HTTPS atau localhost.

## Edit melalui vscode.dev
1. Buat repository baru di GitHub.
2. Upload seluruh isi folder proyek ini ke repository.
3. Buka `https://vscode.dev/github/USERNAME/NAMA-REPO`.
4. Edit `index.html`, `style.css`, atau `app.js`.
5. Commit dan push perubahan ke GitHub.

## Deploy ke GitHub Pages
1. Buka repository di GitHub.
2. Masuk Settings > Pages.
3. Pada Build and deployment, pilih Deploy from a branch.
4. Pilih branch `main` dan folder `/ (root)`, lalu Save.
5. Tunggu URL Pages aktif. Buka URL tersebut di Chrome Android.

## Pasang di Android
Di Chrome Android, buka URL GitHub Pages. Pilih menu ⋮ > Install app atau Add to Home screen. Dukungan menu bergantung pada browser dan perangkat.

## Menjadi APK
PWA dapat dipasang langsung sebagai aplikasi. Untuk file APK, situs perlu dipublikasikan lewat HTTPS terlebih dahulu. Setelah itu gunakan layanan pembungkus PWA seperti PWABuilder dan ikuti alur Android package yang tersedia. Proses APK/TWA umumnya memerlukan konfigurasi package ID, signing key, dan verifikasi domain. Simpan signing key dengan aman.
