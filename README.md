# Hi, I'm Gil 👋

**Senior Data Engineer** — Python · SQL · ETL & data pipelines · ML · local-LLM apps. Based in the Philippines.

I build data and AI systems end to end: **ingestion → storage → ML/LLM → API → UI**. Below are a few personal projects. The code is in private repos — happy to share access on request (email below).

---

## Featured Projects

### 🧾 Document Intelligence Pipeline &nbsp;·&nbsp; `docintel`
Ingests business documents (invoices), extracts structured data with OCR + a local LLM, stores it in Postgres + pgvector, and serves dashboards plus natural-language search (RAG).

- **Stack:** Python · FastAPI · Airflow · Postgres/pgvector · Ollama (llama3.1) · Next.js
- **Highlights:** 6-task Airflow DAG (ingest → OCR → extract → validate → promote → embed) · Pydantic-validated LLM extraction with a field-level accuracy eval harness · RAG search with source citations
- _Private — access on request_

### 🚗 PH Used Car Price Estimator &nbsp;·&nbsp; `ph-used-car-estimator`
Estimates a fair market price for Philippine used cars and **explains every prediction** with SHAP.

- **Stack:** Python · LightGBM · SHAP · scikit-learn · FastAPI · React · SQLite
- **Highlights:** one pooled LightGBM model with `make` as a categorical feature — chosen after per-make models overfit small makes to negative R² · unbiased out-of-fold per-make metrics · SHAP waterfall explanations · 11 makes / 31 models scraped and cleaned
- _Private — access on request_

### 📰 AI News Aggregator &nbsp;·&nbsp; `ai-news-aggregator`
Aggregates AI news from 7 sources and summarizes each article with a local LLM — no cloud, no API cost.

- **Stack:** Python · FastAPI · SQLAlchemy (async) · React · Ollama · SQLite
- **Highlights:** 7 async fetchers (Hacker News, ArXiv, curated RSS, …) · non-blocking background summarization queue · auto-refresh backend + polling UI
- _Private — access on request_

### 🧠 Obsidian Second-Brain Template &nbsp;·&nbsp; `obsidian-second-brain-template`
A reusable Obsidian vault scaffold for running an **AI-in-the-loop "second brain"** — capture raw notes, then synthesize them into a linked wiki with Claude Code / Cursor.

- **Stack:** Obsidian · Markdown · Claude Code / Cursor skills
- **Highlights:** folder scaffold + ~50 note templates + Bases views + an AI operating-rules `CLAUDE.md` + a `raw-to-wiki` synthesis skill
- _Private — access on request_ &nbsp;<!-- If you make this repo public, swap this line for a direct link — it's a clean standalone template. -->

---

## Toolbox

**Data & pipelines:** Python · SQL · Hadoop/Hive/Impala · ETL · Apache Oozie/Airflow · AWS (S3, EC2)
**ML & AI:** scikit-learn · LightGBM · SHAP · RAG · local LLMs (Ollama) · pgvector
**Backend & web:** FastAPI · SQLAlchemy · Postgres/SQLite · React · Next.js · Docker

## Get in touch

📫 **gjquimbo06@gmail.com**
