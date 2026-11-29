# [雨露-风华B站主页](https://space.bilibili.com/511740391)
# ZZZ-Endgame-Sheet · 绝区零深渊一图流生成器

[![Static Web](https://img.shields.io/badge/Arch-Single--File%20HTML-ff1a2a?style=flat-square)](#)
[![Zero Backend](https://img.shields.io/badge/Backend-Zero%20Server-256943?style=flat-square)](#)
[![Data Source](https://img.shields.io/badge/Data-static.nanoka.cc-7c3aed?style=flat-square)](https://zzz.nanoka.cc)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](#license)

> **告别繁琐的手动截图与拼图！**
> 一款专为《绝区零（Zenless Zone Zero）》玩家、攻略作者与社区情报搬运者打造的**纯前端一图流自动生成工具**。实时对接 `static.nanoka.cc` 数据库，一键将 3 期**危局强袭战**、**危局绝境**或**式舆防卫战**自动排版为高对比度深色高清长图。

---

## ✨ 核心特性

- **🎯 三大高难模式全覆盖**
  - **危局强袭战（普通）**：`1920px` 宽画布，左侧展示 3 项可选增益，右侧 3 列并排展示每期 3 位首领的 `Lv.29` 与 `1~29` 累计血量、攻击力、积分及弱点/抗性。
  - **危局绝境（困难）**：`1280px` 宽画布，聚焦每期困难模式首领，清晰呈现 `Lv.24` 与 `1~24` 累计数据与增益。
  - **式舆防卫战（剧变节点）**：`2280px` 宽画布，采用红 / 黄 / 蓝三色边框将 3 期防线并排呈现，自动提取各房间核心 Buff 与全部波次敌人面板。
- **🔄 实时数据，版本自动跟随**
  - 启动时自动拉取 `static.nanoka.cc/manifest.json`，无需手动更新代码即可自动识别最新测试服与正式服版本，并支持随时切换历史版本进行数据对比。
- **⚡ 智能一键选期 + 自由组合**
  - 内置 **「最新测试服 3 期」**、**「正式服最近 3 期」**、**「最新 3 个 ID」** 一键填充，同时支持通过 3 个下拉框任意混搭不同期数（支持留空生成单期/双期图）。
- **📐 精确数值与原汁原味排版**
  - 完整复刻游戏内 `boss_adjust` 血量/攻击/积分倍率公式，确保数值与原站个位数完全一致。
  - 内置火、冰、电、以太、物理、风 6 种高清矢量 SVG 属性图标，自动解析游戏内富文本颜色标签并进行暗底高对比度提亮。
- **🖼️ 2x 高清无损导出 & 一键复制**
  - 支持 **「下载高清 PNG」** 与 **「复制图片到剪贴板」**。导出前自动将外部怪物头像内联为 Data URL，并临时还原 100% 原生画布宽度以 2 倍像素比渲染，彻底杜绝黑图、模糊或跨域画布污染问题。
- **📦 零构建、单文件、开箱即用**
  - 全部代码集成在单个 `index.html` 中，无后端服务器、无构建流程、无第三方 API 密钥，本地双击或托管至 GitHub Pages 即可永久免费运行。

---

## 🚀 快速开始

### 方式一：本地直接使用
1. 下载本仓库中的 `index.html`。
2. 直接使用 Chrome / Edge / Firefox 等现代浏览器双击打开即可使用。

### 方式二：部署到 GitHub Pages（推荐）
1. Fork 本仓库，或新建一个仓库并上传 `index.html`。
2. 进入仓库的 **Settings → Pages**。
3. 在 **Build and deployment → Source** 中选择 `Deploy from a branch`，分支选择 `main`（目录 `/root`），点击 **Save**。
4. 等待约 1 分钟，即可通过 `https://<你的用户名>.github.io/<仓库名>/` 在线访问（HTTPS 环境下可完美使用「一键复制图片」功能）。

---

## 📖 使用指南

1. **选择模式**：在顶部栏切换「危局强袭战（普通）」、「危局绝境（困难）」或「式舆防卫战」。
2. **选择版本与期数**：默认会自动加载最新版本并选中最新测试服 3 期；你也可以切换「数据源版本」，或使用「智能一键选期」和三个期数下拉框自由搭配。
3. **自定义标题**：在「顶部大标题」输入框中修改标题（如 `3.5危局v0`），画布会实时同步更新。
4. **预览与导出**：
   - 默认以「适应窗口」模式展示全貌，可切换「100% 原尺寸」检查细节。
   - 点击 **「下载高清 PNG」** 保存到本地，或点击 **「复制图片」** 直接粘贴至 QQ / 微信 / Discord / 论坛发布。

---

## 🛠️ 技术栈

- **核心框架**：原生 HTML5 + Vanilla JavaScript (ES2022+)
- **样式方案**：[Tailwind CSS](https://tailwindcss.com/)（CDN 实时编译）
- **图像渲染**：[html-to-image](https://github.com/bubkoo/html-to-image)（DOM 转 2x 高清 PNG）
- **数据接口**：[static.nanoka.cc](https://zzz.nanoka.cc)（全静态 JSON 与 WebP 资产）

---

## ❓ 常见问题

**Q：点击「复制图片」提示浏览器不支持？**
A：浏览器的剪贴板写入 API（`navigator.clipboard.write`）处于安全限制，仅在 **HTTPS 网址**（如 GitHub Pages）或 `localhost` 环境下生效。如果你是直接通过 `file://` 双击打开本地文件，请直接使用 **「下载高清 PNG」** 按钮。

**Q：打开网页后提示连接 `static.nanoka.cc` 失败？**
A：请检查当前网络是否可以正常访问 `zzz.nanoka.cc`，网络恢复后点击横幅右侧的「重试拉取」即可。

---

## 📜 致谢与免责声明

- 本工具所有副本与敌人数据均实时来源于 [zzz.nanoka.cc](https://zzz.nanoka.cc)，感谢社区数据维护者的无私贡献。
- 《绝区零（Zenless Zone Zero）》及其所有相关游戏资产、图标与文本的版权均归 **米哈游（HoYoverse / miHoYo）** 所有。本项目仅供玩家交流与攻略制作使用，禁止用于任何商业用途。

## License

本项目采用 [MIT License](LICENSE) 开源。
