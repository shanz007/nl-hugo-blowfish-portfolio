---
title: "Projects: Personal Research"
date: 2025-09-26
type: page
draft: false
summary: "A collection of my recent research work in AI, HCI, and Software Development."
showHero: false
---

---

{{< alert icon=circle-info >}}
**Project:** Pagewise - Multilingual Semantic PDF Search  
**Context:** Personal open-source project  
**Timeline:** October 2026 – Ongoing  
**Type:** Web Application / Mutltilingual Semantic Searcher  
**Status:** Live demo  
**Live App:** [Pagewise](https://pagewise.cloud.run/)  
**Source Code:** [GitHub](https://github.com/shanz007/pagewise)
{{< /alert >}}

- Designed and developed a web app that assists users to find answers inside documents by returning the matching passage with its page number without hallucinations. Questions and documents can be in different languages (tested with Finnish and English).It also supports many popular lanaguages as well. Although all pf them have not been tested yet.
- Built a retrieval pipeline: PDF text extraction, chunking with LangChain, multilingual sentence embeddings (HuggingFace MiniLM) and vector similarity search in **PostgreSQL with pgvector**.
- Includes features-  a token-gated login modes for evaluators with access codes, per-user and daily upload limits, automatic deletion, and a feedback form.
- Performed automated tests against a real database, linting and formatting with Ruff, CI with GitHub Actions, and a Dockerised version deployed on GCP - **Google Cloud Run**.
- **Technologies:** `Python` · `Streamlit` · `PostgreSQL` · `pgvector` · `Supabase` · `HuggingFace Sentence Transformers` · `LangChain` · `Docker` · `Google Cloud Run` · `GitHub Actions` · `pytest` · `Ruff`
- **Keywords:** `Semantic Search` · `Information Retrieval` · `Multilingual NLP` · `Vector Databases` · `Embeddings` · `Document Search` · `Privacy by Design` · `Cloud Deployment`

👉 [View the project in detail →](/projects/personal/pagewise/)