# 物理 第一册（基本量度 → 流体的流动）

15 章，原书 p.1–531；扫描 PDF 第 n 页 = 原书第 n−4 页。全书编译规则（Typst、字体、`·` 编号、页码注释、改订流程）见仓库根 `AGENTS.md`；本文件只记本册的结构与坑。

## WHERE TO LOOK

| 任务 | 位置 | 说明 |
|---|---|---|
| 章节正文 | `chapters/ch01.typ`–`ch15.typ` | 一章一文件；章号来自 `main.typ` 的 include 顺序，文件里不写“第 N 章” |
| 插图 | `figures/` | 307 个 `.typ` + 202 张 PNG；`figN-M.typ` → `fig-N-M(width:)` |
| 书末复习题图 | `figures/bk-figs.typ` | 20 幅（`bk-r*`、`bk-a9-6`），524 行，本册最复杂的图文件 |
| 习题答案 | `appendix/answers.typ` | 每节一条 `#answers("x·y")`；习题编号一改，这里编译失败 |
| 附录一／二 | `appendix/appendix1.typ`（物理量和单位）、`appendix2.typ`（重要常数） | 一级标题不编号，照原书写全称 |
| 改动与存疑 | `REVISIONS.md`（已定改动）／`CHECKLIST.md`（逐页核对、存疑） | 先登记，再改源码 |

## CONVENTIONS（本册特有）

- **习题标签只到节**：`#exercise("5·1")`，没有 `(1)(2)` 子组（第二、三册有）；答案文件按同一字符串引用。
- **章节级局部组件签名不统一**，跨章复制调用会静默错号：
  - `ch03.typ:32` `#let eqn(body, n)` —— 编号在后、方括号写法 `#eqn($…$, [3·1])`，**遮住** `series.typ` 的 `eqn(n, body)`；
  - `ch13.typ:50` `#let eqn(n, body, pre: [])`；`ch12.typ:25` `ctab(..args)`；`ch10.typ:27` `sol(label, body)`（［解 1］）；`ch05` 的 `vlist`／`vt-table`；
  - 其余章用 `series.typ` 的 `#eqn("5·1", $…$)`（编号在前、字符串）。
- **只有提示框与例题框**：本册正文不使用 `#definition`／`#rule`；全丛书对物理册的分类见根 `AGENTS.md`。
- `#sidenote` 承载原书边注，位置随正文句子走（ch11 20 处、ch06 14 处、ch09 13 处）。
- **图**：多数一图一文件，但有打包文件：`fig9-17.typ` 导出 `fig-9-17a…d` 与 `fig-9-18a/b`，`fig9-19.typ` 四幅，`rev8.typ` 七幅。共享图元只在三处——`fig3-utube.typ`（`utube`、`arc-pts`）、`fig4-13.typ`（`water`）、`fig5-6.typ`（`hatch`）；改它们要连编全部导入方。
- 图坐标是原书 200 dpi 页面像素（看图工具显示宽 1568），文件头写 `// 图 X·Y 标题（原书 p.N）` 与 origin。

## ANTI-PATTERNS

- 不要“统一” `ch03` 的局部 `eqn`：它的参数顺序与 `series.typ` 相反，改成全局签名会让该章式号整体错位。`ch05.typ:22`“本章自定义”（带式号公式）指的就是与全局 `eqn` 不同的局部版本，别照它再定义第二份（`ch05.typ:24` 的 `vlist` 等局部件同理不要改成全局名）。
- 答案不进章文件；`#answers` 只出现在 `appendix/`。
- 示意图、受力图、刻度一律 CeTZ 重绘；写实插画才保留 PNG，加字前先用 `--blank` 涂掉原位图文字（禁止自动描摹，见根 `AGENTS.md`）。
- 章节正文无 `#unclear`；`figures/` 有 4 个文件保留了不确定标注（`fig15-18`、`fig15-20`、`fig3-4`、`vernier`），写的是函数形式 `unclear(...)`——CeTZ 的 `content(...)` 里不能写 `#unclear[…]`（组件定义见 `common/series.typ:508`）。`just todo` 只匹配 `#unclear` 与 `unclear[`，会漏掉这种写法，查时用 `grep -rn 'unclear(' books/physics-1/figures`。

## COMMANDS

```bash
just check physics-1                  # 整书编译，任何错误/警告即失败
just chapter physics-1 9              # 单章（本册一章一文件，全部适用）
just png physics-1 238-240            # 成书页导出，与原书对照内容
just scan physics-1 238-240 200 100   # 原书页 + 坐标网格，量图坐标
just todo physics-1
```
