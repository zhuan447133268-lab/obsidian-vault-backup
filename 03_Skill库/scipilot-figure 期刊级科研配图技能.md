---
date: 2026-12-18
source: GitHub `Haojae/scipilot-figure-skill` + 本机 383 KB 全量拉取、补齐依赖、隔离目录实跑（EDA / 中文样式 / 视觉自检 / 矢量导出）
url: https://github.com/Haojae/scipilot-figure-skill
type: 技能卡
tags: [AI工具, 科研绘图, 期刊配图, matplotlib, seaborn, 色盲安全, 中文图表, 视觉自检, MIT, Skill实测, 科研图与流程图培训课]
---

# scipilot-figure：先判「该用什么图」，再画期刊级数据图

> 本机安装：`~/.agents/skills/scipilot-figure-skill/`（ZCode 已自动识别，可直接 `/scipilot-figure-skill` 调用或按描述自动触发）
> 仓库：`Haojae/scipilot-figure-skill` · MIT · 3102 star / 118 fork / 5 open issues · 建仓 2026-05-18，最后推送 2026-06-15（到 2026-12 已停更半年）
> 体积很小：14 个文件、6 个脚本 1883 行、7 份参考文档 1939 行、`SKILL.md` 17 KB

## 一句话定义

一个 **AI 科研配图技能**，卖点不是「会 matplotlib」，而是**判断力**：拿到数据先做 EDA，再问你「这张图要论证什么」，然后才决定图型——顺手拦掉 n=5 画均值柱、双 Y 轴、饼图、rainbow 色图这类会被审稿人打回的做法。产物是 Nature / Science / IEEE / Elsevier / PNAS / 中文核心级的成图。

**它只管纯数据图**（折线 / 柱 / 散点 / 箱线 / 小提琴 / 热力 / 误差棒 / 分布 / 相关矩阵 / 多面板），**明说不做**示意图、流程图、架构图——那三条归 [[nsfc-roadmap NSFC 纵向技术路线图]] 和 diagram-design 一类。

## 它跟「普通画图脚本」的分水岭：8 步强制流程

| 步 | 做什么 | 缺了会怎样 |
|---|---|---|
| 0 | 问清「这张图要说服读者相信什么」+ 定位数据 | 换成另一个论点就该换图型，图型选错=白画 |
| 1 | `profile_data.py` 数据画像（列类型 / n / 分布 / 偏度 / 异常 / 分组 / 相关） | 不知道每组 n 是多少，后面选图全靠猜 |
| 2 | 查 `chart_selection.md` 的三轴决策框架选图 | 只会画用户点名的图，包括错的 |
| 3 | 查 `journal_specs.md` 拿栏宽 / 字号 / DPI | 出来是「好看」，不是「能投」 |
| 4 | `setup_style()` 配期刊预设 + 中文字体 | 中文全是方框，投稿前才发现 |
| 5 | 按 `plot_recipes.md` 配方画（`figsize` 直接给最终尺寸） | Word 里再缩放，9 pt 变 4.5 pt |
| 6 | **三层自检**：语义（18 条禁忌）→ 形式（合规清单）→ 视觉（渲 PNG + 程序审计 + AI 读图复核） | 带病导出，问题留到审稿意见里 |
| 7 | `export_figure()` 多格式 + 灰度预览，`check_figure.py --strict` 收尾 | 矢量变位图、色盲不可分 |

## 五条硬规则（它会主动坚持，不问你）

1. **按最终尺寸出图，绝不二次缩放**——matplotlib 字号是绝对 pt，Word 里缩 50% 直接不合格。
2. **矢量优先**——数据图一律 PDF / SVG / EPS，JPEG 是硬禁。
3. **色盲安全**——Okabe-Ito / seaborn `colorblind` + 线型/marker 冗余编码 + 灰度预览。
4. **最终尺寸下可读**——正文 7–9 pt，最小 ≥ 6 pt。
5. **误差必须交代**——SD / SEM / 95% CI / IQR + n + 检验方法 + 校正 + 符号含义，缺一样就不算完成。

## 主动拦截（这是它最像「顾问」的地方）

`viz_pitfalls.md` 实际 **18 条**（README 只写 15 条，口径漂移）。最常触发的是这几条：

| 触发 | 它的处理 |
|---|---|
| n<10/组 还要画均值柱（P1） | 不给画，改箱线 + stripplot；你坚持也至少强制叠点 |
| 双 Y 轴放两个无关变量（P2） | 指出「相关性是作图者捏造的」，改上下子图共享 x |
| 饼图 / 3D 柱（P3） | 改横向柱按值排序或热力图 |
| Y 轴不从 0 起（P4）、rainbow/jet 色图（P14）、一图塞五个论点（P12） | 逐条拦，并给替代方案 + 一句话理由 |
| 中文 / 负号 / 特殊符号变方框（P16） | 自检阶段直接判 FAIL，回改重渲 |

拦截时会给一句人话解释（「柱状的高度 + 一根误差棒无法告诉读者真实分布」），然后**尊重你的最终决定，但留下劝阻记录**。

## 参考文档地图（按需查，别一次全读）

| 文档 | 行数 | 什么时候翻 |
|---|---|---|
| `chart_selection.md` | 288 | **每次选图必读**：三轴决策 + 同一批数据不同论点→不同图 |
| `viz_pitfalls.md` | 376 | 自检前：18 条禁忌，P16–P18 是排版/渲染坑 |
| `plot_recipes.md` | 543 | 画的时候：10 节配方（9 类图 + Plotly 交互），可直接复制的代码 |
| `journal_specs.md` | 216 | 不确定栏宽 / 字号 / DPI / 字体装法 |
| `data_profiling.md` | 239 | 看不懂剖析报告 |
| `publication_checklist.md` | 132 | 投稿前过形式合规 |
| `visual_review.md` | 145 | 出图后：AI 读图 8 项清单 + 回改表 |

脚本侧（`scripts/`，1883 行）：`profile_data.py` / `setup_style.py` / `export_figure.py` / `check_figure.py` / `layout_tools.py`（`add_panel_labels` 一行对齐 a/b/c/d）/ `visual_qa.py`（`render_preview` + `audit_layout`）。

## 本机实跑记录（2026-12-18，隔离目录，未污染工作区）

依赖原本**缺三个**：seaborn / plotly / scienceplots 都没装。已补进 managed venv（Python 3.13.14，matplotlib 3.11.2 / pandas 3.1.2）。

| 环节 | 结果 |
|---|---|
| 造 3 组 × n=5 的 CSV 喂 `profile_data` | 正确输出列类型 / 偏度 / 相关，并给出 **`WARN: at least one group has n<10 — use box/violin + stripplot`**——P1 拦截确实是代码级，不只是文档口号 |
| `setup_style(journal='nature', lang='zh')` | 返回 `{'sciplots_used': True, 'cjk_font': 'Noto Sans SC', 'constrained_layout': True}`，`unicode_minus=False` 已设 |
| 画 2 面板（柱+点 / 散点分组） | Nature 味的确正：刻度朝内、细边框、a/b 自动对齐、图例无框；中文无方框 |
| `export_figure()` | 一次出 PDF + SVG + PNG(2164×904 @300dpi) + **灰度预览**，四种格式齐 |
| `check_figure()` | SVG / PNG CLEAN；PDF 报「字体可能未嵌入」——**误报**，见坑 3 |

## 四个必须知道的坑（全部本机实测，不是转述）

1. **`Noto Sans SC` 在这台机器只有 Thin 权重 → 中文图的自检闭环会永远卡红。** `setup_style` 按优先级选中 Noto Sans SC，但本机字体只装了 Thin 变体，matplotlib 逐条吐 `findfont: Failed to find font weight normal/bold`，而 `audit_layout()` 把这类 findfont 警告判成「缺字，成图会出现方框」，直接 FAIL。
   **解法（实测有效）**：`setup_style(lang='zh')` 之后覆写 `plt.rcParams['font.sans-serif'] = ['Microsoft YaHei'] + 原列表`，同一张图 `audit_layout` 立刻 **CLEAN**。选字体别只看「有没有中文」，要看「有没有 normal/bold 两个字重」。
2. **`SimHei` 缺 U+2212 减号。** 标题里手写 `−0.5`（真减号，不是连字符）会报 `Glyph 8722 missing from font(s) SimHei`。反过来说，这条抓得很准——`unicode_minus=False` 只管 matplotlib 自动生成的负号，管不了你自己打进去的字符。中文期刊用黑体时，负号统一走 ASCII `-`。
3. **`check_figure.py` 对任何中文 PDF 都会误报「字体可能未嵌入」。** 它只查顶层 Font 字典的 `/FontDescriptor`，而中文走 Type0 复合字体：顶层是 `/Subtype /Type0` 没有 descriptor，真正的 `/FontFile2` 挂在 `/DescendantFonts` 的 CIDFontType2 上。本机用 pypdf 拆开看过——`FJRDUC+MicrosoftYaHei` 的 `/FontFile2` 明明在。**这条 WARN 可忽略**；Type 3 检查仍然有效（那才是期刊真拒收的项）。
4. **Windows 控制台中文报错全是乱码。** Git Bash 走 cp936，FAIL 的说明文字会变成「妫€娴嬪埌缂哄瓧」。跑之前 `export PYTHONUTF8=1`，否则你会对着乱码查半天。

另有一处文档口径不一致，看的时候别被绕：`README.md` 说 15 条坑 / 9 类配方，`SKILL.md` 说 18 条 / 9 类，`plot_recipes.md` 标题写「七类图配方」而实际有 10 节。**以文件实际内容为准**（18 条 / 10 节）。

## 与相邻技能的分工

| | scipilot-figure（本卡） | [[nsfc-roadmap NSFC 纵向技术路线图]] | scientific-figure-making / PaperBanana 类 |
|---|---|---|---|
| 管什么 | **有数据**的统计图 | 技术路线图 / 研究框架图 | 靠想象生成的机理示意图 |
| 产物 | PDF/SVG/PNG 期刊图 | 印刷级 SVG/PDF + drawio | PNG 概念图 |
| 前提 | 本地 Python + 数据文件 | 本地 Python，零 pip 依赖 | 要 Gemini / OpenRouter key，花钱且不可复现 |
| 判断力 | 强：会拦你画错图 | 中：版式固定 | 弱：图好看但结论未必对得上数据 |

一句话：**要「准确+可复现+能改」走本 skill；要「一眼看懂的申报版式」走 nsfc-roadmap；要「凭空想象的概念图」才轮到第三个。**

## 课程 / 教师场景适配（对 [[科研图与流程图培训课-主索引]]）

- 它正好补上那门课**路线 2「期刊级数据图」**原先用 SciencePlots + figures4papers 手搓的空缺：**先判断再画**这段判断力，比配色和代码更值钱，而它把这段判断写成了可查的表（`chart_selection.md` 三轴 + `viz_pitfalls.md` 18 条）。
- **不能原样给老师装**：链路是 Python 脚本 + CLI + venv，与面向教师材料「去技术术语」的要求冲突。给老师用的是它的**两张表**（选图决策 / 避坑清单），不是它的脚本。
- 更适合当 `course-maker` 里「**AI 产物验收标准**」的第二个教学案例，和 [[bigdata-dashboard 可视化大屏技能]] 那张卡一个路数：*构建成功 ≠ 能看，必须渲染出来自己看*。本 skill 的 v2.1 视觉自检闭环（渲 PNG → 程序审计 → AI 读图 → 回改）本身就是可以脱离它单独教的验收协议。
- 坑 1 特别适合当课堂反例：**「字装上了」不等于「字能正常显示」**——一个字体只装了 Thin 权重，就足以让自动自检永远红。

## 边界与风险

- **停更半年**（最后推送 2026-06-15），依赖版本是按 matplotlib 3.7 / seaborn 0.13 写的，本机 3.11 + pandas 3.1 能跑通，但没有上游维护兜底。
- 5 个 open issues，未被回应；出问题只能自己改脚本（好在 1883 行、结构清晰，改起来不难）。
- 它是**提示词 + 脚本**，判断质量仍取决于模型听不听话；真正的硬约束只有脚本里那几条（n<10 警告、字体检查、DPI、灰度预览）。
- 只做数据图。别拿它画流程图、机制图、架构图——它会明确拒绝，你也别硬掰。

## 相关链接

- [[Skill库 MOC]]
- [[科研图与流程图培训课-主索引]] — 路线 2「期刊级数据图」的直接候选
- [[nsfc-roadmap NSFC 纵向技术路线图]]（图示/路线图，与本卡互补不重叠）
- [[bigdata-dashboard 可视化大屏技能]]（同属「产物必须实渲验收」一族）
- [[Skill判定标准]] · [[搭建自生长知识库]] · [[保存对话并提取可沉淀内容]]
- 上游：https://github.com/Haojae/scipilot-figure-skill