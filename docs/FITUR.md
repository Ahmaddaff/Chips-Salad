# Fitur Pemesanan

Daftar fitur yang tersedia di `menu.html` dan `index.html`.

## Katalog & Penemuan

- **Pencarian produk** — cocokkan nama chips, daging, sayur, atau saus; kata yang cocok disorot dengan `<mark>`.
- **Filter kategori** — tab kategori dengan navigasi panah, Home/End, dan roving tabindex.
- **Filter rentang harga** — menyatu dengan pencarian dan kategori.
- **Filter favorit** — tombol hati di tiap kartu produk, tersimpan di `localStorage`.
- **Urutan produk** — urutan toko, harga termurah/termahal, atau nama A–Z.
- **Acak kombinasi** — susun kombinasi pesanan secara acak.
- **Isi satu tiap kategori** — isi cepat satu produk per kategori.
- **Terakhir dilihat** — strip produk yang baru dipilih, bisa diklik ulang.

## Pesanan

- **Stepper jumlah** — atur jumlah per produk dan per kategori.
- **Hapus per kategori** — tombol hapus untuk mengosongkan satu kategori.
- **Catatan pesanan** — tersimpan otomatis dan ikut masuk ke pesan WhatsApp.
- **Data pemesan** — nama dan nomor WhatsApp, tersimpan di `localStorage`.
- **Kirim / Ambil** — pilihan metode dengan catatan ongkir yang menyesuaikan.
- **Progress gratis ongkir** — indikator menuju ambang gratis ongkir.
- **Paket rekomendasi** — pilih paket sekaligus, otomatis menandai produk.
- **Ringkasan cetak** — cetak ringkasan pesanan lewat `cetakRingkasan()`.
- **Konfirmasi WhatsApp** — susun pesan terformat dan buka WhatsApp.
- **Salin / Bagikan** — salin teks pesanan atau bagikan via Web Share dengan fallback salin.
- **Riwayat pesanan** — 5 pesanan terakhir dengan tombol pesan ulang.

## Pintasan Keyboard

| Tombol | Fungsi |
|---|---|
| `/` | Fokus kolom pencarian |
| `c` | Toggle filter favorit |
| `r` | Reset pilihan & filter |
| `?` | Buka panel panduan pintasan |
| `Escape` | Hapus pencarian / tutup panel |
| `←` `→` `Home` `End` | Navigasi tab kategori |
