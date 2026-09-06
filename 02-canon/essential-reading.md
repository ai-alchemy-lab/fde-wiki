---
title: 必读原典（注解书单）
updated: 2026-09-06
---

# 必读原典（注解书单）

> 给想系统读一遍 FDE 领域一手材料的人。收录 34 篇单篇材料，按「一手源头 → 定义与边界 → 商业论述 → 数据与市场 → 媒体定性 → 2026 新论述 → 中文材料」排列。每篇给作者、日期、链接、核心论点、适合谁读、评级。成书见 [books.md](books.md)，播客与视频见 [podcasts-videos.md](podcasts-videos.md)。

## 怎么用这一页

**评级三档。** ★必读 = 不读会缺一块骨架；☆推荐 = 补一个具体侧面，按需读；○选读 = 有价值但可替代，或证据较弱。评级是对「想做 FDE 的中文读者」而言的，不是对文章质量的绝对判断。

**「适合谁读」对应 [../00-start/reader-roadmaps.md](../00-start/reader-roadmaps.md) 的五类读者**：转行工程师、业务人/产品经理/顾问、应届生、企业内部推动者、想做 AI 交付生意的创业者。

**传播数据的说明。** 少数条目标了 Hacker News 分数或视频播放量，用途只有一个——判断这份材料在英文圈的影响力有多大，从而判断你在别处看到的转述有多大概率源自它。数据抓取时间统一标注，不代表当前值。

---

## 一、一手源头：Palantir 内部人与官方文本

这一组是整个领域的地基。后面所有的框架、比喻、争论，追到底基本都指回这七篇。

### 1. Nabeel Qureshi《Reflections on Palantir》★

- **作者**：Nabeel S. Qureshi，2015–2023 年在 Palantir 做 FDE 近 8 年，后离职做独立研究与写作
- **日期**：2024 年 10 月（Palantir 刚进入标普 500 之际）
- **链接**：https://nabeelqu.co/reflections-on-palantir/ ｜镜像 https://nabeelqu.substack.com/p/reflections-on-palantir ｜[HN 讨论](https://news.ycombinator.com/item?id=41855006)（482 分 / 581 评论，2024-10-16 发布，数据抓取于 2026-08-30）

**核心论点**：Palantir 把工程师分成两类——FDE 每周三到四天驻在客户现场（工厂、医院、情报机构），只为眼前这一个问题端到端地造；PD（Product Development）工程师留在总部，把 FDE 反复造的轮子抽象成通用组件。速度和规模化由两拨人分别负责，两头都不牺牲。作者认为公司真正在做的事叫「数据集成」，难点只有一小半是技术（PDF、烂格式），一大半是组织政治——数据看门人靠垄断访问权证明自己存在的价值，一个八到十二周的试点，光拿数据就可能耗掉全部时间。Palantir 的解法是把安全做成敲门砖而不是障碍：在集成层内建角色权限、行级策略、审计日志，让数据接入之后反而更安全。方法论的根子是 Tyler Cowen 那句「稀缺的是上下文」。他还给了一个常被引用的对比：每一届 YC 里 ex-Palantir 创始人通常比 ex-Google 多，尽管 Google 员工规模是 Palantir 的约 50 倍。

**注意**：作者在文中声明自己持有 PLTR 股票。文章写于股价高位，叙事偏正面。

**适合谁读**：所有人。这是唯一一篇不读会明显缺料的材料。转行工程师重点读「Forward Deployed」和「Secrets」两节，创业者重点读文化与「创始人工厂」两节。

**中文导读**：[fde-arsenal/01-原典/01-Nabeel-Palantir八年反思.md](https://github.com/ai-alchemy-lab/fde-arsenal/blob/main/01-原典/01-Nabeel-Palantir八年反思.md)（任鑫，CC BY 4.0）。

### 2. Palantir《A Day in the Life of a Palantir Forward Deployed Software Engineer》★

- **作者**：Palantir 官方博客，对一位化名 Brian 的 FDSE 的问答式访谈
- **日期**：2020-11-02
- **链接**：https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1

**核心论点**：FDSE 在内部叫 Delta，是嵌进客户组织里的软件工程师，把 Foundry 和 Gotham 配置改造成解决客户具体问题的方案。全文最值得记的是一个公式：传统软件工程师是「一个能力服务很多客户」（one capability, many customers），FDSE 是「一个客户叠加很多能力」（one customer, many capabilities）。FDSE 和咨询顾问的区别在于手上有现成平台，大部分零件开箱即用，精力花在组合功能架构和加「独家配方」上，而不是每个客户从零攒一套。文中也明确：一线岗位照样要做工程评审、code review、部署优化和生产监控，纪律不打折。

**适合谁读**：所有人，尤其是「FDE 是不是就是实施顾问」这个问题没想清楚的人。应届生读它可以对上岗第一年的日常有具体预期。

### 3. Palantir《A Day in the Life of a Palantir Deployment Strategist》★

- **作者**：Palantir 官方博客，作者 Sabine，2019 年 12 月以应届生身份入职，写作时是横跨多个工业领域的 pilot lead
- **日期**：2022-03-08
- **链接**：https://blog.palantir.com/a-day-in-the-life-of-a-palantir-deployment-strategist-951cb59a5a96

**核心论点**：Deployment Strategist（部署策略师，内部代号 Echo）负责的是「问题定义」那一半——深度嵌入客户，一起设计业务的数字孪生和 workflow，再和 Delta 一起把它实现。这篇的价值在于它证明了一件事：Palantir 从来不是把 FDE 当一个岗位，而是把「懂业务的人」和「写代码的人」拆成两个可分别招聘、分别培养的角色。中文圈把 FDE 讲成一个全能超人，很大程度上是漏掉了这篇。

**适合谁读**：业务人、产品经理、顾问背景想转的人（这是你的入口，不是 FDSE）；企业内部推动者（这是拆岗位的依据）。

### 4. Palantir《Dev versus Delta: Demystifying Engineering Roles at Palantir》★

- **作者**：Bruno Pontes Soares Rocha 博士，Palantir 工程师招聘负责人
- **日期**：2019-04-08
- **链接**：https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87

**核心论点**：Dev 属于 Product Development，端到端拥有一个平台组件，代码服务于很多客户很多场景；Delta 属于 Business Development，把平台部署到客户那里，做的工程与技术工作显著多于顾问。「Delta」这个代号来自 Palantir 早期用北约字母表给 Business Development 的各个小组命名的习惯。这是本库术语口径的一手依据。

**适合谁读**：所有人，作为术语校准。写文章、做课件、招人写 JD 之前先对一遍这里的定义。

### 5. Palantir《Deploying Full Spectrum AI in Days: How AIP Bootcamps Work》★

- **作者**：Palantir 官方博客
- **日期**：2023-10-12
- **链接**：https://blog.palantir.com/deploying-full-spectrum-ai-in-days-how-aip-bootcamps-work-21829ec8d560

**核心论点**：AIP Bootcamp 承诺参与者一到五天内从零做出一个真实用例，同时是销售动作、培训动作和交付动作。六条设计原则里最有价值的两条：其一，因为平台预集成了随机性的基础模型、确定性的企业数据与工具、专家反馈闭环，参与者 100% 的时间花在创造价值上而不是攒零件上——这是对「企业 AI 项目前六个月都在搭基建」的直接反击；其二，企业 AI 的分水岭在于事件驱动的自动化而不是对话框，当 prompt 的触发源从用户输入变成经 Ontology 翻译的真实世界事件，人们的野心会变得完全不同。文末列了十一类用例方向，可以直接当 FDE 的题库。

**适合谁读**：想做 AI 交付生意的创业者（这是获客形态的样板）、企业内部推动者（这是「第一仗怎么打」的参考）。

### 6. Ted Mabrey《Sorry, that isn't an FDE》☆

- **作者**：Ted Mabrey，Palantir Global Head of Commercial
- **日期**：2024-09-20
- **链接**：https://tedmabrey.substack.com/p/sorry-that-isnt-an-fde （189 shares / 22 restacks，抓取于 2026-08-30）

**核心论点**：正宗性之争的起点。原话是「他们没打算把自己的利益和客户对齐，结果只抄到了形，没抄到神」。判据不在驻不驻场，而在利益是否与客户结果绑定。

**适合谁读**：企业内部推动者、创业者。看别人的 FDE 团队真假时，这是第一把尺。

### 7. Shyam Sankar《The Primacy of Winning》☆

- **作者**：Shyam Sankar，Palantir CTO，2006 年以第 13 号员工加入
- **日期**：【待核实】首发于 Pirate Wires，公开传播集中在 2024–2025 年
- **链接**：https://www.piratewires.com/p/primacy-of-winning-shyam-sankar-palantir

**核心论点**：高绩效工程团队是文化的下游产物，而一种文化能不能立住，取决于它有没有内化「赢的优先性」。文中的一句被印在内部周边上：不断问自己「我在赢吗？」如果答案是肯定的，别的都不重要，混乱可以忍，痛苦可以忍。这篇不直接讲 FDE，但它是 Palantir 组织侧的自我陈述，解释了为什么这套模式能承受长期高强度的现场作业。Sankar 另一句被 a16z 合伙人 Sarah Wang [转述](https://x.com/sarahdingwang/status/2087314848627716472)的话在英文圈流传极广：「FDE 吃进痛苦，拉出产品。」

**适合谁读**：企业内部推动者、创业者。读的时候留意这是一份带强烈价值主张的文本，不是中立描述。

---

## 二、定义与边界

这一组回答「它到底是什么、不是什么」。争论比共识多，这是好事——把各方的判据摆出来比给一个定义有用。

### 8. Gergely Orosz《What are Forward Deployed Engineers, and why are they so in demand?》★

- **作者**：Gergely Orosz，The Pragmatic Engineer 主理人
- **日期**：2025-08-12
- **链接**：https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers ｜[HN 讨论](https://news.ycombinator.com/item?id=48900432)（106 分 / 98 评论）

**核心论点**：目前英文圈最中立、最常被当作标准答案引用的一篇。FDE 在「嵌入客户团队」和「回到核心产品团队」之间轮转，工作是软件、销售与平台工程的混合，通常 25%–50% 的时间在客户现场。他给出的关键区分是：FDE 与解决方案架构师、售前工程师的差别在于 FDE 会实质性地贡献核心产品代码，而不只是做客户侧实现。文中还指出这个角色 2010 年代初起源于 Palantir，且 Palantir 在 2016 年之前雇的 FDE 多于传统软件工程师。这篇被反复投到 Hacker News 至少六次，说明「这个词到底是什么」的需求是持续的。

**适合谁读**：所有人。两小时读法的第一篇。

### 9. Barry McCardel《Understanding Forward Deployed Engineering》★

- **作者**：Barry McCardel，Hex 联合创始人兼 CEO，前 Palantir Deployment Strategist（约 5 年）
- **日期**：2024 年 11 月首发，2026-02-10 更新
- **链接**：https://www.barry.ooo/posts/fde-culture （投到 Hacker News 时的原标题直译为《「前向部署工程」，以及你多半不该做这件事》）

**核心论点**：唱衰派的权威文本。FDE 和咨询顾问的区别不在驻场，在预期产出和商业模式——顾问交付建议和工时，FDE 交付可复用的产品能力。他对模仿者的警告很直接：「因为听着酷就给现场团队换个头衔是一回事，真建起『前向部署』文化是另一回事」；「你在花钱让前 1% 的工程师满世界飞、写定制软件，而且事先没有变现方案」。

**适合谁读**：创业者与企业内部推动者必读（这是最便宜的止损）；求职者读它可以学会在面试里问出对方到底有没有想清楚。

### 10. Natalie Meurer《The Dirty Secret of Forward Deployed Engineering》★

- **作者**：Natalie Meurer，Sierra 的 Head of Agent Engineering（Financial Services and TMT），带一支 120 人以上的全球工程团队；2016–2021 在 Palantir 做过 Civil Liberties Software Engineer 与 Privacy Engineering Lead，她自述这五年里「同时也是一名 forward deployed engineer」，FDE 是其中一部分角色而非全部
- **日期**：AI Engineer World's Fair 2026 现场演讲，2026-06-30；录像 2026-07-28 上线，16 分 49 秒
- **链接**：https://www.youtube.com/watch?v=Byv311hdoHE （11,094 播放 / 261 赞，抓取于 2026-08-30）

**核心论点**：她开场就抛出「肮脏秘密」——forward deployed engineering 不存在，这个词被用来描述太多东西，以至于今天基本什么都不指；但它又差不多是 AI 领域最热的工作，而这不重要。最有价值的三层：一，2016 年 Palantir 的 JD 开头写的不是技能栈而是「位置」，实践中 FDE 最初更像 DevOps，她的入职项目就是把软件部署到一台 EC2 实例上；二，「没有被集成进数据的数据集成软件，就像一家什么都不放的电影院」——这是本领域最好的一个比喻；三，判断你是不是真 FDE 的试金石是定价模式：按席位定价意味着结果几乎无法归因到产品，而 agent 把行业推向按用量、进而按结果定价，「如果 FDE 能贡献产品，同时定价越来越按结果算，那你到底怎么保证那个结果？这才是真正的 forward-deployed engineering」。

**适合谁读**：所有人，尤其是已经读过前面几篇、开始觉得定义混乱的人。这篇是把混乱本身讲清楚的那一篇。

**形式提醒**：这是演讲不是文章，详情见 [podcasts-videos.md](podcasts-videos.md)。

### 11. Marty Cagan《Forward Deployed Engineers》☆

- **作者**：Marty Cagan，Silicon Valley Product Group 创始人，《Inspired》作者
- **日期**：2025-09-17
- **链接**：https://www.svpg.com/forward-deployed-engineers/

**核心论点**：把 FDE 收编进「产品发现」的正统叙事——这不是新物种，是产品发现在企业场景下的一种组织形态。他给出「转岗值不值」这个母题最有力的一条论据：在这个模式里干成过的人，后来在产品、产品领导和创业上的成材率高得离谱。

**适合谁读**：产品经理背景想转的人；对「这是不是又一个营销新词」有疑虑的人。

### 12. Daniel Porras Reyes《Why 95%+ of Startups Get the Forward Deployed Engineer Role Completely Wrong》☆

- **作者**：Daniel Porras Reyes，Flybridge Capital
- **日期**：【具体日期待核实】，2026 年上半年
- **链接**：https://www.flybridge.com/ideas/the-bow/why-95-of-startups-get-the-forward-deployed-engineer-role-completely-wrong ｜[HN](https://news.ycombinator.com/item?id=49136880)

**核心论点**：算账派。一名 FDE 的全成本每年 22 万到 40 万美元，作者主张只有约 5% 的创业公司真的该招 FDE——客单价、产品成熟度、可复用性三个条件不满足就不该招。这是对 a16z「用毛利换护城河」那一路论述的必要对冲。

**适合谁读**：创业者、企业内部推动者。做预算之前读。

### 13. Milos Mandic《What FDEs Actually Do All Week》☆

- **作者**：Milos Mandic，FDE Hub 主理人
- **日期**：2025-12-09
- **链接**：https://www.fdehub.org/p/what-fdes-actually-do-all-week

**核心论点**：一周十个客户、五十小时、大量上下文切换的亲历流水账。传播数据一般，但两句话质量极高：「PoC 是魔术，生产环境是通下水道」；「这份工作与其说是造 AI 系统，不如说是把生意理解到足以知道该造什么」。

**适合谁读**：应届生和想转行的人，用来对齐日常预期。

### 14. Wikipedia《Forward Deployed Engineer》○

- **日期**：词条持续更新，2026-06 前后进入 Hacker News 视野
- **链接**：https://en.wikipedia.org/wiki/Forward_Deployed_Engineer

**核心论点**：一个岗位火到有独立维基词条本身就是信号。内容偏薄，事实密度低于上面任何一篇，价值在于给不熟悉的人一个零门槛入口和一份外部链接清单。

**适合谁读**：需要向老板或家人一句话解释这是什么的人。

---

## 三、投资机构与商业论述

这一组负责生产框架和话术。读的时候记住：它们服务于投资组合，论证方向是「你应该这么干」，不是「事实如此」。

### 15. Joe Schmidt《Trading Margin for Moat: Why the Forward Deployed Engineer Is the Hottest Job in Startups》★

- **作者**：Joe Schmidt，a16z 企业软件投资
- **日期**：2025-06-04
- **链接**：https://a16z.com/services-led-growth/

**核心论点**：给 CFO 视角的人一个「允许亏毛利」的理由——用短期毛利换长期护城河，因为在客户现场沉淀下来的 Context 和工作流才是竞争壁垒。文中那句比喻是全套 FDE 内容里复用率最高的一句：「企业买 AI 就像你奶奶拿到一台 iPhone：她想用，但得你替她装好。」你在中文圈看到的大部分同类比喻都源自这里。

**适合谁读**：创业者、企业内部推动者。也推荐给所有人——因为你迟早会在别处遇到这句话的转述，知道出处能省很多误会。

### 16. Gordon Ritter & Kyle Murphy《AI Models Are The Gold, Forward-Deployed Engineers Are The Gold Miners》☆

- **作者**：Gordon Ritter（创始合伙人）、Kyle Murphy，Emergence Capital
- **日期**：2025-07-25
- **链接**：https://www.emcap.com/thoughts/ai-models-are-the-gold-forward-deployed-engineers-are-the-gold-miners

**核心论点**：「造护城河的是人，不是模型。」标题即论点。文中引 BCG「74% 的公司做不大 AI 价值」与 McKinsey「只有 1% 的公司达到 AI 成熟」作为需求侧证据。这两个数字的原始报告口径请到 [industry-reports.md](industry-reports.md) 核对再引用。

**适合谁读**：需要给内部立项写论证材料的人。

### 17. Tom Hollands《Forward-deployed Job Titles》☆

- **作者**：Tom Hollands，a16z Growth Marketing Partner
- **日期**：2026-01-27
- **链接**：https://a16z.com/forward-deployed-job-titles/

**核心论点**：元层选题——不讲 FDE 是什么，讲「命名权」本身是一种手段。「职位名称是把你想看到的改变模因成现实的有效工具」；「如果你公司在这件事上是早行动者，你就握着这份力量，如果你是第一个，这个词就是你的」。这篇解释了 2026 年为什么突然出现一堆「forward deployed 某某」的头衔。

**适合谁读**：企业内部推动者（你要给这批人起什么名字）、做内容和品牌的人。

### 18. Julien Bek《Services: The New Software》○

- **作者**：Julien Bek，Sequoia Capital
- **日期**：2026-03-05
- **链接**：https://sequoiacap.com/article/services-the-new-software

**核心论点**：下一家万亿美元公司会是一家伪装成服务公司的软件公司。核心区分是 copilot（卖工具）与 autopilot（卖结果）：从「外包出去的、智力密集的任务」入手，随着 AI 复利再向「内部的、判断密集的工作」扩张。

**诚实说明**：这篇全文并未出现 forward deployed engineer 一词。它被大量 FDE 文章引用为「服务即软件」的宏观论据，但那是后来者的接驳，不是原文的主张。引用时请勿声称 Sequoia 在谈 FDE。

**适合谁读**：创业者。想清楚商业模式再想岗位设置。

---

## 四、数据、薪酬与市场

这一组是数字的源头。中文圈流传的 FDE 数字基本都来自这五份，回原文核口径是最省事的防坑动作。

### 19. Henley Wing Chiu《What I learned analyzing 1K forward deployed engineer jobs》★

- **作者**：Henley Wing Chiu，Bloomberry 创始人（招聘数据分析）
- **日期**：2025-11-18 发布，2026-01-25 更新
- **链接**：https://bloomberry.com/blog/i-analyzed-1000-forward-deployed-engineer-jobs-what-i-learned/

**核心论点**：招聘数据这一路的源头，几乎所有后续 FDE 文章的数字都间接来自这里。要点包括：岗位基本薪资中位数约 173,816 美元；约 70% 的岗位提供股权；0% 的岗位带销售配额（这条最重要——它是「FDE 不是售前」的硬证据）。

**适合谁读**：求职者、要写 JD 的人。读的时候注意样本全是英文岗位，不能直接推到中国市场；中国岗位普查见 [../08-career/job-market-and-jds.md](../08-career/job-market-and-jds.md)。

### 20. Perspective AI《State of Forward Deployed Engineering 2026: Survey of 1,500 FDEs》★

- **作者**：Perspective AI Team（商业机构，用报告获客）
- **日期**：2026-05-18
- **链接**：https://getperspective.ai/blog/state-of-forward-deployed-engineering-2026-survey-report-1500-fdes

**核心论点**：目前样本最大的一份从业者调研——2026 年 2 至 4 月调研 1,500 名 FDE，覆盖 154 家公司（38% 前沿实验室、34% 成长期应用 AI 公司、19% 上市或企业软件厂商、9% 后期种子轮）。对能力模型最有用的三组数字：时间分配为 47% 面向客户、31% 写代码、22% 内部协调；96% 使用 agentic 编码工具、91% 用 notebook、81% 用基础设施即代码；只有 6% 主要做全新产品，64% 是把已有产品做大量定制后部署。另有 48% 的成长期 AI 公司还没有正式的 FDE 职能。

**注意**：这是商业机构的自选样本调研，不是随机抽样，薪酬部分含股权估值假设。引用时要带口径。

**适合谁读**：所有人。能力模型见 [../03-role/competency-model.md](../03-role/competency-model.md)。

### 21. Perspective AI《The 2026 Forward Deployed Engineering Compensation Report: What 1,200 FDEs Earn》☆

- **日期**：2026-05-21
- **链接**：https://getperspective.ai/blog/2026-forward-deployed-engineering-compensation-report-1200-fdes

**核心论点**：薪酬这条流量线的主源。两个被反复搬运的判断：前沿实验室在同级别上付的总包是 Palantir 经典 FDSE 岗位的 2.0–3.5 倍，差距几乎全在股权；股权占总包的比例在市场顶端已从 2024 年的 35%–45% 升到 55%–70%。

**适合谁读**：求职者。**不要直接把美元数字搬到中文语境**——中国的 FDE 变现路径与美国不同，见 [../03-role/compensation-and-market.md](../03-role/compensation-and-market.md)。

### 22. MIT NANDA《The GenAI Divide: State of AI in Business 2025》（「95% 试点失败」报告）★

- **作者**：MIT Project NANDA（Aditya Challapally、Chris Pease、Ramesh Raskar、Pradyumna Chari）
- **日期**：2025 年 7 月发布，2025 年 8 月经 Fortune 报道后大范围传播
- **链接**：报告 PDF https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf ｜[HN 讨论](https://news.ycombinator.com/item?id=44941118)（230 分 / 167 评论）

**核心论点**：企业约 95% 的生成式 AI 试点没有带来可衡量的损益影响。这不是 FDE 内容，但它是全部 FDE 内容的需求方——先有「95% 死了」，才有「所以你需要 FDE」。这个数字被引用的次数远多于被阅读的次数，请务必回原文看它的样本和「失败」的定义（报告自己的定义是「用户或高管认为产生了明显且持续的生产力或损益影响」，判据是主观陈述而非财务数据）。逐条口径、方法与争议见 [industry-reports.md](industry-reports.md) 第一节。

**适合谁读**：所有要写论证材料的人。**引用纪律**：不要拿它直接说中国的事，样本是美国企业。

### 23. HFS Research《Stop treating FDE as optional: Your AI Flywheel will not spin without it》☆

- **作者**：Phil Fersht（CEO）、Saurabh Gupta（研究总裁），HFS Research
- **日期**：2026-03-09
- **链接**：https://www.hfsresearch.com/research/fde-optional-ai-flywheel-spin/ ｜[HN](https://news.ycombinator.com/item?id=47951082)（24 分 / 36 评论）

**核心论点**：IT 服务业分析机构给企业买方的话术。「93% 的企业卡在 AI 试点炼狱里」；「大模型负责加速，FDE 负责落地。没有后者，前者是负债不是资产」。价值在于它是从传统 IT 服务业视角写的，能看出咨询与外包行业怎么理解这件事。

**适合谁读**：企业内部推动者、在乙方公司做交付的人。

---

## 五、媒体定性与反转

### 24. Financial Times《The new hot job in AI: forward-deployed engineers》☆

- **日期**：2025-11-02
- **链接**：https://www.ft.com/content/91002071-7874-4cb7-9245-08ca0571c408 （付费墙）

**核心论点**：定性时刻——主流财经媒体一发，这个词就从技术圈黑话变成了一个职业选择。后续几乎所有培训机构引用的「800% 增长」都指向这篇。

**注意**：正文在付费墙后。如果你要引用「800% 增长」，请先设法看到原文的口径（时间窗、数据源），否则只能写「据 FT 报道」。

**适合谁读**：需要向非技术背景的决策者解释「这不是小圈子自嗨」的人。

### 25. The New Stack《Why OpenAI and Anthropic are hiring forward deployed engineer teams》★

- **作者**：Oluwadamilola Oshungboye
- **日期**：2026-05-28
- **链接**：https://thenewstack.io/forward-deployed-engineers-ai/

**核心论点**：把「Palantir 模式」和「前沿实验室为什么要抄」这条线接上的科普 deepdive。前沿实验室发现模型能力和企业可用之间隔着数据、流程、合规与组织政治，而这段距离卖 API 是跨不过去的。

**适合谁读**：所有人。这是从 Palantir 叙事过渡到 2025–2026 叙事的桥。

**中文导读**：[fde-arsenal/01-原典/04-NewStack-OpenAI和Anthropic为何建FDE团队.md](https://github.com/ai-alchemy-lab/fde-arsenal/blob/main/01-原典/04-NewStack-OpenAI和Anthropic为何建FDE团队.md)。

### 26. The New Stack《Forward deployed engineer is AI's hottest job as OpenAI and Google race to hire. Here's how to become one.》☆

- **作者**：Matthew Burns【署名待核实，Wikipedia 引用为 Burns】
- **日期**：2026 年【具体日期待核实】
- **链接**：https://thenewstack.io/forward-deployed-engineer-fde-openai-google/

**核心论点**：2026 年这一波扩张的事实汇总——OpenAI 成立 Deployment Company（一笔 40 亿美元级别的投入，围绕给企业配 FDE 展开），次日 Google Cloud CEO Thomas Kurian 在 LinkedIn 上招同类岗位，Google Cloud 当时挂出 59 个相关岗位并称计划招数百人。文章后半是转行路径。

**适合谁读**：求职者、想知道「这波到底有多大」的人。事件时间线见 [../01-lineage/README.md](../01-lineage/README.md)。

### 27. TechCrunch《Forward-deployed engineers are the AI industry's latest talent obsession》☆

- **作者**：Rebecca Bellan
- **日期**：2026-07-30
- **链接**：https://techcrunch.com/2026/07/30/forward-deployed-engineers-are-the-ai-industrys-latest-talent-obsession/

**核心论点**：数字全是钩子——全美只有约 2,000 名工程师有能力真正交付出 AI 投资回报；年初只有 5%–10% 的公司打算招 FDE，到第二季度变成 70%；大型咨询公司需要把 FDE 人头翻 10 倍。这些数字来自受访方（多为招聘与咨询机构），属于业内估算而非普查，引用时要说明。

**适合谁读**：写内容、做市场判断的人。

### 28. WSJ CIO Journal《The Hottest Job in Tech Isn't Very Glamorous》○

- **日期**：2026 年 7 月
- **链接**：https://www.wsj.com/cio-journal/the-hottest-job-in-tech-isnt-very-glamorous-dc29ab3e （付费墙）

**核心论点**：反转叙事的开始——同一个主流财经媒体体系，从 2025 年 11 月的「新热门工作」讲到 2026 年 7 月的「其实不光鲜」。差旅、加班、被两头夹的现实开始进入主流报道。

**注意**：正文在付费墙后，本库未取到全文，标题与时间点由搜索结果与 Hacker News 投稿双向印证。**证据强度：弱。**

**适合谁读**：正在考虑转行、只看到光鲜面的人。反面材料见 [../05-practice/anti-patterns.md](../05-practice/anti-patterns.md)。

---

## 六、2026 年新论述：AI 会不会把 FDE 吃掉

2026 年这个领域最大的新问题是：编码 agent 越强，FDE 是不是就越不需要？下面两篇都站在「不会」这一侧，一篇从用工需求反驳，一篇把它升维成劳动分工转移。截至 2026 年 9 月，本库未找到同等质量的正面唱衰长文，这是本节的缺口；相邻的怀疑论述见第 9、12 条与 [../01-lineage/debates-and-critiques.md](../01-lineage/debates-and-critiques.md)。

### 29. Aman Gour《Every Forward Deployed Engineer Just Got Promoted》☆

- **作者**：Aman Gour，FurtherAI 联合创始人兼 CEO
- **日期**：2026-08-17
- **链接**：https://www.furtherai.com/blog/every-forward-deployed-engineer-just-got-promoted ｜[HN](https://news.ycombinator.com/item?id=49339650)

**核心论点**：对「AI 会取代 FDE 吗」的正面反驳。「把 FDE 的活自动化，不等于少招 FDE。我们在多招。」「未来的 FDE 不再是把客户需求编译成可用流程的那台人肉编译器」——工作重心从实现上移到问题定义、Context 提取和结果保证。

**适合谁读**：正在犹豫要不要转的人；正在设计培养体系的人（这条决定了课程重心放在哪）。

### 30. Scott Werner《Here Comes (Forward Deployed) Everybody》○

- **作者**：Scott Werner，Works On My Machine
- **日期**：2026-05-17
- **链接**：https://worksonmymachine.ai/p/here-comes-forward-deployed-everybody ｜[HN](https://news.ycombinator.com/item?id=48171942)

**核心论点**：把 FDE 从「一个岗位」升维成「一次劳动分工转移」。「我们不再交付软件给你了，我们交付造软件的原材料。」论述性强、证据少，当观点读，别当事实引。

**适合谁读**：喜欢从产业结构层面想问题的人。

---

## 七、中文材料

中文世界目前系统性材料不多，但增长很快。下面四项是截至 2026 年 9 月最值得读的。批评性视角与更完整的中文生态见 [../01-lineage/README.md](../01-lineage/README.md)。

### 31. 范冰《FDE4.AI》开源手册 ★

- **作者**：范冰（《增长黑客》作者，ZengZhang.AI 创始人）
- **日期**：2026 年（配套付费课程于 2026-08-26 上线）
- **链接**：https://fde4.ai ｜GitHub 仓库 https://github.com/xdash/FDE-the-Guidance-Book-of-Forward-Deployed-Engineer

**核心论点**：截至 2026 年 9 月中文世界最系统的 FDE 手册，全文免费开源。八章按交付生命周期排列：崛起 → 解对问题 → 赢得客户 → 激活部署 → 保住续约 → 扩大营收 → 规模化复制 → 完整案例，另有自序、职业伦理跋和三个附录。它的章节结构本身就是一份方法论目录，可以直接拿来对照自己的交付流程查漏。

**适合谁读**：所有中文读者。这是「一个周末」读法里的中文全景那一份。

**重复收录说明**：这份材料是手册形式，按本章「分界线是形式」的约定，逐章拆解与读法放在 [books.md](books.md#六中文语境本地适配)，本条只保留单篇视角的索引，不要把两处当成两份材料。

**读法建议**：先读第一章和第八章（论述 + 案例），中间六章按你当前卡在哪一站选读。与本库 [交付生命周期](../04-methodology/delivery-lifecycle.md) 的分站对照着看，能看出两套框架在「Eval 由谁定」这一站（见 [evaluation.md](../04-methodology/evaluation.md)）的分歧。

### 32. 海外原典的中文深度导读（[fde-arsenal / 01-原典](https://github.com/ai-alchemy-lab/fde-arsenal/tree/main/01-原典)）☆

- **作者**：任鑫（公众号「AI 炼金术」作者）
- **日期**：2026 年，持续更新
- **形式**：九篇深度导读，覆盖本页第 1–6、25 条以及 Distyl 案例，逐篇标注原文链接、发表日期与「本文为导读非翻译」
- **授权**：CC BY 4.0，商用注明出处即可
- **链接**：作者的公开手册仓库 [ai-alchemy-lab/fde-arsenal](https://github.com/ai-alchemy-lab/fde-arsenal)，原典导读在 [01-原典/](https://github.com/ai-alchemy-lab/fde-arsenal/tree/main/01-原典)。

**核心价值**：如果你英文阅读慢，这九篇能把上面几篇最长的一手材料的信息密度先过一遍。导读不能替代原文，尤其是要引用具体数字或原话时。

**适合谁读**：英文阅读吃力、时间紧的读者。

**重复收录说明**：同一仓库里的书稿部分（十二章加五个附录）作为成书条目收在 [books.md](books.md#六中文语境本地适配)，本条只收其中的九篇原典导读。

### 33. 史凯（凯哥）Lean-FDE 体系 ○

- **作者**：史凯，《精益数据方法论》作者
- **形式**：公众号系列文章 + 训练营
- **核心概念**：「交付断层」——个人 AI 生产力不等于组织 AI 生产力。教学法上主张先拆业务问题、再谈技术选型，学员带真实业务题做大作业。

**证据说明**：主要载体是微信公众号文章与训练营，缺少稳定的公开永久链接，本页不给具体文章链接。方法论源头见 [books.md](books.md) 中的《精益数据方法论》。

**适合谁读**：企业内部推动者、做企业培训的人。

### 34. 知乎上的三篇体系文 ○

- [FDE 能力模型与培养体系全景](https://zhuanlan.zhihu.com/p/2075625985194645439)
- [FDE 的两种范式：技术纵深型 vs 场景应用型](https://zhuanlan.zhihu.com/p/2068379755150414870)
- [FDE 能力标准与培养体系设计](https://zhuanlan.zhihu.com/p/2055837923203982838)

**核心价值**：中文语境下少数把能力模型写成结构的文章，「技术纵深型 vs 场景应用型」这个二分对求职定位有用。

**证据说明**：作者身份与文中数据未逐条回一手核实，**证据强度：弱**。当作结构参考，不要当作事实来源引用。

---

## 关于 OpenAI 与 Anthropic 的官方材料

截至 2026 年 9 月，**OpenAI 和 Anthropic 都没有发布过专门讲 FDE 的官方博客文章**。本库检索到的官方一手材料只有招聘页面本身，以及员工在第三方会议上的讲者页。这一点值得单独说明，因为中文圈常有「OpenAI 官方定义 FDE」一类说法，目前找不到对应的官方文本。

可用的一手入口：

- **OpenAI 招聘检索页**：https://openai.com/careers/search/ ——搜 "forward deployed" 可看到当期岗位。截至 2026 年 9 月初，FDE 相关岗位约 20 余个，包含 Healthcare、Legal 等垂直方向【岗位数随时间变动，请以你查询当日为准】。
- **Anthropic 招聘页**：https://www.anthropic.com/careers ——Anthropic 把同一职能称为 **Applied AI**，岗位名包括 Forward Deployed Engineer (Applied AI)、Manager of Forward Deployed Engineering、Head of Applied AI Architects。命名差异本身是一条有用的事实：同一功能，两家公司选了不同的标签。

岗位描述（JD）本身就是最好的能力模型材料——它列的是雇主实际在筛什么。JD 的逐条拆解见 [../08-career/job-market-and-jds.md](../08-career/job-market-and-jds.md)。

---

## 延伸阅读

- [books.md](books.md)——上面这些文章的作者反复推荐的书，以及 Palantir 的入职书单
- [podcasts-videos.md](podcasts-videos.md)——同样这批人的口述版本，信息密度低但细节多
- [academic-research.md](academic-research.md) 与 [industry-reports.md](industry-reports.md)——需要可引用的实证时去这两页
- [../03-role/what-is-an-fde.md](../03-role/what-is-an-fde.md)——本页各方定义的收敛结果
- [../09-now/README.md](../09-now/README.md)——本页只到 2026 年 9 月，之后的新材料在那里更新

## 来源

按正文出现顺序，重复出现的只列一次。

1. Nabeel S. Qureshi, *Reflections on Palantir*, 2024-10, https://nabeelqu.co/reflections-on-palantir/
2. Palantir, *A Day in the Life of a Palantir Forward Deployed Software Engineer*, 2020-11-02, https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1
3. Palantir, *A Day in the Life of a Palantir Deployment Strategist*, 2022-03-08, https://blog.palantir.com/a-day-in-the-life-of-a-palantir-deployment-strategist-951cb59a5a96
4. Bruno Pontes Soares Rocha, *Dev versus Delta: Demystifying Engineering Roles at Palantir*, Palantir, 2019-04-08, https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87
5. Palantir, *Deploying Full Spectrum AI in Days: How AIP Bootcamps Work*, 2023-10-12, https://blog.palantir.com/deploying-full-spectrum-ai-in-days-how-aip-bootcamps-work-21829ec8d560
6. Ted Mabrey, *Sorry, that isn't an FDE*, 2024-09-20, https://tedmabrey.substack.com/p/sorry-that-isnt-an-fde
7. Shyam Sankar, *The Primacy of Winning*, Pirate Wires, 【日期待核实】公开传播集中在 2024–2025 年, https://www.piratewires.com/p/primacy-of-winning-shyam-sankar-palantir
8. Sarah Wang（转述 Shyam Sankar）, X 帖, 2026-08-11, https://x.com/sarahdingwang/status/2087314848627716472
9. Gergely Orosz, *What are Forward Deployed Engineers, and why are they so in demand?*, The Pragmatic Engineer, 2025-08-12, https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers
10. Barry McCardel, *Understanding Forward Deployed Engineering*, 2024-11 首发 / 2026-02-10 更新, https://www.barry.ooo/posts/fde-culture
11. Natalie Meurer, *The Dirty Secret of Forward Deployed Engineering*, AI Engineer World's Fair 2026, 演讲 2026-06-30 / 录像 2026-07-28, https://www.youtube.com/watch?v=Byv311hdoHE
12. Marty Cagan, *Forward Deployed Engineers*, SVPG, 2025-09-17, https://www.svpg.com/forward-deployed-engineers/
13. Daniel Porras Reyes, *Why 95%+ of Startups Get the Forward Deployed Engineer Role Completely Wrong*, Flybridge, 2026 年上半年【具体日期待核实】, https://www.flybridge.com/ideas/the-bow/why-95-of-startups-get-the-forward-deployed-engineer-role-completely-wrong
14. Milos Mandic, *What FDEs Actually Do All Week*, FDE Hub, 2025-12-09, https://www.fdehub.org/p/what-fdes-actually-do-all-week
15. Wikipedia, *Forward Deployed Engineer*, https://en.wikipedia.org/wiki/Forward_Deployed_Engineer
16. Joe Schmidt, *Trading Margin for Moat*, a16z, 2025-06-04, https://a16z.com/services-led-growth/
17. Gordon Ritter & Kyle Murphy, *AI Models Are The Gold, Forward-Deployed Engineers Are The Gold Miners*, Emergence Capital, 2025-07-25, https://www.emcap.com/thoughts/ai-models-are-the-gold-forward-deployed-engineers-are-the-gold-miners
18. Tom Hollands, *Forward-deployed Job Titles*, a16z, 2026-01-27, https://a16z.com/forward-deployed-job-titles/
19. Julien Bek, *Services: The New Software*, Sequoia Capital, 2026-03-05, https://sequoiacap.com/article/services-the-new-software
20. Henley Wing Chiu, *What I learned analyzing 1K forward deployed engineer jobs*, Bloomberry, 2025-11-18（2026-01-25 更新）, https://bloomberry.com/blog/i-analyzed-1000-forward-deployed-engineer-jobs-what-i-learned/
21. Perspective AI Team, *State of Forward Deployed Engineering 2026: Survey of 1,500 FDEs*, 2026-05-18, https://getperspective.ai/blog/state-of-forward-deployed-engineering-2026-survey-report-1500-fdes
22. Perspective AI Team, *The 2026 Forward Deployed Engineering Compensation Report*, 2026-05-21, https://getperspective.ai/blog/2026-forward-deployed-engineering-compensation-report-1200-fdes
23. MIT Project NANDA (Challapally, A., Pease, C., Raskar, R., & Chari, P.), *The GenAI Divide: State of AI in Business 2025*, 2025-07, https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf
24. Phil Fersht & Saurabh Gupta, *Stop treating FDE as optional*, HFS Research, 2026-03-09, https://www.hfsresearch.com/research/fde-optional-ai-flywheel-spin/
25. Financial Times, *The new hot job in AI: forward-deployed engineers*, 2025-11-02, https://www.ft.com/content/91002071-7874-4cb7-9245-08ca0571c408
26. Oluwadamilola Oshungboye, *Why OpenAI and Anthropic are hiring forward deployed engineer teams*, The New Stack, 2026-05-28, https://thenewstack.io/forward-deployed-engineers-ai/
27. Matthew Burns【作者署名待核实，Wikipedia 引用为 Burns】, *Forward deployed engineer is AI's hottest job as OpenAI and Google race to hire*, The New Stack, 2026-05-16【日期待核实】, https://thenewstack.io/forward-deployed-engineer-fde-openai-google/
28. Rebecca Bellan, *Forward-deployed engineers are the AI industry's latest talent obsession*, TechCrunch, 2026-07-30, https://techcrunch.com/2026/07/30/forward-deployed-engineers-are-the-ai-industrys-latest-talent-obsession/
29. WSJ CIO Journal, *The Hottest Job in Tech Isn't Very Glamorous*, 2026-07, https://www.wsj.com/cio-journal/the-hottest-job-in-tech-isnt-very-glamorous-dc29ab3e
30. Aman Gour, *Every Forward Deployed Engineer Just Got Promoted*, FurtherAI, 2026-08-17, https://www.furtherai.com/blog/every-forward-deployed-engineer-just-got-promoted
31. Scott Werner, *Here Comes (Forward Deployed) Everybody*, Works On My Machine, 2026-05-17, https://worksonmymachine.ai/p/here-comes-forward-deployed-everybody
32. 范冰, *FDE4.AI 开源手册*, 2026, https://fde4.ai ｜https://github.com/xdash/FDE-the-Guidance-Book-of-Forward-Deployed-Engineer
33. 知乎专栏三篇, https://zhuanlan.zhihu.com/p/2075625985194645439 ｜https://zhuanlan.zhihu.com/p/2068379755150414870 ｜https://zhuanlan.zhihu.com/p/2055837923203982838
34. OpenAI 招聘检索页, https://openai.com/careers/search/
35. Anthropic 招聘页, https://www.anthropic.com/careers
