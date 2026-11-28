<div align="center">

# flappy-dot · 老雅快跳

**一个可换皮的 Flappy 风格点（dot）跳跃小游戏 —— 纯前端、零依赖、开箱即玩**

[![HTML5](https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white)](#)
[![Vanilla%20JS](https://img.shields.io/badge/JavaScript-Vanilla-f7df1e?logo=javascript&logoColor=black)](#)
[![Build](https://img.shields.io/badge/build-none%20needed-success)](#)
[![Dependencies](https://img.shields.io/badge/dependencies-0-success)](#)

</div>

## 简介

**flappy-dot**（游戏内名为「老雅快跳」）是一款单文件实现的 Flappy 风格小游戏：控制主角「雅婷大头」在上下两只手之间穿梭，穿过缝隙即可得分，撞墙或落地即结束。整款游戏的结构、样式与逻辑全部由一份 `index.html` 承载，美术与音效集中放在 `assets/` 目录，替换素材、改几行配置即可完成换皮，适合作为个人小游戏、演示 Demo 或换皮模板。

## ✨ 功能特性

- **单文件游戏**：HTML 结构、CSS 样式与游戏逻辑全部内置在 `index.html`，无需构建、无需安装依赖，打开即玩。
- **跨端操作**：支持鼠标点击、触屏点按、空格 / 上箭头，一套操作同时适配桌面与手机。
- **计分与最高分**：实时计分，最高分通过 `localStorage` 本地持久化，刷新页面也不会丢失。
- **昼夜双主题**：内置白天 / 黑夜两套配色，跟随系统 `prefers-color-scheme` 自动切换。
- **音效开关**：跳跃音效可一键静音，静音状态同样本地记忆。
- **氛围装饰**：云朵、飘落的樱花花瓣、右侧飞行的小手机（纯装饰）共同营造轻快画面。
- **可换皮设计**：主题色与图片素材集中在「换皮区」配置，替换 `assets/` 素材与少量变量即可重塑整体风格。
- **优雅降级**：图片素材未加载时自动回退为几何图形（粉色圆点 / 圆角柱），保证依然可玩。
- **移动端适配**：按设备像素比缩放、适配刘海安全区、禁用页面缩放与右键菜单，贴合手机操作。

## 🧱 技术栈 / 架构

- **HTML5 + CSS3 + 原生 JavaScript（ES6+）**
- **Canvas 2D** 渲染，`requestAnimationFrame` 驱动主循环，并按帧间隔自适应速度。
- 圆形与矩形碰撞检测、随机生成障碍物、背景粒子与视差云朵。
- 无框架、无打包工具、无第三方运行时依赖。

## 🚀 快速开始

### 直接运行

```bash
# 克隆仓库
git clone https://github.com/lyrnoxfan/flappy-dot.git
cd flappy-dot

# 方式一：直接打开 index.html（部分浏览器对本地音频/图片有限制，推荐方式二）
open index.html        # macOS
xdg-open index.html    # Linux

# 方式二：起一个本地静态服务器（推荐，规避 file:// 的资源限制）
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

> 无需 `npm install`、无需编译。仓库不含构建脚本，运行方式即「打开页面」。

### 操作方式

| 操作 | 桌面 | 手机 |
| --- | --- | --- |
| 起跳 / 开始 | 空格、↑ 或鼠标点击 | 点按屏幕 |
| 重开一局 | 结算卡「就这啊？」或任意点击 | 点按屏幕 |

## 📂 目录结构

```
flappy-dot/
├── index.html            # 游戏全部结构、样式与逻辑（单文件）
├── assets/
│   ├── head.png          # 主角：雅婷大头
│   ├── phone.png         # 右侧装饰手机（纯摆设）
│   ├── hand-top.png      # 上侧障碍：往下抓的手
│   ├── hand-bottom.png   # 下侧障碍：往上抓的手
│   ├── grass.png         # 地面草地
│   └── flap.mp3          # 跳跃音效
└── README.md
```

## 🎨 换皮指南

所有可定制项集中在 `index.html` 的「★ 换皮区 ★」：

- `THEMES`：白天 / 黑夜两套主题色（背景、文字、强调色、卡片、按钮）。
- `ASSETS`：主角、装饰手机、上下手掌、地面、音效的素材路径。
- 替换 `assets/` 下的同名图片 / 音频即可快速切换风格，主角与障碍会自动等比适配。

## 📄 许可 / 致谢

- 本仓库当前未附带 `LICENSE` 文件，也未声明开源许可证；版权归作者所有，如需使用或分发请与作者联系。
- 游戏内美术素材与音效位于 `assets/` 目录，其版权归属以原作者为准。
- 玩法灵感来自经典 Flappy Bird 类游戏，本项目为独立实现。
