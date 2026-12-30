---
title: PNG2SVG session 交接 · 方案甲 S1 长训接管与后续全指引（2026-12-29 17:35）
date: '2026-12-29'
tags:
  - competition
  - png2svg
  - session-handoff
  - action-xin7d
---

# PNG2SVG · session 交接：方案甲 S1 长训接管与后续全指引（2026-12-29 17:35）

> **新 session 第一件事**：只读本页就能接管。本页写于旧 Claude session 即将交棒时，旧 session 的定时器（`dced1685` 等）**已被我主动删除**，不会和新 session 抢活。
> 协作分工：**督导（Claude）定计划/监督/独立复核/派卡；zcode（无头 zcode 进程）只做开发类执行**。4060 长训已由督导直接接管，**严禁任何进程再去停训、调参或派 zcode 折腾它**。

---

## 一、新 session 30 秒接手的三步

1. **确认 4060 长训仍在健康跑**（只读检查，别动进程）：
   - 跑文末「附 1：日常健康检查命令」；看到 `train` python 进程在、step 数在涨、`ckpt_last.pt` 时间戳较新即正常。
2. **在新 session 里重建定时审卷器（CronCreate，session-only）**：
   - 用文末「附 2：新 session 重建 CronCreate 的参数（原样复制调用）」调一次 `CronCreate` 工具即可（约每 2 小时一次；没事件只回一句话，几乎不耗 token）。
   - 定时器作用只有两个：① 平时确认训练没死（死了才用计划任务拉 `--resume`）；② 训练到 `2026-12-31 14:00` 自停并完成留出推理后，发现完成旗标 → **一键运行我已写好并 dry-run 通过的 G1 评分脚本** → 出 G1 裁决并向你汇报。
3. **确认旧 session 已关掉或不再操作**：避免两个会话同时操作同一个目录。所有跨 session 防重复标记都落磁盘（`D:\claude-work\png2svg_audit\g1_reviewed.flag`），一键脚本自己也带防重。

---

## 二、比赛目标与硬坐标（用户拍板，不可擅自改）

- **工作目录唯一**：`D:\06-比赛\第二届国际工程智能大赛\PNG2SVG`。
- **用户最终目标与路线（2026-12-29 拍板）**：**要冲前 3 名的大结果，方案甲（换学习范式冲顶），算力只投入本地 4060 笔记本**（明确**不租云 GPU、不花钱买算力**；用户不接受只冲普通名次的小结果）。7 天时间盒：`2026-12-29 09:15` → **`2027-01-05 09:15`**。
- **榜单真实坐标（用户 12-29 登录天池亲眼实读前 10，已录台账 §1.1 与核对器 A135）**：
  - 前 10 依次：`93.96 / 92.69 / 92.05 / 91.65 / 91.11 / 91.06 / 90.78 / 90.69 / 90.57 / 90.49` → **榜首 93.96、前 3 线 92.05、前 10 线 90.49**。
  - 旧的 `86.64 / 80.85 / 193 队 / 26 队` 来自 `baseline/tc_ranking_clean.json` OCR 抓取（193 行只有 174 个不同队名、同一队 `86.64` 出现两次）——**全部作废，不要再引用当事实**。
- **我方当前线上最佳**：**`52.87`（v7.3 = v7.2 纯增通用门开启弧，`submit_v73_prelim.zip`，提交 `1798504643697`，08:37 上传）**。zip md5 `4e96a535c17dcb6d39f08fc1ea2b2a7a`。`pack_result_v73.json` 已回填 `uploaded=true, online_score=52.87`。
- **线上 v7.2 三项分解（探针实测，零舍入误差闭合，已录台账 §1.2-c 与 A134）**：`semstrip` = `49.57`、`notext` = `44.73`、基准 `52.51` → **sem 贡献 `2.94/30`（sem_f1≈0.098）/ text 贡献 `7.78/10`（F1≈0.778）/ 几何+渲染 `41.79`**。**线上语义是最大黑洞（27 分缺口），文字只剩 ≤2.2 分空间。**
- **比赛时间规则**：截止 **`2027-02-15 23:59:59`**（12-29 算剩 **48 天**）；**每队每天最多提交 3 次、取历史最高分**（官方原文只写「每天最多 3 次」，**未写明零点还是滚动 24h 重置**）。

---

## 三、环境与工具约定（每个都踩过坑，照抄）

- **本机 Python**：`C:\Users\dfjq\.workbuddy\binaries\python\envs\default\Scripts\python.exe`；运行时设 `PYTHONUTF8=1`、命令加 `-X utf8`，**绝不加 `-I`**。
- **官方评分器**：
  - 真实样题评分：在 `baseline/` 目录下用 `score_official.py <task> <svg> --log <目录>`（每次会起 Chrome，本机内存仅 15GB，**必须串行单进程跑**）。
  - 合成样本自定义 GT 评分：用 `baseline/out/vec_synth_v3/custom_official_score.py` 里的 `score_sample(ref_dir, pred_svg, log_dir)`（或同名 CLI `<ref_dir> <pred_svg> <log_dir>`），它只在**内存**覆盖 `core.REF_DIR/OUTPUT_SVG/LOG_DIR/CONFIG`，不动 `official/` 文件。自评满分有 ~`1e-8` 浮点尾差，**`1-reward < 1e-6` 且 `strict_valid==1` 且 `matched==gt_prims` 即等价满分**。
- **4060 SSH**（Tailscale）：
  `ssh -o BatchMode=yes -o StrictHostKeyChecking=no -o ConnectTimeout=15 -o KexAlgorithms=diffie-hellman-group14-sha256 -o Ciphers=aes128-ctr oceg@100.96.12.68`
  - **坑**：远端默认 cmd、PowerShell `-Command` 里双引号/`$_` 嵌套极易炸，且 heredoc 长脚本尾部偶发丢行。**可靠做法：把 `.py` 或 `.ps1` 脚本写到本地临时目录（如 `D:\claude-work\...`），用 `scp`（同样带上面 Kex/Cipher 参数）传到 4060 的 `C:\p2s\prim_train_s1\` 下，再 `ssh ... "C:\p2s\venv\Scripts\python.exe -X utf8 <远端脚本>"` 执行**。4060 远程盘符：数据在 **`D:\p2s_data\...`**（不是 `C:\p2s_data`），代码在 `C:\p2s\prim_train_s1\...`。
- **出方案前的门禁（用户 12-18 定规，最高优先级）**：
  1. 在 `baseline/` 下运行 `PYTHONUTF8=1 python verify_ledger.py`（必须退出码 0；**不加 `PYTHONUTF8=1` 时子进程 GBK 打印特殊字符会 UnicodeEncodeError 造成假 FAIL**）。目前台账核对器为 **108 项（A134/A135 为本次新增，PASS 108/108）**。
  2. 把含数字的回复草稿写到 `D:\claude-work\...md`，跑 `PYTHONUTF8=1 python pre_say_check.py --file <草稿>`（数字后面或行尾标 `[刚跑]/[引用F=...]/[推理]`，目标「裸数 0」退出码 0），把真实输出的 `门禁 · verify_ledger ...` 那行**原样放在回答第一行**。
- **无头派发 zcode 的方法**（只有后续 S2 开发卡需要用；**长训现在不需要 zcode**）：读记忆文件 `C:\Users\dfjq\.claude\projects\C--Users-dfjq\memory\zcode-headless-dispatch-method.md`（含 `ZCODE_DATA_BASE_DIR=D:\Zcode`、provider config 路径、`runtime/model_selection` 用 `b47a12f6...` / `deepseek-v4.1-flash` 等完整步骤）。**严禁使用常驻后台 bash watcher**（会被系统内存保护回收器杀），只用 `CronCreate` 或一次性短 watcher（workers 用 WMI `Win32_Process.Create` 脱离 Claude 进程树托管）。

---

## 四、已判死 / 已采纳资产清单（新 session 不要重走死路）

### 判死关闭（有原始数据，勿翻案重投）
- **旧 U-Net 热图+骨架自训路线（run4/5/6）**：run4 真留出 sem 仅 ~0.096；run5 in8 sem 0.2440；run6 公平口径 in8 sem **0.1822 < 0.30 判死**（run4 为 0.3075）。base48 U-Net 配方封存。
- **零样本线段检测器**：DeepLSD / HAWP / SOLD2 / M-LSD 全负；**LETR 零样本**（023）三题均值纯 LETR `37.71`、增量 `60.91` vs 基线 `61.12`，判死关闭（`curl -k` 可下权重已证，仅「假断源」已平反）。
- **本地小 VLM 伪标签（016）**：Qwen2.5-VL-7B 钥匙孔 macro F1 `0.1152`（同尺子基线 `0.4146`），判死关闭，不重试换 prompt 变体（测试图粗红高亮遮挡问题已记录）。
- **标签投票阈值微调（018）**：LOO 仅 `+0.0144`（噪声级，006 跌 0.23），不采纳关闭。
- **文字高清 OCR 重跑（020）**：arm_A `66.2420` vs `66.3239`（−0.082），scale 改 1.0 导致 `limit=1600` 未触发（混变量），判死不采纳。
- 其它旧判死：DeepLSD/HAWP/SOLD2、ArcNet、Scan2CAD（prim ~0.10；Print2CAD 下载域死；中望免费版限 2048px）、切分（A121/A122 可部署切分负收益）、端点吸附、CNN 局部 patch 分类、马桶分离、贴标改标。**FloorPlanCAD 默认不使用**（见第七节合规）。

### 线上已验证正收益（当前在用的资产）
- **v6 基线**（dedupe + TickNet + run4 语义头 graft）：线上 `49.89`。
- **v7.1 轮廓补弧**（确定性补弧 all1234）：线上 `52.40`（较 v6 +2.51，兑现 78.4%）。
- **v7.3 通用门开启弧**（`door_arc.py`）：样题 `67.2193`（LOO +0.8955），**线上 `52.87`（较 v7.2 的 52.51 净增 `+0.36`，兑现 40.2%）**。代码在 `baseline/out/door_arc_v2/door_arc.py`（零 GT 读取、零题号分支、通用门控）。
- **规则硬事实（源码核实）**：prim 匈牙利一对一按类型匹配、双向 4px 覆盖 F1；语义 LINE 阈值是 **4px（不是 0.05px）**；`<path>` 只接受恰好单段等半径 A 弧；ARC/CIRCLE 不互配；标签超伸按长度比例罚 FP；`annotation`/`[0,100]` 区标构件纯扣 FP；`race-detail.json` 初赛 `instruction.md` 明文「严禁人工描图、人工改图或针对特定赛题硬编码」→ **严禁任何题号 keying**。

---

## 五、当前核心在跑任务：S1 正式合成预训练（督导直管中）

### 1. 运行方式与任务状态
- **由督导本人（旧 session）于 `2026-12-29 17:06:26` 通过计划任务直接启动**，**没有任何 zcode 会话在管训练**（原 028 Phase-1 worker 因无视限时指令反复短测并两次 kill 训练，已被终止）。卡 `ACTION-028_S1正式合成预训练与G1裁决.md` 的 `status` 保持 `RUNNING`（直到 G1 评分后脚本自动置 `REVIEW_REQUESTED`）。
- **4060 计划任务现状**（均已核实）：
  - `p2s_s1_train`：正在运行（`RUN` 状态），`SYSTEM` 账户（`S-1-5-18`，无需登录即运行），`MultipleInstancesPolicy=IgnoreNew`（系统层防双开），默认执行时长上限 72h > 我们 ~45h。命令：`cmd.exe /c "C:\p2s\prim_train_s1\run_main\train_chain.cmd"`。
  - `p2s_s1_autoboot`：**`BootTrigger`（开机触发器）**，`SYSTEM` 账户，`IgnoreNew`，命令：`cmd.exe /c "C:\p2s\prim_train_s1\run_main\train_chain.cmd" boot`（`boot` 参数先 `ping -n 45` 等 45 秒驱动就绪）。
  - **已禁用的旧任务（不要重新启用！）**：`p2s_run1_auto`（原开机自启 run6）、`p2s_run1_watchdog`、`p2s_vlm_full`、`p2s_vlm_smoke`、`p2s_dl_model`（下载任务）。
  - **保持启用的保活任务（不要禁用！）**：`p2s_keepalive`、`p2s_gpumon`、`p2s_ka_system`、`p2s_blackbox`。
- **4060 机器状态**：自 `2026-12-28 15:03:23` 连续在线零异常断电（期间 Event 41 为 0）；GPU 锁频 `990 MHz`（`-lgc 300,1000`）、CPU `PROCTHROTTLEMAX=60%`；物理内存 `15.63 GB`（`Free RAM` 显示很低是 Windows 缓存，看进程列表与 PageFile 才准）。

### 2. 训练配置与当前实测快照
- 配置文件：`C:\p2s\prim_train_s1\run_main\s1_run_config.json`（本机副本 `baseline/out/s1_pretrain_run/s1_run_config.json`）。
- 关键参数：ResNet34 ImageNet 预训练骨干（本地路径 `C:\p2s\prim_net\resnet34-b627a593.pth`，离线加载）、tile 512 / stride 4 / batch 16 / bf16 AMP、`w_cls=2.0`、`cls_pos_weight=3.0`、`lr_backbone=3e-5`、`lr_head=2e-4`、warmup 500 步 + cosine、`epoch_steps=4000`（每 4,000 步算 1 epoch 并做一次 val24 内层验证）、**每 500 步原子写 `ckpt_last.pt`**、`deadline_iso="2026-12-31T14:00:00"`、`done_flag="C:\p2s\prim_train_s1\run_main\out\TRAIN_DONE.flag"`。
- **严格隔离**：`val24_ids.json` 从 8,000 训练图中固定抽 24 张作内层选模验证，**训练只用其余 7,976 张**（日志已验断言 `overlap=0 partition_ok=True`），`ckpt_best.pt` 只按这 24 张内层指标选（`val_metric="proxy"`）。**严禁用 100 张 G1 留出集或 `003/007` 选模。**
- **数据位置（4060）**：训练 `D:\p2s_data\synth_v3_main\train`（8,000 目录全齐，已 70 文件 md5 抽验零不一致）；留出 **`D:\p2s_data\synth_v3_main\holdout_eval`**（100 目录全齐）。本机源副本在 `baseline/out/vec_synth_main/dataset/`。
- **写文档前快照（12-29 17:29）**：本次 17:06 从 `start_step=1500` 精确断点续训，已连续运行 23 分钟未中断，step 已到 **`2,700`**；`loss≈1.38~1.46`（从初始 26 一路降下来）、`cls≈0.46~0.47`、`nonUNK≈0.70~0.73`（没有全猜 UNK 偷懒）；`ckpt_last.pt` 正常更新（17:25:27 写的 step 2500）。近期窗口吞吐约 **`14 samples/s`**（约 3,150 步/小时）。
- **对吞吐的明确指示（血泪教训）**：这次吞吐从 20 多掉到 14 左右，**也不要再停训改缓存/改 batch/跑 GPU 微基准**！按 14 samples/s 到 `12-31 14:00` 仍有约 **12~14 万步（30+ 个 epoch）**，足够 G1 判断趋势。为它折腾 1 小时损失的步数远超优化收益（前 2 小时反复测试已经浪费过一小时，教训已足）。

### 3. 链式脚本自动流程（无需人盯就会执行完）
`C:\p2s\prim_train_s1\run_main\train_chain.cmd` 已配好：
1. 首行 `-lgc 300,1000` 锁频 + `powercfg` CPU 60% + 离线环境变量；
2. 若 `G1_SVG_READY.flag` 存在 → 立即安全退出（防重跑）；
3. 调 `check_running.ps1` 做**进程防重入检查**（有活训练/推理进程在跑则 `REENTRY_DETECTED ... SAFE_EXIT` 退出——**不要用磁盘 mkdir 目录锁**）；
4. 若 `TRAIN_DONE.flag` 存在 → 直接跳 `:INFER`；否则训练循环：有 `ckpt_last.pt` 就自动带 `--resume ckpt_last.pt`，失败最多重试 4 次；
5. **训练正常停（到 deadline `12-31 14:00` 或 max_steps 时 `train_prim_wall.py` 写 `TRAIN_DONE.flag`）后自动跑推理**：用 `ckpt_best.pt`（缺则回退 `ckpt_last.pt`）对 100 张 `holdout_eval` 的 `input.png` 推理出官方 SVG 到 **`D:\p2s_data\s1_g1_out\best\<sample_id>.svg`**（如 `sample_00000.svg`），再用 `ckpt_last.pt` 推理到 **`...\last\`**（`--skip_existing 1`）；
6. 全部 100 张 `last` 完成后写最终旗标 **`D:\p2s_data\s1_g1_out\G1_SVG_READY.flag`**（`--limit 0` 且满 100 才写）。

- **已确认干净的现场**：`best/` 和 `last/` 目录里之前误测产生的半成品 SVG **已由我全部清空为 0**（`dir /b` 无文件），`TRAIN_DONE.flag=False`、`G1_SVG_READY.flag=False`，所以最终推理会是干净的 `ckpt_best` 与 `ckpt_last` 产物，不会混入半成品。
- **铁律警告**：永远不要在 `C:\p2s\prim_train_s1\run_main\out\` 手动放 `TRAIN_DONE.flag`（会导致训练秒跳推理！）。

---

## 六、G1 中期裁决怎么出（一键脚本已写好并 dry-run 通过）

### 1. 触发条件
同时满足：① 远端 `D:\p2s_data\s1_g1_out\G1_SVG_READY.flag` 存在；② 本机 `D:\claude-work\png2svg_audit\g1_reviewed.flag` **不存在**（防任何 session 重复评分）。
预计时间：训练于 `2026-12-31 14:00` 停 → 自动推理几分钟~十几分钟 → 旗标出现 → 评分跑完约 **12-31 下午 `15:00~16:30`**（最迟当天 23:59 内）。

### 2. 直接执行的一键命令（脚本已 dry-run 验证路径与映射）
在 bash 或 PowerShell 执行：
```bash
PYTHONUTF8=1 "C:/Users/dfjq/.workbuddy/binaries/python/envs/default/Scripts/python.exe" -X utf8 "D:/06-比赛/第二届国际工程智能大赛/PNG2SVG/baseline/out/s1_pretrain_run/score_g1_on_host.py"
```
脚本会自动完成（已实测 dry-run 通过）：
1. 检查远端旗标与 GPU 状态，scp 拉取远端 `best/` 与 `last/` 的 `sample_*.svg` 到本机 `baseline/out/s1_pretrain_run/g1_svgs/`；
2. 映射本机 `baseline/out/vec_synth_main/dataset/holdout_eval/<sample_id>/` 为 GT 参考目录，调 `custom_official_score.score_sample` **在本机 CPU 串行跑官方 scorer**（跑前自动检查本机无其它评分进程；A 口径不嫁文字、用模型自己预测的 `data-semantic-name`）；
3. 评全部 100 张 `best`，另抽样评 20 张 `last` 作参考；输出 `G1_RESULT.json` 与 `G1_VERDICT.md`、更新 `state.json` 的 `phase="eval_done"`、把卡 028 `status` 改为 `REVIEW_REQUESTED`、写入 `g1_reviewed.flag` 防重。

### 3. G1 三档判据（A 口径 `best` 均值，写死在总纲 12-29 11:50 修订中）
- **强过**：`prim F1 ≥ 0.80` 且 `sem F1 ≥ 0.45` → **进入 S2 真图微调**：立 S2 卡（可用无头 zcode 做开发），用 `ckpt_best.pt` 初始化微调，只用**非留出 8 题**（001/002/004/005/006/008/009/010）真图 `gt.json` 原语监督；**`003` 和 `007` 绝不进入训练、伪标签或选模验证**。
- **弱活**：未达强过但未触判死（`prim ≥ 0.65` 且 `sem ≥ 0.20`）→ 按总纲限时一次修正（≤12h 补训/修正参数），总预算不挤占 `2027-01-05 09:15` 终局线；拿不准就把结果摆给用户拍板。
- **判死**：`prim < 0.65` **或** `sem < 0.10` → **按预注册规则提前终止方案甲训练线**（不需要等 1-05），写清墓志铭与 G1 数字，向用户汇报并请用户拍板下一步（不要未经用户同意就把方案甲偷换成 grind 主线；可把线上探针等保底项单独摆给用户选）。

---

## 七、7 天终局线与合规事项（新 session 必须守住）

### 1. 终局硬裁决（`2027-01-05 09:15`）
- **唯一干净真图留出**：**`003`（建筑）与 `007`（结构）**。方案甲任何模型训练集、伪标签、选模验证集**都不得含 003/007**。注意 run4/run6 当年训练集含 003/007，**禁止拿 run4/run6 做留出对比**（不公平）；对照基线用 **`v7.3` 纯规则产物** `baseline/out/integrate_v73/cand_sample/003.svg` 与 `007.svg`（以及其官方 `official_cand_sample` 分数——现场用官方 scorer 读/复算即可）。
- 终局口径：在 `003+007` 上官方 scorer（嫁接 v4 P0-3 文字层，同款口径）要求 **`prim F1 ≥ 0.75` 且 `sem F1 ≥ 0.25` 且 reward 均值超过 v7.3 基线**。未达线 → **无条件终止方案甲**，写墓志铭，后续交用户拍板。

### 2. 外部数据 / 预训练合规（重要新事实，旧 `rules_check.md` 结论作废）
- 旧 `rules_check.md` 只搜禁止词，漏了 `官方资料/race-detail.json` 的两条：
  - **§6.3 中文原文**：「如使用比赛之外的任何数据应获得大赛举办方许可」（英文译文措辞不同）。
  - **§4.1 + §4.2**：保证不侵犯第三方 IP（全部赔偿责任归参赛者）；模型 IP 授予阿里云「永久、不可撤销、免费可多层再许可、任何及所有目的（含商业）」使用——与 CC BY-NC 非商业许可存在张力。
- **处置现状**：**默认不用 FloorPlanCAD**（且模板收益上限实测很小：004/005 的 4 个 0 分类全做到 F1=0.5，样题均分上限也仅 `+0.38` 分，线上折算零点几分；且缺 13 个结构/轴网类、尺度差 8~10 倍）。用户尚未对「不使用 FloorPlanCAD」明确回话，但**在拿到主办方许可与用户同意前，严禁使用 FloorPlanCAD 或任何外部数据集训练**。
- **当前正在用的数据/权重说明**：S1 训练用的是**我们自写代码参数化生成的合成数据**（024/026 自研合成器，非外部他人数据集）和 **ImageNet 预训练 ResNet34 权重**（现成公开模型权重）。我已建议用户去官方群用一段话顺手确认「外部数据集 / 自研合成数据 / ImageNet 预训练权重」三者许可口径（话术在 `D:\claude-work\png2svg_audit\fpcad_decision.md` 里可复制）。若用户带来官方回复，按官方答复执行；若官方要求停用某类数据，立即如实报用户决策。

### 3. 独立于 4060 训练的线上保底事项（不冲突，用户可顺手传）
- 两个已打包校验好的**纯标签单变量探针**放在工作区根目录（基于线上 `52.87` 的 v7.3 包，只改标签不动几何文字，线上 `Δ = 纯 sem Δ`）：
  - `probe-v73-cleanFP.zip`（md5 `9a0447e8b3e59713ab886cb51db4d51c`）
  - `probe-v73-capK10.zip`（md5 `29b18428446c46dce1363760ae0f1a76`）
- 用户今天（12-29）的 3 发额度已在 `08:37~08:39` 用完，**尚未上传这两个探针**。等下一批额度恢复（若零点没重置则明早 `08:39` 后满 24h）用户若传了报回分数：基线 `52.87`，高于 `52.87` 部分就是纯 sem 净增。正收益可合并出 `v7.4`（与本方案甲训练线互不冲突，别在 4060 跑评分就行——评分都在本机 CPU）。

---

## 附 1：日常健康检查命令（只读，不干扰训练）

```bash
# 1) 查 4060 训练进程数、GPU 与最近日志 step
ssh -o BatchMode=yes -o StrictHostKeyChecking=no -o ConnectTimeout=15 -o KexAlgorithms=diffie-hellman-group14-sha256 -o Ciphers=aes128-ctr oceg@100.96.12.68 'powershell -NoProfile -Command "Get-CimInstance Win32_Process -Filter \"Name like ''python%''\" | Where-Object { $_.CommandLine -like ''*train_prim_wall*'' -and $_.CommandLine -like ''*run_main*'' -and $_.CommandLine -notlike ''*multiprocessing.spawn*'' } | Select-Object ProcessId; nvidia-smi --query-gpu=utilization.gpu,memory.used,temperature.gpu,clocks.sm --format=csv,noheader; Get-Content C:\p2s\prim_train_s1\run_main\out\train_log.jsonl -Tail 2"'
```
（若引号在 PowerShell 里嫌麻烦：把本文档中 Python 几行逻辑存成 `.py` 用 scp 传 4060 执行最稳。判训练是否活着**以进程存在 + `train_log.jsonl` 最新 step 时间戳在 10 分钟内为准**，**不要看瞬时 GPU 利用率 0% 就误判死**——训练中采样常抓到 0~2%。）

**训练异常死亡怎么拉（仅在确认没有训练进程在跑时才做）**：
- 先查 `chain.log` 是否已到 `CHAIN_FAILED_AFTER_4_ATTEMPTS`、查 `out/` 下 `TRAIN_DONE.flag` 是否存在；
- 若训练进程确实不在、且 `TRAIN_DONE.flag` 不存在、且 `G1_SVG_READY.flag` 不存在 → 执行：
  `ssh ...(参数同上)... "schtasks /run /tn p2s_s1_train"`（脚本会自动带 `--resume ckpt_last.pt` 从上次保存步数续训）；
- 若 `TRAIN_DONE.flag` 存在但 `G1_SVG_READY.flag` 还没写：说明链正在 `:INFER` 段跑推理或推理失败——查 `run_main\infer_best.log` / `infer_last.log` 尾部，进程不在且旗标缺失时 `schtasks /run /tn p2s_s1_train` 会走 `goto INFER` 自动补推理（`--skip_existing 1` 继续）或补写旗标。

---

## 附 2：新 session 重建定时器（原样调用 `CronCreate` 工具）

- `cron`: `23 */2 * * *`（每 2 小时，避开整点/半点；`recurring: true`）
- `prompt`（原样复制）：

```
【PNG2SVG 方案甲 S1 长训监控（session-only 定时）】先读交接文档：
`C:\Users\dfjq\Documents\Obsidian Vault\Projects\PNG2SVG国际工程智能大赛\session-handoff-20261229-方案甲S1训练托管与后续全指引.md`（只需读五、六节和附1，懂规则即可）。

然后只跑下面一条轻量检查命令（不要跑 verify_ledger、不要跑本机 scorer、不要在 4060 跑任何 GPU 测试）：
python 一行或 bash 调 ssh（SSH 参数：-o BatchMode=yes -o StrictHostKeyChecking=no -o ConnectTimeout=15 -o KexAlgorithms=diffie-hellman-group14-sha256 -o Ciphers=aes128-ctr oceg@100.96.12.68）查询远端：1) G1 旗标 `D:\p2s_data\s1_g1_out\G1_SVG_READY.flag` 是否存在；2) `train_prim_wall`（排除 multiprocessing.spawn）训练进程是否存在；3) `out\train_log.jsonl` 最新一行 step 与时间戳。建议写个临时 .py 用 scp 上传后执行避免引号问题。

分支处理（严格省 token）：
A. `G1_READY=False` 且训练进程存在、日志时间新鲜（<15 分钟有更新）：**只回复一句「S1 长训巡检：训练正常推进中（可附当前 step），继续静默等待」立即结束本轮**，不做任何其他工具调用。
B. `G1_READY=True` 且本机 `D:\claude-work\png2svg_audit\g1_reviewed.flag` **不存在**：直接执行一键 G1 评分命令：
   `PYTHONUTF8=1 "C:/Users/dfjq/.workbuddy/binaries/python/envs/default/Scripts/python.exe" -X utf8 "D:/06-比赛/第二届国际工程智能大赛/PNG2SVG/baseline/out/s1_pretrain_run/score_g1_on_host.py"`（Bash timeout 设 600000，若一次 10 分钟没跑完可用前台分段，或先 `--limit 20` 不够——正式跑必须 100 张全评，分多段前台等待直到脚本完成）。脚本会自动写出 G1_VERDICT.md 并置防重旗标。然后你读 G1_VERDICT.md 按交接文档第六节 G1 三档线做后续动作（强过→立 S2 真图微调卡派无头 zcode；弱活→限时一次修正或报用户；判死→提前终止方案甲写墓志铭报用户），并用 `PYTHONUTF8=1` 跑 `pre_say_check.py` 门禁后向用户汇报。
C. `G1_READY=False` 且训练进程不存在：按交接文档附 1「训练异常死亡怎么拉」处理（先查 TRAIN_DONE.flag 与 chain.log；若 TRAIN_DONE.flag 不存在则 `schtasks /run /tn p2s_s1_train` 拉一次 `--resume`，并在 STATUS 记一行），向用户简报异常与处置。若是 `G1_READY=False` 但 SSH 超时连不上：先确认是网络瞬断还是机器掉电，连续确认仍连不上才在 STATUS 记录并简短报用户，不要疯狂重连。
D. 另外若距离 `2027-01-05 09:15` 终局线或 S2 阶段任务有需要推进的事项，按交接文档与 `ops/PLAN_7D_PRIMITIVE_PARADIGM.md` 推进。每次运行任何 Cron 动作前先看 `g1_reviewed.flag` 是否已存在避免重复。
```
