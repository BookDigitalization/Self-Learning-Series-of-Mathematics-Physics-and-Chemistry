# common/ — 全丛书共用样式与用词登记

所有分册的唯一外部依赖。这里改一行，12 册一起变版式：改之前先想清楚影响面。

| 文件 | 作用 |
|---|---|
| `series.typ` | 整书外壳、字体/配色 token、编号、全部组件（511 行） |
| `geo.typ` | 几何册插图工具（`lw lt lb dsh poly seg circ lbl anglearc pdot pimg step …`），已 `#import` series |
| `TERMINOLOGY.md` | 旧词→现代说法的登记表，每条标明 替换／加注／照录／待定 |
| `*.tsv` | `replace-terms.py` 的替换源：`math-`、`geo-`、`ag-`、`sg-`（`旧词<TAB>新词`，`re:` 前缀＝正则） |

## series.typ 的对外 API

| 类别 | 符号 |
|---|---|
| 整书 | `series-book(title:, volume:, author:, body)`、`front-matter`、`main-matter`、`back-matter`、`tableofcontents`、`title-page` |
| 编号 | `heading-numbering`（章 `1`、节 `§1·1`）、`dot-numbering`、`star-heading-numbering`（选学节 `*§3·6`） |
| token | `fonts.song/hei/kai/math/raw`、`latin`、`latin-dot`、`colors.*` |
| 方框 | `definition`（绿）、`rule(title:)`（紫）、`ex`（橙）、`exercise`（蓝）、`review`、`unit-check`、`summary`、`note-small`、`analysis`、`attention`、`titled-box`、`callout` |
| 图 | `fig(number, body, caption)`、`plainfig(..items)`、`px-canvas(w, h, origin:, width:, draw)` |
| 公式 | `eqn`（原书 `（4·1）`）、`eqno`（数学册 `(1)`）、`eqsys`、`mx`、`edot`、`arccot`、`ju fen dou rt` |
| 排印 | `cols`、`gap`、`answer-line`、`tab`、`sidenote` |
| 编辑 | `unclear`（黄底）、`dnote`（数字版注脚注）、`answers(number, body)`、`exercise-label(number)` |

## 跨文件契约（改这里会连带改书）

- `fig` 在 `context` 里比对自动图号与传入的原书图号，**不等就编译失败**——这是防漏图、错号的唯一机制。
- `exercise("x·y")` 生成 `<ex-x·y>`；`answers("x·y")` 用 `query` 断言存在且唯一。改编号串两边必须同步。
- 计数器（章/节/图）由 heading/figure 自动走，续篇文件（`chNNb.typ`）依赖前文状态，别在本文件加会重置计数器的东西。
- `sol()` 以 body 里第一个独立公式（或表格／对齐块）为界，把【解】和引导语粘成 sticky 块，防止标签孤立在页底；`unit-check/summary/review` 是三块近乎相同的实现（有意重复，不要合并）。

## 改这里的规矩

- 新增或改组件 → 改完 `just check` 至少两册（一册物理、一册数学），因为数学册叠了 `math.display` 与 `bounds` 的 show 规则。
- 新组件只放"版式"，不改字；套框的判定见 `docs/TYPESETTING.md` 的分类表，写法则见 `.agents/skills/digitize-book/parallel-brief.md`。
- 用词改动先登记 `TERMINOLOGY.md`（及对应 `.tsv`），再改源码；`replace-terms.py` 先试运行后 `--apply`，它跳过注释里的 `// 原书作`、只报告标题行。
- 字体映射是 `fonts` 常量，楷体族名只认 `霞鶩文楷`；不要在任何书里另写字体名。

## 禁止

- 各册 `#import "@preview/bookly"`／`marginalia`／`cetz` 直接引用模板包 —— 模板只在本文件 `series.typ:14-16` 引入。
- 在章文件重定义 `ju fen dou rt mx cols gap eqno eqsys answer-line`（`series.typ:455` 明令）；已发现漂移：`algebra-1/appendix/review.typ` 重定义了 `ju`、`answers.typ` 重定义了 `rt`。
- 未登记的用词现代化；表里没有的词照原书。
- 删改 `colors`/`fonts` 的键名（各册与 `geo.typ` 按名取用）。

## 验证

```bash
just check physics-1 && just check algebra-3   # 组件改动的最小验证组合（物理 + 代数）
just check <book>                              # 单册
bash scripts/py.sh scripts/replace-terms.py --book <book> --map common/math-terms.tsv   # 换词试运行
bash scripts/py.sh scripts/audit-pdf.py build/<book>.pdf --sheets build/sheets          # 字体/书签/重叠审计
```
