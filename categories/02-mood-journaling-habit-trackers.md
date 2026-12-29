# 02. 隐私优先情绪追踪 (Mood Tracker)、感恩日记与习惯养成源码

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-emotional-wellness-pettech/#cat=mood-journaling-habit-trackers) · [📥 待补充留空区](../BACKLOG.md)

> 覆盖海外健康与效率付费榜常青树品类的顶级隐私优先开源源码库：囊括殿堂级反脆弱习惯追踪引擎（Loop Habit Tracker、Habo、Table Habit、Beaver Habits）、本地优先情绪图文与感恩/CBT日记（StoryPad、Daily You、Presently、FreeCBT）、Daylio 类微交互色块状态记录（Nightlio、Pixy、Journiv）以及被动行为与量化自我底座（ActivityWatch、Track & Graph、Nomie 6）。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **70,581** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、赛道商业洞察：海外付费榜与订阅榜的常青树品类
在欧美 App Store 与 Google Play 的 Health & Fitness / Lifestyle 榜单中，**情绪追踪（如 Daylio、Pixels）**、**习惯养成（如 Streaks、HabitKit）** 与 **感恩/心智日记（如 Stoic、Reflectly）** 长期稳居高留存、高订阅转化率与独立开发者高利润（Indie SaaS）第一梯队。该品类的核心商业张力在于：**心智与日常行为数据具有极高的私密性，主流用户对强制中心化注册、第三方广告追踪以及挟持历史数据的昂贵订阅墙日益抵触**。因此，“本地优先（Local-First）+ 零知识加密同步 + 极简微交互”成为新一代消费级身心健康产品实现口碑破局的核心支点。

### 二、核心产品架构与交互范式拆解
1. **反脆弱习惯评分算法**：传统刚性连击（Streak）一旦断签极易诱发“破窗效应”导致用户彻底弃用。以 `Loop Habit Tracker` 与 `Table Habit` 为代表的标杆源码引入**指数平滑习惯强度模型**，允许偶发断签而不抹杀长期积累；`Beaver Habits` 则以无配额焦虑的视觉网格降低心理阻抗。
2. **Daylio 式低阻力微交互（Micro-Journaling）**：`Nightlio`、`Pixy` 与 `Nomie 6` 验证了“5 秒完成打卡”的黄金留存法则——用 5 级情绪色块与场景活动标签消除面对空白文档的写作焦虑，再通过“像素年历（Year in Pixels）”与高饱和度日历热力图提供即时多巴胺视觉回馈。
3. **主被动多模态闭环干预**：以 `ActivityWatch`（数字屏幕时间）与 `Moodbound`（Apple HealthKit HRV、睡眠指标）为代表，将主观情绪打分与客观生理/注意力节律做交叉相关性归因，叠加 `FreeCBT` 的认知行为疗法三栏思维重构与 `Presently` 的正向感恩提示，形成“低门槛感知—数据归因—认知干预”的完整产品闭环。

### 三、跨端工程选型与隐私安全基建
主流开源架构呈现清晰的跨端分层：跨端应用层首选 **Flutter**（`Habo`、`StoryPad`、`Daily You`、`Table Habit`）与 **React Native / Expo**（`Pixy`、`FreeCBT`）兼顾丝滑动效与研发效率；平台深水区依托 **Kotlin / Jetpack Compose** 与 **SwiftUI + SwiftData** 打通主屏交互小组件、手表端与生物识别锁；数据底座普遍采用 **SQLite 本地持久化 + WebDAV / 私有云盘 / 端到端加密（E2EE）或 Docker 自托管**，同时标配 CSV/JSON 无锁定导出与 Daylio 格式迁移，构筑坚实的隐私信任壁垒。

## ⚡ 实操落地路线

1. 第一步：微交互采集层设计——借鉴 Nightlio、Pixy 与 Nomie 6，构建“5 级情绪色块 + 自定义场景活动标签”的 5 秒无键盘打卡流，并将主屏交互小组件（Widget）作为第一高频入口。
2. 第二步：反脆弱激励与热力图引擎搭建——引入 Loop Habit Tracker 的指数平滑习惯强度算法替代刚性断签清零，结合 Cal-Heatmap / 原生网格组件渲染 HabitKit 风格的年度连续热力图与像素年历。
3. 第三步：深度心智书写与科学心理模块嵌入——参照 StoryPad 的连续生命时间轴提供图文/音视频日记扩展，按需挂载 Presently 感恩启发提示与 FreeCBT 三栏式认知重构卡片。
4. 第四步：主被动数据交叉归因——仿照 PulseLog、Moodbound 与 ActivityWatch，将主观情绪曲线与习惯完成率、睡眠/HRV 生理指标及屏幕使用时长做本地相关性统计建模。
5. 第五步：本地优先与零知识同步交付——采用 SQLite / SwiftData 本地加密落盘与 PIN/生物识别锁，提供 WebDAV、私有云盘或端到端加密（E2EE）同步，并支持 Daylio / CSV / JSON 一键双向无损迁移。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Input["1. 极低阻力采集层"]
        A1["微交互状态打卡 (5级情绪色块 / 活动标签)"]
        A2["结构化心智书写 (时间轴图文 / 感恩提示 / CBT三栏)"]
        A3["被动上下文感知 (ActivityWatch屏幕行为 / HealthKit生理指标)"]
    end
    subgraph Engine["2. 本地优先引擎与算法层"]
        B1["反脆弱习惯评分模型 (指数平滑强度 vs 刚性连击)"]
        B2["多维相关性归因引擎 (情绪波动 x 习惯执行 x 睡眠HRV)"]
        B3["终端安全持久化底座 (SQLite / SwiftData / AES本地加密)"]
    end
    subgraph Visual["3. 多巴胺视觉正反馈层"]
        C1["像素年历与网格热力图 (Year in Pixels / Cal-Heatmap)"]
        C2["那年今日回忆与趋势图谱 (Throwback & Statistical Graphs)"]
        C3["高频触达组件 (桌面交互Widget / Apple Watch腕上打卡)"]
    end
    subgraph Sync["4. 数据主权与隐私同步层"]
        D1["零知识端到端加密云 (E2EE Zero-Knowledge Sync)"]
        D2["开放私有同步协议 (WebDAV / 个人云盘 / Docker自托管)"]
        D3["无锁定数据可携性 (CSV / JSON / Daylio历史无损导入)"]
    end
    Input --> Engine
    Engine --> Visual
    Engine --> Sync
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**ActivityWatch**](https://github.com/ActivityWatch/activitywatch) | 量化自我与可视化组件 | `Platform` | 必看核心 | ⭐ 20.3k<br><sub>2026-12-28</sub> | 全球最受欢迎的开源隐私优先跨端自动化屏幕时间与数字行为追踪平台，是构建“无感数字表型 + 情绪作息归因”不可或缺的本地上下文底座。<br><sub>💡 通过模块化 Watcher 插件静默记录跨平台应用焦点、浏览器标签页与离开键盘（AFK）作息节律，100% 本地 REST API 与 SQLite/Peewee 存储，支持与情绪日记交叉…</sub> | `下载 Windows/macOS/Linux/Android 安装包开箱即用，或通过本地 localhost:5600 API 接入个人健…` |
| 2 | [**Loop Habit Tracker (uhabits)**](https://github.com/iSoron/uhabits) | 习惯养成与连击追踪 | `GitHub Repo` | 必看核心 | ⭐ 10.6k<br><sub>2026-10-22</sub> | 殿堂级开源习惯追踪应用，以科学的反脆弱习惯强度评分模型、极简 Material 交互与丰富统计图表著称，是习惯类产品算法与离线架构的教科书级源码。<br><sub>💡 独创基于指数平滑的习惯强度算法（避免单次断签清零带来的挫败弃用），零广告零网络权限，提供高精度频率热力图、历史趋势折线、桌面小组件及完整 SQLite/CSV 导出。</sub> | `通过 F-Droid 或 Google Play 安装，或克隆仓库执行 ./gradlew assembleDebug 构建 Androi…` |
| 3 | [**Beaver Habit Tracker**](https://github.com/daya0576/beaverhabits) | 习惯养成与连击追踪 | `GitHub Repo` | 必看核心 | ⭐ 1.91k<br><sub>2026-12-28</sub> | 主打“无硬性配额焦虑（Without Goals）”的自托管开源习惯追踪 Web 应用，通过直观视觉连击网格降低长期坚持的心理负担。<br><sub>💡 基于 Python (NiceGUI / FastAPI) 构建，界面极度清爽且针对手机端触控打卡深度优化，内置年度热力图、自定义排序、数据导出与完整 REST API（可联动 iOS 快…</sub> | `使用 Docker 一键自托管部署：docker run -d -p 8080:8080 daya0576/beaverhabits。` |
| 4 | [**Habo**](https://github.com/xpavle00/Habo) | 习惯养成与连击追踪 | `GitHub Repo` | 必看核心 | ⭐ 1.60k<br><sub>2026-11-16</sub> | 基于 Flutter 构建的跨平台（iOS/Android）极简隐私优先习惯追踪器，兼具高颜值微交互动效、本地优先存储与端到端加密云同步架构。<br><sub>💡 采用极简无干扰卡片与日历视图，支持打卡备注、正负反馈音效、桌面小组件、年度热力图以及基于 Supabase 可自托管的零知识端到端加密同步（Habo Sync）。</sub> | `支持 iOS App Store、Google Play 与 F-Droid，或使用 Flutter SDK 执行 flutter run…` |
| 5 | [**Daily You**](https://github.com/Demizo/Daily_You) | 情绪图文与感恩日记 | `GitHub Repo` | 必看核心 | ⭐ 1.50k<br><sub>2026-12-25</sub> | 零广告、零账号、零订阅墙的开源离线每日情绪与图文日记应用，以极低记录门槛和高度开放的本地文件存储格式广受隐私社区推崇。<br><sub>💡 融合“每日一张生活快照 + 情绪打分 + Markdown 笔记”的轻量化记录体验，支持音视频/照片多附件、情绪波动统计图表、全文标签检索、加密自动备份及外部日记导入。</sub> | `可通过 F-Droid 或 GitHub Releases 安装 APK，或基于 Flutter 源码构建定制版本。` |
| 6 | [**StoryPad**](https://github.com/theachoem/storypad) | 情绪图文与感恩日记 | `GitHub Repo` | 必看核心 | ⭐ 1.08k<br><sub>2026-12-28</sub> | 基于 Flutter 的高颜值跨平台本地优先情绪与生活时间轴日记，完美平衡图文叙事质感、微交互情绪打分与零第三方服务器的数据隐私安全。<br><sub>💡 摒弃繁琐文件夹层级而采用沉浸式连续时间轴，内置情绪状态与活动标记、富文本排版、多图画廊、“那年今日”回忆推送、PIN/生物识别锁以及用户个人 Google Drive 私有备份。</sub> | `支持 iOS 与 Android 应用商店获取，或克隆仓库通过 Flutter 3.x 环境编译跨端包。` |
| 7 | [**Nightlio**](https://github.com/shirsakm/nightlio) | Daylio类微交互状态追踪 | `GitHub Repo` | 必看核心 | ⭐ 256<br><sub>2026-05-23</sub> | 明确对标海外付费榜霸主 Daylio 的开源自托管微交互情绪与活动追踪应用，是拆解“低阻力情绪打卡 + 活动标签归因”商业闭环的首选源码。<br><sub>💡 完整还原 5 级直觉化情绪打分、自定义睡眠/社交/生产力等活动归因标签、Markdown 补充日记、月历情绪色块与连击分析看板，后端采用极简本地 SQLite 存储。</sub> | `克隆仓库后执行 docker compose up -d 即可秒级启动私有化 Daylio 替代服务。` |
| 8 | [**Habitica (HabitRPG)**](https://github.com/HabitRPG/habitica) | 习惯养成与连击追踪 | `Platform` | 强烈推荐 | ⭐ 14.4k<br><sub>2026-12-21</sub> | 全球最具影响力的开源 RPG 游戏化习惯养成与任务管理平台，是研究习惯激励机制、社交监督与长线商业化留存的经典开源范本。<br><sub>💡 将正向/负向习惯、每日例行任务与待办事项映射为角色经验值、生命值、金币装备、宠物孵化与好友组队打怪机制，提供完整的 Node.js/Vue 服务端与双端原生仓库生态。</sub> | `可通过 Docker Compose 本地启动完整游戏化习惯服务栈，或直接参考其游戏化数值与激励循环设计。` |
| 9 | [**Table Habit (mhabit)**](https://github.com/FriesI23/mhabit) | 习惯养成与连击追踪 | `GitHub Repo` | 强烈推荐 | ⭐ 1.78k<br><sub>2026-12-27</sub> | 覆盖 Android、iOS、Windows、macOS、Linux 全平台的 Flutter 开源习惯追踪器，以高密度表格/热力图视图与原生 WebDAV 同步见长。<br><sub>💡 支持正向养成与负向戒断双模式智能评分、多维成长曲线与热力图展示、完全离线本地数据库以及标准 WebDAV 跨设备私有同步。</sub> | `支持从 GitHub Releases、F-Droid、App Store 下载全端安装包，或通过 Flutter 工具链构建六端目标产物。` |
| 10 | [**Track & Graph**](https://github.com/SamAmco/track-and-graph) | 量化自我与可视化组件 | `GitHub Repo` | 强烈推荐 | ⭐ 674<br><sub>2026-12-13</sub> | 面向进阶量化自我（Quantified Self）人群的高自由度开源个人数据追踪与统计图表建模应用，支持零云端依赖的复杂身心指标交叉分析。<br><sub>💡 支持一键打卡、数值量表、时长计时等多种采集控件，独创可视化数据管道与 Lua 自定义脚本计算，可在纯离线环境下自由组合出任意情绪、症状、咖啡因摄入与习惯的相关性图表。</sub> | `可通过 F-Droid、Google Play 安装，或克隆 Kotlin 源码工程定制专属量化追踪客户端。` |
| 11 | [**Nomie 6 OSS**](https://github.com/open-nomie/nomie6-oss) | 量化自我与可视化组件 | `GitHub Repo` | 强烈推荐 | ⭐ 589<br><sub>2025-10-22</sub> | 极具传奇色彩的开源隐私生活追踪器（Life & Mood Tracker）PWA，其模块化一键微交互面板设计深刻影响了众多现代状态记录应用。<br><sub>💡 首创高度可配置的微交互 Tracker 按钮面板（单次点击、计分器、情绪范围滑块、计时器及组合动态语法 #tag(value)），支持纯浏览器 IndexedDB / CouchDB 同步…</sub> | `基于 Svelte 构建为静态 PWA，可执行 npm install && npm run dev 本地运行或零后端部署至任意静态托管平…` |
| 12 | [**Presently**](https://github.com/alisonthemonster/Presently) | 情绪图文与感恩日记 | `GitHub Repo` | 强烈推荐 | ⭐ 420<br><sub>2026-12-14</sub> | 专注于正向心理学的开源隐私感恩日记应用，通过极简每日三件感恩小事引导与温暖视觉主题，树立了垂直感恩日记品类的开源标杆。<br><sub>💡 采用 Kotlin MVVM 现代架构，内置每日感恩写作启发提示（Prompts）、里程碑连击徽章、数十套极简美学色彩主题、生物识别解锁、本地离线存储与一键 CSV 导出。</sub> | `可通过 Google Play / GitHub Releases 获取，或使用 Android Studio 导入 Gradle 工程构…` |
| 13 | [**FreeCBT**](https://github.com/erosson/freecbt) | 情绪图文与感恩日记 | `GitHub Repo` | 强烈推荐 | ⭐ 162<br><sub>2026-01-09</sub> | 基于认知行为疗法（CBT）三栏技术的跨平台开源情绪自助与思维重构日记，为情绪追踪产品提供科学的心理干预闭环范式。<br><sub>💡 继承经典开源项目 Quirk 理念并持续维护，聚焦“捕捉自动负面想法—识别认知扭曲标签—重构理性替代思维”的极简三步微交互，全部心理数据严格保留在终端本地。</sub> | `基于 Expo / React Native 构建，执行 npm install && npx expo start 即可在 iOS、An…` |
| 14 | [**Pixy Mood Tracker**](https://github.com/mrzmyr/pixy-mood-tracker-app) | Daylio类微交互状态追踪 | `GitHub Repo` | 强烈推荐 | ⭐ 162<br><sub>2026-12-25</sub> | 采用 MIT 协议开源的跨端离线“像素年历（Year in Pixels）”微交互情绪追踪应用，精准复刻海外极简色块情绪日记的高留存视觉美学。<br><sub>💡 以极简色彩格子直观呈现一整年的情绪起伏（Year in Pixels），拒绝账号注册、云端遥测与繁杂 AI 噱头，支持毫秒级微交互记录及 JSON/CSV 完整数据导出。</sub> | `基于 React Native 与 Expo 构建，支持 iOS/Android 本地编译运行。` |
| 15 | [**Journiv**](https://github.com/journiv/journiv-app) | Daylio类微交互状态追踪 | `Platform` | 前沿追踪 | ⭐ 1.30k<br><sub>2026-12-29</sub> | 自托管隐私日记与全维生活状态追踪平台，原生兼容 Daylio 数据迁移并将快节奏微交互情绪打卡与深度长文复盘有机融合。<br><sub>💡 集深度富文本媒体日记、Daylio 式快速情绪与活动打卡、个人目标追踪于一体，特别是原生支持一键导入 Daylio 历史导出文件，打通商业软件向私有化迁移的闭环。</sub> | `支持通过 Docker 容器化部署至个人 NAS 或家庭服务器，通过响应式 Web/PWA 多端访问。` |
| 16 | [**PulseLog**](https://github.com/twaslowski/pulselog) | Daylio类微交互状态追踪 | `GitHub Repo` | 前沿追踪 | ⭐ 0<br><sub>2026-06-29</sub> | 聚焦“情绪×习惯相关性洞察”的低摩擦开源状态追踪器，为下一代身心健康应用的数据归因看板设计提供了清晰范本。<br><sub>💡 将每日极简情绪滑块评分与自定义行为/习惯开关进行自动交叉统计，生成直观的相关性可视化图表，帮助用户用真实个人数据验证哪些习惯真正改善了心理状态。</sub> | `可参考仓库文档通过 Docker 自托管部署或本地编译运行前后端服务。` |
| 17 | [**jrnl**](https://github.com/jrnl-org/jrnl) | 情绪图文与感恩日记 | `Tool` | 进阶扩展 | ⭐ 7.39k<br><sub>2026-12-26</sub> | 面向极客与文字工作者的命令行隐私加密日记与心智闪念采集工具，以自然语言时间解析和纯文本永恒可读性成为 CLI 自省工具标杆。<br><sub>💡 支持一行命令极速记录当下思绪（如 jrnl yesterday: Felt energized @running），内置 AES 军用级加密、多日记本隔离、@标签情绪/事件统计以及 JSO…</sub> | `通过 pipx install jrnl 或 brew install jrnl 一键安装，适合极客与开发者无缝嵌入日常工作流。` |
| 18 | [**Cal-Heatmap**](https://github.com/wa0x6e/cal-heatmap) | 量化自我与可视化组件 | `SDK/Library` | 进阶扩展 | ⭐ 3.13k<br><sub>2026-12-18</sub> | 专注构建 GitHub / HabitKit 风格时序日历热力图与“像素年历”的模块化 JavaScript 可视化组件库，是习惯连击视觉反馈的核心前端利器。<br><sub>💡 零框架耦合且支持 TypeScript 与插件扩展（Tooltip、Legend、Calendar Label），可灵活渲染年度连续网格、月度分块色盘及多级色彩映射，完美适配 Web/混合…</sub> | `通过 npm install cal-heatmap 引入前端或混合应用工程即可快速定制高颜值打卡热力图。` |
| 19 | [**Awesome Quantified Self**](https://github.com/woop/awesome-quantified-self) | 量化自我与可视化组件 | `Awesome List` | 进阶扩展 | ⭐ 2.83k<br><sub>2026-07-06</sub> | 量化自我（Quantified Self）与个人健康分析领域最权威的开源生态全景索引，涵盖软硬件追踪器、聚合平台与开放协议。<br><sub>💡 系统梳理情绪与心理追踪、习惯养成、时间日志、睡眠与心率穿戴硬件、个人数据聚合仪表盘及学术研究社区，便于产品架构师全景式扫描竞品与数据接口生态。</sub> | `直接在线浏览 Markdown 分类目录，用于跨领域传感器对接与自我追踪产品功能矩阵调研。` |
| 20 | [**Easy Diary**](https://github.com/hanjoongcho/aaf-easydiary) | 情绪图文与感恩日记 | `GitHub Repo` | 进阶扩展 | ⭐ 565<br><sub>2026-12-29</sub> | 功能完备的离线优先 Android 开源图文与情绪符号日记应用，展示了传统日记向结构化情绪统计与高度可定制主题演进的完整工程实践。<br><sub>💡 采用 Jetpack Compose 现代化重构，内置数十种精细化情绪与天气生活图标、情绪分布饼图与时序统计、日历/时间轴双视图、Markdown 渲染及本地/云端加密备份。</sub> | `支持 F-Droid 与 Google Play 下载，或通过 Android Studio 编译源码学习其丰富的图表与主题架构。` |
| 21 | [**HabitFlow**](https://github.com/Rektoooooo/HabitFlow) | 习惯养成与连击追踪 | `GitHub Repo` | 进阶扩展 | ⭐ 2<br><sub>2026-01-23</sub> | 基于 SwiftUI 与 SwiftData 构建的现代原生 iOS 开源习惯追踪应用，适合作为 Apple 生态小组件与手表联动架构的参考源码。<br><sub>💡 采用纯正 Apple 原生设计语言（SwiftUI + SwiftData），完整实现连击统计分析、iOS 主屏幕交互小组件（WidgetKit）以及 Apple Watch 独立腕上打卡…</sub> | `使用 Xcode 打开工程并配置签名即可编译部署至 iPhone 与 Apple Watch 真机。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 端侧小模型（On-Device SLM）零数据出域的情绪模式洞察、周报生成与温和苏格拉底式 CBT 追问
- [ ] 被动生物与数字表型（Digital Phenotyping）融合：打通 Apple HealthKit / Health Connect（HRV、睡眠分期）与 ActivityWatch 屏幕注意力的无感心理预警
- [ ] 零知识证明与端到端加密同步（Local-First CRDT + E2EE / WebDAV / Nostr）取代传统中心化 SaaS 账号墙
- [ ] 锁屏实时活动（Live Activities）、交互式桌面小组件（Interactive Widgets）与智能手表 1 秒微交互盲打记录
- [ ] 反焦虑（Anti-Guilt）弹性习惯算法：从刚性连续打卡（Streak）向弹性动量评分与身心能量自适应配额演进
- [ ] 开放个人情绪与习惯数据交换标准：兼容 Daylio / Loop CSV 与 JSON 的跨应用无损迁移及联邦化个人生活图谱

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
