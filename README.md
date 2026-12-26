# Gemini-chan Cosmic Playground (Antigravity Theme Plugin)

[中文](#中文) · [English](#english)

---

## 中文

适用于 **Google Antigravity** 的 **60fps 纯 CSS 动态 SVG 主题插件**。在严格遵守 Antigravity 512 KiB SVG 壁纸体积限制、零 JavaScript 的前提下，通过 `<defs>` 单份嵌入透明 WebP 贴纸 + `<use>` 全局复用 + GPU 硬件加速 `@keyframes`，在屏幕上铺满约 100 只零重力漂浮、探头和满屏乱窜的 Q 版基米奈（Gemini-chan），同时搭配护眼深色星光配色与自定义代码高亮。

### 特性

- **60fps 纯矢量/混合动态 SVG**：无 JS、无视频帧体积爆炸，浏览器安全图片模式原生满帧运行。
- **主页壁纸（`assets/home-neko-paradise.svg`，~500 KiB）**：
  - 9 张高清重绘透明贴纸（含双表情边缘探头猫猫交替出现），92 只 Q 版基米奈通过泊松盘随机采样（Poisson-Disk Sampling）均匀铺满全屏（零重叠、大小与大角度倾斜错落、带文字贴纸不镜像）。
  - 包含 6 只悠闲舒缓的多方向满屏追小鱼干猫猫、7 只三边错峰双表情探头猫猫及 10 只背景漂浮猫猫。
- **聊天壁纸（`assets/chat-neko-paradise.svg`，~501 KiB）+ 阅读栏轨道（`assets/chat-column-dark.svg`）**：
  - 共 100 只 Q 版基米奈：左右两翼 48 只高亮活跃展示，中间阅读区 30 只低透明度暗纹藏于护眼遮罩（`center-veil`）后方，兼顾热闹感与文字可读性；另含 6 只全屏乱窜、6 只边缘探头与 10 只背景飘落。
- **深色星光配色与语法高亮**：午夜深蓝紫底色（`#0e0f1c`）搭配淡紫、玫粉与琥珀金点缀。

### 安装与使用

#### 1. 克隆到 Antigravity 全局插件目录

- **Windows (PowerShell)**：
  ```powershell
  git clone https://github.com/Kaffey83/gemini-chan-cosmic-playground.git "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme"
  ```
- **macOS / Linux**：
  ```bash
  git clone https://github.com/Kaffey83/gemini-chan-cosmic-playground.git ~/.gemini/config/plugins/gemini-chan-theme
  ```

#### 2. 在 Antigravity 中应用主题

1. 打开 **Antigravity**，确保 `gemini-chan-theme` 插件已启用。
2. 打开 **Settings**（`Ctrl + ,` / `Cmd + ,`）→ **Appearance** → **Preset**，选择 **`Gemini-chan Cosmic Playground`**（或在插件详情页的 **Themes** 卡片中直接点击 **Apply**）。
3. 打开 **New Conversation**（主页）或任意对话界面即可预览 60fps 动态效果。

---

## English

A **60fps pure-CSS animated SVG theme plugin** for **Google Antigravity**, featuring a dark starlight color palette, custom syntax highlighting, and ~100 zero-gravity floating, peeking, and scurrying chibi Gemini-chan sprites—strictly within Antigravity's 512 KiB SVG wallpaper limit with zero JavaScript.

### Features

- **Pure-CSS 60fps Animated SVG Wallpapers**: Single-copy embedded transparent WebP stickers inside `<defs>`, reused via `<use>` across the 1920x1080 canvas with GPU-accelerated CSS `@keyframes` (`transform: translate3d`).
- **Home Wallpaper (`assets/home-neko-paradise.svg`, ~500 KiB)**: 9 redrawn high-definition transparent sprites (including two alternating edge-peeker expressions), 92 organically distributed chibi sprites (Poisson-disk sampling, zero overlap, varied tilt angles, no horizontal mirroring on text stickers), including 6 relaxed multi-directional fish-chasing sprites, 7 edge peekers, and 10 drifting background sprites.
- **Chat Wallpaper (`assets/chat-neko-paradise.svg`, ~501 KiB) + Reading Column Rail (`assets/chat-column-dark.svg`)**: 100 chibi sprites (48 bright wing sprites, 30 subtle low-opacity center sprites behind `center-veil` for effortless text legibility, 6 relaxed fish-chasing sprites, 6 alternating edge peekers, and 10 drifting sprites).
- **Starlight Dark Palette & Syntax Highlighting**: Deep midnight-indigo surfaces (`#0e0f1c`) paired with soft lavender, rose-pink, and amber-gold accents.

### Installation

1. Clone into your global Antigravity plugins directory:
   - **Windows (PowerShell)**:
     ```powershell
     git clone https://github.com/Kaffey83/gemini-chan-cosmic-playground.git "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme"
     ```
   - **macOS / Linux**:
     ```bash
     git clone https://github.com/Kaffey83/gemini-chan-cosmic-playground.git ~/.gemini/config/plugins/gemini-chan-theme
     ```
2. In **Antigravity**, enable the `gemini-chan-theme` plugin, then go to **Settings** -> **Appearance** -> **Preset** and select **`Gemini-chan Cosmic Playground`** (or click **Apply** in the plugin page).

---

## Directory Structure

```text
gemini-chan-theme/
├── plugin.json
├── README.md
├── themes/
│   └── gemini-chan-cosmic-playground.json
└── assets/
    ├── home-neko-paradise.svg
    ├── chat-neko-paradise.svg
    └── chat-column-dark.svg
```
