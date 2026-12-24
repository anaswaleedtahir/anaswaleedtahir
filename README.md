<p><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg"><img src="./assets/header-light.svg" width="100%" alt="Anas Waleed Tahir, Full-Stack and AI Engineer. Open to full-time remote roles."></picture></p>

[**Email me**](mailto:anaswaleedtahir@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anas-waleed-tahir-9a5b78214/) · Lahore, Pakistan (UTC+5) · Experience with US, UK and EU teams

I'm a Python-first software engineer who builds across the stack, from APIs and database design to web interfaces, AI retrieval and workflow automation. I'm currently building automations and integrations at **Joblogic**.

## Professional experience

<p><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/career-dark.svg"><img src="./assets/career-light.svg" width="100%" alt="Timeline: Techtics.AI intern from February 2025, Devsinc from April 2025 to October 2026, Joblogic from November 2026 to now"></picture></p>

### Joblogic · Software Automation Engineer
*Nov 2026 – Present*

Working on automations and integrations for a UK-based field service management SaaS, using FastAPI, Vue.js and Azure.

### Devsinc · Software Engineer
*Apr 2025 – Oct 2026*

Built full-stack and AI features for US and EU clients, including LifeHub Education, a multi-tenant EdTech platform serving **1,500+ users across 10+ organizations**.

- **Full-stack delivery:** built authentication and role-based access control (RBAC) in Django, the login page in Next.js, and features across Django REST APIs and Next.js interfaces.
- **Permission-aware AI:** combined Vertex AI vector search with database queries to generate answers using only data the user's role and organization can access.
- **Performance:** reduced login API latency by **30–40%** by moving analytics logging to background Celery tasks.
- **Reliability:** resolved PostgreSQL connection spikes during Cloud Run scaling with PgBouncer and restored missing database constraints across five Django services.
- **Multi-tenancy:** enforced organization-level data isolation through automatic filtering in the Django ORM.

### Techtics.AI · Software Engineer Intern
*Feb 2025 – Apr 2025*

Built a Streamlit tool to compare transcription providers (Whisper, Gemini and AssemblyAI), including cost comparisons to inform model selection.

<p><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/crowd-dark.svg"><img src="./assets/crowd-light.svg" width="100%" alt="1,500+ people across 10+ organizations use the EdTech platform I helped build"></picture></p>

<p><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/logins-dark.svg"><img src="./assets/logins-light.svg" width="412" alt="Logins got 30 to 40% faster after I moved analytics logging out of the login request"></picture></p>

## Selected projects

### Clip Insights — AI-powered research and study tool

An AI-powered product built with a five-person team that turns YouTube videos into notes, summaries and a conversational research experience. I helped ship the Chrome extension and React web app, backed by Django REST APIs and LangChain-based retrieval over video transcripts.

**[Install Chrome extension](https://chromewebstore.google.com/detail/ccgechmifoecebnimnccgahnoklklilj)** · [Website](https://clipinsights.org) · [GitHub organization](https://github.com/Clip-Insights)

<p><a href="https://clipinsights.org"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/clip-dark.svg"><img src="./assets/clip-light.svg" width="100%" alt="Clip Insights: snap a video frame, add a note, ask the chatbot, then export it all as a PDF"></picture></a></p>

### Supabase Docs MCP Server — AI tooling and evaluation

Built a Model Context Protocol (MCP) server that lets AI agents search Edge Functions documentation and, locally, query signed-in users' sample deployment records. Uses TypeScript, Deno, PostgreSQL/pgvector and row-level security, with retrieval and access tests in CI.

<p><a href="https://github.com/anaswaleedtahir/supabase-docs-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/mcp-dark.svg"><img src="./assets/mcp-light.svg" width="100%" alt="The same question, answered wrongly by Claude alone and correctly by Claude with my MCP server"></picture></a></p>

**Evaluation:** Claude Sonnet passed **71/72 trials (98.6%) with the search tool**, compared with **63/72 (87.5%) without it**. The benchmark covered 24 questions, three trials per question; gains came from three questions, and average cost per question doubled ($0.011 → $0.022).

<p><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tally-dark.svg"><img src="./assets/tally-light.svg" width="100%" alt="Benchmark: 63 of 72 right without my server, 71 of 72 with it"></picture></p>

**[Try the hosted search demo](https://github.com/anaswaleedtahir/supabase-docs-mcp#try-it)** · [Evaluation methodology and limitations](https://github.com/anaswaleedtahir/supabase-docs-mcp/blob/main/docs/evals.md) · [Source code](https://github.com/anaswaleedtahir/supabase-docs-mcp)

### Kosmos — Event-driven commerce backend

A distributed-systems learning project with FastAPI services for identity, catalog, orders and notifications. Each service owns its database; GCP Pub/Sub handles asynchronous events, while synchronous HTTP is used where immediate results are required. Includes independent token verification using published signing keys and documented architecture decisions.

The diagram shows the intended storefront-to-services architecture; the repository currently describes its frontend apps as placeholders.

<p><a href="https://github.com/anaswaleedtahir/kosmos"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/kosmos-dark.svg"><img src="./assets/kosmos-light.svg" width="100%" alt="Kosmos intended architecture: a Next.js storefront, identity, catalog and order services, Pub/Sub and notifications"></picture></a></p>

**[Source code](https://github.com/anaswaleedtahir/kosmos)** · [Architecture decisions (ADRs)](https://github.com/anaswaleedtahir/kosmos/tree/main/docs/adr)

### Strata — Full-stack property marketplace

A Django property marketplace with listing/search workflows, reusable UI components and real-time buyer–owner messaging. Built using Django, PostgreSQL, HTMX, Alpine.js, Tailwind CSS, Django Channels and Redis.

<p><a href="https://github.com/anaswaleedtahir/strata"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/strata-dark.svg"><img src="./assets/strata-light.svg" width="100%" alt="Strata: search for a property, then chat live with the owner"></picture></a></p>

**[Source code](https://github.com/anaswaleedtahir/strata)** · [Architecture](https://github.com/anaswaleedtahir/strata/tree/main/docs/architecture)

## Technical expertise

<p><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/skills-dark.svg"><img src="./assets/skills-light.svg" width="100%" alt="Python, TypeScript, FastAPI, Django, React, Next.js, Postgres, Redis, Celery, Claude, Gemini, LangChain, MCP, Supabase, Google Cloud, Docker, GitHub Actions, Tailwind"></picture></p>

| Area | Technologies and practices |
| --- | --- |
| Backend | Python, Django REST Framework, FastAPI, SQLAlchemy |
| Frontend | TypeScript, JavaScript, React, Next.js, Vue.js, HTMX, Tailwind CSS |
| AI engineering | Vertex AI, LangChain, RAG, embeddings, vector search, MCP, LLM evaluations |
| Data & distributed systems | PostgreSQL, Redis, Celery, GCP Pub/Sub, PgBouncer |
| Cloud & delivery | Google Cloud, Cloud Run, Azure, AWS S3, Docker, GitHub Actions, pytest |

## Education, achievements & mentorship

- **BS in Data Science** — University of the Punjab (PUCIT), 2021–2025
- **ICPC Regional Finalist**, 2025
- **13th out of 130 teams** — PUCon programming contest, 2023
- **Amal Academy Fellowship**, 2024
- **University project mentor** — guiding students on a webhook delivery service with the transactional outbox pattern

<p><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/contest-dark.svg"><img src="./assets/contest-light.svg" width="412" alt="13th out of 130 teams at PUCon 2023, and ICPC regional finalist in 2025"></picture></p>

## Let's connect

I'm interested in full-stack and AI engineering roles, especially teams building reliable SaaS products, AI-powered features, developer tools or automation systems.

[**Email me**](mailto:anaswaleedtahir@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anas-waleed-tahir-9a5b78214/)
