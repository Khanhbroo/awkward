# 🎮 Awkward — Awwwards-Tier Kinetic Interaction & Creative Motion Showcase

<div align="center">

**An interactive gaming & meta-experience web application engineered with React 19, GSAP 3.15, Tailwind CSS v4, and Vite.**

Defying static grid systems with physics-driven 3D mouse tracking, seamless video clip-path transitions, staggered typography choreography, and ambient soundscapes.

[![GitHub Repo](https://img.shields.io/badge/GitHub-Khanhbroo%2Fawkward-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Khanhbroo/awkward)
[![React 19](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![GSAP 3](https://img.shields.io/badge/GSAP-3.15_ScrollTrigger-88CE02?style=for-the-badge&logo=greensock&logoColor=black)](https://greensock.com)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4.2-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

</div>

---

## 👁️ The Vision

**Awkward** is a digital showcase exploring the frontier of **creative frontend engineering** and **Awwwards-grade kinetic web experiences**. Inspired by cutting-edge AAA gaming websites and dynamic storytelling portals, it demonstrates how unconventional layout compositions, mathematical cursor tracking, and fluid timeline choreography can transform a web page into an immersive cinematic journey while retaining high-fidelity 60 FPS rendering performance.

---

## ⚡ Technical Highlights & Architectural Pillars

### 1. 🎬 Seamless Dynamic Video Morphing & Clip-Path Hero
- **Multi-Video Buffer Queue**: Preloads and monitors video loading states (`loadedVideos === totalVideos - 1`) before releasing the loader veil.
- **Micro-to-Macro Video Expansion**: Clicking the interactive mini-video preview triggers a GSAP timeline that expands the upcoming video with cubic bezier easing (`power1.inOut`) to replace the current hero video smoothly.
- **Scroll-Driven Mask Morphing**: Integrates GSAP `ScrollTrigger` with CSS `clip-path` polygon morphing, scaling down the video container into an organic rounded polygon as the user scrolls into the narrative section.

### 2. 🧮 3D Bento Grid with Real-Time Perspective Physics (`BentoTilt`)
- **Mathematical Cursor Vector Calculation**: Calculates mouse coordinates relative to the card's bounding rect:
  $$\text{relativeX} = \frac{\text{clientX} - \text{rect.left}}{\text{rect.width}}, \quad \text{relativeY} = \frac{\text{clientY} - \text{rect.top}}{\text{rect.height}}$$
- **Dynamic 3D Transformation**: Continuously projects the calculated vector into 3D rotational perspective:
  $$\text{perspective}(700\text{px}) \;\; \text{rotateX}(\text{tiltX}^\circ) \;\; \text{rotateY}(\text{tiltY}^\circ) \;\; \text{scale3d}(0.95, 0.95, 0.95)$$
- **Spring Reset & Deceleration**: Gracefully returns cards to rest state upon `mouseLeave` without visual snapping or thread blocking.

### 3. 📜 Staggered 3D Typography Matrix (`AnimatedTitle`)
- **Per-Word DOM Serialization**: Splits strings across `<br />` breaks and space delimiters into isolated `.animated-word` elements.
- **3D Spatial Rotation**: Words start in a tilted, translated state (`transform: translate3d(0, 0, 0) rotateY(0deg) rotateX(0deg)`) and sequentially snap into alignment using GSAP timelines staggered by `0.02s`.
- **GSAP Context Garbage Collection**: Wrapped in `gsap.context()` with an explicit `ctx.revert()` lifecycle cleanup to eliminate memory leaks across React component unmount cycles.

### 4. 🧭 Directional Floating Navigation & Ambient Sound Bar
- **Scroll-Direction Awareness**: Employs `useWindowScroll` to calculate instantaneous scroll differentials ($\Delta Y = Y_{\text{current}} - Y_{\text{last}}$), auto-hiding navigation on downscroll and gracefully reappearing on upscroll.
- **Glassmorphism Floating Pill**: Injects dynamic backdrop-filter blur and subtle border lighting when detached from document origin.
- **Web Audio Indicator Visualizer**: Live audio status toggling with animated CSS bar equalization and persistent soundscape playback.

### 5. 🪐 Multiversal 3D Story Portal
- Center-relative cursor offset tracking generating proportional 3D rotations up to $\pm 20^\circ$ across both X and Y axes with GSAP smooth interpolation.

---

## 🛠️ Tech Stack & Ecosystem

| Layer | Technologies | Role in System |
| :--- | :--- | :--- |
| **Framework & Runtime** | React 19, Vite 8, ESNext | Lightning-fast HMR and bleeding-edge React concurrency |
| **Motion & Physics** | GSAP 3.15, `@gsap/react`, ScrollTrigger | Timeline choreography, scroll scrubbing, and cursor physics |
| **Styling & Design System** | Tailwind CSS v4, `@tailwindcss/vite` | Modern zero-runtime CSS engine with custom utility layers |
| **Interaction Primitives** | Lucide React, `react-use` | SVG iconography and window scroll state listeners |
| **Audio & Media** | HTML5 Video, Web Audio API | Ambient soundscape playback and multi-video streaming |

---

## 🏗️ Codebase Architecture

```text
awkward/
├── public/
│   ├── audio/             # Soundscapes and UI feedback effects
│   ├── img/               # Textures, masks, and graphic assets
│   └── videos/            # Multi-angle hero and feature video reels
├── src/
│   ├── components/
│   │   ├── About.jsx          # Clip-path scroll transition & narrative intro
│   │   ├── AnimatedTitle.jsx  # Reusable 3D staggered typography engine
│   │   ├── Button.jsx         # Micro-animated CTA button with magnetic hover
│   │   ├── Contact.jsx        # Layered cinematic contact card
│   │   ├── Features.jsx       # Bento Grid with interactive BentoTilt 3D physics
│   │   ├── Footer.jsx         # Minimalist legal and social hub
│   │   ├── Hero.jsx           # Dynamic video switcher and polygon clip-path
│   │   ├── Navbar.jsx         # Scroll-aware floating glass nav & audio indicator
│   │   ├── RoundedCorner.jsx  # Custom SVG corner masking components
│   │   ├── Story.jsx          # 3D interactive story viewport
│   │   └── index.js           # Central barrel export
│   ├── App.jsx            # Top-level viewport container & smooth scroll setup
│   ├── index.css          # Tailwind CSS v4 directives & custom fonts
│   └── main.jsx           # React 19 root bootstrap
├── eslint.config.js       # Modern ESLint 9 configuration
├── index.html             # Document shell & display font declarations
├── package.json           # Project manifest & build scripts
└── vite.config.js         # Vite 8 + Tailwind v4 plugin configuration
```

---

## ⚙️ Performance & Rendering Optimization Strategies

- **Hardware Acceleration**: Heavy transforms enforce `transform: translate3d(0,0,0)` and `will-change: transform` to promote animated layers to dedicated GPU compositor layers.
- **Zero Memory Leaks**: All GSAP timelines and ScrollTriggers are tied to component life-cycles through `gsap.context()`, guaranteeing that unmounted DOM nodes are fully cleaned up.
- **Event Debouncing & Throttling**: High-frequency cursor tracking algorithms calculate transforms on the fly without triggering continuous React DOM re-renders.
- **Vite 8 & Tailwind v4 Architecture**: Employs the native `@tailwindcss/vite` plugin for instantaneous sub-millisecond compilation and minimal CSS bundle output.

---

## 🚀 Quickstart & Development

### Prerequisites
- **Node.js** >= 18.0.0
- **npm** >= 9.0.0

### Setup
```bash
# 1. Clone the repository
git clone https://github.com/Khanhbroo/awkward.git

# 2. Enter directory
cd awkward

# 3. Install dependencies
npm install

# 4. Start Vite development server
npm run dev
```

Navigate to `http://localhost:5173` in your browser.

### Production Build
```bash
# Compile and optimize production assets
npm run build

# Preview production build locally
npm run preview
```

---

## 👨‍💻 Author & Engineering Profile

**Nguyen Quoc Khanh (KhanhBro)**  
*Senior Full-Stack Software Engineer & Creative UI Architect*  
- **GitHub**: [@Khanhbroo](https://github.com/Khanhbroo)  
- **Portfolio**: [Interactive macOS Web OS](https://macos-portfolio-khanhbroo.vercel.app)  
- **Email**: [khanhmathias532211@gmail.com](mailto:khanhmathias532211@gmail.com)  

---

## 📄 License

This project is licensed under the **MIT License** — feel free to explore, learn from, and adapt the techniques demonstrated here.
