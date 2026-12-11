# banana3-25d-kit

[English](README.md) | **简体中文**

基于 Antigravity 内置 Nano Banana 3 原生 RGBA 透明分层能力打造的一站式 2.5D 创作套件。将**单张静态图**或**一段文字描述**转化为可交互的 2.5D HTML 预览、网页首屏大图、动态壁纸或无缝循环 GIF / MP4。

## 核心特性

- **图生 / 文生双输入**：既可直接将已有图片拆解为 3~5 层透明景深图层，也可仅凭文案先生成层次分明的主视觉，再自动完成像素对齐的分层拆解。
- **2.5D HTML 交互预览**：默认生成单个便携 HTML 文件，完整保留原画质感；采用舒缓防晕的默认运镜，支持实时调节运动轨迹（柔和椭圆、水平滑轨、呼吸推拉、8 字缓游、弧形摇移、仅跟随鼠标）、晃动幅度与运镜速度，并内置可拖拽旋转的 3D 拆层透视与棋盘格图层验收。
- **网页内一键导出**：调好满意的运镜参数后，可直接在预览页一键导出循环视频（MP4 / WebM）、无缝 GIF、Wallpaper Engine 动态壁纸包，以及包含全部成品的一键压缩包（ZIP）。
- **网页首屏大图（Hero）**：开箱即用的全屏落地页首屏，支持鼠标与滚动双重景深视差、文字可读性渐变遮罩、桌面与移动端自适应构图，以及将大标题穿插在背景与前景主体之间的立体层次排版。
- **动态壁纸支持**：提供全屏纯净的交互式桌面壁纸，直接适配 Wallpaper Engine、Lively Wallpaper 与 Plash，可在壁纸软件中实时调节景深、轨迹、幅度与速度；同时支持导出 60fps 舒缓循环 MP4 壁纸（横屏桌面 `1920x1080` / 竖屏手机 `1080x1920`）。
- **无缝循环 GIF 与全套打包**：支持导出首尾无缝衔接的高清循环 GIF，以及整合预览网页、壁纸清单、GIF 与 MP4 的完整 ZIP 压缩包。

## 环境要求

- **Agent 环境**：[Google Antigravity](https://antigravity.google/)（内置 Nano Banana 3 能力）。
- **Node.js 18+**：用于运行内置的图层校验与媒体导出脚本。
- **FFmpeg** *（可选）*：用于命令行导出 60fps MP4 动态壁纸与高质量调色板优化 GIF。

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

## 使用方法

在 Antigravity 对话中拖入图片或直接描述场景即可触发：

- **2.5D 预览页**：`用 banana3-25d-kit 把这张图做成可交互的 2.5D HTML 预览`
- **网页首屏大图**：`用 banana3-25d-kit 做一个极简咖啡品牌官网的 2.5D 首屏大图，大标题穿插在背景与主体之间`
- **动态壁纸、GIF 与全套打包**：`把这张图做成 Wallpaper Engine 动态壁纸，同时导出舒缓 60fps 壁纸 MP4、无缝循环 GIF 和全套压缩包`

> [!NOTE]
> 生成的 HTML 默认将全部图层内联在单个便携文件中，双击打开即可流畅浏览 2.5D 效果、实时微调运镜参数，并直接在浏览器内导出视频、GIF、Wallpaper Engine 壁纸包或全套 ZIP 压缩包。

## 仓库结构

```text
banana3-25d-kit/
├── SKILL.md                           # Skill 主流程说明与触发元数据
├── assets/
│   ├── preview-template.html          # 2.5D 交互预览、动态壁纸与网页内导出模板
│   ├── hero-template.html             # 网页首屏大图模板（支持立体夹层排版）
│   └── wallpaper-project.json         # Wallpaper Engine 壁纸清单模板
├── references/
│   ├── prompting-and-layering.md      # 主视觉构图与透明分层提示词指南
│   └── web-parallax-engine.md         # 运镜调校、首屏排版与壁纸打包参考
└── scripts/
    ├── check_layers.mjs               # 图层尺寸与透明通道校验脚本
    └── export_media.mjs               # 单文件 HTML、MP4、GIF、壁纸与 ZIP 导出脚本
```
