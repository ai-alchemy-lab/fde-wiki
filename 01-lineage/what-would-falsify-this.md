---
title: 可证伪清单：要看到什么，才算哪一方输了
updated: 2026-09-06
---

# 可证伪清单：要看到什么，才算哪一方输了

> 给读完 [八场辩论](debates-and-critiques.md) 之后仍然拿不定主意的人。这一页不加入辩论，只做一件事：把两边的核心命题各自翻译成「如果看到 X，这一方就输了」的可观测信号，并给出去哪里看、多久看一次、以及截至 2026 年 9 月的实际读数。**这是本库设计的一件判断工具，不是任何一方的主张**；每条信号选什么、阈值定在哪，都是本库的设定，可以被反对，也欢迎被替换。

## 小目录

- [一、为什么要有这一页](#一为什么要有这一页)
- [二、两个命题的精确表述](#二两个命题的精确表述)
- [三、会推翻「FDE 是产业」的信号（A 组）](#三会推翻fde-是产业的信号a-组)
- [四、会推翻「FDE 是换皮咨询／过渡角色」的信号（B 组）](#四会推翻fde-是换皮咨询过渡角色的信号b-组)
- [五、中国侧的三条特有信号](#五中国侧的三条特有信号)
- [六、不算证据的七种东西](#六不算证据的七种东西)
- [七、怎么记分](#七怎么记分)
- [八、接到月度巡检](#八接到月度巡检)

## 一、为什么要有这一页

关于 FDE 的公开讨论有一个反复出现的毛病：两边都在用「趋势」和「金句」说话，谁也没有事先说清楚**什么样的事实会让自己认输**。结果是无论后面发生什么，双方都能宣称自己被验证了——2026 年 8 月 Palantir 财报把 FDE 当壁垒讲，正方说「你看」；同月 Reddit 上「FDE roles seem like a scam?」的帖子拿到 275 赞，反方也说「你看」。

一个不能被证伪的判断，用来做职业决策和采购决策都是危险的。所以这一页把顺序倒过来：**先写死判据，再等事实**。

它的用法有三种：

1. **对自己**：如果你正在考虑转 FDE，从两组里各挑三条自己最看重的，写进日历，半年后回来看有没有触发。
2. **对雇主与供应商**：面试或选型时，问对方「你觉得什么事情发生了，说明这条路走不通」。答不上来的，说明对方也没想过。
3. **对这个 Wiki 自己**：本库在 [01 脉络首页](README.md) 里写了五条结论，其中「2026 年 5 至 7 月是分水岭」这类判断也需要被检验。这一页同时是本库的自纠错装置。

```mermaid
flowchart TD
    A["两个互相冲突的命题"] --> B["翻译成可观测信号"]
    B --> C["写死：去哪里看 / 多久看一次 / 触发阈值"]
    C --> D["每月巡检时填「截至」列"]
    D --> E{"某一组连续触发?"}
    E -->|"是"| F["改写 01-lineage 的结论段<br/>并在 09-now 记一条"]
    E -->|"否"| G["只更新读数，不改结论"]
    F --> H["下一轮观测"]
    G --> H
```

## 二、两个命题的精确表述

辩论里最常见的浪费，是把对方的命题说小了再打。这里先把两个命题写成不含情绪、可以被检验的版本。

**命题 A（「FDE 是产业，不是泡沫」）**：Forward Deployed Engineer 所指的这套交付制度——工程师进客户现场、对系统上线后的运行结果负责、并把前线产出回流成产品——在 2026 年之后会作为一个**有独立资产负债表、有独立职级序列、有独立定价方式**的品类持续存在，而不是一次随融资周期起落的名词热潮。

**命题 B（「FDE 是换皮咨询／过渡角色」）**：市场上绝大多数挂 FDE 名字的岗位，在考核口径、汇报线、交付物和计价方式上与既有的 Solutions Engineer、专业服务、实施顾问没有实质差别；这个名词的溢价来自供需缺口和一轮叙事，随着产品成熟或供给补齐，它会退回原有的岗位序列。

**两个命题不是严格互斥的。** 完全可能同时成立：少数原型公司把它做成了产业，而市场上多数岗位确实是换皮。[八场辩论](debates-and-critiques.md) 里给出的诚实结论就是这个——反方在描述市场的中位数，正方在描述这个模式的原型。所以下面两组信号也不是零和：**A 组全部沉默、B 组多条触发，才是「反方赢了」；反过来同理。**

## 三、会推翻「FDE 是产业」的信号（A 组）

「现状」一列的读数截至 **2026 年 9 月 6 日**，来源见页末。

| # | 会推翻它的信号（触发阈值） | 去哪里看 | 多久看一次 | 截至 2026-09 的现状 |
|---|---|---|---|---|
| **A1** | 2026 年成立的四家大型交付实体中，**两家以上**在两年内（到 2028-07）被并回母公司、解散、或停止承接新客户 | OpenAI newsroom、Anthropic news、AWS About Amazon、Microsoft newsroom；Business Wire；亚马逊与微软的 10-Q/10-K；各实体自己的招聘页是否还在挂岗 | 每季度 + 财报季 | **未触发，且反向。** OpenAI Deployment Company（2026-05-11，初始资本超 40 亿美元）收购 Tomoro（约 150 名 FDE）；Ode with Anthropic（2026-07-15 定名，15 亿美元）已完成两笔收购（Fractional AI 2026-05-20、Casper Studios 2026-08-20）；AWS FDE（2026-06-30，10 亿美元）；Databricks 2026-06-11 把 Professional Services 整体并入 FDE 组织。四条线全在扩张 |
| **A2** | Plank 的 FDE 岗位普查**连续三次**发布出现在招岗位数下滑 | [joinplank.com/fde-job-market](https://joinplank.com/fde-job-market)（数据以 CC BY 4.0 开放） | 每次发布（目前不定期） | **无法判定，样本只有两点，且都在涨。** 2026-07-04 一版披露薪资岗位 398 个；2026-09-04 一版 982 个在招岗位、462 家公司。⚠️ Plank 自己卖 FDE 派驻订阅，是利益相关方，普查方法未经第三方审计，做趋势判断时必须与 Indeed 指数和公司招聘接口交叉 |
| **A3** | Palantir 财报电话会**连续两个季度**不再主动提 forward deployed / FDE | [investors.palantir.com](https://investors.palantir.com) 的季度业绩材料；电话会实录（Motley Fool / Seeking Alpha），全文搜 "forward deployed" 与 "FDE" | 每季度 | **未触发，且反向。** 2026-08-03 的 2026 财年 Q2 电话会上，管理层把 FDE 当竞争壁垒讲，原话包括 *"Only Palantir has FDEs. Everyone else has sparkling sales engineers."* |
| **A4** | 招聘头衔退潮：主要公司交付类岗位中 FDE 家族抬头的占比，**连续两个季度**下降且被 Solutions Engineer / Professional Services 抬头取代 | Palantir（Lever）、OpenAI（Ashby）、Anthropic（Greenhouse）、Databricks（Greenhouse）、Cohere、Decagon、Sierra 的公开招聘接口 | 每月（[update-protocol](../09-now/update-protocol.md) 第二节已有这条查询） | **未触发。** 2026-09-06 读数：Palantir 310 个开放岗位中 Forward Deployed / Deployment Strategist 家族约 110 个（约 35%）。2026-08-30 另一次读数为 307 个岗位中标题含 Forward Deployed 的 74 个（24%），高于该抬头在其存量员工中的第三方估算占比（约 12%）。⚠️ **两次读数口径不同**（一次是「标题含 Forward Deployed」，一次是「含 Deployment Strategist 的家族」），不能相减当成一周内的下滑——这本身就是本页最容易自己骗自己的地方 |
| **A5** | 薪酬溢价消失：FDE 抬头与同公司 Solutions Engineer / 实施顾问的公开薪资带**重合** | 公司官方 JD 的薪资段落（一手）> levels.fyi / fde.directory / Plank（聚合） | 每季度 | **未触发。** Anthropic FDE base $280K–$320K，仍高于 Palantir FDSE 的上限 $200K；中国侧 FDE 挂牌价约为传统实施顾问族的 1.5–2.5 倍（方向性判断，非严格同口径）。详见 [薪酬与市场](../03-role/compensation-and-market.md) |
| **A6** | 「把 FDE 自动化掉」的押注拿出**可核对的客户成果**（有甲方具名或有第三方核实的数字），而不只是融资与主张 | June、Xpander 等公司的客户案例页与后续融资公告；TechCrunch / CTech 报道 | 每季度 | **未触发。** 截至 2026-09 只有融资（June $20M pre-seed，2026-08-03；Xpander $7.5M seed，2026-08-17）和主张（Omni 被描述为 "an agentic Forward Deployed Engineer"），没有可核对的交付结果 |
| **A7** | 四家实体之外，**再无新的大型组织**建立独立的交付建制，且已有建制不再新设职级 | 各公司招聘页的部门树与职级；IBM、ServiceNow、Salesforce、Accenture 的官方发布 | 每季度 | **未触发。** 2026 年内新增的组织形态包括 IBM Forward Deployed Units（2026-05-14）、ServiceNow × Accenture 联合项目（2026-05-06）、Salesforce 公开的 1,000 人队伍（2026-03-27）；Databricks 已设 Sr./Staff/Sr. Staff 三级 FDE，Decagon 已设 Director of Agent Deployment Engineering |

**A 组当前的合计判定：0 条触发。** 需要说清楚的是，这不等于命题 A 已被证实——它只说明**目前还没有出现推翻它的公开事实**。A 组里最容易先动的是 A2 和 A4，因为它们的观测频率最高、噪声也最大；最有分量的是 A1 和 A3，因为它们成本高、不可逆、且由当事方自己披露。

## 四、会推翻「FDE 是换皮咨询／过渡角色」的信号（B 组）

| # | 会推翻它的信号（触发阈值） | 去哪里看 | 多久看一次 | 截至 2026-09 的现状 |
|---|---|---|---|---|
| **B1** | 出现**按可结算结果单位计价的公开 AI 交付合同**——不是客服场景的 per-resolution，而是交付本身；且「一个结果」的定义可以被第三方读到 | 厂商官网定价页；政府采购强制公开的价目表（英国 G-Cloud、美国 GSA、中国政府采购网）；上市公司的重大合同披露 | 每季度 | **未触发。** 按结果计价目前只在客服一个场景落地：Intercom Fin $0.99/outcome、Salesforce Agentforce $2/conversation、Zendesk 模式确认但单价未公开。交付侧：AWS 说 "not billable hours" 却给不出替代口径；Distyl 说 outcome-based 但不公开结果单位的定义；Microsoft / OpenAI / Anthropic 未表态。**反向证据**：Databricks 的 FDE JD 明写岗位是 billable（可计费），这正是咨询口径。⚠️ 广泛流传的 Sierra「$1–$2.50/resolution」是第三方讹传，官网从无此数字。完整对照见 [交付即生意](fde-as-a-service.md) 第九节 |
| **B2** | 前线产出回流成产品，出现**第三方可核实的记录**：产品发布说明点名某次交付、开源仓库的提交可追到交付团队、或财报把交付投入记进 R&D 并对应到具体产品功能 | 各公司 changelog 与 release notes；GitHub 提交记录；10-K/10-Q 的成本科目与 MD&A | 每季度 | **未触发，但这是两方都缺证据的地方。** 现有材料最接近的是 OpenAI 从 Klarna / T-Mobile 现场长出产品、Anthropic 客户案例集——两条都是公司自述（本库证据等级 B）。财务侧的间接证据是 Palantir FY2025 毛利率 82.37% 对 Accenture 31.91%（SEC XBRL 计算，A 级），但它证明的是成本记在哪一栏，不是「某个功能来自某次交付」。**本库未找到一条点名到功能的第三方可核实记录** |
| **B3** | 甲方内部 FDE 出现**跨公司可迁移的能力认证**。可迁移要同时满足三条：考判断不考操作、公开 exam blueprint 或评分权重、被发证方之外的雇主承认（写进 JD 的硬性要求，不是加分项） | 认证机构官网的考试大纲页；招聘 JD 全文搜证书名称 | 每季度 | **未触发。** 认证供给已经很密（GSDC Certified FDE、ADaSci CFDE/CFDAS、AI Makerspace The AI FDE Certification、腾讯云 FDE 认证、工信部人才交流中心测评证书、武汉东湖高新区分级认证等），但：GSDC 无任何前置要求且营销口径无第三方佐证；ADaSci 未公开 exam blueprint，认证页与课程页的模块描述互不一致；腾讯云认证的官方页本库未核对【待核实】；工信部人才交流中心证书的效力存在公开争议。**反向证据**：Tesla 的 FDE 岗 JD 原文写 `5+ years writing and shipping production software (not coursework, certs, or tutorials)`。清单见 [课程与认证](../08-career/courses-and-certifications.md) |
| **B4** | 出现由**多方（非单一厂商）背书、且被采购文件引用**的 FDE 能力标准或成熟度模型 | 标准化组织与行业协会的公告；招标文件与采购需求书 | 每季度 | **未触发。** 目前公开可查的最早动作是 2026-08-22《企业级前线部署工程（FDE）能力成熟度模型》首次研讨会（华微软件参与），只到研讨会阶段，未见发布稿，也未见被任何采购文件引用 |
| **B5** | 存量 FDE 的**去向数据**公开：出现公司层面的职级序列 + 可查的转出路径（有多少人转产品、转工程、转管理），且不是单个案例 | 公司招聘页的职级序列；公司自己发布的人才流动数据；面试时按 Reddit 那条判据直接问 | 每半年 | **部分触发。** 职级序列已经出现（Databricks 三级 FDE、Decagon 的 Director 建制、Sierra 的 Agent Engineering + Agent Strategist 双部门、Cohere 的 FDE 抬头占其相关岗位 13/17）。但**转出路径的数据仍然没有**——从业者社区那条担忧（「一年好解释，三四年之后简历会开始像 customer implementation」）目前既没被证实也没被证伪 |
| **B6** | 靠贴身交付赚钱的公司，把毛利率**长期**维持在软件区间（连续四个季度 70% 以上），而不是咨询区间 | SEC XBRL 接口（美股）；港股与 A 股定期报告 | 每季度 | **部分触发。** Palantir FY2025 毛利率 82.37%，Accenture FY2025 31.91%（均由 SEC XBRL 数据计算，2026-08-30），两家都在派人驻场。但这条只对 Palantir 一家成立；Databricks 明写 billable，属于另一种模式。**样本不足以推广到品类** |
| **B7** | 独立交付公司能**长期独立生存**：一批 2022–2024 年成立的精品交付商在四年后仍未被收编，且营收持续增长 | 各公司融资与并购公告；Crunchbase；官网收购横幅 | 每半年 | **未触发，且反向偏强。** Fractional AI 成立约 17 个月被收购；Casper Studios 十来人被收编；欧洲 13 家独立 AI 交付公司中 6 家在 22 个月内被买走。反面样本是 Distyl（2025-09 B 轮 1.75 亿美元、估值 18 亿美元，仍独立）、Tribe AI、Fourth Age、Edra。**Palantir 校友创办的几家一家没卖，被收编的四家里只有一家（且未核实）是 Palantir 出身** |

**B 组当前的合计判定：7 条中 0 条完全触发，2 条部分触发（B5、B6）。**

B 组比 A 组难触发，原因值得写明：**A 组的信号大多是公开数字的方向（岗位数、毛利率、薪资带），B 组的信号大多需要「口径的公开」（结果单位怎么定义、认证考什么、人去了哪里），而口径恰恰是各方最不愿意公开的部分。** 这构成一个结构性的不对称——**沉默对反方有利**。读这一页时要把这层不对称算进去，不要把「B 组没触发」直接读成「反方赢了」。

## 五、中国侧的三条特有信号

中国脉络的驱动力与海外不同（政策先于自媒体，培训先于岗位），观测通道也不同，因此单列三条。背景见 [中国脉络](china-lineage.md)。

| # | 信号 | 去哪里看 | 多久看一次 | 截至 2026-09 的现状 |
|---|---|---|---|---|
| **CN1** | **政策退场**：省市级产业政策文件在一个完整年度内不再点名 FDE / 前沿部署工程师 | 各省市政府官网的政策发布栏；搜狗微信搜「FDE 政策」「前沿部署工程师 人才培养」 | 每月 | **未触发。** 上海《支持先进制造业转型升级三年行动方案（2026—2028 年）》（2026-01-09 印发）提出培育 FDE 队伍（该句逐字表述本库未核对原文【待核实】）；北京《关于加快智能体引领发展的若干措施》（京发改〔2026〕1185 号，2026-07-21 印发）含 FDE 的表述已在市政府官网全文逐字核对；武汉东湖高新区 2026-08-28 宣布 3 年培育超 1,000 名 |
| **CN2** | **证书效力被官方澄清或否定**：主管部门公开说明某类 FDE 证书不属于职业资格，或叫停相关收费培训 | 人社部与工信部官网；地方人社局公告；「山寨证书」专项治理通报 | 每季度 | **未触发，但已有公开争议。** 工信部人才交流中心测评证书的效力已有公开质疑（有文章指该中心经中央编办批复的职能属人才服务类）；中文侧最早的反培训声音出现在 2026-08-17（公众号文章标题即为《参加了几个 FDE 培训，啥也没学到》）。⚠️ 这条要小心：**培训班停办不等于证书被否定**，见下一节第 5 条 |
| **CN3** | **岗位名回退**：甲方内部岗从「FDE / 前沿部署工程师」改回「AI 应用工程师」「数字化顾问」，且薪资带同步回落到实施顾问区间 | 猎聘 / 51job / 智联 / 职友集的岗位名与薪资；BOSS 直聘（注意 2026 年起对未登录用户全站隐藏薪资） | 每季度 | **未触发。** 2026-08-30 读数：「内部 FDE」已是一个独立的可检索岗位品类（上海「AI 赋能内部 FDE 负责人」45–75K/月·16 薪；郑州「FDE 内部 AI 前沿部署工程师」10–15K/月·18 薪）。⚠️ 中文关键词统计被手机 ODM 测试岗（6–22K/月）严重污染，做趋势时必须先剔除 |

## 六、不算证据的七种东西

这一节和上面两张表同等重要。以下七类材料在公开讨论里被当成证据，但按本页的标准都不构成对任一命题的证伪。

1. **单月或单周的岗位数波动。** 招聘接口的读数按周变化，不同平台口径完全不同（Indeed、猎聘、职友集三家的绝对值不可加总）。至少要三个连续观测点、同一口径、同一通道，才谈得上趋势。
2. **社交媒体上唱衰帖的传播量。** Morning Brew 联合创始人 Alex Lieberman 2026-06-30 的「The forward deployed engineer role is at peak zeitgeist right now」是一个判断，不是一次观测；Reddit 高赞评论反映的是社区情绪，不是就业数据。传播量只能用来判断**注意力**在哪，不能判断**岗位**在哪。
3. **「95% 的企业 AI 试点没赚到钱」这类统计。** MIT NANDA 那份报告的原文口径是「没有可衡量的损益影响」，不是「项目失败」；样本为 300 多个公开案例、52 次访谈、153 份高管问卷，方法论已受公开质疑。它可以说明「企业 AI 落地难」，不能证伪任何一个关于岗位形态的命题。
4. **某一家公司的裁员。** 服务业务的裁员可能来自客户结构、股东变化或并购整合。Scale AI 三周内失去半数大客户的直接原因是股东名单变了，与 FDE 这个岗位形态无关。
5. **培训班停办、课程下架。** 培训产品的生命周期本来就通常不超过一年（这条写在 [update-protocol](../09-now/update-protocol.md) 的年度复核里）。培训退潮只证明培训是周期生意，不证明岗位消失。
6. **关于这个词是否清晰的争论。** Sierra 的 Natalie Meurer 说 "it doesn't exist... it sort of means nothing at this point"，但她同一场演讲的结论是把这个词扩大到所有工程门类。**这是一个关于概念清晰度的判断，不是一个关于就业市场的判断**，两者不能互相代入。
7. **单个案例，无论多惊人。** 一家公司把 FDE 撤掉不证伪 A，一份按结果计价的合同不证伪 B。本页所有阈值都要求「连续」或「多家」，就是为了挡住单点。

## 七、怎么记分

本页刻意**不给权重**——给权重就等于替读者选边。取而代之的是三条粗糙但可操作的判定规则：

1. **单条触发不改结论。** 任何一条信号单独触发，只记录，不改写本库任何一页的判断。
2. **同一组内三条以上、通过互相独立的通道触发，且持续两个观测周期**，才构成对该组所对应命题的实质挑战。「独立通道」指来源方不同：公司自己披露、政府强制公开、第三方普查算三个通道，三篇互相转述的媒体报道算一个。
3. **两组同时触发是可能的，而且不矛盾。** 它对应的现实是：这个模式在原型公司里成立，在中位数公司里不成立。真到那一步，该改的不是站队，是把结论写得更分层。

一条给个人用的简化版：**如果你只跟三条，跟 A3（Palantir 电话会还提不提）、A4（招聘抬头占比）、B1（有没有出现可结算的结果单位）。** 前两条最早反映公司内部的真实判断，第三条决定这个品类有没有独立的定价权——按 [交付即生意](fde-as-a-service.md) 第九节的说法，谁先定义出「一个可结算的 AI 交付结果单位」，谁就拿到这个品类的定价权。

## 八、接到月度巡检

这一页不是一次性内容，它靠 [09-now 的更新规程](../09-now/update-protocol.md) 活着。约定如下：

| 频率 | 做什么 | 完成标准 |
|---|---|---|
| **每月第一周**（跟 09-now 三页一起做） | 更新 A4、CN1 两行的「现状」列（这两条的观测频率是每月） | 读数带抓取日期；口径与上月一致，口径变了要写明 |
| **每季度** | 更新其余各行；做一次「是否触发」的判定 | 每条写明触发 / 未触发 / 部分触发 / 无法判定，四选一 |
| **每季度（同一轮）** | 检查本页的【待核实】项能否消掉 | 目前有两条：上海 2026-01-09 文件中 FDE 那一句的逐字表述、腾讯云 FDE 认证官方页 |
| **每年 1 月** | 复核阈值本身是否还合理 | 阈值改了要在本页写明改动理由与日期，不静默修改 |

可以直接追加到 update-protocol 第六节月度提示词里的一段：

```
额外任务：更新 01-lineage/what-would-falsify-this.md

- 只改 A4（招聘抬头占比）与 CN1（政策是否仍点名 FDE）两行的「现状」列，
  其余行留给季度更新。
- A4 的读数必须写清口径：是「标题含 Forward Deployed」还是
  「Forward Deployed + Deployment Strategist 家族」。两个口径的数不能相减。
- 如果本月有任何一条信号达到了它自己写明的触发阈值，
  不要直接改写正文结论，只在该行末尾追加一行
  「⚠️ {{YYYY-MM}} 触发，待季度判定」，并在收工报告里单列。
- 本页的作用是判断工具，不是立场表达。更新时不要新增评价性措辞。
```

## 延伸阅读

- 本库：[debates-and-critiques.md](debates-and-critiques.md) —— 本页两个命题的完整论证与双方证据，以及判断单个岗位真假的十条清单
- 本库：[fde-as-a-service.md](fde-as-a-service.md) —— B1、B6、B7 三条信号的完整背景：毛利结构、定价现状、精品店的结局
- 本库：[../09-now/2026-timeline.md](../09-now/2026-timeline.md) —— A 组「现状」列里几乎所有事件的日期与来源
- 本库：[../09-now/update-protocol.md](../09-now/update-protocol.md) —— 这一页靠什么机制不过期
- 本库：[../03-role/compensation-and-market.md](../03-role/compensation-and-market.md) —— A5、CN3 两条信号的薪酬基准
- 本库：[../08-career/courses-and-certifications.md](../08-career/courses-and-certifications.md) —— B3 的认证全清单与各家的口径缺陷
- 本库：[../07-cases/how-to-read-a-vendor-case.md](../07-cases/how-to-read-a-vendor-case.md) —— 同一种思路用在单份案例上：先问口径，再信数字
- 库外：[Plank FDE Job Market](https://joinplank.com/fde-job-market) —— A2 的唯一数据源，数据以 CC BY 4.0 开放，但发布方是利益相关方

## 来源

按正文引用顺序，同一来源仅列一次。

1. Reddit r/cscareerquestions，《"Forward Deployed Engineer" roles seem like a scam?》（275 赞 / 110 评论，最高赞回复 509 赞），2026-08-25 发帖，2026-08-30 读数。https://www.reddit.com/r/cscareerquestions/
2. OpenAI，《OpenAI launches the Deployment Company》，2026-05-11（初始资本超 40 亿美元、收购 Tomoro 约 150 名 FDE）。https://openai.com/index/openai-launches-the-deployment-company/
3. Business Wire，《Anthropic, Blackstone, and Hellman & Friedman Introduce Ode with Anthropic》，2026-07-15（15 亿美元规模、定名）。https://www.businesswire.com/news/home/20260715205134/en/Anthropic-Blackstone-and-Hellman-Friedman-Introduce-Ode-with-Anthropic-an-Enterprise-AI-Services-Firm
4. Fractional AI 官方新闻稿，被 Ode with Anthropic 收购，2026-05-20。https://www.fractional.ai/press-releases/the-ai-native-enterprise-services-firm-announces-acquisition-of-fractional-ai
5. AWS / About Amazon，《AWS is investing $1 billion in forward deployed AI engineers》，2026-06-30。https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers
6. Databricks 官方博客，《Forward Deployed Engineering: Delivering Business Outcomes with AI》，2026-06-11（专业服务并入 FDE 组织；JD 明写 billable；Sr./Staff/Sr. Staff 三级）。https://www.databricks.com/blog/forward-deployed-engineering-delivering-business-outcomes-ai
7. Plank，《FDE Job Market》普查，2026-09-04（982 个在招岗位、462 家公司）与《State of FDE 2026》（2026-07-04，398 条披露薪资岗位）。https://joinplank.com/fde-job-market ；https://joinplank.com/state-of-fde
8. Palantir 2026 财年第二季度财报电话会实录（Motley Fool），2026-08-03（"Only Palantir has FDEs. Everyone else has sparkling sales engineers."）。https://www.fool.com/earnings/call-transcripts/2026/08/10/palantir-pltr-q2-2026-earnings-call-transcript/
9. Palantir 公开职位接口读数：2026-08-30（307 个岗位中 74 个标题含 Forward Deployed）与 2026-09-06（310 个岗位中 Forward Deployed / Deployment Strategist 家族约 110 个）。https://api.lever.co/v0/postings/palantir
10. Tomasz Tunguz，关于 FDE 在 Palantir 存量员工中占比约 12% 的估算，2026-07-07。https://tomtunguz.com
11. Anthropic 公开招聘接口（Greenhouse），Forward Deployed Engineer 的 "Annual Salary" 字段，读取日期 2026-09-06。https://job-boards.greenhouse.io/anthropic
12. TechCrunch，《A Marc Benioff-backed startup thinks AI can solve the AI deployment problem》（June，$20M pre-seed），2026-08-03。https://techcrunch.com/2026/08/03/a-marc-benioff-backed-startup-thinks-ai-can-solve-the-ai-deployment-problem/
13. CTech，Xpander $7.5M seed 与 Omni（"an agentic Forward Deployed Engineer"）报道，2026-08-17。https://www.calcalistech.com/ctechnews/article/rjep4kgvme
14. IBM Newsroom，Forward Deployed Units 发布稿，2026-05-14。https://newsroom.ibm.com
15. Accenture Newsroom，ServiceNow 与 Accenture 联合发布 Forward Deployed Engineering 项目，2026-05-06。https://newsroom.accenture.com/news/2026/servicenow-and-accenture-launch-forward-deployed-engineering-program-to-scale-agentic-ai-across-the-enterprise
16. Salesforce 官方博客，《Forward Deployed Engineer》，2026-03-27（1,000 人队伍承诺）。https://www.salesforce.com/ap/blog/forward-deployed-engineer/
17. Intercom Fin、Salesforce Agentforce、Zendesk 官网定价页（per outcome $0.99、per conversation $2、per automated resolution 单价未公开），读取于 2026 年 8–9 月。
18. Cheeky Pint 播客，Bret Taylor（Sierra）访谈转录，2026-03-10（结果计价的合同结构）。https://cheekypint.substack.com/p/bret-taylor-of-sierra-on-ai-agents
19. 美国 SEC，Palantir（CIK 0001321655）与 Accenture（CIK 0001467373）财务申报 XBRL 接口，FY2025 毛利率由该数据计算，2026-08-30。https://data.sec.gov
20. Bruno Pontes Soares Rocha，《Dev versus Delta: Demystifying Engineering Roles at Palantir》，Palantir 官方博客，2019-04-08（代码回流的协作协议）。https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87
21. GSDC《Certified Forward Deployed Engineer》考试参数页。https://www.gsdcouncil.org/certified-forward-deployed-engineer
22. ADaSci《Certified Forward Deployed Engineer (CFDE)》认证页与课程页。https://adasci.org/certifications/certified-forward-deployed-engineer-cfde
23. Tesla Forward Deployed Engineer 岗位 JD 原文（`not coursework, certs, or tutorials`），读取于 2026 年 8–9 月。
24. 公众号「华微软件」转载《华微软件参与〈企业级前线部署工程（FDE）能力成熟度模型〉首次研讨会》，2026-08-22（按标题 + 公众号名检索）。
25. 北京市人民政府官网，《北京市关于加快智能体引领发展的若干措施》（京发改〔2026〕1185 号），2026-07-21 印发，FDE 相关表述已于 2026-09-06 逐字核对。https://www.beijing.gov.cn/zhengce/zhengcefagui/202607/t20260723_4781085.html
26. 上海《支持先进制造业转型升级三年行动方案（2026—2028 年）》，2026-01-09 印发。**文件与日期有多渠道印证，FDE 那一句的逐字表述本库未打开政策原文核对 →【待核实】**
27. 中国光谷等，武汉东湖高新区「FDE + 智能体」培训工程发布，2026-08-28（3 年培育超 1,000 名）。
28. 职友集、猎聘、51job、智联招聘公开岗位页读数（「内部 FDE」岗位品类与薪资、手机 ODM 测试岗的命名污染），抓取日期 2026-08-30。https://www.jobui.com/
29. 公众号「数据驱动智能」，《参加了几个 FDE 培训，啥也没学到》，2026-08-17（按标题 + 公众号名检索）。
30. MIT Media Lab NANDA 项目，《The GenAI Divide: State of AI in Business 2025》。⚠️ 本库未取得原始 PDF，口径与方法论限制见 [debates-and-critiques.md](debates-and-critiques.md) 争论二。
31. Natalie Meurer，《The Dirty Secret of Forward Deployed Engineering》，AI Engineer World's Fair，2026-06-30 演讲，视频 2026-07-28 上线。https://www.youtube.com/watch?v=Byv311hdoHE
32. Alex Lieberman 在 X 的判断（"at peak zeitgeist"），2026-06-30。
33. Wikipedia，《Scale AI》（Meta 入股后三周内主要客户流失的时间线）。https://en.wikipedia.org/wiki/Scale_AI
34. Distyl AI B 轮融资通稿（PR Newswire），2025-09（1.75 亿美元、估值 18 亿美元）。https://www.prnewswire.com/news-releases/distyl-ai-raises-175-million-at-1-8-billion-valuation-to-help-global-enterprises-become-ai-native-302564270.html
35. Casper Studios 官网收购横幅（被 Ode with Anthropic 收购），2026-08-20。
