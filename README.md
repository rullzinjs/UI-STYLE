<div align="center">

# 🎨 Tiga Bahasa UI

### Material You × Liquid Glass × Modern UI

**Satu komponen. Satu struktur HTML. Tiga kepribadian yang sama sekali berbeda.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![No Build](https://img.shields.io/badge/Build_Step-None-1f9d63?style=for-the-badge)
![Responsive](https://img.shields.io/badge/Mobile-Responsive-6750A4?style=for-the-badge)

[Fitur](#-fitur) · [Perbandingan](#-head-to-head) · [Pilih Gaya](#-pilih-yang-mana) · [CSS](#-resep-css) · [Menjalankan](#-menjalankan)

</div>

---

## 💡 Tentang

Playground interaktif untuk membandingkan tiga pendekatan UI secara **apple-to-apple**. Konten komponennya identik, sehingga perbedaan yang terlihat murni berasal dari **warna, bentuk, kedalaman, dan material**.

| Gaya | Filosofi | Signature |
|:--|:--|:--|
| 🟣 **Material You** | Personal dan ekspresif | Palet turunan dari satu seed color, pill button |
| 🔵 **Liquid Glass** | Kedalaman dan cahaya | Translusen, blur, specular highlight |
| ⚫ **Modern UI** | Fungsi lebih dulu | Netral, border tipis, spacing disiplin |

## ✨ Fitur

- 🔀 **Live style switcher** untuk berpindah gaya secara instan
- 🌈 **Seed color slider** pada Material You
- 🧊 **Blur dan opacity slider** pada Liquid Glass
- 📊 **Tabel perbandingan** lengkap dengan score bar
- 📋 **Copy CSS** yang mengikuti tab aktif
- 🌗 **Light/dark mode** mengikuti preferensi sistem
- ♿ Keyboard focus yang jelas, semantic switch, dan dukungan `prefers-reduced-motion`
- 📱 Layout responsif dari ponsel hingga desktop

## ⚔️ Head-to-Head

| Kriteria | Material You | Liquid Glass | Modern UI |
|:--|:--:|:--:|:--:|
| Keterbacaan | ★★★★☆ | ★★☆☆☆ | ★★★★★ |
| Performa render | ★★★★☆ | ★★☆☆☆ | ★★★★★ |
| Karakter brand | ★★★★☆ | ★★★★★ | ★★☆☆☆ |
| Kemudahan implementasi | ★★★☆☆ | ★★☆☆☆ | ★★★★★ |

> [!NOTE]
> Skor merupakan penilaian praktis untuk implementasi web, bukan hasil benchmark.

## 🧭 Pilih yang Mana?

```mermaid
flowchart TD
    A[Mulai] --> B{Data padat?<br/>Tabel, dashboard, admin}
    B -- Ya --> C[Modern UI]
    B -- Tidak --> D{Kontrol mengambang<br/>di atas media?}
    D -- Ya --> E[Liquid Glass]
    D -- Tidak --> F{Butuh personalisasi<br/>warna?}
    F -- Ya --> G[Material You]
    F -- Tidak --> C
```

## 🧪 Resep CSS

<details>
<summary><b>🟣 Material You</b></summary>

```css
.card {
  --seed: 265;
  background: hsl(var(--seed) 60% 97%);
  color: hsl(var(--seed) 40% 14%);
  border-radius: 28px;
  padding: 24px;
}
```

</details>

<details>
<summary><b>🔵 Liquid Glass</b></summary>

```css
.glass {
  background: rgb(255 255 255 / 0.16);
  -webkit-backdrop-filter: blur(14px) saturate(180%);
  backdrop-filter: blur(14px) saturate(180%);
  border: 1px solid rgb(255 255 255 / 0.4);
  border-radius: 34px;
  box-shadow: inset 0 1px 1px rgb(255 255 255 / 0.8),
              0 20px 45px rgb(0 0 0 / 0.3);
}

@media (prefers-reduced-transparency: reduce) {
  .glass {
    background: #14203c;
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
  }
}
```

</details>

<details>
<summary><b>⚫ Modern UI</b></summary>

```css
.card {
  background: #fff;
  color: #141a2a;
  border: 1px solid #cbd2df;
  border-radius: 10px;
  padding: 24px;
}
```

</details>

## 🚀 Menjalankan

Tidak perlu `npm install`. Buka `ui-style-comparison.html` langsung di browser.

**Deploy ke GitHub Pages:**

1. Rename `ui-style-comparison.html` menjadi `index.html`, lalu upload ke repository.
2. Buka **Settings → Pages**.
3. Pilih **Deploy from a branch**, lalu branch `main` dan folder `/ (root)`.

```text
.
├── index.html   # Markup, styles, and logic
└── README.md
```

## ⚠️ Batasan

- Efek Liquid Glass adalah **pendekatan CSS**; refraction asli milik Apple tidak direplikasi penuh.
- Material You di sini memakai **HSL** agar ringan, bukan color space **HCT** resmi dari Google.
- "Modern UI" berarti gaya minimal ala SaaS, **bukan** Microsoft Metro.
- Font dimuat dari Google Fonts, dengan fallback ke font sistem saat offline.

---

<div align="center">

**Suka project ini? Beri ⭐ pada repository-nya.**

</div>
