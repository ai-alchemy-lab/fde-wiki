---
title: 课程与认证清单
updated: 2026-09-06
---

# 课程与认证清单

> 给准备花钱买加速的人。截至 2026 年 9 月，海内外公开可查的 FDE 课程与认证全清单，每项列出机构、时长、价格、形式、面向谁、公开口碑与链接。**本页不做推荐、不做排名、不评判优劣，只列事实与出处；查不到的一律写「未公开」或「未获取到」。**

## 怎么读这份清单

FDE 培训是 2026 年凭空长出来的品类。海外价格带从 $119 到 $5,250，中国从免费到 ¥10 万，同一个名字下的东西差别极大。读表时盯住六个字段：**时长、价格、直播还是自学、班级规模、面向个人还是企业、结业时你手里有什么。**

三条需要先知道的事实：

1. **形式差异大于价格差异。** 最贵的 $5,250 课程（AI Makerspace）与最便宜的 $119 课程（Isha Training）都是 10 周 / 30 小时量级的直播课，差别在录取条件、班级规模与作业强度，不在课时数。
2. **「客户侧内容占比」是这个品类最大的分化点。** 有的项目把咨询能力设成与技术并行的主线（FDE Academy 双轨全程并行），有的把客户侧压到很小（ADaSci CFDE 课程页 5 个模块里，`Customer-Centric Engineering & Solutions` 只有 2 节课，占 48 节的 4.3%——按 lecture 数计的代理指标，**官方未公开考纲权重**）。
3. **Eval 在两地都是缺口。** 逐字检索十份海外大纲后，没有任何一个项目公开承诺教「评估集怎么建」「judge 提示词怎么写、怎么校准」「阈值与标注一致率定在哪」；中国公开大纲里也未见这三项。做法见 [04-methodology/evaluation.md](../04-methodology/evaluation.md)。

```mermaid
flowchart TB
  subgraph F["免费 / 反向付费"]
    F1["roadmap.sh 技能树"]
    F2["Datawhale FDE 实战营（B 站）"]
    F3["人社部社保能力建设中心 × 华为"]
    F4["启盟 Demo Day / 加速营"]
    F5["Supervity 培训期发津贴"]
  end
  subgraph L["低价知识付费<br/>¥199–¥3,000 / $119–$300"]
    L1["范冰 FDE4.AI ¥299"]
    L2["苏信会教练营 ¥2,480–2,980"]
    L3["Isha Training $119"]
    L4["GSDC CFDE $300"]
    L5["ADaSci CFDE $164.99"]
  end
  subgraph M["中价训练营<br/>¥4,900–¥20,000 / $2,000–$5,250"]
    M1["中关村研修学院 ¥4,900–9,800"]
    M2["凯哥 Lean-FDE ¥8,800–19,800"]
    M3["Maven / Hamza Farooq $2,000"]
    M4["AI Makerspace $5,250"]
  end
  subgraph H["高价 / 企业定制<br/>报价不公开或 ¥10 万级"]
    H1["知行 企业AI转型官 ¥10万"]
    H2["NextAgile 企业内训"]
    H3["FDE Academy 32 周"]
    H4["Palantir AIP Bootcamp"]
    H5["Interview Kickstart 23 周"]
  end
  F --> L --> M --> H
```

## 一、海外课程（截至 2026-09-01 抓取）

### 1.1 总览

| 项目 | 机构 / 讲师 | 时长 | 价格 | 形式 | 班级规模 | 面向谁 |
|---|---|---|---|---|---|---|
| Forward Deployed Engineering | Interview Kickstart | 23 周 | **未公开**（需预约留资） | 直播 + 每周项目 | 未公开 | 个人转岗，资深工程师 |
| The AI FDE Certification | AI Makerspace / Dr. Greg Loughnane | 10 周 | **$5,250**（团体 $3,200/人） | 直播 4h/周（周二四 19–21 ET） | **硬上限 30 人** | 在职工程师 + 公司出钱 |
| Forward Deployed Engineering Bootcamp | Maven / Hamza Farooq | 6 周 | **$2,000** | 直播 2h/周 + 项目 4h/周 + 异步 2–4h/周 | 未公开 | 个人（高级全栈 / ML 工程师 / 创始工程师） |
| FDE Training Program | NextAgile | 10 周 / 约 80h | **未公开**（Get Custom Pricing） | 直播/线下/混合，6–8h/周 | **企业内训定制班** | 只卖企业 |
| Certified Forward Deployed Engineer | GSDC | 50+ h 自学 | **$300**（原价 $600） | 自学 + 每日直播 | 无 | 个人考证，无前置要求 |
| PGP in FDE & Applied AI Solutions | FDE Academy（Futurense）× IIT Roorkee | 32 周 / 8 个月 | 企业赞助 ₹3L+ GST；招人抽佣 16.66% CTC；C 端学费未公开 | 直播 + 周末 build，14–18h/周 | **80 席** | 个人 + 企业赞助 + 定制班（15+ 人） |
| FDE: Building Practical AI Applications | Isha Training Solutions | 30+ h 直播 | **$119 / ₹9,900** | 直播，周一到周五每天 1h，录播 1 年 | 未公开 | 个人，门槛极低 |
| Certified Forward Deployed Engineer (CFDE) | ADaSci | 30 h 自学（Pro 版 1 个月） | **$164.99**（原价 $249；会员 5 折） | 自学；Pro 版 8h 直播 + 4 个项目 + code review | 无 | 个人考证 |
| AIP Bootcamp | Palantir | **1–5 天** | 未公开（销售流程） | 线下封闭 | 客户团队 | 企业客户团队 |
| FDE Trainee Program | Supervity（Digitamize, Inc.） | 12 周 | **反向付费**（培训期发津贴，金额未公开） | 未公开 | "small selective cohorts" | 应聘者 |

### 1.2 逐条要点

**Interview Kickstart — Forward Deployed Engineering。** 23 周分四个 block：AI Engineering Spine（W1–11）、AI-Assisted Coding（W12）、FDE Spine（W13–17）、FDE Interview Prep（W18–23）。自我定位原文是 `The first end-to-end FDE program built for the US market`，设计上「Designed to run alongside a full-time engineering role」。W13–17 是客户侧内容（发现与 scoping、SoW 与定价、生产化、API/MCP/RBAC、Evals 与交接），其中 W14 的 `SoW writing with eval-anchored acceptance criteria` 是本轮十份大纲里唯一把评估集写进合同验收条款的设计。W18–23 共 6 周（占 26%）是面试培训。含 8 个 live guided project、7 个 capstone 任选其一。**价格不公开，须先参加 Free AI Career Session。** https://interviewkickstart.com/courses/forward-deployed-engineering

**AI Makerspace — The AI FDE Certification。** 原名 The AI Engineering Bootcamp，2026 年改名。Cohort 11 为 2026-09-29 至 12-11。**录取条件公开且排他**（原文）：「在公司全职工作、准备好从工作中带一个真实用例来并每周迭代的工程师。如果你是创业者、顾问、大厂员工或目前待业，这门课很可能不适合你。如果你无法获得公司赞助，这门课很可能不适合你。」十周主题：定位与 scoping、开放权重与合成数据、检索、**Evals 与通往 PoC 的路**（W4，独立一周）、demo 与架构选型、护栏与对抗（TC6 要求先把自己应用打穿再修好）、记忆与 harness、微调与语音、基础设施、生产与最终客户汇报（TC10 要求向公司内真实干系人发出结项报告）。官方自报：前 10 期共招 538 人、认证 272 人（约 50.6%）；**Demo Day 只有 22% 的学员有资格上台**。 https://aimakerspace.io/the-ai-fde-certification/ ／ https://maven.com/aimakerspace/ai-fde-certification

**Maven / Hamza Farooq — Forward Deployed Engineering Bootcamp。** 讲师 Hamza Farooq 为 Traversaal.ai 创始人、ex-Google & Walmart Labs、UCLA/UMN/SCU 兼职教授。2026 年这一期为 8/31–10/11。**11 场直播、40 个 lesson、总共 6 周**（外界常传的「11 周」实为 11 场 live session）。结构为 Module 0（环境配置，40 个 lesson 里有 12 个属于装环境）+ Session 1–5（Agent Harness、AI System Design、多模态 Agentic RAG、分布式多 Agent 语音平台、生产多 Agent 系统）+ Demo Day + Bonus Session（Evaluations & Guardrails，**不在 5 个核心 Session 之内**）。承诺原文：`four classes, four real-world products, all built end to end.` 评分 4.9（53 条评价），入选 Lenny's List，自建 FDE Job Board（https://fde.traversaal.ai/ ）。 https://maven.com/boring-bot/ai-system-design

**NextAgile — FDE Training Program。** 十家里唯一只做企业内训的（原文 `Cohort Type : Corporate In-House Customized Batches`）。五阶段：工程基础（W1–2）→ **The FDE Operating Model**（W3）→ 双轨分叉（W4–5）→ **客户发现、scoping 与企业信任**（W6–7）→ 嵌入式部署冲刺与评审会（W8–10）。8 个 module 的理论与实验课时比为 **20h : 60h = 1 : 3**。结业形式是 `A live review board defense`，官网称这是招聘 FDE 时使用的同一种形式（厂商自述）。**价格完全不公开。** https://nextagile.ai/forward-deployed-engineer-training-program/

**GSDC — Certified Forward Deployed Engineer。** 13 个模块，从 FDE Mindset & Problem Structuring 到 Client Engagement & Consulting（13 条子项）与 Demo, Storytelling & Delivery（6 条子项）。**考试参数完整公开**：40 题、纯选择题、及格线 65%、90 分钟、闭卷、证书有效期 5 年、含免费重考、7 天全额退款。**无任何前置要求。** 官网营销口径（「Trusted By 2,50,000+ Professionals」「Get a 20-60% salary hike」）无第三方佐证。 https://www.gsdcouncil.org/certified-forward-deployed-engineer

**FDE Academy × IIT Roorkee — PGP in FDE & Applied AI Solutions。** 运营方 Futurense（印度班加罗尔）。32 周 / 8 个月，14–18h/周，含果阿 2 天线下 retreat。**双轨（Technical Track 与 Consulting Track）全程并行**，原文：`Both tracks run in parallel throughout the program.` 教学模型 FDE LAB™（Learn → Apply → Build），Apply 层使用命名企业的模拟场景，Build 层的验收问题只有一句 `Would this survive inside a real organization?`。选拔四步：能力测试 → 技术面试 → Field readiness evaluation → Final FDE Board decision。官方称大纲基于「160+ FDE roles」的分析。证书为 PGP（FDE Academy）+ Professional Certification（IIT）。 https://fde.academy/

**Isha Training Solutions — FDE: Building Practical AI Applications。** 目前公开可查价格最低的 FDE 直播课（$119 / ₹9,900）。14 个模块，从 M4 起在同一个「AI 电商平台」上迭代：架构图（M7）→ 功能（M8）→ 护栏（M9，含 OWASP LLM Top 10、NeMo Guardrails、Presidio）→ 监控与评估（M10，动手作业是两个 prompt 策略做 A/B 测试）→ 容器化 → CI/CD → 上云（Azure）→ 客户沟通角色扮演（M14）。官方原文用 `lightweight` 限定其评估方法。门槛明确包含 `Non-IT professionals with basic programming knowledge`。 https://ishatrainingsolutions.org/

**ADaSci — Certified Forward Deployed Engineer (CFDE)。** 机构为 Association of Data Scientists（AIM Media House 旗下，印度）。30 小时自学；考试 60 题、proctored（监考）、**终身有效**。官方自报 10,546 enrolled。课程页 5 个模块共 48 节：Foundations（10）、Agentic AI Paradigms and Frameworks（15）、Cloud-Native Architecture and DevOps Automation（9）、Security/Observability/Compliance（10）、**Customer-Centric Engineering & Solutions（2）**。**官方未公开 exam blueprint 或 domain weights**；认证宣传页列出的 6 条模块描述与课程页实际的 5 个模块并不一致。关联认证 **CFDAS**（Certified Forward-Deployed AI Specialist）：60 小时 / 120 题 / **$375** / 8,460 enrolled。 https://adasci.org/certifications/certified-forward-deployed-engineer-cfde

**Palantir — AIP Bootcamp。** 官网只有一段文字与三条目标（`From 0 to use case in 5 days`；理解如何把 AI 用于关键任务运营、在软件里开发初始用例、为推广培训用户），**无逐日议程、无价格、无报名条件**（已用真实浏览器加载确认，非抓取失败）。合作伙伴 PVM 公开的准备清单四步：确认参与人角色（业务负责人、用户、IT 干系人）→ **提前一到两周提供基于工作流/用例的静态数据切片** → 用例范围讨论 → **与数据 owner 开一次 30 分钟的 Ontology 会**。三阶段议程：介绍与产品演示 → HANDS ON KEYBOARDS → 展示与评估（终点是 `Align on next steps with Palantir`）。 https://www.palantir.com/bootcamp/ ／ https://blog.pvmit.com/pvm-blog/palantir-platform-bootcamp-guide

**Supervity — FDE Trainee Program。** 页面上有标题 `Timeline — A 12-Week Journey from Foundations to Demo Day`，但**该标题下没有任何周次或模块内容**（经三重核实）。可确认的是承诺与招生流程：`Guaranteed Stipend During Training`、小班、1:1 mentorship；招生四步 Apply → Qualify（scenario-based aptitude brief）→ Prove（15 分钟面试 + 5 分钟 micro-demo）→ Join；结业发 `FDE Credential by Supervity`。 https://www.supervity.ai/fde-trainee-program

### 1.3 免费与相邻资源

| 资源 | 机构 | 形式 | 价格 | 备注 |
|---|---|---|---|---|
| **Forward Deployed Engineer Roadmap** | roadmap.sh（社区，@nilbuild） | 技能树图谱 + AI Tutor | **免费**（注册免费） | 站点自述 366K GitHub stars、3.2M 注册用户。可当能力自查清单，https://roadmap.sh/forward-deployed-engineer |
| **AI Evals for Engineers & PMs** | Parlance Labs（Hamel Husain） | 直播课 | **$4,200/人**（当前价） | 不是 FDE 课，但补的是 FDE 课普遍缺的 Eval。官网称 `field tested with over 4,500 students over 15 months`。历史票价未核实。https://maven.com/parlance-labs/evals |
| Palantir 官方培训与 Foundry / AIP 认证 | Palantir | 未获取到 | 未获取到 | learn.palantir.com 在本轮访问中返回 403，**认证名称、考试形式与价格均未获取到**。需要的读者请直接访问该站点核对 |
| DeepLearning.AI 的 agent / evals 短课 | DeepLearning.AI | 短课 | — | 常被列为补课资源，但**本轮未取到与 FDE 直接相关的课程页与价格**，不列入表内 |

## 二、中国课程（截至 2026-09-01 抓取，另注日期者除外）

中国的供给分三层：国家队与地方政府（免费或财政支持）、产业协会与市场化机构（¥2,480–¥9,800）、个人 IP 与知识付费（¥299–¥19,800），另有企业定制层（¥10 万级）。

### 2.1 国家队与地方政府

| 项目 | 主办 | 对象 | 时间 | 费用 | 证据类型 |
|---|---|---|---|---|---|
| **上海首期前沿部署工程师（FDE）专题培训班** | 上海市委组织部、市经信工作党委、市经信委、市委党校、上海创智学院（结班时增列市教委） | 市属国企、「5+6」重点产业——即甲方，非工程师 | 开班 **2025-11-29**，收官 2025-12-20 | 财政 | 媒体（文汇报、上观新闻） |
| 2026 年度 FDE 培训**转型工程师专班**第一期 | 上海市经信委 | 存量工程师转型 | 2026-01-27 预告，2026-02-10 开班 | 未获取到 | 官方公众号；「报名学员数在短期内就达到了 200+」 |
| 上海量子城市空间智能建设公开课暨 **FDE 培训（第一期）** | 上海市规划和自然资源局 | 规划资源系统 | 2026-04-08~10，杨浦 | 财政 | 官方 |
| **AI-FDE 先锋人才计划 · 首期高管特训示范班** | **人力资源社会保障部社会保障能力建设中心**，协办**华为** | 民营企业 500 强、行业龙头、专精特新企业高管、CTO 及 AI 应用部门负责人，**每单位限报 2 人** | **2026-04-15~17，北京** | **免费**（原文：「本次培训不收取费用，参训学员食宿费用由人力资源社会保障部社会保障能力建设中心承担，交通费自理」） | 官方（人社部教育培训网） |
| 山东省首期 FDE 前沿部署工程师培训班 | 山东省发改委 + 人社部社会保障能力建设中心统筹；华为、齐鲁工业大学（山东省科学院）、国家超算济南中心协办 | 未获取到 | 2026-07 | 未获取到 | 官方（齐鲁工业大学） |
| **光谷「FDE+智能体」培训工程** | 武汉东湖高新区（发布会 2026-08-28），北京大学武汉人工智能研究院为实践代表 | 产业界，个人 + 企业均可报名 | 首期试点班预计 2026-09 开班 | 未获取到 | 媒体；目标「未来 3 年培育超 1000 名」 |
| 江苏省 AI-FDE 赋能产业发展计划启动发布会暨首场公开课 | 江苏省人工智能产业联盟 | 产业界 | 2026-08 底，苏州首发 | 公开课 | 官方（苏州发改） |
| 首期 FDE 培训班结业典礼暨 FDE 人才培养研讨会（**大学生 FDE 先锋人才**） | 产教融合 30 人论坛、大湾区产教联盟 | 大学生 | 2026-08-16，湖南郴州 | 未获取到 | 主办方自述 |
| 徐汇区「全国首个区级 FDE 人才培养项目」 | 上海徐汇区 | 未获取到 | 2026 上半年 | 财政 | 转述，待核 |

**政策级信号**：《北京市关于加快智能体引领发展的若干措施》（京发改〔2026〕1185 号，北京市发改委、市委网信办、市科委中关村管委会、市经信局四部门，2026-07-21 印发、07-23 发布会）。文件的存在与日期已由新华网、中国经济导报、北京市发改委官网确认；其中被广泛引述的一句「支持模型服务商和行业企业等通过前沿部署工程师（FDE）等模式创新加速智能体应用落地，通过驻场共创、持续迭代反哺智能体能力提升」已在北京市政府官网全文逐字核对（[原文](https://www.beijing.gov.cn/zhengce/zhengcefagui/202607/t20260723_4781085.html)，第三部分「加速智能体原生应用和标杆场景建设」，2026-09-06）。

### 2.2 产业协会与市场化机构

| 产品 | 主体 | 形态 | 价格（逐字） | 期数 |
|---|---|---|---|---|
| **中国式 FDE：企业 AI 应用场景工程师教练营** | 江苏省电子信息行业协会（公众号「苏信会」）+ 大任智库 | 3 天线下，「四步教练法」应知/应会/应做/应× | 「培训费用：**2980元/人**【粉丝报名享 **2480元/人**】（含课程、教材、场地、工作午餐、**实训 Token 费、测评费和证书费**；不含住宿与交通）」 | 首期 2026-07；第二期 2026-09-16~18 南京，新增数据与知识工程、智能体设计开发、Harness 驾驭工程三模块 |
| **FDE 前沿部署工程师 3 天实战集训** | 中关村创新研修学院 | 3 天实战，「直通就业」 | 「标准培训费用：**9800元/人**（含培训费、实训平台使用费、项目资料费、讲师服务费、结业评审费）」「首期专属优惠 5 折，**4900元/人**」 | 首期 2026-08 |
| **Lean-FDE 六周线上训战营（创始班/第一期）** | 史凯（SuperKai），《精益数据方法论》作者 | 6 周线上，每周 1 节直播带练课 + 贯穿式真实案例大作业 + 项目评审 | 创始班「早鸟价：**¥8,800**／正式原价：**¥19,800**」；第二期产品页个人价 **¥10,560**（[leanfde.com](https://www.leanfde.com/products#system-camp)，2026-09-06 读取） | 预备课 2026-08-19 前后，第一周正课 2026-08-23~24 |
| **FDE4.AI 线上课程** | 范冰（xdash），《增长黑客》作者 | 录播 100min+ 核心视频 + 课件 PDF + 社群直播答疑 | 「正式价 **¥299**」；早鸟 ¥199 已于 2026-08-26 截止。官网价格说明原文：「**¥299 即全部——无后端升单、不加微信卖咨询**」「明码标价，不议价」（作者自述，本库未核实其执行情况） | 首播 2026-08-26 21:00 群内直发；截至 2026-08-30 官网售卖区仍写「课程制作收尾中，即将开售」 |
| **企业 AI 转型官** | 知行新商学（上海知道做到管理咨询） | **4 天面授 + 4 次线上辅导，跨度 1 个月的项目制**，杭州线下 | 「知行会员价 **¥10万/人**」 | 8-12 人精品小班；前置门槛为已完成「AI 高阶操盘手 2 天 1 夜课程」 |
| **知行 FDE 培养体系（四级成长路径）** | 知行 | 练手期 → 实操期 → 晋级期 → 准专家 | 社群「**19.9 元入门**，沿着 6 级阶梯成长」 | 官网写「价值交换全程闭环、不存在无偿劳动」：实操期拿劳务补贴，晋级期参与项目分润 |
| **FMClaw™ 四件套**（Demo Day / 加速营 / AI 应用创新大赛 / FDE 服务） | 启盟科技（垂直不动产与设施管理） | 半天–1 天 / 2–3 天 / 2–4 周 / 按阶段 | **Demo Day 与加速营免费**；大赛与 FDE 服务按方案单独报价 | 入营硬前提（原文）：「一个你真正头疼的业务问题」+「这个问题的真实数据」，「没有这两样，四种方式都帮不了你」 |
| **FDE 实战营（No.1–No.5+）** | Datawhale（B 站「二次元的Datawhale」） | 系列直播/实战营 | **免费** | 2026-08 密集更新，单集播放 893–1,044 |
| **FDE 100 人 / FDE 人才专精培育计划** | Datawhale | 案例征集 + 名单发布 + 场景对接 | **报名与入选均免费** | 2026-09-06 上海交大徐汇校区发布会，同场发布 10×100 首批场景清单、FDE 100 案例库、首批 FDE 100 人名单；报名 2026-09-30 截止；口径「不看资历只看案例」，案例四标准为企业主体和痛点具体、结果可核验、方法可复用、真实交付角色 |
| FDE 企业 AI 落地交付工程师首期班 | 公众号「AI-FDE落地笔记」 | 4 天 24 学时 | 「前 20 名享早鸟价」，具体价格未获取到 | 2026-09 开班 |
| FDE 教练高级研修班（首期教练班） | 前沿工场 / 厦门高新人才 | 3 天，第三天实训汇演，通过者颁发结业证明及教练认证证书 | 未获取到 | 2026-08-21 开放报名 |
| 金融行业 FDE 两天实战培训 | 翰纬科技 | 2 天 | 未获取到 | 2026-08-17 启动 |
| 蘑菇云 AI 学苑 FDE 工程师培训 | MGClouds 蘑菇云 | 未获取到 | 未获取到 | 2026-08-26 推文 |
| 企业 AI 智能体现场部署工程师（FDE）证书班 | 公众号「数字化人才育成」 | 「FDE 认证与实战落地课程 · 阶段一 · 证书班」 | 未获取到 | 2026-08-26 推文 |
| **南京 FDE 实战培训**（全链路培养班 / 应用开发进阶班 / 企业项目实战班） | 南京壳吉科技有限公司（COGIE） | 线下分层实训，按入学实操测评定班：45 / 30 / 15 个教学日（仅计安排教学日）；结业须提交可运行应用、测试记录、部署说明与交接材料，个人独立复现负责模块并用新样本答辩；官网说明「真实企业项目须取得企业授权并通过导师评审；条件未具备时，采用脱敏案例或模拟项目，沿用相同的验收标准」 | **未公开**（官网暂不公开具体数字，按班型与当期安排确认） | 截至 2026-12-22 官网开放测评预约（[cogie.cn/solutions/fde-practice](https://cogie.cn/solutions/fde-practice)）；预约交流点为南京市玄武区珠江路 498 号联合实训基地，实际授课地点以当期安排为准 |

**几条形态说明**（均为公开页面原文，非评价）：

- **凯哥 Lean-FDE 的六周交付物**：第 1 周 FCAE 九维能力诊断 / Project Charter / Discovery Pack；第 2 周 Value Map / Workflow Baseline；第 3 周 Workflow Redesign / HITL Map / Solution Canvas；第 4 周 Prototype Evidence / **Eval Report** / Production Readiness Review；第 5 周 Adoption Plan / Sponsor Brief；第 6 周双 Portfolio。考核原文：「课程结业也不等于自动获得能力等级认证……可进入『三评』综合认证流程：**知识测评占 25%，作品评审占 45%，路演表现占 30%**。认证看的是客观证据，不是出勤次数。」六道项目评审门的名称与过门标准未获取到。
- **范冰 FDE4.AI 的五件工具包**（点名）：《FDE 岗位能力自测表》《企业 AI 项目可行性一页纸》《交付三关检查清单》《FDE 入场前 30 天准备清单》《FDE 面试题库与备战清单》。配套开源手册 GitHub 仓库 `xdash/FDE-the-Guidance-Book-of-Forward-Deployed-Engineer`，2026-08-30 数据为 4,434 star / 524 fork，最后 push 2026-08-14。站内另有 KMap（「7 个能力域 · 48 个能力点」，七域为模式认知 / 问题定义 / 赢得客户 / 激活部署 / 守住续约 / 扩大收入 / 规模化复制）、Map、Cases、Directory 四个板块。**七讲的逐讲标题本轮未获取到。**
- **知行「企业 AI 转型官」的 8 项交付物**：企业 AI 成熟度评估报告、业务流程 AI 改造机会地图（含 ROI 测算）、AI 系统架构设计方案、一个在企业内已有使用的 AI 系统、企业 AI 使用规范、给老板的 AI 项目汇报 PPT、90 天 AI 落地路线图、结业路演资料包；另列 10 套方法论工具包。节奏为「入营前教学团队提前诊断并锁定改造课题 → 面授 Day 1-2 → 实践期 A（2 周）→ 面授 Day 3-4 → 实践期 B（2 周）」。**注意：其招生页写的开课时间为 2026 年 4 月，与抓取时间存在不一致，报名前需核实当前期次。**

### 2.3 任鑫（[fde-arsenal](https://github.com/ai-alchemy-lab/fde-arsenal)）的三个班

⚠️ **利益披露**：本 Wiki 的维护者即这三个班的作者。为避免自我推荐，这一节与 2.2 节的其他机构用同一套字段、同一种口径记录，不加评价、不作推荐。截至 **2026-09-06**，**价格与开班时间未在公开页面查到**。

| 班 | 回答什么问题 | 节奏 | 面向谁 |
|---|---|---|---|
| CAIO 战略班 | 我们公司该怎么变、该派谁 | 2 天开班 + 每月半天，共 12 个月 | 创始人、总裁级高管、被点名负责 AI 转型的人；每期 12–15 人闭门 |
| 第一仗三天开局班 | 这个人的第一仗打什么、怎么开局 | 3 天（另有 2 天 + 2 周的轻装版） | 作战单元：1 名 FDE 候选人 + 1 名能拍板的负责人 |
| FDE 行动营 | 这一仗怎么从头打到尾 | 6 周 | 个体制，一人领一道真题 |

公开的三条规则（原文）：「每一站的过关标准都是别人的行为，不是你的产出」「认证只考判断点，不考操作」「厂商只能赞助，不能上讲台」。配套的方法论、模板库（11 件）与案例库以 CC-BY-4.0 公开在 https://github.com/ai-alchemy-lab/fde-arsenal 。**本 Wiki 与该手册的关系见 [meta/design.md](../meta/design.md)：手册是第一人称立论，本库是中立参考。**

### 2.4 高校与科研机构

| 项目 | 说明 |
|---|---|
| 上海交通大学安泰经济与管理学院 × Datawhale | 2026-09-06「2026 长三角 AI 场景创新论坛——FDE 人才专精培育计划」发布会现场签署战略合作（来源：主办方公告与媒体报道） |
| 齐鲁工业大学（山东省科学院） | 山东省首期 FDE 培训班协办方之一（2026-07） |
| 北京大学武汉人工智能研究院 | 光谷「FDE+智能体」培训工程的实践代表（2026-08-28 发布会） |
| IIT Roorkee（印度） | 与 FDE Academy 合作的 PGP 项目，见上文海外部分 |

## 三、认证清单

价格、考试参数与有效期均为 **截至 2026-09-01** 的公开页面读数（另注日期者除外），报名前请回到官网复核。

### 3.1 海外

| 认证 | 机构 | 考试形式 | 价格 | 有效期 | 备注 |
|---|---|---|---|---|---|
| Certified Forward Deployed Engineer | **GSDC** | 40 题选择题，65% 及格，90 分钟，闭卷 | **$300**（原价 $600）；三证 bundle $500 | **5 年** | 无前置要求，含免费重考 |
| Certified Forward Deployed Engineer (CFDE) | **ADaSci** | 60 题，proctored | **$164.99** | **终身** | 官方自报 10,546 enrolled |
| Certified Forward-Deployed AI Specialist (CFDAS) | **ADaSci** | 120 题 | **$375** | 未获取到 | 60 小时，定位为 CFDE 进阶 |
| PGP + IIT Professional Certification | FDE Academy × IIT Roorkee | 项目制 + 评审委员会 | 见课程价格 | 未获取到 | 结业双证 |
| FDE Credential by Supervity | Supervity | 12 周项目内考核 | 反向付费 | 未获取到 | 由培训方即雇主单方定义 |
| Palantir Foundry / AIP 相关认证 | Palantir | **未获取到** | **未获取到** | **未获取到** | learn.palantir.com 本轮访问返回 403 |

### 3.2 中国

| 认证 / 计划 | 主体 | 形式 | 价格 | 备注 |
|---|---|---|---|---|
| **腾讯云 FDE 认证** | 腾讯云 | 腾讯云认证中心统一流程：主账号实名 → 购买 → 预约 → 人脸核验；**考试时长 90 分钟，Chrome 作答** | 未获取到 FDE 单项价格 | 2026-08 已有第三方公众号对其知识点范围做过解读 |
| **工信部人才交流中心（IITC）测评证书** | 工业和信息化部人才交流中心 | 江苏「中国式 FDE 教练营」结业后可选择报考，培训费已含测评费与证书费 | **未获取到官方报价**（二手口径称初级约 980 元、高级约 4,980 元，自 2026-01-01 起价格已调整、官方未公布调整后金额）**【待核实】** | 存在公开争议：有文章指出该中心经中央编办批复的职能属人才服务类（档案托管、人才信息入库等），「管人才服务，不管人才考试」。**引用前务必自行核实** |
| **AI-FDE 先锋人才计划** | 人社部社会保障能力建设中心 × 华为 | 高管特训示范班，各省份复制（山东已落地） | **免费** | 首期 2026-04-15~17 |
| **FDE 分级认证 + 千企首席 AI 官（CAIO）人才发展计划** | 武汉东湖高新区 | 与地方人才政策绑定：「具有突出工程成果的学员，将进入东湖高新区 3551 人才政策卓越工程师重点培育库；取得高级认证的，纳入『千企首席 AI 官（CAIO）人才发展计划』重点培养」 | 未获取到 | 目标 3 年 1000 名（2026-08-28 发布） |
| **FDE 先锋人才计划** | 江苏省电子信息行业协会（苏信会） | 结业「颁发认证证书，并纳入 FDE 先锋人才计划，优先荐至高价值 AI 项目岗位」 | 含在 ¥2,980 内 | 与就业推荐挂钩 |
| FDE 教练认证 | 前沿工场 / 厦门高新人才 | 3 天研修班第三天实训汇演，通过者发证 | 未获取到 | 自称「获国家权威认证」，**具体认证机构未获取到** |
| 「三评」能力等级认证 | 凯哥 Lean-FDE | 知识测评 25% + 作品评审 45% + 路演表现 30% | 含在训战营内 | 原文「认证看的是客观证据，不是出勤次数」 |
| 《企业级前线部署工程（FDE）能力成熟度模型》 | 50 余家单位联合起草 | 第一次研讨会 2026-08-20 上午，北京，线上线下结合，议题含核心定义、角色定位与服务边界、AI 工程化交付关键难点、能力框架设计、成熟度演进路径 | — | **起草阶段，牵头单位本轮未获取到**。这是目前中国 FDE 标准化最值得跟踪的一条线 |

## 四、跨中外对照表（按公开价格排序，价格截至 2026-09-06）

排序依据是公开挂牌价，不含任何优劣判断；汇率随时间变动，中外两列不做换算比较。

| 价格 | 项目 | 形式 | 时长 | 面向 |
|---|---|---|---|---|
| 免费 | roadmap.sh 技能树 / Datawhale FDE 实战营 / 启盟 Demo Day 与加速营 / 人社部 × 华为 AI-FDE | 自学 / 直播 / 线下 | 不定 | 个人 / 企业高管 |
| 反向付费 | Supervity FDE Trainee | 未公开 | 12 周 | 应聘者 |
| ¥19.9 | 知行 FDE 社群入门 | 社群 | — | 个人 |
| ¥299 / $119 / $164.99 / $300 | 范冰 FDE4.AI / Isha Training / ADaSci CFDE / GSDC CFDE | 录播、直播、自学考证 | 100min–50h | 个人 |
| ¥2,480–2,980 | 苏信会「中国式 FDE」教练营 | 线下 | 3 天 | 个人 + 企业 |
| $375 | ADaSci CFDAS | 自学考证 | 60h | 个人 |
| ¥4,900–9,800 | 中关村创新研修学院 | 线下实战 | 3 天 | 个人 |
| $2,000 | Maven / Hamza Farooq | 直播 + 项目 | 6 周 | 个人 |
| ¥8,800–19,800 | 凯哥 Lean-FDE | 线上小班 | 6 周 | 个人 |
| $5,250（团体 $3,200） | AI Makerspace | 直播 | 10 周 | 在职工程师 + 公司出钱 |
| ₹3L+ / 抽佣 16.66% CTC | FDE Academy × IIT Roorkee | 直播 + build | 32 周 | 个人 + 企业赞助 |
| ¥10 万 | 知行 企业 AI 转型官 | 面授 + 陪跑 | 4 天 + 1 个月 | 企业中高层 |
| 未公开 | Interview Kickstart / NextAgile / Palantir AIP Bootcamp / 任鑫三个班 | 直播 / 企业内训 / 线下封闭 | 23 周 / 10 周 / 1–5 天 / 3 天–12 个月 | 个人 / 企业 |

## 五、公开可查的争议与缺口

**① 证书通胀的批评先于市场成熟出现。** 公众号「数据驱动智能」2026-08-17 的文章标题即为《参加了几个FDE培训，啥也没学到》，摘要记录「一个工程师花了两个月，参加了三个 FDE 培训班，拿了两个证书。面试的时候，被问到『你在客户现场遇到数据管道断连怎么处理』……」。

**② JD 明确写过证书不算数。** Tesla 的 FDE 岗要求原文是 `5+ years writing and shipping production software (not coursework, certs, or tutorials)`。作为对照，也有 JD 把特定认证写成加分项（九阳豆业：「具有飞书效率先锋认证」）。

**③ 大纲与价格的公开度差异极大。** 十份海外项目中，6 份大纲完整、1 份较完整、1 份只有模块标题、1 份只有片段（Palantir）、1 份完全未发布（Supervity）；AI Makerspace、Maven、Isha、GSDC、ADaSci 公开价格，Interview Kickstart、NextAgile、Palantir 完全不公开。

**④ 官方自报数字普遍无第三方佐证。** 例如 GSDC 的「Trusted By 2,50,000+ Professionals」「20-60% salary hike」、ADaSci 的「$150,000 to $350,000+ in the US」、NextAgile 的「10,000+ Professionals Trained」，本页均按厂商自述标注，不作为事实引用。真实薪资分布见 [岗位与 JD](job-market-and-jds.md)。

**⑤ 公开教材普遍不覆盖三件事**：评估集的构建方法与样例、judge 提示词的写法与校准、阈值与标注一致率。补法见 [04-methodology/evaluation.md](../04-methodology/evaluation.md) 与 [06-toolbox/](../06-toolbox/README.md)。

## 延伸阅读

- [入行路线](entry-paths.md) — 决定报班之前先看清楚你缺的是哪一块。
- [面试准备](interview-prep.md) — 课程里的面试模块教什么、你自己能怎么练。
- [04-methodology/frameworks-compared.md](../04-methodology/frameworks-compared.md) — 各家方法论框架的对照，课程背后的知识体系。
- [02-canon/essential-reading.md](../02-canon/essential-reading.md) — 不花钱的替代路径：原典清单。
- [09-now/update-protocol.md](../09-now/update-protocol.md) — 本页时效性最强，更新规程见此。

## 来源

1. Interview Kickstart，https://interviewkickstart.com/courses/forward-deployed-engineering ，2026-09-01 抓取
2. AI Makerspace，https://aimakerspace.io/the-ai-fde-certification/ ／ https://maven.com/aimakerspace/ai-fde-certification ，2026-09-01 抓取
3. Maven / Hamza Farooq，https://maven.com/boring-bot/ai-system-design ，2026-09-01 抓取；FDE Job Board https://fde.traversaal.ai/
4. NextAgile，https://nextagile.ai/forward-deployed-engineer-training-program/ ，2026-09-01 抓取
5. GSDC，https://www.gsdcouncil.org/certified-forward-deployed-engineer ，2026-09-01 抓取
6. FDE Academy（Futurense）× IIT Roorkee，https://fde.academy/ ／ https://fde.academy/hire-train-deploy-fde-talent ，2026-09-01 抓取
7. Isha Training Solutions，https://ishatrainingsolutions.org/ ，2026-09-01 抓取
8. ADaSci，https://adasci.org/certifications/certified-forward-deployed-engineer-cfde ／ https://adasci.org/courses/adasci-certified-forward-deployed-engineer ，2026-09-01 抓取
9. Palantir，https://www.palantir.com/bootcamp/ ，2026-09-01 用真实浏览器加载确认；PVM，https://blog.pvmit.com/pvm-blog/palantir-platform-bootcamp-guide
10. Supervity，https://www.supervity.ai/fde-trainee-program ，2026-09-01 抓取（含三重核实无大纲的过程记录）
11. roadmap.sh，https://roadmap.sh/forward-deployed-engineer ，2026-09-06 访问
12. Parlance Labs，https://parlance-labs.com/services.html ／ https://maven.com/parlance-labs/evals
13. 人力资源社会保障部社会保障能力建设中心《关于举办首期 AI-FDE 先锋人才计划高管特训示范班的通知》，2026-03-27，人社部教育培训网
14. 文汇报 2025-11-29、上观新闻 2025-12-22 对上海首期 FDE 专题培训班的报道
15. 公众号「苏信会」（江苏省电子信息行业协会）「中国式FDE：企业AI应用场景工程师教练营」招生页，首期 2026-07、第二期 2026-09-16~18
16. 公众号「中关村创新研修学院」《FDE 前沿部署工程师 3 天实战集训》招生文，2026-08-22
17. 公众号「凯哥讲故事系列」《凯哥讲 FDE ｜ Lean-FDE 创始班学员招募》，2026-08-09 10:46，署名 SuperKai；产品页 https://www.leanfde.com/products#system-camp
18. fde4.ai 官网售卖页与 KMap / Map / Cases / Directory 板块，2026-08-29 与 08-30 两次抓取；GitHub 仓库 `xdash/FDE-the-Guidance-Book-of-Forward-Deployed-Engineer`（GitHub API，2026-08-30）
19. 知行新商学《企业AI转型官》招生页 https://super-binbin.github.io/enterprise-ai-transformation-officer/ 与 FDE 培养体系页 https://www.knowanddo.com.cn/fde.html ，2026-09-01 抓取
20. 启盟科技 https://www.aipm.cn/workshop 及 /demo-day /bootcamp /competition /fde 四个页面，2026-09-01 抓取
21. Datawhale 公众号《我们将在上海交大，发布首个 FDE 100 人！》，2026-09-01；B 站「二次元的Datawhale」FDE 实战营系列，2026-08
22. 中国光谷、极目新闻、九派新闻对东湖高新区「FDE+智能体」培训工程的报道，2026-08-28
23. 齐鲁工业大学关于山东省首期 FDE 前沿部署工程师培训班的公告，2026-07
24. 公众号「FDE脑洞局」《腾讯云开始认证FDE：这张证书，能覆盖24份招聘JD里的多少工作？》，2026-08-19
25. 公众号「数据驱动智能」《参加了几个FDE培训，啥也没学到》，2026-08-17
26. 关于《企业级前线部署工程（FDE）能力成熟度模型》第一次研讨会（2026-08-20，北京，50 余家单位）的参会方公开记录
27. fde-arsenal（任鑫）课程目录与三条规则，https://github.com/ai-alchemy-lab/fde-arsenal
28. Tesla《Forward Deployed Engineer, Energy》JD、九阳豆业《AI应用与解决方案工程师（FDE方向）》JD，2026-08-30 抓取
29. 南京壳吉科技有限公司（COGIE），https://cogie.cn/solutions/fde-practice ／ https://cogie.cn/fde/training ／ https://cogie.cn/fde/faq ，2026-12-22 抓取
