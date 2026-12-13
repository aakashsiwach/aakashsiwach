<!-- ================= HERO ================= -->
<p align="center">
  <img src="assets/header.svg" alt="Aakash Siwach — Project Lead · SDE II · Python &amp; Platform AI Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://aakashsiwach.github.io/"><img src="https://img.shields.io/badge/Portfolio-aakashsiwach.github.io-0b1220?style=flat-square&logo=githubpages&logoColor=22d3ee&labelColor=111c33" alt="Portfolio" /></a>
  <a href="https://aakashsiwach.github.io/interview/"><img src="https://img.shields.io/badge/Interview%20Prep%20Hub-Live-0b1220?style=flat-square&logo=bookstack&logoColor=a78bfa&labelColor=111c33" alt="Interview Prep Hub" /></a>
  <a href="https://aakashsiwach.github.io/assets/Aakash_Siwach_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-0b1220?style=flat-square&logo=readdotcv&logoColor=34d399&labelColor=111c33" alt="Resume" /></a>
  <a href="https://www.linkedin.com/in/aakashsiwach/"><img src="https://img.shields.io/badge/LinkedIn-aakashsiwach-0b1220?style=flat-square&logo=linkedin&logoColor=0A66C2&labelColor=111c33" alt="LinkedIn" /></a>
  <a href="mailto:aakashsiwach19@gmail.com"><img src="https://img.shields.io/badge/Email-aakashsiwach19%40gmail.com-0b1220?style=flat-square&logo=gmail&logoColor=EA4335&labelColor=111c33" alt="Email" /></a>
</p>

Project Lead &amp; SDE II at **Innostax Software Labs** with 5+ years of experience building production **Python/FastAPI** and **Java/Spring Boot** platforms across regulated healthcare, PCI DSS fintech, and AI developer tooling. Currently leading a team of **9+ engineers &amp; QAs** while shipping evaluation-driven LLM systems, MCP servers, and multi-agent pipelines.

---

## What I'm Building &amp; Leading

<table>
<tr>
<td width="50%" valign="top">

**Tendable — Regulated HealthTech** `Leading`
<br/>
Cloud quality-inspection and auditing platform for health &amp; social care (`React Remix`, `Kotlin`, `Swift`, `Rails` + QA). Owning architecture reviews, prioritisation, deployments, and release cadence across 9+ engineers &amp; QAs.

</td>
<td width="50%" valign="top">

**QA Scanner v2 — AI Testing Agents** `Building`
<br/>
Autonomous Playwright agents that crawl applications to generate test cases and surface bugs, vulnerabilities, and SEO issues. Migrated from a Node.js monolith to **Python/FastAPI** microservices with parallel multi-model execution, an **MCP server**, evals, and **Langfuse**.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**dev-harness — Engineering Automation** `Co-built w/ CTO`
<br/>
Internal **Claude Code plugin** used across Innostax to review GitHub PRs against team coding standards and run Jira tickets end to end — analyse, plan, code, test, fix, verify acceptance criteria, and update tickets.

</td>
<td width="50%" valign="top">

**Bancstac — Global Payment Flows** `Previously`
<br/>
Led global card and 3DS payment orchestration (`VISA`, `Mastercard`, `Amex`, `UnionPay`, `JCB`, `PCI DSS`) on Java/Spring Boot microservices with RabbitMQ — cutting gateway latency by **~20%**.

</td>
</tr>
</table>

---

## Featured Engineering — [CodeAtlas](https://github.com/aakashsiwach/codeatlas-rag)

<table>
<tr>
<td width="58%" valign="top">

**Evaluation-driven RAG for Java &amp; Spring Boot codebases, with file-and-line citations.**

Ask *"What breaks if I change the `Owner` entity?"* or *"Which services call `/orders/{id}`?"* and get grounded answers citing exact files, methods, and docs — or an explicit *"I don't know"* when retrieval confidence falls below threshold.

- **Tree-sitter AST chunking** — classes, methods, Spring stereotypes, REST endpoints, Feign clients
- **Hybrid retrieval** — code-tokenized BM25 + **Qdrant** vectors fused via Reciprocal Rank Fusion (RRF)
- **Cross-encoder reranking** — sharpens top-k precision and drives confidence-based refusals
- **NetworkX code graph** — resolves caller/callee edges and change-impact blast radius
- **64-question eval harness** — held-out test split tracking `recall@k`, `MRR`, and faithfulness
- **Production workflow** — incremental indexing, GitHub webhook re-index, FastAPI + CLI, SQLite, Docker, pytest, React/TS UI

</td>
<td width="42%" valign="top">

**Held-out Retrieval Benchmark** (`PetClinic @ 500158f`, `k = 5`)

| Pipeline | `recall@5` | `MRR` |
|---|:---:|:---:|
| Naive chunks + vector | `0.704` | `0.627` |
| AST + hybrid + rerank + graph | **`0.812`** | **`0.702`** |

> **Change-impact queries:** `0.417` → **`0.850`** `recall@5`

<p>
  <img src="https://img.shields.io/badge/Python-0b1220?style=flat-square&logo=python&logoColor=3776AB&labelColor=111c33" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-0b1220?style=flat-square&logo=fastapi&logoColor=009688&labelColor=111c33" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Qdrant-0b1220?style=flat-square&logo=qdrant&logoColor=DC244C&labelColor=111c33" alt="Qdrant" />
  <img src="https://img.shields.io/badge/tree--sitter-0b1220?style=flat-square&labelColor=111c33" alt="tree-sitter" />
  <img src="https://img.shields.io/badge/React-0b1220?style=flat-square&logo=react&logoColor=61DAFB&labelColor=111c33" alt="React" />
  <img src="https://img.shields.io/badge/Claude%20%7C%20OpenAI%20%7C%20Bedrock-0b1220?style=flat-square&labelColor=111c33" alt="Claude OpenAI Bedrock" />
</p>

</td>
</tr>
</table>

<p align="center">
  <a href="https://github.com/aakashsiwach/codeatlas-rag"><img src="assets/codeatlas-card.svg" width="405" alt="codeatlas-rag repository card" /></a>
  &nbsp;
  <a href="https://github.com/aakashsiwach/aakashsiwach.github.io"><img src="assets/portfolio-card.svg" width="405" alt="aakashsiwach.github.io repository card" /></a>
</p>

---

## Platform &amp; Production AI Capabilities

| Capability | Architecture &amp; Tooling | Production Outcomes |
|---|---|---|
| **APIs &amp; Microservices** | Python / FastAPI (QA Scanner v2, CodeAtlas); Java / Spring Boot + RabbitMQ | Monolith-to-microservice migrations, async messaging, high-throughput payment gateways |
| **LLM Platform &amp; Agents** | Provider-agnostic layer (Claude, OpenAI, Bedrock), parallel multi-model execution, MCP servers, Claude Code plugins | Automated GitHub PR reviews, end-to-end Jira task execution, autonomous QA crawling |
| **Observability &amp; Evals** | Langfuse tracing &amp; monitoring; held-out eval harnesses (`recall@k`, `MRR`, faithfulness) | Measurable retrieval gains (`0.417 → 0.850` on change-impact), regression-checked prompts |
| **Retrieval &amp; Data** | Qdrant + BM25 hybrid search, cross-encoder rerankers, PostgreSQL, MySQL, MongoDB, Redis, Elasticsearch | Cited codebase Q&amp;A, incremental webhook re-indexing, low-latency caching |
| **Cloud, CI/CD &amp; Security** | Docker, AWS, Jenkins, GitHub Actions, 3DS / PCI DSS flows | ~20% lower payment gateway latency, confidence-based refusals, release governance |

---

## Open-Source Projects

| Project | Description | Domain |
|---|---|---|
| [**scaletest-mcp**](https://github.com/aakashsiwach/scaletest-mcp) | MCP-based load and reliability testing toolkit | `MCP` · `Reliability` |
| [**taintmap**](https://github.com/aakashsiwach/taintmap) | Security-oriented taint analysis and mapping tool | `AppSec` · `Static Analysis` |
| [**mergeworthy**](https://github.com/aakashsiwach/mergeworthy) | Git workflow and merge-readiness developer tooling | `DevTools` · `Git` |
| [**ai-document-analyzer**](https://github.com/aakashsiwach/ai-document-analyzer) | AI-powered document analysis application | `LLM` · `Document AI` |
| [**testcase-management**](https://github.com/aakashsiwach/testcase-management) | Full-stack test case management application | `QA` · `Full-Stack` |
| [**shubh-nimantran**](https://github.com/aakashsiwach/shubh-nimantran) | Animated digital invitation and wedding card platform | `Web` · `UI` |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Languages &amp; Backend** | ![Java](https://img.shields.io/badge/Java-0b1220?style=flat-square&logo=openjdk&logoColor=ED8B00) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-0b1220?style=flat-square&logo=springboot&logoColor=6DB33F) ![Python](https://img.shields.io/badge/Python-0b1220?style=flat-square&logo=python&logoColor=3776AB) ![FastAPI](https://img.shields.io/badge/FastAPI-0b1220?style=flat-square&logo=fastapi&logoColor=009688) ![TypeScript](https://img.shields.io/badge/TypeScript-0b1220?style=flat-square&logo=typescript&logoColor=3178C6) ![JavaScript](https://img.shields.io/badge/JavaScript-0b1220?style=flat-square&logo=javascript&logoColor=F7DF1E) ![Node.js](https://img.shields.io/badge/Node.js-0b1220?style=flat-square&logo=nodedotjs&logoColor=339933) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-0b1220?style=flat-square&logo=rabbitmq&logoColor=FF6600) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-0b1220?style=flat-square&logo=elasticsearch&logoColor=005571) |
| **AI, Agents &amp; QA** | ![RAG](https://img.shields.io/badge/RAG-0b1220?style=flat-square&logo=databricks&logoColor=22d3ee) ![AI Agents](https://img.shields.io/badge/AI_Agents-0b1220?style=flat-square&logo=probot&logoColor=a78bfa) ![MCP](https://img.shields.io/badge/MCP-0b1220?style=flat-square&logo=anthropic&logoColor=f472b6) ![Claude Code](https://img.shields.io/badge/Claude_Code_Plugins-0b1220?style=flat-square&logo=claude&logoColor=D97757) ![LLM Evals](https://img.shields.io/badge/LLM_Evals-0b1220?style=flat-square&logo=checkmarx&logoColor=34d399) ![Langfuse](https://img.shields.io/badge/Langfuse-0b1220?style=flat-square&logo=grafana&logoColor=fbbf24) ![Qdrant](https://img.shields.io/badge/Qdrant-0b1220?style=flat-square&logo=qdrant&logoColor=DC244C) ![Playwright](https://img.shields.io/badge/Playwright-0b1220?style=flat-square&logo=playwright&logoColor=2EAD33) ![Cypress](https://img.shields.io/badge/Cypress-0b1220?style=flat-square&logo=cypress&logoColor=ffffff) ![Selenium](https://img.shields.io/badge/Selenium-0b1220?style=flat-square&logo=selenium&logoColor=43B02A) |
| **Frontend** | ![React](https://img.shields.io/badge/React-0b1220?style=flat-square&logo=react&logoColor=61DAFB) ![Remix](https://img.shields.io/badge/Remix-0b1220?style=flat-square&logo=remix&logoColor=ffffff) ![Next.js](https://img.shields.io/badge/Next.js-0b1220?style=flat-square&logo=nextdotjs&logoColor=ffffff) ![Angular](https://img.shields.io/badge/Angular-0b1220?style=flat-square&logo=angular&logoColor=DD0031) ![Vue](https://img.shields.io/badge/Vue.js-0b1220?style=flat-square&logo=vuedotjs&logoColor=4FC08D) ![HTML5](https://img.shields.io/badge/HTML5-0b1220?style=flat-square&logo=html5&logoColor=E34F26) ![CSS3](https://img.shields.io/badge/CSS3-0b1220?style=flat-square&logo=css3&logoColor=1572B6) |
| **Data, Cloud &amp; DevOps** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0b1220?style=flat-square&logo=postgresql&logoColor=4169E1) ![MySQL](https://img.shields.io/badge/MySQL-0b1220?style=flat-square&logo=mysql&logoColor=4479A1) ![MongoDB](https://img.shields.io/badge/MongoDB-0b1220?style=flat-square&logo=mongodb&logoColor=47A248) ![Redis](https://img.shields.io/badge/Redis-0b1220?style=flat-square&logo=redis&logoColor=DC382D) ![AWS](https://img.shields.io/badge/AWS-0b1220?style=flat-square&logo=amazonwebservices&logoColor=FF9900) ![Docker](https://img.shields.io/badge/Docker-0b1220?style=flat-square&logo=docker&logoColor=2496ED) ![Jenkins](https://img.shields.io/badge/Jenkins-0b1220?style=flat-square&logo=jenkins&logoColor=D24939) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0b1220?style=flat-square&logo=githubactions&logoColor=2088FF) ![Git](https://img.shields.io/badge/Git-0b1220?style=flat-square&logo=git&logoColor=F05032) |

<p align="center"><sub>Currently going deeper on <b>Kubernetes</b>, <b>Terraform</b>, <b>vLLM</b> model serving, <b>LangGraph</b>, and multi-agent orchestration.</sub></p>

---

## Experience

| | Role | Company | Period |
|:---:|---|---|---|
| 🟢 | **SDE II / Project Lead** | Innostax Software Labs | Jun 2025 – Present |
| ⚪ | Software Development Engineer I | Innostax Software Labs | Nov 2022 – Jun 2025 |
| ⚪ | Associate Software Engineer | Innostax Software Labs | May 2022 – Nov 2022 |
| ⚪ | Software Developer | Paramarsh Informatics | Jan 2022 – May 2022 |
| ⚪ | Software Trainee | Paramarsh Informatics | Jun 2021 – Dec 2021 |

<details>
<summary><b>Selected impact, recognition, certifications &amp; education</b></summary>
<br/>

- **Bancstac:** ~20% lower payment-gateway latency; 20% faster transactions at 18% lower cost for a Sri Lankan banking client
- **SafariNow:** ~32% less system complexity and ~78% gain in customer satisfaction
- **TravelStart:** ~30–40% faster performance with Hibernate second-level caching
- **Innostax Website:** ~40% faster page load after removing ~187 KiB unused CSS and ~87 KiB unused JS
- **Web &amp; Writing:** Built and maintain [neweraworldschool.in](https://neweraworldschool.in/) (admissions enquiry, campus-visit booking, gallery, blog, WhatsApp) · Technical articles on the [Innostax blog](https://innostax.com/author/aakash)
- **Awards:** Client Hero of the Year (2023–24) · Star of the Month (Apr 2023) · Fast Star Champion (Dec 2022)
- **Certifications:** IBM Applied Data Science with Python – Level 2 · IBM Data Visualization with Python
- **Education:** MCA — Dewan Institute of Management Studies, Meerut (AKTU), CGPA 8.5, Honours · BCA — CCS University, Meerut, 70%, 2nd rank in college

</details>

---

## Activity &amp; Connect

<p align="center">
  <img src="https://streak-stats.demolab.com?user=aakashsiwach&theme=tokyonight&background=0b1220&border=1e293b&ring=22d3ee&fire=a78bfa&currStreakLabel=22d3ee&sideLabels=cbd5e1&dates=94a3b8&hide_current_streak=true&hide_longest_streak=true&card_width=200" alt="GitHub streak" />
</p>

<p align="center">
  <a href="https://aakashsiwach.github.io/"><img src="https://img.shields.io/badge/Visit%20Portfolio-22d3ee?style=for-the-badge&logo=githubpages&logoColor=0b1220" alt="Portfolio" /></a>
  <a href="https://aakashsiwach.github.io/interview/"><img src="https://img.shields.io/badge/Interview%20Prep%20Hub-a78bfa?style=for-the-badge&logo=bookstack&logoColor=0b1220" alt="Interview Prep Hub" /></a>
  <a href="https://www.linkedin.com/in/aakashsiwach/"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

<img src="assets/footer.svg" alt="Building today. Improving tomorrow. Contributing along the way." width="100%" />
