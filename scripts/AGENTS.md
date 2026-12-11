# scripts/ — 辅助 CLI

8 个独立 Python 脚本（共 557 行），每个是 `argparse` 命令行，**不互相 import**，也没有包。用法就是文件顶部的 docstring，改行为先改 docstring。

| 脚本 | 用途 |
|---|---|
| `render-pages.py` | 原书页 → `build/pages/pNNNN.png`；`--offset` 是 PDF 页序与原书页码之差，`--grid` 叠坐标网格，`--raw` 按 PDF 页序 |
| `split-volume.py` | 按 `math-volumes.json` 的页范围从合集切出 `original/<册>.pdf` |
| `book-scan.py` | 打印某册的扫描路径与 offset（物理第一册硬编码 offset 4，其余查 json） |
| `solo-compile.py` | 单独编译某册一至几个章文件，`--ch/--sec/--fig` 是"进入该文件前"的计数器值，`--back` 排附录 |
| `crop-figure.py` | 裁写实插画 → 灰度 → 二值化 PNG，`--blank` 涂掉原图文字，`--scale 1.0657` 换算缩放预览坐标 |
| `crop-view.py` | 放大一块页面并叠真实坐标网格，量图坐标／认小字 |
| `replace-terms.py` | 按 `common/*.tsv` 整词替换旧用词，默认试运行，`--apply` 才写 |
| `audit-pdf.py` | 成书审计：字体白名单、书签落页、目录页码、行重叠、孤行，`--sheets` 出缩略图 |

非 Python 配套：`py.sh`（NixOS 上补 libstdc++ 后 `uv run python`）、`get-fonts.sh`／`.ps1`、`math-volumes.json`。

## 踩过的坑

- **必须经 uv**：`bash scripts/py.sh …`（或 `uv run python …`），依赖在 `pyproject.toml`、锁定在 `uv.lock`。直接 `python`／`pip` 会拿到没有 PyMuPDF 的环境。
- **两套坐标**：`render-pages.py` 默认 200 dpi 输出宽 1671 px，看图工具常缩到 1568 px 显示——在显示图上量的坐标要乘 `1.0657`。量图坐标用 `crop-view.py --grid` 或 `render-pages.py --grid`，网格数字是真实整页坐标，不要目测。
- **offset 因册而异**：物理第一册是整册 PDF、offset 4；数学册是切出的单册，offset 取 `math-volumes.json`（algebra-2 是 8，geometry-2 是 4 …）。先 `book-scan.py` 查。
- **书签页码不可信**：`split-volume.py` 头部写明「页范围不要照抄合集书签」，解析几何的一级书签就错位；范围一律看扫描核实。
- **换词脚本的边界**：跳过 `//` 与 `/* */` 注释（`// 原书作 xxx` 要留旧词），标题行只报告不改（由负责人定），重新定义的正则要能排除"现象、对象、第二个"这类。先试运行、逐条看命中，再 `--apply`。
- **审计的白名单**：`audit-pdf.py` 的 `OPEN_FONT_HINTS` 只认 LXGW／WenKai／Noto／NewCM 系；出现别的字体名说明有商业字体混进来，报错行（MISMATCH／OVERLAP／ORPHAN）要人看。
- **solo 编译的计数器**：`--ch` 填"前一章号"（文件自己带 `= 章名`）或"当前章号"（文件从章中间开始），填错只会得到错误的节号/图号，不会报错。

## 禁止

- 不提交 `original/`、`*.pdf`、`build/`、`fonts/`、`__pycache__/`（`.gitignore` 已挡，别用 `-f` 绕过）。
- 不加跨脚本 import、不建包：这些脚本要能单独拷出去跑。
- 不把 PDF 页码当原书页码；不凭看图工具缩略图估坐标。
- 不在脚本里写死某册路径（`physics-1` 的 offset 特例是唯一例外，且有注释）。

## 常用

```bash
bash scripts/py.sh scripts/book-scan.py geometry-2                       # 查扫描路径 + offset
bash scripts/py.sh scripts/render-pages.py original/geometry-2.pdf 7-9 --offset 4 --dpi 120 --grid 100
bash scripts/py.sh scripts/crop-view.py original/geometry-1.pdf 112 "100,420,900,800" build/pages/f112.png --offset 6 --dpi 200 --zoom 2 --grid 50
bash scripts/py.sh scripts/split-volume.py algebra-2
bash scripts/py.sh scripts/solo-compile.py geometry-1 ch01.typ ch01b.typ --ch 1 --sec 5 --fig 12
bash scripts/py.sh scripts/replace-terms.py --book algebra-4 --map common/math-terms.tsv
bash scripts/py.sh scripts/audit-pdf.py build/physics-1.pdf --sheets build/sheets
```
