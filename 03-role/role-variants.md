---
title: 各公司的 FDE 变体
updated: 2026-09-06
---

# 各公司的 FDE 变体

> 给正在看 JD、挑公司、或者要在自己公司里设这个岗位的人。同一个功能，十几家公司起了十几个名字，编制、汇报线和考核口径也各不相同。这一页把它们摆到一张表上。

本页的岗位名称、数量与薪资带，除特别注明外，均于 **2026-09-06** 从各公司公开招聘接口（Lever / Greenhouse / Ashby 的公开 job board API）直接读取。招聘页会变，数字请按日期看。

## 一、总览对照表

| 公司 | 建制名称 | 「造」的岗位（Delta 位） | 「推」的岗位（Echo 位） | 该家岗位数量（2026-09-06） | 公开薪资带 |
|---|---|---|---|---|---|
| **Palantir** | Business Development 下的 Delta / Echo | Forward Deployed Software Engineer（FDSE，内部代号 Delta） | Deployment Strategist（DS，内部代号 Echo） | 全站 310 个开放岗位中：FDSE 52、DS 35、其他 Forward Deployed 变体 23，合计约 **35%** | FDSE base **$135K–$200K**；DS base **$110K–$170K**，另有 RSU 与签字费 |
| **OpenAI** | 有一个团队就叫 **Forward Deployed Engineering** | Forward Deployed Engineer（FDE）／Forward Deployed Software Engineer（FDSWE） | Technical Deployment Lead | 全站 779 个岗位中含 deployment/deployed 字样 62 个 | FDE base **$185K–$300K**；FDSWE base **$185K–$325K**，均含 equity |
| **Anthropic** | **Applied AI** 团队 + Claude Agentic Solutions | Forward Deployed Engineer；Applied AI Engineer | Technical Deployment Lead；Applied AI Architect | 全站 594 个岗位中相关 41 个（Applied AI Architect 一族最多） | FDE base **$280K–$320K**；Technical Deployment Lead base **$275K–$380K** |
| **Databricks** | Field Engineering 大部门，2026 年把 Professional Services 整体并入 FDE 组织 | Forward Deployed Engineer（分 Sr./Staff/Sr. Staff 三级 + 行业线） | Deployment Strategist；Engagement Manager, FDE | 全站 869 个岗位中相关约 **137 个**，是本次抽样里绝对数量最多的 | Sr. FDE base **$182,000–$250,208**（纽约区间；四个 Zone 同价） |
| **Scale AI** | Forward Deployed Engineering（含 Applied AI 双线） | Frontier Agents Engineer (Forward Deployed Engineering)，分 Engineer / Senior / Staff；Forward Deployed Software Engineer, Public Sector | Deployment Strategist；**Forward Deployed Product Manager** | 全站 215 个岗位中相关 26 个 | 本次未从公开接口取到薪资字段 |
| **Cohere** | Forward Deployed Engineer + Solutions Architecture | Forward Deployed Engineer, Agentic Platform／Infrastructure Specialist／Sovereign AI | Solutions Architect（分公共部门、国防、区域） | 全站 143 个岗位中相关 17 个，其中 FDE 抬头 13 个 | 本次未从公开接口取到薪资字段 |
| **Sierra** | 部门就叫 **Agent Engineering** | Software Engineer, Agent -「行业名」（金融、医疗、保险、公共部门、零售、TMT、旅游）；Deployed Infrastructure Engineer | **Agent Strategist**（独立部门，22 个岗位） | Agent Engineering 29 个 + Agent Strategist 22 个 | 本次未从公开接口取到薪资字段 |
| **Decagon** | **Agent Deployment Engineering**（已成独立建制，含 Director） | Agent Deployment Engineer（含德/法/西语专岗）；Field Engineer | Solutions Architect（Infrastructure / Salesforce）；Solutions Engineer | 全站 139 个岗位中相关 11 个 + 一批 Solutions Engineer | 本次未从公开接口取到薪资字段 |
| **Cognition**（Devin / Windsurf） | Deployed Engineering | Deployed Engineer（按地区分：Europe / APAC / ANZ / LATAM / Federal / South Korea）；**Partner Deployed Engineer** | Applied AI Transformation Manager | 全站 91 个岗位中相关 22 个 | 本次未从公开接口取到薪资字段 |
| **Harvey**（法律 AI） | **Legal Engineering**——不用 FDE 这个词 | Legal Engineer（按客户类型分：律所公司业务／律所诉讼监管／In-house／Product Specialist） | Legal Engineering Manager / Director | 全站 346 个岗位中 Legal Engineer 一族 **33 个** | 本次未从公开接口取到薪资字段 |
| **Salesforce** | 2025-04 成立的 FDE 团队 | Forward Deployed Engineer | Deployment Strategist | 官方承诺建 **1,000 人**队伍 | 未公开 |
| **AWS** | 2026 年宣布投入 **$10 亿**建 FDE 组织，"thousands of experts" | Forward Deployed AI Engineer | — | 未公开 | 未公开 |

> **读表提示**：「Delta 位」和「Echo 位」是本库借用 Palantir 内部代号做的功能归类，不是这些公司的官方说法。判断依据是 JD 里谁负责写代码交付、谁负责 SOW / 干系人 / 价值度量。

## 二、Palantir：原型

### 组织结构

```mermaid
flowchart TB
    subgraph PD["Product Development（产品研发）"]
        Dev["Dev（软件工程师）<br/>一个能力、许多客户"]
    end
    subgraph BD["Business Development（业务拓展）"]
        Delta["FDSE = Delta<br/>一个客户、许多能力"]
        Echo["Deployment Strategist = Echo<br/>组织侧、价值侧"]
    end
    Delta -- "现场方案回流<br/>（需先对齐路线图）" --> Dev
    Dev -- "定期见前线团队<br/>听最高优先级需求" --> Delta
    Delta <--> Echo
    Echo -- "一页纸论证（1-page thesis）" --> Dev
```

两条管道是这套模型的关键，缺一不可：**代码回流管道**（Delta 可以给核心产品写代码，但必须和产品团队协调、大功能要先对齐路线图、开发中持续 review）和**人才轮换管道**（Dev 与 Delta 之间流动频繁，公司鼓励换视角）。([Dev versus Delta，2019-04-08](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87))

### 岗位家族（2026-09-06 官方招聘页）

Palantir 的 Forward Deployed 家族已经不只是 FDSE 一个岗，公开在招的变体包括：Forward Deployed Software Engineer、Forward Deployed AI Engineer、Forward Deployed Infrastructure Engineer、Forward Deployed Security Engineer、Forward Deployed Site Reliability Engineer、Forward Deployed Reliability Engineer、Forward Deployed Enablement Engineer (Customer Success)、Forward Deployed Engineer - Mixed Reality。Deployment Strategist 一族则按客户线切（US Government、UK Government、Intel、Warp Speed、Japan/Korea Forward Deployed 等），并且**有实习生岗和应届生岗**（Deployment Strategist, Internship / New Grad）。

**这意味着两件事**：一是 Palantir 把「前线」当成一个可以细分工种的部门，而不是一个岗位；二是 DS 是有应届入口的，FDSE 则要求过完整的软件工程师面试（见 [hiring-bar.md](hiring-bar.md)）。

### 薪资（官方 JD 原文口径）

- FDSE（US Government 线）："The estimated salary range for this position is estimated to be **$135,000 - $200,000/year**. Total compensation for this position may also include Restricted Stock units, sign-on bonus and other potential future incentives."
- Deployment Strategist（US Government 线）：**$110,000 - $170,000/year** + RSU + 签字费。

## 三、OpenAI：把「前线」做成一个团队名

OpenAI 的招聘接口里，**team 字段直接写着 `Forward Deployed Engineering`**——这是这家公司对这件事最硬的组织证据。团队自述（JD 原文）：

> "OpenAI's Forward Deployed Engineering team partners with customers to turn research breakthroughs into production systems. **We operate at the intersection of customer delivery and core platform development.**"

**三个岗位层次**（均属 Forward Deployed Engineering 团队）：

| 岗位 | JD 关键句 | 年限 | base + equity |
|---|---|---|---|
| **Forward Deployed Engineer (FDE)** | "own discovery, technical scoping, system design, build, and production rollout"；"measure success through **production adoption, measurable workflow impact, and eval-driven feedback that changes product and model roadmaps**" | 5+ 年 | **$185K–$300K** |
| **Forward Deployed Software Engineer (FDSWE)** | "design abstractions to solve customer problems, and then use them to **scale our speed and quality of delivery across all Forward Deployed engagements**" | 7+ 年 | **$185K–$325K** |
| **Technical Deployment Lead** | 按地区设（Tokyo、Singapore、Semiconductors 线） | — | 未在本次接口读到 |

两条值得注意的细则，都写在 JD 里：**混合办公每周 3 天到岗、出差最高 50%**。另有按行业切的专线：Healthcare（SF/NYC/Seattle）、Legal（NYC/SF）、Semiconductors、OpenAI for Gov。

组织层面，OpenAI 在 2026 年 5 月单独成立了 **OpenAI Deployment Company**：由 TPG 领投，Advent、Bain Capital、Brookfield 为共同领投创始伙伴，共 19 家投资机构、咨询公司与系统集成商参与；同时收购了伦敦的 Tomoro（约 150 名部署工程师）。([OpenAI 官方公告](https://openai.com/index/openai-launches-the-deployment-company/))

⚠️ 中文圈流传的「OpenAI FDE 团队从 2 人扩到 52 人」缺一手出处，本库**未能核实**，引用时请标注为二手。

## 四、Anthropic：Applied AI 是母体，FDE 是其中一支

Anthropic 长期用 **Applied AI Engineer** 这个名字做同一件事，2026 年起在同一个 Applied AI 团队下增设了 **Forward Deployed Engineer** 抬头。FDE 岗 JD 原文：

> "As a member of the **Applied AI team** at Anthropic, you will be a Forward Deployed Engineer (FDE) who **embeds directly with our most strategic customers** to drive transformational AI adoption… You will sit at the frontier of enterprise AI deployments and serve as **one of our founding FDEs** who helps to shape our forward-deployed motion."

职责里有一条是别家 JD 里没有的、非常具体的交付物清单：

> "Deliver technical artifacts for customers like **MCP servers, sub-agents, and agent skills** that will be used in production workflows."

**Anthropic 的 Echo 叫 Technical Deployment Lead**，隶属 Claude Agentic Solutions 团队，JD 把分工写得比任何一家都清楚：

> "You'll own engagements end-to-end, from SOW through production deployment. **You'll work alongside Forward Deployed Engineers who build the technical solution, while you own product scoping, stakeholder management, value measurement, and the organizational complexity** that comes with deploying AI agents in enterprise environments."

薪资（官方 JD 原文）：FDE **$280,000–$320,000**；Technical Deployment Lead **$275,000–$380,000**。

此外 Anthropic 还有一族数量更大的 **Applied AI Architect**（按行业与客群细分：Commercial、Cyber、Digital Natives、Enterprise Tech、Industries、Partnerships、Public Sector、Startups），以及 Manager 层（Manager, Forward Deployed Engineering / Manager, Applied AI Architecture / Manager, Technical Deployment）。

## 五、Databricks：把专业服务整体改造成 FDE 组织

Databricks 2026 年 6 月 11 日的官方博客宣布把 Professional Services 整体并入 Forward Deployed Engineering 组织，并披露 12 个月内服务 **1,900+ 客户**，具名案例包括 JPMorgan Chase（4 个月迁移 5+ PB 与 500+ notebook 并培训 600+ 用户）。([Databricks 博客，2026-06-11](https://www.databricks.com/blog/forward-deployed-engineering-delivering-business-outcomes-ai))

它的组织语言值得单独记：**Field Engineering** 是大部门（含 Solutions Architect、Specialist SA、各行业 Manager），FDE 是其中一条产线。岗位分级是本次抽样里最完整的：

`AI Engineer - FDE` → `Forward Deployed Engineer` → `Sr. Forward Deployed Engineer` → `Staff Forward Deployed Engineer` → `Sr. Staff Forward Deployed Engineer`，横向再切行业（Financial Services、Healthcare & Life Sciences、Manufacturing、Retail、CMEG、Public Sector、National Security）和职能（Full Stack、Architect），管理线是 `Manager / Sr. Manager, Forward Deployed Engineering`，另有 `Engagement Manager, Forward Deployed Engineering` 这一 Echo 位。

**最重要的一句 JD 原文，因为它和 Palantir 的经济模型正相反**：

> "**FDEs are billable** and know how to complete projects according to specification with exceptional customer empathy."

Palantir 式 FDE 把部署当 R&D 投资，Databricks 明写 FDE 是**可计费的**。这一条直接决定了你在这两家公司里的日常压力来源不同——一个盯客户指标，一个还要盯 utilization。

薪资：Sr. Forward Deployed Engineer 纽约 base **$182,000–$250,208**（该岗四个薪资 Zone 给的是同一区间）。

## 六、Sierra、Decagon、Cognition、Harvey：四种改名法

这四家最能说明「同一功能、不同命名」。

**Sierra（Bret Taylor）——叫 Agent Engineering，且完整复刻了 Echo/Delta 结构。** 它的工程部门下有一个子部门就叫 **Agent Engineering**（29 个开放岗位），岗位抬头是 `Software Engineer, Agent -「行业名」`（Financial Services、Healthcare、Insurance、Public Sector、Retail、TMT、Travel & Hospitality）——**按行业切，不按技术栈切**，这本身就是 FDE 的组织特征。产品线下另有一个独立部门 **Agent Strategist**（22 个开放岗位），功能对应 Echo。此外还有 `Deployed Infrastructure Engineer`（伦敦岗甚至有西班牙语专岗）。

Sierra 负责金融与 TMT 行业 agent 工程的 Natalie Meurer（前 Palantir，2015—2021 年在职）对此的解释是：行业现在叫的 agent engineering「就是换了名字的 forward deployed engineering」，而且「边界正在双向模糊——产品工程也在变得更面向客户」。([AI Engineer World's Fair 2026 演讲](https://www.youtube.com/watch?v=Byv311hdoHE))

**Decagon——叫 Agent Deployment Engineering，已经是一个有 Director 的独立建制。** 岗位包括 Agent Deployment Engineer（旧金山、纽约、多伦多、伦敦，并有德语、法语、西班牙语专岗）、Director of Agent Deployment Engineering，以及一大批 Solutions Engineer / Solutions Architect（Infrastructure、Salesforce 方向）和 Field Engineer。

**Cognition（Devin / Windsurf）——叫 Deployed Engineer，并且发明了一个渠道岗。** 除了按地区分布的 Deployed Engineer（Europe / APAC / ANZ / LATAM / Federal / South Korea），它还有 **Partner Deployed Engineer**——面向全球系统集成商（GSI）的技术专家，JD 原文是「enable services partners such as Global Systems Integrators to successfully deploy, scale, and deliver value with Devin and Windsurf **across their client base**」。这是把交付组织当渠道经营的最清楚样本。Echo 位叫 Applied AI Transformation Manager。

**Harvey（法律 AI）——完全不用 FDE 这个词，叫 Legal Engineer。** 2026-09-06 有 33 个 Legal Engineer 家族岗位，按**客户类型**切：Law Firm Corporate、Law Firm Litigation/Regulatory、In-House、Product Specialist，还有 Custom Solutions 方向和完整的管理线（Manager / Director / Head of Legal Engineering）。Harvey 的做法是本页最重要的一个反例：**当垂直领域足够深时，公司会用领域词而不是 FDE 来命名这个岗位**——它招的是懂法律的工程师，不是懂工程的通才。

## 七、中国公司的叫法

中国招聘市场对这个角色的命名比英文世界更混乱，而且**甲方在有意识地避开「FDE」这三个字母**。

### 7.1 译名混乱实录

同一个 Forward Deployed Engineer，中文至少有五种译法在并行使用：

| 中文译名 | 使用者示例 |
|---|---|
| **前线部署工程师** | 智东西、多数技术自媒体、范冰手册 |
| **前沿部署工程师** | 福州鼓楼国投、高顿教育、斯伯特/诺特兰德等一批甲方 JD |
| **前置部署工程师** | 部分 LinkedIn 中文内容 |
| **前端部署工程师** | 财联社 2026-06-05 报道（**这是误译**，容易与前端开发混淆） |
| **驻场 / 交付工程师** | 传统 IT 服务商沿用 |

本库统一用 **前线部署工程师**，但在引用原文时保留对方的用词。

### 7.2 甲方内部岗最常见的六个岗位名

中国甲方给内部 FDE 起的名字，绝大多数不带 FDE 三个字母：

1. **AI 应用工程师 / 智能应用工程师**（上海链家《智能应用工程师（FDE）》、中欧基金、泰康在线、桂林南药）
2. **AI 赋能工程师 / 数字化 AI 赋能工程师**（bodor 邦德激光、万辰集团）
3. **AI 解决方案工程师**（华东建筑集团、爱丽思 IRIS OHYAMA、奥海科技）
4. **AI 落地专家 / AI 应用专员**（银星智能、喜歌实业、卫康医学）
5. **AI 转型 / 流程变革工程师**（美的《流程变革高级工程师-AI》、小鹏汽车、嘉楠科技）
6. **AI Captain / AI Business Partner / Internal FDE**（上海某万人规模云计算公司经猎头放出的岗位，JD 里带着 `Innovation Office / AI Enablement Team / AI Champion / Agent Demo Day / 30-60-90 天目标` 一整套组织语言）

**「FDE 培养方向」已经成为一个标准岗位后缀**：五矿证券《产品经理（FDE 工程师培养方向）》、中大咨询《AI 交付工程师（FDE 培养方向）》、上海深度智联《地产 AI 数据知识专家（FDE 方向培养）》。甲方和乙方都在自己培养。

### 7.3 已经成建制、且照搬 Echo/Delta 的中国公司

- **亚信科技（01675.HK）**：按制造、商超零售、保险金融、交通物流四条行业线并行招 **FDE Echo** 岗，JD 明写「协同内部 **Delta 工程师团队**」。这是目前中文市场上最完整地复刻 Palantir 双角色结构的公开证据。
- **上海深度智联**（克而瑞·易居系）：自称 2026 年 7 月组建了「中国首支地产 FDE 团队」。
- **上海库帕思科技**：岗位名直接写《营销业务岗（**FDE 团队**-文化教育卫生方向）》，说明 FDE 已是团队建制名。

### 7.4 大厂对外交付的 FDE 岗

- **美团《CatPaw FDE 工程师》**：职责里写「为每个交付的能力建立评测集与打分标准」「跟踪采纳率、任务成功率、人工干预率等核心指标」「把客户现场发现的共性需求与失效模式，提炼为可复用的组件、模板与最佳实践，回流到 CatPaw」——回流机制写进了 JD。
- **滴滴《前向部署（FDE）专家》**：「将客户现场解决方案沉淀为可复用资产与交付方法论，向产品研发团队回传一线洞察，影响产品与技术路线图。」
- **字节跳动《FDE 专家》**、**腾讯《AI 前线部署工程师·FDE》**（含 2027 届校招岗，深圳）、**Shopee《27 届校招 前沿部署工程师》**——大厂已经把这个岗放进校招序列。
- **绿米联创 Aqara《FDE 专家》**：产出物定义得最锋利——「将单点项目经验抽象为标准化、可复制的方案包（含 SOP、参考架构、配置模板、最佳实践）……**产出不是『项目』本身，而是『产品可满足、生态可交付』的行业场景解决方案**」。

### 7.5 中国变体的两个独有特征

1. **技术底座是双轨的。** 头部公司走 Claude Code / Cursor / MCP / LangGraph（上海链家的技能标签直接写 "Claude Code/Cursor"，TCL 写 "Spec Coding、Vibe Coding"），腰部公司走**飞书 + Dify + 扣子**。九阳豆业的 JD 甚至把「具有飞书效率先锋认证」写进加分项。
2. **「内部教练」是职责的一部分。** 详见 [what-is-an-fde.md](what-is-an-fde.md) 第五节。

### 7.6 ⚠️ 中文岗位名的两个陷阱

- **同名陷阱**：手机 ODM / 消费电子 / 半导体行业的「FDE」是早已存在的测试岗（歌尔、软通动力、中科创达、龙旗、小米等），与 AI 无关，薪资 6–22K/月。
- **外包陷阱**：一批岗位挂 FDE 名字但实质是人力派遣，识别信号是招聘主体为人力资源服务公司。

## 延伸阅读

- 本库：[what-is-an-fde.md](what-is-an-fde.md) —— 先分清 FDE 和邻近角色，再看变体
- 本库：[compensation-and-market.md](compensation-and-market.md) —— 这些薪资带放在整个市场里是什么位置
- 本库：[hiring-bar.md](hiring-bar.md) —— 这些公司各自怎么面
- 本库：[../01-lineage/](../01-lineage/) —— 从 Palantir 到十几家公司的扩散过程
- 库外：[Databricks：Forward Deployed Engineering](https://www.databricks.com/blog/forward-deployed-engineering-delivering-business-outcomes-ai) —— 唯一一篇讲「怎么把专业服务组织改造成 FDE 组织」的大厂官方文章

## 来源

1. Palantir 公开招聘接口（Lever），https://jobs.lever.co/palantir ，读取日期 2026-09-06（岗位数量与薪资区间原文）
2. OpenAI 公开招聘接口（Ashby），https://jobs.ashbyhq.com/openai ，读取日期 2026-09-06；FDE 岗 https://jobs.ashbyhq.com/openai/305a4b22-7ff9-4fa5-9229-c6a22c9aa64f ；FDSWE 岗 https://jobs.ashbyhq.com/openai/00207abc-49b7-465c-a219-f7c1140f8047
3. Anthropic 公开招聘接口（Greenhouse），https://job-boards.greenhouse.io/anthropic ，读取日期 2026-09-06；Forward Deployed Engineer 岗 id 5302966008；Technical Deployment Lead 岗 id 5017903008
4. Databricks 公开招聘接口（Greenhouse），https://job-boards.greenhouse.io/databricks ，读取日期 2026-09-06；Sr. Forward Deployed Engineer（纽约）岗 id 8739462002
5. Databricks，《Forward Deployed Engineering: Delivering Business Outcomes with AI》官方博客，2026-06-11，https://www.databricks.com/blog/forward-deployed-engineering-delivering-business-outcomes-ai
6. Scale AI / Cohere / Sierra / Decagon / Cognition / Harvey 公开招聘接口，读取日期 2026-09-06：https://job-boards.greenhouse.io/scaleai 、https://jobs.ashbyhq.com/cohere 、https://jobs.ashbyhq.com/Sierra 、https://jobs.ashbyhq.com/decagon 、https://jobs.ashbyhq.com/cognition 、https://jobs.ashbyhq.com/harvey
7. Bruno Pontes Soares Rocha，《Dev versus Delta》，Palantir 官方博客，2019-04-08，https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87
8. Natalie Meurer，AI Engineer World's Fair 2026 演讲，2026-07-28 上线，https://www.youtube.com/watch?v=Byv311hdoHE
9. OpenAI，《OpenAI launches the Deployment Company》，2026-05，https://openai.com/index/openai-launches-the-deployment-company/
10. Salesforce 官方博客，2026-03-27，https://www.salesforce.com/ap/blog/forward-deployed-engineer/
11. AWS，《AWS is investing $1 billion in forward deployed AI engineers》，https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers
12. 财联社（经网易转载），《AI 创造出新岗位 FDE 招聘需求涨 42 倍》，2026-06-05，https://www.163.com/dy/article/KUM2DSGT05198CJN.html （此处仅用于说明中文译名混乱）
13. 中文甲方与大厂 JD 原文（亚信科技、上海深度智联、上海库帕思、美团、滴滴、字节、腾讯、Shopee、绿米联创、上海链家、TCL 实业、九阳豆业、五矿证券、中大咨询等），自 BOSS 直聘 / 猎聘 / 51job / 智联 / 领英公开岗位页转录，抓取日期 2026-08-30
