# 平面解析几何（analytic-geometry）

7 章 / 25 个段文件（11,978 行）/ 29 个图源（371 个 `fig-*`）+ 3 张 PNG。书末另有「附录 经验公式」（`appendix/appendix-empirical.typ`，p.457），排在总复习题之前。

结构、include 顺序、答案体例、`just` 命令见 `../AGENTS.md`；这里只记本册特有的东西。

## 章与段

| 章 | 段文件 |
|---|---|
| 1 平面直角坐标系 | `ch01`–`ch01d`（p.1 起） |
| 2 曲线和方程 | `ch02`–`ch02c`（p.72 起） |
| 3 直线 | `ch03`–`ch03d`（p.115 起） |
| 4 圆锥曲线 | `ch04`–`ch04g`（p.195 起；五组：Ⅰ．圆 Ⅱ．椭圆 Ⅲ．双曲线 Ⅳ．抛物线 Ⅴ．圆锥曲线的切线和法线） |
| 5 坐标变换和二元二次方程的讨论 | `ch05`–`ch05c`（p.321 起） |
| 6 参数方程 | `ch06`、`ch06b`（p.381 起） |
| 7 极坐标 | `ch07`、`ch07b`（p.419 起） |

段文件头写：段字母、所辖节与原书页、与前后段接缝、`solo 编译：--ch N --sec N --fig N`。

## CONVENTIONS（本册特有）

- 第 4 章的五组用**无编号** `=== Ⅰ．圆`（全角 `．`，照原书），不要改成 `==` 或半角点；组标题不编号、不进书签。
- 每章文件顶部重复 `#set footnote(numbering: "①")`（21 个章文件）——原书脚注用圈码，且保证单文件 solo 编译独立。
- 局部助手按段字母前缀，全册共用一个 include 作用域：`A-eq`/`A-tag`/`A-practice`、`C-eq`/`C-lab`、`K-lead`/`K-ans`、`M-lead`、`P-sol`、`Q-lead`、`R-practice`/`R-lead`/`R-cases`、`dcases`；方程组用 `math.cases` + `math.display` 排行。
- 提示框用 `#note-small`（93 处），不用 `#attention`；短答并排 `#cols[..][..]`（140 处）；解答 `#sol`，证明 `#sol[label: [证]]`。
- `#fig("4·19", fig-Q-4-19(), [])` 图题空；不编号小图 `#plainfig((fig, [（第 4 题）]), …)`；`#answers("4·1~4·2")` 用区间标签。
- 答案拆 `appendix/answers.typ` + `answers-b.typ`（b 件重排 set/show，不另起 `= 习题答案`）。

## ANTI-PATTERNS

- 2026-11-12 决议「疑似原书错误全部订正」，但每处仍须该 token 留 `/* 原书作 xxx */` 并进 `REVISIONS.md`；未登记的「顺手改正」一律退回。
- 不要改 `#exercise("…")` 标签串、`#answers("…")` 字符串或节标题文字：答案按标签 `query`，改了整书断链。
- 不要给图加图题、不要重编号；答案缺口照录（原书只列有答案的题）。
- 章文件 `#import …: *` 会把图文件的 `k` 带进章作用域；新增章里别定义同名 `k`。

## 常用参数

扫描 offset 3（`scripts/math-volumes.json`）；量坐标 `--dpi 200 --grid 100`。
