# FDE Wiki

[![阅读站](https://img.shields.io/badge/%E9%98%85%E8%AF%BB%E7%AB%99-ai--alchemy--lab.github.io%2Ffde--wiki-1f6feb)](https://ai-alchemy-lab.github.io/fde-wiki/)
[![DeepWiki 问答](https://img.shields.io/badge/DeepWiki-%E5%AF%B9%E8%AF%9D%E5%BC%8F%E6%9F%A5%E8%AF%A2-0ea5a4)](https://deepwiki.com/ai-alchemy-lab/fde-wiki)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![更新](https://img.shields.io/badge/%E6%88%AA%E8%87%B3-2026--09-informational)

> 给所有想做 FDE（Forward Deployed Engineer，前线部署工程师）的人的公开知识库。按需拿：原典、学术资料、历史脉络、方法论、最佳实践、具体工具、案例、职业路径、最新动态。中文写，英文专有名词保留，每个事实带来源。

截至 2026 年 9 月。内容以 CC BY 4.0 开放，欢迎提 PR（见 [CONTRIBUTING.md](CONTRIBUTING.md)）。

## 三十秒看懂 FDE

FDE 是一种把工程师派到客户业务现场、以「客户的业务结果」而不是「交付的功能」为目标的工作方式。它由 Palantir 在 2000 年代发明并制度化（内部把这类角色叫 FDSE，代号 Delta；搭档的非工程角色叫 Deployment Strategist，代号 Echo），2023 年之后被 OpenAI、Anthropic 等前沿实验室和一批 AI 创业公司采用；2026 年 5 到 7 月，OpenAI、Anthropic、AWS、Microsoft 在三个月内各自成立交付实体，它从一个岗位变成一个产业。中文圈的起点是 2025 年 11 月上海的首期政府培训班，此后出现了外部交付、企业内部培养、个人接单三种形态。定义、边界与争议见 [03-role/what-is-an-fde.md](03-role/what-is-an-fde.md) 与 [01-lineage/debates-and-critiques.md](01-lineage/debates-and-critiques.md)，时间坐标见 [01-lineage/timeline.md](01-lineage/timeline.md)。

中文译名有五种在并行流通，本库正文统一用「前线部署工程师」，引用政策文件与他人原文时保留对方用词（中国政策文件与多数培训项目用「前沿部署工程师」）。译名对照见 [03-role/role-variants.md](03-role/role-variants.md)。

## 你是哪种人，从哪里开始

| 你是 | 先读 | 然后 |
|---|---|---|
| 想转 FDE 的软件工程师 | [入行路线](08-career/entry-paths.md) → [能力模型](03-role/competency-model.md) | [需求发现](04-methodology/discovery-and-scoping.md)、[Eval](04-methodology/evaluation.md)、[前 30 天](05-practice/first-30-days.md) |
| 想转 FDE 的业务人 / 产品 / 顾问 | [什么是 FDE](03-role/what-is-an-fde.md) → [入行路线](08-career/entry-paths.md) | [agent 开发栈](06-toolbox/agent-dev-stack.md)、[造与 MVD](04-methodology/build-and-mvd.md) |
| 应届生 / 在校生 | [必读原典](02-canon/essential-reading.md) → [课程与认证](08-career/courses-and-certifications.md) | [面试准备](08-career/interview-prep.md)、[岗位与 JD](08-career/job-market-and-jds.md) |
| 企业里被要求「长出内部 FDE」的人 | [各家方法论对照](04-methodology/frameworks-compared.md) → [中国案例](07-cases/china-cases.md) | [干系人与数据](05-practice/stakeholders-and-data-access.md)、[算账](04-methodology/value-accounting.md) |
| 想做 AI 交付生意的创业者 / 一人公司 | [交付即生意](01-lineage/fde-as-a-service.md) → [一人公司与接单](08-career/solo-and-freelance.md) | [安全采购法务](05-practice/security-procurement-legal.md)、[失败模式](05-practice/anti-patterns.md) |

更细的路线见 [00-start/reader-roadmaps.md](00-start/reader-roadmaps.md)。不认识的词查 [术语表](00-start/glossary.md)。常见问题见 [FAQ](00-start/faq.md)。

## 目录

| 章 | 内容 | 入口 |
|---|---|---|
| 00 起点 | 阅读路线、术语表、FAQ、常见误传纠错 | [00-start/](00-start/reader-roadmaps.md) |
| 01 脉络 | Palantir 起源、2023–2026 扩散、交付生意、中国脉络、争议、年表、可证伪清单 | [01-lineage/](01-lineage/README.md) |
| 02 原典与学术 | 必读原典、成体系的书、学术研究、机构报告、播客视频、中文材料总表 | [02-canon/](02-canon/README.md) |
| 03 角色与能力 | 定义边界、各公司变体、一周日常、能力模型、招聘标准、薪酬市场 | [03-role/](03-role/README.md) |
| 04 方法论 | 交付生命周期、发现与定义、Context、Eval、人机分工、造与 MVD、上线采纳、算账、各家框架对照 | [04-methodology/](04-methodology/README.md) |
| 05 最佳实践 | 前 30 天、干系人与数据、安全采购法务、demo 到生产、失败模式、中国现场 | [05-practice/](05-practice/README.md) |
| 06 工具箱 | agent 开发栈、Eval 工具、数据与平台、2026 模型选型、模板 | [06-toolbox/](06-toolbox/README.md) |
| 07 案例库 | 海外案例、中国案例、案例卡模板、怎么读别人的案例 | [07-cases/](07-cases/README.md) |
| 08 职业路径 | 入行路线、岗位与 JD、面试准备、课程与认证、一人公司、出口与下一站 | [08-career/](08-career/README.md) |
| 09 最新动态 | 2026 年表、值得关注的人、订阅源、更新规程 | [09-now/](09-now/README.md) |
| meta | 设计文档、写作规范 | [meta/](meta/design.md) |

## 全库地图

```mermaid
flowchart LR
  S[00 起点<br/>路线·术语·FAQ] --> L[01 脉络]
  S --> R[03 角色与能力]
  L --> C[02 原典与学术]
  R --> M[04 方法论]
  M --> P[05 最佳实践]
  M --> T[06 工具箱]
  P --> K[07 案例库]
  R --> J[08 职业路径]
  K --> N[09 最新动态]
  J --> N
```

## 三种打开方式

| 方式 | 适合 | 入口 |
|---|---|---|
| 阅读站 | 按章通读、搜索、深色模式 | https://ai-alchemy-lab.github.io/fde-wiki/ |
| DeepWiki | 直接提问，让它在全库里找答案 | https://deepwiki.com/ai-alchemy-lab/fde-wiki |
| GitHub 源文件 | 提 PR、看来源、离线用 | 本仓库 |

## 这个库怎么用

- **查资料**：每页末尾的「来源」是可点开核对的一手链接。
- **对话式查询**：本库由 DeepWiki 索引后可以直接提问，问题越具体越好，例如「Palantir 的 Deployment Strategist 和 FDSE 怎么分工」。
- **保持更新**：时间敏感页面标了「截至」日期，月度更新规程见 [09-now/update-protocol.md](09-now/update-protocol.md)。

## 立场

本库中立收录各流派：Palantir 系、前沿实验室系、范冰 FDE4.AI、凯哥 Lean-FDE、Datawhale FDE 联合行动、任鑫的企业内部培养路线等。写各家主张、适用边界与证据强度，不替读者做选择。

维护者：任鑫（公众号「AI 炼金术」）。相关：[中国 FDE 手册（fde-arsenal）](https://github.com/ai-alchemy-lab/fde-arsenal) 是维护者的第一人称方法论手册，本库把它当资源之一收录。
