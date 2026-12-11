# books/geometry-1/figures

89 个图模块（532 个 `fig-*` 导出）+ 39 张 PNG。按**录入段**聚合：一个文件装原书同几页上的 1–14 幅图，不是一幅图一个文件。

## 文件命名

| 形式 | 例子 | 内容 |
|---|---|---|
| `<段>-<章>-<图号范围>.typ` | `A-1-1to11.typ`、`H-2-51-54.typ`、`P-4-66-68.typ` | 该页段的编号插图 |
| `<段>-ex<习题号>.typ` | `B-ex1-7.typ`、`G-ex2-9a/b/c.typ`、`P-ex15.typ` | 习题里的无编号插图 |
| `Q-g1` `Q-g2` `Q-r4` `Q-ans` | — | 复习题、总复习题、答案用图 |
| `A-lib` `B-lib` `E-lib`、`C-base`…`K-base`、`M-base`…`Q-base` | — | 段内 CeTZ helper（lib 与 base 两种命名并存，无功能差别；**没有** `A-base`；`L` 段只有 `L-3.typ`、`L-4.typ`，没有 `L-base`） |

段字母随录入批次推进，**不与章对应**：`E-1.typ` 是第 1 章 §1·13，`E-2.typ` 是第 2 章 §2·1–2·3；`I-3-1-5.typ` 装的是第 3 章的图。找图先看章文件里的 `#import`，别按章号猜文件名。

## 坐标与比例

- 每个文件第 1 行写图号 + 来源页 + “页面 200 dpi”（如 `A-1-12to22.typ`：图 1·12–1·22，p.13–17）。重测坐标必须 `just scan geometry-1 <页> 200 100`，用别的 dpi 量出来的像素值与源码对不上。
- 画法：`px-canvas(w, h, origin: (x, y), width: width, (p, u) => …)`，坐标是 200 dpi 页面像素、y 向下；导出 `#let fig-A-1-12(width: 285 * k) = …`，`k = 0.0152cm` 在每个图文件/helper 里各自定义（只决定成图宽度）。
- 可用 `common/geo.typ` 的 `lbl` `seg` `dseg` `poly` `circ` `anglearc` `rtmark` `ticks` `pimg`；段内专有 helper 带字母前缀（`P-pt`、`N-dsh`、`Q-foot`）。
- 章文件侧：`#fig("1·12", fig-A-1-12(), [])`，图号字符串与自动计数不符即编译失败。

## 位图

- 39 张 PNG 只用于写实插画：扫描裁剪、二值化、图内文字涂掉后由 CeTZ 补（如 `A-1-13a/b.png` 分割规、`D` 段画平行线的手势）。
- 放法 `pimg(p, u, "/books/geometry-1/figures/X.png", (x0, y0, x1, y1))`，源码注释写来源页。

## 反模式

- 不新建 `A-base.typ` 式命名：A/B/E 段用 `-lib`，其余用 `-base`，照原样加文件。
- `P-base.typ` 与 `Q-base.typ` 近乎逐字重复（Q 多 `Q-foot`/`Q-apex` 等）；`P-base.typ` 在 `books/solid-geometry/figures/` 也有同名文件——按路径区分，改一处别假设另一处同步。
- 逐图文件重复定义 `k`（18 个文件）：改比例常数要全段一起改。
- 未决标记不许静默处理：`H-2-51-54.typ:71`（河中央的字，标“河流”）、`H-ex2-11-13.typ:41`（垂足 H）用 `unclear` 黄底，`G-2-39-41.typ:47` 有 TODO（下标看不清）；`just todo geometry-1` 必须清零才能发版。
- 不描摹位图成 SVG；图内文字、数字一律真文字。

## 热点

- `E-2.typ` 511 行（第 2 章 §2·1–2·3，18 幅编号图），全册最大图模块。
- `Q-g1`/`Q-g2` 装两章复习题的全部插图；`Q-base` 是复习题段的 helper 中心。
- 逐图注释常记“按…重算”：图上的点未必是原图位置，而是按题设算过（如比例中项），改图前先读注释。

## 命令

```bash
just scan geometry-1 13-17 200 100                                # 量坐标（真实页像素）
just crop-view geometry-1 13 "150,350,800,700" build/pages/f13.png
just crop geometry-1 <页> "x0,y0,x1,y1" books/geometry-1/figures/<名>.png [--blank x0,y0,x1,y1]
just check geometry-1
```
