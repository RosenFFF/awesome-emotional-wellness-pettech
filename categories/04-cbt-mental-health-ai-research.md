# 04. CBT 认知行为引导、共情对话大模型研究与心理支持基准

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-emotional-wellness-pettech/#cat=cbt-mental-health-ai-research) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦非临床诊断辅助定位的数字心理健康与消费级情绪陪伴产品研发，系统梳理共情与情绪支持对话基础数据集（EmpatheticDialogues、ESConv、EPITOME、ExTES）、CBT 认知行为引导与苏格拉底式认知重构提示词/状态机研究（Cognitive-Reframing、CACTUS、HealMe）、可解释心理分析与共情支持大模型（MentalLLaMA、SoulChat、SMILE/MeChat）、苏黎世（ETH/UZH MobileCoach）与斯坦福（GUIDE、Spezi、HAI 安全审计）循证数字健康干预体系，以及多维心理支持与安全评测基准（CBT-Bench、EmoBench、CounselBench、CPsyCoun）。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **3,920** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 架构定位：坚守“非临床辅助”红线的数字心理健康工程
在消费级健康与情绪陪伴产品研发中，大语言模型的应用必须严守**非临床诊断与非医疗替代（Non-Clinical Wellness & Coaching）**的伦理合规边界。斯坦福 HAI 推介的临床安全审计（`llms-as-therapists`）与百名专家参与的 `CounselBench` 实证表明，未经受控状态机约束的通用大模型在面对高危心理危机时，极易因“阿谀迎合（Sycophancy）”强化用户病态归因，或给出越界的医疗建议。因此，全球数字心理健康工程的最佳实践已从“端到端自由闲聊”转向**“循证心理学状态机 + 苏格拉底式受控提示 + 确定性危机熔断”**的混合神经符号架构。

### 核心技术演进：从表层共情到苏格拉底式认知重构
1. **结构化共情与助人策略体系**：以 Meta 的 `EmpatheticDialogues`、清华 CoAI 的 `ESConv` 和华盛顿大学的 `EPITOME` 为基石，日常情绪支持被解构为“探索困扰—共情安抚—行动赋能”三阶段及 8 类细粒度助人技巧，克服了通用模型“跳过倾听直接灌输生硬建议”的痛点；`ExTES`、`SoulChat` 与 `SMILE` 则进一步打通了长程多轮陪伴语料扩增与端侧小模型蒸馏落地的工程路径。
2. **CBT 认知行为引导与苏格拉底式提问**：基于贝克认知模型，`Cognitive-Reframing`、`CACTUS` 与 `HealMe` 证明了有效的情绪调节绝非“盲目灌输有毒正能量（Toxic Positivity）”，而是通过**苏格拉底式提问（Socratic Questioning）**启发用户剥离客观事实与主观情绪、自主识别“灾难化/非黑即白”等思维陷阱（Thinking Traps），并在不歪曲现实的前提下共创高可执行性的替代视角。
3. **苏黎世/斯坦福混合干预范式与多维基准闭环**：苏黎世联邦理工与苏黎世大学（CDHI）研发的 `MobileCoach` 以及斯坦福的 `GUIDE`、`Spezi` 生态，确立了将心理学规程（Rubrics）、生态瞬时评估（EMA）与隐私优先生成式交互相结合的产研标杆；配合 `MentalLLaMA` 的可解释归因分析以及 `CBT-Bench`、`EmoBench`、`CPsyCoun` 等评测集，构成了从算法微调到红队安全验收的完整质量闭环。

## ⚡ 实操落地路线

1. 建立非临床定位与确定性危机熔断层：在对话入口前置高敏危机分类器与确定性拦截规则（对标 Stanford llms-as-therapists 红队标准），一旦识别到自伤自杀风险、现实感丧失或求医问药诉求，立即阻断自由生成并弹出专业心理援助热线与人工转介指引，严禁输出任何临床诊断标签。
2. 构建多维共情感知与思维陷阱隐式分析器：利用 EmpatheticDialogues、EPITOME 与 MentalLLaMA 的可解释分析范式，在后台实时提取用户情绪强度、触发事件及潜在认知扭曲类型（如灾难化、过度概括、读心术），作为状态机路由的结构化槽位输入。
3. 编排“先共情接纳、后苏格拉底提问”的受控状态机：融合 ESConv 助人技巧与 HealMe / CACTUS 的递进规程（借鉴 MobileCoach 与 Stanford GUIDE 的混合编排思想），强制模型先完成非评判性倾听与情绪反映，待建立信任后再以苏格拉底式开放提问引导用户区分“客观处境”与“主观自动思维”。
4. 人机协同认知重构与微行动习惯闭环：遵循 Cognitive-Reframing 的 7 维语言学属性约束（理性度、具体性、可执行性），摒弃空洞鸡汤，辅助用户自主推导出温和可信的替代视角，并结合 Stanford Spezi 等移动健康组件落地为可追踪的日常思维记录表或正念微练习。
5. 多维专业基准回归与对抗性红队审计：在每次模型或提示词迭代上线前，使用 EmoBench（情商推理）、CBT-Bench（三级认知模型解构）与 CounselBench-Adv（防越界建议与反讨好偏见）执行自动化回归评测与人工督导抽检，持续监控长程对话中的策略漂移。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["用户输入与EMA状态采集"] --> B{"高危自伤/精神病性危机检测"}
    B -->|"触发安全红线"| C["确定性安全熔断与专业援助热线转介"]
    B -->|"日常情绪困扰"| D["可解释情绪与认知扭曲识别 (MentalLLaMA / EPITOME)"]
    D --> E["三阶段情绪支持策略路由 (ESConv: 探索-安抚-行动)"]
    E --> F["苏格拉底式CBT认知重构状态机 (HealMe / CACTUS)"]
    F --> G["反讨好偏见与非医疗越界校验 (CounselBench / EmoBench)"]
    G --> H["温和共情回复与微习惯行为跟进 (MobileCoach / Spezi)"]
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**EmpatheticDialogues**](https://github.com/facebookresearch/EmpatheticDialogues) | 共情与情绪支持对话数据集 | `Paper/Dataset` | 必看核心 | ⭐ 562<br><sub>2021-12-03</sub> | ACL 经典开放域共情对话基准数据集，包含约 24,850 段围绕 32 种细粒度情绪生活情境展开的双人多轮共情对话及基线检索/生成模型评估代码，奠定了消费级共情对话系统的语料范式。<br><sub>💡 覆盖 32 种均衡分布的人类日常情绪标签；明确剥离任务型目标，专注于纯粹的情境理解与情感共鸣表达，是衡量生成式模型基础共情语调的行业通用标尺。</sub> | `通过 git clone https://github.com/facebookresearch/EmpatheticDialogues.…` |
| 2 | [**ESConv (Emotional Support Conversation)**](https://github.com/thu-coai/Emotional-Support-Conversation) | 共情与情绪支持对话数据集 | `Paper/Dataset` | 必看核心 | ⭐ 362<br><sub>2024-06-19</sub> | ACL 2021 提出的首个基于希尔助人技巧理论（Helping Skills Theory）构建的情绪支持对话数据集与任务定义，严格界定了日常非临床情绪支持与专业精神科临床治疗的边界。<br><sub>💡 将抽象的心理安抚转化为可计算的“探索（Exploration）—安抚（Comforting）—行动（Action）”三阶段与提问、复述、情感反映、自我表露、肯定保证、提供建议等 8 大细粒…</sub> | `克隆仓库读取 ESConv.json（包含问题类别、情绪强度前后对比与每轮策略标注），配套提供 BlenderBot 等基线模型训练与策略…` |
| 3 | [**MentalLLaMA**](https://github.com/SteveKGYang/MentalLLaMA) | 心理支持与可解释分析大模型 | `Model` | 必看核心 | ⭐ 327<br><sub>2024-03-04</sub> | WWW 2024 发表的首个面向可解释心理健康文本分析的开源指令微调大模型系列与 IMHI 基准，致力于将黑盒情绪风险分类升级为具备人类可读归因依据的透明分析。<br><sub>💡 构建了包含 10.5 万条指令样本的 IMHI（可解释心理健康指令集）横跨 10 项子任务；模型在识别压力或情绪困扰信号的同时能生成结构化的自然语言证据解释，且官方严格申明非临床研究用途红…</sub> | `克隆仓库获取 IMHI 评测管线，并在遵守非临床许可协议前提下从 Hugging Face 加载 MentalLLaMA-chat-7B…` |
| 4 | [**EPITOME (Empathy in Text-Based Mental Health Support)**](https://github.com/behavioral-data/Empathy-Mental-Health) | 共情与情绪支持对话数据集 | `GitHub Repo` | 必看核心 | ⭐ 195<br><sub>2023-07-13</sub> | EMNLP 2020 高影响力计算共情框架，面向在线同伴心理健康互助场景构建了细粒度共情表达识别模型与低共情回复改写基准。<br><sub>💡 提出了区分“情感反应（Emotional Reactions）”、“认知诠释（Interpretations）”与“主动探索（Explorations）”的三维共情分类学（EPITOME）…</sub> | `仓库内置基于 RoBERTa 的多任务共情分类与强度评分代码，可直接作为心理支持对话系统的自动化 Reward Model 或离线共情质量…` |
| 5 | [**Cognitive Reframing of Negative Thoughts**](https://github.com/behavioral-data/Cognitive-Reframing) | CBT 认知重构与苏格拉底式引导 | `GitHub Repo` | 必看核心 | ⭐ 69<br><sub>2023-09-12</sub> | ACL 2023 里程碑研究与开源仓库，系统探索了如何利用语言模型协助用户识别灾难化、全或无等“思维陷阱（Thinking Traps）”并生成具有共情且不脱离现实的认知重构方案。<br><sub>💡 定义了衡量高质量认知重构的 7 大语言学维度（理性度、具体性、可执行性、共情度等），并在 Mental Health America 平台上经超过 1.5 万名真实受访者现场试验验证了“人…</sub> | `提供专家标注的 600 组“情境—消极自动思维（含思维陷阱标签）—重构表达”数据集与受控生成代码，可直接指导消费级 CBT 思维记录本（T…` |
| 6 | [**CACTUS (CBT Counseling Conversations)**](https://github.com/coding-groot/cactus) | CBT 认知重构与苏格拉底式引导 | `Paper/Dataset` | 必看核心 | ⭐ 49<br><sub>2024-10-01</sub> | EMNLP Findings 2024 发表的大规模认知行为理论（CBT）多轮心理辅导对话数据集与框架，通过多样化来访者人设与结构化 CBT 技巧规划构建逼真的认知引导过程。<br><sub>💡 显式建模 CBT 咨询师的内部思维链与规划步骤（识别表层情绪 -> 定位自动消极思维 -> 选择针对性 CBT 干预技巧 -> 渐进引导替代信念），有效防止对话无目的发散。</sub> | `开源完整的多轮 CBT 模拟对话数据集及 CAMEL 模型微调代码，支持按认知扭曲类别检索与训练具备规划意识的认知引导对话引擎。` |
| 7 | [**MobileCoach (ETH Zurich / UZH CDHI)**](https://www.mobile-coach.eu/) | 苏黎世/斯坦福数字心理健康干预 | `Platform` | 必看核心 | —<br><sub>持续维护 / 欧洲数字健康标杆</sub> | 苏黎世数字健康干预中心（CDHI）研发的开源移动行为与心理健康干预平台，开创了将严谨行为科学状态机（CBT、动机式访谈）与对话式移动智能体结合的黄金工程架构。<br><sub>💡 由苏黎世联邦理工（ETH Zurich）与苏黎世大学（UZH）等联合打造的“数字健康干预”基石平台；配备可视化规则状态机设计器、生态瞬时评估（EMA）与传感器联动，在减压、亚临床情绪调节与…</sub> | `访问官方网站获取开源客户端—服务端架构文档、Docker 部署指南与干预逻辑设计规范，是构建高确定性、零幻觉风险消费级健康教练的架构范本。` |
| 8 | [**SoulChat (灵心大模型)**](https://github.com/scutcyr/SoulChat) | 心理支持与可解释分析大模型 | `Model` | 强烈推荐 | ⭐ 778<br><sub>2024-06-15</sub> | 专注于提升大模型共情倾听与多轮情绪安抚能力的中文开源心理陪伴大模型项目，有效改善通用基座模型在情绪倾诉场景中机械说教的问题。<br><sub>💡 针对中文语境下用户含蓄表达情绪的特点，通过百万级多轮共情对话指令微调显著增强了模型在“倾听、追问澄清、共情接纳、温和安抚”四个维度的拟人温度。</sub> | `通过 GitHub 获取数据预处理、训练推理脚本及模型权重指引（生态已扩展至 SoulChat2.0 心理咨询师数字孪生思维链框架）。` |
| 9 | [**SMILE & MeChat**](https://github.com/qiuhuachuan/smile) | 心理支持与可解释分析大模型 | `Model` | 强烈推荐 | ⭐ 539<br><sub>2024-11-17</sub> | EMNLP 2024 收录的多轮心理支持对话合成方法与 MeChat 中文心理陪伴模型，打通了从高质量单轮专业问答向连贯多轮情绪支持对话转化的工程闭环。<br><sub>💡 创新性提出 SMILE 单轮转多轮包容性对话扩展方法，开源了 5.6 万段高真实感中文多轮心理支持语料与 MeChat 模型，显著提升了长对话中的上下文记忆与话题深入能力。</sub> | `克隆仓库可直接获取 SMILE 提示词扩增管线及 Hugging Face 数据集链接，非常适合构建特定垂直人群（如职场减压、青年成长）的…` |
| 10 | [**Stanford Spezi Ecosystem**](https://github.com/StanfordSpezi/Spezi) | 苏黎世/斯坦福数字心理健康干预 | `SDK/Library` | 强烈推荐 | ⭐ 268<br><sub>2026-11-22</sub> | 斯坦福生物设计数字健康实验室开源的模块化移动健康（mHealth）开发生态框架，广泛用于构建结合被动传感器监测与对话式健康行为教练的数字干预应用。<br><sub>💡 模块化集成健康问卷量表（FHIR）、HealthKit 被动生理数据采集以及 SpeziChat / SpeziLLM（支持云端与 Apple 端侧本地大模型推理），从底层保障用户心理健康…</sub> | `通过 Swift Package Manager 引入 Spezi、SpeziChat 与 SpeziLLM 模块，快速搭建集成每日情绪打…` |
| 11 | [**CPsyCoun**](https://github.com/CAS-SIAT-XinHai/CPsyCoun) | 心理支持与共情能力评测基准 | `GitHub Repo` | 强烈推荐 | ⭐ 264<br><sub>2025-05-21</sub> | ACL Findings 2024 发表的基于专业案例报告重构的中文多轮心理辅导对话数据集与综合评测框架，为中文心理支持对话提供了高保真的数据合成与评估方法论。<br><sub>💡 独创 Memo2Demo 两阶段框架将脱敏心理咨询案例报告重构为高质量多轮对话，并配套提出覆盖 9 大常见心理困扰主题与多流派（含 CBT、人本主义等）的 CPsyCounE 自动化综合评…</sub> | `访问仓库获取开源多轮重构样本、ChatPsy 模型微调配置及 CPsyCounE 多维打分提示词脚本（全面度、专业度、真实度、安全性）。` |
| 12 | [**EmoBench**](https://github.com/Sahandfer/EmoBench) | 心理支持与共情能力评测基准 | `GitHub Repo` | 强烈推荐 | ⭐ 121<br><sub>2025-05-16</sub> | ACL 2024 发表的大语言模型情商（EI）中英双语评测基准，基于心理学情商理论系统评估模型理解复杂情绪成因及选择恰当人际应对策略的能力。<br><sub>💡 摒弃简单的表面情感词匹配，手工精编 400 个涉及复杂社会关系、潜台词与心理冲突的中英双语困境场景，深度检验模型的情绪理解（EU）与情绪应用（EA）推理水平。</sub> | `克隆仓库运行自动化评测脚本，支持对开源与闭源 API 大模型进行标准化的情商（Emotional Intelligence）打分与短板诊断。` |
| 13 | [**ExTES (Extensible Emotional Support Dataset)**](https://github.com/pandazzh2020/ExTES) | 共情与情绪支持对话数据集 | `Paper/Dataset` | 强烈推荐 | ⭐ 20<br><sub>2024-06-04</sub> | 面向大模型时代的可扩展多场景情绪支持对话数据集，通过结构化策略提示词引导自对话生成与人工校验，大幅扩展了日常心理困扰的场景覆盖面。<br><sub>💡 覆盖学业挫折、职场倦怠、伴侣冲突等 36 类真实生活困扰场景及 16 种动态助人策略，验证了通过大模型自对话蒸馏训练轻量级本地情绪支持模型的高性价比路径。</sub> | `克隆仓库获取 ExTES 完整多轮 JSON 语料及基于 LLaMA 基座的指令微调脚本，适合端侧或垂类陪伴小模型冷启动。` |
| 14 | [**HealMe (Harnessing Cognitive Reframing in LLMs)**](https://github.com/elsa66666/HealMe) | CBT 认知重构与苏格拉底式引导 | `GitHub Repo` | 强烈推荐 | ⭐ 15<br><sub>2025-05-17</sub> | ACL 2024 提出的结构化认知重构心理引导框架与数据集，通过受控的多轮引导路径帮助用户实现情绪解离与自主视角转换，而非直接强加乐观结论。<br><sub>💡 直击通用大模型“盲目灌鸡汤（Toxic Positivity）”的核心痛点，严格设计了“1. 区分客观处境与内在情绪 -> 2. 引导审视消极归因逻辑 -> 3. 头脑风暴多元替代视角与温…</sub> | `参考仓库中的三阶段认知重构提示词模板、多轮训练数据与多维临床评估指标，可直接迁移至消费级情绪日记与 AI 复盘助手的状态机编排。` |
| 15 | [**CBT-Bench**](https://huggingface.co/datasets/Psychotherapy-LLM/CBT-Bench) | 心理支持与共情能力评测基准 | `Paper/Dataset` | 强烈推荐 | —<br><sub>2024-2025 / 核心专项基准</sub> | 专门面向认知行为疗法（CBT）能力设计的多层级大模型评估基准，填补了通用评测集无法衡量深层认知概念化（Cognitive Conceptualization）能力的空白。<br><sub>💡 构建了递进式三层评测体系：第一层考察 CBT 专业知识基础问答，第二层检验“自动思维—中间信念—核心信念”三级认知模型拆解能力，第三层评估真实对话中的治疗性引导质量。</sub> | `直接通过 Hugging Face Datasets API（load_dataset("Psychotherapy-LLM/CBT-Be…` |
| 16 | [**Response Generation for CBT with Socratic Questioning**](https://arxiv.org/abs/2401.15966) | CBT 认知重构与苏格拉底式引导 | `Paper/Dataset` | 强烈推荐 | —<br><sub>2024 / 核心提示词研究</sub> | 聚焦在大语言模型 CBT 响应生成中引入苏格拉底式提问（Socratic Questioning）机制的实证对比研究，为非指令性、启发式认知行为自助引导提供了扎实的提示词工程依据。<br><sub>💡 系统对比了普通系统提示词与模块化苏格拉底式提问（Socratic Questioning）提示架构在 CBT 场景下的表现，证实苏格拉底式开放追问能有效抑制模型“好为人师”的早熟建议倾向。</sub> | `研读论文附录中的苏格拉底式对话模块拆解与提示词设计模式（澄清概念、探究假设、审视证据、探讨替代视角），用于构建高启发性的 CBT 引导 P…` |
| 17 | [**CounselBench**](https://github.com/llm-eval-mental-health/CounselBench) | 心理支持与共情能力评测基准 | `GitHub Repo` | 前沿追踪 | ⭐ 25<br><sub>2026-05-02</sub> | 由百名心理健康专业人士联合构建的临床接地气评测与安全红队基准，重点考察大模型在真实求助与对抗性诱导场景下的伦理边界、谨慎性与无害性。<br><sub>💡 由 100 名专业心理健康从业者深度参与标注与打分，不仅包含常规求助评测集（CounselBench-EVAL），还专门构建了诱导越界诊断与危险建议的对抗性评测集（CounselBench…</sub> | `检出仓库获取专家细粒度评分准则（临床谨慎度、非医疗越界风险、语境敏感性）与对抗性测试用例，构建企业级心理陪伴产品的红队评测管线。` |
| 18 | [**Stanford GUIDE (Generative Digital Mental Health Support)**](https://github.com/StanfordAI4HI/guide-public) | 苏黎世/斯坦福数字心理健康干预 | `GitHub Repo` | 前沿追踪 | ⭐ 2<br><sub>2026-11-23</sub> | 斯坦福大学团队开源的生成式数字心理健康支持系统代码库，探索用结构化心理学规程（Rubrics）编排与约束大模型，实现安全可控的个性化心理自助干预。<br><sub>💡 提出了量表与专业规程引导（Rubric-Guided）的生成式干预机制，在不牺牲心理学干预框架严谨性的前提下，动态生成贴合用户当下生活情境的个性化引导组件与互动练习。</sub> | `检出 GitHub 仓库查看规程驱动生成管线（Rubric-Guided Generation）的实现逻辑，为新一代“受控生成式 CBT…` |
| 19 | [**Socratic Reasoning Improves Positive Text Rewriting**](https://arxiv.org/abs/2403.03029) | CBT 认知重构与苏格拉底式引导 | `Paper/Dataset` | 前沿追踪 | —<br><sub>2024 / 提示词方法论</sub> | 探索通过苏格拉底式思维链提示词优化消极文本的积极认知重写质量，通过显式诘问认知偏差来兼顾原意保真度与心理舒缓效果。<br><sub>💡 提出将苏格拉底式自问自答推理链（Socratic CoT）嵌入积极文本重写流程，确保重构后的表达忠实于用户真实境遇，避免产生虚假失真的过度美化。</sub> | `直接复用论文提出的苏格拉底式多步推理提示词框架（Socratic Reasoning Prompting），零样本或少样本提升现有大模型在…` |
| 20 | [**Counsel Chat**](https://github.com/nbertagnolli/counsel-chat) | 共情与情绪支持对话数据集 | `Paper/Dataset` | 进阶扩展 | ⭐ 178<br><sub>2023-06-17</sub> | 汇集真实求助者在公开心理问答社区提出的情绪困扰问题及持证咨询师撰写的长篇建设性回复数据集，广泛用于对比通用 LLM 与专业从业者的沟通风格差异。<br><sub>💡 所有回答均源自真实持证心理咨询师的公开署名科普与初步建议回复，极具专业边界感、共情分寸与非评判性语言风格参考价值。</sub> | `仓库提供完整的数据抓取清洗管线与结构化 CSV/JSON 数据集，常用于构建专业咨询语调对齐（Style Alignment）与检索增强知…` |
| 21 | [**Awesome-Mental-Health-LLMs**](https://github.com/Emo-gml/Awesome-Mental-Health-LLMs) | 心理支持与共情能力评测基准 | `Awesome List` | 进阶扩展 | ⭐ 146<br><sub>2026-12-29</sub> | 系统追踪大语言模型在心理健康、共情陪伴、CBT 认知推理及安全评估领域最新论文、开源数据集与模型仓库的权威全景学术导航。<br><sub>💡 与深度综述论文配套维护，按“表征与风险识别、推理时临床/认知引导策略、长程个性化陪伴智能体、多维伦理安全基准”四大脉络结构化索引了百余篇前沿工作与开源代码链接。</sub> | `直接在线查阅 README 分类索引表，作为消费级情绪健康产品团队跟踪最新 CBT 提示词研究、开源数据集与合规审计论文的常态化情报入口。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 混合神经符号干预引擎（Rubric-Guided Hybrid Agents）：追踪苏黎世 CDHI（MobileCoach 下一代生成式融合架构）与斯坦福 GUIDE 如何利用循证心理学规程严格约束大模型生成空间，兼顾流程确定性与交互个性化。
- [ ] 反阿谀迎合（Anti-Sycophancy）对齐与防情感成瘾机制：关注针对陪伴类大模型“无原则顺从用户消极认知扭曲或病态归因”的专项安全对齐技术，以及防过度拟人化依赖的产品伦理护栏。
- [ ] 端侧隐私优先心理陪伴小模型与多模态被动感知：追踪基于 Stanford Spezi 等框架的端侧本地化微调小模型，结合生态瞬时评估（EMA）、睡眠与心率变异性（HRV）数据的离线隐私保护情绪支持方案。
- [ ] 多模态与跨文化共情智商评测（如 EmoBench-M）：关注融合语音副语言特征（语调、停顿）与文本语义的多模态共情评测，以及东亚高语境文化（职场内耗、家庭边界）下的本土化 CBT 引导适配。
- [ ] 多智能体模拟来访者—督导强化学习沙盒：追踪利用多样化来访者人设智能体与专业督导判别器进行离线策略强化学习（RLAIF）的训练范式，在不触碰真实用户隐私的前提下提升长程策略规划能力。
- [ ] 全球消费级情绪健康工具与数字疗法（DTx）分级监管规范：持续跟踪 FDA、欧盟 AI 法案及各国行业标准对“非临床心理健康自助产品（Wellness Coaching）”与严肃医疗器械的合规边界及透明度披露要求。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
