# 数字孪生 × 3D 大屏 × WebGIS 实战补课讲义（AI 指挥官版）

> **定位**：专为**借助 AI 做数字孪生、3D 可视化大屏、WebGIS 工程**的开发者编写的体系化补课手册。
> 不背 API、不啃晦涩公式，聚焦 **全局认知、底层直觉、业内黑话、选型决策、资产规范、避坑雷达与精准指挥 AI 的方法**。看完这套讲义，你就能从“瞎试 Prompt 碰运气”升级为“胸有成竹的总导演”。

---

## 阅读路线与目录

建议按顺序通读一遍建立完整地图，后续干活时把每篇末尾的**「指挥 AI 实操卡片」**当工具书随查随用：

| 篇目 | 核心主题 | 看完你将掌握 |
| :--- | :--- | :--- |
| [第一篇：全景地图与技术选型](./01_全景地图与技术选型.md) | 概念边界、四层架构、六大引擎选型、混合架构、AI 架构避坑 | 一眼选对技术栈（Three.js / Cesium / MapLibre / 高德 / ECharts / UE），开工就定好解耦架构 |
| [第二篇：Web 3D 图形学与 Three.js 核心直觉](./02_Web3D图形学与Threejs核心直觉.md) | 渲染管线、坐标系与包围盒、PBR 光影去塑料感、交互拾取、Shader 特效、FPS 性能排查 | 诊断画面黑/糊/塑料感/闪烁/卡顿，说出精准特效与优化黑话让 AI 一次写对 |
| [第三篇：WebGIS 与地理空间数据避坑指南](./03_WebGIS与地理空间数据避坑指南.md) | 坐标系与纠偏、GIS 全格式图谱、瓦片与合规红线、Cesium 核心坑、MapLibre/Loca | 彻底消灭坐标偏移几百米、模型飘天钻地、海量点位卡死和底图合规踩雷 |
| [第四篇：3D 资产与建模管线](./04_3D资产与建模管线.md) | 格式全景、建模验收规范、Draco/Meshopt/KTX2 压缩、gltf-transform、Blender 极简自救 | 看穿烂模型根因，能给建模师下专业规范，自己一行命令把 150MB 模型压到 5MB 秒开 |
| [第五篇：大屏工程化、实时联动与 AI 指挥心法](./05_大屏工程化实时联动与AI指挥心法.md) | 双层自适应架构、2D/3D 联动、WS/MQTT 高频实时流、7×24h 防显存泄漏、AI 派活四步法与验收清单 | 大屏不糊不偏、挂机不崩，掌握分阶段派活、视觉排错四件套和 12 条上线生死验收清单 |

---

## 一页纸速查：指挥 AI 最高频的 20 个业内黑话

平时和 AI 对话卡壳时，直接翻这张表，把对应的黑话放进 Prompt 里，代码质量立竿见影：

| 你想解决的问题 | 必说黑话 / 关键词 | 所属篇目 |
| :--- | :--- | :--- |
| 防止 Vue3 把 3D/GIS 引擎性能炸崩 | **纯 TS 引擎类解耦 / 严禁放进 `ref`/`reactive`（必要时 `markRaw`）** | [第 1 篇](./01_全景地图与技术选型.md) / [第 5 篇](./05_大屏工程化实时联动与AI指挥心法.md) |
| 几百个相同路灯/机柜/树不卡顿 | **`THREE.InstancedMesh`（实例化渲染）** 压低 Draw Call | [第 2 篇](./02_Web3D图形学与Threejs核心直觉.md) |
| 模型加载黑漆漆 / 像廉价塑料 | **`scene.environment`（HDR / `RoomEnvironment` IBL）+ `SRGBColorSpace` + `ACESFilmicToneMapping`** | [第 2 篇](./02_Web3D图形学与Threejs核心直觉.md) |
| 任意模型一加载就完美居中、不飞丢 | **`THREE.Box3().setFromObject()` 算包围盒归零 + 自动算相机距离** | [第 2 篇](./02_Web3D图形学与Threejs核心直觉.md) |
| 模型表面疯狂闪烁撕裂 | **Z-Fighting** → 增大相机 `near` / 缩小 `far` / `logarithmicDepthBuffer` / `polygonOffset` | [第 2 篇](./02_Web3D图形学与Threejs核心直觉.md) |
| 只要发光元素泛光，不糊掉白墙和抗锯齿 | **Selective Bloom（局部泛光）+ `samples: 4` MSAA RenderTarget + `OutputPass`** | [第 2 篇](./02_Web3D图形学与Threejs核心直觉.md) |
| 点建筑镜头丝滑飞过去且拖拽不弹飞 | **GSAP 同步插值 `camera.position` 与 `controls.target`** | [第 2 篇](./02_Web3D图形学与Threejs核心直觉.md) |
| 给某台设备变红告警但误伤了同材质的邻居 | 改色前先 **`mesh.material = mesh.material.clone()`** 克隆独立材质 | [第 4 篇](./04_3D资产与建模管线.md) |
| 高德点位放进 Cesium 整体偏几百米 | **WGS84 vs GCJ-02（火星坐标）**，用 **`gcoord`** 统一纠偏 | [第 3 篇](./03_WebGIS与地理空间数据避坑指南.md) |
| 无人机航拍实景 / 巨型 BIM 上地球 | 转 **OGC 3D Tiles（`tileset.json`）** + 沿**当地表面法线（Surface Normal）**微调高程 | [第 3 篇](./03_WebGIS与地理空间数据避坑指南.md) |
| Cesium 画一万个点/线不卡顿 | 严禁循环 `Entity`，改用 **`Primitive` / `PointPrimitiveCollection` / `BillboardCollection`** | [第 3 篇](./03_WebGIS与地理空间数据避坑指南.md) |
| Cesium 点位/建筑贴合山地不穿帮 | **`CLAMP_TO_GROUND` + `depthTestAgainstTerrain = true`** | [第 3 篇](./03_WebGIS与地理空间数据避坑指南.md) |
| 在地球表面平放一个 GLB 建筑不歪斜 | **`Cesium.Transforms.eastNorthUpToFixedFrame`（局部 ENU 坐标系）** | [第 3 篇](./03_WebGIS与地理空间数据避坑指南.md) |
| 100MB 的 GLB 压到 5MB 且不爆显存 | **`gltf-transform` + Draco/Meshopt 几何压缩 + WebP/KTX2 纹理压缩** | [第 4 篇](./04_3D资产与建模管线.md) |
| 内网离线加载 Draco/KTX2 白屏报错 | 把 `draco_decoder.wasm` / `basis_transcoder.wasm` **本地化放入 `public/` 目录** | [第 4 篇](./04_3D资产与建模管线.md) |
| 4K/超宽拼接屏 UI 自适应且 3D 不糊不偏 | **双层解耦布局**：底层 3D 原生 `100vw×100vh`，上层 UI `pointer-events: none` 穿透 | [第 5 篇](./05_大屏工程化实时联动与AI指挥心法.md) |
| 2 秒一次的 GPS 跑出 60 FPS 丝滑行车 | **缓冲区队列 + 位置 `lerp` / 姿态 `quaternion.slerp` 平滑插值** | [第 5 篇](./05_大屏工程化实时联动与AI指挥心法.md) |
| 大屏挂机两小时就 `CONTEXT_LOST` 崩溃 | 递归调用 **`geometry/material/texture.dispose()`**，盯紧 `renderer.info.memory` | [第 5 篇](./05_大屏工程化实时联动与AI指挥心法.md) |
| 视觉 Bug 没报错，AI 死活改不对 | **视觉排错四件套**：截图 + `renderer.info` 指标 + `AxesHelper/BoxHelper` + 预期 vs 实际 | [第 5 篇](./05_大屏工程化实时联动与AI指挥心法.md) |
| 汇报演示怕后端/网络抽风 | 内置 **`?mock=true` 离线高仿真 Mock 数据引擎** 兜底 | [第 5 篇](./05_大屏工程化实时联动与AI指挥心法.md) |

---

## 精选外部参考书与字典（按需查阅）

- **Three.js 现代入门**：[Discover three.js](https://discoverthreejs.com/) / [Three.js 官方手册](https://threejs.org/manual/)
- **Three.js 进阶实战**：[Three.js Journey](https://threejs-journey.com/)
- **Shader 特效入门**：[The Book of Shaders（中文）](https://thebookofshaders.com/?lan=ch) / 《Unity Shader 入门精要》（冯乐乐）
- **WebGL 底层字典**：[WebGL Fundamentals](https://webglfundamentals.org/) / 《WebGL 编程指南》
- **WebGIS 实战文档**：[CesiumJS Docs & Sandcastle](https://cesium.com/learn/cesiumjs/ref-doc/) / [MapLibre GL JS Docs](https://maplibre.org/maplibre-gl-js/docs/)
- **GLB 体检压缩神器**：[gltf.report](https://gltf.report/) / [glTF-Transform](https://gltf-transform.dev/)
