# Haqqie — Task Backlog

> Stack: Next.js 14 · TypeScript · MongoDB Atlas · NextAuth.js v5 · Leaflet.js · Recharts · Vercel
> Each task is scoped to one session and is self-contained.

---

## 1. Project Scaffold
**Goal:** Create an empty Next.js 14 + TypeScript project with one passing test.
**Description:** Initialise the Next.js app with the App Router, TypeScript, and ESLint. Add Vitest (or Jest) and write a single smoke test that asserts `1 + 1 === 2` — the goal is a green CI baseline, not real coverage. Commit the result with a `README.md` stub that names the project and lists the run commands.

---

## 2. Design Tokens & Global CSS
**Goal:** Establish the visual foundation — colour palette, typography, spacing, and base reset.
**Description:** Create `src/styles/tokens.css` with CSS custom properties for colours, font sizes, spacing scale, border radii, and shadows. Create `src/styles/globals.css` that imports the tokens, resets the browser defaults, and sets the base font to a Google Font (e.g. Inter). No components yet — just the raw design system that every future task will consume.

---

## 3. MongoDB Connection Singleton
**Goal:** Wire up a reusable Mongoose connection that works in the Next.js serverless environment.
**Description:** Create `src/lib/db/mongoose.ts` that opens a single Mongoose connection per process and caches it to survive hot-reload in development. Read `MONGODB_URI` from environment variables and throw a clear error if it is missing. Add a `.env.local.example` file listing every required variable so future contributors know what to create.

---

## 4. Mongoose Models
**Goal:** Define TypeScript-typed Mongoose schemas for all five database collections.
**Description:** Create one file per model under `src/lib/db/models/`: `DisputeStat`, `Score`, `Location`, `User`, and `SavedSearch`. Each file should export the Mongoose model and a matching TypeScript interface. Base the field names and types exactly on the schemas in `architecture.md` section 4.1. No data is written in this task.

---

## 5. Neighbourhood Seed Data (JSON)
**Goal:** Produce a realistic JSON dataset for all 20 Abu Dhabi neighbourhoods.
**Description:** Create `scripts/seed-data.json` containing one record per neighbourhood as specified in the project scope (Abu Dhabi City × 10, Al Ain × 5, Al Dhafra × 5). Every record must include all fields from the `DisputeStat` schema with `source: "seed"`, plus approximate lat/lng coordinates for the map pin. Values should be internally consistent (e.g. higher dispute volumes correlate with lower peace-of-mind scores).

---

## 6. Seed Script
**Goal:** Write a one-command script that loads the JSON seed data into MongoDB and computes initial scores.
**Description:** Create `scripts/seed.ts` that connects to MongoDB, drops and re-creates the `dispute_stats` and `locations` collections from `seed-data.json`, then calls the scoring engine (Task 7) to populate the `scores` collection. The script should be runnable via `npx tsx scripts/seed.ts` and log progress to the console. Add a `seed` entry to `package.json` scripts.

---

## 7. Score Computation Engine
**Goal:** Implement the Peace of Mind Score formula as a pure, unit-tested function.
**Description:** Create `src/lib/scoring/engine.ts` that exports a `computeScore(stat: DisputeStat): number` function implementing the weighted normalisation formula from `architecture.md` section 5. Write unit tests covering the boundary cases: a record with maximum disputes scores near 0, a record with no disputes scores near 100, and the Abu Dhabi average record scores near 50. No database calls inside the engine — it is a pure function.

---

## 8. `GET /api/locations` Route
**Goal:** Expose a JSON endpoint that returns all neighbourhood reference records.
**Description:** Create `src/app/api/locations/route.ts` that queries the `locations` collection and returns a JSON array. Support an optional `?region=` query parameter to filter by "Abu Dhabi City", "Al Ain", or "Al Dhafra". Return a 500 with a structured error body if the database is unreachable. No auth required — this endpoint is public.

---

## 9. `GET /api/search` Route
**Goal:** Implement a single search endpoint that handles all four entry-point methods.
**Description:** Create `src/app/api/search/route.ts` accepting a `?q=` query string and an optional `?method=name|type|registration` parameter. The route should match against neighbourhood name, building type, and property registration number fields in the `locations` collection. Return an array of matching location objects (name, region, peaceOfMindScore, coordinates). Unrecognised queries return an empty array, not an error.

---

## 10. `GET /api/scores/[location]` Route
**Goal:** Return the full score dashboard data for a single neighbourhood.
**Description:** Create `src/app/api/scores/[location]/route.ts` where `[location]` is the URL-encoded neighbourhood name. The response should include the current `peaceOfMindScore`, the raw metric breakdown (disputeVolume, avgResolutionDays, disputeGrowthRate), the Abu Dhabi average values for comparison, and trend data for the past three years if available. Return a 404 with a JSON body if the location is not found.

---

## 11. `POST /api/pipeline` Route
**Goal:** Create a protected internal endpoint that triggers a score recompute for all locations.
**Description:** Create `src/app/api/pipeline/route.ts` that iterates over all `dispute_stats` records, calls the scoring engine, and upserts the results into the `scores` collection. Protect the route with a shared secret header (`X-Pipeline-Secret`) checked against an environment variable — reject requests missing or mismatching the secret with a 401. Log a count of updated records to the console.

---

## 12. NextAuth.js Setup
**Goal:** Configure authentication with Google OAuth and Magic Link (email) providers.
**Description:** Create `src/lib/auth/config.ts` with the NextAuth configuration object exporting both providers. Create the `src/app/api/auth/[...nextauth]/route.ts` handler. Add a `NEXTAUTH_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and SMTP variables to `.env.local.example`. Write a brief note in `_docs/auth-setup.md` on how to obtain Google OAuth credentials for local development.

---

## 13. Login & Signup Pages
**Goal:** Build the sign-in UI with Google and magic-link options.
**Description:** Create `src/app/(auth)/login/page.tsx` rendering a page with a "Continue with Google" button and an email input for magic link. Create `src/app/(auth)/signup/page.tsx` that reuses the same UI with a "Create account" heading. Both pages should use CSS Modules and match the design tokens from Task 2. No custom form handling — delegate entirely to NextAuth's `signIn()` function.

---

## 14. Email Capture Page
**Goal:** Build a lightweight email-only collection page for non-registered visitors.
**Description:** Create `src/app/(auth)/email-capture/page.tsx` with a single email input and a "Notify me" submit button. On submit, call a server action that stores just the email in the `users` collection with `role: "subscriber"` and no full account. Show a confirmation message on success. This page is linked from the results page when an unauthenticated user tries to save a search.

---

## 15. Home Page
**Goal:** Build the landing page with a search bar and a featured-areas section.
**Description:** Create `src/app/(public)/page.tsx` as a server component that fetches the six highest and lowest scoring neighbourhoods from `/api/scores` at render time (SSR). Render a `SearchBar` component (stub is fine) above a grid of featured area cards showing the neighbourhood name, region, and peace-of-mind score badge. Apply the design tokens — this is the first-impression page, so visual polish matters.

---

## 16. Search Bar Component
**Goal:** Build the multi-method search input used on the home and map pages.
**Description:** Create `src/components/SearchBar/` with a text input that fires a debounced call to `/api/search?q=` as the user types and renders a dropdown of matching results. Each result links to `/results/[location]`. Support keyboard navigation (arrow keys + Enter). Export the component with a `placeholder` prop so it can be reused in different contexts.

---

## 17. Results Page (SSR)
**Goal:** Build the Legal Health Score dashboard page for a single neighbourhood.
**Description:** Create `src/app/(public)/results/[location]/page.tsx` as a server component. Fetch the score data from `/api/scores/[location]` server-side and pass it as props to client-side chart components. Set the page `<title>` and `<meta name="description">` dynamically using Next.js `generateMetadata`. Return a styled 404 page if the location is not found.

---

## 18. ScoreDashboard Component
**Goal:** Render the Peace of Mind Score and its metric breakdown.
**Description:** Create `src/components/ScoreDashboard/` with a large circular or arc score display (0–100) and three metric rows beneath it: dispute volume, average resolution days, and growth rate. Each metric row shows the neighbourhood value alongside the Abu Dhabi average in a subtle comparison style. Use only CSS (no chart library) — Recharts is reserved for the trend line.

---

## 19. TrendChart Component
**Goal:** Render a line chart showing the Peace of Mind Score over 1–3 years.
**Description:** Create `src/components/TrendChart/` using Recharts `LineChart`. The component accepts a `data` prop of `{ year: number; score: number }[]` and renders a responsive line chart with year labels on the X-axis. Mark the most recent point with a dot and tooltip. Wrap the Recharts component in `'use client'` since Recharts is a browser-only library.

---

## 20. ComparisonBar Component
**Goal:** Visually compare a neighbourhood metric against the Abu Dhabi city average.
**Description:** Create `src/components/ComparisonBar/` that accepts a `value`, `average`, and `label` prop and renders a horizontal bar showing both values on the same scale. Colour-code the neighbourhood bar: green if better than average, amber if close, red if worse. This component is reused three times on the results page (one per metric). Pure CSS, no chart library.

---

## 21. Map Page
**Goal:** Build the interactive Abu Dhabi zone map using Leaflet.
**Description:** Create `src/app/(public)/map/page.tsx` as a thin server wrapper that renders a `MapView` client component. Create `src/components/MapView/` using `react-leaflet` to display pins for all 20 neighbourhoods fetched from `/api/locations`. Clicking a pin shows a small popup with the neighbourhood name and score badge that links to the results page. Use `dynamic(() => import(...), { ssr: false })` to prevent Leaflet's `window` dependency from breaking the server render.

---

## 22. Protected Dashboard Page
**Goal:** Build the logged-in user dashboard showing saved searches.
**Description:** Create `src/app/dashboard/page.tsx` as a server component that reads the session server-side and redirects unauthenticated visitors to `/login`. Fetch the current user's `saved_searches` from the database and render them as a list of location cards (name, score, date saved) with a remove button. An empty state prompts the user to search for a neighbourhood.

---

## 23. Save & Unsave Search Feature
**Goal:** Let logged-in users bookmark a neighbourhood from the results page.
**Description:** Add a "Save" toggle button to the results page. Clicking it calls a server action that upserts or deletes a record in the `saved_searches` collection for the current user and location. The button should reflect the saved state on load (server-rendered) and update optimistically on click. Unauthenticated users who click the button are redirected to the email-capture page.

---

## 24. SEO Meta Tags
**Goal:** Add correct title tags, meta descriptions, and Open Graph tags to every page.
**Description:** Add a `generateMetadata` export to each public page (`/`, `/results/[location]`, `/map`). The home page uses a static tag. The results page generates a dynamic tag using the neighbourhood name and its score (e.g. "Al Reem Island — Peace of Mind Score 74 | Haqqie"). Add a shared `src/lib/seo.ts` helper that constructs the OG image URL and default description to keep the metadata consistent across pages.

---

## 25. Vercel Deployment
**Goal:** Deploy the app to Vercel with all environment variables configured and a passing production build.
**Description:** Connect the GitHub repo to a new Vercel project and add all environment variables from `.env.local.example` via the Vercel dashboard. Confirm the production build passes (`next build` exits 0). Confirm the seed script has been run against the Atlas cluster. Verify the live URL serves the home page with real neighbourhood data and that Google OAuth login completes end-to-end.

---

*Backlog version: 1.0 | August 2026 | 25 tasks*
