# 物理 第三册（电磁学）

6 章、12 个章文件，原书 p.1–368。扫描件由《物理分册合集》切出（`original/physics-3.pdf`），原书页 = PDF 页序 − 5。共用规则见仓库根 `AGENTS.md` 与 `books/AGENTS.md`；本文件只记本册结构与例外写法。

## WHERE TO LOOK

| 任务 | 位置 |
|---|---|
| 章节 | `chapters/`：ch01+ch01b、ch02+ch02b+ch02c、ch03+ch03b、ch04、ch05+ch05b、ch06+ch06b |
| 插图 | `figures/`（149 `.typ` + 108 PNG）：一图一文件 + 按篇划分的元件库 |
| 书末复习题图 | `figures/bk-figs.typ`（587 行，`bk-r09…bk-r58`；第 47 题用位图 `bk-r47.png`） |
| 答案／总复习题 | `appendix/answers.typ`、`appendix/review.typ` |
| 改动与存疑 | `REVISIONS.md`／`CHECKLIST.md` |

## CONVENTIONS（本册特有）

- **章分上／中／下篇**：只有首篇有 `=` 标题，续篇首行是 `// p.N`（ch01b、ch02b、ch02c、ch03b、ch05b、ch06b）。`just chapter physics-3 2` 只编上篇；整章要 `just solo physics-3 "ch02.typ ch02b.typ ch02c.typ" --ch 1`（`--ch` 填“进入首文件前”的章数）。
- **复习题带标题**：`#review(title: [复习题三])[…]`；每章末另有 `#summary[…]`（本章提要）。
- **例题与编号式**：`#ex("例 1")[…]` + `#sol[…]`；解答内编号式用 `#eqno([(1)], $…$)`（ch03b 改用 `#eqn("1", $…$)`）。
- **习题标签带子组**：`#exercise("1·9(3)")`、`#exercise("2·7(2)")`；`appendix/answers.typ` 按同一字符串引用，不可改名。
- 数学里的中文标点用 `ju`／`dou`／`fen`（。，；），中文单位写进引号：`$ 5 "安培" dou $`。
- **图按篇分库**：`fig1-lib`／`fig1b-lib`（静电场）、`fig2-sym`／`fig2b-lib`／`fig2c-sym`（电路元件）、`fig3b-lib`（磁场）、`fig4-lib`、`fig5-lib`／`fig5-circ`、`fig6-parts`／`fig6b-parts`（电子管、无线电）。这些库导出 `wire`／`node`／`lab`／`battery`／`lamp` 等**同名**元件。
- **位图包装**：`fig3-bm.typ` 一个文件 33 幅（`bm` + 扫描网格坐标）；`fig5-lib.bitfig(png, box, labels)`、`fig1b-lib.bm(...)` 把裁剪扫描与真文字标注叠在一起。
- 各图文件头的 dpi 不统一（110/130/150/200/300/400 都有），坐标不能跨文件搬用。
- 局部 helper：`ch02.typ:9` `kv(k, body)`（标签-公式两列，3 处）、`ch03b.typ:23` `ni(body)`（公式后不缩进段落，35 处）。

## ANTI-PATTERNS

- 星号导入两个图库会静默 shadow（`wire` 出现在 5 个库、`node` 在 4 个）。本册只有 `fig2c-45.typ` 同时用两库，它第二个用命名导入——照抄它，别 `*`。
- `#review` 必须保留 `title:`，否则复习题标题丢失（6 章都带）。
- 未决项属预期，发版前须定：`ch03.typ:35` 那段（p.173）右侧被图 3·4 遮去约九个字，4 处 `#unclear[……]`，:36 有 TODO；`fig6b-41.typ:41` 电容下标 `C_#unclear[4]`。
- 答案不进章文件；编号不许为“对齐答案”而改（改答案）。
- 其余同根 `AGENTS.md`：不凭常识补、不自动描摹、不提交 PDF/扫描件、字体只用 OFL。

## COMMANDS

```bash
just check physics-3
just chapter physics-3 4                           # 单文件章（第 4 章）
just solo physics-3 "ch01.typ ch01b.typ" --ch 0    # 续篇；其余计数器见 scripts/solo-compile.py
just png physics-3 5-8 150
just scan physics-3 171-174 200 100
just todo physics-3
```
