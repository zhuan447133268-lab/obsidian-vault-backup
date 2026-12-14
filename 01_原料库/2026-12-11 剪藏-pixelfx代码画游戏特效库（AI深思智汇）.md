---
title: Pixelfx：244 种游戏特效，每一帧都是代码画的
source: wechat
type: article
status: archived
topic: 开源项目 / 游戏特效 / 像素艺术 / 代码渲染 / AI游戏开发
author: AI深思智汇（公众号）
url: https://mp.weixin.qq.com/s/V8jC5D_jX1y3uDI5ojWUWg
date: 2026-12-11
rating: 4
summary: 介绍开源代码特效库 Pixelfx（patch-gg/pixelfx，MIT 协议）：244 种火焰、爆炸、天气、打击效果都是按时间取帧的代码函数，改调色板即可换色，无缝循环、换帧率不走样，自带起手/命中定格/收招的 acting 数据，可导出 sprite sheet。
tags:
  - clipping
  - 剪藏
  - 游戏开发
  - 游戏特效
  - 开源项目
  - Pixelfx
  - 待用
---

# Pixelfx：244 种游戏特效，每一帧都是代码画的

> 来源：微信公众号「AI深思智汇」| 剪藏日期：2026-12-11
> 原文链接：https://mp.weixin.qq.com/s/V8jC5D_jX1y3uDI5ojWUWg
> 抓取方式：WebFetch 直取成功，正文全文已读（原文为短讯，无发布时间/详细截图）
> 项目仓库：https://github.com/patch-gg/pixelfx （MIT 协议；2026-12-11 GitHub API 实测 12,241 星 / 1,520 fork，最新推送 2026-11-13，v0.3.1）
> 本地仓库：`D:\03-个人文档\学习空间\pixelfx`（本地预览：`node tools/serve.mjs 8123` → http://localhost:8123/gallery/）

## 一句话总结

用**按时间取帧的代码函数**代替逐帧贴图序列，做出 244 种游戏特效（火焰、爆炸、天气、打击效果等）。改一行调色板就能换色，天然无缝循环，还自带打击感数据，可直接喂给浏览器游戏或导出 sprite sheet。

## 解决的传统特效痛点

| 传统贴图序列特效 | Pixelfx 代码特效 |
|---|---|
| 改一次颜色要重画一遍 | 改一条调色板即可（比如火烧成蓝色） |
| 循环容易留缝 | 按时间取帧，循环无缝 |
| 帧率一换效果走样 | 帧是时间函数，与帧率解耦 |
| 打击感要手动对帧 | 起手、命中定格、收招写成 `acting` 数据，调 `createAct` 连角色和目标一起播放 |

## 使用方式

- 安装：`npm i github:patch-gg/pixelfx`
- 运行环境：浏览器游戏项目
- 导出：支持导出 sprite sheet，喂给任意游戏引擎

## 我的价值判断（2026-12-11）

- **为什么剪藏**：后面做游戏（课堂游戏 / WorkBuddy 塔防类项目 / 游戏化培训素材）时直接借鉴这里的特效。AI 写玩法逻辑快，但技能光效、爆炸、受击反馈容易很糙，这个库专门补"打击感"和"氛围感"。
- **适配优势**：纯代码、浏览器直跑、MIT 协议可商用，跟 WorkBuddy 默认产出"本地可玩网页游戏"的技术栈完全匹配，不用引入重型游戏引擎。
- **本机实测（2026-12-11 已跑）**：
  - 克隆到 `D:\03-个人文档\学习空间\pixelfx`，**零运行时依赖**，不用 `npm install`，Node 18+ 直接跑。
  - 渲染 `fire/campfire`、`melee/sword-slash`、`ice/frost-nova` 接触表：像素干净、加色发光（light buffer）层次分明、冰环扩散和收招完整。
  - 换色验证通过：给篝火传 6 色蓝调色板，火焰和光晕同步变蓝，木柴和火星不受影响。
  - 本地画廊：`node tools/serve.mjs 8123` → http://localhost:8123/gallery/ 。
  - 自带标准 Skill：`skills/pixelfx/SKILL.md`（草稿→渲染→看图→修改循环，可直接给编程 Agent 用）。

## 相关链接

- 原文：https://mp.weixin.qq.com/s/V8jC5D_jX1y3uDI5ojWUWg
- GitHub：https://github.com/patch-gg/pixelfx
- 游戏开发素材：[[2026-12-11 剪藏-用WorkBuddy给孩子做3D塔防学习游戏（仙人甲）]]、[[2026-09-17 剪藏-家庭任务游戏（用AI一个人做游戏）]]、[[知识点即玩法-游戏机制选型框架]]
