---
title: PNG2SVG · v6 组合链候选（dedupe + tick + graft）2026-12-25
date: '2026-12-25'
status: active
tags:
  - project
  - competition
  - png2svg
  - result
---

# v6 组合链候选（2026-12-25，另一会话 v5 之后的下一发候选）

> 本会话产出于 `baseline/out/candidate_v6/`；与另一会话的 run4/机构 C 探针并行、不重复。**尚未上传线上**。

## 一屏结论

| 口径 | v4 | v5（graft V2） | **v6 组合链** | Δ(v6−v5) |
|---|---:|---:|---:|---:|
| 样题 10 题官方均分 | 56.0666 | 59.1851 | **62.6755** | **+3.4904** |
| prim / sem / rend / text | .6326/.1424/.9786/.6913 | .6326/.2460/.9786/.6913 | **.6982/.2751/.9792/.6913** | +.0656/+.0291/+.0006/0 |

- 10/10 strict_valid=1；逐题 reward：001 67.57、002 54.89、003 69.62、004 56.03、005 58.03、006 71.99、007 69.04、008 71.40、009 62.00、010 46.19。
- 逐题 v6 ≥ v5；002 无 dedupe/tick 触发与 v5 完全同分；006 仅 +0.42；其余 +1.1~+6.9。
- 初赛包：`baseline/out/candidate_v6/submit_v6_prelim.zip`，**680,642 B，md5 `4fa484f0b2f4eb06dff003b052ae3095`**，`pack.py --prelim` 20/20 红线 + 回读 + md5 20/20。

## 组合链

`final_svg_v4` → `stage4b_dedupe` → `stage4_annot_ticks`（TickNet，L=8 annotation）→ `sem_graft_r4/graft.py --mode fillfix`（run4 cls_dump / cls_dump_prelim）→ `pack.py --prelim`。

## stage4b_dedupe（新增模块 `baseline/stage4b_dedupe.py`）

- 只处理根 `<line>`（跳过 annotation），角度差 ≤1.5°、垂直偏移 ≤1.2px、重叠/较短 ≥0.5，连通分量保留最长。
- **短压长不设长度比限制（默认 all）**：样题 all +0.5459 reward 均分（prim +.0125/sem +.0016，10/10 非负）vs 长度比≥0.85 仅 +0.1145。
- 机制核查（009）：GT concrete_column 252 条中 ≤16px 仅 24 条；pred 短 concrete_column 646 条；被删 421 条 short-on-long 绝大多数对不上 GT 短线 → 过分割重复。020 目检同族：长 grid/beam 线上的 10.5px 柱框分段重复。
- 样题删除数：63/0/83/147/553/44/78/8/543/152；初赛：288/407/133/196/153/426/88/190/45/267/81/135/0/106/63/93/116/208/301/738。

## 风险

- tick 模型覆盖 10 道样题（in-sample +2.37；LOO ~+2.8 接近 → 迁移证据较好）；初赛 002 tick 候选 14062→600 条为全 20 题最高，若线上回填低优先复查该题。
- graft V2 样题 +3.12 是 in-sample；诚实预期 = 留出 005/010 口径 +0.58（v5 线上兑现 +0.64）。
- dedupe 初赛无 GT，依赖同链同图族机制外推；口径不混（56.0666 样题 / 47.23 v4 线上 / 47.87 v5 线上 / 62.6755 v6 样题 in-sample）。

## 证据路径

- `baseline/out/candidate_v6/REPORT.md`、`sample_v6_rewards.json`、`sample_rewards/`、`pack_manifest.json`、`tick_prelim.log`、`graft_prelim.log`、`submit_v6_prelim.zip`
- 代码：`baseline/stage4b_dedupe.py`（新）、`baseline/stage4_annot_ticks.py`（前段已落）、`baseline/out/ticks/ticknet_final_all.pt`
