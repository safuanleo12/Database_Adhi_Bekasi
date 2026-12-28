# Teman Freelance — PWA Wrapper (GitHub Pages)

File PWA ini berfungsi sebagai *wrapper* ringan yang memuat langsung URL deployment Google Apps Script Anda sehingga setiap pembaruan pada Google Apps Script otomatis muncul di PWA tanpa perlu mengubah file GitHub.

## Fitur Utama

- **Auto-Update dari Deployment GAS:** `index.html` menarik langsung link `/exec`, dan `sw.js` tidak pernah men-cache domain `script.google.com`.
- **Status Bar Dinamis (iOS & Android):**
  - **Light Mode:** Warna status bar mengikuti warna tab yang sedang aktif (`Dashboard` `#2563eb`, `Barang Masuk` `#059669`, `Barang Keluar` `#ea580c`, `Rekap` `#7c3aed`, `Database` `#0891b2`, `Akun` `#e11d48`).
  - **Dark Mode:** Status bar & area *home indicator* otomatis menjadi hitam pekat (`#000000`).

## Sinkronisasi Status Bar dari Google Apps Script

Karena aplikasi berjalan di dalam *iframe* Google Apps Script (nested iframe), tambahkan helper `syncPwaStatusBar()` di file HTML Google Apps Script Anda agar setiap perpindahan tab / mode tema langsung mengirim `window.top.postMessage(...)` ke PWA.

## Cara Upload & Deploy di GitHub Pages

1. Ekstrak file ZIP ini.
2. Upload seluruh isi folder (`index.html`, `manifest.json`, `sw.js`, `.nojekyll`, dan folder `icons/`) ke root repository GitHub (branch `main`).
3. Aktifkan **Settings → Pages → Deploy from a branch (`main` / root)**.
4. **Khusus iPhone (iOS):** Jika sebelumnya sudah menambahkan PWA versi lama ke Layar Utama, hapus ikon lama terlebih dahulu lalu lakukan **Tambahkan ke Layar Utama** ulang agar iOS menerapkan `black-translucent` + `viewport-fit=cover`.
