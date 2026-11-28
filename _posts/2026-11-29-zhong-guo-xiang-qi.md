---
title: 纯前端实现中国象棋（完整教程）：从规则引擎到 AI 对弈
date: 2026-11-29 13:20:00 +0800
categories: 教程
tags:
  - 中国象棋
  - JavaScript
  - Canvas
  - 游戏开发
  - AI
  - 教程
---

这篇教程手把手讲清楚：如何不依赖任何框架和库，只用原生 HTML、CSS、JavaScript 做出一个能人机对战、人人对战、还带系统教学的中国象棋。下面是做好的成品，可以边看边玩，也可以<a href="https://xiaowu-fox.github.io/chinese-chess/" target="_blank" rel="noopener">点此全屏打开</a>。

<div style="width:100%;height:720px;border:1px solid #e0d3ba;border-radius:10px;overflow:hidden;margin:18px 0;">
  <iframe src="https://xiaowu-fox.github.io/chinese-chess/" title="中国象棋在线游戏" style="border:0;width:100%;height:100%;" loading="lazy"></iframe>
</div>

## 一、整体设计：先规则，后界面

做棋类游戏最忌讳一上来就画界面。正确顺序是先把**规则引擎**做成与界面无关的纯逻辑模块，再让 AI 和界面都调用它。整个项目分成四个文件：

```text
js/
├── engine.js   # 规则引擎：棋盘、走法、将军、胜负
├── ai.js       # 人机 AI：搜索与局面评估
├── teach.js    # 教学系统：18 课数据与控制器
└── app.js      # 前端：Canvas 渲染、动画、音效、交互
```

它们之间是单向依赖：`app.js` 调用 `engine.js` 和 `ai.js`，而引擎本身不认识 DOM，这样可以直接用 Node 跑测试验证逻辑。

## 二、用二维数组表示棋盘和棋子

棋盘十条横线、九条竖线，用一个 `board[10][9]` 的二维数组表示。约定第 0 行是黑方底线、第 9 行是红方底线。

棋子用**两字符字符串**表示：第一个字符是颜色（`r` 红 / `b` 黑），第二个字符是类型。类型用英文首字母：`K` 帅将、`A` 仕士、`E` 相象、`H` 马、`R` 车、`C` 炮、`P` 兵卒。比如 `rK` 是红帅，`bP` 是黑卒。

```javascript
const ROWS = 10, COLS = 9;

function initialBoard() {
  const b = Array.from({ length: ROWS }, () => Array(COLS).fill(null));
  const back = ['R', 'H', 'E', 'A', 'K', 'A', 'E', 'H', 'R'];
  for (let c = 0; c < COLS; c++) {
    b[0][c] = 'b' + back[c];   // 黑方底线
    b[9][c] = 'r' + back[c];   // 红方底线
  }
  b[2][1] = 'bC'; b[2][7] = 'bC';   // 黑炮
  b[7][1] = 'rC'; b[7][7] = 'rC';   // 红炮
  [0, 2, 4, 6, 8].forEach(c => { b[3][c] = 'bP'; b[6][c] = 'rP'; });
  return b;
}

const colorOf = p => p ? p[0] : null;
const typeOf  = p => p ? p[1] : null;
const inBoard = (r, c) => r >= 0 && r < ROWS && c >= 0 && c < COLS;
```

## 三、规则引擎：生成每个棋子的走法

核心是 `getPieceMoves(board, r, c)`，它返回某个棋子在当前局面下的**伪合法走法**——只看棋子本身的走法，暂时不检查走完后己方主帅是否被将军。

走法统一用对象表示：`{ from: [r,c], to: [r,c], captured: 被吃棋子或null }`。

### 1. 马：蹩马腿

马走“日”字，关键是紧挨的直走方向上若有棋子就“蹩腿”。把八个方向连同对应的马腿位置列成表，逐个检查：

```javascript
function horseMoves(board, r, c) {
  const moves = [];
  // [行偏移, 列偏移, 马腿行偏移, 马腿列偏移]
  const cand = [
    [-2,-1,-1,0], [-2,1,-1,0], [-1,-2,0,-1], [-1,2,0,1],
    [ 1,-2, 0,-1], [ 1,2, 0,1], [ 2,-1, 1,0], [ 2,1, 1,0]
  ];
  cand.forEach(([dr, dc, lr, lc]) => {
    const nr = r + dr, nc = c + dc;
    if (!inBoard(nr, nc)) return;
    if (board[r + lr][c + lc]) return;  // 马腿被堵，走不动
    moves.push({ from: [r,c], to: [nr,nc], captured: board[nr][nc] || null });
  });
  return moves;
}
```

### 2. 相象：塞象眼、不能过河

相象走“田”字（斜走两格），田字中心有子即“塞象眼”，且永远不能越过楚河汉界：

```javascript
function elephantMoves(board, r, c, color) {
  const moves = [];
  [[1,1],[1,-1],[-1,1],[-1,-1]].forEach(([dr, dc]) => {
    const nr = r + dr * 2, nc = c + dc * 2;
    if (!inBoard(nr, nc)) return;
    const inOwnHalf = color === 'b' ? nr <= 4 : nr >= 5;
    if (!inOwnHalf) return;                 // 不能过河
    if (board[r + dr][c + dc]) return;      // 塞象眼
    moves.push({ from: [r,c], to: [nr,nc], captured: board[nr][nc] || null });
  });
  return moves;
}
```

### 3. 炮：隔一个棋子才能吃

炮的移动和车一样走直线，但吃子必须恰好翻过一个“炮架”。用一个 `jumped` 标志记录是否已经遇到炮架：

```javascript
function cannonMoves(board, r, c) {
  const moves = [];
  const color = board[r][c][0];
  [[1,0],[-1,0],[0,1],[0,-1]].forEach(([dr, dc]) => {
    let nr = r + dr, nc = c + dc, jumped = false;
    while (inBoard(nr, nc)) {
      const target = board[nr][nc];
      if (!jumped) {
        if (!target) moves.push({ from:[r,c], to:[nr,nc], captured:null });
        else jumped = true;                 // 遇到炮架
      } else if (target) {                  // 翻架之后遇到的第一个子
        if (target[0] !== color)
          moves.push({ from:[r,c], to:[nr,nc], captured:target });
        break;
      }
      nr += dr; nc += dc;
    }
  });
  return moves;
}
```

车是一直沿直线走到遇子为止；兵卒在未过河时只能向前，过河后才能左右横走；仕士在九宫内部斜走一格；帅将在九宫内直走一格。这些用类似的方向表即可实现，这里不再逐一展开。

## 四、将军、白脸将与合法走法

### 1. 白脸将（飞将）

帅和将不能在同一条竖线上直接照面，中间无子即视为违规：

```javascript
function kingsFacing(board) {
  const rk = findKing(board, 'r'), bk = findKing(board, 'b');
  if (!rk || !bk || rk[1] !== bk[1]) return false;
  for (let r = bk[0] + 1; r < rk[0]; r++)
    if (board[r][rk[1]]) return false;
  return true;
}
```

### 2. 判断是否被将军

找到己方主帅，再遍历所有敌方棋子的走法，看有没有能走到主帅位置的：

```javascript
function isInCheck(board, color) {
  const king = findKing(board, color);
  if (kingsFacing(board)) return true;
  for (let r = 0; r < ROWS; r++)
    for (let c = 0; c < COLS; c++) {
      const p = board[r][c];
      if (!p || p[0] === color) continue;
      const ms = getPieceMoves(board, r, c);
      if (ms.some(m => m.to[0] === king[0] && m.to[1] === king[1])) return true;
    }
  return false;
}
```

### 3. 用“试走 + 撤销”得到合法走法

前面生成的是伪合法走法。把每一步真正在棋盘上走一遍，若走完己方不再被将军，才算合法。这里用 `makeMove / undoMove` 原地走子再还原，避免反复克隆整个棋盘：

```javascript
function generateLegalMoves(board, color) {
  const legal = [];
  for (let r = 0; r < ROWS; r++)
    for (let c = 0; c < COLS; c++) {
      const p = board[r][c];
      if (!p || p[0] !== color) continue;
      getPieceMoves(board, r, c).forEach(m => {
        const rec = makeMove(board, m);
        if (!isInCheck(board, color)) legal.push(m);
        undoMove(board, rec);
      });
    }
  return legal;
}
```

有了合法走法就能判定胜负：某方没有任何合法走法时，若正在被将军就是**将死**，否则是**困毙**。

```javascript
function getStatus(board, color) {
  const moves = generateLegalMoves(board, color);
  if (moves.length === 0) return isInCheck(board, color) ? 'checkmate' : 'stalemate';
  return isInCheck(board, color) ? 'check' : 'playing';
}
```

## 五、让电脑会下棋：Negamax 与 Alpha-Beta 剪枝

### 1. 局面评估函数

AI 需要一个函数给任意局面打分，正数对红方有利、负数对黑方有利。分数由三部分组成：子力价值、位置加成、缺士缺相惩罚。

```javascript
const MATE = 60000;
const PIECE_VALUE = { K: MATE, R: 900, C: 450, H: 400, A: 200, E: 200, P: 100 };

function evaluate(board) {
  let score = 0;
  for (let r = 0; r < ROWS; r++)
    for (let c = 0; c < COLS; c++) {
      const p = board[r][c];
      if (!p) continue;
      let v = PIECE_VALUE[p[1]];
      v += positionScore(p[1], r, c);   // 位置表：过河兵、中心马、中路车炮等
      score += p[0] === 'r' ? v : -v;
    }
  return score;
}
```

位置表体现棋理：兵越深入敌方越值钱、但冲到最底线的“老兵”要减分；马在中心控制面广、在边角减分；车炮占据中路和河沿有加成。此外还要统计双方仕相是否齐全，缺士缺相意味着主帅暴露，给予扣分。

### 2. Negamax 递归搜索

中国象棋是零和博弈，双方都想最大化自己的优势。Negamax 利用“对手的坏就是我的好”，把两种视角统一成一个递归函数，再配合 Alpha-Beta 剪枝砍掉不可能影响结果的分支：

```javascript
function negamax(board, depth, alpha, beta, color) {
  if (depth === 0) {
    const s = evaluate(board);
    return color === 'r' ? s : -s;
  }
  const moves = generateLegalMoves(board, color);
  if (moves.length === 0) return -MATE;   // 无棋可走，输

  let best = -Infinity;
  for (const m of moves) {
    const rec = makeMove(board, m);
    const score = -negamax(board, depth - 1, -beta, -alpha, enemyOf(color));
    undoMove(board, rec);
    best = Math.max(best, score);
    alpha = Math.max(alpha, score);
    if (alpha >= beta) break;             // 剪枝：后面的走法不会更优
  }
  return best;
}
```

## 六、让 AI 又快又强：三项关键优化

裸的 Alpha-Beta 在深度上去后依然很慢，实战中还需要下面几项。

### 1. Zobrist 哈希与置换表

同一个局面可能经由不同走子顺序到达。给每个格子、每种棋子预先分配一个随机数，把棋盘上所有棋子的随机数异或起来，就得到局面的“指纹”（Zobrist Hash）。用哈希表（置换表）缓存已经算过的局面分数和最佳走法，遇到相同局面直接取用。走子时只需对变动的格子做几次异或，不必整盘重算。

### 2. 迭代加深与时间管理

不一次性搜固定深度，而是从深度 1 开始一层层加深，每轮都把上一轮的最佳走法作为下一轮的首选。同时设置截止时间，一旦超时就停手并返回当前最深的结果。这样无论局面多复杂，AI 都能在限定时间内出招，且不会因为想太久而卡死界面。

### 3. 静态搜索（Quiescence）

普通搜索到固定深度就停，容易出现“水平线效应”：比如最后一步正好能白吃一个子，评估却以为占了便宜，下一步就被吃回。解决办法是在叶子节点继续只对**吃子走法**往下搜，直到局面“安静”下来再评估，避免被一步假象骗到。

再配合**走法排序**（优先搜索置换表走法、吃子、杀手走法和历史走法），让好走法更早出现，Alpha-Beta 的剪枝效率会大幅提高。最终三档难度对应不同配置：入门只搜一层并加入随机扰动，业余深度 4、约 1.5 秒出招，高手深度 5 到 7、思考约 4 秒。

## 七、Canvas 绘制与动画

### 1. 逻辑坐标转像素

棋盘逻辑尺寸固定为 540×600，边距 30、格距 60、棋子半径 26。逻辑坐标和屏幕像素之间用一个函数换算：

```javascript
const MARGIN = 30, CELL = 60, RADIUS = 26;
const xy = (r, c) => [MARGIN + c * CELL, MARGIN + r * CELL];
```

### 2. 离屏缓存 + 持续渲染

棋盘的木纹、网格线、九宫斜线、楚河汉界这些静态内容只画一次，缓存到一张离屏 canvas；每帧先把它贴上去，再画动态的棋子和标记。主循环用 `requestAnimationFrame` 驱动：

```javascript
function loop(t) {
  ctx.clearRect(0, 0, W, H);
  ctx.drawImage(offscreen, 0, 0);   // 静态棋盘
  drawMarks(t);                     // 选中、提示点、将军环
  drawPieces(t);                    // 棋子（含动画）
  drawRipples(t);                   // 落子涟漪
  requestAnimationFrame(loop);
}
```

走子动画用 `easeOutCubic` 缓动函数让棋子在起点和终点之间平滑滑动；被吃的棋子在半程后缩小淡出；落子瞬间在目标点扩散一圈半透明涟漪。为了在高分屏上不发虚，canvas 按设备像素比 `devicePixelRatio` 放大，再用 CSS 缩回显示尺寸。

## 八、用 WebAudio 合成音效（零音频文件）

不引入任何 mp3，全部声音用 WebAudio 实时合成。振荡器负责有音高的音，带通滤波的白噪声负责木质敲击感：

```javascript
function tone(type, f0, f1, t, dur, vol) {
  const osc = ac.createOscillator(), g = ac.createGain();
  osc.type = type;
  osc.frequency.setValueAtTime(f0, t);
  if (f1) osc.frequency.exponentialRampToValueAtTime(f1, t + dur);
  g.gain.setValueAtTime(vol, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + dur);
  osc.connect(g).connect(master);
  osc.start(t); osc.stop(t + dur);
}
```

落子用高频短噪声模拟清脆木声，吃子降低频率、加长衰减并补第二声显得更厚重；将军是两声上行警示音；胜负各用一组上行或下行琶音。所有声音汇到一个总增益节点，一键即可静音。

## 九、教学系统：数据驱动的 18 课

教学不写死流程，而是把每节课做成一条数据，包含局面、讲解、自动演示序列和随堂练习：

```javascript
{
  title: '马',
  setup: ['...k.....', '...共 10 行，每行 9 个字符...'],
  tip: '马走日字，紧挨的直走方向有子即蹩腿……',
  sequence: [
    { from: [9,7], to: [7,6], say: '马走日字跳一步，马腿为空。' }
  ],
  challenge: {
    ask: '请让红马跳到 (7,6)。',
    accept: [{ from: [9,7], to: [7,6] }],
    hint: '先检查马腿 (8,7) 没有棋子。',
    success: '马跳连环，走法正确。'
  }
}
```

`setup` 用直观的字符串描述局面：大写字母是红子、小写是黑子、点号为空，由一个解析函数转成棋盘数组。自动播放时按 `sequence` 逐步走子并显示旁白；随堂练习把玩家的走法与 `accept` 比对，答错给提示、答对才通过。18 课分为基础走子 8 课、经典杀法 7 课、常见开局 3 课，其中杀法的终局都用脚本验证为真正将死，避免教错。

## 十、移动端适配

手机端主要解决四个问题：

1. **禁止意外缩放**：viewport 加上 `maximum-scale=1.0, user-scalable=no`，并开 `viewport-fit=cover` 适配刘海屏。
2. **统一输入**：用 Pointer Events 同时处理鼠标和触摸，触摸时 `preventDefault` 并设置 `touch-action: none`，防止走子带动页面滚动。
3. **安全区**：用 `env(safe-area-inset-*)` 让内容避开刘海和圆角。
4. **响应式布局**：媒体查询在窄屏时把侧边栏移到棋盘下方，改为纵向排列。

```html
<meta name="viewport"
      content="width=device-width, initial-scale=1.0, maximum-scale=1.0,
               user-scalable=no, viewport-fit=cover">
```

## 小结与源码

整套游戏的关键是**把规则引擎独立出来**，再在其上叠加搜索 AI、Canvas 界面和数据驱动的教学。逻辑与界面解耦后，每个模块都能单独测试，也方便后续扩展。

- 在线试玩：<https://xiaowu-fox.github.io/chinese-chess/>
- 完整源码：<https://github.com/xiaowu-fox/chinese-chess>

把仓库推送到 GitHub 并开启 Pages 即可免费上线，具体搭建步骤可以参考我之前的《[用 GitHub Pages 从零搭建个人博客](/posts/2026/11/27/github-bo-ke-jiao-cheng.html)》。
