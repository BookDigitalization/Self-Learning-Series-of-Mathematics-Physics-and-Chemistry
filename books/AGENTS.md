# books/ — 分册源码

12 个分册结构相同：`main.typ` + `chapters/` + `figures/` + `appendix/` + `CHECKLIST.md` + `REVISIONS.md`。
样式、组件、字体全部来自 `../common/series.typ`；本目录只放各册内容。

## 分册一览

| 目录 | 书名 | 章文件 | 图文件 / PNG | 未决标记 |
|---|---|---|---|---|
| algebra-1 | 代数 第一册 | 8 | 9 / 2 | 0 |
| algebra-2 | 代数 第二册 | 11 | 19 / 0 | 3 `#unclear` |
| algebra-3 | 代数 第三册 | 33 | 32 / 1 | 2 `#unclear` |
| algebra-4 | 代数 第四册 | 28 | 12 / 0（段内 helper 在 `fig4-common.typ`） | 0 |
| analytic-geometry | 平面解析几何 | 25 | 29 / 3 | 0 |
| geometry-1 | 平面几何 第一册 | 21 | 89 / 39 | 1 TODO |
| geometry-2 | 平面几何 第二册 | 19 | 77 / 6 | 0 |
| physics-1 | 物理 第一册 | 15 | 307 / 202（多为单图一文件） | 2 处 `unclear(`（图内） |
| physics-2 | 物理 第二册 | 11 | 158 / 143 | 4 `#unclear` |
| physics-3 | 物理 第三册 | 12 | 149 / 108（`bk-figs.typ` 书末图库、`fig5-lib.typ` 的 `bitfig`） | 5 `#unclear`、2 TODO |
| solid-geometry | 立体几何 | 16 | 107 / 2 | 0 |
| trigonometry | 三角 | 9 | 18 / 5 | 0 |

## 结构

`main.typ`：`#import` series → `#show: series-book.with(title:, volume:)` → `front-matter` → `tableofcontents` → `main-matter` → `#include` 各章 → `back-matter` → `#include "appendix/*"`。
首行注释写扫描来源、切册方式、页码偏移（数学册形如"原书 p.n = 页序 n+8"），改页码换算先读它。

- `chapters/chNN.typ` 一章一文件；一章过长时按原书页界续写 `chNNb/c/d/e.typ`，续篇**不写** `= 章名`（章号、节号、图号都靠前文的计数器）。
- `#include` 顺序 = 原书页序，不是章号序（algebra-3 的 `ch04e.typ` 排在 `ch04d.typ` 之前）。
- `appendix/review.typ` 总复习题、`answers.typ` 习题答案，过长再 `answers-b.typ`；续件不另起一级标题。

## 各册特有的做法

- **续篇不能单独编**：`just chapter` 只认 `chNN.typ`；续篇用 `just solo <book> "ch01.typ ch01b.typ" --ch 1 --sec 5 --fig 12`，flag 值是"进入该文件前"的计数器值。
- **附录答案体例**：只列原书有答案的题，题号不连续照录；题号后的 "." 是题号标点、不是句末标点，不改；`#answers("x·y")` 必须与正文 `#exercise` 编号字符串一致，否则编译报错。
- **插图的文件粒度按册而不同**：物理第一册基本一幅图一个 `figures/figX-Y.typ`；其余各册多是按章/节/页段分组的图库（`fig2-numline.typ`、`numlines.typ`、`O-5-6to8.typ`、`A-figs.typ`、`bk-figs.typ`），段内工具放 `*-base.typ`。几何类各册的坐标 dpi 与 `k` 按册/文件不同（geometry-1 200 dpi、geometry-2 120 dpi，两者 `k = 0.0152cm`；solid-geometry、trigonometry 200 dpi，三角 `k = 0.012cm`；analytic-geometry 逐文件 `k`），工具来自 `common/geo.typ`，重测坐标必须用文件头声明的同一 dpi。写实插画是裁剪二值化 PNG，用 `image()` / `bitfig()` / `pimg()` 放进画布，图中文字仍用 CeTZ 补。
- **各册 main.typ 自带 show 规则**，别删：全部 12 册都有 `math.equation.where(block: false): it => it + sym.wj`（标点不落行首）；数学各册（代数、几何、三角、解析几何、立体几何）另加 `math.display(it)` + `top-edge/bottom-edge: "bounds"`（行内分式按整号大小撑行高）。新册照同类册复制。
- **表头**：bookly 的表头是深底白字，与原书不符的册在章内本地 `#set table(fill: none)` + `#show table.cell: set text(fill: black)` 覆盖；`rtab` 一类表格 builder 是各册私有 helper，可保留。

## WHERE TO LOOK

| 任务 | 位置 |
|---|---|
| 改版式、组件、字体、编号 | `../common/series.typ`（不在本目录） |
| 某处存疑／看不清 | 该册 `CHECKLIST.md`（状态 ☐/✔/保留） |
| 某处改动依据 | 该册 `REVISIONS.md` |
| 页码换算、扫描路径 | 该册 `main.typ` 首行注释 + `scripts/math-volumes.json` |
| 录入/改订流程 | `.agents/skills/digitize-book/` |

## 禁止

- 不 `#import "@preview/bookly"` 或任何模板包；只用 `"/common/series.typ"`。
- 不在章文件重定义 `series.typ` 已有的 `ju fen dou rt mx cols gap eqno eqsys …`。
- 不改 `#exercise("x·y")` 的编号串与标题文字来"对齐"答案——那是答案的错，改答案。
- 不把 `CHECKLIST.md` 里标"保留"的存疑当错字改掉。
- 未消除的 `#unclear`／TODO 不得进 tag：先 `just todo <book>` 看清单。注意 `just todo` 的模式是 `#unclear` 与 `unclear[`，图文件里 CeTZ `content()` 内写的是函数形式 `unclear(…)`，会漏检——补 `grep -rnE 'unclear\(' books/<book>/figures`。

## 命令（仓库根执行）

```bash
just check <book>      # 整书编译，任何错误或警告即失败（提交前必跑）
just watch <book>      # 写作时监视
just solo <book> "ch01.typ ch01b.typ" --ch 1 --sec 5 --fig 12 --png 1-3
just png <book> 20-24  # 成书页导出 build/check-*.png，与原书逐段核对
just scan <book> 7-9   # 原书页带坐标网格（量图坐标）
just todo <book>       # 列出 #unclear / TODO
just stats <book>      # 页数、书签数
just tag <book> 0.1.0  # 检查通过后本地打 tag（推送要负责人同意）
```
