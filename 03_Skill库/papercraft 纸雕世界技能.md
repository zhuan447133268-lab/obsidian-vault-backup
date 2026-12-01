---
date: 2026-12-01
source: GitHub xikhar/papercraft v0.7.0 实跑评估 + 两版剧情视频跑通
url: https://github.com/xikhar/papercraft
type: 技能卡
tags: [AI工具, 视频生成, three.js, 纸雕, 立体书, 程序化生成, MIT, 小红书, Reel, 避坑]
---

# papercraft 纸雕世界技能（纯代码造世界，不生图）

## 一句话定义

用 three.js + Canvas 2D **纯代码**搭一个"纸雕立体书世界"：地面是印花的纸，建筑/植物/人物是从地面铰链立起的卡片，长镜头微距俯拍。**不调生图、不贴现成视频**，画面全靠几何与程序化印花算出。适合纸雕风的剧情短片、品牌片头、抽象概念可视化。

## 价值判断（先读这个）

- ✅ **强项**：品牌故事 / 理念片 / 课程预告 / 抽象概念具象化（知识库→四层纸雕城市已验证）。
- ⚠️ **有限**：故事短片——纸人只会走 / 转身 / 点头 / 摆臂，无表情无口型；靠"走到哪 + 场景怎么变"叙事，对白靠字幕后期加。适合抒情、治愈、巡游，不适合对话戏或打斗。
- ❌ **做不到**：贴真实产品图 / Logo 图片 / 校园实景 / 真人出镜（源码无 `Image`/`VideoTexture`/`createImageBitmap` 接口）；带货促销片（纸上文字读不清）。
- ❌ **做不到**：把现成动画视频"贴进"场景——只能把剧情**翻译**成纸雕语言重做。
- 与 [[79-纸片立体书]] / [[25-纸雕灯影]] 的区别：那两张是 **AIGC 提示词风格配方**，本卡是**代码生成引擎**；风格相近，技术路线完全不同。

## 环境（已实测定版 2026-12-01）

- Skill 安装：`C:\Users\dfjq\.workbuddy\skills\papercraft`（v0.7.0，MIT，6.4 MB），安装命令 `npx skills add xikhar/papercraft`。
- 源码 clone：`D:\03-个人文档\学习空间\.papercraft-eval`（本地改造都在这，不动 skill 原件）。
- PATH：Bash 默认没有 node/ffmpeg/python，需手动 `export PATH="/c/Users/dfjq/.workbuddy/binaries/ffmpeg/bin:/c/Users/dfjq/.workbuddy/binaries/python/envs/default/Scripts:/usr/bin:/bin:/c/Windows/System32"`。
- Playwright 必须用 **系统 Chrome**：`p.chromium.launch(channel='chrome', ...)`；Playwright 自带 chromium 未装，直接 launch 会报找不到 exe。
- three.js 走 CDN（jsdelivr / unpkg，当前可达）；`capture.py` 起本地 HTTP server 加载页面（`file://` 会因 importmap/module 失败）。

## 核心机制（后续用的时候直接查这里）

### 世界构成

- 一个"diorama"= 印花地面 + 若干 `popup()` 铰链纸片 + 光照 + 生物系统。
- 纸片类型：`boxFold` / `prismFold` / `layeredCard` / `makeCard` / 交叉卡（cross）/ 平台。
- 生物：`createLife()` 提供 `fallers` / `flyers` / `critter` / `flock` / `puffs` 等；`fallers` 的 `cut` 只认 paper-life.js 里的合法形状名（leaf/petal/flake/disc/streak/confetti/wing/...），写错抛 `cuts[cut] is not a function`。
- 配色/印花全部程序化：纸纤维格线、标签色带、砖纹都是 Canvas 2D 画的。

### 纸人主角与镜头跟随（剧情短片的关键）

- `H.setHero(handle, { stride })` 注册主角——10–20 张纸片拼的立体小人（模板 `heroDoll()` 已验证不穿插，可提取复用）。
- `window.__papercraft.steer(dx, dz)` 是虚拟摇杆，**每帧读一次**；在 `H.onStep((t, dt) => ...)` 里按时间给方向就能让他按路线走；`steer(null)` 停下。
- 纸人一动（`moved=true`）镜头自动跟随，带静止区 / 前瞻 / 视线避障；停下不晃。
- **必须去掉 `setCameraController()`**（固定镜头会覆盖跟随）；**必须删掉 `camBox`**（它把镜头锁在场景中心，纸人一走就出画）。
- 路线编排套路：`TOUR = [{at:[x,z], dwell:秒}, ...]`，`onStep` 里读 `heroPos` 判断到达阈值，切下一段 + 停留 dwell。
- 到站触发：`H.cue(t, fn)` 触发 `H.fold(handle, true)` 弹起建筑；`H.mixMood('day','dusk', k)` 渐变天色；`H.glowing(group)` 亮灯。
- 录制时 URL 加 `?walk` 开启行走模式；`capture.py` 的 `route=` shot 也能按 waypoints 驱动。

### 配乐（纸声会卡死，见血坑）

- `H.setMusicRenderer((sec, sr, from) => renderScoreOffline(SCORE, sec, { sampleRate: sr, from }))` 接入 `paper-music.js` 的毡钢琴合成器，不需要音频文件。
- `SCORE` = `{ bpm, gain, bars:[{beats,chord,bass,melody}], bells:[{t,midi}], flourishes:[{t,notes}], fadeIn, fadeOut, seed }`。实测配方：62 bpm / C 大调四小节，暖钟 + 竖琴上行收束。
- **纸声别和配乐一起在线渲染**（几百个 flap 事件卷积会拖崩 Chrome），单独渲染 WAV 再用 ffmpeg 混，见下。

## 渲染命令（定版）

```bash
# 静帧 / 视频（<proj> 是包含 index.html + harness.js + lib/ 的项目目录）
python skills/papercraft/scripts/capture.py "<proj>" "story:timeline=12,30" --page "index.html?walk" --size reel --out "<绝对路径>"
# 封面：3:4
python skills/papercraft/scripts/capture.py "<proj>" "cover:time=8" --page "index.html?walk" --size grid --out "<绝对路径>"

# 配乐单独渲染（独立脚本，只 import paper-music.js，不加载场景）
python render_score.py   # 输出 score.wav，见 .papercraft-eval/

# ffmpeg 混音（30 秒完成，绕开纸声死锁）
ffmpeg -i silent.mp4 -i score.wav \
  -filter_complex "[1]afade=t=in:st=0:d=0.5,afade=t=out:st=10.6:d=1.4,loudnorm=I=-16:TP=-1.5:LRA=11[a]" \
  -map 0:v:0 -map "[a]" -c:v copy -c:a aac -b:a 192k -ar 48000 -ac 2 -shortest out.mp4
```

- `--size reel` = 1080×1920；`--size grid` = 1080×1440；小红书底部约 35% 被 UI 盖住，主体放中上部。
- 验证音轨非静音：`ffmpeg -i out.mp4 -vn -af volumedetect -f null -`，看 `mean_volume/max_volume` 非 `-inf`（实测 -17.2 / -2.8 dB）。

## 血坑（血泪级）

1. **`capture.py` 的项目根目录必须含 `lib/`**（importmap 指向 `papercraft/lib/`）；传模板子目录会 404 且页面永远不 ready。
2. **`--out` 相对路径会嵌套**到 `<proj>/<proj>/frames/`，交付时用绝对路径。
3. **`--audio` 死锁**：`renderAudio()` 同时合成纸声与配乐，几百片纸的 flap 卷积把 headless Chrome 拖崩、Python 永久等待（实测 16 分钟零输出）。不要用 `--audio`；改用"单独渲染 WAV + ffmpeg 混流"。排查时别加 `| tail -40`，会缓冲日志看不到卡点。
4. **9:16 视野窄**：16:9 布局跨度要压到约 ±20 单位、`dist` 80+，否则只拍到一座塔。
5. **固定镜头 vs 跟随**：忘记删 `setCameraController` / `camBox` 会退化成"会动的明信片"——这正是用户第一次反馈的问题。
6. **`H.fold()` 在 `H.start()` 前会抛错**：首次弹起必须通过 `H.cue()` 触发；`restart()` 时补 cue。
7. **纸人"贴地走"的错觉**：多因俯角过大 + 纸人偏小 + 底部虚化区，不是模型 bug。修：scale 1.25→1.8 或 pitch 50→44。

## 实战案例（均已出片，文件在 `papercraft-demo/`）

| 版本 | 内容 | 路径 |
|---|---|---|
| 初版 demo | 10s / 1280×720 村庄静观 | `papercraft-demo/papercraft-10s.mp4` |
| A 知识库之城 | Obsidian 四层 → 蓝塔/绿盒/牛皮仓/红输出所，纸人巡城 | `papercraft-demo/xhs/` |
| A 剧情版 | 加纸人走四区 + 到站弹起，12s reel | `papercraft-demo/story/A-归档人的一天-12s.mp4` |
| B 黄昏送信人 | 村口→桥→村尾，天色昼转昏，窗灯亮；**带配乐版** | `papercraft-demo/story/B-黄昏送信人-12s-带配乐.mp4` |
| B 文案 | 林木木风格小红书文案 | `papercraft-demo/story/B-小红书文案.md` |

改造项目目录：`.papercraft-eval/projects/knowledge-city/`、`.papercraft-eval/projects/village-courier/`（后者是模板副本 + 剧情编排 + SCORE）。

## 可做的主题（题材不限，形式有硬约束）

- 约束：世界必须能拆成"印花地面 + 立起的纸卡 + 俯视长镜头"。
- 官方现成能跑：松林、沙漠绿洲、雪村、春园、秋田。
- 有方法可照写：港口黄昏、夜乡、珊瑚礁、空间站、雨夜城、游乐场、城堡村、丛林遗迹、火山岛、面包店室内、水晶矿、运河小镇（`gallery.md` 第 7 节给了完整拆解范例）。
- 已验证的抽象主题：知识库之城、成语故事（守株待兔分镜已拆，未出片）。

## 相关链接

- [[Skill库 MOC]]
- [[79-纸片立体书]]（AIGC 风格配方，风格相近但技术路线不同）
- [[25-纸雕灯影]]（同上，纸雕灯箱配方）
- [[OpenFilm 视频技能]]（另一种纯 HTML 渲视频路线）
- [[HyperFrames HTML渲视频技能]]（确定性逐帧寻址方案）
