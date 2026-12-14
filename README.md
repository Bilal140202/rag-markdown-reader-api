# URL-to-Markdown & RAG Content API

Convert any webpage, RSS/Atom feed, or XML sitemap into clean **LLM-ready Markdown** and **RAG chunks** (`trafilatura` + deterministic chunking). Zero AI hallucination, built for AI agents and MCP pipelines.

- **Live Landing Page & Interactive Demo:** https://150.230.147.241.sslip.io/reader/
- **Swagger / OpenAPI Docs:** https://150.230.147.241.sslip.io/reader/docs
- **Author:** Bilal Ansari ([ansaribilal.com](https://ansaribilal.com) · [GitHub](https://github.com/Bilal140202))

## Endpoints
| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/v1/read` | Extract clean Markdown, title, author, date, word count, and token estimate from any URL |
| `POST` | `/v1/chunk` | Split any URL or Markdown into overlapping token-counted RAG chunks |
| `POST` | `/v1/sitemap` | Parse XML sitemaps and sitemap indexes into clean JSON URL lists |
| `POST` | `/v1/rss` | Parse RSS 2.0 / Atom feeds into clean JSON items |
| `GET` | `/health` | Health check |
