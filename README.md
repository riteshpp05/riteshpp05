<div align="center">

# Ritesh Patil
### AI Engineer · Agentic & Hybrid RAG · SAP BTP & Enterprise AI

`Pune, India` · `Abhiyanta India Solutions` · `OCI GenAI Professional`

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=E2C275)](https://ritesh-tech-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-1E3A8A?style=for-the-badge)](https://www.linkedin.com/in/ritesh-patil-32946b26b/)
[![Email](https://img.shields.io/badge/Email-0F4C81?style=for-the-badge&logo=gmail&logoColor=white)](mailto:riteshpatil702811@gmail.com)
[![OCI GenAI Certified](https://img.shields.io/badge/OCI_GenAI_Certified-9A7316?style=for-the-badge)](#certifications)

</div>

---

### About Me

> *Production AI is mostly systems engineering — retrieval quality, deterministic guardrails, and repeatable evaluation.*

I'm an **AI Engineer** working across **Generative AI**, **Hybrid RAG & Agentic systems**, **LoRA fine-tuning**, and **enterprise SAP integrations**. My work spans the full engineering lifecycle — from hybrid vector search and automated eval gates to containerized APIs and cloud deployments.

Currently at **Abhiyanta India Solutions**, engineering enterprise applications on **SAP BTP** and **SAP AI Core**, while building open-source systems around **Google ADK**, **PEFT/LoRA**, and **FastMCP**.

| Focus Area | Engineering Patterns | Reference |
| --- | --- | --- |
| **Hybrid RAG & Evals** | Multi-agent routing, `pgvector` RRF, DeepEval CI gates, SSE telemetry | [`google-adk-hybrid-rag-evals`](https://github.com/riteshpp05/google-adk-hybrid-rag-evals) |
| **Model Adaptation** | `Qwen2.5` LoRA (`fp16`/`fp32`), `EXPLAIN` SQL evals, read-only guards | [`llm-lora-finetuning`](https://github.com/riteshpp05/llm-lora-finetuning) |
| **Enterprise SAP & AI** | FastMCP + Joule gateways, S/4HANA OData compliance, CAP governance | [`sap-joule-mcp-gateway`](https://github.com/riteshpp05/sap-joule-mcp-gateway) |

---

### What I'm Building Right Now

#### [Cairn — Multi-Agent Hybrid RAG Workbench](https://github.com/riteshpp05/google-adk-hybrid-rag-evals)
Multi-agent hybrid RAG platform built on **Google ADK** with dual inference routing (**Groq LPU** and **Google Gemini** failover), local `BAAI/bge-m3` embeddings, and **PostgreSQL + `pgvector`** Reciprocal Rank Fusion (`HNSW` cosine + `GIN` `tsvector`). Ships with SSE stage telemetry, per-turn faithfulness grading, a 20-case **DeepEval** CI gate, and Playwright E2E coverage.  
`Google ADK` `FastAPI` `PostgreSQL` `pgvector` `Groq` `Gemini` `DeepEval` `React` `Docker`

#### Master Data Governance & Enterprise AI — SAP BTP
Metadata-driven, table-agnostic Master Data Repository (MDR) on **SAP BTP** supporting 20+ enterprise entities with 3-tier fuzzy duplicate detection (Levenshtein, Sørensen–Dice, Soundex), multi-stage **SAP Build Process Automation** approvals, **XSUAA / RBAC**, and **SAP AI Core / Joule** integrations.  
`SAP CAP` `Node.js` `SAP HANA Cloud` `OData V4` `XSUAA` `SAP AI Core` `BPA`

---

### Featured Systems

#### [`llm-lora-finetuning`](https://github.com/riteshpp05/llm-lora-finetuning)
End-to-end LoRA fine-tuning pipeline (`r=16`) for `Qwen2.5-0.5B-Instruct` and `Qwen2.5-1.5B-Instruct` focused on Text-to-SQL with T4 `fp16`/`fp32` adapter precision handling, adapter merging, exact-match and `EXPLAIN QUERY PLAN` evals, and read-only SQLite execution guards (`PRAGMA query_only`).  
`PyTorch` `Transformers` `PEFT` `TRL` `Qwen2.5` `SQLite`

#### [`sap-joule-mcp-gateway`](https://github.com/riteshpp05/sap-joule-mcp-gateway)
Dual-mode **FastMCP** (Streamable-HTTP & SSE) and **FastAPI** OpenAPI 3.0 gateway bridging **SAP Joule** and MCP clients to **SAP S/4HANA & BTP ADT** (`/sap/bc/adt/*`). Automates ST22 short-dump triage, ABAP Unit regression gating with atomic rollback, CTS transport checks, BTP OAuth connectivity, and Prometheus observability.  
`Python` `FastAPI` `FastMCP` `SAP Joule` `SAP BTP` `OAuth 2.0` `Docker`

#### [UC15 — `GST-Compliance`](https://github.com/riteshpp05/GST-Compliance)
Statutory India GST validation and resolution platform integrated with **SAP S/4HANA** live **OData V4** ledgers. Combines a deterministic 6-gate rule engine (GSTIN Mod-36 checksum, HSN/SAC, tax rates, Place of Supply, E-Way Bill, Section 17(5) blocked credit), React 18 executive cockpit, RAG Tax Copilot, and a 129-test suite.  
`Python` `FastAPI` `SAP S/4HANA` `OData V4` `React` `Tailwind CSS`

#### [`csn2docx` — SAP Datasphere Compiler](https://github.com/riteshpp05/Datasphare-Docs-Scannar)
Deterministic **SAP Datasphere CSN** JSON-to-`.docx` specification compiler built on a decoupled AST pipeline with cycle-safe multi-hop lineage resolution and thread-pool batch concurrency — processing 100+ CSN exports in parallel within ~41 MB peak RAM and zero LLM hallucination risk.  
`Python` `FastAPI` `Pydantic` `python-docx` `SAP Datasphere`

#### [`Tower-CEO`](https://github.com/riteshpp05/Tower-CEO)
Executive financial cockpit and RFP/tender intelligence suite unifying **Zoho Books** and **Zoho CRM** synchronization into **Supabase PostgreSQL**, paired with **ChromaDB** retrieval, **FastAPI**, **React 19**, and private local inference via `llama.cpp` and Nomic embeddings.  
`Python` `FastAPI` `React 19` `TypeScript` `Supabase` `ChromaDB` `llama.cpp` `Docker`

#### [`Medical-chatbot`](https://github.com/riteshpp05/Medical-chatbot)
Production RAG pipeline for clinical query resolution over a **637-page medical knowledge base**. Sentence Transformer embeddings + Pinecone vector search orchestrated with **LangChain + GPT-4**, containerized and deployed on **AWS EC2** via ECR and GitHub Actions CI/CD.  
`LangChain` `GPT-4` `Pinecone` `AWS EC2` `Docker` `GitHub Actions`

<div align="center">

**[View All 27 Repositories →](https://github.com/riteshpp05?tab=repositories)**

</div>

---

### Tech Stack

**AI, Agents & Fine-Tuning**

![Google ADK](https://img.shields.io/badge/Google_ADK-0F172A?style=for-the-badge&logo=google&logoColor=60A5FA)
![LangGraph](https://img.shields.io/badge/LangGraph-0F172A?style=for-the-badge&logo=langchain&logoColor=38BDF8)
![LangChain](https://img.shields.io/badge/LangChain-0F172A?style=for-the-badge&logo=langchain&logoColor=2DD4BF)
![PyTorch](https://img.shields.io/badge/PyTorch-0F172A?style=for-the-badge&logo=pytorch&logoColor=EE4C2C)
![HuggingFace](https://img.shields.io/badge/HuggingFace-0F172A?style=for-the-badge&logo=huggingface&logoColor=FACC15)
![Ollama](https://img.shields.io/badge/Ollama-0F172A?style=for-the-badge&logo=ollama&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-0F172A?style=for-the-badge&logo=tensorflow&logoColor=FF6F00)
![OpenCV](https://img.shields.io/badge/OpenCV-0F172A?style=for-the-badge&logo=opencv&logoColor=818CF8)

**Retrieval & Databases**

![PostgreSQL pgvector](https://img.shields.io/badge/PostgreSQL_pgvector-0F172A?style=for-the-badge&logo=postgresql&logoColor=60A5FA)
![Supabase](https://img.shields.io/badge/Supabase-0F172A?style=for-the-badge&logo=supabase&logoColor=3ECF8E)
![SQLite](https://img.shields.io/badge/SQLite-0F172A?style=for-the-badge&logo=sqlite&logoColor=60A5FA)
![FAISS](https://img.shields.io/badge/FAISS-0F172A?style=for-the-badge&logo=meta&logoColor=38BDF8)
![Pinecone](https://img.shields.io/badge/Pinecone-0F172A?style=for-the-badge)

**Languages, APIs & Cloud**

![Python](https://img.shields.io/badge/Python-0F172A?style=for-the-badge&logo=python&logoColor=FFD43B)
![TypeScript](https://img.shields.io/badge/TypeScript-0F172A?style=for-the-badge&logo=typescript&logoColor=60A5FA)
![Node.js](https://img.shields.io/badge/Node.js-0F172A?style=for-the-badge&logo=nodedotjs&logoColor=4ADE80)
![FastAPI](https://img.shields.io/badge/FastAPI-0F172A?style=for-the-badge&logo=fastapi&logoColor=2DD4BF)
![React](https://img.shields.io/badge/React-0F172A?style=for-the-badge&logo=react&logoColor=61DAFB)
![AWS](https://img.shields.io/badge/AWS-0F172A?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-0F172A?style=for-the-badge&logo=docker&logoColor=38BDF8)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0F172A?style=for-the-badge&logo=githubactions&logoColor=60A5FA)

**SAP & Enterprise**

![SAP BTP](https://img.shields.io/badge/SAP_BTP-0F172A?style=for-the-badge&logo=sap&logoColor=38BDF8)
![SAP CAP](https://img.shields.io/badge/SAP_CAP-0F172A?style=for-the-badge&logo=sap&logoColor=38BDF8)
![SAP HANA Cloud](https://img.shields.io/badge/SAP_HANA_Cloud-0F172A?style=for-the-badge&logo=sap&logoColor=38BDF8)
![OData V4](https://img.shields.io/badge/OData_V4-0F172A?style=for-the-badge&logo=sap&logoColor=E2C275)

---

### Experience

| Role | Company | Period | Focus |
|------|---------|--------|-------|
| **AI Engineer** | Abhiyanta India Solutions | `Jun 2026 – Present` | Enterprise AI, SAP BTP, SAP AI Core, Agentic & RAG workflows |
| **Machine Learning Engineer** | Automation Teknix | `Nov 2025 – Mar 2026` | Industrial YOLO defect detection, AWS SageMaker, TFLite edge deployment |
| **Software Engineer Intern** | Jnana Prabodhini | `Jan 2025 – Jun 2025` | Offline/online Virtual Kiosk platforms, AngularJS, responsive UIs |

---

### Education

| Degree | Institution | Year |
|--------|-------------|------|
| **P.G. Diploma in AI & ML** | MIT World Peace University (MIT-WPU) | `2024 – 2025` |
| **B.Sc. Computer Science** | Abasaheb Garware College, Pune | `2020 – 2023` |

---

### Certifications

- **Oracle Cloud Infrastructure 2025 Certified Generative AI Professional** — LLM & RAG

---

### GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=riteshpp05&theme=github_dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=riteshpp05&theme=default" />
  <img width="95%" alt="GitHub Profile Summary" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=riteshpp05&theme=github_dark" />
</picture>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=riteshpp05&theme=github_dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=riteshpp05&theme=default" />
  <img height="185" alt="Top Languages by Repo" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=riteshpp05&theme=github_dark" />
</picture>
&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=riteshpp05&theme=github_dark&utcOffset=5.5" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=riteshpp05&theme=default&utcOffset=5.5" />
  <img height="185" alt="Commit Activity (IST)" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=riteshpp05&theme=github_dark&utcOffset=5.5" />
</picture>

</div>

---

<div align="center">

### Let's Connect

**Open to AI Engineering, Agentic/RAG Systems, and Enterprise AI opportunities.**

[![Portfolio](https://img.shields.io/badge/Explore_Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=E2C275)](https://ritesh-tech-portfolio.vercel.app/)
[![Email Me](https://img.shields.io/badge/riteshpatil702811@gmail.com-0F4C81?style=for-the-badge&logo=gmail&logoColor=white)](mailto:riteshpatil702811@gmail.com)
[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-1E3A8A?style=for-the-badge)](https://www.linkedin.com/in/ritesh-patil-32946b26b/)

</div>
