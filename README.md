# Money Flow — Policy Pack

Isi paket:
1. `PRIVACY_POLICY.md` — draf Kebijakan Privasi berbahasa Indonesia.
2. `TERMS_AND_EULA.md` — draf Ketentuan Layanan / EULA.
3. `PLAY_CONSOLE_DATA_SAFETY.md` — audit teknis dan panduan deklarasi Data Safety.

## Catatan penting
Dokumen disusun setelah pemeriksaan source code ZIP `CashTracker.zip`, termasuk `app.json`, AndroidManifest, `db.js`, `aiService.js`, `gdriveService.js`, `notificationService.js`, `SettingsScreen.js`, `ProfileScreen.js`, `HomeScreen.js`, dan `AboutScreen.js`.

Ini adalah draf berbasis implementasi yang diperiksa, bukan opini hukum dan bukan jaminan persetujuan Google Play. Ada temuan yang harus diperbaiki sebelum submit, terutama API key Gemini di bundle klien, klaim “100% lokal” yang tidak akurat, dan penghapusan data/backup yang belum menyeluruh.

## Cara memakai
- Publikasikan `PRIVACY_POLICY.md` sebagai halaman web HTML biasa melalui HTTPS, dapat diakses publik tanpa login/geoblocking. Jangan hanya mengunggah PDF atau file Markdown sebagai URL kebijakan.
- Cantumkan URL halaman tersebut di Play Console dan sediakan akses dari dalam aplikasi.
- EULA dapat ditampilkan sebagai halaman web atau layar dalam aplikasi. Jika ingin menjadikannya persetujuan kontraktual, tambahkan mekanisme persetujuan yang jelas sebelum penggunaan sesuai kebutuhan hukum.
- Gunakan `PLAY_CONSOLE_DATA_SAFETY.md` sebagai lembar kerja, bukan salin-tempel tanpa memeriksa build release final.

## Identitas yang dipakai dalam draf
- App: Money Flow
- Package: `com.kaz.moneyflow`
- Developer label in app: Kaz Dev
- Support/privacy contact found in app: `dinrastaman11@gmail.com`

Pastikan alamat kontak tersebut memang alamat dukungan yang ingin dipublikasikan. Jika tidak, ganti secara konsisten di seluruh dokumen dan aplikasi.
