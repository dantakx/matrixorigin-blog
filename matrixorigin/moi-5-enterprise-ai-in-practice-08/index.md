---
title: "企业级 AI 落地实战（08）：除了看文档，更要懂业务表——统一数据目录与秒级 SQL 分析实战"
author: MatrixOrigin
description: "企业级 AI 落地实战第二篇章：用 MOI 统一数据目录（Catalog）把业务表整理成清晰的数据资产台账，在线 SQL 工作台不到半秒筛出 Top 10 高危 VIP 客户，SQL History 自动留痕每一笔查询。"
tags: ["技术干货"]
keywords: ["MOI 5.0", "统一数据目录", "SQL Editor", "SQL History", "数据底座"]
date: "2026-12-10T17:00:00+08:00"
publishTime: "2026-12-10T17:00:00+08:00"
image:
  "1": "/images/blog-covers/technical.png"
  "235": "/images/blog-covers/technical.png"
lang: zh
status: published
translations:
  en: moi-5-enterprise-ai-in-practice-08-en
---

**【系列导读｜第二篇章：夯实数据底座】**

欢迎回到《企业级 AI 落地实战》第二篇章！在这个篇章里，我们正在一步步搭建能让 AI 真正“听懂业务、用好数据”的企业级数据底座。

**上期回顾与本期升级**

在上一期（第 07 篇）中，我们用可控知识库解决了“文档怎么读才不胡编”的问题——通过 11 张智能切片卡片和统一语义口径，让 AI 能够严格照着公司续费手册作答。

但真实的企业经营，光靠读制度文档远远不够。老板每天最关心的，是数据库里实时跳动的业务数字：**哪些大客户下个月最可能流失？牵涉多少月度营收？分别该采取什么挽留动作？** 现实中，很多公司的数据表散落在各个系统里，找一张表要问三个人，字段什么意思全靠猜，查一次大表等半天。

本期，我们带大家看 MOI（MatrixOne Intelligence）如何用**统一数据目录（Catalog）**把业务表整理成一本清晰透明的“数据资产台账”，并现场演示**不到半秒跑出高危 VIP 名单**的极速分析体验。

![1.png](./images/1.png)

*图 1｜MOI 统一数据目录（Catalog）与 vip_risk_scores 业务表结构治理界面*

## 一、统一数据目录（Catalog）：企业的“数据图书馆总台账”

::html-demo{src="./images/1.html" height="480" title="企业级 AI 落地实战 08｜统一数据目录与秒级 SQL 分析实战"}

什么是 **Catalog（统一数据目录）**？用大白话说，它就是公司所有数据表的**“图书馆总目录”**。

以前业务同事想查客户数据，经常得在群里问：“最新的流失评分表叫什么名？放在哪个库？risk_band 这一列代表高风险还是低风险？”

而在 MOI 的数据目录中，打开 default 目录下的 churn_dashboard_en 数据库，整个客户流失分析项目产出的 **5 张核心业务表**整整齐齐地排列在一起：

- customers（客户基础信息表）

- kpi_snapshot（核心经营指标快照表）

- vip_risk_scores（VIP 客户流失风险评分表）

- model_comparison（预测模型效果对比表）

- feature_importance（影响客户流失的关键因素表）

点开最受关注的 vip_risk_scores 表，不用写一行代码，就能直接看到两样最实用的东西：

1. **实时数据预览（Data Preview）**：15 家已评分的 VIP 企业客户记录一目了然。

2. **字段说明清单（Schema 元数据）**：全表共 18 个规范字段——包括月度消费额（monthly_spend_usd）、流失概率（churn_probability）、风险等级（risk_band）、建议挽留动作（recommended_action）等，每一列的数据类型和含义清清楚楚。

无论是数据分析师、业务主管，还是后台的 AI 智能体，大家看的都是同一份权威目录，彻底告别“同一份数据、三个版本”的混乱。

## 二、在线 SQL 工作台：不到半秒，揪出 Top 10 高危 VIP 客户

目录理清楚了，查数速度怎么样？我们直接切换到 MOI 内置的 **SQL Editor（在线查询工作台）**，现场跑一次真实的经营排查。

我们向 churn_dashboard_en.vip_risk_scores 发起查询，要求按流失概率从高到低排序，直接拉出客户排名（rank_no）、公司名称（company_name）、合同类型（contract_type）、月度消费额、流失概率以及面临风险的月度营收（monthly_revenue_at_risk_usd）。

按下运行键——**不到半秒（under half a second）**，前 10 家风险最高的 VIP 企业名单瞬间跃然屏上：

- 排在第一位的是 **CloudSail Logistics Inc.**，流失风险高达 **99.87%**；

- 紧随其后的是我们在上一期刚刚讨论过的 **Apex Precision Manufacturing**，流失风险 **99.68%**。

不需要把数据导出到本机、不需要等 IT 排期跑脚本，高管和运营团队在浏览器里就能秒级定位最紧急的业务风险点。

## 三、每一笔查询都有账可查：SQL History 自动留痕

在传统数据平台里，经常出现“谁跑了个大查询把库卡死了”却找不到源头的情况；接入 AI 之后，大家更担心 AI 在后台偷偷查了什么表、花多长时间、有没有报错。

MOI 的 **SQL History（查询历史审计）** 彻底打消了这个顾虑。不管是数据分析师手动写的查询、高管看板自动刷新的取数，还是 AI 智能体通过大白话自动翻译执行的 NL2SQL 查询，**每一条都会自动记入台账**：

- 唯一的查询编号（Query ID）

- 查询类型（查数还是改结构）

- 精确到毫秒的执行耗时

- 成功或失败的完成状态

人与 AI 共用同一套可信数据目录、同一台秒级分析引擎、同一本查询审计账本——这就是企业级数据底座该有的样子。

**本期核心价值速览**

- **数据资产一本账**：统一 Catalog 将 churn_dashboard_en 下的 5 张分析表与 18 列字段元数据清晰归档，支持免代码实时预览。

- **亚秒级极速响应**：在线 SQL 工作台不到半秒即可从 vip_risk_scores 筛出 Top 10 高危大客户，让风险排查不再等待。

- **人机同源全留痕**：分析师、看板与 AI 智能体共用同一数据源，SQL History 自动记录每次查询的 ID、状态与毫秒耗时。
