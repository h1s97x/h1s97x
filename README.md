<!--
**h1s97x/h1s97x** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->
[<img align="left" width="390" alt="🦑" src="https://gist.githubusercontent.com/h1s97x/1b64184fcfdbc564141eb8fe11433154/raw/general.svg">](#)
[<img align="right" width="390" alt="🦑" src="https://gist.githubusercontent.com/h1s97x/1b64184fcfdbc564141eb8fe11433154/raw/steam.svg">](#)

[<img width="100%" height="1" alt="🦑" src="https://gist.githubusercontent.com/lowlighter/3c6eaedf50273adfb7a510822672f570/raw/placeholder.svg">](#)

[<img align="left" width="390" alt="🦑" src="https://gist.githubusercontent.com/h1s97x/1b64184fcfdbc564141eb8fe11433154/raw/medias.svg">](#)
[<img align="right" width="390" alt="🦑" src="https://gist.githubusercontent.com/h1s97x/1b64184fcfdbc564141eb8fe11433154/raw/achievements.svg">](#)

<!-- 行间占位图把街机分组整体推到第二行两张卡的浮动范围之下，避免标题和说明被挤进两卡之间的窄缝 -->
[<img width="100%" height="1" alt="🦑" src="https://gist.githubusercontent.com/lowlighter/3c6eaedf50273adfb7a510822672f570/raw/placeholder.svg">](#)

---

<h2 align="center">🕹 街机贡献卡片</h2>

<p align="center">
  同一份 GitHub 年度贡献格（<b>一列 = 一周，一行 = 一天</b>）交给一整组街机玩法重新演绎，全部集中在这里：<br>
  太空射击（space-invaders）+ 8 个 <code>contrib-arcade</code> 玩法（贪吃蛇 + 7 张街机卡片）。<br>
  每张 SVG 卡片都有浅色 / 深色两套，随系统主题自动切换。
</p>

**Space Invaders** — 把一年的活跃日历变成太空射击动画：有活跃的日期就是一个敌人（亮度越高越难打），飞船从底部逐个清场

<p align="center">
  <img src="game.gif" alt="h1s97x's GitHub space shooter game">
</p>

**Snake** — 贪吃蛇从尾部一路吃过去，走过的格子逐个亮起，最后吐出这张会动的 SVG

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="snake.svg">
    <img alt="github contribution snake" src="snake.svg">
  </picture>
</p>

**Pac-Man** — 吃豆人吃掉贡献格，幽灵在后面追赶

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/pacman-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/pacman.svg">
    <img alt="Pac-Man contribution card" src="assets/pacman.svg">
  </picture>
</p>

**Breakout** — 小球弹跳击碎贡献砖块

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/breakout-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/breakout.svg">
    <img alt="Breakout contribution card" src="assets/breakout.svg">
  </picture>
</p>

**Galaga** — 战机发射激光清理贡献格

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/galaga-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/galaga.svg">
    <img alt="Galaga contribution card" src="assets/galaga.svg">
  </picture>
</p>

**Puzzle Bobble** — 彩色泡泡消除同色贡献格簇

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/puzzle-bobble-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/puzzle-bobble.svg">
    <img alt="Puzzle Bobble contribution card" src="assets/puzzle-bobble.svg">
  </picture>
</p>

**Bomberman** — 炸弹人炸开贡献格

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/bomberman-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/bomberman.svg">
    <img alt="Bomberman contribution card" src="assets/bomberman.svg">
  </picture>
</p>

**Minesweeper** — 扫雷求解器翻开安全格、标记必雷格

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/minesweeper-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/minesweeper.svg">
    <img alt="Minesweeper contribution card" src="assets/minesweeper.svg">
  </picture>
</p>

**Tetris** — 下落方块与贡献格对齐消除

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/tetris-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/tetris.svg">
    <img alt="Tetris contribution card" src="assets/tetris.svg">
  </picture>
</p>

> 🛠 太空射击由 [space-invaders](https://github.com/h1s97x/space-invaders) 生成（`game.gif`）
>
> 🛠 贪吃蛇与 7 张街机卡片由 [contrib-core](https://github.com/h1s97x/contrib-core) 的渲染器生成，每个玩法另有一个只转发参数的薄壳仓 `contrib-arcade-<game>`（贪吃蛇对应 [contrib-arcade-snake](https://github.com/h1s97x/contrib-arcade-snake)）
>
> 太空射击（3 点 UTC）与贪吃蛇（6 点 UTC）每天由 GitHub Actions 定时刷新；7 张街机卡片目前按 contrib-core 版本手动重新生成
