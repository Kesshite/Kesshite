<div align="center">

# Olá, eu sou o Marcio 👋

**Arquiteto de Software · Engenheiro .NET Sênior · Engenharia com IA**

14 anos construindo sistemas em produção com C#/.NET · Cidadão luxemburguês (UE) 🇪🇺

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Marcio%20Heiderscheidt-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/marcio-eduardo-heiderscheidt-24760aa2)
[![Eightfall](https://img.shields.io/badge/Projeto%20no%20ar-eightfall.com-6E40C9)](https://eightfall.com)

[🇬🇧 English](../README.md) · 🇧🇷 Português

</div>

---

## Sobre mim

Projeto e entrego software de ponta a ponta: arquitetura, código, testes, CI/CD e suporte em produção. Meu núcleo é **C#/.NET** (hoje .NET 10) com **PostgreSQL**, e construo os frontends web em cima disso com **React/TypeScript**.

A maior parte do meu trabalho recente é em **pagamentos**, **SaaS multi-tenant** e **produtos com IA**. Registro as decisões de arquitetura em ADRs, uso Clean Architecture e mantenho testes automatizados como rede de segurança. Também uso IA (Claude Code, OpenAI, MCP) todo dia para entregar mais rápido sem perder qualidade. Sou autodidata e fui Scrum Master por mais de dois anos.

## 🏗️ O que construo no trabalho

Na **Bludata Software** (Analista de Sistemas e Arquiteto de Software, de 2018 até hoje):

- **Plataforma de pagamentos:** intermediadora de pagamentos multi-tenant em .NET 10, PostgreSQL e React 19. Ela cobre Pix, boleto, assinatura recorrente no cartão, split, webhooks, RBAC, log de auditoria e criptografia de campos, com mais de 460 testes automatizados. Está em produção com Docker e Kubernetes.
- **Integrações bancárias:** cobrança por boleto e Pix com grandes bancos brasileiros via mTLS/OAuth.
- **SaaS com chatbot de IA:** plataforma multi-tenant com chatbot de WhatsApp usando OpenAI (transcrição de áudio, ferramentas MCP, controle de custo por cliente), workers em filas no PostgreSQL e webhooks com store-and-forward.
- **Agentes de IA para engenharia:** serviços com LLM, embeddings e busca vetorial que encontram chamados parecidos, sugerem respostas e revisam pull requests automaticamente.
- **Verificação de identidade:** prova de vida facial com AWS Rekognition, integrada a serviços governamentais de identidade.
- **Modernização:** conduzi a migração de um ERP (monólito modular) para .NET 10 e levei os padrões de engenharia da empresa para documentação versionada e legível por IA.

## 🚀 Projetos em destaque

| Projeto | O que é | Stack |
|---|---|---|
| **[Eightfall](https://eightfall.com)** · *no ar* | RPG web que projetei e lancei sozinho, com pagamentos reais por dois provedores. 53 ADRs, ~3.100 testes de backend no CI, mais de 2.000 commits em 5 meses. | .NET 10 · PostgreSQL · React 19 · SignalR · Stripe · Mercado Pago · Docker |
| **Vale Mais** · *piloto* | Clube de descontos por assinatura para o comércio local, com carteirinha em QR Code e cobrança recorrente (Pix Automático, cartão). Mais de 700 testes de backend. | .NET 10 · PostgreSQL · React 19 · Asaas · Testcontainers |
| **Sidereon** · *em desenvolvimento* | Jogo de estratégia PvP com uma galáxia persistente, movido por um worker de relógio do jogo em segundo plano. | .NET 10 · PostgreSQL · React · Firebase |

## 🤝 Open source

**[MemPalace/mempalace](https://github.com/MemPalace/mempalace)** (59k+ ⭐), um sistema de memória para IA criado por Milla Jovovich e Ben Sigman.

Fiz uma auditoria de segurança da v3.2.0 e reportei 8 vulnerabilidades que ainda não eram conhecidas, entre elas shell injection, path traversal e vazamento de dados ([issue #809](https://github.com/MemPalace/mempalace/issues/809)). Depois enviei as correções com testes, e **4 pull requests foram aceitos**:

- ✅ [#812](https://github.com/MemPalace/mempalace/pull/812): proteção dos hooks contra shell injection, path traversal e injeção aritmética
- ✅ [#811](https://github.com/MemPalace/mempalace/pull/811): `entity_registry.research()` passa a ser local por padrão
- ✅ [#814](https://github.com/MemPalace/mempalace/pull/814): permissões de arquivo restritas para dados sensíveis
- ✅ [#815](https://github.com/MemPalace/mempalace/pull/815): cabeçalho de procedência e IDs de participante nas importações do Slack
- ⏳ [#817](https://github.com/MemPalace/mempalace/pull/817): normalização do caminho do palace e validação de datas do grafo de conhecimento

## 🧰 Tecnologias

| Área | Tecnologias |
|---|---|
| **Backend** | C#, .NET 10/8, ASP.NET Core Web API, EF Core, Dapper, SignalR, Quartz, workers em segundo plano |
| **Frontend** | TypeScript, React 19, Next.js, Vite, Tailwind, TanStack Query |
| **Dados e mensageria** | PostgreSQL, SQL Server, Redis, RabbitMQ, Qdrant / pgvector |
| **Nuvem e DevOps** | Docker, Kubernetes, GitHub Actions, Azure, AWS |
| **Observabilidade** | Elastic APM, Serilog, OpenTelemetry, Sentry |
| **IA** | OpenAI (GPT, Whisper, embeddings), agentes com LLM, RAG, servidores MCP, Claude Code |
| **Práticas** | Clean Architecture, DDD, ADRs, idempotência, testes automatizados, code review, Scrum |

## 🧭 Como eu trabalho

- **Decisões ficam registradas.** Toda escolha importante vira um ADR, para o time e os agentes de IA saberem o *porquê*.
- **Testes rodam contra infraestrutura real.** Os testes de integração usam PostgreSQL de verdade (Testcontainers) no CI, não só mocks.
- **Projetar para a falha.** Idempotência, retentativas, filas e reenvio de webhooks fazem parte do desenho desde o início.
- **IA multiplica, não substitui.** Uso IA para ir mais rápido e sempre reviso o que ela produz.

---

<div align="center">

🗣️ Português (nativo) · Inglês (intermediário, melhorando todos os dias)

</div>
