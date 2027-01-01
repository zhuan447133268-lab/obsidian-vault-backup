---
date: 2026-12-31
source: GitHub fanhhh1103/ghibli-3d-tree-skill（MIT，2026-12-22 建，1★）
url: https://github.com/fanhhh1103/ghibli-3d-tree-skill
type: 技能卡
tags: [程序化生成, 树木, threejs, blender, 手绘感, 球冠法线, 三色阶, 逆光, 风摆, MIT]
---

# ghibli-3d-tree：Blender 生成 + Three.js 着色的吉卜力手绘感树

## 一句话定义

一套脚本三种树（橡树 oak / 樱花 sakura / 秋枫 maple）：**Blender Python + NumPy 确定性生成 GLB**（自带笔触图集、顶点色、两组 UV、球冠法线），**配一个 Three.js 着色器模块**做三色阶、逆光透亮、风摆和对角拉幕白模对比。MIT。用户原话：「这个树的效果不错，很好，以后我要用代码画树的时候，可以参考这个效果。」（2026-12-31）

## 实测结论（2026-12-31，本机 Blender 4.5.9 + 应用内浏览器）

| 树种 | 预设 | GLB | 叶卡数 | 生成耗时 | 三色 `tones` |
|---|---|---|---|---|---|
| 橡树 | `oak` | 1.51 MB | 5,783 | 4.5 s | `#0b4858` `#32ad68` `#cdf766` |
| 樱花 | `sakura` | 1.71 MB | 6,804 | ~4.5 s | `#a34f85` `#ffadbf` `#fff6de` |
| 秋枫 | `maple` | 1.69 MB | 6,668 | ~4.5 s | `#72213b` `#e64624` `#ffca47` |

- README 写「Blender 5.1+」，**本机 4.5.9 直接跑通**：脚本用到的 API（`Mesh.corner_normals`、`normals_split_custom_set`、`Material.surface_render_method`/`blend_method`/`alpha_threshold`、DATA_TRANSFER `CUSTOM_NORMAL` + `POLYINTERP_NEAREST`、`create_icosphere(radius=)`、glTF `export_vertex_color='ACTIVE'`、后台模式 `bpy.context.window`）在 4.5.9 全部存在。
- **逐字节可复现成立**：同参数重跑 oak，`oak.glb` 与 `oak_sprays.png` 的 SHA-256 与首跑完全一致。每棵另带 `*_sprays.png`（76–112 KB）。
- 内嵌浏览器 1280×720：rAF **61 帧/秒**；转视角、滚轮缩放、切树种、拉幕都顺。
- **画面**：三棵全上色都好看——叶冠蓬松、明暗成块、三色阶干净（橡树 深青绿→中绿→亮黄绿；樱花 紫红→粉→米白；枫 酒红→橙红→金黄）；转 ~110° 仍有体积；逆光外圈发亮；拉幕能看出上色前是纯白方片。近看（3–4 倍）是笔触斑块，正常距离没问题。
- 截图（9 张）：`C:/Users/dfjq/AppData/Local/Temp/ghibli-run/shots/`（`oak-painted.png` `oak-default.png` `sakura-painted.png` `maple-painted.png` `maple-orbit.png` `maple-backlit.png` `maple-backlit-painted.png` `maple-closeup.png` `maple-closeup-painted.png`）；原件在 `C:\Users\dfjq\.zcode\cli\artifacts\sess_8624b02e-ed86-447b-b6dc-fde2b5440bf3\`。
- 实测目录（Blender 4.5.9 生成的 GLB + 能跑的 demo）：`C:/Users/dfjq/AppData/Local/Temp/ghibli-run/`（临时，可删）。
- **仓库本身没有任何预览图 / 视频 / GLB**：6 个文件 —— `README.md`、`SKILL.md`、`LICENSE`、`demo/index.html`、`scripts/generate_ghibli_tree.py`、`threejs/GhibliTreeMaterial.js`。想看图只能自己生成。

## 怎么跑

```sh
blender.exe -b --factory-startup --python-exit-code 1 \
  --python scripts/generate_ghibli_tree.py -- \
  --preset oak --seed 108 --out output/oak.glb
```

| 参数 | 说明 |
|---|---|
| `--preset` | `oak` 高冠大橡树 / `sakura` 粉白樱 / `maple` 金红枫 |
| `--seed` | 只抖叶团/笔触/根须/叶卡，不改骨架 |
| `--style` | `ghibli`（默认）/ `plastic`（同树形平面小叶对照组） |
| `--out` | 必填 `.glb`；同名覆盖；旁边自动写 `*_sprays.png` |

- demo：生成 `output/*.glb` 后起本地 HTTP，开 `demo/index.html`（three@0.185.1 jsdelivr importmap、正交相机、360° 轨道、拉幕/阳光/微风/回正）。
- Blender MCP 路径：`runpy.run_path(...)["build"](seed=108, preset="sakura", out=...)`。

## Three.js 接口

```js
import { applyGhibliTree } from './threejs/GhibliTreeMaterial.js'
const { scene: tree } = await new GLTFLoader().loadAsync('./output/oak.glb')
const paint = applyGhibliTree(tree, { sun, wind: 1, wipe: 0 })
paint.update(seconds, { sun, wind, wipe })   // 每帧
paint.dispose()
```

- `sun` = 树→太阳 世界向量；`wipe` 0 全上色 / 1 全白卡 / 0.5 斜线对照；`wind` 幅度（0 静止）。
- 硬前提：`Leaves` 有 `material.map`、`geometry.hasAttribute('uv1')`、`userData.tree.style === 'ghibli'`，否则抛 `Expected a painted GLB ...`。
- `Leaves.customDepthMaterial` = `MeshDepthMaterial({ map, alphaTest: 0.44, depthPacking: RGBADepthPacking, side: DoubleSide })`。
- three 钉死 r185（`sRGBTransferEOTF`、`#include <colorspace_fragment>`、`isOrthographic`）；换新版本 `colorspace_fragment` 等 chunk 可能变。

## 效果配方（要抄的十件事）

### 1. 结构：树冠 = 椭球叶团 + 抖动 Fibonacci 叶卡
- `SHAPES` 手写骨架：树干 9–11 点折线 + 6–7 条主枝 + 叶团椭球（橡 33 / 樱 29 / 枫 28 个 `(cx,cy,cz,rx,ry,rz)`）；每叶团再 `unit(rng)*r*.87` 抖 2 个子团 → 约 90 个椭球。
- 叶卡分布：每叶团用**抖动 Fibonacci 球面采样**（`i` 均匀 + `rng` 抖动），按椭球投影面积 `r.x*r.y + r.z*(r.x+r.y)` 权重分数量；被大邻居遮住的卡剔除（`occ > .24` 跳过）。预算 11,300 张 → 剔除后 5.8k–6.8k 张。
- 叶卡尺寸 0.335–0.588 m（× `0.61 + 0.39*min(1.26, r.x)`），朝向 = 径向（`z*.59`）+ 噪声 ±0.57，每 4 张换一组切向 `(-d.y, d.x, .41*d.z)`。
- 总面数硬顶 30,000：`budget = (30000 - 树干三角数)//2`（每卡 2 三角）。

### 2. 球冠法线（最值钱的一步）
- 每叶团建 icosphere(subdiv 3) 代理面，平移到 `(j%10*7, j//10*7, 0)` 防相邻叶团串味；`DATA_TRANSFER`（`use_loop_data` + `CUSTOM_NORMAL` + `POLYINTERP_NEAREST` + `REPLACE`）→ apply → `normals_split_custom_set` 回写。
- 导出后 `finalize_glb` 按位置把 float32 法线**直接写回 GLB 二进制**（注释：Blender 5.1 会把法线四舍五入到 4 位小数）。
- 这就是「球冠法线」：叶卡是平面，但受光按椭球体积算 → 亮面连成块、不碎。与 [[程序化树木四步法-PD]] 的「叶簇 0.59 + 树冠 0.41」同一原理，这里是几何代理自动求。

### 3. 曝光预烘焙进 UV1（`Light` 层）
`e = clamp(.58 + 1.01*(p.z/height - .62) - .76*max(0, occ + .30) + rand±.11, .04, 1)`
- 顶亮底暗、被邻团遮的暗；存成第二套 UV 的 `(e, 1-tone)`。

### 4. 三色阶（GLSL）
- `key = .72*dot(n,sun) + .54*e - .31 + .34*(ink.r - .85) + .085*warmth`（`warmth = brush.y - .5`）
- `c = mix(shade, middle, smoothstep(-.105, .34, key))` → `mix(c, light, smoothstep(.415, .80, key))`
- `shade = shadowTone*(.75 + .39e + .13d) + middleTone*(bounce*.52)`；三色从 `Leaves.userData.tree.tones`。
- 双面叶**不翻法线**（`n = normalize(worldN)`）。

### 5. 逆光透射 + 边光
- `fresnel = pow(1 - |dot(n,V)|, 2.6)`；`back = max(0, -dot(sun,V))`
- `through = back*fresnel*(.33 + .67e)*smoothstep(-.69, .24, d)`；`c += sunTone*(.18*fresnel*smoothstep(0,.67,key) + .72*through)`；`c += middleTone*.13*back*(1-fresnel)`
- 正交相机 `V` 取 view 矩阵第三行，透视时 `normalize(cameraPosition - worldP)`。

### 6. 侧视 alpha 收口
- `facing = |dot(face, V)|`；`threshold = .44 + .57*(1 - smoothstep(.128, .39, facing))`；`ink.a < threshold → discard`（侧看叶卡收细，不留纸片边）。
- `face = normalize(cross(dFdx(worldP), dFdy(worldP)))` 几何法线只给白模侧和收口用。

### 7. 笔触图集（640×640 RGBA，4 格）
- numpy + zlib **手写 PNG**（无 PIL）：每格 320²，11–14 组笔触 × 11 个 dab + 41 个散点；橡=乱笔、樱=五瓣（5 个 dab 绕角）、枫=五裂（5 个 offset）；近白颜料（wash 219–255）→ 颜色全交给着色器。
- 采样：卡随机取 4 格之一；`st = uv`，`brush = uv1`（exposure, 1-tone）。

### 8. 树皮 + 草
- 主干 26 边放样（Catmull-Rom 采样 4 步/段）、肋纹 `1 + .088*sin(5t+φ) + .043*sin(9t - .24j)`；9 条根须 + 76 簇三角草（并入 `Boughs` 同一 mesh）；顶点色含苔藓（低处 `moss` 混绿）。
- 片元：`fleck = sin(12x+4y-5z)*sin(10y+8z)` → `shafts`；`c *= 1 - .15*high`（`worldP.y` 1.5→4.45 压暗）。

### 9. 风
- `flex = smoothstep(1.8, 8.1, p.y) * wind`
- `gust = sin(t*1.33 - x*.72 + z*.34)`，`detail = sin(t*2.12 + x*1.77 + y*1.39 + z)`
- `p.x += (.052*gust + .019*detail)*flex`；`p.y += .023*flex*sin(t*1.71 + z + x*.81)`；`p.z += .018*flex*detail` —— 整冠同相位慢摆，不逐叶抖；树干仅 `pigment.g > pigment.r*1.2`（苔藓）才微摆。

### 10. 对角拉幕
- `edge = screen.x + .315*(screen.y - .5) - mix(-.16, 1.16, wipe)`（屏幕坐标 `proj.xy/proj.w*.5 + .5`）；`clipSide*edge < 0 → discard`。
- 白模侧：`raw = .48 + .18e + .28*dot(face,sun) + .04*brush.y`，`c = vec3(.98)*raw`。

## 边界（拿它干活前要知道）

- **只有 3 种固定树形**：骨架写死在 `SHAPES`（手写坐标数组），`--seed` 只抖叶团/笔触/根须/叶卡；换树种/幼树/松柏/弯曲形 = 手改坐标数组或另写 preset。
- **近看是笔触斑块**（3–4 倍拉近：图集只有 4 格 640²，无叶片轮廓）；树干是光滑放样，偏素。
- **吉卜力感活在 `GhibliTreeMaterial.js`**（three r185 ShaderMaterial）；普通 GLB 查看器 ≈ 顶点色 PBR；Blender 里只是 Eevee 近似材质（`preview_materials`）。
- **无地面阴影**（demo 地面是纯平绿圆盘，片元不接场景 shadow map）；无落叶飘落/角色/音效（SKILL 明说由宿主提供）。
- **主角树级别**：约 3 万面/棵 + 5.8k–6.8k 张 alpha-test 卡 + discard，无 LOD；几棵当主景 OK，成片树林不合适。
- 仓库 1★、2026-12-22 建、零预览图、无社区验证；以上结论均来自本机 2026-12-31 实测。
- demo 必须走本地 HTTP（`file://` 加载不了 ES module）。

## 自己实现时抄什么（不依赖 Blender 的三件事）

1. **椭球法线**：每张叶卡用所属叶团椭球的解析法线（球心→卡所在点归一化即可近似），不用 DATA_TRANSFER 也能算。
2. **exposure 烘进顶点属性**（高度 + 遮挡），着色器里三色阶 `smoothstep` 两刀。
3. **逆光 `through` 项 + fresnel**（`pow(1 - |n·V|, 2.6)`）。
4. **风**：按高度 `smoothstep` 包络 + 两频正弦，别逐叶加随机相位（同 [[程序化树木四步法-PD]] 的纪律）。
5. **叶卡朝向**：径向为主 + 小噪声，每 4 张切向一组；侧视时抬高 alpha 阈值收口。

## 相关

- [[ghibli-3d-blossom 程序化手绘花]]：2026-12-31 用同一套管线**从头画单株花**（玫瑰/郁金香/向日葵/百合/雏菊）的衍生成品卡；花不是树冠叶卡换的，是花瓣/花蕊/茎/叶实体网格 + 3×2 图集。
- [[程序化树木四步法-PD]]：同一套思路的 Canvas 2D 版（0.59/0.41 法线混合、三档叶色、整树风）；本卡片是「Blender 生成 GLB + Three.js 着色器」的成品版。
- 本机 ZCode 记忆：`ghibli-3d-tree-skill`。

## 出处

- 仓库：<https://github.com/fanhhh1103/ghibli-3d-tree-skill>（MIT；`scripts/generate_ghibli_tree.py` 约 590 行、`threejs/GhibliTreeMaterial.js` 约 190 行；用户说的 `fanhhh1103/ghibli-3d-tree` 是 404，真名带 `-skill` 后缀）
- 本机实测产物：`C:/Users/dfjq/AppData/Local/Temp/ghibli-run/`（`scripts/` `threejs/` `demo/` `output/` `shots/`）
