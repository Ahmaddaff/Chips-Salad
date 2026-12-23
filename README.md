# Chips Salad

Storefront statis untuk Chips Salad — camilan sehat, segar, dan renyah. Pelanggan bisa memilih chips, daging, sayur, dan saus favorit, melihat total pesanan secara langsung, lalu mengirimnya lewat WhatsApp.

## Halaman

- `index.html` — landing page: hero, promo, kategori, best seller, paket rekomendasi, FAQ, dan ringkasan pesanan.
- `menu.html` — halaman pemesanan: katalog lengkap, pencarian, filter kategori/harga/favorit, pengurutan, stepper jumlah, catatan, data pemesan, dan ringkasan pesanan.

## Menjalankan

Proyek ini statis, cukup buka `index.html` atau `menu.html` di browser, atau jalankan server lokal:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Teknologi

HTML5, Tailwind CSS (CDN), Google Fonts (Plus Jakarta Sans), dan JavaScript vanilla. Tidak memerlukan build step.

## Penyimpanan lokal

Preferensi dan pesanan disimpan di `localStorage` browser agar tetap ada saat halaman dimuat ulang: pilihan produk, jumlah, catatan, data pemesan, favorit, riwayat pesanan terakhir, dan produk terakhir dilihat.
