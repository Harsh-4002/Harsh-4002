# Hi, I'm Harsh Kant Gupta 👋

**AI Engineer building LLM apps, RAG systems and AI agents, with the Python backends and data pipelines behind them.**

I work with FastAPI, LangGraph and AWS. I've shipped production RAG chatbots, a multi-tenant AI agent platform, and apps and games on the Play Store. I care about AI that is safe to run: grounded answers, guardrails, and deterministic control over anything that matters.

📍 Noida, India · 💼 AI Engineer @ AppNexus Technology · 🎓 BCA, Dayanand Academy of Management Studies (CSJMU)

🟢 **Open to AI/ML Engineer, GenAI Engineer and Data Engineer roles**

[LinkedIn](https://www.linkedin.com/in/hk-gupta/) · [Portfolio](https://harsh-4002.github.io)

---

## ⭐ Featured: Mini-Forge, a PHI-safe healthcare denial triage agent

[**Mini-Forge**](https://github.com/Harsh-4002/mini-forge) reads payer denial letters unattended and decides what to do with each one, while **the LLM never sees raw patient data (PHI)**.

- Identifiers are replaced with tokens before any model call, and the full outbound request is checked again before it leaves the machine
- Layered local PHI detection: label extraction, patterns, Presidio + spaCy NER and an independent residual scanner. If anything is uncertain, it fails closed
- A deny-by-default policy engine checks every action the agent proposes, grounded in approved SOPs
- Prompt injection inside letters is ignored and flagged
- **Live run on Claude Haiku 5.5:** 12/12 accuracy on category, action and human review; 0 PHI leaks detected across 24 logged requests; about **$0.0076** for a full run
- 693 tests, a hash-chained audit log and a Next.js operations dashboard

*Stack: Python, FastAPI, Pydantic, Presidio, spaCy, Claude API, Next.js, TypeScript*

## What I build

- **GenAI / LLM apps:** RAG with Gemini embeddings and ChromaDB, grounded answers with source citations, prompt engineering to cut hallucinations, and guardrails against prompt injection
- **AI agents:** LangGraph, LangChain, MCP, and hybrid LLM + rules-engine designs where the LLM handles language and deterministic rules make the decisions
- **Backend:** FastAPI (streaming/SSE, rate limiting, Pydantic), NestJS, JWT auth, Postgres with Row-Level Security
- **Data:** Python and SQL ETL pipelines, PySpark, async ingestion
- **Cloud:** AWS (EC2, Lambda, RDS, S3, SES), Docker, Cloudflare R2, Vercel

## Impact at AppNexus

- FastAPI APIs serving **10,000+ requests/month**
- ETL pipelines processing **5,000+ records/day**, cutting processing time by **30%**
- Built a RAG chatbot end to end: scraping → ingestion → chunking → embeddings → vector search → cited answers
- Built **Akili AI**: 3 deployables and 10 shared packages, with new industries shipped as config packs with no core changes

## Projects

| Project | What it does | Stack |
|---|---|---|
| **[Mini-Forge](https://github.com/Harsh-4002/mini-forge)** | PHI-safe denial triage agent for healthcare (see above) | Python, FastAPI, Presidio, Claude API, Next.js |
| **[Face-Recognition-Ai](https://github.com/Harsh-4002/Face-Recognition-Ai)** | Face detection, embedding and identity verification API | FastAPI, InsightFace |
| **Akili AI** *(private)* | Multi-tenant AI agent automation platform: LLM for language tasks, rules for decisions, tenant isolation (Postgres RLS, RBAC, JWT) and an audit log | TypeScript, NestJS, Next.js, Postgres, Docker |
| **Smart Apply** *(private)* | Job-tracking platform: async ETL ingests 120+ listings a day (66% faster than sync) and a dual scoring engine (rules + TF-IDF) ranks job-resume fit | FastAPI, Next.js, AWS (EC2, RDS, S3, SES) |
| **Farsight** *(private)* | RAG chatbot: ingestion, chunking, embeddings and grounded answers over FastAPI | Python, ChromaDB, Gemini |
| **[ECommerce-BE-FastApi](https://github.com/Harsh-4002/ECommerce-BE-FastApi-)** | E-commerce backend with JWT and API-key security | FastAPI, SQLAlchemy |

## Shipped products

- 🐱 **Cat Warriors: Zombie War** on [Google Play](https://lnkd.in/giQwspsS): 30 levels, 15 cats, built in Godot
- 💥 **Crash Drop: Block Smash** on Google Play: a physics puzzle with 1,000 levels
- 📄 **[Easy Documents](https://play.google.com/store/apps/details?id=com.pando.easydocuments)** on Google Play: a PDF toolkit (merge, split, convert) built with Kotlin MVVM

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)

## Certifications and learning

- Google Cloud Skill Badges: *Build Real World AI Applications with Gemini and Imagen*, *Prompt Design in Vertex AI*
- Google Cloud ADK workshop: built a travel AI agent with Google Cloud and Gemini CLI
- Meta Android Development (Coursera) · Frontend Developer React (HackerRank) · SQL (Kaggle)

## Currently

- Deploying Akili AI to production (Docker, managed Postgres and Redis, backups, encrypted storage on Cloudflare R2)
- Going deeper into agentic workflows (LangGraph, MCP) and data engineering
