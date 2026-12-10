---
title: "Enterprise AI in Practice (08): Beyond Documents—Unified Data Catalog and Sub-Second SQL Analytics"
author: MatrixOrigin
description: "Part 2 of the Enterprise AI in Practice series: MOI's Unified Data Catalog turns scattered business tables into a transparent data asset ledger, the built-in SQL Editor surfaces the Top 10 at-risk VIP accounts in under half a second, and SQL History logs every query with full auditability."
tags: ["Technical Insights"]
keywords: ["MOI 5.0", "Unified Data Catalog", "SQL Editor", "SQL History", "Data Foundation"]
date: "2026-12-10T17:00:00+08:00"
publishTime: "2026-12-10T17:00:00+08:00"
image:
  "1": "/images/blog-covers/technical.png"
  "235": "/images/blog-covers/technical.png"
lang: en
status: published
translations:
  zh: moi-5-enterprise-ai-in-practice-08
---

**Series Guide | Part 2: Data Foundation & Governance**

Welcome back to Part 2 of *Enterprise AI in Practice*! In this chapter, we are building the enterprise Data Foundation step by step so AI can truly understand your business and act on live operational data.

**Previously & What's New:** In Article 07, we solved document hallucinations using MOI's Controllable Knowledge Base—combining 11 Smart Segments with unified semantics so AI answers strictly by the book. Yet running a business requires more than reading policies. Every morning, executives want live answers from structured tables: *Which enterprise accounts are most likely to churn next month? How much monthly revenue is at stake? What retention action should we take?* Today, we explore how **MatrixOne Intelligence (MOI) 5.0** organizes scattered business tables into a **Unified Data Catalog** and delivers **sub-second SQL analytics** right in the browser.

## 1. The Unified Data Catalog: Your Company's Master Data Library

::html-demo{src="./images/1.html" height="480" title="Enterprise AI in Practice 08 | Unified Data Catalog and Sub-Second SQL Analytics"}

In most organizations, finding a single trustworthy table feels like a scavenger hunt. Analysts constantly ping Slack channels asking: *"What is the latest churn score table called? Which database is it in? Does risk_band mean high risk or low risk?"*

MOI's **Catalog** eliminates that friction by acting as a single, authoritative master ledger for every data asset in the workspace. Opening the churn_dashboard_en database under the default catalog reveals **5 cleanly organized analytical tables** powering our customer churn initiative:

- customers — core customer profiles

- kpi_snapshot — executive KPI summary metrics

- vip_risk_scores — VIP enterprise churn risk scoring

- model_comparison — predictive model benchmark comparisons

- feature_importance — key drivers behind customer churn

Clicking into vip_risk_scores requires zero SQL to inspect its contents and structure:

1. **Live Data Preview:** Immediately view all **15** scored VIP enterprise customer records in a clean tabular grid.

2. **Schema Metadata:** Inspect all **18** standardized columns—including monthly_spend_usd, churn_probability, risk_band, and recommended_action—with clear data types and field definitions.

Whether it is a data analyst, a business director, or an autonomous AI agent running behind the scenes, everyone consults the exact same authoritative catalog—ending the chaos of "one metric, three conflicting spreadsheets."

## 2. Interactive SQL Editor: Pinpointing Top 10 At-Risk VIP Accounts in Under Half a Second

A clean catalog is only half the story; speed is what turns data into action. Switching to MOI's built-in **SQL Editor**, we run a live executive risk triage directly against churn_dashboard_en.vip_risk_scores.

Our query ranks enterprise customers by churn probability in descending order, pulling rank_no, company_name, contract_type, monthly_spend_usd, churn_probability, and monthly_revenue_at_risk_usd.

Hit **Run**—and in **under half a second**, the Top 10 highest-risk VIP enterprise accounts appear on screen:

- **#1: CloudSail Logistics Inc.** — carrying an alarming **99.87%** churn probability.

- **#2: Apex Precision Manufacturing** — the exact enterprise account we strategized for in Article 07, sitting at **99.68%** churn probability.

No CSV exports to local laptops, no waiting in an IT ticket queue for custom scripts—business leaders and operations teams can isolate urgent revenue risks in real time directly from their browser.

![1.png](./images/1.png)

*Figure 1 | MOI Unified Data Catalog and vip_risk_scores structured table schema view.*

## 3. Full Query Accountability: Automatic Tracking in SQL History

Legacy data platforms often suffer from a familiar nightmare: someone runs a massive unoptimized query that slows the database to a crawl, and nobody knows who triggered it. Once AI agents start querying tables autonomously, IT leaders worry even more about hidden workloads and silent errors.

MOI's **SQL History** removes that blind spot completely. Every single query—whether hand-written by an analyst, triggered automatically by an executive dashboard refresh, or translated from plain English by an AI agent via NL2SQL—is automatically logged in a unified ledger capturing:

- Unique **Query ID**

- **Query Type** (analytical read vs. schema modification)

- **Millisecond-precision execution time**

- **Completion status** (succeeded or failed)

Humans and AI share the same trusted Catalog, the same sub-second analytical engine, and the same transparent audit trail. That is what an enterprise-ready data foundation looks like.

## 4. Key Business Takeaways

- **One Authoritative Data Ledger:** The Unified **Catalog** organizes all 5 churn analytics tables and 18 schema columns under churn_dashboard_en with zero-code **Data Preview**.

- **Sub-Second Risk Triage:** The built-in **SQL Editor** surfaces the Top 10 at-risk VIP accounts from vip_risk_scores in under half a second—including **CloudSail Logistics Inc. (99.87%)** and **Apex Precision Manufacturing (99.68%)**.

- **Unified Human + AI Governance:** **SQL History** automatically logs every analyst, dashboard, and NL2SQL agent query with full ID, status, and millisecond latency tracking.
