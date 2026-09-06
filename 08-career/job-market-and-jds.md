---
title: 岗位与 JD
updated: 2026-09-06
---

# 岗位与 JD

> 给准备投简历的人。截至 2026 年 9 月，中美两侧谁在招 FDE、岗位长什么样、JD 里反复出现哪些词、职级与汇报线怎么设、薪资分几档、怎么把真岗位从同名噪音里挑出来。

本页所有数字都标了抓取日期与口径。招聘数据变化快，引用前先看日期。

## 一、市场有多大：三组不能混用的数字

| 口径 | 数字 | 来源与日期 |
|---|---|---|
| 英文侧宽口径在招岗位 | **1,206 个，分布在 669 家公司**（Plank 2026-07-04 快照；Plank 2026-09-04 普查为 982 岗 / 462 家 / 披露薪酬中位 base $188K，全库以后者为主口径，两次切片定义未公开，不要并列成增减，见 [薪酬与市场](../03-role/compensation-and-market.md)）；同比增速 729%（Indeed 指数 643 → 5,330，2025-04 → 2026-04） | 岗位计数：Plank，*FDE Job Market*，2026 年上半年。增速那一组是 **Indeed 平台数据**，Plank 与 Business Insider（2026-05）转引的是同一组指数，来源链见 [03-role/compensation-and-market.md](../03-role/compensation-and-market.md) 第 3.1 节 |
| 英文侧核心玩家窄口径 | **33 家公司、289 个在招岗位、覆盖 39 个行业** | Plank，*companies* 页 |
| 中文侧关键词口径 | 猎聘搜「FDE」约 **400 条 / 10 页**；职友集「FDE」**652 条结果，来自 12 家招聘网站** | 2026-08-30 实时抓取 |

三个数字口径完全不同，不要相加，也不要互相印证。**Plank 本身是一家 FDE 派驻公司，其市场规模测算属于厂商自述，需要打折看；但岗位计数和薪资中位数是可复核的抓取数据。** 职友集的 652 条则被严重污染，原因见第五节。

英文侧的头部集中度（Plank 窄口径）：

| 公司 | FDE 在招岗位 |
|---|---|
| Palantir | 63 |
| OpenAI | 33 |
| HappyRobot | 19 |
| Cohere | 13 |
| Mistral | 12 |

Palantir 仍是最大的单一雇主，同比 +66.4%——这否定了「Palantir 在收缩 FDE」的说法，至少从招聘数据上看它还在扩张。

**长尾结构比头部更重要**：同一份宽口径抓取里，657 家公司合计 968 个岗位，多数每家只招 1–2 人（这是宽口径 1,206 / 669 的长尾切片，与上面那张窄口径的头部表不是同一次统计，不要相加）。这意味着**不存在一个可以海投的「FDE 岗位池」**，找工作的方式更接近逐家挖掘。

## 二、三类雇主，要的是三种不同的人

```mermaid
flowchart TB
  subgraph V["A 厂商侧 FDE"]
    V1["Palantir · OpenAI · Anthropic 生态<br/>大厂 · SaaS 公司"]
    V2["客户 = 付费客户<br/>目标 = 用起来 + 续约 + 反哺产品"]
  end
  subgraph I["B 甲方内部 FDE"]
    I1["银行 · 制造 · 医药 · 物流 · 零售"]
    I2["客户 = 同事<br/>目标 = 采纳率 + 团队自己会造"]
  end
  subgraph S["C 交付服务商 / 咨询"]
    S1["四大与大所 · 精品店 · 系统集成商"]
    S2["客户 = 甲方<br/>目标 = 项目验收 + 复购"]
  end
  V --> X["共同硬要求：<br/>亲手造 · 跑 Eval · 推到生产 · 对业务数字负责"]
  I --> X
  S --> X
```

三类的分野在 JD 里非常明显。

**A 类（厂商侧）**看重产品反哺：滴滴的 FDE 专家岗写「将客户现场解决方案沉淀为可复用资产与交付方法论，向产品研发团队回传一线洞察，影响产品与技术路线图」；美团 CatPaw FDE 写「把客户现场发现的共性需求与失效模式，提炼为可复用的组件、模板与最佳实践，回流到产品」；绿米联创写「产出不是『项目』本身，而是『产品可满足、生态可交付』的行业场景解决方案」。

**B 类（甲方内部）**看重组织采纳与内部教练。这是中国和海外都在长、但中国长得更明显的一类，详见第四节。

**C 类（交付服务商）**在高职级上更像项目经理而不是个人贡献者。Deloitte 的《Lead Forward Deployed Engineer, ServiceNow》（Manager 级，$223,700–$372,900，约 50% 差旅）职责第一条就是 `Lead forward-deployed engineering pods of 2–5 engineers delivering production GenAI solutions`，任职要求含「10 年以上咨询经验 + 7 年以上软件/数据工程 + 3 年以上 engagement manager」。**这和 Palantir 原教旨的个人贡献者型 FDE 是两种岗位，投之前要分清。**

## 三、美国在招岗位样本（2026-08-30 抓取）

### 3.1 甲方内部 FDE：22 家公司、24 条在招岗位

以下全部来自 LinkedIn（走 Voyager 接口取 JD 全文与时间戳），发布于抓取前三周内。薪资仅在 JD 原文明确列出时才填。

| 公司 | 行业 | 岗位标题 | 地点 | 薪资（JD 原文） |
|---|---|---|---|---|
| Citi | 银行 | Forward Deployed Engineer, AI Transformation - **Director** | New York, NY | $170,000 – $300,000 |
| Citi | 银行 | 同上 - **SVP** | Tampa, FL | $141,440 – $212,160 |
| Mastercard | 支付网络 | Director, Forward-Deployed AI Engineer – AI Mobilization & Transformation | Purchase, NY | $195,000 – $323,000 |
| Teradyne | 半导体测试设备 | Forward Deployed Engineer, **AI Enablement** | North Reading, MA | $169,700 – $271,500 |
| The Carlyle Group | 私募股权 | Forward Deployed Engineer, Client Solutions Group | Washington, DC | $160,000 – $190,000 |
| WTW | 保险经纪 | AI Engineer / Forward-Deployed Engineer | Austin, TX | $125,000 – $250,000 |
| Form Energy | 电池/储能制造 | **Staff** Forward Deployed Engineer | Weirton, WV | $128,660 – $184,966 |
| Re:Build Manufacturing | 工业制造集团 | Forward Deployed Engineer | United States | $120,223 – $180,334 |
| Rush University Medical Center | 医院 | Forward Deployed Engineer – AI & Healthcare Technology | Chicago, IL | $41.88 – $62.40/小时 |
| Tesla | 汽车/储能 | Forward Deployed Engineer, Energy | Brookshire, TX | 未列出 |
| Seaboard Foods | 食品制造 | FDE-**Innovation** ／ FDE-**Solutions Delivery** | Mission, KS | 未列出 |
| Allianz Technology | 保险 | Forward Deployed Engineer (m/f/d) | Barcelona | 未列出 |
| Axpo Group | 能源 | Forward Deployed AI Engineer (f/m/d) | Madrid | 未列出 |
| EQ Bank | 数字银行 | Forward Deployed AI Engineer | Toronto | 未列出 |
| LHV | 银行 | Forward Deployed AI Engineer | Tallinn | 未列出 |
| Just Eat Takeaway.com | 外卖平台 | Senior FDE（**汇报给法务总监**） | Amsterdam | 未列出 |
| Octopus Holdings 八達通 | 支付/交通卡 | Forward Deployed Engineer | 香港 | 未列出 |
| TP ICAP | 金融经纪 | Forward Deployed Engineer (AI) | Manila | 未列出 |
| St1 Oy | 能源 | Forward Deployed Engineer (AI & Software) | Stockholm | 未列出 |
| Roche | 制药 | **Head of** Forward-Deployed Data Engineering, India Center | Hyderabad | 未列出 |
| Amgen | 生物制药 | Senior Forward Deployed Engineer (Sr ML Engineer) | Hyderabad | 未列出 |
| Globe Telecom | 电信 | AI Engineer (Forward Deployed Engineer) | Taguig | 未列出 |
| Rabot Energy | 能源零售 | Forward Deployed Engineer – AI Automation（实习） | Berlin | 未列出 |
| Omada Health | 数字医疗 | Senior FDE, **Finance AI Enablement**（全远程） | 远程 | 未列出 |

**Seaboard Foods 已经建成了 Associate FDE → FDE → Staff FDE 的完整职级序列**，这是目前公开可查的、甲方把 FDE 做成正式职级通道的最清晰样本。

**一条重要的方法论警告**：用 LinkedIn 网页搜索 `"forward deployed engineer"` 只翻出 4 家甲方，改走接口并用 8 组关键词后确认了 22 家。`forward deployed` 与 `forward deployMENT` 是两个几乎不重叠的内容池，单复数 hashtag 也不重叠，只搜一种拼法覆盖率约一半。**网页搜索的覆盖率严重不足，不要拿它下「市场不存在」的结论。**

### 3.2 厂商侧与实验室侧：能查到什么，查不到什么

- **Palantir**：63 个在招 FDE 岗（Plank 窄口径），仍是最大单一雇主。内部把这类角色拆成 FDSE（内部代号 Delta）与 Deployment Strategist（内部代号 Echo）。
- **OpenAI**：33 个在招岗；2026-05-04 经 TechCrunch 报道、05-11 官方公告成立 The Deployment Company（DeployCo），收购 Tomoro，规模 $4B+、19 家投资人、TPG 领投，带来约 150 名 FDE。
- **Anthropic 生态**：2026 年 5 月至 7 月，Anthropic 与 Blackstone、Hellman & Friedman、Goldman Sachs 合资成立 **Ode with Anthropic**，收购 Fractional AI，规模约 $1.5B，启动约 100 名工程师（部分数字未获独立验证）。此外 Anthropic 的 Claude Partner Network Directory 收录全球 82 家服务合作伙伴。
- **Cohere 13 个岗、Mistral 12 个岗、HappyRobot 19 个岗**（Plank 窄口径）。
- **AWS**：2026-06-30 成立 Forward Deployed Engineering 部门，投入 $1B，一个 pod 约 5–6 名工程师嵌入单一客户。
- **Microsoft**：2026-07-02 成立 Frontier Company，$2.5B，**6,000 名专家**嵌入客户，负责人 Rodrigo Kede Lima，首批客户 LSEG、Land O'Lakes、Unilever、Novo Nordisk。
- **Sierra**：有 APX 项目岗位（18 个月内轮转 Agent Engineer 与 Agent PM 双身份），JD 见 https://jobs.ashbyhq.com/Sierra/1a0a0334-41f8-4c15-9ed8-615336855e5e 。
- **Scale AI、Databricks、Harvey、Decagon、Glean、xAI**：本轮调研**未取到这些公司的 FDE 岗位计数或 JD 全文**，不做数量估计。已知的相关事实只有：Scale AI 在 2025-06 前后因股权变动在三周内失去多家最大客户，微软、xAI 也在撤离；ADaSci 的营销材料称 FDE「is now central to AI-native companies like OpenAI, Anthropic, and Scale AI」，属厂商宣传口径，不作为岗位数据引用。**如需这几家的实时岗位，建议直接查其官方招聘页与 Ashby/Greenhouse 看板。**

### 3.3 两个专门收 FDE 岗位的看板

调研过程中确认可访问的垂直看板：**fdepulse.com**、**fwddeploy.com**，以及 Maven 讲师 Hamza Farooq 自建的 **fde.traversaal.ai**。这三个是英文侧目前最省事的入口；LinkedIn / Indeed / Glassdoor / ZipRecruiter 在部分网络环境下会被 Cloudflare 拦截。

## 四、中国在招岗位样本（2026-08-30 抓取）

### 4.1 结论先行

- 猎聘上单「FDE」一个关键词约 400 条在招岗位，第 5 页仍全是真 FDE。
- 确认约 **100 家非 AI 厂商、非乙方交付公司的中国甲方企业**在招「深入自己内部业务场景做 AI 落地交付」的岗位，其中 60 家以上有 JD 或薪资佐证，覆盖医药、农牧食品、汽车、金融、能源化工、地产建筑、物流、零售、教育、制造、医疗、国资共 12 个行业。
- **「内部 FDE」已经是一个可以在猎聘上直接搜出结果的关键词，并且明码标价。** 上海一家万人规模的云计算/大数据 + 在线社交/媒体公司（身份未披露，猎头单），通过猎头同时放出「AI赋能内部FDE负责人」（45-75K/月·16薪）、「内部FDE AI负责人」（40-55K/月·16薪）、「FDE/agent开发」（50-65K/月·16薪）等岗位，合计招 9 人。
- 下沉样本存在：郑州中科清能（A 轮，100–499 人）的岗位名就叫「FDE内部AI前沿部署工程师」，10-15K/月·18 薪。

### 4.2 甲方内部（部分样本）

| 公司 | 行业 | 岗位名（原文） | 城市 | 经验 |
|---|---|---|---|---|
| 上海链家（德佑房地产经纪） | 房产经纪 | 智能应用工程师（FDE） | 上海 | 3-5 年 |
| TCL 实业 | 智能硬件制造 | FDE 工程师 | 深圳 | 5-10 年 |
| 滴滴 | 互联网 | AI转型与效能提升负责人／前向部署（FDE）专家 | 北京 | 5-10 年／10 年以上 |
| 美的 | 家电制造 | 美的ai转型高端岗位／流程变革高级工程师-AI | 佛山 | 10 年以上 |
| 申通快递 | 物流 | **FDE工程师-总裁办**（直接向高管汇报） | 上海 | — |
| 聚宽投资 | 百亿量化私募 | FDE / Forward Deployed Engineer | 北京 | 1-3 年 |
| 万辰集团（好想来） | 量贩零食 | 数字化 AI 赋能工程师（飞书 SaaS 运营） | 南京 | 3-5 年 |
| 海大集团 | 饲料/农牧 | AI前沿部署工程师（FDE） | — | — |
| 银星智能 | 清洁电器制造 | 高级AI应用工程师（**制造业FDE方向**） | 深圳 | — |
| 雄韬电源 | 锂电制造 | FDE 工程师（驻厂） | 深圳 | — |
| 五矿证券 | 券商 | 产品经理（**FDE工程师培养方向**） | — | — |
| 金诃藏药 | 藏药制造 | FDE（前线部署工程师）（**无需代码开发**） | — | 2 年以上 |
| 福州鼓楼国投 | 地方国企 | 国企-前沿部署工程师(FDE)（**中共党员优先**） | 福州 | 3-5 年 |
| 卫康医学 | 医学检验（20-99 人） | AI应用专员/推广经理 | 淄博 | 1-3 年 |
| 六联智能 | 电子/半导体（2000-5000 人） | 前沿部署工程师FDE | 深圳 | — |

### 4.3 AI 厂商与大厂（对外交付）

腾讯（AI前线部署工程师·FDE，武汉/西安/长沙/深圳）、百度（前沿部署工程师、售前技术顾问FDE，成都）、阿里云（大模型前沿部署工程师，杭州）、科大讯飞（前沿部署工程师（FDE），北京）、字节跳动（FDE实习生-飞书商业化；抖音信息服务 FDE专家）、商汤（FDE实习生，京沪深三地）、美团（CatPaw FDE 工程师、Agent开发-FDE）、小米（企业AI转型顾问/AI解决方案架构师）、面壁智能、创新奇智、明略科技（AI财务经理·财务FDE）、中科创达（大模型应用工程师 AI Agent方向）、软通动力（Agent解决方案FDE）。

### 4.4 乙方交付与 SaaS

致远互联、成都精灵云（全国铺岗最多的单家，8+ 条）、天润融通、深演智能、优矩互动（智书企飞）、纷享销客、安恒信息、360 集团、帆软软件、索贝数码、中科曙光、钛动科技、熵基律动、亚信科技。

**亚信科技（01675.HK）把 Palantir 的 Echo/Delta 结构整套照搬**：按制造 / 商超零售 / 保险金融 / 交通物流四条行业线并行放「FDE Echo（前沿部署策略师/专家/负责人）」岗，月薪 70-100K，JD 明写「协同内部 **Delta 工程师团队**」。上海深度智联（克而瑞·易居系）自称 2026 年 7 月组建了「中国首支地产 FDE 团队」。

## 五、命名陷阱与搜索词表

这是中文侧找工作最容易踩的两个坑。

**陷阱一：同名的测试岗。** 在手机 ODM / 消费电子 / 半导体行业，FDE 是一个早已存在的**测试岗缩写**，与 Forward Deployed Engineer 毫无关系。样本包括龙旗科技「短距测试工程师（FDE/TSE）」（手机 BT/WiFi/GPS/NFC 通信软件测试）、小米「手机功耗 FDE」「显示触控测试 FDE」、歌尔股份「软件测试FDE/TL」（1.2-2.2万·14薪）、软通动力「穿戴测试FDE」（6000-10000 元/月）、中科创达「测试FDE」（7000-10000 元/月）、中软国际、晟迅。**这批岗位占了职友集 652 条结果中相当大的比例，也是薪资分布里 6-10K 低薪段的主要来源。** 注意中科创达和软通动力同时存在两类岗位：测试外包线的低薪 FDE，和 AI 业务线的真 FDE（18-35K），必须逐条看 JD。

**陷阱二：挂 FDE 名字的外包派遣。** 明确写出来的包括中国电信重庆（与重庆万友人才签合同）、芯朋微（「可能采用外包方式」）、上海奥朗信息科技、外企德科 FESCO Adecco、海南海控人才服务、北京易才、上海外服。

**中文译名混乱实录**：同一批岗位里出现了前沿部署工程师、前线部署工程师、前置部署工程师、前线部署工程师、向前部署工程师、前端部署工程师（明显错译但在用）、前沿部署专家。**在招聘市场上，「前沿部署工程师」是出现频次最高的译法**；搜索时六种都要试一遍。各译法的使用者名单见 [03-role/role-variants.md](../03-role/role-variants.md) 第 7.1 节，那一节也说明了本库自己在正文里统一采用哪一种译法。

**该搜的词表**（甲方在有意识地避开「FDE」三个字母）：

> 智能应用工程师、AI应用工程师、AI落地专家、AI赋能工程师、AI应用与赋能负责人、AI转型与效能提升负责人、业务智能体工程师、流程变革工程师-AI、Site AI Partner、AI Captain、AI Business Partner、内部FDE、AI解决方案工程师、AI效率赋能专员、企业AI落地运营专家

英文侧对应地要同时搜：`forward deployed engineer`、`forward deployment engineer`、`forward-deployed AI engineer`、`AI enablement engineer`、`deployment strategist`、`solutions engineer (AI)`。

## 六、JD 高频要求：词频分析

从 2026-08-30 抓取的中美两侧 JD 中提取，按出现频次排序。

### 6.1 技术栈（中文侧 20 份完整 JD）

| 频次 | 要求 | 点名样本 |
|---|---|---|
| 最高 | **Agent 编排 / 多 Agent / Workflow** | 滴滴、高顿、美团、TCL、链家、优矩、聚宽、索贝、中科曙光 |
| 高 | **Prompt 工程** | 高顿、滴滴、链家、优矩、振石、TCL |
| 高 | **RAG 检索增强** | 滴滴、优矩、高顿、振石 |
| 高 | **评测体系 / Evals / 打分标准** | 滴滴「构建评估体系（Evals）」、美团「为每个交付的能力建立评测集与打分标准」、高顿「高性能的评估管道和可观测性框架」 |
| 高 | **API 对接 / Webhook / 数据库 / 权限身份** | 优矩、高顿、绿米 |
| 中 | **AI Coding 工具链** | 链家写「Claude Code/Cursor」、TCL 写「Spec Coding、Vibe Coding」 |
| 中 | **微调 / SFT / RLHF** | 滴滴、西部证券、邦德激光、振石 |
| 中 | **飞书 / 企微 / 钉钉集成** | 万辰、新航道、绿米、九阳豆业（「具有飞书效率先锋认证」为加分项） |

**中英技术栈的最大差异在底座**：海外甲方点名 Palantir Foundry + AIP（Seaboard Foods 的本体建模底座）、Microsoft Copilot Studio / Azure AI Foundry（现名 Microsoft Foundry）（Mastercard、Teradyne、EQ Bank、Axpo）、Claude Code / Cursor / Codex / Gemini CLI、MCP；中国腰部甲方的实际底座是**飞书 + Dify + 扣子**这一层低代码/协同套件。目标不同，补课方向就不同。

### 6.2 业务能力：三段几乎逐字雷同的话

几乎每份 AI FDE 的 JD 都有这三段：

1. **把模糊需求变清楚**——滴滴「将模糊业务诉求转化为清晰的技术方案与交付计划」／优矩「理解不完整的业务需求」／聚宽「将模糊需求拆解为清晰的产品方案、交付路径和成功指标」／熵基「将模糊需求转化为清晰、可落地的技术需求清单」。
2. **划 AI 与人的边界**——美团「判断哪些环节适合交给 Agent、哪些留给人工」／高顿「识别『AI可介入 vs 人工兜底』的边界」／链家「设计 AI 驱动或人机协同的新流程」。
3. **用数字证明价值**——滴滴「通过量化指标持续度量和呈现交付价值」／美团「跟踪采纳率、任务成功率、人工干预率等核心指标」／绿米「输出可量化的业务指标提升」。

### 6.3 甲方 FDE 的三个共同特征（跨 24 条英文 JD 归纳）

**① 客户是同事，不是付费客户。** Omada Health `deploys senior engineers directly into functions`，下一个重点部署对象是财务；Rabot Energy 的德语 JD 写「你从一个部门走到另一个部门——财务、运营、客服、销售」；Axpo 初期支持「战略、传播、采购、HR、IT、法务和其他公司职能」。

**② 必须亲手写生产代码，不许转包。** Seaboard Foods `builder by blood... It does not delegate the build.`；Form Energy `You will not wait for perfect requirements or hand off to someone else to build.`；Tesla `5+ years writing and shipping production software (not coursework, certs, or tutorials)`。

**③ 交付周期以周计，成功标准是业务方能不能自己干。** Carlyle `in weeks, not quarters`；EQ Bank `days/weeks, not months`；Seaboard `from prototypes to production in days rather than quarters`；Mastercard `Success is not measured by the number of agents you build. Success is measured by the number of teams that can build without you.`；Teradyne 要求方案是干系人能够独立维持下去的。

### 6.4 中国特有的第四条：内部教练

至少 **17 家中国甲方**把「教会同事用 AI」写进了工程师岗位职责，这在海外 JD 里几乎看不到，Palantir 的 FDE 也不负责这件事。逐字样本：银星智能「培训赋能……持续跟踪采用率……对场景使用率负责」；卫康医学「组织 AI 工具使用培训与赋能」「创建和维护公司内部的 AI 应用知识库（如提示词模板、最佳实践案例）」；申通快递「沉淀 AI 落地方法论，赋能业务线，推动『人人拥抱 AI』在一线生根」；金诃藏药「输出标准化 SOP、操作手册、素材模板」；广州南顺「开展 AI 使用培训、运营核心用户网络，追踪 Agent 采用率与业务效果」；美的「知识沉淀与赋能——总结实践经验，组织开展内部培训及人才培养」；紫光展锐「搭建并迭代部门 HR AI 知识库、提示词库」；GE Vernova `Coach different teams in AMP 2.0 and guide them through the different functionalities to develop their own use-cases`。

**投中国甲方内部岗，简历里必须有「我教会了多少人」这一项。**

## 七、职级、汇报线与驻场比例

**职级**。海外已经出现完整序列（Seaboard Foods 的 Associate FDE → FDE → Staff FDE），也出现了高职级独立设岗（Citi 的 Director 与 SVP、Mastercard 的 Director、Roche 的 Head of Forward-Deployed Data Engineering、Form Energy 的 Staff）。中文侧尚未形成稳定定级——六联智能同一岗位挂 15-45K/月的宽区间即是证据；但「初级 FDE」的说法已经出现（宁波优罗科技「AI应用交付顾问/初级 FDE」10-15K/月），分级正在自发形成。

**汇报线**。这是判断岗位性质最有效的单一信号：

| 汇报给 | 样本 | 含义 |
|---|---|---|
| 工程 / 技术 | Citi（Job Family Group: Technology / Applications Development） | 偏真 FDE |
| 创新办公室 / AI 使能团队 | 《AI Captain》JD：`Innovation Office / AI Enablement Team` | 内部 FDE 建制 |
| 高管 / 总裁办 | 申通快递「FDE工程师-总裁办」；雄韬电源「向总经理汇报并推动立项」 | 有权，但也意味着无固定团队 |
| 职能部门负责人 | Just Eat Takeaway.com 的 Senior FDE 汇报给**法务总监**；Omada Health 部署进财务 | 单职能深耕型 |
| 销售 / GTM | —— | **警示信号**：结合 quota、OTE、commission 一起看，多半是售前岗换名 |

**驻场与远程比例**。公开可查的样本差异极大，不存在统一惯例：

- Palantir 的历史节奏是周一到周四住在客户那儿、在客户办公室有工位，周五回公司做内部工作。
- Deloitte 的 Lead FDE 岗写明**约 50% 差旅**。
- AWS 的 FDE pod 是 5–6 名工程师**嵌入单一客户**；Microsoft Frontier 是 6,000 名专家嵌入客户。
- Citi 的 hybrid 要求每周 3 天到岗；Omada Health 的 Senior FDE 是**全远程**。
- 中国侧驻厂型岗位不少（雄韬电源、奥迪美建材写明驻厂），也有总部型（申通总裁办）。

**投之前一定要问清楚驻场天数、差旅比例和报销口径**，这是这个岗位生活质量差异最大的变量。

## 八、薪资分层（截至 2026-08/09）

### 8.1 英文侧

| 口径 | 数字 |
|---|---|
| base 中位数 | **$185K**（2026-07-04 快照，398 个公开薪资岗位，占总量 33%；2026-09-04 普查为 **$188K**，292 个披露薪酬岗位） |
| 种子轮公司 | 约 $175K |
| B 轮公司 | 约 $235K base |
| 前沿实验室 | 约 $255K base，股权占总包 44–70%，**总包可达 $700K–$900K+** |
| 行业极差 | 基础模型实验室 $250K vs 工业 AI $148K（差 $102K，比中级到职能负责人的 $71K 落差还大） |
| 地域 | 沿海 $188K vs 内陆 $163K（沿海中位数高 22%） |
| Palantir FDE 中位总包 | $215K |

一条值得记的结构性结论（Plank 原文）：**雇主所在的垂直行业对 FDE 薪酬的影响比资历还大。**

### 8.2 中文侧（全部为月薪，2026-08-30）

| 梯队 | 月薪 | 样本 |
|---|---|---|
| 顶层 | **55-90K** | 纷享销客 FDE专家 60-90K；恩士迅 NCS 55-65K（专做 Palantir Foundry/Gotham/AIP 交付）；亚信科技 FDE Echo 70-100K；某深圳半导体 FDE leader 100-200K·30薪（猎头单） |
| 内部 FDE 负责人（猎头单） | **40-75K · 16薪** | 上海某万人公司三岗 |
| 甲方 FDE 负责人/总监 | **35-90K** | 艾力斯 60-90K；新视界眼科 35-65K·14薪；申通快递 25-45K·13薪 |
| AI 厂商 / 大厂对外 FDE | **30-70K**，普遍 15-18 薪 | 字节 FDE专家 20-40K 等 |
| 甲方内部 FDE（自用） | **10-40K，中位约 20-25K**，多为 13-14 薪 | 银星智能 25-55K；广州南顺 30-45K；中欧基金 20-25K；港铁深圳 15-20K |
| 入门 | **8-18K** | 优矩互动 12-18K；华创证券 10-20K；泰康在线 9-14K；桂林南药 8-12K |
| ❌ 命名陷阱（非 AI） | 6-22K | 手机测试 FDE |

**三条读法**：

1. **同岗位甲方比乙方低 30-50%，但甲方给 13-14 薪、乙方与大厂给 15-20 薪**，折算年包差距被进一步拉大。
2. **行业和城市对薪资的影响大于岗位本身**。深圳/佛山的消费电子与日化制造给 25-55K，桂林的药厂给 8-12K，同一个岗位相差 4 倍。**中国最先动起来、也给得最高的是制造业**（银星智能、广州南顺、盈峰环境），这与海外甲方 FDE 主要在金融和科技的图景不同。
3. **警惕天花板被说成中位数**。有培训机构自报「20-70K 主流月薪、年薪普遍百万级」，一手数据的分布是入门 8-18K、主带 15-30K、高位 25-60K、顶层 55-90K；折算年薪（按 14 薪）主带 21-42 万、高位 35-84 万、顶层 84-126 万。**「百万年薪存在」成立，「普遍百万」不成立。**

另有一条平台侧的观察：BOSS直聘的算法把 FDE 归到「实施顾问」族而不是「算法工程师」族，详情页推荐的相似职位是 SAP/用友/金蝶实施顾问、数字化运营顾问、HR 系统实施专员。传统 ERP 实施顾问在同批推荐里普遍 10-20K，AI FDE 主带 15-30K、高位 25-60K，**粗看溢价约 1.5-2.5 倍，但这不是严格同口径对比，只能当方向性判断。**

## 九、投之前的六个筛选问题

1. 这个岗位有没有 quota / OTE / commission？有就是销售。
2. 汇报给谁？工程、创新办公室、职能负责人都合理，销售/GTM 要追问。
3. 合同签完你走不走？走就是售前，不是 FDE。
4. 你写不写生产代码？「不写代码但要能评审拍板」在中国是合法形态（深度智联、涛汇地产），但要确认谁来写、写完谁负责。
5. **过去两三年，你们内部的 FDE 都去了哪些岗位？** 出口比入口重要。
6. 驻场几天、差旅多少、报销怎么算？

## 延伸阅读

- [03-role/hiring-bar.md](../03-role/hiring-bar.md) — 招聘方的评分标准，本页是它的市场面。
- [03-role/compensation-and-market.md](../03-role/compensation-and-market.md) — 更完整的薪酬市场分析，含各公司官方 JD 里的一手薪资区间与口径提醒。本页第八节是它的求职者切面，两页数字同源。
- [面试准备](interview-prep.md) — 拿到面试之后怎么练。
- [01-lineage/fde-as-a-service.md](../01-lineage/fde-as-a-service.md) — 交付生意的版图，解释了这些岗位为什么存在。
- [Plank, State of FDE 2026](https://joinplank.com/state-of-fde) — 英文侧最系统的岗位与薪资抓取报告，注意其厂商身份。

## 来源

1. Plank，*FDE Job Market*，https://joinplank.com/fde-job-market ；*State of FDE 2026*，https://joinplank.com/state-of-fde ；*Companies*，https://joinplank.com/companies
2. 猎聘 liepin.com「FDE」「内部FDE」搜索结果，2026-08-30 抓取
3. 职友集 jobui.com「FDE」搜索结果（652 条，来自 12 家招聘网站），2026-08-30 抓取
4. BOSS直聘 zhipin.com 中文 FDE 及同类岗位普查，2026-08-30 抓取
5. LinkedIn 甲方 FDE 岗位普查（22 家公司 / 24 条岗位，走 Voyager 接口取 JD 全文），2026-08-30 抓取
6. Citi《Forward Deployed Engineer, AI Transformation - Director》，https://www.linkedin.com/jobs/view/4450095632/ ；SVP 岗 Job 26983867，https://fdepulse.com/jobs/citi-26983867-forward-deployed-engineer-ai-transformation-senior-vice-president-d7a7d0/
7. Omada Health《Senior Forward Deployed Engineer - Finance AI Enablement》，https://job-boards.greenhouse.io/omadahealth/jobs/7993267
8. Deloitte《Lead Forward Deployed Engineer, ServiceNow》，招聘者 Shahid Sohail 的 LinkedIn 帖，2026-08-29
9. Sierra APX 项目 JD，https://jobs.ashbyhq.com/Sierra/1a0a0334-41f8-4c15-9ed8-615336855e5e
10. Anthropic，*Claude Partner Network Directory*（82 家），https://partnerhub.claude.com/directory ／ https://claude.com/partners/services
11. 《AI Captain / AI Business Partner / Internal Field Deployment Engineer》JD 全文，https://www.liepin.com/a/77771011.shtml ，2026-08-30 抓取
12. 亚信科技（01675.HK）FDE Echo 系列岗位 JD（猎头单），2026-08-30 抓取
13. 领英中国区甲方内部 AI 落地岗薪资样本（银星智能、盈峰环境、广州南顺、中欧基金、港铁深圳、华创证券、泰康在线、桂林南药），2026-08-30 抓取
14. 龙旗科技、小米、歌尔股份、软通动力、中科创达、中软国际、晟迅的「测试 FDE」岗位 JD，2026-08-30 抓取
15. Lenny's Newsletter / Podcast，*How Palantir built the ultimate founder factory*（对谈 Nabeel Qureshi），关于 FDSE=Delta / Deployment Strategist=Echo 与驻场节奏，https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi
16. r/cscareerquestions，*Forward deployed engineering jobs are up 1165% but there's a catch*，2025-11-20；判真假 FDE 的四条判据
17. 关于 OpenAI DeployCo、Ode with Anthropic、AWS FDE 部门、Microsoft Frontier 的成立时间与规模：见 [01-lineage/fde-as-a-service.md](../01-lineage/fde-as-a-service.md) 所列一手公告与报道
