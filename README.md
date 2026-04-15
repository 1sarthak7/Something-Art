<div align="center">

# 🌸 ART

### *An Interactive Generative Art Experience*

<br/>

[![React](https://img.shields.io/badge/React-18.2.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![p5.js](https://img.shields.io/badge/p5.js-1.9.0-ED225D?style=for-the-badge&logo=p5dotjs&logoColor=white)](https://p5js.org/)

<br/>

> *Where code becomes a canvas, and pixels bloom into petals.*

<br/>

---

</div>

<br/>

## ✨ What Is This?

**Art** is a real-time, interactive generative art canvas built with `p5.js` and `React`. At its heart, the app renders stunningly detailed **3D peony flowers** — petal by petal — using CPU-driven 3D projection and then *re-renders* them as ASCII characters, ink dots, or pixel mosaics. You can also upload any photo and watch it get transformed into the same artistic effects in real-time.

Every second of the experience is alive: flowers grow, bloom, drift under your mouse cursor, glitch, wilt, and give way to the next — in an endless cinematic loop.

<br/>

---

## 🎮 Features at a Glance

| Feature | Description |
|---|---|
| 🌸 **Live 3D Peony Generation** | Layered, perspective-projected flowers rendered in real-time |
| 🔤 **ASCII Mode** | Each pixel remapped to `A–Z`, `0–9`, `@`, `#` characters |
| ⚫ **Dots Mode** | Brightness-mapped ink dots — like a printmaking machine |
| 🟥 **Pixel Mode** | Bold mosaic pixels — chunky and expressive |
| 🔀 **Auto Cycle (ALL)** | Modes cross-dissolve automatically with a hash-dithered transition |
| 🖱️ **Mouse Parallax** | Flower tilts and rolls in 3D space as you move the mouse |
| ⚡ **Glitch Effects** | Chromatic aberration slice glitches fire randomly or on click |
| 📷 **Photo Import** | Upload any image — watch it rendered through the same art filters |
| 🎵 **Ambient Audio** | Immersive background music with mute/unmute toggle |
| 📱 **Responsive** | Drawer/hamburger menu on mobile, side panel on desktop |

<br/>

---

## 🚀 Getting Started

### Prerequisites

Make sure you have **Node.js ≥ 18** installed.

```bash
node --version
```

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/sarthakbhopale/art.git
cd art

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

Open your browser at **[http://localhost:5173](http://localhost:5173)**

### Build for Production

```bash
npm run build
npm run preview
```

<br/>

---

## 🎨 How It Works

### The Art Pipeline

```
Raw Flower Math (3D vertices)
         │
         ▼
 p5.Graphics Buffer (680×680px)
         │
         ▼
  3D Projection + Depth Sort
         │
         ▼
  Pixel Array Read (loadPixels)
         │
         ▼
 ┌───────┴────────────────────────┐
 │  Mode 0: ASCII Character Grid  │
 │  Mode 1: Brightness-Dot Grid   │
 │  Mode 2: Pixel Mosaic Grid     │
 └───────────────────────────────┘
         │
         ▼
 Glitch Overlay (Canvas2D slice copy)
         │
         ▼
    Your Screen ✨
```

### Flower Life Cycle

Each peony goes through **4 phases**, fully animated:

```
[ growing ] → [ interactive ] → [ wilting ] → [ waiting ] → next flower ...
   ~2s              ~25s            ~5s           ~0.6s
```

- **Growing**: Stem, leaves, sepals, and petals bloom outward layer by layer
- **Interactive**: Mouse parallax active — the flower tracks your cursor in 3D space
- **Wilting**: Petals darken and droop, the flower dies gracefully
- **Waiting**: Quick glitch flash, then a new peony variety loads

<br/>

---

## 🏗️ Project Structure

```
peoniap5/
├── public/
│   └── music.mp3              # Ambient audio loop
├── src/
│   ├── components/
│   │   └── SketchCanvas.tsx   # p5.js sketch, all rendering logic (657 lines)
│   ├── App.tsx                # UI controls, audio, file upload
│   ├── index.css              # Full design system (dark, monospace, glassmorphism)
│   ├── main.tsx               # React entry point
│   └── types.ts               # FlowerElement, RenderItem, GlitchSlice, RenderMode
├── index.html                 # App shell + watermark
├── vite.config.ts
├── tsconfig.json
└── package.json
```

<br/>

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `F` | Toggle fullscreen |
| `G` | Manually trigger a glitch |
| Click anywhere | Trigger a glitch |

<br/>

---

## 🖼️ Render Modes

<table>
  <thead>
    <tr>
      <th>Mode</th>
      <th>Name</th>
      <th>How It Works</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>0</code></td>
      <td><strong>ASCII</strong></td>
      <td>Each grid cell picks a character from <code>A-Z 0-9 @#$%&amp;*</code> based on pixel brightness. Font size scales with brightness too.</td>
    </tr>
    <tr>
      <td><code>1</code></td>
      <td><strong>DOTS</strong></td>
      <td>An ellipse is drawn per cell, diameter proportional to pixel brightness — like a halftone printing press.</td>
    </tr>
    <tr>
      <td><code>2</code></td>
      <td><strong>PIXEL</strong></td>
      <td>A square is drawn per grid cell, full cell size, with the sampled color — bold pixel art mosaic.</td>
    </tr>
    <tr>
      <td><code>3</code></td>
      <td><strong>ALL</strong></td>
      <td>Auto-cycles between modes 0→1→2→0... with a hash-based dithered crossfade every 0.8 seconds.</td>
    </tr>
  </tbody>
</table>

<br/>

---

## 🛠️ Tech Stack

| Tool | Role |
|------|------|
| **React 18** | UI layer, state management, component lifecycle |
| **TypeScript** | Strict typing of render items, flower configs, glitch slices |
| **p5.js** | Canvas drawing, 3D math, animation loop (`draw()`), event handling |
| **Vite** | Dev server, hot reload, ESM build |
| **Vanilla CSS** | Glassmorphism overlays, monospace design system, mobile drawer |
| **Canvas 2D API** | Direct `drawImage` for glitch slice compositing (bypasses p5 for speed) |

<br/>

---

## 📐 Core Algorithms

### 3D Projection
Each petal vertex is run through two rotation matrices (Y then X then Z axis rotations), then projected using a **perspective focal length** formula:

```ts
const ps = focal / (focal + rz);   // Perspective scale
const screenX = worldX * ps;        // Projected X
const screenY = worldY * ps;        // Projected Y
```

### Glitch Effect
On trigger, random horizontal slices of the canvas are copied and re-drawn offset laterally, with optional chromatic aberration (additive `lighter` blend):

```ts
ctx.globalCompositeOperation = 'lighter';
ctx.drawImage(canvas, sx, sy, sw, sh, sx + offset * 1.5, sy, sw, sh);
```

### Mode Transition (Hash Dither)
Instead of a fade, modes dissolve via a spatial hash — each pixel independently switches based on its position vs. the transition progress:

```ts
const hash = ((sx * 73 + sy * 137) & 0xFF) * 0.00392;
mode = hash < modeT ? currentMode : previousMode;
```

<br/>

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. **Fork** this repository
2. **Create** a feature branch: `git checkout -b feature/my-new-effect`
3. **Commit** your changes: `git commit -m 'feat: add new render mode'`
4. **Push** to the branch: `git push origin feature/my-new-effect`
5. **Open** a Pull Request

<br/>

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

<br/>

---

<div align="center">

**Made with ❤️ by [Sarthak Bhopale](https://github.com/sarthakbhopale)**

[![GitHub](https://img.shields.io/badge/GitHub-sarthakbhopale-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sarthakbhopale)

*"Every petal is a polygon. Every pixel is a poem."*

</div>
