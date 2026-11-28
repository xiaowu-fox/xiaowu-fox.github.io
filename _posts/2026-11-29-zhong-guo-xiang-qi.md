---
title: 我用纯前端做了个中国象棋：能教学、能人机、还能双人对弈
date: 2026-11-29 13:20:00 +0800
categories: 项目
tags:
  - 中国象棋
  - JavaScript
  - Canvas
  - 游戏开发
  - 前端
  - AI
---

这是一个零依赖、零构建的中国象棋网页游戏，浏览器打开即玩，手机和电脑都适配。下面这个窗口里就能直接下，也可以<a href="https://xiaowu-fox.github.io/chinese-chess/" target="_blank" rel="noopener">点此在新窗口全屏打开</a>。

<div style="width:100%;height:720px;border:1px solid #e0d3ba;border-radius:10px;overflow:hidden;margin:18px 0;">
  <iframe src="https://xiaowu-fox.github.io/chinese-chess/" title="中国象棋在线游戏" style="border:0;width:100%;height:100%;" loading="lazy"></iframe>
</div>

## 都有什么

- **人机对战**：三档难度，可选择执红先行或执黑后行，界面会显示 AI 的搜索深度、评估局面数和思考用时
- **人人对战**：同一台设备上两人轮流落子
- **象棋课堂（18 课）**：从认识棋盘、各棋子走法，到经典杀法和常见开局，每课都有讲解、自动演示和随堂练习
- **完整规则**：蹩马腿、塞象眼、炮架翻山、九宫限制、兵卒过河、白脸将、将军 / 将死 / 困毙全部覆盖
- **对局辅助**：合法走法提示、上一步高亮、将军红环、中文记谱、悔棋、翻转视角

## 动画和音效

棋子走子是沿网格平滑滑动的，被吃的棋子会缩小淡出，选中时有金色脉冲环，落子会荡开一圈涟漪。

音效用 WebAudio 实时合成，没有任何音频文件：落子是木质敲击声，吃子更厚重，将军有警示音，胜负各有一段琶音，还能一键静音。

## 技术实现

整个项目只用原生 HTML、CSS 和 JavaScript，分成四个部分：

- **规则引擎 `engine.js`**：独立封装走法生成、将军与胜负判定，还支持用字符串直接解析教学局面
- **AI `ai.js`**：Negamax 负极大值 + Alpha-Beta 剪枝 + Zobrist 置换表 + 迭代加深 + 吃子静态搜索（Quiescence）+ 杀手走法与历史启发，评估结合子力、位置和缺士缺相惩罚
- **教学 `teach.js`**：18 课的数据与教学控制器，六个杀法的终局都经脚本验证为真正将死
- **交互 `app.js`**：Canvas 持续渲染、WebAudio 音效、异步走棋流程

棋盘用 Canvas 绘制，`requestAnimationFrame` 持续渲染，静态盘面离屏缓存，并按设备像素比适配高分屏。

## 移动端

手机上打开会锁定页面缩放，触摸操作不会带动页面滚动，还做了刘海屏安全区适配；屏幕变窄时侧栏会自动移到棋盘下方，变成纵向布局。

## 地址

- 在线试玩：<https://xiaowu-fox.github.io/chinese-chess/>
- 源码仓库：<https://github.com/xiaowu-fox/chinese-chess>

欢迎找我下棋，看看能不能下赢高手档。
