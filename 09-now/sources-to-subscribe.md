---
title: 订阅源清单
updated: 2026-09-06
---

# 订阅源清单

> 给想长期跟住 FDE（Forward Deployed Engineer，前线部署工程师）这个话题的人：一份可以直接照着配的订阅清单，含 newsletter、播客、YouTube、公众号、知乎、小宇宙、社区、招聘源、论文源，以及一套用 RSS + agent 自动汇总的做法。

**先说结论**：这个话题的一手信息高度集中。只订 5 个源能覆盖大约七成，订三十个源只会让你什么都看不完。下面第一节给的就是那 5 个。

所有订阅数与更新频率如无特别说明，抓取时间为 **2026-08-30**，之后会变。

---

## 一、最小可用订阅集（先配这五个）

| # | 源 | 类型 | 覆盖什么 | 链接 |
|---|---|---|---|---|
| 1 | **Palantir 官方投资者关系 + 官方博客** | 官方 | 这个模式的原点。财报电话会里管理层讲 FDE 的部分，是最权威也最难被二手转述扭曲的材料 | [investors.palantir.com](https://investors.palantir.com/)｜[blog.palantir.com](https://blog.palantir.com/) |
| 2 | **The Pragmatic Engineer** | Newsletter | 技术圈的标准答案位。那篇 FDE deepdive 被反复投到 HN 至少 6 次 | [newsletter.pragmaticengineer.com](https://newsletter.pragmaticengineer.com/) |
| 3 | **播客 Forward Deployed（Basil Chatha）** | 播客 | 嘉宾质量最高的一档，双周更，覆盖 LangChain、Vercel、Ramp、Cognition、Sierra、Glean、Decagon 等一线交付团队 | [Apple Podcasts](https://podcasts.apple.com/us/podcast/forward-deployed/id1867103611) |
| 4 | **Hacker News 的关键词订阅** | 社区 | 唱衰声音和真实从业者的反驳都在这里，而且第一时间。用 Algolia 关键词订阅，不要刷首页 | 见本页第八节 |
| 5 | **公众号 + 政府号组合（中文）** | 官方 / 自媒体 | 中国侧 2026 年的一手事实（哪个城市办了班、给谁办、收不收费）只在官方号公开 | 见本页第六节 |

配完这五个之后再考虑扩展。扩展方向按你的角色选：想转岗的加招聘源（第七节），做交付的加工具与论文源（第九节），做企业内部推动的加中文官方号（第六节）。

---

## 二、Newsletter

### 2.1 FDE 专门（这一层很薄）

| Newsletter | 运营者 | 订阅数 | 收费 | 说明 |
|---|---|---|---|---|
| **The Deploy** | fde.directory 出品（运营者身份不披露） | 未公开 | 免费 | 目前唯一的 FDE 专属免费 newsletter，配套一个招聘板（实测 218 个精选岗位 / 214 家公司） |
| **FDE Hub** | Milos Mandic | 未公开 | 免费 | 亲历流水账路线。代表作《What FDEs Actually Do All Week》 |
| **The Forward Deployed Engineer** | Disruptica | 未披露 | **$8/月，$80/年** | 唯一 100% 专注 FDE 的付费 newsletter，创刊约 8 个月。**没有任何公开的规模证据，付费前自行判断** |
| **Forward Deployed** | Noah Brier（Percolate 联创，现 Alephic） | 未披露 | 免费 | 定位在 AI、软件开发与企业的交叉点。**同时是作者 AI 咨询公司的引流内容** |
| **Deep Engineering** | Packt 出品，作者 Saqib Jan | 34,000+ | 免费 | 不是 FDE 专门，但写过《Forward Deployed Engineer Jobs Are Out There》（2026-08-18），角度偏冷静 |

### 2.2 AI 工程通用（FDE 的日常工作在这里）

| Newsletter | 运营者 | 订阅数 | 为什么值得订 |
|---|---|---|---|
| **Latent Space** | swyx（Shawn Wang） | 198,000+ | AI Engineer 群体的大本营。FDE 相关的深度访谈（如 2026-07-01 对 Sierra 的 Natalie Meurer）会先在这里出现 |
| **The Batch** | DeepLearning.AI（Andrew Ng） | 未核实 | 每周一封，行业动态 + Andrew Ng 的一段亲笔判断。**吴恩达 2026-06-01 那条 FDE 推文的语境在这里** |
| **Import AI** | Jack Clark（Anthropic 联合创始人） | 未核实 | 政策 + 研究 + 能力边界，写得比多数机构报告更早也更准。适合判断「这个活现在能不能自动化」 |
| **Ben's Bites** | Ben Tossell | 未核实 | 日更，覆盖面最广、深度最浅。适合当作低成本的雷达，不适合当作判断依据 |
| **Lenny's Newsletter** | Lenny Rachitsky | 1,200,000+ | 产品视角。FDE 内容不多，但 Lenny's Podcast 的 Nabeel Qureshi 那期（2025-05-11，97 分钟，26,607 播放）是关于 Palantir 交付模式最完整的一次口述。2026-08-18 上线了 Lenny's Jobs 招聘板 |
| **next play** | Ben Lang | 91,000 | 《The Definitive Guide to Forward Deployed》（2026-02-05，免费篇） |
| **The VC Corner** | Ruben Dominguez | 144,000 | 《The FDE Playbook》（2026-07-22，付费篇） |

> **一个必须知道的事实**：FDE 目前是「标题热、参与冷」的话题。91,000 订阅的 newsletter，FDE 那篇只有 45 个赞、7 条评论；49,000 订阅的那家，33 赞 5 评论。大流量作者写 FDE 主要是蹭关键词，**订阅数不等于这个话题上的内容质量**。

---

## 三、播客

| 节目 | 主播 | 语言 | 集数 / 更新 | 说明 |
|---|---|---|---|---|
| **Forward Deployed** | Basil Chatha | 英 | 14 集，2026-08-10 更新，双周更 | 嘉宾质量最高：LangChain、Vercel、Meta、Ramp、Cognition、Semgrep、Factory、Glean、Decagon、Sierra、Mercor、Turing |
| **Forward Deployed** | Noah Brier & Lance Martin（LangChain） | 英 | 9 集，2026-08-03 更新 | 同名不同节目，注意别订错 |
| **The Forward Deployed Engineer** | S. Shimoda | 英 | 9 集，2026-07-23 更新 | — |
| **Lenny's Podcast** | Lenny Rachitsky | 英 | 周更 | 不是 FDE 专门，但 2025-05-11 的 Nabeel Qureshi 那期是重点 |
| **Latent Space Podcast** | swyx & Alessio | 英 | 周更 | AI 工程实践，FDE 相关议题会作为专题出现 |
| **硬地骇客** | — | 中 | 2026-08-27 前后做过 FDE 专题 | 独立开发者圈头部播客 |
| **破局点｜TURNING POINT** | — | 中 | 期次日期未获取到 | 邀请「曲率」（自述服务过 30 多家企业）聊 FDE |
| **David的AI全景图** | — | 中 | 2026-08-24 前后 | 给出了中文侧对 FDE 边界最锋利的一个提法 |

> ⚠️ 三档同名英文播客全部创办于 2025–2026 年，**听众规模全线未找到公开数据**（Apple Podcasts 不公开评分数）。中文播客的播放量同样未获取到（小宇宙 web 端无公开搜索与播放数入口）。上表不代表规模排序。

---

## 四、YouTube 频道

| 频道 | 说明 | 订阅 / 代表数据 |
|---|---|---|
| **AI Engineer** | AI Engineer World's Fair 的官方频道。2026 年 FDE 进了主流技术大会议程，演讲视频都在这里 | 628K 订阅；Meurer 那场 11,094 播放 / 261 赞 |
| **Y Combinator** | Bob McGrew 的 FDE Playbook 访谈（2025-09-08）在这里，136,362 播放 / 2,334 赞 | — |
| **Exponent（tryexponent）** | 面试备考路线，已把 Forward Deployed 做成正式课程品类 | 代表视频 14,794 播放 |
| **个人号（Jean Lee、The Cloud Girl 等）** | 「该不该转 FDE」「FDE 最重要的技能」这类求职向内容 | 单条 2,400–9,000 播放量级 |
| **二次元的Datawhale**（B 站，非 YouTube） | 免费的 FDE 实战营系列直播 | 单集播放 893–1,044 |

订阅 YouTube 频道更新用 RSS 比用 YouTube 的推荐更可靠，构造方式见本页第十节。

---

## 五、公司与官方页面（比跟人更稳定）

厂商侧的 FDE 团队几乎不做个人 IP，他们的公开输出就是招聘页、官方博客和大会议程。跟这些页面比跟人省力。

| 组织 | 页面 | 看什么 |
|---|---|---|
| **Palantir** | [官方博客](https://blog.palantir.com/)、[Open Positions](https://www.palantir.com/careers/open-positions/)、[learn.palantir.com](https://learn.palantir.com/)、[investors.palantir.com](https://investors.palantir.com/) | 官方对 FDSE 与 Deployment Strategist 的定义、AIP Bootcamp 方法论、财报里 FDE 相关表述。**learn.palantir.com 的课程全部免费** |
| **Anthropic** | [anthropic.com/news](https://www.anthropic.com/news)、招聘页 | Applied AI Engineer / Forward Deployed Engineer / Head of Applied AI Architects 三类岗位的 JD 本身就是最好的能力模型 |
| **OpenAI** | [openai.com/index](https://openai.com/index/)、招聘页 | Deployment Company 的后续进展（Tomoro 整合、交割） |
| **AWS** | [aboutamazon.com/news/aws](https://www.aboutamazon.com/news/aws)、AWS 官方博客 | AWS Forward Deployed Engineering 的落地案例与方法论 |
| **Google Cloud** | [Google Careers](https://www.google.com/about/careers/applications/) 搜 "Forward Deployed Engineer" | FDE I / II / III / IV 的分级 JD，是公开可查的最完整职级序列之一 |
| **Salesforce** | [官方博客](https://www.salesforce.com/ap/blog/forward-deployed-engineer/) | 「1 strategist + 2 FDE / 3 个月 / Ready in Six」的组织设计 |
| **a16z Build** | [build.a16z.com/fellowships](https://build.a16z.com/fellowships) | FDE Fellowship 每期的开放与学员名单 |

> 关于 JD 当学习材料这件事，[../03-role/what-is-an-fde.md](../03-role/what-is-an-fde.md) 与 [../08-career/README.md](../08-career/README.md) 有更系统的读法。

---

## 六、中文源

### 6.1 公众号

**垂直号（按内容视角）**

FDE脑洞局（数据化拆解）、水镜FDE百科（现场日报 + [fdebaike.com](https://fdebaike.com/)）、话说精益（凯哥体系，「人人都是 FDE」连载）、凯哥讲故事系列（训练营）、AI-FDE知行社（产业图谱）、企业即算法（王亚军，咨询顾问视角）、数据驱动智能（反培训反证书）、海豚售前（面试官视角）、一荔说OPC / OPC实战手记（对着老板说话）、人云亦云吧（Ontology 路线）、唐哥聊AI与系统增长（组织与制度）、加速企业AI落地的 Datawhale（社区）。

**开源手册与公开仓库**

| 项目 | 说明 | 链接 |
|---|---|---|
| **FDE4.AI**（范冰） | 20 万字中文 FDE 手册，2026 年 8 月开源，GitHub 2026-08-30 读数 4,434 star / 524 fork。配套课程另行收费 | [fde4.ai](https://fde4.ai/) |
| **fde-arsenal**（Mars / 任鑫） | 第一人称的中国 FDE 手册与模板库，主张企业内部培养路线，含 01-原典 / 02-方法论 / 03-模板库 / 04-案例库 / 07-情报站（周更行业情报） | [github.com/ai-alchemy-lab/fde-arsenal](https://github.com/ai-alchemy-lab/fde-arsenal) |
| **fdebaike.com**（焦波 / 水镜） | 独立站 + 现场日报 62 篇（截至 2026-08-30）+ 企业自测工具 | [fdebaike.com](https://fdebaike.com/) |

> 这三份都是中文侧的公开资产，立场与方法论各不相同（范冰偏个人转型与五问法、fde-arsenal 偏企业内部培养、fdebaike 偏现场交付流程）。本库把它们并列收录，不做优劣判断，读者按自己的处境选。

**官方与协会号（这一层不能省）**

上海经信委、上海转型发布、上海徐汇、上海规划资源、苏州发改、苏信会（江苏省电子信息行业协会）、中国光谷、产教融合联盟、厦门高新人才、人力资源社会保障部教育培训网。

> ⚠️ **公众号的检索现状**：`mp.weixin.qq.com` 对多数自动化工具是拦截的，公众号的阅读量与在看数不公开。搜狗微信（weixin.sogou.com）是目前唯一的公开检索入口，但它的列表页日期粗糙、账号名经常取错，结果链接是会过期的临时签名链。**可靠做法是记录「标题 + 公众号名 + 发布日期」，凭标题回搜狗重搜。**

### 6.2 知乎

- 关键词：`FDE`、`前沿部署工程师`、`前线部署工程师`、`Palantir 交付`。
- **现状判断**：知乎上 FDE 是「供给过剩、需求平淡」。实测两篇专栏（2026-05-26、2026-07-08）赞同数分别为 34 和 0。大量 SEO 型文章在百度上排名很好，但站内互动极低。
- **怎么用**：当作定义与科普的检索面，不当作判断来源。

### 6.3 小宇宙 / B 站 / 其他

- **小宇宙**：搜索 `FDE`、`前沿部署工程师`。web 端没有公开搜索入口，只能在 App 里搜，也拿不到播放量。
- **B 站**：FDE解决方案专家（31,376 粉）、欲三更FDE-coding（14,609 粉）、二次元的Datawhale。**B 站评论区是中文侧质量最高的反面情报源**，最高赞几乎全是「不就是实施吗」「换个名字的外包」这类质疑。想知道招聘方在被质疑什么，看这里比看正文有用。
- **小红书 / 即刻 / 脉脉**：本次全部未取到数据（小红书搜索页要求登录，即刻与脉脉未进入）。**这三个平台是明确的信息缺口**，有登录态的人可以补。

---

## 七、招聘信息源（既是找工作的入口，也是最硬的市场数据）

| 源 | 类型 | 说明 |
|---|---|---|
| **fde.directory** | FDE 专用招聘板 | 实测 218 个精选岗位 / 214 家公司，配指南与免费 newsletter。文章里有具体薪资带（$160K–$1.2M，中级中位总包 $385K）、安全许可溢价分析、垂直行业细节，是懂行的人写的 |
| **fwddeploy.com** | FDE 岗位聚合板 | 单一品类聚合 |
| **joinplank.com/fde-job-market** | 岗位普查数据 | 2026-09-04 普查：982 岗 / 462 家公司，CC BY 4.0 开放。**是目前口径最透明的一份，但发布方自己卖 FDE 外包，注意利益相关** |
| **各公司官方招聘页** | 一手 | Palantir（Lever 托管）、Anthropic、OpenAI、Google Careers、Databricks、Scale AI、Mistral、Cohere。**JD 本身就是最好的能力模型材料** |
| **LinkedIn 关键词提醒** | 聚合 | 关键词 `Forward Deployed Engineer`、`Applied AI Engineer`、`Deployment Strategist`、`Agent Engineer`、`Solutions Engineer (AI)`。**甲方企业（Citi、Mastercard、Tesla、Amgen、Omada Health、Seaboard Foods 等）在大规模建内部 FDE 团队，但他们不在 LinkedIn 上讨论这件事，只发 JD** |
| **Exponent Forward Deployed 课程** | 面试备考 | 第一个把 FDE 做成正式面试品类的平台，文案是 "Prep for FDE loops at Anthropic, OpenAI, Palantir, and more" |
| **中文招聘** | BOSS 直聘、猎聘、脉脉 | 关键词 `FDE`、`前沿部署工程师`、`AI 交付工程师`、`AI 解决方案工程师`。参考数据：猎聘上海某岗 70-100k·15 薪（2026-08-27 前后）；钱江晚报报道字节「FDE 专家」月薪 3 万至 5 万、15 薪（2026-08-12） |

---

## 八、社区（Reddit / HN / Discord / Slack）

### Hacker News

不要刷首页，用关键词订阅。HN Algolia 的搜索接口可以直接拿 JSON：

```
https://hn.algolia.com/api/v1/search_by_date?query=%22forward%20deployed%20engineer%22&tags=story
```

把 `query` 换成 `forward deployed`、`FDE hiring`、`Palantir FDE` 各订一条。评论区比正文有价值——2026-07-13 那条 106 分的帖子，98 条评论里有大量在职者的一手描述。

### Reddit

**主要子版块**：r/cscareerquestions（争议最集中）、r/ExperiencedDevs、r/salesengineers（认为 FDE 就是 professional services 换名的大本营）、r/ProductManagement（企业内部建 FDE 团队之后 PM 岗位被架空的讨论在这里）、r/Palantir、r/PLTR、r/consulting。

**订阅方式**：`https://www.reddit.com/r/<版块>/search.rss?q=%22forward+deployed%22&restrict_sr=1&sort=new`。

> ⚠️ Reddit 主站、old.reddit 与 `.json` 端点在部分网络下会返回网络策略拦截页。开源镜像 redlib（例如 safereddit.com、redlib.catsarch.com）可以作为备用读取入口，且它的 DOM 里存的是精确票数而不是 "1.2k"。

### Discord / Slack

- **PreSales Collective**：solutions engineering 的上一代基础设施，Slack 社群 16,000+ 人，总成员 40k+。**截至 2026-08-30 官网没有任何 AI 或 FDE 相关的频道、课程或活动**——它坐在这波浪的正上游但还没动。
- **MLOps Community**：自称 90,000+ 开发者。
- **AI Tinkerers**：253 个城市的线下 demo 网络，含上海。
- **AI Engineer**：swyx 主办，下届大会 2026-10-12 至 14 在纽约。
- **FDE 主题的付费社群**：Skool / Circle / Patreon 上**没有**。近邻赛道（AI automation agency）很成熟，月费区间 $67–$497，但讲的是「怎么开 AI 自动化外包公司」，不是企业级交付方法论。

---

## 九、论文与研究源

FDE 不是一个学术概念，直接搜 "forward deployed engineer" 在 arXiv 上找不到什么。要订的是**它背后的技术问题**。

| 源 | 订什么 | 怎么订 |
|---|---|---|
| **arXiv cs.SE**（软件工程） | agent 辅助开发、代码生成在真实代码库上的评测、需求到实现的自动化 | RSS：`http://export.arxiv.org/rss/cs.SE` |
| **arXiv cs.CL**（计算语言学） | LLM 评测方法、上下文长度与检索、结构化输出 | `http://export.arxiv.org/rss/cs.CL` |
| **arXiv cs.HC**（人机交互） | 人机协作工作流、专家知识获取、AI 工具在真实工作场景中的采纳 | `http://export.arxiv.org/rss/cs.HC` |
| **arXiv cs.AI / cs.MA** | 多智能体编排、工具调用 | `http://export.arxiv.org/rss/cs.AI` |
| **Hugging Face Papers** | 每日精选，比 arXiv 全量可读 | [huggingface.co/papers](https://huggingface.co/papers) |
| **Papers with Code** | 曾经的「论文 + 代码 + 榜单」聚合 | **该站在 2025 年有过关停或迁移的报道，本页未核实其当前状态【待核实】**。使用前先确认，替代入口用 Hugging Face Papers |
| **机构报告** | MIT NANDA《State of AI in Business》（95% 生成式 AI 试点无可量化损益影响，2025-08）、BCG、McKinsey、Accenture（32% 的领导者报告持续的全企业 AI 影响）、HFS Research | 各机构官网订阅 |

**为什么要订这些**：FDE 内容生态里所有「你需要 FDE」的论证，最终都指向同一批失败率数字。知道这些数字的原始口径（样本、定义、统计方法），是判断一份 FDE 方案书靠不靠谱的基本功。相关解读见 [../04-methodology/README.md](../04-methodology/README.md) 与 [../06-toolbox/README.md](../06-toolbox/README.md)。

---

## 十、怎么用 RSS + agent 自动汇总

### 10.1 拿 RSS 地址

| 平台 | RSS 构造方式 |
|---|---|
| Substack | 在域名后加 `/feed`，例：`https://newsletter.pragmaticengineer.com/feed` |
| YouTube 频道 | `https://www.youtube.com/feeds/videos.xml?channel_id=<UC 开头的频道 ID>`（频道 ID 在频道页源码里搜 `channelId`） |
| Reddit | `https://www.reddit.com/r/<版块>/search.rss?q=<关键词>&restrict_sr=1&sort=new` |
| Hacker News | `https://hnrss.org/newest?q=%22forward+deployed%22` |
| arXiv | `http://export.arxiv.org/rss/<分类>` |
| GitHub 仓库 release | `https://github.com/<owner>/<repo>/releases.atom` |
| 任意网页 | Google News RSS：`https://news.google.com/rss/search?q=<关键词>&hl=zh-CN&gl=CN&ceid=CN:zh`；无 RSS 的页面用 RSSHub 或 Feed43 类服务自建 |
| 公众号 | **没有官方 RSS**。可行做法是搜狗微信定期检索 + 人工记录标题与日期；第三方公众号转 RSS 服务不稳定，不建议作为唯一依赖 |
| 小宇宙 | **web 端无公开搜索与 RSS 入口**，只能在 App 里手动订阅 |

### 10.2 一段可直接用的 agent 汇总提示词

把下面这段交给一个能联网的 agent，每周跑一次。它的输出格式与本库 [2026-timeline.md](2026-timeline.md) 的表格一致，可以直接追加。

```
你是 FDE 话题的情报员。今天是 {{DATE}}。请汇总最近 7 天与 Forward Deployed Engineer
（FDE，前线部署工程师）相关的新增信息，输出一份周报。

检索范围（按优先级）：
1. 官方源：Palantir / Anthropic / OpenAI / AWS / Google Cloud / Salesforce 的官方博客、
   新闻页、招聘页；a16z Build；各公司投资者关系页
2. 社区：Hacker News（关键词 "forward deployed"、"FDE"）、
   Reddit（r/cscareerquestions、r/ExperiencedDevs、r/salesengineers、r/ProductManagement）
3. Newsletter 与播客：The Pragmatic Engineer、Latent Space、FDE Hub、The Deploy、
   播客 Forward Deployed
4. 中文：搜狗微信检索「FDE」「前沿部署工程师」「前线部署工程师」；
   知乎同关键词；政府与协会公众号（上海经信委、苏信会、中国光谷等）

对每一条，输出一行表格：| 日期 | 一句话事件 | 来源标题 + 链接 | 证据强度 |

证据强度只能填这五种之一：
【官方】公司公告 / 政府文件 / 官网
【媒体】有编辑部的媒体报道
【平台数据】从 API 或页面直接读到的数字
【转述】二手转引，需回一手核对
【待核实】未取到一手依据

硬性要求：
- 每条必须有可点开的链接。查不到链接的条目直接丢弃，不要写进去。
- 数字必须写清口径（谁统计的、样本多大、什么时间窗）。做不到就标【转述】。
- 公众号条目只写「标题 + 公众号名 + 发布日期」，不写会过期的签名链。
- 凑不满数量就如实说「本周未发现符合标准的新增信息」，不要用旧闻充数，
  也不要把观点评论写成事实。
- 最后单列一节「本周的反方声音」，专门收唱衰、质疑与失败案例。
  如果这一节是空的，说明检索范围有偏，回去补 Reddit 和 HN 评论区。

浏览纪律：优先用搜索接口和网页抓取接口，不开浏览器。
必须开浏览器时，任何时刻最多开一个标签页，看完当场关掉，收工前清点归零。
```

### 10.3 三条使用建议

1. **周报只解决「有没有新东西」，不解决「值不值得读」。** 判断值不值得读，用 [people-to-follow.md](people-to-follow.md) 里的四条筛选原则。
2. **反方声音要专门配额。** 算法和社交推荐天然放大看多的声音。如果你的周报里连续几周没有唱衰内容，那是检索有偏，不是市场变了。
3. **数字要记住口径，不要记住数值。** 「FDE 岗位涨了 729%」「涨了 5,230%」「涨了 1,165%」这几个数字都真实存在，但基期、口径、数据源各不相同。转述时不带口径，就是在制造下一轮误传。

---

## 延伸阅读

- [people-to-follow.md](people-to-follow.md) —— 这些源背后的人分别是谁、可信度如何。
- [update-protocol.md](update-protocol.md) —— 本库自己怎么用这套订阅源做月度更新。
- [2026-timeline.md](2026-timeline.md) —— 这套订阅源在 2026 年实际产出了什么。
- [../02-canon/README.md](../02-canon/README.md) —— 值得放一年的原典，和本页这些会过期的源互补。
- [../06-toolbox/README.md](../06-toolbox/README.md) —— 工具与 Eval 相关的源在那里有更专门的整理。

## 来源

1. fde.directory（FDE 专用招聘板与 newsletter）。https://fde.directory/
2. FDE Hub（Milos Mandic）。https://www.fdehub.org/
3. Deep Engineering（Packt / Saqib Jan）。https://deepengineering.net/
4. Latent Space（swyx）。https://www.latent.space/
5. Lenny's Newsletter。https://www.lennysnewsletter.com/
6. next play（Ben Lang）。https://nextplayso.substack.com/
7. The VC Corner（Ruben Dominguez）。https://www.thevccorner.com/
8. The Pragmatic Engineer（Gergely Orosz）。https://newsletter.pragmaticengineer.com/
9. 播客 Forward Deployed（Basil Chatha）。https://podcasts.apple.com/us/podcast/forward-deployed/id1867103611
10. 播客 Forward Deployed（Noah Brier & Lance Martin）。https://podcasts.apple.com/us/podcast/forward-deployed/id1850304097
11. 播客 The Forward Deployed Engineer（S. Shimoda）。https://podcasts.apple.com/us/podcast/the-forward-deployed-engineer/id1896808956
12. AI Engineer（大会与频道，swyx）。https://www.ai.engineer/
13. Exponent Forward Deployed 课程。https://www.tryexponent.com/courses/forward-deployed
14. Plank, *FDE Job Market*，2026-09-04，CC BY 4.0。https://joinplank.com/fde-job-market
15. PreSales Collective。https://www.presalescollective.com/
16. MLOps Community。https://mlops.community/
17. AI Tinkerers。https://aitinkerers.org/
18. Palantir 官方博客、learn.palantir.com、Open Positions、投资者关系页。https://blog.palantir.com/ ｜ https://learn.palantir.com/ ｜ https://www.palantir.com/careers/open-positions/ ｜ https://investors.palantir.com/
19. Salesforce Blog, *Forward Deployed Engineer*, 2026-03-27。https://www.salesforce.com/ap/blog/forward-deployed-engineer/
20. a16z Build Fellowships。https://build.a16z.com/fellowships
21. MIT NANDA, *State of AI in Business 2025*（95% 试点无可量化损益影响）。https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf
22. 钱江晚报，《观智潮｜大厂抢人、薪资倒挂：FDE 为何成为 AI 落地时代的新贵？》，2026-08-12
23. 范冰，FDE4.AI 开源手册与官网（GitHub 读数抓取于 2026-08-30）。https://fde4.ai/
24. Mars（任鑫），fde-arsenal 公开手册与情报站。https://github.com/ai-alchemy-lab/fde-arsenal
25. 焦波（水镜），fdebaike.com。https://fdebaike.com/
26. 中文公众号、B 站与小宇宙条目按「名称 + 平台 + 抓取日期（2026-08-30）」记录
