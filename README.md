# Ritesh Patil

**AI Engineer** · Agentic & Hybrid RAG Systems · SAP BTP & Enterprise Integrations  
Pune, India · [Portfolio](https://ritesh-tech-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/ritesh-patil-32946b26b/) · [Email](mailto:riteshpatil702811@gmail.com)

I build production LLM, retrieval, and enterprise AI systems across Python, Google ADK, and SAP BTP—focusing on deterministic guardrails, automated evaluations, and private or hybrid model routing. Currently engineering enterprise AI and cloud applications at **Abhiyanta India Solutions**.

---

## Selected Systems

### [Cairn (`google-adk-hybrid-rag-evals`)](https://github.com/riteshpp05/google-adk-hybrid-rag-evals)
Multi-agent hybrid RAG workbench built on **Google ADK** with dual inference routing (**Groq LPU** and **Google Gemini** failover), local `BAAI/bge-m3` embeddings, and **PostgreSQL + `pgvector`** Reciprocal Rank Fusion (`HNSW` cosine + `GIN` `tsvector`). Includes SSE stage telemetry, live faithfulness grading, a 20-case **DeepEval** CI gate, and Playwright E2E tests.  
`Google ADK` `FastAPI` `PostgreSQL` `pgvector` `Groq` `Gemini` `DeepEval` `React` `Docker`

### [`llm-lora-finetuning`](https://github.com/riteshpp05/llm-lora-finetuning)
End-to-end LoRA fine-tuning pipeline (`r=16`) for `Qwen2.5-0.5B-Instruct` and `Qwen2.5-1.5B-Instruct` focused on Text-to-SQL with T4 `fp16`/`fp32` adapter precision handling, adapter merging, exact-match and `EXPLAIN QUERY PLAN` evaluation, and read-only SQLite execution guards (`PRAGMA query_only`).  
`PyTorch` `Transformers` `PEFT` `TRL` `Qwen2.5` `SQLite`

### [`sap-joule-mcp-gateway`](https://github.com/riteshpp05/sap-joule-mcp-gateway)
Dual-mode **FastMCP** (Streamable-HTTP / SSE) and **FastAPI** OpenAPI 3.0 gateway connecting **SAP Joule** and MCP clients to **SAP S/4HANA** and **BTP ADT** (`/sap/bc/adt/*`). Automates ST22 short-dump triage, ABAP Unit regression gating with atomic rollback, CTS transport validation, BTP OAuth connectivity, and Prometheus observability.  
`Python` `FastAPI` `FastMCP` `SAP Joule` `SAP BTP` `OAuth 2.0` `Docker`

### [UC15 (`GST-Compliance`)](https://github.com/riteshpp05/GST-Compliance)
Statutory India GST validation and resolution platform integrated with **SAP S/4HANA** live **OData V4** ledgers. Combines a deterministic 6-gate rule engine (GSTIN Mod-36 checksum, HSN/SAC, tax rates, Place of Supply, E-Way Bill, Section 17(5) blocked credit), React 18 cockpit, RAG Tax Copilot, and a 129-test suite.  
`Python` `FastAPI` `SAP S/4HANA` `OData V4` `React` `Tailwind CSS`

### [`csn2docx` (`Datasphare-Docs-Scannar`)](https://github.com/riteshpp05/Datasphare-Docs-Scannar)
Deterministic **SAP Datasphere CSN** JSON-to-`.docx` specification compiler built on a decoupled AST pipeline with cycle-safe multi-hop lineage resolution and thread-pool batch concurrency—processing 100+ CSN exports in parallel within ~41 MB peak RAM and zero LLM hallucination risk.  
`Python` `FastAPI` `Pydantic` `python-docx` `SAP Datasphere`

### [`Tower-CEO`](https://github.com/riteshpp05/Tower-CEO)
Executive financial cockpit and RFP/tender intelligence suite unifying **Zoho Books** and **Zoho CRM** synchronization into **Supabase PostgreSQL**, paired with **ChromaDB** retrieval, **FastAPI**, **React 19**, and private local inference via `llama.cpp` and Nomic embeddings.  
`Python` `FastAPI` `React 19` `TypeScript` `Supabase` `ChromaDB` `llama.cpp` `Docker`

More work: [All Repositories →](https://github.com/riteshpp05?tab=repositories)

---

## Technical Stack

| Domain | Technologies |
| --- | --- |
| **LLM, RAG & Evals** | Google ADK, LangGraph, LangChain, LoRA / PEFT, TRL, `llama.cpp`, Ollama, DeepEval, `pgvector`, FAISS, ChromaDB, Pinecone |
| **Backend & Data** | Python, FastAPI, FastMCP, Node.js, Express, REST / OpenAPI 3.0, SSE, PostgreSQL, Supabase, SQLite |
| **SAP & Enterprise** | SAP BTP (Cloud Foundry), SAP CAP, CDS, SAP HANA Cloud, OData V4, XSUAA, SAP AI Core, SAP Joule, S/4HANA ADT / OData |
| **Cloud, CV & Delivery** | AWS (EC2, SageMaker), Docker, GitHub Actions, Pytest, Playwright, YOLO, TensorFlow Lite, OpenCV, React, TypeScript |

---

## Experience

| Role | Organization | Period | Focus |
| --- | --- | --- | --- |
| **AI Engineer** | Abhiyanta India Solutions | `Jun 2026 – Present` | Enterprise AI, SAP BTP, SAP AI Core, Agentic & RAG workflows |
| **Machine Learning Engineer** | Automation Teknix | `Nov 2025 – Mar 2026` | Industrial YOLO defect detection, SageMaker, TFLite edge deployment |
| **Software Engineer Intern** | Jnana Prabodhini | `Jan 2025 – Jun 2025` | Offline/online Virtual Kiosk platforms, AngularJS, responsive UIs |

---

## Education & Certification

- **P.G. Diploma in AI & ML** — MIT World Peace University (MIT-WPU) (`2024 – 2025`)
- **B.Sc. Computer Science** — Abasaheb Garware College, Pune (`2020 – 2023`)
- **Oracle Cloud Infrastructure 2025 Certified Generative AI Professional** — LLM & RAG
