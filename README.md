<p align="center">
  <img src="assets/readme/hero.svg" alt="E-Portfolio — The Kintsugi Odyssey (Aswin K J)" width="100%" />
</p>

<p align="center">
  <strong>Interactive Next.js 16 &amp; Three.js developer portfolio built around a Kintsugi obsidian-and-gold design system.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <a href="https://aswinkj.vercel.app/"><img src="https://img.shields.io/badge/Live-aswinkj.vercel.app-C5A059" alt="Live Portfolio" /></a>
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/E-Portfolio" alt="Last Commit" />
</p>

---

## Overview

**E-Portfolio** (*The Kintsugi Odyssey*) is my personal engineering portfolio built with **Next.js 16**, **React 19**, **TypeScript**, and **Tailwind CSS v4**. It pairs a deep obsidian (`#040814`) and gold Kintsugi (`#C5A059`) aesthetic with animated SVG crack paths, an HTML5 Canvas Matrix rain backdrop, custom glassmorphic cards, and Three.js / Framer Motion interactions.

> **Live Site:** [aswinkj.vercel.app](https://aswinkj.vercel.app/) · **Resume:** [Aswin_Resume.pdf](public/Aswin_Resume.pdf)

## Features

- **Kintsugi SVG System**: `KintsugiBackground` and `KintsugiLine` animate liquid-gold SVG seams on scroll.
- **Algorithmic Matrix Canvas**: Hardware-accelerated HTML5 Canvas (`MatrixRain.tsx`) that dissolves smoothly as you scroll.
- **Glassmorphic UI & Cursor Aura**: Reusable `GlassCard`, `BrokenContainer`, `CursorLight`, and floating `Navbar` powered by Framer Motion.
- **Direct Resume & Project Showcase**: In-browser PDF resume access and detailed cards for featured AI/ML and full-stack systems.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript 5 |
| Styling | Tailwind CSS v4, custom obsidian & gold tokens |
| Motion & 3D | Framer Motion 12, Three.js (`@react-three/fiber`, `@react-three/drei`), Anime.js |
| Icons & Linting | Lucide React, ESLint 9 |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/E-Portfolio.git
cd E-Portfolio
npm install
npm run dev
```

Open `http://localhost:3000` in your browser. To create a production build:

```bash
npm run build
```

## Project Structure

```text
├── app/                 # Next.js App Router layout, global styles & main page
├── assets/readme/       # README hero SVG
├── components/          # KintsugiBackground, MatrixRain, GlassCard, Navbar, HeroSummary
├── legacy_v1/           # Earlier static HTML/CSS/JS portfolio iteration
├── public/              # Static assets & Aswin_Resume.pdf
└── package.json         # Dependencies and scripts
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006) · [LinkedIn](https://www.linkedin.com/in/aswinkj2006/)
