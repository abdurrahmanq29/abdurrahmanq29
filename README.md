# Abdur Rahman

**AI Operations Engineer · MCP Tool Servers · Multi-Provider LLM Pipelines & Internal Dashboards**  
Muscat, Oman (UTC+4 · Remote EU Hours · **Available 10–20 hrs/wk**) · [abdurrahmanq29@gmail.com](mailto:abdurrahmanq29@gmail.com)

---

### 30-Second Engineering Summary

I design, ship, and verify production AI-operations tooling, Model Context Protocol (MCP) servers, multi-provider LLM pipelines, and internal web/desktop dashboards.

- **Paid Production Delivery:** Shipped a 4-app Canteen Management System (Node.js, Prisma, React, Electron, Oracle Cloud) running **`255+` live Oracle ERP REST calls** with **`209` passing tests** (`Jul–Dec 2026`).
- **Agent Infrastructure:** Built a **57-tool MCP Trading Desk & Zero-Token Watchdog** (`351` passing tests, paper-only) plus a **24-tool Study Helper MCP server** (`160+` PDF-to-Markdown docs, Google Calendar OAuth2).
- **Resilient LLM Pipelines:** Engineered **JobRadar `v0.3.0`** (`1,041` jobs / `605` scored, **6-provider LLM failover**, `182` passing tests) and a **171-note Obsidian Knowledge Vault** verifying `2,019` line-bounded code pointers.

*Client and private operational codebases remain confidential; every showcase repository below publishes verified architecture diagrams, sanitized protocol/data proofs, and honest test telemetry. Live code walkthroughs available on request.*

---

### Engineering Systems Map

```mermaid
flowchart LR
    subgraph ENT["Paid Enterprise Production"]
        CMS["Canteen Management System<br/>4-App Platform · HID OMNIKEY<br/>Oracle ERP · 209 Tests"]
    end

    subgraph MCP["Agent & MCP Infrastructure"]
        TRD["AI Trading Desk & Watchdog<br/>57 MCP Tools · Zero-Token 5s Loop<br/>351 Tests (Paper-Only)"]
        STD["Study Helper MCP Agent<br/>24 MCP Tools · 160+ PDFs<br/>GCal OAuth2 · SymPy / Typst"]
    end

    subgraph PIP["Multi-LLM & Knowledge Systems"]
        JBR["JobRadar v0.3.0<br/>13 Connectors · 6-LLM Failover<br/>1,041 Jobs · 182 Tests"]
        KVT["Engineering Knowledge Vault<br/>171 Obsidian Notes · 1,145 Edges<br/>2,019 Verified Code Pointers"]
    end

    subgraph CV["Vision & Prototype Showcases"]
        ALPR["Oman ALPR Fleet Audit<br/>TrOCR 95.2% · CLIP · 39 Tests"]
        BCMS["Bus Conductor Monitoring<br/>YOLOv8 · OSNet Re-ID · 44 Tests"]
        B2B["B2B Lead Intelligence<br/>131 Leads · 0-100 Scorer"]
        AGY["AI Agency Portal<br/>Cloudflare Edge · Gemini RAG"]
    end

    ENT -.->|"Indexed Patterns & ADRs"| KVT
    MCP -.->|"Indexed Patterns & ADRs"| KVT
    JBR -.->|"Live Drift Check"| KVT
    CV -.->|"Indexed Patterns & ADRs"| KVT

    classDef prod fill:#14453d,stroke:#34d399,color:#f8fafc,stroke-width:2px
    classDef agent fill:#3b1f5e,stroke:#c084fc,color:#f8fafc,stroke-width:2px
    classDef pipe fill:#1e3a5f,stroke:#60a5fa,color:#f8fafc,stroke-width:2px
    classDef proto fill:#5c340a,stroke:#fbbf24,color:#f8fafc,stroke-width:2px

    class CMS prod
    class TRD,STD agent
    class JBR,KVT pipe
    class ALPR,BCMS,B2B,AGY proto

    style ENT fill:none,stroke:#34d399,stroke-width:2px,stroke-dasharray:5 5
    style MCP fill:none,stroke:#c084fc,stroke-width:2px,stroke-dasharray:5 5
    style PIP fill:none,stroke:#60a5fa,stroke-width:2px,stroke-dasharray:5 5
    style CV fill:none,stroke:#fbbf24,stroke-width:2px,stroke-dasharray:5 5
```

---

### Full Showcase Index (9 Projects)

| Project | Type & Timeline | Stack | Verified Highlights |
| :--- | :--- | :--- | :--- |
| [**Canteen Management System (CMS)**](https://github.com/abdurrahmanq29/canteen-management-system-showcase) | Paid Client · Jul–Dec 2026 | Node.js, Express, Prisma, React, Electron, Oracle Cloud | 4-app HR & canteen platform (admin, employee desk, Windows Electron kiosk), **255+ live Oracle ERP calls**, shift meal rules, billing CSVs, **209 passing tests**. |
| [**Autonomous AI Trading Desk & Watchdog**](https://github.com/abdurrahmanq29/mcp-agent-watchdog-showcase) | Personal Build · Dec 2026 | Python, MCP (JSON-RPC), REST APIs, SQLite, SVG Dashboard | **57 MCP tools**, zero-token `5s` Python watchdog, risk/circuit-breaker guardrails, pure-SVG LAN dashboard, **351 passing tests** (paper-only). |
| [**JobRadar AI Pipeline (`v0.3.0`)**](https://github.com/abdurrahmanq29/jobradar-ai-pipeline-showcase) | Personal Build · Dec 2026 | Python, FastAPI, SQLite WAL/FTS5, 6-Provider LLM, IMAP, React/TS | **1,041 jobs / 605 scored**, **6-provider LLM failover**, claim auditor, DE→EN translator, ATS & IMAP ingestion, **182 passing tests**. |
| [**Study Helper MCP Agent**](https://github.com/abdurrahmanq29/study-helper-mcp-agent-showcase) | Personal Build · Nov 2026 | Python, FastAPI, MCP (JSON-RPC), Google Calendar OAuth2, WhatsApp, SymPy/Typst, Next.js 15 | **24-tool MCP server**, Moodle/StarPlan sync, **160+ PDF-to-Markdown** docs, AST-sandboxed SymPy, **14 passing Vitest frontend tests**. |
| [**Engineering Knowledge Vault**](https://github.com/abdurrahmanq29/engineering-knowledge-vault-showcase) | Personal Build · Dec 2026 | Obsidian Markdown, Python stdlib (`pytest`), `context-mode` MCP | **171 structured notes** across **8 repos**, **1,145 edges** (`1` component, `0` orphans), **2,019 code pointers**, `3/3` pytest + live drift detection. |
| [**B2B Lead Intelligence Pipeline**](https://github.com/abdurrahmanq29/b2b-lead-intelligence-showcase) | Prototype Demo · Jul 2026 | Next.js 16, TypeScript, Playwright, Cheerio, Prisma, Gemini, SheetJS | Maps, website & social audits across **131 businesses** (`40` emails, `16` WhatsApp, `28` AI drafts), deterministic `0–100` rubric, SSE + WebM replay, `.xlsx` export. |
| [**Omani ALPR & Fleet Audit System**](https://github.com/abdurrahmanq29/oman-alpr-fleet-audit-showcase) | Prototype Demo | Python, FastAPI, PyTorch, TrOCR, YOLOS, CLIP, APScheduler, Next.js | Fine-tuned TrOCR bilingual Latin/Arabic plate OCR (**95.2% exact match** on 500 plates), 10k synthetic generator, fraud arbitration, **39 passing tests**. |
| [**Bus Conductor Monitoring (BCMS)**](https://github.com/abdurrahmanq29/bus-conductor-monitoring-showcase) | Prototype Demo | Python, FastAPI, OpenCV, YOLOv8, OSNet Re-ID, React | Doorway tripwire tracking, 512-D Re-ID, absence state machine, 100-frame ring buffer, automated HTML + MP4 incident emails, **44 passing tests**. |
| [**AI Agency Portal & RAG Concierge**](https://github.com/abdurrahmanq29/ai-agency-portal-showcase) | Prototype Showcase | React 19, TypeScript, Cloudflare Pages (D1, KV, R2, Vectorize), Gemini 2.5 Flash | Streaming SSE Gemini RAG assistant with frontend tool calling, Clerk JWT order context, KV rate limiting, 18-module admin CMS, HMAC-SHA512 webhooks. |

---

### Core Toolkit

- **AI Ops & Agent Tooling:** Google Antigravity (Primary), OpenAI Codex, Claude / Claude Code, Gemini, ChatGPT, Model Context Protocol (MCP), Multi-Provider LLM Failover, `n8n` (self-hosted Docker/PostgreSQL)
- **Backend & Data Pipelines:** Python (`FastAPI`, `Playwright`, `SymPy`, `IMAP`, `pytest`), TypeScript / Node.js (`Express`, `Next.js`, `React`, `Electron`, `Prisma`), SQLite WAL/FTS5, PostgreSQL, Oracle REST APIs, Cloudflare Workers/D1/KV
- **Operations & Reporting:** Google Workspace (Calendar OAuth2, Gmail, Docs), WhatsApp APIs (WAHA/Meta), Obsidian Knowledge Graphs, SheetJS (`.xlsx`) & CSV Billing Exports

---

### Education & Languages

- **Prospective University Student** — Applying for Sep/Oct 2027 university intake
- **Cambridge International A Levels** — Mathematics, Physics, Computer Science *(Completed)*
- **Cambridge IGCSE** — Computer Science, Mathematics, Physics, English as a First Language, Chemistry *(Completed)*
- **Languages:** **English:** C1 CEFR (IELTS 7.5 Overall) · **Urdu:** Native · **German:** Learning (A1)
