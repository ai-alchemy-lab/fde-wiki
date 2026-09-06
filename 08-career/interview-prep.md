---
title: 面试准备
updated: 2026-09-06
---

# 面试准备

> 给已经拿到面试或准备投递的候选人。这一页写「你怎么准备」；「公司想要什么样的人、怎么打分」写在 [03-role/hiring-bar.md](../03-role/hiring-bar.md)。两页对着读。

## 先说证据强度

FDE 是一个新岗位，**公开的一手面试流程资料很少**。招聘方几乎不发布流程说明，候选人的经验分享集中在被网络策略保护的社区里。本页与 [03-role/hiring-bar.md](../03-role/hiring-bar.md) 用**同一套四档证据强度标注**，每一条都标了来源类型：

- 🟢 **一手**：公司官方博客、当事人署名自述、官方招生页原文。
- 🟡 **二手可核**：培训机构在公开大纲里对市场题型的描述、合作伙伴公开文档。这类材料有商业动机，但它描述的题型可以和 JD 交叉验证。
- 🔴 **匿名/无法核实**：论坛匿名爆料、机构营销话术。本页不作为结论依据。
- ⬜ **未获取**：明确写「未找到公开一手材料」，不补全、不推测。

**属于 ⬜ 未获取一档的**：OpenAI、Anthropic、Scale AI、Databricks、Sierra、Harvey、Decagon、Glean、xAI、Mistral 的 FDE 面试流程。本轮调研未取到这些公司的公开流程说明或可核实的候选人记录。**本页不据此写流程**；市面上流传的这几家 loop 拆解全部属于 🟡 档（面试备考平台的整理，无官方确认），本库把能追到出处的那一份完整记在 [03-role/hiring-bar.md](../03-role/hiring-bar.md) 第 2.2 节，供对照用，但不要拿它当流程说明。最可靠的做法是直接向对方 recruiter 索取流程说明（正规公司都会给）。

## 一、面试流程的通用骨架

跨雇主类型看，FDE 面试普遍由五类环节组合而成，不同公司只是取舍与顺序不同。

```mermaid
flowchart LR
  R["简历 / 作品集<br/>+ recruiter 电话"] --> A["技术基本功<br/>编码 或 系统设计"]
  A --> B["分解 / 案例题<br/>把模糊问题变成方案"]
  B --> C["动手演示<br/>micro-demo 或 AI 结对编程"]
  C --> D["行为与沟通<br/>坏消息 · 冲突 · 判断错误"]
  D --> E["现场答辩 / 评审会<br/>被质询、当场改口"]
  E --> F["Offer"]
  B -.->|"业务侧岗位可跳过 A"| C
  A -.->|"纯工程岗可跳过 B"| D
```

**这张图最重要的一条：B 环节（分解/案例）几乎不可能被跳过，它就是 FDE 面试和普通工程面试的分界线。** 三份中文 JD 用几乎相同的措辞描述这个能力（滴滴「将模糊业务诉求转化为清晰的技术方案与交付计划」、聚宽「将模糊需求拆解为清晰的产品方案、交付路径和成功指标」、熵基「将模糊需求转化为清晰、可落地的技术需求清单」），说明它是这个岗位的共识考点。

## 二、按雇主类型看流程

### 2.1 Palantir 系（🟢 一手 + 🟡 二手）

Palantir 把这类角色拆成两个工种，**面试也是两套**（🟢 来自 Nabeel Qureshi 在 Lenny's Podcast 与其长文中的自述）：

| 角色 | 内部代号 | 面试重点 |
|---|---|---|
| **FDSE**（Forward Deployed Software Engineer） | Delta | **要过完整的软件工程师面试**，通常 CS 科班，在客户现场真刀真枪写代码 |
| **Deployment Strategist** | Echo | **技术面试较轻**，重点考数据推理、在大组织里导航社交动态、与高管沟通 |

两个岗位对外头衔完全一样（Palantir 早年全员统一挂 Forward Deployed Engineer 这个「无意义头衔」，例外只有 CEO 和六位 Director），**所以投之前必须确认自己投的是哪一条线**。招聘方一侧的完整记述——创始人面（Alex Karp 不看简历、只花约 10 分钟问斜刺里来的问题；Stephen Cohen 当场挑一个哲学话题往深里钻）、那道高区分度的必问题「你这辈子为了做成一件事拼过的最狠的一次是什么？为什么？」及其判分口径（代价 / 自发性 / 细节密度），全部写在 [03-role/hiring-bar.md](../03-role/hiring-bar.md) 第 1.3–1.4 节，本页不重复，只讲怎么准备。

**怎么准备**：这类环节不能靠背题库。可做的准备是提前想清楚两件事——你真正深入过的一个非技术话题（能被追问三层不崩）、你人生中最拼的一件事（有细节、有代价、有结果，而且是没人逼你的）。「我工作一直挺拼的，经常加班到十一二点」是标准的低分答案：加班是被动的，拼是主动的。

对于 Palantir 的客户侧培训 **AIP Bootcamp**（1–5 天），官网只公布三条目标（理解如何把 AI 用于关键任务、在软件里开发初始用例、为推广培训用户），无逐日议程与价格；合作伙伴 PVM 公布的三阶段议程是：Phase 1 介绍与产品演示 → Phase 2 `HANDS ON KEYBOARDS` → Phase 3 展示与评估。**这是客户培训不是招聘流程**，但它反映了这家公司对「几天出一个用例」的期待值。

### 2.2 前沿实验室与 AI 创业公司

⬜ **未找到公开的一手流程说明。** 市面上流传的六轮 loop 拆解出自面试备考平台 Aced（原 Exponent），属 🟡 档，且它自报的薪资区间与本库从官方招聘接口直读的数字对不上——完整记录与那处不一致见 [03-role/hiring-bar.md](../03-role/hiring-bar.md) 第 2.2 节。**可以拿它做心理准备，不要拿它当流程。** 能确认的只有环境事实：OpenAI 于 2026-05-04 成立 The Deployment Company（收购 Tomoro，带来约 150 名 FDE）；Anthropic 与 Blackstone、Hellman & Friedman、Goldman Sachs 合资成立 Ode with Anthropic（收购 Fractional AI）。这两条决定了这类岗位的规模，但不能推出面试流程。

一个可以合法推断的方向：这类公司的 JD 与合作伙伴生态点名的工具高度一致（Claude Code、Cursor、Codex、MCP），**面试中出现「用 AI 工具现场做一个东西」的环节概率很高**。这一点与下面 2.4 的证据互相印证。

### 2.3 甲方内部 FDE

甲方内部岗的考察重点在 JD 里写得比流程还清楚。那份公开的《AI Captain / AI Business Partner / Internal Field Deployment Engineer》JD 直接列出了**五条成功标准**，几乎可以当成面试评分表来用：

> - 能否快速理解复杂业务并识别真正有价值的 AI 场景。
> - 能否把模糊需求转化为可落地、可评估、可迭代的 Agent 项目。
> - **能否跨部门推动项目真实上线，而不是停留在 Demo。**
> - **能否帮助业务团队形成 AI 使用习惯。**
> - **能否沉淀方法论，为未来团队扩展打基础。**

**五条里有三条不是技术能力，是组织能力。** 同一份 JD 还给出了 30/60/90 天目标（见 [入行路线](entry-paths.md)），面试时被问「你入职前 90 天打算做什么」的概率极高，那份目标就是标准答案的骨架。

甲方还有一类岗位明确不考代码。深度智联的岗位说明是「不要求亲自写代码，但必须能看懂、能评审、能拍板」；涛汇地产写「本岗位非纯代码开发岗……不需要手写 Django/Flask 后端或 React/Vue 前端，重点考察利用前沿工具进行『业务落地』的能力」。**投这类岗位，准备重点应该放在「你怎么判断一个方案行不行」而不是「你怎么实现」。**

### 2.4 培训与选拔项目的筛人流程（二手，但格式值得直接练）

几个公开招生页把筛选流程写得比雇主还细，它们本质是同一套能力的考核，可以当练习靶子。

- **Supervity FDE Trainee Program** 的招生四步：Apply（表单 + 作品集）→ Qualify（完成一份**情景化能力测试** scenario-based aptitude brief）→ Prove（**15 分钟面试 + 5 分钟 micro-demo**）→ Join。
- **FDE Academy × IIT Roorkee** 的选拔四步：能力测试 → 技术面试 → **Field readiness evaluation（现场就绪度评估）** → **Final FDE Board decision（评审委员会终审）**；入学门槛含一条软性硬指标：`Clear Technical Communication (can explain concepts to non-technical audiences)`。
- **NextAgile** 的结业形式是 `A live review board defense`，官网自称这是「**招聘 Forward Deployed Engineers 时使用的同一种形式**」（厂商自述，未经第三方验证）；它另有一个练习设计值得直接抄：`A one-hour, no-spec discovery simulation, turned into a scoped technical plan a client would actually sign off on.`

**共同点：全部要求你在很短的时间内，把一个没有 spec 的东西变成一个别人愿意签字的方案。这就是核心题型。**

## 三、六种题型与准备法

下面六种题型考的是同一套四维能力——**技术 / 业务与领域 / 沟通与推进 / 判断力**（定义见 [03-role/competency-model.md](../03-role/competency-model.md)，按这四维排列的 30 题题库见 [03-role/hiring-bar.md](../03-role/hiring-bar.md) 第四节）。对照关系是：分解题与发现模拟主要考业务与领域 + 判断力，micro-demo 与 AI 结对编程主要考技术 + 沟通与推进，行为题考沟通与推进 + 判断力，采购安全题考技术 + 判断力。**练题之前先用四维自评一遍，把时间花在短板那一维上。**

### 3.1 分解题 / 案例题（decomposition & case）

这是 FDE 面试的标志性题型，源头是 Palantir。Interview Kickstart 在其课程大纲第 22 周把它描述为「**The Palantir-origin FDE decomposition / case round**」，并把答题动作拆成四步（来源类型 ②）：

> Clarify ambiguity（澄清模糊）→ decompose（拆解）→ propose a 4-week scope（提出一个四周范围）→ name the riskiest assumption（点名最危险的假设）

**四步答法可以直接用**，因为它和真实 JD 的要求逐条对应：澄清对应「理解不完整的业务需求」，拆解对应「拆成清晰的产品方案」，四周范围对应「days/weeks, not months」，最危险的假设对应「判断哪些环节适合交给 Agent、哪些留给人工」。

一个题目模板（自己造题时套这个）：

> 某公司某部门的某人，每周要花 N 小时做某件事，他们想「用 AI 解决」。你有 4 周和 1 个人。你会先做什么？

准备时对每道题写出一页纸，必须包含：

1. 我会先问的 5 个问题，以及每个问题的答案会怎样改变方案。
2. 我要看的 3 份东西（一份真实数据切片、一次现场观察、一份现有系统的截图或字段说明）。
3. 四周切成什么，第一周结束时可验证的东西是什么。
4. 成功标准，写成数字，并说明这个数字谁来认。
5. **最危险的假设**，以及我打算在第几天用什么办法把它证伪。

第 5 点是区分度最高的一项。多数候选人只讲方案，不讲「我可能哪里错了」。

### 3.2 无 spec 的发现模拟（discovery simulation）

给你一个小时、一个扮演业务方的人、没有需求文档，要求产出一份能被签字的范围说明。练法：

- 找一个真人（同事、朋友）扮演业务方，**你不许问「你想要什么功能」**，只许问「你今天是怎么做这件事的，能不能演示一遍给我看」。
- 计时 45 分钟访谈 + 15 分钟成稿。
- 检查一件事：你写下的范围里，**有没有一条是对方没说、你从观察里推出来的**。没有，说明你只是在做需求转述。

有一套广泛流传的中文守关问题可以当自查表（来自 fdebaike.com 公开的「现场五关」；带阶段名的同一张表在 [03-role/hiring-bar.md](../03-role/hiring-bar.md) 第 3.4 节，那边是面试官问出口的版本）：

| 关 | 阶段 | 守关问题（逐字） |
|---|---|---|
| 痛点关 | 驻场 | 「这个痛点是你亲眼看到的，还是会议室里听来的？」 |
| 切口关 | 诊断 | 「你选的切口是『最容易赢』，还是『老板最想赢』？」 |
| 原型关 | 搭建 | 「两周内，业务部门明天上班能点开用的东西在哪？」 |
| 算账关 | 交付 | 「省的人时、涨的产出，财务能对出账吗？」 |
| 自转关 | 赋能 | 「你撤场一个月后，他们自己能转起第二个场景吗？」 |

### 3.3 micro-demo（5 分钟现场演示）

Supervity 把 5 分钟 micro-demo 放进入学筛选，AI Makerspace 的课程中期作业也是「准备一个 5 分钟 demo：问题、方案、评估」（TC4）。**准备一个 5 分钟版本的作品讲述，是投任何 FDE 岗都该做的事。**

5 分钟的结构建议按这个顺序，且时间硬分配：

1. 谁、在什么场景、卡在哪（40 秒，一句话说完）
2. 我看到的现场事实与数据长什么样（40 秒）
3. **现场跑一遍**（2 分钟，用真数据，允许出错，出错时说明为什么会错）
4. 它好不好，我怎么知道（1 分钟，讲评估集和阈值）
5. 谁在用、用了多久、下一步（40 秒）

**第 4 段是绝大多数候选人的空白，也是最容易做出差异的地方。**

### 3.4 AI 结对编程 / 架构盘问

Interview Kickstart 的大纲把「AI-assisted pair-coding round」和「architecture interrogation」列为已经存在的题型（来源类型 ②）。这与甲方 JD 的硬要求相互印证：Teradyne 把 Claude Code / Cursor / OpenAI Codex / Gemini CLI 列为要求或加分项；上海链家的技能标签直接写「Claude Code / Cursor」；那份《AI Captain》JD 要求「有使用 AI Coding 工具独立构建工具、Agent、自动化脚本、工作流或内部系统的实际经验」。

准备法：**录一段自己用 AI 编码工具从零做一个小东西的过程，自己回看。** 面试官在这一轮看的不是你打字快不快，是三件事——你怎么把任务分给模型、模型给错时你多久发现、你怎么验证它是对的。第三件事最容易露怯。

### 3.5 行为题

Interview Kickstart 的大纲提到一个「16 条 FDE 专属行为题」的题库（来源类型 ②，题目本身未公开）。从 JD 与从业者证词反推，出现频率最高的应该是这几类，每一类都提前备好一个有细节的故事：

| 题型 | 为什么考 | 你要准备的 |
|---|---|---|
| 你带来坏消息的一次 | 客户/业务方不爱听「做不了」 | 你怎么说的、对方什么反应、结果 |
| 你判断错了然后纠正的一次 | 这个岗位天天在不完整信息下决策 | 你怎么发现错的、代价多大 |
| 你说服一个不想改变的人的一次 | 采纳是 KPI | 对方的真实顾虑是什么 |
| 你在没有权限的情况下推动事情的一次 | 「更多责任、更少权力」是这个岗位的常态 | 你借了谁的力 |
| 你放弃一个技术上更优方案的一次 | 边界判断 | 你放弃的理由是不是业务而不是懒 |
| 你交付之后一个月发生了什么 | 撤场后才是真考试 | 有没有人还在用 |

**通用结构用 STAR 就够，但每个故事必须有一个具体数字和一句别人说的原话。** 没有这两样，面试官分不清你是亲历还是听说。

### 3.6 采购、安全与合规

Interview Kickstart 大纲里有一个「procurement/security simulation」和「15 题安全题库」（来源类型 ②）。这一轮在甲方与受监管行业尤其常见，因为 JD 里普遍写着数据治理与合规要求（Teradyne、EQ Bank、Axpo、Just Eat Takeaway 的 Senior FDE 甚至汇报给法务总监）。

最低限度要能回答：数据能不能出客户环境、能不能进第三方模型、日志留多久、谁有权看、出了事谁负责、租户怎么隔离。常见合规名词至少要认得 SOC 2、HIPAA、GDPR、ISO 27001、FedRAMP，中国侧要认得等保、数据出境、个人信息保护法的基本约束。展开见 [05-practice/security-procurement-legal.md](../05-practice/security-procurement-legal.md)。

## 四、案例题的练习法

单纯读题没用，按下面这个循环练，四周能有明显变化。

**第 1 步：自建题库，25 道起。** 来源三处：① 你投的公司所在行业的真实流程（制造业的 SOP/BOM/8D/FMEA、物流的分拣与异常件、医药的注册与药物警戒、金融的对账与风控）；② 公开的场景清单，例如 fdebaike.com 列出的十类场景（知识管理与智能问答、内容生产与营销、产品开发与出海、组织级多部门落地、经营决策与投融资、客服与销售智能化、智能问数/对话式 BI、供应链与生产运营、合规风控与法务、研发效能/代码 Agent）；③ 你自己踩过的坑。

**第 2 步：限时 20 分钟出一页纸。** 用 3.1 节的五段结构。超时就交，练的是时间压力下的取舍。

**第 3 步：找人扮演难缠角色，做 15 分钟质询。** 至少准备四种角色：不信 AI 的老工程师、只关心预算的财务、担心被取代的一线主管、要求你保证准确率的合规。**你的任务不是说服他们，是让他们承认你理解了他们的顾虑。**

**第 4 步：录像回看，只看三件事。** 你有没有在第 3 分钟之前就开始讲方案（太早）；你有没有说出一个具体数字；被问倒的时候你是编还是说「我不知道，我会这样去查」。

**第 5 步：把这道题写进你的交付病历。** 格式见 [入行路线](entry-paths.md) 的作品集一节。

一个可以借用的对抗练习：AI Makerspace 的课程作业 TC6 要求学员「**先把自己的应用打穿（prompt injection），再修好**」。把这个做法搬到案例题上——**先自己写一份「这个方案会怎么失败」的清单，再去回答。**

## 五、常见淘汰原因

按证据来源分成两类。**第一类有 JD 原文直接支撑**：

| 淘汰原因 | 对应的 JD 原文 |
|---|---|
| 只有课程、证书、教程，没有交付过的东西 | Tesla：`5+ years writing and shipping production software (not coursework, certs, or tutorials)` |
| 想把「造」这件事交给别人 | Seaboard Foods：`builder by blood... It does not delegate the build.` |
| 只会做需求转述 | 《AI Captain》JD 对产品经理背景的条件：「**不是只做需求转述**，而是能深入业务流程、重构流程并推动结果」 |
| 只从技术视角说话 | 同上，对研发背景的条件：「**善于沟通表达，能够换位思考，不局限于技术视角**」 |
| 停在 demo | 斯伯特/诺特兰德素质模型：「**不只做 demo，而是关注上线后有没有人真的用**」 |
| 迷信 AI | 同上：「**对 AI 有实践热情，但不迷信 AI**」；《AI Captain》JD：「哪些问题只是普通系统优化」 |
| 不下现场 | 同上：「能和业务团队一起跑现场，而不是坐等需求文档」 |

**第二类是从市场结构反推的**，证据强度较弱，但值得防：

- **答不出评测。** 评测已经写进多份 JD，而市面课程普遍不教（见 [课程与认证](courses-and-certifications.md)），这是最容易被问倒的地方。fdebaike 记录的一个案例是一位工程师参加了三个 FDE 培训班、拿了两个证书，面试仍被「你在客户现场遇到数据管道断连怎么处理」问住。
- **把 FDE 讲成售前。** 中文技术圈对这个词已有负面预设（脉脉评论「纯乙方牛马岗位」「就是之前的解决方案工程师」）。如果你的自我介绍听起来像售前，面试官会按售前的标准压价。
- **没准备好回答「你为什么不去做核心工程」。** 这是英文社区最常见的质疑（「it's not a core engineering role」，178 赞）。想清楚你的真实答案，含糊会被读成没想清楚。
- **在「愿不愿意长期待在现场」上犹豫。** 面内部培养型岗位时，招聘方有一条一票否决的问法：「让你去车间/门店跟班十天，白天跟着倒班，你怎么想」，犹豫超过五秒就出局（见 [03-role/hiring-bar.md](../03-role/hiring-bar.md) 第四节末的面试官提示）。**你要么给得出真心的肯定回答，要么别投这类岗。**

## 六、你该问对方的六个问题

面试是双向的，这六个问题能筛掉大多数有毒岗位：

1. **过去两三年，你们内部的 FDE 都去了哪些岗位？**（出口）
2. 这个岗位有没有 quota / OTE / commission？汇报给谁？（真假 FDE）
3. 合同签完 / 系统上线之后，我还在不在这个项目上？（是不是售前）
4. 我写不写生产代码？如果不写，谁写、谁负责质量？
5. 你们怎么衡量这个岗位做得好不好？有没有采纳率之类的指标？
6. 驻场几天、差旅多少、报销怎么算？

第 1 问的分量最重。一条被高票认同的英文判断是：「一年在面试里很好解释，三四年就是另一个故事了」，风险在于「简历开始看起来像 customer implementation 而不是 product engineering」。Palantir 之所以被称为「创始人工厂」，恰恰因为它把 FDE 设计成了产品经理的**唯一入口**（从不外聘大厂 PM），出口是设计出来的，不是自然发生的。

## 七、四周准备计划

| 周 | 做什么 | 产出 |
|---|---|---|
| 第 1 周 | 把作品集补齐：一个真实小项目 + 一份交付病历；把 5 分钟 micro-demo 录一遍 | 可发送的作品链接 + 5 分钟视频 |
| 第 2 周 | 自建 25 道案例题；每天限时写 2 道一页纸 | 25 份一页纸 |
| 第 3 周 | 找 4 个人扮演难缠角色，做 4 场 15 分钟质询并录像；补 Eval 与安全合规两块短板 | 4 段录像 + 评估集与阈值的一页说明 |
| 第 4 周 | 行为题 6 个故事逐个写细节与数字；把六个反问问题准备好；按目标公司的 JD 逐条对照自查 | 6 个故事 + 一份对照表 |

## 延伸阅读

- [03-role/hiring-bar.md](../03-role/hiring-bar.md) — 招聘方的评分逻辑，本页的镜像；30 题题库、Palantir 创始人面的完整记述、中文市场的四种面试形式都在那里。
- [03-role/competency-model.md](../03-role/competency-model.md) — 四维能力模型，本页六种题型的分类底座，也是自评短板的工具。
- [04-methodology/discovery-and-scoping.md](../04-methodology/discovery-and-scoping.md) — 分解题的方法论底座。
- [04-methodology/evaluation.md](../04-methodology/evaluation.md) — 最容易被问倒的一块。
- [岗位与 JD](job-market-and-jds.md) — 面试前先确认这是不是真 FDE 岗。
- [02-canon/essential-reading.md](../02-canon/essential-reading.md) — 面试前值得读的原典，尤其是 Nabeel Qureshi 那篇。

## 来源

1. Nabeel Qureshi，*Reflections on Palantir*，https://nabeelqu.co/reflections-on-palantir/ ；及 Lenny's Podcast / Newsletter，*How Palantir built the ultimate founder factory*，https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi （FDSE=Delta 走完整 SWE 面试、DS=Echo 技术面较轻重数据推理与高管沟通、Karp 的 10 分钟面试、「你拼过的最狠的一次」）
2. Palantir，*AIP Bootcamp*，https://www.palantir.com/bootcamp/ ，2026-09-01 用真实浏览器加载确认页面内容；合作伙伴 PVM 的公开议程，https://blog.pvmit.com/pvm-blog/palantir-platform-bootcamp-guide
3. Interview Kickstart，*Forward Deployed Engineering* 课程大纲 W12 / W22 / W23，https://interviewkickstart.com/courses/forward-deployed-engineering ，2026-09-01 抓取（来源类型：培训机构官方页，对市场题型的描述）
4. Supervity，*FDE Trainee Program* 招生四步，https://www.supervity.ai/fde-trainee-program ，2026-09-01 抓取
5. FDE Academy × IIT Roorkee，选拔四步与入学门槛，https://fde.academy/ ，2026-09-01 抓取
6. NextAgile，*FDE Training Program*，review board defense 与 one-hour no-spec discovery simulation，https://nextagile.ai/forward-deployed-engineer-training-program/ ，2026-09-01 抓取
7. AI Makerspace，*The AI FDE Certification* 大纲 TC4 / TC6，https://maven.com/aimakerspace/ai-fde-certification ，2026-09-01 抓取
8. 《AI Captain / AI Business Partner / Internal Field Deployment Engineer》JD 全文（五条成功标准、三类背景准入条件），https://www.liepin.com/a/77771011.shtml ，2026-08-30 抓取
9. Tesla《Forward Deployed Engineer, Energy》、Seaboard Foods《Forward Deployed Engineer》、Teradyne《Forward Deployed Engineer, AI Enablement》JD，LinkedIn，2026-08-30 抓取
10. 斯伯特集团（诺特兰德）《前沿部署工程师（FDE）》「我们希望你是这样的人」六条；上海深度智联、涛汇地产、上海链家 JD，猎聘 / BOSS直聘，2026-08-30 抓取
11. fdebaike.com「现场五关」与场景全景图 P01–P10，https://fdebaike.com/ ，2026-09-01 抓取（Published Time: 2026-08-31）
12. 公众号「数据驱动智能」《参加了几个FDE培训，啥也没学到》，2026-08-17
13. 脉脉文章评论区，猎头 Jay Sun《AI行业正在疯狂抢人，一个新职位火了》，2025-11-12，https://maimai.cn/article/detail?fid=1893469166
14. r/cscareerquestions，*Forward deployed engineering jobs are up 1165% but there's a catch*（2025-11-20）与 *"Forward Deployed Engineer" roles seem like a scam?*，2026-08-30 读数
