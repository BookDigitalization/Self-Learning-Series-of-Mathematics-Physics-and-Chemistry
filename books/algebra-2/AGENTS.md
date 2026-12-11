# books/algebra-2 — 代数 第二册

**Why this file:** score 12（36 个文件、chapters 12.8k 行、独立分册）。丛书级规则在根 `AGENTS.md`。

## OVERVIEW
《数理化自学丛书·代数》第二册：一元一次方程、一元一次不等式、一次方程组、方根、实数、根式、有理数指数幂、一元二次方程、二元二次方程组，共 9 章，原书 p.1–435。`main.typ` include 11 个章文件、3 个附录文件。

## WHERE TO LOOK

| Task | Location | Notes |
|---|---|---|
| 章正文 | `chapters/chNN.typ` | 9 个 `= 章名`；`ch01b.typ`(p.30–68)、`ch08b.typ`(§8·9 起) 是续篇，无章标题 |
| 插图 | `figures/*.typ` | 19 个文件、无位图；`fig2-numline.typ` 用 `*` 一次导出 fig-2-1…2-8；`fig1-6.typ` 一个文件出 fig-1-1/1-2/1-3 加 ex-1-6-8 |
| 第 8 章专图 | `figures/ch08b-cross.typ`、`ch08b-flow.typ`、`ch08b-fig8-3.typ` | 续篇用的十字相乘、流程图、示意图 |
| 总复习题、答案 | `appendix/review.typ`、`answers.typ` + `answers-b.typ` | p.394–401、p.402 起；第 5 章答案起在 `answers-b.typ`（p.411–435） |

章起页（原书）：1 p.1、2 p.69、3 p.89、4 p.137、5 p.173、6 p.213、7 p.266、8 p.286、9 p.365。原书 p.n = 扫描页序 n+8（offset 8），原书页码 = 合集页码 − 320。

## CONVENTIONS（本册特有）
- 图导入是**相对路径**、每图一行：`#import "../figures/fig5-1.typ": fig-5-1`。
- 文件级辅助：`eqnum(n, body)`（带括号编号的独立公式，ch01）、`vsub(…)` 与 `cs(…)`（ch03 竖式减法和方程组）、`sqd(…)`/`sqtab(…)`（ch04 开方竖式）。同名函数不在书内共享。
- 显示公式的句读写在数学模式里：`$ … ju $`、`fen`、`dou`。
- 表格直接 `#align(center, table(…))`，没有 `#tab` 包装。

## ANTI-PATTERNS（本册特有）
- **`just chapter algebra-2 1` 只编 `ch01.typ`**，会漏掉 `ch01b.typ` 的 §1·6 起；整章要用 `just solo algebra-2 "ch01.typ ch01b.typ" --ch 1 --sec 5`。
- `ch01b.typ` 第 2 行让你在 `main.typ` 里写 `#counter(heading).update((1, 5))`——`main.typ` 里没有这行，那是 `build/solo/*` 生成包装文件时才有的；不要照这条过时注释去改 `main.typ`。
- 本册仍有 **3 处 `#unclear`，全在 `chapters/ch04.typ`**：第 217 行「用小」、第 868/869 行平方根表的「11」。发版前必须清掉（`just todo algebra-2`）。
- `main.typ` 把行内公式强制 display，是照原书整号分式，不要改。
- `appendix/answers.typ` 与 `answers-b.typ` 的 `#answers("x·y")` 必须与章内 `#exercise("x·y")` 同串，改一处就要两处同改。

## COMMANDS（只列与常规不同的）
- `just solo algebra-2 "ch02.typ" --png 1-3` 可单编一段并出图；续篇文件只能这样编。
