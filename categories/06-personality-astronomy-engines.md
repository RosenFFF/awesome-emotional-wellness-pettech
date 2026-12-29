# 06. 性格心理量表 (Big5/MBTI) 与高精度天文星历开源算法库

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-emotional-wellness-pettech/#cat=personality-astronomy-engines) · [📥 待补充留空区](../BACKLOG.md)

> 覆盖海外高裂变消费级自我探索与身心健康（Wellness）产品的两大底层开源计算基座：一是以 IPIP 公共领域题库、b5-johnson-120 大五人格、OpenPsychometrics (OEJTS/OEPS) 与 IRT 自适应心理测量为核心的免版权风险性格测评技术栈；二是以 astronomy-engine、Swiss Ephemeris、lunar-javascript 与 iztro 为核心的东西方高精度天文星历、节气历法与 SVG 星盘渲染算法库。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **17,993** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、 消费级身心健康与社交裂变的底层双引擎
在海外高增长 Wellness（身心健康）、自我探索与陌生人社交赛道中，**心理测量量表（Big Five / MBTI / 九型人格）**与**高精度天文星历排盘（西方本命合盘 / 东方八字紫微 / 月相昼夜节律）**构成了现象级产品（如 16Personalities、Co-Star、The Pattern、Nebula、CHANI）的底层病毒式传播双引擎。两者的共同商业本质是将高维模糊的“自我认知与人际关系兼容性”转化为**可量化人格代号、高颜值视觉图谱（多维雷达图 / 星盘 SVG）与好友合盘配对链接**，从而以极低获客成本（CAC）实现跨社交网络裂变与高留存订阅变现。

### 二、 避开商标版权雷区的开源心理测量技术栈
商业级性格测评首要风险在于知识产权合规：官方 `MBTI®` 与商业版 `NEO-PI-R` 均受严格商标与题库版权保护。全球开源生态通过 **IPIP（国际人格题库）** 与 **OpenPsychometrics** 构建了完全处于公共领域（Public Domain）的合规替代体系：
- **大五人格（OCEAN）**：采用 `Alheimsins/b5-johnson-120-ipip-neo-pi-r`（120 题精细测量 5 大主维度与 30 个子特质）配合 `bigfive-calculate-score` 与 `rubynor/bigfive-web`，并结合百万级开放常模数据计算人群百分位。
- **荣格 16 型与自适应短量表**：采用基于 OEJTS 双极量表的 `openjung/core` 实现四维连续谱系打分；进阶产品则引入 `eribean/girth`（项目反应理论 IRT）将冗长问卷压缩为 15~25 题的动态自适应测评，显著降低移动端跳出率。

### 三、 “确定性星历算盘 + 生成式 AI 解盘”现代架构选型
大语言模型（LLM）极擅长共情叙事与心理洞察，但在儒略日转换、行星视黄经、逆行驻留及真太阳时节气推算上存在致命算术幻觉。成熟架构普遍遵循**计算与叙事严格解耦**原则：
1. **边缘/前端零依赖轻量层**：昼夜节律与月相追踪首选 `mourner/suncalc` 或跨 6 语言的 `cosinekitty/astronomy`（±1 角分精度）；东方全能历法节气与四柱紫微首选零依赖的 `6tail/lunar-javascript` 与 `SylarLong/iztro`；纯浏览器西方排盘可组合 `mivion/ephemeris` 与 `Kibo/AstroChart`。
2. **服务端亚角秒级权威层与 MCP 接入**：专业占星合盘（Synastry）与小行星计算依托基于 NASA JPL DE431/DE441 的 Swiss Ephemeris 生态（`astrorigin/pyswisseph`、`g-battaglia/kerykeion` 或 WASM 版 `swisseph-js/swisseph`），并通过 `astronomy-mcp-server` 将确定性天体坐标注入 AI Agent 上下文，驱动零幻觉、千人千面的个性化每日行运与心理陪伴体验。

## ⚡ 实操落地路线

1. 步骤 1：合规心理题库选型与常模标定——从 IPIP 公共领域题库选用 b5-johnson-120（大五人格 30 子特质）或 openjung/core（OEJTS 荣格 16 型），结合 OpenPsychometrics 百万级匿名原始 CSV 数据集建立分语种/年龄段的人群百分位常模表，规避商业 MBTI® 与 NEO-PI-R 版权风险。
2. 步骤 2：时空基准归一化与真太阳时修正——在生辰输入层接入全球城市经纬度库与历史 IANA 时区夏令时（DST）数据库，将用户当地时间精确转换为 UTC 儒略日（Julian Day）与真太阳时（True Solar Time），消除跨时区与早晚子时交界误差。
3. 步骤 3：分层部署确定性天文星历与历法引擎——移动端/边缘侧集成零依赖的 cosinekitty/astronomy（日出月相与行星动态）及 6tail/lunar-javascript + SylarLong/iztro（二十四节气、四柱八字与紫微斗数）；核心西方本命盘与双人合盘（Synastry）服务端部署 PySwisseph / Kerykeion 或 WASM 版 swisseph-js。
4. 步骤 4：MCP 确定性工具挂载与 LLM 融合解盘——通过 astronomy-mcp-server 或 Pydantic 强类型 JSON Schema 将“性格特质百分位 + 行星落宫相位矩阵 + 实时行运（Transits）”结构化注入大模型上下文，严格禁止 LLM 自行心算天体度数或干支节气，仅负责生成高共情、个性化的交叉心理洞察。
5. 步骤 5：高颜值矢量卡片渲染与双人关系裂变闭环——前端利用 SurveyJS 实现流畅自适应答题交互，并通过 Kibo/AstroChart（或 Kerykeion SVG）动态生成暗黑/极简风本命盘与 30 维性格对比雷达图，附带一键邀请好友“性格×星盘双维兼容性合盘（Compatibility Match）”分享链接实现社交自增长。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Input["1. 用户输入与时空校准层"]
        A1["问卷作答交互\n(SurveyJS / 李克特与双极滑块)"]
        A2["出生时空与真太阳时校准\n(经纬度 / IANA 时区 / ΔT 修正)"]
    end
    subgraph PsychoEngine["2A. 免版权开源心理测量引擎"]
        B1["公共领域权威题库\n(IPIP / b5-johnson-120 / OEJTS)"]
        B2["多维计分与 IRT 自适应推断\n(bigfive-calculate-score / openjung / girth)"]
        B3["百万级开放常模百分位映射\n(OpenPsychometrics Raw Norms)"]
        B1 --> B2 --> B3
    end
    subgraph AstroEngine["2B. 确定性高精度天文星历与历法引擎"]
        C1["轻量零依赖天文节律\n(astronomy-engine / suncalc / mivion-ephemeris)"]
        C2["亚角秒级西方占星合盘\n(PySwisseph / swisseph-js / Kerykeion)"]
        C3["东方阴阳历节气与四柱紫微\n(lunar-javascript / iztro / sxtwl)"]
    end
    subgraph Synthesis["3. AI 叙事合成与社交裂变交付层"]
        D1["结构化 JSON / MCP 确定性注入\n(astronomy-mcp-server 消除算术幻觉)"]
        D2["LLM 个性化共情解读与每日行运推送\n(自我画像 + 双人关系兼容性报告)"]
        D3["高颜值视觉资产与合盘裂变卡片\n(AstroChart SVG 星盘 / 30维性格雷达图)"]
        D1 --> D2 --> D3
    end
    A1 --> B1
    A2 --> C1
    A2 --> C2
    A2 --> C3
    B3 --> D1
    C1 --> D1
    C2 --> D1
    C3 --> D1
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**lunar-javascript (零依赖公历/农历/节气/八字全能历法引擎)**](https://github.com/6tail/lunar-javascript) | 东方历法节气与 AI Agent 工具链 | `SDK/Library` | 必看核心 | ⭐ 1.79k<br><sub>2026-12-28</sub> | 华语与东方玄学出海赛道事实上的开源历法基础设施，零依赖贯通公历、农历、佛历、道历互转，以及精确二十四节气、干支八字排盘与择日宜忌算法。<br><sub>💡 彻底零第三方依赖且拥有 TS/Python/Java/Go/C#/Rust/Swift 全语言同构版本；精确到秒的二十四节气交节时刻、早晚子时四柱八字（十神/纳音/神煞/大运流年/胎元命宫…</sub> | `npm install lunar-javascript # 或 npm install lunar-typescript / pip i…` |
| 2 | [**Astronomy Engine (跨语言零依赖高精度天文星历库)**](https://github.com/cosinekitty/astronomy) | 高精度零依赖天文与天体力学引擎 | `SDK/Library` | 必看核心 | ⭐ 1.18k<br><sub>2025-01-27</sub> | 消费级天文、月相疗愈与轻占星应用首选的零依赖跨语言天文计算引擎，精准计算太阳、月球与八大行星黄道/赤道/地平坐标、日出日落、月相节气、逆行驻留及日月食。<br><sub>💡 零外部二进制文件依赖且体积小巧；基于 VSOP87 与摄动模型实现 ±1 角分以内高精度；一套核心算法同步提供 JS/TS、Python、C#、C、Rust 等多语言严格对齐实现。</sub> | `npm install astronomy-engine # 或 pip install astronomy-engine` |
| 3 | [**bigfive-web (BigFive-Test 开源大五人格测评平台)**](https://github.com/rubynor/bigfive-web) | 性格心理量表与题库生态 | `GitHub Repo` | 必看核心 | ⭐ 977<br><sub>2026-09-01</sub> | 全球最具代表性的开源大五人格（OCEAN）在线测评 Web 平台（bigfive-test.com 官方源码），完整打通多语种问卷作答、模块化计分、常模可视化与好友对比分享闭环。<br><sub>💡 Next.js 全栈架构；内置 20+ 种语言国际化支持；支持测评 ID 保存、五维/三十子维度交互式图表渲染及双人/多人性格雷达对比裂变分享。</sub> | `git clone https://github.com/rubynor/bigfive-web.git && pnpm install…` |
| 4 | [**PySwisseph (Swiss Ephemeris 瑞士星历表官方 Python 绑定)**](https://github.com/astrorigin/pyswisseph) | Swiss Ephemeris 与西方星盘可视化 | `SDK/Library` | 必看核心 | ⭐ 420<br><sub>2026-12-12</sub> | 全球专业占星软件（Co-Star / Astro.com 同级精度）公认的底层行业标准 Swiss Ephemeris 的 Python C 扩展库，提供亚角秒级天体黄道坐标、分宫与交食推算。<br><sub>💡 直接封装 Astrodienst 官方 C 语言 Swiss Ephemeris（基于 JPL DE431）；完整支持行星、数万颗编号小行星、虚点（莉莉丝/南北交点/福点）及 Placid…</sub> | `pip install pyswisseph` |
| 5 | [**Ephemeris (纯 JavaScript 版 Steve Moshier 半解析星历引擎)**](https://github.com/mivion/ephemeris) | 高精度零依赖天文与天体力学引擎 | `SDK/Library` | 必看核心 | ⭐ 158<br><sub>2019-12-02</sub> | 将天文学家 Steve Moshier 的 C 语言半解析星历算法完整移植至纯 JavaScript 的计算引擎，可在纯浏览器或 Serverless 边缘节点离线完成高精度占星星历排算。<br><sub>💡 纯 JS 实现无需任何 C/C++ 原生编译或外部星历数据文件；覆盖 6000 年时间跨度（3000 BC - 3000 AD）的十大天体、凯龙星（Chiron）与主要小行星视黄经计算。</sub> | `npm install ephemeris` |
| 6 | [**b5-johnson-120-ipip-neo-pi-r (120题大五人格标准题库包)**](https://github.com/Alheimsins/b5-johnson-120-ipip-neo-pi-r) | 性格心理量表与题库生态 | `SDK/Library` | 必看核心 | ⭐ 73<br><sub>2026-12-23</sub> | 封装心理学家 John A. Johnson 编制的 120 题公共领域 IPIP-NEO-PI-R 大五人格量表 NPM 数据与选题模块，是商业产品合法替代付费 NEO-PI-R 量表的首选开源题库。<br><sub>💡 完整覆盖五大主维度（开放性、尽责性、外倾性、宜人性、神经质）及 30 个底层子特质（Facets）；包含英、中、西、法、德、日等 20 余种语言题本及正反向计分键配置。</sub> | `npm install @alheimsins/b5-johnson-120-ipip-neo-pi-r` |
| 7 | [**International Personality Item Pool - IPIP (国际公共领域人格题库)**](https://ipip.ori.org/) | 性格心理量表与题库生态 | `Platform` | 必看核心 | —<br><sub>学术与工业界黄金标准 (Public…</sub> | 由俄勒冈研究所维护的全球心理测量学公共领域黄金标准题库，几乎所有合规商业化性格测评 App 的免版税题本与正反向计分键均溯源于此。<br><sub>💡 收录 3,300+ 条 Public Domain 心理测量题项与 250+ 套经典商业量表（NEO-PI-R、16PF、HEXACO、CPI、EQ 等）的开源高信度映射方案及 Cronb…</sub> | `访问 https://ipip.ori.org/ 检索目标心理构念的 Scoring Keys 与多语种翻译题库（无需商业授权费）` |
| 8 | [**OpenPsychometrics (开放心理测量量表与百万级常模数据库)**](https://openpsychometrics.org/) | 性格心理量表与题库生态 | `Paper/Dataset` | 必看核心 | —<br><sub>公共领域持续运营</sub> | 海外最具影响力的开放心理测量测评与科研原始数据平台，提供 Big5、荣格 16 型（OEJTS）、九型人格（OEPS）、暗黑三人格等开源量表及百万级真实受试者常模数据。<br><sub>💡 原创开发免版权风险的 OEJTS（开放扩展荣格 16 型量表，MBTI 合规替代）与 OEPS（开放九型人格量表）；开放数百万条含答题耗时与人口统计特征的原始匿名 CSV 数据集。</sub> | `直接访问 https://openpsychometrics.org/_rawdata/ 下载各量表原始题本、计分规则与常模 CSV 数据集` |
| 9 | [**SurveyJS Library (JSON 驱动复杂心理量表前端渲染引擎)**](https://github.com/surveyjs/survey-library) | 心理测量建模与测评前端引擎 | `SDK/Library` | 强烈推荐 | ⭐ 4.96k<br><sub>2026-12-29</sub> | 高可定制的开源多步问卷与心理测评 UI 渲染引擎，支持复杂分支逻辑、客户端即时维度计分与主题深度定制，大幅缩短社交裂变测评 H5 的研发周期。<br><sub>💡 纯 JSON Schema 声明式配置李克特矩阵、双极语义差异滑块、动态条件跳题与答题计时；内置客户端表达式引擎实时计算多维心理得分，原生支持 React/Vue/Angular。</sub> | `npm install survey-core survey-react-ui` |
| 10 | [**iztro (多语言开源紫微斗数排盘与四化运限核心引擎)**](https://github.com/SylarLong/iztro) | 东方历法节气与 AI Agent 工具链 | `SDK/Library` | 强烈推荐 | ⭐ 4.60k<br><sub>2026-12-28</sub> | 面向现代 Web 与东方命理出海（East-Asian Metaphysics SaaS）的高人气紫微斗数排盘 TypeScript 算法库，提供高度结构化的星盘与动态运限查询接口供 AI 解盘消费。<br><sub>💡 强类型 TypeScript 架构且原生内置简/繁/英/日/韩/越 6 语种国际化星曜宫位术语；支持阳历与农历输入一键生成十二宫星盘、十四主星亮度、四化（禄权科忌）及大限/流年/流月/流日…</sub> | `npm install iztro` |
| 11 | [**Skyfield (纯 Python 科研级 NASA JPL 星历计算引擎)**](https://github.com/skyfielders/python-skyfield) | 高精度零依赖天文与天体力学引擎 | `SDK/Library` | 强烈推荐 | ⭐ 1.83k<br><sub>2026-09-29</sub> | Python 生态最优雅的科研级高精度天体力学库，基于 NumPy 向量化批量计算行星、恒星与人造卫星的精确天球坐标、出没时刻及天象事件。<br><sub>💡 仅依赖 NumPy 的纯 Python 优雅架构；原生读取 NASA JPL DE421/DE440/DE441 (.bsp) 数值星历与 Hipparcos 恒星目录，与美国海军天文台基…</sub> | `pip install skyfield` |
| 12 | [**Kerykeion (Python 现代占星合盘计算与 SVG 星盘生成引擎)**](https://github.com/g-battaglia/kerykeion) | Swiss Ephemeris 与西方星盘可视化 | `SDK/Library` | 强烈推荐 | ⭐ 754<br><sub>2026-12-28</sub> | Python 生态最成熟的端到端现代占星应用开发框架，内置全球城市经纬度时区解析、双人社交配对合盘相位矩阵计算及可定制主题的矢量 SVG 星盘直出能力。<br><sub>💡 基于 PySwisseph 与 Pydantic v2 强类型数据模型（可直接序列化输入给 LLM 解盘）；一键计算并生成本命盘（Natal）、双人合盘（Synastry）、行运盘（Tra…</sub> | `pip install kerykeion` |
| 13 | [**AstroChart (零依赖浏览器端 SVG 西方星盘可视化组件)**](https://github.com/Kibo/AstroChart) | Swiss Ephemeris 与西方星盘可视化 | `SDK/Library` | 强烈推荐 | ⭐ 226<br><sub>2021-03-01</sub> | 专为 Web 与移动端 H5 打造的零依赖 SVG 西方星盘（Radix / Transit Wheel）图形渲染库，可无缝对接 CircularNatalHoroscopeJS 或后端 Swiss Ephemeris JSON 数据。<br><sub>💡 零外部依赖纯客户端 SVG 矢量绘制；内置同宫多星自动防重叠避让（Collision Avoidance）算法、内圈本命+外圈行运双层套盘渲染以及极简社交分享海报样式深度定制。</sub> | `npm install @astrodraw/astrochart` |
| 14 | [**bigfive-calculate-score (大五人格维度计分引擎)**](https://github.com/Alheimsins/bigfive-calculate-score) | 性格心理量表与题库生态 | `SDK/Library` | 强烈推荐 | ⭐ 38<br><sub>2026-12-23</sub> | 与 b5-johnson-120 题库配套的轻量级 TypeScript/JavaScript 大五人格计分模块，兼容 50 题快速版与 120 题完整版 IPIP-NEO 量表的维度聚合计算。<br><sub>💡 零冗余依赖纯函数设计；自动处理正反向题目计分权重（plus/minus keyed），同时输出五大主维度与 30 个子维度的累加分、均值及 low/neutral/high 等级标签。</sub> | `npm install @alheimsins/bigfive-calculate-score` |
| 15 | [**OpenJung Core (开源荣格 16 型人格 / OEJTS 计分核心库)**](https://github.com/openjung/core) | 性格心理量表与题库生态 | `SDK/Library` | 强烈推荐 | ⭐ 12<br><sub>2026-12-19</sub> | 针对商业 MBTI 商标与版权限制打造的开源荣格 16 型人格 TypeScript 核心包，内置经过心理测量验证的 OEJTS 题库、计分算法与国际化翻译。<br><sub>💡 零第三方依赖且完整支持 TypeScript 类型推断；基于 OpenPsychometrics OEJTS 32 题双极词滑动量表实现 E/I、S/N、T/F、J/P 四维连续谱系百分比…</sub> | `npm install @openjung/core` |
| 16 | [**swisseph-js (WebAssembly / TypeScript 跨端瑞士星历库)**](https://github.com/swisseph-js/swisseph) | Swiss Ephemeris 与西方星盘可视化 | `SDK/Library` | 前沿追踪 | ⭐ 12<br><sub>2026-11-28</sub> | 基于 WebAssembly 的现代化 TypeScript Swiss Ephemeris 封装方案，消除了传统 Node C++ 原生模块跨平台编译痛点，同时赋能浏览器端与边缘运行时高精度排盘。<br><sub>💡 将 Swiss Ephemeris 编译为现代 WebAssembly 并提供强类型对象化 API；区分 @swisseph/node（捆绑完整高精度星历）与 @swisseph/brow…</sub> | `npm install @swisseph/node # 浏览器端使用 npm install @swisseph/browser` |
| 17 | [**Astronomy MCP Server (面向 AI Agent 的本地高精度天文 MCP 服务)**](https://github.com/cyanheads/astronomy-mcp-server) | 东方历法节气与 AI Agent 工具链 | `MCP Server` | 前沿追踪 | ⭐ 5<br><sub>2026-12-27</sub> | 遵循 Model Context Protocol 标准构建的开源本地天文观测与星历计算 MCP 服务端，赋予身心灵 AI 陪伴 Agent 零幻觉的实时天象、月相与行星坐标感知能力。<br><sub>💡 底层基于零依赖 astronomy-engine 本地确定性计算（无需外部第三方 API Key）；支持 STDIO 与 Streamable HTTP 传输协议，向 Claude / G…</sub> | `npx @cyanheads/astronomy-mcp-server` |
| 18 | [**CircularNatalHoroscopeJS (纯前端西方本命星盘与相位计算库)**](https://github.com/0xStarcat/CircularNatalHoroscopeJS) | Swiss Ephemeris 与西方星盘可视化 | `SDK/Library` | 进阶扩展 | ⭐ 381<br><sub>2021-07-18</sub> | 轻量级 ES6 西方本命盘业务计算层，无需后端接口即可在前端根据出生时间与经纬度推算十二宫头度数、行星落宫落座、逆行标记与相位关系。<br><sub>💡 底层集成 mivion/ephemeris 实现纯前端排盘；支持回归黄道（Tropical）与恒星黄道（Sidereal 印度吠陀占星）一键切换、主流分宫制计算以及可配置容许度（Orbs）…</sub> | `npm install circular-natal-horoscope-js` |
| 19 | [**sxtwl_cpp (寿星天文历 C++ / Python 高精度历算库)**](https://github.com/yuangu/sxtwl_cpp) | 东方历法节气与 AI Agent 工具链 | `SDK/Library` | 进阶扩展 | ⭐ 260<br><sub>2024-11-08</sub> | 基于现代天文历算公式《寿星天文历》实现的跨语言高性能阴阳历、真太阳时、精确二十四节气儒略日与干支历推算引擎。<br><sub>💡 继承许剑伟《寿星万年历》严密天文定气定朔数学模型；通过 C++ 核心与 SWIG 绑定提供高性能 Python (pip install sxtwl) 等多语言接口，支持跨越数千年历史与未…</sub> | `pip install sxtwl` |
| 20 | [**Astronomia (Jean Meeus《天文算法》与 VSOP87 JS 实现)**](https://github.com/commenthol/astronomia) | 高精度零依赖天文与天体力学引擎 | `SDK/Library` | 进阶扩展 | ⭐ 183<br><sub>2026-12-06</sub> | 天文学计算经典巨著 Jean Meeus《Astronomical Algorithms》的完整模块化 JavaScript 实现，适合在 Node.js 或浏览器端定制底层天体力学公式与节气分至点推算。<br><sub>💡 模块化封装儒略日/力学时 ΔT、岁差与章动修正、ELP2000-82B 月球轨道模型及完整 VSOP87 行星级数展开，支持按需 Tree-Shaking 引入。</sub> | `npm install astronomia` |
| 21 | [**GIRTH (Python 项目反应理论 IRT 心理测量建模库)**](https://github.com/eribean/girth) | 心理测量建模与测评前端引擎 | `SDK/Library` | 进阶扩展 | ⭐ 130<br><sub>2022-09-09</sub> | 基于 SciPy/NumPy 的现代 Python 项目反应理论（Item Response Theory）算法库，用于题目区分度/难度标定以及构建高转化率的计算机自适应短量表（CAT）。<br><sub>💡 全面支持 Rasch、1PL/2PL/3PL、等级反应模型（GRM，专用于李克特 5/7 点人格量表）与多维 IRT（MIRT）的极大似然/贝叶斯参数校准及受试者能力值（Theta）估计。</sub> | `pip install girth` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] WASM 边缘端高精度星历计算：通过 WebAssembly 将 Swiss Ephemeris (@swisseph/browser) 与轻量化 .se1 星历分片下沉至 Cloudflare Workers 与移动端离线包，实现零服务端延迟的隐私优先星盘排算。
- [ ] 天文星历与心理测评 MCP Server 标准化：围绕 Model Context Protocol 构建确定性天体坐标、双人合盘相位矩阵与标准化量表计分工具链，彻底消除大语言模型在度数、宫位与节气推算上的算术幻觉。
- [ ] 基于 IRT/CAT 与 LLM 结合的对话式自适应心理测量：利用等级反应模型（GRM）动态选题，将传统 120 题静态枯燥问卷压缩为 15 题以内的沉浸式情境互动测评，兼顾高信效度与高完答率。
- [ ] 跨文化人格与星命融合图谱（East-West Fusion）：海外 Z 世代 Wellness 应用正从单一西方占星向“Big5/荣格 16 型 + 西方本命盘 + 东方四柱八字/紫微斗数（lunar-javascript / iztro）”多维交叉画像与社交合盘演进。
- [ ] 昼夜节律（Circadian Rhythm）与生物钟生理指标联动：结合 Apple Watch / Oura Ring 睡眠 HRV 数据与 SunCalc / Astronomy Engine 实时日照曙暮光、月相周期，打造可量化验证的身心节律健康订阅产品。
- [ ] 基于百万级开放常模的动态人群百分位校准：利用 OpenPsychometrics 等大规模匿名数据集按年龄、语种与文化背景建立动态分层常模（Norms），替代容易产生巴纳姆效应的粗放静态阈值切分。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
