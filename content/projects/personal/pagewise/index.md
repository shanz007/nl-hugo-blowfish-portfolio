---
title: "Pagewise – Multilingual Semantic Searcher"
date: 2026-12-29
tags: ["Semantic Search", "Information Retrieval", "Embeddings", "pgvector", "Streamlit", "Python", "Docker", "Google Cloud Run", "Multilingual NLP"]
categories: ["Software Development", "Information Retrieval"]
draft: false
showDate: true
showDateUpdated: false
showHeadingAnchors: true
showPagination: true
showReadingTime: true
showHero: false
showTableOfContents: true
showTaxonomies: true
showWordCount: false
showSummary: false
sharingLinks: false
showEdit: false
showViews: false
showLikes: false
layoutBackgroundHeaderSpace: false
showRelatedContent: false
---

## Project Overview

{{< alert icon=circle-info >}}
**Context:** Personal open-source project  
**Timeline:** December 2026 – Ongoing  
**Type:** Web Application / Semantic Search  
**Status:** Live demo  
**Live App:** [Pagewise](https://pagewise.cloud.run/)  
**Source Code:** [GitHub](https://github.com/shanz007/pagewise)
{{< /alert >}}

**Pagewise** finds answers inside documents by **meaning rather than exact keywords**. You may ask a question in plain language, and it returns the matching passages with their page numbers and the matched words highlighted. Questions and documents can be in different languages (tested with Finnish and English).

<img src="pagewise-1.png" alt="Pagewise-main" style="width: 55%; max-width: 600px; display: block; margin: 1.5rem auto;" /> 

The app has two modes. A sample library works without sign-up. Evaluators can also request an access code to upload one PDF of their own, which is deleted automatically after 7 days.
![image](pagewise-2.png)
![image](pagewise-3.png)

---
## Key Features

- **Search by meaning** – Ask a question in plain language and get the best-matching passages, even when the document uses different words.

- **Multilingual with exact page numbers** – Questions and documents can be in different languages (tested with Finnish and English). Every result shows the source file and page, with matched words highlighted.

- **Private upload mode** – Evaluators request an access code and upload one PDF of their own. Codes are stored only as hashes, and uploads are checked for type, size and active content.

- **Fair-use and privacy controls** – Per-user and daily upload limits that are editable in the database, one document at a time, and automatic deletion after 7 days.

- **Production-ready engineering** – Dockerised on Google Cloud Run, with automated tests and CI (pytest, Ruff, GitHub Actions). MIT-licensed.


---

## System Architecture

- **Frontend:** Streamlit web app
- **Indexing:** PDF text extraction → chunking (LangChain) → multilingual sentence embeddings (HuggingFace MiniLM)
- **Storage and search:** PostgreSQL with pgvector (Supabase), cosine-similarity search
- **Access control:** hashed access codes, input validation, per-user and daily upload limits, one document at a time
- **Deployment:** Docker image on Google Cloud Run, with CI (pytest, Ruff, GitHub Actions)

---

## Technologies Used

`Python` · `Streamlit` · `PostgreSQL` · `pgvector` · `Supabase` · `HuggingFace Sentence Transformers` · `LangChain` · `Docker` · `Google Cloud Run` · `GitHub Actions` · `pytest` · `Ruff`

---

## Keywords

`Semantic Search` · `Information Retrieval` · `Multilingual NLP` · `Vector Databases` · `Embeddings` · `Document Search` · `Privacy by Design` · `Cloud Deployment`

---

## Conclusion

Pagewise shows how a small, free-tier stack can deliver multilingual semantic search with privacy-minded handling of uploads. Next steps are hybrid keyword and semantic ranking and optional answers with citations.