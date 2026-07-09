<div align="center">

# 🚀 GrowEasy AI-Powered CSV Importer

### Import leads from *any* CSV — AI does the mapping.

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-grow--easy--harshitha.vercel.app-6366f1?style=for-the-badge)](https://grow-easy-harshitha.vercel.app/)

[![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org)
[![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI_o4--mini-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![Redis](https://img.shields.io/badge/Redis_(optional)-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io)
[![Tests](https://img.shields.io/badge/tests-17_passing-22c55e?style=flat-square&logo=vitest&logoColor=white)](#-tests)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](#-docker)

Facebook Lead exports · Google Ads exports · Real-estate CRM dumps · Sales trackers · Hand-made spreadsheets —
**different column names, layouts and structures**. The AI maps them all into clean GrowEasy CRM records. No templates required.

</div>

---

## ✨ How it works

```
📤 Upload CSV  →  👀 Preview & Edit  →  ✅ Confirm  →  🤖 AI Extraction (batched)  →  📊 Results
```

1. **Upload** — drag & drop any `.csv` (up to 10 MB / 5,000 rows)
2. **Preview** — raw rows in a virtualized, sticky-header table · **searchable & editable inline** before any AI runs
3. **Confirm** — a background **import job** starts (returns a `jobId` instantly); rows are chunked into batches of 20 and processed concurrently with retry + exponential backoff
4. **Results** — imported records, skipped rows with reasons, live stats, column-mapping transparency, search + status/source filters, inline editing, CSV downloads — and a **fix-and-retry loop** for skipped rows

## 🧠 The AI layer

| Rule | Enforcement |
|---|---|
| 15 CRM fields extracted from arbitrary columns | Engineered system prompt + few-shot examples |
| `crm_status` ∈ 4 allowed values only | AI maps by meaning → **server re-validates** |
| `data_source` ∈ 5 allowed values or blank | AI maps confidently → **server re-validates** |
| `created_at` must survive `new Date()` | Verified server-side, invalid dates → `crm_note` |
| Multiple emails/phones → first used, rest → `crm_note` | Prompt rule + validator |
| No email **and** no phone → skip with reason | Server-side, never trusts the model |
| Guaranteed JSON | OpenAI **structured outputs** (strict JSON schema) |

> 🔍 **Column-mapping transparency**: a dedicated AI call reports how every CSV column was interpreted (`"Ph. Number" → mobile_without_country_code`) — shown in the UI, runs in parallel with extraction at zero added latency.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Next.js Frontend<br/>Vercel] -->|multipart CSV| B[POST /api/parse]
    A -->|rows JSON| C[POST /api/import<br/>returns jobId]
    C --> D[Job Processor<br/>batches of 20 · 3 concurrent · retry w/ backoff]
    D -->|strict JSON schema| E[Azure OpenAI o4-mini]
    D --> F[(Job Store<br/>Redis or in-memory)]
    A -->|SSE live progress| G[GET /api/import/:id/stream]
    G --> F
```

**Resumable jobs** — the import runs server-side, decoupled from the browser:
- 🔄 **Page reload?** The UI re-subscribes and picks up live progress
- 💥 **Server restart?** With `REDIS_URL` set, a startup sweep re-adopts orphaned jobs and re-runs *only* the unfinished batches
- 🧵 Multiple imports run in parallel — tracked live in the sidebar with pending badges

## 🎨 Frontend highlights

- ⚡ **Fully animated** — Motion spring physics everywhere: staggered reveals, count-up stats, SVG checkmark draws, layout-animated tabs, aurora background, shimmer progress (respects `prefers-reduced-motion`)
- 🌑 **True-black dark mode** with a persisted toggle
- 🗂️ **Virtualized tables** — 5,000-row CSVs scroll like butter (only visible rows in the DOM, sticky headers intact)
- ✏️ **Inline editing** — fix raw data before AI, or fix records after (enum fields become dropdowns)
- 🔎 **Search everywhere** + status/source **filters** on results
- 🩹 **Fix-and-retry** — edit skipped rows in place, re-run only them; results combine with the original records into a new entry marked `edited`
- 🕘 **Import history** (localStorage, no login) with live pending %, re-openable results

## 🔌 API

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/parse` | multipart `file` → `{ headers, rows, totalRows }` — no AI |
| `POST` | `/api/import` | `{ rows }` → `202 { jobId }` — starts a background job |
| `GET` | `/api/import/:id/stream` | **SSE**: `progress` · `done` (full summary) · `fatal` · `not_found` |
| `GET` | `/api/import/:id` | JSON job snapshot (poll fallback) |
| `GET` | `/health` | health + AI configuration status |

## 🚀 Quick start

> **Prerequisites:** Node 20+ · Azure OpenAI credentials (endpoint + key + deployed model, e.g. `o4-mini`)

```bash
# Backend
cd backend
npm install
cp .env.example .env        # add your Azure OpenAI credentials
npm run dev                 # → http://localhost:4000

# Frontend (new terminal)
cd frontend
npm install
cp .env.example .env.local  # NEXT_PUBLIC_API_URL defaults to http://localhost:4000
npm run dev                 # → http://localhost:3000
```

Then try the messy sample files in [`samples/`](samples/) 🎯

<details>
<summary>🔧 Environment variables (backend)</summary>

```bash
PORT=4000
CORS_ORIGINS=http://localhost:3000            # comma-separated
AZURE_OPENAI_API_KEY=...
AZURE_OPENAI_ENDPOINT=https://....openai.azure.com/
AZURE_DEPLOYMENT=o4-mini
AZURE_OPENAI_API_VERSION=2025-01-01-preview
BATCH_SIZE=20
MAX_CONCURRENT_BATCHES=3
MAX_RETRIES=3
REDIS_URL=                                    # optional: restart-proof jobs (e.g. Upstash)
JOB_TTL_SECONDS=3600
```
</details>

## 🧪 Tests

```bash
cd backend && npm test      # 17 unit tests — CSV parser edge cases + every CRM validation rule
```

## 🐳 Docker

```bash
AZURE_OPENAI_API_KEY=... AZURE_OPENAI_ENDPOINT=https://... docker compose up --build
# frontend → :3000 · backend → :4000
```

## ☁️ Deployment

| Piece | Platform | Notes |
|---|---|---|
| **Frontend** | [Vercel](https://grow-easy-harshitha.vercel.app/) ✅ | root dir `frontend/` · env `NEXT_PUBLIC_API_URL` |
| **Backend** | Render / Railway | root dir `backend/` · build `npm install && npm run build` · start `npm start` |

## 📁 Project structure

```
backend/
  src/
    routes/ controllers/          # /api/parse · /api/import · SSE streaming
    services/
      csvParser.ts                # tolerant parsing (BOM, ragged rows, dup headers)
      aiExtractor.ts              # batching · structured outputs · retry
      validator.ts                # server-side rule enforcement — AI maps, code decides
      jobProcessor.ts jobStore.ts # resumable jobs (Redis / in-memory)
    prompts/extraction.ts         # ⭐ the AI extraction + mapping prompts
frontend/
  src/
    app/page.tsx                  # 4-step wizard + sidebar history
    components/                   # dropzone · virtualized tables · results · progress
    hooks/useImport.ts            # wizard state machine
    lib/api.ts history.ts         # API client · SSE reader · localStorage history
samples/                          # 5 messy sample CSVs to demo with
```

## 🏆 Bonus features implemented

✅ Drag & drop upload  ✅ Live AI progress (SSE)  ✅ Retry w/ backoff for failed batches  ✅ **Resumable jobs (Redis)**  ✅ Virtualized tables  ✅ Dark mode  ✅ Unit tests  ✅ Docker + compose  ✅ Vercel deployment  ✅ Inline editing (pre & post AI)  ✅ Fix-and-retry skipped rows  ✅ Search + filters  ✅ Column-mapping transparency  ✅ Import history  ✅ Skipped-rows CSV export

---

<div align="center">

**Built for the GrowEasy Software Developer Assignment**

[🌐 Try it live](https://grow-easy-harshitha.vercel.app/)

</div>
