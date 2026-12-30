---
date: 2026-12-30
source: WorkBuddy 对话
type: 原料
---

# 2026-12-30 对话 · local-video-editing 调研与流程拆解

## 触发背景

用户在 GitHub 看到名为 `local-video-editing` 的项目，要求先看清楚再判断。后续追问「电脑能否安装」「发视频能否直接调用这个 skill 剪辑」，并选定方案 A：先出三套视觉配方与闸门机制拆解卡，最后要求把可借鉴的机制保存到 Obsidian，供以后用电脑剪辑时借用流程。

## 核心讨论点

- **仓库辨析**：精确同名仓库 `ayay91591-glitch/local-video-editing` 只有 2 个 md（README 787B + SKILL 3618B）、无代码；实质工具包在关联仓库 `minhphat9843-lgtm/local-video-editing-skill`，674 文件（103 tsx / 67 ts / 61 py / 196 wav / 19 sh / 6 swift）、0 star / 0 fork、无 LICENSE，2026-12-05 发布。两账号 2026-12-01 注册相差 12 分钟，属同一批分发。
- **Windows 可行性**：`scripts/prepare.sh:15` 与 `kits/behind-word-video-kit/setup.sh:36` 硬锁 macOS（Apple Vision 抠像 + Swift + Homebrew + `~/Library/Fonts` + `fcntl.flock` + `renamex_np`）。文件可放进 skill 目录，但流程第一步即退出，不能直接用。
- **授权边界**：`kits/behind-word-video-kit/NOTICE.md:3` 写「仅供获得访问口令的人使用，未经所有者同意不得转发、公开或转售」，但仓库公开且无 LICENSE；案例含泡泡老师口播与肖像不得重新发布；`kits/ink3d-promo-kit/NOTICE.md:3` 禁止真人声音克隆；剪映草稿解密脚本只限自有草稿。
- **本机环境核实**：ffmpeg / ffprobe、Node 22.23.4、Python 3.13.14 在位；managed venv 有 cv2 / PIL / numpy，无 faster_whisper / whisper / torch。本机具备 FFmpeg 剪辑、字幕、抽帧自查能力，缺自动语音转写。
- **三套视觉配方**：`behind-word-viz`（人后大字，9:16）、`pip-board-viz`（圆窗关系图，9:16）、`ink3d-promo-kit`（水墨 3D，16:9）。
- **闸门机制**：`tools/gate.py`（2125 行）五阶段戳记链 `plan → cut → preview → package → export`，两次人工原话确认、≥2 轮看图审片配随机视觉码防伪、量化阈值（响度 -14~-12 LUFS、峰值 ≤-0.1 dBFS、音画偏移 ≤10ms、字幕行宽 ≤11 字等）、工具完整性 git diff 校验。

## 用户决策

- 选 **A**：不安装、不移植，只做风格与机制拆解卡，零兼容风险。
- 拆解卡已生成：`D:/03-个人文档/学习空间/local-video-editing-视觉配方与闸门机制拆解卡.html`（31KB，单文件自包含、零外部依赖，已打开预览）。
- 要求把可借鉴机制沉淀到 Obsidian，供后续电脑剪辑复用流程。

## 后续行动

- 按 [[保存对话并提取可沉淀内容]] 四步规则，本文件为第一步「存原始」；02_/03_ 库写入待用户确认候选清单后执行。
- 后续若要做自动字幕，需先装 `faster-whisper` 并下模型；或由用户提供 SRT / 逐字稿。

## 相关

- 拆解卡（本地 HTML）：`D:/03-个人文档/学习空间/local-video-editing-视觉配方与闸门机制拆解卡.html`
- [[保存对话并提取可沉淀内容]]
- [[00-风格配方方法论·STYLE模板11节骨架]]
