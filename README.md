# banana3-25d-kit

**English** | [简体中文](README.zh-CN.md)

An all-in-one Antigravity Skill powered by Nano Banana 3 native RGBA layer decomposition. Turn a single flat image **or** a text idea into an interactive 2.5D HTML preview, a webpage Hero banner, a live wallpaper, or a seamless-loop GIF/MP4.

## Features

- **Image or Text Input**: Split an existing image into 3–5 transparent depth layers, or start from a text prompt to generate a balanced key visual and split it automatically.
- **Interactive 2.5D Preview**: Delivers a self-contained single-file HTML showcase preserving the original artwork. Includes calm, comfortable motion defaults, live controls for camera trajectory (gentle orbit, horizontal pan, dolly breathe, figure-8, pendulum arc, or pointer-only), amplitude, and speed, plus an interactive 3D exploded layer stack and checkerboard layer inspector.
- **One-Click Browser Export**: Export directly from the preview page using your tuned motion settings—supporting looping video (MP4/WebM), seamless GIF, Wallpaper Engine packages, and an all-in-one ZIP bundle.
- **Webpage Hero Banner**: Production-ready full-screen landing Hero with pointer and scroll parallax, automatic readability shading, responsive framing across desktop and mobile, and optional 3D headline layering behind foreground subjects.
- **Live Wallpaper Support**: Full-screen interactive desktop wallpaper ready for Wallpaper Engine, Lively Wallpaper, and Plash with adjustable motion controls, alongside smooth 60fps looping MP4 exports for desktop (`1920x1080`) and mobile (`1080x1920`).
- **Seamless-Loop GIF & Bundle Export**: Smooth, closed-loop GIF animations and complete ZIP archives bundling the interactive HTML, Wallpaper Engine files, GIF, and MP4 video.

## Requirements

- **Agent**: [Google Antigravity](https://antigravity.google/) (with built-in Nano Banana 3).
- **Node.js 18+**: Required to run the included layer verification and media export scripts.
- **FFmpeg** *(optional)*: Enables 60fps MP4 live wallpaper encoding and palette-optimized HD GIFs from the command line.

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

## Usage

In Antigravity, drop an image or describe a scene:

- **2.5D Preview**: `Use banana3-25d-kit to turn this image into an interactive 2.5D HTML preview.`
- **Webpage Hero**: `Use banana3-25d-kit to design a 2.5D parallax Hero banner for a minimalist coffee brand, with the display title layered behind the foreground subject.`
- **Live Wallpaper, GIF & Bundle**: `Turn this artwork into a Wallpaper Engine live wallpaper, a calm 60fps MP4 wallpaper, a seamless-loop GIF, and an all-in-one ZIP bundle.`

> [!NOTE]
> Generated HTML files embed all layers inside a single portable file—double-click to preview, fine-tune motion settings, and export video, GIF, Wallpaper Engine packages, or a full ZIP bundle directly in your browser.

## Repository Structure

```text
banana3-25d-kit/
├── SKILL.md                           # Main skill workflow & trigger metadata
├── assets/
│   ├── preview-template.html          # Interactive 2.5D preview, live wallpaper & browser exporter
│   ├── hero-template.html             # Webpage Hero banner with layered 3D typography
│   └── wallpaper-project.json         # Wallpaper Engine manifest template
├── references/
│   ├── prompting-and-layering.md      # Composition & RGBA layer prompting guide
│   └── web-parallax-engine.md         # Motion tuning, Hero layout & wallpaper reference
└── scripts/
    ├── check_layers.mjs               # Layer dimension & transparency verifier
    └── export_media.mjs               # Single-file HTML, MP4, GIF, Wallpaper & ZIP exporter
```
