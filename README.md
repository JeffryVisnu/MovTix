# 🎬 MovTix

Aplikasi web pemesanan tiket bioskop berbasis **React**. Pengguna dapat melihat daftar film, memilih bioskop dan jadwal, memilih kursi, melakukan pembayaran, dan melihat tiket yang sudah dibeli.

Repo ini adalah **frontend**. Backend REST API-nya ada di [tubes-pbo](https://github.com/JeffryVisnu/tubes-pbo) (Spring Boot).

## ✨ Fitur

- Halaman utama dengan *hero slider* dan daftar film
- Detail film beserta pilihan bioskop dan jadwal tayang
- Pemilihan kursi interaktif (denah kursi studio)
- Halaman pembayaran dan ringkasan pesanan
- Halaman **Lihat Tiket** untuk melihat tiket yang sudah dibeli

## 🛠️ Teknologi

- React 19 (Create React App)
- React Router 7
- Axios
- Swiper

## 🚀 Menjalankan Secara Lokal

1. Jalankan backend [tubes-pbo](https://github.com/JeffryVisnu/tubes-pbo) terlebih dahulu di `http://localhost:8080`.
2. Jalankan frontend:

```bash
git clone https://github.com/JeffryVisnu/MovTix.git
cd MovTix
npm install
npm start
```

Aplikasi akan terbuka di `http://localhost:3000`.

## 🗺️ Halaman

| Path | Halaman |
|---|---|
| `/` | Beranda & daftar film |
| `/movie/:id` | Detail film |
| `/movie/:id/selectSeat` | Pilih kursi |
| `/movie/:id/payment` | Pembayaran |
| `/movie/:id/orderSummary` | Ringkasan pesanan |
| `/lihattiket` | Tiket saya |
