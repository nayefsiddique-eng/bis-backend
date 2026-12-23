<p align="center">
  <img src="assets/branding/banner.svg" alt="BIS BACKEND — STANDARDS INTELLIGENCE API" width="100%"/>
</p>

<p align="center">
  <a href="#problem-statement">Problem</a> ·
  <a href="#proposed-solution">Solution</a> ·
  <a href="#core-capabilities">Capabilities</a> ·
  <a href="#system-architecture">Architecture</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#testing--evaluation">Testing</a> ·
  <a href="#security-considerations">Security</a>
</p>

---

**BIS BACKEND** — FastAPI backend for BIS document extraction, compliance rules & translation.


## Problem Statement

Decoupled API service powering Bureau of Indian Standards document search, QCO compliance checking, and translation workflows.

## Proposed Solution

Provides modular FastAPI routers, `X-API-Key` authentication middleware, FAISS vector retrieval, and automated pytest coverage.

---

## Core Capabilities

- Modular FastAPI routers for chat, document ingestion, compliance checks, and translation
- `X-API-Key` authentication, rate limiting, and structured exception handling

---

## System Architecture

<p align="center">
  <img src="docs/architecture/system-architecture.svg" alt="BIS BACKEND System Architecture" width="100%"/>
</p>

```mermaid
flowchart LR
  Client --> Auth[X-API-Key & Rate Limit]
  Auth --> Routers[Chat / Docs / Compliance]
  Routers --> Services[RAG + OCR + LLM Router]
```

---

## Technology Stack

Python 3.10+, FastAPI, FAISS, SQLite, Pytest

---

## Installation

```bash
git clone https://github.com/nayefsiddique-eng/bis-backend.git
cd bis-backend && pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

See [`.env.example`](.env.example) for required environment variables and [`CONTRIBUTING.md`](CONTRIBUTING.md) for development guidelines.

## API & Interactive Documentation

When running locally, interactive OpenAPI / Swagger documentation is served at `http://127.0.0.1:8000/docs`.

---

## Testing & Evaluation

- **Automated Suite:** `python -m pytest -q` across API endpoints, citation verification, and compliance rules.

---

## Security Considerations

Configure private `API_KEY` and `GEMINI_API_KEY` values via `.env` (never commit `.env`).

See [`SECURITY.md`](SECURITY.md) for vulnerability reporting and disclosure practices.

## Known Limitations

Full frontend integration is maintained in `nayefsiddique-eng/bis-sahayta`.

## Roadmap

- Consolidated release sync with `bis-sahayta`
