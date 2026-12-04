---
title: "Enterprise AI in Practice (04): More Than Copywriting—Inside MOI's Isolated Cloud Sandboxes and Self-Hosted Compute Runtimes"
description: 'Article 4 of the Enterprise AI in Practice series: a live walkthrough of MOI managed cloud sandboxes and self-hosted runtimes, showing how AI runs code securely with network allowlists, taps into local GPUs, and delivers 16 customer churn analysis artifacts.'
author: MatrixOrigin
tags: ["Technical Insights"]
keywords: ["MOI 5.0", "Cloud Sandbox", "Self-Hosted Runtime", "GPU", "Enterprise AI"]
date: "2026-12-04T17:00:00+08:00"
publishTime: "2026-12-04T17:00:00+08:00"
image:
  "1": "/images/blog-covers/technical.png"
  "235": "/images/blog-covers/technical.png"
lang: en
status: published
translations:
  zh: moi-5-enterprise-ai-in-practice-04
---

**Series Guide | Part 1: Getting Started & Core Capabilities (Articles 01–06)**

**Previously & What's New**: In Article 03, we equipped AI with hands and feet—connecting it to WeCom, Feishu, GitHub, and custom MCP tools. Yet as teams push deeper into real operations, drafting text and searching docs isn't enough; businesses want AI to **run heavy data analysis, crunch financial models, and train customer churn predictors**. Today, we pop the hood on MOI's execution engine to see how AI safely writes and runs real code across cloud sandboxes and local GPUs.

## 1. What Keeps Security Leaders Up at Night When AI Runs Code?

The moment someone suggests letting AI write and execute code autonomously, every CISO and IT director asks three urgent questions:

*"Could rogue AI code crash our production servers?"*

*"What if it reaches out to unauthorized external websites and leaks sensitive customer lists?"*

*"We have strictly confidential files that can never leave our intranet—and dedicated GPU servers sitting on-premise. Can AI run locally on our own hardware?"*

MOI answers all three concerns with a clean, dual-track compute architecture: **Managed Cloud Sandboxes** paired with **Self-Hosted Runtimes**.

In plain English, **what is a Sandbox?** Picture a **fully sealed, sterile laboratory**. Inside this isolated room, AI can freely run experiments, execute Python scripts, and train machine learning models. Even if a script hits an error or "spills a reagent," it can never touch or contaminate your core corporate systems—and only verified, approved outputs leave the lab.

## 2. Live Walkthrough: Switching Seamlessly Between Cloud Labs and Private Hardware

<iframe width="100%" height="480" src="https://player.bilibili.com/player.html?bvid=BV1zLyUzaERh&page=1" frameborder="0" scrolling="no" allowfullscreen="true" title="Enterprise AI in Practice 04 | Cloud Sandboxes and Self-Hosted Compute Runtimes"></iframe>

In the demo video, we navigate to **Runtime Environments** in the Resource Center to see how MOI balances rock-solid security with raw compute power:

### 1. Zero-Ops Managed Cloud Sandboxes with Storage & Network Allowlists

Clicking **Create Managed Environment** lets administrators spin up a cloud sandbox as easily as filling out a short form—no infrastructure scripting required:

Name the environment and attach dedicated compute resources;
Provision persistent disk storage (for example, **10 GB**) to reliably store datasets, intermediate scripts, and trained models;
**The Critical Security Switch**: Toggle network access cleanly between **Allowlist** mode and **Unrestricted** mode. With Allowlist enabled, the sandbox can only communicate with company-approved domains, shutting the door on unauthorized data exfiltration.

![1.png](./images/1.png)

*Figure 1 | MOI Cloud Sandbox (Create Managed Runner) compute binding and network allowlist.*

### 2. One Command to Connect Local Hardware: Zero Data Egress, Full GPU Utilization

What if sensitive files cannot leave your corporate network, or your team already invested in Apple Silicon workstations or NVIDIA GPU servers?

In the demo, we click **Connect Self-hosted Environment**, enter a name (such as mac-studio-gpu-runner-en), and MOI instantly generates a **single, one-time secure registration command**. Paste and run that command on your local machine or intranet server, and in under 30 seconds your private compute node appears inside MOI's runtime selector. **Cloud intelligence orchestrates local hardware directly—while confidential data never leaves your perimeter.**

## 3. Battle-Tested in Production: 16 Deliverables Built End-to-End in One Sandbox Run

Theory is cheap—results are what matter. The final segment of the demo showcases what MOI's Managed Cloud Sandbox accomplishes on a real enterprise analytics workload.

Inside the **Automated Customer Churn** session, MOMO independently executes a project that typically takes a data scientist several days:

1. Automatically explores, profiles, and cleans historical data across **2,000 enterprise customers**;

2. Trains and benchmarks **5 mainstream machine learning models** (powered by scikit-learn);

3. Achieves a strong **0.8734 AUC score** on the test set (on a 0-to-1 scale, nearing 0.9 indicates high precision in flagging high-risk accounts);

4. Packages **16 complete, reproducible deliverables**—including every Python script, trained model binaries, high-resolution evaluation charts, and a risk-scored VIP customer CSV—neatly stored inside the workspace volume and ready for downstream business workflows.

## 4. Key Business Takeaways

**Safe, Isolated Code Execution**: Managed cloud sandboxes combined with strict network allowlists let AI perform real data science without crossing corporate security boundaries.

**Hybrid Cloud + On-Premise Flexibility**: Register local workstations or private GPU servers in a single command—keeping sensitive data on-premise while maximizing existing hardware investments.

**End-to-End Analytical Delivery**: From raw data cleaning and multi-model benchmarking to 16 reproducible artifacts, AI moves beyond drafts to full project execution.
