---
title: "MatrixOne Intelligence 5.3 | Manage agent sharing and tools, review chats and track token usage"
author: MatrixOrigin
description: "MatrixOne Intelligence (MOI) 5.3 is now available: share agents as web apps with configurable access, review past conversations in agent logs, manage and assign MCP tools by service, and track token usage and response times for each turn, plus improvements across knowledge bases, prompts, WeCom, automation, sandboxes, and Genesis pricing."
tags: ["Product Center"]
keywords: ["MOI 5.3", "Agent Web Apps", "Conversation Logs", "MCP Tool Management", "Token Usage"]
date: "2026-12-30T17:00:00+08:00"
publishTime: "2026-12-30T17:00:00+08:00"
image:
  "1": "/images/blog-covers/product.png"
  "235": "/images/blog-covers/product.png"
lang: en
status: published
translations:
  zh: moi-5-3-release
---

An agent that helps customers choose a product needs different tools from one that tracks a project for an internal team. In both cases, teams need to know how well the agent answers questions, how quickly it responds and how many tokens it uses.

MatrixOne Intelligence (MOI) 5.3 is now available. This release gives teams more control over access to agent web apps, adds conversation logs, simplifies MCP tool management and shows token usage and response times for each turn.

## MatrixOne Intelligence for enterprise AI agents

Teams build agents and data applications in AI Studio, store and query business data in MatrixOne, and use Genesis to access and manage models.

![MOI platform architecture](./images/1.png)

*Figure 1 | How AI Studio, MatrixOne and Genesis connect data, workflows and applications*

## What’s new in MOI 5.3

### 1. Share agents as web apps and choose who can use them

An agent’s web app is a standalone chat page. Guests can try it without signing in, with permissions set by a workspace role. Teams can also limit access to signed-in workspace members who have permission to use the agent.

New teammates can ask “Which milestones are at risk?” right from the welcome page. Each custom agent can offer up to four conversation starters in both the workspace and the web app.

![Welcome screen with four conversation starters](./images/2.png)

### 2. Review past conversations in agent logs

When a user reports an inaccurate answer, team members with viewing permission can find the conversation by source and date. Reviewing each question and reply in context helps pinpoint where the agent went wrong.

If users keep asking similar follow-up questions, teams can compare those exchanges to decide which instructions to clarify in the prompt and what information to add to the knowledge base.

![Filter conversations by source](./images/3.png)

### 3. Connect a system once and share tools across agents

A reporting agent needs milestones and progress updates. A cost analysis agent needs budgets. Both can use a single MCP connection to the project tracker.

MOI groups tools by service. Teams can assign all enabled tools or select a few, so the reporting agent can check progress without access to the budget tool.

![Assign MCP tools by service](./images/4.png)

For public MCP services that use OAuth 2.0, MOI checks required fields before authorization so teams can catch missing details early.

### 4. See token usage and response times for each reply

When choosing a model or refining a prompt, teams can compare answers to the same question. If both answers meet their needs, they can see which uses fewer tokens and which reaches the user sooner.

Each reply shows input and output tokens, the cache hit rate and two timings. Time to first token measures how long users wait for the answer to begin. Total response time measures how long they wait for the full answer.

![Check token usage below a reply](./images/5.png)

## Other improvements

- Knowledge bases: Teams can find files and tables by name across pages in a knowledge base. Multi-document Q&A and hybrid search make fewer repeat queries.
- Custom agents: System prompts now allow 10,000 characters, up from 5,000.
- WeCom setup: MOI selects the agent’s default model and connects after QR authorization.
- Automation and workflows: Teams can check the next run in the task’s time zone and review, copy or export past operator test results.
- Roles and service accounts: Admins can group roles by tag, grant separate permissions to view and use agents, and edit service account permissions and model quotas. Unavailable permissions no longer appear as options.
- Managed sandboxes: Sandboxes have separate sizing and billing. Web terminal and Astra sessions renew automatically.
- Genesis pricing: The model marketplace lists peak and off-peak rates for eligible models.

## Welcome bonus

Sign up for MOI and verify your identity.

**200 Credit**

## Product and learning resources

Open MOI Workbench: https://moi.matrixorigin.cn/

Read the MOI docs: https://docs.matrixorigin.cn/moi/en/5.0/get-started/welcome.html

Watch on Bilibili: https://space.bilibili.com/1291960092/lists/9638241?type=season

![Scan to register for MOI](./images/6.png)

*Figure 2 | Scan to register for MOI*

![Join the MOI community](./images/7.png)

*Figure 3 | Join the MOI community*
