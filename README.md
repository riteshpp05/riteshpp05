<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img width="100%" alt="Ritesh Patil — AI Engineer" src="./assets/hero-dark.svg" />
</picture>

<br/><br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ritesh-tech-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ritesh-patil-32946b26b/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:riteshpatil702811@gmail.com)
[![OCI GenAI Certified](https://img.shields.io/badge/OCI_GenAI_Certified-F80000?style=for-the-badge)](#certifications)

</div>

---

### About Me

> *I build AI systems that work in the real world — grounded retrieval, deterministic guardrails, and verified evaluations.*

I'm an **AI Engineer** specializing in **Generative AI**, **Agentic & Hybrid RAG systems**, **LoRA fine-tuning**, and **enterprise AI platforms**. I work across the full lifecycle — from hybrid vector search and model evaluation gates to containerized cloud and SAP BTP deployments.

Currently engineering enterprise AI and cloud applications at **Abhiyanta India Solutions** (`SAP BTP`, `SAP AI Core`), while shipping open-source systems built around **Google ADK**, **PEFT/LoRA**, and **FastMCP**.

---

### What I'm Building Right Now

#### [Cairn — Multi-Agent Hybrid RAG Workbench](https://github.com/riteshpp05/google-adk-hybrid-rag-evals)
Multi-agent hybrid RAG platform built on **Google ADK** with dual inference routing (**Groq LPU** and **Google Gemini** automatic failover), local `BAAI/bge-m3` embeddings, and **PostgreSQL + `pgvector`** Reciprocal Rank Fusion (`HNSW` cosine + `GIN` `tsvector`). Includes live per-turn faithfulness grading, SSE stage telemetry, a 20-case **DeepEval** CI gate, and Playwright E2E tests.  
`Google ADK` `FastAPI` `PostgreSQL` `pgvector` `Groq` `Gemini` `DeepEval` `React` `Docker`

#### Master Data Governance & Enterprise AI — SAP BTP
Metadata-driven, table-agnostic Master Data Repository (MDR) on **SAP BTP** supporting 20+ enterprise entities with 3-tier fuzzy duplicate detection (Levenshtein, Sørensen–Dice, Soundex), multi-stage **SAP Build Process Automation** approvals, **XSUAA / RBAC**, and **SAP AI Core / Joule** integrations.  
`SAP CAP` `Node.js` `SAP HANA Cloud` `OData V4` `XSUAA` `SAP AI Core` `BPA`

---

### Featured Systems

#### [`llm-lora-finetuning`](https://github.com/riteshpp05/llm-lora-finetuning)
End-to-end LoRA fine-tuning pipeline (`r=16`) for `Qwen2.5-0.5B-Instruct` and `Qwen2.5-1.5B-Instruct` focused on Text-to-SQL with T4 `fp16`/`fp32` adapter precision handling, adapter merging, exact-match and `EXPLAIN QUERY PLAN` schema-validity evals, and read-only SQLite execution guards (`PRAGMA query_only`).  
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

![Google ADK](https://img.shields.io/badge/Google_ADK-4285F4?style=for-the-badge&logo=google&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

**Retrieval & Databases**

![PostgreSQL pgvector](https://img.shields.io/badge/PostgreSQL_pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0099FF?style=for-the-badge&logo=meta&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge)

**Languages, APIs & Cloud**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

**SAP & Enterprise**

![SAP BTP](https://img.shields.io/badge/SAP_BTP-0FAAFF?style=for-the-badge&logo=sap&logoColor=white)
![SAP CAP](https://img.shields.io/badge/SAP_CAP-0FAAFF?style=for-the-badge&logo=sap&logoColor=white)
![SAP HANA Cloud](https://img.shields.io/badge/SAP_HANA_Cloud-0FAAFF?style=for-the-badge&logo=sap&logoColor=white)
![OData V4](https://img.shields.io/badge/OData_V4-0070F2?style=for-the-badge&logo=sap&logoColor=white)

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

[![Portfolio](https://img.shields.io/badge/Explore_Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ritesh-tech-portfolio.vercel.app/)
[![Email Me](https://img.shields.io/badge/riteshpatil702811@gmail.com-0EA5E9?style=for-the-badge&logo=gmail&logoColor=white)](mailto:riteshpatil702811@gmail.com)
[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ritesh-patil-32946b26b/)

</div>
