# José Ignacio Bolados

**AI Solutions Engineer · Industrial Engineer** · Chile  
*Operational Efficiency via AI & Software · Design and Deployment of Agent Systems in Production*

[LinkedIn](https://www.linkedin.com/in/ignaciobolados/) · [Live Product: pan-app.cl](https://pan-app.cl)

---

### Profile

Industrial Engineer & AI Solutions Engineer combining **10+ years of industrial operations, logistics, and Lean process optimization** with **hands-on Generative AI engineering since March 2023** *(3.5+ years of continuous production practice)*.

I translate operational bottlenecks into resilient, cost-efficient production software — from full-stack B2B platforms and hybrid RAG engines to multi-agent orchestration, custom **FastMCP** servers, and native mobile apps.

---

### Public Production Showcases

| Repository | Product & Stack | Engineering Highlights |
| :--- | :--- | :--- |
| **[ai-psa-suite](https://github.com/AIbolados/ai-psa-suite)** | **Operational ERP & AI CRM (PSA Suite)**<br/>`Next.js 15` · `TypeScript` · `Supabase (RLS)` · `Cloudflare Workers` | Idempotent lead ingestion API, **6-provider Multi-LLM failover cascade** with deterministic heuristic fallback, voice-to-structured-data field log, atomic Lead→Client SQL RPC, PDF/Excel reporting, **146 unit tests**, embedded Postgres RLS harness, **Gitleaks + Semgrep SAST + npm audit CI**. |
| **[pan-app](https://github.com/AIbolados/pan-app)** · [Live App](https://pan-app.cl) | **Real-Time Hyperlocal Marketplace (Web PWA + Android)**<br/>`React 19` · `Capacitor 8` · `MapLibre GL` · `PostGIS` · `Cloudflare Pages` | Real-time stock & freshness map, PostGIS proximity alerts (`ST_DWithin`), dual push Edge Function (**Web Push VAPID + Android FCM v1**), supply/demand radar, Google Sign-In + App Links, **US$ 0/mo base infra**, **40 unit tests** *(live product + public architecture showcase)*. |

---

### Production Systems & Architecture (Private / Client Work)

- **Edge Hybrid RAG & Legal/Accounting ERP:** Cloudflare Workers + Supabase `pgvector(768)` HNSW + Spanish FTS + Reciprocal Rank Fusion (RRF) + RLS (**5,374 chunks**, Gemini Flash OCR, mandatory citations), plus a TypeScript read-only tool-calling agent with TTL memory and 6-API LLM failover.
- **Native Python FastMCP Servers:** Production MCP servers connecting autonomous agents to public procurement algorithmic scoring (4-stage pipeline, SQLite WAL, **215+ Pytest tests**) and automated document workflows.
- **Multi-Tenant AI Lead Orchestration (`LangGraph`):** Directed state-graph qualification and autonomous follow-up pipelines on FastAPI, Celery, Redis, and PostgreSQL/pgvector (**290+ Pytest tests**).
- **Multi-Agent Digital Forensics Swarm:** Asynchronous supervisor-worker orchestration producing judicial-grade reports backed by a **chained SHA-256 cryptographic chain of custody**.

---

### Core Stack & Quality Bar

- **AI & Agents:** LangGraph · FastMCP · Hybrid RAG (`pgvector` + FTS + RRF) · Multi-LLM Failover (NVIDIA NIM, OpenRouter, Cerebras, Mistral, Groq, Gemini) · Structured Outputs (Zod / Pydantic)
- **Backend & Data:** Python 3.12 (`uv`, FastAPI, Celery, Redis) · TypeScript / Node.js · PostgreSQL · PostGIS · Supabase (Auth, RLS, Storage, Realtime, Deno Edge Functions)
- **Frontend & Mobile:** Next.js 15 (App Router) · React 19 · Astro · Tailwind CSS · Capacitor 8 (Android) · MapLibre GL
- **Infra & DevSecOps:** Cloudflare Workers (OpenNext) & Pages · Docker · n8n · GitHub Actions · **500+ automated tests** (Pytest, Vitest, Docker Postgres) · Semgrep · Bandit · Gitleaks · Trivy
