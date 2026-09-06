---
title: 交付即生意：FDE-as-a-Service 与咨询业的吸收
updated: 2026-09-06
---

# 交付即生意：FDE-as-a-Service 与咨询业的吸收

> 给想知道「靠 FDE 本身能不能赚钱、怎么赚」的人：创业者、一人公司、以及需要判断供应商成色的甲方。这一页拆开六种已经跑通（或已退出）的商业形态，并把它们的毛利结构和定价方式放在一张表里比。截至 2026 年 9 月。

## 一、一条光谱，不是一个模式

「把 FDE 当生意做」在 2026 年至少有六种形态，差别不在技术，在**收入结构**和**成本记在哪一栏**：

```mermaid
flowchart LR
    A["平台 + 驻场打包<br/>Distyl / Palantir"] --> B["职级化的交付组织<br/>Tribe AI"]
    B --> C["纯人力精品店<br/>Fourth Age / AE Studio"]
    C --> D["按月订阅派驻<br/>Plank"]
    D --> E["被巨头收编<br/>Fractional / Tomoro / Casper"]
    A --> F["大厂咨询吸收<br/>Accenture / IBM / EY / 麦肯锡"]
```

一条贯穿始终的判据（来自 Palantir 与 Accenture 的财报对比，见第七节）：**交付能不能沉淀成可复用资产，决定了这门生意是 80% 毛利还是 30% 毛利。**

## 二、Distyl AI：唯一拿到独角兽估值的一家

创始人 Arjun Prakash 与 Derek Ho 均为前 Palantir 高管（此条为二手报道，官网 about 页不列创始人姓名与背景）。2022 年成立，旧金山。

| 项目 | 数据 | 来源 |
|---|---|---|
| Series B | **1.75 亿美元，18 亿美元投后估值**，2025-09 | [Fenwick（交易律所，一手）](https://www.fenwick.com/insights/experience/fenwick-represents-distyl-ai-in-175m-series-b-funding-at-1-8b-valuation) |
| 参与方 | Lightspeed Venture Partners、Khosla Ventures、DST Global、Coatue、Dell Technologies Capital；官方通稿未指明领投方（Crunchbase News 写 Khosla 与 Lightspeed 联合领投，与通稿口径不同，以通稿为准） | [PR Newswire 通稿，2025-09-23](https://www.prnewswire.com/news-releases/distyl-ai-raises-175-million-at-1-8-billion-valuation-to-help-global-enterprises-become-ai-native-302564270.html)；[Crunchbase News](https://news.crunchbase.com/ai/distyl-raises-valuation-175m-seriesb/) |
| 累计融资 | 约 2.02 亿美元 | 二手汇总 |
| 合同结构 | outcome-based，多年期，单合同「tens of millions of dollars over several years」 | [Channel Dive](https://www.channeldive.com/news/billion-dollar-ai-startup-distyl-ai-openai-azure-anthropic/802806/) |
| 交付周期 | 三个月内上生产 | 二手 |

**它的差异化不在技术，在顺序和责任归属。** CEO Arjun Prakash 的原话：

> "We offer our services [and] we tie the services to the outcomes of the clients. We find that to be a helpful model in contrast to the time-and-materials model that is more traditional."
> "You need to forward deploy it at the clients to own the outcome with them."
> "Without the subject matter experts, there's no chance we're able to go into production."

产品结构是三层，正好是「服务长出产品」的活教材：**Distillery 平台**（把企业的文档、遗留系统、老员工脑子里的 tribal knowledge 转成 context layer）+ **驻场 FDE 团队** + **Distyl Scans**（AI Readiness 诊断与 ROI 排序路线图，低门槛获客入口）。

官网案例页的写法值得单独记：**客户全部匿名，只给行业加规模标签，但成果数字给得极其具体**——F100 电信运营商 2 亿美元以上预计运营支出节省；F20 医疗支付方年省 1,600 万美元、60 万份合同变为可查询；汽车金融放贷方从启动到反欺诈 agent 上线 1 周、贷款发起成本降低 93%（[distyl.ai/case-studies](https://distyl.ai/case-studies)）。这个「匿名客户 + 具名数字」的组合，绕开了保密要求又保住了说服力。

它能拿 18 亿美元估值而不是按咨询公司估值，关键在于它不是纯服务公司：合同是「平台订阅 + 派驻工程师」打包卖。

**公开的风险点**：公司宣称部署项目 100% 进入生产（未披露任何失败 pilot），这个记录在几十个项目时成立，到几百个项目时能否守住是未知数；按结果付费的条款能否扛住客户采购与法务的审查，也还没有公开样本。

## 三、Tribe AI：把 Forward Deployed 做成前缀

2019 年成立，创始人 Jaclyn Rice Nelson（此前花旗投行 → Google → CapitalG）与 Noah Sidman-Gale，**非 Palantir 出身**。办公室在纽约、旧金山、里斯本。

它最值得研究的地方是招聘页：17 个岗位全部公开薪资区间（2026-08-30 抓取），而且构成了一条完整职级序列——

| 岗位 | 薪资区间 |
|---|---|
| Forward Deployed CTO | $300K–$450K |
| Forward Deployed AI Architect | $250K–$350K |
| Forward Deployed AI Engineer / Product Engineer / Infrastructure Engineer / Product Manager | $200K–$300K |
| Forward Deployed Staff Product Designer | $200K–$250K |
| AI Delivery Lead | $175K–$260K |

**「Forward Deployed」在这里不是一个岗位，是一个前缀。** 方法论是 Map / Build / Activate 三段，其中第三段 Activate 明确把「在客户内部培养 champion」写成交付阶段之一：「We redesign how your people and agents work, spread early wins, and create the champions who make it stick.」这是「代培养客户内部能力」在方法论层面的落地。

⚠️ 融资数据薄弱：第三方数据库显示约 325 万美元（2024-07 种子轮），但未找到一手融资公告，且可能与同名公司混淆。**标为未核实。**

## 四、Fourth Age：不融资也能做到 50 人 13 国

对个人和小团队最有对标价值的一家。Managing Partner Zach Romanow 2012–2023 在 Palantir 任职 11 年，创始团队 4 人。

| 项目 | 数据 |
|---|---|
| 团队 | **50 名 FDE，分布在 13 个国家**（2 美洲、8 EMEA、3 APAC），2025 年末创始人自述 |
| 经验密度 | 50 名 FDE 合计 175 年以上经验，即平均每人 **3.5 年 Palantir 软件经验**后才被派往客户 |
| 融资 | **未找到任何公开融资记录**，从原文推断为自筹增长 |
| 客户 | **一个都不公开**，只标注自己是 Palantir 的官方合作伙伴 |
| 费率 | 未公开 |

创始人在 Substack 上给了目前见到的最完整的 FDE 定义：

> "FDEs are laser focused on delivering outcomes against valuable problems, they partner closely with their customers to immerse themselves in the problem space, they are **builders rather than consultants**, they leverage product to maximize and scale results, and for software companies like Palantir they are the primary R&D muscle for ensuring the right product is built."

以及三句直接讲定价原则的话，等于对传统咨询金字塔的正面攻击：

> "we don't need pre-commitments from our customers, require long lead times, or demand to start with the largest possible team size... we expect to demonstrate that we can deliver outstanding value before asking our customer to make commitments to us."
> "we don't expect our customers to foot the bill for their training or pay a premium for a team of FDEs who are more junior than their own internal resources."
> "We view ourselves as building a startup rather than a consulting company."

组织模式也很硬：「Aside from a small but mighty ops team, our FDEs do our recruiting and interviewing, people management, project management, and sales.」

**它证明了这门生意不需要风投也能做到 50 人、13 国的规模。** 需要提醒的是：除创始人自述外，Fourth Age 没有任何外部可核实证据（无融资公告、无客户名单、无招聘板），证据强度低于 Distyl。

## 五、Plank：卖给创业公司的 FDE 派驻

创始人 Privahini Bradoo（此前 BlueOak 联创兼 CEO）与 Anusheel Bhushan（此前 Plato.ai 联创兼 CTO）。**未找到任何融资记录。**

它是唯一把「FDE-as-a-Service」写在首页的公司，也是本页大量市场数据的来源方，所以要单独说明它自己是什么。定价口径写在 FAQ 里，是目前拿到的最清楚的一条 FDE 派驻定价描述：

> "A flat monthly rate per embedded engineer or pod, comparable to marketplace contractors... we will share the current rate card on the first call."

三个信息量很大的细节：按月固定费率而非按小时；主动对标 Upwork/Toptal 这类平台的承包商价格而不是咨询公司的日费；rate card 存在但只在首次通话时给。它的工程师分布在旧金山、巴西、西班牙、波兰的 co-located pod——**销售在美国，交付在成本洼地**，这是它撑住毛利的方式。

差异化定位写得非常清楚：

> "Plank is vendor-neutral and startup-native. Palantir, OpenAI, and Anthropic deploy FDEs into large enterprises, and lab FDEs deploy their employer's stack. Plank FDEs embed with AI startups and scale-ups, and work across OpenAI, Anthropic, and open models, **so your architecture stays yours**."

「vendor-neutral」和「without lab lock-in」是它对抗四大巨头交付实体的唯一武器。它的客户不是财富 500 强，是拿了 A/B 轮融资的 AI 创业公司——这些公司需要立刻交付生产级 AI，但招不到人，也等不起两到四个月的招聘周期。

**它自己办 FDE 训练营**（Plank AI Accelerator），训完组队、整队派出去。培训在这里不是收入来源，是供应链——这是「自建 FDE 培养管线」目前最完整的闭环样本。

⚠️ 证据提示：Plank 的市场规模测算属于厂商自述，需打折看待；但它的招聘岗位计数与薪资中位数是可复核的抓取数据，方法论公开、数据以 CC BY 4.0 开放。

## 六、精品店的结局：被买走

2026 年这一轮，两家前沿实验室的交付实体班底都是买来的：

| 精品店 | 所在地 | 成立 | 被收时规模 | 买方 | 时间 | 金额 |
|---|---|---|---|---|---|---|
| Fractional AI | 旧金山 | 2024 | 约 100 名工程师 | Ode with Anthropic（收购时该合资公司**尚未命名**，7 月才定名） | 2026-05-20 | **未披露** |
| Tomoro | 爱丁堡 / 伦敦 | 2023 | 约 150 名 FDE | OpenAI Deployment Company | 2026-05-11 | **未披露** |
| Casper Studios | 美国 | 约 2022 | 十来人（另有 41 人的二手说法，未核实） | Ode with Anthropic（第二笔） | 2026-08-20 | **未披露** |
| Northslope | 美国 | 未找到 | 「hundreds of engineers」 | OpenAI | 2026 | **未披露** |

**四笔交易价格全部未披露**，目前没有任何公开的估值锚点，只能用被收方人数反推量级。任何声称知道这些交易金额的说法都应存疑。

三条从这张表读出来的东西：

1. **Fractional AI 成立于 2024 年，17 个月后被收购**——目前能查到的最快一条「开精品店 → 被巨头收编」路径。
2. **Casper Studios 只有十来个人也被十亿美元级实体买走。退出不需要先做到 100 人。**
3. **入口不是打广告，是进 PE 的投资组合公司。** Hellman & Friedman 合伙人 Tarim Wasim 的原话：「it was clear from **Fractional AI's success in our portfolio** that they are the right foundation for building a category-defining AI services firm.」Blackstone 全球运营主管 Rodney Zemmel 说的是同一件事：他们花了多年研究 AI 在哪里创造持久价值，答案是「hinges on execution capability」。

还有一条推翻常见假设的横向观察：**被收编的四家里，只有一家（且未核实）是 Palantir 出身。** Fractional AI 的三位创始人（Chris Taylor、Eddie Siegel、Travis May）都不是。反过来，Palantir 校友办的 Distyl、Fourth Age、Edra 都还在独立经营，一家没卖。**Palantir 出身给的是创业时的信誉起点，不是被收购的门票。**

**Edra AI** 是这一支里的另一个样本：创始人 Eugen Alpeza 与 Yannis Karamanlakis 是 Palantir 的 co-heads of forward deployed AI engineering，2026-03-18 宣布 2,380 万美元 A 轮（Sequoia 领投），累计 3,000 万美元，公开客户包括 HubSpot、ASOS、Cushman & Wakefield（[TechCrunch](https://techcrunch.com/2026/03/18/two-palantir-veterans-just-came-out-of-stealth-with-30-million-and-a-sequoia-stamp-of-approval/)；官网不列创始人信息，此条为二手）。

**AE Studio** 走的是第四条路：2016 年成立、洛杉矶 + 巴西，官网自述 bootstrapped，是所有公司里唯一大方具名列出财富 500 强客户的（Samsung、Walmart、Berkshire Hathaway、Electronic Arts 等）。结构是「一半做 applied AI 交付挣钱，一半做 AI alignment 研究」。⚠️ 值得注意的信号：它 2026 年的在招岗位里没有一个叫 Forward Deployed Engineer，一半是 alignment 研究岗——重心可能正在从交付偏向研究，证据不足以判断是升级还是撤离。

## 七、咨询巨头：入股与吸收，不是竞争

传统咨询在这一轮里的位置，最清楚的证据写在 OpenAI 的官方公告里：**Bain & Company、Capgemini、McKinsey & Company 是 OpenAI Deployment Company 的股东**。它们选择了入股而不是对打。

各家的具体动作：

- **Accenture**：2026-03-18 成立 Microsoft Forward Deployed Engineering Practice（二手）。更值得看的是它 2025 年 9 月的结构置换——裁员 11,000 人以上、重组费用 8.65 亿美元，**同期招聘 77,000 名 AI／数据人员**，AI 人力从 2023 年的 40,000 接近翻倍，55 万人完成 GenAI 基础培训，FY26 计划总人数仍将增长。同一时期它买下 Halfspace、Keepler、Faculty 三家 AI 交付公司。**这不是收缩，是「用 AI 交付的业务在扩张，不能用 AI 交付的人在被清出」。** CEO Julie Sweet 的措辞是裁掉那些「where reskilling, based on our experience, is not a viable path for the skills we need」——这句话对任何做 FDE 培训的人都是冷酷提醒：**选人比教人更关键。**
- **McKinsey**：AI 交付载体是 **QuantumBlack, AI by McKinsey**（[官方页面](https://www.mckinsey.com/capabilities/quantumblack/how-we-help-clients)），并已通过入股 OpenAI Deployment Company 接入前沿实验室的交付网络。2025 年 12 月有报道称其正讨论在**非客户面向部门**裁减约 10% 编制，未来 18–24 个月可能达数千人（Bloomberg，2025-12-15）。⚠️ **必须带这个限定**：大量二手内容把它写成「麦肯锡裁 10% 全员」，原文口径是非客户面向部门，且当时处于初步讨论阶段。
- **IBM Consulting**：2026-05-14 推出 Forward Deployed Units（FDU），把 FDE 重新定义成「pod + agent」的组织单元。
- **EY（英国及爱尔兰）**：2026-04-28 设立 Forward Deployed Engineer 岗位；披露 EY.ai 累计投入超 10 亿美元、FY25 AI 相关收入增长 30%。
- **Deloitte**：反面教材。澳大利亚就业与工作场所关系部一份合同金额略低于 44 万澳元的报告，被发现包含 12 条虚构的引用与伪造的法官引语，Deloitte **退还了最后一期款项**（2025-10 公开）。这是目前唯一一个「用 AI 做交付、因为幻觉被抓、被迫退款」的公开案例，**它证明了交付环节的验证机制比生成能力更重要**。

## 八、毛利结构：这门生意的分水岭

| 公司 | 期间 | 毛利率 | 交付形态 |
|---|---|---|---|
| Palantir | FY2025 | **82.37%** | 派人驻场 + 平台 |
| Palantir | 2026 Q2 单季 | **84.66%** | 同上 |
| Accenture | FY2025 | **31.91%** | 派人驻场 |
| Accenture | FY2024 | **32.61%** | 同上 |

（由 SEC XBRL 原始申报数据计算，2026-08-30：Palantir CIK 0001321655；Accenture CIK 0001467373。）

差 2.6 倍，而两家都在派人驻场。真正的差别是 **FDE 的人力成本记在财报哪一栏**：

- 记进 COGS（营业成本）→ 你是外包公司 → 毛利 30% 线
- 记进 S&M（销售）与 R&D（研发）→ 你是软件公司 → 毛利 85% 线

**这不是会计技巧，是业务设计。** 你能不能把交付成本记进研发，取决于交付到底有没有沉淀成可复用资产。这也解释了 Distyl 为什么要自研 Distillery、Plank 为什么强调 harness-driven SDLC——**没有沉淀层的纯人力派驻，最终一定会掉到 32% 那条线上。**

Hex 创始人 Barry McCardel 从雇主视角说了同一件事：真 FDE 模式要求把每个客户部署当 **R&D 投资**而不是 COGS，允许多个团队重复解决类似问题，允许在 pilot 上烧掉数百万美元甚至免费做。他在脚注里补了一刀：那些天天盯着客户毛利率的公司，做的其实是 Solution Engineering 或专业服务，「应该诚实点承认这一点」。

## 九、定价：按结果收费的现状与那块空地

「outcome-based pricing」被讲了两年，但**真正把价格挂到官网上的，只有客服这一个场景**：

| 公司 | 计价单位 | 官网单价 |
|---|---|---|
| Intercom Fin | per outcome | **$0.99**（qualification $9.99） |
| Salesforce Agentforce | per conversation | **$2**（Flex Credits $500 / 10 万） |
| Zendesk | per automated resolution | 模式确认，单价未公开 |
| Sierra AI | per resolution | **官网无任何单价** |

Fin 对「什么算一个结果」的定义写得极其精确，也暴露了这类合同的关键：resolution 的判定标准是「客户没有再追问」，不是「客户确认问题被解决」。**结果定价的定价权，藏在「结果」的定义里。**

Sierra 联合创始人 Bret Taylor 把合同结构讲得最清楚（Stripe 的 Cheeky Pint 播客，2026-03-10）：

> "if the AI agent resolves the case, no human intervention, there's a pre-negotiated rate for that. If we do have to escalate to a person, that's free."
> "As a company, reducing your token utilization for the same outcomes is your problem, not your customer's."
> "What's nice about outcomes-based... you become more accountable to help them be successful because until they do, they can't use it."

⚠️ **纠错**：第三方广泛流传的 Sierra「$1–$2.50/resolution」或「$1.50/resolution」，**Sierra 官网从无此数字，公司也从未确认，不要采信。**

**把这两节并起来看，会看到一块结构性空地**：客服能按结果收费，因为 resolution 可判定、可计数；AI 交付／部署不能。AWS 说「not billable hours」却给不出替代口径；Distyl 说 outcome-based 但不公开结果单位怎么定义；Microsoft、OpenAI、Anthropic 三家一个字没说。**谁先定义出「一个可结算的 AI 交付结果单位」，谁就拿到这个品类的定价权。**

想知道任何一类交付服务的真实价格带，有一条方法论：**商业市场几乎没有公开 rate card，但政府采购强制公开。** 英国 G-Cloud 14 强制供应商公开 SFIA 日费率表，是全球最容易拿到真实公开日费率的地方（三家在册供应商的 SFIA 4「Enable」级日费在 £850–£1,200 之间，2024 年费率表）。Palantir 的 GSA 价目表同理，见 [palantir-origins.md](palantir-origins.md)。

## 十、失败与风险：这条赛道怎么死

失败案例是存在的，只是它们不以「AI 交付公司倒闭」的形式出现。

**Builder.ai（2016 年成立，英国注册、印度交付）** 是最值得研究的一个。它一度估值超 10 亿美元，2023 年拿到微软、Insight Partners、软银、卡塔尔投资局的 2.3 亿美元。核心问题在 2019 年就被《华尔街日报》报道过：公司大部分编码工作用的是人类工程师而非 AI，与其营销说法矛盾。2025 年 5 月彭博指其用与印度 VerSe 对倒的方式虚增营收；**2025-05-20 进入破产清算**，2025 年 6 月前裁掉约 1,000 人（约 80% 员工）。

**为什么这个案例对 FDE 生意最关键**：Builder.ai 做的事本质是「用便宜的人力冒充 AI，按 AI 的价格收费」。它同时证明了两件事——这个套利空间真实存在，以及它一定会被戳穿。**任何做 AI 交付的公司都在这条光谱上，区别只在于你是诚实地卖「人 + AI 的组合交付」，还是卖「纯 AI」然后偷偷用人补。**

**Element AI（加拿大）** 是「服务转产品失败」的原型：累计融资 3.37 亿美元，2021-01-08 以 2.3 亿美元卖给 ServiceNow；由于清算优先权，**包括创始人和员工在内的普通股东一分钱没拿到**。直接含义：如果打算做服务，就不要按产品公司的估值逻辑融资，否则资本会逼你走一条走不通的路。

**Scale AI** 展示了服务生意最脆弱的地方：2025 年 6 月 Meta 以 143 亿美元投资 49% 股权后，Google（原计划当年付约 2 亿美元）、OpenAI、微软、xAI 在三周内相继撤离，7 月数据标注业务裁员 200 人。**服务生意的护城河不在技术，在客户关系；而客户关系可以因为你的股东结构一夜清零**——尤其当你的客户互为竞争对手时，**你的股东名单就是你的业务风险清单。**

最后一条规律，对小团队最重要：**AI 服务公司不写关门信，它们被收购。** 欧洲 13 家独立 AI 交付公司里，6 家在 22 个月内被买走。好消息是有退出通道，坏消息是独立生存的窗口可能正在关闭，而没有人会公开告诉你他撑不住了——你只会看到又一条收购公告。

## 延伸阅读

- 本库：[palantir-origins.md](palantir-origins.md)——毛利结构与 GSA 价目表的完整版
- 本库：[spread-2023-2026.md](spread-2023-2026.md)——四大交付实体的成立经过
- 本库：[debates-and-critiques.md](debates-and-critiques.md)——「这不就是咨询吗」的正反论证
- 本库：[../08-career/README.md](../08-career/README.md)——个人与一人公司的入行与接单路径
- 库外：[Services: The New Software](https://sequoiacap.com/article/services-the-new-software)（Sequoia，2026-03）——「卖工具你在跟模型赛跑，卖活儿则模型每进步一次你就更便宜更强」。注意：原文讲的是「服务本身值得风投投」这个更大的命题，**全文没有出现 forward deployed engineer 这个词**，把它接到 FDE 上是本库的推论
- 库外：[What is a Forward Deployed Engineer](https://fourthage.substack.com/p/what-is-a-forward-deployed-engineer)（Fourth Age，2025-05）——小团队视角写得最完整的一份方法论自述

## 来源

1. Fenwick（Distyl 交易律所），《Fenwick Represents Distyl AI in $175M Series B Funding at $1.8B Valuation》，2025-09。https://www.fenwick.com/insights/experience/fenwick-represents-distyl-ai-in-175m-series-b-funding-at-1-8b-valuation
2. Crunchbase News，Distyl 融资报道（领投与跟投方）。https://news.crunchbase.com/ai/distyl-raises-valuation-175m-seriesb/
3. Channel Dive，Distyl AI 报道（Arjun Prakash 原话、合同结构）。https://www.channeldive.com/news/billion-dollar-ai-startup-distyl-ai-openai-azure-anthropic/802806/
4. Distyl AI 官网案例页与 about 页（成果数字、方法论逐字）。https://distyl.ai/case-studies
5. Tribe AI 招聘页（岗位序列与薪资区间），2026-08-30 抓取。https://www.tribe.ai/careers
6. Fourth Age Substack，《What is a Forward Deployed Engineer》，2025-05-06；《What makes Fourth Age different》，2025-12-22（50 名 FDE、13 国、定价原则、组织模式）。https://fourthage.substack.com/p/what-is-a-forward-deployed-engineer
7. Plank 官网 FAQ 与 Pricing 页（定价口径、vendor-neutral 定位、Plank AI Accelerator）。https://joinplank.com/faq
8. Fractional AI 官方新闻稿，《The AI-native enterprise services firm announces acquisition of Fractional AI》，2026-05（Tarim Wasim、Rodney Zemmel、Garvan Doyle 原话；金额未披露）。https://www.fractional.ai/press-releases/the-ai-native-enterprise-services-firm-announces-acquisition-of-fractional-ai
9. OpenAI，《OpenAI launches the Deployment Company》官方公告，2026-05-11（19 家投资方、麦肯锡与 Capgemini 入股、Tomoro 收购）。https://openai.com/index/openai-launches-the-deployment-company/
10. TechCrunch，《Two Palantir veterans just came out of stealth with $30 million and a Sequoia stamp of approval》，2026-03-18（Edra AI）。https://techcrunch.com/2026/03/18/two-palantir-veterans-just-came-out-of-stealth-with-30-million-and-a-sequoia-stamp-of-approval/
11. AE Studio 官网 about 与招聘页，2026-08-30 抓取。https://ae.studio
12. McKinsey，QuantumBlack, AI by McKinsey 官方页面。https://www.mckinsey.com/capabilities/quantumblack/how-we-help-clients
13. IBM Newsroom，Forward Deployed Units 发布稿，2026-05-14。https://newsroom.ibm.com
14. 美国 SEC，Palantir 与 Accenture 财务申报 XBRL 接口（毛利率），CIK 0001321655 / 0001467373。https://data.sec.gov/api/xbrl/companyconcept/CIK0001321655/us-gaap/GrossProfit.json
15. Barry McCardel，《Understanding Forward Deployed Engineering》（交付当 R&D、专业服务的诚实性问题）。https://www.barry.ooo/posts/fde-culture
16. Intercom Fin 定价页（$0.99 per outcome，结果定义逐字）。https://fin.ai/pricing
17. Salesforce Agentforce 定价页（$2 per conversation）。https://www.salesforce.com/agentforce/pricing/
18. Cheeky Pint 播客，Bret Taylor（Sierra）访谈转录，2026-03-10。https://cheekypint.substack.com/p/bret-taylor-of-sierra-on-ai-agents
19. 英国政府 Digital Marketplace，G-Cloud 14 供应商 SFIA 日费率表（三家在册供应商，2024）。https://www.applytosupply.digitalmarketplace.service.gov.uk/
20. Bloomberg，麦肯锡非客户面向部门裁员讨论报道，2025-12-15。
21. 澳大利亚就业与工作场所关系部（DEWR）与 Deloitte 报告更正与退款事件公开记录，2025-10。https://www.dewr.gov.au
22. Sequoia Capital，Julien Bek，《Services: The New Software》，2026-03-05。https://sequoiacap.com/article/services-the-new-software
23. Builder.ai 破产清算与相关指控的公开报道（《华尔街日报》2019 年报道、彭博 2025-05 报道、2025-05-20 清算公告）。
24. Element AI 出售给 ServiceNow 与普通股归零的公开报道（《环球邮报》）。
25. Scale AI 与 Meta 交易后客户流失与裁员的公开报道，2025-06 至 2025-07。
