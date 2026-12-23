# Struktur Repository

```text
Chips-Salad/
├── index.html          Landing page (hero, promo, kategori, best seller, FAQ)
├── menu.html           Halaman pemesanan & ringkasan pesanan
├── README.md           Gambaran umum & cara menjalankan
├── docs/
│   ├── FITUR.md        Daftar fitur & pintasan keyboard
│   └── STRUKTUR.md     Peta file repository
├── .gitignore          Pengecualian file sistem & editor
└── *.jpg               Aset foto produk & logo
```

## Aset Gambar

| File | Produk |
|---|---|
| `Logo.jpg` | Logo Chips Salad |
| `lays.jpg`, `chitato.jpg`, `piatos.jpg`, `qtela.jpg`, `taro.jpg`, `potabee.jpg` | Chips |
| `beef.jpg`, `chicken.jpg`, `tuna.jpg` | Daging |
| `lettuce.jpg`, `kale.jpg`, `spinach.jpg`, `tomato.jpg` | Sayur |
| `mentai.jpg`, `hot.jpg` | Saus |

## Konvensi

- Bahasa antarmuka: Bahasa Indonesia.
- Warna utama: hijau (`#15803d`) dengan aksen segar.
- Font: Plus Jakarta Sans.
- Semua state pemesanan disimpan di `localStorage` dengan awalan `chips-salad-`.
