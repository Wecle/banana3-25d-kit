<div align="center">

# banana3-25d-kit

**将单张静态图或一段文字描述，转化为可交互的 2.5D HTML 预览、网页首屏大图、动态壁纸或无缝循环 GIF / MP4。**

[English](README.md) | **简体中文**

<br />

<img src="assets/showcase/demo_parallax.gif" alt="2.5D 视差循环预览" width="760" />

</div>

---

## 核心特性

| 能力 | 说明 |
| :--- | :--- |
| **图生 / 文生双输入** | 既可将已有图片拆解为 3~5 层透明景深图层，也可凭文案先生成层次分明的主视觉再自动完成像素对齐分层。 |
| **2.5D HTML 交互预览** | 默认生成单个便携 HTML 文件，完整保留原画质感；内置舒缓防晕默认运镜、实时轨迹/幅度/速度调节、3D 拆层透视与棋盘格图层验收。 |
| **网页首屏大图（Hero）** | 全屏响应式落地页首屏，支持鼠标与滚动双重景深视差、文字可读渐变遮罩，以及大标题穿插在前景主体之后的立体层次排版。 |
| **动态壁纸支持** | 适配 Wallpaper Engine、Lively Wallpaper 与 Plash，支持在壁纸软件内实时调节景深、轨迹、幅度与速度；同时支持导出 60fps 舒缓循环 MP4 壁纸（横屏桌面 `1920x1080` / 竖屏手机 `1080x1920`）。 |
| **网页内一键导出** | 调好运镜参数后，可直接在预览页一键导出循环视频（MP4 / WebM）、无缝 GIF、Wallpaper Engine 壁纸包，或包含全部成品的全套 ZIP 压缩包。 |

---

## 效果展示

### 原生 RGBA 透明分层与合成

![原生 RGBA 图层拆解对比](assets/showcase/showcase_layers.png)

### 3D 拆层透视预览 & 网页首屏大图

| 2.5D 交互预览（3D 拆层透视） | 网页首屏大图（立体文字夹层排版） |
| :---: | :---: |
| ![3D 拆层透视](assets/showcase/showcase_3d_stack.png) | ![网页首屏大图 Hero](assets/showcase/showcase_hero.png) |

---

## 快速开始

### 环境要求

- **Agent 环境**：[Google Antigravity](https://antigravity.google/)（内置 Nano Banana 3 能力）
- **Node.js 18+**：用于运行内置的图层校验与媒体导出脚本
- **FFmpeg** *（可选）*：用于命令行导出 60fps MP4 动态壁纸与高质量调色板优化 GIF

### 安装方式

**方式一：通过 `npx skills add` 安装（推荐）**

```bash
# 从 Wecle/skills 全局安装
npx skills add Wecle/skills --skill=banana3-25d-kit -g

# 安装到当前工作区
npx skills add Wecle/skills --skill=banana3-25d-kit

# 或直接从本仓库全局安装
npx skills add Wecle/banana3-25d-kit -g
```

**方式二：让 AI Agent 帮你安装**

```text
帮我把 https://github.com/Wecle/banana3-25d-kit 这个 skill 全局安装到 Antigravity 里。
```

**方式三：手动 `git clone` 安装**

```bash
# 全局安装（macOS / Linux）
git clone https://github.com/Wecle/banana3-25d-kit.git ~/.gemini/config/skills/banana3-25d-kit

# 全局安装（Windows PowerShell）
git clone https://github.com/Wecle/banana3-25d-kit.git "$env:USERPROFILE\.gemini\config\skills\banana3-25d-kit"

# 单工作区安装
git clone https://github.com/Wecle/banana3-25d-kit.git .agents/skills/banana3-25d-kit
```

---

## 使用示例

在 Antigravity 对话中拖入图片，或直接用文字描述场景即可：

| 输出形态 | 示例提示词 |
| :--- | :--- |
| **2.5D 预览页** | `用 banana3-25d-kit 把这张图做成可交互的 2.5D HTML 预览` |
| **网页首屏大图** | `用 banana3-25d-kit 做一个海岸咖啡品牌官网的 2.5D 首屏大图，大标题穿插在背景与主体之间` |
| **动态壁纸与动图** | `把这张图做成 Wallpaper Engine 动态壁纸，同时导出舒缓 60fps 壁纸 MP4、无缝循环 GIF 和全套压缩包` |

> [!NOTE]
> 生成的 HTML 默认将全部图层内联在单个便携文件中，双击打开即可浏览 2.5D 效果、实时调节运镜轨迹/幅度/速度，并直接在浏览器内导出视频、GIF、Wallpaper Engine 壁纸包或全套 ZIP 压缩包。

---

## 仓库结构

```text
banana3-25d-kit/
├── SKILL.md                           # Skill 主流程说明与触发元数据
├── assets/
│   ├── preview-template.html          # 2.5D 交互预览、动态壁纸与网页内导出模板
│   ├── hero-template.html             # 网页首屏大图模板（支持立体夹层排版）
│   ├── wallpaper-project.json         # Wallpaper Engine 壁纸清单模板
│   └── showcase/                      # README 演示动图与效果截图
├── references/
│   ├── prompting-and-layering.md      # 主视觉构图与透明分层提示词指南
│   └── web-parallax-engine.md         # 运镜调校、首屏排版与壁纸打包参考
└── scripts/
    ├── check_layers.mjs               # 图层尺寸与透明通道校验脚本
    └── export_media.mjs               # 单文件 HTML、MP4、GIF、壁纸与 ZIP 导出脚本
```
