# TokoKita — Belanja Praktis

TokoKita adalah contoh website toko online sederhana berbahasa Indonesia. Pengunjung dapat melihat dan mencari produk, memilih kategori, menambahkan produk ke keranjang, lalu mengisi formulir pemesanan.

## Fitur

- Katalog produk dengan kategori.
- Pencarian produk.
- Keranjang belanja dengan pengaturan jumlah barang.
- Formulir pemesanan berisi nama, nomor WhatsApp, alamat, metode pembayaran, dan catatan.
- Daftar pesanan dan tampilan demo admin untuk mengubah status pesanan.
- Tampilan responsif untuk ponsel dan komputer.

## Cara menjalankan

**Secara lokal**
1. Unduh atau clone repository ini.
2. Buka file `index.html` di browser.

**Menggunakan GitHub Pages**
1. Buat repository baru di GitHub.
2. Unggah `index.html` dan `README.md` ke direktori utama (root) repository.
3. Buka **Settings → Pages**.
4. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses publikasi selesai. GitHub akan menampilkan alamat website di halaman Pages.

## Catatan penting

- Website ini merupakan versi demo statis; tidak memerlukan login atau kata sandi.
- Data pesanan disimpan di `localStorage` browser/perangkat yang digunakan. Data tidak otomatis terkirim ke pemilik toko dan tidak tersinkron ke perangkat lain.
- Bagian **Lihat semua pesanan** adalah dashboard demo tanpa autentikasi. Jangan gunakan untuk mengelola data pelanggan sungguhan sebelum menambahkan sistem backend dan keamanan.
- Produk, harga, contoh pesanan, informasi toko, dan nomor WhatsApp dapat disesuaikan langsung di kode `index.html`.
- Formulir saat ini menyimpan pesanan di browser, bukan mengirimkannya ke WhatsApp atau server.

## Teknologi

- HTML
- CSS
- JavaScript
- Browser `localStorage`

---
Dibuat untuk proyek **TokoKita**.
