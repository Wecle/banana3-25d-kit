# banana3-25d-kit

[English](README.md) | **简体中文**

零 Python 依赖、零 npm 安装的 Antigravity Skill，基于内置 Nano Banana 3（`image-generator`）原生 RGBA 透明分层能力，将**单张静态图**或**一段文字描述**转化为可交互的 2.5D HTML 预览、网页首屏大图 Hero、动态壁纸或无缝循环 GIF / MP4。

## 核心特性

- **图生 / 文生双输入**：既可直接拆解已有图片为 3~5 层原生透明 RGBA 图层，也可仅凭文案先生成具备明确景深与留白的主视觉，再逐层像素级锁齐拆分。
- **2.5D HTML 交互预览（`preview`）**：支持直接双击 `file://` 打开，100% 呈现原生图片像素（不叠加任何程序化粒子或人工暗角）；内置鼠标/陀螺仪视差、自动呼吸运镜、低/中/高三档景深、可拖拽旋转的 3D 拆层透视、棋盘格图层验收，以及网页内一键导出无缝循环 GIF 与视频。
- **网页首屏大图（`hero`）**：开箱即用的 `100svh` 落地页首屏组件，具备方向性文字可读遮罩、无露边滚动视差与鼠标视差、全断点 `object-fit: cover` 像素对齐，并支持将大标题穿插在背景与前景主体之间的 3D 夹层排版效果。
- **动态壁纸（`wallpaper`）**：提供纯净无 UI 的 `index.html?wallpaper=1` 模式，内置 `window.wallpaperPropertyListener` 并自动生成 `project.json`，适配 Wallpaper Engine / Lively Wallpaper / Plash；同时支持导出 60fps 无缝循环 H.264 MP4 壁纸（横屏 `1920x1080` 桌面 / 竖屏 `1080x1920` 手机）。
- **无缝循环 GIF（`gif`）**：通过 `scripts/export_media.mjs` 导出严格首尾闭合的循环动图——本机装有 `ffmpeg` 时自动采用两步 `palettegen` 高清调色板优化，未安装时自动回退到内置纯 JS Median-Cut + LZW GIF89a 编码器。
- **零环境安装成本**：无需 `pip install`，无需 `npm install`，无需前端构建步骤。

## 环境要求

- **Agent 环境**：[Google Antigravity](https://antigravity.google/)（内置 Nano Banana 3 / `image-generator` 能力）。
- **Node.js 18+**：`check_layers.mjs` 与 `export_media.mjs` 仅调用 Node.js 标准内置模块（`fs`、`path`、`zlib`、`vm`、`child_process`）。
- **FFmpeg** *（可选）*：仅在命令行导出 60fps MP4 动态壁纸或两步调色板高清 GIF 时需要；纯 JS GIF 导出、网页预览与 HTML 动态壁纸均无需 FFmpeg。

## 安装方式

### 全局安装到 Antigravity（推荐，所有项目生效）

**macOS / Linux：**

```bash
git clone https://github.com/Wecle/banana3-25d-kit.git ~/.gemini/config/skills/banana3-25d-kit
```

**Windows (PowerShell)：**

```powershell
git clone https://github.com/Wecle/banana3-25d-kit.git "$env:USERPROFILE\.gemini\config\skills\banana3-25d-kit"
```

### 单工作区安装

```bash
git clone https://github.com/Wecle/banana3-25d-kit.git .agents/skills/banana3-25d-kit
```

> [!TIP]
> 如果你打算在本地仓库里持续迭代这个 Skill，建议将本地仓库软链接到 `~/.gemini/config/skills/banana3-25d-kit`，修改后即可全局实时生效，无需重复拷贝。

## 使用方法

在 Antigravity 对话中拖入图片或直接描述场景即可触发：

- **2.5D 预览页**：`用 banana3-25d-kit 把这张图做成可交互的 2.5D HTML 预览`
- **网页首屏 Hero**：`用 banana3-25d-kit 做一个极简咖啡品牌官网的 2.5D 首屏大图，大标题穿插在背景与主体之间`
- **动态壁纸 & GIF**：`把这张图做成 Wallpaper Engine 动态壁纸，同时导出 60fps 手机竖屏壁纸 MP4 和无缝循环 GIF`

### 命令行辅助脚本

```bash
# 查看原图分辨率与最接近的标准宽高比
node scripts/check_layers.mjs --image path/to/original.png

# 校验 L1..LN 的 PNG Alpha 透明通道与尺寸一致性
node scripts/check_layers.mjs --layers-dir path/to/task/layers

# 一键导出高清 GIF、60fps MP4 壁纸、单文件内联 HTML 与 Wallpaper Engine project.json
node scripts/export_media.mjs \
  --html path/to/task/index.html \
  --gif path/to/task/output/preview.gif \
  --mp4 path/to/task/output/wallpaper_60fps.mp4 --size 1920x1080 \
  --bundle-html path/to/task/output/standalone.html \
  --wallpaper-project
```

> [!NOTE]
> 直接双击通过 `file://` 打开 `index.html` 即可流畅浏览 2.5D 交互效果。如需使用网页内置的「导出 GIF / 导出循环视频」按钮并避免浏览器的 `file://` Canvas 跨域拦截，请打开 `--bundle-html` 生成的 Base64 单文件版 `standalone.html`，或在任务目录通过 `http://localhost` 静态服务访问。

## 仓库结构

```text
banana3-25d-kit/
├── SKILL.md                           # Skill 主流程说明与触发元数据
├── assets/
│   ├── preview-template.html          # 2.5D 交互预览 + 动态壁纸模式 + 网页内 GIF/视频导出
│   ├── hero-template.html             # 生产级 2.5D 网页首屏 Hero（支持 3D 文字夹层穿插）
│   └── wallpaper-project.json         # Wallpaper Engine 清单模板
├── references/
│   ├── prompting-and-layering.md      # 文生主图构图与原生 RGBA 拆层提示词规范
│   └── web-parallax-engine.md         # 景深参数、首屏排版、壁纸打包与无缝循环说明
└── scripts/
    ├── check_layers.mjs               # 零依赖 PNG RGBA 透明通道与尺寸校验脚本
    └── export_media.mjs               # 零依赖 MP4 / GIF / 单文件 HTML / 壁纸清单导出脚本
```
