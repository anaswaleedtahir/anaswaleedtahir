<p><a href="https://anaswaleedtahir.com"><img src="./assets/header.svg" width="100%" alt="Anas Waleed Tahir, AI Backend Engineer. Open to full-time remote roles."></a></p>

[**anaswaleedtahir.com**](https://anaswaleedtahir.com) · [Email me](mailto:anaswaleedtahir@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anas-waleed-tahir-9a5b78214/) · Lahore, Pakistan (UTC+5) · Experience with US, UK and EU teams

I'm an AI backend engineer. I build Python APIs, retrieval and agent tools, and I measure whether the AI part actually helps. I currently work on automations and integrations at **Joblogic**.

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/title-experience-dark.svg"><img src="./assets/title-experience-light.svg" alt="Professional experience"></picture></h2>

<p><img src="./assets/career.svg" width="100%" alt="Timeline: Techtics.AI intern from February 2025, Devsinc from April 2025 to October 2026, Joblogic from November 2026 to now"></p>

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

<p><img src="./assets/crowd.svg" width="100%" alt="1,500+ people across 10+ organizations use the EdTech platform I helped build"></p>

<p><img src="./assets/logins.svg" width="412" alt="Logins got 30 to 40% faster after I moved analytics logging out of the login request"></p>

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/title-projects-dark.svg"><img src="./assets/title-projects-light.svg" alt="Selected projects"></picture></h2>

### Supabase Docs MCP Server — AI tooling and evaluation

Built a Model Context Protocol (MCP) server that lets AI agents search Edge Functions documentation and, locally, query signed-in users' sample deployment records. Uses TypeScript, Deno, PostgreSQL/pgvector and row-level security, with retrieval and access tests in CI.

<p><a href="https://github.com/anaswaleedtahir/supabase-docs-mcp"><img src="./assets/mcp.svg" width="100%" alt="The same question, answered wrongly by Claude alone and correctly by Claude with my MCP server"></a></p>

**Evaluation:** Claude Sonnet passed **71/72 trials (98.6%) with the search tool**, compared with **63/72 (87.5%) without it**. The benchmark covered 24 questions, three trials per question; gains came from three questions, and average cost per question doubled ($0.011 → $0.022). I measured this before adding keyword matching to the search and haven't rerun it since.

<p><img src="./assets/tally.svg" width="100%" alt="Benchmark: 63 of 72 right without my server, 71 of 72 with it"></p>

**[Read how I tested it](https://anaswaleedtahir.com/writing/does-my-search-tool-help)** · [Try the hosted search demo](https://github.com/anaswaleedtahir/supabase-docs-mcp#try-it) · [Evaluation methodology and limitations](https://github.com/anaswaleedtahir/supabase-docs-mcp/blob/main/docs/evals.md) · [Source code](https://github.com/anaswaleedtahir/supabase-docs-mcp)

### Clip Insights — AI-powered research and study tool

An AI-powered product built with a five-person team that turns YouTube videos into notes, summaries and a conversational research experience. I built the chatbot, which answers questions from video transcripts using LangChain-based retrieval, and helped ship the Django REST API, Chrome extension and React web app.

**[Install Chrome extension](https://chromewebstore.google.com/detail/ccgechmifoecebnimnccgahnoklklilj)** · [Website](https://clipinsights.org) · [Backend code](https://github.com/Clip-Insights/backend) · [All repositories](https://github.com/Clip-Insights)

<p><a href="https://clipinsights.org"><img src="./assets/clip.svg" width="100%" alt="Clip Insights: snap a video frame, add a note, ask the chatbot, then export it all as a PDF"></a></p>

### Kosmos — Event-driven commerce backend

A learning project: an online shop split into small services, each with its own database. The identity and catalog services (FastAPI) and a Next.js storefront are built. Orders and notifications are planned, and checkout is mocked until then.

Each service checks login tokens on its own using published signing keys, and the catalog publishes events to GCP Pub/Sub. The main design decisions are written up. The diagram shows the full planned design.

<p><a href="https://github.com/anaswaleedtahir/kosmos"><img src="./assets/kosmos.svg" width="100%" alt="Kosmos intended architecture: a Next.js storefront, identity, catalog and order services, Pub/Sub and notifications"></a></p>

**[Source code](https://github.com/anaswaleedtahir/kosmos)** · [Architecture decisions (ADRs)](https://github.com/anaswaleedtahir/kosmos/tree/main/docs/adr)

### Strata — Full-stack property marketplace

A Django property marketplace with listing/search workflows, reusable UI components and real-time buyer–owner messaging. Built using Django, PostgreSQL, HTMX, Alpine.js, Tailwind CSS, Django Channels and Redis.

<p><a href="https://github.com/anaswaleedtahir/strata"><img src="./assets/strata.svg" width="100%" alt="Strata: search for a property, then chat live with the owner"></a></p>

**[Source code](https://github.com/anaswaleedtahir/strata)** · [Architecture](https://github.com/anaswaleedtahir/strata/tree/main/docs/architecture)

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/title-expertise-dark.svg"><img src="./assets/title-expertise-light.svg" alt="Technical expertise"></picture></h2>

<p><img src="./assets/skills.svg" width="100%" alt="Python, TypeScript, FastAPI, Django, React, Next.js, Postgres, Redis, Celery, Claude, Gemini, LangChain, MCP, Supabase, Google Cloud, Docker, GitHub Actions, Tailwind"></p>

| Area | Technologies and practices |
| --- | --- |
| Backend | Python, Django REST Framework, FastAPI, SQLAlchemy |
| Frontend | TypeScript, JavaScript, React, Next.js, Vue.js, HTMX, Tailwind CSS |
| AI engineering | Vertex AI, LangChain, RAG, embeddings, vector search, MCP, LLM evaluations |
| Data & distributed systems | PostgreSQL, Redis, Celery, GCP Pub/Sub, PgBouncer |
| Cloud & delivery | Google Cloud, Cloud Run, Azure, AWS S3, Docker, GitHub Actions, pytest |

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/title-education-dark.svg"><img src="./assets/title-education-light.svg" alt="Education, achievements &amp; mentorship"></picture></h2>

- **BS in Data Science** — University of the Punjab (PUCIT), 2021–2025
- **ICPC Regional Finalist**, 2025
- **13th out of 130 teams** — PUCon programming contest, 2023
- **Amal Academy Fellowship**, 2024
- **University project mentor** — guiding students on a webhook delivery service with the transactional outbox pattern

<p><img src="./assets/contest.svg" width="412" alt="13th out of 130 teams at PUCon 2023, and ICPC regional finalist in 2025"></p>

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/title-connect-dark.svg"><img src="./assets/title-connect-light.svg" alt="Let's connect"></picture></h2>

I'm interested in remote AI backend roles, especially on teams building AI features, developer tools or automation.

[**Email me**](mailto:anaswaleedtahir@gmail.com) · [Website](https://anaswaleedtahir.com) · [LinkedIn](https://www.linkedin.com/in/anas-waleed-tahir-9a5b78214/)
