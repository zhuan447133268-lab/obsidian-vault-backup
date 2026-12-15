---
title: 第二届国际工程智能大赛 PNG2SVG · 当前状态
date: '2026-12-14'
status: active
tags: [project, competition, current-state, png2svg]
prev: '[[PNG2SVG-完整交接-20261209b]]'
---

# PNG2SVG 工程图比赛 · 当前状态（CURRENT）

> **接手入口，一屏内**。最后更新：**2026-12-14 16:30**。
> **唯一权威事实入口（物理工作区）：`D:/06-比赛/第二届国际工程智能大赛/PNG2SVG/接续卡-新session从这里开始.md`**
> 本文件是项目侧索引，**数字冲突时以接续卡 + 事实汇总为准**。

---

## 一句话现状（2026-12-14 16:20）

**初赛 20 题交付包已做好并核验完毕，明天开榜直接交。样题锚点 46.29。**

| 项 | 值 |
|---|---|
| 交付包 | `baseline/out/交付/submit-prelim.zip`，678 KB，**20/20 过官方红线** [12-14 刚跑] |
| 包内容 | 20 题，扁平 `001.svg`–`020.svg`，md5 与 `ablate/s20tilekeep6` 20/20 逐字节一致 |
| 样题锚点 | **46.29 / 100**（`canonical.py` 6/6 PASS，锚点 0.4629）——仅样题期望值 |
| 正式题评分 | **无 GT，本地不可评**。真实分只能靠 12-15 开榜第一发探路 |

样题锚点构成（keep6，10 题）：

| 维度 | 值 | 权重 | 丢分 |
|---|---:|---:|---:|
| prim F1 | 0.5071 | 40 | 19.7 |
| sem F1 | 0.0516 | 30 | 28.5 |
| render F1 | 0.9682 | 20 | 0.6 |
| text F1 | 0.5091 | 10 | 4.9 |

---

## 12-14 今天发生的四件事（全部改变结论）

### 1. 初赛 20 题数据到手，当天做完包

- 位置：`PNG2SVG/初赛数据/001-020/input/drawing.png`（提前一天拿到）
- 画布：每题不同，**PNG 头 = instruction.md，20/20 逐题实测一致**；正式 001=4120×1502 **≠** 样题 001=4120×1998
- 管线：v7 → sem_ablate keep6 → pack，20 题 9m50s（OCR_TILE=0 首跑）/ 26m（带 OCR_TILE=1）

### 2. ⚠️ OCR_TILE=1 是 s10final 口径，Checklist 曾写错

**这条是本项目最贵的教训**：

- `CURRENT.md` 旧版第 99 行 + `Checklist §〇.5` 都写 `OCR_TILE=0`／「维持默认」
- 但 12-08 报告明确：**OCR_TILE=1 是已采纳正收益项，10/10 题全涨、+1.27 分、text f1 0.3821→0.5091、几何三维零影响**
- 铁证：46.29 锚点的 text_f1 = **0.5091**，正是 OCR_TILE=1 的数
- 首跑漏带 → 20 题 text 合计 1720；带上后 **2501（+45%）**，line 数 20/20 逐题不变
- **反查方法**：拿锚点指标（text_f1=0.5091）去对报告的参数表，一眼就能发现口径不符

### 3. 正式 010 单题 OCR 诊断：det 物理瓶颈，不修

用户授权单题实验，结论：

| 探针 | 结果 |
|---|---|
| 全图 scale=1 | 检出 9 框，零低分过滤 → 瓶颈在 det 不在 rec |
| OCR_TILE=1 分块 scale=2 | 仍 9 条（line 4528 不变） |
| 局部 2×/4×/单圈 6×/10× + Tesseract 单字 | 全部无新增 |

已认 9 条：机房×2、服务间、前室×2、**圾垃**（垃圾反序）、管道、配电、空中花园。
深挖新增仅 1 条 `JS`（0.5 分）。**关键纠正**：曾用圆检测找到 94 个「轴号圈」，视觉确认全是**单人沙发/椅子/吊扇符号**——不是文字；四边带放大实测证明这张图**根本没有轴号圈和尺寸文字**。
→ 「010 漏认很多」是伪命题，图上文字本来就少。

### 4. 目录整理（两次，只移动不删除）

- 根目录：`初赛数据/`、`官方资料/`、`文档-实测报告/`(22)、`文档-流程/`(4) + 接续卡
- `baseline/out/`：`交付/`、`official/`(仅留 11 个 canonical 依赖 tag)、`pack/`、`lsd/`、`ablate/`、`实验-历史产物/`(650M)、`日志/`、`临时探针/`
- **顺手修了既有 bug**：`canonical.py` 的 BASE 原硬编码上级目录，`official/` 挪入 PNG2SVG 后失效 → 改为 `Path(__file__).parent.parent`

---

## 三条硬事实（覆盖更早记录）

1. **GT 是 `official/<task>/selftest/reference/gt.json`**，不是 `reference.svg`（后者只有 LINE）
2. **权重 40/30/20/10**（prim/sem/render/text）
3. **满分不存在**：GT-as-pred = 84.13 分（作弊口径）；80 分数学上不可达

---

## 关键机制发现（比分数值钱，全部保留）

1. **三类型分池匹配**：LINE/ARC/CIRCLE 各自独立，跨类型零匹配
2. **圆弧必须单段 `<path d="M x1 y1 A r r 0 laf sf x2 y2"/>`**，折线近似一律丢弃
3. **`tp = sum(quality)`**，quality = 2PR/(P+R)
4. **`normalize_geometry()` 把 semantic_id 全重置为 100**：语义诊断必须用 `gt_raw`
5. **语义惩罚**：GT 是 UNKNOWN 时标真实类 = 纯 FP，标 UNKNOWN = 零惩罚
6. **annotation 是 45° architectural tick**，不是汉字笔画（005 长度中位 54.4px）
7. **删 FP 会拉低 render**（权重 20%），「删 FP 就赚」是错的
8. **合并的真实收益是提 precision 不提 recall**，tp 反而降

---

## 已关闭方向（26 条，勿再开）

| 方向 | 数字 |
|---|---|
| 碎片化合并 | oracle +1.97 含 GT，4/10 负，tp 全降（是粒度错配，非碎片化） |
| 语义 20 维分类器 | 官方 Δ≈0，GT-on-GT 上限 0.1910 |
| 语义上下文特征（kNN） | 官方 Δ −0.05 / −0.32，离线 +13.91pp 不兑现 |
| **OCR 换引擎（PaddleOCR）** | 单题 +0.021 分，29× 耗时，precision 腰斩 |
| **ANG / OFF 放宽** | 12 组全负，默认 0.6/1.2 最优 |
| 正式 010 补字 | det 瓶颈，封顶 +0.05 分（12-14 新增） |
| ARC 检测 | Hough 21 格全负，最好 −0.29 |
| 按 GT 构件切分 | −0.10（p=0.0019） |
| 延长线到 GT 区间 | +0.02（5涨5跌） |
| text 提精度 | +0.48，8.8px 物理极限 |
| MINLEN 降 | 投机比 1:15 |
| FP long_orphan 删除 | −2.53 净亏 |
| DeepLSD 角度精修 | +0.9，需先抵 −1.41 |
| P1 有监督 FP 分类 | t=0.84，结构图删 0 条 |
| G2 轴线规则化 | 001 无效/007 微涨，无统一阈值 |

---

## 红线（踩了整份归零）

- 画布 = 该题 PNG 真实尺寸（`<题号>/input/instruction.md` 与 PNG 头一致）
- 左上原点，`viewBox="0 0 w h"`
- 白名单：line/circle/ellipse/path/text/tspan/defs/title/desc/style
- path 禁用 `C/S/Q/T`（含小写）
- 必须有 `data-semantic-name`，否则判 Other
- ZIP 根目录扁平，文件名 `001.svg`
- 弧半径舍入会让弦长 > 2r → 归零
- 复赛：封闭内网 + ONNX + CPU 推理（已验证纯 onnxruntime 可行）

---

## 复现命令（12-14 路径）

```bash
cd D:/06-比赛/第二届国际工程智能大赛/PNG2SVG
PY="C:/Users/dfjq/.workbuddy/binaries/python/envs/default/Scripts/python.exe"

# 1) 自检（6/6 PASS 才允许引用数字）
$PY baseline/canonical.py

# 2) 新题跑管线（★ OCR_TILE=1 必须带）
GAP=8 MAXGAP=20 MINLEN=16 SEM=1 SEMVOTE=0.45 OCR_TILE=1 \
  $PY baseline/v7.py 初赛数据/<题号>/input/drawing.png baseline/out/lsd/s20tile/<题号>.svg

# 3) keep6（正式题无 GT，必须 --dry）
$PY baseline/sem_ablate.py --mode keep:0,5,6,11,19,20,23 \
  --tasks 001,...,020 --src baseline/out/lsd/s20tile --tag s20tilekeep6 --dry

# 4) 打包（★ 正式题必须 --prelim）
$PY baseline/pack.py --src baseline/out/ablate/s20tilekeep6 \
  --out baseline/out/交付/submit-prelim.zip --prelim
$PY baseline/pack.py --verify-only baseline/out/交付/submit-prelim.zip
```

---

## 赛程（官方原文核实）

- **初赛评测开启 2026-12-15**（20 题，无 GT，实时排行榜）
- 报名与初赛截止 2027-02-15
- 每天最多提交 **3 次**，取历史最高总分
- **前 10 进复赛**；复赛 2027-02-16 ～ 03-11
- ⚠️ 缺交或无效输出的单题按 0 分计入平均

---

## 12-15 动作

1. 上传 `baseline/out/交付/submit-prelim.zip`
2. 看榜，拿真实基线
3. **第一发就是探路**：本地无 GT，46.29 只是样题锚点，不要用它预测排名
4. 拿到分后回填本项目，再决定要不要动后续优化

---

## 相关笔记

- 今日复盘：[[复盘-20261214-踩坑与避坑指南]]
- 跨赛项通用检查表：[[比赛交付避坑清单]]（02_概念库）
- 历史交接（结论部分已作废，仅供追溯）：[[PNG2SVG-完整交接-20261209b]]
- 项目总入口：[[00-ACTIVE-PROJECTS]]
- 姊妹赛项：[[CAD2BIM国际工程智能大赛]]
