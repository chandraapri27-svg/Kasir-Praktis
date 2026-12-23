# Ktis - Kasir Praktis (v1.2)

PWA statis: tanpa backend, tanpa build. Data di IndexedDB HP masing-masing.

## Deploy ke Netlify
1. Zip/drag-and-drop folder ini ke app.netlify.com/drop (atau `netlify deploy --prod --dir .`).
2. Buka URL HTTPS Netlify di Chrome Android -> izinkan kamera -> menu ⋮ -> "Instal aplikasi".
3. Buka sekali saat online agar tersimpan untuk offline.

## Tes cepat
Data contoh dimuat otomatis di pembukaan pertama (kode 8991234500011 s/d ...073). Ketik kode itu di kolom manual, atau scan barcode asli.

## Batasan untuk demo ke pemilik toko
- Data hanya di 1 HP; tidak sinkron antar perangkat. Backup JSON rutin.
- Hapus data browser / copot instalasi = data hilang bila belum di-backup.
- Scan otomatis paling mulus di Chrome Android; iPhone/Safari memakai pustaka ZXing (butuh internet saat pertama).
- Flash hanya muncul bila kamera/browser mendukung.
- PIN melindungi dari salah pencet/orang iseng, bukan keamanan tingkat bank.
- Harga di sini adalah harga jual toko yang diisi manual, bukan harga otomatis ritel besar.

## Multi-toko (v1.1)
- Satu URL untuk semua. Tombol 🏪 di atas layar: pilih, tambah, ganti nama, hapus toko.
- Tiap toko = database terpisah (produk, riwayat, keranjang, PIN). Backup dan restore berlaku untuk toko yang sedang aktif.
- Data tetap lokal di perangkat. Beda HP = beda data, kecuali lewat backup/restore. Sinkron antar-perangkat butuh backend (lihat saran upgrade).

## Kapasitas penyimpanan
- Foto dikompres ±30-60 KB. 1.000 produk ≈ 30-60 MB; 10.000 produk ≈ 300-600 MB.
- Tab Backup menampilkan pemakaian dan kuota perkiraan dari browser.

## Layar awal (v1.3)
- Setiap membuka aplikasi tampil layar pembuka Ktis (animasi logo), lalu pemilik memilih toko dan menekan "Masuk".
- Jika toko memakai PIN, PIN diminta saat masuk. Kamera dan menu baru aktif setelah masuk.
- "Keluar ke layar awal" tersedia di tombol toko (🏪) pada bagian atas.

## Struk & cetak (v1.4)
- Setelah "Sudah diberikan", transaksi tersimpan (tab Riwayat -> Transaksi) dan muncul struk: Cetak, Bagikan (aplikasi apa saja), Kirim lewat WhatsApp.
- Atur nama usaha, alamat, kertas 58/80 mm, dan cara cetak di Backup -> Pengaturan struk & printer.
- Cara cetak: RawBT (disarankan untuk hampir semua printer Bluetooth/USB), Bluetooth langsung (BLE), USB langsung (OTG), atau Cetak biasa.

## v1.5
- Animasi layar awal hanya tampil saat pertama kali (belum ada toko terdaftar); setelahnya layar awal diam.
- Pendaftaran toko: nama toko + nomor telepon/email (opsional) + pilihan memuat produk contoh.
- Transaksi bisa dihapus satu per satu, yang lebih dari 30 hari, atau semua (Riwayat -> Transaksi).
- Tombol kirim WhatsApp dan kolom nomor pembeli dihapus; gunakan Bagikan.
