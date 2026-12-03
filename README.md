<div align="center">

# Calyx

*the bud that holds a flower before it blooms*

**A zero-dependency, single-file interactive botanical typography studio built with HTML5 Canvas and vanilla JavaScript.**

[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-vercel-black?logo=vercel)](https://calyx-one-umber.vercel.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-F3EEE4?style=for-the-badge)](./LICENSE)

</div>

---

## Studio Interface

<div align="center">
  <img src="./calynx-interface.png" alt="Calyx Studio Interface with Bouquet Picker and Liquid Glassmorphism Dock" width="100%" />
</div>

> **Adaptive Liquid Glassmorphism** — Full-viewport live canvas with the floating Bouquet Picker, 6 natural flower species, 9 curated themes, 5 display font moods, live view counter, rotating quotes, and a hidden Secret Vault.

---

## In Motion

<!--
  GITHUB VIDEO TIP:
  GitHub blocks local <video src="./..."> tags from rendering inline.
  When editing this README on GitHub.com, delete the line below and
  drag-and-drop `calyx-watch-words-take-root-4k-60fps.mp4` right here —
  GitHub will automatically turn it into a native inline video player!
-->

https://github.com/utsavsaxena2004/calyx/raw/main/calyx-watch-words-take-root-4k-60fps.mp4

> *"watch words take root"* — Every keystroke sprouts woven tapered stems, veined leaves, and blooming flowers while slow meadow gusts sweep across the canvas and natural butterflies fly in to perch. Captured directly with Calyx's built-in **4K · 60 fps MP4 Recording Studio**.

---

## Gallery

All artworks below were typed and exported directly inside **Calyx**:

| Petal Blush · Editorial (`beyond love`) | Buttercup Cream · Modern Bold (`golden hour`) |
| :---: | :---: |
| <img src="./calyx-beyond-love.png" alt="Calyx artwork: beyond love in Petal Blush theme" width="100%" /> | <img src="./calyx-golden-hour.png" alt="Calyx artwork: golden hour in Buttercup Cream theme" width="100%" /> |
| *Crimson Roses & Sakura weaving through Playfair Display Bold with a subtle passing wind ribbon.* | *Sunflowers & Tulips blooming around Syne Bold with deep forest-green foliage.* |

<div align="center">
  <img src="./calyx-midnight.png" alt="Calyx artwork: MIDNIGHT in Ultraviolet Dusk theme" width="88%" />
  <br />
  <sub><b>Ultraviolet Dusk · Sculpted Serif (<code>MIDNIGHT</code>)</b> — Lotus & Spider Lilies glowing in neon violet and teal foliage.</sub>
</div>

---

## Features

* **Living Botanical Typography** — Every letter sprouts procedural tapered stems that weave behind and in front of glyph contours. `Space` seals a word with closing flourishes so the next word grows a fresh cluster; `Backspace` smoothly withers; `Enter` clears.
* **6 Procedural Flower Species + Custom Bouquet** — Switch live between **Rose**, **Lotus**, **Tulip**, **Spider Lily**, **Sunflower**, and **Sakura**, each rendered in authentic real-world color palettes, or hand-pick your exact floral mix using the floating **Bouquet Picker** (`Natural Colors` or `Theme Palette`).
* **Slow Meadow Physics & Wildlife** — Rolling wind gusts with translucent wind ribbons, cursor hover tilt & brisk-swipe spring-damper physics, drifting pollen motes, and 4 autonomous butterfly varieties (*Monarch*, *Blue Morpho*, *Swallowtail*, *Pearl White*) that fly in, perch on blooms, and startle away.
* **9 Curated Themes** — *Warm Parchment*, *Petal Blush*, *Buttercup Cream*, *Ultraviolet Dusk*, *Midnight Indigo*, *Botanical Sage*, *Noir Cobalt*, *Vermilion Pop*, and *Ink Monochrome* — paired with an adaptive liquid glassmorphism dock.
* **5 Display Font Moods** — Switch seamlessly between *Editorial* (`Playfair Display`), *Poetic* (`Cormorant Garamond Italic`), *Modern Bold* (`Syne`), *Calligraphy* (`Pinyon Script`), and *Sculpted* (`Cinzel`).
* **3-Phase Auto-Typing Intro & Shareable Living Bloom Links** — Opens with a generative `bloom` → `love` intro (instantly interruptible by any key) and lets you share URLs that replay and bloom your exact phrase, font, bouquet, and theme live for anyone who opens the link.
* **100% Client-Side Studio Exports**
  * **2× PNG** (`Ctrl/Cmd + S`) — Crisp retina snapshot
  * **Vector SVG** (`Ctrl/Cmd + Shift + S`) — Clean scalable paths with embedded Google Font imports
  * **MP4 / WebM Recording Studio** — Record animated replays in **1080p HD**, **2K QHD**, or **4K UHD (`3840 × 2160`)** at **30 / 60 fps** with custom **3–20s** duration
* **Interactive Extras** — Hybrid global/local **Total Views** counter, rotating inspiration quotes, creator profile dedication drawer, and a spoiler-free **Secret Vault** easter egg.

---

## Controls

| Input | Action |
| :--- | :--- |
| **Type** | Grow stems, veined leaves, and flowers |
| **Space** | Finish current word cluster & start a new one |
| **Backspace** | Smoothly wither the previous letter |
| **Enter** | Clear the canvas |
| **Hover / Swipe** | Tilt flowers toward cursor or brush through blooms |
| **Click Canvas** | Scatter pollen motes & invite a butterfly |
| **Ctrl / Cmd + S** | Export 2× PNG |
| **Ctrl / Cmd + Shift + S** | Export Vector SVG |

---

## Running Locally & Deploying

Calyx requires **no build step, bundler, or npm install** — the entire studio runs from a single HTML file.

```bash
git clone https://github.com/utsavsaxena2004/calyx.git
cd calyx

# Open index.html (or calyx.html) directly in your browser, or run a quick local server:
npx serve .
```

---

## Tech Stack

* **HTML5 Canvas 2D** — Tapered spline strokes, 3D-tilting procedural flower geometry, low-pass wind inertia, and spring-damper cursor physics
* **Unified Canvas / SVG Engine** — Single drawing pipeline powering live rendering, 2× PNG snapshots, vector SVG output, and video recording
* **Vanilla JavaScript (ES6+)** — Zero frameworks, zero external runtime libraries
* **MediaRecorder API** — High-bitrate client-side MP4 / WebM video capture up to 4K 60 fps
* **Google Fonts** — Playfair Display, Cormorant Garamond, Syne, Pinyon Script, Cinzel, and DM Mono

---

## Author & License

Created by **Utsav Saxena** — inspired by interactive botanical typography experiments.

[![Gmail](https://img.shields.io/badge/Gmail-utsavsaxena2004%40gmail.com-111111?style=flat-square&logo=gmail&logoColor=white)](mailto:utsavsaxena2004@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-utsavsaxena2004-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/utsavsaxena2004/)
[![GitHub](https://img.shields.io/badge/GitHub-utsavsaxena2004-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/utsavsaxena2004)
[![LeetCode](https://img.shields.io/badge/LeetCode-utsavsaxena2004-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/u/utsavsaxena2004/)

Released under the [MIT License](./LICENSE).
