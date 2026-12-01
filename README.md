<div align="center">

<img src="favicon.svg" width="72" alt="Icon MarketPlace logo" />

# Icon MarketPlace

**A free icon marketplace for developers and designers.** Search, customize, edit and download 567 SVG icons, or use them in code like an icon font.

### [▶ Live demo](https://aarthykumar29.github.io/icon-marketplace/)

![React](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646cff?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-f7df1e?logo=javascript&logoColor=black)
![SVG](https://img.shields.io/badge/SVG-icons-ff9a00?logo=svg&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-mobile%20%2B%20desktop-6d4aff)

</div>

---

![Home page](screenshots/home.png)

## ✨ Features

- **567 icons in 4 packs** across 16 categories (Coding, Interface, Charts, Travel, Health, Design and more), in **outline**, **solid** and **multicolour** styles
- **Smart search**: ranked results, a style dropdown and trending searches
- **Filter sidebar**: filter by style, pack and category with live counts; sort, resize icons, and remove filters as chips
- **Icon pages**: download SVG or PNG (16–1024px), copy code as HTML, SVG, React component, SVG sprite or CSS, plus related icons and more from the same pack
- **Icon editor for every icon**:
  - recolour, or change each colour in multicolour icons
  - stroke width
  - background shape (circle / rounded / square) with colour and padding
  - rotate and flip
  - export the result as SVG or PNG
- **Icon kit for developers**: one stylesheet, then `<i class="r3 r3-rocket"></i>`. It works like an icon font, with size helpers (`r3-2x`) and animation (`r3-spin`).
- **Icon import pipeline**: a Node script turns folders of SVG files into the library and checks them for unsafe content
- **Light & dark mode**, fully responsive, and keyboard friendly (`/` focuses search)
- Ships as **one self-contained HTML file**: no backend needed, works offline

## 📸 Screenshots

| Search & filters | Pack view |
| --- | --- |
| ![Search results](screenshots/search.png) | ![Multicolour pack](screenshots/pack.png) |

| Icon page | Icon editor |
| --- | --- |
| ![Icon page](screenshots/icon-page.png) | ![Icon editor](screenshots/editor.png) |

<p align="center"><img src="screenshots/mobile.png" width="300" alt="Mobile view" /></p>

## 🛠 Tech stack

| Area | Details |
| --- | --- |
| Frontend | React 18 (hooks), hash-based routing |
| Build | Vite 5, single-file production build |
| Icons | Hand-drawn SVG on a 24×24 grid, plus SVG packs imported by a custom Node.js script |
| Exports | SVG, PNG (canvas rendering), React components, SVG sprite, CSS mask-image icon kit |
| Styling | Plain CSS with design tokens, light/dark themes, responsive grid layouts |

## 👩‍💻 About

Designed and built by **[Aarthy Kumar](https://github.com/AarthyKumar29)**.

> The source code for this project is private. This repository contains the documentation, screenshots and the compiled live demo.
> If you'd like to know more about how it was built, feel free to reach out.
