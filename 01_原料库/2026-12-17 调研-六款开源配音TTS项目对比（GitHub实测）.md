---
title: 六款开源配音/TTS 项目对比（GitHub 实测）
date: 2026-12-17
type: 调研
status: 待用
tags:
  - 配音
  - TTS
  - 声音克隆
  - 开源工具
  - 选型
aliases:
  - 配音工具选型
  - TTS 项目对比
  - 声音克隆工具清单
---

# 六款开源配音/TTS 项目对比（GitHub 实测）

> [!info] 为什么存这份
> 现在还不用配音，等以后做短视频/课程/游戏需要配音时，直接查这份，不用重新搜。
> 数据全部来自 GitHub API + 官方 README 原文，核验日期 **2026-12-17**，star 数会过期，协议和用法不过期。

## 一句话结论

6 个项目里 **4 个免费且能商用**（VoxCPM2 / GPT-SoVITS / Voicebox 大部分引擎 / IndexTTS 有条件），
**1 个免费但不能商用**（ChatTTS），
**1 个免费版有商用陷阱且卖 Pro**（VoiceStudio）。

## 总对比表

| 项目 | 官方仓库 | 协议 | 能否商用 | 收费 | 硬件门槛 | 最快上手 |
|---|---|---|---|---|---|---|
| **IndexTTS-2.5** | `index-tts/index-tts` | bilibili 模型许可 | ✅ 有条件 | 免费；月活>1亿 或 年收入>10亿需单独授权 | CUDA 12.8+，8G+ 显存 | `uv run webui.py` → 7860 |
| **ChatTTS** | `2noise/ChatTTS` | 代码 AGPL-3.0 / 模型 CC BY-NC 4.0 | ❌ 禁止商用 | 免费，仅教育研究 | 30 秒音频至少 4G 显存 | `pip install ChatTTS` + 3 行代码 |
| **VoxCPM2** | `OpenBMB/VoxCPM` | Apache-2.0 | ✅ 无门槛 | **完全免费，无营收限制** | Python 3.10–3.12 / CUDA 12+ / ~8G | `pip install voxcpm` + 5 行代码 |
| **Voicebox** | `jamiepine/voicebox` | 源码 MIT（二进制 GPL-3.0） | ⚠️ 看引擎 | 免费，无订阅无 Pro | CPU 可跑，全平台安装包 | 下载 MSI/DMG 双击 |
| **GPT-SoVITS** | `bilibili/GPT-SoVITS` | MIT | ✅ 无门槛 | 完全免费 | Windows 整合包免配环境 | 双击 `go-webui.bat` |
| **VoiceStudio** | `debpalash/VoiceStudio` | AGPL-3.0 | ⚠️ 看引擎 | 免费版可用；**Pro $99/年 或 $199 买断** | 有安装包/Docker，支持 CPU | 安装后去 Model Manager 换引擎 |

核验时 star 数（仅供参照，会变）：VoiceStudio 129k / GPT-SoVITS 64.6k / Voicebox 63k / VoxCPM2 44.2k / ChatTTS 40k / IndexTTS 25.6k。

---

## 逐个用法

### 1. IndexTTS-2.5 — 情感控制最强，适合配音

B站 IndexTeam 出品。零样本克隆 + 音色情感解耦 + 精确时长控制（音画同步）。
支持中/英/日/西/阿五语，`duration_factor` 控速 0.5–2.0，可 vLLM 生产部署。

```bash
git clone https://github.com/index-tts/index-tts.git && cd index-tts
pip install -U uv
uv sync --extra webui          # Windows 别用 --all-extras，DeepSpeed 装不上
uv tool install "huggingface-hub"
hf download IndexTeam/IndexTTS-2.5 --local-dir=checkpoints
uv run webui.py                # 打开 http://127.0.0.1:7860
```

代码调用：

```python
from indextts.infer_v2 import IndexTTS2
tts = IndexTTS2(cfg_path="checkpoints/config.yaml", model_dir="checkpoints", use_fp16=True)
tts.infer(spk_audio_prompt="参考音.wav", text="文本", output_path="gen.wav")
```

国内网络设 `HF_ENDPOINT=https://hf-mirror.com`。

> [!warning] 协议红线（LICENSE 原文 2.2 条）
> 产品/服务月活 > 1 亿，或上一自然年营收 > 10 亿人民币，必须单独申请授权。
> 另外禁止用它改进其他 AI 模型（自身衍生模型和非商用模型除外），禁止高风险场景（医疗/自动驾驶/军事/大规模生物识别等）。

### 2. ChatTTS — 对话式，笑声/停顿控制，只能玩

```bash
pip install ChatTTS
```

```python
import ChatTTS, torchaudio, torch
chat = ChatTTS.Chat(); chat.load(compile=False)
wavs = chat.infer(["你好，[laugh]今天真开心"])
torchaudio.save("out.wav", torch.from_numpy(wavs[0]).unsqueeze(0), 24000)
```

WebUI：`python examples/web/webui.py`。
token 级控制只有 `[laugh]` `[uv_break]` `[lbreak]` 三种。

> [!danger] 不能商用
> README 原文：模型 CC BY-NC 4.0，"intended for educational and research use, and should not be used for any commercial or illegal purposes"。
> 训练时故意加了高频噪声并用 MP3 压音质防滥用。**别拿去生成对外发布的音频。**

### 3. VoxCPM2 — 商用首选，30 语言 + 声音设计

面壁智能 OpenBMB 开源，2B 参数，200 万小时多语言数据，48kHz 音质，无 tokenizer。
支持声音设计（文字描述造音色）、可控克隆、极致克隆（参考音频+原文）。30 语言 + 9 种中文方言。

```bash
pip install voxcpm
```

```python
from voxcpm import VoxCPM
import soundfile as sf
m = VoxCPM.from_pretrained("openbmb/VoxCPM2", load_denoiser=False)
sf.write("out.wav", m.generate(text="你好", cfg_value=2.0, inference_timesteps=10), 48000)
```

变体：

- 造声音：`text="(温柔的女声)你好"`，描述放句首括号
- 克隆：`m.generate(text="...", reference_wav_path="参考.wav")`
- 极致克隆：`voxcpm clone --prompt-audio 参考.wav --prompt-text "参考音频原文"`
- Web 界面：`python app.py --port 8808`
- 生产部署：vLLM-Omni 提供 OpenAI 兼容 `/v1/audio/speech`；RTF 4090 上 ~0.3，Nano-vLLM ~0.13

> [!tip] Apache-2.0，商用零门槛，无营收限制。要嵌进自己系统，选它。

### 4. Voicebox — 桌面一体化，最省事

本地优先语音工作室，9 个 TTS 引擎、23 种语言、全局热键听写、MCP Server。
Tauri(Rust) 构建，非 Electron。source MIT，但分发二进制因捆绑 GPL 组件按 GPL-3.0 分发。

官网 `voicebox.sh/download` 下 Windows MSI / macOS DMG / Linux AppImage 双击装。Docker 也能 `docker compose up`。

流程：建声音 Profile（传音频或录音）→ 输文字选引擎 → 生成/导出 MP3/M4B。

API 默认 `http://127.0.0.1:17493`，文档在 `/docs`：

```bash
curl -X POST http://127.0.0.1:17493/generate \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello world", "profile_id": "abc123", "language": "en"}'
```

OpenAI 兼容端点 `/v1/audio/speech`。给 Claude Code 接语音：

```bash
claude mcp add --transport http voicebox \
  http://127.0.0.1:17493/mcp \
  --header "X-Voicebox-Client-Id: claude-code"
```

引擎许可：Qwen TTS / CustomVoice / VoiceDesign / LuxTTS / Chatterbox / Kokoro 都可商用；
**OmniVoice 是 CC-BY-NC 不可商用**；TADA 受 Llama 3.2 条款（7 亿 MAU 门槛）。

### 5. GPT-SoVITS — 1 分钟训练出高相似度音色

5 秒参考音频零样本，1 分钟数据微调。中/英/日/韩/粤跨语言。
WebUI 自带伴奏分离、自动切分、中文 ASR、文本标注。
RTF v2 ProPlus：4060Ti 0.028 / 4090 0.014 / M4 CPU 0.526。

Windows：下载整合包（README 里的 "Users in China can download the package here" 链接），解压双击 `go-webui.bat`。

源码装：

```bash
conda create -n GPTSoVits python=3.10
conda activate GPTSoVits
pwsh -F install.ps1 --Device CU128 --Source HF-Mirror
```

WebUI 流程：`0-短音频标注 → 1A/1B 训练 → 合成`。

> [!important] 仓库搬家
> 官方主仓库已迁到 `bilibili/GPT-SoVITS`（6.8k forks）。
> 老地址 `RVC-Boss/GPT-SoVITS` 现在只是个 237 star 的 fork，网上教程大多还写老地址，别 clone 错。

### 6. VoiceStudio — 功能最全，646 语言

原名 OmniVoice-Studio。克隆、声音设计、视频配音、听写、转写、有声书，16 个引擎。
默认引擎是 k2-fsa/OmniVoice。

Windows 安装包在 GitHub Releases；Docker 一行起：

```bash
export OMNIVOICE_API_KEY="$(openssl rand -hex 32)"
docker run -d -p 127.0.0.1:3900:3900 -e OMNIVOICE_API_KEY \
  -v omnivoice-data:/app/omnivoice_data ghcr.io/debpalash/voicestudio:stable
```

打开 `http://localhost:3900` 填 API key。有 CLI / Local API / MCP / 文件夹监听 / 有声书导出。

> [!danger] 两个收费/许可陷阱
> 1. **默认 OmniVoice 权重 CC-BY-NC，不可商用。** README 原文："the default OmniVoice weights are non-commercial (CC-BY-NC), so check each model's licence in the Model Manager before client work." 接私活必须先在 Model Manager 换成 MIT/Apache 引擎。
> 2. **Pro 收费**：$99/用户/年（原价 $199），Lifetime $199（原价 $499），1 用户 3 设备，7 天退款。Pro 卖的是商业代码许可 + 设备数 + 优先更新，**不覆盖模型权重许可**。Cloud 版写 "coming soon"，尚未上线。
> 免费版 AGPL-3.0 在条款内可商用，无账号、无广告。

---

## 三个坑，下次别踩

1. **名字拼写**：用户口述里的 `coxcpm2` = VoxCPM2，`coivebox` = Voicebox。官方仓库只认上表地址。
2. **假 fork 遍地**：ChatTTS 的 `aiweini0805` / `Ziyi6` / `MING789852` / `computer-world-TESLA` 全是镜像，只认 `2noise/ChatTTS`。IndexTTS 团队声明官方渠道只有 `github.com/index-tts/index-tts`。
3. **"开源免费" ≠ "能商用不掏钱"**：ChatTTS 模型禁止商用；VoiceStudio/Voicebox 默认 OmniVoice 权重禁止商用；IndexTTS 有巨头营收门槛。真正干净的是 Apache-2.0 的 VoxCPM2 和 MIT 的 GPT-SoVITS。

## 按目的选型

| 场景 | 选它 | 理由 |
|---|---|---|
| 嵌入自己系统/商业产品 | **VoxCPM2** | Apache-2.0，无营收门槛，API 干净 |
| 短视频配音、音画同步 | **IndexTTS-2.5** | 精确时长控制 + 情感/音色解耦 |
| 高相似度克隆真人 | **GPT-SoVITS** | 1 分钟微调，中文场景成熟 |
| 老师/小白本地开箱用 | **Voicebox** 或 **VoiceStudio** | 安装包双击，多引擎，不用配 Python |
| 纯对话/玩声音，非商用 | **ChatTTS** | 笑声停顿控制有趣，但禁商用 |

> [!warning] 通用合规提醒
> 克隆任何人声音前必须拿到本人明确授权。各项目 README 的免责声明都把侵权责任压给使用者。

## 数据来源

- GitHub API 实时拉取：`api.github.com/repos/{owner}/{repo}`
- 官方 README 原文：`raw.githubusercontent.com/{owner}/{repo}/main/README.md`
- IndexTTS 协议：`index-tts/index-tts/blob/main/LICENSE`（bilibili Model Use License Agreement）
- VoiceStudio Pro 价格：`voicestudio.sh/pro`
