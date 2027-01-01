---
date: 2026-12-31
source: 自研（借用 ghibli-3d-tree 管线思路：Blender Python 生成 GLB + Three.js 手绘着色器）
type: 技能卡
tags: [程序化生成, 花, threejs, blender, 手绘感, 三色阶, 逆光, 风摆, 拉幕, 自研]
---

# ghibli-3d-blossom：用「吉卜力手绘树」那套管线**从头画花**（单株 5 种）

## 一句话定义

**不是树冠换花卡**——真正的一朵一朵画出来的花：花瓣/花蕊/花托/花苞/茎/叶全部程序化几何，**Blender 4.5.9 + NumPy 确定性生成 GLB**（顶点色当颜料、3×2 手绘笔触图集、UV、extras 元数据），**Three.js r185 着色器**做三色阶 + 逆光透亮 + 风摆 + 对角拉幕白模对比。5 种：玫瑰 `rose`、郁金香 `tulip`、向日葵 `sunflower`、百合 `lily`、雏菊 `daisy`。自研（用户拍板：要"重新画花"，不要"把树上叶子换成花"）。

> 前情：2026-12-31 先做过一版 `ghibli-flowers`（樱花/绣球/紫藤**花树**，把树冠叶卡换成花卡），被用户否掉——「我说的是重新画花，你现在是把树上的叶子换成花，这是什么鬼」。那一版作废，本卡是重做后的成品。

## 实测结果（2026-12-31，seed 108，Blender 4.5.9，内嵌浏览器 1280×720）

| 花 | 预设 | GLB 大小 | 顶点 | 三角 | 株高(m) | 帧率 | 组成 |
|---|---|---|---|---|---|---|---|
| 玫瑰 | `rose` | 523,776 B | 9,104 | 14,530 | 0.701 | 60 | 6 层螺旋花瓣（6/6/6/5/5/4 片）+ 花芯 + 花萼 + 1 侧枝花苞 |
| 郁金香 | `tulip` | 206,036 B | 2,985 | 4,950 | 0.688 | 60 | 3+3 两轮杯状花瓣 + 雌蕊 + 3 株一丛 + 宽叶 |
| 向日葵 | `sunflower` | 362,700 B | 5,571 | 8,744 | 1.174 | 60 | 21+18 两轮舌状花 + 花盘（螺旋种子）+ 15+13 苞片 + 6 叶 |
| 百合 | `lily` | 389,368 B | 6,610 | 10,816 | 1.104 | 61 | 3+3 星状大花 ×3 朵 + 6 雄蕊（花药）+ 雌蕊 + 螺旋细叶 |
| 雏菊 | `daisy` | 689,308 B | 12,816 | 19,236 | 0.391 | 52 | 7 朵白花（每朵 ~24 舌状花）+ 黄花心 + 细茎 |

- 每株另带 `*_atlas.png`（3×2 格 × 320px = 960×640 RGBA：**R=笔触水洗值，G=深色强调遮罩（脉/斑点/种子缝），B/A=255**），54–84 KB。
- 画面实测：5 种全上色都认得出是什么花——玫瑰粉瓣有内卷暗部、郁金香杯状红橙、向日葵棕盘黄瓣带种子点、百合粉星花带花药、雏菊白瓣渐变黄花心；叶脉/笔触通过图集 G/R 通道进着色器；逆光（阳光滑到 -140）向日葵变金橙透亮；拉幕 0.5 左边白模右边上色；微风下两张隔 0.9 s 的截图哈希不同（真在动）。
- 截图目录：`C:/Users/dfjq/AppData/Local/Temp/ghibli-blossom/shots/`
  - 5 种上色全景：`rose-wipe0.png` `tulip-wipe0.png` `sunflower-wipe0.png` `lily-wipe0.png` `daisy-wipe0.png`
  - 拉幕对比：`rose-wipe50.png`；特写：`sunflower-head-closeup.png`；逆光：`sunflower-backlit.png`
  - 离线正交预览（纯几何+顶点色，无贴图）：`*-preview.png`
  - 原图 artifacts：`C:\Users\dfjq\.zcode\cli\artifacts\sess_8624b02e-ed86-447b-b6dc-fde2b5440bf3\`
- 工程目录（临时，可删）：`C:/Users/dfjq/AppData/Local/Temp/ghibli-blossom/`（`scripts/` `threejs/` `demo/` `output/` `shots/` `tools/`）；demo 在 `http://127.0.0.1:8797/demo/index.html`（本地服务 8797）。

## 怎么跑

```sh
# 生成（每种花一条命令，约 1–3 s）
"D:/blender-4.5.9-windows-x64/blender.exe" -b --factory-startup --python-exit-code 1 \
  --python scripts/generate_ghibli_blossom.py -- --preset rose --seed 108 --out output/rose.glb
# 预设：rose / tulip / sunflower / lily / daisy；--seed 只抖花瓣/叶/笔触，不改骨架
# demo：起本地 HTTP 服务（file:// 打不开 ES module），开 demo/index.html
```

- 离线预览（不用浏览器）：`python -I tools/preview.py output/rose.glb shots/rose-preview.png [top_frac]`——numpy 正交栅格化三视图（正/侧/俯），看几何不要开着 three。
- 着色器：

```js
import { applyGhibliBlossom } from '../threejs/GhibliBlossomMaterial.js'
const { scene } = await new GLTFLoader().loadAsync('../output/rose.glb')
const paint = applyGhibliBlossom(scene)                 // 需要 Blossom + Foliage 两个 mesh 且 userData.blossom.style==='blossom'
paint.update(seconds, { sun, wind, wipe, clipSide })     // 每帧
paint.dispose()
```

## 管线（和树版哪里一样、哪里不同）

**一样**：Blender Python + NumPy → GLB（顶点色当 sRGB 颜料、map.colorSpace=NoColorSpace 读原始通道）、三色阶 `smoothstep` 两刀、逆光 `through` + fresnel 边光、按世界高度包络的风摆、对角拉幕 `clipSide * edge < 0 → discard`、白模侧 `raw = .54 + .22d + .14e`。

**不同（花是新写的）**：

1. **几何单元是「叶片网格」`blade()`**：沿脊线放样 `nt` 环 × `ns` 列，每环宽度 `hw = W * profile(t)`，支持杯状 `cup`、波边 `ruffle`、扭转 `twist`、脊线从 `phi0 → phi1`（度）仰角弯曲、方位 `az` 可整体旋转；给出 `tile`（图集格号）+ 两色 `col0→col1` 顶点色渐变 + UV `(b=(s+1)/2, 1-t)`。
2. **`profile(t, a, b, claw, base, serr, freq, tip)` 超椭圆轮廓**：左半 `sin(π/2·x/tc)^b`（tc=.5^(1/a)），右半 `(1-u^tip)^(1/tip)`——`tip=2` 圆顶瓣，`2.3–2.6` 尖/长瓣，`1.45–1.8` 花瓣尖，`1.5–2.6` 叶尖；`claw/base` 收窄基部（瓣爪），`serr/freq` 锯齿（叶缘用）。
3. **环距余弦加密**：`ts[i] = .5 - .5*cos(π i/nt)`——基部和尖端环密（弯得最厉害的地方需要细）。
4. **花种 builder**：`bloom_rose`（6 层外张→内卷螺旋，`r0` 递减 `h0` 递增，`phi0` 从 26° 降到 -16° 让内层往里包）、`bloom_tulip`（3+3 两轮杯）、`bloom_sunflower`（舌状花两轮 21/18 + 花盘 `dome(T_CENTER)` + 苞片 2 轮）、`bloom_lily`（3+3 星花 + 6 雄蕊 + 雌蕊）、`bloom_daisy`（每朵 24 舌状花 + 花心）；`build_*` 负责茎 `add_stem`/`tube` + 花苞/叶 + 多株丛生。
5. **图集 3×2 共 6 格**（树版 2×2）：`0/1=花瓣`（竖直水洗笔触，玫瑰带 9 条深色脉、郁金香 vgrad 246→212、向日葵 6 条深脉、百合雀斑+g30 脉、雏菊只留淡竖纹）、`2=花心`（向日葵 560 粒 Fibonacci 螺旋种子弧、雏菊黄底 + 120 点）、`3/5=叶`（26 个乱笔 + 中脉 + 5 对侧脉）、`4=素格`（茎/雄蕊/花托）。
6. **按 mesh 分 `LEAF` 宏**：`Blossom` 用花瓣三色（deep=base·(.52,.46,.66)，lite=mix(base,(1,.95,.85),.44)，tr=.95），`Foliage` 加 `defines:{LEAF:1}`（deep=base·(.46,.56,.64)+微青，lite=mix(base,(.86,.95,.58),.36)，tr=.78，深色遮罩用 `leafMark`）；`mark` 与 `leafMark` 由 GLB extras 带出（`extras.blossom = {preset, seed, style:'blossom', height, mark, leafMark}`）。
7. **风**：`height` 用株高（extras 带出），`flex = pow(clamp(y/height,0,1.4),1.55) * wind`，`A = height*.055`——整株从根往梢摆，茎自然弯。
8. **没有 alpha-test 收口**（树版叶卡才需要）：花瓣是实体网格，双面渲染 + `if(!gl_FrontFacing) n = -n` 翻法线。
9. **exposure 不烘 UV1**：片元里 `e = clamp(.60 + .24*n.y + .20*(worldP.y/height - .5), 0, 1)` 直接算（花株小，高度归一化够用）。

## 踩过的坑（改花前先看）

| 坑 | 现象 | 解法 |
|---|---|---|
| **`blade()` 的 φ 单位** | 花瓣几何炸成一地碎片/尖刺 | `phi0/phi1` 调用处传的是**度**，函数里先 `math.radians` 再用；`az/twist` 本来就是弧度 |
| **`tile_uv()` 的 v 翻转** | 花瓣上出现**叶脉网格**（人在读叶格）、叶上是花瓣水洗、花盘上是叶脉 | 图集行 `r` 是**图像数组行（0=顶）**，而 glTF/three 的 v 是**自底向上**：`v = 1 - (r + ins + b*(1-2ins))/ROWS`。修完花瓣/叶/花心才各自取对格 |
| **向日葵叶子挡花脸** | 花头前一片大绿叶 | 正交相机从 +Z 看，Blender 里 **az=270° 朝前**（three 的 z = -Blender y）；高处的叶 `az` 别落在 220–320°（改成 60/100/130 放背后） |
| **顶点着色器没声明 `height`** | 页面全空、mesh 已加载、tris 有数但画不出来 | `uniform float seconds, wind, height;` 三个都要声明（three 不报缺失提示） |
| **GLB 顶点顺序 ≠ 生成顺序** | 按顶点索引切片看环完全错 | Blender glTF 导出按“首个 loop 出现”重排顶点；看几何用 `tools/inspect_blade.py`（直接调生成器）或 `tools/preview.py` |
| **内嵌浏览器 rAF 停摆** | `evaluate` 里等 rAF 的帧率测量 32 s 超时，`state.seconds` 不涨、tris=0 | IAB 面板/窗口不可见时 rAF 被节流到 0；**不带 `reuseTab` 重新 `browsers.open(url)` 开新标签**，rAF 立刻恢复（60 fps）；测量脚本用 `Promise.race([raf, timeout])` 防卡死 |
| **`evaluate` 只收单表达式** | `SyntaxError: Unexpected token ';'` | 多语句包 `(() => { ...; return x; })()` |
| **`tab.screenshot()` 返回 Uint8Array** | `Buffer.from(shot)` 报错 `data` 类型不对 | `Buffer.from(shot.buffer, shot.byteOffset, shot.byteLength)` |
| **切换预设后立刻截图** | 新 GLB 还没加载完（tris=0） | `click` 后浏览器侧等 4–5 s 再截；`reset()` 会把 wipe 重置回 50 再改回 0 |
| **图集 0.80 阈值** | 三色阶里 `key` 用 `ink.r - .80` 做偏移 | 水洗值作得偏亮（~230–250）→ 花瓣更容易走 `lite`（浅色）；要更饱和就压 `ink.r` 或减 `lite` 混比 |

## 边界

- **每花一种骨架，没有“任意花”生成器**：5 种是 5 个 `bloom_*` + `build_*`；加新花要写新 builder（约 30–60 行）——`blade/profile` 通用，难点在花瓣排布参数（层数/倾角/半径/杯度）。
- **近看有面片感**：玫瑰特写能看到花瓣网格折面（6–8 列 × 10–12 环），正常全景没问题；拉近 2.6 倍开始明显。
- **图集只有 6 格 960×640**：笔触是共享的，同种花不同花瓣共用同一格的水洗（靠 UV 的 v 与顶点色渐变拉开差别），不能做到每瓣独有笔触。
- **没有地面阴影/落瓣/蝴蝶**；无霜/露/重力下垂；风是整株同相位摆，不逐瓣抖。
- **每株是独立场景**（demo 一次显示一种花 + 固定土盘），没有“花丛/花坛”布局器。
- 依赖 three r185（`sRGBTransferEOTF`、`#include <colorspace_fragment>`、`viewMatrix` 列向量当 V）——换版本先看这两个 chunk。
- 生成器需要 Blender（`bpy` 只用于 from_pydata 建 mesh + glTF 导出；几何数学全在 numpy/math 里，理论上可以替换成纯 glTF 写盘，未做）。

## 相关

- [[ghibli-3d-tree 吉卜力手绘树技能]]：管线来源（树冠叶卡版）。花版沿用其三色阶/逆光/风摆/拉幕的着色思路，但几何、图集、宏分支全是新写的。
- [[程序化树木四步法-PD]]：同一套“法线/三档色/整树风”的 Canvas 2D 版思路。
- 本机 ZCode 记忆：`ghibli-3d-tree-skill`（已追加花扩展段）。
