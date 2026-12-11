# books/algebra-3 — 代数 第三册

**Why this file:** score 12（72 个文件、chapters 13k 行、33 个图模块、独立分册）。

## OVERVIEW
《数理化自学丛书·代数》第三册：不等式、函数和它的图像、一次函数、二次函数、有理指数的幂函数、指数函数和对数函数、常用对数、指数方程和对数方程、数列，共 9 章，原书 p.1–384。33 个章文件按原书页段切分，`main.typ` 按页序 include。

## WHERE TO LOOK

| Task | Location | Notes |
|---|---|---|
| 章正文 | `chapters/chNN*.typ` | 9 个 `= 章名`；ch01、ch04、ch09 各五段（a–e），ch07 四段，其余 2–3 段 |
| 插图 | `figures/figN<段>-*.typ` | 32 个 `.typ` + 1 张 `fig9-5.png`；一个文件是一「图族」，不是一幅图 |
| 章末提要图标 | `figures/fig5C-summary.typ`、`fig6C-summary.typ` | `icon-lin/inv/sq/sqrt/cube/croot`、`cross-arrows`，供提要表用 |
| 总复习题、答案 | `appendix/review.typ`、`answers.typ` + `answers-b.typ` | p.359–367、p.368 起 |

**`main.typ` 的 include 顺序不是章号顺序**：`ch04e.typ`（p.173–178 §4·8）排在 `ch04d.typ`（p.178 本章提要）之前。改动 include 顺序会打乱节号/图号断言。

## CONVENTIONS（本册特有）
- 图导入用**根路径** `/books/algebra-3/figures/…`；唯一例外是 `ch01d.typ` 的 `../figures/fig1-22.typ`。
- 星号节不写 `==`，写 `#heading(level: 2, numbering: star-heading-numbering)[…]`；习题用 `#exercise("9·5", star: true)`。
- 局部辅助最多（67 个 `#let`）：`rtab` 在 9 个文件里各定义一次且签名略有出入；另有 `atab/utab/gtab/stab/ptab/mtab/vtab/ftab` 等三线表构造器。
- 模板把表头行涂成白字深底，本册每个表格构造器都显式复位：`#set table(fill: none)` + `#show table.cell: set text(fill: black)`。新加表格照抄这套。
- 图里的 `k`（cm/像素）逐文件重写，取值 0.0088–0.032 cm（对应 130/200/300 dpi 页面），没有共享常量。

## ANTI-PATTERNS（本册特有）
- **`just chapter algebra-3 9` 只编 `ch09.typ`**，`ch09b–ch09e` 会被静默漏掉；整章用 `just solo algebra-3 "ch09.typ ch09b.typ ch09c.typ ch09d.typ ch09e.typ"`。
- 仍有 **2 处 `#unclear`**：`chapters/ch08.typ:122`（指数 3）、`appendix/review.typ:42`（分母末位）。`just todo algebra-3` 会报。
- 唯一 `#dnote` 在 `chapters/ch02.typ:25`（比重→密度），是 TERMINOLOGY 要求的，不要删。
- `#fig("X·Y", fig())[…]` 的图题一律为空 `[]`，图题在正文里；第一参数必须等于自动图号，插/删一幅图会让后面全部报错。

## COMMANDS（只列与常规不同的）
- 单章多段：`just solo algebra-3 "ch01.typ ch01b.typ ch01c.typ ch01d.typ ch01e.typ" --ch 1`。
- 量图坐标：`just scan algebra-3 178-181 200 100` 出带坐标网格的原书页。
