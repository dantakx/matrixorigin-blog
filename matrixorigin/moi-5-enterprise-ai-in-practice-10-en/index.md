---
title: "Enterprise AI in Practice (10): Teaching PDF Charts to Talk with a 10-Node Multimodal Visual RAG Pipeline"
author: MatrixOrigin
description: "Part 2 of the Enterprise AI in Practice series: a walkthrough of MOI Data Workflows and the 10-node enterprise_saas_knowledge_pipeline—visual manifests plus image embeddings make architecture diagrams, trend charts, and scanned contracts searchable alongside text, with automatic lineage registration."
tags: ["Technical Insights"]
keywords: ["MOI 5.0", "Data Workflows", "Visual RAG", "Multimodal Pipeline", "Data Lineage"]
date: "2026-12-12T17:00:00+08:00"
publishTime: "2026-12-12T17:00:00+08:00"
image:
  "1": "/images/blog-covers/technical.png"
  "235": "/images/blog-covers/technical.png"
lang: en
status: published
translations:
  zh: moi-5-enterprise-ai-in-practice-10
---

**Series Guide | Part 2: Data Foundation & Governance** Welcome back to Part 2 of *Enterprise AI in Practice*! We have already mastered plain-text policies, structured business tables, and an elastic, zero-copy Data Fabric. Now we tackle the hardest challenge in enterprise knowledge management: **complex, multimodal unstructured documents**. **Previously & What's New:** In Article 09, we saw how MOI's Data Fabric cuts idle compute bills and enables zero-copy cross-department sharing. Yet open any real corporate file cabinet and you immediately notice a painful truth: **the most valuable business intelligence rarely lives in plain text.** System architecture diagrams in RFPs, trend charts in quarterly review decks, dense parameter tables in product manuals, and stamped scanned contracts all stump conventional AI—which scrapes out fragmented text while throwing every chart into the trash. Today, we tour **MatrixOne Intelligence (MOI) 5.0's Data Workflows** and inspect a live **10-node multimodal pipeline (`enterprise_saas_knowledge_pipeline`)** that makes both text and visual charts searchable.

## 1. The Visual DAG Canvas: A Transparent Automated Document Factory

::html-demo{src="./images/1.html" height="480" title="Enterprise AI in Practice 10 | 10-Node Multimodal Visual RAG Pipeline"}

Engineers call orchestrated data pipelines **DAGs (Directed Acyclic Graphs)**. In plain business terms, think of a DAG as a **fully transparent automated factory floor**: raw documents enter on the left, pass through 10 specialized workstations, and emerge on the right as high-precision, AI-ready knowledge assets.

Inside MOI's **Data Workflows**, our enterprise_saas_knowledge_pipeline is already deployed in Ready state. Best of all, engineering teams do not have to wire this from scratch—it is built directly from MOI's out-of-the-box multimodal template, **`Prepare Document Knowledge Base with Image Index`**.

Opening the visual canvas reveals how the first two workstations handle ingestion and structural deconstruction:

**Node 1 — `Read MOI Volume`:** Automatically watches and ingests newly uploaded PDFs and enterprise documents from a designated storage volume.

**Node 2 — `Parse Document`:** Acts like an expert layout analyst, cleanly extracting headings, paragraphs, structured tables, and embedded images intact rather than mashing everything into garbled plain text.

## 2. Dual-Track Processing: Text + Visual RAG with Full Lineage

Once parsed, the pipeline elegantly splits into **two parallel refinement tracks** before converging at governance:

**Track A: Text Precision Pipeline**

**`Segment` -> `Embed` -> `Add to Knowledge Base`:** Splits narrative text into clean semantic chunks, generates high-dimensional embeddings, and writes them directly into the target knowledge base so every policy sentence is retrievable with pinpoint accuracy.

![MOI 10-node multimodal visual RAG DAG](./images/1.png)

*Figure 1 | MOI 10-node multimodal visual RAG DAG covering chunking, image indexing, and lineage.*

**Track B: Visual RAG Pipeline (Making Charts Searchable)**

**`Build Document Visual Manifest`:** Catalogs every diagram, bar chart, architecture schematic, and embedded graphic inside the document into a structured visual manifest.

**`Image Embedding`:** Assigns each visual asset its own multimodal "visual fingerprint." Even when a critical metric or architecture detail appears *only* inside a chart and is never mentioned in the body text, AI can visually match and retrieve that exact diagram on demand.

**Convergence: End-to-End Provenance**

**`Lineage Registration`:** Both tracks reunite at automatic lineage registration—stamping every finished text chunk and visual asset with a permanent **supply-chain traceability tag**. Whenever an AI agent cites a paragraph or chart, compliance teams can trace it back to the exact source file, timestamp, and transformation step.

## 3. Configure Once, Run Continuously: Zero-Touch Knowledge Updates

Does running a 10-node multimodal factory require heavy day-to-day maintenance? Not at all.

Opening the right-hand **Run Config** panel shows every input and output cleanly wired:

**Raw Material Intake:** Connected directly to the raw_document storage volume—business teams simply drop new PDFs into the folder.

**Target Knowledge Base:** Bound straight to our production global_saas_renewal_playbook.

**Processed Archive:** Intermediate artifacts are automatically archived into the processed storage volume.

No more assigning analysts to screenshot PDF charts and manually transcribe figures into a wiki. Drop messy multimodal files into the intake volume, and the 10-node pipeline continuously turns them into enterprise knowledge that AI can both read *and* see.

## 4. Key Business Takeaways

- **Unlock Visual Intelligence with Visual RAG:** Combining Build Document Visual Manifest and Image Embedding makes PDF architecture diagrams, trend charts, and scans natively searchable by AI.

- **10-Node Transparency Out of the Box:** The visual DAG canvas (enterprise_saas_knowledge_pipeline) is built from MOI's Prepare Document Knowledge Base with Image Index template, making every step from parsing to indexing visible and maintainable.

- **Built-In Compliance & Lineage:** Automatic **`Lineage Registration`** guarantees end-to-end provenance for every text segment and visual chart.
