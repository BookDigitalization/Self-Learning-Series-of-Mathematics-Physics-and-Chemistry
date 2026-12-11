# books/algebra-1 — 代数 第一册

**Why this file:** score 12（25 个文件、chapters 9.6k 行、独立分册）。丛书级规则在根 `AGENTS.md`，这里只记第一册不同的地方。

## OVERVIEW
《数理化自学丛书·代数》第一册：有理数、代数式、整式、因式分解、分式、比和比例，共 6 章，原书 p.1–278。`main.typ` 依次 include 8 个章文件、3 个附录文件。

## WHERE TO LOOK

| Task | Location | Notes |
|---|---|---|
| 章正文 | `chapters/chNN.typ` | 只有 `chNN.typ` 带 `= 章名`；`ch01b.typ`(p.36–76)、`ch03b.typ`(p.136–173) 是续篇，无章标题 |
| 插图 | `figures/*.typ` | 一个文件是一个「图族」：`routes.typ` 出 fig-1-5、1-9…1-14；`numlines.typ` 出 fig-1-3/1-4/1-6/1-8 |
| 位图 | `figures/thermo.png`、`fig1-2.png` | 全册仅此两张；`thermo.typ` 的 `ruler` 在内部嵌入 `fig1-2.png` |
| 总复习题、答案 | `appendix/review.typ`、`appendix/answers.typ` | 原书 p.279–284、p.285–302 |
| 字母表附表 | `appendix/appendix1.typ` | 原书 p.303–304，一个表 |
| 核对、改订台账 | `CHECKLIST.md`、`REVISIONS.md` | 先登记，再改源码 |

章页界：ch01 p.1–36、ch01b p.36–76、ch02 p.77–94、ch03 p.95–136、ch03b p.136–173、ch04 p.174–210、ch05 p.211–257、ch06 p.258–278。原书 p.n = 扫描页序 n+6（`scripts/math-volumes.json` offset 6）。

## CONVENTIONS（本册特有）
- 图导入用**相对路径** `#import "../figures/x.typ": …`，且可以出现在正文中间（`ch01.typ` 第 264 行起），按叙述顺序分组。
- 局部辅助函数每个章文件顶部各写一份：`q2`、`cols`、`rt`、`ju`（ch01/ch03b/ch05/ch06 各有重定义）、`vgrid`/`vert`（ch03）、`longdiv`/`cellsof`（ch03b）、`tree-grid` 与两棵手搭的分类树（ch01b）。改一个文件不影响别的文件。
- 表格是手写 `table(…)` + 显式 `table.hline/vline`，不用 `#tab`。
- `===` 只用了 3 次（ch01 两次、ch05 一次），是不编号小标题。

## ANTI-PATTERNS（本册特有）
- **`chapters/ch01.typ` 的头部注释已过时**：写着「只录入到 §1·1（p.9）」，实际已到 p.36。以正文和 `// p.N` 标记为准。
- **`just todo algebra-1` 干净，不等于本册已核对完**：27 条存疑记在 `CHECKLIST.md` 的 `☐` 行里，源码没有 `#unclear`。发版前必须人工过一遍 CHECKLIST。
- `appendix/answers.typ` 用 `#answers("x·y")` 硬编码题号，与章内 `#exercise("x·y")` 一一对应；改题号必须两处同改。
- `main.typ` 的 `#show math.equation.where(block: false): it => math.display(it)` 是照原书整号分式的**有意**设置，不要改回行内。
- `fig1-2.png` 里仍带倾斜刻度数字 200/150/100/50（已记入 CHECKLIST），不要偷偷修图。

## COMMANDS（只列与常规不同的）
- `just chapter algebra-1 3` 只编 `ch03.typ`，**编不出** `ch01b`/`ch03b`；续篇用 `just solo algebra-1 "ch01.typ ch01b.typ" --ch 1 --sec 1 --fig 1`。
