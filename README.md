# AgroReady — ExportBot + CarbonBot

Full-stack AgTech application that parses phytosanitary inspection reports using a custom **Natural Language Processing (NLP) and Named Entity Recognition (NER)** engine to answer two core producer questions:
- **ExportBot:** *Can this batch be exported to a target market?*
- **CarbonBot:** *Is this property eligible to generate carbon credits?*

- **Frontend:** React + TypeScript + Vite (`frontend/`)
- **Backend:** NestJS + Prisma + PostgreSQL (`backend/`)
- **Deployment:** Vercel Services (`vercel.json` routing `/api/*` to NestJS and the rest to React)

---

## Running Locally

**Prerequisites:** Node.js 20+ and PostgreSQL (via Docker or `prisma dev`).

```bash
cd backend
cp .env.example .env            # set JWT_SECRET and ADMIN_PASSWORD
docker compose up -d            # local Postgres
# Or without Docker: npx prisma dev -d -n agroready
npm install
npx prisma migrate deploy       # apply migrations
npm run db:seed                 # seed sample catalogs + admin account
npm run start:dev               # API available at http://localhost:3000/api
```

In another terminal:

```bash
cd frontend
npm install
npm run dev                     # web app at http://localhost:5173
```

To serve both from a single port: run `npm run build` in `frontend/` and restart the backend — it automatically serves the built UI at `http://localhost:3000`.

- **Swagger UI:** `http://localhost:3000/api/docs`
- **Unit Tests** (NLP, NER, bot decision engines, login rate-limiter): `npm test` inside `backend/`
- **NER Evaluation:** `npm run avaliar:ner` inside `backend/` (`-- --erros` prints mismatches). Evaluates entity extraction against 33 manually annotated reports (`backend/avaliacao/laudos-anotados.json`), reporting precision, recall, and F1 per entity type as a regression guard.
- **CI (`.github/workflows/ci.yml`):** On every push and PR, runs build, tests, NER evaluation, idempotent migrations + seed (executed twice against a clean Postgres instance), and the frontend build.

---

## Deploying to Vercel

Root `vercel.json` deploys both apps in a single Vercel Services project:

1. In Vercel Project Settings: **Framework Preset = Services**, leave Root Directory empty.
2. **Storage:** Connect a Postgres database (Neon or Prisma Postgres) to provision `DATABASE_URL`.
3. **Environment Variables:** `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`.
4. Push to `master`. The backend `prebuild` (`prisma/vercel-db.cjs`) runs migrations and seeding automatically.

Frontend routes use hash routing (e.g., `/#/laudos`) for zero-config static hosting compatibility.

---

## Features & Screens

| Screen | Capabilities |
| --- | --- |
| **Dashboard** | Key metrics, recent reports & evaluations, top detected pests/diseases |
| **Reports (`Laudos`)** | Upload via text, `.txt`, or PDF; highlighted NER entities; per-plot summary; sample reports |
| **ExportBot** | Report × destination × crop → compliance checklist (`met` / `pending` / `at risk`) + bilingual PT/EN chat |
| **CarbonBot** | Property profile → eligibility check, estimated carbon credits (`tCO2e`) + chat |
| **History** | Saved evaluations: reopen, printable/PDF report, delete |
| **Admin** | Manage users, export rules, NER dictionary, and reference catalogs (`ADMIN` only) |

---

## Custom NLP Engine (`backend/src/pln` & `backend/src/ner`, zero external AI APIs)

- **Offset-preserving tokenizer** and accent/case normalization.
- **Lightweight Portuguese stemmer** (inspired by RSLP) for plurals and inflections.
- **Damerau-Levenshtein distance** for typo tolerance on longer domain terms.
- **NER:** curated dictionary (pests, diseases, crops) + regex patterns (dates, plots, report IDs, areas, municipality, farm).
- **Negation detection** (simplified NegEx): phrases like *"ausência de..."* or *"não foi constatada..."* are excluded from positive detections.
- **Plot-scoped matching:** findings are bound to specific plots so crop-specific export checks only inspect relevant plots.
- **Chat intent classification:** TF-IDF + cosine similarity over PT/EN examples with transparent *"How I understood this"* breakdown.

---

## API Overview (`/api` prefix, Bearer JWT required except `/auth/entrar` and `/auth/cadastrar`)

| Endpoint Group | Purpose |
| --- | --- |
| `POST /auth/cadastrar`, `POST /auth/entrar`, `GET /auth/eu` | Registration, login, current user |
| `POST /laudos`, `POST /laudos/arquivo`, `GET/DELETE /laudos[/:id]`, `POST /laudos/:id/reprocessar` | Report ingestion and NER reprocessing |
| `POST /export/avaliar`, `POST /export/chat`, `.../export/avaliacoes` | ExportBot evaluation and chat |
| `POST /carbono/avaliar`, `POST /carbono/chat`, `.../carbono/avaliacoes` | CarbonBot evaluation and chat |
| `GET /painel`, `GET /referencias` | Dashboard KPIs and form catalogs |
| `.../export/regras`, `.../ner/termos`, `.../catalogo/{destinos,culturas,biomas,praticas}`, `.../usuarios` | Admin management (`ADMIN` role) |

---

## Known Limitations

- Export rules, eligibility criteria, and **tCO2e emission factors are illustrative**, not official regulatory standards.
- Carbon credit estimation applies the highest-factor practice across productive area with a 20% buffer rather than summing multiple practices.
- Rule-based NER does not resolve unmapped synonyms/colloquial names or severity levels; scanned/image PDFs are not supported (no OCR).
- In-memory login/registration rate limiting operates per serverless instance (use Redis or database-backed counters for global enforcement).
- The `seguranca_rls` migration enables PostgreSQL RLS across all tables without permissive policies so public `anon` keys cannot read tables via REST.

---

## Authors

Vitor Hugo Rodrigues dos Santos · Pedro Henrique Araujo (Fatec Cotia — OutTech Project)