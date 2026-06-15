# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概览

本项目包含两个子目录，均为前端可视化的个人项目（中文环境）：

- **fireworks/** — 烟花模拟器（纯 Canvas 2D，无外部依赖）
- **heart/** — 3D 粒子爱心动画（基于 Three.js CDN）

所有文件均为单文件 HTML（内联 CSS/JS），无需构建步骤，直接浏览器打开即可运行。

## 项目结构

| 文件 | 技术栈 | 说明 |
|------|--------|------|
| `fireworks/claude_fireworks.html` | Canvas 2D | 7种烟花形状，双画布背景，交互丰富 |
| `fireworks/gpt_fireworks.html` | Canvas 2D | 简约版烟花，含风场模拟 |
| `heart/heart_particles.html` | Three.js | 6000粒子，文字结尾"刘玉 520 快乐" |
| `heart/heart_particles_副本.html` | Three.js | 12000粒子，玫瑰+文字结尾，最复杂版本 |
| `heart/heart_particles_副本2.html` | Three.js | 9000粒子，高级心跳+文字结尾 |
| `heart/heart_particles_v4.html` | Three.js | 12000粒子，玫瑰上+文字下布局 |

## 开发命令

无需构建工具，所有文件可直接在浏览器中打开。当前无 package.json 或配置文件。

```bash
# 本地预览（用任意静态服务器）
python3 -m http.server 8080
# 然后浏览器打开 http://localhost:8080

# 或直接打开文件
open fireworks/claude_fireworks.html
open heart/heart_particles_副本.html
```

本项目暂未配置 lint、test 或构建命令。

## 技术要点

- **烟花文件**：使用 Canvas 2D API，粒子系统包含重力、拖拽、尾迹、烟雾、闪光效果。双画布（背景层+特效层）分离渲染。
- **爱心文件**：使用 Three.js r0.150.0（通过 CDN 加载 `https://cdn.jsdelivr.net/npm/three@0.150.0/build/three.min.js`），粒子系统使用 `THREE.Points` + `THREE.AdditiveBlending`。
- **架构模式**：三段式动画（汇聚 → 心跳 → 散开重组成最终形态），使用 `requestAnimationFrame` 驱动主循环。
- **最终形态**：文字（"刘玉" / "520 快乐"）或玫瑰，暗示项目为礼物性质。
- 文件名为中文（含 macOS 自动生成的"副本"后缀），UI 文本均为中文。

## 修改注意事项

- `heart/` 文件间有大量代码复用（心脏生成、粒子动画管道、心跳动画），修改时注意同步。
- Three.js 通过 CDN 引入，不经过 npm/bundler，修改库版本需同步更新所有文件中的 CDN URL。
- 没有版本控制（不是 git 仓库），变更需自行备份。