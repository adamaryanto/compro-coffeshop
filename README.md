# AURA ROASTERY

> Company profile website for a specialty coffee roastery — with an interactive 3D scroll experience, dynamic menu, and tasting-room reservation system.

![Live](https://img.shields.io/badge/demo-online-brightgreen) ![Stack](https://img.shields.io/badge/stack-React%20%7C%20Tailwind%20%7C%20Three.js-blue)

## ✨ Fitur

- **3D Interactive Hero** — model kopi & cangkir (Three.js) yang beranimasi saat scroll
- **Dynamic Menu** — katalog kopi spesialti dengan filter kategori (espresso, manual, cold, bakery)
- **Halaman Detail** — spesifikasi cupping, profil rasa, & panduan seduh V60 per varian
- **Reservation System** — form reservasi meja & cupping session dengan modal konfirmasi
- **Responsive** — optimal di desktop maupun mobile

## 🛠 Tech Stack

React · Tailwind CSS · Vite · Three.js · Vanilla JS (interactions)

## 🌐 Live Demo

https://compro-coffee.adamariyanto.my.id

## 🚀 Cara Menjalankan (lokal)

Proyek ini berupa static site (butuh server statis karena pakai ES modules):

```bash
npx serve .
# atau
python -m http.server 8080
```

Lalu buka `http://localhost:8080`.

## 📁 Struktur

```
.
├── index.html              # Halaman utama (hero, story, menu, roasting, visit)
├── detail.html             # Halaman detail profil rasa kopi
├── uiInteracts-C0i7EWOQ.css
└── assets/                 # JS bundle, CSS, & model 3D (.glb)
```

---

© 2026 AURA ROASTERY
