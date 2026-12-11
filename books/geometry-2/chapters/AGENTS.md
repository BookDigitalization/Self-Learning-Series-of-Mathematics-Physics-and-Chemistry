# books/geometry-2/chapters

19 个章段文件，无入口文件：`../main.typ` 按序 `#include` 全部。每文件 `#import "/common/series.typ": *`；多数另 `#import "/common/geo.typ": step`；再按需 `#import "/books/geometry-2/figures/<段>-….typ": *`（`ch01`/`ch02`/`ch03b` 不导入 `step`）。

## 段与节的对应

| 章 | 段文件（按 include 顺序） | 节 / 页 |
|---|---|---|
| 1 相似形 | `ch01` `ch01b` `ch01c` `ch01d` `ch01e` `ch01f` | §1·1–1·2 / §1·3–1·4 / §1·5–1·6 / §1·7–1·8 / §1·9–1·12 / §1·13–1·15 + 提要 + 复习题一（p.1–114） |
| 2 有关三角形和圆的线段间的度量关系 | `ch02` `ch02b` `ch02c` | §2·1–2·4 / §2·5–2·7 / §2·8 + 提要 + 复习题二（p.115–164） |
| 3 多边形的面积 | `ch03` `ch03b` `ch03c` `ch03d` | §3·1–3·2 / §3·3–3·4 / §3·5–3·6 / §3·7 + 提要 + 复习题三（p.165–221） |
| 4 正多边形 | `ch04` `ch04b` `ch04c` | §4·1 / §4·2–4·3 / 提要 + 复习题四（p.222–261） |
| 5 圆的周长和面积 | `ch05` `ch05b` `ch05c` | §5·1 / §5·2–5·4 / §5·5–5·6 + 提要 + 复习题五（p.262–303） |

## 每个文件的契约

第 1 行注释写：章、段、节范围、原书页范围、到哪儿结束（有时还写 solo 编译参数，如 `ch02c.typ` 的“solo 编译 --fig 33”）。新内容放进覆盖它的文件；拆并文件要同步改 `../main.typ` 与这行注释。

## 体例

- `#fig("5·6", fig-O-5-6(), [])`：第一参数必须等于自动图号，否则编译失败；**本册图题一律为空**，原书图只有图号。
- 习题图不编号：`#plainfig((fig-…(), [（第 1 题）]), …)`。
- 证明步 `#step[…]`（307 处，原书一行一步、缩进 2em）；`#sol(label: [证])`（104）/ `#sol(label: [作法])`（32）；`#answer-line[答：…]`（20）。
- 并列小题 `#cols[(1) …][(2) …]`（24 处），间距用 `#h(3em)`。
- 本章提要 `#summary[…]`；章末 `#review[+ …]`。
- 校勘紧跟改字处：`// 原书作 xxx` / 行内 `/* 原书作 xxx */`。
- 局部 helper：`ch01` 的 `df`/`eqn`、`ch02` 的 `df`、`ch03` 的 `eqno`、`ch03b` 的 `numline`。

## 反模式

- 局部 `eqn`/`eqno` 与 `series.typ` 签名不同：局部 `eqn` 是 `#eqn[body][n]`（先内容后号、自己排半角括号），局部 `eqno` 收裸 `"1"` 自己补括号；series 版是 `eqn(n, body)` / `eqno([(1)], body)`。调用时照本文件，不要混用。
- 页界注释：段间单独一行 `// p.N`；段落中间用行内 `/* p.N */`，**不为放注释断行**。
- 不动 `#exercise("2·3")` 的编号串——`../appendix/answers.typ` 的 `#answers("2·3~2·4")` 这类范围标签也按它查。
- 章内分组标题 `===` 不编号、不进书签；`REVISIONS.md` 里状态“待定”，不要当已定案。

## 热点

- `ch04b.typ` 682 行：正多边形的定理与作图，14 处 `#eqno`，图与公式最密。
- `ch02.typ` 598 行（§2·1–2·4 定理群）、`ch01b.typ` 511 行（平行线截得比例线段）。
- `ch01d.typ` 459、`ch05b.typ` 457：§1·7–1·8、§5·2–5·4。
- 答案侧 `../appendix/answers.typ` 每题一行（长行），改动按整行替换并重编译比对。

## 命令

```bash
just check geometry-2
just solo geometry-2 "ch01.typ ch01b.typ ch01c.typ" --ch 0 --sec 0 --fig 0 --png 1-3
just chapter geometry-2 4        # 只含 ch04.typ，不含续段
just png geometry-2 20-24 150
just scan geometry-2 96-101 120 100     # 本册图坐标 120 dpi
```

`--ch/--sec/--fig` 是“进入该文件前”的计数器值；每段的准确值记在 `../CHECKLIST.md` 该段（如段 A `--ch 0 --sec 0 --fig 0`，段 B `--ch 1 --sec 2 --fig 10`）。
