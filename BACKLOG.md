# 📥 未来更新留空区与定时发现池 — Awesome Emotional Wellness, Sleep/Mindfulness Apps & PetTech Monetization

[← 返回 README](README.md) · [📋 全量索引表](INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-emotional-wellness-pettech/)

> 最后同步时间：`2026-12-29`。本文件用于集中管理后续新增条目、各方向追踪清单以及每周 GitHub Actions 自动发现的新项目候选。

## 1. 顶层预留主题槽位（Reserved Slots）

| 槽位 ID | 目标分类 | 预留扩展方向 | 当前状态 | 说明 |
| :--- | :--- | :--- | :-: | :--- |
| `WEL-01` | `mobile-subscription-paywalls` | 欧美健康与情绪类 App 高转化 Onboarding 问卷与软硬付费墙拆解库 | 🟡 待补充 | 研究头部订阅制消费级 App 首日免费试用转化率设计 |
| `WEL-02` | `wellness-safety-ethics` | 心理健康类 AI 应用危机干预热线自动转接与非医疗免责合规模板 | 🟡 待补充 | 确保符合 App Store / Google Play 医疗健康审核红线 |

## 2. 定时巡检自动发现候选池（Auto-Discovered Inbox）

> 🟢 当前候选池为空。每周一定时工作流（或手动运行 `scheduled-update.yml`）会自动将新发现的高星项目填充到此处与 `data/pending_inbox.json`。

## 3. 手动快速录入模板（复制到 `data/catalog.json` 对应分类后运行 `python scripts/render_docs.py`）

```json
{
  "id": "custom-01",
  "name": "待补充项目或文章名称",
  "url": "https://github.com/owner/repo",
  "github_repo": "owner/repo",
  "category_id": "meditation-breath-focus-apps",
  "category_title": "开源冥想、呼吸调节、番茄专注与白噪音治愈微应用源码",
  "subcategory": "子分类名",
  "resource_type": "GitHub Repo",
  "summary": "一句话清晰说明核心价值与适用场景",
  "highlights": "关键亮点或实测指标",
  "tags": [
    "Tag1",
    "Tag2"
  ],
  "author_or_org": "作者或机构",
  "year_or_status": "2026",
  "install_or_usage": "可选安装命令或入口",
  "recommended_level": "强烈推荐"
}
```

## 4. 12 大分类细分追踪清单（Watchlist）

### 01. 开源冥想、呼吸调节、番茄专注与白噪音治愈微应用源码

- [ ] 生理信号闭环自适应呼吸与声景调节：结合 Apple Watch / Wear OS 心率变异性（HRV）与摄像头端侧 PPG 心率检测，实时动态微调呼吸引导节奏与双耳节拍频段。
- [ ] 程序化生成式环境声学（Generative Soundscapes）：从静态 MP3 循环采样全面转向基于 Web Audio API / Rust DSP 的实时雨声、风声、棕色噪声与泛音颂钵合成，实现零重复听感与超小包体积。
- [ ] Tauri v2 与 Compose Multiplatform 轻量化跨端替代：桌面与移动专注微应用加速脱离重内存 Electron，转向亚十兆体积、极低后台功耗的原生系统托盘常驻架构。
- [ ] 空间音频（Spatial Audio）与 3D 声场疗愈：利用 HRTF 双耳渲染技术在普通耳机中构建环绕式森林、篝火与雨滴方位感，显著提升沉浸式白噪音遮蔽与助眠效果。
- [ ] 智能桌面与 IoT 物理环境联动：专注计时器通过本地 WebHook、Home Assistant 或 Apple Shortcuts 在进入心流周期时自动调暗工位灯光、切换免打扰状态并播放白噪音。
- [ ] 端侧隐私优先的 AI 情绪日记与正念复盘：基于本地小型语音/文本模型，在不上传云端的前提下根据用户每日压力自评动态编排个性化正念引导词与微休息策略。

### 02. 隐私优先情绪追踪 (Mood Tracker)、感恩日记与习惯养成源码

- [ ] 端侧小模型（On-Device SLM）零数据出域的情绪模式洞察、周报生成与温和苏格拉底式 CBT 追问
- [ ] 被动生物与数字表型（Digital Phenotyping）融合：打通 Apple HealthKit / Health Connect（HRV、睡眠分期）与 ActivityWatch 屏幕注意力的无感心理预警
- [ ] 零知识证明与端到端加密同步（Local-First CRDT + E2EE / WebDAV / Nostr）取代传统中心化 SaaS 账号墙
- [ ] 锁屏实时活动（Live Activities）、交互式桌面小组件（Interactive Widgets）与智能手表 1 秒微交互盲打记录
- [ ] 反焦虑（Anti-Guilt）弹性习惯算法：从刚性连续打卡（Streak）向弹性动量评分与身心能量自适应配额演进
- [ ] 开放个人情绪与习惯数据交换标准：兼容 Daylio / Loop CSV 与 JSON 的跨应用无损迁移及联邦化个人生活图谱

### 03. 睡眠节律、HRV 心率变异性分析与 Apple Health / Health Connect 集成

- [ ] Apple HealthKit HKHeartbeatSeriesSample 原始逐搏 R-R 间期提取以统一 iOS (默认 SDNN) 与 Android Health Connect (原生 RMSSD) 的跨平台副交感恢复口径
- [ ] 结合 Apple Watch 环境光传感器 timeInDaylight 指标与 CIE S 026 黑视蛋白等效日光照度 (Melanopic EDI) 的全天候非视觉光照剂量量化闭环
- [ ] 融合夜间手腕皮肤温度偏移 (Sleeping Wrist Temperature)、呼吸率与慢波睡眠期 HRV 滚动 Z-Score 基线的亚临床感染/过度训练早期预警算法
- [ ] 基于端侧小型生理时序基础模型 (On-Device Wearable Foundation Models) 的零样本睡眠分期修正、压力负荷推断与昼夜相位漂移预测
- [ ] Android 15/16 Health Connect 后台历史数据读取权限演进及智能戒指 (Oura / Samsung Galaxy Ring / Ultrahuman) 多源睡眠记录自动去重冲突仲裁机制
- [ ] 基于本地优先 (Local-First) SQLite 与 Model Context Protocol (MCP) 的零隐私外泄个人量化自我 AI 睡眠与节律教练架构

### 04. CBT 认知行为引导、共情对话大模型研究与心理支持基准

- [ ] 混合神经符号干预引擎（Rubric-Guided Hybrid Agents）：追踪苏黎世 CDHI（MobileCoach 下一代生成式融合架构）与斯坦福 GUIDE 如何利用循证心理学规程严格约束大模型生成空间，兼顾流程确定性与交互个性化。
- [ ] 反阿谀迎合（Anti-Sycophancy）对齐与防情感成瘾机制：关注针对陪伴类大模型“无原则顺从用户消极认知扭曲或病态归因”的专项安全对齐技术，以及防过度拟人化依赖的产品伦理护栏。
- [ ] 端侧隐私优先心理陪伴小模型与多模态被动感知：追踪基于 Stanford Spezi 等框架的端侧本地化微调小模型，结合生态瞬时评估（EMA）、睡眠与心率变异性（HRV）数据的离线隐私保护情绪支持方案。
- [ ] 多模态与跨文化共情智商评测（如 EmoBench-M）：关注融合语音副语言特征（语调、停顿）与文本语义的多模态共情评测，以及东亚高语境文化（职场内耗、家庭边界）下的本土化 CBT 引导适配。
- [ ] 多智能体模拟来访者—督导强化学习沙盒：追踪利用多样化来访者人设智能体与专业督导判别器进行离线策略强化学习（RLAIF）的训练范式，在不触碰真实用户隐私的前提下提升长程策略规划能力。
- [ ] 全球消费级情绪健康工具与数字疗法（DTx）分级监管规范：持续跟踪 FDA、欧盟 AI 法案及各国行业标准对“非临床心理健康自助产品（Wellness Coaching）”与严肃医疗器械的合规边界及透明度披露要求。

### 05. 长期记忆温暖陪伴 Agent 与开源桌面/毛绒语音硬件 (ESP32)

- [ ] ESP32-P4 与端侧轻量级多模态芯片普及：在微控制器本地融合视觉眼神追踪、触觉压力传感阵列与更自然的端侧全双工唤醒打断（On-Device Smart Turn）
- [ ] Local-First 家庭隐私陪伴网关：以 OpenToys 与本地化 xiaozhi-esp32-server 为代表，将儿童毛绒玩偶与心理倾诉数据 100% 留存在家庭边缘主机（Mac mini / NAS）中运行
- [ ] 原生端到端共情语音大模型（Speech-to-Speech Foundation Models）开源化：跳过传统 ASR→LLM→TTS 文本级联损耗，直接在声学 Token 层感知哽咽、叹息并以温暖副语言韵律回应
- [ ] 主动关怀与昼夜节律记忆巩固（Sleep-Time Compute）：借鉴 Letta 后台反思机制，陪伴 Agent 在夜间空闲期异步整合日间碎片对话、更新亲密度曲线并规划次日自然问候时机
- [ ] 端侧硬件全面标准化接入 MCP（Model Context Protocol）：让毛绒玩具与桌面机器人不仅能提供情绪价值，还能通过统一协议联动室内香薰、助眠灯光与白噪音等康养环境设备
- [ ] 柔性与体温感仿生硬件结构开源：硅胶呼吸胸腔、恒温发热模块与静音微型舵机与 ESP32 开源固件的标准化整合，强化触觉维度的催产素安抚效应

### 06. 性格心理量表 (Big5/MBTI) 与高精度天文星历开源算法库

- [ ] WASM 边缘端高精度星历计算：通过 WebAssembly 将 Swiss Ephemeris (@swisseph/browser) 与轻量化 .se1 星历分片下沉至 Cloudflare Workers 与移动端离线包，实现零服务端延迟的隐私优先星盘排算。
- [ ] 天文星历与心理测评 MCP Server 标准化：围绕 Model Context Protocol 构建确定性天体坐标、双人合盘相位矩阵与标准化量表计分工具链，彻底消除大语言模型在度数、宫位与节气推算上的算术幻觉。
- [ ] 基于 IRT/CAT 与 LLM 结合的对话式自适应心理测量：利用等级反应模型（GRM）动态选题，将传统 120 题静态枯燥问卷压缩为 15 题以内的沉浸式情境互动测评，兼顾高信效度与高完答率。
- [ ] 跨文化人格与星命融合图谱（East-West Fusion）：海外 Z 世代 Wellness 应用正从单一西方占星向“Big5/荣格 16 型 + 西方本命盘 + 东方四柱八字/紫微斗数（lunar-javascript / iztro）”多维交叉画像与社交合盘演进。
- [ ] 昼夜节律（Circadian Rhythm）与生物钟生理指标联动：结合 Apple Watch / Oura Ring 睡眠 HRV 数据与 SunCalc / Astronomy Engine 实时日照曙暮光、月相周期，打造可量化验证的身心节律健康订阅产品。
- [ ] 基于百万级开放常模的动态人群百分位校准：利用 OpenPsychometrics 等大规模匿名数据集按年龄、语种与文化背景建立动态分层常模（Norms），替代容易产生巴纳姆效应的粗放静态阈值切分。

### 07. 宠物科技 (PetTech)：品种姿态识别、宠物档案管理与智能看护

- [ ] 多宠家庭无感个体身份重识别（Pet Re-ID）：融合鼻纹特征、毛色花纹视觉嵌入（基于 BioCLIP / DINOv2 微调）与 RFID 微芯片信号，解决同品种多猫多犬家庭无需佩戴项圈即可精准归属进食、饮水与如厕数据的难题。
- [ ] 排泄物视觉早筛与泌尿/消化道数字生物标志物：在本地猫砂盆摄像头流水线中引入轻量化多模态视觉模型，自动检测软便、便血、尿团体积骤减及频繁空蹲行为，实现猫下泌尿道综合征（FLUTD）与慢性肾病（CKD）超早期预警。
- [ ] 智能养宠硬件去云端化与 ESPHome / Matter 原生固件：针对商业智能喂食器断网停摆或厂商停服风险，社区正加速推进基于 ESP32 / ESPHome 的开源替代控制板与本地 MQTT 协议逆向，推动宠物 IoT 全面走向局域网自治。
- [ ] 端侧实时动物疼痛与情绪微表情评估（Grimace Scale AI）：基于猫面部疼痛量表（FGS）与耳廓、胡须、眼眶关键点微表情数据，通过端侧姿态模型实时量化评估宠物术后疼痛等级与环境应激水平。
- [ ] 伴侣动物生物声学大模型与细粒度语义解码：超越传统犬吠/猫叫二值检测，结合自监督生物声学基座模型区分乞食、领地警报、疼痛哀鸣与分离焦虑啼叫，赋能双向智能安抚硬件。
- [ ] 异宠（爬宠、观赏鸟、水族）精准微环境闭环看护：将多光谱视觉体态异常检测（蜕皮受阻、缺氧浮头、羽色暗淡）与 Home Assistant 温湿度、UVB 光照及水质传感器深度耦合，拓展非猫犬伴侣动物科技边界。
- [ ] 开放宠物健康数据互操作协议与本地 AI 兽医伴诊 Agent：打通家庭自托管档案（如 EinVault）、穿戴式体征项圈与开源兽医临床系统（如 OpenVPM）之间的标准化病历交换格式，实现隐私优先的慢病依从性管理与就诊前智能摘要。

### 08. 宠物定制 AI 艺术肖像（油画/水彩/刺绣风）与 POD 跨境电商流水线

- [ ] 单图多宠零串色生成演进：追踪 FLUX Kontext 与 UNO 架构在 3 只以上异品种猫狗同框定制场景下的空间位置解耦与局部毛色斑纹精确绑定能力。
- [ ] AI 生成直通工业刺绣机（AI-to-DST/PES）：关注结合语义色彩量化、VTracer 矢量化与无头 CLI 版 Ink/Stitch 的全自动刺绣针迹密度规划管线，抢占高客单价真刺绣宠物卫衣与棒球帽市场。
- [ ] 店端秒级实时 AI 预览（Sub-2s Storefront Live Preview）：利用蒸馏加速版 FLUX / Klein 与 WebGPU 轻量化抠图，在买家结账前于 Shopify 商品页实时呈现定制油画/水彩样稿，将加购转化率提升 30% 以上。
- [ ] Agentic POD 自动化选品与履约（MCP 原生电商工作流）：通过 Printify MCP 与 Printful MCP Server，让多智能体自动完成节日爆款选品（母亲节/圣诞宠物挂件）、PSD 场景样机批量渲染、SEO 标题埋词与异常订单重路由。
- [ ] 专色分色与 DTF/UV 浮雕印刷纹理生成：探索 AI 同步输出 RGB 彩图与法线/高度白墨通道（White Ink / Emboss Layer），对接新一代 UV 打印定制宠物手机壳、亚克力夜灯与立体触感油画框。
- [ ] Etsy 原创与 AI 透明度合规策略：持续跟踪 Etsy 卖家政策对“买家提供宠物照片 + AI 辅助艺术设计 + 人工质检微调”定制服务类目的披露规范与版权保护边界。
- [ ] 宠物纪念疗愈周边（Pet Memorial & Loss Wellness）深度定制：融合宠物生前照片修复、天使光晕水彩风格化、个性化碑文排版与实木骨灰盒/纪念石激光矢量雕刻的高情感附加值产品线。

### 09. 消费级 App 移动订阅变现 (RevenueCat)、Onboarding 与留存设计

- [ ] Web-to-App (Web2App) 订阅漏斗合规化扩张：结合苹果外部购买链接政策松动与 RevenueCat Web Billing / Stripe，在广告落地页完成长问卷诊断与首单订阅以规避渠道高抽成并改善 SKAdNetwork 归因损耗。
- [ ] AI 智能体驱动的个性化动态定价与生成式付费墙：通过 MCP Server（如 RevenueCat AI Toolkit）与多臂老虎机（Multi-Armed Bandit）算法，根据问卷答案实时匹配最优试用时长、价格梯度与情绪化视觉模板。
- [ ] 反“断签羞耻弃用（Shame-Quit）”的弹性连胜系统：从非黑即白的严苛打卡转向“连胜冻结（Streak Freeze）+ 周目标达标率 + 指数平滑习惯强度分”，兼顾损失厌恶心理与身心健康场景的低压疗愈调性。
- [ ] 试用期全生命周期主动防流失与退款挽回（Refund Saver & Churn Win-back）：集成 Apple Consumption API 自动上报用户活跃消费证据降低恶意退款率，并在取消订阅流中嵌入暂停订阅（Pause）或降级挽留折扣。
- [ ] 可穿戴硬件数据联动的微行动打卡（Passive Streak）：打通 HealthKit / Health Connect 睡眠、心率变异性（HRV）与步数数据，将后台生理指标达标自动计入每日连胜，大幅降低低动机日的打卡摩擦。
- [ ] 声明式服务端驱动 UI（Server-Driven Onboarding & Paywalls）：不仅付费墙实现热更新，连同前置 20 步 Onboarding 问卷顺序、加载动效与权限请求时机均由云端配置动态下发与全链路联调实验。

### 10. TikTok / Reels / 小红书治愈系与萌宠短视频有机爆款获客

- [ ] TikTok Photo Mode 与小红书 Live Photo 动态治愈语录卡权重持续走高：多图滑动轮播配合微幅循环动效与白噪音，比纯视频制作成本低 70% 且收藏转发率高出 2~3 倍，成为冷启动最高效载体。
- [ ] MCP 协议驱动的社媒增长智能体闭环（Agentic Social Growth）：Postiz MCP、Xiaohongshu MCP 与 AsoBeast MCP 的组合正让独立团队实现“爆款钩子拆解—语录卡渲染—跨平台排期—ASO 调词”半自动巡航。
- [ ] 桌面锁屏小组件（Lock Screen Widgets）与双人/养宠互动原生裂变：以电子萌宠与情绪陪伴状态同步为代表的“产品内建社交道具”，在短视频镜头中具备极强自传播属性，大幅降低获客摩擦。
- [ ] Apple App Store 语义搜索升级与 Custom Product Pages（CPP）千人千面承接：将特定 TikTok UGC 爆款叙事（如宠物分离焦虑 vs 晚间助眠冥想）路由至专属定制商店页，显著拉升下载转化率。
- [ ] AI 宠物肖像即时预览与 POD 柔性供应链融合：在独立站商详页嵌入一键宠物照片转治愈水彩/线描插画预览，配合 Pinterest 节日礼赠趋势提前锁单，大幅抬升宠物 POD 客单价与毛利率。
- [ ] 平台批量 AI 同质化限流与“真人实拍 + Rive 治愈动效叠层”混合叙事崛起：纯 AI 混剪素材边际效益递减，真实养宠/生活 Lo-Fi 镜头叠加轻量插画状态机 UI 的半原生内容更具算法推荐生命力。

### 11. 情绪陪伴与心理健康应用安全红线、危机干预与上架审核合规

- [ ] 加州 SB 243 及后续未成年人 AI 保护法案（如禁止无监督未成年人 AI 心理治疗条款）在全美各州与欧盟 AI 法案（EU AI Act 高风险情绪识别禁令）中的执法判例演进
- [ ] Apple Declared Age Range API 与 Google Play 年龄信号 API 在消费级 AI 伴侣类应用中的强制分级合规要求
- [ ] 端侧超低延迟多模态危机检测小模型（如 1B-2B 级音频语调哭泣/哽咽与文本联合自伤风险评估）的隐私安全落地
- [ ] FDA 数字健康咨询委员会针对生成式 AI 心理健康设备（Generative AI Mental Health SaMD）与消费级 General Wellness 产品的最新边界执法函（Warning Letters）
- [ ] FDA 兽药中心（CVM）与 AVMA 针对消费级 AI 宠物拍照识病、多模态项圈体征监测产品的兽医器械分类与远程分诊（Teletriage）新规
- [ ] 针对长上下文拟人陪伴 AI 的“病态情感依恋（Emotional Dependency）”与“妄想强化（Psychosis/Sycophancy Amplification）”临床评测基准标准化

### 12. 数字健康、量化自我 (Quantified Self) 与消费级 AI 创业合集

- [ ] 端侧多模态小模型 (On-Device SLMs) 与 Apple HealthKit / Google Health Connect 的零云端隐私健康推理架构
- [ ] Model Context Protocol (MCP) 在多品牌穿戴设备 (Oura / WHOOP / Garmin / 连续血糖仪 CGM) 跨源因果分析中的标准化演进
- [ ] 基于生物反馈 (HRV、睡眠分期、皮肤电反应) 动态调节干预时机与话术的自适应微习惯 AI Agent (JITAI)
- [ ] 消费级心理健康 AI 陪伴应用的安全护栏、危机识别基准与临床循证 (CBT / ACT) 疗效评估体系
- [ ] 结合 a16z 消费级 AI 付费数据的垂直健康订阅商业模式：从泛对话工具向高留存个人生命操作系统 (Life OS) 演进
- [ ] 基于 SMART-on-FHIR 与可验证健康凭证的个人电子病历 (PHR) 和日常消费级穿戴数据双向融合实践
