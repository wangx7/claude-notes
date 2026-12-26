# 第二篇：Web 3D 图形学与 Three.js 核心直觉 —— 听懂黑话，把“塑料感”变高级

> **本篇目标**：不背 API、不推导公式，只讲清 Web 3D 最核心的底层直觉。看完这篇，你就能一眼诊断出“为什么模型黑了 / 为什么像塑料 / 为什么点不中 / 为什么卡成 PPT”，并且能精准指挥 AI 写出炫酷又流畅的 3D 大屏场景。

---

## 目录

1. [一、拍电影类比：秒懂 3D 渲染的 6 个核心角色](#一拍电影类比秒懂-3d-渲染的-6-个核心角色)
2. [二、空间与坐标系：为什么 AI 老把模型放歪？](#二空间与坐标系为什么-ai-老把模型放歪)
3. [三、光影与材质：如何把“廉价塑料感”调出“高级质感”？](#三光影与材质如何把廉价塑料感调出高级质感)
4. [四、交互与标签：点选、高亮、飞视角、浮窗](#四交互与标签点选高亮飞视角浮窗)
5. [五、大屏高频特效原理（Shader 与后处理黑话库）](#五大屏高频特效原理shader-与后处理黑话库)
6. [六、性能排查直觉：为什么我的大屏只有 15 FPS？](#六性能排查直觉为什么我的大屏只有-15-fps)
7. [七、指挥 AI 实操卡片](#七指挥-ai-实操卡片)

---

## 一、拍电影类比：秒懂 3D 渲染的 6 个核心角色

WebGL / Three.js 看起来概念很多，其实本质上就是在浏览器里**搭一个微型片场拍电影**，每秒连拍 60 张照片贴到 `<canvas>` 上：

| 3D 术语 | 拍电影类比 | 你需要知道的核心直觉 |
| :--- | :--- | :--- |
| **Scene（场景）** | 片场摄影棚 | 一切物体、灯光、雾效的根节点（一棵树状结构） |
| **Camera（相机）** | 摄像机 | 决定“从哪看、往哪看、镜头多广”。最常用**透视相机（PerspectiveCamera，近大远小）**，工程平面图偶尔用**正交相机（OrthographicCamera，无透视变形）** |
| **Mesh（网格）** | 演员 / 道具 | **Mesh = Geometry（骨架形状） + Material（皮肤材质）**。同一个骨架和皮肤可以被复用！ |
| **Light（灯光）** | 片场灯光师 | 没光就一片漆黑（除非用不受光照影响的 `MeshBasicMaterial`） |
| **Renderer（渲染器）** | 摄影师 + 后期冲印 | 负责调用 GPU 把 Scene + Camera 拍成画面，顺带管抗锯齿、色彩空间、色调映射、阴影 |
| **Controls（控制器）** | 摇臂 / 轨道 | 监听鼠标滚轮和拖拽去移动相机（最常用 `OrbitControls` 轨道控制器） |

### 关键直觉：GPU 渲染管线到底在干嘛？（30 秒版）

你指挥 AI 写 Shader（着色器）时，总会看到两个词：**顶点着色器（Vertex Shader）** 和 **片元着色器（Fragment Shader）**。只需记住它们的分工：

```
模型的原始顶点数据（一堆 x, y, z 坐标）
        │
        ▼
┌─────────────────────────────────────────┐
│ ① 顶点着色器（Vertex Shader）            │  ← 管“形状和位置”
│    把 3D 坐标经过 MVP 矩阵算成屏幕 2D 位置 │     （波浪起伏、建筑拔地而起、风吹草动都在这做）
└────────────────────┬────────────────────┘
                     ▼ （光栅化：把三角形拆成屏幕上的一个个像素点）
┌─────────────────────────────────────────┐
│ ② 片元着色器（Fragment Shader）          │  ← 管“每个像素长什么颜色”
│    算光照、贴图采样、渐变、扫光、透明度    │     （流光线条、呼吸光圈、热力图、建筑扫描线都在这做）
└────────────────────┬────────────────────┘
                     ▼
             输出到屏幕 / 后期处理（Bloom 泛光等）
```

> **MVP 矩阵是什么？** 面试/AI 常提到的词，其实很简单：
> - **M (Model)**：物体自己在世界里放哪、转了多少、放大了几倍；
> - **V (View)**：相机在哪、朝哪看；
> - **P (Projection)**：透视投影（把 3D 空间压成 2D 屏幕图像）。

---

## 二、空间与坐标系：为什么 AI 老把模型放歪？

### 2.1 右手坐标系与轴向（极高频踩坑！）

Three.js 使用 **Y 轴朝上的右手坐标系**：
- **X 轴**：向右为正（红轴）
- **Y 轴**：**向上为正**（绿轴 —— 注意！Blender / 3ds Max / Cesium 局部坐标通常是 **Z 轴向上**！）
- **Z 轴**：指向屏幕外（朝向你）为正（蓝轴）

```
        +Y (上，绿)
         │
         │
         └──────► +X (右，红)
        /
       ▼
    +Z (朝向屏幕外，蓝)
```

> **排错神器**：只要觉得方向乱了、模型不见了，立刻让 AI 加上 `THREE.AxesHelper(100)`（红绿蓝三色坐标轴）和 `THREE.GridHelper(100, 20)`（地面网格），1 秒定位问题！

### 2.2 世界坐标 vs 局部坐标（Group 嵌套的威力）

3D 场景是**父子树结构**。假设你把一台空调（子）放到 3 楼（父）里：
- 移动 3 楼时，空调会自动跟着动（所以做“楼层抽屉抽出”动画时，一定要把整层设备放进同一个 `THREE.Group` 里！）。
- **大坑警告**：如果你需要让相机飞到某台子设备前面，或者在它头顶放一个弹窗标签，**绝不能直接读 `mesh.position`**（那是它相对于父节点的局部坐标！），必须调用 `mesh.getWorldPosition(targetVec)` 获取**世界坐标**！AI 经常在这里偷懒出错。

### 2.3 包围盒（Box3）：自动居中、自动适配视角的法宝

甲方给的模型原点经常是乱的，加载完经常“要么看不见，要么巨大无比贴你脸上”。
**万能黑话：用 `THREE.Box3().setFromObject(model)` 算包围盒！**
拿到包围盒的中心点 `center` 和尺寸 `size` 后，你可以指挥 AI 自动做到：
1. 把模型底面中心归零到 `(0, 0, 0)`；
2. 根据 `size` 自动算出最佳相机距离，让任意尺寸的模型一加载就**完美居中占满屏幕 70%**；
3. 点任意建筑时，根据该建筑的包围盒大小自动决定相机飞多近（大厂房飞远点，小传感器飞近点）。

### 2.4 欧拉角（Euler） vs 四元数（Quaternion）

- **欧拉角** `(rotation.x, rotation.y, rotation.z)`：人类看得懂（绕 X/Y/Z 轴转多少弧度，**注意是弧度不是角度**，90° = `Math.PI / 2`），但连续旋转容易产生“万向节死锁”（转着转着莫名其妙翻跟头）。
- **四元数** `(quaternion)`：人类看不懂，但数学上无比丝滑，**无人机姿态、车辆沿弯道拐弯、相机平滑朝向过渡**，让 AI 用 `quaternion.slerp()`（球面线性插值）就绝不会抽风。

### 2.5 相机视锥体与“画面闪烁穿模”（Z-Fighting）

透视相机有两个极其关键的参数：`near`（近裁剪面）和 `far`（远裁剪面）。
- **经典大坑**：AI 喜欢随手写 `new THREE.PerspectiveCamera(45, w/h, 0.001, 10000000)`。
- **后果**：`near` 太小、`far` 太大，会导致深度缓冲（Depth Buffer）精度耗尽，表现出来的现象就是**两个靠近的面疯狂闪烁撕裂（Z-Fighting）**！
- **正确指令**：告诉 AI 把 `near` 设得尽量合理（比如园区级场景设为 `1` 或 `0.5`，别设 `0.001`），或者在超大跨度场景开启 `renderer = new THREE.WebGLRenderer({ logarithmicDepthBuffer: true })`（对数深度缓冲）。

---

## 三、光影与材质：如何把“廉价塑料感”调出“高级质感”？

很多用 AI 写出来的 Three.js 场景，第一眼看就像 2005 年的廉价动画，原因几乎全在这 4 个地方：

### 3.1 PBR 材质核心三要素

现代 3D 都用 **PBR（基于物理的渲染）**，在 Three.js 里主要是 `MeshStandardMaterial` 和 `MeshPhysicalMaterial`（支持玻璃清漆、透射）。你只需懂这 5 个参数就能当“美术指导”：

| 参数 / 贴图 | 作用 | 视觉直觉 |
| :--- | :--- | :--- |
| **BaseColor / Map** | 基础颜色 | 物体本色（注意不能带死黑阴影） |
| **Metalness（金属度 0~1）** | 像不像金属 | `0` 是塑料/水泥/木头，`1` 是纯金属（**纯金属必须有环境贴图反射，否则会变纯黑！**） |
| **Roughness（粗糙度 0~1）** | 表面多光滑 | `0` 是镜面反光，`1` 是完全哑光磨砂 |
| **NormalMap（法线贴图）** | 假凹凸细节 | 不增加三角形面数，就能让墙面看起来有砖缝、金属有拉丝凹凸 |
| **AO Map（环境光遮蔽）** | 缝隙阴影 | 让墙角、门缝、设备凹槽自然变暗，**立体感暴增的秘密武器** |
| **Emissive（自发光）** | 自己发光 | 做科技感灯带、告警红光、夜景窗户点亮（配合 Bloom 泛光极佳） |

### 3.2 救命三件套：让画面质感瞬间翻倍！

如果你觉得 AI 渲染出来的模型**发黑、发灰、像塑料、过曝发白**，直接检查并指挥 AI 补齐这三样：

1. **HDR 环境贴图（IBL / `scene.environment`）**：
   - 真实世界的光来自四面八方反射，不是靠几盏干巴巴的点光源！
   - 用 `RGBELoader` 加载一张 `.hdr` 或 `.exr` 环境图，或者用 Three.js 内置的 `RoomEnvironment` + `PMREMGenerator` 生成程序化环境光，赋给 `scene.environment`（**注意**：不必赋给 `scene.background`，这样背景仍可保持深蓝科技色，但金属和玻璃立刻有了逼真高光反射！）。
2. **正确的色彩空间与色调映射（Color Management & ToneMapping）**：
   - 渲染器必须配：`renderer.outputColorSpace = THREE.SRGBColorSpace`（新版 Three.js 默认开启，老教程常写错为已废弃的 `outputEncoding`）。
   - 开启电影级色调映射：`renderer.toneMapping = THREE.ACESFilmicToneMapping`，并配合 `toneMappingExposure = 1.0~1.2`，高光不会一片死白。
3. **经典三点布光 + 半球光**：
   - 别乱加十盏灯！标准配方：**1 盏 `HemisphereLight`（天光+地反光，替代死板的 AmbientLight） + 1 盏主 `DirectionalLight`（太阳光，只让它开阴影） + 1 盏冷/暖色补光 + `scene.environment`**。

> **阴影大坑预警**：开启 `directionalLight.castShadow = true` 后发现阴影模糊锯齿或被切掉一半？
> 那是因为平行光阴影有个隐形盒子叫 **Shadow Camera（`light.shadow.camera.left/right/top/bottom`）**，默认只有 10×10 米！园区有 500 米宽时，必须指挥 AI 把阴影相机范围调大到刚好包住主建筑，并调高 `shadow.mapSize`（如 `2048×2048`），同时微调 `shadow.bias = -0.0005` 消除条纹伪影（Shadow Acne）。

---

## 四、交互与标签：点选、高亮、飞视角、浮窗

### 4.1 射线检测（Raycaster）—— 3D 里的“鼠标点击”

3D 画面本质是张 2D 图，怎么知道鼠标点中了哪栋楼？
原理叫 **Raycaster（射线投射）**：从相机穿过鼠标点击的屏幕点，往 3D 空间发射一道激光，看它先打中哪个 Mesh。

**AI 最容易在这里踩的 3 个坑**：
1. **拖拽误触发点击**：用户本来想旋转视角（按下拖动再松开），松开瞬间触发了 `click` 弹窗。
   - **解法**：让 AI 记录 `pointerdown` 和 `pointerup` 的坐标位移，小于 `5px` 才算有效点击！
2. **全场景无脑递归检测导致卡顿**：`raycaster.intersectObjects(scene.children, true)` 在 `mousemove` 里每帧检测几百万个三角形，鼠标一动就掉帧。
   - **解法**：只把**可交互对象**放进单独数组 `interactableObjects`，或者用低面数隐形碰撞盒（BoundingBox / 代理 Mesh）做拾取；`mousemove` 悬浮检测加节流。
3. **大屏缩放导致点击偏移**：外层做了 CSS `transform: scale()` 缩放后，AI 直接用 `event.clientX / window.innerWidth` 算归一化坐标（NDC），结果点歪了！
   - **解法**：必须基于 Canvas 自身的 `canvas.getBoundingClientRect()` 计算相对坐标！

### 4.2 视角飞行（Camera FlyTo）的黄金法则

让 AI 写“点击建筑，镜头飞过去”时，**90% 的新手 AI 只改 `camera.position`，忘了同步改 `controls.target`**，结果飞过去后用户一拖鼠标，视角瞬间弹飞或绕着空气旋转。
- **正确黑话**：使用 `gsap.to` 同时平滑过渡 `camera.position` 和 `controls.target`；飞行期间暂时关闭 `controls.enabled`，或监听用户的 `start` 交互事件立刻打断飞行动画（避免跟用户抢鼠标）。

### 4.3 3D 里的文字标签与信息弹窗怎么选？

| 实现方式 | 原理 | 优点 | 缺点与坑 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **CSS2DRenderer** | DOM 元素实时投影定位到 3D 坐标 | **直接写 HTML/CSS/Vue 组件**，文字超清晰、样式随便画、可点按钮 | 标签超过 100 个会明显掉帧（DOM 回流重绘）；不会被 3D 建筑遮挡 | 重点楼栋牌、告警浮窗、点击后的详情卡片（几十个以内） |
| **CSS3DRenderer** | DOM 随 3D 透视旋转缩放 | 能贴在 3D 墙面上 | 性能差、易模糊、层次遮挡难搞 | 极少数特殊展板需求 |
| **Sprite（精灵图）** | Canvas 画图生成纹理，始终面向相机 | 走 GPU 渲染，可被建筑正确遮挡，几百个也不卡 | 放大可能糊、不好做复杂按钮交互 | 大量监控摄像头图标、传感器状态图标 |
| **HTML 浮窗 + 坐标投影** | 自己调用 `vec.project(camera)` 算屏幕 `(x, y)` | 最灵活，彻底由 Vue/React 接管单个详情弹窗 | 需手写越界处理（防弹窗跑出屏幕外） | **选中某设备后的唯一详情卡片**（强烈推荐！） |

---

## 五、大屏高频特效原理（Shader 与后处理黑话库）

你不需要自己手写 GLSL 代码，但**必须记住这些特效的业内叫法**，一说词 AI 就能吐出成品：

| 甲方想要的效果 | 专业黑话 / 实现原理 | 避坑提醒 |
| :--- | :--- | :--- |
| **科技感建筑发光线框 / 夜景发亮** | **EdgesGeometry（边缘线）** + **Selective Bloom（局部辉光 / 泛光）** | 千万别直接开全屏 `UnrealBloomPass`，否则连正常白墙、文字和 UI 一起糊成一团光污染！要用**局部泛光（Layers 或 Emissive 阈值 > 1）** |
| **城市脉冲扩散光圈 / 告警波纹** | 平面 `PlaneGeometry` + 自定义 **Fragment Shader**（根据距中心距离 `length(uv - 0.5)` + `uTime` 做周期扩散环） | 开启 `transparent: true, depthWrite: false, blending: THREE.AdditiveBlending`（加法混合更有光感，且不会出现半透明黑框） |
| **数据流向飞线 / 管道液体流动** | `CatmullRomCurve3` / `QuadraticBezierCurve3` 生成 `TubeGeometry` + **UV 偏移动画（纹理 `offset.x` 递增）** 或 Shader 扫光 | 管道流动用一张带箭头的透明贴图设 `RepeatWrapping` 改 `texture.offset` 最简单省性能 |
| **电子围栏 / 光墙** | 根据多边形底边生成垂直墙面 `BufferGeometry` + 渐变透明度 Shader + 顶部流光条 | 注意设置 `side: THREE.DoubleSide`（双面渲染），否则从背面看围栏消失了 |
| **建筑生长 / 扫描线 / 科技线框渐变** | **onBeforeCompile** 注入自定义 Shader，根据片元世界高度 `vWorldPosition.y` 与 `uTime` 混合发光带 | `onBeforeCompile` 既能保留原有 PBR 光照，又能叠加上下扫描光带，极其优雅 |
| **建筑半透明透视（X 光模式）** | 切换材质为 **Fresnel（菲涅尔效应）Shader** —— 边缘高亮、中间半透明 | 比直接改 `opacity: 0.3` 高级十倍，且不会像普通透明一样内部面乱穿插 |
| **选中设备边缘发光轮廓** | **OutlinePass（后处理描边）** 或复制略微放大的背面法线膨胀外框 | 大场景用 `OutlinePass` 记得配合 `EffectComposer` 处理抗锯齿（MSAA/FXAA），否则开了后处理画面瞬间变锯齿！ |

> **极高频大坑：为什么一开后处理（Bloom/Outline），画面就全是狗牙锯齿？**
> 因为原生的 `antialias: true` 在使用 `EffectComposer` 渲染到离屏 `RenderTarget` 时默认不生效！
> **一句黑话解决**：告诉 AI“使用 WebGL2 多重采样 `RenderTarget`（`samples: 4`）或追加 `SMAAPass` 抗锯齿，并在后处理管线末尾加上 `OutputPass` 修复颜色发暗问题！”

---

## 六、性能排查直觉：为什么我的大屏只有 15 FPS？

先让 AI 接入 `stats.js`（左上角 FPS 监控）和打印 `renderer.info`，**只盯住这 4 个数字，就能定位 90% 的卡顿**：

```js
// 让 AI 在调试面板实时展示这四个核心指标：
console.log({
  drawCalls: renderer.info.render.calls,      // 绘制调用次数（核心杀手！）
  triangles: renderer.info.render.triangles,  // 当前画面三角形总数
  geometries: renderer.info.memory.geometries,// 显存里的几何体数量（只增不减 = 内存泄漏！）
  textures: renderer.info.memory.textures,    // 显存里的贴图数量（只增不减 = 显存爆炸！）
});
```

### 性能红线与精准优化指令

| 指标 | 安全经验值（大屏流畅标准） | 超标时的现象 | 你该给 AI 下的优化指令 |
| :--- | :--- | :--- | :--- |
| **Draw Calls**（最致命！） | `< 100`（极致），`< 300`（流畅），`> 1000` 必卡 | 顶点数明明不多，但 CPU 占满、帧率极低 | 1. 相同模型（如 500 盏路灯、2000 棵树、300 个机柜）改用 **`THREE.InstancedMesh`（实例化渲染）**，把 500 次 Draw Call 压成 **1 次**！<br>2. 静态且同材质的碎模型用 **`BufferGeometryUtils.mergeGeometries()`** 合并 |
| **Triangles（三角面数）** | 核显大屏建议 `< 50万~100万`，独显 `< 200万~300万` | GPU 满载、风扇狂转、旋转卡顿 | 1. 找建模师减面或用 Blender `Decimate`；<br>2. 大场景启用 **LOD（`THREE.LOD`，远看低模、近看高模）**；<br>3. 开启视锥剔除（默认开启） |
| **分辨率与像素比（DPR）** | `Math.min(window.devicePixelRatio, 2)` | 4K/Mac 视网膜屏上全屏卡顿 | 限制 `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5))` 或 `2`；超宽拼接屏（如 7680×2160）甚至要降到 `1` |
| **每帧 `requestAnimationFrame` 逻辑** | 渲染循环里零垃圾对象创建 | 画面周期性“一顿一顿”卡（GC 抖动） | **禁止**在 `animate()` 里 `new THREE.Vector3()` 或做重计算/遍历整个场景；向量提前在外部复用 |
| **实时阴影** | 静态建筑别每帧重算阴影 | 阴影一开帧率腰斩 | 静态场景设 `renderer.shadowMap.autoUpdate = false`，加载完只渲染一帧阴影，或者干脆让建模师**把阴影烘焙（Bake）到贴图里**！ |

---

## 七、指挥 AI 实操卡片

### 7.1 画面“诊疗”黑话对照表（看到现象 → 直接发指令）

| 你看到的画面问题 | 真实原因（大概率） | 直接复制给 AI 的排查指令 |
| :--- | :--- | :--- |
| **模型加载一片漆黑** | 金属度高但没有环境贴图，或没加灯光 | “请检查材质 metalness，并给 `scene.environment` 添加 `RoomEnvironment`（通过 `PMREMGenerator`）作为 IBL 环境光，同时确认 `SRGBColorSpace` 与 `ACESFilmicToneMapping`。” |
| **模型加载完看不见** | 原点太偏、模型太大（毫米当米）或太小 | “用 `THREE.Box3().setFromObject(model)` 打印模型尺寸和中心点，将其底面中心归一化到 `(0,0,0)`，并根据包围盒半径自动调整相机位置与 `near/far`。” |
| **面与面疯狂闪烁撕裂** | Z-Fighting（深度缓冲精度不足或双面重叠） | “检查并增大相机 `near`、缩小 `far`，必要时开启 `logarithmicDepthBuffer: true`；对贴地光圈等叠加面开启 `polygonOffset` 或抬高 0.05 单位。” |
| **一开泛光/描边全屏变锯齿发灰** | `EffectComposer` 丢失抗锯齿与色彩输出 | “给 `EffectComposer` 使用带 `samples: 4` 的 WebGLRenderTarget（或加 `SMAAPass`），并在管线末尾补充 `OutputPass`，将 Bloom 改为 Selective Bloom 仅作用于发光层。” |
| **相同物体放几百个就卡顿** | 每个物体独立 Mesh 导致 Draw Call 爆炸 | “将重复出现的设备/路灯/树木改造为 `THREE.InstancedMesh` 实现，并通过 `instanceId` 支持 Raycaster 单独拾取与 `setColorAt` 变色告警。” |
| **点建筑飞过去后一拖鼠标就乱飞** | 只更新了相机位置，没同步控制器目标点 | “使用 GSAP 同时插值 `camera.position` 和 `controls.target`，并在用户操作 `OrbitControls` 的 `start` 事件时中止补间动画。” |

### 7.2 3D 模块验收自检清单

- [ ] 调试模式下能否实时看到 FPS、Draw Calls、Triangles、Geometries、Textures？
- [ ] 模型原点是否已规范对齐，相机旋转中心是否落在场景合理位置？
- [ ] 是否配置了环境贴图 + `ACESFilmicToneMapping`，拒绝死黑和过曝？
- [ ] 鼠标旋转拖拽结束后是否不会误触发点击弹窗？
- [ ] 重复设备（> 20 个相同模型）是否使用了 `InstancedMesh`？
- [ ] `animate()` 渲染循环里有没有反复 `new` 对象或每帧触发 Vue/React 响应式更新？
