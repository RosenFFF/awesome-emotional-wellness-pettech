# 05. 长期记忆温暖陪伴 Agent 与开源桌面/毛绒语音硬件 (ESP32)

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-emotional-wellness-pettech/#cat=empathetic-companion-hardware-ai) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦 2025–2026 年消费级情感健康与温暖陪伴 AI 硬件开源技术栈，系统覆盖基于 ESP32-S3 的开源语音固件与毛绒玩具改装平台（xiaozhi-esp32、ElatoAI、OpenToys、FoloToy）、跨平台桌面 Live2D/机器人具身伴侣（Open-LLM-VTuber、Project AIRI、Stack-chan）、低延迟全双工共情语音管线（Pipecat、SenseVoice、Fish Speech、Hume EVI）以及跨周期情感长期记忆架构（Mem0、Letta、Graphiti、Memobase）。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **345,369** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 范式跃迁：从“指令式智能音箱”到“有温度的生命感伴侣”
2025–2026 年，消费级情感健康（Wellness）与陪伴硬件迎来了由开源生态驱动的寒武纪爆发。传统智能音箱受限于机械的“唤醒—指令—播报”单轮问答与“金鱼记忆”，难以建立深层心理依恋；而新一代温暖陪伴产品通过**百元级 ESP32-S3 端侧模组、全双工共情语音流与可演化长期记忆架构**的三位一体融合，让毛绒玩偶、桌面迷你机器人与桌面虚拟化身真正拥有了“听懂情绪、记住过往、主动关怀”的生命感。

### 四层核心开源技术栈拆解
1. **端侧躯体与毛绒硬件固件层（ESP32 生态）**：以 `78/xiaozhi-esp32`（小智 AI）和 `akdeb/ElatoAI` 为双核心，将离线唤醒（ESP-SR）、硬件回声消除（AEC）、Opus 低带宽音频流编解码与端侧 MCP 协议封装进不到 5 美元的 ESP32-S3 芯片中；配合 FoloToy 迷你挂件或 Stack-chan 双轴舵机底座，使任何毛绒公仔与桌面摆件都能快速获得语音对讲、眼神微表情与肢体呼应能力。
2. **桌面数字生命与穿戴陪伴终端**：在 PC 办公与独居学习场景，`Open-LLM-VTuber` 与 `Project AIRI` 借助透明悬浮 Live2D/VRM 桌宠、屏幕与摄像头视觉感知及全离线推理，构建了常驻屏幕的虚拟伴侣；`Omi` 则将拾音终端延伸为全天候随身记忆吊坠。
3. **低延迟共情语音网关与声学模型**：借助 `Pipecat`、`TEN Framework` 的 WebRTC/WebSocket 全双工轮次检测与自然打断管线，配合 `SenseVoice` 实时捕捉叹气、轻笑与语调低落（SER/AED），再经由 `Fish Speech` 或 `Hume EVI` 输出带有呼吸感与安抚韵律的语音，端到端交互延迟已压缩至 500ms 以内。
4. **情感长期记忆与人格状态层**：`Mem0` 与 `Memobase` 负责从日常碎碎念中沉淀结构化用户画像；`Letta` 以自编辑核心记忆维持亲密度与内心独白；`Graphiti` 则通过时序知识图谱追踪用户人生状态的变迁脉络，彻底消除长期陪伴中的“失忆割裂感”。

### 架构选型与隐私演进
面向儿童毛绒伴侣与心理倾诉等高隐私敏感场景，主流架构正加速从纯云端 Realtime API 向 **Local-First（ESP32 无线拾音 + 家庭边缘主机本地推理与私有记忆库）** 演进，在极致低延迟与家庭情感数据主权之间取得平衡。

## ⚡ 实操落地路线

1. 端侧硬件选型与固件烧录：选用集成麦克风阵列、AEC 回路与功放的 ESP32-S3 开发板（如 ESP32-S3-BOX-3、M5Stack CoreS3 或定制毛绒机芯），刷入 xiaozhi-esp32 或 ElatoAI 固件（纯桌面虚拟伴侣则部署 Open-LLM-VTuber / Project AIRI）。
2. 搭建低延迟全双工语音网关：自托管部署 xiaozhi-esp32-server 或基于 Pipecat + pipecat-esp32 建立 Opus/SmallWebRTC 实时双向音频流通道，配置 VAD 与 Smart Turn 智能轮次检测以支持自然抢话打断与倾听留白。
3. 注入共情听觉与温暖发声能力：在输入端挂载 SenseVoice 提取文本及情绪/叹气/笑声标签（或直接采用 Hume EVI / OpenAI Realtime 端到端语音流），在输出端配置 Fish Speech 克隆专属治愈音色并绑定细粒度情绪语调控制符。
4. 构建分层情感长期记忆中枢：在对话主循环中并联接入 Mem0 / Memobase（毫秒级召回用户画像与偏好）与 Letta / Graphiti（异步更新亲密度核心记忆块及带时间有效期的生活事件图谱），消除跨周期对话失忆。
5. 多模态具身微反馈与端侧联调：将大模型输出的情绪标签通过端侧 MCP 协议或 WebSocket 指令同步映射为 LCD 眼神动画、Live2D 口型表情、Stack-chan 双轴舵机点头动作或毛绒玩具呼吸灯效，完成端到端陪伴体验闭环。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Edge["端侧躯体与桌面终端"]
        A1["ESP32-S3 毛绒/机器人固件 (xiaozhi-esp32 / ElatoAI)"]
        A2["桌面 Live2D/VRM 容器 (Open-LLM-VTuber / AIRI)"]
        A3["穿戴式拾音伴侣 (Omi / FoloToy)"]
    end
    subgraph Transport["实时流式传输与语音感知"]
        B1["全双工语音编排网关 (Pipecat / TEN Framework)"]
        B2["语音转写与情绪事件检测 (SenseVoice SER/AED)"]
    end
    subgraph Brain["共情大脑与分层长期记忆"]
        C1["人设推理与内心独白 LLM"]
        C2["用户画像与事实记忆 (Mem0 / Memobase)"]
        C3["自编辑状态与时序图谱 (Letta / Graphiti)"]
    end
    subgraph Express["多模态温暖表达"]
        D1["富情感流式语音合成 (Fish Speech / Hume EVI)"]
        D2["端侧 MCP 动作控制 (舵机姿态 / LCD 眼神 / 口型同步)"]
    end
    Edge -->|"Opus / SmallWebRTC 音频流"| B1
    B1 --> B2
    B2 -->|"文本 + 情绪标签 (叹气/笑声/低落)"| C1
    C1 <-->|"异步提取与低延迟召回"| C2
    C1 <-->|"亲密度演化与时间线推理"| C3
    C1 -->|"共情回复 + 语气控制符"| D1
    C1 -->|"表情与动作指令"| D2
    D1 -->|"流式音频回传"| Edge
    D2 -->|"具身反馈"| Edge
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Mem0 (个性化 AI 伴侣通用长期记忆层)**](https://github.com/mem0ai/mem0) | 情感长期记忆与用户画像架构 | `SDK/Library` | 必看核心 | ⭐ 71.1k<br><sub>2026-12-16</sub> | 当前社区星标最高、集成最广的即插即用型 AI Agent 长期记忆层，让语音陪伴硬件能从碎片闲聊中自动提炼并记住用户的喜好、亲友关系与近期心事。<br><sub>💡 融合向量语义检索、图数据库实体关系（Mem0g）与 LLM 事实抽取机制，支持 User / Session / Agent 三级记忆隔离与自适应冲突更新（如用户心情与饮食习惯变化），在大…</sub> | `通过 `pip install mem0ai` 或 `npm install mem0ai` 安装，仅需数行代码即可挂载到 `xiaozh…` |
| 2 | [**xiaozhi-esp32 (小智 AI 开源语音硬件固件)**](https://github.com/78/xiaozhi-esp32) | ESP32 语音陪伴硬件与固件栈 | `GitHub Repo` | 必看核心 | ⭐ 35.3k<br><sub>2026-12-29</sub> | 2025–2026 年中文与全球创客社区最火爆的开源 ESP32 实时 AI 语音陪伴硬件固件，可将百元以内的微控制器模组转化为低延迟、带表情显示与肢体交互的温暖桌面伴侣或毛绒玩具机芯。<br><sub>💡 支持 ESP32-S3/C3/P4 等数十款主流开发板与成品陪伴机器人；内置 ESP-SR 离线唤醒、Opus 低带宽流式音频编解码、全双工打断、LCD 动态情绪眼神渲染，并率先引入端侧…</sub> | `通过 ESP-IDF (v5.3+) 编译烧录 `idf.py build flash`，或直接使用官方 Web 端免环境固件烧录工具刷入…` |
| 3 | [**Letta (原 MemGPT 有状态自编辑记忆 Agent 运行时)**](https://github.com/letta-ai/letta) | 情感长期记忆与用户画像架构 | `Platform` | 必看核心 | ⭐ 25.9k<br><sub>2026-10-18</sub> | 专为长周期有状态自主 Agent 打造的运行时与操作系统，赋予陪伴机器人“内心独白”与主动改写自身记忆块的能力，塑造随时间共同成长的生命感。<br><sub>💡 借鉴操作系统虚拟内存分页机制，将记忆划分为常驻上下文的 Core Memory（实时维护伴侣自我设定、与用户的亲密度及当前情绪判断）与外部 Recall/Archival Memory，支…</sub> | `通过 Docker 或 `pip install letta-client` 启动 Letta Server 及可视化 ADE 调试面板，…` |
| 4 | [**Pipecat (开源实时全双工语音与多模态 Agent 编排框架)**](https://github.com/pipecat-ai/pipecat) | 低延迟共情语音网关与情绪模型 | `SDK/Library` | 必看核心 | ⭐ 18.3k<br><sub>2026-12-28</sub> | 构建超低延迟实时语音对话 Agent 的行业事实标准 Python 开源框架，精细解决了温暖陪伴场景中最关键的“何时停顿倾听、何时温柔接话”轮次难题。<br><sub>💡 基于帧流（Frame-based）异步管道架构，内置 Silero VAD、Smart Turn 语义加声学轮次结束检测、自然抢话打断控制，原生集成 Mem0 长期记忆、OpenAI/Ge…</sub> | `通过 `pip install "pipecat-ai[webrtc,silero,openai]"` 安装，组合 Transport、S…` |
| 5 | [**Open-LLM-VTuber (全离线跨平台桌面 Live2D 情感伴侣)**](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) | 桌面 Live2D 与实体陪伴终端 | `GitHub Repo` | 必看核心 | ⭐ 15.5k<br><sub>2026-05-15</sub> | 最成熟的开源桌面 Live2D 实时语音陪伴应用，让定制化人格的虚拟伴侣常驻电脑桌面，一边看懂用户的屏幕内容与面部表情，一边进行温暖自然的语音互动。<br><sub>💡 支持透明无边框置顶“桌宠模式”（可拖拽、视线跟随与点击触碰反馈），支持 100% 离线本地运行（Ollama + Sherpa-ONNX/SenseVoice + MeloTTS/Fish…</sub> | `通过 `uv run run_server.py` 启动后端服务，搭配官方 Electron 桌面客户端或浏览器 Web 界面即可开启透明…` |
| 6 | [**xiaozhi-esp32-server (小智 AI 私有化全栈后端)**](https://github.com/xinnan-tech/xiaozhi-esp32-server) | ESP32 语音陪伴硬件与固件栈 | `GitHub Repo` | 必看核心 | ⭐ 11.7k<br><sub>2026-12-29</sub> | 配套 `78/xiaozhi-esp32` 固件最主流的开源 Python 自托管服务端，赋予开发者对语音识别、大模型人设、情感语音合成及长期记忆数据的完全私有化掌控力。<br><sub>💡 兼容小智通信协议与 OTA 管理，支持零成本纯本地（Ollama + FunASR/SenseVoice + EdgeTTS/Fish Speech）与云端多模型自由混搭，内置声纹识别、长…</sub> | `支持 Docker Compose 一键部署或 Python Conda 环境启动，修改 `config.yaml` 配置 ASR/LLM…` |
| 7 | [**ElatoAI (ESP32 实时语音毛绒玩具开源全栈)**](https://github.com/akdeb/ElatoAI) | ESP32 语音陪伴硬件与固件栈 | `GitHub Repo` | 必看核心 | ⭐ 2.15k<br><sub>2026-12-28</sub> | 专为毛绒玩偶、盲盒手办与桌面陪伴玩具打造的开源 Speech-to-Speech 实时语音全栈平台，以极简 BOM 成本实现媲美真人对话轮次的低延迟温暖陪伴体验。<br><sub>💡 打通 Arduino/PlatformIO 固件（ESP32-S3 + INMP441 麦克风 + MAX98357A 功放 + Opus 压缩）、Deno Edge Functions…</sub> | `使用 PlatformIO 刷入 `firmware-arduino` 至 ESP32-S3，通过手机连接设备 Captive Porta…` |
| 8 | [**Project AIRI (自托管数字生命与 3D/Live2D 桌面伴侣容器)**](https://github.com/moeru-ai/airi) | 桌面 Live2D 与实体陪伴终端 | `GitHub Repo` | 强烈推荐 | ⭐ 52.7k<br><sub>2026-12-29</sub> | 以打造“用户私有化 Neuro-sama / Grok Companion”为愿景的开源数字生命项目，将高表现力 Live2D/VRM 化身、实时语音聊天与游戏陪玩深度融为一体。<br><sub>💡 融合 WebGPU、WebAssembly 与 Tauri 跨平台桌面容器，同时支持 Live2D 与 VRM 3D 虚拟形象渲染、低延迟实时语音对话、情绪记忆状态机，以及陪同用户一起游玩…</sub> | `可直接体验 WebGPU 在线版，或下载 Windows/macOS/Linux 桌面安装包并接入本地或云端 OpenAI 兼容语音与大模…` |
| 9 | [**Fish Speech (高表现力零样本克隆与富情感流式 TTS 模型)**](https://github.com/fishaudio/fish-speech) | 低延迟共情语音网关与情绪模型 | `Model` | 强烈推荐 | ⭐ 34.4k<br><sub>2026-12-07</sub> | 开源高自然度情感语音合成与音色克隆标杆模型，能细腻演绎耳语、轻笑、叹息与温柔安抚等语气细节，赋予陪伴硬件极具治愈感的声音表现力。<br><sub>💡 仅需 10–30 秒参考音频即可完成逼真的零样本温暖音色克隆，支持在合成文本中内联情绪与副语言标记（如 `(laughing)`、`(sighing)`、`(soft tone)`、`(w…</sub> | `可拉取开源权重通过本地 GPU 启动流式 HTTP/WebSocket API 服务，或直接调用 Fish Audio 云端接口接入桌面…` |
| 10 | [**Graphiti (实时时序知识图谱长期记忆引擎)**](https://github.com/getzep/graphiti) | 情感长期记忆与用户画像架构 | `SDK/Library` | 强烈推荐 | ⭐ 34.0k<br><sub>2026-12-29</sub> | 由 Zep 开源的动态时序知识图谱记忆框架，擅长追踪用户在数月乃至数年陪伴周期中的人际关系网与生活状态变迁时间线。<br><sub>💡 突破传统静态 RAG 的无时间感缺陷，为知识图谱中的每条事实边记录双时间轴与有效窗口（`valid_at` / `invalid_at`），当用户经历升学、搬家、康复或情绪转折时保留历史演…</sub> | `安装 `pip install graphiti-core` 并连接 Neo4j 或 FalkorDB 图数据库，在陪伴会话结束后异步写入…` |
| 11 | [**TEN Framework (开源实时多模态对话 AI 硬件与 Agent 引擎)**](https://github.com/TEN-framework/ten-framework) | 低延迟共情语音网关与情绪模型 | `GitHub Repo` | 强烈推荐 | ⭐ 11.3k<br><sub>2026-12-25</sub> | 面向实时音视频与智能陪伴硬件的高性能多模态对话 Agent 开源引擎，被广泛用于商业级 AI 毛绒伴侣与带摄像头视觉感知的桌面陪伴设备。<br><sub>💡 支持 C++/Go/Python 跨语言高性能扩展组件与可视化图编排，具备极强的抗弱网 RTC 实时音视频传输、声学回声消除与全双工秒级打断能力，仓库直接内置 ESP32-S3 Korvo…</sub> | `通过 Docker 启动 TEN Agent Playground 可视化编排语音+记忆+工具节点，并将配套 `esp32-client`…` |
| 12 | [**SenseVoice (多语言语音理解与情绪/声学事件感知模型)**](https://github.com/QwenAudio/SenseVoice) | 低延迟共情语音网关与情绪模型 | `Model` | 强烈推荐 | ⭐ 10.0k<br><sub>2026-12-29</sub> | 兼具极速语音识别（ASR）、语音情感识别（SER）与音频事件检测（AED）的开源语音基础模型，是构建“懂情绪”温暖陪伴硬件的核心听觉感知组件。<br><sub>💡 推理速度比 Whisper 快数倍，在输出精准多语言文字转写的同时，原生输出 7 类语音情绪标签（开心、悲伤、愤怒、恐惧等）与 8 类声学副语言事件（笑声、哭泣、叹气、咳嗽、掌声），让陪伴…</sub> | `支持 `funasr` Python 库、ONNX/Sherpa-ONNX 轻量化 CPU/GPU 本地推理部署，已被 `xiaozhi-…` |
| 13 | [**Stack-chan (手掌级开源桌面舵机情感陪伴机器人)**](https://github.com/stack-chan/stack-chan) | 桌面 Live2D 与实体陪伴终端 | `GitHub Repo` | 强烈推荐 | ⭐ 1.98k<br><sub>2026-12-29</sub> | 全球最受欢迎的开源手掌大小桌面陪伴机器人硬件生态，凭借灵动的双轴舵机点头注视动作与极简像素表情，成为桌面具身情感交互的经典范本。<br><sub>💡 以 M5Stack Core2/CoreS3 (ESP32-S3) 为核心，开源全部 3D 打印外壳、双轴云台舵机驱动板与极简治愈系面部表情引擎，支持转头眼神追随、呼吸感微动作及对接 Re…</sub> | `3D 打印开源结构件并组装 M5Stack CoreS3 与两个 SG90/SCS0009 舵机，刷入 Moddable JS 原版固件或…` |
| 14 | [**ESP-BOX (乐鑫官方端侧 AI 语音伴侣参考套件)**](https://github.com/espressif/esp-box) | ESP32 语音陪伴硬件与固件栈 | `SDK/Library` | 强烈推荐 | ⭐ 1.36k<br><sub>2026-06-01</sub> | 乐鑫官方旗舰 ESP32-S3-BOX 系列开源硬件设计规范与软件开发包，是全球绝大多数开源桌面语音陪伴硬件与音频前端（AFE）调优的底层基石。<br><sub>💡 集成双麦克风远场拾音阵列、硬件级回声消除参考回路、ESP-SR 离线语音唤醒引擎与 2.4 寸电容触控屏 LVGL 动态 UI，提供官方大模型实时语音助手与智能家居联动参考源码。</sub> | `基于 ESP-IDF 开发环境拉取 `esp-box` BSP 组件，直接编译 `examples/chatgpt_demo` 等语音交互…` |
| 15 | [**pipecat-esp32 (Pipecat 官方 ESP32 WebRTC 硬件客户端 SDK)**](https://github.com/pipecat-ai/pipecat-esp32) | 低延迟共情语音网关与情绪模型 | `SDK/Library` | 强烈推荐 | ⭐ 118<br><sub>2025-10-06</sub> | 连接 ESP32 桌面/毛绒硬件终端与 Pipecat 实时语音及记忆管线的官方嵌入式 C SDK，把专业级 WebRTC 全双工语音体验带入百元微控制器。<br><sub>💡 提供轻量级嵌入式 SmallWebRTC 传输层实现，相比纯 TCP/WebSocket 在家庭弱 Wi-Fi 环境下具备更低的抖动与丢包延迟，已在 ESP32-S3-BOX-3 与 M5…</sub> | `在 ESP-IDF 工程中引入 `pipecat-esp32` 组件，配置 Wi-Fi 与 Pipecat 后端信令端点即可建立双向低延迟…` |
| 16 | [**FoloToy AI Passport (穿戴挂件式毛绒玩具语音固件)**](https://github.com/FoloToy/folo-ai-passport-xiaozhi) | ESP32 语音陪伴硬件与固件栈 | `GitHub Repo` | 强烈推荐 | ⭐ 36<br><sub>2026-12-12</sub> | 知名 AI 玩具硬件品牌 FoloToy 开源的迷你挂件式 ESP32 语音陪伴固件，让任何普通毛绒玩具无需拆解缝合即可秒变为多角色情感陪伴玩偶。<br><sub>💡 针对超小型胸针/挂件形态硬件深度优化电源管理、按键/连续对话双模式切换、ESP-SR 离线唤醒与 Opus 音频流传输，可直接挂载在任意传统毛绒公仔项圈或衣领上实现无损智能化改造。</sub> | `克隆仓库并使用 ESP-IDF 编译烧录至 FoloToy AI Passport 或兼容 ESP32-S3 迷你硬件板，支持接入小智协议…` |
| 17 | [**Omi (原 Friend 开源全天候穿戴式语音记忆伴侣)**](https://github.com/BasedHardware/omi) | 桌面 Live2D 与实体陪伴终端 | `GitHub Repo` | 前沿追踪 | ⭐ 14.3k<br><sub>2026-12-29</sub> | 开源 AI 吊坠与智能眼镜可穿戴陪伴生态，作为用户的“外置情感与生活记忆体”持续倾听日常经历、沉淀结构化记忆并提供温暖的上下文反馈。<br><sub>💡 完全开源硬件 BOM、固件（nRF / ESP32-S3 眼镜版）、Flutter 移动客户端与 Python FastAPI 记忆后端；支持全天候超低功耗蓝牙拾音、说话人分离、每日对话自…</sub> | `可自行采购百元内开发板刷入开源固件制作 DIY 吊坠，配对开源 Omi App 并连接自建或官方后端服务即可构建随身记忆伴侣。` |
| 18 | [**Memobase (面向虚拟伴侣的用户画像型长期记忆后端)**](https://github.com/memodb-io/memobase) | 情感长期记忆与用户画像架构 | `GitHub Repo` | 前沿追踪 | ⭐ 2.99k<br><sub>2026-01-11</sub> | 专门针对情感陪伴、角色扮演（Roleplay）与陪伴硬件优化的开源用户画像（Profile-Based）长期记忆后端，兼顾结构化人设深度与实时语音低延迟要求。<br><sub>💡 摒弃松散无序的纯向量切片，采用双层架构将高频语音聊天异步蒸馏为结构化主题槽位（如心理压力源、作息习惯、纪念日）与带时间戳的人生事件摘要，使每次实时语音回复前的记忆召回延迟稳定在毫秒级。</sub> | `通过 Docker Compose 启动 Memobase 后端，使用 Python/JS SDK 调用 `insert` 缓冲语音对话流…` |
| 19 | [**OpenToys (Local-First 离线 AI 语音毛绒玩具栈)**](https://github.com/akdeb/OpenToys) | ESP32 语音陪伴硬件与固件栈 | `GitHub Repo` | 前沿追踪 | ⭐ 177<br><sub>2026-10-27</sub> | 由 ElatoAI 作者推出的本地优先（Local-First）离线语音玩具架构，专为注重隐私安全的儿童毛绒玩偶与居家心理倾诉伴侣场景设计。<br><sub>💡 无需订阅任何云端大模型 API，利用局域网内的个人电脑（特别是 Apple Silicon Mac）运行本地语音转写、本地 LLM 与本地 TTS，ESP32-S3 仅作为无线音频与按键传…</sub> | `在本地主机安装并启动 OpenToys 桌面服务端加载本地模型，将配套固件烧录至 ESP32-S3 并在同一局域网配对即可离线对话。` |
| 20 | [**Hume AI Empathic Voice Interface (EVI 端到端共情语音平台)**](https://www.hume.ai) | 低延迟共情语音网关与情绪模型 | `Platform` | 前沿追踪 | —<br><sub>EVI 2/3 持续领跑共情语音赛道</sub> | 全球首个专注于高情商副语言韵律理解与共情发声的实时语音大模型平台，为心理疗愈与深度情感陪伴硬件树立了端到端情绪共振体验标杆。<br><sub>💡 直接在人类声音韵律特征（音调起伏、停顿、气息颤抖）上建模，实时输出数十维细粒度情绪评分（如焦虑、尴尬、释怀、欣喜），动态把控倾听停顿时机并以匹配的共情语调直接生成回应语音，同时支持挂载外部…</sub> | `通过 Hume WebSocket API 或 TypeScript/Python SDK 接入，亦可在 `ElatoAI` 与 `Pip…` |
| 21 | [**TuyaOpen (商业量产级开源 AI+IoT 陪伴硬件框架)**](https://github.com/tuya/TuyaOpen) | ESP32 语音陪伴硬件与固件栈 | `SDK/Library` | 进阶扩展 | ⭐ 2.00k<br><sub>2026-12-28</sub> | 涂鸦开源的跨芯片 AIoT 与智能陪伴玩具开发框架，填补了从 ESP32 创客手搓原型到消费级毛绒陪伴玩具大规模商业量产之间的工程鸿沟。<br><sub>💡 提供统一的硬件抽象层（TKL/TAL），兼容 ESP32 全系列与涂鸦 T5 等高集成度语音芯片，开箱即用支持蓝牙极速配网、商业级 OTA、端侧 KWS 唤醒与 AEC 回声消除，以及多模…</sub> | `克隆仓库后通过内置 `tos.py` CLI 工具选择目标芯片平台（如 `esp32s3`）及 AI 语音玩具 Demo 工程编译烧录。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] ESP32-P4 与端侧轻量级多模态芯片普及：在微控制器本地融合视觉眼神追踪、触觉压力传感阵列与更自然的端侧全双工唤醒打断（On-Device Smart Turn）
- [ ] Local-First 家庭隐私陪伴网关：以 OpenToys 与本地化 xiaozhi-esp32-server 为代表，将儿童毛绒玩偶与心理倾诉数据 100% 留存在家庭边缘主机（Mac mini / NAS）中运行
- [ ] 原生端到端共情语音大模型（Speech-to-Speech Foundation Models）开源化：跳过传统 ASR→LLM→TTS 文本级联损耗，直接在声学 Token 层感知哽咽、叹息并以温暖副语言韵律回应
- [ ] 主动关怀与昼夜节律记忆巩固（Sleep-Time Compute）：借鉴 Letta 后台反思机制，陪伴 Agent 在夜间空闲期异步整合日间碎片对话、更新亲密度曲线并规划次日自然问候时机
- [ ] 端侧硬件全面标准化接入 MCP（Model Context Protocol）：让毛绒玩具与桌面机器人不仅能提供情绪价值，还能通过统一协议联动室内香薰、助眠灯光与白噪音等康养环境设备
- [ ] 柔性与体温感仿生硬件结构开源：硅胶呼吸胸腔、恒温发热模块与静音微型舵机与 ESP32 开源固件的标准化整合，强化触觉维度的催产素安抚效应

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
