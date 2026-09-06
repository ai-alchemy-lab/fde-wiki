---
title: 最新动态与信息源
updated: 2026-09-06
---

# 09-now｜最新动态与信息源

> 给需要跟上 FDE（Forward Deployed Engineer，前线部署工程师）这个话题的人：本章记录 2026 年发生了什么、该跟谁、该订什么、以及这个 Wiki 自己怎么保持不过期。本库其余章节讲的是相对稳定的知识，这一章讲的是会过期的部分。

本章的所有内容都带日期。看到没有日期的判断，就当它不存在。

## 本章页面

| 页面 | 内容 | 什么时候看 |
|---|---|---|
| [2026-timeline.md](2026-timeline.md) | 2026 年 1 月到 9 月 6 日的 FDE 大事按月排列，海外与中国分列，每条带来源 | 想知道「这一年到底发生了什么」「某个说法是什么时候出现的」 |
| [people-to-follow.md](people-to-follow.md) | 值得关注的人与账号，海外 + 中文，每人写清身份、为什么值得关注、发声渠道 | 想建立自己的信息源，或想找某个观点的原作者 |
| [sources-to-subscribe.md](sources-to-subscribe.md) | Newsletter、播客、YouTube、公众号、知乎、小宇宙、Reddit/HN、招聘信息源、论文源，以及怎么用 RSS + agent 自动汇总 | 想一次性把订阅源配好 |
| [update-protocol.md](update-protocol.md) | 本 Wiki 的月度更新规程：更新哪些页、用什么查询、怎么标日期、怎么提 PR，附一份可直接给 agent 跑的月度更新提示词 | 想给本库贡献内容，或想复用这套更新机制做自己的情报站 |

## 本月三件事（截至 2026-09-06）

### 一、FDE 在 2026 年上半年从「一个岗位」变成了「一种公司形态」

2026 年 5 月到 7 月，四家最大的模型／云厂商在三个月内先后把前线部署这件事组织化，而且都不是在原有销售或专业服务部门里加人，而是新设主体或新设组织。Plank 统计的合计承诺资本超过 90 亿美元。这四家在本库里合称**「四大交付实体」**：

- **2026-05-04**，Anthropic 与 Blackstone、Hellman & Friedman、Goldman Sachs 宣布合建一家 AI 原生的企业服务公司，Anthropic 的 Applied AI 工程师直接进入这家新公司的客户交付中（[Anthropic 官方公告](https://www.anthropic.com/news/enterprise-ai-services-company)）。CNBC 报道该合资公司估值 15 亿美元（[CNBC，2026-05-04](https://www.cnbc.com/2026/05/04/anthropic-goldman-blackstone-ai-venture.html)）。
- **2026-05-11**（美国时间，部分媒体记为 12 日），OpenAI 宣布成立 OpenAI Deployment Company，初始资本超过 40 亿美元，由 TPG 领投、19 家投资机构与系统集成商参与，**麦肯锡、Bain & Company、Capgemini 是股东**——传统咨询巨头选择了入股而不是竞争；同时收购英国 AI 咨询公司 Tomoro，为新公司带来约 150 名有经验的 FDE 与 Deployment Specialist（[OpenAI 官方公告](https://openai.com/index/openai-launches-the-deployment-company/)，正文本次经二手报道核实，见时间线页脚注）。
- **2026-06-30**，AWS 宣布成立 AWS Forward Deployed Engineering 组织，投入 10 亿美元，将「数千名」专家嵌入客户组织（[AWS 官方新闻](https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers)、[CNBC](https://www.cnbc.com/2026/06/30/aws-amazon-ai-forward-deployed-engineers.html)）。
- **2026-07-02**，Microsoft 成立 Frontier Company（内部业务单元），25 亿美元内部承诺、约 6,000 人。⚠️ 这一条本次只取到二手来源【转述】。
- **2026-07-15**，5 月 4 日那家合资公司正式命名 **Ode with Anthropic**，规模 15 亿美元（Anthropic 承诺 3 亿），CEO Chris Taylor、CTO Eddie Siegel 来自被收购的 Fractional AI（[Business Wire](https://www.businesswire.com/news/home/20260715205134/en/Anthropic-Blackstone-and-Hellman-Friedman-Introduce-Ode-with-Anthropic-an-Enterprise-AI-Services-Firm)）。

对读者的意义：讨论「FDE 是不是又一个新词」这件事，在 2026 年下半年已经没有太大意义。四家公司用新法人和合计超 90 亿美元的承诺资本认领了这个模式。真正待回答的问题换成了「这套模式的毛利结构能不能撑住」和「客户学会以后还需不需要它」——这两个问题在 [01-lineage](../01-lineage/README.md) 的争议部分和本章时间线的「反面声音」里都有对应材料。

### 二、中国侧从「政策文件里出现 FDE」走到了「发名单、发案例、发场景清单」

2026 年上半年，中国的 FDE 动作主要发生在政府与产业协会侧（上海 1 月的三年行动方案、2 月的转型工程师专班、4 月人社部社保能力建设中心与华为的高管特训班、7 月山东首期班、8 月武汉光谷的三年 1000 人计划）。8 月底开始，出现了社区侧的成规模动作：

- Datawhale 发起的 **2026 长三角 FDE 联合行动**先后走过杭州（8-24，云谷中心）、上海（8-26，上海市虹口区科技和经济委员会指导）、南京（8-28，建邺区）三站。杭州站原定 20 人的闭门班收到数百份报名，到场 20 家企业中 13 家营收过亿；上海站报名企业超过 100 家（[Datawhale 公众号文章，经新浪财经转载，2026-09-01](http://finance.sina.com.cn/wm/2026-09-01/doc-iniqixxn4721957.shtml)）。
- **2026-09-06**，2026 长三角 AI 场景创新论坛在上海交通大学徐汇校区举行，当天同场发布 **10×100 首批场景清单**、**FDE 100 案例**与**首批 FDE 100 人名单**，上海交通大学安泰经济与管理学院与 Datawhale 现场签署战略合作（同上来源）。评选口径的原文是「不看资历，只看案例」，四条判据为：解决过谁的什么问题、结果可核验、方法可复用、真实的交付角色。报名截止 9 月 30 日，报名与入选均不收费。

对读者的意义：中文世界第一次出现了以「可核验案例」而非「课时 + 证书」为准入口径的 FDE 名单。这和 8 月密集出现的证书班、白皮书、团体标准研讨构成两条并行的标准化路线。两条路线的对照见 [08-career](../08-career/README.md) 的课程与认证部分。

### 三、岗位数据落地，唱衰声音同步走强

- **2026-09-04**，Plank 发布第一方岗位普查：**982 个在招 FDE 岗位，横跨 462 家公司**；292 个披露薪酬的岗位中位 base 为 **18.8 万美元**，从种子期的 15 万到前沿实验室的 24.3 万不等；前沿实验室的股权占总包多数，资深个人贡献者的 all-in 可达 70 万到 90 万美元以上（[Plank FDE Job Market](https://joinplank.com/fde-job-market)，CC BY 4.0）。
- 同一时期，怀疑的声音也在主流化。Wall Street Journal 的 CIO Journal 在 2026-03-12 发过《The Hottest Job in Tech Isn't Very Glamorous》（据 [Wikipedia 词条](https://en.wikipedia.org/wiki/Forward_Deployed_Engineer) 引用条目）；Reddit 上票数最高的评价仍然是「这就是给面向客户的软件工程师顾问换了个新头衔」（r/cscareerquestions《"Forward Deployed Engineer" roles seem like a scam?》，509 赞，2026-08-25 发帖）。

对读者的意义：这不是矛盾，是同一件事的两面。判断一个 FDE 岗位真假的操作标准（看有没有 quota/OTE/提成、汇报给销售还是工程、合同签完是否交接走人）已经被反复讨论出来，见 [08-career](../08-career/README.md) 与 [05-practice](../05-practice/README.md)。

## 本章的证据分级约定

时效性内容的可信度差异很大，同一个数字在不同来源里口径可能完全不同。本章的每条事实后面都跟一个标记：

| 标记 | 含义 | 怎么用 |
|---|---|---|
| 【官方】 | 政府文件、公司公告、官网、招聘页 | 可以直接引用 |
| 【媒体】 | 有编辑部的媒体报道 | 可以引用，注明媒体名 |
| 【平台数据】 | 从 API 或页面直接读到的数字 | 可以引用，必须带抓取日期 |
| 【自述】 | 公司或个人的自我宣传（含公众号推文） | 引用时写明是自述，不当作事实 |
| 【转述】 | 二手转引 | 对外使用前回一手核对 |
| 【待核实】 | 本次未取到一手依据 | 不要直接引用 |

分级规则与使用方法见 [update-protocol.md](update-protocol.md)。

## 本章不做什么

- 不做推荐。培训班、课程、认证、服务商一律按同样格式收录，写主张、价格、适用边界与证据强度，不排名不背书。
- 不做预测。「明年 FDE 会怎样」这类判断，除非有来源，否则不写。
- 不收录无法溯源的说法。凑不满数量就如实写「未找到」，[2026-timeline.md](2026-timeline.md) 末尾有一份诚实的缺口清单。

## 怎么用这一章

1. 只想快速补上今年的进展 → 读 [2026-timeline.md](2026-timeline.md)，从你上次跟进的月份往后看。
2. 想长期跟这个话题 → 按 [sources-to-subscribe.md](sources-to-subscribe.md) 配 5 到 10 个源就够了，别配三十个。
3. 想给本库贡献 → 读 [update-protocol.md](update-protocol.md)，里面有可直接执行的月度更新提示词和 PR 规范。

## 延伸阅读

- [../01-lineage/README.md](../01-lineage/README.md) —— 2026 年之前的脉络。本章只从 2026-01 开始，之前的事在那里。
- [../03-role/what-is-an-fde.md](../03-role/what-is-an-fde.md) —— 岗位定义与边界。看新闻之前先把定义弄清楚，能省掉一半误读。
- [../00-start/glossary.md](../00-start/glossary.md) —— FDSE、Delta、Echo、Ontology、Eval 等术语。
- [../02-canon/README.md](../02-canon/README.md) —— 原典与学术材料。本章列的是「新的」，那一章列的是「经得起放一年的」。

## 来源

1. Anthropic, *Building a new enterprise AI services company with Blackstone, Hellman & Friedman, and Goldman Sachs*, 2026-05-04. https://www.anthropic.com/news/enterprise-ai-services-company
2. CNBC, *Anthropic teams with Goldman, Blackstone and others on $1.5 billion AI venture targeting PE-owned firms*, 2026-05-04. https://www.cnbc.com/2026/05/04/anthropic-goldman-blackstone-ai-venture.html
3. OpenAI, *OpenAI launches the Deployment Company to help businesses build around intelligence*, 2026-05-11. https://openai.com/index/openai-launches-the-deployment-company/
4. Amazon, *AWS invests $1 billion to embed AI forward deployed engineers with customers*, 2026-06-30. https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers
5. CNBC, *AWS puts $1 billion into new AI unit to embed engineers with customers, joining growing wave*, 2026-06-30. https://www.cnbc.com/2026/06/30/aws-amazon-ai-forward-deployed-engineers.html
6. Datawhale（公众号「加速企业AI落地的 Datawhale」），《我们将在上海交大，发布首个 FDE 100人！》，2026-09-01，经新浪财经转载。http://finance.sina.com.cn/wm/2026-09-01/doc-iniqixxn4721957.shtml
7. Plank, *FDE Job Market: 982 Forward-Deployed Engineer Roles*，普查日 2026-09-04。https://joinplank.com/fde-job-market
8. Wikipedia, *Forward Deployed Engineer*（英文词条）。https://en.wikipedia.org/wiki/Forward_Deployed_Engineer
