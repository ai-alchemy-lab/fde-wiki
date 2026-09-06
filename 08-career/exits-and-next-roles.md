---
title: 出口与下一站
updated: 2026-09-06
---

# 出口与下一站

> 给正在考虑要不要进这一行、以及已经做了一两年在想「然后呢」的人。[本章导航](README.md)画了六个出口，这一页把每个出口的路径、门槛、公开证据和风险逐个写清楚，并回答一个更前置的问题：为什么出口这件事要在拿 offer 之前就谈。

## 一、为什么出口要先看

FDE 这个岗位有一条被反复引用的结构性风险，来自英文社区：

> "**One year is easy to explain in interviews. Three or four years starts becoming a different story.**"
> "The bigger risk is staying long enough that your resume starts looking like **customer implementation** instead of **product engineering**."

同一线程给出的对策不是「别干」，而是一个可以在面试里直接问出口的问题：**过去两三年，你们内部的 FDE 都去了哪些岗位。** 这条问题的答案比薪资数字更能说明一家公司的 FDE 岗是不是有出口，也是本库把它排在 [面试准备](interview-prep.md) 六个反问问题第一位、又排在 [岗位与 JD](job-market-and-jds.md) 六个筛选问题第五位的原因。

出口不是自然长出来的，是被设计出来的。Palantir 之所以被称为「创始人工厂」，恰恰因为它把 FDE 做成了产品经理的**唯一入口**——这条制度设计的细节在第三节。一家公司如果答不出这个问题，通常意味着它的 FDE 岗是成本中心而不是人才管道。

```mermaid
flowchart LR
  FDE["FDE 干了 1–4 年<br/>手里的资产：<br/>交付病历 · 行业上下文<br/>组织推动记录 · 算账能力"]
  FDE --> E1["① 产品经理 / 产品负责人"]
  FDE --> E2["② 企业 AI 负责人 / CAIO"]
  FDE --> E3["③ 创业者"]
  FDE --> E4["④ 一人公司 / 独立顾问"]
  FDE --> E5["⑤ 回到核心工程"]
  FDE --> E6["⑥ 讲师 / 教练"]
  E1 -.->|"证据最强"| S1["Palantir 制度化<br/>Sierra 双身份轮转"]
  E2 -.->|"中国样本最多"| S2["甲方内部 FDE 负责人岗<br/>已明码标价"]
  E3 -.->|"数据最硬"| S3["约 1/3 的 Palantir PM 去创业"]
  E4 -.->|"有硬顶"| S4["卖时间的天花板"]
  E5 -.->|"证据最弱"| S5["本库未找到量化样本"]
  E6 -.->|"供给已过剩"| S6["2026 年凭空长出的市场"]
```

## 二、六个出口总览

| 出口 | 谁在走 | 最硬的门槛 | 公开证据强度 |
|---|---|---|---|
| ① 产品经理 / 产品负责人 | 厂商侧 FDE，尤其 Palantir 系 | 让工程师信任你 | **强**（制度化，有第三方调研数据） |
| ② 企业 AI 负责人 / CAIO | 甲方内部 FDE | 算得清账、带得动人 | **中**（中国有大量在招岗位，但缺纵向追踪） |
| ③ 创业者 | 厂商侧与交付服务商 | 找到一个能付钱的问题 | **中强**（有比例数据，但集中在 Palantir 一家） |
| ④ 一人公司 / 独立顾问 | 各类 | 从卖人时转到卖结果 | **中**（有公开报价，但市场很薄） |
| ⑤ 回到核心工程 | 技术型 FDSE | 简历不要长成实施顾问 | **弱**（本库未找到量化样本） |
| ⑥ 讲师 / 教练 | 有完整交付案例的人 | 有真案例，且案例可核验 | **中**（供给过剩，质量分层极大） |

## 三、逐个出口

### ① 产品经理 / 产品负责人

**这是六个出口里唯一有制度化证据的一个。**

Lenny Rachitsky 的产品经理出路调研给出两条数字：离开 Palantir 的产品经理中**约三分之一去创业**，全行业第一（第二名 Intercom 是 18%）；Palantir 出身的 PM 离职后「立即升职」的比例全球第一。这两条数字的载体是 Lenny 与 Nabeel Qureshi 的对谈，节目页的学习目标里写着 "Why almost a third of all Palantir's PMs go on to start companies"（2026-09-06 核对）。

节目正片里 Nabeel 给出的机制更关键：**在 Palantir 想当 PM，唯一入口是先做出成绩的 FDE，公司从不外聘大厂 PM**；公司对「在 Google Doc 里写 PRD、用表格理性管理」的 PM 模式有系统性排斥。PM 的生死线是工程师是否信任你。（⚠️ 这一段是**播客口述**，Lenny 官网文字稿部分在付费墙后，本库依据的是第三方公开 transcript 与官网可见摘要，证据强度记为「口述，二次转写」。）

其他公司的同构证据：

- **Sierra 的 APX 项目**把两个身份直接做成一个岗位——学员在 18 个月内轮转 **Agent Engineer 与 Agent PM** 双身份（JD 见 [jobs.ashbyhq.com](https://jobs.ashbyhq.com/Sierra/1a0a0334-41f8-4c15-9ed8-615336855e5e)）。
- **中国侧出现了反向的通道**：五矿证券的岗位名叫《产品经理（**FDE 工程师培养方向**）》，中大咨询《AI 交付工程师（FDE 培养方向）》，上海深度智联《地产 AI 数据知识专家（FDE 方向培养）》。「FDE 培养方向」已经成为一个标准岗位后缀（见 [../03-role/role-variants.md](../03-role/role-variants.md) 第 7.2 节）。**在中国，PM 与 FDE 之间是双向门，不是单向门。**

**门槛与准备**：这条路上真正卡人的不是产品方法论，是工程信任。可以带走的资产是交付病历里那些「你在不确定里做的判断」，不是你上线了几个功能。准备动作见 [entry-paths.md](entry-paths.md) 的作品集两件套。

### ② 企业 AI 负责人 / CAIO

**这是中国样本最多的一个出口，而且已经明码标价。**

截至 2026 年 8 月 30 日的中文招聘市场普查里，可核对的负责人级岗位样本包括：

| 岗位（原文） | 雇主 | 待遇 |
|---|---|---|
| AI赋能内部FDE负责人 | 上海某万人规模云计算/在线社交公司（猎头单，身份未披露） | 45-75K/月 · 16 薪 |
| 内部FDE AI负责人 | 同上 | 40-55K/月 · 16 薪 |
| AI转型与效能提升负责人 | 滴滴 | — |
| 甲方 FDE 负责人 / 总监 | 艾力斯 | 60-90K/月 |
| 同上 | 新视界眼科 | 35-65K/月 · 14 薪 |

海外侧的对应形态是**高职级独立设岗**：Roche 的 *Head of Forward-Deployed Data Engineering*（India Center）、Mastercard 的 *Director, Forward-Deployed AI Engineer – AI Mobilization & Transformation*（$195,000–$323,000）、Citi 的 Director 与 SVP 两级、Form Energy 的 Staff 级；Anthropic 内部则有 *Manager of Forward Deployed Engineering* 与 *Head of Applied AI Architects*。Seaboard Foods 已经建成 Associate FDE → FDE → Staff FDE 的完整职级序列，是甲方把 FDE 做成正式职级通道最清晰的公开样本。

**门槛与准备**。这条路的门槛和技术能力关系不大，是两件事：

1. **算得清账。** 结项时要给出业务方和财务都认的数字，口径清楚的 51% 胜过口径不清的 86%（方法见 [../04-methodology/value-accounting.md](../04-methodology/value-accounting.md)）。
2. **带得动人。** Mastercard 的 Director 级 JD 把这件事写成了可以直接当 KPI 的一句话：`Success is not measured by the number of agents you build. Success is measured by the number of teams that can build without you.` 中国甲方的等价物是「内部教练」职责——至少 17 家甲方把培训、知识库、核心用户网络、采纳率追踪写进了工程师岗位（见 [job-market-and-jds.md](job-market-and-jds.md) 第 6.4 节）。**投这条出口，简历里必须有「我教会了多少人」和「采纳率从多少到多少」两项。**

⚠️ **一条容易被忽视的成本**：Reddit 上一个甲方内部建 FDE 团队的真实帖显示，CTO 建起内部 FDE 团队之后，原有产品经理岗位被架空。**内部 FDE 不是纯增量，它会重新分配组织里的权力**（见 [../01-lineage/debates-and-critiques.md](../01-lineage/debates-and-critiques.md)）。走这条出口，你会成为这场权力重分配的当事人。

### ③ 创业者

数据最硬的一个出口，但要注意样本高度集中在 Palantir 一家。

- 离开 Palantir 的 PM 中约三分之一去创业，全行业第一；
- Nabeel 自述他那一届约 25 人的 cohort 出了 6 个独角兽级创始人；
- 他博客里的对比更极端：**每一届 YC 里，ex-Palantir 创始人通常比 ex-Google 多，尽管 Google 员工数量是 Palantir 的约 50 倍**。

**FDE 直系的创业分支**在 2022 年之后特别密集：Distyl AI（创始人 Arjun Prakash、Derek Ho，均为前 Palantir）、Fourth Age（Managing Partner Zach Romanow 在 Palantir 任职 11 年）、Edra AI（创始人是 Palantir 的 co-heads of forward deployed AI engineering）。这一支的商业形态见 [../01-lineage/fde-as-a-service.md](../01-lineage/fde-as-a-service.md)。

**机制解释**（Nabeel 的口述）：FDE 是「政治嗅觉 + 写代码速度」的罕见组合——读房间、看懂权力结构、赢下多轮谈判，正是融资、招人、销售的核心技能；而驻场节奏能让人一周跑 4–5 个完整的「进入陌生组织 → 赢得信任 → 找到真问题 → 造出真解法 → 拿反馈 → 迭代」循环，把这个循环在不同行业刷五遍就是创始人的完整肌肉（一周节奏的细节见 [../03-role/a-week-in-the-life.md](../03-role/a-week-in-the-life.md)）。

英文社区里一位在职 FDE 的自述是同一论证的从业者版本：「我要是想，明天就能开自己的公司。干了这些年，我什么技能都有了。」

**加速器**：a16z 从 2026 年 7 月起办 **FDE Fellowship**（8 周、旧金山、首期 65 人，官网未披露学费），定位原文是 "For frontline FDEs and division leaders pairing technical depth with product intuition to ship AI inside live enterprises."（[build.a16z.com/fellowships](https://build.a16z.com/fellowships)，2026-09-06 核对）。它本身就是一条被制度化的创业出口。

**门槛**：不是能力，是找到一个能付钱的问题。**你做过的那个客户的问题，别的公司有没有？愿意付多少？** 这就是 Palantir 的「先彻底解决一个客户的大问题，再抽象成卖给所有人的产品」那条路径的入口检验。

### ④ 一人公司与独立顾问

这个出口的门槛最低、天花板最明确。市场分三层，价差超过 20 倍，分层依据不是技术能力，是**你卖的是「人时」还是「结果」**：

| 层 | 典型报价 | 样本 |
|---|---|---|
| L1 人时层 | $50–110/小时，项目 $5K–15K | Hacker News 月度接单帖里的个体户 |
| L2 精品层 | $165–450/小时；POC £15K–40K；月费 $2.5K–15K | Winder.ai、Layer3 Labs、AAI Agency |
| L3 结果层 | 8 周起步 $128,500；提案三档 $20K/$30K/$50K | Parlance Labs、Jason Liu |

**两条必须先知道的坏消息**：

1. **卖时间有硬顶。** Jason Liu 的原话：「一旦到了 $500/hour，你会开始觉得自己像个骗子。而且天花板是硬的，因为一年就那么多小时。」这个赛道公开写作最完整的人本人已经退出咨询，每篇文章末尾都挂着 `this post is archival. I'm no longer taking consulting engagements.`
2. **fractional 市场很薄。** Go Fractional 的 Lead AI Engineer 基准显示，近 90 天内只有 **7 个**职位；雇主平均开价 $101/hr，人才自报要价平均 $188/hr。
3. 中文侧的下限值得单记：上海易问数据科技的 FDE 岗挂 **200–250 元/天**（职友集，2026-06-04）——**在中国按人天卖，会被直接拉到实施顾问的价格带。**

**跃迁开关**是责任归属而不是技术水平（Jason Liu：「你能拿到多高的收入，直接正比于你对最终业务结果的可问责程度」）。完整的定价模式、第一个客户、合同回款与风险见 [solo-and-freelance.md](solo-and-freelance.md)。

### ⑤ 回到核心工程

**这是六个出口里公开证据最弱的一个，如实说明。** 本库没有找到任何量化样本说明有多少 FDE 回到了核心产品工程岗，也没有找到公司公开的转岗通道描述。能用的证据只有三条，都是间接的：

1. **Palantir 的双轨制本身允许流动。** 官方博客《Dev versus Delta》描述了 Dev（核心产品工程师）与 Delta（FDSE）两个工种，以及代码回流的协作协议；两条轨道在同一家公司里并存，但官方文本没有说明转轨的机制或比例。
2. **前线经验会变成组织内的长期资产。** FDSE 那篇一手自述里，Brian 做完 cyber 项目之后，全公司的 cyber 项目还经常找他贡献力量——这说明前线经验在核心组织里有承接面。
3. **反面证据更响。** 英文社区最集中的质疑就是「it's not a core engineering role」，以及那条「三四年后简历像 customer implementation」的判断。**这条出口的难度恰恰来自这个质疑本身。**

**对策**（这是本库的推论，不是被验证过的路径）：把「工程性」留在可核验的地方——生产代码提交记录、Eval 体系、你造的东西被合入产品的记录。Palantir 的做法是把前线方案回流成产品基线，美团 CatPaw 与滴滴的 FDE 岗把回流写进了 JD。**有回流通道的岗位，才有回核心工程的出口。** 这也是 [../03-role/what-is-an-fde.md](../03-role/what-is-an-fde.md) 七问里第六问（你造的东西有没有回流成产品的通道）的职业含义。

### ⑥ 讲师与教练

**这是 2026 年凭空长出来的一个市场，供给已经过剩，质量分层极大。**

供给侧的公开样本：海外从 $119（Isha Training 30 小时直播）到 $5,250（AI Makerspace 10 周）；中国从免费（人社部社会保障能力建设中心 × 华为的 AI-FDE 先锋人才计划、Datawhale 的 B 站实战营与 FDE 100）到 ¥10 万（知行「企业 AI 转型官」），中间是 ¥299（范冰 FDE4.AI 线上课）、¥2,480–2,980（江苏省电子信息行业协会 × 大任智库教练营）、¥4,900–9,800（中关村创新研修学院 3 天实战）、¥8,800–19,800（史凯 Lean-FDE 六周训战营）。已经出现**专门培养教练的班**——前沿工场 / 厦门高新人才的《FDE 教练高级研修班》（3 天，通过者发教练认证证书，2026-08-21 开放报名）。完整清单见 [courses-and-certifications.md](courses-and-certifications.md)。

**门槛**：真案例，而且案例要可核验。Datawhale 的 FDE 100 把这条写成了公开口径——「不看资历只看案例」，案例四标准是企业主体和痛点具体、结果可核验、方法可复用、真实交付角色。启盟科技的入营硬前提写得更直白：「一个你真正头疼的业务问题」+「这个问题的真实数据」，「没有这两样，四种方式都帮不了你」。

**风险有三条**：

1. **供给过剩。** 2026 年 7 月到 9 月，中国至少有十几个新开的 FDE 培训产品同时招生，价格带从免费到十万。
2. **口碑反噬。** 已经有公众号文章记录「一个工程师两个月参加了三个 FDE 培训班、拿了两个证书，面试还是被问倒」。
3. **教学内容被当成方法论。** 这是中文材料的系统性坑之一，见 [../02-canon/chinese-materials.md](../02-canon/chinese-materials.md) 第三节与 [../00-start/myths-and-misquotes.md](../00-start/myths-and-misquotes.md)。**当讲师这条出口的长期信誉，取决于你讲的东西能不能回到一手来源。**

## 四、哪种雇主对应哪种出口

三类雇主（分类依据见 [job-market-and-jds.md](job-market-and-jds.md) 第二节）给出的出口结构完全不同：

| 雇主类型 | 最顺的出口 | 较难走的出口 | 原因 |
|---|---|---|---|
| **A 厂商侧 FDE**（Palantir、OpenAI 生态、大厂、SaaS） | ① 产品经理 · ③ 创业者 · ⑤ 回核心工程 | ② 企业 AI 负责人 | 有产品回流通道，接触多个行业、多个客户；但不沉淀单一行业的组织资本 |
| **B 甲方内部 FDE**（制造、金融、医药、物流） | ② 企业 AI 负责人/CAIO · ⑥ 讲师教练 · ① 产品经理 | ③ 创业者 · ⑤ 回核心工程 | 行业上下文与组织资本沉淀在自己身上，但技术栈受本公司限制 |
| **C 交付服务商 / 咨询**（四大、精品店、集成商） | ④ 一人公司/独立顾问 · ③ 创业者 | ⑤ 回核心工程 | 见过很多客户、有商务与定价经验；但高职级岗位更像项目经理而不是个人贡献者 |

三条读法：

1. **想创业，去厂商侧或交付服务商；想当 AI 负责人，去甲方内部。** 这两条路径在前两年就分叉了，不是干到第五年再选。
2. **⑤ 回核心工程在三类雇主里都不容易**，其中甲方内部最难——甲方的技术栈是「够用就行」，不产生可迁移的产品工程履历。
3. **C 类的高职级岗位要看清楚。** Deloitte 的 Lead FDE（Manager 级）职责第一条是带 2–5 人的 pod，任职要求含 10 年以上咨询经验。**这和 Palantir 原教旨的个人贡献者型 FDE 是两种岗位，出口也不同。**

## 五、「三四年简历像 customer implementation」：风险与四条对策

风险的具体形态是：面试官看你的简历，看到的是「给 A 客户实施了、给 B 客户实施了、给 C 客户实施了」，看不到你造过什么、判断过什么、对什么数字负过责。

四条可以从入职第一周就开始做的对策：

1. **每一次交付都写交付病历。** 结案 48 小时内写完，第五栏「并发症」不许空着——没有并发症的病历默认是假的。这是唯一能把「实施经历」翻译成「判断力证据」的文档形式（格式见 [../05-practice/first-30-days.md](../05-practice/first-30-days.md)）。
2. **留下可核验的工程物证。** 生产代码提交、Eval 集与阈值文档、被合入产品的模块。Eval 尤其值钱：中美两侧的 JD 都已把评测写成硬要求，而公开的十份海外 FDE 课程大纲里只有两门有独立 Eval 模块（见 [courses-and-certifications.md](courses-and-certifications.md)）。
3. **每年至少让一次交付回流成可复用的东西。** 模板、组件、行业方案包。绿米联创的 JD 把这条写得最锋利：「产出不是『项目』本身，而是『产品可满足、生态可交付』的行业场景解决方案」。
4. **数字要带口径地记下来。** 采纳率从多少到多少、人时省了多少、扣掉了哪些非归因项。没有基线的数字在下一次面试里等于零。

## 六、入职前怎么把出口谈进 offer

出口是可以谈的，而且成本最低的谈判时点是拿到 offer 之后、签字之前。四件事按重要性排序：

**① 先问，再谈。** 面试环节把这四个问题问完（前两个来自本库的六个反问问题）：

- 过去两三年，你们内部的 FDE 都去了哪些岗位？请举两个具体的人和岗位。
- 从这个岗位到 PM / 到团队负责人，有没有走过的人？路径是什么？
- 我造的东西有没有回流成产品的通道？走什么流程？（对应 [../03-role/what-is-an-fde.md](../03-role/what-is-an-fde.md) 七问第六问）
- 这个岗位的考核里，有没有上线之后的指标？

**答不出前两问的公司，出口是不存在的**，不是「还没形成」。

**② 把可以写进 offer 或入职沟通纪要的三件事写下来**（能写进 offer letter 最好，写进邮件确认也有用）：

| 要什么 | 具体写法 | 为什么 |
|---|---|---|
| 岗位序列与职级 | 这个岗位属于哪个 job family、有没有对应的技术职级序列 | Seaboard Foods 那种 Associate → FDE → Staff 的序列，和一个孤零零的岗位，是两种前途 |
| 汇报线 | 汇报给工程 / 创新办公室 / 职能负责人 / 销售 | 汇报给销售且带 quota、OTE、commission 的，出口只有售前 |
| 内部转岗的时间点与条件 | 「满 X 个月后可申请内部转岗」是否适用于这个岗位 | 很多公司有转岗冷冻期，入职后才发现就晚了 |

**③ 内部 FDE 额外要谈的一条：绩效归属。** 授权书里必须写清投入比例与绩效归谁，以及「建议停止」结项时不计负面绩效。没有这一条，第三个月你的原岗位考核会把这个项目吃掉（见 [../05-practice/first-30-days.md](../05-practice/first-30-days.md) 授权书七条）。

**④ 给自己定一个复盘时点。** 12 个月，对照第五节四条对策自查：交付病历有几份、工程物证有没有、回流做过没有、数字带不带口径。四项里少于两项，就该开始动了——那条「一年好解释、三四年是另一个故事」的判断，说的正是这个时间窗。

## 延伸阅读

- 本库：[README.md](README.md) —— 本章的动线图，六个出口的位置
- 本库：[entry-paths.md](entry-paths.md) —— 入口，与本页互为两端；作品集两件套的做法在那里
- 本库：[job-market-and-jds.md](job-market-and-jds.md) —— 三类雇主、汇报线、驻场比例与薪资，判断出口结构的原始材料
- 本库：[interview-prep.md](interview-prep.md) —— 六个反问问题的完整版与提问时机
- 本库：[solo-and-freelance.md](solo-and-freelance.md) —— 出口④的完整操作手册
- 本库：[courses-and-certifications.md](courses-and-certifications.md) —— 出口⑥的市场现状与价格
- 本库：[../01-lineage/palantir-origins.md](../01-lineage/palantir-origins.md) —— 创始人工厂的数据与机制，出口①③的证据来源
- 本库：[../01-lineage/debates-and-critiques.md](../01-lineage/debates-and-critiques.md) —— 「这是不是一条好的职业路径」的正反两方完整现场
- 库外：[Inside Palantir: How Palantir built the ultimate founder factory](https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi) —— PM 与创业出口的一手口述来源

## 来源

1. Reddit r/cscareerquestions，《"Forward Deployed Engineer" roles seem like a scam?》及相关帖的评论与票数，2026-08-30 读数（「一年好解释、三四年是另一个故事」「简历像 customer implementation」「我要是想明天就能开自己的公司」）。https://www.reddit.com/r/cscareerquestions/
2. Lenny's Podcast，《How Palantir built the ultimate founder factory》，嘉宾 Nabeel Qureshi，2025-05（约三分之一的 Palantir PM 去创业、PM 唯一入口是 FDE、25 人 cohort 出 6 个独角兽创始人）。节目页学习目标 2026-09-06 核对；正片文字稿部分在付费墙后。https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi
3. Nabeel S. Qureshi，《Reflections on Palantir》，2024-10（YC 中 ex-Palantir 创始人多于 ex-Google）。https://nabeelqu.co/reflections-on-palantir/
4. Sierra，APX 项目岗位描述（18 个月轮转 Agent Engineer 与 Agent PM）。https://jobs.ashbyhq.com/Sierra/1a0a0334-41f8-4c15-9ed8-615336855e5e
5. 中文招聘平台岗位普查（猎聘、BOSS直聘、职友集），2026-08-30 抓取：五矿证券《产品经理（FDE工程师培养方向）》、滴滴《AI转型与效能提升负责人》、上海某万人公司的三个内部 FDE 负责人岗、艾力斯、新视界眼科、上海易问数据科技。逐条口径见 [job-market-and-jds.md](job-market-and-jds.md)。
6. LinkedIn 甲方 FDE 岗位普查（22 家公司 / 24 条岗位，走 Voyager 接口取 JD 全文），2026-08-30 抓取：Roche、Mastercard、Citi、Form Energy、Seaboard Foods、Omada Health、Deloitte。
7. Anthropic 招聘页（Manager of Forward Deployed Engineering、Head of Applied AI Architects），2026-09 访问。https://www.anthropic.com/careers
8. a16z Build，*FDE Fellowship*（8 周 · SF；定位原文 2026-09-06 核对）。https://build.a16z.com/fellowships ；首期 65 人与学员名单见 https://www.a16z.news/p/meet-the-a16z-forward-deployed-engineer （2026-07-22）
9. Palantir，《Dev versus Delta: Demystifying Engineering Roles at Palantir》，2019-04-08。https://blog.palantir.com/dev-versus-delta-demystifying-engineering-roles-at-palantir-ad44c2a6e87
10. Palantir，《A Day in the Life of a Palantir Forward Deployed Software Engineer》，2020-11-02（前线经验回流、cyber 项目后被全公司借调）。https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1
11. Jason Liu（jxnl.co）关于定价与退出咨询的公开文章（$500/hour 硬顶、三档提案法、archival 声明）；Parlance Labs 服务页（8 周 $128,500）；Winder.ai 与 Layer3 Labs 公开 rate card；Go Fractional 的 Lead AI Engineer 基准。逐条链接见 [solo-and-freelance.md](solo-and-freelance.md) 来源列表。
12. 课程与认证清单（Isha Training、AI Makerspace、人社部社会保障能力建设中心 × 华为 AI-FDE 先锋人才计划、Datawhale FDE 100、知行「企业 AI 转型官」、范冰 FDE4.AI、史凯 Lean-FDE、中关村创新研修学院、江苏省电子信息行业协会 × 大任智库、前沿工场 FDE 教练高级研修班、启盟科技 FMClaw）：抓取 2026-09-01 至 2026-09-06，逐条价格与出处见 [courses-and-certifications.md](courses-and-certifications.md)。
13. 公众号「数据驱动智能」《参加了几个FDE培训，啥也没学到》，2026-08-17。
