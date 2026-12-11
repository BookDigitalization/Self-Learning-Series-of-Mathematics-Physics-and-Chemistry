# 物理 第二册（分子物理学和热学）

8 章、11 个章文件，原书 p.1–354。扫描件由《物理分册合集》切出（`original/physics-2.pdf`），原书页 = PDF 页序 − 5。共用规则见仓库根 `AGENTS.md` 与 `books/AGENTS.md`；本文件只记本册结构与例外写法。

## WHERE TO LOOK

| 任务 | 位置 |
|---|---|
| 章节 | `chapters/ch01`–`ch08`，其中 `ch02b`、`ch07b`、`ch08b` 是同章续篇（见下表） |
| 插图 | `figures/`（158 `.typ` + 143 PNG）；打包典型：`fig6-bm.typ`（位图插画，共用 `bm`）、`fig6-cz.typ`（10 幅 CeTZ + 4 个绘图助手 `arr`/`arr2`/`hatch`/`hrect`） |
| 书末复习题图 | `figures/bk-figs.typ`（`bk-r31`、`bk-a8-1`） |
| 答案／总复习题 | `appendix/answers.typ`、`appendix/review.typ` |
| 改动与存疑 | `REVISIONS.md`／`CHECKLIST.md` |

## 章节分篇（本册最易踩的结构）

| 章 | 文件 | 边界约定 |
|---|---|---|
| 1 分子运动论 | `ch01.typ` | 首行就是 `= 分子运动论`，**没有**头部注释 |
| 2 热和功 | `ch02.typ` + `ch02b.typ` | 章标题只在 ch02（第 21 行）；ch02b 首行是 `// p.46`，只有 `==` 节标题 |
| 7 物态的变化 | `ch07.typ` + `ch07b.typ` | ch07b 首行注释标“§7·9–复习题七”，只有 `==` 节标题 |
| 8 热机 | `ch08.typ` + `ch08b.typ` | ch08b 首行注释标“§8·6–§8·10、本章提要、复习题八”，只有 `==`/`===` 标题 |

`just chapter physics-2 2` 只编 `ch02.typ`（缺下半章）；续篇必须 `just solo physics-2 "ch02.typ ch02b.typ" --ch 1`（`--ch` 填“进入首文件前”的章数）。

## CONVENTIONS（本册特有）

- **两套例题／解答 API 并存**：ch03、ch07 用 `#example("例 1")[…]` + `#solution(label: [解], brackets: "【】")[…]`；ch02b、ch04、ch05、ch06 用 `#ex("例 6")` + `#sol[…]`。渲染相同，不可互换。
- **ch03 是例外章**：不录 `#edot`（源码注释：“原书用着重点……同物理第一册，不另作标记”），并混用 8 处位图 `image("../figures/fig3-*.png", …)`；其余各章共 151 处 `#edot`（ch04 25、ch06 39、ch02 18、ch01 16、ch05 16、ch07 10，余见各章），图皆 CeTZ。已知不一致，改动前先问负责人。
- **习题标签可带子组**：`#exercise("2·3(1)")`；`appendix/answers.typ` 按同一字符串引用，一字节都不能改。
- **表格三套私有实现**：`ch04` 的 `gtable`、`ch06` 的 `tb`、`ch07` 的裸 `table` + `tline`/`tthick`；`#tab` 编号表共 14 个（ch05 两个 5·1–5·2、ch07 四个 7·1–7·4、ch07b 八个 7·5–7·12）。
- **图文件按组打包**：`fig3-6.typ` 导出 `fig-3-6` 与 `fig-3-7`，`ex3-1.typ` 含多道题的图——文件名 ≠ 内容，导入按导出名写。
- 未决标记 4 处：ch07 表 7·4「18.5」、ch07b 表 7·12「74」「54」、ch08 例 2「ПТ₁」。

## ANTI-PATTERNS

- 不要在 `ch02b.typ`、`ch07b.typ`、`ch08b.typ` 补 `= 章标题`：它们只含 `==` 节标题，章号由 include 顺序与首篇的标题计数，补了会多出一章、后续图号全错。
- 不要把 ch03 当本册模板：它不用 `#edot`、用 `#example/#solution`、混位图，是例外不是惯例。
- 把两套例题 API 合并属行为变更：先登记 `REVISIONS.md`，经项目负责人同意再动源码。
- 答案不进章文件；编号不许为“对齐答案”而改（改答案）。
- 其余同根 `AGENTS.md`：不凭常识补、不自动描摹、不提交 PDF/扫描件、字体只用 OFL。

## COMMANDS

```bash
just check physics-2
just chapter physics-2 4                          # 单文件章
just solo physics-2 "ch08.typ ch08b.typ" --ch 7    # 续篇；其余计数器见 scripts/solo-compile.py
just png physics-2 20-24
just scan physics-2 182-184 200 100
just todo physics-2
```
