<p align="center">
  <img src="./assets/header-banner.svg" alt="Chetan Prakash Sharma — Principal AI Architect & Consultant | Sr. Agentic AI Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://chetan-sharma04.github.io">
    <img src="https://img.shields.io/badge/Portfolio-chetan--sharma04.github.io-0F172A?style=for-the-badge&logo=googlechrome&logoColor=38BDF8" alt="Portfolio Website" />
  </a>
  <a href="https://www.linkedin.com/in/chetan-prakash-sharma/">
    <img src="https://img.shields.io/badge/LinkedIn-Chetan%20Prakash%20Sharma-0F172A?style=for-the-badge&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" />
  </a>
  <a href="https://chetan-sharma04.github.io/assets/Chetan_Prakash_Sharma_CV.pdf">
    <img src="https://img.shields.io/badge/Resume-Download%20CV%20(PDF)-0F172A?style=for-the-badge&logo=adobeacrobatreader&logoColor=34D399" alt="Download CV PDF" />
  </a>
  <a href="mailto:sharma.chetu04@gmail.com">
    <img src="https://img.shields.io/badge/Email-sharma.chetu04%40gmail.com-0F172A?style=for-the-badge&logo=gmail&logoColor=38BDF8" alt="Email" />
  </a>
  <a href="https://github.com/Chetan-sharma04">
    <img src="https://img.shields.io/badge/GitHub-Chetan--sharma04-0F172A?style=for-the-badge&logo=github&logoColor=F8FAFC" alt="GitHub" />
  </a>
  <img src="https://img.shields.io/badge/Focus-Agentic%20AI%20%7C%20RAG%20%7C%20Multi--Cloud-0F172A?style=for-the-badge&logo=icloud&logoColor=34D399" alt="Focus" />
  <img src="https://img.shields.io/badge/Role-Principal%20AI%20Architect%20%26%20Consultant%20%7C%20Sr.%20Agentic%20AI%20Engineer-0F172A?style=for-the-badge&logo=diagramsdotnet&logoColor=818CF8" alt="Principal AI Architect, Consultant and Sr. Agentic AI Engineer" />
</p>

---

## Executive Summary

I serve as a **Principal AI Architect & Consultant** and **Sr. Agentic AI Engineer & AI Architect**, designing and delivering **production-grade Agentic AI systems, Enterprise RAG platforms, and distributed cloud architectures** across **AWS** and **Azure**.

My engineering focus goes beyond prompt wrappers — I architect reliable, observable, and scalable AI systems with **LangGraph**, **Model Context Protocol (MCP)**, **hybrid retrieval pipelines**, **human-in-the-loop governance**, and **end-to-end LLMOps**.

- **Architecture Focus:** Multi-agent orchestration, enterprise document intelligence, hybrid search & reranking, fault-tolerant tool execution, and cloud-native deployment.
- **Engineering Standards:** Typed schemas (Pydantic), automated retrieval & hallucination evaluations, OpenTelemetry/Langfuse observability, and infrastructure-as-code.
- **Open-Source & IP Policy:** All repositories in this portfolio are clean, independent reference implementations focused on reusable architecture patterns (no proprietary or employer code).

---

## Production AI Reference Architecture

<p align="center">
  <img src="./assets/architecture-blueprint.svg" alt="Production AI Reference Architecture Blueprint" width="100%" />
</p>

---

## Flagship Architecture & Engineering Portfolio

> **Five flagship enterprise AI architectures** across **Microsoft Azure**, **Amazon Web Services**, and **Red Hat OpenShift / Kubernetes** — interactive 5-view blueprints live at **[chetan-sharma04.github.io](https://chetan-sharma04.github.io)**.

| # | System | Cloud / Cluster | Primary Pattern | Key Stack |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Sherlook AI 2.0** | `Microsoft Azure` | Multi-Agent RAG (Procurement) | `App Service` `Azure OpenAI` `AI Search` `Document Intelligence` `PostgreSQL` |
| **02** | **FleetPulse Nexus** | `AWS` | Event-Driven + Agents + Predictive ML | `IoT Core` `SageMaker` `ECS / EKS` `LangGraph` `RDS` `pgvector` |
| **03** | **BeetleBot** | `AWS (EKS)` | Enterprise Agentic RAG | `FastAPI` `LangGraph` `LLM Gateway` `Kafka` `Argo` `Langfuse` |
| **04** | **Lastenheft Assistant** | `Red Hat OpenShift` | Planner–Executor–Reflection | `OpenShift` `FastAPI` `LangChain` `GPT-4o` `Pydantic` `OTel` `Unleash` |
| **05** | **AVA Chatbot** | `Microsoft Azure` | Multimodal Document RAG | `FastAPI` `LangChain` `EasyOCR` `PyMuPDF` `FAISS` `PyTorch` |

### Selected Public Repositories

- **[ai-voice-interview-coach](https://github.com/Chetan-sharma04/ai-voice-interview-coach)** — Full-window macOS (14.2+ Apple Silicon) **AI Voice Interview Coach & Practice Studio** (`Electron 33`, `React 18`, `Zustand`, compiled `Swift` `AVAudioEngine` mic helper, `OpenAI TTS` female voice `coral`/`nova`/`shimmer` + `gpt-4o-mini-transcribe` STT, `FastAPI` on `127.0.0.1:8765`, `LangGraph` `StateGraph` dossier question planner reading full Resume + JD + Project Docs + `0–100%` accuracy rubric grader, `SQLite` 10-table Alembic schema, and hybrid `ChromaDB` RAG — [interactive blueprints & ADRs](https://chetan-sharma04.github.io/#architecture)).
- **[enterprise-agentic-ai-platform](https://github.com/Chetan-sharma04/enterprise-agentic-ai-platform)** — Local-first, provider-independent multi-agent orchestration platform (`LangGraph`, `FastAPI` SSE streaming, `Streamlit`, `SQLite` checkpointing, allowlisted tools, human-in-the-loop approvals, multi-format document ingestion, and PDF/DOCX exports).
- **[End-to-end-Medical-Chatbot-using-Llama2-main](https://github.com/Chetan-sharma04/End-to-end-Medical-Chatbot-using-Llama2-main)** — End-to-end medical Q&A RAG chatbot grounded on *The Gale Encyclopedia of Medicine* using `Llama 2`, `LangChain`, `SentenceTransformers`, `Pinecone`, and `Flask`.
- **[End-To-End-Gemini-Project-main](https://github.com/Chetan-sharma04/End-To-End-Gemini-Project-main)** — Multimodal Google Gemini application suite covering Q&A, vision image analysis, and multi-turn conversational history in `Streamlit`.

---

## Core Architecture & Technology Stack

| Domain | Technologies & Patterns |
| :--- | :--- |
| **Agentic AI & Orchestration** | `LangGraph`, `Model Context Protocol (MCP)`, Multi-Agent State Machines, Human-in-the-Loop (HITL), Tool Calling, Retry & Fallback Policies |
| **RAG & Document AI** | Hybrid Search (`BM25` + Dense Vectors), Reranking, `pgvector`, Semantic Chunking, OCR, `Pydantic` Structured Extraction, Confidence Scoring |
| **Backend & Distributed Systems** | `Python`, `FastAPI`, Async Microservices, `PostgreSQL`, Event-Driven Pipelines, REST & Streaming APIs |
| **Cloud & DevOps** | `AWS` (`ECS`, `SageMaker`, `IoT`, `RDS`), `Azure`, `Kubernetes`, `Docker`, `Terraform`, `GitHub Actions` CI/CD |
| **Observability & Evaluation** | `OpenTelemetry`, `Langfuse`, `Prometheus`, `Grafana`, Token/Latency Profiling, Retrieval & Hallucination Evals |

---

## How Every Major Repository Is Structured

To keep every project reviewable by engineering leaders and architects within minutes, major repositories follow a consistent production standard:

```text
├── README.md              # Problem statement, use case, architecture diagram, benchmarks & quickstart
├── architecture/          # System design diagrams & data-flow topologies
├── docs/                  # Architecture Decision Records (ADRs) & tradeoffs
├── src/                   # Modular, type-checked implementation
├── tests/                 # Unit, integration & evaluation test suites
├── deployment/            # Docker, Kubernetes & Terraform IaC manifests
└── .github/workflows/     # Automated linting, testing & CI/CD pipelines
```

---

## Connect

- **Portfolio Site:** [chetan-sharma04.github.io](https://chetan-sharma04.github.io)
- **LinkedIn:** [linkedin.com/in/chetan-prakash-sharma](https://www.linkedin.com/in/chetan-prakash-sharma/)
- **Resume / CV:** [Download CV (PDF)](https://chetan-sharma04.github.io/assets/Chetan_Prakash_Sharma_CV.pdf)
- **Phone:** `+91-8769661976`
- **GitHub:** [github.com/Chetan-sharma04](https://github.com/Chetan-sharma04)
- **Email:** [sharma.chetu04@gmail.com](mailto:sharma.chetu04@gmail.com)
