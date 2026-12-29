# 03. 睡眠节律、HRV 心率变异性分析与 Apple Health / Health Connect 集成

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-emotional-wellness-pettech/#cat=sleep-circadian-healthkit) · [📥 待补充留空区](../BACKLOG.md)

> 面向 Whoop、Oura、AutoSleep 与 Rise 类消费级睡眠恢复与压力管理产品的全栈开源技术图谱：涵盖 React Native / Flutter / Swift 接入 Apple HealthKit 与 Google Health Connect 的端侧健康总线插件、基于 NeuroKit2 与 HeartPy 的 PPG/R-R 间期去噪及 HRV 自主神经恢复算法、基于 Arcascope 与 pyActigraphy 的昼夜节律光照相位建模与晨光/蓝光干预工具，以及多穿戴设备自托管聚合中台与本地优先 AI MCP Server。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **17,980** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、赛道商业逻辑与产品架构演进
以 **Whoop、Oura、AutoSleep、Athlytic、Rise** 为代表的新一代消费级健康恢复与睡眠节律应用，正从“被动图表看板”向“自主神经恢复评估 + 昼夜节律主动行为干预”演进。其核心壁垒不在于重复造硬件，而在于依托智能手表（Apple Watch、Pixel/Galaxy Watch、Garmin）高频生理传感数据，构建**“端侧健康总线采集 → 生理信号去噪与个性化基线建模 → 昼夜节律相位推演与光照提醒”**的闭环体验。

### 二、跨平台集成与双端指标鸿沟（SDNN vs. RMSSD）
在移动端接入层，React Native 生态首选 `@kingstinct/react-native-healthkit`（基于 Nitro Modules 高性能绑定）搭配 `matinzd/react-native-health-connect`；Flutter 生态则以 DTU 维护的 `carp-health-flutter` 统一双端接口。产品架构中最大的工程陷阱在于**双端 HRV 口径差异**：Apple HealthKit 默认计算 `heartRateVariabilitySDNN`（易受日间交感活动干扰），高阶恢复类应用需读取底层 `HKHeartbeatSeriesSample` 逐搏 R-R 间期自行解算副交感神经敏感指标 **RMSSD**，从而与 Android Health Connect 原生提供的 `HeartRateVariabilityRmssdRecord` 对齐。同时，采样窗口应锚定**慢波深睡期（SWS）或晨醒前静息窗口**，结合静息心率（RHR）、呼吸率与手腕夜间体温偏移，采用 14~60 天滚动指数移动平均（EMA）与个体内 Z-Score 归一化，消除不同用户先天生理基线差异。

### 三、HRV 信号算法、昼夜节律模型与光照干预闭环
在算法与后端层，`NeuroKit2`、`HeartPy` 与 `hrv-analysis` 构成了异位心搏（Ectopic Beats）插值修复、PPG 伪影滤除与时频/非线性熵值提取的标准工具链。在睡眠节律维度，可通过 `pyActigraphy` 计算睡眠规律性指数（SRI），并引入 `Arcascope/circadian` 的 Kronauer-Jewett 光照相位响应微分方程模型，融合 Apple Watch `timeInDaylight`（户外日照时长）、`SunCalc` 本地太阳高度角及 `luox` 黑视蛋白等效日光照度（Melanopic EDI），精准推算用户核心体温最低点（CBTmin），在晨起黄金补光窗口与睡前蓝光敏感期触发动态提醒，并通过 `Open Wearables` 或本地优先的 `quantified-self-mcp` 安全赋能个性化 AI 睡眠恢复教练。

## ⚡ 实操落地路线

1. 端侧双平台总线接入：使用 @kingstinct/react-native-healthkit 与 react-native-health-connect（或 Flutter health 插件）申请最小化细粒度权限，通过后台观察者与 Changes Token 增量同步睡眠分期、HRV、静息心率、夜间腕温及户外日照时长 (timeInDaylight)。
2. 多源去重与跨平台口径对齐：建立数据源优先级仲裁规则避免多 App 重复记账；在 iOS 端解析 HKHeartbeatSeriesSample 逐搏 R-R 间期计算夜间 RMSSD，与 Android Health Connect 的 RMSSD 记录统一量纲。
3. 生理伪影清洗与滚动基线建模：基于 NeuroKit2 与 hrv-analysis 剔除异位搏动和 PPG 运动伪影，优先截取深睡期或晨醒前静息窗口指标，建立 14~60 天个体滚动 EMA 基线与 Z-Score 恢复度评分模型（融合 lnRMSSD、RHR、睡眠债与睡眠效率）。
4. 昼夜节律相位推演与光照行为干预：结合 pyActigraphy 评估睡眠规律性指数 (SRI)，将睡眠起止时刻、环境光照历史与 SunCalc 本地太阳高度角输入 Arcascope 生物钟微分方程模型，动态推算 CBTmin 与 DLMO，推送晨间户外阳光暴露提醒、咖啡因截止时刻与夜间蓝光规避/智能家居调光指令。
5. 聚合中台沉淀与本地 AI 教练闭环：通过自托管 Open Wearables 整合 Garmin/Oura/Whoop 等外部生态数据，或借助本地优先的 quantified-self-mcp 在端侧 SQLite 上暴露带证据置信度约束的健康上下文，驱动 LLM 生成每日训练强度与睡眠恢复行动建议。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Wearables["智能穿戴与环境传感层"]
        AW["Apple Watch / iOS 传感器"]
        GW["Android Watch / Oura / Garmin"]
        SUN["GPS 太阳高度角 (SunCalc)"]
    end
    subgraph MobileBus["端侧健康总线与跨平台桥接"]
        HK["Apple HealthKit (SDNN / BeatSeries / Daylight)"]
        HC["Android Health Connect (RMSSD / SleepSession)"]
        BRIDGE["RN HealthKit & Health Connect / Flutter Health"]
    end
    subgraph SignalEngine["生理信号与节律建模引擎"]
        CLEAN["R-R 去噪与伪影修复 (NeuroKit2 / HeartPy)"]
        BASE["60天滚动基线归一化 (RMSSD / RHR / 腕温)"]
        CIRC["昼夜起搏器与 SRI 模型 (Arcascope / pyActigraphy)"]
    end
    subgraph ActionLoop["恢复评估与光照干预闭环"]
        SCORE["每日压力负荷与睡眠恢复评分"]
        LIGHT["CBTmin 相位推演与晨光/避蓝光提醒"]
        AIMCP["统一聚合 API 与 AI 教练 (Open Wearables / MCP)"]
    end
    AW --> HK
    GW --> HC
    HK --> BRIDGE
    HC --> BRIDGE
    BRIDGE --> CLEAN
    CLEAN --> BASE
    BRIDGE --> CIRC
    SUN --> CIRC
    BASE --> SCORE
    CIRC --> LIGHT
    SCORE --> AIMCP
    LIGHT --> AIMCP
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Open Wearables**](https://github.com/the-momentum/open-wearables) | 穿戴设备聚合中台与 AI MCP | `Platform` | 必看核心 | ⭐ 2.96k<br><sub>2026-12-29</sub> | 开源自托管的多穿戴设备健康数据统一聚合平台，是 Terra、Vital、Rook 等高昂商业穿戴聚合 API 的高性价比开源替代方案。<br><sub>💡 支持 Docker 一键私有化部署（满足 HIPAA/GDPR 数据主权合规）；将 Apple Health、Google Health Connect、Whoop、Oura、Garmin…</sub> | `git clone https://github.com/the-momentum/open-wearables.git && cd op…` |
| 2 | [**NeuroKit2**](https://github.com/neuropsychology/NeuroKit) | HRV 与生理压力信号分析 | `SDK/Library` | 必看核心 | ⭐ 2.49k<br><sub>2026-12-28</sub> | 神经生理信号处理与心率变异性 (HRV) 分析领域最权威的开源 Python 工具箱，是构建 Whoop / Athlytic 类压力负荷与自主神经恢复算法的核心引擎。<br><sub>💡 支持 ECG、PPG (智能手表光电脉搏波)、EDA、RSP、EEG 等多模态生理信号滤波与峰值检测；一行代码计算超过 100 项 HRV 指标（时域 RMSSD/SDNN/pNN50、频…</sub> | `pip install neurokit2` |
| 3 | [**@kingstinct/react-native-healthkit**](https://github.com/kingstinct/react-native-healthkit) | 移动端 HealthKit & Health Connect 集成 | `SDK/Library` | 必看核心 | ⭐ 723<br><sub>2026-12-23</sub> | React Native 生态性能最强、类型最完备的现代 Apple HealthKit 集成库，是构建 iOS 端睡眠恢复与生理追踪应用的首选方案。<br><sub>💡 基于 Nitro Modules 构建的高性能零桥接损耗原生绑定；完整支持 TypeScript 严格类型与 Expo Config Plugin；覆盖睡眠阶段、HRV (SDNN)、逐搏…</sub> | `npm install @kingstinct/react-native-healthkit react-native-nitro-mod…` |
| 4 | [**react-native-health-connect**](https://github.com/matinzd/react-native-health-connect) | 移动端 HealthKit & Health Connect 集成 | `SDK/Library` | 必看核心 | ⭐ 429<br><sub>2026-12-23</sub> | React Native 对接 Android 系统级健康中枢 Google Health Connect 的事实标准库，通常与 react-native-healthkit 配对实现跨平台双端覆盖。<br><sub>💡 完整适配 React Native 新架构 (TurboModules) 与 Expo 配置插件；原生封装 SleepSessionRecord (含 8 种睡眠阶段)、HeartRate…</sub> | `npm install react-native-health-connect` |
| 5 | [**Flutter Health Plugin (carp-health-flutter)**](https://github.com/carp-dk/carp-health-flutter) | 移动端 HealthKit & Health Connect 集成 | `SDK/Library` | 必看核心 | ⭐ 45<br><sub>2026-11-20</sub> | 丹麦技术大学哥本哈根研究平台维护的 Flutter 官方生态级健康插件 (pub.dev/packages/health)，广泛用于临床数字疗法与消费级穿戴健康 App。<br><sub>💡 单一 Dart API 抹平 iOS HealthKit 与 Android Health Connect 底层差异；支持睡眠分期 (REM/Deep/Light/Awake)、HRV、心…</sub> | `flutter pub add health` |
| 6 | [**Arcascope Circadian**](https://github.com/Arcascope/circadian) | 睡眠分期与昼夜节律光照工具 | `SDK/Library` | 必看核心 | ⭐ 18<br><sub>2026-11-11</sub> | 由密歇根大学生物数学团队创立的 Arcascope 开源的人体昼夜节律生物钟数学建模库，是构建 Rise / Timeshifter 类节律能量预测与光照提醒引擎的黄金底座。<br><sub>💡 完整实现 Forger99、Jewett99 (Kronauer 光照相位响应微分方程)、Hannay19 群体起搏器模型及两过程睡眠稳态模型；可根据穿戴设备采集的光照与睡眠历史推算核心体…</sub> | `pip install circadian` |
| 7 | [**Android Health Connect Developer Guides**](https://developer.android.com/health-and-fitness/guides/health-connect) | 官方平台规范与架构指南 | `Guide` | 必看核心 | —<br><sub>官方持续更新 (Android 14/…</sub> | Android 系统级健康与健身数据总线官方开发指南，规范了三星、Pixel、Oura、Garmin 等生态应用在 Android 端共享睡眠与 RMSSD 数据的统一架构。<br><sub>💡 完整规范 SleepSessionRecord 及其嵌套阶段、HeartRateVariabilityRmssdRecord (夜间副交感 HRV 黄金指标)、RestingHeartRa…</sub> | `Android Studio 引入 androidx.health.connect:connect-client 并在 AndroidMa…` |
| 8 | [**Apple HealthKit Official Documentation**](https://developer.apple.com/documentation/healthkit) | 官方平台规范与架构指南 | `Guide` | 必看核心 | —<br><sub>官方持续更新 (iOS 17/18+…</sub> | Apple 官方 HealthKit 开发者架构文档，是设计 iOS 与 Apple Watch 睡眠阶段、HRV、夜间腕温及户外日照时长采集逻辑的权威准绳。<br><sub>💡 详述 HKCategoryValueSleepAnalysis (InBed/Awake/Core/Deep/REM 睡眠分期)、heartRateVariabilitySDNN、HKHe…</sub> | `在 Xcode Target 开启 HealthKit Capability 并配置 NSHealthShareUsageDescript…` |
| 9 | [**SunCalc**](https://github.com/mourner/suncalc) | 睡眠分期与昼夜节律光照工具 | `SDK/Library` | 强烈推荐 | ⭐ 3.53k<br><sub>2026-12-29</sub> | 极轻量级 JavaScript 太阳位置、高度角与昼夜晨昏相位计算库，广泛用于昼夜节律光照提醒 App 的本地日照窗口推算。<br><sub>💡 包体积仅数 KB 且零外部依赖；传入经纬度与时间戳即可在毫秒级解算天文晨光、日出黄金低角度阳光窗口 (Golden Hour)、太阳正午高度角及日落暮光时刻，完美支撑移动端离线晨间户外日照…</sub> | `npm install suncalc` |
| 10 | [**HeartPy (Python Heart Rate Analysis Toolkit)**](https://github.com/paulvangentcom/heartrate_analysis_python) | HRV 与生理压力信号分析 | `SDK/Library` | 强烈推荐 | ⭐ 1.16k<br><sub>2025-12-30</sub> | 专为真实自然场景与智能手表高噪 PPG 光电脉搏波信号打造的心率与 HRV 分析 Python 库。<br><sub>💡 针对腕戴式光学心率传感器在运动、日常活动中的高频噪声与基线漂移进行了专门优化；内置动态滚动均值峰值检测、伪影脉冲剔除、HRV 核心参数提取及从脉搏波包络反推呼吸率的功能。</sub> | `pip install heartpy` |
| 11 | [**YASA (Yet Another Spindle Algorithm)**](https://github.com/raphaelvallat/yasa) | 睡眠分期与昼夜节律光照工具 | `SDK/Library` | 强烈推荐 | ⭐ 607<br><sub>2026-10-25</sub> | 加州大学伯克利分校睡眠科学中心出品的高性能自动化睡眠分期与睡眠宏观/微观结构统计 Python 工具包。<br><sub>💡 提供经过数千小时临床多导睡眠图训练的 LightGBM 自动五阶段睡眠分期器 (Wake/N1/N2/N3/REM)、睡眠周期统计指标计算（睡眠潜伏期、睡眠效率、WASO、各期占比）以及慢…</sub> | `pip install yasa` |
| 12 | [**hrv-analysis**](https://github.com/Aura-healthcare/hrv-analysis) | HRV 与生理压力信号分析 | `SDK/Library` | 强烈推荐 | ⭐ 466<br><sub>2026-11-10</sub> | 专注于离散 R-R / NN 间期序列异常点剔除、异位搏动修复与时频域 HRV 特征提取的轻量级 Python 库。<br><sub>💡 提供工业级 R-R 间期清洗流水线：支持生理上下限阈值过滤、异位心搏 (Ectopic Beats) 检测（Malik、Karlsson、Kamath 等准则）及线性/三次样条插值修复，避…</sub> | `pip install hrv-analysis` |
| 13 | [**pyActigraphy**](https://github.com/ghammad/pyActigraphy) | 睡眠分期与昼夜节律光照工具 | `SDK/Library` | 强烈推荐 | ⭐ 170<br><sub>2026-10-30</sub> | 开源腕部加速度计体动记录 (Actigraphy) 与长周期昼夜活动-静息节律、睡眠规律性分析标杆 Python 库。<br><sub>💡 原生支持 Cole-Kripke、Sadeh、Scripps 等经典腕部体动睡眠-觉醒判别算法；内置日间稳定性 (IS)、日内变异性 (IV)、相对振幅 (RA) 及睡眠规律性指数 (SR…</sub> | `pip install pyActigraphy` |
| 14 | [**Stanford SpeziHealthKit**](https://github.com/StanfordSpezi/SpeziHealthKit) | 移动端 HealthKit & Health Connect 集成 | `SDK/Library` | 强烈推荐 | ⭐ 40<br><sub>2026-12-23</sub> | 斯坦福大学开源的医疗级 Swift HealthKit 数据采集与后台同步框架，为原生 iOS / watchOS 睡眠与恢复类应用提供了生产级可靠性范本。<br><sub>💡 采用现代 Swift Concurrency 与 SwiftUI 声明式语法配置后台持久健康数据采集 (CollectSamples)；内置 HKAnchoredObjectQuery 断…</sub> | `Swift Package Manager 引入 https://github.com/StanfordSpezi/SpeziHealth…` |
| 15 | [**quantified-self-mcp**](https://github.com/Thecimal/quantified-self-mcp) | 穿戴设备聚合中台与 AI MCP | `MCP Server` | 前沿追踪 | ⭐ 45<br><sub>2026-12-29</sub> | 本地优先 (Local-First) 的个人穿戴健康与睡眠恢复数据 MCP Server，让 AI 智能体在零云端隐私泄露前提下担任个性化睡眠与 HRV 恢复教练。<br><sub>💡 支持 Apple Health、Health Connect、Whoop、Oura、Garmin、Fitbit 多源数据自动汇入本地 SQLite；保留完整数据源溯源元数据，并内置证据置信…</sub> | `克隆仓库后配置至 Claude Desktop / Cursor / Antigravity MCP 客户端读取本地 SQLite 健康库` |
| 16 | [**luox (CIE α-opic & Melanopic Light Calculator)**](https://github.com/luox-app/luox) | 睡眠分期与昼夜节律光照工具 | `Tool` | 前沿追踪 | ⭐ 19<br><sub>2024-04-02</sub> | 获国际照明委员会 (CIE) 官方背书的开源非视觉光生物效应与黑视蛋白昼夜节律光照剂量计算工具。<br><sub>💡 严格遵循国际照明委员会 CIE S 026/E:2018 标准，将环境光谱转化为刺激人眼 ipRGC 非视觉感光细胞的黑视蛋白等效日光照度 (Melanopic EDI)，可用于校验屏幕蓝…</sub> | `git clone https://github.com/luox-app/luox.git && npm install && npm…` |
| 17 | [**Adaptive Lighting for Home Assistant**](https://github.com/basnijholt/adaptive-lighting) | 睡眠分期与昼夜节律光照工具 | `GitHub Repo` | 进阶扩展 | ⭐ 3.65k<br><sub>2026-12-28</sub> | 智能家居领域最成熟的开源昼夜节律自适应照明控制引擎，打通数字睡眠监测到物理空间光照自动干预的最后一公里。<br><sub>💡 依据当地太阳高度角实时平滑调节全屋智能灯具的色温 (Kelvin) 与亮度曲线，内置睡眠极暗红橙光模式与手动接管自动暂停检测，可与穿戴设备睡眠就绪状态联动打造节律友好型物理睡眠环境。</sub> | `通过 Home Assistant HACS 搜索安装 Adaptive Lighting 或克隆 basnijholt/adaptive…` |
| 18 | [**react-native-health**](https://github.com/agencyenterprise/react-native-health) | 移动端 HealthKit & Health Connect 集成 | `SDK/Library` | 进阶扩展 | ⭐ 1.16k<br><sub>2026-04-27</sub> | 经典的 React Native Apple HealthKit 桥接库，适合维护传统 React Native 架构项目或快速验证基础睡眠与心率读取原型。<br><sub>💡 覆盖心率、HRV、静息心率、睡眠分析样本、步数、血氧与体能训练等常用 HealthKit 指标读写，配套完整的观察者回调示例与存量生态教程。</sub> | `npm install react-native-health` |
| 19 | [**pyHRV**](https://github.com/PGomes92/pyhrv) | HRV 与生理压力信号分析 | `SDK/Library` | 进阶扩展 | ⭐ 343<br><sub>2026-06-17</sub> | 符合欧洲心脏病学会与北美起搏电生理学会 HRV 指南标准的模块化 Python 频谱与非线性心率变异性工具包。<br><sub>💡 支持无需均匀重采样的 Lomb-Scargle 周期图谱分析（极契合消费级穿戴设备非均匀采样与丢包数据）、Welch 与自回归频谱估计、三角形指数及高质量庞加莱散点椭圆可视化报告导出。</sub> | `pip install pyhrv` |
| 20 | [**Systole**](https://github.com/embodied-computation-group/systole) | HRV 与生理压力信号分析 | `SDK/Library` | 进阶扩展 | ⭐ 96<br><sub>2026-10-14</sub> | 面向心脏信号同步、PPG/ECG 伪影精准校正与呼吸心率生物反馈评估的认知生理学 Python 库。<br><sub>💡 内置基于子空间重构的高精度错拍、漏拍与额外搏动自动检测纠正算法；支持实时呼吸-心率相干性 (HRV Biofeedback) 与瞬时心率应激曲线分析，非常适合冥想与呼吸引导减压场景。</sub> | `pip install systole` |
| 21 | [**@capgo/capacitor-health**](https://github.com/Cap-go/capacitor-health) | 移动端 HealthKit & Health Connect 集成 | `SDK/Library` | 进阶扩展 | ⭐ 35<br><sub>2026-12-28</sub> | 适用于 Ionic 与 Capacitor 跨平台混合应用的双端健康数据桥接插件，让现代 Web 前端团队能低成本接入原生穿戴生理指标。<br><sub>💡 面向 Web / Hybrid 技术栈提供统一的 TypeScript 强类型接口；封装 iOS Apple HealthKit 与 Android Health Connect 的细粒度…</sub> | `npm install @capgo/capacitor-health && npx cap sync` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] Apple HealthKit HKHeartbeatSeriesSample 原始逐搏 R-R 间期提取以统一 iOS (默认 SDNN) 与 Android Health Connect (原生 RMSSD) 的跨平台副交感恢复口径
- [ ] 结合 Apple Watch 环境光传感器 timeInDaylight 指标与 CIE S 026 黑视蛋白等效日光照度 (Melanopic EDI) 的全天候非视觉光照剂量量化闭环
- [ ] 融合夜间手腕皮肤温度偏移 (Sleeping Wrist Temperature)、呼吸率与慢波睡眠期 HRV 滚动 Z-Score 基线的亚临床感染/过度训练早期预警算法
- [ ] 基于端侧小型生理时序基础模型 (On-Device Wearable Foundation Models) 的零样本睡眠分期修正、压力负荷推断与昼夜相位漂移预测
- [ ] Android 15/16 Health Connect 后台历史数据读取权限演进及智能戒指 (Oura / Samsung Galaxy Ring / Ultrahuman) 多源睡眠记录自动去重冲突仲裁机制
- [ ] 基于本地优先 (Local-First) SQLite 与 Model Context Protocol (MCP) 的零隐私外泄个人量化自我 AI 睡眠与节律教练架构

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
