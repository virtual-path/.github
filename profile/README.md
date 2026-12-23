<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Virtual-Path/.github/main/profile/assets/hero-dark.png">
    <img src="https://raw.githubusercontent.com/Virtual-Path/.github/main/profile/assets/hero-light.png" alt="Virtual Path — Machine Vision · Real-time 3D · Manufacturing Execution" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#english"><b>English</b></a> &nbsp;·&nbsp; <a href="#简体中文"><b>简体中文</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PRODUCTS-3-34373D?style=flat-square&labelColor=0A0B0D" alt="3 open-source products">
  <img src="https://img.shields.io/badge/STACK-Machine_Vision_%C2%B7_3D_%C2%B7_MES-34373D?style=flat-square&labelColor=0A0B0D" alt="Machine vision, 3D and MES">
  <img src="https://img.shields.io/badge/UI-English_%C2%B7_Chinese-6E6E70?style=flat-square&labelColor=0A0B0D" alt="English and Simplified Chinese">
  <img src="https://img.shields.io/badge/LICENSE-MIT_%C2%B7_GPL--3.0-8D9198?style=flat-square&labelColor=0A0B0D" alt="MIT and GPL-3.0">
</p>

---

## English

**Virtual Path** builds open-source software at the intersection of **machine vision**, **real-time 3D** and **manufacturing execution**. Three focused products share one engineering language — deterministic geometry, dark-first industrial interfaces and a fully bilingual experience in English and 简体中文.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Virtual-Path/.github/main/profile/assets/loop-dark.png">
    <img src="https://raw.githubusercontent.com/Virtual-Path/.github/main/profile/assets/loop-light.png" alt="The Virtual Path loop: Virtual Path Core → Virtual Path Vision → Virtual Path MES" width="100%">
  </picture>
  <br/>
  <sub><b>Simulate → Inspect → Orchestrate.</b> Core creates synthetic factory scenes and RGB-D datasets; Vision turns them into inspection decisions; MES orchestrates work orders, quality and the 3D digital twin on the shop floor.</sub>
</p>

### The suite

#### 01 · [Virtual Path Core](https://github.com/Virtual-Path/virtual-path-core)

**3D industrial scene studio &amp; virtual camera** — generate detailed factory scenes, edit them in real time, and export depth, RGB, camera intrinsics and labelled vision datasets.

**40** scene objects · **6** procedural scene types · **26k+** triangles · **3** live camera outputs

<p>
  <a href="https://github.com/Virtual-Path/virtual-path-core/releases/latest"><img src="https://img.shields.io/github/v/release/Virtual-Path/virtual-path-core?style=flat-square&label=release&labelColor=0A0B0D&color=34373D" alt="Latest release"></a>
  <a href="https://github.com/Virtual-Path/virtual-path-core"><img src="https://img.shields.io/github/stars/Virtual-Path/virtual-path-core?style=flat-square&label=stars&labelColor=0A0B0D&color=6E6E70" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/license/Virtual-Path/virtual-path-core?style=flat-square&label=license&labelColor=0A0B0D&color=8D9198" alt="MIT license">
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/Avalonia-8B5CF6?style=flat-square" alt="Avalonia">
  <img src="https://img.shields.io/badge/OpenGL_ES_3.0-5586A4?style=flat-square&logo=opengl&logoColor=white" alt="OpenGL ES 3.0">
  <img src="https://img.shields.io/badge/Windows_%C2%B7_Linux_%C2%B7_macOS-34373D?style=flat-square" alt="Windows, Linux and macOS">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Virtual-Path/virtual-path-core/master/docs/screenshots/editor-dark.jpg">
    <img src="https://raw.githubusercontent.com/Virtual-Path/virtual-path-core/master/docs/screenshots/editor-light.jpg" alt="Virtual Path Core 3D editor" width="100%">
  </picture>
  <br/>
  <sub>PBR viewport, procedural Inspection Line and scene graph — Windows, Linux and macOS.</sub>
</p>

- **Procedural industrial scenes** — six scene types and a 40-object Inspection Line with PBR lighting, PCF shadows, post-processing and procedural surface detail on OpenGL ES 3.0.
- **Virtual camera** — MJPEG RGB, 16-bit depth and camera intrinsics through CameraBridge, ready to feed live synthetic frames into vision pipelines.
- **Vision datasets** — export depth, RGB, instances, manifest and `pointcloud.ply`; import and export glTF; persist projects as `.vpproj`.
- **Complete editing workflow** — timeline keyframes, node graph, interactive gizmos, undo / redo, accessibility support and an instant English / 中文 interface.

<p><b>Stack</b> &nbsp; C# · .NET 8 · Avalonia · OpenGL ES 3.0 &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/Virtual-Path/virtual-path-core">Repository</a> · <a href="https://github.com/Virtual-Path/virtual-path-core/releases/latest">Download</a> · <a href="https://github.com/Virtual-Path/virtual-path-core/tree/master/docs">Documentation</a></p>

---

#### 02 · [Virtual Path Vision](https://github.com/Virtual-Path/virtual-path-vision)

**Agentic surface inspection, 3D vision &amp; PLC control** — a Windows workbench built with WPF and OpenCV 5 that inspects surfaces, reconstructs 3D point clouds and closes the loop with PLCs, MES and multi-cloud services.

**12** processing modes · **3D** point clouds + surface matching · **427** regression tests · **PLC / OPC UA / MQTT**

<p>
  <a href="https://github.com/Virtual-Path/virtual-path-vision/releases/latest"><img src="https://img.shields.io/github/v/release/Virtual-Path/virtual-path-vision?style=flat-square&label=release&labelColor=0A0B0D&color=34373D" alt="Latest release"></a>
  <a href="https://github.com/Virtual-Path/virtual-path-vision"><img src="https://img.shields.io/github/stars/Virtual-Path/virtual-path-vision?style=flat-square&label=stars&labelColor=0A0B0D&color=6E6E70" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/license/Virtual-Path/virtual-path-vision?style=flat-square&label=license&labelColor=0A0B0D&color=8D9198" alt="GPL-3.0 license">
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/OpenCV_5-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV 5">
  <img src="https://img.shields.io/badge/WPF-68217A?style=flat-square" alt="WPF">
  <img src="https://img.shields.io/badge/Windows_10%2F11-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/PLC_S7_%C2%B7_Modbus_%C2%B7_OPC_UA-34373D?style=flat-square" alt="PLC, Modbus and OPC UA">
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/Virtual-Path/virtual-path-vision/master/docs/images/16_3d_vision.png"><img src="https://raw.githubusercontent.com/Virtual-Path/virtual-path-vision/master/docs/images/16_3d_vision.png" alt="Virtual Path Vision 3D Vision workspace" width="100%"></a>
  <br/>
  <sub>3D Vision — depth-to-point-cloud, ROI filters, RANSAC plane fitting, ICP registration, meshing and 3D surface matching.</sub>
</p>

- **Inspection &amp; agentic loop** — 12 processing modes, QR / barcode, template and feature matching, color-aware shape detection and face detection; two-scale scratch, spot and stain inspection with an agent that re-inspects uncertain parts and records every tool call in JSONL.
- **3D vision** — interactive point-cloud viewer, ROI box / sphere / pose extraction, depth filters, clustering, RANSAC plane fitting, PCA coarse alignment, point-to-point / point-to-plane ICP, meshing and multi-template 3D surface matching.
- **PLC &amp; industrial integration** — protocol-neutral recipe and alarm layer with an in-memory simulator, S7.NetPlus and Modbus RTU adapters; Modbus TCP, OPC UA, MQTT 3.1.1 / Sparkplug B, REST / OpenAPI / SSE, webhooks and an MES gateway.
- **Cloud-ready evidence flow** — S3-compatible and Azure Blob storage, alert push to DingTalk, WeCom, Feishu / Lark, Slack and Microsoft Teams, plus cloud inference through KServe v2, Triton or OVMS.

<p><b>Stack</b> &nbsp; C# · .NET 8 · WPF · OpenCV 5 / OpenCvSharp &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/Virtual-Path/virtual-path-vision">Repository</a> · <a href="https://github.com/Virtual-Path/virtual-path-vision/releases/latest">Download</a> · <a href="https://github.com/Virtual-Path/virtual-path-vision/tree/master/docs">Documentation</a></p>

---

#### 03 · [Virtual Path MES](https://github.com/Virtual-Path/virtual-path-mes)

**Open-source, cloud-native Manufacturing Execution System for discrete manufacturing** — an event-driven microservice platform with a real-time 3D digital twin and an LLM-powered AI Agent, fully bilingual in English and 简体中文.

**2,000+** concurrent devices · **10,000+** msg/s · **6** Java microservices · **10** core modules · **1,700+** i18n keys

<p>
  <a href="https://github.com/Virtual-Path/virtual-path-mes/releases/latest"><img src="https://img.shields.io/github/v/release/Virtual-Path/virtual-path-mes?style=flat-square&label=release&labelColor=0A0B0D&color=34373D" alt="Latest release"></a>
  <a href="https://github.com/Virtual-Path/virtual-path-mes"><img src="https://img.shields.io/github/stars/Virtual-Path/virtual-path-mes?style=flat-square&label=stars&labelColor=0A0B0D&color=6E6E70" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/license/Virtual-Path/virtual-path-mes?style=flat-square&label=license&labelColor=0A0B0D&color=8D9198" alt="MIT license">
  <img src="https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17">
  <img src="https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Cloud">
  <img src="https://img.shields.io/badge/Vue_3-42B883?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3">
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/Virtual-Path/virtual-path-mes/master/docs/screenshots/dashboard.jpg"><img src="https://raw.githubusercontent.com/Virtual-Path/virtual-path-mes/master/docs/screenshots/dashboard.jpg" alt="Virtual Path MES dashboard" width="100%"></a>
  <br/>
  <sub>Dashboard — live KPI cards, AI production insights, 3D factory overview and real-time device status.</sub>
</p>

- **End-to-end manufacturing operations** — work orders and report approval, APS planning board, process routing, quality management (IPQC / FQC / OQC, traceability, SPC with Western Electric rules), inventory center, BOM / material management and shift calendar.
- **Shop-floor IoT &amp; 3D digital twin** — MQTT / EMQX and a .NET 8 device gateway (Modbus TCP, OPC UA, SECS-GEM) streaming into Kafka, InfluxDB time-series, WebSocket push and a Three.js 3D digital factory.
- **AI production assistant** — FastAPI with LightGBM / XGBoost prediction, an LLM Agent with tool calling, RAG device-manual search, page-aware assistants and confirmation tokens for write actions.
- **Enterprise-ready platform** — JWT authentication with Redis token blacklist, menu and button-level RBAC, gateway rate limiting, per-user system settings, and full English / 中文 switching across 17 business modules.

<p><b>Stack</b> &nbsp; Java 17 · Spring Cloud · Vue 3 · Three.js · FastAPI · .NET 8 &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/Virtual-Path/virtual-path-mes">Repository</a> · <a href="https://virtual-path.github.io/virtual-path-mes/">Live Demo</a> · <a href="https://github.com/Virtual-Path/virtual-path-mes/releases/latest">Download</a> · <a href="https://github.com/Virtual-Path/virtual-path-mes/tree/master/docs">Documentation</a></p>

---

### One foundation

| | Core | Vision | MES |
| --- | --- | --- | --- |
| **Role** | Simulate | Inspect | Orchestrate |
| **Runtime** | C# · .NET 8 · Avalonia · OpenGL ES 3.0 | C# · .NET 8 · WPF · OpenCV 5 | Java 17 · Spring Cloud · Vue 3 · FastAPI · .NET 8 |
| **Platforms** | Windows · Linux · macOS | Windows 10 / 11 | Docker · modern browsers |
| **License** | MIT | GPL-3.0 | MIT |
| **Docs** | [docs/](https://github.com/Virtual-Path/virtual-path-core/tree/master/docs) | [docs/](https://github.com/Virtual-Path/virtual-path-vision/tree/master/docs) | [docs/](https://github.com/Virtual-Path/virtual-path-mes/tree/master/docs) |

- **Open by default** — every project is public, with its roadmap, issues and documentation next to the code.
- **Bilingual by design** — English and Simplified Chinese are first-class UI languages in the whole suite.
- **Built for industry** — deterministic geometry, real PLC and IIoT protocols, and offline / on-prem friendly workflows.
- **One visual family** — the faceted V-CREST mark, ink-and-paper palettes and method-sheet layouts connect every product.

### Get involved

Found a bug, have an idea, or want to contribute a renderer, vision mode, protocol adapter or MES module? Open an issue or pull request in the relevant repository — architecture notes, roadmaps and developer guides live in each project’s `docs/` folder.

---

## 简体中文

**Virtual Path（虚拟路径）** 专注于**机器视觉**、**实时 3D** 与**制造执行系统**的交叉领域，以开源方式构建工业软件。三个产品共享同一套工程语言：确定性几何、深色优先的工业界面，以及完整的英文 / 简体中文双语体验。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Virtual-Path/.github/main/profile/assets/loop-dark.png">
    <img src="https://raw.githubusercontent.com/Virtual-Path/.github/main/profile/assets/loop-light.png" alt="Virtual Path 闭环：Virtual Path Core → Virtual Path Vision → Virtual Path MES" width="100%">
  </picture>
  <br/>
  <sub><b>模拟 → 检测 → 执行。</b>Core 生成合成工厂场景与 RGB-D 数据集；Vision 把数据变成检测结论；MES 在车间编排工单、质量与 3D 数字孪生。</sub>
</p>

### 产品套件

#### 01 · [Virtual Path Core](https://github.com/Virtual-Path/virtual-path-core)

**3D 工业场景工作室与虚拟相机** — 生成精细工厂场景、实时编辑，并输出深度图、RGB、相机内参与带标注的视觉数据集。

**40** 个场景对象 · **6** 类程序化场景 · **26k+** 三角形 · **3** 路实时相机输出

<p>
  <a href="https://github.com/Virtual-Path/virtual-path-core/releases/latest"><img src="https://img.shields.io/github/v/release/Virtual-Path/virtual-path-core?style=flat-square&label=release&labelColor=0A0B0D&color=34373D" alt="最新版本"></a>
  <a href="https://github.com/Virtual-Path/virtual-path-core"><img src="https://img.shields.io/github/stars/Virtual-Path/virtual-path-core?style=flat-square&label=stars&labelColor=0A0B0D&color=6E6E70" alt="GitHub Stars"></a>
  <img src="https://img.shields.io/github/license/Virtual-Path/virtual-path-core?style=flat-square&label=license&labelColor=0A0B0D&color=8D9198" alt="MIT 许可证">
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/Avalonia-8B5CF6?style=flat-square" alt="Avalonia">
  <img src="https://img.shields.io/badge/OpenGL_ES_3.0-5586A4?style=flat-square&logo=opengl&logoColor=white" alt="OpenGL ES 3.0">
  <img src="https://img.shields.io/badge/Windows_%C2%B7_Linux_%C2%B7_macOS-34373D?style=flat-square" alt="Windows、Linux 与 macOS">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Virtual-Path/virtual-path-core/master/docs/screenshots/editor-dark.jpg">
    <img src="https://raw.githubusercontent.com/Virtual-Path/virtual-path-core/master/docs/screenshots/editor-light.jpg" alt="Virtual Path Core 3D 编辑器" width="100%">
  </picture>
  <br/>
  <sub>PBR 视口、程序化 Inspection Line 与场景树 — 支持 Windows、Linux 与 macOS。</sub>
</p>

- **程序化工业场景** — 6 类工业场景模板与 40 个对象的 Inspection Line，支持 PBR 光照、PCF 阴影、后处理与程序化表面细节，基于 OpenGL ES 3.0。
- **虚拟相机** — 通过 CameraBridge 提供 MJPEG RGB、16 位深度图与相机内参，可直接把实时合成画面送入视觉流水线。
- **视觉数据集** — 导出 depth、RGB、instances、manifest 与 `pointcloud.ply`；支持 glTF 导入导出与 `.vpproj` 工程持久化。
- **完整编辑体验** — 时间轴关键帧、节点图、交互式 Gizmo、撤销 / 重做、无障碍支持，以及即时切换的英文 / 中文界面。

<p><b>技术栈</b> &nbsp; C# · .NET 8 · Avalonia · OpenGL ES 3.0 &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/Virtual-Path/virtual-path-core">代码仓库</a> · <a href="https://github.com/Virtual-Path/virtual-path-core/releases/latest">下载</a> · <a href="https://github.com/Virtual-Path/virtual-path-core/tree/master/docs">文档</a></p>

---

#### 02 · [Virtual Path Vision](https://github.com/Virtual-Path/virtual-path-vision)

**智能表面检测、3D 视觉与 PLC 控制工作台** — 基于 WPF 与 OpenCV 5 的 Windows 桌面应用，检测表面缺陷、重建 3D 点云，并通过 PLC、MES 与多云服务完成闭环。

**12** 种处理模式 · **3D** 点云与表面匹配 · **427** 项回归测试 · **PLC / OPC UA / MQTT**

<p>
  <a href="https://github.com/Virtual-Path/virtual-path-vision/releases/latest"><img src="https://img.shields.io/github/v/release/Virtual-Path/virtual-path-vision?style=flat-square&label=release&labelColor=0A0B0D&color=34373D" alt="最新版本"></a>
  <a href="https://github.com/Virtual-Path/virtual-path-vision"><img src="https://img.shields.io/github/stars/Virtual-Path/virtual-path-vision?style=flat-square&label=stars&labelColor=0A0B0D&color=6E6E70" alt="GitHub Stars"></a>
  <img src="https://img.shields.io/github/license/Virtual-Path/virtual-path-vision?style=flat-square&label=license&labelColor=0A0B0D&color=8D9198" alt="GPL-3.0 许可证">
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/OpenCV_5-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV 5">
  <img src="https://img.shields.io/badge/WPF-68217A?style=flat-square" alt="WPF">
  <img src="https://img.shields.io/badge/Windows_10%2F11-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 / 11">
  <img src="https://img.shields.io/badge/PLC_S7_%C2%B7_Modbus_%C2%B7_OPC_UA-34373D?style=flat-square" alt="PLC、Modbus 与 OPC UA">
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/Virtual-Path/virtual-path-vision/master/docs/images/16_3d_vision.png"><img src="https://raw.githubusercontent.com/Virtual-Path/virtual-path-vision/master/docs/images/16_3d_vision.png" alt="Virtual Path Vision 3D 视觉工作区" width="100%"></a>
  <br/>
  <sub>3D 视觉 — 深度转点云、ROI 滤波、RANSAC 平面拟合、ICP 配准、网格化与 3D 表面匹配。</sub>
</p>

- **检测与智能体闭环** — 12 种处理模式、QR / 条形码、模板与特征匹配、颜色感知形状检测与人脸检测；双尺度划痕 / 斑点 / 低对比污渍检测，AI 智能体自动复检不确定零件，并把每次工具调用写入 JSONL 审计日志。
- **3D 视觉** — 交互式点云查看器、ROI 盒 / 球 / 位姿提取、深度滤波、聚类、RANSAC 平面拟合、PCA 粗配准、点到点 / 点到面 ICP、网格化与多模板 3D 表面匹配。
- **PLC 与工业集成** — 协议中立的配方 / 报警层（内存模拟器、S7.NetPlus、Modbus RTU），以及 Modbus TCP、OPC UA、MQTT 3.1.1 / Sparkplug B、REST / OpenAPI / SSE、Webhook 与 MES 网关。
- **多云证据链** — 兼容 S3 的对象存储与 Azure Blob，钉钉 / 企业微信 / 飞书 / Slack / Microsoft Teams 报警推送，以及 KServe v2 / Triton / OVMS 云推理。

<p><b>技术栈</b> &nbsp; C# · .NET 8 · WPF · OpenCV 5 / OpenCvSharp &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/Virtual-Path/virtual-path-vision">代码仓库</a> · <a href="https://github.com/Virtual-Path/virtual-path-vision/releases/latest">下载</a> · <a href="https://github.com/Virtual-Path/virtual-path-vision/tree/master/docs">文档</a></p>

---

#### 03 · [Virtual Path MES](https://github.com/Virtual-Path/virtual-path-mes)

**面向离散制造的开源云原生 MES** — 事件驱动微服务平台，内置实时 3D 数字孪生与 LLM 驱动的 AI Agent，提供完整的英文 / 简体中文双语体验。

**2,000+** 设备并发 · **10,000+** msg/s · **6** 个 Java 微服务 · **10** 个核心模块 · **1,700+** 条翻译键

<p>
  <a href="https://github.com/Virtual-Path/virtual-path-mes/releases/latest"><img src="https://img.shields.io/github/v/release/Virtual-Path/virtual-path-mes?style=flat-square&label=release&labelColor=0A0B0D&color=34373D" alt="最新版本"></a>
  <a href="https://github.com/Virtual-Path/virtual-path-mes"><img src="https://img.shields.io/github/stars/Virtual-Path/virtual-path-mes?style=flat-square&label=stars&labelColor=0A0B0D&color=6E6E70" alt="GitHub Stars"></a>
  <img src="https://img.shields.io/github/license/Virtual-Path/virtual-path-mes?style=flat-square&label=license&labelColor=0A0B0D&color=8D9198" alt="MIT 许可证">
  <img src="https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17">
  <img src="https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Cloud">
  <img src="https://img.shields.io/badge/Vue_3-42B883?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3">
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/Virtual-Path/virtual-path-mes/master/docs/screenshots/dashboard.jpg"><img src="https://raw.githubusercontent.com/Virtual-Path/virtual-path-mes/master/docs/screenshots/dashboard.jpg" alt="Virtual Path MES 仪表盘" width="100%"></a>
  <br/>
  <sub>仪表盘 — 实时 KPI 卡片、AI 产能洞察、3D 工厂总览与设备实时状态。</sub>
</p>

- **全流程制造运营** — 工单与报工审批、APS 排产看板、工艺路线、质量管理（IPQC / FQC / OQC、全链路追溯、SPC 与 Western Electric 判异规则）、库存中心、BOM / 物料管理与班次日历。
- **车间物联网与 3D 数字孪生** — MQTT / EMQX 与 .NET 8 设备网关（Modbus TCP、OPC UA、SECS-GEM）汇入 Kafka，结合 InfluxDB 时序存储、WebSocket 推送与 Three.js 3D 数字工厂。
- **AI 生产助手** — FastAPI + LightGBM / XGBoost 预测、支持工具调用的 LLM Agent、RAG 设备手册检索、各模块页面级助手，以及 AI 写操作的二次确认令牌。
- **企业级平台能力** — JWT 认证与 Redis 令牌黑名单、菜单 / 按钮级 RBAC、网关限流、每用户系统设置，以及覆盖 17 个业务模块的英文 / 中文即时切换。

<p><b>技术栈</b> &nbsp; Java 17 · Spring Cloud · Vue 3 · Three.js · FastAPI · .NET 8 &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/Virtual-Path/virtual-path-mes">代码仓库</a> · <a href="https://virtual-path.github.io/virtual-path-mes/">在线演示</a> · <a href="https://github.com/Virtual-Path/virtual-path-mes/releases/latest">下载</a> · <a href="https://github.com/Virtual-Path/virtual-path-mes/tree/master/docs">文档</a></p>

---

### 同一套底座

| | Core | Vision | MES |
| --- | --- | --- | --- |
| **定位** | 模拟 | 检测 | 执行 |
| **技术栈** | C# · .NET 8 · Avalonia · OpenGL ES 3.0 | C# · .NET 8 · WPF · OpenCV 5 | Java 17 · Spring Cloud · Vue 3 · FastAPI · .NET 8 |
| **平台** | Windows · Linux · macOS | Windows 10 / 11 | Docker · 现代浏览器 |
| **许可证** | MIT | GPL-3.0 | MIT |
| **文档** | [docs/](https://github.com/Virtual-Path/virtual-path-core/tree/master/docs) | [docs/](https://github.com/Virtual-Path/virtual-path-vision/tree/master/docs) | [docs/](https://github.com/Virtual-Path/virtual-path-mes/tree/master/docs) |

- **开源优先** — 三个项目全部公开，路线图、issue 与文档都和代码放在一起。
- **双语原生** — 英文与简体中文是整套产品的一等界面语言，而不是附加翻译。
- **面向工业现场** — 确定性几何、真实 PLC 与工业物联网协议，并兼顾离线 / 本地部署。
- **同一视觉家族** — 折面 V-CREST 徽记、墨色与纸色体系、制图版式把三个产品连成一套品牌。

### 参与共建

发现 Bug、有想法，或想贡献渲染器、视觉处理模式、协议适配器与 MES 模块？欢迎在对应仓库提交 issue 或 pull request；架构说明、路线图与开发指南都在各项目的 `docs/` 目录中。

---

<p align="center">
  <sub>© 2026 Virtual Path · Open-source industrial software · <a href="https://github.com/Virtual-Path">github.com/Virtual-Path</a></sub>
</p>
