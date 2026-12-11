<div align="center">

# Ritesh Patil

**SAP BTP Associate & AI Engineer** · SAP Joule · Hybrid RAG · Enterprise AI  
`Pune, India` · `SAP Joule Certified` · `OCI GenAI Certified`

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=E2C275)](https://ritesh-tech-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-1E3A8A?style=for-the-badge)](https://www.linkedin.com/in/ritesh-patil-32946b26b/)
[![Email](https://img.shields.io/badge/Email-1E293B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:riteshpatil702811@gmail.com)
[![SAP Joule Certified](https://img.shields.io/badge/SAP_Joule_Certified-0F4C81?style=for-the-badge&logo=sap&logoColor=E2C275)](#certifications)
[![OCI GenAI Certified](https://img.shields.io/badge/OCI_GenAI_Certified-9A7316?style=for-the-badge)](#certifications)

</div>

---

### About Me

> *Enterprise AI succeeds when retrieval precision, deterministic guardrails, and cloud identity security work together.*

I'm an **SAP BTP Associate & AI Engineer** specializing in **Generative AI**, **LLM/RAG systems**, and **enterprise SAP integrations**. My experience spans end-to-end AI pipelines (`LangChain`, `LangGraph`, `Google ADK`, `LoRA`, `YOLO`, `OpenCV`, `AWS`, `Docker`) alongside full-stack **SAP BTP** engineering (`SAP CAP`, `CDS`, `SAP HANA Cloud`, `SAP Build Process Automation`, and Master Data Management).

Currently at **Cloudstine**, integrating **SAP Joule** into **SAP Ariba** procurement workflows with **IAS/IPS**, **OIDC trust**, and **SAP Build Work Zone**, while building open-source systems around multi-agent RAG, LoRA fine-tuning, and MCP gateways.

| Focus Area | Engineering Patterns | Core Stack |
| --- | --- | --- |
| **SAP BTP & Joule AI** | SAP Joule + Ariba SLP, IAS/IPS OIDC trust, Build Work Zone, CAP MDR & BPA | `SAP BTP` · `SAP Joule` · `CAP` · `HANA Cloud` |
| **Hybrid RAG & Evals** | Multi-agent routing, `pgvector` RRF, DeepEval CI gates, SSE telemetry | `Google ADK` · `LangGraph` · `PostgreSQL` |
| **Model Adaptation & CV** | `Qwen2.5` LoRA (`fp16`/`fp32`), read-only SQLite guards, YOLO + TFLite edge vision | `PyTorch` · `PEFT` · `SageMaker` · `OpenCV` |

---

### Active Engineering Focus

#### SAP Joule & Ariba SLP Integration — Cloudstine
Integrated **SAP Joule** with **SAP Ariba Supplier Lifecycle & Performance (SLP)** on **SAP BTP** to bring natural-language AI workflows into enterprise procurement, sourcing, and supplier management. Configured **SAP BTP services**, **IAS/IPS**, **OIDC trust**, **SAP Build Work Zone**, Sourcing **CDM API** access, **BTP Destinations**, and Joule formations — resolving client-ID mismatches, authentication flows, and content synchronization across verified HTTP 200 endpoints.  
`SAP BTP` `SAP Joule` `SAP Ariba SLP` `IAS` `IPS` `OIDC` `SAP Build Work Zone` `BTP Destinations`

#### [Cairn — Multi-Agent Hybrid RAG Workbench](https://github.com/riteshpp05/google-adk-hybrid-rag-evals)
Multi-agent hybrid RAG platform built on **Google ADK** with dual inference routing (**Groq LPU** and **Google Gemini** failover), local `BAAI/bge-m3` embeddings, and **PostgreSQL + `pgvector`** Reciprocal Rank Fusion (`HNSW` cosine + `GIN` `tsvector`). Ships with SSE stage telemetry, per-turn faithfulness grading, a 20-case **DeepEval** CI gate, and Playwright E2E coverage.  
`Google ADK` `FastAPI` `PostgreSQL` `pgvector` `Groq` `Gemini` `DeepEval` `React` `Docker`

---

### Featured Systems

#### [`sap-joule-mcp-gateway`](https://github.com/riteshpp05/sap-joule-mcp-gateway)
Dual-mode **FastMCP** (Streamable-HTTP & SSE) and **FastAPI** OpenAPI 3.0 gateway bridging **SAP Joule** and MCP clients to **SAP S/4HANA & BTP ADT** (`/sap/bc/adt/*`). Automates ST22 short-dump triage, ABAP Unit regression gating with atomic rollback, CTS transport checks, BTP OAuth connectivity, and Prometheus observability.  
`Python` `FastAPI` `FastMCP` `SAP Joule` `SAP BTP` `OAuth 2.0` `Docker`

#### [`llm-lora-finetuning`](https://github.com/riteshpp05/llm-lora-finetuning)
End-to-end LoRA fine-tuning pipeline (`r=16`) for `Qwen2.5-0.5B-Instruct` and `Qwen2.5-1.5B-Instruct` focused on Text-to-SQL with T4 `fp16`/`fp32` adapter precision handling, adapter merging, exact-match and `EXPLAIN QUERY PLAN` evals, and read-only SQLite execution guards (`PRAGMA query_only`).  
`PyTorch` `Transformers` `PEFT` `TRL` `Qwen2.5` `SQLite`

#### [UC15 — `GST-Compliance`](https://github.com/riteshpp05/GST-Compliance)
Statutory India GST validation and resolution platform integrated with **SAP S/4HANA** live **OData V4** ledgers. Combines a deterministic 6-gate rule engine (GSTIN Mod-36 checksum, HSN/SAC, tax rates, Place of Supply, E-Way Bill, Section 17(5) blocked credit), React 18 executive cockpit, RAG Tax Copilot, and a comprehensive unit/integration test suite.  
`Python` `FastAPI` `SAP S/4HANA` `OData V4` `React` `Tailwind CSS`

#### [`csn2docx` — SAP Datasphere Compiler](https://github.com/riteshpp05/Datasphare-Docs-Scannar)
Deterministic **SAP Datasphere CSN** JSON-to-`.docx` specification compiler built on a decoupled AST pipeline with cycle-safe multi-hop lineage resolution and thread-pool batch concurrency — processing 100+ CSN exports in parallel within ~41 MB peak RAM and zero LLM hallucination risk.  
`Python` `FastAPI` `Pydantic` `python-docx` `SAP Datasphere`

#### [`Tower-CEO` (`CEO-Tower`)](https://github.com/riteshpp05/Tower-CEO)
Enterprise GenAI financial cockpit and RFP/tender intelligence suite unifying **Zoho Books** and **Zoho CRM** synchronization into **Supabase PostgreSQL**, paired with **ChromaDB** retrieval, **FastAPI**, **React 19**, and private local inference via `llama.cpp` and Nomic embeddings.  
`Python` `FastAPI` `React 19` `TypeScript` `Supabase` `ChromaDB` `llama.cpp` `Docker`

#### [Master Data Repository & Governance Platform — SAP BTP](https://ritesh-tech-portfolio.vercel.app/projects/mdr)
Metadata-driven, table-agnostic MDR platform on **SAP BTP** (`SAP CAP Node.js`, `CDS`, `SAP HANA Cloud`) governing 15+ enterprise master data records across 20+ configurable endpoints without backend code changes. Includes bulk Excel validation, 3-algorithm fuzzy duplicate detection (Levenshtein, Sørensen–Dice, Soundex), **SAP Build Process Automation** approvals, and **XSUAA / AppRouter** RBAC.  
`SAP CAP` `Node.js` `CDS` `SAP HANA Cloud` `OData V4` `BPA` `XSUAA`

#### [`Multimodal-RAG`](https://github.com/riteshpp05/Multimodal-RAG)
Offline-first multimodal RAG pipeline built with **Ollama (`Llama 2 7B`)**, **Nomic Embed Text**, **FAISS** vector search, and **LangGraph + SQLite** stateful conversational memory — grounding responses across PDFs and OCR-extracted image data.  
`Python` `Ollama` `LangGraph` `FAISS` `SQLite` `Tesseract OCR`

#### [`Medical-chatbot`](https://github.com/riteshpp05/Medical-chatbot)
Production RAG pipeline over a **637-page medical knowledge base** combining Sentence Transformers, **Pinecone** vector search, **LangChain**, and **GPT-4** with source traceability, containerized and deployed on **AWS EC2** with Docker and GitHub Actions CI/CD.  
`Python` `LangChain` `GPT-4` `Pinecone` `AWS EC2` `Docker`

<div align="center">

**[View All Repositories →](https://github.com/riteshpp05?tab=repositories)**

</div>

---

### Tech Stack

**SAP & Enterprise**

![SAP BTP](https://img.shields.io/badge/SAP_BTP-0F172A?style=for-the-badge&logo=sap&logoColor=38BDF8)
![SAP Joule](https://img.shields.io/badge/SAP_Joule-0F172A?style=for-the-badge&logo=sap&logoColor=E2C275)
![SAP Ariba](https://img.shields.io/badge/SAP_Ariba-0F172A?style=for-the-badge&logo=sap&logoColor=38BDF8)
![SAP CAP](https://img.shields.io/badge/SAP_CAP-0F172A?style=for-the-badge&logo=sap&logoColor=38BDF8)
![SAP HANA Cloud](https://img.shields.io/badge/SAP_HANA_Cloud-0F172A?style=for-the-badge&logo=sap&logoColor=38BDF8)
![SAP AI Core](https://img.shields.io/badge/SAP_AI_Core-0F172A?style=for-the-badge&logo=sap&logoColor=60A5FA)
![OData V4](https://img.shields.io/badge/OData_V4-0F172A?style=for-the-badge&logo=sap&logoColor=E2C275)
![XSUAA & OIDC](https://img.shields.io/badge/XSUAA_%26_OIDC-0F172A?style=for-the-badge&logo=sap&logoColor=38BDF8)

**AI, Agents & Retrieval**

![Google ADK](https://img.shields.io/badge/Google_ADK-0F172A?style=for-the-badge&logo=google&logoColor=60A5FA)
![LangGraph](https://img.shields.io/badge/LangGraph-0F172A?style=for-the-badge&logo=langchain&logoColor=38BDF8)
![LangChain](https://img.shields.io/badge/LangChain-0F172A?style=for-the-badge&logo=langchain&logoColor=2DD4BF)
![PyTorch](https://img.shields.io/badge/PyTorch-0F172A?style=for-the-badge&logo=pytorch&logoColor=EE4C2C)
![HuggingFace](https://img.shields.io/badge/HuggingFace-0F172A?style=for-the-badge&logo=huggingface&logoColor=FACC15)
![Ollama](https://img.shields.io/badge/Ollama-0F172A?style=for-the-badge&logo=ollama&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-0F172A?style=for-the-badge&logo=tensorflow&logoColor=FF6F00)
![OpenCV](https://img.shields.io/badge/OpenCV-0F172A?style=for-the-badge&logo=opencv&logoColor=818CF8)
![PostgreSQL pgvector](https://img.shields.io/badge/PostgreSQL_pgvector-0F172A?style=for-the-badge&logo=postgresql&logoColor=60A5FA)
![FAISS](https://img.shields.io/badge/FAISS-0F172A?style=for-the-badge&logo=meta&logoColor=38BDF8)
![Pinecone](https://img.shields.io/badge/Pinecone-0F172A?style=for-the-badge)
![Supabase](https://img.shields.io/badge/Supabase-0F172A?style=for-the-badge&logo=supabase&logoColor=3ECF8E)

**Languages, APIs & Cloud**

![Python](https://img.shields.io/badge/Python-0F172A?style=for-the-badge&logo=python&logoColor=FFD43B)
![JavaScript](https://img.shields.io/badge/JavaScript-0F172A?style=for-the-badge&logo=javascript&logoColor=FACC15)
![TypeScript](https://img.shields.io/badge/TypeScript-0F172A?style=for-the-badge&logo=typescript&logoColor=60A5FA)
![Node.js](https://img.shields.io/badge/Node.js-0F172A?style=for-the-badge&logo=nodedotjs&logoColor=4ADE80)
![FastAPI](https://img.shields.io/badge/FastAPI-0F172A?style=for-the-badge&logo=fastapi&logoColor=2DD4BF)
![React](https://img.shields.io/badge/React-0F172A?style=for-the-badge&logo=react&logoColor=61DAFB)
![AWS](https://img.shields.io/badge/AWS-0F172A?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-0F172A?style=for-the-badge&logo=docker&logoColor=38BDF8)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0F172A?style=for-the-badge&logo=githubactions&logoColor=60A5FA)

---

### Experience

| Role | Company | Period | Focus |
|------|---------|--------|-------|
| **SAP BTP Associate** | Cloudstine | `Oct 2026 – Present` | SAP Joule & Ariba SLP integration, IAS/IPS, OIDC trust, Build Work Zone, BTP Destinations |
| **AI Engineer Intern** | Abhiyanta India Solutions | `Jun 2026 – Oct 2026` | [SAP BTP MDR Platform](https://ritesh-tech-portfolio.vercel.app/projects/mdr) (CAP, HANA Cloud, BPA, XSUAA), [Tower-CEO](https://github.com/riteshpp05/Tower-CEO) (Llama.cpp, RAG) |
| **Machine Learning Engineer** | Automation Teknix | `Nov 2025 – Mar 2026` | YOLO defect detection across 1,000+ images on AWS SageMaker, TFLite + OpenCV offline Android |
| **Software Engineer (Intern)** | Jnana Prabodhini | `Jan 2025 – Jun 2025` | Offline/online Virtual Kiosk (AngularJS, JSON smart routing, `.exe` packaging, YouTube fallback) |

---

### Education

| Degree | Institution | Period |
|--------|-------------|--------|
| **P.G. Diploma in AI & ML** | MIT World Peace University (MIT-WPU) | `Jul 2024 – May 2025` |
| **B.Sc. Computer Science** | Abasaheb Garware College, Pune | `Aug 2020 – Jun 2023` |

---

### Certifications

- **SAP Certified – Joule Studio Developer** — SAP Joule, SAP BTP, SAP AI Core
- **Oracle Cloud Infrastructure 2025 Certified Generative AI Professional** — LLM & RAG

---

### GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=riteshpp05&theme=github_dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=riteshpp05&theme=default" />
  <img height="165" alt="GitHub Profile Summary" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=riteshpp05&theme=github_dark" />
</picture>
&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=riteshpp05&theme=github_dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=riteshpp05&theme=default" />
  <img height="165" alt="Top Languages by Repo" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=riteshpp05&theme=github_dark" />
</picture>

</div>

---

<div align="center">

### Let's Connect

**Open to SAP BTP, Generative AI, and Enterprise AI Engineering opportunities.**

[![Portfolio](https://img.shields.io/badge/Explore_Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=E2C275)](https://ritesh-tech-portfolio.vercel.app/)
[![Email Me](https://img.shields.io/badge/riteshpatil702811@gmail.com-0F4C81?style=for-the-badge&logo=gmail&logoColor=white)](mailto:riteshpatil702811@gmail.com)
[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-1E3A8A?style=for-the-badge)](https://www.linkedin.com/in/ritesh-patil-32946b26b/)

</div>
