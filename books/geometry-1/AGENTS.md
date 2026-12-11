# 平面几何 第一册（books/geometry-1）

合集 split 出的第 1741–2059 页；原书 312 页：绪论 + 4 章 + 总复习题 + 习题答案。
父级 `AGENTS.md` 的规则全部适用，本文件只记本册独有的事实。

## 结构

```
books/geometry-1/
├── main.typ        # 入口：series-book → front/main/back-matter → 21 章 → 2 附录
├── chapters/       # 21 个章段文件（ch00 绪论 + 第 1–4 章，每章 chNN/b…f）
├── figures/        # 89 个图模块（532 个 fig-* 导出）+ 39 张二值化 PNG
├── appendix/       # review.typ 总复习题（p.295–304）・answers.typ 答案（p.305–312）
├── CHECKLIST.md    # 存疑清单 + 各段录入备忘（1404 行，含每段的 solo 编译参数）
└── REVISIONS.md    # 相对原书的改动登记（55 行）
```

## 原书地图

| 内容 | 原书页 | 文件 |
|---|---|---|
| 绪论（图 1–10，无章号） | p.1–7 | `chapters/ch00.typ` |
| 第 1 章 直线、角、平行线 §1·1–1·13 | p.8–76 | `ch01.typ` … `ch01e.typ`（5 段） |
| 第 2 章 三角形 §2·1–2·16 | p.77–161 | `ch02.typ` … `ch02e.typ`（5 段） |
| 第 3 章 四边形 §3·1–3·10 | p.162–212 | `ch03.typ` … `ch03d.typ`（4 段） |
| 第 4 章 圆 §4·1–4·17 | p.213–294 | `ch04.typ` … `ch04f.typ`（6 段） |
| 总复习题 / 习题答案 | p.295–304 / 305–312 | `appendix/review.typ`、`appendix/answers.typ` |

## 本册约定

- **页码换算**：原书 p.n = split 页序 n+6（合集页 − 1747）。`main.typ` 前 4 行注释是权威来源；`scripts/math-volumes.json` 的 `geometry-1.offset` 同为 6。
- **章段切分**：`chNN.typ` 带 `= 章名`；续段 `chNNb…f` 直接从 `==` 开始（`ch03d` 从本章提要 `#summary` 起）。`main.typ` 的 include 顺序即原书顺序，改动会撞图号/节号断言。
- **图坐标取自 200 dpi 渲染页**（页宽约 1003 px；geometry-2 用 120 dpi）：重测坐标必须 `just scan geometry-1 <页> 200 100`，否则与 `figures/` 里的像素值对不上。`width: N * k`（`k = 0.0152cm`）只决定成图宽度。
- **答案体例**：`#answers("1·3(1)")` 与章内 `#exercise("1·3(1)")` 按同一字符串配对；复习题、总复习题答案无习题标签，用 `#sec[…]` 小标题；原书只列有答案的题，题号不连续照录。
- **章内分组标题**（如“直线、圆和圆弧”）排成不编号 `===`，`REVISIONS.md` 里状态是“**待定**”，不要当已定案。
- **`#fig` 图题基本为空**：`#fig("4·6", fig-…(), [])`——原书图只有图号没有图题。

## 反模式（本册实际踩过的坑）

- `ch02c.typ:12`、`ch02d.typ:13` 各定义了一份与 `common/geo.typ:165` 逐字相同的 `step`，遮住导入版：改共享 `step` 影响不到这两章，也别再抄第三份。
- `ch01c.typ:272` 的 `=== 平行线` 紧跟 `:274` 的 `== 平行线`，目录会两次出现“平行线”——原书就是分组名叠节名，不要“去重”。
- `ch00.typ` 的 `intro-fig`/`intro-exercise` 只服务绪论（图 1–10 无章号、习题不编号），其他章别复用。
- 校对不得改 `#exercise("…")` 的编号字符串与节标题文字：`appendix/answers.typ` 按字符串查标签，改了直接编译失败。
- 疑似原书错误**先源码照录**，负责人确认后才登记 `REVISIONS.md` 再改（见 `CHECKLIST.md` 第三节）。
- 发版前 `just todo geometry-1` 必须清零，现存 2 处 `unclear`（`figures/H-2-51-54.typ:71` 河流、`H-ex2-11-13.typ:41` 垂足 H）和 1 处 TODO（`figures/G-2-39-41.typ:47` 下标）。

## 热点

| 文件 | 行数 | 说明 |
|---|---|---|
| `CHECKLIST.md` | 1404 | 各段备忘；查某段的 solo 参数先看这里 |
| `chapters/ch03c.typ` | 667 | 40 `#step` / 21 `#fig`，证明与作图最密 |
| `chapters/ch02d.typ` | 598 | 20 `#sol`，例题最多 |
| `chapters/ch03b.typ` | 571 | 平行四边形 |
| `chapters/ch01d.typ` | 518 | 8 个定理框、0 个定义框 |
| `figures/E-2.typ` | 511 | 全册最大图模块 |

## 命令

```bash
just check geometry-1                                  # 提交前门禁：任何错误/警告即失败
just build geometry-1                                  # → build/geometry-1.pdf
just solo geometry-1 "ch01.typ ch01b.typ" --ch 1 --sec 1 --fig 1 --png 1-3
just png geometry-1 20-24 150                          # 成书页 → build/check-*.png
just scan geometry-1 7-9 200 100                       # 原书页 + 坐标网格（本册 200 dpi）
just todo geometry-1                                   # 2 unclear + 1 TODO
```

`main.typ` 把行内公式一律按 display 排并按真实边界撑行高（原书行内分式是整号大小），不要另加 `display()`。
