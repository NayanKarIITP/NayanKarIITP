<h1 align="center">Hi 👋, I'm Nayan Kar</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?lines=AI+%26+Backend+Engineer;LLM+Apps+%7C+RAG+%7C+AI+Agents;Real-time+%26+Scalable+Backends;450%2B+LeetCode+Problems+Solved&center=true&width=500&height=45" alt="Typing SVG" />
</p>

<p align="center">
  <b>AI &amp; Backend Engineer</b> · CS &amp; Data Analytics @ <b>IIT Patna</b> · Bengaluru, India
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nayan-kar-8221392a8/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:nayan101kar@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://leetcode.com/u/NayanKar_CS/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
</p>

---

## 🎯 About Me

Backend and AI engineer with internship experience building **REST APIs, microservices, and LLM-based applications** with Python, FastAPI, and Node.js.

- 💼 Interned at **NYX** (AI & Backend), **TalentXM** (AI/ML), and **IIT Patna** (Research)
- ⚡ Built a **real-time feature-flag service** and **DocIQ**, a multimodal agentic RAG system
- 🎓 B.S. Computer Science & Data Analytics, **IIT Patna** (2023 – 2027) · CPI 8.50/10
- 🎯 Seeking **AI & Backend Engineer** roles
- 📫 [nayan101kar@gmail.com](mailto:nayan101kar@gmail.com)

## 💼 Experience

### AI & Backend Intern · NYX
*Oct 2026 – Dec 2026 · Bangalore (onsite)*

- **Selective multi-agent edit orchestration:** deterministic edit-impact classification routes campaign-plan revisions (timeline, location, targeting, budget splits, ad copy, creatives) to targeted planner agents or zero-LLM patches; structural changes and large budget shifts (≤ 0.5× / ≥ 2.0×) escalate to full workflow re-runs
- **LLM intent parsing & vision QC:** structured brief and review-edit parsing (AsyncOpenAI) with deterministic fast-paths for complete briefs, model-aware reasoning-parameter routing, and automated multi-update repair passes; fail-open Vision-LLM QC verifies generated ad headlines and CTAs glyph-by-glyph
- **Pre-launch policy auto-repair:** deterministic Google Ads policy sanitization in a Fastify/TypeScript backend (strips unverified claims, rewrites restricted personalization copy, disables sensitive lead-form targeting), plus Python keyword-enrichment filters that remove generic buzzwords, sentence fragments, and internal IDs

### AI/ML Intern · TalentXM
*May 2026 – Aug 2026*

- Developed an AI-powered **Claims Analysis Genie** with Workato Agentic Studio, MCP Skills, Optum APIs, and OpenAI that automates end-to-end analysis of denied healthcare claims
- Built and orchestrated **5 modular automation workflows**: payer resolution, claim-status retrieval, denial-detail extraction, AI classification, and intelligent claim routing
- Designed reusable **MCP Skills** and conversational workflows that generate structured reports with CARC/RARC codes, recoverability scores, appeal eligibility, and recommended actions

### Research Intern · IIT Patna
*Jun 2025 – Oct 2025*

- Architected a full-stack **Soft Skills Assessment Platform** (Next.js, Tailwind CSS, Prisma, SQLite) managing 270+ assessment questions across multiple modules
- Built an admin system for module/question CRUD, user-role management, bulk Excel uploads, and assessment configuration
- Automated Excel import/export pipelines for MCQ and open-ended questions, with database sync and feature-based scoring

## 🚀 Featured Projects

### 📄 DocIQ — Multimodal Agentic RAG System
🔗 [Code](https://github.com/NayanKarIITP/DocIQ-) · [Live demo](https://dociq-multimodal-rag.streamlit.app/)

Ask questions across PDFs (text, tables, images, and figures) and get answers with page-level citations, streamed token by token.

- **Multimodal ingestion:** FastAPI + PyMuPDF pipeline that indexes PDF text, tables, images, and figures into Qdrant, with page-level citations and SSE token streaming
- **Hybrid retrieval:** Qdrant dense embeddings + BM25 fused via Reciprocal Rank Fusion, with HyDE query expansion and LLM-based reranking
- **Agentic mode:** LangGraph ReAct agent with document retrieval, live DuckDuckGo search, and calculator tools, exposed through five query modes (hybrid RAG, LangChain RAG, agentic, chain-of-thought, structured output)
- **Eval & feedback loop:** RAGAS evaluation and a feedback pipeline that collects preference pairs for LoRA/DPO fine-tuning; containerized with Docker and deployed on Streamlit Cloud and Render

**Stack:** Python · FastAPI · LangGraph · Qdrant · BM25 · Gemini · RAGAS · Docker · LoRA · DPO

### 🚩 Feature Flag Service
🔗 [Code](https://github.com/NayanKarIITP/feature-flag-service)

A self-hosted, LaunchDarkly-style feature-flag platform: attribute-based targeting and percentage rollouts without redeploys, with an admin dashboard, rate limiting, and Prometheus metrics.

- **Real-time propagation:** PostgreSQL → Redis Pub/Sub → SSE across 3 nginx-balanced API instances, delivering flag changes to all clients in **~40 ms median**
- **Outage-tolerant SDK:** Python SDK evaluates flags locally, keeps working through a full server outage, and resyncs within **1 s** of recovery
- **Failure drills:** exposed 3 resilience bugs (60 s stall, 8–12 s Redis latency, stale data) and fixed them with runtime DNS, timeouts, and a circuit breaker
- **Load-tested:** k6 at **555 req/s with 0 errors**; 48 tests plus CI on the full stack

**Stack:** Python · FastAPI · PostgreSQL · Redis · nginx · Docker · GitHub Actions

### 🗂️ More Projects

| Project | What it does | Stack |
|:--|:--|:--|
| **AI Career Copilot** | Resume parsing and evaluation, interview feedback with emotion and pose detection from video, secure file uploads and an inference pipeline | Node.js · Express · MongoDB · FastAPI |
| **TechTribe** | Developer networking platform with friend requests, an accept/reject workflow, real-time WebSocket messaging, and JWT-protected APIs | React · Node.js · MongoDB · WebSockets · JWT |
| **Student Learning Analytics** | Engagement and performance dashboard with a matrix-factorization resource recommender served through REST prediction APIs | Python · FastAPI · ML |

## 🧰 Tech Stack

| Area | Tools |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white) ![Fastify](https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) |
| **AI / ML** | ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white) |
| **Databases & Caching** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white) |
| **DevOps & Testing** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![nginx](https://img.shields.io/badge/nginx-009639?style=for-the-badge&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white) ![k6](https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) |

**Core concepts:** REST APIs · Microservices · Async programming · Server-Sent Events · Pub/Sub · JWT & RBAC · RAG · RAGAS evaluation · Fine-tuning (LoRA, DPO) · Workato

## 🧩 Problem Solving & Achievements

- 🧠 **LeetCode:** rating **1684** (top 14.48%) · Global Rank **1931** · **450+** problems solved · [profile](https://leetcode.com/u/NayanKar_CS/)
- 💻 **Google Big Code 2026:** advanced to the second phase
- 🎓 **IIT Patna Merit Scholarship**, 2023 – present
- 📜 **Certifications:** Workato Foundations Level 1 (2026) · [Oracle AI Foundations Associate](https://catalog-education.oracle.com/ords/certview/sharebadge?id=6B5CC3AD39667E95056B4ACA1654BB5F3697BBF5A8FF2EF5D4EE1841AFF2ED8D) · [Decode DSA in C++](https://pwskills.com/learn/certificate/05a742c7-e38b-4dda-ac99-3169c4ce3dc8/)

<p align="center">

<img src="https://komarev.com/ghpvc/?username=nayankariitp&color=blue">

</p>

---

⭐ Building scalable systems and intelligent software.
