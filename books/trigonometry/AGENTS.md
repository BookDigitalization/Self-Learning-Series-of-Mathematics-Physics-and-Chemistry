# 三角（trigonometry）

8 章、9 个章文件（8,846 行）、18 个图源（139 个 `fig-*`）+ 5 张 PNG。只有第 2 章过长，拆成 `ch02` + `ch02b`；`ch06` 1346 行是本册最大文件。

结构、include 顺序、答案体例、`just` 命令见 `../AGENTS.md`；这里只记本册特有的东西。

## 章文件

| 章 | 文件（原书页） |
|---|---|
| 1 锐角的三角函数 | `ch01`(1–40) |
| 2 任意角的三角函数 | `ch02`(41–66) + `ch02b`(66–92：§2·8–§2·12、提要、复习题二) |
| 3 三角函数的图像和性质 | `ch03`(93–132) |
| 4 加法定理和它的推论 | `ch04`(133–175) |
| 5 斜三角形的解法 | `ch05`(176–203) |
| 6 利用对数解三角形 | `ch06`(204–240) |
| 7 反三角函数 | `ch07`(241–272) |
| 8 三角方程 | `ch08`(273–303) |

## CONVENTIONS（本册特有）

- **三角函数一律现代记号**：`tan`/`cot`/`csc`/`arcsin`/`arccos`/`arctan`/`arccot`（`TERMINOLOGY.md` §4.9）；原书 tg/ctg/arc tg 已统一，不要回退。
- 行内公式按 display 排的两条 `#show` 在 `main.typ` **和** `appendix/answers.typ` 各写一遍（被 include 文件的 set/show 只管本文件）；solo 的临时 main 必须原样复制，否则行内分式压行。
- 习题子组照原书半角括号写法：`#exercise("3·5(1)")`、`("1·7(2)")`，与 `#answers("3·5(1)")` 逐字一致。76 个 `#exercise` 对 70 个 `#answers`——原书只列有答案的题，缺口照录。
- `===` 只在 `ch03` 用（7 处）；其余章的小标题写成行内粗体 `*1. …*` 或 `*问题 1*`。
- 章内局部宏按章前缀，全册同处一个 include 作用域：`c1-rule`/`c1-tab`/`c1-arc`、`c2a-b`/`c2a-pol`/`c2a-axes`、`c2b-b`/`c2b-small`、`c3-small`/`c3-tab`、`c5-on`/`c5-dist`/`c5-ang`、`c6-lg`/`nb`/`ar`、`c7-vtab`/`c7-eqs`/`c7-lead`。
- 每章末都有 `#summary[…]` 与 `#review(title: [复习题N])[…]`；8 章齐全。
- `#fig("1·1", fig-c1-1-1())[]`：图题参数为空。

## ANTI-PATTERNS

- 不要定义 `sec`/`csc`/`tan` 之类与数学算子同名的局部宏：本册曾因 `#let sec(…)` 遮住算子，排出 16 处 DejaVuSansMono。小标题类助手叫 `X-head`。
- 不要改 `#exercise("…")` 的标签串或节标题文字：`appendix/answers.typ` 按同一字符串引用。
- 不要重新核对三角函数表：0°–89° 三列 270 格与表 VIII 摘录已用 python 与理论值逐格核过（`CHECKLIST.md`），改动前先看那里的记录。
- 章文件里不要重定义 `series.typ` 组件（`cols`/`sol`/`ex`/`edot`…）。

## 常用参数

扫描 offset 7（`scripts/math-volumes.json`）；量坐标用 200 dpi，页宽约 1271 px。
