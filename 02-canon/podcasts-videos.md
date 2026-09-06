---
title: 播客与视频
updated: 2026-09-06
---

# 播客与视频

> 给通勤路上想补 FDE 认知的人，以及想听一手从业者怎么说话、而不是看别人怎么总结的人。口述材料的信息密度低于文章，但有两样文章给不了的东西：具体到某一天某一个客户的细节，以及讲话人自己都没打算写下来的犹豫和分歧。文章见 [essential-reading.md](essential-reading.md)。

## 怎么用这一页的标记

**评级三档**（与 [essential-reading.md](essential-reading.md)、[books.md](books.md) 同一套）：★必读 = 不听会缺一块骨架；☆推荐 = 补一个具体侧面，按需听；○选读 = 有价值但可替代，或信息密度低。评级是对「想做 FDE 的中文读者」而言的，不是对节目质量的绝对判断。

**播放量与时长**都标了抓取时间，只用来判断这份材料在各自语言圈里的影响力，不代表当前值。

## 这一波内容的时间形状

```mermaid
timeline
    title FDE 口述内容的四个阶段（依本页收录条目的发布时间）
    2025 上半年 : Lenny 对谈 Nabeel（Palantir 复盘的口述版）
    2025 下半年 : YC × Bob McGrew（第一次有人把它讲成剧本）
    2026 上半年 : 中文播客集体进场（硅谷101、INDIGO TALK）
    2026 年中至今 : 从「是什么」转向「怎么干、值不值」<br/>AI Engineer 大会讲者 / 求职向 YouTube / 中文一线复盘
```

一个可验证的观察：在本页收录的全部条目里，播放量最高的一条（Bob McGrew 那期，13 万余次）超过所有「FDE 是什么」类科普视频播放量的总和。**权威人物加剧本化方法论**是这个题材唯一破圈过的形式，纯科普不破圈。数据抓取时间见各条目。

---

## 一、海外播客与长访谈

### Lenny's Podcast × Nabeel Qureshi：How Palantir built the ultimate founder factory ★

- **形式**：视频播客，约 97 分钟
- **日期**：2025-05-11
- **链接**：https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi （节目页含 YouTube、Spotify、Apple 全平台链接；YouTube 版 26,607 播放 / 453 赞，抓取于 2026-08-30）

**值得听的部分**：这是 [essential-reading.md](essential-reading.md) 第 1 条那篇文章的口述版，但多出了文章里没有的三块内容——招人标准（Alex Karp 面试不看简历、只花十分钟问与岗位无关的问题，看你怎么拆解问题）、训练方式（新人怎么被扔进完全陌生的行业）、以及客单价与人效的关系。关于最后一点他给了一个很硬的判断：客单价要到数百万美元级别才配得上传统的 FDE 模式，25 万美元档位的产品只能让一个人同时看五个客户。**这条判断是所有「我们公司要不要建 FDE 团队」讨论的第一道门槛**，比任何定性论述都有用。

**适合谁听**：所有人。如果只听一期海外播客，听这期。

**注意**：Nabeel 的公开输出集中在这一篇文章加这一期播客。本库核对过他的个人站与 Substack，其余文章基本不谈 FDE；Dwarkesh、Invest Like the Best、a16z 等播客均未出现过他。中文圈若出现「Nabeel 在某某播客说过」的转述，需要回原始出处核实。

### BG2：Inside OpenAI Enterprise — Forward Deployed Engineering, GPT-5, and More ☆

- **形式**：视频访谈（BG2 Guest Interview）
- **日期**：【待核实】
- **链接**：https://www.youtube.com/watch?v=yLTSqBzKG2s

**值得听的部分**：从买方与投资人视角看 OpenAI 的企业业务怎么组织，FDE 在其中扮演什么角色。这是少数能听到「前沿实验室为什么必须自己下场做部署，而不是把这活留给合作伙伴」的公开材料。

**证据说明**：本页写作时未能取到该视频的确切发布日期与时长（YouTube 页面元数据抓取失败），**标题与链接经核实可访问，日期待补**。

**适合谁听**：创业者、企业内部推动者、想看清商业格局的人。

### Latent Space：Forward Deployed Engineers and the future of software engineering ○

- **形式**：文字专访（Latent Space newsletter），Natalie Meurer 会前访谈
- **日期**：2026-07-01
- **链接**：【链接待核实——本页写作时未能定位到该文的稳定 URL。可在 latent.space 站内检索标题】

**值得读的部分**：据本库的调研记录，这是 Natalie Meurer 关于 FDE 最完整的书面论述，比她 17 分钟的演讲展开得多。**证据强度：中**（内容来源于内部调研记录，本次未回一手页面核实）。在链接补上之前，建议直接看下面的演讲版。

---

## 二、海外会议演讲

### Bob McGrew《The FDE Playbook for AI Startups》★

- **讲者**：Bob McGrew，前 OpenAI 首席研究官（ChatGPT、GPT-4、o1 时期）；更早是 Palantir 早期高管、FDE 模式的开创者之一；再早是 PayPal 早期工程师
- **发布**：Y Combinator 频道（Lightcone），2025-09-08
- **链接**：https://www.youtube.com/watch?v=Zyw-YA0k3xo （136,362 播放 / 2,334 赞，抓取于 2026-08-30；YC 的[发布帖](https://x.com/ycombinator/status/1965054106550341900) 528 赞）

**值得听的部分**：核心口号是 "doing things that don't scale, at scale"（把不可规模化的事规模化地做）——这句话是整个 FDE 商业论述的压缩包：早期用人力硬啃客户现场，同时把啃出来的东西沉淀成产品，让下一个客户便宜一点。这是**权威身份最叠满的一条**（前 OpenAI + 前 Palantir + YC 平台），也是本页唯一破圈到大众技术圈的内容。

**适合谁听**：创业者必听；工程师听它可以理解自己在公司战略里的位置。

**配套阅读**：与 a16z《Trading Margin for Moat》对照听，两者讲的是同一件事的两面（见 [essential-reading.md](essential-reading.md)）。

### Natalie Meurer《The Dirty Secret of Forward Deployed Engineering》★

- **讲者**：Natalie Meurer，Sierra 的 Head of Agent Engineering（Financial Services and TMT），带 120 人以上的全球工程团队；2016–2021 在 Palantir，自述那五年里同时担任 forward deployed engineer 角色
- **场合**：AI Engineer World's Fair 2026，2026-06-30 现场；录像 2026-07-28 由 AI Engineer 频道发布，时长 16 分 49 秒
- **链接**：https://www.youtube.com/watch?v=Byv311hdoHE （11,094 播放 / 261 赞，抓取于 2026-08-30）

**值得听的段落**（时间码依 YouTube 官方版本）：

| 时间码 | 内容 |
|---|---|
| 01:56–02:49 | 抛出「肮脏秘密」：这个词被用来描述太多东西，以至于今天基本什么都不指——但这不重要 |
| 03:18–04:11 | 扒出 2016 年 Palantir 的 JD：当年的招聘启事开头写的不是技能栈，是「位置」。而实践中，FDE 最初更像 DevOps |
| 04:11–05:39 | 她的入职项目就是「把软件部署到一台 EC2 实例上」；凌晨两点客户来信说有人又把机器电源拔了 |
| 05:39–06:37 | 「空放的电影院」比喻：没有被集成进数据的数据集成软件，就像一家什么都不放的电影院 |
| 12:28 前后 | 边界正在双向模糊：今天的 FDE 能用编码 agent 端到端造方案，同时产品工程也在变得更面向客户 |
| 13:48–15:09 | **最可操作的一段**：定价模式是判断真假 FDE 的试金石。按席位 → 按用量 → 按结果，agent 把行业推向右上角；「如果 FDE 能贡献产品，同时定价越来越按结果算，那你到底怎么保证那个结果？这才是真正的 forward-deployed engineering」 |

**适合谁听**：所有人，尤其是已经被各家互相矛盾的定义绕晕的人。17 分钟，性价比是本页最高的。

**字幕提醒**：YouTube 自动字幕对专有名词识别不准（讲者姓氏被识别成 "Mier"，FDE 偶尔识别成 "FTE"），引用逐字内容时要以听为准。

---

## 三、海外解释与求职向视频

这一组质量参差，共同点是把 FDE 当成一个可求职的岗位来讲，而不是当成一种组织模式。它们本身也是「这个词已经产业化」的证据。

| 视频 | 频道 / 讲者 | 日期 | 数据（抓取于 2026-08-30） | 值得看什么 |
|---|---|---|---|---|
| [What is a Forward Deployed Engineer? (with Founding Rippling FDE)](https://www.youtube.com/watch?v=Ck-LeYlAVbY) | Exponent（面试培训站） | 2026-07-02 | 14,794 播放 / 309 赞 | 嘉宾是 Rippling 的首位 FDE，讲的是「非 Palantir、非前沿实验室」的中型 SaaS 公司怎么用这个角色——这是被讨论最少、但离多数人现实最近的一档 |
| [Should You Become A Forward Deployed Engineer?](https://www.youtube.com/watch?v=m6PWOEN5jx4) | Jean Lee（个人号） | 2026-07-29 | 8,953 播放 / 284 赞 | 转岗决策的正反两面，个人视角，适合正在犹豫的人 |
| [The #1 Skill Every Forward Deployed Engineer Needs (It's NOT Technical)](https://www.youtube.com/watch?v=CYF7T2HiLfc) | The Cloud Girl | 2026-08-25 | 2,467 播放 / 41 赞 | 标题党式悬念钩，内容是沟通与干系人管理。观点不新，但把「非技术能力」这条讲得直白 |

**配套文字**：Exponent 另有一份 [OpenAI FDE 面试指南](https://www.tryexponent.com/guides/openai-forward-deployed-engineer-interview)。这是商业培训机构的内容，用来了解面试考什么可以，别当作官方口径。面试准备见 [../08-career/interview-prep.md](../08-career/interview-prep.md)。

### 关于 Palantir 官方视频

本页写作时（2026 年 9 月），**未能核实到一条 Palantir 官方发布的、专门讲 FDE 角色的视频**。Palantir 的官方长内容主要在 blog.palantir.com（见 [essential-reading.md](essential-reading.md) 第 2–5 条），视频侧以 AIPCon 的产品演示和招聘宣传为主。如果你看到中文内容引用「Palantir 官方视频里说……」，请要求对方给出具体链接。

---

## 四、中文播客

截至 2026 年 9 月，中文播客是 FDE 这个话题上**质量最高、增长最快的中文内容形式**——比公众号文章和知乎专栏都强，因为它请到了真正在做交付的人。以下六期均在小宇宙可听，播放量与时长为 2026-09-06 抓取。

### 1.《硅谷101》E240｜OpenAI 联手 PE 砸下 40 亿美元，聊聊硅谷最火新职位 FDE ★

- **时长**：51 分钟 ｜**播放**：53,304 ｜**发布**：约 2026 年 6 月（小宇宙显示「3 个月前」，抓取于 2026-09-06）
- **链接**：https://www.xiaoyuzhoufm.com/episode/6a333603351c82c12b264c56

**值得听的部分**：本页收录的中文内容里播放量最高的一期。背景是 2026 年 5 月初 OpenAI 成立 Deployment Company、Anthropic 与包括 Blackstone 在内的多家金融机构合作成立合资企业。嘉宾之一是 Cresta 的 FDE 团队负责人 Jove——Cresta 做企业呼叫中心的 AI，是真正在一线带团队的人，不是评论者。听点在于他讲「从零搭一支 FDE 团队」的具体动作：招什么人、第一个月干什么、怎么和产品团队分工。

**适合谁听**：所有人。这是中文世界的「入门第一期」。

### 2.《硅谷101》E248｜一个「催发货」AI 要跑通 260 步，和阿里瓴羊朋新宇聊聊中国式 FDE ★

- **时长**：64 分钟 ｜**播放**：29,184 ｜**发布**：约 2026 年 8 月（「1 个月前」，抓取于 2026-09-06）
- **链接**：https://www.xiaoyuzhoufm.com/episode/6a7a72b57bb1a8868fb4b2eb

**值得听的部分**：本页最重要的一期，因为它是**唯一一期正面回答「这套东西在中国是不是同一个剧本」的公开长内容**。嘉宾是阿里巴巴集团副总裁、瓴羊 CEO 朋新宇，阿里数据中台方法论的创立者，团队做这件事已经五年，比 FDE 这个词流行还早。节目里那个具体数字——一个「催发货」的 AI 智能体要跑通 260 步——比任何抽象讨论都能说明企业现场的复杂度。他们的做法明确地不「硅谷」：不接定制化。

**适合谁听**：中国的企业内部推动者、想做 AI 交付生意的人。**先听 E240 再听 E248**，对照效果最好。中国生态见 [../01-lineage/china-lineage.md](../01-lineage/china-lineage.md)，中国现场的具体约束见 [../05-practice/china-specifics.md](../05-practice/china-specifics.md)。

### 3.《INDIGO TALK》EP50｜派往前线的工程师 / FDE 为什么是 AI 落地时代最重要的职业 ☆

- **时长**：72 分钟 ｜**播放**：1,685 ｜**发布**：2026-07-06
- **链接**：https://www.xiaoyuzhoufm.com/episode/6a4a87763fb7233cbf44298a

**值得听的部分**：嘉宾同样是 Cresta 的 Jove，但这期比《硅谷101》那期更长、更偏技术与哲学：从本体论（ontology）讲到「Skills 即下一代软件」，再到「中层换成 Agent、信任留给人类」。ontology 与 Context 的方法论版本见 [../04-methodology/context-engineering.md](../04-methodology/context-engineering.md)。播放量不高，但单位时间信息密度是中文播客里最高的。开场问题问得很直接：FDE 是外包驻场的新马甲，还是 AI 落地的最后一公里？这个问题的逐条判据见 [../03-role/what-is-an-fde.md](../03-role/what-is-an-fde.md)。

**适合谁听**：已经听过一两期入门、想往深处走的人。

### 4.《硬地骇客》EP128｜从 Palantir 到 OpenAI：FDE 会成为 AI 时代最重要的新岗位？☆

- **时长**：51 分钟 ｜**播放**：4,680 ｜**发布**：2026-08-03
- **链接**：https://www.xiaoyuzhoufm.com/episode/6a55209c27a4eec16c4026c5

**值得听的部分**：独立开发者圈头部播客的视角，最有用的一段是 **FDE 与 CSE（Customer Success Engineer，客户成功工程师）的区别**——这个对比在英文材料里几乎没人做，但恰恰是中国读者最容易混淆的一对（本库把 FDE 与九个相邻岗位并排对照，见 [../03-role/what-is-an-fde.md](../03-role/what-is-an-fde.md)）。也讨论了「模型能力」与「业务价值」之间的鸿沟为什么必须有人到现场才能填。

**适合谁听**：独立开发者、一人公司、正在考虑接 AI 交付项目的人。

### 5.《What's Next｜科技早知道》S10E27｜硅谷「最性感」工作落地中国：一个 FDE 的「救火」日常 ★

- **时长**：31 分钟 ｜**播放**：9,408 ｜**发布**：2026-08-26 前后（「11 天前」，抓取于 2026-09-06）
- **链接**：https://www.xiaoyuzhoufm.com/episode/6a8ea84d8e912c9d31402b0a

**值得听的部分**：节目自己点破了这个题材的缺口——热度之下，几乎还没有人真正让听众看到一个真实的 FDE 每天在做什么。这一期就是补这个缺口：一个中国 FDE 的光环、落差和「救火」日常。31 分钟，是本页时长与信息密度比最好的一期，也是**唯一一期完整的中国一线个人叙述**。

**适合谁听**：正在考虑转行、只看到高薪和光环的人。听完再决定。反面材料见 [../05-practice/anti-patterns.md](../05-practice/anti-patterns.md)。

### 6.《AI 进化论》｜科技圈最火新职业 FDE？○

- **时长**：9 分钟 ｜**播放**：89 ｜**发布**：2026 年 8 月中下旬（「20 天前」，抓取于 2026-09-06）
- **链接**：https://www.xiaoyuzhoufm.com/episode/6a81c27e36641f136d891645

**值得听的部分**：9 分钟的双人对谈式速览，从岗位怎么诞生讲到「为什么企业花大价钱买了 AI 系统最后却束之高阁」，也谈了这个职业在中国因市场环境不同而遇到的挑战。信息密度低，胜在短。播放量极低。

**适合谁听**：只有十分钟、需要一个最快入口的人。

---

## 五、中文视频（B 站）

B 站是中文 FDE 内容播放量最大的平台，但内容结构和播客完全不同：**绝大多数是培训机构的引流课**，标题公式高度雷同（「全 X 集」「入门到精通」「少走 99% 弯路」「学完即可就业」）。本库把它们列出来不是推荐，是因为它们本身是理解中文 FDE 市场的一手证据——它告诉你这个词在中文世界主要是作为**求职焦虑的解药**被消费的。

下表数据抓取于 2026-08-30，取自本库的中文生态调研。**注意：本页未能保存这些视频的 BV 号，链接待补**；可在 B 站按标题加 UP 主名检索复现。

| 类型 | 标题（节选） | UP 主 | 播放 / 点赞 | 日期 |
|---|---|---|---|---|
| 机构囤课型 | 《【全 526 集】目前 B 站最全最细的 AI FDE 入门到精通程……学完即可就业》 | AI产品经理小蓝 | 41,492 / 612（收藏 1,794） | 2026-06-11 |
| 机构囤课型 | 《2026 年 AI 前沿部署工程师（FDE）入门到就业完整版教程》 | 马士兵学堂 | 26,981 / 1,481 | 2026-08-07 |
| 解释型 | 《如何更好的理解 Palantir 的 FDE——前沿部署工程师》 | 人月聊IT | 4,057 / 81 | 2026-06-08 |
| **一手复盘型** | 《两个月，从 0 到 1 交付一个企业级 AI 智能体｜FDE 驻场复盘》 | Leon同学哟 | 3,116 / 100（**收藏 201，是点赞的两倍**） | 2026-08-04 |
| 唱反调型 | 《FDE 前线部署工程师，不是新岗位！！》 | 凯哥是个程序员 | 2,174 / 39（分享 33） | 2026-05-17 |
| 社区型 | 《【特辑】真正在交付的 FDE 到底是怎么做的？从工作实践到系统产品化》 | 二次元的Datawhale | 1,044 / 25 | 2026-08-17 |

**两条可用的观察**：

1. 囤课型视频的**收藏数普遍高于点赞数**（526 集那条收藏 1,794、点赞 612），这是典型的「收藏了就等于学了」——反映的是焦虑，不是学习。
2. 唯一的一手驻场复盘（Leon 同学那条）收藏是点赞的两倍。**读者最缺的是「真实项目长什么样」**，这也是《科技早知道》S10E27 那期播客值得单独推荐的原因。

如果只在 B 站看一条，看解释型或一手复盘型，跳过所有标着集数的。

---

## 怎么用这一页

- **通勤听**：《硅谷101》E240 → E248 →《科技早知道》S10E27，三期约 2 小时 20 分，中文全景就有了。
- **只有 20 分钟**：Natalie Meurer 的 17 分钟演讲，看 13:48 之后那段定价论述。
- **要做决策**（要不要建团队、要不要转行）：Bob McGrew 那期 + Lenny 对谈 Nabeel 里关于客单价门槛的那段。
- **要引用**：口述材料引用前务必回听原句。本页所有时间码与数字都标了抓取时间，播放量会变，时间码不会。

## 延伸阅读

- [essential-reading.md](essential-reading.md)——本页多数讲者都有文字版，引用时优先用文字版
- [books.md](books.md)——听完想系统补的话去这里
- [../01-lineage/spread-2023-2026.md](../01-lineage/spread-2023-2026.md)——本页时间线上那几个引爆事件（OpenAI Deployment Company、Google 招数百 FDE）的完整脉络
- [../08-career/interview-prep.md](../08-career/interview-prep.md)——求职向视频提到的面试内容，在那里有系统整理
- [../09-now/README.md](../09-now/README.md)——2026 年 9 月之后的新节目在那里更新

## 来源

1. Lenny's Podcast × Nabeel Qureshi, *How Palantir built the ultimate founder factory*, 2025-05-11, https://www.lennysnewsletter.com/p/inside-palantir-nabeel-qureshi
2. BG2, *Inside OpenAI Enterprise: Forward Deployed Engineering, GPT-5, and More*, https://www.youtube.com/watch?v=yLTSqBzKG2s
3. Y Combinator × Bob McGrew, *The FDE Playbook for AI Startups*, 2025-09-08, https://www.youtube.com/watch?v=Zyw-YA0k3xo ｜发布帖 https://x.com/ycombinator/status/1965054106550341900
4. Natalie Meurer, *The Dirty Secret of Forward Deployed Engineering*, AI Engineer World's Fair 2026（演讲 2026-06-30，录像 2026-07-28）, https://www.youtube.com/watch?v=Byv311hdoHE
5. Exponent, *What is a Forward Deployed Engineer? (with Founding Rippling FDE)*, 2026-07-02, https://www.youtube.com/watch?v=Ck-LeYlAVbY ｜配套指南 https://www.tryexponent.com/guides/openai-forward-deployed-engineer-interview
6. Jean Lee, *Should You Become A Forward Deployed Engineer?*, 2026-07-29, https://www.youtube.com/watch?v=m6PWOEN5jx4
7. The Cloud Girl, *The #1 Skill Every Forward Deployed Engineer Needs (It's NOT Technical)*, 2026-08-25, https://www.youtube.com/watch?v=CYF7T2HiLfc
8. 《硅谷101》E240, https://www.xiaoyuzhoufm.com/episode/6a333603351c82c12b264c56
9. 《硅谷101》E248, https://www.xiaoyuzhoufm.com/episode/6a7a72b57bb1a8868fb4b2eb
10. 《INDIGO TALK》EP50, 2026-07-06, https://www.xiaoyuzhoufm.com/episode/6a4a87763fb7233cbf44298a
11. 《硬地骇客》EP128, 2026-08-03, https://www.xiaoyuzhoufm.com/episode/6a55209c27a4eec16c4026c5
12. 《What's Next｜科技早知道》S10E27, 2026-08 下旬, https://www.xiaoyuzhoufm.com/episode/6a8ea84d8e912c9d31402b0a
13. 《AI 进化论》｜科技圈最火新职业 FDE？, 2026-08, https://www.xiaoyuzhoufm.com/episode/6a81c27e36641f136d891645
14. B 站六条视频的标题、UP 主、播放与点赞数据抓取于 2026-08-30（B 站公开 API 直读），**BV 号链接未保存，待补**
