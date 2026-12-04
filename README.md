# ZENRIXA — Interactive 3D Scroll Portfolio & AI Web Guide

An interactive 3D scroll-driven portfolio web application (**ZENRIXA**) built with **React 18**, **TypeScript**, **Vite**, and **Tailwind CSS**, paired with a comprehensive step-by-step guide ([`PANDUAN_PEMBUATAN_WEBSITE_3D_AI.md`](./PANDUAN_PEMBUATAN_WEBSITE_3D_AI.md)) on building AI-assisted 3D websites from scratch.

---

## ✨ Features

- **150-Frame Scroll-Driven Canvas Hero (`CanvasScrollHero`):** Sticky HTML5 `<canvas>` that smoothly scrubs through 150 pre-rendered 3D frames as the user scrolls, complete with an internal UI overlay (`HeroOverlay`).
- **Dual-Mode Editorial Theme (`dark` / `light`):** Smooth theme switching across `#08080a` dark cosmic mode and `#e5e5ea` editorial light mode with `Plus Jakarta Sans` & `Space Grotesk` typography.
- **Infinite Dual-Row Logo Marquee (`InfiniteMarquee`):** Seamless opposite-direction logo carousel.
- **Modern Bento Grid (`BentoGrid`):** Asymmetric card layout with glassmorphism and subtle accent highlights.
- **AI-Assisted 3D Web Guide:** Full Indonesian documentation in [`PANDUAN_PEMBUATAN_WEBSITE_3D_AI.md`](./PANDUAN_PEMBUATAN_WEBSITE_3D_AI.md) covering AI asset generation, FFmpeg frame extraction, smooth canvas lerp, and troubleshooting.

---

## 🛠️ Tech Stack

- **Framework:** React 18 + TypeScript
- **Bundler:** Vite 5
- **Styling:** Tailwind CSS 3 (`clsx`, `tailwind-merge`)
- **Icons:** `lucide-react`

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and `npm`

### Installation & Local Development

```bash
git clone https://github.com/Axlytic/web-portfolio.git
cd web-portfolio
npm install
npm run dev
```

### Build for Production

```bash
npm run build
npm run preview
```

---

## 📁 Project Structure

```text
├── public/                              # Static assets & 3D frame sequences
├── src/
│   ├── components/
│   │   ├── BentoGrid.tsx                # Asymmetric bento feature grid
│   │   ├── CanvasScrollHero.tsx         # Sticky 150-frame scroll canvas
│   │   ├── Footer.tsx                   # Site footer
│   │   ├── HeroOverlay.tsx              # Hero typography & CTA overlay
│   │   ├── InfiniteMarquee.tsx          # Dual-row infinite logo marquee
│   │   └── Navbar.tsx                   # Fixed navigation bar & theme toggle
│   ├── App.tsx                          # Root layout & dark/light theme state
│   ├── index.css                        # Global & Tailwind styles
│   └── main.tsx                         # App entry point
├── PANDUAN_PEMBUATAN_WEBSITE_3D_AI.md   # Complete AI 3D web building guide (ID)
├── index.html
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/Axlytic/web-portfolio/issues) or open a pull request.
