# banana3-25d-kit

**English** | [简体中文](README.zh-CN.md)

An all-in-one Antigravity Skill powered by Nano Banana 3 (`image-generator`) native RGBA layer decomposition. Turn a single flat image **or** a text brief into an interactive 2.5D HTML preview, a webpage Hero banner, a live wallpaper, or a seamless-loop GIF/MP4.

## Features

- **Dual Input Modes**: Split an existing image directly into 3–5 transparent RGBA planes, or start from text (generates a depth-engineered master visual first, then splits it pixel-locked).
- **Interactive 2.5D HTML Preview (`preview`)**: Pure HTML/CSS 3D/JS viewer showcasing the original native RGBA artwork with calm cinema-paced motion defaults, live controls for **camera trajectory** (`orbit`, `horizontal`, `breathe`, `figure8`, `arc`, `still`), **amplitude**, and **speed**, 3D Exploded Layer Stack (drag-to-orbit), built-in checkerboard Layer QA, and in-browser export for **MP4/WebM, GIF, Wallpaper Engine `.zip`, and an All-in-One `.zip` bundle**.
- **Webpage Hero Banner (`hero`)**: Drop-in `100svh` landing Hero with directional readability scrims, smooth scroll + pointer parallax, responsive `object-fit: cover` alignment, and optional 3D Z-sandwiched display typography behind foreground subjects.
- **Live Wallpaper (`wallpaper`)**: Full-viewport `index.html?wallpaper=1` mode with `window.wallpaperPropertyListener` + auto-generated `project.json` for Wallpaper Engine / Lively / Plash (exposing depth tier, trajectory, amplitude, speed, and auto-drift), plus calm 60fps seamless-loop H.264 MP4 export (`1920x1080` desktop / `1080x1920` mobile).
- **Seamless-Loop GIF & All-in-One ZIP (`gif` / `zip`)**: Mathematically closed-loop GIF via `scripts/export_media.mjs` supporting `ffmpeg` 2-pass `palettegen` rendering, a built-in pure-JS Median-Cut + LZW GIF89a encoder, and one-command `.zip` packaging containing all deliverables.
- **Native Web & Node.js Stack**: Runs directly in modern browsers and Node.js standard modules out of the box.

## Requirements

- **Agent**: [Google Antigravity](https://antigravity.google/) (with built-in Nano Banana 3 / `image-generator`).
- **Node.js 18+**: Powers `check_layers.mjs` and `export_media.mjs` using standard Node.js built-in modules (`fs`, `path`, `zlib`, `vm`, `child_process`).
- **FFmpeg** *(optional)*: Enables CLI 60fps MP4 live wallpaper encoding and 2-pass palette-optimized HD GIFs.

## Installation

### Method 1: Install via `npx skills add` (Recommended)

```bash
# Install globally from Wecle/skills
npx skills add Wecle/skills --skill=banana3-25d-kit -g

# Or install into the current project workspace
npx skills add Wecle/skills --skill=banana3-25d-kit
```

You can also install directly from this repository:

```bash
npx skills add Wecle/banana3-25d-kit -g
```

### Method 2: Ask Your AI Agent to Install

Send this prompt directly to Antigravity (or any Agent Skills-compatible assistant):

```text
Please install the banana3-25d-kit skill globally from https://github.com/Wecle/banana3-25d-kit into my Antigravity skills directory.
```

### Method 3: Manual `git clone`

#### Global Antigravity Skill (all workspaces)

**macOS / Linux:**

```bash
git clone https://github.com/Wecle/banana3-25d-kit.git ~/.gemini/config/skills/banana3-25d-kit
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/Wecle/banana3-25d-kit.git "$env:USERPROFILE\.gemini\config\skills\banana3-25d-kit"
```

#### Single Workspace Installation

```bash
git clone https://github.com/Wecle/banana3-25d-kit.git .agents/skills/banana3-25d-kit
```

> [!TIP]
> If you actively develop this skill in a local repo, symlink it into `~/.gemini/config/skills/banana3-25d-kit` so changes take effect globally right away.

## Usage

In Antigravity, drop an image or describe a scene:

- **2.5D Preview**: `Use banana3-25d-kit to turn this image into an interactive 2.5D HTML preview.`
- **Webpage Hero**: `Use banana3-25d-kit to design a 2.5D parallax Hero banner for a minimalist coffee brand, with the display title interleaved behind the foreground subject.`
- **Live Wallpaper, GIF & Bundle**: `Turn this artwork into a Wallpaper Engine live wallpaper, a calm 60fps MP4 wallpaper, a seamless-loop GIF, and an all-in-one ZIP bundle.`

### CLI Helper Scripts

```bash
# Inspect image dimensions & nearest aspect ratio
node scripts/check_layers.mjs --image path/to/original.png

# Verify RGBA alpha channels across L1..LN
node scripts/check_layers.mjs --layers-dir path/to/task/layers

# Export calm 60fps MP4 wallpaper, HD GIF, standalone HTML, Wallpaper Engine project.json, and all-in-one ZIP
node scripts/export_media.mjs \
  --html path/to/task/index.html \
  --trajectory orbit --amplitude 1.0 --duration 10 \
  --mp4 path/to/task/output/wallpaper_60fps.mp4 --size 1920x1080 \
  --gif path/to/task/output/parallax_25d.gif --gif-width 640 --gif-duration 6 \
  --bundle-html path/to/task/output/standalone.html \
  --wallpaper-project \
  --zip path/to/task/output/banana3_25d_bundle.zip
```

> [!NOTE]
> Opening `index.html` directly over `file://` works out of the box for viewing, motion tuning, and 3D layer inspection. To use the in-browser Canvas export buttons (MP4/WebM, GIF, Wallpaper Engine `.zip`, All-in-One `.zip`) directly via `file://`, open the base64-inlined `standalone.html` generated by `--bundle-html` or serve the task directory over `http://localhost`.

## Repository Structure

```text
banana3-25d-kit/
├── SKILL.md                           # Main skill workflow & trigger metadata
├── assets/
│   ├── preview-template.html          # 2.5D Preview + Motion Settings + Wallpaper mode + In-browser MP4/GIF/ZIP export
│   ├── hero-template.html             # Production 2.5D Webpage Hero with Z-interleaved typography
│   └── wallpaper-project.json         # Wallpaper Engine manifest template
├── references/
│   ├── prompting-and-layering.md      # Master key visual & native RGBA prompting guide
│   └── web-parallax-engine.md         # Depth & trajectory tuning, Hero layout, Wallpaper & GIF reference
└── scripts/
    ├── check_layers.mjs               # Native Node.js PNG RGBA alpha & dimension verifier
    └── export_media.mjs               # Native Node.js MP4 / GIF / standalone HTML / Wallpaper / ZIP exporter
```
