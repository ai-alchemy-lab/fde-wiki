---
title: 阅读路线
updated: 2026-09-06
---

# 阅读路线

> 给第一次进来的人。按你的起点和时间预算，选一条线走完，再回来按需查。

## 先回答一个问题：你要的是哪一种 FDE

FDE 在 2026 年至少有三种形态，读的东西不一样：

| 形态 | 你在为谁工作 | 典型雇主 | 本库对应章节 |
|---|---|---|---|
| 外部 FDE | 乙方公司派你去甲方现场 | Palantir、OpenAI、Anthropic、Distyl、国内 AI 公司与集成商 | [01 脉络](../01-lineage/README.md)、[03 角色](../03-role/README.md)、[08 职业路径](../08-career/README.md) |
| 企业内部 FDE | 你在自己公司里推 AI 落地 | 任何有业务流程要改的公司 | [04 方法论](../04-methodology/README.md)、[05 最佳实践](../05-practice/README.md)、[07 中国案例](../07-cases/china-cases.md) |
| 一人公司 / 接单 | 你自己就是乙方 | 中小企业客户 | [交付即生意](../01-lineage/fde-as-a-service.md)、[一人公司](../08-career/solo-and-freelance.md) |

三种形态共用的底层是同一套：找真问题、拿 Context、建 Eval、造出来、让人用、算清账。这条主线在 [交付生命周期](../04-methodology/delivery-lifecycle.md)。

## 五条路线

### 路线 A：软件工程师转 FDE

你已经会造，缺的是「进现场」和「以业务结果为目标」。

1. [什么是 FDE](../03-role/what-is-an-fde.md)，重点看和 Solutions Engineer、外包的区别
2. [必读原典](../02-canon/essential-reading.md) 里的 Nabeel《Reflections on Palantir》和 Palantir 的 Dev vs Delta
3. [需求发现与问题定义](../04-methodology/discovery-and-scoping.md)，这是工程师最常缺的一课
4. [Eval 设计](../04-methodology/evaluation.md)
5. [进场前 30 天](../05-practice/first-30-days.md) 与 [失败模式](../05-practice/anti-patterns.md)
6. [入行路线](../08-career/entry-paths.md) 与 [面试准备](../08-career/interview-prep.md)

### 路线 B：业务人、产品经理、顾问转 FDE

你懂业务和人，缺的是动手造和 AI 工程的手感。

1. [什么是 FDE](../03-role/what-is-an-fde.md)
2. [能力模型](../03-role/competency-model.md)，对照自己缺哪一维
3. [agent 开发栈](../06-toolbox/agent-dev-stack.md) 与 [2026 模型选型](../06-toolbox/models-2026.md)，选一套先上手
4. [造与最小可行部署](../04-methodology/build-and-mvd.md)
5. [Context 工程](../04-methodology/context-engineering.md)，这是你相对工程师的优势所在
6. [课程与认证](../08-career/courses-and-certifications.md)

### 路线 C：应届生与在校生

1. [脉络](../01-lineage/README.md) 通读一遍，知道这个职业从哪来
2. [必读原典](../02-canon/essential-reading.md) 中标「必读」的全部读完
3. [岗位与 JD](../08-career/job-market-and-jds.md)，看清企业要什么
4. [课程与认证](../08-career/courses-and-certifications.md)，挑一个做出作品
5. [面试准备](../08-career/interview-prep.md)

### 路线 D：企业内部推动者

1. [各家方法论对照](../04-methodology/frameworks-compared.md)，看内部培养路线和外部交付路线的差别
2. [中国案例](../07-cases/china-cases.md)
3. [干系人与数据](../05-practice/stakeholders-and-data-access.md)
4. [交付生命周期](../04-methodology/delivery-lifecycle.md) 到 [算账与扩展](../04-methodology/value-accounting.md)
5. [中国现场特有](../05-practice/china-specifics.md)

### 路线 E：创业者与一人公司

1. [交付即生意](../01-lineage/fde-as-a-service.md)
2. [争议与批评](../01-lineage/debates-and-critiques.md)，先看清这个生意的坑
3. [一人公司与接单](../08-career/solo-and-freelance.md)
4. [安全、采购与法务](../05-practice/security-procurement-legal.md)
5. [从 demo 到生产](../05-practice/demo-to-production.md)

## 按时间预算

- **2 小时**：本页 + [什么是 FDE](../03-role/what-is-an-fde.md) + Nabeel 那篇（在 [必读原典](../02-canon/essential-reading.md)）。
- **一个周末**：再加 [脉络](../01-lineage/README.md) 全章、[交付生命周期](../04-methodology/delivery-lifecycle.md)、[失败模式](../05-practice/anti-patterns.md)。
- **一个月**：全库通读，同时按 [课程与认证](../08-career/courses-and-certifications.md) 挑一个项目做出来。

## 延伸阅读

- [术语表](glossary.md)
- [FAQ](faq.md)
- [常见误传纠错](myths-and-misquotes.md)——写文章、做课、做汇报引用 FDE 数字之前先过一遍
- [09 最新动态](../09-now/README.md)——本页链到的市场、薪酬、工具类页面过期后从这里找更新
- [本库设计文档](../meta/design.md)
