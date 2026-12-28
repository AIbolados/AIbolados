# José Ignacio Bolados

**Senior Full-Stack & AI Systems Engineer** · Chile

I design and ship production software end-to-end — combining **TypeScript/Next.js**, **Python**, **PostgreSQL/Supabase (RLS)**, **Cloudflare Edge**, and **resilient multi-LLM pipelines** built with deterministic fallbacks, automated testing, and security-first architecture.

---

### Core Focus

- **Operational B2B Platforms (ERP / CRM / PSA):** End-to-end business systems covering omnichannel lead ingestion, atomic SQL conversions, project lifecycle tracking, document/report generation, and decoupled storefront APIs.
- **Production AI & Agentic Systems:** Multi-provider LLM cascades with rate-limit rotation, strict schema validation (Zod), deterministic fallbacks so critical workflows never break, voice-to-structured-data field logs, and MCP tooling.
- **Real-Time Web & Mobile Products:** Geospatial apps (MapLibre GL + PostGIS), PWAs, and Capacitor Android apps with dual push delivery (Web Push VAPID + Firebase FCM) and edge geolocation.
- **Security & Reliability by Default:** Server-verified auth (`getUser()`), fail-closed middleware, granular PostgreSQL Row Level Security (RLS), automated unit/SQL test harnesses, and DevSecOps CI (Gitleaks + Semgrep SAST + dependency auditing).

---

### Featured Production Projects

| Project | Domain & Architecture | Engineering Highlights |
| :--- | :--- | :--- |
| **[ai-psa-suite](https://github.com/AIbolados/ai-psa-suite)** | **AI-Powered PSA Suite (ERP + AI CRM)**<br/>`Next.js 15` · `TypeScript` · `Supabase RLS` · `Cloudflare Workers` | Idempotent lead ingestion API, 6-provider LLM cascade with deterministic heuristic fallback, voice field log (`Web Speech API` → validated cards), atomic Lead→Client SQL RPC, PDF/Excel reporting, **146 unit tests**, embedded Postgres RLS test harness, **Gitleaks + Semgrep CI**. |
| **[pan-app](https://github.com/AIbolados/pan-app)** · [Live App](https://pan-app.cl) | **Real-Time Hyperlocal Marketplace (Web PWA + Android)**<br/>`React 19` · `Capacitor 8` · `MapLibre GL` · `PostGIS` · `Cloudflare Pages` | Real-time stock & freshness map, PostGIS proximity alerts (`ST_DWithin`), dual push Edge Function (Web Push VAPID + Android FCM v1), supply/demand radar analytics, native Google Sign-In + App Links, self-service account deletion, **40 unit tests** + zero-config demo mode. |

---

### Technical Stack

- **Frontend & Mobile:** TypeScript, React 19, Next.js 15 (App Router), Astro, Tailwind CSS, Vite, Capacitor (Android), MapLibre GL
- **Backend & Data:** Node.js, Python (`uv`, FastAPI), PostgreSQL, PostGIS, Supabase (Auth, RLS, Storage, Realtime, Deno Edge Functions), Zod
- **AI & Automation:** Multi-LLM orchestration (Gemini, Mistral, Groq, Cerebras, OpenRouter, NVIDIA NIM), LangGraph, MCP servers, Playwright, n8n
- **Cloud & Security:** Cloudflare Workers (OpenNext), Cloudflare Pages, Docker, GitHub Actions, Gitleaks, Semgrep SAST, Vitest, Pytest

---

### Engineering Principles

1. **Fail-closed security:** Zero client-trusted authorization; strict RLS and secret isolation from day one.
2. **Graceful degradation for AI:** Every LLM-powered feature is schema-validated and backed by a deterministic path.
3. **Production-ready from iteration one:** Clean modular boundaries, automated tests, and reproducible deployments.
