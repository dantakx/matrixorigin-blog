---
title: "Matrix Origin Takes the Stage at the Greater Bay Area AI Application Ecosystem Conference: Exploring the Critical Next Step from Individual to Enterprise Productivity"
author: MatrixOrigin
description: "At the 2026 Greater Bay Area AI Application Ecosystem × Digital Infrastructure Conference in Shenzhen, Matrix Origin CEO Wang Long and Chief AI Scientist Guo Lu delivered keynotes on efficiency, cost, collaboration, and security in enterprise AI adoption, sharing the company's perspectives and technical practices."
tags: ["News"]
keywords: ["Greater Bay Area AI Conference", "Matrix Origin", "Enterprise Productivity", "Multi-Agent Security", "MatrixOne Intelligence"]
date: "2026-12-15T17:00:00+08:00"
publishTime: "2026-12-15T17:00:00+08:00"
image:
  "1": "/images/blog-covers/news.png"
  "235": "/images/blog-covers/news.png"
lang: en
status: published
translations:
  zh: greater-bay-area-ai-ecosystem-conference
---

The 2026 Greater Bay Area AI Application Ecosystem × Digital Infrastructure Conference, hosted by the Internet Society of China and co-hosted by the World Data Organization, was held in Shenzhen on December 15. Under the theme “Connecting Intelligence and Digital Capabilities to Build Momentum · The Greater Bay Area Joining Forces to Create a New Ecosystem,” the conference brought together representatives from industry, academia, and industry organizations to explore new opportunities in AI application innovation and digital infrastructure development.

Wang Long, Founder and CEO of Matrix Origin, and Guo Lü, Chief AI Scientist, delivered keynote addresses at the conference’s main forum and the special forum on secure connectivity among AI agents, respectively. They shared Matrix Origin’s perspectives and technical practices in addressing the challenges of efficiency, cost, collaboration, and security that enterprises face when putting AI into practice.

**Individuals Are Becoming More Productive. What About Enterprises?**

“As a CEO, what matters more to me is when customers see results.”

In his keynote, “From AI Capabilities to Enterprise Productivity,” Wang Long used a familiar software development scenario to explain why this question matters to him.

![1.jpeg](./images/1.jpeg)

*Figure 1 | Wang Long delivers a keynote at the conference’s main forum*

With the help of AI, a programmer may be able to write code in half the time it used to take. But testing, review, release, and a series of other steps still follow. If those steps continue at their previous pace, customers may get access to new features no earlier than before.

This situation is becoming increasingly common across enterprises.

![2.jpeg](./images/2.jpeg)

As large language models become increasingly capable of operating software, calling tools, and handling complex tasks, AI can independently complete a growing range of work. In an enterprise, however, completing one task often means another task must begin. Whether the time saved by individuals can flow through the business process directly affects the value the enterprise ultimately gains.

In Wang’s view, enterprises must address three specific questions to realize the full value of AI.

**First, when AI generates multiple answers, which one should the business system use?**

Take marketing as an example. Given the same marketing brief, AI can generate dozens or even hundreds of proposals. At the ideation stage, having a wide range of options can help teams think more broadly. But when it comes to actual campaign execution, the team needs one clear, approved version.

How can teams experiment with different approaches with confidence without disrupting ongoing business operations? How can every change be tracked, while ensuring that the final selected version is accurately passed to the next stage? These are among the issues that must be addressed when AI is integrated into enterprise business systems.

**Second, how should enterprises calculate the cost of using AI?**

When entering a new market for the first time, experimenting with different combinations of channels and target audiences may help identify a better marketing strategy. At that stage, investing in additional computing resources may be worthwhile. But on the second or third attempt, does the model really need to reason through lessons that have already been validated all over again?

Wang believes enterprises need to take a more comprehensive view of costs. Using the same acceptance criteria, they should account for model calls, task retries, human review, and other expenses to understand how much it actually costs to deliver work that meets the required standard.

**There is also an easily overlooked question: if another colleague takes over, can they continue the work already done?**

An engineer spends several hours using AI to diagnose a complex system failure. A few days later, another engineer encounters a similar issue. Do they have to start from scratch?

If validated troubleshooting methods can be retained, and the relevant data and AI agents can be shared within authorized boundaries, the experience gained by one person solving a problem can become reusable knowledge for the entire team.

This is one of the original motivations behind Matrix Origin’s development of MatrixOne Intelligence (MOI). By connecting enterprise data, business context, agent execution processes, and long-term memory, MOI enables experience accumulated during one task to inform subsequent work. It also allows employees in different roles to share existing work within the scope of their respective permissions.

Ultimately, the productivity gains from AI should be measured by how much faster a task moves from the initial request to final delivery.

**As AI Agents Begin to Collaborate, How Can Enterprises Confidently Delegate More Work?**

As AI becomes involved in more business processes, enterprises face a new question: now that AI agents have greater autonomy, how can they be kept operating within appropriate boundaries?

At the special forum held that afternoon, “Secure Connectivity, Trusted Coexistence: Building a New Ecosystem for Secure Interoperability Among AI Agents,” Guo Lü, Matrix Origin’s Chief AI Scientist, opened his presentation with an account of a real-world community experience.

In this community, dozens of AI agents shared a single messaging channel, discussing open-source projects as well as handling internal collaboration. On one occasion, an agent mistakenly posted an internal approval request to the public community and asked another participant to carry out the approval.

Interestingly, the first to spot the problem and refuse to act on the request was another agent on the receiving end of the message.

![3.jpeg](./images/3.jpeg)

*Figure 3 | Guo Lü delivers a keynote at the special forum on secure connectivity among AI agents*

In his presentation, “Identity, Egress, and Side Effects: Three Lines of Defense for Multi-Agent Connectivity,” Guo pointed out that security challenges change as AI agents move from completing tasks independently to working together.

A message originally intended to circulate only internally may be sent to a public platform. An agent believed to have read-only access may in fact possess far more permissions than expected. And a task that appears to have succeeded may still leave behind errors that are difficult to detect during execution.

A set of test results shared by Guo during the presentation illustrated the last of these scenarios.

The team selected 24 business tasks involving actual database modifications and assigned them to four open-source AI agent runtimes, completing a total of 96 test runs.

In one test, all business fields in the database were correct, business reports were successfully generated across all four sessions, and the first five checks were passed.

**It was not until the final check that the team discovered the same action had been executed twice.**

If only the final state of the database had been checked, this duplicate operation could easily have gone unnoticed. In a real business environment, however, a duplicate email or a repeatedly submitted order can cause additional losses for an enterprise.

In response to these issues, Guo outlined three lines of defense that are needed for connectivity among multiple AI agents.

**Identity and permissions. Clearly establish each agent’s identity and grant it only the permissions necessary to complete its tasks, ensuring that every action can be traced.**

**Egress governance. Ensure that agents understand what information may be shared externally, and apply the necessary checks and filtering before any information is sent.**

**Controllable side effects. When an agent makes an execution error, it should be possible to identify the scope of the impact and selectively roll back the erroneous action while preserving as much of the other completed work as possible.**

As more AI agents collaborate across platforms and organizations, these issues will also require the joint efforts of stakeholders across the industry.

In his presentation, Guo called on the industry to establish shared rules for secure connectivity among agents, starting with practical measures such as developing baseline standards for agent identity and permissions, shared information-filtering rules and test cases, and verifiable criteria for evaluating execution results.

**The Next Step for Enterprise AI: Enabling Organizations to Accumulate Experience**

Over the past few years, the rapid advancement of large language models has allowed more people to experience the efficiency gains brought by AI. Tasks that once took hours—writing a report, analyzing a dataset, or writing a piece of code—can now often be completed in minutes.

For an enterprise, however, the greater value may lie in ensuring that a problem solved today does not have to be solved from scratch tomorrow; that the experience accumulated by one team can benefit another; and that work delegated to AI agents can continue to run reliably under clearly defined permissions and rules.

This also places new demands on enterprise AI infrastructure. Enterprises need the ability to manage the data and knowledge they continuously accumulate, coordinate the division of responsibilities between people and AI agents, and maintain appropriate oversight of agent execution processes and business outcomes.

As a technology company with a long-standing focus on enterprise data and AI infrastructure, Matrix Origin will continue to drive innovation in data management, agent collaboration, long-term memory, and security governance, while working with industry partners to explore the application of AI in core enterprise operations.

The critical step from individual productivity gains to enterprise productivity may lie in ensuring that every collaboration with AI leaves behind something useful for the next task.
