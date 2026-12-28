# Teman Freelance — PWA Wrapper (GitHub Pages)

File PWA ini berfungsi sebagai *wrapper* ringan untuk memuat langsung URL deployment Google Apps Script Anda sehingga setiap kali ada pembaruan di aplikasi web Google Apps Script, PWA otomatis menampilkan versi terbaru tanpa perlu mengubah kode di GitHub atau menginstal ulang aplikasi.

## Struktur File

- `index.html` — Halaman utama PWA yang memuat URL deployment Google Apps Script secara *fullscreen* (`iframe`), lengkap dengan layar *loading* dan layar *offline*.
- `manifest.json` — Konfigurasi PWA (nama aplikasi, warna tema, dan ikon) menggunakan path relatif agar langsung jalan di GitHub Pages.
- `sw.js` — Service Worker (*network-first* untuk shell lokal, dan tidak men-cache domain `script.google.com` agar selalu *auto-update*).
- `icons/` — Ikon PWA (`192x192`, `512x512`, *maskable* untuk Android, `apple-touch-icon` untuk iOS, dan `favicon`).
- `.nojekyll` — Memastikan GitHub Pages menyajikan semua file statis secara langsung.

## Cara Upload & Deploy di GitHub Pages

1. Ekstrak file ZIP ini di komputer Anda.
2. Buat repository baru (Public) di GitHub, misalnya `teman-freelance-pwa`.
3. Upload seluruh isi folder (`index.html`, `manifest.json`, `sw.js`, `.nojekyll`, dan folder `icons/`) ke root repository (branch `main`).
4. Buka tab **Settings** → **Pages**.
5. Pada bagian **Build and deployment** → **Source**, pilih **Deploy from a branch**.
6. Pilih branch **main** dan folder **/ (root)**, lalu klik **Save**.
7. Tunggu 1–2 menit hingga tautan GitHub Pages aktif (misalnya `https://username.github.io/teman-freelance-pwa/`).
8. Buka tautan tersebut di Chrome (Android) atau Safari (iOS), lalu pilih **Install App / Tambahkan ke Layar Utama**.

## Penting: Pengaturan di Google Apps Script agar PWA Lancar & Auto-Update

1. **Izinkan Embed di dalam PWA (`XFrameOptionsMode.ALLOWALL`)**  
   Pastikan pada fungsi `doGet()` di Google Apps Script Anda sudah menambahkan `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` agar halaman tidak diblokir oleh iframe:

   ```javascript
   function doGet(e) {
     return HtmlService.createHtmlOutputFromFile("Index")
       .setTitle("Teman Freelance")
       .addMetaTag("viewport", "width=device-width, initial-scale=1")
       .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
   }
   ```

2. **Cara Update Web App agar PWA Auto-Update**  
   Setiap kali Anda mengedit kode di Google Apps Script, lakukan update pada **deployment yang sama**:
   - Klik **Deploy** → **Manage deployments** (Kelola deployment).
   - Klik ikon **pensil (Edit)** pada deployment yang sudah ada.
   - Pada dropdown **Version**, pilih **New version**.
   - Klik **Deploy**.

   > **Catatan:** Jangan pilih *New deployment* karena akan menghasilkan URL `/exec` baru yang berbeda dari URL di `index.html`.
