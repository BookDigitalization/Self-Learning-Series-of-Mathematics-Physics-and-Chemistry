# 解析几何插图（figures/）

29 个 `.typ` + 3 张 PNG，导出 371 个 `fig-*`。一个 `X-figs.typ` 装一个录入段的全部图（段字母 ≠ 章号）；`D-base.typ` 是 D 段共用基座。

## 分段

| 文件 | 内容 |
|---|---|
| `A-figs`…`Z-figs.typ` | 各段图；章文件的 `#import` 决定取哪几个 |
| `AA-figs.typ` | 答案册插图（p.478–490），27 个导出，按方程计算作图 |
| `D-base.typ` + `D-figs1`/`D-figs2` | 第 1 章 D 段拆两文件，共用 43 行基座（`k`、`D-axes`、`D-dash`、`D-arrtab`） |
| `P-4-46.png` `P-4-47.png` `R-4-74.png` | 写实插画裁剪位图 |

## 契约

- 导出 `#let fig-<段>-<章>-<号>(width: N * k)`；子图加 `a/b/c` 后缀，答案图 `fig-AA-…`，复习图 `fig-R-sum-*`。
- `k` 逐文件定义、随页宽变：`0.014`/`0.0145`/`0.0149`/`0.0152`/`0.019cm`（8 个文件 0.0152，6 个 0.0145）。**不要跨文件沿用别人的 `k`**。
- 两类画法并存：像素描图（`px-canvas` + 200/150 dpi 页坐标）与**按方程计算**（`P-figs` 抛物线族、`X`/`Y-figs` 极坐标、`Z-figs` 数据曲线、`AA-plot`）。计算类不描像素，网格与刻度按原图量取后在注释里说明。
- 每文件头写图号范围、原书页、渲染 dpi、`k`；每幅图前有 `// ───────── 图 1·16（p.15）─────────` 分隔注释。
- 标注用 `lbl`（数学），线型取 `geo.typ` 的 `lw`/`lt`/`lb`/`dsh`。

## ANTI-PATTERNS

- `fig-R-4-74-a`、`fig-W-6-19a/b/c` 看似无人调用，实为同文件内聚合器使用——删除前先搜本文件。
- `D-base.typ` 一改同时打到 `D-figs1`、`D-figs2`（两文件都由 `ch01d.typ` 引入）。
- `AA-figs.typ`、`X-figs.typ` 不走 `px-canvas`（用 `cetz.canvas` 直画），改画布 API 时别漏这两个。
- 图内文字不得留在位图、坐标只从 `--grid` 页图或 `crop-view` 量（通用规则见根 AGENTS.md）。

## 量坐标

```bash
just scan analytic-geometry 46-47 200 100
just crop-view analytic-geometry 267 "150,350,800,700" build/pages/f267.png
just chapter analytic-geometry 1
```
