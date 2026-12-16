---
title: "Enterprise AI in Practice (12): Native Executive Dashboards Without External BI"
author: MatrixOrigin
description: "The opening article of Part 3 in Enterprise AI in Practice: explore MOI's Native Data Dashboard—no third-party BI required. Build a live executive cockpit directly on five lakehouse SQL tables in the Unified Catalog, with KPI cards and charts running on real-time SQL and native controls for editing, adding charts, one-click refresh, and alerts."
tags: ["Technical Insights"]
keywords: ["MOI 5.0", "Native Data Dashboard", "Executive Dashboard", "Customer Churn", "No External BI"]
date: "2026-12-16T17:00:00+08:00"
publishTime: "2026-12-16T17:00:00+08:00"
image:
  "1": "/images/blog-covers/technical.png"
  "235": "/images/blog-covers/technical.png"
lang: en
status: published
translations:
  zh: moi-5-enterprise-ai-in-practice-12
---

**Series Guide | Part 3: Deep Dive & Industry Scenarios** Welcome to Part 3 of *Enterprise AI in Practice*. Across Part 2 (Articles 07-11), we built a rock-solid enterprise data foundation in MatrixOne Intelligence (MOI) 5.0 -- spanning governed Knowledge Bases, a Unified Data Catalog, elastic compute, multimodal pipelines, and full-stack observability. Starting with this installment, we move into deep fusion and real-world scenarios to show what happens when **Data, Compute, and AI** close the last mile together. **Previously & What's New:** In Article 11, we achieved transparent full-stack operations with job monitoring, SQL latency tracking, and audit logs. Yet no matter how smoothly the backend runs, executives start every morning with a much simpler question: *"Which key accounts are at risk of churning today, how much revenue is on the line, and can I see it the second I open my screen?"* In this article, we explore MOI's **Native Data Dashboard** -- an executive command center built directly on top of your live data foundation, with zero external BI tools required.

## 1. The Enterprise Bottleneck: Why External BI Breaks the AI Loop

::html-demo{src="./images/1.html" height="480" title="Enterprise AI in Practice 12 | Native Executive Dashboards Without External BI"}

Historically, answering a straightforward executive question triggered a slow, fragile "data relay race." Data engineers wrote SQL queries to export tables, synced them into a third-party BI suite, reconfigured role-based permissions, rebuilt charts, and scheduled batch refreshes.

Beyond paying for yet another software license, this disjointed workflow created a notorious credibility gap: **your AI model just finished computing fresh churn predictions, yet the executive BI dashboard is still displaying yesterday's stale numbers.** When analytics and AI live in separate silos, insights lose their urgency before they ever reach the boardroom.

MOI 5.0 eliminates that gap by embedding interactive, SQL-powered dashboards directly into the data foundation.

## 2. Live Walkthrough: A Live VIP Churn & Retention Executive Dashboard

In our live walkthrough, we navigate directly to **Data Processing -> Dashboard** inside MOI and open a production **Enterprise Customer Churn and VIP Retention Dashboard**. Unlike static slide decks or exported spreadsheet screenshots pasted into chat groups, every element on this screen is alive.

**Five Core Business Tables Pinned Directly to the Top**

Across the top of the dashboard, MOI clearly displays its direct connection to five live tables inside the churn_dashboard_en database:

customers -- Customer master profiles

kpi_snapshot -- Core executive operating KPIs

vip_risk_scores -- Real-time VIP churn risk scores

model_comparison -- Predictive model performance benchmarks

feature_importance -- Key behavioral drivers behind customer churn

Think of it as an open-kitchen restaurant connecting the back-of-house data foundation directly to the executive dining table: the moment a dish leaves the stove, it lands on the table with zero middlemen or manual handoffs.

![1.png](./images/1.png)

*Figure 1 | MOI Native Data Dashboard querying 5 live lakehouse SQL tables with zero external BI*

**Every KPI Card and Chart Runs on Live SQL**

Not a single metric card or risk-distribution bar chart on this screen is hardcoded. Every visual queries live tables in the MOI **Unified Catalog** via real-time SQL. Whenever new operational records land -- or an AI Agent finishes a fresh churn-scoring run and updates vip_risk_scores -- the executive dashboard reflects the latest reality immediately.

**Four Native Controls Unifying Operations and Decision-Making**

Along the top toolbar, MOI integrates four built-in controls that put governance and agility right in the hands of business teams:

**Edit Dashboard:** Drag-and-drop layout customization that business analysts can handle themselves without filing IT tickets.

**Add Chart:** Need a new breakdown before a board review? Add a live chart in seconds instead of waiting weeks for an external BI sprint.

**Refresh All:** One click before the morning leadership standup guarantees every widget on screen reflects the exact current state of the business.

**Alert Records:** Flips analytics from *people hunting for numbers* to *numbers alerting people*. Whenever a critical threshold trips -- such as a sudden spike in high-risk VIP revenue exposure -- MOI automatically logs an auditable alert so anomalies never slip through the cracks.

## 3. Why Executives and Data Teams Prefer Native Dashboards

Too many enterprises invest heavily in standalone BI suites only to watch them become "shelfware" used by two or three specialists. MOI's Native Data Dashboard removes the three biggest adoption blockers:

**Zero Data Movement, Zero Sync Lag:** Your data is already governed, modeled, and scored inside MOI. Visualizing it in place eliminates cross-system ETL transfers, latency windows, and broken sync pipelines.

**No Duplicate Licensing or Permission Sprawl:** Stop buying separate BI seats and maintaining parallel access-control lists. Inside a single MOI workspace, raw tables, AI Agents, and executive dashboards share one unified security boundary.

**Closing the Last Mile from Data Engineering to Executive Action:** Even the most accurate predictive model delivers zero ROI if leadership cannot see it in time to act. Native dashboards turn every AI computation into an immediate, visual basis for executive decisions.

## 4. Key Business Takeaways

**Zero External BI Required:** Build interactive executive dashboards directly on top of MOI's Unified Catalog (such as the five live tables in churn_dashboard_en), cutting third-party BI licensing and ETL maintenance costs.

**Real-Time Freshness:** Every KPI card and chart runs live SQL; the instant an AI model updates risk scores, leadership sees the updated numbers.

**Built for Action and Governance:** Native **Edit Dashboard**, **Add Chart**, **Refresh All**, and **Alert Records** controls keep teams proactive and audit-ready.
