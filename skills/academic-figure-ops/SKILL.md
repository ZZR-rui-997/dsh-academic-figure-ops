---
name: academic-figure-ops
description: 论文插图的操作规程与可执行工具——版心 14.65cm 的字号反算链、落盘尺寸验收、CFD 流场云图成图范式、图型选择、审丑清单、图件案例卡体例。出图、改字号、判断"这张图印在论文里字够不够大"、给第 3/4 章 CFD 图统一风格时先读。附两个可直接运行的脚本：figstyle.py（样式唯一实现）与 check_figure.py（只读验收器）。 触发词：出图 / 画图 / 论文插图 / 插图字号 / 图里字太小 / 图片尺寸 / 版心 / 落盘尺寸 / 分辨率 DPI / CFD 云图 / 流场图 / 云图配色 / 画等值线 / 图型选择 / 柱状图还是折线图 / 审丑 / 图片风格统一 / 第3章图 / 第4章图 / figstyle / check_figure / matplotlib 出图规范。
metadata:
  author: ZZR-rui-997
  tags: [figures, matplotlib, typography, cfd, publication-quality, thesis]
  canonical: 用户技能根目录（`~/.dsh/skills/`）下的 academic-figure-ops
  requires: [numpy, matplotlib, Pillow]
---

# academic-figure-ops — 本项目的"图怎么画、怎么验"

这个 skill 只干一件事：**让论文里的图在纸面上真的看得清**。

它不教通用可视化理论，也不提供"27 种图型大全"。它固化的是本课题反复踩过的坑：
**脚本里写着 10.5 pt，插进 Word 后只有 5.9 pt**——肉眼在图上看不出来，印出来才发现。

## 何时加载

出现下列任一情况，先读本 skill 再动手：

- 画新的论文插图（第 3/4 章 CFD 云图、柱状图、曲线图）；
- 调字号、改 figsize、"图里的字太小了"；
- 判断某张落盘图**是否达标**（`check_figure.py`）；
- 第 2 章与第 3/4 章图风格不统一，要拉齐；
- 写图注、排版分幅标号 (a)(b)(c)；
- 想在 Word 里对齐图与正文的视觉重量。

不适用：交互式仪表盘、数据清洗、纯统计分析（那是别的工具的事）。

## 一、核心概念：印刷字号 ≠ 脚本字号

这是整个 skill 的地基，先记住一条公式：

```
印刷字号pt = 图内设定pt × 14.65cm ÷ 落盘图宽cm
             └──────┘   └──────┘   └──────┘
              rcParams   版心宽        实际落盘
```

**为什么必须有这一步**：matplotlib 的 `font.size=10.5` 是"以画布英寸为基准的相对量"。
同一段 10.5 pt 文字，放在 5.77 in 宽的画布上，缩放进 14.65 cm 的版心时**正好还是 10.5 pt**；
放在 10 in 宽的画布上，缩进同一版心时**被压成 6.06 pt**。
纸张不会因为你的画布大就给你更宽的位置——它永远是 14.65 cm。

所以：**画布越宽，字号必须跟着放大，否则印出来越小。**

### 两种写法，同一个 PNG，无法从文件反推

本项目历史上并存两套写法。落盘 PNG 长得一模一样，检查器**无法从像素反推是哪一套**，
所以必须由使用者显式声明：

| | 口径①：use_size 约定 | 口径②：固定字号约定 |
|---|---|---|
| 代码 | `figstyle.use_size(13)` + `figsize=(13, ...)` | `rcParams['font.size']=10.5`，不调 use_size |
| 实际设定 pt | `10.5 × 13 ÷ 5.7677 = 23.67` | `10.5` |
| 印刷 pt | `10.5 × 13 ÷ 落盘宽in` | `10.5 × 5.7677 ÷ 落盘宽in` |
| 谁在用 | 第 2 章全部 10 张图、今后所有新图 | 第 3/4 章 364 个 CFD 脚本 |
| 检查参数 | `--canvas-w 13` | `--fs 10.5` |

**把口径①当成②算，fig1 会得到 4.62 pt（判 FAIL），真值是 10.41 pt（达标）。**
本项目本轮就是这样产出过"10 个自信的错误 FAIL"。
所以 `check_figure.py` 在两个参数都不给时**直接 exit 2 拒绝判定**，绝不用默认值猜。

### 为什么第 2 章要搞 use_size 这么绕

因为作者要保持 13 in 的大画布（好放细节、好调间距），又不让字号在缩小后变小。
`use_size(W)` 做的就是：`K = W / 5.7677`，然后把所有字号乘 K。
这样"画布宽 W、缩放回 14.65 cm"时，字号恰好回到 10.5 pt。**是恒等式，不是魔法。**

代价：画布越宽，图内字号越大，坐标区被吃掉越多。
`use_size(14.5)` 那种宽画布配小高度时，标签会挤——**优先改布局（加高、减分幅、缩边距），
不要硬压字号**，否则 ink 密度下不去。

## 二、解释器（这条错了会白跑）

必须用有 numpy + matplotlib + Pillow 的解释器。本机 PATH 上排第一的 `python`
**没有 numpy**，用它 import 会 `ModuleNotFoundError`。

- **绘图/检查**：带 numpy/matplotlib/Pillow 的数值解释器（py3.11+；本机路径见用户级 AGENTS「本机环境」）
- **改 docx**：DSH 自带运行时的解释器（py3.12，有 python-docx，**没有 matplotlib**；本机路径见用户级 AGENTS「本机环境」）

两个解释器分工，别混用。

## 三、三个动作

### 1. 画一张新图

```python
import sys
sys.path.insert(0, r"<本 skill 的 scripts 目录>")

import matplotlib.pyplot as plt      # ← 少这一行会 NameError: name 'plt' is not defined
import figstyle as fs

# 画布宽取 12–14.5 in（不是 5.77 in！理由见下面「分辨率」一节）
fs.use_size(13)                      # use_size 实参必须 == figsize 宽
fig, axes = plt.subplots(1, 2, figsize=(13, 5.6), layout="constrained")
...
fs.panel(axes[0], "(a)")             # 分幅标号写在坐标区下面，不写进标题
fig.savefig("out.png", bbox_inches="tight", dpi=300)
# 落盘 3900 px 宽 → 缩到 14.65 cm 后：字号 10.4 pt + 有效 676 dpi，两项同时达标
```

### 两个必须知道的排版坑（都是被实图否出来的）

> 下面这块**承接上一个示例**（`ax`/`fig` 已建好，`plt`、`fs` 已 import），不是独立可跑的代码。

```python
fs.fix_corner_labels(ax)   # 左下角 y 最小值的 "0.00" 与 x 最小值的 "0.0" 会叠在一起
fs.panel(ax, "(a)")        # 必须在 set_xlabel 之后、savefig 之前调用
```

- **角部重叠**：y 轴最小值标签向上留白、x 轴最小值标签向左留白，两者都在角上那块
  区域里画，constrained/tight 都不管。`fix_corner_labels` 把 y 轴极值标签改成
  "只向内长"（最小值 `va="bottom"`、最大值 `va="top"`），不改刻度值。
- **标号位置**：`panel()` 会先 `fig.canvas.draw()` **实测** x 轴名与刻度数字占到哪里，
  再把标号放在其下 6 pt。所以它必须在 `set_xlabel`/`set_title` 都调用完、紧接
  `savefig` 之前调用。早期两版（按坐标区高度比例 `dy=-0.28`、按固定 32 pt）都被
  实图否掉过：前者在 13×8.1 in 六分幅里偏出 21 mm，后者压住 `x / mm`。

### ⚠ 不要为了省事把画布改成 5.77 in

这是一个反直觉但已实测的结论（本节由导师 2026-11-24 的 DPI 要求触发重算）：

| 配方 | 印刷字号 | 有效分辨率（缩到 14.65 cm 后） |
|---|---|---|
| figsize 13 in @300dpi + `use_size(13)` | 10.4 pt ✅ | **676 dpi** ✅（线条图要求 ≥600） |
| figsize 5.77 in @300dpi + `use_size(5.77)` | 10.5 pt ✅ | **300 dpi** ❌（卡在照片级） |
| figsize 5.77 in @600dpi + `use_size(5.77)` | 10.5 pt ✅ | 600 dpi ✅（但文件 4 倍大） |

**有效分辨率 = 落盘像素宽 ÷ 版心宽(in)**，它只取决于"像素宽"，与 PNG 里标的 dpi 参数无关。
改为 5.77 in 虽然字号天然达标，但像素宽只剩 1730 px，分辨率掉到 300 dpi。

**所以第 2 章那套"大画布 + use_size"不是绕远路，而是一举两得**：
画布宽 12–14.5 in 既让字号有放大余地，又让像素宽足够。

### 要"可编辑的矢量图"（老师提过）怎么办

matplotlib 本来就支持 `savefig("x.pdf") / .svg / .eps`，**线条天然可编辑**；
但文字默认不可编辑，必须设三条 rcParams（`pdf.fonttype=42`、`svg.fonttype="none"`，
EPS 同 42）。已实测：42 之后 PDF 里 Times/宋体都嵌 FontFile2（TrueType），
SVG 保留 `<text>`，AI/Word 里能选中改字。**注意 `fit_and_save` 只能出位图**
（它用 PIL 量落盘宽，PDF 读不了）——矢量走两步法：先出一张 PNG 探针拿到
收敛的 `fit_scale`，再用同 scale 直接 `fig.savefig("x.pdf")`。完整说明与
实测数字见 `references/resolution-and-format.md` 的「⚠ 4. 矢量图要可编辑」一节。

**SVG 例外（2026-12-16 起）**：`fit_and_save` 收敛时会**顺带落一份同名 `.svg`
矢量母版**（`_redraw_save_svg` 同参重画；返回 dict 多一个 `svg_path` 键），
`apply_style` 已设 `svg.fonttype="none"` 保留 `<text>` 真文字。母版只作后期
改字/改版式的备份，**正文与 md2docx 构建链仍只用 PNG**——pandoc 无
rsvg-convert 时 SVG 进 docx 只有 Word 2016+ 能显示、WPS 可能空白
（2026-12-16 实测）。SVG 失败只降级打 stderr，不影响 PNG 主产物。
PDF 仍走两步法（本节上文），`fit_and_save` 不出 PDF。

### 2. 验收一张已落盘的图

```bash
# 口径②（第 3/4 章旧图）
python check_figure.py --fs 10.5 <目录或png>

# 口径①（第 2 章 / 新图；每张画布宽不同时用清单）
python check_figure.py --pair canvas_map.txt
#   canvas_map.txt 每行： 13.0,D:\path\fig1.png

# 加上分辨率判据（投稿/送审时用；线条图期刊常要 600）
python check_figure.py --fs 10.5 --min-eff-dpi 600 <目录>
```

两个判据互相独立：**字号**达标但**有效分辨率**不够，仍判 FAIL，修复建议会分开给。
退出码：`0` 全达标 / `1` 有不达标 / `2` 未执行（没声明口径、没路径、读失败）/ `3` 缺 PIL。
**`2` 和 `3` 都不能当成通过。**

### 3. 自动收敛

不想手算画布宽，用 `fit_and_save`：它落盘→量宽→**只调字号补偿**→再落盘，迭代到 ±2% 内。
（画布宽恒定不变——这是它和旧版的关键区别，见下「为什么不能靠改画布宽」。）

**⚠ 回调函数必须收一个参数**（这是最容易照抄错的地方）：

```python
import sys
sys.path.insert(0, r"<本 skill 的 scripts 目录>")

import matplotlib.pyplot as plt      # ← 本块自包含，两行 import 都要
import figstyle as fs

def make_fig(w):                       # ← 必须收 w（画布宽，in）
    fig, ax = plt.subplots(figsize=(w, w * 0.43))
    fs.use_size(w)                     # ← 必须按 w 设定字号
    ax.plot([0, 1], [0, 1])
    ax.set_xlabel("x / mm")
    return fig

res = fs.fit_and_save(make_fig, "out.png", canvas_w_in=13.0)
# 返回 dict：converged / path / canvas_w_in / saved_width_in /
#             set_pt / printed_pt / iterations / fit_scale /
#             effective_canvas_w_in / history          ← 共 10 个键
# 复核这张图时用返回的 set_pt：
#   python check_figure.py --fs <res["set_pt"]> out.png
# 也可以用画布口径但**必须**给补偿后的宽度：
#   python check_figure.py --canvas-w <res["effective_canvas_w_in"]> out.png
# 不要用 --canvas-w 13.0 —— 它假定 use_size(13.0)，而实际用的是补偿过的比例
```

写成 `def make_fig():`（不收参数）会直接崩
`TypeError: make_fig() takes 0 positional arguments but 1 was given`。

**为什么不能靠改画布宽**（旧版真踩过，值得记住）：回调里 `w` 同时进了
`figsize` 和 `use_size(w)`，于是

```
printed = (10.5·w/TW)·TW / (α·w) = 10.5/α      ← 与 w 无关！
```

`α` 是 tight 裁切比。旧版每轮令 `w ← αw`，`w` 一路缩到 2.7 in，
产出 919×496 px 的废图**还不报错**。正确做法是画布宽不动、只调字号补偿。

**⚠ `fit_and_save` 也管不了分辨率**：tight 会把画布裁窄（α 常见 0.8–1.0），
所以 `canvas_w_in=13` 落盘可能只有 10.7 in ≈ 3209 px，有效分辨率 **556 dpi**，
不到线条图 600。要 600 以上就把 `canvas_w_in` 给到 **≥14.5**（实测
14.0 in → 3449 px = **598 dpi 仍不达标**，14.5 in → 3570 px = **619 dpi
达标**，逐档表见 references/resolution-and-format.md）；`converged`
只表示字号达标，分辨率是独立的另一个判据，不要只看字号过了就算完。

## 四、硬参数速查（唯一权威表在 references/hard-params.md）

| 项 | 值 |
|---|---|
| 版心宽 | **14.65 cm = 5.7677 in**（A4，页边距 1800 twips = 3.17cm） |
| 轴标签 / 正文图内字号 | 印刷 **10.5 pt** |
| 刻度字号 | 印刷 **9.5 pt** |
| 落盘 dpi | 300 |
| 字体 | 英文 Times New Roman、中文 SimSun（西文在前） |
| 轴线 | 四边纯黑实线，`linewidth = 0.65K` |
| 刻度 | 朝内，top/right 都开；主刻度 `width = 0.65K`、`length = 3.0K`；**次刻度 `width = 0.55K`、`length = 1.7K`** |
| 单位写法 | 斜线 `x / mm`，**不用方括号** `[mm]` |
| 分幅标号 | `(a)(b)(c)` 画在**坐标区下方**，不写进标题 |
| 系列配色 | **Okabe–Ito 五色**，禁止灰度深浅区分系列 |
| 图注 | 写在 Word 里图的**下方**，不进图 |

`K = 画布宽in ÷ 5.7677`。用 `use_size(W)` 时这些已经自动乘好了。

## 五、第 3/4 章 CFD 图的已知状态（必须知道）

**22 张 CFD 图全部不达标**，实测 4.84–7.49 pt。与第 2 章（10.39–10.96 pt）
相比：按均值是第 2 章的 **57%**（6.02 ÷ 10.65），按端点则落在 47%–68% 之间。

根因（以下每个数字都是 2026-11-24 全量 walk 实测，不是估计）：

- `D:\Ansys\liexi\vof\` 下共 **368 个** `.py`（根目录 **364** 个 + `_scratch\` **4** 个），
  其中调用 `use_size(...)` 的 **0 个**、含 `14.65`/`5.7677`/`PRINT_W` 的只有 **1 个**
  （还是 `build_figure_doc.py` 里一句注释）。**没有任何脚本做字号反算**——这一条是全部问题的根源。
- 但不能说"它们都写死 `font.size=10.5`"：368 个里显式设成 10.5 的只有 **7 个**
  （`analysis_full.py`、`plot_check.py`、`plot_compare.py`、`plot_conclusions.py`、
  `plot_sideview.py`、`res_compare.py`、`sigma_compare.py`，占 1.9%）；设过
  任意 `font.*` 的 **16 个**（4.35%——注意这是 matplotlib 口径：只数真会画图的
  脚本；第 4 轮复核指出宽口径会把 3 个 python-docx 脚本误算进来、又漏掉
  `fig_agefix.py` 只设 `font.sans-serif` 的一处，宽口径的 19 个/5.2% 是错的）；
  其余多数直接用 matplotlib 默认字号。
  **准确说法是"绝大多数脚本根本没管字号"**，不是"都写死 10.5"。
- 这 22 张图由**5 个脚本**产出（按 `out = os.path.join(...)` 落盘模板核对，不是按
  figsize 数值巧合匹配）：`analysis_full.py` 13 张、`plot_conclusions.py` 5 张、
  `plot_sideview.py` 1 张、`res_compare.py` 1 张、`sigma_compare.py` 2 张。
  它们的**声明 figsize 宽 9.2–12.5 in**，**落盘宽 8.083–12.499 in**（`bbox_inches="tight"`
  会裁掉一点，tight 比值 0.837–1.000）。画布这么宽而字号不跟着放大，才导致印刷字号塌到 5–7 pt。
- **只看这 5 个产出者**，它们其实比想象中统一：`font.family` **1 套**
  （全是 `["Times New Roman", "SimSun"]`）、dpi **只 2 种**（150 与 180，**无一张 300**）、
  具名 cmap **4 种**（`RdYlBu_r`/`viridis`/`magma`/`cividis`）+ 一个自定义 `CM_AP`。
  **不要把"全仓库的问题"记到这 22 张名下**——用 SimHei/YaHei 的、用 `RdBu_r` 的、
  dpi 300/400 的，都是仓库里**别的**脚本（`fig_onepager.py`/`fig_agefix.py`/`_fig_ggroup.py` 等）。

**全仓库层面**（指 364 个绘图脚本整体，**不是**上面这 22 张的问题）另有三项并存：
配色至少 5 套（`RdYlBu_r`/`viridis`/`magma`/`cividis`/`RdBu_r` 外加若干自定义
`LinearSegmentedColormap`）、字体至少 2 套（`fig_onepager.py`/`fig_agefix.py` 等用
SimHei 或 Microsoft YaHei）、dpi 从 150 到 400 都有。这三条是 **grep + 抽样目视**得到，
不是 364 个逐条核。它们的意义是：改第 3/4 章图时**别顺手沿用仓库里随便哪个脚本的样式**，
一律走 `figstyle`。

修法不是重写 368 个脚本，而是**成图前统一走一遍本 skill**：
`figsize` 宽 12–14.5 in + `use_size(同值)` + `dpi=300`。这一个配方同时修好两个问题——
字号从 4.84–7.49 pt 提到 10.4 pt，有效分辨率从 247–390 dpi 提到 624–754 dpi。
**注意别改成 5.77 in 画布**：那样字号达标了，但有效分辨率只剩 300 dpi，不够线条图。
理由见 `references/resolution-and-format.md`。
具体范式见 `references/cfd-figure-patterns.md`。

## 六、文件地图

```
academic-figure-ops/
├── SKILL.md                          本文件：概念 + 三个动作 + 速查
├── scripts/
│   ├── figstyle.py                   样式唯一实现（apply_style/use_size/panel/fix_corner_labels/fit_and_save）
│   └── check_figure.py               只读验收器（两种口径 + 退出码契约）
├── absorbed/                         2026-12-02 第二阶段资产级吸收（登记表 absorbed-registry.yaml）
│   ├── scienceplots/                 SciencePlots ★9.5k MIT：期刊风格快速档（science/nature/ieee/cjk-sc-font）
│   ├── nature-figure/                nature-skills ★55.9k Apache-2.0：图形契约+语义色板+chart-atlas 10 图型基准
│   └── academic-figures/             dsh-scholar-suite：期刊参数卡 JSON（cn-core/ieee/nature…）+ verify_overlap_pixel.py 像素级验收
└── references/
    ├── hard-params.md                硬参数全表 + 反算链推导
    ├── resolution-and-format.md      分辨率与交付格式（导师要求的期刊基线 + 本项目换算）
    ├── chart-selection.md            按论证意图选图型（含 n 小怎么办）
    ├── cfd-figure-patterns.md        CFD 云图/流线/剖面的成图范式
cfd-3d-render.md             三维渲染章（pyvista 路线：3D 场景/多视角/实测坑，2026-11-26 新增）
tavotto-inspired-rules.md    从 Tavotto 吸收的七条硬规矩（图文件契约/preflight 四级/克制/多子图/字重/禁止绕路/期刊体例，口径对表见内，2026-11-26）
    ├── qa-checklist.md               落盘前核验清单（可勾选）
    ├── anti-patterns.md              审丑清单：看到就改
    ├── schematic-and-flowchart.md    示意图/流程图双轨画法（七原型/规格单/语义色表/验收清单）
    └── case-card.md                  图件案例卡体例（学别人的图怎么拆解）
```

### absorbed 资产用法（2026-12-02 第二阶段）

- **期刊风格快速档**：画 IEEE/Nature 系投稿图时，在 figstyle.apply_style() 之后按需叠加
  `absorbed/scienceplots/{ieee,nature}.mplstyle`（matplotlib style 路径加入后
  `plt.style.use(...)`）；中文字体行取 `cjk-sc-font.mplstyle`。主样式仍是 figstyle.py 唯一实现。
- **图型选择第 4 依据**：`absorbed/nature-figure/assets/chart-atlas/` 10 张基准图鉴；
  语义色板（baseline_dark #484878 / delta_up #2E9E44 / delta_down #E53935）并入
  anti-patterns 审丑参照；panel label 小写粗体 22pt transAxes(-0.05,1.06) 与
  figstyle.panel() 口径对照后统一。
- **像素级第二验收**：标签重叠肉眼难辨时跑 `absorbed/academic-figures/scripts/verify_overlap_pixel.py`；
  `scripts/journal/cn-core.json` 等参数卡与 hard-params.md 口径对照后取严者。
  详细登记与来源 license 见 `absorbed-registry.yaml`。

## 七、这个 skill 的边界（诚实说明）

- **不含 CFD 后处理模板**。调研过的 22 个 GitHub 仓库 + 12,960 个 DSH 插件市场条目里，
  `cfd/contour/streamline/vof/turbulence/paraview/ansys/fluent` 关键词命中全为 0
  （唯一相近的是 `TAO-QKV/Icarus-Figures` 的 flow field 分幅，非 CFD 专用）。
  所以本 skill 的 CFD 部分是从本课题自身需求提炼的，不是抄现成模板。
- **不接管统计**。n=3 要不要画柱、显著性怎么标，`references/chart-selection.md` 给判据，
  但统计检验本身不在本 skill 范围。
- **素材库（assets/case-gallery/，2026-11-24 收编第 1 批）**：19 张
  `shangjian2023/paper-figures` 鉴赏卡 + 配方脚本（wow=3 与高频用途优先；原库
  146 张的全量用途索引 `_purposes.json` 同收录）。画图前可查对应用途的卡片学手法；
  **案例是参考，验收线不变**。原作者无 license ⇒ 只学手法，不逐字复制进交付物。
  （两版——项目版与全局版——均已随包分发，逐文件 sha256 一致；扩展抓取用 `_case_fetch.py`。）
- **多栈现状**：正文图一律 matplotlib（可复现可审计）。交互探索可用 **plotly**
  （本机已装 7.1.0 + kaleido，静态导出冒烟通过 `_e2e\_plotly_smoke.png`）与
  **scienceplots**（IEEE/Nature 样式包，已装）——但两者成图**不得直接进正文**：
  不带本 skill 的字号/版心保证，须在 matplotlib 里重画走 `figstyle`，或在交付卡
  注明例外原因。R 语言栈本机未装（无 Rscript），需要时再补。
  **3D 渲染栈已补（2026-11-26）**：pyvista 0.49.3（VTK 9.7.1 底座）装入 venv，管真 3D 场景（裂隙双板/前锋面/等值面/多机位）——用法与三个实测坑见 `references/cfd-3d-render.md`；2D 云图不走渲染（那是样式问题，走 cfd-figure-patterns.md）。
- **遮挡审计（scripts/overlap_audit.py，第 1 版）**：渲染前机械检测"图例/文字压
  数据"（`audit_pre_render(fig)`，每线抽稀 400 点），落盘后位图启发式（大块纯白
  可疑区）；`--update-baseline` 可登记存量问题、基线外新问题=FAIL（做法学自
  shangjian2023 的 audit 基线）。双向冒烟已过：图例压 y=x 线 8 点报 1 条，
  外置图例 0 条。位图层判据有限，预渲染审计才是主判据。
- **不管 Word 里的排版**。图注字号、图表编号、题注位置是 `thesis-writing-ops` 的事（2026-11-25 起；原 `grouting-thesis-ops` 已弃用拆解）。
- **`check_figure.py` 只验字号与可选的分辨率**。它不判配色、不判可读性、不判论证是否成立。
  字号达标不等于图好——见 `references/anti-patterns.md`。
- **示意图/流程图管"规格与画法规程"，不管代画**。引言的技术路线图、试验章节的
  流程/装置示意走**双轨**：A 手绘轨（draw.io/PPT/AI 2023，给导师反复改的图）
  与 B 代码轨（TikZ over Overleaf，本机无 TeX 已实测；给同构迭代 ≥5 版的图）。
  判据、七原型、规格单体例、画法七条铁律、语义色表、验收清单——全部在
  `references/schematic-and-flowchart.md`（内化自 zLanqing / chingswy /
  coleam00 三家仓库的方法论，2026-11-24 用户拍板双轨保留）。
  落盘规格与数据图完全同口径：版心 14.65 cm、字号 ≥10.5 pt 印刷态、
  600 dpi PNG 或矢量 PDF/EPS；`case-card.md` 的 kind 字段已留「示意图 | 流程图」标签。

## 八、与本项目其他 skill 的分工

| skill | 管什么 |
|---|---|
| **本 skill** | 图怎么画、字号怎么反算、落盘怎么验、CFD 图长什么样 |
| `thesis-writing-ops` | 论文正文口径、术语/符号、已审计数值、docx 构建链、**图注文字写什么**（原 `grouting-thesis-ops` 2026-11-25 弃用，写作资产已迁入） |
| `fluent-pyfluent-ops` | Fluent 怎么跑、算例怎么读、结果文件怎么取 |
| `project-dept` / `thesis-dept` | 一个板块怎么开、怎么验收、台账怎么写 |
| `academic-ppt-ops` | 数据→图表进 PPT 归它（组会/答辩页里的结果图排版、页型、讲稿）；本 skill 只管图本身的画法与落盘验收，图进 PPT 之后的事不在这里 |
