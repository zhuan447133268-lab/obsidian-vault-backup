---
date: 2026-11-26
updated: 2026-12-21
source: GitHub `gamedev-skills/awesome-gamedev-agent-skills`（v3.1.0，main `2edd54a`，2026-12-21）+ 本机四路径实读核实
url: https://github.com/gamedev-skills/awesome-gamedev-agent-skills
type: 技能卡
tags: [AI工具, 游戏开发, AgentSkills, 跨引擎, 路由, 通用功法, 已装7项, Apache-2.0]
---

# gamedev-skills：82 本游戏开发「小抄」，本机装了 7 本

> 🏷️ **2026-12-21 更新**（本卡是这一库的唯一主文档，以后再动先改这里）
> ① 版本从 v2.0.0（79）升到 **v3.1.0（82 + router）**；② 原有 4 本旧版已升级；③ **新装 3 本**：`web-game-playtest`、`platformer`、`threejs-materials-lighting`；④ 四个 agent 目录统一为 Junction，单一源 = `~/.agents/skills/`；⑤ 旧版备份在 `~/.agents/_backup/gamedev-v2.0.0-20261221/`（16 个文件）；⑥ **License 更正：不是 MIT，是 Apache-2.0**。

> 本机安装结构：`~/.agents/skills/`（唯一源）→ `~/.zcode/skills/`、`~/.codebuddy/skills/`、`~/.workbuddy/skills/` 三处 Junction
> 2026-11-26 全量 `--list` 核实过 80 个条目（79 技能 + router），Node 满足 22.20+ 要求

## 一句话定义

不是一个工具，是 **82 份给 AI 看的 SKILL.md 说明书**。每份只讲一件具体的事——「存档怎么写才不坏」「血条怎么摆不跑偏」「打击感怎么做出来」「这一跳该给多少重力」。AI 遇到对应问题时翻到那本，才干得专业。不是软件，不用运行。

## 规模与版本对账（三个数字都对，指的不是一回事）

| 说法 | 实际含义 | 来源 |
|---|---|---|
| 抖音「锁毅博」说的 **79** | v2.0.0 的**技能数**（2026-11-11 release 原文 "79 game-dev skills for 12 engines"） | 视频 + release 正文 |
| 本卡 11-26 记的 **80 条目** | 79 技能 + `router` = 80 | `npx skills --list` |
| 现在 **82 + router = 83 条目** | v3.1.0；v3 新增 3 本：`game-visuals`（美术方向）、`web-game-playtest`（浏览器试玩取证）、`game-loop`（整局构建-试玩-迭代） | main `2edd54a` |

**44 本引擎专属**（Godot 16 / Unity 9 / Unreal 6 / Roblox 8 / Bevy·pygame·LÖVE·Defold·Ebitengine 各 1）对本机项目是废纸。

## 本机已装的 7 本

| 条目 | 分组 | 大白话作用 | 对应到你的哪里 | 带脚本 |
|---|---|---|---|---|
| `web-game-playtest` 🆕 | Web | 真按键/点击/触摸跑一遍，断言比分、抓整屏截图、收集 console 错误与失败请求 | 深水渔场 / 林间木屋 / 爱丽丝的交付验收；替换临时写删的一次性脚本 | `scripts/playtest.mjs` |
| `platformer` 🆕 | Genres | 跳跃手感（coyote、buffer、可变跳高、下落重力、墙跳、检查点）+ **数值反算工具** | 林间木屋 / 潮汐群岛 / 爱丽丝的走路跳跃；湖灯亭客人走路 | `scripts/jump_tuner.py` |
| `threejs-materials-lighting` 🆕 | Web | 材质与灯光配方：PBR 主补光、unlit、阴影视锥拟合、贴图组、HDR 环境光、色调映射 | 潮汐群岛水面、tide-post 黄昏、雪夜灯笼、「画面发闷」类返工 | —（有对照表） |
| `create-game-assets` | Disciplines | AI 生成素材的质检手册：风格统一、透明不出白边、授权记录 | `snow-ryokan/素材生成清单.md` 那套流程 | `asset_report.py` 等 3 个 |
| `game-ui-ux` | Disciplines | 界面怎么摆不出错：锚点容器、缩放、安全区、事件驱动而非轮询 HUD | 手写的 `renderBar/renderActions/renderLog` | — |
| `game-feel` | Disciplines | 让操作有手感：trauma 震屏、hit-stop、缓动、squash & stretch、事件分层 | 雪夜灯光呼吸、蒸汽、湖面倒影那些硬编码 `t` 的动画 | — |
| `prototype-fast` | Workflows | 一小时验证一个点子：一句话 brief → 灰盒 → debug HUD → 试玩 → keep/kill/retune | 跟「2 小时跟做课」一个节奏 | — |

## 三本新装的，实测证据

### `web-game-playtest` —— 把「必须实测+截图」变成可复跑的证据

用法：写一份计划 JSON，跑 `playtest.mjs`，产出截图 + `report.json`。

```json
{"viewport":[1280,720],"steps":[
  {"expectText":["#score","0"]},{"capture":"ready"},
  {"down":"ArrowRight"},{"expectText":["#score","1"]},{"up":"ArrowRight"},
  {"capture":"scored"},{"click":"#retry"},{"expectText":["#score","0"]}]}
```

**2026-12-21 本机实跑**：拿一个 canvas 小游戏（`--file game.html`，`file://` 直读，正好是深水渔场/林间木屋那种单文件形态）跑 9 步，`passed: true`、3 张截图（`ready/scored/reset.png`）、`errors: []`、Chromium 149。

两个必记的坑：
1. **必须 `export NODE_PATH="D:/program files/npm-global/node_modules"`**。本机 playwright 是全局装的，脚本从项目目录跑时 Node 找不到包；不设就报 `Cannot find module 'playwright'`。浏览器已装好，不用 `npx playwright install`。
2. **`down` 只发一次 keydown，没有系统级自动重复**。我第一次写 `expectText: 3` 就超时失败——按住不放不会累加，计划里必须按次数写 `down`，或者用 skill 的连续手势写法。

### `platformer` / `jump_tuner.py` —— 唯一带验算的手感工具

给「跳几格、几秒到顶点、物理 tick、每格多少单位」，反算重力与起跳速度，再按引擎真实的积分顺序模拟一遍。

**2026-12-21 实跑**（3.5 格 / 0.35s / 60Hz / 16 单位每格 / 跑速 6）：

```
rise gravity 914.29 u/s²   fall gravity 1645.71 u/s² (×1.8)   jump v0 320.00 u/s
Simulated: apex 3.333 tiles (-4.76%) at 0.333s, airtime 0.600s
tap hop 1.03 tiles (31% of full) · coyote 6 ticks · buffer 7 ticks · gap reach ~3.6 tiles
WARNING: 60Hz step reaches 3.33 tiles, -4.8% off design; use --integrator half or retune
```

这条警告值钱：**按公式算准的跳高，60Hz 的 Euler 积分会少 4.8%**——「数值明明对、实机就是矮一截/发飘」一类现象有解释了。加 `--log 录制.csv`（t,y 两列、每 tick 一行）还能跟实机录像对比，超差退出码 1，可以进 CI。

### `threejs-materials-lighting` —— 治「画面发闷」

5 个模式：PBR 主光+补光、unlit + 颜色贴图、阴影视锥拟合到场景、PBR 贴图组、HDR 环境光；附「光源 × 材质 × 性能」对照表。

⚠️ **版本口径要小心**：它写死 three.js **r187**（`Timer` 取代 `Clock`、pixelRatio 1.5、WebGPURenderer）。本机 `forest-treehouse` / `lampwake` / `ai-game-course` 用的是本地 `three.min.js` 老版本（非 module、非 import map），照抄会踩不存在的 API。用它的时候先确认是「新 r187 项目」还是「老 three.min.js 项目」，只借思路与参数关系，代码要按老版本改写。

## 怎么触发（说人话就行，我按描述自动加载）

| 你说 | 走哪本 |
|---|---|
| 「跑一遍看看能不能玩」「截图为证」「点击后分数有没有加」 | `web-game-playtest` |
| 「这一跳太飘 / 太矮 / 跳不上去」「几格高才够跨这条沟」 | `platformer` + `jump_tuner.py` |
| 「画面发闷 / 发灰」「阴影糊」「反光像塑料」「灯笼照不亮」 | `threejs-materials-lighting` |
| 「这一下打得没感觉」「没有分量」 | `game-feel` |
| 「血条被裁 / 窗口一变就乱」 | `game-ui-ux` |
| 「素材白边 / 风格不统一」 | `create-game-assets` |
| 「先花一小时试试这个玩法值不值得做」 | `prototype-fast` |

## 没装的、不打算装的

- **44 本引擎专属**：Godot / Unity / Unreal / Roblox / Bevy / pygame / LÖVE / Defold / Ebitengine。项目里没有这些东西。
- **`router` 不装**：多引擎项目才需要路由；本机全是 three.js / Canvas 2D，装了反而把需求带向 Godot/Unity 的答案。
- **`game-loop`**：整晚自主迭代整局才用；课程做示范时再装（它带 `game_loop.py`，只写 `.game-loop/journal`，承诺不覆盖游戏文件）。
- **`threejs-scene-setup`**：新开 three.js 项目时装，平时不装（你早就手熟）。
- **`threejs-gltf-loading`**：只做程序化几何时用不上，真要导角色再装。
- **`survival-crafting` 慎用**：会把林间木屋往「加饥饿度、加耐久、加袭击」方向带，与你「纯搭积木」的定位冲突。
- **`rpg` / `puzzle` / `save-systems` / `visual-novel`**：按项目临时装（爱丽丝→`puzzle`；湖灯亭要进度持久化→`save-systems`）。

## 安装与升级记录

### 2026-11-26 首次安装（原有坑，保留）

```bash
npx -y skills add gamedev-skills/awesome-gamedev-agent-skills -g \
  -a codebuddy -a zcode \
  -s create-game-assets -s game-feel -s game-ui-ux -s prototype-fast -y
```

1. **`npx skills add` 装不进 `~/.workbuddy/skills/`**。CLI 有效 agent 列表里没有 workbuddy，只有 `codebuddy`、`zcode`。
2. **WorkBuddy 要手动补链**。Git Bash `ln -s` 在本机报 `Operation not permitted`（实际会退化成"复制一份"）。
3. 探测 agent 标识：随便给个无效 `-a` 值，CLI 报 `SKILLS_INVALID_AGENTS` 并列出全部合法值。
4. `--list` 会 clone 整个仓库，输出含大量 spinner 噪声（35KB），用 `--json` 拿干净输出。
5. 安装回执提示「skills run with full agent permissions」——技能是说明文档，但可能带脚本（`create-game-assets/scripts/*.py`、`playtest.mjs`、`jump_tuner.py`），用前过一眼。

### 2026-12-21 升级到 v3.1.0 + 新装 3 本

1. 先核对本地 4 本是否被改过：与 tag `v2.0.0` 逐字对比，**完全一致**（只差 CRLF）→ 无自改，可安全覆盖。
2. 备份：`~/.agents/_backup/gamedev-v2.0.0-20261221/`（4 本、16 个文件）。要回滚就把目录拷回 `~/.agents/skills/`。
3. 更新方式：`git clone --depth 1` 到临时目录 → 整目录 `cp` 进 `~/.agents/skills/` → 链接层重建。
4. **教训（这次真踩了）**：直接对 `~/.zcode/skills/<name>` 做 `rm -rf` + `cp -r` 会把 **symlink 变成实体目录**，之后在 `.agents` 改东西不会同步过去。正确做法：只改 `~/.agents/skills/`，链接层用 PowerShell `New-Item -ItemType Junction -Path <dst> -Target <src>` 重建（`SymbolicLink` 在非管理员下报"此操作需要管理员权限"）。现已全部改回 Junction。
5. 新装 3 本同样流程，四路径都能读到。

## 核验状态

- [x] 7 本 × 4 个路径（.agents/.zcode/.codebuddy/.workbuddy）`SKILL.md` 均可解析，frontmatter `name` 与目录名一致
- [x] `jump_tuner.py` 实跑出数并给出版本差异警告
- [x] `playtest.mjs` 语法通过 + 实跑 `passed: true`（9 步 / 3 截图 / 0 错误）
- [x] 旧版备份 16 个文件
- [ ] **在真实作品上跑一次 playtest**（深水渔场或林间木屋的单文件版）
- [ ] 用 `threejs-materials-lighting` 调一次真实场景，留前后对比截图
- [ ] 课程里试用 `prototype-fast` + `platformer` 的组合（2 小时跟做课的节奏）

## 相关

- [[Projects/游戏项目/CURRENT|游戏项目 CURRENT]] —— 五件作品的现行状态
- [[Projects/游戏项目/游戏项目-主索引|游戏项目-主索引]]
- [[Skill库 MOC]]
- [[photo-to-3d 照片转交互3D技能]] —— 自研的三维管线，和这一库互补（它管不到程序化几何与交付断言）
- [[papercraft 纸雕世界技能]] —— three.js + Canvas 2D 的代码造景路线