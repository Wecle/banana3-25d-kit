<div align="center">

# banana3-25d-kit

**Turn a single flat image or text prompt into a 2.5D HTML preview, webpage Hero banner, live wallpaper, or seamless-loop GIF/MP4.**

**English** | [简体中文](README.zh-CN.md)

<br />

<img src="assets/showcase/demo_parallax.gif" alt="2.5D Parallax Loop Preview" width="760" />

</div>

---

## Features

| Capability | Description |
| :--- | :--- |
| **Image or Text Input** | Split an existing image into 3–5 transparent depth layers, or generate a balanced key visual from text and decompose it automatically. |
| **Interactive 2.5D Preview** | Self-contained single-file HTML preserving original artwork pixels, with calm motion defaults, live trajectory/amplitude/speed controls, 3D exploded layer view, and checkerboard layer QA. |
| **Webpage Hero Banner** | Full-screen responsive landing Hero with pointer & scroll parallax, readability shading, and optional 3D headline layering behind foreground subjects. |
| **Live Wallpapers** | Interactive desktop wallpapers ready for Wallpaper Engine, Lively Wallpaper, and Plash with live motion sliders, plus smooth 60fps looping MP4 exports (`1920x1080` desktop / `1080x1920` mobile). |
| **One-Click Browser Export** | Export looping video (MP4/WebM), seamless GIF, Wallpaper Engine packages, or an all-in-one ZIP archive directly from the preview page with your tuned motion settings. |

---

## Showcase

### Native RGBA Layer Decomposition

![Native RGBA Layer Breakdown](assets/showcase/showcase_layers.png)

### Interactive 3D Layer Stack & Webpage Hero

| 3D Exploded Layer Preview | Webpage Hero with Layered Typography |
| :---: | :---: |
| ![3D Exploded Layer Stack](assets/showcase/showcase_3d_stack.png) | ![2.5D Webpage Hero Banner](assets/showcase/showcase_hero.png) |

---

## Quick Start

### Requirements

- **Agent**: [Google Antigravity](https://antigravity.google/) with built-in Nano Banana 3
- **Node.js 18+**: Powers the included layer verification and media export helpers
- **FFmpeg** *(optional)*: Enables CLI 60fps MP4 wallpapers and palette-optimized HD GIFs

### Installation

**Option 1 — Install via `npx skills add` (Recommended)**

```bash
# Install globally from Wecle/skills
npx skills add Wecle/skills --skill=banana3-25d-kit -g

# Install into the current project workspace
npx skills add Wecle/skills --skill=banana3-25d-kit

# Or install directly from this repository
npx skills add Wecle/banana3-25d-kit -g
```

**Option 2 — Ask Your AI Agent**

```text
Please install the banana3-25d-kit skill globally from https://github.com/Wecle/banana3-25d-kit into my Antigravity skills directory.
```

**Option 3 — Manual `git clone`**

```bash
# Global install (macOS / Linux)
git clone https://github.com/Wecle/banana3-25d-kit.git ~/.gemini/config/skills/banana3-25d-kit

# Global install (Windows PowerShell)
git clone https://github.com/Wecle/banana3-25d-kit.git "$env:USERPROFILE\.gemini\config\skills\banana3-25d-kit"

# Single workspace install
git clone https://github.com/Wecle/banana3-25d-kit.git .agents/skills/banana3-25d-kit
```

---

## Usage

Drop an image into Antigravity—or start directly with a text description:

| Output | Example Prompt |
| :--- | :--- |
| **2.5D HTML Preview** | `Use banana3-25d-kit to turn this image into an interactive 2.5D HTML preview.` |
| **Webpage Hero Banner** | `Use banana3-25d-kit to create a 2.5D Hero banner for a coastal coffee brand, with the display title layered behind the foreground subject.` |
| **Live Wallpaper & GIF** | `Turn this artwork into a Wallpaper Engine live wallpaper, a calm 60fps MP4 wallpaper, a seamless-loop GIF, and an all-in-one ZIP bundle.` |

> [!NOTE]
> Every generated HTML embeds all depth layers inside a single portable file—double-click to preview, fine-tune camera trajectory/amplitude/speed, and export video, GIF, Wallpaper Engine packages, or a complete ZIP bundle right in your browser.

---

## Repository Structure

```text
banana3-25d-kit/
├── SKILL.md                           # Main skill workflow & trigger metadata
├── assets/
│   ├── preview-template.html          # Interactive 2.5D preview, live wallpaper & browser exporter
│   ├── hero-template.html             # Webpage Hero banner with layered 3D typography
│   ├── wallpaper-project.json         # Wallpaper Engine manifest template
│   └── showcase/                      # README demo GIF & showcase screenshots
├── references/
│   ├── prompting-and-layering.md      # Composition & RGBA layer prompting guide
│   └── web-parallax-engine.md         # Motion tuning, Hero layout & wallpaper reference
└── scripts/
    ├── check_layers.mjs               # Layer dimension & transparency verifier
    └── export_media.mjs               # Single-file HTML, MP4, GIF, Wallpaper & ZIP exporter
```
