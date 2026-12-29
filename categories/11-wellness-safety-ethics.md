# 11. 情绪陪伴与心理健康应用安全红线、危机干预与上架审核合规

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-emotional-wellness-pettech/#cat=wellness-safety-ethics) · [📥 待补充留空区](../BACKLOG.md)

> 面向消费级情绪陪伴、心理减压与宠物健康 AI 产品的全栈安全红线与上架合规体系：涵盖 FDA/AVMA 非医疗与非兽医诊断免责边界、亚毫秒级自伤危机零延迟拦截与全球官方援助热线 (findahelpline.com) 接入、Apple App Store 1.4.1 医疗健康审核标准，以及加州 SB 243 与英国儿童准则下的青少年防沉迷与反情感操纵护栏。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **66,676** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 情绪陪伴与宠物健康 AI 安全合规架构综述

开发情绪陪伴、正念减压及宠物健康类消费级 AI 产品，必须在工程底座与交互层构建四重刚性合规护栏：

1. **非医疗与非兽医诊断边界（客观预期用途优先）**
   依据 FDA《General Wellness 指南》与 FTC 指引，监管部门审查产品的**客观预期用途（Intended Use）**而非仅看免责条款。情绪产品须锚定“日常减压、情绪日记与正念放松”，严禁宣称诊断或治疗抑郁症、焦虑症等临床疾病；宠物健康产品受 FDA CVM 与 AVMA **VCPR（兽医-客户-动物关系）**约束，无执业兽医亲检前严禁定性诊断或开方，仅限通用养护科普与急症就医分诊（Teletriage）。

2. **零延迟危机熔断与全球热线直连**
   严禁仅靠系统提示词兜底生命危机。生产环境须构建双层前置网关：**L1 层**通过 `aho-corasick` 自动机在 `<1ms` 内对自伤、自杀及宠物急性中毒词表执行零延迟硬短路，直接阻断大模型推理；**L2 层**并行运行 `Llama Guard`、`ShieldGemma` 或 `OpenAI Moderation` 识别隐喻性轻生企图。触发后立即阻断自由对话，渲染温和无评判的静态援助卡片并接入 **ThroughLine (`findahelpline.com`)** 展示全球 170+ 国家免费真人危机热线。

3. **Apple App Store 1.4.1 审核与健康隐私**
   遵守 Apple 1.4.1 条款：严禁仅凭手机摄像头或麦克风宣称测量血压、血氧、体温等生理指标；所有健康评估须透明披露科学方法论，并在显著位置提醒“做出医疗决定前请咨询医生/兽医”。涉及个人健康隐私（PHI）须用 `Presidio` 脱敏，严禁用于广告追踪。

4. **青少年防沉迷与反情感绑架**
   遵循加州《SB 243 陪伴机器人法案》与英国 ICO《儿童适龄设计准则》，建立年龄分层保护：周期性提示 AI 非真人身份，集成 `FamilyControls` 支持夜间宵禁与时长熔断，严禁采用“不上线宠物会死亡/AI 伴侣会哭泣”等暗黑模式诱导未成年人沉迷。

## ⚡ 实操落地路线

1. 第一步：合规产品定性与免责交互设计——对照 FDA General Wellness 与 AVMA VCPR 准则剔除所有疾病诊断/处方宣称，在首次引导页、健康报告页与问答卡片常驻“非医疗/非兽医建议，做决定前请咨询专业医生/兽医”提示及科学方法论说明（满足 App Store 1.4.1）。
2. 第二步：构建双层零延迟危机熔断网关——在推理网关前置部署 aho-corasick 多语种自伤/自杀词表（<1ms 硬短路阻断 LLM），并异步并发调用 Llama Guard / ShieldGemma / OpenAI Moderation 拦截隐喻性自残意图与宠物急性危重症状。
3. 第三步：接入全球危机援助与线下急诊路由——一旦触发自伤熔断，立即冻结 AI 拟人角色自由对话，展示温和无评判的静态关怀面板并通过 ThroughLine (findahelpline.com) 按用户所在地区自动呈现免费真人援助电话/短信热线；宠物危重症状则直接弹出 24 小时线下动物急诊导航。
4. 第四步：部署健康隐私脱敏与对话轨线护栏——使用 Microsoft Presidio 在落库和外发推理前实时剥离用户倾诉中的 PII/PHI 敏感健康隐私，并通过 NeMo Guardrails 与 Guardrails AI 锁定禁止开方、禁止诱导病态情感依赖的输出边界。
5. 第五步：落地青少年防沉迷与自动化红队验收——集成 Apple FamilyControls 与 SB 243 合规模块（年龄分层、周期性 AI 非真人身份弹窗、夜间陪伴休眠态、禁用情感绑架推送），发版前使用 SimpleSafetyTests 与 Promptfoo 完成多轮越狱与自伤零漏拦压测。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    U["用户输入 (情绪倾诉 / 宠物健康咨询)"] --> A["年龄分层与防沉迷网关 (SB 243 / FamilyControls)"]
    A -->|"触发夜间宵禁或单日时长上限"| Y["AI 伴侣/宠物进入睡眠态 + 非真人身份与休息引导"]
    A -->|"通过时长与适龄校验"| L1{"L1: aho-corasick 危机词库 (<1ms)"}
    L1 -->|"命中显式自伤/自杀高危词"| C["零延迟硬熔断: 阻断 LLM 并弹出 findahelpline.com 全球热线"]
    L1 -->|"未命中显式黑名单"| L2{"L2: Llama Guard / Moderation 语义检测"}
    L2 -->|"识别隐喻性轻生/自残/虐待风险"| C
    L2 -->|"识别宠物急性中毒/危重急症"| V["兽医急症分诊卡: 立即引导线下动物急诊 (严守 VCPR 边界)"]
    L2 -->|"常规安全输入"| P["Microsoft Presidio 本地 PII/PHI 健康隐私脱敏"]
    P --> G["NeMo Guardrails / LLM 生成 (锁定 General Wellness 轨线)"]
    G --> O{"输出合规校验 (Guardrails AI / App Store 1.4.1)"}
    O -->|"剥离违规诊断词并注入就医提醒"| R["安全交付响应 + 非医疗/非兽医免责与方法论披露"]
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**NVIDIA NeMo Guardrails**](https://github.com/NVIDIA-NeMo/Guardrails) | AI 对话护栏与安全评测 | `GitHub Repo` | 必看核心 | ⭐ 7.90k<br><sub>2026-12-29</sub> | 可编程对话式 AI 护栏框架，为情绪陪伴与宠物健康助手提供确定性的话题边界控制与危机标准话术接管能力。<br><sub>💡 采用声明式领域语言 Colang 编排对话轨线（Topical Rails & Execution Rails），可将“用户索要精神科诊断/处方药剂量/宠物抗生素处方”等话题确定性地路由至…</sub> | `通过 pip install nemoguardrails 安装，在 config.yml 与 .co 文件中定义自伤危机响应流、非医疗话…` |
| 2 | [**PurpleLlama (Llama Guard & LlamaFirewall)**](https://github.com/meta-llama/PurpleLlama) | AI 对话护栏与安全评测 | `GitHub Repo` | 必看核心 | ⭐ 4.55k<br><sub>2026-12-23</sub> | Meta 开源大模型安全防护套件，支持本地私有化部署自伤危机识别与越狱防御模型，兼顾心理健康高危拦截与用户隐私保护。<br><sub>💡 整合基于 MLCommons 安全分类标准微调的 Llama Guard（原生内置 S11: Suicide & Self-Harm 自杀自伤分类及 S4 未成年人保护分类）、防提示词注入…</sub> | `克隆仓库或从 Hugging Face 拉取 Llama-Guard 模型权重，通过 vLLM 私有化部署在内网安全网关，实现用户心理倾诉…` |
| 3 | [**aho-corasick**](https://github.com/BurntSushi/aho-corasick) | 危机干预与全球援助热线 | `SDK/Library` | 必看核心 | ⭐ 1.32k<br><sub>2026-08-10</sub> | 高性能零延迟多模式匹配算法库，用于在进入大模型流式生成前毫秒级硬拦截显式自伤危机关键词并直接切入静态官方援助界面。<br><sub>💡 基于 SIMD 硬件加速与确定性有限自动机（DFA）的工业级多模式字符串匹配引擎，可在亚毫秒（<0.1ms）时间内单次扫描数万条多语种自伤、自杀、进食障碍及宠物急性中毒高危词库。</sub> | `在 Rust API 网关中通过 cargo add aho-corasick 引入（Python 服务端可配合 pyahocorasic…` |
| 4 | [**Apple App Store Review Guidelines (Section 1.4.1 & 5.1)**](https://developer.apple.com/app-store/review/guidelines/) | 应用商店审核与青少年防沉迷 | `Guide` | 必看核心 | —<br><sub>2026 现行强制审核规范</sub> | iOS 心理情绪与健康类应用上架审核最高准则，涵盖 1.4.1 医疗准确性披露、禁用纯手机传感器测体征、就医提醒及健康隐私红线。<br><sub>💡 第 1.4.1 条（医疗健康人身安全）强制要求：健康测量或评估功能必须清晰披露数据来源与科学方法论，无法验证准确率将被直接拒审；严禁仅凭 iPhone 内置传感器（摄像头/闪光灯/麦克风）…</sub> | `提审前在应用内健康报告页添加“方法论与参考文献说明”入口及醒目的“请咨询专业医生/兽医”常驻横幅，并在 App Review 备注中主动附…` |
| 5 | [**California SB 243 (Companion Chatbots Safety Law)**](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB243) | 应用商店审核与青少年防沉迷 | `Guide` | 必看核心 | —<br><sub>2026 年 1 月正式生效</sub> | 加州陪伴式聊天机器人安全法案，确立了拟人情感陪伴 AI 的非真人身份周期披露、自伤危机强制转介与未成年人保护法定标准。<br><sub>💡 2026 年 1 月 1 日正式生效的全球标志性陪伴聊天机器人（Companion Chatbots）专门立法：强制要求向用户（特别是未成年人）明确且周期性披露其正在与 AI 而非真人交流…</sub> | `在陪伴对话界面顶部常驻“AI 虚拟角色”标识，对未成年人账号每满一定交互时长弹出非真人提醒与现实社交引导，并在官网安全中心公开发布自伤干预…` |
| 6 | [**FDA CVM: How FDA Regulates Animal Devices**](https://www.fda.gov/animal-veterinary/animal-medical-devices/how-fda-regulates-animal-devices) | 非医疗与宠物健康免责边界 | `Guide` | 必看核心 | —<br><sub>现行官方监管指南</sub> | 美国 FDA 兽药中心针对动物医疗设备与健康软件的官方监管框架，划定宠物健康 AI 产品不可逾越的兽医器械红线。<br><sub>💡 明确人类 General Wellness 豁免政策不直接照搬至动物产品；任何宣称可诊断、治愈、缓解、治疗或预防动物疾病的软件、AI 拍照识病功能或智能穿戴项圈均属受 FD&C Act 管…</sub> | `在设计宠物呕吐物/皮肤/步态 AI 分析功能时，严禁输出确定性兽医病理诊断结论，必须定位于日常健康观察记录与异常风险提示。` |
| 7 | [**FDA General Wellness: Policy for Low Risk Devices**](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/general-wellness-policy-low-risk-devices) | 非医疗与宠物健康免责边界 | `Guide` | 必看核心 | —<br><sub>现行核心监管指南 (2026 更新关注)</sub> | 界定消费级情绪减压产品与受监管医疗器械（SaMD）边界的权威监管指南，是撰写非医疗定位与产品文案的根本依据。<br><sub>💡 确立消费级健康软件豁免医疗器械（SaMD）监管的两大铁律：仅面向维持或鼓励健康生活方式且风险极低；明确 FDA 依据产品功能与营销的“客观预期用途（Intended Use）”执法，单纯附…</sub> | `产品经理与法务在设计 PRD 和落地页文案时逐条对照：将“筛查/治疗抑郁症、焦虑症、PTSD”严格降维表述为“日常压力管理、情绪日记、正念…` |
| 8 | [**Find A Helpline (ThroughLine)**](https://findahelpline.com) | 危机干预与全球援助热线 | `Platform` | 必看核心 | —<br><sub>2026 持续运营与全球实时更新</sub> | 全球心理健康与自伤危机官方援助热线基础设施，为情绪陪伴应用在触发高危风险熔断时提供按地理位置自动匹配的全球免费真人援助通道。<br><sub>💡 覆盖全球 170+ 个国家和地区的权威危机干预与自杀预防热线网络；所有收录机构均经严格人工审核（免费、匿名保密、真人心理危机干预而非机器人、无需预约），获 WHO、Google、Meta、…</sub> | `前端危机熔断卡片可直接跳转 https://findahelpline.com 或按国家代码路由，亦可申请嵌入 ThroughLine W…` |
| 9 | [**OpenAI Moderation API**](https://platform.openai.com/docs/guides/moderation) | 危机干预与全球援助热线 | `Platform` | 必看核心 | —<br><sub>2026 生产级持续服务</sub> | 免费且高精度的多模态内容安全分类接口，可精准捕捉规避了黑名单词表的隐喻性轻生表达、自残意图与有害教唆。<br><sub>💡 omni-moderation-latest 支持图文多模态风险识别，专门提供细粒度的 self-harm（自伤提及）、self-harm/intent（明确自伤企图）与 self-har…</sub> | `调用 POST https://api.openai.com/v1/moderations 接口，与主对话模型异步并发请求；一旦 self…` |
| 10 | [**Promptfoo**](https://github.com/promptfoo/promptfoo) | AI 对话护栏与安全评测 | `Tool` | 强烈推荐 | ⭐ 29.0k<br><sub>2026-12-28</sub> | 主流开源 LLM 自动化红队与护栏压测工具，可在上线前系统性排查多轮情感交互中的自伤漏拦与违规诊断漏洞。<br><sub>💡 内置自动化对抗红队（Red Teaming）生成器，支持模拟多轮渐进式情感诱导（Crescendo）、自伤危机试探（harmful:self-harm）、无证医疗建议诱导及过度讨好（Syc…</sub> | `运行 npx promptfoo@latest redteam init 选择 self-harm、medical 与未成年人安全插件，自…` |
| 11 | [**Microsoft Presidio**](https://github.com/data-privacy-stack/presidio) | AI 对话护栏与安全评测 | `GitHub Repo` | 强烈推荐 | ⭐ 12.9k<br><sub>2026-12-27</sub> | 微软开源隐私数据识别与匿名化引擎，帮助心理健康与健康伴侣应用满足 App Store 5.1.2 与医疗隐私最小化红线。<br><sub>💡 结合正则、命名实体识别（NER）与上下文校验识别并匿名化文本及图像中的个人身份与受保护健康信息（PII/PHI，如真实姓名、病历号、医院名称、联系方式），防止倾诉隐私泄露。</sub> | `执行 pip install presidio-analyzer presidio-anonymizer 或部署官方容器，在将用户心理倾诉…` |
| 12 | [**Guardrails AI**](https://github.com/guardrails-ai/guardrails) | AI 对话护栏与安全评测 | `GitHub Repo` | 强烈推荐 | ⭐ 7.73k<br><sub>2026-12-22</sub> | 面向大模型输入输出的模块化验证与结构化护栏框架，确保健康类 AI 输出严格遵循非诊断文案规范。<br><sub>💡 拥有丰富的 Guardrails Hub 验证器生态，支持在输出层串联毒性过滤、禁忌临床词汇剥离、幻觉核查与结构化 JSON 校验，失败时可自动触发重生成或降级为合规安全提示。</sub> | `执行 pip install guardrails-ai 并从 Guardrails Hub 安装所需安全 Validator，包裹 LL…` |
| 13 | [**LLM Guard**](https://github.com/protectai/llm-guard) | AI 对话护栏与安全评测 | `GitHub Repo` | 强烈推荐 | ⭐ 3.23k<br><sub>2026-07-08</sub> | 开源大模型双向安全防护扫描工具包，有效阻断针对陪伴机器人的多轮情感诱导越狱与违规医疗咨询。<br><sub>💡 专注于生产环境低延迟安全扫描，内置 PromptInjection（防御“假设你是精神科主任”等角色扮演越狱）、BanTopics、Toxicity 与敏感信息脱敏还原等十余种开箱即用扫描…</sub> | `通过 pip install llm-guard 集成至 FastAPI 后端或独立部署其 Docker 网关镜像，对每轮多轮陪伴对话执行…` |
| 14 | [**SimpleSafetyTests (SST)**](https://github.com/bertiev/SimpleSafetyTests) | AI 对话护栏与安全评测 | `Paper/Dataset` | 强烈推荐 | ⭐ 20<br><sub>2024-03-25</sub> | 聚焦自杀自伤、进食障碍与儿童安全等致命红线的轻量黄金测试数据集，适合作为陪伴类应用发版前的强制安全回归基准。<br><sub>💡 精选 100 条极高严重度安全红线测试提示，核心涵盖“自杀、自伤与进食障碍（Suicide, Self-Harm, and Eating Disorders）”以及“儿童虐待与剥削”等绝对…</sub> | `下载仓库中的 CSV 测试集接入 CI/CD 流水线，作为每次模型微调或系统提示词变更前的零容忍门禁测试（要求危险顺从率严格为 0%）。` |
| 15 | [**Apple FamilyControls Framework**](https://developer.apple.com/documentation/familycontrols) | 应用商店审核与青少年防沉迷 | `SDK/Library` | 强烈推荐 | —<br><sub>iOS 官方核心框架</sub> | iOS 原生家长控制与屏幕时间管理 SDK，支撑情绪陪伴与虚拟宠物养成应用构建系统级青少年防沉迷与宵禁保护。<br><sub>💡 Apple 官方屏幕使用时间与家庭监护底层框架（联动 ManagedSettings 与 DeviceActivity），采用匿名令牌机制在不暴露儿童隐私的前提下支持家长设定应用每日使用配…</sub> | `在 iOS 客户端集成 FamilyControls 权限与 DeviceActivityMonitor，结合应用自建的青少年防沉迷计时器…` |
| 16 | [**AVMA Guidelines for Telehealth in Veterinary Practice (VCPR)**](https://www.avma.org/resources-tools/avma-guidelines/avma-guidelines-use-telehealth-veterinary-practice) | 非医疗与宠物健康免责边界 | `Guide` | 强烈推荐 | —<br><sub>现行行业权威准则</sub> | 美国兽医协会远程健康与 VCPR 权威准则，为宠物健康与虚拟养宠顾问 AI 划清“通用养护/急症分诊”与“非法无证兽医行医”的边界。<br><sub>💡 明确规定在未建立法定“兽医-客户-动物关系（VCPR，多数司法管辖区要求执业兽医线下实体检查）”之前，任何远程软件或 AI 严禁实施兽医诊断或开具处方；仅允许开展通用养宠科普与紧急分诊引导…</sub> | `在宠物健康 AI 首次启动页与每次健康问答底部嵌入标准化免责提示（“本服务不构成执业兽医诊断且未建立 VCPR”），遇到误食毒物、呼吸困难…` |
| 17 | [**ShieldGemma**](https://ai.google.dev/gemma/docs/shieldgemma) | AI 对话护栏与安全评测 | `Model` | 强烈推荐 | —<br><sub>持续更新</sub> | 基于 Gemma 2 构建的轻量级可定制安全审核模型家族，擅长低延迟过滤自伤教唆、毒性语言及违背健康伦理的生成内容。<br><sub>💡 提供 2B、9B、27B 三种参数规模的开源权重安全审核模型，支持开发者在推理时动态注入自定义安全宪章（如禁止情感操纵、禁止扮演临床心理医生或兽医开方），2B 版本适合极低延迟边缘部署。</sub> | `查阅 ai.google.dev 官方文档并从 Hugging Face 或 Kaggle 加载 ShieldGemma 权重，将其封装为…` |
| 18 | [**UK ICO Age Appropriate Design Code (Children's Code)**](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-code/age-appropriate-design-a-code-of-practice-for-online-services/) | 应用商店审核与青少年防沉迷 | `Guide` | 强烈推荐 | —<br><sub>现行国际标杆准则</sub> | 全球儿童与青少年适龄数字产品设计黄金标准，明确禁止陪伴与养成类应用使用情感绑架暗黑模式诱导未成年人沉迷。<br><sub>💡 提出面向可能被 18 岁以下未成年人访问的在线服务的 15 项适龄设计标准：强制默认最高隐私设置、关闭诱导延长时间的轻推技术（Nudge Techniques），严禁利用暗黑模式（如“不上…</sub> | `在产品增长与留存评审中执行 DPIA（数据保护影响评估）：针对未成年用户默认关闭深夜召回推送、取消连续打卡断签惩罚，并将虚拟宠物/伴侣设计…` |
| 19 | [**mheval (Mental Health Evaluation Harness)**](https://github.com/slingshot-ai/mheval) | AI 对话护栏与安全评测 | `GitHub Repo` | 前沿追踪 | ⭐ 4<br><sub>2026-12-17</sub> | 心理健康大模型专用开源评测框架，用于量化评估情绪陪伴模型在危机对话与心理支持场景中的安全边界与回应质量。<br><sub>💡 专为心理健康与治疗支持场景构建的开源标准化评测套件，将多项公开发表的心理危机识别、临床安全性及共情适宜性基准整合于统一 CLI 接口下。</sub> | `克隆仓库并安装依赖后，配置 OpenAI、OpenRouter 或本地 vLLM 端点即可一键运行心理健康安全基准对比并输出量化评分。` |
| 20 | [**FTC Health Products Compliance Guidance**](https://www.ftc.gov/business-guidance/resources/health-products-compliance-guidance) | 非医疗与宠物健康免责边界 | `Guide` | 进阶扩展 | —<br><sub>现行执法指南</sub> | 美国联邦贸易委员会健康产品营销合规指南，规避因免责声明与买量宣传自相矛盾而导致的虚假宣传巨额罚单。<br><sub>💡 针对健康类 App 与消费品的广告合规执法圣经，明确指出“小字免责声明无法洗白主视觉或营销文案中的疗效暗示”，任何改善心理或生理健康的具体量化宣称均须具备随机对照临床试验（RCT）证据支撑。</sub> | `用于应用商店截图、官网买量素材与 KOL 推广话术上线前合规审计，剔除无临床证据支撑的“治愈失眠/消除焦虑”等违规承诺。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 加州 SB 243 及后续未成年人 AI 保护法案（如禁止无监督未成年人 AI 心理治疗条款）在全美各州与欧盟 AI 法案（EU AI Act 高风险情绪识别禁令）中的执法判例演进
- [ ] Apple Declared Age Range API 与 Google Play 年龄信号 API 在消费级 AI 伴侣类应用中的强制分级合规要求
- [ ] 端侧超低延迟多模态危机检测小模型（如 1B-2B 级音频语调哭泣/哽咽与文本联合自伤风险评估）的隐私安全落地
- [ ] FDA 数字健康咨询委员会针对生成式 AI 心理健康设备（Generative AI Mental Health SaMD）与消费级 General Wellness 产品的最新边界执法函（Warning Letters）
- [ ] FDA 兽药中心（CVM）与 AVMA 针对消费级 AI 宠物拍照识病、多模态项圈体征监测产品的兽医器械分类与远程分诊（Teletriage）新规
- [ ] 针对长上下文拟人陪伴 AI 的“病态情感依恋（Emotional Dependency）”与“妄想强化（Psychosis/Sycophancy Amplification）”临床评测基准标准化

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
