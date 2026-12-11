# 三角插图（figures/）

18 个 `.typ` + 5 张 PNG，导出 139 个 `fig-*`。按章或原书页段分包，`c2a-base.typ`、`c5-base.typ` 是段内工具库。坐标是 200 dpi 扫描页像素（页宽约 1271 px）、y 向下，`k = 0.012cm`。

## 分包

| 文件 | 内容 |
|---|---|
| `c1-figs.typ` | 第 1 章 26 幅，含习题小图 `fig-c1-q6`/`q17`/`q18` |
| `c2a-base.typ` + `c2a-p41-43`/`p45-48`/`p50-52`/`p54-58`/`p61-64`.typ | 第 2 章前段按原书页段拆五个文件 |
| `c2b-figs.typ` | 图 2·25、2·26 |
| `c3-circles.typ` / `c3-graphs.typ` | 单位圆与函数图像（`c3-graphs` 按方程计算，不描像素） |
| `c4-figs.typ` | 加法定理 3 幅 |
| `c5-base.typ` + `c5-fig5-1to11`/`5-12to19`.typ | 斜三角形解法 |
| `c6-figs.typ` | 对数解三角形 + 复习题图 `fig-c6-r13`/`r16`（PNG） |
| `c7-figs.typ` / `c8-figs.typ` / `r-fig.typ` | 反三角函数、三角方程、总复习题图 |

## 契约

- 导出 `#let fig-<章>-<号>(width: N * k) = px-canvas(w, h, origin: (x, y), width: width, (p, u) => { import cetz.draw: *; … })`；章文件 `#import "…/cN-figs.typ": *` 后以 `fig-cN-…()` 调用，不传 `width:`。
- `origin` 取该图页面左上角像素，内部坐标直接读 `--dpi 200 --grid 100` 页图，不做换算。
- `c2a-base.typ` 给 `c2a-pol`（极坐标点）、`c2a-axes`（带箭头坐标轴 + `x`/`y`/`O` 标注）、`c2a-tab`；`c5-base.typ` 给 `c5-on`/`c5-dist`/`c5-ang`。同段图文件一律 `#import "c2a-base.typ": *`。
- 标注是 Typst 数学（`lbl(p, pt, $A$, dir: "nw")`），图内中文用 `tt[…]`，线型取 `geo.typ` 的 `lw`/`lt`/`lb`/`dsh`。
- 写实插画保留裁剪二值化 PNG（`c1-fig1-17.png`、`c1-tree1-18.png`、`c6-r13.png` 等），原文字已涂掉、改用 CeTZ 标。
- 每个文件头写明所辖图号、原书页、渲染 dpi。

## ANTI-PATTERNS

- 不要改导出名：章文件 `import *` 后按名调用，改名即断链。
- 不要跨段套用别人的 `k`：页宽随扫描变（本册 0.012，个别文件 0.0118），值必须来自同一段的 base。
- 计算类图（`c3-graphs`、`c4-figs`）按方程与角度画，网格刻度按原图量取后在注释里说明；不要改成描像素。
- CeTZ 内变量别叫 `fill`/`stroke`/`line`/`circle`/`arc`/`content`/`group`；点线样式名 `dotted`，虚线用 `dseg`。
- 图内文字不得留在位图、坐标只从 `--grid` 页图或 `crop-view` 量（通用规则见根 AGENTS.md）。

## 量坐标

```bash
just scan trigonometry 60-64 200 100
just crop-view trigonometry 432 "150,350,800,700" build/pages/p432.png 300 3
just chapter trigonometry 3                   # 连图预览本章
```
