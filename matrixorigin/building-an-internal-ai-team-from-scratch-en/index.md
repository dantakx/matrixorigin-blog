---
title: "Building an Internal AI Team from Scratch: A Frontline Perspective"
author: MatrixOrigin
description: "A frontline perspective on building an internal AI team from scratch: start with one accountable leader, run the first workflow with a small end-to-end team, prioritize projects by business impact, and define where Matrix Origin's MOI platform fits and when to step back."
tags: ["Technical Insights"]
keywords: ["Internal AI Team", "Enterprise AI Adoption", "MOI", "Engineering Drawings", "Project Prioritization"]
date: "2026-12-09T17:00:00+08:00"
publishTime: "2026-12-09T17:00:00+08:00"
image:
  "1": "/images/blog-covers/technical.png"
  "235": "/images/blog-covers/technical.png"
lang: en
status: published
translations:
  zh: building-an-internal-ai-team-from-scratch
---

When helping clients build an internal AI team from scratch, we usually recommend starting with one person who can take responsibility for business outcomes, then adding one or two engineers who can take the system into production.

In conversations with manufacturers, we often hear a question like this: “We have tens of thousands of historical engineering drawings. Can you help us build an AI solution?”

As we dig deeper, the needs become more specific. Design engineers want to find reusable historical designs faster. Quality teams need to verify drawing versions and critical dimensions. Process engineers want to know how similar parts were manufactured in the past. All three use the same set of drawings, but the people involved, the data they need, and the acceptance criteria are different.

So the first thing we do with a client is walk through the real workflow with the people who do the work. We identify which step is most worth improving, how the improvement will be validated, and who will own the system after it goes live.

## 1. Start with the Right Person — Someone Who Can Talk to the Shop Floor, Finance and IT

We recommend finding a leader who combines sound business judgment with engineering knowledge. Ideally, this person is selected from within the company or hired for the long term. They will represent the business in making decisions and will be accountable for the results.

![Engineering drawing with dimensions and a flange component](./images/1.png)

On site, this person should be able to ask design engineers: How do you usually find a drawing? Where are people most likely to pick the wrong version? What tends to be missed during review? Back in the meeting room, they should be able to discuss with Finance how saved labor hours translate into measurable value, and with IT whether data should come from the PDM system or file servers, how permissions should be inherited, and who will handle system failures.

When helping a client identify or assess candidates, we use a very practical test: ask the person to spend two hours in the engineering department talking with the department lead and two or three frontline engineers. Afterwards, they should be able to explain how a drawing moves from design through review to release; which steps take the most time or are most error-prone; which systems and files those steps depend on; what can be handled by software and what must remain with people; and roughly how much time could be saved — and how to prove it.

The deliverable should be a project assessment that supports a real decision. For example, if drawing searches are slow mainly because file names are inconsistent and there are too many historical versions, the first step is to define the authoritative versions and the search scope. Choosing a model is secondary. If the main issue is that reviewers miss dimensions or tolerances, start by sampling a batch of real drawings. Determine which fields can be recognized reliably, which rules can be checked automatically, and which exceptions still require an engineer’s review.

We work alongside this person on these decisions during the first few projects. Over time, they should turn those decisions into project scope, budgets and acceptance metrics — and then check after launch whether the expected results have actually been achieved.

## 2. Start with Two or Three People, and Keep the Same Team from Discovery Through Operations

For the first projects, we recommend giving a small team end-to-end responsibility, from requirements discovery through production operations, without changing the people midway.

The business and technology lead selects use cases, defines metrics, coordinates resources, and shares accountability with the business department for delivery outcomes.

The frontline deployment engineer follows real users through their workflows, connects data, builds applications, organizes trials and makes changes based on feedback from the field. For drawing search, for example, this engineer should sit beside a design engineer and observe the keywords they use and how many pages they browse before finding the drawing they need.

The systems engineer handles enterprise integration, data processing, access control, deployment and operational monitoring. If the team has only two people, the deployment engineer can also cover this work, making good use of the company’s existing IT capabilities.

At this stage, we generally recommend holding off on hiring dedicated algorithm researchers or product managers. What matters most early on is having people who can handle real-world complexity: legacy PDM and ERP systems, the same part assigned different IDs in three systems, scans too blurry for even a person to read, and unwritten rules that only experienced technicians know.

Reporting lines should be clear from the outset:

- The business department confirms the workflow and signs off on the results.

- The operations lead decides the budget and project priorities.

- IT is responsible for data, security and governance of the production environment.

- The AI team is responsible for delivery and system performance.

In day-to-day work, engineers must have direct access to frontline users. A technical manager can explain which checks are required by the review procedure, but only the engineers doing the work know which drawing annotations are easiest to misread and who normally makes the call when an exception comes up. You discover these things by watching people work; they rarely surface in a meeting room.

As the project pipeline grows, the team can split into several small delivery squads, each with a business lead and a technical lead. Each squad should still be as small and complete as possible. Every handoff between discovery, product, development and implementation risks losing business context. The people building the system should spend time with the people who will use it every day.

![Start small: a team of 2-3, get one workflow running first, hand over ownership gradually](./images/2.png)

## 3. Get One Workflow Working First, Then Build a Platform for What Is Reusable

Take engineering drawings as an example. If the client can already identify the authoritative version and has records of drawing-search times, we recommend starting with drawing search and historical design reuse for a single part family.

Use real questions raised by engineers in their daily work to evaluate the pilot. Focus on three things: how long it takes to find a drawing, whether the result is the correct version, and whether users can click through to the original drawing to verify it. That last point matters: engineers will not trust an answer whose source cannot be traced.

When moving into drawing review, formats and image quality vary, so recognition needs to be validated field by field — dimensions, tolerances, materials and so on. Review rules can be rolled out in stages. The system should flag potential issues and attach supporting evidence; engineers should handle high-risk items and exceptions. This lets the business see exactly which step the system has improved. If something goes wrong, the engineering team can also determine whether the cause was document parsing, version linking or rule evaluation.

The platform layer can be provided by Matrix Origin’s MatrixOne Intelligence (MOI). The client team can use it to connect documents and structured data, build knowledge bases, configure workflows and run AI agents. The client’s business team defines the business rules — for example, what counts as an authoritative version, which standard governs tolerances, and which cases require human review.

Once these responsibilities are clearly separated, the data connections, version links and access controls established for drawing search can be reused directly for drawing review and process-knowledge search.

For the first projects, we mainly handle platform deployment and drawing parsing, with the client’s engineers involved throughout. Starting with the second use case, we move into a supporting role and let the client team take the lead.

## 4. Prioritize Projects by Business Impact, and Reserve Capacity for Systems Already in Production

When resources are limited, we compare candidate projects side by side with the client: how much net value each is expected to generate, how many engineering person-weeks it will take, and how quickly the benefits can be realized.

The table below illustrates three candidate projects using the same set of drawings. The figures are illustrative and are intended only to show the calculation.

![Illustrative comparison of three candidate projects](./images/3.png)

The formula is: (expected annual benefit × probability of realization − annual operating cost) ÷ engineering person-weeks.

Drawing review has the largest potential benefit. However, it must handle drawings in different formats and at different quality levels, and it involves more rules. Its probability of realization is therefore lower, and the investment is greater. Drawing search has a clearly defined scope and can be validated in a few weeks, making it a better candidate for the first wave.

Prioritization should also account for reuse. Once drawing search is complete, data connections, version linking and access controls are already in place. Suppose that this reduces the effort required for drawing review from 12 person-weeks to 8. Its net value per person-week then rises to approximately RMB 88,000, putting it ahead of process-knowledge search. The order of projects should therefore maximize the return across the portfolio as a whole; the return of an individual project is only one input.

Benefits must be calculated separately, using consistent definitions. Establish a baseline before the project starts. After launch, the business department confirms operational changes, and Finance verifies any financial benefits. For drawing search, a reduction in average search time counts as an efficiency improvement. If the time saved is used to complete more drawing reviews, track the actual increase in throughput. Count something as a financial benefit only when there is a verifiable reduction in spending — for example, lower outsourced design costs or less rework caused by drawing-version errors. Development, compute, inference, operations and human-review costs must all be included.

Once the team is operating steadily, a reasonable starting allocation of capacity is 60% for new projects, 20% for maintaining existing systems, 15% for building shared capabilities and 5% for technical evaluation. Adjust this as the number and complexity of production systems change. Drawing templates get updated, ERP systems are upgraded and review rules change — all of these create maintenance work. Reserve time for it, and the next wave of projects will have a reliable foundation to build on.

## 5. What Matrix Origin Does — and When to Step Back

When a client is just getting started, there is often no one internally who has delivered this kind of project before. The company may also lack specialist capabilities such as drawing parsing and complex systems integration. If it waits until the team is fully hired and has figured everything out, a high-value project could be delayed by six months. Suppose a drawing-review project could prevent hundreds of thousands of renminbi in rework losses each month. The value lost during a six-month delay could easily exceed the cost of bringing in an external team to work alongside the client.

At this stage, Matrix Origin focuses on four things: working with the client to assess use cases and shortlist projects; deploying the MOI platform and connecting the first data sources and permissions; delivering the initial projects, including drawing parsing and evaluation; and coaching the client’s own engineers through real project work.

Some responsibilities should remain with the client from day one: the implementation roadmap, business rules, data governance and accountability for business outcomes. We can add capacity and specialist expertise, but the company itself must lead the transformation.

From the first project onward, the client’s engineers should participate in data integration, rule reviews, go-live and incident handling. We consider a handover successful when business users can modify and approve rules themselves, IT can manage permissions and the production environment, and internal engineers can maintain workflows and rerun evaluations.

At that point, we step back into a supporting role. When the next use case emerges, the client already has people who can assess it, people who can build it, and people who can handle issues after launch.

![A team is built when it can deliver and operate independently](./images/4.png)

## 6. In Year One, Let Delivery Results Determine How Fast the Team Grows

By year-end, we compare two projects of similar complexity with the client — for example, drawing search and the later process-knowledge search project. How much time did the first project take to connect data, sort out permissions, define rules and run evaluations? Which components did the second project reuse, and how much engineering time did that save? Can the business impact be verified? And how well did the project led by the client’s own team perform?

![First-year roadmap splitting responsibilities between the client team and Matrix Origin](./images/5.png)

The number of AI agents deployed and the number of people using them are worth tracking, but they are only context. If the client can deliver projects of similar complexity faster and faster, has someone looking after each system after launch, can verify the results, and needs us less and less to make it happen, then the internal AI team has truly been built.
