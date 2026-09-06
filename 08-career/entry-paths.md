---
title: 入行路线：五种起点
updated: 2026-09-06
---

# 入行路线：五种起点

> 给正在考虑转 FDE 的人。按你现在的位置分成五种起点，各写清楚：你已有的优势、真正卡住你的短板、最短的补课路径、第一个作品该长什么样。

## 先说三件对五种起点都成立的事

**第一，招聘方筛的是「做成过」，不是「学过」。** Tesla 的 Forward Deployed Engineer, Energy 岗把这句话写进了硬要求：`5+ years writing and shipping production software (not coursework, certs, or tutorials)`——课程、证书、教程明确被排除在外。Seaboard Foods 的 FDE 岗写得更狠：`the non-negotiable expectation of this seat: builder by blood. This role writes code (with AI-assisted development), runs evaluations, and pushes to production. It does not delegate the build.` 这两句决定了本页所有补课路径的终点都是**一个跑在真实数据上、有人在用、能报出数字的东西**，而不是一份结业证书。

**第二，五种起点缺的东西方向相反，但有一门共同必修课：Eval。** 中美两侧的 JD 都已经把评测写成职责：滴滴的 FDE 岗写「构建评估体系（Evals）」，美团 CatPaw FDE 写「为每个交付的能力建立评测集与打分标准」，高顿写「高性能的评估管道和可观测性框架」，Seaboard Foods 写 `runs evaluations`。而在公开可查的十份海外 FDE 课程大纲里，只有 Interview Kickstart（第 8 周）和 AI Makerspace（第 4 周）有独立的 Eval 模块，且没有任何一门公开教「评估集怎么建、judge 提示词怎么写、阈值定在哪」。**教材的空缺和岗位的要求正好错位。** 做法见 [04-methodology/evaluation.md](../04-methodology/evaluation.md)。

**第三，判断一个岗位是不是真 FDE，有一套可操作的标准，转岗前先学会用。** 来自 r/cscareerquestions 的一条判据被广泛转引：**看有没有 quota、OTE、commission 结构——有就是销售；看汇报线是给工程还是给销售/GTM；看职责重点是 demo 与促单还是生产部署；看合同签完你是不是就交接走人。** 同一线程的补充是「大约 40% 的『FDE 工程』岗只是换了标签的销售岗」（该数字为发帖人转述 Bloomberry 的说法，无一手出处，只当方向性判断）。完整词表与筛法见 [岗位与 JD](job-market-and-jds.md)。

```mermaid
flowchart TD
  Q1{"你现在每天<br/>写不写生产代码"}
  Q1 -->|写| P1["起点一：软件工程师<br/>补业务侧"]
  Q1 -->|不写| Q2{"你现在有没有<br/>一个真实业务场景<br/>和它的数据"}
  Q2 -->|有，是我自己公司的| P4["起点四：企业内部推动者<br/>补技术侧 + 组织侧"]
  Q2 -->|有，是客户的| P5["起点五：创业者 / 一人公司<br/>补交付纪律 + 定价"]
  Q2 -->|没有| Q3{"有没有<br/>行业或职能经验"}
  Q3 -->|有| P2["起点二：产品 / 业务 / 顾问<br/>补技术侧"]
  Q3 -->|没有| P3["起点三：应届生<br/>两侧都补，先造作品"]
```

## 起点一：从软件工程师转

**你已有的**：写生产代码、读别人的代码库、接系统、部署与排障。这一半是最难在短期内补出来的，也是 JD 里最不容妥协的一半。

**真正卡住你的三件事**，都不是技术问题：

1. **问不出真问题。** JD 里出现频率最高的能力表述就是这一条：滴滴「将模糊业务诉求转化为清晰的技术方案与交付计划」、聚宽投资「将模糊需求拆解为清晰的产品方案、交付路径和成功指标」、熵基「将模糊需求转化为清晰、可落地的技术需求清单」、优矩互动「理解不完整的业务需求」。措辞高度雷同说明这是行业共识的分水岭。
2. **划不清 AI 与人的边界。** 美团写「判断哪些环节适合交给 Agent、哪些留给人工」，高顿写「识别『AI 可介入 vs 人工兜底』的边界」，链家写「设计 AI 驱动或人机协同的新流程」。这不是技术判断，是对业务容错成本的判断。
3. **算不出账。** 滴滴「通过量化指标持续度量和呈现交付价值」，绿米联创「输出可量化的业务指标提升（如能耗降低率、运维效率提升率、用户满意度等）」。

海大集团的 JD 把这个转型说得最直白：「**如果你做了几年算法但越来越想靠近业务，这个岗位就是为你设计的**」，同时划了边界：「**你不是画原型的 PM，也不是只写论文的算法研究员——你是当场把业务问题翻译成可运行的 AI 方案、并对落地结果负责的人。**」

**最短补课路径（按顺序，不要跳）**

| 顺序 | 补什么 | 到哪里学 | 练成的标志 |
|---|---|---|---|
| 1 | 发现与定义：怎么问、问谁、怎么记 | [04-methodology/discovery-and-scoping.md](../04-methodology/discovery-and-scoping.md)；《The Mom Test》 | 能在一小时无 spec 的对话后，写出一份对方愿意签字的范围说明 |
| 2 | 干系人与数据权限 | [05-practice/stakeholders-and-data-access.md](../05-practice/stakeholders-and-data-access.md) | 能画出谁拍板、谁受损、谁管数据这三张脸 |
| 3 | Eval | [04-methodology/evaluation.md](../04-methodology/evaluation.md) | 能给一个 agent 建出评估集、写出 judge、定出阈值并解释为什么是这个数 |
| 4 | 算账 | [04-methodology/value-accounting.md](../04-methodology/value-accounting.md) | 能把「省了多少人时」换算成财务能对得上的口径 |
| 5 | 采纳与交接 | [04-methodology/deployment-and-adoption.md](../04-methodology/deployment-and-adoption.md)（主）、[04-methodology/build-and-mvd.md](../04-methodology/build-and-mvd.md)、[05-practice/first-30-days.md](../05-practice/first-30-days.md) | 能设计出「你撤了之后还在跑」的机制 |

技术侧要补的只有一样：**agent 工程栈的当代打法**。甲方 JD 点名的工具很集中——Teradyne 把 Claude Code / Cursor / OpenAI Codex / Gemini CLI 列为硬要求或加分项，EQ Bank 的 JD 直接写 `AI Models: Claude and other enterprise-approved LLMs`，MCP 出现在多份加分项里。中文侧上海链家的技能标签直接写「Claude Code / Cursor」，TCL 实业写「Spec Coding、Vibe Coding」。清单见 [06-toolbox/agent-dev-stack.md](../06-toolbox/agent-dev-stack.md)。

**第一个作品应该是**：把你现在公司里某个人每周要手工做三小时的活，做成一个跑在真数据上的 agent，让那个人真的用两周，然后拿出使用率和错误率。**难的不是造，是找到那个人并说服他用。**

## 起点二：从产品经理、业务、顾问转

**你已有的**：听得懂业务方言、能在组织里推动事情、会写文档和做汇报、知道怎么和不同层级的人说话。中国已经明确出现了不要求写代码的 FDE 岗位，这条路是被 JD 承认的。

- 金诃藏药《FDE（前线部署工程师）》：「**熟练使用各类主流 AI 工具，无需代码开发**，具备独立搭建内容处理、资料梳理 AI 工作流的能力」，要求背景是「2 年及以上内容整编、知识整理、文案编辑、资料数字化、文化科普、文职运营相关经验」。
- 涛汇地产《AI 业务落地负责人》：「【核心使命】**本岗位非纯代码开发岗**……您将作为技术与业务的『翻译官』」「技术定位（明确澄清）：**本岗位不需要手写 Django/Flask 后端或 React/Vue 前端**，重点考察利用前沿工具进行『业务落地』的能力」。
- 上海深度智联：「**我们不招传统的软件实施，也不招纯写代码的程序员**……FDE 是业务专家与 AI 能力的结合体，是『跨界翻译官』。一边能跟房企总裁讲清楚 AI 能做什么、不能做什么；另一边能跟技术团队说清楚业务逻辑，确保落地不跑偏。」该岗位另注明「不要求亲自写代码，但必须能看懂、能评审、能拍板」。

**真正卡住你的**：不是「不会写代码」，是**不会自己把东西造出来并对它的质量负责**。上面三份 JD 都没说不需要动手，它们说的是不需要手写框架代码——但都要求你能独立产出可用原型。一份猎聘上的《AI Captain / AI Business Partner / Internal Field Deployment Engineer》JD（上海，45-70K/月，8 年以上）把产品经理背景的准入条件写得最清楚：

> B. 产品经理背景（需满足以下条件）：有企业级产品、内部系统、B 端产品、数据产品、运营平台或自动化平台经验。**不是只做需求转述，而是能深入业务流程、重构流程并推动结果。** 有实际使用 AI Coding 工具推动 Agent、自动化工具或内部效率系统落地的经验。能够独立完成需求分析、流程设计、原型验证和效果评估。

同一份 JD 的技术门槛写的是：「**不要求是纯研发背景，但必须具备足够强的技术理解力和动手能力**」，并要求「能够与工程团队讨论 Agent 架构、系统集成、数据权限、日志、监控、评估和安全边界」。

**最短补课路径**

| 顺序 | 补什么 | 到哪里学 | 练成的标志 |
|---|---|---|---|
| 1 | 会用 AI 编码工具独立出活 | [06-toolbox/agent-dev-stack.md](../06-toolbox/agent-dev-stack.md) | 不找工程师帮忙，独立把一个带界面、带数据源的原型部署到别人能打开的地址 |
| 2 | 数据与接口的基本盘 | [06-toolbox/data-and-platforms.md](../06-toolbox/data-and-platforms.md)、[05-practice/stakeholders-and-data-access.md](../05-practice/stakeholders-and-data-access.md) | 看得懂表结构与字段口径，会调 API、会读日志、知道权限从哪来 |
| 3 | Eval | [04-methodology/evaluation.md](../04-methodology/evaluation.md) | 同起点一 |
| 4 | 上线与交接的工程约束 | [05-practice/demo-to-production.md](../05-practice/demo-to-production.md) | 能说清楚一个 demo 变成生产系统还差哪七件事 |

顾问出身的人有一条额外风险要处理：**FDE 的交付物形态和顾问不同。** 一条被高票认同的英文评论说得准确：「这里的『顾问』不是说你去做咨询。你的交付物形态和其他全职岗一样是『要把东西造出来』，**但你要承担更多责任、拥有更少权力**。」PPT 和方案在这个岗位上不构成交付。

**第一个作品应该是**：拿你最熟的那个业务流程，自己搭一个 agent 跑通它，然后把「哪一段 AI 做得比人好、哪一段必须留给人、为什么」写成一页纸。你的差异化不在代码，在这一页纸。

## 起点三：从应届生 / 在校生

**你已有的**：时间、学习速度、没有沉没成本。**你缺的**：几乎所有 JD 都写着 3–5 年或 5–10 年经验。这条路的现实结论是——**应届入口存在，但很窄，且集中在少数几类雇主**。

截至 2026 年 8 月 30 日的中文侧样本里，明确的应届与实习入口有：Shopee《【顶尖人才】27 届校招 前沿部署工程师》（北京/深圳，要求「国内外 Top 院校」）、字节跳动《FDE 实习生 - 飞书商业化》、商汤《FDE 实习生》（北京/上海/深圳三地同名岗）、腾讯《AI 前线部署工程师·FDE（深圳）》实习岗、上海艾方资产《AI 效率赋能实习生》。海外侧，Palantir 的 Deployment Strategist 历史上就是应届可进的岗位——一篇官方博客的作者 Sabine 就是 2019 年 12 月以应届生身份加入的。

也有专门为应届设计的培训型入口：Supervity 的 FDE Trainee Program（12 周）反向付费，培训期发津贴，本质是招聘漏斗；它的招生四步值得单独记下来，因为那基本就是应届生该准备的清单——**Apply（表单 + 作品集）→ Qualify（完成一份情景化的能力测试）→ Prove（15 分钟面试 + 5 分钟 micro-demo）→ Join**。

**最短补课路径**：不要按学科补，按「凑齐一次完整交付」补。

1. **先找到一个真实甲方。** 学校的行政流程、社团的报名统计、实验室的数据整理、家里生意的进销存——判断标准只有一个：**有一个不是你的人，每周真的要花时间做这件事。** 没有这个人，后面全是自嗨。
2. **走完发现 → 造 → Eval → 采纳 → 算账五步**，每一步都留下文字记录。方法见 [04-methodology/](../04-methodology/README.md)。
3. **补一门工程课**：Python + API + 一个 agent 框架 + 部署。选型见 [06-toolbox/agent-dev-stack.md](../06-toolbox/agent-dev-stack.md)，评测工具见 [06-toolbox/eval-tools.md](../06-toolbox/eval-tools.md)；免费的技能树可以用 roadmap.sh 的 Forward Deployed Engineer Roadmap 当自查表。
4. **把过程写出来。** 应届生唯一能压过工作经验的东西是「思考过程可见」。

**第一个作品应该是**：一个 5 分钟能讲完的 micro-demo，加一份写清楚「我一开始理解错了什么、后来怎么发现的」的复盘。Supervity 用 5 分钟 micro-demo 做入学筛选，说明这个格式在雇主那里是被认的。

## 起点四：从企业内部被指派做 AI 落地的人

这是截至 2026 年中国最大、也最容易被忽略的一条入口。你可能没有 FDE 这个头衔，但你已经在干这件事。

**你已有的，是别人最贵的东西**：业务上下文、内部信任、数据的实际去处、知道哪条流程是写在纸上的、哪条是只存在于某个老师傅脑子里的。海外的招生条件直接把这个当准入门槛——AI Makerspace 的 FDE 认证课明写：「在公司全职工作、准备好**从工作中带一个真实用例来**并每周迭代的工程师……如果你是创业者、顾问、大厂员工或目前待业，这门课**很可能不适合你**」。

**真正卡住你的两件事**：

1. **技术侧的动手能力。** 中国甲方内部 FDE 的技术底座是双轨的：头部走 Claude Code / Cursor / MCP / LangGraph，腰部走飞书 + Dify + 扣子。飞书生态在 JD 里出现的频率高于任何一个开源框架（万辰集团「依托飞书 SaaS 落地集团数字化转型」、新航道「熟练运用并推广飞书等 AI 工具赋能全国业务」、九阳豆业把「具有飞书效率先锋认证」写进加分项、绿米联创要求「打通与飞书/企微/钉钉的深度集成」）。**先按你公司真实在用的那一套补，不要照抄海外教材的技术栈。**
2. **组织侧的推动与教练能力**，这一条是中国 FDE 的定义性职能，海外教材里几乎没有。至少 17 家中国甲方把「教会同事用 AI」写进了工程师岗位职责，例如卫康医学「组织 AI 工具使用培训与赋能，提升全体员工的 AI 素养和实操技能」「创建和维护公司内部的 AI 应用知识库（如提示词模板、最佳实践案例）」；广州南顺「开展 AI 使用培训、**运营核心用户网络**，追踪 Agent 采用率与业务效果」；金诃藏药「输出标准化 SOP、操作手册、素材模板，赋能各部门高效使用 AI 工具」；银星智能「持续跟踪采用率……**对场景使用率负责**」。作为对照，乙方 FDE 的 JD 里这类表述一条都没有。

Mastercard 的 Director 级 FDE 岗把这件事写成了一句可以直接当 KPI 的话：**`Success is not measured by the number of agents you build. Success is measured by the number of teams that can build without you.`**

**最短补课路径**：把手上正在做的那件事，按 30/60/90 天的节奏重做一遍。技术底座怎么选见 [06-toolbox/agent-dev-stack.md](../06-toolbox/agent-dev-stack.md)，中国现场特有的约束（拍板文化、数据获取、信创与私有化、内部 FDE 的组织安排）见 [05-practice/china-specifics.md](../05-practice/china-specifics.md)，「教会同事用」这一段的方法见 [04-methodology/deployment-and-adoption.md](../04-methodology/deployment-and-adoption.md)。上文那份《AI Captain》JD 给出的三阶段目标可以直接当模板——

- **前 30 天**：深入 2–3 个业务部门做流程调研，输出业务流程诊断、AI 场景清单和优先级建议。
- **前 60 天**：选定 1–2 个重点场景，完成方案设计和 MVP，与业务方建立协作机制，推动至少一个 agent 进入真实业务试用，初步建立效果评估指标。
- **前 90 天**：推动至少一个 agent 形成**可复用样板**，输出复盘和**可复制方法论**，形成**可量化的效率提升或业务价值证明**。

**第一个作品应该是**：一份你自己公司的《AI 机会地图 + 优先级》，加一个已经在跑的场景，加一份采用率曲线。雄韬电源的 JD 描述的正是这份东西——「输出《产线 AI 机会地图与落地路线图》，向总经理汇报并推动立项」。

## 起点五：从创业者 / 一人公司

**你已有的**：端到端对结果负责的习惯、找客户和收钱的经验、没有内部流程的束缚。中文语境里已经有人明确把这两件事画上等号：公众号「一荔说 OPC」（王一荔）2026 年 8 月 25 日的文章写道，「**优秀的 OPC 超级个体天然具备 FDE 的基因**。他没有大公司可依赖，必须自己懂业务、自己搭工具、自己交付结果、自己维护客户关系。**一个 OPC 就是一个轻量级的 FDE。**」

**真正卡住你的**：不是能力，是**交付纪律与定价**。同一篇文章引用腾讯研究院报告给出的分界线很实用——「判断一个交付模式是什么，不看它进场的时候干什么，看它离场的时候留下什么」：只留一套系统、人走茶凉是**外包**；经验全在顾问脑子里、换个项目从零开始是**项目制咨询**；把踩过的坑、跑通的流程、验证过的参数沉淀成 Skill、模板、测试集、下一个客户直接复用，才是 **FDE**。

同时要接受一个反例：AI Makerspace 明确不收创业者与顾问，理由是这类学员没有一个稳定的内部场景可以每周迭代。**这提示了一人公司的真实短板——你有很多客户，但可能没有一个足够深的场景。**

**最短补课路径**：补的是商业结构不是技术。定价模式、第一个客户从哪来、合同与回款、与外包的分界线、平台与网络，全部单独写在 [一人公司与接单](solo-and-freelance.md)。技术侧按起点一或起点二的清单补。

**第一个作品应该是**：一个可以拿给下一个客户看的**参考交付**——同一类问题、同一套模板、第二次做只用一半时间。这就是上面那条「离场留下什么」的具体形态。

## 作品集：两件东西，缺一不可

投 FDE 岗的作品集和投工程岗不一样。工程岗看代码，FDE 岗看**你在不确定里做过什么判断**。所以要准备两件东西。

### 第一件：真实小项目（不是 demo）

判断一个项目「够不够真」，用四个不能作弊的问题：

| 问题 | 不合格 | 合格 |
|---|---|---|
| 数据是谁的？ | 公开数据集、自己造的假数据 | 一个真实组织的真实数据，哪怕是脱敏的一张表 |
| 谁在用？ | 只有我自己和评委 | 至少一个不是你的人，连续用过两周 |
| 有没有数字？ | 「效率大幅提升」 | 采用率、任务成功率、人工干预率、省下的人时，能报出具体数 |
| 你撤了还转吗？ | 我一走就没人用了 | 有人接手，有文档，有出问题时找谁的路径 |

范围要小。Palantir 的 AIP Bootcamp 对客户的数据要求是很好的刻度：报名前一到两周交「**基于工作流/用例的静态数据切片**」，另一家中国机构给出的规格更具体——「单一项目、单一问题」「一张表或几张表，几万行以内」「Excel、CSV、PDF 都可以，脱敏后再带来，附一份简单的字段说明」。**一张表、几万行、一个人的一件事，就足够做出一个能过面试的作品。**

### 第二件：交付病历

作品本身只证明结果，「交付病历」证明过程。它是一份按时间顺序写的记录，至少包含五段：

1. **一开始我以为问题是什么**，凭什么这么以为。
2. **我实际看到了什么**，谁说了哪句话让我改了主意（写清楚是会议室里听来的还是现场看到的）。
3. **我砍掉了什么**，为什么这一刀砍下去链路还是完整的。
4. **哪里失败了**，第一版为什么没人用，第二版改了什么。
5. **交出去之后发生了什么**，一个月后还有多少人在用。

写交付病历有一个直接的面试价值：几乎所有 FDE 面试都会考「说一个你判断错了然后纠正的例子」和「说一个你带来坏消息的例子」，病历就是这些答案的素材库。格式与例子见 [07-cases/case-template.md](../07-cases/case-template.md)。

## 五条常见弯路

1. **先考证再找项目。** Tesla 的 JD 直接写明课程、证书、教程不算数。证书能不能加分见 [课程与认证](courses-and-certifications.md)，但顺序不能反。
2. **技术栈照抄海外教材。** 如果你的目标是中国甲方，飞书 + Dify + 扣子这一层比 LangGraph 更接近日常工作环境；如果目标是厂商侧或外企，则反过来。先看目标岗位的 JD 点名了什么。
3. **只搜「FDE」三个字母。** 会同时漏掉大量甲方岗位、捞进大量消费电子行业的同名测试岗。词表见 [岗位与 JD](job-market-and-jds.md)。
4. **把 demo 当作品。** 上面那张四问表里，「谁在用」和「你撤了还转吗」是筛掉九成作品的两问。
5. **不问出口。** 转岗前问清楚这家公司过去两三年的 FDE 都去了哪些岗位。Nabeel Qureshi 在 Lenny 播客里口述 Palantir 把 FDE 当成产品经理的主要入口、不外聘大厂 PM（口述、二次转写，官网文字稿在付费墙后，见 [出口与下一站](exits-and-next-roles.md)），所以它的 FDE 有明确出口；一家没有出口设计的公司，三年之后你的简历会变成实施顾问。

## 延伸阅读

- [03-role/competency-model.md](../03-role/competency-model.md) — 完整能力模型，本页的补课清单是它的简化版。
- [03-role/hiring-bar.md](../03-role/hiring-bar.md) — 公司端的筛人标准。
- [05-practice/first-30-days.md](../05-practice/first-30-days.md) — 入职之后立刻要做的事。
- [01-lineage/debates-and-critiques.md](../01-lineage/debates-and-critiques.md) — 转行之前该看的反方意见。
- [The Mom Test（Rob Fitzpatrick）](https://www.momtestbook.com/) — 需求访谈的基本功，起点一与起点三最该补的一本。
- [roadmap.sh Forward Deployed Engineer Roadmap](https://roadmap.sh/forward-deployed-engineer) — 免费技能树，可当自查清单。

## 来源

1. Tesla《Forward Deployed Engineer, Energy》JD，Brookshire, TX，约 2026-08-26，LinkedIn，2026-08-30 抓取
2. Seaboard Foods《Forward Deployed Engineer - Solutions Delivery》《- Innovation》JD，Mission, KS，约 2026-08-25/26，LinkedIn，2026-08-30 抓取
3. Mastercard《Director, Forward-Deployed AI Engineer – AI Mobilization & Transformation》JD，Purchase, NY，$195,000–$323,000，约 2026-08-27，LinkedIn，2026-08-30 抓取
4. 广东海大集团《AI前沿部署工程师（FDE）》JD，猎聘，2026-08-30 抓取
5. 上海深度智联《地产AI数据知识专家（FDE方向培养）》及团队介绍，猎聘/51job，2026-08-30 抓取
6. 金诃藏药股份有限公司《FDE（前线部署工程师）》JD，猎聘，2026-08-30 抓取
7. 涛汇地产《AI 业务落地负责人》JD，2026-08-30 抓取
8. 《AI Captain / AI Business Partner / Internal Field Deployment Engineer》JD 全文，上海，45-70K/月，https://www.liepin.com/a/77771011.shtml ，2026-08-30 抓取
9. 滴滴《AI转型与效能提升负责人》《前向部署（FDE）专家》、美团《CatPaw FDE 工程师》、上海链家《智能应用工程师（FDE）》、TCL实业《FDE 工程师》、聚宽投资《FDE / Forward Deployed Engineer》、绿米联创《FDE专家》、熵基律动《前端交付经理（FDE)》JD，BOSS直聘，2026-08-30 抓取
10. 卫康医学《AI应用专员/推广经理》、广州南顺《AI 应用与赋能负责人》、银星智能《高级AI应用工程师（制造业FDE方向）》、雄韬电源《FDE 工程师》、万辰集团《数字化 AI 赋能工程师》、九阳豆业《AI应用与解决方案工程师（FDE方向）》JD，BOSS直聘/领英/猎聘，2026-08-30 抓取
11. Teradyne《Forward Deployed Engineer, AI Enablement》、EQ Bank《Forward Deployed AI Engineer》JD，LinkedIn，2026-08-30 抓取
12. Shopee《【顶尖人才】27届校招 前沿部署工程师》、字节跳动《FDE实习生 - 飞书商业化》、商汤《FDE实习生》、腾讯《AI前线部署工程师·FDE（深圳）》，BOSS直聘，2026-08-30 抓取
13. Supervity，*FDE Trainee Program*，https://www.supervity.ai/fde-trainee-program ，2026-09-01 抓取
14. AI Makerspace，*The AI FDE Certification* 录取条件，https://maven.com/aimakerspace/ai-fde-certification ，2026-09-01 抓取
15. Palantir，*AIP Bootcamp*，https://www.palantir.com/bootcamp/ ；合作伙伴 PVM 公布的准备清单，https://blog.pvmit.com/pvm-blog/palantir-platform-bootcamp-guide ，2026-09-01 抓取
16. Palantir 官方博客 Sabine，*A Day in the Life of a Palantir Deployment Strategist*，2022-03-08，https://blog.palantir.com/a-day-in-the-life-of-a-palantir-deployment-strategist-951cb59a5a96
17. r/cscareerquestions，*Forward deployed engineering jobs are up 1165% but there's a catch*，2025-11-20 发布，2026-08-30 读数；及 u/Dry_Fly_7265 评论（153/149 赞）
18. 公众号「一荔说OPC」（王一荔）《你招的不是FDE，是月薪十万的外包》，2026-08-25 12:46
19. 启盟科技 FMClaw™ 加速营行前准备与数据规格，https://www.aipm.cn/workshop ，2026-09-01 抓取
20. Lenny's Newsletter / Podcast，*How Palantir built the ultimate founder factory*（对谈 Nabeel Qureshi），https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi
