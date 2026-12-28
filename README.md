<p align="center">
  <img src="./assets/profile-header.svg" width="100%" />
</p>

# 💫 About Me:

I build AI systems designed to be **reliable, traceable and measurable** — not just impressive in a demo.

My work spans **Multi-Agent Systems, Graph RAG, LLM Infrastructure, Model Evaluation, Knowledge Distillation and Real-Time AI Applications**.

I bring a software engineering background to applied AI, focusing on durable execution, failure recovery, automated testing, observability and cost-aware model orchestration.

- Multi-agent orchestration and autonomous research systems
- Graph-based and vector-based retrieval architectures
- Self-healing LLM infrastructure and provider failover
- LLM-as-Judge, evaluation pipelines and bias analysis
- Supervised fine-tuning and knowledge distillation
- Real-time voice agents and full-stack AI applications

## 🌐 Socials:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/harshavarthanrobba/)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-harshavardhanrobba.vercel.app/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:robbaharsha834@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/h.a.r.s.h.a__7)

---

# 🧠 AI Systems Engineering

## Flagship Project — Multi-Agent Research Assistant

**From a question to a source-grounded research report, with a trace of the entire run.**

A LangGraph workflow coordinates four core agent roles: Planner, Researchers, Supervisor and Writer.

Researchers investigate sub-questions concurrently, verify quotations against fetched pages and record findings before the Writer generates a cited report.

Redis checkpoints preserve execution state, while search, token, time and cost budgets constrain execution.

[![Repository](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance)
[![Architecture](https://img.shields.io/badge/Architecture-2563EB?style=for-the-badge)](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/ARCHITECTURE.md)
[![Results](https://img.shields.io/badge/Benchmark_Results-15803D?style=for-the-badge)](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/RESULTS.md)

### Performance Benchmarks

| Median Latency | Execution Speed | Median Cost | Unknown Finding IDs |
| :---: | :---: | :---: | :---: |
| **67.8 seconds** | **2.5× faster** | **$0.012** | **0 remaining** |

> Benchmarked on 8 parallel research runs against 5 sequential runs before gateway integration. Citation validity is an automated check, not a measurement of overall answer quality.

---

# 🏗️ Connected AI Engineering Ecosystem

<p align="center">
  <a href="https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/ECOSYSTEM.md">
    <img src="./assets/ai-systems-architecture.svg" width="100%" alt="Connected AI Systems Architecture" />
  </a>
</p>

The Research Assistant and Graph RAG use the gateway for model calls. Graph RAG provides an optional second evidence source, Writer Distillation consumes frozen finding registries, and LLM-as-Judge evaluates exported outputs.

Integrating the distilled student as the live Writer is planned.

## 🔬 Core AI Projects

### 01. Self-Healing LLM Gateway

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github)](https://github.com/HarshaVardhanRobba/Self-healing-LLM-gateway)

Resilient LLM infrastructure with OpenAI-compatible routing, provider failover, circuit breakers, recovery probes, deferred execution and cost attribution.

- Multi-provider model routing
- Automatic failure detection and recovery
- Per-run token and cost tracking
- Metrics and observability

**Engineering evidence:** 100% availability during a controlled 3-minute provider outage in a 10-minute test at 0.4 requests per second, compared with 0% on the single-provider baseline.

`LiteLLM` `FastAPI` `Redis` `Prometheus` `Grafana`

### 02. Graph RAG

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github)](https://github.com/HarshaVardhanRobba/Graph-Rag)

Research-paper question answering using knowledge graphs, vector retrieval and source-grounded generation.

- Entity and relationship extraction
- Graph and vector search
- Query routing
- Idempotent document ingestion
- Queue-based failure recovery

**Engineering evidence:** Five deferred extraction jobs recovered after a simulated provider outage. Re-ingesting the same input produced no duplicate nodes.

`Neo4j` `pgvector` `PostgreSQL` `FastAPI`

### 03. LLM-as-Judge

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github)](https://github.com/HarshaVardhanRobba/LLM-as-judge)

Structured evaluation infrastructure for assessing model-generated answers and research reports.

- Rubric-based model evaluation
- Structured judging outputs
- Pairwise comparison
- Judge calibration
- Position bias analysis

**Engineering focus:** Evaluating the evaluator rather than relying on unvalidated model-generated scores.

`Python` `Pydantic` `LLM Evals` `PostgreSQL`

### 04. Model Distillation

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github)](https://github.com/HarshaVardhanRobba/Model-distillation)

Knowledge distillation using a Qwen3-8B teacher and Qwen3-1.7B student to optimize research report generation.

- Sequence-level supervised fine-tuning
- On-policy knowledge distillation
- Held-out model evaluation
- Structured report validation
- Model quality analysis

**Engineering evidence:** Renderable reports improved from 39% (19/49) to 98% (48/49) on the same held-out test set after on-policy distillation.

`PyTorch` `TRL` `Hugging Face` `vLLM` `Qwen`

[Connected Systems Documentation](https://github.com/HarshaVardhanRobba/Multi-agent-research-assistance/blob/main/docs/ECOSYSTEM.md) · [Distillation Methodology & Results](https://github.com/HarshaVardhanRobba/Model-distillation/blob/main/docs/RESULTS.md)

---

# 📈 Engineering Evidence

| Engineering Challenge | Implementation & Results |
| :--- | :--- |
| **Provider downtime** | Forced-outage research run completed in 48 seconds, with 28 of 29 calls handled by the backup provider. |
| **Unreliable citations** | Unknown finding IDs removed through deterministic validation; 8/8 parallel runs passed defined automated checks. |
| **Execution failures** | Atomic Redis checkpoints, worker recovery and hard execution budgets. |
| **Duplicate knowledge** | Idempotent graph ingestion and queue-based recovery. |
| **Model evaluation** | Rubric-based judging, calibration and position bias analysis. |
| **Small-model quality** | Controlled held-out evaluation, format validation and bootstrap intervals. |

> These results represent documented project experiments, not production SLAs. The distilled Writer is not yet integrated into the live Research Assistant. Judge scores should be interpreted with the documented label-quality limitations.

---

# 🚀 Applied AI & Product Engineering

| Project | Description |
| :--- | :--- |
| [**Webbase**](https://github.com/HarshaVardhanRobba/Web-base) | Multi-tenant visual workflow builder that executes node graphs against a real cloud browser using durable background tasks. |
| [**Elara**](https://github.com/HarshaVardhanRobba/elaravoiceai) | Real-time AI video conversations with configurable agents, recordings, transcripts and asynchronous summaries. |
| [**Websito**](https://github.com/HarshaVardhanRobba/WEBSITO) | AI-powered website generation with sandboxed code execution and background orchestration. |
| [**Voice Agent**](https://github.com/HarshaVardhanRobba/Voice-Agent) | Real-time conversational pharmacy assistant using Twilio and Deepgram. |
| [**Resume Intelligence Agent**](https://github.com/HarshaVardhanRobba/Resume_Intelligent_agent) | Intelligent resume optimization based on job descriptions and reviewer perspectives. |

[![Explore Repositories](https://img.shields.io/badge/Explore_All_Repositories-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HarshaVardhanRobba?tab=repositories)

---

# 💻 Tech Stack

### Agentic AI & LLM Engineering

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-2563EB?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-181717?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![DeepEval](https://img.shields.io/badge/DeepEval-6D28D9?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-334155?style=for-the-badge)
![LLM as Judge](https://img.shields.io/badge/LLM_as_Judge-475569?style=for-the-badge)

### Machine Learning & Model Optimization

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![TRL](https://img.shields.io/badge/TRL-F59E0B?style=for-the-badge)
![PEFT](https://img.shields.io/badge/PEFT-4338CA?style=for-the-badge)
![vLLM](https://img.shields.io/badge/vLLM-2563EB?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Fine Tuning](https://img.shields.io/badge/Fine_Tuning-475569?style=for-the-badge)
![Knowledge Distillation](https://img.shields.io/badge/Knowledge_Distillation-334155?style=for-the-badge)

### Programming Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)

### Knowledge Systems & Data Engineering

![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-117865?style=for-the-badge)

### Backend & Application Engineering

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![tRPC](https://img.shields.io/badge/tRPC-2596BE?style=for-the-badge&logo=trpc&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Inngest](https://img.shields.io/badge/Inngest-334155?style=for-the-badge)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=twilio&logoColor=white)
![Deepgram](https://img.shields.io/badge/Deepgram-101010?style=for-the-badge)

### Cloud, Infrastructure & DevOps

![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

### Observability & Reliability

![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Circuit Breakers](https://img.shields.io/badge/Circuit_Breakers-334155?style=for-the-badge)
![Distributed Systems](https://img.shields.io/badge/Distributed_Systems-475569?style=for-the-badge)

---

## 🎓 Professional Certifications

<p align="center">
  <a href="https://www.credly.com/users/harsha-robba">
    <img src="https://images.credly.com/images/4d4693bb-530e-4bca-9327-de07f3aa2348/image.png" alt="AWS Certified AI Practitioner" width="180" />
  </a>
</p>

<p align="center">
  <strong>AWS Certified AI Practitioner</strong>
</p>

<p align="center">
  <a href="https://www.credly.com/users/harsha-robba">View Verified Credentials</a>
</p>

---

## 📊 GitHub Stats

<div align="center">
  <a href="https://gitpeak.vercel.app/?username=HarshaVardhanRobba">
    <img
      src="https://gitpeak.vercel.app/api/readme?username=HarshaVardhanRobba&v=20261020-2"
      alt="GitHub Stats"
      width="100%"
    />
  </a>
</div>

### Most Used Languages

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=HarshavardhanRobba&theme=dark&hide_border=false&include_all_commits=false&count_private=false&layout=compact" alt="Most Used Languages" />
</p>

### 🔝 Top Contributed Repositories

<p align="center">
  <img src="https://github-contributor-stats.vercel.app/api?username=HarshavardhanRobba&limit=5&theme=dark&combine_all_yearly_contributions=true" alt="Top Contributed Repositories" />
</p>

---

## 🏆 GitScore Dashboard

<p align="center">
  <a href="https://gitscore.live/HarshaVardhanRobba">
    <img src="https://img.shields.io/badge/GitScore_Ranking-TOP_3%25-gold?style=for-the-badge&logo=github&logoColor=white" alt="GitScore Top 3%" />
  </a>
</p>

<p align="center">
  <a href="https://gitscore.live/HarshaVardhanRobba">
    <picture>
      <source
        media="(prefers-color-scheme: dark)"
        srcset="https://gitscore.live/api/badge/HarshaVardhanRobba?style=card&theme=dark"
      />
      <img
        src="https://gitscore.live/api/badge/HarshaVardhanRobba?style=card"
        alt="Harsha's GitScore Dashboard"
        width="80%"
      />
    </picture>
  </a>
</p>

> Top 3% represents the previously recorded GitScore percentile. The live dashboard reflects current service data, subject to caching.

---

<p align="center">
  <strong>Building reliable AI systems, grounded answers and measurable quality.</strong>
</p>

<p align="center">
  <a href="https://portfolio-harshavardhanrobba.vercel.app/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/harshavarthanrobba/">LinkedIn</a> ·
  <a href="mailto:robbaharsha834@gmail.com">Email</a>
</p>
