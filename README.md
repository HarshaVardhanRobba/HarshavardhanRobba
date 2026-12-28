
![Harshavardhan Robba — AI Systems Engineer](./assets/profile-header.svg)

<p align="center">
  <a href="https://portfolio-harshavardhanrobba.vercel.app/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/harshavarthanrobba/">LinkedIn</a> ·
  <a href="mailto:robbaharsha834@gmail.com">Email</a> ·
  <a href="https://www.credly.com/users/harsha-robba">Credentials</a>
</p>

---

## About Me

I build AI systems that are designed to be **reliable, traceable and measurable** — not just impressive in a demo.

My work spans multi-agent orchestration, graph and vector retrieval, resilient LLM infrastructure, model evaluation, fine-tuning and real-time AI applications.

I bring a software engineering background to applied AI: typed interfaces, durable execution, failure recovery, automated testing, observability and cost-aware model calls.

| Orchestration & Infrastructure | Retrieval & Evaluation |
| :--- | :--- |
| **Agentic Systems**<br>Planning, parallel research, typed agent handoffs, tool use and durable state.<br><br>`LangGraph` `MCP` `Redis` | **Knowledge & Retrieval**<br>Graph and vector search, source-grounded answers and deterministic citation checks.<br><br>`Neo4j` `pgvector` `RAG` |
| **LLM Infrastructure**<br>Provider routing, circuit breakers, failover, cost attribution and observability.<br><br>`LiteLLM` `FastAPI` `Prometheus` | **Evaluation & Model Optimization**<br>Rubric-based judging, bias analysis, supervised fine-tuning and knowledge distillation.<br><br>`TRL` `vLLM` `LLM-as-Judge` |

---

## Flagship Project — Multi-Agent Research Assistant

**From a question to a source-grounded research report, with a trace of the entire run.**

A LangGraph workflow coordinates four core agent roles — Planner, Researchers, Supervisor and Writer. Researchers investigate sub-questions concurrently, verify quotations against fetched pages, and record findings before the Writer creates the cited report.

Redis checkpoints preserve work, while code-enforced search, token, time and cost caps bound execution.

[Source Code](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance) · [Architecture](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/ARCHITECTURE.md) · [Measured Results](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/RESULTS.md) · [Testing](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/TESTING.md)

| Median Report Latency | Speed vs. Sequential | Median Report Cost | Unknown Finding IDs |
| :---: | :---: | :---: | :---: |
| **67.8 s** | **2.5× faster** | **$0.012** | **0 remaining** |

> Benchmarked on 8 parallel research runs against 5 sequential runs on November 30, 2026, before gateway integration. Citation validity is an automated check, not a measurement of overall answer quality. [Methodology and limitations](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/RESULTS.md).

---

## Connected AI Engineering Ecosystem

[![Connected AI Systems Architecture](./assets/ai-systems-architecture.svg)](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/ECOSYSTEM.md)

The Research Assistant and Graph RAG use the gateway for model calls. Graph RAG provides an optional second evidence source, Writer Distillation consumes frozen finding registries, and LLM-as-Judge evaluates exported outputs.

Connecting the distilled student as the live Writer is planned, not deployed.

| Gateway & Evaluation | Retrieval & Distillation |
| :--- | :--- |
| **[Self-Healing LLM Gateway](https://github.com/HarshaVardhanRobba/Self-healing-LLM-gateway)**<br><br>OpenAI-compatible routing across model providers, circuit breakers, recovery probes, failover, idempotent deferred work and per-run cost attribution.<br><br>**Engineering evidence:** 100% availability during a controlled 3-minute provider outage in a 10-minute test at 0.4 req/s, versus 0% on the single-provider baseline.<br><br>`LiteLLM` `Redis` `Grafana` | **[Graph RAG](https://github.com/HarshaVardhanRobba/Graph-Rag)**<br><br>arXiv paper question answering over a shared ingestion pipeline, with entity-relation graphs, vector indexing, query routing and cited source chunks.<br><br>**Engineering evidence:** Five deferred extraction jobs recovered after a simulated provider outage; re-ingesting the same input added no duplicate nodes.<br><br>`Neo4j` `pgvector` `FastAPI` |
| **[LLM-as-Judge](https://github.com/HarshaVardhanRobba/LLM-as-judge)**<br><br>Structured quality assessment, rubric-based scoring, judge calibration and bias experiments. Answers and reports are scored offline with explicit criteria.<br><br>**Engineering focus:** Evaluating the evaluator, rather than trusting a model score without validation.<br><br>`Pydantic` `PostgreSQL` `Evals` | **[Writer Distillation](https://github.com/HarshaVardhanRobba/Model-distillation)**<br><br>Qwen3-8B teacher and Qwen3-1.7B student; sequence-level SFT and on-policy knowledge distillation using TRL.<br><br>**Engineering evidence:** Renderable reports improved from 39% (19/49) to 98% (48/49) on the same held-out test set after on-policy distillation.<br><br>`TRL` `Hugging Face` `vLLM` |

[Connected Systems Documentation](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/ECOSYSTEM.md) · [Distillation Methodology & Results](https://github.com/HarshaVardhanRobba/Model-distillation/blob/main/docs/RESULTS.md)

---

## Engineering Evidence

I evaluate systems against specific failure modes, not just happy-path demos.

| Engineering Problem | Implementation & Evidence |
| :--- | :--- |
| **Provider downtime** | [LLM Gateway](https://github.com/HarshaVardhanRobba/Self-healing-LLM-gateway) — A forced-outage research run finished in 48 seconds, with 28 of 29 calls served by the backup provider. |
| **Unreliable citations** | [Research Assistant](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/RESULTS.md) — Code removes unknown finding IDs; 8/8 parallel runs passed the defined automated checks. |
| **Lost work and uncontrolled spend** | [Research Architecture](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/ARCHITECTURE.md) — Atomic Redis checkpoints, worker recovery, hard budgets and a reserve for the Writer. |
| **Duplicate knowledge on retries** | [Graph RAG](https://github.com/HarshaVardhanRobba/Graph-Rag) — Repeat-ingestion idempotency and queue-based recovery. |
| **Unreliable model grading** | [LLM-as-Judge](https://github.com/HarshaVardhanRobba/LLM-as-judge) — Rubric-based structured outputs, calibration and bias analysis. |
| **Small-model output quality** | [Model Distillation](https://github.com/HarshaVardhanRobba/Model-distillation/blob/main/docs/RESULTS.md) — Controlled held-out evaluation with format checks, judge scores and bootstrap intervals. |

> These are documented project experiments, not production SLAs. The distilled Writer has not yet been integrated into the live Research Assistant. Reported judge scores should be interpreted with the documented label-quality limitations.

---

## Applied AI & Product Engineering

| Project | What I Built |
| :--- | :--- |
| **[Webbase](https://github.com/HarshaVardhanRobba/Web-base)** | A multi-tenant visual workflow builder that executes node graphs against a real cloud browser using durable background tasks. |
| **[Elara](https://github.com/HarshaVardhanRobba/elaravoiceai)** | Real-time AI video conversations with configurable agents, recordings, transcripts and asynchronous summaries. |
| **[Websito](https://github.com/HarshaVardhanRobba/WEBSITO)** | AI-assisted website generation with sandboxed code execution and background orchestration. |
| **[Voice Agent](https://github.com/HarshaVardhanRobba/Voice-Agent)** | Real-time conversational pharmacy support over Twilio and Deepgram. |
| **[Resume Intelligence Agent](https://github.com/HarshaVardhanRobba/Resume_Intelligent_agent)** | An intelligent resume workflow that adapts experience to a job description and reviewer perspective. |

[Explore all repositories →](https://github.com/HarshaVardhanRobba?tab=repositories)

---

## Technical Expertise

| Domain | Core Technologies |
| :--- | :--- |
| **Agentic AI & Models** | LangGraph · LangChain · LiteLLM · MCP · OpenAI · Claude Code · Gemini |
| **Machine Learning & LLMOps** | PyTorch · Hugging Face Transformers · TRL · PEFT · vLLM · scikit-learn · DeepEval · MLflow |
| **Programming** | Python · TypeScript · JavaScript · Java · C# · SQL |
| **Knowledge & Data** | Neo4j · PostgreSQL · pgvector · Redis · MongoDB · Azure Data Engineering |
| **Backend & Applications** | FastAPI · Pydantic · Node.js · Next.js · React · tRPC · Streamlit · Inngest |
| **Infrastructure & Reliability** | AWS · Azure · GCP · Docker · Kubernetes · Terraform · OpenTelemetry · Prometheus · Grafana · GitHub Actions |

<p align="center"><img src="./assets/tech-stack.svg" alt="Technology Stack" width="90%" /></p>

---

## Professional Credentials

<p align="center"><a href="https://www.credly.com/users/harsha-robba"><img src="https://images.credly.com/images/4d4693bb-530e-4bca-9327-de07f3aa2348/image.png" alt="AWS Certified AI Practitioner" width="150" /></a></p>

<p align="center"><strong>AWS Certified AI Practitioner</strong> · <a href="https://www.credly.com/users/harsha-robba">View Verified Credentials</a></p>

---

## GitHub Activity

<p align="center"><a href="https://gitpeak.vercel.app/?username=HarshaVardhanRobba"><img src="https://gitpeak.vercel.app/api/readme?username=HarshaVardhanRobba&amp;v=20261020-2" alt="GitPeak Activity Dashboard" width="95%" /></a></p>

---

## GitScore Ranking

<p align="center"><a href="https://gitscore.live/HarshaVardhanRobba"><img src="https://img.shields.io/badge/GitScore%20Ranking-TOP%203%25-C6A15B?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitScore Top 3%" /></a></p>

<p align="center"><a href="https://gitscore.live/HarshaVardhanRobba"><picture><source media="(prefers-color-scheme: dark)" srcset="https://gitscore.live/api/badge/HarshaVardhanRobba?style=card&amp;theme=dark" /><img src="https://gitscore.live/api/badge/HarshaVardhanRobba?style=card" alt="GitScore Live Dashboard" width="80%" /></picture></a></p>

> Top 3% represents the previously recorded GitScore percentile. The live dashboard reflects current service data, subject to caching.

---

<p align="center">
  <a href="https://portfolio-harshavardhanrobba.vercel.app/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/harshavarthanrobba/">LinkedIn</a> ·
  <a href="mailto:robbaharsha834@gmail.com">Email</a> ·
  <a href="https://instagram.com/h.a.r.s.h.a__7">Instagram</a>
</p>
