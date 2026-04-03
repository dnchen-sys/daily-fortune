# 🎋 每日抽签

> 一个像素风格的每日抽签网页 — 点击签筒，摇出今日运势。

纯 HTML 单文件，零依赖，无需构建，直接打开即用。

---

## ✨ 功能特色

- **像素美术风格** — Zpix 中文像素字体 + 8-bit 复古视觉设计
- **签筒交互动画** — 点击触发签筒摇晃 → 签条弹出 → 粒子特效
- **6 个签级 · 30 条签文** — 大吉、中吉、小吉、吉、末吉、平
- **每日限抽一次** — 结果写入 `localStorage`，刷新页面当天签文依然保留
- **响应式布局** — 适配手机与桌面端

---

## 🚀 快速开始

无需安装任何依赖，克隆后直接用浏览器打开：

```bash
git clone https://github.com/your-username/fortune.git
cd fortune
open index.html   # macOS
# 或直接双击 index.html
```

也可以部署到任意静态托管平台：

| 平台 | 方式 |
|------|------|
| GitHub Pages | 仓库设置 → Pages → 选择 main 分支 |
| Vercel | 导入仓库，零配置自动部署 |
| Netlify | 拖拽 `index.html` 到 Netlify Drop |

---

## 🎯 使用说明

1. 打开页面，点击签筒
2. 签筒摇晃后，签条弹出，显示今日签文
3. 点击「再抽一次」可清除记录重新抽（仅用于测试）
4. 每天自动重置，第二天可再次抽签

---

## 📊 签级说明

| 签级 | 颜色 | 概率 |
|------|------|------|
| 大吉 | 🔴 红 | 5/30 |
| 中吉 | 🟠 橙 | 5/30 |
| 小吉 | 🟡 黄 | 5/30 |
| 吉   | 🟢 绿 | 6/30 |
| 末吉 | 🔵 蓝 | 5/30 |
| 平   | ⚫ 灰 | 4/30 |

---

## 🛠 技术栈

| 项目 | 说明 |
|------|------|
| HTML / CSS / JavaScript | 原生实现，无框架无构建工具 |
| [Zpix 像素字体](https://github.com/SolidZORO/zpix-pixel-font) | 中文像素字体，jsDelivr CDN 加载 |
| [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) | 英文像素字体，Google Fonts 加载 |
| `localStorage` | 记录当日签文索引，实现每日限抽 |

---

## 📁 项目结构

```
fortune/
└── index.html   # 全部代码，单文件
```

---

## 📄 License

[MIT](LICENSE)
