---
date: 2026-12-07
source: GitHub `Jane-xiaoer/xiaoer-wx-svg`（小耳公众号SVG · Xiaoer Omia 出品）+ 本机安装实跑
url: https://github.com/Jane-xiaoer/xiaoer-wx-svg
type: 技能卡
tags: [AI工具, 公众号, SVG, 动效长图, 等轴测, AgentSkill, 微信规则, MIT, xiaoer-wx-svg]
---

# xiaoer-wx-svg：让公众号文章自己动起来的动效长图技能

> 本机安装位置：`C:\Users\dfjq\.workbuddy\skills\xiaoer-wx-svg\`（8.0M，含 .git 便于 `git pull` 更新模板；192 文件）。2026-12-07 安装 + 安装版实跑通过。

## 一句话定义

一个 Agent Skill：**给一个题材 + 一份资料，产出能粘进公众号编辑器的纯 SVG 动效长图**——往下拉时一屏屏"长出来"，线稿自己画、数字滚动、等轴测 3D 场景一块块拼起来。没有视频、没有 GIF、**没有一行 JS**，公众号原生支持。

## 核心机关（值钱的就是这两条）

1. **页面一屏屏长出来**：完整长图塞进 `height:0; overflow:visible` 的容器；另一个透明 SVG 画布 `viewBox` 宽高比固定，用 `<animate attributeName="width">` 按时间点把宽度 100%→200%→300%，高度自动跟着变大，长图就被逐段"露"出来。动画从读者打开文章那一刻计时，**跟滚动位置无关**。
2. **元素动画全靠 SVG 原生标签**：`stroke-dashoffset` 画线、opacity 淡入、`animateTransform` 位移旋转、逐字打字靠每个字单独一个 `<text>` 淡入（因为微信会删 `fill-opacity` 动画，tspan 方案会让字永远隐形）。

## 最值钱的部分：公众号到底删什么

`docs/wechat-svg-rules.md`——每条都是"推进草稿箱 → 用接口拉回来 → 逐个标签比对"实测出来的（2026-10 ~ 11）：

| 会保留 ✅ | 会被删 / 拒收 ❌ |
|---|---|
| `<animate>` / `<animateTransform>` / `<set>` | 所有 `id`（"点 A 让 B 动"做不了） |
| `begin="click"` / `touchstart`（点谁谁自己动） | `fill-opacity` 动画、`xlink:href` |
| `calcMode="spline"` / `keySplines` / `repeatCount` | 滤镜、渐变、mask、clipPath、`<style>`、JS |
| 静态 `transform="matrix(...)"`（等轴测贴面） | 音频 `<mpvoice>` → **整篇拒收 45166** |
| `<image href="https://mmbiz.qpic.cn/...">` | `@font-face` → 标题要转曲、正文用系统字体 |

**这套"往返比对摸清对方认什么"的方法，可迁移到任何"交付物被别人解析"的场景**——包括 PNG2SVG 比赛用官方参考成果喂自建评分器验尺子（见下方边界）。

## 五条路（按题材选，别乱套）

| 路 | 适合 | 入口 |
|---|---|---|
| 套模板 | 产品介绍、工具、方法论、日常稿 | `motion/make.py` + `motion/STORYBOARD.md`（14 场景 / 6 配色） |
| 等轴测旅程 3D | 流程、路线、几站串起来的故事 | `iso/iso_journey.py`（Z 字公路串 N 个 2.5D 小场景） |
| 带图片帧的产品故事 | 有真 3D 资产 / 作品图 | `docs/web-to-frames.md` + `--grow --speed 0.8` |
| 品牌 VI 版 | 甲方给了 VI 手册 | `iso/vikit.py`（磨砂玻璃立板、清晰窗由虚到实） |
| 片子改编 | 已有成片想让它往下演 | `film/README.md`（七步 + 八份文档） |

分镜一定从 `templates/storyboards/` 复制最像的一份改，别每篇一个顺序。

## 本机实跑记录（2026-12-07）

- 安装：`git clone --depth 1` → 复制到用户级 skills 目录；无同名冲突。
- 校验：用**安装版**跑 `wxsvg.py templates/raw/最小示例-3屏.json` → `article.html` 11KB / 15 元素 / 2 次拉长，三件套齐全。
- 演示产物：`D:\03-个人文档\学习空间\xiaoer-svg-demo\`（预览.html 带"重播"按钮 / 文章片段.html / 长图.svg）。**纯本地跑通，未推任何公众号草稿箱，未填任何 AppID/密钥。**

## 适合 / 不适合什么（对用户）

- ✅ 适合：林木木公众号里**一条线往下走**的产品介绍、流程、工具清单、数据故事；读者不需要复制文中文字。
- ⚠️ 不适合：日常观点文、快讯——一篇要写分镜 JSON + 截帧自检 + 真机预览，成本不值。
- ⚠️ 文字复制不了：SVG 里的字选不中，作者自己在文末补一段可复制纯文字清单。
- ❌ **培训课件禁用**：用户硬规则＝必走 `bento-deck`、固定 IKB 蓝，不能拿这个改配色。
- ❌ **PNG2SVG 比赛禁用**：`animate` 是归零红线，赛场要静态工程图、真 `<text>`；公众号的 workaround（转曲字、嵌位图、动画）在赛场全是反的。

## 关键事实（避坑）

1. **没有 AppID 也能做**：本地 `preview.html` 完整预览，粘贴台一键复制；但图片必须进微信图床，粘进公众号会丢。
2. **推草稿箱 ≠ 发布**：永远人自己点。AppSecret 只存本机 `motion/config.py`，权限 600。
3. **公众号接口要 IP 白名单**：第一次推提示公网 IP，去后台 → 设置与开发 → 开发接口管理加上。
4. **控制在 1MB 内**：转曲的字是大头，超了存不下。
5. **动画跟滚动无关**：从打开那一刻计时；长图是一整张，不能按读者滑动速度播。
6. **`git pull` 更新**：模板持续更新，保留 .git 就是为了这个。

## 相关链接

- [[Skill库 MOC]]
- [[pixel2motion 位图转平滑矢量动效技能]] · [[scroll-world 滚动探索网页技能]] · [[hanxiaoyu-visual-story-comic 漫画技能]]（同属动效/视觉类）
- [[PNG2SVG-完整交接-2026-12-07]]（"往返比对验尺子"方法的迁移场景；该文件已归档至 `Projects/PNG2SVG国际工程智能大赛/archive/`，仅作方法案例，其中比赛数字已作废）
