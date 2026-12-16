---
title: 第二届国际工程智能大赛 PNG2SVG · 当前状态
date: '2026-12-16'
status: active
tags: [project, competition, current-state, png2svg]
handoff: '[[PNG2SVG-完整交接-20261216]]'
---

# PNG2SVG 工程图比赛 · 当前状态（CURRENT）

> **接手入口，一屏内**。最后更新：**2026-12-16 10:45**。
> 本轮细节与全部实测数字：[[PNG2SVG-完整交接-20261216]]
> 闸 1 评估：[[闸1-开源线检测评估-20261216]] · 日志：`D:/06-比赛/第二届国际工程智能大赛/.workbuddy/memory/`（12-16 全天）+ `MEMORY.md`（项目硬要求）
> 物理工作区：`D:/06-比赛/第二届国际工程智能大赛/PNG2SVG/`

---

## 一句话现状

**有效分 44.02（12-16 09:00，submit_prelim2 骨架管线上榜；此前 40.33 = 旧包）。样题 48.29，oracle（当前几何+满分标签）59.75，榜首 78.44。用户目标已调整为：先冲 50 保后续，再在 50 基础上往前冲。现执行闸 1（开源线检测评估）：M-LSD 已判死（001 prim 0.124/0.136 vs 基线 0.552）；DeepLSD/HAWP 卡在 C++/CUDA 编译（等 4060 上线）；LETR 权重不可达。柱判据 007 端到端已测：+2.07 单题（总分 +0.21），兑现率 16.2%。**

### 12-16 上午关键更正与结论（09:30~10:45）

- **量级更正**：拆解表「Δ分」= 单题分，总分贡献 ÷10。concrete_column 总 +2.08、stairs +1.53、**全类语义满额 +11.46**（= 59.75−48.29）。之前说的「+36 空间」是 10 倍错。
- **语义逐类拆解**（sem_dissect）：前五 = concrete_column 2.08 / stairs 1.53 / wall 0.99 / rebar 0.95 / elevator 0.71（总分贡献）。
- **柱判据（几何检框）v1**：`col_rec.py` 向量域正交框检测——007 P 0.73/R 0.87 可用；005/008/009 误检爆表（卫生间/门洞/设备基础框）不做。
- **007 端到端**（`col_e2e.py` → `out/skel/colrec/007.svg` → `out/official/007-colrec`）：奖励 54.36→**56.43**（+2.07 单题 / +0.21 总分）；sem 0.0089→0.0814（oracle 0.457）；column f1 0.506（oracle 0.697）；**兑现率 16.2%**；差因：错框 fp166（oracle 40）+ macro 分母 7 类 vs GT 4 类稀释。
- **闸 1**：见 [[闸1-开源线检测评估-20261216]]；4060 机器 `oceg@192.168.1.240`（见该笔记）等上线。
- **项目硬要求（12-16 用户定，已写 .workbuddy/memory/MEMORY.md）**：建议必须基于全部客观事实+服务冲 80；禁止无用功；无解即停问用户；开源先评估后用。

### 事实校准（12-16 10:50，对官方源码/race-detail 复核）

- ✅ 权重 40/30/20/10（`metrics.reward_weights`）；总分=20 题等权均值、缺交/无效 0 分、取历史最高、每天 3 次、前 10 进复赛；每赛题 1/2/3 等奖各 1 支（2.5/1.5/1 万）→ 前 3 有奖；赛道奖金 10 万；复赛封闭内网+统一国产大模型 API；初赛截止 2027-02-15（官方 information/introduction）
- ✅ `semantic_eval_classes=range(30)`，macro 分母 = 30 类中 `tp+fn+fp>0` 的类（**pred 假类进分母**，机制成立）；`strict_valid=0 → reward=0`；10 题 scorer sha 同一个（33832800273e）
- ✅ 复核通过：sfinal 十题均值 0.4829、oracle 0.5975、oracle sem 均值 0.4317、colrec-007 0.5643
- ⚠️ 不可核/用户口述：40.33 / 44.02 / 78.44（榜上目视，无文件）；线上评分器与本地 selftest scorer 是否同版无法核（默认同口径）；−4.27 落差是同一套 20 题的启发式校准（n=2）；榜首四项 0.95/0.47/0.65 是反推 [推理]

| 项 | 值 | 证据 |
|---|---|---|
| 已提交分 | **40.33 → 44.02**（12-15/12-16 两发；榜取历史最高，44.02 有效） | 官方榜 |
| 初赛落差 | 锚点 48.29 → 真实 44.02，**−4.27**（n=2：−5.96 / −4.27，同一套 20 题） | 官方榜 |
| 初赛渲染代理 | 0.9257（旧）→ **0.9446**（新），16 胜 4 小负 | 20 题逐题表见交接 |
| 样题锚点 | **48.29**（`out/skel/sfinal`）；VLM 标签 **49.43** | 官方 scorer 十题均值 |
| **oracle 全 10 题** | **均值 59.75**（004/005/007~010 于 12-16 补齐），sem 均值 0.432 | `out/official/<t>-oracle/metrics.json` [刚跑] |
| 语义天花板 | oracle 标签：001/002/003/006 = sem 0.276/0.409/0.515/0.656 | `out/skel/oracle` |
| 切线方向 | **证伪**：A/B 两臂 prim 零正收益，002 倒亏 0.031 | `out/official/<t>-splitA|splitB` [刚跑] |
| 目标（12-16 更新） | 先冲 **50** 保后续，再在 50 基础上往前冲；20 症结仍是几何(prim)+语义两模型 | 用户 12-16 09:30 |

样题锚点四项分解（sfinal 十题均值）：prim 0.560 / sem 0.050 / render 0.965 / text 0.509 → 48.29。

---

## 三条硬事实

1. **GT 在 `official/<task>/selftest/reference/gt.json`**，不是 `reference.svg`（后者只有 LINE）
2. **权重 40/30/20/10**（prim/sem/render/text），图元只允许 line/arc/circle/text
3. **80 分的算术（12-16 重算，旧版此处算错）**：`0.4·prim + 0.3·sem + 0.1·text = 0.606`（render 取 0.97）。
   - 现在 p 0.56 / s 0.05 / t 0.51 → 0.483（= 48.3 分，与实测锚点 48.29 吻合）
   - 即使 sem 拉到 oracle 均值 0.46、其余不动 → 0.606 → **60.6 分**
   - 要到 80 需 **prim≈1.0 + sem≈0.5 + text≈0.7**（0.4+0.15+0.07+0.194=0.814）
   → 即接近 GT-as-pred（84.13）的水平（84.13 = 4 题均值 001/005/007/008，`exp_prim_ceiling.py`；其分解 prim 0.9362/sem 0.9003/render 0.9836，与 oracle 0.432 口径不同：那是 GT几何+GT标签）。**任何「调参到 80」的说法先用这个式子挡回去**

---

## 几何口径已换（12-16 起）

**新几何源是 `baseline/skel_pipeline.py`**（二值化 → thinning → 方向位掩码/最直续接走线 → RDP → 共线合并 → 长度过滤），不再是 `v7.py` 的 LSD 管线。

- 样题：旧 46.29 → 47.76（骨架 v1）→ **48.29**（sfinal：文字框过滤 + 尺寸上限 + 无弧）
- **合并必须开**：关掉后 005 prim 0.414→0.326、001 0.5368→0.3608。官方 `normalize_prims` 按 `semantic_id` 重新合并共线碎片，所以同标签碎片化是 no-op、异标签碎片化纯亏
- **弧/圆关闭**：GT 弧半径中位 7.4–10.1px（005 的 P10 = 1.6px），发弧实测 prim 0.414→0.396
- **斜线密集图纸单独走线**：011/012/013 节点占比 0.34–0.46（其余 0.09–0.20），`--strokes auto` 门控切「最直续接」走线器，三题渲染 0.752/0.794/0.756 → 0.969/0.953/0.950

---

## 关键机制（比分数值钱）

1. **macro 分母含「GT 有、我们没预测对」的类**：区段被匹配上就累加 `fn[c]`，某类哪怕 tp=0 也留在分母（f1=0）。→ **删掉坏类预测只会把 tp 变 fn，macro 反而降**（001 删 grid 0.2861→0.2806）。语义只能靠逐类提 tp
2. `normalize_prims` 按 `semantic_id` 合并共线相接碎片 → 拆碎对 prim 是 no-op
3. `path_to_prims` 要求**恰好一段 Arc** 且 `radius.real == radius.imag`，否则整条丢弃
4. `rendered_geometry` **排除 text**；`precision = mean(dist(gt)[pred] <= 4)`
5. `tp = Σquality`，`quality = 2PR/(P+R)`，一对一匈牙利匹配
6. GT 区段含 UNKNOWN(100) 时，其上任何非 unknown 的 pred 标签都记 FP；pred 的 unknown 被 discard（零惩罚零收益）；`"annotation": 100` 是显式映射可安全用
7. 每题 GT 类别构成不同：001-003 靠 wall/glass，006 靠 concrete_column/beam，010 靠 beam/opening → 别用一套类清单套所有题

---

## 别碰清单（12-16 新增四条）

| 方向 | 实测 |
|---|---|
| 发弧/圆 | 005 prim 0.414→0.396，GT 弧半径肉眼不可见 |
| 4 邻接度数修节点判定 | 走线打转撞 20000 护栏，700² 裁剪 14.3s，中位边长仍 5 |
| 标签置信门槛 minvote | 中性（001 0.0648 / 003 0.1044 / 006 0.0927） |
| 剪掉坏语义类 | 机制上必亏（见关键机制 1） |
| 关掉共线合并 | 005 0.414→0.326、001 0.5368→0.3608 |

12-14 版 26 条（碎片化合并、语义 20 维分类器、PaddleOCR、ANG/OFF 放宽、ARC Hough、按 GT 构件切分等）见 [[PNG2SVG-完整交接-20261209b]]，仍未解禁。

---

## 红线（踩了整份归零）

- 画布 = 该题 PNG 真实尺寸；左上原点；`viewBox="0 0 w h"`
- 白名单（`ALLOWED_TAGS`）：line/circle/path + svg/g/defs/style/metadata/title/desc/text/tspan；**ellipse 不在白名单**（SOFT_UNSUPPORTED 会被剥掉，代码 `svg_scorer_core.py` L38-52）；path 必须恰好一段 Arc 且 rx==ry，否则整条丢弃；`<g transform>` 整组移除
- ZIP 根目录扁平，文件名 `001.svg`
- 必须有 `data-semantic-name`（否则判 Other）
- 正式题打包必须 `pack.py --prelim`（否则画布误报）

---

## 复现命令

```bash
cd D:/06-比赛/第二届国际工程智能大赛/PNG2SVG/baseline

# 样题十题（有 GT）
python skel_pipeline.py --tasks 001-010 --out out/skel/sfinal --src out/ablate/s20tilekeep6 --no-arcs

# 初赛 20 题（无 GT）
python skel_pipeline.py --tasks 001-020 --prelim --src out/ablate/s20tilekeep6 --out out/skel/prelim2 --no-arcs

# 单题官方评分
python score_official.py 001 out/skel/sfinal/001.svg --log out/official/001-sfinal

# 打包 + 红线 + 回读复验
python pack.py --src out/skel/prelim2 --prelim --out out/submit_prelim2.zip
```

环境坑：opencv-contrib-python==4.13.0.92（headless 5.0 会遮蔽 ximgproc）、numpy 2.4.6（numba 要求 <2.5）、cairo DLL 靠把 `C:\Program Files\Tesseract-OCR` 加进 PATH、文字评分要 `SVG_TEXT_BROWSER` 指 Chrome、中文路径用 `np.fromfile + cv2.imdecode`。

---

## 下一步（12-16 10:45 现行）

1. **闸 1 进行中**：等 4060 上线（`oceg@192.168.1.240`，ssh 参数见 [[闸1-开源线检测评估-20261216]]）→ 查编译器 → 编 `pytlsd` 跑 DeepLSD（wireframe/md）；HAWP 同卡；LETR 找镜像权重。过闸 prim ≥0.75 / 判死 <0.65。
2. 闸 1 失败 → 按硬要求「无解即停」报用户，不擅自开新方向（自训 U-Net 需再拍板）。
3. 语义逐类判据（已知机制：逐段打标可全额捕获 oracle）；107 之外的柱题（005/008/009）检框精度 P 0.02~0.09 未解，别直接铺开。
4. VLM 初赛 20 题盲投（未做）；010 drop_text 阈值小修。
5. 硬要求：任何建议必须先核全部事实 + 对 80/50 的账面贡献；禁止无用功；无解即停。

## 12-16 切线证伪（别再碰）

| 方向 | 实测 [刚跑] |
|---|---|
| T 接头切线（同标签 A 臂） | prim Δ：001 −0.001 / 002 −0.031 / 005 −0.000 / 010 −0.001 |
| T 接头切线（GT 逐段标签 B 臂） | prim 与 A 臂逐位相同（442 pred/331 matched）→ 切线对 prim 无任何正收益，即使标签完美 |
| 机制 | 评分器把切完碎片绝大部分合回（001：592 片 → 442 pred）；未合回碎片净亏 precision（002：+143 pred 只 +17 matched）。「粒度错配」对 prim 路径作废——双方都做共线合并，prim 差在检出精度与召回（001 P 0.638 / R 0.486） |

---

## 赛程

- 初赛持续到 **2027-02-15**，每天 3 发，取历史最高
- **前 10 进复赛**（2027-02-16 ～ 03-11），复赛封闭内网 + ONNX + CPU 推理
- 缺交或无效输出的单题按 0 分计入平均

---

## 相关笔记

- 本轮完整交接：[[PNG2SVG-完整交接-20261216]]
- **闸 1 评估（12-16）**：[[闸1-开源线检测评估-20261216]]
- 12-14 交付日踩坑：[[复盘-20261214-踩坑与避坑指南]]
- 历史交接（几何口径已过时，机制部分仍有效）：[[PNG2SVG-完整交接-20261209b]]
- 项目总入口：[[00-ACTIVE-PROJECTS]]
- 姊妹赛项：[[Projects/CAD2BIM国际工程智能大赛/CURRENT|CAD2BIM 国际工程智能大赛]]