# 平面几何 第二册（books/geometry-2）

合集 split 出的第 2061–2381 页；原书 316 页：5 章 + 总复习题 + 习题答案。
父级 `AGENTS.md` 的规则全部适用，本文件只记本册独有的事实。

## 结构

```
books/geometry-2/
├── main.typ        # 入口：series-book → front/main/back-matter → 19 章 → 2 附录
├── chapters/       # 19 个章段文件（第 1–5 章，每章 chNN/b…f）
├── figures/        # 77 个图模块（376 个 fig-* 导出）+ 15 个 *-base.typ + 6 张 PNG
├── appendix/       # review.typ 总复习题（p.304–308）・answers.typ 答案（p.309–316）
├── CHECKLIST.md    # 存疑清单 + 各段录入备忘（1421 行，含每段的 solo 编译参数）
└── REVISIONS.md    # 相对原书的改动登记（66 行）
```

## 原书地图

| 内容 | 原书页 | 文件 |
|---|---|---|
| 第 1 章 相似形 §1·1–1·15 | p.1–114 | `ch01.typ` … `ch01f.typ`（6 段） |
| 第 2 章 有关三角形和圆的线段间的度量关系 §2·1–2·8 | p.115–164 | `ch02.typ` … `ch02c.typ`（3 段） |
| 第 3 章 多边形的面积 §3·1–3·7 | p.165–221 | `ch03.typ` … `ch03d.typ`（4 段） |
| 第 4 章 正多边形 §4·1–4·3 | p.222–261 | `ch04.typ` … `ch04c.typ`（3 段） |
| 第 5 章 圆的周长和面积 §5·1–5·6 | p.262–303 | `ch05.typ` … `ch05c.typ`（3 段） |
| 总复习题 / 习题答案 | p.304–308 / 309–316 | `appendix/review.typ`、`appendix/answers.typ` |

## 本册约定

- **页码换算**：原书 p.n = split 页序 n+4（合集页 − 2065）。`main.typ` 前 4 行注释是权威来源；`scripts/math-volumes.json` 的 `geometry-2.offset` 为 4。原 PDF 书签里一级“平面几何-第2册”混入了解析几何的章，**不能照抄**。
- **章段切分**：首文件带 `= 章名`，续段直接从 `==` 开始（`ch04c` 从 `#summary` 起）。`main.typ` 的 include 顺序即原书顺序，改动会撞图号/节号断言。
- **图坐标取自 120 dpi 渲染页**（页宽约 1000 px；与 geometry-1 的 200 dpi 不同）：`just scan geometry-2 <页> 120 100`。16 个图文件各自定义 `k = 0.0152cm`，`Q-fig.typ` 用 `Qk`。
- **段字母是录入段、会重复**：章头“段 I”同时指 `ch02c` 与 `ch03`，“段 L”同时指 `ch03d` 与 `ch04`；`figures/` 里也有 `I-2…`/`I-3`/`I-rev2`/`I-sum`。当文件标签用，不要当稳定 ID。
- **`#fig` 图题一律为空**：186 处全是 `#fig("5·6", fig-O-5-6(), [])`，原书只有图号；带题注的只有 `#plainfig` 的“（第 N 题）”。
- **答案体例**：`#answers("2·3~2·4")` 用范围标签（原书把两节合成一组）；`appendix/answers.typ` 自带 `q`/`sec`，`#set par(leading: 0.9em, justify: false)` 并放大行内公式。

## 反模式（本册实际踩过的坑）

- `ch01.typ:11,13` 的 `df`/`eqn`、`ch02.typ:14` 的 `df`、`ch03.typ:8` 的 `eqno("1", …)`、`ch03b.typ:10` 的 `numline` 都是文件局部版，签名与 `series.typ` **不同**（局部 `eqn` 是 `#eqn[body][n]`，局部 `eqno` 收裸 `"1"` 自己补括号）。改共享组件影响不到它们，也别按 series 签名“修正”现有调用。
- 段字母重复导致 `figures/` 里 `k` 与 helper 名（`lerp`/`isect`/`cpt`/`foot`）各段各一份；改一个约定要逐段同步，不要只改一处。
- 校对不得改 `#exercise("…")` 的编号串与节标题文字：`appendix/answers.typ` 按字符串查标签。
- 疑似原书错误先源码照录，负责人确认后才登记 `REVISIONS.md` 再改（同 geometry-1）。
- 发版前 `just todo geometry-2` 必须保持干净（当前 0 `#unclear`、0 TODO）。

## 热点

| 文件 | 行数 | 说明 |
|---|---|---|
| `CHECKLIST.md` | 1421 | 各段备忘；查某段 solo 参数先看这里 |
| `chapters/ch04b.typ` | 682 | 正多边形的计算与作图，`eqno` 密度最高 |
| `chapters/ch02.typ` | 598 | 度量关系定理群 |
| `chapters/ch01b.typ` | 511 | 平行线截得比例线段 |
| `figures/P-ex.typ` | 520 | 21 幅图，全册最大图模块 |

## 命令

```bash
just check geometry-2                                  # 提交前门禁：任何错误/警告即失败
just build geometry-2                                  # → build/geometry-2.pdf
just solo geometry-2 "ch01.typ ch01b.typ" --ch 0 --sec 0 --fig 0 --png 1-3
just png geometry-2 20-24 150                          # 成书页 → build/check-*.png
just scan geometry-2 273-276 120 100                   # 原书页 + 坐标网格（本册 120 dpi）
just todo geometry-2                                   # 应为空
```

`main.typ` 把行内公式一律按 display 排并按真实边界撑行高（原书行内分式是整号大小），不要另加 `display()`。
