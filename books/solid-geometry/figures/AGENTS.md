# 立体几何插图（figures/）

107 个 `.typ` + 2 张 PNG，导出 487 个 `fig-*`。每段一个 `X-base.typ` 工具库，其余文件按图号区间或原书页装订。坐标是 **200 dpi** 扫描页像素（页宽约 1000 px）、y 向下，`k = 0.0152cm`（16 个 base 各写一遍）。

## 装订方式

| 文件名式 | 例 | 内容 |
|---|---|---|
| `<字母>-<节>-<起>to<止>.typ` | `A-1-13to16.typ` | 一段图号区间（3–14 幅） |
| `<字母>-base.typ` | `K-base.typ` | 本段工具库（`k` + 前缀助手），同段文件 `#import "X-base.typ": *` |
| `<字母>-ex*.typ` | `B-ex.typ`、`E-ex1-25a.typ` | 习题图，按习题号命名 |
| `D-p<页>.typ` | `D-p59.typ` | 第 1 章 D 段按原书页装订（该段图密集且跨节） |
| `I2-` / `J2-` | `I2-fill.typ`、`J2-2-55to63.typ` | 缺页补录图：400 dpi / 300 dpi 补录本坐标，自带缩放说明 |

## 契约

- 导出固定 `#let fig-<字母>-<章>-<号>(width: N * k) = px-canvas(w, h, origin: (ox, oy), width: width, (p, u) => { import cetz.draw: *; … })`。子图加 `a/b/c` 后缀；多联图另有零参数聚合器，例如 `fig-G-2-1() = G1parts(fig-G-2-1a(), fig-G-2-1b(), …)`，用 `plainfig` 排 (1)(2)… 小题注。
- 章文件 `#import "/books/solid-geometry/figures/<文件>.typ": *`，再 `#fig("2·1", fig-G-2-1(), [])`；**不要**在章里传 `width:`。
- `origin` 是该图在页面上的左上角像素，`k` 把像素换成 cm——所有内部坐标就是照页图读到的数。`B-base.typ` 另给 `bc(ox, oy, sc, w, h, width:, draw)`：用 `crop-view` 的放大倍率 `sc` 在放大图上量点，由 `bc` 换回页坐标。
- 线型取 `geo.typ` 的 `lw`/`lt`/`lb`/`dsh`；原书加粗轮廓用 `lb`（助手 `tseg`/`tpoly`），隐藏边与辅助线用虚线。顶点标注是数学 `lbl(p, pt, $A_1$, dir: "c", d: …)`，图内中文用 `tt[…]`。
- 位图只有两处：`A-1-1.png`、`B-fig1-29.png`，经 `pimg(p, u, "/books/solid-geometry/figures/….png", (x0, y0, x1, y1))` 放入；原文字已涂掉、改用 CeTZ 标。

## ANTI-PATTERNS

- 不要改导出名、不要删「看似没人用」的子图：`G-2-1a`、`J-2-70a…e` 由同文件聚合器调用，章文件按名调用，改名即断链。
- 不要合并或重命名 `X-base.typ`：同段 4–13 个文件 `import *`；`lerp`/`isect`/`tseg`/`tpoly` 在 F/G/K-base 各有一份是**有意的重复**（每章只引一组），不是待清理的冗余。
- 改 `k` 等于缩放整段所有图；同段只在 base 里定义一次，别在单幅图里另写比例。
- 补录图（I2/J2）的页宽与底本不同（980 px / 736 px），不能套 0.0152cm；照各文件头的 dpi 与「按原图约 1.4 倍」说明。
- 图内文字不得留在位图、坐标只从 `--grid` 页图或 `crop-view` 量（通用规则见根 AGENTS.md）。

## HOTSPOTS

`K-2-82to91.typ`（正多面体：3D 投影 + 按面朝向自动判虚实）、`K-base.typ`（`krot`/`kpoly3`/`kfaces`）、`L-base.typ`（圆锥/圆台/旋转体轮廓，29 个助手）、`B-base.typ`（`hatch` 扫描线填充）。`px-canvas` 454 次调用，`lbl` 是最热标注入口。

## 量坐标

```bash
just scan solid-geometry 208-213 200 100      # build/pages/*-grid.png，网格数字是真实页像素
just crop-view solid-geometry 265 "150,350,800,700" build/pages/f265.png 200 2 25
just crop solid-geometry 59 "x0,y0,x1,y1" books/solid-geometry/figures/x.png --blank x0,y0,x1,y1
```
