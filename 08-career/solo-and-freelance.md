---
title: 一人公司与接单
updated: 2026-09-06
---

# 一人公司与接单

> 给不打算进公司、想自己接 AI 交付活的人。定价模式、第一个客户从哪来、合同与回款怎么设、与外包的分界线在哪、有哪些风险、中美有哪些平台与渠道。所有价格都是公开可查的一手报价，标了出处与日期。

FDE 的个人版有一个中文名字：**OPC（One Person Company，一人公司）**。公众号「一荔说 OPC」2026 年 8 月 25 日的文章把这两件事画上了等号：「优秀的 OPC 超级个体天然具备 FDE 的基因。他没有大公司可依赖，必须自己懂业务、自己搭工具、自己交付结果、自己维护客户关系。**一个 OPC 就是一个轻量级的 FDE。**」这个说法成立的前提是你能解决本页要讲的五件事：定价、获客、合同、边界、风险。

## 一、市场分成三层，价差超过 20 倍

分层依据不是技术能力，是**你卖的是「人时」还是「结果」**。

| 层 | 典型报价 | 谁在这一层 |
|---|---|---|
| **L1 人时层** 把自己按小时租出去 | $50–110/小时，项目 $5K–15K | Hacker News 月度接单帖里的个体户、平台上的自动化外包 |
| **L2 精品层** 有公开 rate card 的小工作室 | $165–450/小时；POC £15K–40K；月费 $2.5K–15K | Winder.ai、Layer3 Labs、AAI Agency |
| **L3 结果层** 卖固定期冲刺、卖成果 | **8 周起步 $128,500**；提案三档 $20K / $30K / $50K | Parlance Labs、Jason Liu（已退出咨询） |

```mermaid
flowchart LR
  L1["L1 卖人时<br/>$50–110/hr<br/>项目 $5–15K"] -->|"加：公开 rate card<br/>+ 固定价 POC"| L2["L2 卖交付物<br/>$165–450/hr<br/>POC £15–40K"]
  L2 -->|"加：对业务结果负责<br/>+ 固定期 + 拒绝 retainer"| L3["L3 卖结果<br/>8 周 $128,500<br/>成果分档 $20–50K"]
  L1 -.->|"平台评价 ×5<br/>6 周"| L1b["$70 → $95/hr"]
  L3 -.->|"天花板"| CAP["每天 6 小时是可持续上限<br/>$200/hr × 200 天 ≈ $240K/年"]
```

**L1 到 L3 不是连续过渡。** Jason Liu 的原话是：「你可以从 $90/hour 涨到 $100，再涨到 $200。**但一旦到了 $500/hour，你会开始觉得自己像个骗子。** 而且天花板是硬的，因为一年就那么多小时。」他给出的跃迁开关是责任归属，不是技术水平：「**你能拿到多高的收入，直接正比于你对最终业务结果的可问责程度和承担程度。**」

## 二、四种定价模式

### 2.1 按人时（最容易开始，最难长大）

Hacker News 月度「Freelancer? Seeking freelancer?」帖里的一手报价（本人自己贴的价）：

| 报价原文 | 说明 |
|---|---|
| `Rate: $50-80/hr or project-based ($5-15K)` | 小团队做 RAG pipeline / 生产 AI 后端 |
| `Rate: $85/hr or fixed-bid by scope` | 单人全栈 |
| `My rate is $110/hour` | 荷兰，20+ 年经验 |
| `$400/day or $7-8K/mo depending on engagement shape` | 意大利，fractional 合约制 |
| `they typically range from $500 to $1,000 per project` | n8n/Make 语音机器人小活，几小时到一天 |

L2 的公开 rate card：

- **Winder.ai**（Dr. Phil Winder，英国）：咨询时薪 **£200–£400/hr**；LLM 应用工程 **£250–£450/hr**；固定价 POC **£15,000–£40,000**；pilot **£40,000–£120,000**；中型市场量产 £120K–400K；**运维按 build cost 的 15–25%/年**。
- **Layer3 Labs**：**$175–$225/hr**；`discovery engagements start at $3,500`；MVP workflows $5K–25K；retainer「20 hours/month at $175/hr = **$3,500/month**」；全服务 **$8K–15K/月**。

中文侧能查到的日结样本：上海易问数据科技的 FDE 岗挂 **200–250 元/天**（职友集，2026-06-04）——这是这个市场的下限，也说明**在中国按人天卖会被直接拉到实施顾问的价格带**。

### 2.2 按月订阅（fractional）

**AAI Agency** 的 `Fractional AI Advisor — $2,500/month`，「Month-to-month. Cancel anytime.」，内容是每月两次 60 分钟工作会 + Slack 异步答疑。**这是目前公开可查、单人可执行的最轻产品形态。**

但这条路的需求量要看清楚。Go Fractional 发布的 Lead AI Engineer 基准（近 90 天真实招聘与候选人数据）：

| 指标 | 数值 |
|---|---|
| 平均时薪 | $165/hr（中位 $130/hr） |
| 25–75 分位 | $114–$180/hr |
| **雇主实际开价** | 平均 **$101/hr** |
| **人才自报要价** | 平均 **$188/hr** |
| 典型工作量 | 6 小时/周，约 $3,900/月，起步 retainer $2,700/月 |
| **90 天内职位数** | **只有 7 个**（需求指数 +75%） |

**买方心理价 $101、卖方心理价 $188，中间 $87 的缺口就是「你凭什么值这个钱」的全部战场；90 天只有 7 个岗位说明这个市场很薄。**

### 2.3 按项目（固定期 + 固定价）

**Parlance Labs**（Hamel Husain）的服务页原文：

> `Minimum engagement starts at $128,500 for an 8-week sprint.`
> `We don't chase recurring revenue or sell maintenance contracts. That creates perverse incentives.`

这套组合的四个要素是：极窄的技术切口（LLM evals）+ 固定 8 周 + 明确交付物 + 公开最低门槛价，再加一个反 retainer 的姿态。

### 2.4 按效果

**Jason Liu 的三档提案法**（原文）：

> `Basic: Build an eval system ($20,000) / Enhanced: ... ($30,000) / Full Accountability: ... ($50,000 upon success)`

第三档把付款条件绑到业务结果上（例如客户留存提升 10%）。他自己的注解是「**LET THEM PAY YOU MORE**」——同一份工作给出三个价格，让客户自己选责任深度。

**但要注意两件事**：一是他公开过的数字（早期「I made 40k working with 4-5 clients」、后来 retainer「even **$11,000 per month** started feeling too low」）来自不同阶段，不可线性外推；二是他每篇咨询文章末尾都挂着 `Note: this post is archival. I'm no longer taking consulting engagements.`——**这个赛道最会写咨询方法论的人，自己已经退出了咨询。**

另外，按效果收费在交付类工作上目前基本是空白。产品侧已有明码标价的按结果计费（例如 agent 按解决量计费），但**「按交付结果收费」的公开报价样本极少**，Jason Liu 的第三档是能查到的少数几个之一。

### 2.5 一条实用的报价公式

Winder.ai 的「**运维费 = 建设成本的 15–25% / 年**」是本轮找到的最可直接套用的公式。它把一次性项目变成年金，也给了客户一个可预期的预算科目。配合分阶段验收（见下节），这是从项目制走向可持续收入最短的一条路。

## 三、第一个客户从哪来：四种互相冲突的一手证词

这四位当事人的说法直接打架，值得原样并列，不要只信其中一种。

**A 派：内容飞轮有效。** Jason Liu：「我最受欢迎的一篇博客 *RAG is more than embeddings* 吸引了十几家公司的兴趣……**我做零主动外联，全靠公开演讲和内容创作。**」

**B 派：内容不带单。** Ludic（Hermit Tech，墨尔本，约 3 人）：「**这可能会让你意外，但每一个最终决定雇我们的人，都完全不知道我是谁、也没看过这个博客。** 最多是被博客读者*引荐*，之后的对话和任何一家普通咨询公司没有区别。」——**他写这段话时，他的博客是技术圈流量最大的个人博客之一。** 这条证词说明：内容的作用是建立可信度和引荐链路，不是直接成交。

**C 派：第一单靠人情，经济账很难看。** 「我的第一个客户是一个开公司的朋友……愿意付 $5k 让我辅导他，**代码全是他自己写的**……经济账很糟糕，但赚到了真钱，而这就是第一个客户的意义——**它让你合法化了。**」（此人当时已发展到 6 个客户、9 名员工。）

**D 派：先白送一个具体诊断。** 「先给出点什么，不要求回报，以此启动价值交换。一句『我注意到 x 让你花的钱比应该花的多，其实可以这样做得更好/更便宜』**然后真的把这个「这样」免费给他们**……比一条求活干的消息有效 10 倍。……用一段 **loom 视频**把问题指出来。」（该 HN 线程 302 分、144 条回复，2026-04-19。）

**平台上的真实爬升曲线**（一手，2026-04）：

> 「大约两个月前开始用 Upwork……**花了大约 6 周拿到 5 条评价。** 在那之前我要和收 $15/hr 的人拼价格，很痛苦。**评价到位之后我从 $70 涨到 $95，没有人有意见。** 那 5 条评价改变了整个对话的动力学。」

**成交门槛可能比想象中低**（Ludic）：「销售不需要比这更难：『啊，你有个问题？我可以帮你看看，然后给出一个修好它的计划』——然后**如果对方觉得你有可能解决，就给你打 $10,000**。这和卖水管工的活没什么区别，只是软件的毛利接近 100%。」他同时给了一个现实目标：「几百万美元听起来很棒，但**你大概需要接近 $100,000 才能进入可持续状态，所以就冲这个数**。」

## 四、合同与回款

个人接单最容易吃亏的不是报价，是合同结构。可参照的四条公开做法：

**① 分阶段签，不签开放式驻场合同。** 一家中国 FDE 服务商公开的定价原则原文是：「**每个阶段开始前，目标、交付物、验收标准写在纸上；验收通过，再进下一阶段。不签开放式的驻场合同。**」它的四阶段是：数据治理 → 系统与接口接入 → 场景上线试运行 → 验收与扩面，其中数据治理是最重的一段且刻意放在最前。

**② 把评估集写进验收条款。** 十份海外课程大纲里只有 Interview Kickstart 明确教这件事，其大纲原文是 `SoW writing with eval-anchored acceptance criteria and IP/data clauses`。**「验收标准 = 一套双方共同认可的评估集 + 一个阈值」，是这个行业目前最硬的一条合同技术。** 做法见 [04-methodology/evaluation.md](../04-methodology/evaluation.md)。

**③ 先收一笔诊断费。** Layer3 Labs 的 `discovery engagements start at $3,500` 给了一个可参考的锚点。免费诊断可以作为获客手段（D 派），但一旦进入正式范围界定，收费本身就是筛选器。

**④ 明确 IP 与数据条款、明确运维怎么算。** 前者见 [05-practice/security-procurement-legal.md](../05-practice/security-procurement-legal.md)；后者用 2.5 节的年费公式。

## 五、与外包的分界线

这是这条路上唯一真正的护城河，也是被讨论最多的一件事。

**中文侧最清晰的三分法**（引自腾讯研究院《FDE 模式行业观察与实践》报告框架，经公众号「一荔说 OPC」转述）：

> **判断一个交付模式是什么，不看它进场的时候干什么，看它离场的时候留下什么。**
> 只留一套系统，人走茶凉，系统能不能跑起来全靠客户自己摸索——**这是外包**。
> 给出行业定制方案，但经验全在顾问个人脑子里，换个项目又得从零开始——**这是项目制咨询**。
> 把现场踩过的坑、跑通的流程、验证过的参数，全部沉淀成 Skill、模板、测试集，下一个客户、下一个场景直接复用——**这才是 FDE**。

一家中国 FDE 服务商对外公开的四条切割是同一件事的操作版：**按阶段交付 / 为结果负责 / 带产品来 / 做完会走**——「能力沉淀在系统与你的团队里，不制造依赖」。

**英文侧的反面提醒**同样重要。一条 153 赞的评论说：「注意，这里的『顾问』不是说你去做咨询。**你的交付物形态和其他全职或外包岗一样是『要把东西造出来』，但你要承担更多责任、拥有更少权力。**」这句话准确描述了个人接单最常见的处境。

**操作上，三个动作把这条线画实**：

1. **每单结束都产出一份可复用资产**（模板、评估集、SOP、脚本），并且下一单能证明它省了时间。
2. **交付时同时交付「谁来接手」**，写清楚运维路径与找谁。
3. **拒绝无验收标准的驻场**。这是唯一一条不能妥协的。

## 六、风险

### 6.1 「黄金牢笼」类批评

中文圈流传着一组批评性标题，代表性的三篇是：《月薪5万、常年出差、样样都干：中国FDE工程师的"黄金牢笼"》《你招的不是FDE，是月薪十万的外包》《别把FDE做成了驻场外包：一人公司接AI项目，三个角色的分水岭》。其中第二篇已核到出处（公众号「一荔说 OPC」，作者王一荔，2026-08-25 12:46，正文 4,751 字）；**第一篇与第三篇本轮未核到发布方与发布日期，标【待核实】**，读者可按标题在微信内搜索原文。

这些文章的共同论点是：高薪 + 常年出差 + 什么都干 + 没有明确出口 = 一个短期收益高、长期可替代性也高的位置。

### 6.2 英文社区的十条批评（按票数）

| 票数 | 原文要点 |
|---|---|
| 509 | 「这就是给『面向客户的软件工程师顾问』换了个新头衔、做了个新营销包装」 |
| 306 | 「它字面意思就是：你是这个项目里唯一的技术人员，并且最终要为一切负责」 |
| 299 | 「**FDE 会爽上一年，直到技术债到期那天**」 |
| 178 | 「FDE 一直是『销售 + 解决方案工程』这把伞下的一个子集……**它不是核心工程岗**」 |
| 153 | 「更多责任、更少权力」 |
| 90 | 「很不幸这个词流行起来了，而它指的其实就是 professional services」 |
| 73 | 「砍掉中层管理，把活全倒给技术那个人……这是直通 burnout 的路」 |

也有正面的一条（37 赞）：「有些岗位确实能给到 $200k 到 $300k+ 的 base 甚至更多，尤其是有安全许可的人才……**这些可以是很棒的工作，只是别去那种你实际上完全不做软件开发的地方，那样你会钝掉。** 注意我说的是 Staff/Principal 及以上级别的人才，不是初中级。」

### 6.3 三个结构性风险

**① 产能天花板是硬的。** 一位数据科学自由职业者的经验：「我刚开始做自由职业时，两个客户的按小时合同加起来每周 30 个可计费小时。**这太多了**……我仍然认为**每天 6 小时是任何人能持续保持的、好的、真实的、道德上配得上高价的工作量上限。**」按 $200/hr、每年 200 个工作日算，一个人的天花板约 $240K/年。**这就是必须从卖时间转向卖结果的原因。**

**② 市场在快速变拥挤。** 一手体感（2026 年）：「这是个超级拥挤的赛道，按我的经验和数据，**过去一年拥挤程度涨了 4–5 倍**。」一位创业公司 CEO 的视角：「**我每周至少收到 3 封来自软件代理和顾问的邮件**……我的建议是做出区隔：**成为一件事的专家，只此一件。不要做通才。**」

**③ 这个赛道公开可查的最大一笔钱不在交付，在教学。** 用两家的公开数字对照：

| 主体 | 交付业务的公开数字 | 教育业务的公开数字 |
|---|---|---|
| Morningside AI | 「48+ successful client engagements」「11+ industries served」；团队页只列 5 人 | 「13.4m views on YouTube」「90k in our online community」「2,700+ empowered through our programs」 |
| LeftClick | 「Engagements typically start at $5K. Most projects range $10K-$50K.」 | Maker School：「the #1 AI community on Skool（**$250K/mo**, 10,000+ graduates）」 |

Skool 上的社群刻度尺同样说明问题：`AI Automation Society`（免费）**446,205 人**；`Maker School: AI Automation`（**$184/月**）2,463 人；作为对照，**Anthropic 全球官方服务合作伙伴一共只有 82 家**；而一个名为 `Zero-to-AI Agency Accelerator` 的社群只有 **1 个成员**。

⚠️ 两家均未公开代理业务的营收数字，「$250K/mo」为官网自述、无第三方核实；$184 × 2,463 ≈ $453K/月与其自述数字对不上，差异可能来自年付折扣或时点不同，**不要当营收引用**。这个赛道失败率的量化数据本轮未取到。

### 6.4 中国特有的两条

**① 「FDE」这个词在中文技术圈已有负面预设。** 脉脉从业者评论逐字：「纯乙方牛马岗位」「直接说做交付不就好了，最坑的职位没有之一」「能不能不要造新概念。就是之前的解决方案工程师或者售前后技术支持」。个人接单时用这个词做自我介绍，可能直接触发对方的防御。

**② 甲方根本不在乎这个词。** 一位资深 CIO 的原话被广泛引用：「**谁能解决问题我用谁，FDE 不 FDE 我不在乎。**」这既是风险也是机会——你的定位话术应该从客户的问题倒推，而不是从职业标签出发。

## 七、平台与渠道

### 7.1 官方合作伙伴目录（门槛高，但信息价值大）

**Anthropic 的 Claude Partner Network Directory**（https://partnerhub.claude.com/directory ，入口 https://claude.com/partners/services ），全球共 **82 家**：

| 层级 | 家数 | 代表 |
|---|---|---|
| Global Premier | 13 | Accenture、Bain、BCG、Capgemini、Cognizant、Deloitte、DXC、Infosys、KPMG、McKinsey、PwC、TCS、UST |
| Preferred | 16 | Slalom、EPAM、Globant、phData、Caylent、Fractal、**TribeAI**、Forgd、Tenex、Nimble Gravity |
| Select | 52 | Thoughtworks、Theodo、Loka、Unit8、**A.Team**、Casper Studios、Blank Metal、Bold Tech、Kiso Technology、Rosetree Solutions、Vedara、LightCI |

**目录自带的筛选项比名单本身更有用**，因为它透露了官方对需求的分类：Budget 最低一档是 **`< $25K`**，往上 $25K–100K / $100K–500K / $500K–2M / $2M+；Engagement Type 含 `Assessment / Discovery`、`Pilot / POC`、**`Training Package`**、`Staff Augmentation`；Customer Size Served 含 **`Micro SMB（<100 employees）`**。**「Training Package」被列为一种正式的交付类型，说明培训在官方口径里是可售交付物。**

对个人的含义：顶层是国际大所的地盘，Select 层里确实有 3–20 人级别的精品店。**TribeAI 和 A.Team 这两个自由职业者网络本身就是持牌合作伙伴**，个体户最现实的路径是挂靠进这类网络，而不是自己去申请目录。OpenAI 官方 partner 目录本轮**未取到**（返回 403）。

### 7.2 工具厂商的专家目录

| 目录 | 状态 | 准入条件（逐字） | 抽成 |
|---|---|---|---|
| n8n Experts | 闭门 pilot，排队中 | 「已经在 n8n 之上实施服务」「以自动化与 AI 服务为主要收入来源」「**至少有三个客户正在活跃使用 n8n**」「在英国爱尔兰、北欧或北美工作」「是我们社区的活跃成员」 | 未公开 |
| Make.com Solution Partners | 已有目录 | 页面未公开门槛 | 仅提「attractive commission structures」，**未公开百分比** |

**n8n 那条「至少三个客户正在活跃使用」是目前能查到的、对小工作室最具体的一条入场券定义。**

### 7.3 接单平台

- **Upwork**：可用，但**官方费率结构、AI 类目实际时薪、抽成比例本轮未取到**（Cloudflare 拦截）。可确认的只有 7.1 节引用的那条一手爬升曲线（6 周拿到 5 条评价后从 $70 涨到 $95）。
- **Toptal / Contra / Braintrust / Gun.io / Lemon.io**：抽成与报价区间**本轮未取到**，不做估计。
- **Hacker News 月度「Freelancer? Seeking freelancer?」帖**：可直接读到一手报价与联系方式，是本页 L1 数据的来源，也是最省事的公开渠道之一。
- **垂直 FDE 看板**：fdepulse.com、fwddeploy.com、fde.traversaal.ai（这三个主要挂全职岗，但能看到哪些公司在缺人）。
- **中国侧**：本轮**未取到国内自由职业平台在 AI 交付类目的费率与抽成数据**。能确认的一手样本只有招聘平台上的日结/兼职岗（上海易问数据科技 FDE，200–250 元/天，职友集 2026-06-04）。国内更常见的路径是熟人介绍、行业协会与产业园的场景对接活动（例如 Datawhale 的 FDE 100 与 10×100 场景清单、江苏与光谷的产业计划，详见 [课程与认证](courses-and-certifications.md)）。

## 八、一个自查清单

在决定走这条路之前，把下面七条逐条回答，答不上来的先别辞职：

1. 我卖的是人时、交付物，还是结果？对应的报价是多少？
2. 我的第一个客户是谁，他现在正在为哪件事付钱给别人？
3. 我怎么在不签合同的情况下先给他一个具体的、免费的诊断？
4. 我的验收标准写不写得成「一套评估集 + 一个阈值」？
5. 我离场时留下什么，能不能在下一单省掉一半时间？
6. 我一年能可持续投入多少小时？按这个小时数和报价，年收入够不够 $100K 或等值人民币？
7. 我专精的那一件事是什么？（不是「AI 落地」，要具体到行业 + 环节）

## 延伸阅读

- [01-lineage/fde-as-a-service.md](../01-lineage/fde-as-a-service.md) — 交付生意的完整版图，本页是它的个人尺度。
- [04-methodology/value-accounting.md](../04-methodology/value-accounting.md) — 按效果定价的前提是算得清账。
- [05-practice/security-procurement-legal.md](../05-practice/security-procurement-legal.md) — 合同、数据与 IP 条款。
- [05-practice/anti-patterns.md](../05-practice/anti-patterns.md) — 失败模式，个人接单尤其容易踩。
- [Jason Liu, Everything I know about consulting](https://jxnl.co/writing/2024/08/26/everything-i-know-about-consulting/) — 这个赛道最系统的个人咨询方法论，注意作者已退出咨询。

## 来源

1. 公众号「一荔说OPC」（王一荔）《你招的不是FDE，是月薪十万的外包》，2026-08-25 12:46，正文 4,751 字（含腾讯研究院《FDE 模式行业观察与实践》报告框架的转述）
2. Parlance Labs，服务页，https://parlance-labs.com/services.html
3. Jason Liu，*Pricing strategy for consultants*，https://jxnl.co/writing/2024/09/17/pricing-strategy-for-consultants/ ；*Everything I know about consulting*，https://jxnl.co/writing/2024/08/26/everything-i-know-about-consulting/ ；*Indie consulting*，https://jxnl.co/writing/2024/01/22/indie-consulting/
4. Winder.ai，*AI consulting costs 2026: hourly rates, PoC, production*，https://winder.ai/ai-consulting-costs-2026-hourly-rates-poc-production/
5. Layer3 Labs，*AI consulting rates & pricing*，https://www.layer3labs.io/guides/ai-consulting-rates-pricing
6. AAI Agency，*Fractional AI Advisor*，https://aai.agency/fractional-ai-advisor
7. Go Fractional，*Lead AI Engineer rates*，https://www.gofractional.com/insights/rates/lead-ai-engineer
8. Ludic / Hermit Tech，*I Am Out Of Data Hell*，https://ludic.mataroa.blog/blog/i-am-out-of-data-hell/
9. Hacker News，月度 *Freelancer? Seeking freelancer?* 帖中的一手报价；获客讨论线程 https://news.ycombinator.com/item?id=47822940 （302 分 / 144 回复，2026-04-19）；Upwork 爬升曲线 https://news.ycombinator.com/item?id=47825845 ；第一个客户证词 https://news.ycombinator.com/item?id=47824204 ；市场拥挤度 https://news.ycombinator.com/item?id=47825154
10. Ethan Rosenthal，*Freelance data science consulting*，https://www.ethanrosenthal.com/2020/01/08/freelance-ds-consulting/
11. Anthropic，*Claude Partner Network Directory*，https://partnerhub.claude.com/directory ／ https://claude.com/partners/services
12. n8n Experts，https://n8n.io/experts/ ；Make.com Partners，https://www.make.com/en/partners
13. Morningside AI，https://www.morningside.ai/ ／ /team ；LeftClick，https://www.leftclick.ai/ ；Skool 社群页 https://www.skool.com/makerschool/about 、https://www.skool.com/ai-automation-society/about
14. Interview Kickstart 课程大纲 W14（`SoW writing with eval-anchored acceptance criteria and IP/data clauses`），https://interviewkickstart.com/courses/forward-deployed-engineering ，2026-09-01 抓取
15. 启盟科技 FDE 服务四阶段与定价原则，https://www.aipm.cn/workshop/fde ，2026-09-01 抓取
16. r/cscareerquestions 与 r/salesengineers 相关线程的高票评论，2026-08-30 读数
17. 脉脉文章评论区，猎头 Jay Sun《AI行业正在疯狂抢人，一个新职位火了》，2025-11-12，https://maimai.cn/article/detail?fid=1893469166
18. 职友集 jobui.com 上海易问数据科技 FDE 岗（200–250 元/天），2026-06-04 挂牌，2026-08-30 抓取
19. 中文流传标题《月薪5万、常年出差、样样都干：中国FDE工程师的"黄金牢笼"》《别把FDE做成了驻场外包：一人公司接AI项目，三个角色的分水岭》——**发布方与日期本轮未核实**，按标题在微信内可搜到原文
