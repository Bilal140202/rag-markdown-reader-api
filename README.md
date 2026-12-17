# URL-to-Markdown & RAG Content API

Convert any webpage, RSS/Atom feed, or XML sitemap into clean **LLM-ready Markdown** and **RAG chunks** (`trafilatura` + deterministic chunking). Zero AI hallucination, built for AI agents and MCP pipelines.

- **RapidAPI (Free & Paid Plans):** https://rapidapi.com/AnsariBilal/api/url-to-markdown-rag-content-api
- **Postman Collection:** https://www.postman.com/bilal140202-9321696/web-document-toolkit-api/collection/60851042-b93ae49a-7c75-4b3a-a227-b2ee366176e4
- **Live Landing Page & Demo:** https://150.230.147.241.sslip.io/reader/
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

## Python Quickstart (RapidAPI)
```python
import requests

res = requests.post(
    "https://url-to-markdown-rag-content-api.p.rapidapi.com/v1/chunk",
    headers={
        "x-rapidapi-host": "url-to-markdown-rag-content-api.p.rapidapi.com",
        "x-rapidapi-key": "YOUR_RAPIDAPI_KEY",
    },
    json={"url": "https://ansaribilal.art", "chunk_size": 1000, "overlap": 150},
)
print(res.json())
```
