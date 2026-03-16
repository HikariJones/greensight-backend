# PROXO Backend

Go HTTP service that powers the AI and environmental analysis features of the GreenSight AR app.

## Architecture

```
PROXO-FRONTEND (Next.js on Vercel)
       │  HTTP + X-API-Key header
       ▼
PROXO-BACKEND (Go on Railway / Render / Cloud Run)
       │
       ├── POST /api/v1/analyze    → climate baseline via OpenAI
       ├── POST /api/v1/recommend  → AI tree recommendations
       └── POST /api/v1/impact     → environmental impact projection
       │
       ├── OpenAI Chat Completions API  (JSON mode)
       └── Internal geo service         (Köpper climate from lat/lng)
```

### Why containerised Go, not serverless?

| Concern | Vercel Serverless | This service |
|---|---|---|
| LLM call latency (5–30 s) | 10 s limit (free) / 60 s (Pro) — easily exceeded | No limit |
| Streaming responses | Complex | Native |
| Scales to zero | Yes | Yes (Railway / Render free tiers) |
| Cold start | ~200 ms | < 10 ms (Go binary) |
| Local dev | `vercel dev` | `go run main.go` |

## Prerequisites

- Go 1.22+
- An [OpenAI API key](https://platform.openai.com/api-keys)

## Local setup

```bash
cd PROXO-BACKEND

# 1. Copy and fill in the environment variables
cp .env.example .env
# Edit .env — at minimum set OPENAI_API_KEY

# 2. Download dependencies
go mod tidy

# 3. Run
go run main.go
# Server starts on http://localhost:8080
```

For live-reloading during development, install [Air](https://github.com/air-verse/air):

```bash
go install github.com/air-verse/air@latest
air
```

## Environment variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `OPENAI_API_KEY` | **Yes** | — | OpenAI secret key |
| `OPENAI_MODEL` | No | `gpt-4o-mini` | Model to use for all completions |
| `PROXO_API_KEY` | No (prod: yes) | — | Shared secret sent by the frontend as `X-API-Key` |
| `ALLOWED_ORIGINS` | No | `http://localhost:3000` | Comma-separated CORS origins |
| `FRONTEND_URL` | No | — | Production frontend URL (also added to CORS) |
| `PORT` | No | `8080` | HTTP listen port |

## API reference

All routes accept and return `application/json`.

### `GET /health`

Liveness check. No authentication required.

```json
{ "status": "ok", "service": "proxo-backend", "time": "2026-03-15T10:00:00Z" }
```

### `POST /api/v1/analyze`

Returns an environmental baseline for a location.

**Request**
```json
{
  "location": { "latitude": -6.2088, "longitude": 106.8456 },
  "areaSqMeters": 200
}
```

**Response**
```json
{
  "climateZone": "Tropical Monsoon (Am)",
  "region": "Southeast Asia",
  "estimatedCO2PPM": 420,
  "airQualityCategory": "Moderate",
  "annualRainfallMM": 1600,
  "avgTemperatureC": 25,
  "biomeType": "Tropical Monsoon Forest",
  "plantingViability": "Excellent",
  "aiAnalysis": "Jakarta sits in a tropical monsoon climate..."
}
```

### `POST /api/v1/recommend`

Returns the top 3 AI-ranked tree species for a location. The response `trees` array matches the `Tree` interface used by the frontend's `AIRecommendationCard` and `TreeInfoCard` components — no transformation needed.

**Request**
```json
{
  "location": { "latitude": -6.2088, "longitude": 106.8456 },
  "areaSqMeters": 100,
  "preferences": ["native", "fast-growing"]
}
```

**Response**
```json
{
  "trees": [
    {
      "id": 1,
      "name": "Ketapang",
      "scientificName": "Terminalia catappa",
      "co2PerYear": 21.5,
      "waterRetention": 950,
      "oxygenProduced": 58,
      "matchScore": 94,
      "reason": "Native to coastal Southeast Asia, extremely resilient in urban heat and poor soils, and provides dense shade that reduces surrounding temperature by up to 2°C.",
      "color": "#22c55e"
    }
  ],
  "climateZone": "Tropical Monsoon (Am)",
  "region": "Southeast Asia",
  "aiReasoning": "Native species with proven urban resilience were prioritised..."
}
```

### `POST /api/v1/impact`

Projects the environmental impact of a planting plan over time.

**Request**
```json
{
  "location": { "latitude": -6.2088, "longitude": 106.8456 },
  "trees": [
    { "treeId": "1", "treeName": "Ketapang", "count": 5 }
  ]
}
```

**Response**
```json
{
  "totalCO2PerYearKg": 107.5,
  "totalOxygenPerDayKg": 0.79,
  "oxygenImprovementPercent": 0.12,
  "airQualityImprovementPts": 4,
  "waterRetentionLitersPerYear": 4750,
  "temperatureReductionC": 0.8,
  "carbonSequestration10YearKg": 645,
  "projectedTimeline": [
    { "year": 1,  "co2AbsorbedKg": 18,  "oxygenProducedKg": 48  },
    { "year": 5,  "co2AbsorbedKg": 75,  "oxygenProducedKg": 205 },
    { "year": 10, "co2AbsorbedKg": 107, "oxygenProducedKg": 290 }
  ],
  "aiAnalysis": "Planting five Ketapang trees in central Jakarta will meaningfully reduce urban heat..."
}
```

## Deploying to Railway (recommended for beginners)

1. Push this folder to a GitHub repository (or as a subdirectory of the PROXO monorepo).
2. Create a new project on [Railway](https://railway.app) → "Deploy from GitHub repo".
3. Select the `PROXO-BACKEND` directory as the root.
4. Add all required environment variables in the Railway dashboard.
5. Railway auto-detects the `Dockerfile` and deploys. Your service URL will be something like `https://proxo-backend.up.railway.app`.
6. Set that URL as `NEXT_PUBLIC_API_URL` in your Vercel frontend project settings.

## Connecting the frontend

In the Next.js frontend, set:
```
NEXT_PUBLIC_API_URL=https://your-backend.up.railway.app
NEXT_PUBLIC_PROXO_API_KEY=<same value as PROXO_API_KEY on backend>
```

Then replace the hardcoded tree arrays in `ai-recommendation-card.tsx` with a `fetch` call to `POST /api/v1/recommend`.

## Production checklist

- [ ] Set `PROXO_API_KEY` to a strong random secret (e.g. `openssl rand -hex 32`)
- [ ] Set `FRONTEND_URL` and `ALLOWED_ORIGINS` to your Vercel deployment URL
- [ ] Set `OPENAI_MODEL=gpt-4o` if higher recommendation quality is needed
- [ ] Add rate limiting (e.g. [go-chi/httprate](https://github.com/go-chi/httprate)) to protect against API cost abuse
- [ ] Consider caching identical location requests with Redis to reduce OpenAI spend
