# books/geometry-2/figures

77 个图模块（376 个 `fig-*` 导出，0 个未被引用）+ 15 个 `*-base.typ` helper + 6 张 PNG。按录入段聚合：一个文件装该页段 2–21 幅图，不是一幅图一个文件。

## 段 → 图号

| 段 | 图号 | 段 | 图号 | 段 | 图号 |
|---|---|---|---|---|---|
| A | 1·1–1·10 | B | 1·11–1·25 | C | 1·26–1·37 |
| D | 1·38–1·54 | E | 1·55–1·66 | F | 1·67–1·77 |
| G | 2·1–2·20 | H | 2·21–2·33 | I | 2·34–3·5 |
| J | 3·6–3·17 | K | 3·18–3·28 | L | 3·29–4·8 |
| M | 4·9–4·32 | N | 5·1–5·5 | O | 5·6–5·16 |
| P | 5·17–5·24 | Q | 总复习题（p.304–308） | | |

`*-base.typ` 只有 B–P 段有（`A` 段 10 幅图与 `Q-fig.typ` 自带 `k`），存段内 helper：字母前缀（`B-`、`O-`）与裸名（`lerp` `isect` `cpt` `foot`）两种风格并存，同一 helper 在不同段各写一份。

## 命名

- 编号图 `fig-O-5-6`（段-章-图号）；习题图 `fig-B-q9`、`fig-N-ex14`、`fig-K-3-22a/b`；复习 `fig-I-rev-3`、`fig-F-rv14`；提要 `fig-I-sum-3`；总复习题与答案 `fig-Q-19a/b`。
- 跨文件约定：章里 `#fig("5·6", fig-O-5-6(), [])`，图号字符串与自动计数不符即编译失败；同一模块的图从章文件 `#import "/books/geometry-2/figures/O-5-6to8.typ": *` 全量引入。

## 坐标与比例

- 每个文件第 1 行写段、图号、来源页，并声明“页面 120 dpi”（页宽约 1000 px）。重测坐标必须 `just scan geometry-2 <页> 120 100`；用 200 dpi 量的像素值与源码差 1.67 倍。
- 画法 `px-canvas(w, h, origin: (x, y), width: width, (p, u) => …)`，坐标是 120 dpi 页面像素、y 向下；导出 `#let fig-O-5-6(width: 230 * k) = …`，`k = 0.0152cm` 在 16 个文件各自定义（`Q-fig.typ` 用 `Qk`，`I-sum.typ` 有 `sw = 330 * k` 默认宽度）。
- 可用 `common/geo.typ` 的 `lbl` `seg` `poly` `circ` `anglearc` `rtmark` `dimh` `ticks` `pimg`；`step` 只给章文件用。

## 位图

- 只有 6 张：`D-man7.png`、`D-tree7.png`、`D-tree8.png`、`F-man22.png`、`L-pavilion.png`、`N-knot.png`——写实插画（人影、树、亭、绳结），二值化后由 `pimg` 放进画布，图内文字由 CeTZ 补。

## 反模式

- 段字母重复：`I-2-34to36`、`I-3`、`I-ex2-8`、`I-rev2`、`I-sum` 同属段 I；`L-3`（§3·7）与 `L-4`（§4·1）同属段 L。按文件名找图，不要按字母推断章。
- 不为“统一”新建 `A-base.typ`/`Q-base.typ`：A 段与 Q 段本来就独立。
- helper 复制（`lerp` 8 份、`isect` 7 份、`cpt` 7 份、`foot` 5 份）与 `k` 的 16 处定义：改约定要逐段同步。
- 不描摹位图成 SVG；不在位图里留字（`#plainfig` 的“（第 N 题）”也必须是 CeTZ 文字）。
- 当前 0 `#unclear`、0 TODO（`just todo geometry-2` 干净）；新增标记即阻塞发版。

## 热点

- `P-ex.typ` 520 行 / 21 幅图，全册最大；`L-3.typ` 462 行 / 16 幅；`M-ex.typ` 439 行 / 17 幅；`I-3.typ` 374 行（第 3 章 §3·1–3·2 + 脚注小方格图）。
- 导出最多的段：M 41、G 33、I 32、P 29、D 27。
- 注释常记“按…重算”（比例中项、1 cm = 33.5 像素），图上的点未必在原图位置；改图先读注释。

## 命令

```bash
just scan geometry-2 273-276 120 100                              # 量坐标（真实页像素）
just crop geometry-2 72 "226,420,350,634" books/geometry-2/figures/D-tree7.png
just crop-view geometry-2 112 "150,350,800,700" build/pages/f112.png 120
just check geometry-2
```
