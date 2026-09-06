---
title: FAQ
updated: 2026-09-06
---

# FAQ

> 想做 FDE 的人最常问的问题，每条给短答案和深入页面。

## 概念

**1. FDE 到底是什么？和外包、咨询有什么区别？**
FDE 是派到客户现场、以客户业务结果为目标的工程师。区别不在是否驻场，而在优化目标和结果风险由谁承担：外包按工时或功能点交付，咨询交付建议，FDE 交付「用起来并产生结果的系统」。→ [什么是 FDE](../03-role/what-is-an-fde.md)、[争议与批评](../01-lineage/debates-and-critiques.md)

**2. FDE 是 Palantir 发明的吗？**
Palantir 是第一个把它制度化、做成商业模式核心的公司，正式职名是 FDSE，与 Deployment Strategist 配对。→ [Palantir 起源](../01-lineage/palantir-origins.md)

**3. 为什么 2023 年之后 OpenAI、Anthropic 都在建 FDE 团队？**
模型能力已经够用，但企业内部把模型接到真实流程上的工程和组织工作没人做，这段「最后一公里」是采纳的瓶颈。→ [2023–2026 扩散](../01-lineage/spread-2023-2026.md)

**4. FDE 是过渡角色吗？模型更强之后还需要吗？**
两派都有论据。一派认为工具成熟后 FDE 会像早期的「网站建设公司」一样消失；另一派认为企业流程的复杂度不会消失，FDE 会长期存在但形态变化。→ [争议与批评](../01-lineage/debates-and-critiques.md)

**5. 「内部 FDE」和「外部 FDE」哪个更适合中国？**
两条路线都有人走，证据都还不充分。外部交付在中国面临信任与回款问题，内部培养面临组织授权与人才问题。→ [中国脉络](../01-lineage/china-lineage.md)、[各家方法论对照](../04-methodology/frameworks-compared.md)

## 能力与入行

**6. 我需要多强的编程能力？**
取决于形态。外部 FDE 岗位（Palantir、OpenAI）要求扎实的软件工程能力；内部 FDE 与一人公司形态在 agent 编码工具成熟后门槛明显下降，但仍需要能读懂、能改、能验证代码。→ [能力模型](../03-role/competency-model.md)、[agent 开发栈](../06-toolbox/agent-dev-stack.md)

**7. 我是业务出身，不会写代码，能做 FDE 吗？**
可以从「懂业务的人补工程」这条路走，Palantir 的 Deployment Strategist 本身就是非工程角色。→ [入行路线](../08-career/entry-paths.md)

**8. 应届生能直接做 FDE 吗？**
Palantir 长期校招 FDSE；OpenAI、Anthropic 的 FDE 岗位一般要求工作经验。中国公司的要求差异很大。→ [岗位与 JD](../08-career/job-market-and-jds.md)

**9. 最该补的一课是什么？**
多数从业者的回答是「找到真问题」和「建 Eval」，而不是模型或框架。→ [需求发现](../04-methodology/discovery-and-scoping.md)、[Eval 设计](../04-methodology/evaluation.md)

**10. 有没有一份学习路线？**
→ [阅读路线](reader-roadmaps.md)。课程和认证的全清单在 [课程与认证](../08-career/courses-and-certifications.md)，本库只列事实不做排名。

**11. 需要考证吗？**
截至 2026 年 9 月，没有任何一个 FDE 证书被主流雇主列为招聘要求。→ [课程与认证](../08-career/courses-and-certifications.md)

## 找工作

**12. 哪些公司在招 FDE？**
美国：Palantir、OpenAI、Anthropic、Scale AI、Databricks、Sierra、Harvey、Decagon 等。中国：大厂 AI 部门、AI 创业公司、集成商，叫法可能是「交付工程师」「解决方案工程师」「AI 应用工程师」。→ [岗位与 JD](../08-career/job-market-and-jds.md)

**13. 薪酬大概多少？**
→ [薪酬与市场](../03-role/compensation-and-market.md)，注意口径与日期。

**14. 面试考什么？**
Palantir 有 decomp 和 hypothetical 两种特色面试；前沿实验室常有 take-home 与案例题。→ [招聘标准](../03-role/hiring-bar.md)、[面试准备](../08-career/interview-prep.md)

**15. 没有交付经验怎么办？**
用真实的小项目做出「交付病历」：问题、数据、Eval、结果、教训，比 demo 有说服力。→ [入行路线](../08-career/entry-paths.md)、[案例卡模板](../07-cases/case-template.md)

## 干活

**16. 进场第一周做什么？**
不是写代码。是跟着走一遍流程、画干系人地图、摸数据家底、找第一个带头用的人。→ [进场前 30 天](../05-practice/first-30-days.md)

**17. 客户不给数据怎么办？**
先搞清数据看门人的激励结构，再谈。→ [干系人与数据](../05-practice/stakeholders-and-data-access.md)

**18. 什么是 MVD？和 MVP 有什么区别？**
→ [术语表](glossary.md)、[造与最小可行部署](../04-methodology/build-and-mvd.md)

**19. 怎么定「多准算及格」？**
先测人类基线，再把准确率与覆盖率拆开定阈值。→ [Eval 设计](../04-methodology/evaluation.md)

**20. 做了 POC 但永远上不了生产，怎么破？**
→ [从 demo 到生产](../05-practice/demo-to-production.md)、[失败模式](../05-practice/anti-patterns.md)

**21. 用户不用怎么办？**
先诊断是能力问题、意愿问题还是利益问题，解法不同。→ [上线与采纳](../04-methodology/deployment-and-adoption.md)

**22. 怎么向老板汇报和算账？**
→ [算账与扩展](../04-methodology/value-accounting.md)、[模板](../06-toolbox/templates.md)

**23. 该用什么模型、什么工具？**
→ [2026 模型选型](../06-toolbox/models-2026.md)、[agent 开发栈](../06-toolbox/agent-dev-stack.md)、[Eval 工具](../06-toolbox/eval-tools.md)

**24. 中国企业的安全审查、信创、私有化怎么应对？**
→ [安全、采购与法务](../05-practice/security-procurement-legal.md)、[中国现场特有](../05-practice/china-specifics.md)

## 生意

**25. 一个人能接 FDE 项目吗？怎么定价？**
→ [一人公司与接单](../08-career/solo-and-freelance.md)

**26. FDE-as-a-service 是好生意吗？**
Distyl 等公司证明能做大，也有澜码这样的公开失败案例。→ [交付即生意](../01-lineage/fde-as-a-service.md)、[中国案例](../07-cases/china-cases.md)

**27. 企业想自己培养内部 FDE，从哪开始？**
→ [各家方法论对照](../04-methodology/frameworks-compared.md) 里的内部培养路线，以及 [中国案例](../07-cases/china-cases.md)

## 资料

**28. 只读一篇，读哪篇？**
Nabeel Qureshi《Reflections on Palantir》。→ [必读原典](../02-canon/essential-reading.md)

**29. 有学术研究支撑吗？**
FDE 本身没有专门的学术文献，但企业 AI 采纳、技术扩散、过程咨询、LLM 评估、隐性知识等领域有扎实研究。→ [学术研究](../02-canon/academic-research.md)、[机构报告](../02-canon/industry-reports.md)

**30. 怎么持续跟进最新信息？**
→ [值得关注的人](../09-now/people-to-follow.md)、[订阅源](../09-now/sources-to-subscribe.md)、[2026 年表](../09-now/2026-timeline.md)

## 延伸阅读

- [阅读路线](reader-roadmaps.md)
- [术语表](glossary.md)
