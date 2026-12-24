# Chips Salad

Storefront statis untuk Chips Salad — camilan sehat, segar, dan renyah. Pelanggan bisa memilih chips, daging, sayur, dan saus favorit, melihat total pesanan secara langsung, lalu mengirimnya lewat WhatsApp.

## Ringkasan Proyek (5W1H)

| Aspek | Keterangan |
|---|---|
| **What (Apa)** | Storefront statis untuk Chips Salad, usaha camilan sehat berbasis chips, daging, sayur, dan saus yang memungkinkan pelanggan meracik pesanan sendiri. |
| **Why (Kenapa)** | Membantu pelanggan memilih kombinasi camilan favorit dan melihat total harga secara langsung, lalu mengirim pesanan dengan cepat lewat WhatsApp tanpa perlu aplikasi atau login. |
| **Who (Siapa)** | Ahmad Dafanda Abdullah; ditujukan untuk pelanggan Chips Salad dan calon pembeli camilan sehat. |
| **When (Kapan)** | Dibuat 14 Juli 2025 (repo tertua di akun ini), masih dipelihara hingga Desember 2026. |
| **Where (Di mana)** | Dijalankan sebagai situs statis di Vercel: https://chipsalad.vercel.app. |
| **How (Bagaimana / Mekanisme)** | Dua halaman HTML tanpa build step: `index.html` (landing: hero, promo, kategori, best seller, paket rekomendasi, FAQ, ringkasan pesanan) dan `menu.html` (katalog lengkap dengan pencarian, filter kategori/harga/favorit, pengurutan, stepper jumlah, catatan, data pemesan, ringkasan). Memakai Tailwind CSS via CDN, Google Fonts Plus Jakarta Sans, dan JavaScript vanilla. Preferensi serta keranjang disimpan di localStorage; ringkasan pesanan dikirim ke WhatsApp. |

**Link live:** https://chipsalad.vercel.app

---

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
