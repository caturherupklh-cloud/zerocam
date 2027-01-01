# Halaman Web & Kebijakan Privasi ZeroCam (GitHub Pages)

Folder ini berisi situs statis siap unggah ke **GitHub Pages** untuk:
- Homepage aplikasi ZeroCam (`index.html`, mendukung bahasa Inggris & Indonesia)
- Halaman Kebijakan Privasi (`privacy.html`, sudah mencakup klausa Google Drive `drive.file` & Google API Limited Use untuk verifikasi OAuth Google Cloud)

Semua tautan di dalam situs memakai path relatif (`./privacy.html`, `./assets/...`) sehingga langsung bekerja baik di repo utama (`https://<username>.github.io/`) maupun repo proyek (`https://<username>.github.io/zerocam/`).

## 1. Publikasikan ke GitHub Pages (gratis)

1. Masuk ke [github.com](https://github.com) lalu buat repositori publik baru bernama `zerocam` *(atau `<username>.github.io` bila ingin langsung di root domain)*.
2. Unggah **seluruh isi folder `github-pages/`** ini ke branch `main` (pastikan `index.html`, `privacy.html`, `styles.css`, `tokens.css`, `.nojekyll`, dan folder `assets/` ada di root repositori).
3. Buka tab **Settings → Pages** pada repositori tersebut:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` dan folder `/ (root)` → klik **Save**.
4. Tunggu ±1–2 menit sampai muncul alamat situs, misalnya:
   - Homepage: `https://<username>.github.io/zerocam/`
   - Privacy Policy: `https://<username>.github.io/zerocam/privacy.html`

## 2. Verifikasi domain di Google Search Console (syarat OAuth Google Cloud)

1. Buka [search.google.com/search-console](https://search.google.com/search-console).
2. Pilih **URL prefix**, masukkan alamat homepage GitHub Pages Anda (mis. `https://<username>.github.io/zerocam/`).
3. Pilih metode **HTML tag**, salin `<meta name="google-site-verification" ...>` lalu tempel di `index.html` (menggantikan baris komentar di bagian `<head>`), unggah/commit ulang, lalu klik **Verify** di Search Console. *(Atau pilih metode **HTML file** dan unggah file `googleXXXX.html` ke root repositori GitHub yang sama).*

## 3. Ambil SHA-1 App Signing dari Google Play Console

Tidak perlu update aplikasi dulu — SHA-1 sudah tersedia sejak unggahan 1.0.0:
1. Buka **Google Play Console → ZeroCam → Test and release → Setup → App signing** *(atau **App integrity → App signing**)*.
2. Salin **`SHA-1 certificate fingerprint`** di bawah **`App signing key certificate`**.

## 4. Siapkan Google Cloud Console (untuk fitur Google Drive nanti)

1. Buat project baru di [console.cloud.google.com](https://console.cloud.google.com) → aktifkan **Google Drive API**.
2. Di **Google Auth Platform → Branding / OAuth consent screen**:
   - **App home page:** `https://<username>.github.io/zerocam/`
   - **Privacy policy link:** `https://<username>.github.io/zerocam/privacy.html`
   - **Authorized domain:** `<username>.github.io`
   - **Scope:** tambahkan hanya `https://www.googleapis.com/auth/drive.file` *(Non-Sensitive, gratis tanpa audit CASA)*.
3. Di **Clients → Create client → Android**:
   - **Package name:** `id.chpapps.zerocam`
   - **SHA-1:** tempel SHA-1 App Signing dari langkah 3 *(boleh buat 1 client Android lagi untuk SHA-1 debug lokal agar bisa dites sebelum rilis)*.
