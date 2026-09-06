---
title: 薪酬与市场
updated: 2026-09-06
---

# 薪酬与市场

> 给要谈薪、要判断转不转、或者要给这个岗位定价的人。数据截至 **2026 年 9 月**。所有数字标注口径（base / 总包 / 月薪 / 年薪）与来源类型，因为这个岗位的薪酬数据被营销话术污染得很厉害。

## 零、读这一页之前的四条口径提醒

1. **base ≠ 总包。** 美国岗位的公开 JD 给的通常是 base，股票另计；中文岗位的挂牌给的是**月薪**，年薪要乘薪数（13–18 薪不等）。混着比会得出荒谬的结论。
2. **中位数 ≠ 天花板。** 多家培训机构在用天花板做招生话术。本页尽量给分布，不给单点。
3. **同名不同岗。** 中国手机 ODM / 消费电子行业的「FDE」是测试岗，薪资 6–22K/月，会严重污染任何按关键词做的统计。
4. **一手 > 聚合站 > 机构自报。** 公司官方 JD 里写的薪资区间是本页最硬的数据，聚合站（levels.fyi、职友集）次之，培训机构自报的涨薪幅度不采信。

## 一、美国：一手 JD 里的薪资带

本节数字于 **2026-09-06** 从各公司公开招聘接口直接读取，是**官方 base 区间原文**。

| 公司 | 岗位 | 官方 base 区间 | 附加 | JD 原文口径 |
|---|---|---|---|---|
| **Palantir** | Forward Deployed Software Engineer（US Gov 线） | **$135,000 – $200,000** | RSU + 签字费 | "The estimated salary range for this position is estimated to be…" |
| **Palantir** | Deployment Strategist（US Gov 线） | **$110,000 – $170,000** | RSU + 签字费 | 同上 |
| **OpenAI** | Forward Deployed Engineer（SF） | **$185,000 – $300,000** | Offers Equity | Ashby 薪酬字段 |
| **OpenAI** | Forward Deployed Software Engineer（SF） | **$185,000 – $325,000** | Offers Equity | Ashby 薪酬字段 |
| **Anthropic** | Forward Deployed Engineer（NYC/SF/Seattle） | **$280,000 – $320,000** | 股权另计 | "Annual Salary" |
| **Anthropic** | Technical Deployment Lead | **$275,000 – $380,000** | 股权另计 | "Annual Salary" |
| **Databricks** | Sr. Forward Deployed Engineer（纽约） | **$182,000 – $250,208** | 股权另计 | Zone 1–4 四个薪资区同价 |

**从这张表能直接读出三件事**：

1. **Anthropic 的 FDE base 起点（$280K）高于 Palantir FDSE 的上限（$200K）。** 同一个功能，因为离模型近，base 差了 40% 以上。
2. **Echo 位不一定比 Delta 位便宜。** Palantir 的 DS 比 FDSE 低（$110–170K vs $135–200K），但 Anthropic 的 Technical Deployment Lead 上限（$380K）高于 FDE（$320K）。谁贵取决于这家公司的瓶颈在技术还是在组织。
3. **Palantir 的 base 在整个市场里偏低。** 它的总包高度依赖 RSU，而 RSU 价值随股价波动——这是判断 Palantir offer 时最需要单独算的一笔账。

## 二、美国：聚合口径与市场分布

### 2.1 三个独立口径的中位数彼此吻合 🟡

| 口径 | 数字 | 样本与时间 |
|---|---|---|
| fde.directory Salary Guide | base 中位 ~**$210K**，TC 中位 ~**$238K** | 2026-07-10 发布 / 07-15 更新 |
| Plank Research《State of FDE》 | posted base 中位 **$185K** | 398 条披露薪资的岗位，2026-07-04 |
| Bloomberry（基于 Revealera 数据） | **$173,816** | 2025 年数据 |

三个口径随时间单调上升、彼此不冲突，可以互为交叉验证。

### 2.2 levels.fyi 的 Palantir 数据 🟡

- **Forward Deployed Software Engineer**：$171K – $295K，中位总包 **$211K**（站点标注数据更新至 2026-06-23）
- **Forward Deployed Engineer**（另一个抬头）：$185K – $631K，中位 **$278K**

两个抬头差距这么大，说明 levels.fyi 上的 "Forward Deployed Engineer" 条目混入了更高职级的提交。**用 levels.fyi 谈薪时要先确认抬头对得上。**

### 2.3 按公司类型的薪资阶梯 🟡

fde.directory 2026 年 7 月的分层（逐档有公司名佐证，第三方整理）：

| 层级 | 总包区间 |
|---|---|
| 国防 & 政府（Anduril、DoD Tech Force） | $113K – $200K |
| 大厂（Microsoft、Nvidia、Apple） | $120K – $431K |
| 咨询 / 系统集成（EY、Deloitte） | $160K – $280K |
| 企业 SaaS（Salesforce、Intercom、GitLab） | $180K – $330K |
| AI 原生产品公司（Cresta、DevRev、Labelbox） | $190K – $350K |
| 数据 & 推理基建（Databricks、Snowflake、Anyscale） | $230K – $420K |
| **前沿实验室（OpenAI / Anthropic / Google）** | **$350K – $550K**；Principal 级 $1M+ |

该站自己给的结论句：「**Same title, a 3x spread — the premium is proximity to the model, not the work.**」（同一个头衔，三倍价差——溢价来自离模型的距离，不是工作本身。）

同一份材料还诚实拆穿了自己的头条数字：「OpenAI's standard domestic FDE reqs actually post $162K–$385K depending on city and level, so **the lab premium is real but the entry point is lower than the headline suggests**.」

### 2.4 从 1,000 条 JD 里读出的岗位性质 🟡

Bloomberry 对 1,000 条 FDE JD 的分析给出三个结构性事实：

- **70% 提到股权，只有 8% 提到 OTE（on-target earnings），没有一条把营收责任写成核心职责**——这证明 FDE 在薪酬结构上被当作**工程岗**，不是销售岗。
- **58% 的 FDE 岗位在 11–200 人的公司**——它不是只有大厂在招。
- 另据 Plank 口径：截至 2026 年，OpenAI、Anthropic、Microsoft、Amazon 四家承诺投向 forward-deployed engineering 相关实体的资金合计 **$9B+**。其中可核实的一手条目包括 AWS 的 **$10 亿**（"thousands of experts"）与 Salesforce 公开承诺的 **1,000 人**队伍。

## 三、岗位数量趋势

### 3.1 两个被反复引用的增长数字，各自的一手出处

| 数字 | 口径 | 一手出处链条 |
|---|---|---|
| **643 → 5,330，+729%** | Indeed 平台上 FDE 岗位数指数，2025 年 4 月 → 2026 年 4 月 | Indeed 数据 → Business Insider 报道（2026-05）→ 中文侧由智东西编译，[腾讯新闻，2026-05-19](https://new.qq.com/rain/a/20260519A03C8000)。Plank《FDE Job Market》转引同一组指数，[../08-career/job-market-and-jds.md](../08-career/job-market-and-jds.md) 第一节按 Plank 口径引用，数字相同 |
| **42 倍** | FDE 新增岗位数量 2023 → 2025 的增长倍数（同期 AI 工程师岗位增长 13 倍） | **领英 2026 年 1 月《全球劳动力市场趋势洞察报告》** → 中新经纬 → [财联社，2026-06-05](https://www.163.com/dy/article/KUM2DSGT05198CJN.html) |

**「42 倍」这个数字在中文圈流传极广但长期没人给出处，本页把它追到了源头：它来自领英 2026 年 1 月的报告，同一份报告称过去两年企业新增了至少 130 万个 AI 相关岗位。** 引用时请按「领英报告，经中新经纬/财联社转述」的口径写，本库未直接取得领英报告原文。另有一份中文机构报告也被转述为含这个数字，本库同样未能在原文里定位到，见 [../02-canon/industry-reports.md](../02-canon/industry-reports.md)。

⚠️ 财联社那篇把 FDE 译成「**前端**部署工程师」，是误译，容易与前端开发混淆。

### 3.2 其他量级指标 🟢

- Wikipedia 已立词条（2026-08-14 最后编辑，仍是 stub），引用源为 WSJ / CNBC / MarketWatch / The New Stack。
- GitHub 上以 "forward deployed engineer" 为主题的仓库约 **388 个**，绝大多数创建于 2026 年。
- 2026-09-06 各公司公开招聘接口读数（[脉络章](../01-lineage/palantir-origins.md) 用的是 2026-08-30 的另一口径：Palantir 307 个岗位中 74 个含 Forward Deployed 字样，约 24%，不含 Deployment Strategist；两组数字日期与口径都不同，不要并列比较）：Databricks 869 个开放岗位中交付相关约 137 个；OpenAI 779 个中 62 个；Anthropic 594 个中 41 个；Palantir 310 个中 Forward Deployed / Deployment Strategist 家族合计约 110 个（约占全站 35%）。

### 3.3 一个必须写进来的反向信号 🟢

至少有 $27.5M 的风险资本正在押注「FDE 这个岗位会被替代」：

- **June**（$20M pre-seed，2026-08-03 出场，Marc Benioff 的 Time Ventures 领投）：扫描企业现有系统 → 识别瓶颈 → 自动生成 agent 化流程。其客户 CMG 首席战略官 Paul Akinmade 的原话是：「**If your product requires FDEs, I don't want your product. I've already done that and I'm getting annoyed by it.**」
- **Xpander**（$7.5M seed，2026-08-17）：产品 Omni 被官方描述为 "an **agentic Forward Deployed Engineer**"。

同时 a16z 的 Marc Andrusko 警告：把 FDE 当成永久交付载体而不是脚手架的公司，会变成 "Accenture for X with a nicer front-end"。

**这不构成「不要入行」的结论**，但它意味着：把职业身份绑定在「我能驻场干活」上是危险的，绑定在「我能判断该做什么、并对结果负责」上才是安全的。

## 四、中国：薪酬带与岗位结构

数据来源为公开招聘平台，抓取日期 **2026-08-30**。⚠️ 重要口径说明：**BOSS 直聘自 2026 年起对未登录用户全站隐藏薪资**，所以中文侧薪资主要来自职友集（聚合 12 家招聘网站的公开挂牌）与领英中国区。

### 4.1 平台上的整体分布 🟡

职友集以「FDE」为关键词的聚合结果（2026-08-30）：

> 找到 **652 条结果，来自 12 家招聘网站**。薪酬区间 **6K – 50K**（月薪），其中 **63.6% 的岗位拿 ¥15–50K**。分档：6–8K 占 3.7%｜8–10K 占 8.1%｜10–15K 占 17.8%｜20–30K 占 14.7%｜50K 以上占 5.4%。（15–20K 与 30–50K 两档的百分比被平台设为登录后可见）

**这个分布是被污染的**：6–10K 那 11.8% 基本全是手机测试 FDE 岗。剔除后，真正的 AI FDE 薪资带集中在**月薪 15–40K**。

猎聘上单「FDE」一个词约有 **400 条**在招岗位（10 页，第 5 页仍全是真 FDE），说明这已经是一个成规模的招聘品类，不是新概念。

### 4.2 全景薪资梯队（合并多平台，均为月薪）🟡

| 梯队 | 月薪 | 谁 | 换算年薪（按 14 薪） |
|---|---|---|---|
| 🥇 顶层 | **55–90K** | 纷享销客 FDE 专家 60–90K（乙方 SaaS）；恩士迅 NCS 55–65K（专做 Palantir Foundry/Gotham/AIP 交付的乙方） | 84–126 万 |
| 🥈 高位 | **25–60K** | 银星智能 25–55K（甲方制造 FDE）；盈峰环境资深 30–60K；广州南顺 30–45K；鹿客科技 30–40K·14 薪；字节 FDE 专家 20–40K | 35–84 万 |
| 🥉 主带 | **15–30K** | 出门问问 15–30K；纷享销客 15–40K / 18–30K；东软睿驰 15–25K；中欧基金 20–25K；港铁深圳 15–20K | 21–42 万 |
| 入门 | **8–18K** | 优矩互动 FDE 实施顾问 12–18K；新核云 10–15K；华创证券 10–20K；泰康在线 9–14K；桂林南药 8–12K | 11–25 万 |
| ❌ 命名陷阱（非 AI 岗） | **6–22K** | 手机测试 FDE：歌尔 1.2–2.2 万·14 薪、软通动力 6–10K、中科创达 7–10K | — |

**一条关键的结构性事实**：同岗位甲方比乙方低 30–50%，但甲方普遍给 13–14 薪，乙方/大厂给 15–20 薪，折算年包后差距被进一步拉大。

### 4.3 「内部 FDE」已经被猎头明码标价 🟡

2026-08-30 在猎聘 / 51job / 智联上可检索到的岗位名里，「内部 FDE」已是一个独立品类：

| 岗位名 | 城市 | 薪资 | 经验 |
|---|---|---|---|
| AI 赋能内部 FDE 负责人 | 上海 | **45–75K/月 · 16 薪** | 10 年以上 |
| 内部 FDE · AI 负责人 | 上海 | **40–55K/月 · 16 薪** | 6 年以上 |
| AI Captain / AI Business Partner / Internal FDE | 上海 | **45–70K/月** | 8 年以上 |
| FDE 内部 AI 前沿部署工程师 | 郑州 | **10–15K/月 · 18 薪** | — |

前三条来自同一家猎头、同一个客户（云计算/大数据 + 在线社交媒体，D 轮及以上、万人以上规模），**合计招 9 人**。最后一条来自二线城市中小公司（A 轮，100–499 人），是这个岗位下沉的样本。

### 4.4 甲方内部岗的薪资（领英中国区口径）🟡

| 公司 | 行业 | 岗位 | 月薪 |
|---|---|---|---|
| 银星智能（佛山） | 清洁电器制造 | AI 落地专家 | **35–55K** |
| 盈峰环境（深圳/长沙） | 环保装备制造 | 资深智能体工程师 | **30–60K** |
| 广州南顺 Lam Soon（上海 base） | 日化/食品制造 | AI 应用与赋能负责人 | **30–45K** |
| 银星智能（深圳） | 清洁电器制造 | 高级 AI 应用工程师（制造业 FDE 方向） | **25–50K** |
| 中欧基金（上海） | 公募基金 | AI 应用工程师 | **20–25K** |
| 港铁深圳 | 轨道交通运营 | 高级 AI 应用开发工程师 | **15–20K** |
| 华创证券（北京/杭州） | 券商 | AI Infra 支持工程师 | **10–20K** |
| 泰康在线（武汉） | 保险 | AI 应用工程师 | **9–14K** |
| 桂林南药（桂林） | 原料药制造 | AI 应用工程师 | **8–12K** |

**读出来的三件事**：

1. **跨度极大（8–55K），主要由行业和城市决定，不由岗位本身决定。** 深圳/佛山的消费电子与日化制造给 25–55K，桂林的药厂给 8–12K——同一个岗位，一线制造业给的是三线药厂的四倍。
2. **制造业给得最高，且都是明确要「深入生产/业务现场」的 FDE 型岗位。** 这与海外图景不同——海外甲方 FDE 主要在金融和科技。
3. **金融甲方反而给得比制造业低。** 金融甲方招的是「AI 应用工程师」，制造业甲方招的是「能下产线的 FDE」，后者更贵。

### 4.5 中国 FDE 岗位的行业与地域分布 🟡

本库对中文招聘平台的普查（2026-08-30）确认约 **100 家**非 AI 厂商、非乙方交付公司的中国甲方企业在招「深入自己内部业务场景做 AI 落地交付」的岗位（其中 60 家以上有 JD 或薪资佐证），覆盖医药、农牧食品、汽车、金融、能源化工、地产建筑、物流、零售、教育、制造、医疗、国资共 12 个行业。**最先动起来的是制造业、医药和物流，不是金融。**

一线城市（上海、深圳、北京、杭州、广州）是主战场；郑州、桂林、武汉、福州、海口等地已出现下沉样本（含国企岗，例如海口某政企岗位公开招 2 人、本科可报）。

### 4.6 ⚠️ 对培训机构自报数据的核对 🟢

中文市场上流传的几个 FDE 薪酬数字，与本库一手数据的对照：

| 流传口径 | 一手证据 | 判定 |
|---|---|---|
| 「20–70K 主流月薪」 | 真实分布：入门 8–18K，主带 15–30K，高位 25–60K，顶层 55–90K | **偏乐观**——把上半区说成了「主流」，漏掉了占比更大的 15–30K 主带和 8–18K 入门带 |
| 「最高 15 薪」 | 一手样本最高是 **14 薪**（鹿客科技 30–40K·14 薪、歌尔 1.2–2.2 万·14 薪）；猎头单里有 16 薪、18 薪的个案 | 部分证实，但「15 薪」这个具体口径未取得一手佐证 |
| 「年薪普遍百万级」 | 百万年薪对应月薪 60K+ × 14 薪。全部样本里够得着的挂牌只有纷享销客 FDE 专家 60–90K 一条 | **「普遍」不成立，「顶层可达」成立** |
| 「资深 FDE 年薪中位数 $48.5 万」 | 与 Plank（$185K posted base）、fde.directory（TC 中位 $238K）三个独立口径全部冲突 | **本库未能核实一手来源，不建议引用** |

## 五、判断与不确定性

### 5.1 三条可以拿去用的判断

1. **溢价来自离模型的距离，不是工作内容。** 同一个功能，在前沿实验室做和在系统集成商做，总包差三倍。这是 2026 年这个岗位最重要的定价规律，中美皆然（中国的对应版本是：AI 厂商 / 大厂对外 FDE 30–70K，甲方内部 FDE 中位 20–25K）。
2. **中国的甲方内部 FDE 比乙方便宜，但薪数更少、稳定性更高、领域知识不流失。** 换工作前先算清年包，不要只比月薪。
3. **这个岗位在中国的算法归属是「实施顾问」族，但价格是它的 1.5–2.5 倍。** 招聘平台在 FDE 岗详情页推荐的相似职位是 SAP MM 实施顾问、BIP 运维顾问、数字化运营顾问一类，而传统实施顾问挂牌普遍在 10–20K/月。这个溢价是真实的，但不是严格同口径对比，只能当方向性判断。

### 5.2 五处证据薄弱，请自行核实后再用

1. **领英「42 倍」的报告原文本库未直接取得**，只到中新经纬/财联社的转述层。
2. **fde.directory 与 Plank 都是新出现的第三方站点**，样本构成与统计口径未公开，只能互为参照。
3. **中文侧薪资主要来自职友集聚合与领英**，BOSS 直聘的挂牌薪资对未登录用户不可见，因此中文样本对头部大厂的覆盖偏弱。
4. **岗位数量的绝对值不可比。** Indeed、猎聘、职友集三个平台的口径完全不同，跨平台加总没有意义。
5. **本页所有 2026-09-06 的招聘接口读数都是快照。** 岗位数量按周变化，请以你查询当天为准。

## 延伸阅读

- 本库：[role-variants.md](role-variants.md) —— 薪资差异的根源是变体差异，先看清你要去的是哪一种
- 本库：[what-is-an-fde.md](what-is-an-fde.md) —— 命名陷阱与外包陷阱的识别方法
- 本库：[hiring-bar.md](hiring-bar.md) —— 谈薪之前先过面试
- 本库：[../08-career/job-market-and-jds.md](../08-career/job-market-and-jds.md) —— 同一批薪酬数据的求职者视角，另附具体公司与岗位样本、汇报线与驻场比例。两页口径一致：一手 JD 读数 > 聚合站 > 机构自报
- 本库：[../08-career/](../08-career/) —— 入行路线与转岗成本
- 本库：[../09-now/](../09-now/) —— 这些数字什么时候该更新
- 库外：[Plank Research · State of FDE](https://joinplank.com/state-of-fde) —— 目前唯一一份公开的 FDE 岗位市场年度报告

## 来源

1. Palantir 公开招聘接口（Lever），FDSE 与 Deployment Strategist 岗位薪资段落原文，https://jobs.lever.co/palantir ，读取日期 2026-09-06
2. OpenAI 公开招聘接口（Ashby），FDE / FDSWE 薪酬字段，https://jobs.ashbyhq.com/openai ，读取日期 2026-09-06
3. Anthropic 公开招聘接口（Greenhouse），Forward Deployed Engineer / Technical Deployment Lead 的 "Annual Salary" 字段，https://job-boards.greenhouse.io/anthropic ，读取日期 2026-09-06
4. Databricks 公开招聘接口（Greenhouse），Sr. Forward Deployed Engineer（纽约）Zone Pay Range，读取日期 2026-09-06
5. Levels.fyi，Palantir Forward Deployed Software Engineer 薪酬页（站点标注数据更新至 2026-06-23），https://www.levels.fyi/companies/palantir/salaries/software-engineer/title/fdse
6. fde.directory，Salary Guide，2026-07-10 发布 / 07-15 更新，https://fde.directory/
7. Plank Research，《State of FDE 2026》，https://joinplank.com/state-of-fde
8. Bloomberry，基于 Revealera 数据的 FDE JD 分析（1,000 条 JD，2025 年数据）
9. 智东西（编译自 Business Insider / Indeed 数据），《这个岗位被 AI 带火！数量一年暴涨 7 倍，年薪破百万》，腾讯新闻，2026-05-19，https://new.qq.com/rain/a/20260519A03C8000
10. 财联社（转中新经纬，引领英 2026 年 1 月全球劳动力市场趋势洞察报告），《AI 创造出新岗位 FDE 招聘需求涨 42 倍》，2026-06-05，https://www.163.com/dy/article/KUM2DSGT05198CJN.html
11. 职友集 jobui.com，「FDE」岗位聚合薪酬分布，抓取日期 2026-08-30，https://www.jobui.com/
12. 猎聘 / 51job / 智联招聘 / 领英中国区公开岗位页，抓取日期 2026-08-30
13. AWS，《AWS is investing $1 billion in forward deployed AI engineers》，https://www.aboutamazon.com/news/aws/aws-1-billion-forward-deployed-ai-engineers
14. Salesforce 官方博客（1,000 人 FDE 队伍承诺），2026-03-27，https://www.salesforce.com/ap/blog/forward-deployed-engineer/
15. TechCrunch，《A Marc Benioff-backed startup thinks AI can solve the AI deployment problem》（June，$20M pre-seed），2026-08-03，https://techcrunch.com/2026/08/03/a-marc-benioff-backed-startup-thinks-ai-can-solve-the-ai-deployment-problem/
16. CTech，Xpander $7.5M seed 与 Omni（"an agentic Forward Deployed Engineer"）报道，2026-08-17，https://www.calcalistech.com/ctechnews/article/rjep4kgvme
17. 《Forward Deployed Engineer》，Wikipedia，最后编辑 2026-08-14，https://en.wikipedia.org/wiki/Forward_Deployed_Engineer
18. 腾讯《AI 前线部署工程师 · FDE（深圳）》校招岗位页，BOSS 直聘，2026-08-13，https://www.zhipin.com/job_detail/509b700448d8854d0nB_0t21GFVU.html
