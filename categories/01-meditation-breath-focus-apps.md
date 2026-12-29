# 01. 开源冥想、呼吸调节、番茄专注与白噪音治愈微应用源码

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-emotional-wellness-pettech/#cat=meditation-breath-focus-apps) · [📥 待补充留空区](../BACKLOG.md)

> 深度收录 GitHub 上经过核实的高颜值开源冥想引导、呼吸节律动画（Box/4-7-8 呼吸）、番茄与心流专注计时、多轨环境白噪音与双耳节拍混音微应用及底层 Web Audio 声学引擎，全面覆盖 Flutter、React Native、Tauri、SwiftUI、WinUI、GTK4 与现代 PWA 架构范本。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **99,939** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、赛道演进与产品哲学：从“工具计时”走向“多感官微疗愈空间”
在数字过载与注意力高度碎片化的当下，消费级健康（Digital Wellness）与专注力软件正经历从单一倒计时工具向**“多感官微疗愈工作空间”**的范式跃迁。商业市场中 Calm、Headspace、Endel 与 Tide 验证了高频刚需，但也普遍伴随高昂订阅墙、账号强制绑定与行为遥测；而以 **Medito**、**Moodist**、**Breathly**、**Pomatez** 为代表的开源阵营，凭借“本地优先（Local-First）、零隐私追踪、极简流体美学”，构建出可直接对标商业旗舰的高完成度开源架构范本。

### 二、四大核心子域与主流技术栈格局
1. **引导式正念与呼吸动力学（Meditation & Breathwork）**：移动端以 `Flutter`（Medito、justBreathe）和 `React Native`（Breathly）为主力。核心工程难点在于**生理调息四相状态机**（吸气-屏息-呼气-屏息的非线性缓动曲线）、60/120fps 几何花瓣或圆环缩放动效，以及视觉帧与触觉振动反馈（Haptics）的毫秒级对齐。
2. **多轨环境白噪音与脑波合成（Ambient Sound & Binaural Beats）**：桌面端呈现鲜明的原生美学分化——Linux `GTK4/Libadwaita`（Blanket）、Apple `SwiftUI`（Blankie）、Windows `WinUI`（Ambie）各树标杆；Web 端则以 `Astro/React`（Moodist）配合 `Web Audio API`（Tone.js / Howler.js）实现 80+ 声道无缝循环混音及实时有色噪声（白/粉/棕噪声）、双耳节拍程序化合成，彻底摆脱大体积音频带宽束缚。
3. **番茄工作流与心流计时（Pomodoro & Flow Timers）**：跨平台桌面架构正加速从传统 `Electron`（Super Productivity、Pomotroid）向低内存高能效的 `Tauri`（Pomatez）与 `Compose Multiplatform`（Goodtime）迁移，并在固定番茄周期外引入“心流正计时动态攒休息额度”双模式。
4. **防倦怠微休息守护（Mindful Break Daemons）**：以 Stretchly、BreakTimer 为代表，依托系统级键鼠空闲检测（Idle Detection）与全屏会议/视频免打扰感知，实现不粗暴打断心流的柔性呼吸伸展干预。

### 三、治愈系微应用架构设计黄金准则
打造高留存治愈微应用的核心在于**“低认知负荷 UI + 无缝声学包络 + 离线零延迟”**：音频启停与睡眠定时必须采用指数增益包络平滑淡入淡出以消除咔哒爆音；后台倒计时须基于单调时钟差值校准浏览器或系统休眠节流偏差；并通过 PWA Service Worker 或原生本地库实现断网即开即用。

## ⚡ 实操落地路线

1. 选定跨端轻量化载体：Web/PWA 优先采用 Astro + React（参考 Moodist）或 Nuxt（参考 FocusTide）；轻量桌面常驻优先采用 Tauri（参考 Pomatez）或平台原生 SwiftUI/WinUI/GTK4；移动端采用 Flutter（参考 Medito）或 React Native（参考 Breathly）。
2. 构建高精度节律与呼吸状态机：基于系统单调时间戳（Monotonic Clock / Web Worker）实现抗后台休眠节流的番茄倒计时与心流正计时引擎，并封装可配置四相周期（如 4-7-8、4-4-4-4 方形呼吸）的状态流转控制器。
3. 实现流体动力学视觉与多感官对齐：使用硬件加速 SVG/Canvas 或 Flutter CustomPainter 绘制非线性缓动呼吸花瓣/圆环动效，在相位切换拐点同步触发移动端触觉反馈（Haptics）与柔和颂钵提示音。
4. 搭建双模声学混音与合成管线：引入 Howler.js 管理自然采样音效的多轨无缝循环与独立滑块混音，结合 Tone.js / Web Audio API 实时程序化合成白/粉/棕色滤波噪声与双耳节拍，并用指数音量包络实现无爆音睡眠淡出。
5. 落地本地优先存储与系统级感知：采用 IndexedDB / SQLite 纯本地持久化混音预设与专注热力图（零云端遥测），集成 Screen Wake Lock 防止呼吸练习息屏，并在桌面端接入系统空闲检测（Idle Detection）与全屏免打扰策略。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph UI["交互与感官呈现层"]
        A1["呼吸动力学动画 (花瓣/圆环缓动)"]
        A2["极简专注计时 UI (悬浮球/托盘进度)"]
        A3["多轨声景混音台 (独立滑块/场景预设)"]
    end
    subgraph CORE["核心状态与节律调度层"]
        B1["生理调息四相状态机 (Box / 4-7-8)"]
        B2["抗节流单调时钟引擎 (番茄倒计时 / 心流正计时)"]
        B3["系统空闲与全屏免打扰感知 (Idle Detector)"]
    end
    subgraph AUDIO["声学合成与多维反馈层"]
        C1["Web Audio 程序化有色噪声与双耳节拍 (Tone.js)"]
        C2["多声道无缝循环混音与平滑包络淡出 (Howler.js)"]
        C3["触觉振动同步与空间声场 (Haptics / Spatial)"]
    end
    subgraph DATA["本地优先存储与生态联动"]
        D1["零追踪离线存储与音频缓存 (SQLite / IndexedDB)"]
        D2["专注热力图统计与智能环境联动 (Shortcuts / WebHook)"]
    end
    UI --> CORE
    CORE --> AUDIO
    CORE --> DATA
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Super Productivity**](https://github.com/super-productivity/super-productivity) | 高颜值番茄钟与心流计时 | `GitHub Repo` | 必看核心 | ⭐ 25.0k<br><sub>2026-12-29</sub> | 基于 Angular 与 Electron 打造的隐私优先全能时间追踪、番茄专注与防倦怠工作流套件。<br><sub>💡 坚持 100% 本地优先与零云端隐私收集，深度融合番茄工作法计时器、防职业倦怠的休息时长统计、每日收工正念复盘以及与 GitHub、GitLab、Jira、CalDAV 的无缝任务双向集成…</sub> | `git clone https://github.com/super-productivity/super-productivity.gi…` |
| 2 | [**Tone.js**](https://github.com/Tonejs/Tone.js) | 声学合成与多轨混音引擎 | `SDK/Library` | 必看核心 | ⭐ 15.2k<br><sub>2026-12-29</sub> | 构建 Web 端程序化白噪音、双耳节拍、生成式环境冥想音乐与精确呼吸音效调度的核心 Web Audio 框架。<br><sub>💡 提供高精度的音频振荡器、白/粉/棕噪声发生器（Noise）、双耳频差调制、混响/滤波效果链及毫秒级 `Tone.Transport` 节拍时间轴调度，让开发者无需打包数百兆音频即可程序化合…</sub> | `npm install tone` |
| 3 | [**Pomatez**](https://github.com/zidoro/pomatez) | 高颜值番茄钟与心流计时 | `GitHub Repo` | 必看核心 | ⭐ 4.94k<br><sub>2026-05-19</sub> | 基于 Tauri 与 React 构建的跨平台高颜值桌面番茄专注计时器与强制休息守护微应用。<br><sub>💡 从早期 Electron 成功演进至 Tauri + React + TypeScript 轻量架构，具备精致现代的卡片式视觉与多套深浅主题，支持内置任务清单追踪、强制锁屏深呼吸休息模式（…</sub> | `git clone https://github.com/zidoro/pomatez.git && pnpm install && pn…` |
| 4 | [**Moodist**](https://github.com/remvze/moodist) | 白噪音与自然声景混音 | `GitHub Repo` | 必看核心 | ⭐ 4.02k<br><sub>2026-09-27</sub> | 基于 Astro、React 与 TypeScript 打造的 GitHub 现象级开源环境白噪音与专注治愈声景混音微应用。<br><sub>💡 内置超过 80 种高品质环境音效（自然风雨、咖啡馆、列车、篝火、白/粉/棕噪声等），支持多声道自由叠加混音、双耳节拍（Binaural Beats）合成、URL 混音配方分享、睡眠定时平滑…</sub> | `git clone https://github.com/remvze/moodist.git && npm install && npm…` |
| 5 | [**Blanket**](https://github.com/rafaelmardojai/blanket) | 白噪音与自然声景混音 | `GitHub Repo` | 必看核心 | ⭐ 2.28k<br><sub>2026-12-23</sub> | 采用 Python 与 GTK4 / Libadwaita 构建的原生高颜值桌面环境音与白噪音混音标杆应用。<br><sub>💡 遵循 GNOME Circle 现代人机交互美学，采用响应式多轨音量滑块卡片设计，支持自定义本地音频导入、多套场景预设快速切换、后台播放及 MPRIS 系统级媒体控制面板深度集成，启发了多…</sub> | `flatpak install flathub com.rafaelmardojai.Blanket (或克隆仓库使用 Meson 构建)` |
| 6 | [**Medito**](https://github.com/meditohq/medito-app) | 正念冥想与呼吸调节 | `GitHub Repo` | 必看核心 | ⭐ 1.37k<br><sub>2026-12-28</sub> | 全球最具影响力的 100% 免费、非营利开源冥想、正念与睡眠引导移动应用，致力于消除商业冥想软件的订阅付费墙。<br><sub>💡 采用 Flutter 模块化清晰架构，完整涵盖引导式正念音频流播放、可配置呼吸节奏练习器、睡前故事、离线音频下载管理、连续冥想打卡统计与多语言内容分发，是消费级正念健康 App 最完整的生…</sub> | `git clone https://github.com/meditohq/medito-app.git && flutter pub g…` |
| 7 | [**Breathly**](https://github.com/mmazzarolo/breathly-app) | 正念冥想与呼吸调节 | `GitHub Repo` | 必看核心 | ⭐ 605<br><sub>2026-09-14</sub> | 基于 React Native 与 TypeScript 构建的极简高颜值呼吸训练、减压与日常放松引导移动微应用。<br><sub>💡 以高帧率流畅的呼吸圆环扩张/收缩动力学动画为核心，内置方形呼吸（Box Breathing）、4-7-8 助眠呼吸、平衡呼吸等经典调息状态机，并将视觉过渡与移动端触觉振动反馈（Haptic…</sub> | `git clone https://github.com/mmazzarolo/breathly-app.git && yarn inst…` |
| 8 | [**Howler.js**](https://github.com/goldfire/howler.js) | 声学合成与多轨混音引擎 | `SDK/Library` | 强烈推荐 | ⭐ 25.5k<br><sub>2025-11-23</sub> | 现代 Web 与跨端混合应用中最轻量可靠的多轨环境音效并发混音、无缝循环与空间音频引擎库。<br><sub>💡 仅约 7KB（gzipped）零依赖体积，默认基于 Web Audio API 并平滑回退至 HTML5 Audio，原生支持多声道独立音量混音、无缝循环播放（Seamless Loopi…</sub> | `npm install howler` |
| 9 | [**Stretchly**](https://github.com/hovancik/stretchly) | 正念微休息与防倦怠工具 | `GitHub Repo` | 强烈推荐 | ⭐ 6.72k<br><sub>2026-12-24</sub> | 高星标跨平台桌面微休息、深呼吸引导与正念伸展节律提醒常驻应用。<br><sub>💡 创新的“微休息（20 秒闭目深呼吸/远眺）+ 长休息（5 分钟正念伸展/冥想）”双层节律调度引擎，内置数十条多语言正念呼吸与身体放松引导提示卡片，支持严格模式、勿扰模式感知及命令行远程控制。</sub> | `git clone https://github.com/hovancik/stretchly.git && npm install &&…` |
| 10 | [**Pomotroid**](https://github.com/Splode/pomotroid) | 高颜值番茄钟与心流计时 | `GitHub Repo` | 强烈推荐 | ⭐ 5.68k<br><sub>2026-10-09</sub> | 视觉清爽优雅、支持丰富自定义主题配色的跨平台极简番茄工作法桌面计时微应用。<br><sub>💡 以高度克制的圆环 SVG 倒计时动画、精心设计的提示音反馈以及基于 JSON 的多套高审美配色主题系统著称，源码体量轻巧、无冗余功能堆砌，是学习桌面微工具 UI 状态流转与本地持久化的经典…</sub> | `git clone https://github.com/Splode/pomotroid.git && npm install && n…` |
| 11 | [**Ambie**](https://github.com/jenius-apps/ambie) | 白噪音与自然声景混音 | `GitHub Repo` | 强烈推荐 | ⭐ 2.25k<br><sub>2026-12-19</sub> | 基于 C# 与 WinUI 构建的 Windows 现代风格开源白噪音、自然声景混音与专注助眠伴侣应用。<br><sub>💡 采用 Fluent Design 现代毛玻璃与动态屏保沉浸视觉，将多声道环境声景混音器、引导式冥想音频、番茄专注倒计时以及极简灵感便签有机结合，清晰展示了 MVVM 架构在现代 Windo…</sub> | `git clone https://github.com/jenius-apps/ambie.git 并使用 Visual Studio…` |
| 12 | [**Goodtime**](https://github.com/adrcotfas/goodtime) | 高颜值番茄钟与心流计时 | `GitHub Repo` | 强烈推荐 | ⭐ 1.98k<br><sub>2026-12-26</sub> | 基于 Kotlin 与 Compose Multiplatform 构建的无广告、零追踪番茄钟与心流正计时跨平台专注应用。<br><sub>💡 创新性地将结构化番茄倒计时与“心流正计时动态累积休息预算（Flow Mode）”融合于极简手势交互之中，采用 Compose Multiplatform 实现跨平台共享 UI 与状态层，支…</sub> | `git clone https://github.com/adrcotfas/goodtime.git 并使用 Android Studi…` |
| 13 | [**Blankie**](https://github.com/codybrom/Blankie) | 白噪音与自然声景混音 | `GitHub Repo` | 强烈推荐 | ⭐ 445<br><sub>2026-12-15</sub> | 受 Blanket 与 Moodist 启发、使用原生 SwiftUI 为 macOS 与 iOS 打造的完全免费开源白噪音混音应用。<br><sub>💡 不仅支持雨声、海浪、壁炉、咖啡馆等多层自然声景独立混音，还内置了白、粉、绿、深棕全谱系噪声生成器，深度打通 Apple 生态的 Siri 快捷指令、桌面小组件、锁屏控制中心与 CarPla…</sub> | `git clone https://github.com/codybrom/Blankie.git 并使用 Xcode 打开工程编译运行` |
| 14 | [**FocusTide**](https://github.com/Hanziness/FocusTide) | 高颜值番茄钟与心流计时 | `GitHub Repo` | 强烈推荐 | ⭐ 407<br><sub>2025-11-22</sub> | 基于 Vue / Nuxt 构建的现代化高颜值浏览器端番茄专注计时与心流节律 PWA 微应用。<br><sub>💡 原名 AnotherPomodoro，拥有极具呼吸感的柔和色彩过渡与极简流体进度界面，支持多阶段自定义专注/长短休息编排、网页标题栏动态倒计时、声音与桌面通知提醒以及 PWA 离线安装即开…</sub> | `git clone https://github.com/Hanziness/FocusTide.git && npm install &…` |
| 15 | [**justBreathe**](https://github.com/jg-l/justBreathe) | 正念冥想与呼吸调节 | `GitHub Repo` | 强烈推荐 | ⭐ 53<br><sub>2026-12-14</sub> | 基于 Flutter 开发的极简开源冥想与呼吸引导微应用，内置灵感源自 Apple 正念美学的花瓣呼吸动画。<br><sub>💡 精准复刻并优化了类似 Apple Watch 正念应用的几何多层花瓣旋转缩放呼吸动效，采用纯离线零权限架构、自适应暗黑模式与无干扰极简交互，非常值得参考其 Flutter CustomPa…</sub> | `git clone https://github.com/jg-l/justBreathe.git && flutter pub get…` |
| 16 | [**Flow (macOS)**](https://github.com/MuQY1818/Flow) | 高颜值番茄钟与心流计时 | `GitHub Repo` | 前沿追踪 | ⭐ 9<br><sub>2025-11-27</sub> | 基于原生 Swift 为 macOS 设计的极简番茄专注计时器，兼具呼吸感动态背景与悬浮倒计时小球。<br><sub>💡 深度契合 macOS 原生审美，融合了柔和呼吸感动态背景动画、可吸附桌面的迷你悬浮倒计时球、多维任务标签体系以及直观展示长期专注习惯的热力图统计面板。</sub> | `git clone https://github.com/MuQY1818/Flow.git 并使用 Xcode 编译运行 macOS 客…` |
| 17 | [**Binaural Music**](https://github.com/jeromeetienne/binaural_music) | 声学合成与多轨混音引擎 | `GitHub Repo` | 前沿追踪 | ⭐ 1<br><sub>2026-10-25</sub> | 零外部音频资源依赖的纯前端 PWA 双耳节拍（Binaural Beats）、等时音与有色噪声实时合成冥想计时器。<br><sub>💡 无需加载任何外部 MP3 静态文件，纯靠浏览器原生 Web Audio API 振荡器与滤波器实时合成 Delta、Theta、Alpha、Beta、Gamma 脑波节拍及粉红/棕色背景噪…</sub> | `git clone https://github.com/jeromeetienne/binaural_music.git 并通过任意静态…` |
| 18 | [**Safe Eyes**](https://github.com/slgobinath/safeeyes) | 正念微休息与防倦怠工具 | `GitHub Repo` | 进阶扩展 | ⭐ 1.79k<br><sub>2026-12-24</sub> | 基于 Python 构建的插件化可扩展护眼练习、深呼吸放松与防疲劳桌面守护工具。<br><sub>💡 采用高度解耦的插件化架构，内置深呼吸调节、眼球运动、颈肩放松等可视化分步引导练习，支持智能全屏应用检测（会议/观影自动静默）、空闲暂停与健康使用统计插件扩展。</sub> | `pip3 install safeeyes (或 git clone https://github.com/slgobinath/safe…` |
| 19 | [**BreakTimer**](https://github.com/tom-james-watson/breaktimer-app) | 正念微休息与防倦怠工具 | `GitHub Repo` | 进阶扩展 | ⭐ 1.62k<br><sub>2026-12-21</sub> | 基于 Electron 与 React 构建的跨平台智能空闲感知周期休息与防劳损放松工具。<br><sub>💡 采用清晰的 Electron 主进程计时调度 + React 渲染层弹窗分离架构，核心优势是内置智能系统级键鼠空闲检测（Idle Detection），当用户自然起身离开电脑时自动平滑重置…</sub> | `git clone https://github.com/tom-james-watson/breaktimer-app.git && n…` |
| 20 | [**Meditation App SwiftUI MVVM**](https://github.com/siuzanna/Meditation-App-SwiftUI-MVVM) | 正念冥想与呼吸调节 | `GitHub Repo` | 进阶扩展 | ⭐ 15<br><sub>2024-03-06</sub> | 基于 Swift 与 SwiftUI MVVM 架构打造的 iOS 冥想音频流与正念练习 UI 架构样板项目。<br><sub>💡 采用标准 SwiftUI MVVM 解耦设计，实现了精致的冥想主题画廊卡片、睡眠与减压音频分类详情页、带进度拖拽与循环控制的沉浸式音频播放页，非常适合作为 iOS 正念治愈类产品的 UI…</sub> | `git clone https://github.com/siuzanna/Meditation-App-SwiftUI-MVVM.git…` |
| 21 | [**Meditate**](https://github.com/janekbt/MeditationApp) | 正念冥想与呼吸调节 | `GitHub Repo` | 进阶扩展 | ⭐ 9<br><sub>2026-12-20</sub> | 上架 F-Droid 的隐私优先跨平台冥想计时与可视化方形呼吸追踪开源应用。<br><sub>💡 提供带可视化轨迹圆点引导的方形呼吸（Box Breath）练习器、正/倒计时冥想器、起始与区间颂钵提示音、支持导入外部引导音频以及基于 Nextcloud 的私有化冥想日志同步，同时支持…</sub> | `git clone https://github.com/janekbt/MeditationApp.git (亦可通过 F-Droid…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 生理信号闭环自适应呼吸与声景调节：结合 Apple Watch / Wear OS 心率变异性（HRV）与摄像头端侧 PPG 心率检测，实时动态微调呼吸引导节奏与双耳节拍频段。
- [ ] 程序化生成式环境声学（Generative Soundscapes）：从静态 MP3 循环采样全面转向基于 Web Audio API / Rust DSP 的实时雨声、风声、棕色噪声与泛音颂钵合成，实现零重复听感与超小包体积。
- [ ] Tauri v2 与 Compose Multiplatform 轻量化跨端替代：桌面与移动专注微应用加速脱离重内存 Electron，转向亚十兆体积、极低后台功耗的原生系统托盘常驻架构。
- [ ] 空间音频（Spatial Audio）与 3D 声场疗愈：利用 HRTF 双耳渲染技术在普通耳机中构建环绕式森林、篝火与雨滴方位感，显著提升沉浸式白噪音遮蔽与助眠效果。
- [ ] 智能桌面与 IoT 物理环境联动：专注计时器通过本地 WebHook、Home Assistant 或 Apple Shortcuts 在进入心流周期时自动调暗工位灯光、切换免打扰状态并播放白噪音。
- [ ] 端侧隐私优先的 AI 情绪日记与正念复盘：基于本地小型语音/文本模型，在不上传云端的前提下根据用户每日压力自评动态编排个性化正念引导词与微休息策略。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
