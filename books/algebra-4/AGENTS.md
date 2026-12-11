# books/algebra-4 — 代数 第四册

**Why this file:** score 12（45 个文件、chapters 8.2k 行、独立分册）。丛书级规则在根 `AGENTS.md`。

## OVERVIEW
《数理化自学丛书·代数》第四册：排列和组合、数学归纳法、二项式定理、复数、方程论初步、二阶和三阶行列式，共 6 章，原书 p.1–241。6 章切成 28 个文件，`main.typ` 按顺序 include。

## WHERE TO LOOK

| Task | Location | Notes |
|---|---|---|
| 章正文 | `chapters/chNN*.typ` | 6 个 `= 章名`；第 5 章最碎：`ch05` + `ch05b`…`ch05i` 共 9 个文件 |
| 插图 | `figures/*.typ` | 12 个文件；`fig4-common.typ` 是被 4 个图文件通配导入的共享图元库 |
| 竖式、综合除法 | `figures/fig5-longdiv.typ` | 导出 `longdiv`、`syn`、`cellsof`，被 ch05、ch05c、ch05d、ch05f、ch05h 共用 |
| 总复习题、答案 | `appendix/review.typ`、`answers.typ` | p.226–230、p.231–241（无 `answers-b`） |

章起页（原书）：1 p.1、2 p.41、3 p.58、4 p.86、5 p.138、6 p.195。原书 p.n = 扫描页序 n+6（offset 6），原书页码 = 合集页码 − 1155。

## CONVENTIONS（本册特有）
- 图导入用**根路径** `/books/algebra-4/figures/…`。`fig4-common.typ` 提供 `k/ar/ar2/tt/wbox/axw/vw/pdot/dirang`，其中 `pdot`/`dirang` 与 `common/geo.typ` 同名但各自独立，互不影响。
- 文件级辅助：`sys-tag`、`dt`、`dd`、`fr`、`cs`、`sysn`、`corr`、`pl`、`atab`、`dots-row`、`bf`。`dt/fr/cs/sysn` 在 `ch06.typ`、`ch06b`、`ch06c`、`ch06d` 里逐字重复，改一处只影响一个文件。
- 行列式图 `fig6-det2/det3/minor` 各自重写 `k/tt/ar`，样式改动要逐文件同步。
- 复数平面图 `fig4-13.typ` 用角弧辅助 `along`，导出 fig-4-13…4-17。

## ANTI-PATTERNS（本册特有）
- **`just chapter algebra-4 5` 只编 `ch05.typ`**，`ch05b–ch05i` 全部漏掉；整章用 `just solo algebra-4 "ch05.typ ch05b.typ … ch05i.typ" --ch 5`。
- 本册 `#unclear`/TODO 为 0，但 `#dnote` 有 1 处：`chapters/ch04c.typ:151`（公斤力→牛顿），是 TERMINOLOGY 要求，不要删。
- `appendix/answers.typ` 的 `#answers("x·y")` 与章内 `#exercise("x·y")` 必须同串；本册 70 题对 63 条答案（原书只列有答案的题，题号不连续，照录）。
- `main.typ` 把行内公式强制 display，是照原书整号分式，不要改。

## COMMANDS（只列与常规不同的）
- 单章多段并出图：`just solo algebra-4 "ch05.typ ch05b.typ" --ch 5 --sec 1 --fig 1 --png 1-3`。
