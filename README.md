# Calyx

> *Calyx — the bud that holds a flower before it blooms.*

**Calyx** is a zero-dependency, single-file interactive botanical typography studio built with HTML5 Canvas and vanilla JavaScript. Every letter you type sprouts woven tapered stems, veined foliage, and procedural real-world flowers that sway in slow rolling meadow gusts, react to your cursor with spring-damper physics, and attract autonomous butterflies.

---

## Highlights

- **Living Botanical Typography** — Type anything to grow woven stems and blooms around your letterforms. `Space` starts a fresh cluster with word-end flourishes, `Backspace` smoothly withers, and `Enter` clears the canvas.
- **6 Procedural Flower Species + Custom Bouquet** — Switch live between **Rose**, **Lotus**, **Tulip**, **Spider Lily**, **Sunflower**, and **Sakura**, each rendered in authentic real-world color palettes, or curate your own custom mix in **Bouquet** mode.
- **Slow Meadow Physics & Wildlife** — Rolling wind gusts with translucent wind ribbons, brisk cursor swipe springs, drifting pollen motes, and 4 natural butterfly varieties (*Monarch*, *Blue Morpho*, *Swallowtail*, *Pearl White*) that fly in, perch on blooms, and startle away.
- **9 Curated Themes & Liquid Glassmorphism UI** — Adaptive frosted-glass studio dock starting with *Warm Parchment*, *Petal Blush*, *Buttercup Cream*, *Ultraviolet Dusk*, *Midnight Indigo*, and more.
- **5 Display Font Moods** — Toggle live between *Editorial* (Playfair Display), *Poetic* (Cormorant Garamond), *Modern Bold* (Syne), *Calligraphy* (Pinyon Script), and *Sculpted* (Cinzel).
- **Shareable Living Bloom Links** — Copy a URL that replays and blooms your exact message, font, flower selection, and theme live for anyone who opens it.
- **Studio-Grade Exports (100% Client-Side)**
  - **PNG** (`Ctrl/Cmd + S`) — Crisp 2× retina raster snapshot
  - **SVG** (`Ctrl/Cmd + Shift + S`) — True vector paths with embedded font imports
  - **MP4 / WebM Studio** — Animated replay up to **4K UHD (`3840×2160`) @ 60 fps** with configurable **3–20s** duration

---

## Controls

| Input | Action |
| :--- | :--- |
| **Type** | Grow stems, leaves, and flowers |
| **Space** | Seal current word cluster & start a new one |
| **Backspace** | Smoothly wither the previous letter |
| **Enter** | Clear the canvas |
| **Hover / Swipe** | Lean flowers toward cursor or brush through blooms |
| **Click Canvas** | Scatter pollen & invite a butterfly |
| **Ctrl / Cmd + S** | Export 2× PNG |
| **Ctrl / Cmd + Shift + S** | Export Vector SVG |

---

## Running Locally & Deploying

Calyx requires **no build step, bundler, or packages** — everything lives in `index.html`.

```bash
git clone https://github.com/utsavsaxena2004/calyx.git
cd calyx
# Open index.html directly in any modern browser, or serve locally:
npx serve .
```

### Deploy to Vercel
1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the `calyx` repository.
3. Leave the Framework Preset as **Other** (no build command needed) and click **Deploy**.

---

## Tech Stack

- **HTML5 Canvas 2D** — Custom tapered-stroke spline renderer, 3D-tilting floral geometry, spring-damper physics, and unified Canvas/SVG drawing backend
- **Vanilla JavaScript (ES6+)** — Zero frameworks, zero build pipeline
- **MediaRecorder API** — High-bitrate client-side MP4 / WebM recording
- **Google Fonts** — Playfair Display, Cormorant Garamond, Syne, Pinyon Script, Cinzel, and DM Mono

---

## Inspiration & License

Inspired by interactive botanical typography experiments.  
Created by **[Utsav Saxena](https://github.com/utsavsaxena2004)** — released under the **MIT License**.
