# Maju Jaya — Website Toko Sepatu

Website toko sepatu statis (HTML, CSS, JavaScript murni, tanpa library). Tidak perlu build atau server.

## Fitur
- Daftar sepatu dengan filter kategori dan pencarian
- Ukuran tersedia per produk, lengkap dengan stok per ukuran (ukuran habis otomatis nonaktif)
- Keranjang belanja (tersimpan di browser, bisa tambah/kurangi jumlah)
- Checkout: data penerima, pilihan pembayaran (Transfer Bank, QRIS, E-Wallet, COD), ongkir otomatis
- Kode pesanan + tombol konfirmasi ke WhatsApp admin
- Mode terang/gelap otomatis, responsif di HP

## Struktur
```
index.html
css/style.css
js/data.js    <- ubah nama toko, nomor WhatsApp, rekening, produk, ukuran, stok
js/app.js     <- logika toko
```

## Menjalankan
Buka `index.html` di browser, atau jalankan server lokal:
```
python3 -m http.server 8000
```

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub lalu upload semua file ini.
2. Buka **Settings → Pages**, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
3. Situs akan aktif di `https://USERNAME.github.io/NAMA-REPO/`.

## Catatan penting soal pembayaran dan stok
Proyek ini tidak punya backend. Artinya:
- Pembayaran bersifat **manual**: pembeli membayar lewat instruksi yang tampil, lalu mengirim bukti ke WhatsApp. Ini bukan pembayaran otomatis.
- Stok dan keranjang disimpan di `localStorage` browser masing-masing pembeli, jadi stok tidak tersinkron antar perangkat.

Untuk pembayaran otomatis dan stok terpusat, tambahkan backend (misalnya Node.js/Laravel) dan payment gateway seperti Midtrans atau Xendit. Kunci rahasia gateway tidak boleh ditaruh di file JavaScript ini.
