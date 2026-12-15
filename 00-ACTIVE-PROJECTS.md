---
title: 活跃项目总入口（Agent 接手第一站）
date: '2026-11-17'
status: active
tags: [index, current-state, handoff]
---
# 00 · 活跃项目总入口

> **给新 session / 新 agent 的第一句话**：先读这份，找到项目 → 读该项目的 `CURRENT.md` → 再按需进长 handoff。
> 不要一上来就扫项目目录，21 个项目里有 545 个 md 的那种，会淹。

## 用法（三条）

1. **只 `CURRENT.md` 是现行状态**。主索引里的「最新交接」「状态存档」是历史层，叠加了多轮覆盖，只能当线索。
2. **交接时先覆写 `CURRENT.md`，再写长 handoff**。顺序反了就会漏——长文里写的"以本篇为准"会互相打架。
3. **`CURRENT.md` 超过 2 周没更新视为失效**，此时以项目目录里 mtime 最新的 handoff 为准，并立刻补写 `CURRENT.md`。

[[指挥中心]] 是给人看的 Obsidian 面板（Dataview 统计/最近笔记），不是 agent 接手入口；两者别混。

---

## 活跃项目（9）

| 项目 | 当前状态（一句话） | CURRENT 更新 | 工作区 |
|---|---|---|---|
| [[Projects/Payathon2026/CURRENT\|Payathon 2026]] | 已报名；跑道暂定 Vibe Pay，卡在接入校准（L3 真实支付未拿），12-09 截止 | 11-24 | （待建） |
| [[Projects/AI短剧制作/CURRENT\|AI短剧制作]] | 路线定为 AI 生成（ImageGen+VideoGen/LibTV），5秒试水片成功；**故事线待用户给出** | 11-18 | `D:\03-个人文档\学习空间\factory-demo\campus\` |
| [[Projects/AI竞赛模块课程/CURRENT\|AI竞赛模块课程]] | 口径重构完毕，领导已认可绿红版思路图，**尚未报校长** | 11-17 | `D:\claude-work\ai-competition-course\` |
| [[Projects/实验室准入考试系统/CURRENT\|实验室准入考试系统]] | `4f7e919` 已发版结案；新待发批 `b234d9c` 随下次发版，**开发侧只读** | 11-17 | `D:\01-项目\2026准入题库-main` |
| [[Projects/智擎杯信息分析处理竞赛/CURRENT\|智擎杯信息分析处理竞赛]] | 比赛结束，赛后复盘收尾；科目三 81.39 未晋级，新评分表视觉占 50 分 | 11-17 | `D:\06-比赛\智擎杯-科目三归档-20261030\` |
| [[Projects/像素小岛农场/CURRENT\|像素小岛农场]] | 农场玩法做完，第 12 轮课堂化；欠 K1 配置项 / K2 规则库 / K3 还原键 | 11-17 | `D:\Zcode\.zcode\workspace\00beaaa9-…` |
| [[Projects/四六级游戏化课堂/CURRENT\|四六级游戏化课堂]] | S0~S13 全验收放行，Windows 单机交付 `D:\cet46-pilot\`；待真机试点 | 11-17 | `D:\claude-work\cet46-game\`（不推远程） |
| [[Projects/WebRetriever挑战赛/CURRENT\|WebRetriever挑战赛]] | 评测窗口已过；本地 benchmark hang 在第 10 题，7/9 PASS 待接手 | 11-17 | `D:\claude-work\WR-001` |
| [[Projects/游戏项目/CURRENT\|游戏项目]] | 四件成品（深水渔场 / 林间木屋 / 秋日小院 / 爱丽丝：门后的花园）+ 一件在做《湖灯亭 · 雪夜汤泉客栈》：现有掌柜线已实跑通过；**11-30 拍板把玩法改成"客人泡汤"**（90 秒一局、零失败、单拇指，设计稿已成、**代码未动**）；同日另有微信小游戏化评估（未开工，卡主体资质）；社交化与新定位冲突、优先级待定 | 11-30 | `D:\03-个人文档\学习空间\{lampwake, forest-treehouse, autumn-courtyard, snow-ryokan}`；爱丽丝在 `D:\Users\dfjq\Desktop\爱丽丝梦游仙境\爱丽丝_门后的花园_网页版\` |
| [[Projects/PNG2SVG国际工程智能大赛/CURRENT\|PNG2SVG 工程图比赛]] | **初赛 20 题交付包已就绪**（`submit-prelim.zip` 678KB，20/20 过官方红线，md5 一致），**12-15 开榜直接交**。样题锚点 **46.29/100**（keep6）；**正式题无 GT 本地不可评**，第一发即探路。今日两件大事：①**OCR_TILE=1 才是 s10final 口径**（文档曾误写默认，修正后 20 题 text +45%、几何零变）②正式 010 经 4 探针+2 引擎确认为 **det 物理瓶颈**，不修。已关闭方向 26 条。**接手先读 [[Projects/PNG2SVG国际工程智能大赛/CURRENT\|CURRENT]] + 今日 [[Projects/PNG2SVG国际工程智能大赛/复盘-20261214-踩坑与避坑指南\|踩坑复盘与避坑指南]]** | 12-14 | `D:\06-比赛\第二届国际工程智能大赛\PNG2SVG\` |

---

## 沉淀项目（15，未建 CURRENT）

这些项目近期无在途交接。接手时直接读目录里的「*-主索引.md」；若确认重新激活，再补 `CURRENT.md`。

| 项目 | 最后笔记 | 入口 |
|---|---|---|
| openJiuwen智能体创新大赛 | 10-16 | 主索引 |
| openJiuwen职场生存与晋升挑战 | 10-16 | 主索引（含 9 份 session-handoff） |
| 文本生成3D方案赛 | 10-16 | 主索引（含 7 份 session-handoff） |
| 飞猪AI旅行创新大赛 | 10-08 | 主索引 |
| 教师数据地图原型 | 09-24 | 主索引 |
| 物理动态演示生成器 | 09-23 | 主索引 |
| 初中英语备课流水线 | 09-14 | session-handoff 单篇 |
| 小学教师AI系列课 | 09-11 | 第2节-培训沟通与最新进展 |
| 科研图与流程图培训课 | 09-11 | 主索引 |
| DuMate挑战赛 | 09-08 | 主索引（含 2 份 handoff） |
| course-prep备课流水线 | 09-08 | session-handoff 单篇 |
| AI实践C端课 | 08-18 | 主索引 |
| 财务系统 | 08-06 | 01~06 设计文档 |
| AI数字素养培训方案 | 07-23 | 多个方案文档，无主索引 |
| 财务余额表管理系统 | 06-15 | 项目讨论记录（单篇） |

---

*建库：2026-11-17 · 这套协议的目的是把「现在」从长 handoff 里抽出来固化，不新增记录、不改现有笔记。*
