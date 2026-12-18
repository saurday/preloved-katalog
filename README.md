# Preloved - Katalog Thrift Fashion Wanita

Katalog online interaktif untuk toko thrift **Preloved**. Pelanggan bisa mencari barang sesuai jenis dan budget, lalu memesan langsung lewat WhatsApp.

> *One piece. One owner. Grab it before it's gone.*

## Latar belakang

Admin toko sebelumnya mengirim foto barang satu per satu lewat WhatsApp. Pelanggan sulit mencari barang sesuai jenis dan budget, dan admin harus menjawab pertanyaan yang sama setiap hari ("masih ada?", "berapa?"). Karena setiap barang thrift hanya ada satu, stok 0 berarti terjual. Katalog ini dibuat untuk menyelesaikan masalah tersebut.

## Fitur

- **Pencarian** nama barang (tidak peka huruf besar/kecil).
- **Filter kategori:** Atasan, Dress, Tas, Sepatu, lengkap dengan jumlah item.
- **Filter budget** berdasarkan harga preloved: di bawah Rp100rb, Rp100rb–250rb, di atas Rp250rb.
- **Sembunyikan barang terjual** lewat checkbox.
- **Harga preloved** dengan harga baru dicoret, tampil di label (hang tag) pada foto.
- **Label stok:** "Tinggal X" untuk stok 1–3 dan "Terjual" untuk stok habis (barang terjual tetap tampil, tombolnya berubah jadi "Minta dicarikan yang mirip").
- **Tombol WhatsApp** di setiap kartu dengan pesan yang sudah terisi otomatis.
- **Tiga kondisi tampilan:** memuat (skeleton), gagal (tombol "Coba lagi"), dan hasil kosong (tombol "Lihat semua produk").
- **Responsif** untuk desktop, tablet, dan HP.
- **Aksesibilitas:** fokus keyboard terlihat, label pada input, dan menghormati `prefers-reduced-motion`.

## Teknologi

- HTML, CSS, dan JavaScript dalam satu file
- React 18.3.1 dan ReactDOM 18.3.1 (UMD lewat CDN, tanpa build tool)
- Google Fonts: Fraunces dan DM Sans
- Data produk dari [DummyJSON](https://dummyjson.com/products)

## Cara menjalankan

Tidak perlu instalasi. Cukup:

1. Unduh atau *clone* repo ini:
   ```bash
   git clone https://github.com/saurday/preloved-katalog.git
   ```
2. Buka file `index.html` di browser.

Butuh koneksi internet karena React, font, dan data produk dimuat dari CDN dan API.


## Cara order (untuk pelanggan)

1. Pilih barang lewat pencarian dan filter.
2. Klik **Pesan via WhatsApp**, chat langsung terisi.
3. Bayar lewat WhatsApp bersama admin.
4. Barang dikirim setelah pembayaran beres.

Barang yang sudah laku ditandai **Terjual** di website.

## Pembuat

Dibuat oleh Nisaur Rohmah sebagai proyek latihan front-end.
