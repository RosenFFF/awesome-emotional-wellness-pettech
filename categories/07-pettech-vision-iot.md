# 07. 宠物科技 (PetTech)：品种姿态识别、宠物档案管理与智能看护

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-emotional-wellness-pettech/#cat=pettech-vision-iot) · [📥 待补充留空区](../BACKLOG.md)

> 围绕全球养宠家庭预防性健康看护需求，系统梳理猫犬品种与多物种视觉识别、无标记动物骨骼姿态与行为分析、Home Assistant 跨品牌智能养宠硬件联动（猫砂盆/喂食器/饮水机/微芯片门禁/本地 AI 宠物摄像头）以及私有化宠物疫苗驱虫与临床电子健康档案管理的完整开源技术生态。

**本专题统计**：收录 **19** 条精选资源 ｜ GitHub 累计 **62,643** Stars ｜ 预留追踪槽位 **7** 个

## 🧭 专题深度综述与选型指南

### 一、行业背景与痛点
全球数亿养宠家庭正从基础喂养迈向数据驱动的预防性健康看护。当前商业宠物科技面临三大痛点：**硬件生态割裂**（喂食器、猫砂盆、饮水机与定位器分属封闭 App）、**隐私与订阅负担**（室内宠物摄像头依赖云存储与月费）及**体征与病历断层**（日常饮食排泄数据难以联动疫苗驱虫记录）。开源社区通过“边缘视觉 AI + Home Assistant + 自托管档案”构建了开放技术闭环。

### 二、核心开源技术版图
1. **品种识别与姿态行为分析**：以 Oxford-IIIT Pet 与 AP-10K 为数据底座，无标记姿态追踪演进至 DeepLabCut（内置 SuperAnimal 基座模型）、SLEAP（多宠追踪）与 MMPose（端侧实时推理），配合 MegaDetector 动物检出、Anipose 3D 重建及 SimBA 行为分类，可将骨骼轨迹转化为跛行、过度舔毛或焦虑等行为指标。
2. **智能看护与硬件联动**：Frigate NVR 利用本地边缘算力实现猫犬禁区视觉追踪与犬吠声学告警；pylitterbot、Petkit、Petlibro、surepy（微芯片分宠计量）及 aiotractive 将猫砂盆、喂食器、饮水机与 GPS 项圈统一接入 Home Assistant。
3. **健康档案与医疗管理**：家庭端涌现出 EinVault、Pet Care Tracker 与 PetHealth 等自托管应用，遵循 WSAVA 指南自动推算疫苗与驱虫日程；机构端由 ASM3 与 OpenVPM 支撑收容救助及兽医临床电子病历。

### 三、架构演进趋势
融合个体身份识别（微芯片与视觉特征）与高频饮水、摄食、如厕体重曲线的本地分析，正将家庭养宠系统升级为伴侣动物泌尿阻塞、慢性肾病与骨关节病变的早期预警基础设施。

## ⚡ 实操落地路线

1. 部署本地边缘音视频看护节点：通过 Docker 部署 Frigate NVR 并挂载硬件加速（Coral TPU / GPU），开启局域网 RTSP 摄像头的 cat/dog 视觉追踪、猫砂盆/餐桌电子围栏及 bark 犬吠本地音频事件检测，经 MQTT 推送至 Home Assistant。
2. 聚合跨品牌智能养宠硬件体征数据：在 Home Assistant 中配置 pylitterbot、homeassistant_petkit、petlibro、surepy 或 aiotractive 集成，打破厂商孤岛，统一采集每日摄食克数、饮水毫升数、如厕频次、排泄后实时体重与户外 GPS 轨迹。
3. 搭建动物姿态与异常行为量化流水线：针对老年宠关节退行评估或多宠社交冲突场景，使用 DeepLabCut（SuperAnimal 预训练模型）、SLEAP 或 MMPose 提取无标记骨骼关键点坐标流，并输入 SimBA 进行步态不对称性、过度舔毛或焦虑踱步行为分类。
4. 构建私有化宠物全生命周期健康档案：自托管部署 EinVault、Pet Care Tracker 或 PetHealth，录入宠物微芯片编码与既往病史，基于 WSAVA/ESCCAP 兽医指南自动推算疫苗加强针与体内外驱虫周期，并通过 ICS 日历订阅流同步至家庭成员手机提醒。
5. 打通异常体征预警与临床就诊协同：在智能家居中枢设置健康红线告警（如“猫咪 24 小时进出猫砂盆超 6 次疑似闭尿”或“连续两周体重下降超 5%”），就医或寄养时一键导出结构化体征曲线、化验单与看护交接单对接 OpenVPM / ASM3 兽医管理系统。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
  subgraph Perception["多模态感知与智能硬件层"]
    Cam["RTSP 摄像头与麦克风"]
    IoT["智能猫砂盆 / 喂食器 / 饮水机"]
    ID["RFID 微芯片门禁 / GPS 项圈"]
  end
  subgraph AI_Engine["边缘视觉与行为分析引擎"]
    Frigate["Frigate NVR (猫犬检测与犬吠识别)"]
    Pose["DeepLabCut / SLEAP / MMPose (骨骼姿态追踪)"]
    SimBA["SimBA (步态与异常行为分类)"]
  end
  subgraph Hub["家庭自动化中枢"]
    HA["Home Assistant (pylitterbot / Petkit / Petlibro / surepy)"]
  end
  subgraph EHR["宠物健康档案与临床协同"]
    Vault["EinVault / Pet Care Tracker (疫苗驱虫与体重档案)"]
    Vet["ASM3 / OpenVPM (临床电子病历与收容管理)"]
  end
  Cam --> Frigate
  Cam --> Pose
  Pose --> SimBA
  IoT --> HA
  ID --> HA
  Frigate -->|"MQTT 视觉与声学事件"| HA
  SimBA -->|"步态跛行 / 焦虑行为指标"| Vault
  HA -->|"饮水量 / 摄食克数 / 如厕体重"| Vault
  Vault -->|"异常预警与病史导出"| Vet
```

## 📚 精选索引表（共 19 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Frigate NVR**](https://github.com/blakeblackshear/frigate) | 智能看护与 Home Assistant 硬件集成 | `Platform` | 必看核心 | ⭐ 39.1k<br><sub>2026-12-28</sub> | 专为 Home Assistant 深度协同设计的全本地开源 AI 网络视频录像机（NVR），支持调用 Google Coral TPU、OpenVINO 或 GPU 对普通 RTSP 摄像头实现毫秒级宠物目标与声音监测。<br><sub>💡 开箱支持 cat、dog、bird 视觉追踪与多边形区域停留统计（如猫砂盆进出计次、餐桌禁区告警），同时内置本地音频分类模型实时识别犬吠（bark）等分离焦虑声学事件，零云端月费且彻底保护…</sub> | `docker run -d --name frigate --restart=unless-stopped ghcr.io/blakebl…` |
| 2 | [**DeepLabCut**](https://github.com/DeepLabCut/DeepLabCut) | 品种识别与姿态行为分析 | `Tool` | 必看核心 | ⭐ 5.89k<br><sub>2026-12-18</sub> | 全球应用最广泛的无标记动物姿态估计（Markerless Pose Estimation）开源深度学习工具箱，支持对猫、狗及各类异宠的四肢关节、鼻尖、耳廓与尾根关键点进行亚像素级时序追踪。<br><sub>💡 内置基于海量跨物种数据预训练的 SuperAnimal-Quadruped（四足哺乳动物基座模型），无需人工标注即可零样本追踪家庭视频中宠物的步态异常（如老年犬猫关节炎跛行）与情绪肢体姿态。</sub> | `pip install "deeplabcut[gui,modelzoo]"` |
| 3 | [**pylitterbot**](https://github.com/natekspencer/pylitterbot) | 智能看护与 Home Assistant 硬件集成 | `SDK/Library` | 必看核心 | ⭐ 215<br><sub>2026-12-24</sub> | Whisker 旗下智能宠物硬件（Litter-Robot 3 / 4 自动清洁猫砂盆及 Feeder-Robot 智能喂食器）的开源异步 Python SDK，同时也是 Home Assistant 官方内置 litterrobot 集成的底层驱动引擎。<br><sub>💡 可实时采集猫咪每次如厕后的精确体重读数、每日排泄频次、集便仓满溢比例与猫砂余量，支持在 Home Assistant 中构建“24 小时高频进出猫砂盆（疑似泌尿闭尿风险）”紧急健康告警。</sub> | `pip install pylitterbot` |
| 4 | [**Animal Shelter Manager (ASM3)**](https://github.com/sheltermanager/asm3) | 宠物健康档案与医疗收容管理 | `Platform` | 必看核心 | ⭐ 153<br><sub>2026-12-28</sub> | 全球最成熟、功能最完备的开源伴侣动物收容所、救助机构与兽医诊所综合管理平台，涵盖动物全生命周期身份档案、疫苗接种、驱虫计划、医疗病历与领养流转管理。<br><sub>💡 提供完善的疫苗加强针与体内外驱虫排程提醒、体征体重历史追踪、绝育与芯片档案、寄养家庭协同及一键同步待领养动物信息至公益领养平台，历经全球数千家动物保护机构生产环境验证。</sub> | `docker run -d -p 5000:5000 sheltermanager/asm3` |
| 5 | [**MegaDetector**](https://github.com/microsoft/MegaDetector) | 品种识别与姿态行为分析 | `Model` | 必看核心 | ⭐ 66<br><sub>2026-12-02</sub> | 微软 AI for Good 实验室推出的高鲁棒性动物目标检测开源模型，专为复杂室内外自然光照、红外夜视及运动模糊场景下的动物、人员与车辆检测及空白帧过滤而深度训练。<br><sub>💡 在庭院后院摄像头、流浪猫狗救助红外触发相机（Camera Trap）与低照度监控流中具备极高的召回率与抗风吹草动误报能力，是构建户外宠物活动监测与动物检索流水线的首选第一级检测器。</sub> | `pip install megadetector` |
| 6 | [**Oxford-IIIT Pet Dataset**](https://www.robots.ox.ac.uk/~vgg/data/pets/) | 品种识别与姿态行为分析 | `Paper/Dataset` | 必看核心 | —<br><sub>2012 / 权威基准数据集</sub> | 牛津大学 VGG 实验室发布的伴侣动物细粒度视觉基准数据集，涵盖 37 类常见猫犬品种（25 种犬、12 种猫，每类约 200 张自然场景图像），同时提供品种类别、头部边界框与像素级三元语义分割标注。<br><sub>💡 宠物品种细粒度图像分类与毛发边缘分割领域最经典的公开评测基准，已被 PyTorch torchvision.datasets.OxfordIIITPet 与 TensorFlow Data…</sub> | `torchvision.datasets.OxfordIIITPet(root='./data', download=True)` |
| 7 | [**MMPose**](https://github.com/open-mmlab/mmpose) | 品种识别与姿态行为分析 | `SDK/Library` | 强烈推荐 | ⭐ 8.16k<br><sub>2026-12-22</sub> | 基于 PyTorch 的工业级开源姿态估计工具箱，原生内置完整的 Animal Pose 模型库，开箱支持 AP-10K 与 AnimalPose（猫、狗、马、牛、羊）等数据集的训练评测与端侧实时推理。<br><sub>💡 提供高帧率轻量化架构 RTMPose 的动物关键点预训练权重，配合 MMDeploy 可一键量化部署至树莓派、Jetson、瑞芯微 NPU 或 iOS/Android App 实现低延迟宠…</sub> | `mim install mmpose` |
| 8 | [**SLEAP**](https://github.com/talmolab/sleap) | 品种识别与姿态行为分析 | `Tool` | 强烈推荐 | ⭐ 633<br><sub>2026-11-10</sub> | 索尔克生物研究所开发的原生多动物姿态追踪与社交互动分析深度学习框架，提供从交互式关键点标注、模型训练到多宠轨迹追踪校对的全流程 GUI 与命令行工具。<br><sub>💡 专门针对多猫、多犬家庭中外观相似宠物互相追逐遮挡时的身份漂移（ID Switch）痛点设计，支持自顶向下与自底向上双推理架构，并可导出 ONNX / TensorRT 模型实现高帧率实时追…</sub> | `conda create -y -n sleap -c sleap -c nvidia -c conda-forge sleap` |
| 9 | [**Home Assistant Petlibro Integration**](https://github.com/jjjonesjr33/petlibro) | 智能看护与 Home Assistant 硬件集成 | `GitHub Repo` | 强烈推荐 | ⭐ 406<br><sub>2026-11-05</sub> | 面向主流养宠硬件品牌 Petlibro（Granary 视讯喂食器、Space 真空喂食器、Polar 湿粮喂食器及 Dockstream 智能称重饮水机）构建的开源 Home Assistant 集成组件。<br><sub>💡 打破封闭 App 数据孤岛，支持在家庭自动化中枢集中追踪宠物每日精确饮水毫升数、分餐投喂记录、干燥剂到期告警与电池备电状态，也是社区逆向本地化协议的核心参考库。</sub> | `通过 HACS 添加自定义仓库 https://github.com/jjjonesjr33/petlibro 并安装重启` |
| 10 | [**SimBA (Simple Behavioral Analysis)**](https://github.com/sgoldenlab/simba) | 品种识别与姿态行为分析 | `Tool` | 强烈推荐 | ⭐ 387<br><sub>2026-12-28</sub> | 面向计算行为学的图形化监督学习行为分类工具箱，可将 DeepLabCut 或 SLEAP 导出的骨骼关键点坐标流自动转化为高语义行为事件（如过度舔毛、撕咬攻击、焦虑踱步、进食或冻结）。<br><sub>💡 自动计算关节角速度、躯干伸展度与个体间距等数百维运动学特征，内置随机森林分类器、SHAP 可解释性分析与空间停留热力图，非常适合宠物异常行为与慢病康复评估产品原型验证。</sub> | `pip install simba-uw-tf-dev` |
| 11 | [**Home Assistant Petkit Integration**](https://github.com/Jezza34000/homeassistant_petkit) | 智能看护与 Home Assistant 硬件集成 | `GitHub Repo` | 强烈推荐 | ⭐ 334<br><sub>2026-12-28</sub> | 面向小佩（Petkit）全系智能养宠设备的 Home Assistant 全功能 HACS 自定义集成组件，支持 Pura X / Max 智能猫砂盆、Fresh Element 智能喂食器与 Eversweet 智能饮水机。<br><sub>💡 暴露如厕时长、猫咪体重趋势、饮水机滤芯寿命、粮桶缺粮告警等数十个细粒度实体，并支持在智能家居面板直接调用手动单次加餐、定时清砂除臭及查看带摄像头喂食器抓拍流。</sub> | `通过 HACS 搜索并安装 Petkit 自定义集成，在 Home Assistant UI 中完成账号配置` |
| 12 | [**AP-10K**](https://github.com/AlexTheBad/AP-10K) | 品种识别与姿态行为分析 | `Paper/Dataset` | 强烈推荐 | ⭐ 190<br><sub>2023-01-05</sub> | 发表于 NeurIPS 的大规模真实场景哺乳动物 2D 姿态估计基准数据集，涵盖 23 个科、54 个物种（重点覆盖犬科、猫科、兔科等家养及野生动物）共 10,015 张高质量骨骼关键点标注图像。<br><sub>💡 采用统一的 17 关键点四足解剖学拓扑结构（眼、鼻、颈、肩、肘、腕、髋、膝、踝、尾根），为训练消费级移动端或边缘智能摄像头上的轻量化伴侣动物姿态模型提供了标准底座。</sub> | `git clone https://github.com/AlexTheBad/AP-10K.git` |
| 13 | [**EinVault**](https://github.com/davefatkin/EinVault) | 宠物健康档案与医疗收容管理 | `GitHub Repo` | 强烈推荐 | ⭐ 92<br><sub>2026-12-29</sub> | 专为家庭私有云（Homelab）打造的现代化自托管宠物健康与日常护理档案应用，采用 SvelteKit 与 SQLite 构建，零外部云遥测，确保家庭养宠数据完全自主可控。<br><sub>💡 支持多宠档案、疫苗驱虫排期、处方药一键喂药打卡（One-Tap Given）、体重趋势图以及专为上门喂养/寄养人员生成的只读“看护交接单（Caretaker Sheet）”，并可集成 Im…</sub> | `通过 Docker Compose 一键启动单容器服务并挂载本地 SQLite 持久化卷` |
| 14 | [**surepy**](https://github.com/benleb/surepy) | 智能看护与 Home Assistant 硬件集成 | `SDK/Library` | 强烈推荐 | ⭐ 92<br><sub>2026-10-28</sub> | Sure Petcare（SureFlap 微芯片识别宠物门禁与 SureFeed 智能称重喂食碗）的开源 Python 客户端库与 CLI 工具，为 Home Assistant 官方 surepetcare 集成提供底层协议支撑。<br><sub>💡 依托宠物皮下植入的 RFID 微芯片或专属领圈标签实现多宠家庭“千宠千面”权限与摄食计量，精确记录每只猫狗各自的采食克数、饮水量与室内外进出时间戳，并支持夜间宵禁自动锁门。</sub> | `pip install surepy` |
| 15 | [**Pet Care Tracker**](https://github.com/AlexDreamien/pet-care-tracker) | 宠物健康档案与医疗收容管理 | `GitHub Repo` | 强烈推荐 | ⭐ 0<br><sub>2026-09-17</sub> | 离线优先（Offline-First）的开源自托管渐进式 Web 应用（PWA），专为个人养宠家庭管理宠物身份文件（芯片号、护照）、疫苗接种、体内外驱虫、体尺体重监测与护理日历而设计。<br><sub>💡 内置遵循国际小动物兽医师协会（WSAVA）与欧洲伴侣动物寄生虫委员会（ESCCAP）指南的智能疫苗/驱虫到期推算逻辑，支持导出标准 .ics 日历订阅流同步至手机系统日历自动提醒。</sub> | `docker compose up -d` |
| 16 | [**OpenVPM**](https://github.com/evangauer/openvpm) | 宠物健康档案与医疗收容管理 | `Platform` | 前沿追踪 | ⭐ 77<br><sub>2026-12-29</sub> | API 优先的开源可自托管兽医临床诊疗管理系统（Veterinary PIMS），在一个现代化工作台中整合宠物患者电子病历（EHR）、临床问诊 SOAP 笔记、预约排班与账单管理。<br><sub>💡 提供完整的 REST API 与内置 AI 诊疗辅助能力，摆脱传统商业宠物医院软件的高昂授权与数据锁定，便于与家庭端宠物健康档案应用构建标准化双向临床数据接口。</sub> | `git clone https://github.com/evangauer/openvpm.git 并通过 Docker Compose…` |
| 17 | [**PyBioCLIP**](https://github.com/Imageomics/pybioclip) | 品种识别与姿态行为分析 | `Model` | 前沿追踪 | ⭐ 70<br><sub>2026-08-15</sub> | 基于千万级生物图像（TreeOfLife-10M）训练的生命科学视觉基座模型 BioCLIP 的官方 Python SDK 与 CLI 工具，支持跨物种细粒度分类预测与零样本图像特征检索。<br><sub>💡 不仅能对猫犬品种进行零样本细粒度嵌入提取，更填补了传统模型在异宠（爬宠、观赏鸟、水族观赏鱼）及庭院伴生虫害/野生动物物种识别上的空白。</sub> | `pip install pybioclip` |
| 18 | [**Xiaomi Miot Auto (hass-xiaomi-miot)**](https://github.com/al-one/hass-xiaomi-miot) | 智能看护与 Home Assistant 硬件集成 | `GitHub Repo` | 进阶扩展 | ⭐ 6.33k<br><sub>2026-12-27</sub> | 基于 MIoT-Spec 协议自动接入米家生态智能硬件的 Home Assistant 旗舰集成组件，零代码覆盖米家智能宠物喂食器 1/2 代、米家智能宠物饮水机及霍曼等生态链养宠设备。<br><sub>💡 支持局域网 MIoT 本地直连与云端双模控制，无需编写复杂 YAML 即可读取出粮克数、出粮口卡粮堵塞告警、饮水机缺水状态并联动传感器执行自动化定量投喂。</sub> | `通过 HACS 搜索并安装 Xiaomi Miot Auto，支持局域网设备 Token 自动发现` |
| 19 | [**Anipose**](https://github.com/lambdaloop/anipose) | 品种识别与姿态行为分析 | `Tool` | 进阶扩展 | ⭐ 480<br><sub>2026-06-02</sub> | 构建于 DeepLabCut 等 2D 追踪器之上的开源三维无标记动物姿态估计工具集，通过多视角同步摄像头标定与三角测量重建真实 3D 动物骨骼运动学轨迹。<br><sub>💡 内置棋盘格/ChArUco 多视角自动标定与时空平滑滤波算法，可精准还原猫狗跳跃、上下楼梯及骨科术后康复训练时的三维关节角度与步态对称性。</sub> | `pip install anipose` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 多宠家庭无感个体身份重识别（Pet Re-ID）：融合鼻纹特征、毛色花纹视觉嵌入（基于 BioCLIP / DINOv2 微调）与 RFID 微芯片信号，解决同品种多猫多犬家庭无需佩戴项圈即可精准归属进食、饮水与如厕数据的难题。
- [ ] 排泄物视觉早筛与泌尿/消化道数字生物标志物：在本地猫砂盆摄像头流水线中引入轻量化多模态视觉模型，自动检测软便、便血、尿团体积骤减及频繁空蹲行为，实现猫下泌尿道综合征（FLUTD）与慢性肾病（CKD）超早期预警。
- [ ] 智能养宠硬件去云端化与 ESPHome / Matter 原生固件：针对商业智能喂食器断网停摆或厂商停服风险，社区正加速推进基于 ESP32 / ESPHome 的开源替代控制板与本地 MQTT 协议逆向，推动宠物 IoT 全面走向局域网自治。
- [ ] 端侧实时动物疼痛与情绪微表情评估（Grimace Scale AI）：基于猫面部疼痛量表（FGS）与耳廓、胡须、眼眶关键点微表情数据，通过端侧姿态模型实时量化评估宠物术后疼痛等级与环境应激水平。
- [ ] 伴侣动物生物声学大模型与细粒度语义解码：超越传统犬吠/猫叫二值检测，结合自监督生物声学基座模型区分乞食、领地警报、疼痛哀鸣与分离焦虑啼叫，赋能双向智能安抚硬件。
- [ ] 异宠（爬宠、观赏鸟、水族）精准微环境闭环看护：将多光谱视觉体态异常检测（蜕皮受阻、缺氧浮头、羽色暗淡）与 Home Assistant 温湿度、UVB 光照及水质传感器深度耦合，拓展非猫犬伴侣动物科技边界。
- [ ] 开放宠物健康数据互操作协议与本地 AI 兽医伴诊 Agent：打通家庭自托管档案（如 EinVault）、穿戴式体征项圈与开源兽医临床系统（如 OpenVPM）之间的标准化病历交换格式，实现隐私优先的慢病依从性管理与就诊前智能摘要。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
