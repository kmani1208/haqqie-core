# Haqqie (حقي) — Architecture Document

> **Decision:** Option A — Next.js Monolith
> **Status:** Locked ✅ | August 2026

---

## 1. Architecture Overview

Haqqie is built as a **Next.js monolith** — a single repository containing both the
frontend UI and backend API routes. This eliminates the overhead of maintaining two
separate services during the MVP phase while satisfying the project's core constraints:
server-side rendering for SEO, built-in i18n for Arabic v2, and a flexible data layer
for an uncertain external data source.

```
┌─────────────────────────────────────────────────────┐
│                    Vercel Edge                       │
│                                                      │
│   ┌──────────────────────────────────────────────┐  │
│   │              Next.js App (App Router)         │  │
│   │                                              │  │
│   │   ┌────────────┐     ┌────────────────────┐  │  │
│   │   │  UI Pages  │     │    API Routes       │  │  │
│   │   │  (SSR/SSG) │     │  /api/scores        │  │  │
│   │   │            │     │  /api/search        │  │  │
│   │   │  /         │     │  /api/auth/[...]    │  │  │
│   │   │  /results  │     │  /api/pipeline      │  │  │
│   │   │  /map      │     └────────────────────┘  │  │
│   │   │  /dashboard│                              │  │
│   │   └────────────┘                              │  │
│   └──────────────────────────────────────────────┘  │
└──────────────────────┬──────────────────────────────┘
                       │
          ┌────────────▼────────────┐
          │     MongoDB Atlas       │
          │  (Managed Cloud DB)     │
          │                        │
          │  dispute_stats         │
          │  scores                │
          │  locations             │
          │  users                 │
          │  saved_searches        │
          └────────────────────────┘
```

---

## 2. Tech Stack — Decision Log

| Layer | Technology | Version | Rationale |
|---|---|---|---|
| **Full-stack Framework** | Next.js | 14+ (App Router) | SSR for SEO, API routes, built-in i18n |
| **Language** | TypeScript | 5+ | Type safety across frontend and backend |
| **Database** | MongoDB Atlas | Managed | Flexible schema; seed → real data swap with no code change |
| **ODM** | Mongoose | 8+ | Schema validation + query helpers on top of MongoDB |
| **Auth** | NextAuth.js | v5 (Auth.js) | Social login + magic link; native Next.js integration |
| **Styling** | Vanilla CSS + CSS Modules | — | Full control, zero framework lock-in |
| **Charts** | Recharts | 2+ | Composable React chart components; trend lines + comparisons |
| **Map** | Leaflet.js | 1.9+ | Open-source, no API key required for MVP (Mapbox swappable) |
| **Deployment** | Vercel | — | Native Next.js hosting; free tier sufficient for MVP |

### Map Provider: Leaflet.js (MVP) → Mapbox GL (Post-MVP)

Leaflet requires no API key and has zero usage cost, making it the correct MVP choice.
The interactive map can be upgraded to Mapbox GL when zone polygon data and custom
styling become a priority.

---

## 3. Project Structure

```
haqqie/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── (public)/
│   │   │   ├── page.tsx              # Home — search + featured areas
│   │   │   ├── results/[location]/
│   │   │   │   └── page.tsx          # Legal Health Score Dashboard
│   │   │   └── map/
│   │   │       └── page.tsx          # Interactive map view
│   │   ├── (auth)/
│   │   │   ├── login/page.tsx
│   │   │   ├── signup/page.tsx
│   │   │   └── email-capture/page.tsx
│   │   ├── dashboard/                # Protected — logged-in users only
│   │   │   └── page.tsx
│   │   └── api/
│   │       ├── auth/[...nextauth]/   # NextAuth handler
│   │       ├── scores/               # GET score for a location
│   │       ├── search/               # Search endpoint (all 4 methods)
│   │       ├── locations/            # Location reference data
│   │       └── pipeline/             # Internal: trigger score recompute
│   ├── components/
│   │   ├── ScoreDashboard/           # Peace of Mind Score + breakdown
│   │   ├── SearchBar/                # Multi-method search input
│   │   ├── MapView/                  # Leaflet wrapper component
│   │   ├── TrendChart/               # Recharts trend line
│   │   └── ComparisonBar/            # vs. Abu Dhabi average
│   ├── lib/
│   │   ├── db/
│   │   │   ├── mongoose.ts           # Connection singleton
│   │   │   └── models/               # Mongoose models (all 5 collections)
│   │   ├── scoring/
│   │   │   └── engine.ts             # Peace of Mind Score formula
│   │   └── auth/
│   │       └── config.ts             # NextAuth providers config
│   └── styles/                       # Global CSS + CSS Modules
│       ├── globals.css
│       └── tokens.css                # Design tokens (colors, spacing, type)
├── scripts/
│   └── seed.ts                       # Seed 20 neighborhoods into MongoDB
├── public/
│   └── locales/                      # i18n string files (en/ → ar/ in v2)
│       └── en/
│           └── common.json
├── next.config.ts                    # i18n config ready (en default, ar future)
└── haqqie_project_scope.md
```

---

## 4. Data Layer

### 4.1 MongoDB Collections

```typescript
// dispute_stats — raw data per area per period
{
  neighborhood: string,        // "Al Reem Island"
  region: string,              // "Abu Dhabi City"
  disputeVolume: number,       // 142
  avgResolutionDays: number,   // 38
  disputeGrowthRate: number,   // -0.12 (negative = improving)
  dominantDisputeType: string, // "Maintenance"
  year: number,                // 2024
  source: "seed" | "adjd" | "scraper"
}

// scores — computed output, queried by the UI
{
  locationId: ObjectId,
  peaceOfMindScore: number,    // 0–100
  abuDhabiAvg: number,
  computedAt: Date,
  year: number
}

// locations — reference data for search + map
{
  name: string,
  region: string,              // "Abu Dhabi City" | "Al Ain" | "Al Dhafra"
  buildingTypes: string[],
  coordinates: [number, number], // [lng, lat] for map pin
  geoPolygon: GeoJSON          // zone polygon for interactive map
}

// users         — NextAuth-managed
// saved_searches — userId + locationId + timestamp
```

### 4.2 Seed → Production Data Swap

The `source` field on `dispute_stats` is the only thing that changes when real ADJD
data arrives. The scoring engine, API routes, and UI are completely agnostic to the
data origin.

```
MVP Launch:       seed.ts script ──▶  dispute_stats (source: "seed")
                                              │
                                              ▼
                                   Score Computation Engine
                                              │
                                              ▼
                                       scores collection

Post-Partnership: ADJD feed ──────▶  dispute_stats (source: "adjd")
                                              │  (same pipeline, no code change)
                                              ▼
                                   Score Computation Engine
```

---

## 5. Score Computation Engine

> ⚠️ Formula weights must be confirmed before the scoring engine is built.

**Proposed formula:**

```
peaceOfMindScore = 100
  − (disputeVolumeScore  × 0.50)
  − (resolutionTimeScore × 0.35)
  − (growthRateScore     × 0.15)

where:
  disputeVolumeScore  = normalize(disputeVolume,      min=0,    max=500)  × 100
  resolutionTimeScore = normalize(avgResolutionDays,  min=0,    max=180)  × 100
  growthRateScore     = normalize(disputeGrowthRate,  min=-0.5, max=0.5)  × 100
```

The engine lives in `src/lib/scoring/engine.ts` and is invoked by the `/api/pipeline`
route (manually triggered during MVP; cron-triggered post-MVP).

---

## 6. Authentication

**Provider: NextAuth.js v5 (Auth.js)**

| Provider | Reason |
|---|---|
| **Google OAuth** | Highest adoption in UAE market |
| **Magic Link (Email)** | Covers non-Google users; doubles as the email-capture flow |

The email-capture flow for non-registered visitors calls the same magic-link handler
but stores only the email address (no full account is created) — used for future
paid-tier notifications.

---

## 7. Rendering Strategy

| Page | Strategy | Reason |
|---|---|---|
| `/` (Home) | SSR | Dynamic featured areas; must be Google-indexable |
| `/results/[location]` | SSR | Score data is dynamic; primary SEO target |
| `/map` | CSR (client component) | Leaflet requires browser APIs; cannot run on server |
| `/auth/*` | SSR | Security; auth state must never be statically cached |
| `/dashboard` | SSR + Auth guard | Server-side session check before render |

---

## 8. i18n Architecture

Next.js i18n is configured from day one. All UI strings are externalized to JSON files
under `public/locales/`. Adding Arabic (RTL) in v2 requires:

1. Add `ar` locale to `next.config.ts`
2. Translate `public/locales/ar/common.json`
3. Add `dir="rtl"` to the HTML root + RTL CSS overrides in `tokens.css`

No structural refactoring is required when v2 ships.

---

## 9. Deployment Pipeline

```
Git push → main branch
       │
       ▼
  Vercel CI/CD
       ├── next build
       ├── Preview deploy  (every PR — unique URL)
       └── Production deploy (main only)
              │
              ▼
         Vercel Edge (SSR)
              │
              ▼
       MongoDB Atlas (free shared cluster — MVP)
```

### Environment Variables

```env
MONGODB_URI=
NEXTAUTH_SECRET=
NEXTAUTH_URL=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
```

---

## 10. Open Questions (Blocking Build)

| # | Question | Owner | Status |
|---|---|---|---|
| 1 | Confirm Peace of Mind Score formula weights (50/35/15 proposed) | Product | ❓ Must confirm before scoring engine build |
| 2 | Social login: Google + Magic Link sufficient, or add Apple? | Product | ❓ Confirm |
| 3 | Map provider: Leaflet (free, MVP) or Mapbox (premium)? | Product | 🟡 Defaulting to Leaflet unless overridden |
| 4 | ADJD formal data partnership — has outreach started? | Business | 📞 Call 800 599 600 |

---

*Architecture version: 1.0 | Decision locked: August 2026*
*Stack: Next.js 14 · TypeScript · MongoDB Atlas · Mongoose · NextAuth.js v5 · Leaflet.js · Recharts · Vercel*
