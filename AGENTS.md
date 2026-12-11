# 数理化自学丛书 数字化项目

## 目标

把《数理化自学丛书》（上海科学技术出版社，1960–70 年代版）的扫描版 PDF 重新排版成**可检索、可复制、清晰的数字版 PDF**，用于普及教育。
不是 OCR 后叠一层文字，而是**用 Typst 源码重新排版**：正文、公式、表格、插图全部重建。
**重现的是内容，不是版面**：文字、公式、数据、编号、章节结构必须忠实于原书；版式（字号、页面、颜色、边注位置、分页）用统一的现代图书模板，不追求与原书逐页一致。

## 结构

```
original/            原书扫描 PDF（只读，不入 git）
books/<分册>/        "英文学科名-册号"，如 books/physics-1/；physics-1 是样板册
  main.typ           样式导入 → front-matter → tableofcontents → main-matter → 章 include → back-matter → appendix
  chapters/          chNN.typ 及续篇 chNNb/c/d/e.typ（按原书页界切分，非"一章一文件"）
  figures/           CeTZ 源码（多按章/页段打包 + *-base.typ）与清理后的位图 PNG
  appendix/          review.typ 总复习题、answers*.typ 习题答案、附录
  CHECKLIST.md       逐页核对与存疑（☐/✔/保留）；REVISIONS.md 已定改动
common/              series.typ 样式与组件、geo.typ 几何图元、TERMINOLOGY.md、*-terms.tsv
scripts/             渲染原书页、裁图、核对、换词、单章编译（uv 运行，见 COMMANDS）
docs/                GUIDELINES.md 目录规范、TYPESETTING.md 模板与方框、BUILD.md 构建与字体
.agents/skills/digitize-book/  录入/核对/改订/发版 skill（SKILL.md 入口）
build/               编译产物（不入 git）
```

## 目录约定

- 12 个分册：algebra-1…4、analytic-geometry、geometry-1/2、physics-1/2/3、solid-geometry、trigonometry；分册表与各册地图见 `books/AGENTS.md`、`books/<分册>/AGENTS.md`。
- `.gitignore` 排除所有 `*.pdf`、`original/`、`build/`：**只提交源码**；成书 PDF 不入库，通过 GitHub Release 发布（见"发版"）。
- **永远不要修改、移动、删除 `original/` 下的文件。**

## 原书情况

- 扫描件为纯图片（无文字层、无书签）。**页码偏移按册不同**：physics-1 = PDF 页序 − 4，physics-2/3 = − 5，数学册见 `scripts/math-volumes.json` 与各册 `main.typ` 首行注释。
- 物理第一册：536 页、15 章；扫描缺封面、"第二版出版说明"、"编者的话"——不收录、不留 TODO、**不要编造**。册内细节见 `books/physics-1/AGENTS.md`。
- 结构：章 → 节（`§1·1`）→ 小标题（粗体无编号）；每节后"习题 x·y"，章末"复习题"，书末"总复习题""习题答案"与附录一、二。章、节标题暂取自原书目录，录入时以正文为准。
- 内容元素（保留语义，呈现由模板定）：边注（要点提示，如"量度就是将待测量与标准量进行比较"）、粗体关键词、图号"图 1·10"＋图题、表格、行内及行间公式。
- 标点：原书句末"．"**统一改用"。"**（唯一标点改动，已确认）；其余照原书用全角中文标点（，、；：？！""（））。小数点、公式和数字里的"."不变（1.8 米）。
- 编号用中间点 `·`（§1·1、图 4·6、习题 1·2），保持原样，不要改成 `.`。
- 用词为当年用法（公斤、公里、尔格、马力、"米/秒"等）。数字版是**改订版**，是否现代化**以 `common/TERMINOLOGY.md` 为准**（逐条登记"替换/加注/照录/待定"）。表里没有的一律照原书，不自行现代化；新词条先加入该表，等负责人确认再改源码。注释只能用脚注并标"数字版注"。

## 技术栈

- **Typst 0.15**（`typst` 已在 PATH）。构建：`typst compile books/<分册>/main.typ build/<分册>.pdf --root . --font-path fonts --ignore-system-fonts`；写作时 `typst watch` / `just watch`。导出某几页 PNG 核对：输出改成 `"build/check-{p}.png"` 再加 `--pages 5-8 --ppi 150`。`--root .` 是为了让各书能 `#import "/common/series.typ": *`。
- 图书模板：主选 `@preview/bookly`，备选 `orange-book`、`concise-history`（理由见 `docs/TYPESETTING.md`）。**模板只在 `common/series.typ` 中引用，各书不得直接 import 模板。**
- 字体**只用开源免费字体**（OFL）：正文宋体 `Noto Serif SC`，标题/强调黑体 `Noto Sans SC`，边注与图题楷体 `霞鶩文楷`（LXGW WenKai，Typst 只认这个中文族名），西文与公式用内置 `New Computer Modern`。**禁止** SimSun、SimHei、KaiTi、Microsoft YaHei、Times New Roman 等商业/系统字体。字体在 `fonts/`（不入库，`just fonts`：Windows 走 `scripts/get-fonts.ps1`，Linux/macOS 走 `scripts/get-fonts.sh`）；编译必须带 `--font-path fonts --ignore-system-fonts`；字体选择集中在 `common/series.typ`。
- 公式用 Typst 原生数学（`$ v = s / t $`）。中文单位写公式外或用 `"米/秒"` 文本；三角函数写内置 `tan`、`cot`、`arctan`（原书作 tg、ctg、arc tg，已按 `TERMINOLOGY.md` 统一）。
- 插图优先 **CeTZ**（`@preview/cetz`）重绘示意图、受力图、坐标图、几何图；写实插画用原扫描裁剪 + 去底色/二值化 PNG，放 `figures/`，源码注释记来源页。首次使用 `@preview` 包需联网下载。
- Python 3.10 + PyMuPDF（`import pymupdf`，限 1.x），一律经 **uv** 运行（依赖在 `pyproject.toml`，不直接调 `python`/`pip`）。Linux/macOS 用 `bash scripts/py.sh` 代替 `uv run python`（NixOS 上补 libstdc++，否则 PyMuPDF 无法 import）。例：`uv run python scripts/render-pages.py original/<扫描>.pdf 1-6` 按原书页码渲染到 `build/pages/p0001.png…`（默认 offset 4、150 dpi）；`--raw` 按 PDF 页序（0 起计），用于目录页。

## WHERE TO LOOK

| 任务 | 位置 | 说明 |
|---|---|---|
| 改版式、组件、字体、编号 | `common/series.typ` | 见下方 CODE MAP |
| 某册结构、页码偏移、坑 | `books/<分册>/AGENTS.md`、`main.typ` 首行注释 | physics-1 是样板 |
| 某处存疑 / 改动依据 | 该册 `CHECKLIST.md` / `REVISIONS.md` | 登记制，先登记再改 |
| 用词是否现代化 | `common/TERMINOLOGY.md` + `*-terms.tsv` | 表外词照录 |
| 录入、核对、改订、发版流程 | `.agents/skills/digitize-book/SKILL.md` | 另有 parallel-brief / pitfalls / geometry / verify-scans / revise-book |
| 模板选型、构建、目录规范 | `docs/TYPESETTING.md`、`docs/BUILD.md`、`docs/GUIDELINES.md` | |
| 发布管线 | `.github/workflows/release.yml`、`.github/release-notes.md` | 非商业声明不得删 |

## CODE MAP

`common/series.typ`（511 行）是全丛书唯一依赖；各书只调用组件，不重复写样式。表中组件在正文里加 `#` 调用（如 `#fig("1·1", image(...))[图题]`、`#plainfig(…)`）。章、图、习题编号统一用 `·` 分隔，由 `heading-numbering` / `dot-numbering`（46–52 行）生成，不要手写编号串。

| 组件 | 行 | 用途 |
|---|---|---|
| `title-page` / `series-book` | 57 / 73 | `#show: series-book.with(title:, volume:)`，版式、页眉页脚、字体 |
| `tableofcontents` / `front-matter` / `main-matter` / `back-matter` | 195 / 197 / 202 / 213 | `main.typ` 分区；`back-matter` 内总复习题、答案、附录的一级标题不编号，照原书写全称 |
| `sidenote` / `fig` / `plainfig` / `px-canvas` | 247 / 265 / 290 / 280 | 右侧页边注；编号插图（图号不符则编译报错）；并排小图；像素坐标 CeTZ 画布（y 向下） |
| `exercise` / `review` / `answers` / `answer-line` | 308 / 321 / 496 / 470 | 习题（自动 label `ex-x·y`）、复习题、习题答案（引用不存在的习题即报错）、行内答案 |
| `ex` / `example` / `sol`（`solution`）/ `definition`（绿）/ `rule`（紫）/ `remark` | 418 / 376 / 393 / 383 / 443 / 445 / 423 | 彩色框；`analysis`、`note-small`、`attention` 是 `remark` 预设 |
| `eqn` / `eqno` / `eqsys` / `tab` / `edot` / `summary` / `unit-check` | 357 / 473 / 483 / 367 / 450 / 345 / 333 | 行间公式编号、式号、方程组、表、重点下划线、小结、单位检查 |
| `unclear` / `dnote` | 508 / 511 | 黄底标存疑；脚注"数字版注" |

## CONVENTIONS

- 标题：`= 章名`（章号自动）、`== 节名`（自动编号 `§1·1`）、`=== 小标题`（不编号、不进书签；立体几何用于节之上的分组，解析几何第 4 章用于五组圆锥曲线，三角仅 `ch03`）。`#sidenote[…]` 写在正文中对应的位置，排右侧页边。
- 章文件按**原书页界**分段：`chNN` + 续篇 `chNNb/c/d/e…`，续篇**不写** `= 章名`（章号、节号、图号靠前文计数器）；`#include` 顺序 = 原书页序，不是章号序（algebra-3 的 `ch04e` 排在 `ch04d` 前）。`just chapter` 只编 `chNN.typ`，续篇必须 `just solo <分册> "ch01.typ ch01b.typ" --ch 1 --sec 5 --fig 12`（flag = 进入该文件前的计数器值）。
- `#fig("X·Y", …)` 的图号必须等于自动编号（否则 assert「图号不符」）；数学册图题参数一律空 `[]`。插图粒度按册不同：physics-1 基本一幅一文件 `figures/figX-Y.typ`，其余多按章/页段打包成图库（`bk-figs.typ`、`A-figs.typ`、`c2a-p41-43.typ`）＋ `*-base.typ`。
- 图坐标 dpi 与 `k` 按册不同（geometry-1 200 dpi、`k=0.0152cm`；geometry-2 等 120 dpi、`k=0.0152cm`；solid-geometry 200 dpi；trigonometry 200 dpi、`k=0.012cm`；analytic-geometry 逐文件 `k`）——重测必须用文件头注释声明的同一 dpi，否则数值差约 1.67 倍。
- 各册 `main.typ` 的 show 规则不要删：12 册都有 `math.equation.where(block: false): it => it + sym.wj`（标点不落行首）；数学册另加 `math.display(it)` + `bounds`（行内分式按整号大小撑行高）。
- `#answers("x·y")` 必须与正文 `#exercise` 字符串一致（physics-1 只到节 `"5·1"`；physics-2/3 带子组 `"2·3(1)"`；立体几何用行内 `#answer-line`；解析几何用区间 `"4·1~4·2"`）。答案只列原书有答案的题，缺口照录。
- 彩色方框（版式，不改字；细分只改 `title:`）：定义类 `#definition`（绿：定义、记号、约定）；结论类 `#rule`（紫：公理、定理、推论、引理、命题、性质、法则、公式、决定运算做法的规定）。套框只包成段的正式陈述，一字不增删；夹在句子里的名词解释不套。数学各册已套，物理册只有提示框与例题框。细则见 `.agents/skills/digitize-book/parallel-brief.md`、`docs/TYPESETTING.md`。

## 工作流程（每次处理一段内容）

1. 用 `just scan` / `scripts/render-pages.py` 把原书页渲染成 PNG（150–200 dpi，放 `build/pages/` 或 scratchpad），**逐页看图**再录入；不凭记忆或"常识"补写。
2. 按页录入 Typst，文字、公式、表格逐字核对；识别不清写 `#unclear[猜测]`（CeTZ `content()` 内写 `unclear(...)`），并在提交说明列出页码。
3. 源码标页界：段间 `// p.96`；段落中间用行内 `……测量和/* p.2 */计算……`，**不要断行**（独占一行的注释会让前后换行变成多余空格）。公式内中文单位写在引号里、前不加空格：`$1 "千米" = 1000 "米"$`。
4. 插图先判能否 CeTZ 重绘，保留原图号、图题和图中标注字母（F、G、O、s、t）；示意图、几何图、坐标图、受力图、刻度、线条图一律重绘，图中文字数字不得留在位图里；写实插画保留二值化 PNG，加字前用 `--blank` 涂掉原位图文字。**不用自动描摹（vtracer 等）把位图转 SVG**（原扫描约 130 dpi，试过把"0"变"U"）。
5. 量坐标：`render-pages.py … --dpi 200 --grid 100` 输出 `*-grid.png`，按网格数字读；不按看图工具里的缩略图估（见 NOTES）。
6. 看不清的刻度值、数字：图中用 `unclear` 黄底标出 + 源码 TODO，提交说明列页码，不凭常识补。
7. `just check <分册>` 无错误、无警告后 `just png` 导出，与原书对应页**逐段核对内容**（文字、公式、数字、图中标注），不核对版面。
8. 一次提交一两个小节，提交信息写明范围，如 `物理第一册: §4·5 匀速直线运动的路程图线和速度图线 (p.96–101)`。

## 质量要求

- 忠实原文第一：不改写、不删节、不擅自"纠正"；改动只限已登记项目——明显印刷错误/原书错误经负责人确认后改（源码加 `// 原书作 xxx`，登记 `REVISIONS.md`）；用词现代化按 `TERMINOLOGY.md`；顺序永远是**先登记，再改源码**。
- 公式必须是真正的 Typst 数学，不能是图片。
- 成书 PDF 要有书签（`outline` + heading 自动生成，章/节两级）、可复制中文文本、可搜索，并设 `document(title: …)`。
- 习题答案与习题编号一致，用 label/ref 交叉核对。
- 风格统一：所有分册共用 `common/series.typ`；新册开工前先看同科已有分册的做法。

## 发版

成书 PDF 由 GitHub Actions 编译并作为 **GitHub Release 附件**发布，PDF 本身不进 git，原书扫描件永远不发布。

- 管线 `.github/workflows/release.yml`；说明模板 `.github/release-notes.md`（含"仅供非商业学习"使用声明，**不得删除**）。
- tag 格式：`v<版本>`（全部分册一起发，一个 Release 附全部 PDF，如 `v0.0.1`）或 `<分册>-v<版本>`（单册，分册名即 `books/` 下目录名，如 `physics-1-v0.1.0`）。
- 发版前：① 每册 `just check <分册>`（或 `just tag-all` 一次检查全部）无错误、无警告，`just todo <分册>` 无遗留 `#unclear` 和 TODO（有就先说明）；② 每册 `REVISIONS.md`、`common/TERMINOLOGY.md` 已更新且与源码一致；③ 工作区干净，改动全部提交。
- 步骤：`just tag-all 0.0.1`（检查全部分册并本地打 tag，不推送；单册 `just tag <分册> 0.1.0`）→ 负责人确认 → `git push origin v0.0.1`。也可在 Actions 页手动运行（默认只生成草稿）。
- **推送 tag、公开 Release 属对外发布，必须先得到负责人明确同意，不得自行 push。**
- 产出：`<分册>-v<版本>.pdf`、`.pdf.sha256`、`-REVISIONS.md`；构建时检查页数、书签、文本层。

## COMMANDS（仓库根执行）

```bash
just check <分册>        # 整书编译，任何错误/警告即失败（提交前必跑）
just watch <分册>        # 写作时监视
just chapter <分册> <N>  # 单章 → build/solo/chNN.pdf；chapter-png 导出单章 PNG
just solo <分册> "ch01.typ ch01b.typ" --ch 1 --sec 5 --fig 12 --png 1-3   # 续篇
just png <分册> 20-24    # 成书页导出 build/check-*.png
just scan <分册> 7-9 200 100   # 原书页 + 坐标网格；scan-plain 无网格，scan-toc 目录页
just crop / crop-view / find / stats / todo / clean
just fonts               # 下载 OFL 字体到 fonts/
just tag <分册> 0.1.0  /  just tag-all 0.0.1   # 本地打 tag，不推送
uv run python scripts/audit-pdf.py …   # 成书核对；replace-terms 按 TSV 换词；book-scan 页码表
```

## 不要做的事（ANTI-PATTERNS）

- 不要把 PDF 或扫描图片原件提交进 git（裁剪重制的插图 PNG 除外）；成书 PDF 只通过 Release 发布。
- 不要一次性批量 OCR 后不加校对就入库。
- 不要为了排版好看而改动原书的章节结构、编号或措辞（版式可以自由，内容不能动）。
- 不在章文件重定义 `series.typ` 已有的组件（`ju fen dou rt mx cols gap eqno eqsys` …）；physics-1 的 `ch03.typ:32` 局部 `eqn(body, n)` 参数序相反，`ch05.typ:22` 另有局部 `eqn`，**都不要“统一”**，否则整章式号错位。
- 不 `#import "@preview/bookly"` 或任何模板包，只用 `"/common/series.typ"`；不把 `CHECKLIST.md` 标"保留"的存疑当错字改；不改 `#exercise("x·y")` 编号串去"对齐"答案——改答案。
- 未消除的 `#unclear`/TODO 不进 tag；`just todo` 只匹配 `#unclear` 与 `unclear[`，漏函数形式，需补 `grep -rnE 'unclear\(' books/<分册>/figures`。

## NOTES

- `scripts/math-volumes.json` 是数学册页码偏移与扫描路径的唯一来源；各册 `main.typ` 首行注释写扫描来源、切册方式、偏移，改换算先读它。
- 看图工具显示宽 1568 px，真实宽 1671 px（差 6%）：不要按显示图估坐标；若必须量显示图，裁图加 `--scale 1.0657`。
- 立体几何原书缺 7 页（p.173、175、177、179、181、183、185），依 1982 年上海人民出版社第二版补录，每处 `#dnote` + 接缝注释，规则在该册 `REVISIONS.md`；缺页上的图在 `figures/I2-fill.typ`、`J2-2-55to63.typ`。
- 未决标记实测：algebra-2 3、algebra-3 2、physics-2 4、physics-3 5 `#unclear`+2 TODO、geometry-1 2 图内 `unclear(`+1 TODO，其余 0；`books/AGENTS.md` 的表格以实测更新。
- 所有分册的 `appendix/answers*.typ` 只列原书有答案的题；题号后的"."是题号标点、不是句末标点，不改。
