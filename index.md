# KEBIJAKAN PRIVASI — MONEY FLOW

**Terakhir diperbarui: 1 Januari 2027**

Kebijakan ini menjelaskan bagaimana aplikasi **Money Flow** (`com.kaz.moneyflow`) mengakses, menyimpan, menggunakan, dan membagikan informasi ketika Anda menggunakan aplikasi. Baca kebijakan ini sebelum menggunakan fitur yang mengirim data ke layanan pihak ketiga.

## 1. Pengembang dan kontak privasi

- **Aplikasi:** Money Flow
- **Nama pengembang yang ditampilkan di aplikasi:** Kaz Dev
- **Kontak privasi dan dukungan:** dinrastaman11@gmail.com

Untuk pertanyaan, permintaan, atau keluhan mengenai privasi, kirim email ke alamat tersebut. Jangan sertakan kata sandi, kode autentikasi, atau informasi keuangan yang tidak diperlukan dalam pesan.

## 2. Ringkasan cara kerja data

Money Flow dirancang sebagai aplikasi pencatatan keuangan yang mengutamakan penyimpanan lokal. Namun, pernyataan bahwa *semua* data selalu berada di perangkat tidak tepat untuk versi kode yang diaudit: fitur AI mengirim ringkasan keuangan ke Google Gemini, dan fitur pencadangan yang digunakan pengguna mengirim salinan data ke Google Drive.

Fitur eksternal tersebut menggunakan layanan Google. Money Flow tidak mengoperasikan server akun atau basis data cloud miliknya sendiri berdasarkan kode yang diperiksa.

## 3. Informasi yang diproses

### A. Data keuangan yang Anda masukkan
Contohnya:
- Catatan pemasukan dan pengeluaran: judul, nominal, jenis, kategori, tanggal, dan ID catatan.
- Catatan utang/piutang, termasuk nama pihak yang dicatat, nilai, sisa, tanggal jatuh tempo, dan riwayat pembayaran.
- Data langganan/pembayaran terjadwal.
- Status dan nilai kartu/dompet virtual yang dibuat di aplikasi.
- Pengaturan terkait pengelolaan keuangan.

**Penyimpanan utama:** basis data SQLite dan penyimpanan lokal aplikasi pada perangkat Anda.

**Pengiriman keluar perangkat:**
1. **Money Flow AI:** ketika perangkat terhubung ke internet dan ringkasan AI perlu diperbarui, aplikasi mengirim total pemasukan, total pengeluaran, rata-rata pengeluaran harian, serta kategori pengeluaran paling dominan ke Google Gemini untuk menghasilkan insight. Permintaan ini dipicu otomatis oleh layar beranda saat ringkasan berubah dan koneksi tersedia.
2. **Cadangan Google Drive:** jika Anda menghubungkan akun Google lalu memilih pencadangan, aplikasi mengirim data transaksi, utang, langganan, status kartu/dompet, serta sebagian pengaturan aplikasi ke folder data aplikasi (`appDataFolder`) pada Google Drive. Jika Anda memilih pemulihan, data cadangan diunduh kembali dan dapat menggantikan data lokal yang sesuai.

### B. Informasi akun Google
Jika Anda menggunakan fitur Google Drive, proses Google Sign-In memberikan informasi akun seperti alamat email kepada aplikasi untuk menampilkan akun yang terhubung. Aplikasi menyimpan alamat email tersebut secara lokal sebagai penanda akun yang digunakan. Autentikasi dan akses Drive diproses melalui layanan Google.

### C. Profil lokal dan foto
Nama profil dan foto yang Anda pilih untuk avatar disimpan pada penyimpanan lokal aplikasi. Kode yang diperiksa menyalin foto yang dipilih ke direktori dokumen aplikasi jika memungkinkan. Foto profil tidak dikirim ke layanan AI atau Google Drive oleh alur kode yang diperiksa.

### D. Pengingat dan autentikasi perangkat
- Pengingat harian dijadwalkan sebagai notifikasi lokal pada perangkat melalui Android/Expo Notifications. Kode yang diperiksa tidak mengirim isi catatan ke layanan notifikasi jarak jauh.
- Fitur biometrik memanggil autentikasi sistem perangkat. Money Flow menerima hasil berhasil/gagal dari sistem; aplikasi tidak membaca atau menyimpan sidik jari, wajah, PIN, atau kredensial biometrik Anda.

### E. Ekspor dan umpan balik
- Jika Anda memilih ekspor CSV, aplikasi membuat file yang berisi ID, tanggal, judul, kategori, jenis, dan nominal transaksi. File disimpan ke lokasi yang Anda pilih melalui pemilih penyimpanan Android.
- Jika Anda memilih mengirim umpan balik dari halaman Tentang, aplikasi membuka aplikasi email dengan alamat dukungan sebagai penerima. Isi pesan baru dikirim ketika Anda menyetujui dan mengirimnya melalui aplikasi email Anda.

## 4. Tujuan penggunaan

Informasi digunakan untuk:
- Menyediakan pencatatan transaksi, laporan, analisis, pengelolaan utang, langganan, dan kartu/dompet.
- Menampilkan insight dan motivasi berbasis AI.
- Membuat dan memulihkan cadangan atas permintaan pengguna.
- Menyimpan preferensi, profil, dan pengaturan aplikasi.
- Menjadwalkan pengingat lokal.
- Menanggapi umpan balik dan permintaan dukungan.

Money Flow tidak menggunakan data keuangan untuk iklan bertarget berdasarkan kode dan dependensi yang diperiksa.

## 5. Pihak ketiga dan pembagian data

Money Flow tidak menjual data pribadi atau data keuangan pengguna.

Data dapat diproses oleh pihak berikut ketika fitur terkait digunakan:
- **Google Gemini / Google Generative Language API:** menerima ringkasan keuangan yang diperlukan untuk membuat insight AI. Fitur insight dipanggil otomatis ketika ringkasan perlu diperbarui dan perangkat terhubung.
- **Google Sign-In dan Google Drive:** memproses autentikasi akun Google dan, setelah pengguna memilih pencadangan, menyimpan berkas cadangan di ruang data aplikasi Google Drive.
- **Aplikasi email yang dipilih pengguna:** menerima isi umpan balik hanya jika pengguna memilih mengirim email.

Penggunaan layanan tersebut juga tunduk pada kebijakan privasi dan ketentuan penyedia masing-masing. Periksa kebijakan Google di https://policies.google.com/privacy.

## 6. Penyimpanan dan keamanan

Data utama disimpan dalam ruang privat aplikasi pada perangkat. Android menerapkan sandbox aplikasi, tetapi kode yang diperiksa tidak menerapkan enkripsi aplikasi tersendiri untuk seluruh isi SQLite atau AsyncStorage. Karena itu, Money Flow tidak mengklaim bahwa seluruh data lokal dienkripsi secara end-to-end atau dengan enkripsi khusus aplikasi.

Komunikasi ke endpoint Google pada fitur AI dan Drive menggunakan HTTPS. Keamanan data di layanan pihak ketiga juga tunduk pada kontrol dan kebijakan penyedia layanan tersebut.

Jika perangkat hilang, dibagikan, di-root, atau diakses pihak lain, data lokal dapat menghadapi risiko. Aktifkan kunci perangkat dan gunakan fitur kunci aplikasi jika tersedia. Autentikasi biometrik Money Flow merupakan lapisan pembuka aplikasi, bukan enkripsi basis data.

## 7. Retensi dan penghapusan

- Data lokal disimpan sampai Anda menghapusnya melalui fitur aplikasi, menghapus data aplikasi, atau menghapus instalasi aplikasi. Perilaku pencadangan Android pada perangkat juga dapat memengaruhi keberadaan salinan data.
- Berkas cadangan Google Drive dapat tetap tersimpan di akun Google setelah Anda memutuskan koneksi Google dari aplikasi. Memutus koneksi tidak sama dengan menghapus berkas cadangan.
- File CSV yang sudah diekspor berada di lokasi yang Anda pilih dan harus dihapus sendiri dari lokasi tersebut jika tidak lagi diperlukan.
- Data yang sudah dikirim ke layanan pihak ketiga tunduk pada kebijakan retensi penyedia terkait.

**Catatan penting versi yang diaudit:** tombol reset aplikasi menghapus sebagian data lokal, tetapi implementasi yang diperiksa belum membuktikan penghapusan menyeluruh untuk semua tabel dan berkas lokal, serta tidak menghapus cadangan Google Drive. Karena itu, jangan menganggap tombol reset saat ini sebagai mekanisme penghapusan menyeluruh seluruh salinan data.

Jika ingin meminta bantuan terkait data, hubungi dinrastaman11@gmail.com. Untuk cadangan Google Drive, jelaskan akun yang digunakan dan minta petunjuk penghapusan; jangan kirim token akses atau kata sandi.

## 8. Izin perangkat

Berdasarkan konfigurasi Android dan pemanggilan API yang diperiksa, aplikasi dapat meminta atau menggunakan:
- Akses foto/media untuk memilih avatar.
- Notifikasi untuk pengingat lokal.
- Biometrik untuk membuka kunci aplikasi.
- Akses internet untuk layanan AI dan Google Drive.
- Akses pemilih penyimpanan untuk membuat ekspor CSV.

Izin hanya digunakan untuk fitur yang berkaitan. Izin yang tercantum di manifest tidak dengan sendirinya berarti data tersebut dikumpulkan atau dikirim ke server.

## 9. Anak dan pengguna di bawah umur

Money Flow bukan layanan untuk membuat akun keuangan atau melakukan transaksi pembayaran. Jika Anda belum cukup umur menurut hukum yang berlaku di tempat Anda, gunakan aplikasi dengan bimbingan orang tua/wali dan jangan memasukkan data pribadi orang lain tanpa izin.

## 10. Perubahan kebijakan

Kebijakan ini dapat diperbarui ketika fitur, integrasi, atau kewajiban hukum berubah. Versi terbaru akan dipublikasikan melalui halaman kebijakan resmi aplikasi. Tanggal pembaruan ditampilkan di bagian atas dokumen.

## 11. Hubungi kami

Pertanyaan privasi dan permintaan bantuan data: **dinrastaman11@gmail.com**.
