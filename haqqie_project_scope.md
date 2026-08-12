# Haqqie (حقي) — Project Scope Document
> Real Estate & Rental Peace of Mind Web App | Abu Dhabi

---

## 1. Overview

**App Name:** Haqqie ("My Rights" in Arabic)  
**Problem:** Tenants and property investors have no visibility into whether a specific area or building type in Abu Dhabi is prone to legal disputes or prolonged court battles.  
**Solution:** A localized web platform showing a **Legal Health Score** per neighborhood and building type, powered by ADJD (Abu Dhabi Judicial Department) open data.  
**Launch Market:** Abu Dhabi (City, Al Ain, Al Dhafra)

---

## 2. Target Users

| User Type | Primary Need |
|---|---|
| 🏠 Individual Tenant | Verify area safety before signing a lease |
| 📈 Property Investor | Assess legal risk before purchasing |

---

## 3. Core Features (MVP)

### 3.1 Search — 4 Entry Points
Users can find a location via any of the following:

1. **Neighborhood / District name** — e.g., "Khalidiyah", "Al Reem Island"
2. **Building type** — e.g., residential tower, villa compound, commercial unit
3. **Interactive map** — click/tap a zone to surface its score
4. **Property registration number** — direct ADJD record lookup

### 3.2 Legal Health Score Dashboard
Every search result surfaces a **full score dashboard** containing:

| Component | Description |
|---|---|
| 🎯 Peace of Mind Score | Single 0–100 composite rating |
| 📋 Metric Breakdown | Dispute volume + average resolution time shown separately |
| 🆚 Area Comparison | This location vs. Abu Dhabi average |
| 📈 Trend Line | Score change over 1–3 years |

### 3.3 User Accounts & Auth
- **Full accounts** — users sign up/log in to save searches and access personalized reports
- **Email capture (minimal)** — for non-registered visitors, capture email for future paid tier notifications
- Auth provider: **NextAuth.js** (supports social login + magic link for low friction)

---

## 4. Data Layer

### 4.1 Data Strategy (MVP) — FINAL ✅

> **Final Finding:** All public Abu Dhabi data sources (data.abudhabi, ADJD open data, DARI) provide only **aggregate totals** — no neighborhood or building-level breakdown exists publicly.

| Source | What's Available | What's Missing |
|---|---|---|
| **data.abudhabi** (DKAN/ADJD) | Annual total counts (e.g., 5,432 cases/year) | ❌ No geographic breakdown |
| **ADJD adjd.gov.ae** | Counts by court type only | ❌ No area/district detail |
| **DARI** | Market prices by area | ❌ No dispute/legal data |

> **Decision: Launch with realistic curated seed data.** Architecture is data-source-agnostic — real ADJD data slots in when the formal partnership delivers location-tagged records.

**Why this works:**
- Scoring methodology and UI are real and production-ready
- Data swap requires only a pipeline config change, not a code rewrite
- Precedent: Numbeo, WalkScore, and similar platforms launched with modeled/estimated data
- Formal ADJD data partnership running in parallel (📞 800 599 600)

### 4.2 Seed Data Design
Realistic mock data for **20 Abu Dhabi neighborhoods** covering:
- Abu Dhabi City (Khalidiyah, Al Reem, Al Raha, Corniche, Tourist Club Area, Electra, Muroor, Shakhbout, Khalifa City, Mohammed Bin Zayed City)
- Al Ain (Al Ain Centre, Al Jimi, Al Mutarad, Al Jaheli, Al Hili)
- Al Dhafra (Madinat Zayed, Liwa, Ghayathi, Al Ruwais, Sila)

Each entry includes:
```json
{
  "neighborhood": "Al Reem Island",
  "region": "Abu Dhabi City",
  "disputeVolume": 142,
  "avgResolutionDays": 38,
  "disputeGrowthRate": -0.12,
  "dominantDisputeType": "Maintenance",
  "abuDhabiAvgDisputes": 200,
  "abuDhabiAvgResolutionDays": 55,
  "peaceOfMindScore": 74,
  "year": 2024,
  "source": "seed"
}
```

### 4.3 Data Pipeline (Production-Ready Architecture)
```
[SEED]  JSON seed scripts  ──▶  MongoDB Atlas  (MVP launch)
                                      │
[FUTURE] ADJD formal data ──────────▶ ┤ (data swap — no code change)
         ADJD web scraper ──────────▶ │
         data.abudhabi API ─────────▶ ┘
                                      │
                                      ▼
                           Score Computation Engine
                                      │
                                      ▼
                              Next.js SSR Pages
```

### 4.4 Database
**MongoDB Atlas (managed)**
- ✅ Flexible schema — seed data and real data use the same collections
- Integration via **Mongoose**

**Collections:**
```
dispute_stats    — raw data per area/period (seed → real)
scores           — computed Legal Health Scores per location
locations        — neighborhood/district reference data
users            — auth accounts
saved_searches   — user's bookmarked locations
```

---

## 5. Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Full-stack Framework** | Next.js (App Router) | SSR for SEO, API routes for ADJD fetching, built-in i18n for Arabic v2 |
| **Database** | MongoDB Atlas | Flexible schema for external API data |
| **Auth** | NextAuth.js | Handles accounts + email capture in one library |
| **UI/Styling** | Vanilla CSS + CSS Modules | Full control, no framework lock-in |
| **Charts** | Recharts or Chart.js | Trend lines, comparison charts |
| **Map** | Mapbox GL or Leaflet.js | Interactive Abu Dhabi zone map |
| **Deployment** | Vercel | Native Next.js deployment, free tier for MVP |

---

## 6. Monetization Strategy

### Phase 1 — MVP (Launch)
> **Everything free.** Build trust and user base first.

### Phase 2 — Freemium Gates (Post-traction)
| Tier | Access Level |
|---|---|
| 🔓 **Free** | Current snapshot: score + dispute volume |
| 💼 **Paid Consumer** | Historical trends (1–3 years) + resolution times |
| 🏢 **B2B Agency** | Building-level data + "Verified Peace of Mind" badge for listings |
| 📊 **Enterprise/Investor** | Unlimited searches + exportable PDF reports |

---

## 7. Language & Localization

| Phase | Language |
|---|---|
| **v1 (MVP)** | English only |
| **v2** | English + Arabic (RTL support via Next.js i18n) |

> Architecture must be i18n-ready from day one (string externalization, RTL layout support).

---

## 8. Pages & Navigation (MVP)

```
/ (Home)
  └── Search bar (all 4 methods)
  └── Featured areas (high/low score highlights)

/results/[location]
  └── Legal Health Score Dashboard
  └── Score breakdown + comparison + trend

/map
  └── Interactive Abu Dhabi zone map

/auth/login
/auth/signup
/auth/email-capture (non-registered flow)

/dashboard (logged-in users)
  └── Saved searches
  └── Personal reports
```

---

## 9. Data Flow

```
data.abudhabi API  ──┐
ADJD web scraper   ──┼──▶  Daily Cron (2AM GST)  ──▶  MongoDB Atlas (raw)
DARI web scraper   ──┘                                        │
                                                              ▼
                                                   Score Computation Engine
                                                         (normalizer)
                                                              │
                                                              ▼
                                                    MongoDB Atlas (scores)
                                                              │
                                                              ▼
                                               Next.js Server-Side Rendering
                                                              │
                                                              ▼
                                                       User Dashboard
```

---

## 10. MVP Scope Boundaries

### ✅ In Scope (v1)
- Search by all 4 methods
- Full Legal Health Score dashboard
- User accounts + email capture
- Automated ADJD data pipeline
- English UI
- Interactive map
- Free access to all features

### 🚫 Out of Scope (v1)
- Arabic language support
- Paid tiers / payment processing
- Mobile app
- B2B agency badge system
- PDF report export
- Push/email notifications

---

## 11. Open Questions

| # | Question | Status |
|---|---|---|
| 1 | ADJD formal data partnership — has outreach started? | 📞 Action: Call 800 599 600 |
| 2 | How is the 0–100 Peace of Mind Score formula defined? | ❓ To design before build |
| 3 | Which map provider — Mapbox (feature-rich) or Leaflet (free/open)? | ❓ To decide |
| 4 | What social login providers for auth (Google / Apple / Email only)? | ❓ To decide |

## 12. Data Investigation Summary — CLOSED ✅

### Final Verdict
> All public Abu Dhabi data sources provide aggregate totals only. No neighborhood-level dispute data is publicly available. **MVP launches with realistic seeded data.**

| Source | Investigated | Result |
|---|---|---|
| **ADJD adjd.gov.ae** | ✅ | Aggregate only, no API, no geographic detail |
| **data.abudhabi** (DKAN) | ✅ | Has REST API + CSV downloads, but aggregate totals only |
| **Dataset 032e15cc** | ✅ | Prosecution/Police Reports — wrong category, not rental disputes |
| **DARI (dari.ae)** | ✅ | Real estate market prices, no dispute/legal data |
| **ADREC** | ✅ | PDF market reports, not machine-readable |
| **Bayanat.ae** | ✅ | No ADJD judicial datasets found |

### Next Actions
1. 📞 **Contact ADJD** via 800 599 600 for formal data-sharing agreement
2. 🔨 **Begin MVP build** — Next.js scaffold + seed data + score engine
3. 📈 **Define score formula** before starting the scoring engine

---

*Document version: 1.2 (Final) | Created: August 2026 | Data investigation closed — MVP build approved*
