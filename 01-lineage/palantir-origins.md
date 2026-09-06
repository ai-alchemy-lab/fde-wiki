---
title: Palantir 起源：FDE 制度是怎么长出来的
updated: 2026-09-06
---

# Palantir 起源：FDE 制度是怎么长出来的

> 给想弄清 FDE（Forward Deployed Engineer，前线部署工程师）到底从哪来的人。这一页把 Palantir 的公司时间线、双工程师体制、内部代号考据、前线反哺产品的回流机制、毛利结构与「创始人工厂」现象放在一起，每条都给公开来源。

## 一、公司与产品的时间底座

Palantir Technologies 于 2003 年在美国注册成立，创始人为 Peter Thiel、Alex Karp、Joe Lonsdale、Stephen Cohen、Nathan Gettings；早期重要投资方之一是美国中央情报局的风险投资机构 In-Q-Tel（[Britannica Money 公司词条](https://www.britannica.com/money/Palantir-Technologies-Inc)）。中文圈常见「2004 年成立」的说法，来源是公司实际开始运营的年份，与注册年份不是一回事，引用时最好写「2003 年注册、2004 年起运营」。

产品线的三个节点：

- **Gotham**（2008 年起）：面向国防、情报与执法机构的数据分析平台。
- **Foundry**（2015 年起）：面向商业客户的数据平台，是 FDE 前线经验产品化的直接产物（见第四节）。
- **AIP**（Artificial Intelligence Platform，2023 年 4 月发布）：架在 Gotham 与 Foundry 之上的 AI 层，也是 2023 年之后 FDE 打法的载体（[Palantir AIP 产品页](https://www.palantir.com/platforms/aip/)）。

关于人员规模有两个可对照的锚点：前 FDE Nabeel Qureshi 在 2015 年入职时公司约 1,500 人，他 2024 年写作时约 4,000 人（[Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir/)）；Palantir 向美国证券交易委员会（SEC）申报的员工数为 2024 年末 3,936 人、2025 年末 4,429 人（Palantir 年报，CIK 0001321655，可在 [data.sec.gov 的 XBRL 接口](https://data.sec.gov/api/xbrl/companyfacts/CIK0001321655.json)复核）。

## 二、双工程师体制：Dev 与 Delta

Palantir 官方博客 2019 年 4 月发表的《Dev versus Delta: Demystifying Engineering Roles at Palantir》（作者 Bruno Pontes Soares Rocha 博士，时任工程招聘负责人）是这套体制最系统的一次官方自述。两个岗位：

| | Dev（Software Engineer） | Delta（Forward Deployed Software Engineer，FDSE） |
|---|---|---|
| 所属部门 | Product Development | Business Development |
| 拥有什么 | 端到端拥有一个平台组件（如 Foundry 存储基础设施、Gotham 的 UX） | 一个团队直接服务一个客户 |
| 成功怎么定义 | 产品能力被多个客户、多个用例采用 | **客户业务目标上的影响** |
| 一句话公式 | **一个能力、许多客户** | **一个客户、许多能力** |

这条「one capability, many customers / one customer, many capabilities」的公式在 2020 年 11 月的官方博客《A Day in the Life of a Palantir Forward Deployed Software Engineer》里被再次确认，受访 FDSE 用它来解释自己和普通工程师的区别。

**Delta 这个代号的来历**是早期遗产：Business Development 部门的每个团队用北约音标字母表（NATO alphabet）命名，Delta 是其中之一，后来成了 FDSE 的统称——这一条出自上述 2019 年官方博客，是目前能拿到的一手说法。

Palantir 前线人数在早期规模惊人：据 The New Stack 2026 年 5 月的报道，**直到 2016 年，Palantir 的 Delta 人数都多于核心产品软件工程师**，即一半以上的工程师在客户现场而不是在造产品（[The New Stack](https://thenewstack.io/forward-deployed-engineers-ai/)）。

## 三、Delta 与 Echo：前线的最小作战单元

Palantir 前线的标准配置不是一个人，是一对人。官方博客 2022 年 3 月的《A Day in the Life of a Palantir Deployment Strategist》（作者 Sabine，2019 年 12 月以应届生身份入职）写得很直接：一个典型项目团队 = **Deployment Strategist（内部代号 Echo）+ Forward Deployed Engineer（内部代号 Delta）**。

理论分工是 Echo 偏产品经理、Delta 偏技术；但原文紧接着说了大实话：现实中两个角色都是「产品经理 + 软件工程师 + 战略顾问」的混合体，边界经常糊在一起。DS 这个角色本身是一条光谱——一头是整天写代码几乎不见客户的人，另一头是从不碰代码、同时协调和带教多个项目的人。

Nabeel Qureshi 在 Lenny's Podcast 上给了这两个角色的招聘口径差异：FDSE 要过完整的软件工程师面试、通常 CS 科班；Deployment Strategist 技术面较轻，重点考数据推理、社交动态导航与高管沟通（[Lenny's Newsletter 节目页](https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi)）。

### 代号考据：中文圈的常见错位

中文材料里「Echo」和「Delta」被对调、或者被说成「Echo 是工程、Delta 是业务」的情况相当常见。按一手材料，正确对应是：

- **Delta = Forward Deployed Software Engineer（FDSE）**，出处：Palantir 官方博客 2019-04-08《Dev versus Delta》，以及 2020-11-02 FDSE 访谈中的自述「FDSE 在 Palantir 内部叫 Delta」。
- **Echo = Deployment Strategist（DS）**，出处：Palantir 官方博客 2022-03-08 DS 访谈开篇。

值得注意的是，这套术语已经被搬进中国公司：亚信科技（01675.HK）2026 年 7 月在猎聘发布的「FDE Echo」系列岗位 JD 里写着「协同内部 **Delta 工程师团队**（负责技术实现与代码开发）」，四条行业线并行放单。也就是说，讲 Echo/Delta 在中文语境下不只是讲海外掌故，是在讲一部分中国雇主正在使用的组织语言。详见 [china-lineage.md](china-lineage.md)。

## 四、回流机制：前线怎么变成产品

FDE 模式真正稀有的不是「派人驻场」，而是**前线产出会回流成产品**。Palantir 的这条回路有三层证据：

**第一层，产品名单。** Nabeel Qureshi 记录，Foundry 的早期组件是从 FDE 在前线反复造的轮子里抽象出来的：Magritte（对接 SAP、AWS 等数据源的摄取工具）、Contour（点选式可视化）、Workshop（快速搭 Web 应用的 UI 工具）；到 2024 年，这些产品化组件驱动了公司一半以上收入。

**第二层，协作协议。** 2019 年官方博客明写：如果挡在客户成果前面的是平台缺功能或有 bug，Delta 自己动手是合理的，但**必须和产品团队协调**，较大的功能请求要先对着产品路线图验证并被纳入路线图，开发过程中要请对方 review。前线可以改产品，但不是野路子。

**第三层，强制机制。** Nabeel 在 Lenny 播客里提到 Shyam Sankar（现 Palantir CTO）的一条硬规定：**每个客户部署必须在 3 个月内用上公司内部工具**。内部工具当时难用、常崩，但强制使用倒逼了产品化的严谨，这个过程磨了三四年。

**Ontology 的起源是 Airbus 项目。** 任务不是「升级数据基础设施」，而是「帮我们把 A350 的月产能从 4 架爬到 8 架、16 架」。问题在于所有数据锁在 SAP 里、表名是「S3F1_Z」这类外星文，车间的上下站位靠口口相传。解法是把这些表映射成「零件、工单、飞机、站位」这类人类概念——这就是 ontology（本体）的雏形——再做统一界面。结果是当年产能爬坡约 4 倍，Airbus CEO 公开归功于 Palantir。Nabeel 为此在法国图卢兹住了一年半（[Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir/)；[Lenny's Podcast](https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi)）。

这套架构原则可以浓缩成一句：**FDE 不追求通用性，只为眼前这个问题端到端地建；PD（产品研发）再从中抽象可泛化的部分。速度和规模化分开由两拨人负责。**

## 五、AIP Bootcamp：把销售改造成交付

2023 年 10 月 12 日，Palantir 官方博客发表《Deploying Full Spectrum AI in Days: How AIP Bootcamps Work》，宣布 AIP Bootcamp：沉浸式、上手敲键盘的集训，承诺参与者在**一到五天内从零做到一个真实用例**。原文给了六条设计原则，每条对应一种企业 AI 落地的失败模式：

1. **没有入场门槛**——平台预集成了基础模型、企业数据与工具、专家反馈闭环，参与者 100% 的时间花在创造价值上而不是攒零件。
2. **授人以渔，也给鱼吃**——当场解决自己今天的真实用例，同时练出以后独立构建的直觉。
3. **从聊天走向自动化**——分水岭在于 prompt 的触发源从用户输入变成经 Ontology 翻译的真实世界事件。
4. **让 AI 变成你自己的**——专家在自己的工作现场直接给 AI 反馈，用客户最值钱的资产铸造独有能力。
5. **用经验主义定义 AI 架构，别用神学**——用几个模型、何时微调，只能靠实证得出，最好的办法是沿最短路径把第一批用例推上生产。
6. **任何行业、任何职能**——不是为博士办的。

商业效果的数据来自二手转述（公开财经媒体对 Palantir 财报电话会的报道）：Bootcamp 2023 年中推出后规模化极快，仅 2024 年第一季度就办了约 660 场，同季签下 87 个百万美元以上订单，客户数同比增长约 42%；多家企业在 Bootcamp 结束后很短时间内签下七位数合同，把过去接近一年的销售周期压缩到几天到几周。**这些数字为二手转述，具体口径应以 Palantir 财报为准。**

把一手原文和这些数字拼起来，Bootcamp 的逻辑是：**用 FDE 的交付能力做销售**——不发 PPT、不做 POC 谈判，直接在客户真实数据上做出能用的东西，让「买不买」变成「都已经做出来了，续不续」。方法论细节见 [../04-methodology/README.md](../04-methodology/README.md)。

## 六、经济学：80% 毛利，以及 FDE 的成本记在哪一栏

这是 FDE 话题里最容易被误解的一块。行业直觉是「做服务毛利低」，但 Palantir 这个最重服务的公司，恰恰是毛利最高的。

| 公司 | 期间 | 毛利率 |
|---|---|---|
| Palantir | FY2025 | **82.37%** |
| Palantir | 2026 Q2 单季 | **84.66%** |
| Accenture | FY2025（截至 8/31） | **31.91%** |
| Accenture | FY2024 | **32.61%** |

（均由 SEC XBRL 原始申报数据计算：Palantir [companyconcept/CIK0001321655/us-gaap/GrossProfit](https://data.sec.gov/api/xbrl/companyconcept/CIK0001321655/us-gaap/GrossProfit.json)；Accenture [companyfacts/CIK0001467373](https://data.sec.gov/api/xbrl/companyfacts/CIK0001467373.json)。数据计算日期 2026-08-30。）

差距约 2.6 倍，而两家都在派人驻场。真正的差别不在「做服务还是做产品」，而在 **FDE 的人力成本记在财报哪一栏**：记进 COGS（营业成本）就是外包公司的账，记进 S&M（销售）与 R&D（研发）就是软件公司的账。Palantir 把 FDE 大部分成本记在销售和研发里，因为在它的账上，FDE 干的是获客和产品研发，不是交付——而这只有在交付确实沉淀成可复用资产时才站得住。Nabeel 用「2023 年毛利率 80%，对比 Accenture 的 32%」来论证 Palantir 已经完成了服务转产品；Hex 创始人 Barry McCardel 则从相反方向说同一件事：真 FDE 模式要求把每个客户部署当 **R&D 投资**而不是 COGS，像一个个小型种子轮，大部分会失败（[Understanding Forward Deployed Engineering](https://www.barry.ooo/posts/fde-culture)）。

**唯一一份能看到 FDE 具体单价的一手文件**是 Palantir 卖给美国联邦政府时必须公开的 GSA 价目表（合同号 GS-35F-0086U，[PDF 原件](https://info.publicintelligence.net/GSA-PalantirPriceList.pdf)）。里面「Implementation Ninja Services」就是 FDE 岗位的合同称谓，时薪 **$195.47**；Core Engineer $293.20、Director of Engineering Services $342.07，价格梯度约 1 : 1.5 : 1.75。培训作为独立 SKU 按学员报价，从 QuickStart 的 $193.51 到 Developer & Integrator 的 $2,505.87，其中 Bootcamp Training $960.72。

**必须带的限定条件**：这份价目表 current through Mod PO-0047，日期为 **2013-12-04**，属于 Gotham 时代，不是 AIP 时代，只能当历史锚点。作为对照，现在的 [AIP Bootcamp 官网页](https://www.palantir.com/platforms/aip/bootcamp/)没有任何价格，只有留资表单。

## 七、创始人工厂：数据与机制

「Palantir 是创始人工厂」这个说法有几组可查的数字：

- Lenny Rachitsky 自己做的 PM 出路调研：**离开 Palantir 的产品经理中约 30% 去创业，全行业第一**（第二名 Intercom 是 18%）；Palantir 出身的 PM 离职后「立即升职」比例全球第一（[Lenny's Newsletter](https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi)）。
- Nabeel 自述：他那一届约 25 人的 cohort 里出了 6 个独角兽级创始人。
- 他在博客里给的对比更狠：**每一届 YC 里，ex-Palantir 创始人通常比 ex-Google 多，尽管 Google 员工数量是 Palantir 的约 50 倍**（[Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir/)）。

Palantir 校友创业公司名单（部分，按公开报道整理）：Joe Lonsdale 联合创办 Addepar（财富管理软件）与 OpenGov（政府软件），并创立 8VC；Anduril（国防科技）由 Brian Schimpf、Matt Grimm、Trae Stephens 等前 Palantir 人联合创办；Affirm、Blend、Ironclad、Sourcegraph 等也常被列入所谓「Palantir 帮」。前 Palantir 首席工程师 Garry Tan 现任 Y Combinator 总裁兼 CEO。此外还有专门投前 Palantir 创始人的载体（Palumni VC）（[Yahoo Finance 报道](https://finance.yahoo.com/news/9-startups-palantir-alumni-know-110000540.html)；[Anduril 词条](https://en.wikipedia.org/wiki/Anduril_Industries)；[Joe Lonsdale 词条](https://en.wikipedia.org/wiki/Joe_Lonsdale)）。

FDE 直系的创业分支在 2022 年之后特别密集：Distyl AI（创始人 Arjun Prakash、Derek Ho，均为前 Palantir）、Fourth Age（Managing Partner Zach Romanow 在 Palantir 任职 11 年）、Edra AI（创始人 Eugen Alpeza、Yannis Karamanlakis 是 Palantir 的 co-heads of forward deployed AI engineering）。这一支见 [fde-as-a-service.md](fde-as-a-service.md)。

Nabeel 给的机制解释是：FDE 是「政治嗅觉 + 写代码速度」的罕见组合——读房间、看懂权力结构、赢下多轮谈判，正是融资、招人、销售的核心技能；而驻场节奏（周一开会、周一晚上造、周二拿反馈）能让人在一周内跑 4–5 个完整的「进入陌生组织 → 赢得信任 → 找到真问题 → 造出真解法 → 拿反馈 → 迭代」循环。把这个循环在不同行业刷五遍，就是创始人的完整肌肉。

## 八、文化设计：无头衔、蝙蝠信号、任务式指挥

三条对理解模式有用的制度细节：

**无头衔制。** 全公司几乎人人都叫 Forward Deployed Engineer，只有 CEO 和五六个 Director 有真头衔。理论出处是 Thiel 在《Zero to One》里的论证：一旦有头衔，人就为地位而非绩效做优化。效果是影响力只能靠做成的事赚；副作用是地位竞争转入暗处，以及「英雄—狗熊过山车」——因为没有头衔，一个人的状态只能靠「你现在在什么项目上」来判断（Nabeel 博客与 Lenny 播客）。

**「蝙蝠信号」式招聘。** 公司故意打出会劝退大多数人的旗号（旗帜鲜明的亲国防立场、明说薪资低于市场且常年出差），吸引三类被主流硅谷低估的人：有使命感的准创始人、退伍军人、想报效国家的技术人。Nabeel 的判断是，今天 OpenAI 与 Anthropic 用「超级智能是人类最重要议题」在做同一件事。

**Auftragstaktik（任务式指挥）。** Barry McCardel 用德军这个概念描述 Palantir 的前线治理：领导层只定高层目标，前线团队自己决定其余一切；FDE 做出的方案在内部达尔文式竞争。代价是组织混乱、重复劳动，以及他原话里的「burnt-out husks of FDEs」（被烧成空壳的 FDE）。他给出的三个前提条件是：客户必须是财富 500 强或大型政府机构、创始人要有承认自己不知道该做什么产品的认知谦卑、平台架构支持扩展——缺一不可，所以这个模式「极其稀有，极难做成」。

入职书单也是设计的一部分：Keith Johnstone 的《Impro》（即兴戏剧）、《The Looming Tower》、《Interviewing Users》、《Getting Things Done》、Dalio 的《Principles》早期 PDF 版。给工程师发一本即兴戏剧的书，是因为《Impro》把人际互动拆解成「高位／低位状态」行为，而 FDE 一半的工作是在客户组织里读房间、建信任、做政治导航。

## 九、几条需要注意的口径

1. **「Palantir 只是穿西装的咨询公司」在 2016 年成立，在 2024 年之后不成立。** 反驳证据是毛利率（82%+ vs Accenture 32%）、公开产品 demo、以及可以自助注册的 AIP 免费层。但反过来，用 Palantir 的毛利率去论证「所有 FDE 公司毛利都高」是错的——差别在有没有沉淀层。
2. **Palantir 没有在收缩 FDE。** 2026-08-30 直接抓取 Palantir 的公开职位接口（`api.lever.co/v0/postings/palantir`）：全部在招 307 个，标题含「Forward Deployed」的 74 个，占 24%；按 team 分，Delta 61 个，仅次于 Dev 的 75 个。而 FDE 在存量员工中的占比据第三方估算约 12%（Tomasz Tunguz，2026-07-07）。**在招占比高于存量占比，方向是加码而不是收缩。**
3. **Palantir 的方向是加杠杆而非加人。** 人头一年 +12.5%（SEC 数据），而 2026 Q1 营收同比 +85%。用 IBM Consulting 负责人 Mohamad Ali 2026 年 5 月发布 Forward Deployed Units 时的话说，就是「六人 pod 干三十人团队的活」。
4. **AIP Bootcamp 的商业转化数字是二手的。** 660 场／87 个百万美元订单这组数据来自媒体对财报会的转述，本页已标注，引用时请回 Palantir 投资者关系页核对。

## 延伸阅读

- 本库：[spread-2023-2026.md](spread-2023-2026.md)——这套制度 2023 年之后怎么扩散到前沿实验室和创业公司
- 本库：[fde-as-a-service.md](fde-as-a-service.md)——Palantir 校友与非校友怎么把交付本身做成生意
- 本库：[debates-and-critiques.md](debates-and-critiques.md)——「换皮咨询」等质疑的正反证据
- 本库：[timeline.md](timeline.md)——2003–2026 完整年表
- 本库：[../00-start/glossary.md](../00-start/glossary.md)——Delta、Echo、Ontology、AIP 等术语定义
- 库外：[Reflections on Palantir](https://nabeelqu.co/reflections-on-palantir/)（Nabeel Qureshi，2024）——八年 FDE 的一手复盘，读 FDE 只读一篇就读这篇
- 库外：[Understanding Forward Deployed Engineering](https://www.barry.ooo/posts/fde-culture)（Barry McCardel）——最有分量的泼冷水视角，讲清楚了这个模式的真实代价
- 库外：[Dev versus Delta](https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-3e2d20b2c700)（Palantir 官方，2019）——官方对自家工程组织的系统自述

## 来源

1. Britannica Money，《Palantir Technologies Inc.》公司词条（成立年份、创始人、In-Q-Tel、Gotham 2008、Foundry 2015）。https://www.britannica.com/money/Palantir-Technologies-Inc
2. Palantir，AIP 产品页（AIP 定位）。https://www.palantir.com/platforms/aip/
3. Nabeel S. Qureshi，《Reflections on Palantir》，2024 年秋（公司规模、FDE/PD 分工、Magritte/Contour/Workshop、Airbus、毛利率对比、YC 创始人对比、无头衔制、蝙蝠信号、入职书单）。https://nabeelqu.co/reflections-on-palantir/
4. Lenny's Podcast，《How Palantir built the ultimate founder factory》，嘉宾 Nabeel Qureshi，2025 年（PM 创业比例、25 人 cohort、Gotham/Foundry 双线、FDSE 与 DS 招聘差异、Shyam Sankar 的三个月规定、Airbus 目标表述、迭代节奏）。https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi
5. Bruno Pontes Soares Rocha，《Dev versus Delta: Demystifying Engineering Roles at Palantir》，Palantir 官方博客，2019-04-08（Dev/Delta 定义、Delta 命名来自北约字母表、代码回流协作协议）。https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-3e2d20b2c700
6. Palantir 官方博客，《A Day in the Life of a Palantir Forward Deployed Software Engineer》，2020-11-02（FDSE 内部叫 Delta、一个客户多种能力、工程纪律、前线反哺）。https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1
7. Palantir 官方博客，《A Day in the Life of a Palantir Deployment Strategist》，2022-03-08（DS 内部代号 Echo、Echo+Delta 配对、三份日程表、4–12 周 pilot 时长）。https://blog.palantir.com/a-day-in-the-life-of-a-palantir-deployment-strategist-951cb59a5a96
8. Palantir 官方博客，《Deploying Full Spectrum AI in Days: How AIP Bootcamps Work》，2023-10-12（一到五天承诺、六条原则、十一类用例）。https://blog.palantir.com/deploying-full-spectrum-ai-in-days-how-aip-bootcamps-work-21829ec8d560
9. Oluwadamilola Oshungboye，《Why OpenAI and Anthropic are hiring forward deployed engineer teams》，The New Stack，2026-05-28（2016 年前 Delta 多于核心产品工程师）。https://thenewstack.io/forward-deployed-engineers-ai/
10. Barry McCardel，《Understanding Forward Deployed Engineering》，2024-11 首发、2026 年更新（交付当 R&D、Auftragstaktik、三个前提条件、burnt-out husks、"just sparkling Sales Engineering"）。https://www.barry.ooo/posts/fde-culture
11. 美国 SEC，Palantir 财务申报 XBRL 接口（毛利率、员工数），CIK 0001321655。https://data.sec.gov/api/xbrl/companyfacts/CIK0001321655.json
12. 美国 SEC，Accenture 财务申报 XBRL 接口（毛利率），CIK 0001467373。https://data.sec.gov/api/xbrl/companyfacts/CIK0001467373.json
13. Palantir GSA 授标价目表，合同号 GS-35F-0086U，current through Mod PO-0047，2013-12-04（Implementation Ninja 时薪、培训 SKU 单价）。https://info.publicintelligence.net/GSA-PalantirPriceList.pdf
14. Palantir，AIP Bootcamp 官网页（确认现价不公开）。https://www.palantir.com/platforms/aip/bootcamp/
15. Yahoo Finance，《9 startups from Palantir alumni you need to know》（校友创业名单）。https://finance.yahoo.com/news/9-startups-palantir-alumni-know-110000540.html
16. Wikipedia，Anduril Industries 词条（创始团队与前 Palantir 背景）。https://en.wikipedia.org/wiki/Anduril_Industries
17. Wikipedia，Joe Lonsdale 词条（Addepar、OpenGov、8VC）。https://en.wikipedia.org/wiki/Joe_Lonsdale
18. IBM Newsroom，Forward Deployed Units 发布稿，2026-05-14（「六人 pod 干三十人团队的活」）。https://newsroom.ibm.com
19. 猎聘，亚信科技「FDE Echo（前沿部署策略师）」系列岗位 JD，2026-07-29／30 发布，2026-08-30 抓取（JD 原文提到内部 Delta 工程师团队）。https://www.liepin.com/a/78427229.shtml
