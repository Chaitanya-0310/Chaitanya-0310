<p align="center">
  <img src="./assets/banner-desktop.svg" width="100%" alt="Chaitanya Panchal — Win95 retro desktop with animated boot screen, CRT terminal, and TODO notepad">
</p>

<p align="center">
  <a href="mailto:panchalchait03@gmail.com"><img src="./assets/icon-email.svg" height="42" alt="Email"></a>
  &nbsp;
  <a href="https://linkedin.com/in/chaitanyap310"><img src="./assets/icon-linkedin.svg" height="42" alt="LinkedIn"></a>
  &nbsp;
  <a href="https://chaitanya-0310.github.io/"><img src="./assets/icon-blog.svg" height="42" alt="Blog"></a>
  &nbsp;
  <a href="https://github.com/Chaitanya-0310?tab=repositories"><img src="./assets/icon-repos.svg" height="42" alt="Repos"></a>
</p>

I'm an AI engineer who started as a data engineer, and it shows in how I build: retrieval is a data problem, agents need typed contracts, and nothing ships without an eval that can fail.

<p align="center">
  <img src="./assets/stats-rpg.svg" width="100%" alt="System Properties — Player Stats and Skill Tree">
</p>

<p align="center">
  <img src="./assets/divider-pacman.svg" width="100%" alt="Animated Pac-Man and ghost divider">
</p>

## ▓▓ WHAT I LIKE TO DO ▓▓

<details open>
<summary><b>🕹️ Breaking RAG systems & writing evals</b></summary>
<br>
Building retrieval pipelines, hybrid search + rerankers, and RAGAS eval suites that catch my own mistakes before users do. Watching <code>recall@5</code> and <code>MRR</code> climb is my favorite co-op high score.
</details>

<details>
<summary><b>🤖 Agents with seatbelts</b></summary>
<br>
Designing LangGraph state machines, MCP tool layers, and human-in-the-loop approval gates. Typed contracts, independent verifiers, and systems that abstain rather than guess.
</details>

<details>
<summary><b>🗄️ Data pipelines & clean models</b></summary>
<br>
Medallion lakehouses, dbt models, Kimball schemas, and idempotent SCD2 pipelines. Simplifying over-engineered data models until they actually make sense.
</details>

<details>
<summary><b>⚙️ Industrial machine tools</b></summary>
<br>
Running a B2B industrial machine-tool retail business (lathes, drilling, and milling machines). CNCs and GPUs are both just machines that execute instructions.
</details>

<details>
<summary><b>✍️ Technical writing & product archaeology</b></summary>
<br>
Writing deep-dive technical posts at <a href="https://chaitanya-0310.github.io/">chaitanya-0310.github.io</a> and spending way too long comparing tech tools, hardware, and architectures before picking one.
</details>

<p align="center">
  <img src="./assets/divider-pacman.svg" width="100%" alt="Animated Pac-Man and ghost divider">
</p>

## ▓▓ SELECTED WORK ▓▓

<table>
<tr>
<td width="50%" align="center">
  <a href="https://github.com/Chaitanya-0310/PROOF">
    <img src="./assets/card-proof.svg" width="100%" alt="PROOF — Agentic operations copilot for manufacturing">
  </a>
</td>
<td width="50%" align="center">
  <a href="https://github.com/Chaitanya-0310/TrustForge">
    <img src="./assets/card-trustforge.svg" width="100%" alt="TrustForge — Evidence-bound security questionnaires">
  </a>
</td>
</tr>
<tr>
<td width="50%" align="center">
  <a href="https://github.com/Chaitanya-0310/Multi_Model_AI_Agent">
    <img src="./assets/card-marketing.svg" width="100%" alt="Multi-Agent Marketing Orchestrator">
  </a>
</td>
<td width="50%" align="center">
  <a href="https://github.com/Chaitanya-0310/Yukon_Data_Analytics">
    <img src="./assets/card-yukon.svg" width="100%" alt="Yukon Population Health Analytics">
  </a>
</td>
</tr>
<tr>
<td width="50%" align="center">
  <a href="https://github.com/Chaitanya-0310/AWS-Data-Architecture">
    <img src="./assets/card-aws.svg" width="100%" alt="AWS Data Engineering Platform">
  </a>
</td>
<td width="50%" align="center">
  <a href="https://github.com/Chaitanya-0310/retail-demand-forecasting">
    <img src="./assets/card-retail.svg" width="100%" alt="Retail Demand Forecasting">
  </a>
</td>
</tr>
</table>

<details>
<summary><b>▓ INSERT COIN — BONUS STAGE ▓</b> (early-stage builds)</summary>
<br>

| Cartridge | Contents |
| --- | --- |
| [FinSentry](https://github.com/Chaitanya-0310/FinSentry) | Synthetic-data AML MVP: replayed transactions, quarantine, explainable rules. `Kafka · PostgreSQL · NetworkX` |
| [AtlasIQ](https://github.com/Chaitanya-0310/AtlasIQ) | Evidence-grounded document intelligence for Canadian public-health reports. `FastAPI · MinIO · n8n` |
| [StockRAG](https://github.com/Chaitanya-0310/StockRAG-AI-Assistant) | RAG financial assistant with LSTM / Prophet / XGBoost forecasts. `pgvector · FastAPI` |
| [taskmaster-api](https://github.com/Chaitanya-0310/taskmaster-api) | FastAPI service shipped with Docker, Kubernetes manifests, and GitHub Actions CI. |

</details>

## ▓▓ HOW I BUILD A RAG SYSTEM ▓▓

```mermaid
flowchart LR
    Q([PLAYER 1<br/>QUESTION]) --> G1{{GUARD TOWER<br/>PII · Llama Guard · injection}}
    G1 --> H[HYBRID SPELL<br/>dense + BM25]
    H --> R[RERANK<br/>cross-encoder]
    R --> P[EXPAND<br/>parent sections]
    P --> L[LLM<br/>typed output schema]
    L --> C{CITATIONS<br/>VERIFIED?}
    C -- yes --> A([VICTORY<br/>answer + sources])
    C -- no --> L
    E[(EVAL SET<br/>RAGAS)] -. gates every change .-> H
    E -.-> L
    classDef accent stroke:#E8622C,stroke-width:2px;
    class G1,C accent
```

## ▓▓ INVENTORY ▓▓

<p align="center">
  <img src="./assets/inventory-grid.svg" width="100%" alt="30-slot tool inventory grid">
</p>

## ▓▓ RECENT BLOG POSTS ▓▓

<!-- BLOG-POST-LIST:START -->
- Visit [chaitanya-0310.github.io](https://chaitanya-0310.github.io/) for the latest posts (auto-populated once `.github/workflows/blog-feed.yml` runs).
<!-- BLOG-POST-LIST:END -->

## ▓▓ SYSTEM PROPERTIES ▓▓

```text
┌─[ EDUCATION & CERTIFICATIONS ]────────────────────────────────────────────────┐
│ ▸ M.A.C., Applied Computing ............. University of Windsor · 2025        │
│ ▸ B.Tech, Computer Science & Eng ........ CHARUSAT · 2023                     │
├───────────────────────────────────────────────────────────────────────────────┤
│ ▸ CERTS: dbt Fundamentals · Databricks Lakehouse & GenAI Fundamentals         │
│          Snowflake Hands-on Essentials · Apache Airflow Fundamentals          │
│          Microsoft Fabric End-to-End Analytics                                │
└───────────────────────────────────────────────────────────────────────────────┘
```

<details>
<summary><b>🎮 ↑ ↑ ↓ ↓ ← → ← → B A</b></summary>
<br>
<code>CHEAT CODE ACTIVATED: +30 LIVES · UNLIMITED EVAL RUNS · ZERO HALLUCINATIONS</code>
<br><br>
Thanks for scrolling all the way down. If you're building RAG systems, agents, or data platforms, feel free to reach out.
</details>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chaitanya-0310/Chaitanya-0310/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/Chaitanya-0310/Chaitanya-0310/output/github-contribution-grid-snake.svg" width="100%" alt="Contribution graph being eaten by a snake">
</picture>

<p align="center">
  <a href="https://chaitanya-0310.github.io/">
    <img src="./assets/footer-win95.svg" width="100%" alt="Press Start to continue — chaitanya-0310.github.io — 1UP">
  </a>
</p>
