# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

单文件桌面番茄钟应用，纯 HTML/CSS/JS 实现，无需构建或依赖安装。

## 开发方式

```
# 直接在浏览器中打开即可运行
start pomodoro.html
```

没有构建步骤、lint 或测试套件。修改后刷新浏览器即可看到效果。

## 架构要点

整个应用在一个 HTML 文件中，分为三块：`<style>` 中的 CSS 变量主题系统、`<body>` 中的 DOM 结构、`<script>` 中的 IIFE 逻辑。

**状态管理**：`state` 对象持有 `mode`（`work`/`break`）、`status`（`idle`/`running`/`paused`）、`remainingSeconds` 和 `totalSeconds`。所有状态变更通过 `refreshUI()` 统一渲染。

**主题**：CSS 自定义属性定义在 `:root`（亮色）和 `[data-theme="dark"]`（暗色）中。JS 通过切换 `<body>` 的 `data-theme` 属性来控制主题，选择持久化到 `localStorage`。

**进度环**：SVG `<circle>` 使用 `stroke-dasharray` 设置为圆周长（`2π × 120 ≈ 753.98`），通过 `stroke-dashoffset` 控制进度。环从 12 点方向开始（SVG 旋转 -90 度）。

**通知**：时间到时通过 Web Audio API 生成三声提示音（无需音频文件），同时发送 Browser Notification API 桌面通知。

**持久化**：所有数据（设置、任务列表、今日统计、主题偏好）通过 `localStorage` 存储。统计按日期分区，跨天自动归零。

**键盘快捷键**：空格键 = 开始/暂停，R 键 = 重置（仅在非输入框焦点时生效）。
