# Development notes

## Rebuild the city metrics

From the project folder:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Place `train.csv`, `stores.csv`, and `transactions.csv` in `data/raw`, then run:

```powershell
python -m backend.analytics.pipeline
```

The command prints coverage checks, missing-value counts, the exact growth
windows, comparable-store count, and top 10 rows. It writes the complete ranking
to `data/processed/city_metrics.csv`.

Optional weights can be supplied without changing code:

```powershell
python -m backend.analytics.pipeline `
  --sales-weight 0.35 `
  --transaction-weight 0.35 `
  --growth-weight 0.20 `
  --breadth-weight 0.10
```

Run the full test suite with:

```powershell
python -m unittest discover -s tests -v
```

## API

- `GET /api/health` checks that the service is reachable.
- `GET /api/overview` returns executive totals, the leading city, and analysis dates.
- `GET /api/cities?limit=10&state=Pichincha` returns ranked city metrics with
  optional limiting and case-insensitive state filtering.
- `GET /api/cities/{city}` returns one case-insensitive city match plus the default
  weight configuration; an unknown city returns HTTP 404.
- `POST /api/score` validates custom weights and re-ranks the cached percentile
  scores without rerunning the raw analytics.
- `GET /api/states` returns city count, store count, and average opportunity score
  for each state.

Example health response:

```json
{"status": "ok", "service": "MarketLens API"}
```

Example overview response:

```json
{
  "total_stores": 54,
  "cities_analyzed": 22,
  "states": 16,
  "product_families": 33,
  "top_opportunity": {
    "city": "Quito",
    "state": "Pichincha",
    "score": 88.037166
  },
  "analysis_period": {"start": "2016-08-16", "end": "2017-08-15"}
}
```

Example custom-scoring request:

```json
{
  "sales_weight": 0.40,
  "transaction_weight": 0.30,
  "growth_weight": 0.20,
  "breadth_weight": 0.10
}
```

Interactive documentation is at `http://127.0.0.1:8000/docs`.

## AI endpoints

- `POST /api/ai/insights` sends the top five cities with city/state, opportunity
  score, four component scores, active stores, current weights, methodology, and
  limitations.
- `POST /api/ai/compare` validates two city names and sends exactly their existing
  city-metric records plus weights, methodology, and limitations.
- `POST /api/ai/ask` sends the small processed set of 22 city records plus weights,
  methodology, and limitations. It never sends the raw three-million-row dataset.

The shared system prompt requires every numerical fact to come from supplied
context, prohibits external claims and causal conclusions, and frames rankings as
decision support. Unsupported questions must receive an explicit limitation.
Referenced city names are also filtered against the trusted processed dataset.

Gemini uses Pydantic response schemas so each feature receives predictable JSON.
The backend validates that JSON before React sees it. Structured output improves
reliability but does not guarantee that every interpretation is perfect, so the UI
labels AI commentary separately from calculated metrics.

The API key stays in FastAPI because exposing it through Vite would make it visible
in the browser bundle. Copy `.env.example` to `.env` and set:

```dotenv
GEMINI_API_KEY=your_real_key
GEMINI_MODEL=gemini-3.8-flash
GEMINI_TIMEOUT_SECONDS=30
```

If the key is absent, AI endpoints return HTTP 503. Upstream or malformed-response
failures return a clean HTTP 502. All analytics and non-AI dashboard routes remain
available.

Transient Gemini HTTP 429 and 503 responses receive at most two retries after the
initial request. The retry delay uses exponential backoff, small random jitter,
and any provider `Retry-After` value, while all attempts share the configured
`GEMINI_TIMEOUT_SECONDS` deadline. Permanent provider errors and structured-output
validation failures are not retried.

## Deployment

The minimal deployment is React on Vercel and FastAPI on Render.

### Render backend

- Root directory: repository root (leave the Render field blank)
- Runtime: Python
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn backend.api.main:app --host 0.0.0.0 --port $PORT`
- Health check path: `/api/health`
- Required environment variable: `FRONTEND_URL=https://<your-vercel-domain>`
- Optional additional origins: `CORS_ORIGINS=https://<preview-domain>,https://<other-domain>`
- Optional AI variables: `GEMINI_API_KEY`, `GEMINI_MODEL`, and
  `GEMINI_TIMEOUT_SECONDS`

### Vercel frontend

- Root directory: `frontend`
- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`
- Required environment variable:
  `VITE_API_BASE_URL=https://<your-render-service>`

Deploy Render first, then supply its URL to Vercel. After Vercel assigns the final
domain, set that exact origin in Render's `FRONTEND_URL` and redeploy the backend.
`frontend/vercel.json` provides the SPA route fallback. Keep `GEMINI_API_KEY` in
Render only; never expose it through a `VITE_` variable.
