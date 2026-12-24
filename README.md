<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" width="100%" alt="Anas Waleed Tahir, AI and backend engineer. With my MCP search tool, Claude passed 98.6% of benchmark trials, up from 87.5% without it.">
</picture>
</p>

**Open to full-time remote roles** in AI engineering and Python backend. Based in Lahore, Pakistan (UTC+5), with experience working asynchronously with US, UK and EU teams.

**[Email me](mailto:anaswaleedtahir@gmail.com)** · [LinkedIn](https://www.linkedin.com/in/anas-waleed-tahir-9a5b78214/) · [Clip Insights, live product](https://clipinsights.org) · [MCP server, live demo](https://github.com/anaswaleedtahir/supabase-docs-mcp#try-it)

## At a glance

| Result | Where |
| :-- | :-- |
| **1,500+ users** | on the multi-tenant EdTech SaaS I worked on, across 10+ organizations |
| **30–40% faster logins** | after I moved analytics logging out of the request path |
| **87.5% → 98.6%** | benchmark pass rate for Claude Sonnet once it could use my MCP server |
| **Regional finalist** | in the ICPC programming contest, 2025 |

## Selected work

### [Supabase Docs MCP Server](https://github.com/anaswaleedtahir/supabase-docs-mcp)

A public server that lets AI agents search the Supabase Edge Functions docs and cite what they find.

- **Tested, not assumed:** I ran 24 questions, 3 times each, with and without the tool, and tracked cost per question too ($0.011 without, $0.022 with).
- **Checked the judge:** the first LLM judge failed four correct answers. I found them by hand, then fixed the rubric and the judge model.
- **Honest results:** the repo also covers [what didn't work](https://github.com/anaswaleedtahir/supabase-docs-mcp/blob/main/docs/evals.md#what-didnt-work) and the benchmark's limits.

`TypeScript` `MCP` `Supabase Edge Functions` `pgvector` `GitHub Actions`

### [Clip Insights](https://github.com/Clip-Insights)

A Chrome extension and web app that turn YouTube videos into study notes, with AI summaries and a chatbot that answers from the transcript. **[Install it](https://chromewebstore.google.com/detail/ccgechmifoecebnimnccgahnoklklilj)** · [Visit the site](https://clipinsights.org)

- **My role:** it began as a five-person final-year project. I'm now the top contributor across its [backend](https://github.com/Clip-Insights/backend), [extension](https://github.com/Clip-Insights/chrome-extension), [web app](https://github.com/Clip-Insights/web-app) and [website](https://github.com/Clip-Insights/main-site).
- **How chat works:** it finds the most relevant transcript passages for each question, then streams an answer based on them.

`Python` `Django REST` `RAG` `CockroachDB` `React` `TypeScript` `AWS S3` `Cloud Run`

<details>
<summary><b>See how a question gets answered</b></summary>
<br>

```mermaid
flowchart LR
  ext["Chrome extension<br/>on YouTube"] -->|question| api["Django API"]
  api -->|"find closest passages"| db[("CockroachDB<br/>transcript vectors")]
  db -->|"top matches"| api
  api -->|"passages + recent chat"| llm["LLM provider<br/>(Gemini or Fireworks)"]
  llm -->|"tokens"| api
  api -->|"streamed answer"| ext
```

</details>

### [Kosmos](https://github.com/anaswaleedtahir/kosmos)

An e-commerce backend I built to learn microservices properly: four FastAPI services, each with its own database, communicating through events.

- **Security:** RS256 tokens that each service can verify on its own, refresh-token rotation and role-based access.
- **Reasoning included:** 11 [decision records](https://github.com/anaswaleedtahir/kosmos/tree/main/docs/adr) explain the trade-offs.

`FastAPI` `SQLAlchemy 2 async` `PostgreSQL` `Redis` `GCP Pub/Sub` `Next.js`

**Also worth a look:** [Strata](https://github.com/anaswaleedtahir/strata), a Django real-estate platform with real-time chat and security scans in CI · [Quranic Verse Scout](https://github.com/zubayr-ahmad/Quranic-Verse-Scout), a team project for finding verses by meaning

## Experience

**Software Automation Engineer, Joblogic** · Nov 2026 – Present<br>
UK field service management SaaS. I work on the automations and integrations team, with FastAPI, Vue.js and Azure.

**Full Stack AI Software Engineer, Devsinc** · Apr 2025 – Oct 2026<br>
Built AI and backend features for US and EU clients. On LifeHub Education, a multi-tenant EdTech SaaS, I:

- **Built permission-aware RAG** on Vertex AI, so answers only use data the user's role and organization can see.
- **Stopped production outages** caused by database connection storms, using PgBouncer pooling with Cloud Run.
- **Cut login API latency by 30–40%** by moving analytics logging to background Celery jobs.
- **Enforced tenant isolation in the ORM**, so a missed filter in a view can't leak another organization's data.

**Software Engineer Intern, Techtics.AI** · Feb 2025 – Apr 2025<br>
Built a tool that compared speech-to-text providers (Whisper, Gemini, AssemblyAI) on cost and accuracy, used to choose the production model.

## Skills

| Area | What I use |
| :-- | :-- |
| **AI** | RAG, embeddings, LLM evals, MCP, tool calling, Claude, Gemini, Vertex AI, LangChain |
| **Backend** | Python, FastAPI, Django, Django REST Framework, Celery, SQLAlchemy |
| **Data** | PostgreSQL, pgvector, Redis, CockroachDB, Elasticsearch |
| **Frontend** | TypeScript, React, Next.js, Tailwind CSS |
| **Cloud** | GCP (Cloud Run, Pub/Sub), AWS (S3, EC2), Azure Container Apps, Docker, GitHub Actions |

## Education and achievements

- **BS in Data Science**, University of the Punjab (PUCIT), 2021 – 2025
- **ICPC Regional Finalist**, 2025
- **13th of 130 teams**, PUCon competitive programming, 2023
- **Amal Academy Fellowship**, 2024
- **Mentor** to a university team building a webhook delivery service for their final-year project

---

**Hiring for an AI or backend role?** [Send me an email](mailto:anaswaleedtahir@gmail.com) or [message me on LinkedIn](https://www.linkedin.com/in/anas-waleed-tahir-9a5b78214/).
