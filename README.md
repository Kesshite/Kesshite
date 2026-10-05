<div align="center">

# Hi, I'm Marcio 👋

**Software Architect · Senior .NET Engineer · AI-Augmented Engineering**

14 years building production systems in C#/.NET · Luxembourgish citizen (EU) 🇪🇺

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Marcio%20Heiderscheidt-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/marcio-eduardo-heiderscheidt-24760aa2)
[![Eightfall](https://img.shields.io/badge/Live%20project-eightfall.com-6E40C9)](https://eightfall.com)

🇬🇧 English · [🇧🇷 Português](./pt-BR/README.md)

</div>

---

## About me

I design and ship software end to end: architecture, code, tests, CI/CD and production support. My core is **C#/.NET** (now .NET 10) with **PostgreSQL**, and I build the web frontends on top of it in **React/TypeScript**.

Most of my recent work is in **payments**, **multi-tenant SaaS** and **AI-enabled products**. I document architecture decisions as ADRs, use Clean Architecture, and keep automated tests as the safety net. I also use AI (Claude Code, OpenAI, MCP) every day to deliver faster without lowering quality. I'm self-taught, and I was a Scrum Master for more than two years.

## 🏗️ What I build at work

At **Bludata Software** (Systems Analyst & Software Architect, 2018 – present):

- **Payment platform:** multi-tenant payment intermediary on .NET 10, PostgreSQL and React 19. It handles Pix instant payments, boleto, recurring card subscriptions, split payments, webhooks, RBAC, audit log and field-level encryption, with 460+ automated tests. In production on Docker and Kubernetes.
- **Bank integrations:** boleto and Pix collection with major Brazilian banks over mTLS/OAuth.
- **SaaS with an AI chatbot:** multi-tenant platform with an OpenAI-powered WhatsApp chatbot (audio transcription, MCP tools, per-tenant cost tracking), background workers on PostgreSQL queues, and webhook store-and-forward.
- **AI engineering agents:** LLM services with embeddings and vector search that find similar support tickets, draft replies and review pull requests automatically.
- **Identity verification:** face-liveness checks with AWS Rekognition, integrated with government identity services.
- **Modernization:** led the migration of a modular-monolith ERP to .NET 10 and moved company engineering standards to versioned, AI-readable documentation.

## 🚀 Selected projects

| Project | What it is | Stack |
|---|---|---|
| **[Eightfall](https://eightfall.com)** · *live* | Web RPG I designed and shipped alone, with real-money payments through two providers. 53 ADRs, ~3,100 backend tests in CI, 2,000+ commits in 5 months. | .NET 10 · PostgreSQL · React 19 · SignalR · Stripe · Mercado Pago · Docker |
| **Vale Mais** · *pilot* | Subscription discount club for local merchants, with a QR-code member card and recurring billing (Pix Automático, cards). 700+ backend tests. | .NET 10 · PostgreSQL · React 19 · Asaas · Testcontainers |
| **Sidereon** · *in development* | Persistent-galaxy PvP strategy game driven by a background game-clock worker. | .NET 10 · PostgreSQL · React · Firebase |

## 🤝 Open source

**[MemPalace/mempalace](https://github.com/MemPalace/mempalace)** (59k+ ⭐), an AI memory system created by Milla Jovovich and Ben Sigman.

I ran a security audit of v3.2.0 and reported 8 previously unknown vulnerabilities, including shell injection, path traversal and data leakage ([issue #809](https://github.com/MemPalace/mempalace/issues/809)). I then sent the fixes with tests, and **4 pull requests were merged**:

- ✅ [#812](https://github.com/MemPalace/mempalace/pull/812): harden hooks against shell injection, path traversal and arithmetic injection
- ✅ [#811](https://github.com/MemPalace/mempalace/pull/811): make `entity_registry.research()` local-only by default
- ✅ [#814](https://github.com/MemPalace/mempalace/pull/814): restrict file permissions on sensitive data
- ✅ [#815](https://github.com/MemPalace/mempalace/pull/815): add a provenance header and speaker IDs to Slack imports
- ⏳ [#817](https://github.com/MemPalace/mempalace/pull/817): normalize the env palace path and validate knowledge-graph date fields

## 🧰 Tech stack

| Area | Technologies |
|---|---|
| **Backend** | C#, .NET 10/8, ASP.NET Core Web API, EF Core, Dapper, SignalR, Quartz, background workers |
| **Frontend** | TypeScript, React 19, Next.js, Vite, Tailwind, TanStack Query |
| **Data & messaging** | PostgreSQL, SQL Server, Redis, RabbitMQ, Qdrant / pgvector |
| **Cloud & DevOps** | Docker, Kubernetes, GitHub Actions, Azure, AWS |
| **Observability** | Elastic APM, Serilog, OpenTelemetry, Sentry |
| **AI** | OpenAI (GPT, Whisper, embeddings), LLM agents, RAG, MCP servers, Claude Code |
| **Practices** | Clean Architecture, DDD, ADRs, idempotency, automated testing, code review, Scrum |

## 🧭 How I work

- **Decisions are written down.** Every important choice becomes an ADR, so the team and AI agents know the *why*.
- **Tests run against real infrastructure.** Integration tests use real PostgreSQL (Testcontainers) in CI, not only mocks.
- **Design for failure.** Idempotent operations, retries, queues and webhook replay are part of the design, not afterthoughts.
- **AI as a multiplier, not a replacement.** I use AI to go faster, and I always review its output.

---

<div align="center">

🗣️ Portuguese (native) · English (intermediate, improving every day)

</div>
