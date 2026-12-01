# Bilal Hussain

Full-Stack & Mobile Engineer building production web apps, mobile experiences, and TypeScript/Python systems.

- **Stack:** TypeScript, Next.js, React, Vanilla JS / PWA, Android APK / WebView, Python (FastAPI), Node.js, PostgreSQL, SQLite (WAL), Prisma, Docker
- **Focus:** Multi-tenant SaaS architecture, authentication/IAM systems, map & weather-driven mobile workflows, grounded RAG pipelines, and automated verification
- **Contact:** [bilalhussain2266@gmail.com](mailto:bilalhussain2266@gmail.com) · [LinkedIn](https://linkedin.com/in/bilalhusain-dev)

---

## Featured Engineering Work

### 1. [Workspot Zurich — Mobile Study-Spot Discovery App](https://workspot-demo.vercel.app/)
> Delivered PWA + Android APK / WebView mobile application built for university students in Zürich (UZH / ETH).
* **Frontend & Mobile:** Vanilla JS, CSS Grid PWA packaged into an Android APK and iOS/Android WebView, 16-screen mobile UI flow (university OTP auth, CartoDB interactive map with clustering & distance, multi-taxonomy filters, bookmarking, crowdsourced place submission).
* **Backend & Intelligence:** Python / FastAPI, SQLite, JWT auth, Nominatim geocoding, and Open-Meteo Rain Shield integration that automatically hides outdoor locations during rain in Zürich.

### 2. Velo CRM (`bilalhusain-dev/crm`)
> High-velocity multi-tenant B2B CRM built with Next.js, React, TypeScript strict mode, Tailwind CSS v4, and SQLite (`better-sqlite3` WAL).
* Engineered with keyboard-first navigation (`Cmd+K`), multi-industry pipeline archetypes, CPQ quote generation, weighted ARR forecasting, constant-time HMAC-SHA256 outgoing webhook signing, and a 132-check automated verification suite.

### 3. [Enterprise Authentication SaaS](https://github.com/bilalhusain-dev/enterprise-authentication-saas)
> Multi-tenant IAM platform built with Next.js 15, TypeScript, Prisma, and PostgreSQL.
* Implements RS256 dual-token rotation, TOTP 2FA, WebAuthn/FIDO2 passkey scaffolding, SCIM 2.0 provisioning endpoints, granular RBAC, HMAC-SHA256 webhooks, and GitHub Actions CI.

### 4. [NexusRAG — Document Retrieval & Tool-Calling API](https://github.com/bilalhusain-dev/agentic-rag-assistant)
> FastAPI RAG and Pydantic tool-execution backend verified with 27 automated `pytest` checks.
* Built with PyMuPDF parsing, recursive semantic chunking, 384d embeddings with cosine similarity threshold gating (`min_score = 0.35`), strict source chunk citations, and audited Pydantic v2 tool execution.

---

## Engineering Standards

- **Strict Type Safety:** Zero-error `tsc --noEmit` and schema-validated API boundaries (Zod / Pydantic v2).
- **Automated Testing & CI:** Integration tests (`pytest`, Node test runner, end-to-end verification suites) run before pushing.
- **Data Integrity & Security:** SQLite WAL-mode persistence, atomic disk writes, path-traversal guards, and constant-time HMAC signature validation.
