# banana3-25d-kit

[English](README.md) | **简体中文**

基于 Antigravity 内置 Nano Banana 3（`image-generator`）原生 RGBA 透明分层能力打造的一站式 2.5D 创作套件。将**单张静态图**或**一段文字描述**转化为可交互的 2.5D HTML 预览、网页首屏大图 Hero、动态壁纸或无缝循环 GIF / MP4。

## 核心特性

- **图生 / 文生双输入**：既可直接拆解已有图片为 3~5 层原生透明 RGBA 图层，也可仅凭文案先生成具备明确景深与留白的主视觉，再逐层像素级锁齐拆分。
- **2.5D HTML 交互预览（`preview`）**：纯原生 HTML / CSS 3D / JS 实现，完整保留原画 RGBA 像素质感；默认采用舒缓防晕运镜节奏，支持实时调节**运动轨迹**（柔和椭圆 / 水平滑轨 / 呼吸推拉 / 8 字缓游 / 弧形摇移 / 静止待机）、**晃动幅度**与**运镜速度**，内置 3D 拆层透视、棋盘格图层验收，以及网页内一键导出 **MP4/WebM 视频、GIF、Wallpaper Engine 动态壁纸包（`.zip`）和全套压缩包（`.zip`）**。
- **网页首屏大图（`hero`）**：开箱即用的 `100svh` 落地页首屏组件，具备方向性文字可读遮罩、平滑滚动视差与鼠标视差、全断点 `object-fit: cover` 像素对齐，并支持将大标题穿插在背景与前景主体之间的 3D 夹层排版效果。
- **动态壁纸（`wallpaper`）**：提供纯净全屏的 `index.html?wallpaper=1` 模式，内置 `window.wallpaperPropertyListener` 并自动生成 `project.json`，适配 Wallpaper Engine / Lively Wallpaper / Plash（可在壁纸软件内直接调节景深档位、运镜轨迹、晃动幅度与速度）；同时支持导出舒缓 60fps 无缝循环 H.264 MP4 壁纸（横屏 `1920x1080` 桌面 / 竖屏 `1080x1920` 手机）。
- **无缝循环 GIF & 全套压缩包（`gif` / `zip`）**：通过 `scripts/export_media.mjs` 导出严格首尾闭合的循环动图与完整压缩包，支持 `ffmpeg` 两步 `palettegen` 高清调色板编码以及内置纯 JS Median-Cut + LZW GIF89a 编码器。
- **原生轻量技术栈**：基于浏览器原生能力与 Node.js 标准模块构建，克隆即用、开箱运行。

## 环境要求

- **Agent 环境**：[Google Antigravity](https://antigravity.google/)（内置 Nano Banana 3 / `image-generator` 能力）。
- **Node.js 18+**：使用 Node.js 标准内置模块（`fs`、`path`、`zlib`、`vm`、`child_process`）驱动 `check_layers.mjs` 与 `export_media.mjs`。
- **FFmpeg** *（可选）*：用于命令行导出 60fps MP4 动态壁纸与两步调色板优化的高清 GIF。

## 安装方式

### 方式一：通过 `npx skills add` 安装（推荐）

```bash
# 从 Wecle/skills 全局安装
npx skills add Wecle/skills --skill=banana3-25d-kit -g

# 或安装到当前工作区
npx skills add Wecle/skills --skill=banana3-25d-kit
```

也可以直接从本仓库安装：

```bash
npx skills add Wecle/banana3-25d-kit -g
```

### 方式二：让 AI Agent 帮你安装

直接把下面这句话发给 Antigravity（或任意支持 Agent Skills 的助手）即可：

```text
帮我把 https://github.com/Wecle/banana3-25d-kit 这个 skill 全局安装到 Antigravity 里。
```

### 方式三：手动 `git clone` 安装

#### 全局安装到 Antigravity（所有项目生效）

**macOS / Linux：**

```bash
git clone https://github.com/Wecle/banana3-25d-kit.git ~/.gemini/config/skills/banana3-25d-kit
```

**Windows (PowerShell)：**

```powershell
git clone https://github.com/Wecle/banana3-25d-kit.git "$env:USERPROFILE\.gemini\config\skills\banana3-25d-kit"
```

#### 单工作区安装

```bash
git clone https://github.com/Wecle/banana3-25d-kit.git .agents/skills/banana3-25d-kit
```

> [!TIP]
> 如果你打算在本地仓库里持续迭代这个 Skill，建议将本地仓库软链接到 `~/.gemini/config/skills/banana3-25d-kit`，修改即可全局实时生效。

## 使用方法

在 Antigravity 对话中拖入图片或直接描述场景即可触发：

- **2.5D 预览页**：`用 banana3-25d-kit 把这张图做成可交互的 2.5D HTML 预览`
- **网页首屏 Hero**：`用 banana3-25d-kit 做一个极简咖啡品牌官网的 2.5D 首屏大图，大标题穿插在背景与主体之间`
- **动态壁纸、GIF 与全套打包**：`把这张图做成 Wallpaper Engine 动态壁纸，同时导出舒缓 60fps 壁纸 MP4、无缝循环 GIF 和全套压缩包`

### 命令行辅助脚本

```bash
# 查看原图分辨率与最接近的标准宽高比
node scripts/check_layers.mjs --image path/to/original.png

# 校验 L1..LN 的 PNG Alpha 透明通道与尺寸一致性
node scripts/check_layers.mjs --layers-dir path/to/task/layers

# 一键导出舒缓 60fps MP4 壁纸、高清 GIF、单文件内联 HTML、Wallpaper Engine 清单与全套 ZIP 压缩包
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
> 直接双击通过 `file://` 打开 `index.html` 即可流畅浏览 2.5D 交互、调节运镜参数与查看 3D 拆层。如需直接使用网页内的「导出视频 / GIF / Wallpaper Engine 包 / 全套压缩包」按钮，请打开 `--bundle-html` 生成的 Base64 单文件版 `standalone.html`，或在任务目录通过 `http://localhost` 静态服务访问。

## 仓库结构

```text
banana3-25d-kit/
├── SKILL.md                           # Skill 主流程说明与触发元数据
├── assets/
│   ├── preview-template.html          # 2.5D 交互预览 + 运镜配置 + 壁纸模式 + 网页内 MP4/GIF/ZIP 导出
│   ├── hero-template.html             # 生产级 2.5D 网页首屏 Hero（支持 3D 文字夹层穿插）
│   └── wallpaper-project.json         # Wallpaper Engine 清单模板
├── references/
│   ├── prompting-and-layering.md      # 文生主图构图与原生 RGBA 拆层提示词规范
│   └── web-parallax-engine.md         # 景深与轨迹调校、首屏排版、壁纸打包与无缝循环说明
└── scripts/
    ├── check_layers.mjs               # 原生 Node.js PNG RGBA 透明通道与尺寸校验脚本
    └── export_media.mjs               # 原生 Node.js MP4 / GIF / 单文件 HTML / 壁纸 / ZIP 导出脚本
```
