# Vixel

Audio-reactive 3D vector field visualization. Real-time frequency analysis drives particle motion at 60 FPS.

Part of [Millimeter Labs](https://labs.40millimeter.com/products/vixel).

**Tech:** Three.js + Web Audio API | **Performance:** 60 FPS @ 1600 particles

**Live demo:** https://mm-labs-engineering.github.io/Vixel/

---

## Quick Start

```bash
git clone git@github.com-mm-labs:mm-labs-engineering/Vixel.git
cd Vixel
npm install
npm run dev
```

Open http://localhost:3000. Drop audio or video, or use the microphone.

---

## Controls

**Keyboard:** `Space` play/pause | `←→` seek | `↑↓` trails | `Q/E` oscillation | `R` reset cam | `F` fullscreen  
**Mouse:** Left drag rotate | Right drag pan | Scroll zoom  
**Recording:** Click Record → Stop → Download WebM  
**Microphone:** Start button → Settings for device/gain/compressor

---

## Dev Docs

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** - Pipeline, modules, data flow
- **[CHANGELOG.md](./CHANGELOG.md)** - Version history
- **[DEPLOYMENT.md](./DEPLOYMENT.md)** - GitHub Pages setup
- **[NEXT_STEPS.md](./NEXT_STEPS.md)** - Roadmap and improvements

---

**License:** MIT
