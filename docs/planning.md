# QuietRoute planning notes

Dec 19, 2026 · @Steph

**Bounty:** QuietRoute (Codyza) · Find sensory-friendly spaces · React, Accessibility, Maps · 7-day window

**Problem:** People sensitive to noise and crowds struggle to find comfortable public spaces.

**Required features:**

- Community noise-level reports
- Filter by noise and crowd levels
- Report timestamps
- Accessible mobile design

## Stage 1: Problem & users ✅

### Q1: Who is the user?

**Persona 1: Autistic adult**

- Gets overwhelmed by unpredictable noise and crowds
- Wants to know what a place is like *before* going
- Core need: **predictability** (being surprised is part of the problem)
- Mode: plans ahead
- Design impact:
  - Recency matters → timestamps are a key feature
  - App itself must be calm → no flashing, pop-ups, autoplay
  - Specific detail beats a single score → optional note field

**Persona 2: Student**

- Needs a quiet spot to focus, often *right now* (between classes, before exams)
- Situational, not necessarily sensitive to noise
- Mode: decides in the moment
- Design impact:
  - Location / “near me” matters
  - Freshness of reports matters
  - Patterns over time (“usually quiet in the mornings”) → stretch
  - Cares about wifi, outlets, seating → stretch

**Persona 3: Parent / caregiver**

- Planning an outing for a child or loved one who gets overwhelmed
- Trusting other people’s reports on someone else’s behalf, so a bad call is costly
- Mode: plans ahead
- Design impact:
  - Show **report count** as a reliability signal (“Quiet, based on 14 reports”)
  - Supports the “check before going” use case
  - Cares about a quiet corner, restrooms, easy exits → stretch

| Persona | Mode | Key need | Design impact |
| --- | --- | --- | --- |
| Autistic adult | Plans ahead | Predictability | Timestamps, calm UI, detailed notes |
| Student | In the moment | Quiet now, nearby | Location, freshness, patterns over time |
| Parent/caregiver | Plans ahead | Trustworthy info | Report count, reliability signals |

### Q2: What does the first screen show?

- Map only → fails screen-reader users, doesn’t help planners going elsewhere
- List only → accessible, but loses “where things are” and still doesn’t help planners
- **Decision: combine them**

| Screen | Layout |
| --- | --- |
| Desktop | Search on top → list (left) + map (right) |
| Mobile | Search on top → list by default, toggle to map |

- Search bar pinned on top in both views → lets planners look up other areas
- List is the default view → accessible for everyone first
- Text-labeled “Map / List” toggle (not icon-only) → screen readers announce it
- Filters and search carry over between views
- Desktop: hovering a list item highlights its marker, and vice versa
- One responsive layout that switches at a breakpoint (Tailwind)

### Q3: What makes a space comfortable?

| Sense | Factors |
| --- | --- |
| Hearing | Noise level, crowd level, noise from nearby venues and traffic |
| Sight | Bright, harsh, or flickering lights |
| Smell | Strong scents (perfume, cooking, cleaning chemicals, candles) |
| Practical | Wifi, outlets, seating, quiet corner, restrooms, exits |
| Detail | Free-text notes |

- Noise has **sources**: steady traffic hum ≠ sudden jackhammer
  - MVP: capture it in the note field
  - Stretch: quick tags (`traffic`, `music`, `construction`, `machines`)
- Pattern: **tags add detail without making the report form longer**
- Lighting: harsh, cool-white, or flickering fluorescent light is a common trigger; warm, dim light is usually calming

## Stage 2: Scope ✅

**MVP** (Minimum Viable Product) = must ship in the 7 days. **Stretch** = only if the MVP is done early.

Test for each feature: *If this isn’t there, does the app still solve the problem?* No → MVP. Yes → Stretch.

### MVP

| Feature | Why | Serves |
| --- | --- | --- |
| Community noise and crowd reports | Bounty requirement | Everyone |
| Filter by noise and crowd | Bounty requirement | Everyone |
| Report timestamps | Bounty requirement; recency = predictability | Autistic adult |
| Accessible mobile design | Bounty requirement | Everyone |
| Free-text note on reports | Says *what kind* of noise; covers noise from nearby venues | Autistic adult |
| Report count per place | Trust signal; nearly free (already computed for the average) | Parent/caregiver |
| “Near me” distance sort | Quiet *now*, nearby; fallback if location is denied | Student |
| Search bar (own places only) | Look up places away from current location | Planners |
| Tags on reports (one list, grouped) | Detail without a longer form; \~half a day total | Everyone |
| Rate limiting | Invisible spam control (`express-rate-limit`) | App health |
| Honeypot field | Invisible bot trap, hidden from screen readers too | App health |

**Tag groups** (tags describe the place, never the person):

- **Sensory:** harsh lighting · strong scents · traffic · music · construction
- **Study:** wifi · outlets · seating
- **Comfort:** quiet corner · restrooms · easy exits

### Stretch

- User accounts / login (saves 1–2 days; reports stay anonymous)
- Filter by tag (“hide places tagged harsh lighting”)
- Patterns over time (“usually quiet in the mornings”)
- Geocoding search (any address, not just seeded places)

### Not doing

- Puzzle CAPTCHA: hard for screen-reader and low-vision users, stressful for sensory-sensitive users; conflicts with the accessibility requirement

## Stage 3: User stories ✅

Format: **As a** \[persona\], **I want to** \[action\], **so that** \[reason\]. Each story lists its acceptance criteria: the checks that prove it’s done.

### Autistic adult

**US-1: Check a place before going.** As an autistic adult, I want to see a place’s noise level, crowd level, and recent notes, so that I know what to expect before I leave home.

- Place shows average noise (1–5) and crowd (1–5) from recent reports
- Recent reports show their notes and tags
- A place with no reports says “No reports yet” instead of a misleading score

**US-2: Know how fresh the info is.** As an autistic adult, I want to see when each report was made, so that I can judge whether it’s still accurate.

- Every report shows a relative time (“2 hours ago”) inside a `<time dateTime>` element
- Each place shows “Last reported …”
- Newer reports count more in the average than older ones

**US-3: Use a calm app.** As an autistic adult, I want the app itself to be calm and predictable, so that using it doesn’t add to sensory overload.

- Muted color palette, no flashing, no autoplay, no surprise pop-ups
- Respects `prefers-reduced-motion`
- Confirmations appear inline, not as modals

### Student

**US-4: Find quiet places near me.** As a student, I want to sort places by distance from me, so that I can find somewhere quiet before my next class.

- App asks for location permission only when the user taps “Near me”
- If permission is denied, the list still works and a short message explains why distance is missing
- Each place shows its distance

**US-5: Filter by noise and crowd.** As a student, I want to filter places by maximum noise and crowd level, so that I only see places quiet enough to study.

- Separate “max noise” and “max crowd” controls
- Filters update the list and the map together
- Filters stay set when switching between list and map

**US-6: Submit a quick report.** As a student, I want to report a place’s noise and crowd in under 30 seconds, so that I can help others without interrupting my studying.

- Form: noise (1–5), crowd (1–5), optional tags, optional note
- Noise and crowd use labeled radio groups, not sliders
- After submitting, an `aria-live` message confirms it and the place updates

### Parent / caregiver

**US-7: Judge how reliable a rating is.** As a caregiver, I want to see how many reports a rating is based on, so that I can decide whether to trust it for my loved one.

- Each place shows “Based on N reports”
- Wording handles 1 report vs many (“1 report”, “14 reports”)

**US-8: Plan a trip somewhere else.** As a caregiver, I want to search for a place or area, so that I can check it before an outing that isn’t near me.

- Search filters places by name or area
- Search works alongside the noise and crowd filters
- “No places match” message when nothing is found

**US-9: Check practical comforts.** As a caregiver, I want to see tags like restrooms, quiet corner, and easy exits, so that I know the place can handle a hard moment.

- Each place shows its most common tags with counts
- Tags are grouped: Sensory, Study, Comfort

### Accessibility (all personas)

**US-10: Use the app without seeing the map.** As a screen-reader or keyboard user, I want to do everything from the list view, so that the map is never a barrier.

- List view is the default on mobile
- Every action works by keyboard alone, with visible focus
- Map / List toggle is labeled with text, not just an icon

**US-11: Use it comfortably on a phone.** As a mobile user, I want large tap targets and a one-view-at-a-time layout, so that the app is easy to use on a small screen.

- Tap targets at least 44×44px
- Search stays pinned on top in both views
- Layout works at 375px wide with no sideways scrolling

### App health

**US-12: Keep reports trustworthy.** As a user, I want spam reports blocked without extra steps for me, so that ratings stay honest and reporting stays fast.

- Rate limit: 1 report per place per hour and about 10 per hour total per IP
- Hidden honeypot field rejects bot submissions
- No CAPTCHA or login needed

## Stage 4: Data model ✅

Two MongoDB collections: **places** and **reports**. A place has many reports. Scores are calculated from reports, not stored.

### Place

| Field | Type | Notes |
| --- | --- | --- |
| `_id` | ObjectId | Auto |
| `name` | String, required | “Quiet Corner Café” |
| `category` | String enum | cafe, library, park, restaurant, store, other |
| `address` | String | Used by search (US-8) |
| `location` | GeoJSON Point | `{ type: "Point", coordinates: [lng, lat] }`, `2dsphere` index for “near me” (US-4) |
| `createdAt` | Date | Auto (timestamps) |

### Report

| Field | Type | Notes |
| --- | --- | --- |
| `_id` | ObjectId | Auto |
| `placeId` | ObjectId, ref Place, required, indexed | Which place |
| `noise` | Number 1–5, required | 1 = silent, 5 = very loud |
| `crowd` | Number 1–5, required | 1 = empty, 5 = packed |
| `tags` | \[String\] enum | From the fixed tag list (US-9) |
| `note` | String, max 280 chars, optional | “Loud espresso machine” (US-1) |
| `createdAt` | Date | Auto; drives timestamps and recency (US-2) |

### Calculated, not stored

Computed with a MongoDB aggregation when places are fetched:

- `avgNoise`, `avgCrowd`: recency-weighted averages
- `reportCount`: “Based on N reports” (US-7)
- `lastReportedAt`: “Last reported …” (US-2)
- `topTags`: most common tags with counts (US-9)

**Recency weighting:** each report’s weight halves every 48 hours (`weight = 0.5 ^ (ageHours / 48)`). Only reports from the last 30 days count.

**Why calculate instead of store:** no risk of stored totals drifting out of sync with reports. Fine at MVP scale; caching totals on the place is a later optimization.

### Decisions

- **Places are seeded** (about 15 real-looking places from a seed script). Users adding new places = Stretch.
- **No user data stored.** Reports are anonymous; rate limiting runs in memory and saves no IPs.
- **Coordinate order gotcha:** GeoJSON stores `[lng, lat]`; Leaflet expects `[lat, lng]`. Convert in one helper function.

## Stage 5: API design ✅

Express REST API under `/api`, JSON in and out. Four endpoints cover every MVP story.

| Method | Path | Purpose | Stories |
| --- | --- | --- | --- |
| GET | `/api/places` | List places with scores; search, filter, distance sort | US-1, 4, 5, 7, 8 |
| GET | `/api/places/:id` | One place with its recent reports | US-1, 2, 9 |
| POST | `/api/places/:id/reports` | Submit a report | US-6, 12 |
| GET | `/api/health` | Uptime check for the deploy | — |

### GET /api/places

Query params, all optional:

- `q`: search text, matched against name and address (case-insensitive)
- `maxNoise`, `maxCrowd`: 1–5; keeps places at or below the value
- `lat`, `lng`: user’s position; adds `distanceMeters` and sorts nearest first

Rules:

- With `lat`/`lng`: aggregation starts with `$geoNear` (it must be the first stage)
- Without them: sorted by quietest (`avgNoise` ascending), unrated places last
- Places with no reports always show, even while a noise or crowd filter is active. They’re listed after rated places, labeled “No reports yet,” so new places get a chance to be rated

Response `200`:

```json
[
  {
    "_id": "665f...",
    "name": "Quiet Corner Café",
    "category": "cafe",
    "address": "12 Main St",
    "location": { "type": "Point", "coordinates": [-83.21, 34.13] },
    "avgNoise": 1.8,
    "avgCrowd": 2.3,
    "reportCount": 14,
    "lastReportedAt": "2026-12-20T15:02:00.000Z",
    "topTags": [{ "tag": "wifi", "count": 9 }],
    "distanceMeters": 640
  }
]
```

### GET /api/places/:id

Returns the same place fields plus `reports`: the 20 newest, newest first. `404` if the place doesn’t exist; `400` if the id isn’t a valid ObjectId.

### POST /api/places/:id/reports

Request body:

```json
{ "noise": 2, "crowd": 3, "tags": ["wifi", "outlets"], "note": "Espresso machine is loud", "website": "" }
```

- `website` is the honeypot: if it’s filled in, respond `201` but don’t save (bots don’t learn they were caught)
- Validated with **zod**: noise and crowd are integers 1–5; tags must be from the tag list; note ≤ 280 characters

Responses: `201` the saved report · `400` validation error · `404` no such place · `429` rate limited

### Errors

One shape for every error, so the client handles them all the same way:

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Noise must be between 1 and 5", "fields": { "noise": "Must be 1–5" } } }
```

### Rate limits (`express-rate-limit`)

- POST reports: 10 per hour per IP overall
- Same IP + same place: 1 per hour (custom key: `ip + placeId`)
- GET routes: 300 per 15 minutes per IP
- `429` message: “You’ve sent a lot of reports. Please try again in a bit.”

### Shared constants

The tag list and groups live in one file, `shared/tags.js`, imported by both client and server, so the form and the validation never disagree.

## Stage 6: UI & components ✅

Two pages, one shared filter state kept in the URL, and a layout that switches at Tailwind’s `md` breakpoint (768px).

### Pages (React Router)

| Route | Page | Shows |
| --- | --- | --- |
| `/` | HomePage | Search, filters, list + map |
| `/places/:id` | PlaceDetailPage | Scores, tags, reports, report form |

### Component tree

- **App** (router, skip link, `<main>` landmark)
  - **Header**: app name; Map / List toggle (mobile only)
  - **HomePage**
    - **SearchBar**: labeled text input (US-8)
    - **FilterBar**: max noise, max crowd, Near me button (US-4, US-5)
    - **PlaceList**: `<ul>` of PlaceCards; empty and loading states (US-10)
      - **PlaceCard**: name, scores, “Based on N reports”, last reported, distance, top tags
    - **PlaceMap**: react-leaflet map, one marker per place (desktop: always; mobile: when toggled)
  - **PlaceDetailPage**
    - **ScoreSummary**: avg noise, avg crowd, report count, last reported (US-1, US-2, US-7)
    - **TagChips**: top tags, grouped Sensory / Study / Comfort (US-9)
    - **ReportList** → **ReportItem**: scores, tags, note, `<time>` relative timestamp
    - **ReportForm**: two RatingRadioGroups, TagPicker, note, hidden honeypot, submit, `aria-live` status (US-6, US-12)

### Layout

| Screen | Layout |
| --- | --- |
| Mobile (< 768px) | Search and filters pinned on top; list by default; text-labeled Map / List toggle |
| Desktop (≥ 768px) | Search and filters on top; list (about 400px) left, map right; hovering a card highlights its marker |

### State

- **Filters live in the URL** (`?q=library&maxNoise=2&near=1`) using `useSearchParams`. They survive the Map / List toggle, a refresh, and the back button, and a filtered view can be shared as a link.
- **View mode** (list or map, mobile) is local `useState`.
- **Data fetching:** small custom hooks, `usePlaces(filters)` and `usePlace(id)`, each returning `{ data, loading, error }`. Swapping in TanStack Query later = Stretch.
- **Location:** `useGeolocation()` hook, called only when Near me is tapped; returns `{ coords, status: "idle" | "loading" | "denied" | "ready" }`.

### Calm visual design

- Muted slate palette, one soft accent color, text contrast at least 4.5:1
- No animations or transitions by default; nothing moves unless the user acts
- Noise and crowd always shown as **a number plus a word** (“2 · Quiet”), never color alone
- Score words: 1 Silent · 2 Quiet · 3 Moderate · 4 Loud · 5 Very loud (crowd: Empty, Light, Moderate, Busy, Packed)

### Folder structure

```text
quietroute/
├── client/src/
│   ├── api/          fetch wrappers (places.ts)
│   ├── components/   PlaceCard, FilterBar, ReportForm, ...
│   ├── hooks/        usePlaces, usePlace, useGeolocation
│   ├── lib/          geo.ts (lng/lat helper), time.ts (relative time), labels.ts
│   ├── pages/        HomePage, PlaceDetailPage
│   └── types.ts      Place, Report
├── server/src/
│   ├── models/       Place.js, Report.js
│   ├── routes/       places.js
│   ├── middleware/   rateLimit.js, errorHandler.js
│   ├── seed.js
│   └── index.js
├── shared/tags.js    tag list + groups
└── docs/planning.md
```

Note: Vite needs `server.fs.allow: ['..']` in its config to import from `shared/`.

## Stage 7: Accessibility plan ✅

Target: **WCAG 2.2 level AA**, checked with real tests on Day 6, not just intentions. The list view is the complete accessible path; the map is an extra.

### Checklist

| Area | What we do | How we test |
| --- | --- | --- |
| Structure | `<header>`, `<main>`, `<nav>` landmarks; one `<h1>` per page; headings in order; skip link to main content | axe DevTools; NVDA headings list (H key) |
| Keyboard | Every control reachable by Tab; logical order; no keyboard traps; Escape closes anything open | Full run with mouse unplugged |
| Focus | Visible focus ring on everything (`focus-visible:ring-2`); focus moves to the page `<h1>` on route change | Keyboard run |
| Forms | Every input has a `<label>`; ratings are `<fieldset>` + `<legend>` radio groups; errors linked with `aria-describedby` | axe; NVDA reads each field |
| Status messages | Submit success and errors announced through an `aria-live="polite"` region | NVDA announces without moving focus |
| Color | Text contrast ≥ 4.5:1; scores always number + word, never color alone | axe contrast check; grayscale screenshot |
| Touch | Tap targets ≥ 44×44px; no hover-only features | Phone test; Chrome device mode at 375px |
| Motion | No animations by default; respects `prefers-reduced-motion` | Windows “Animation effects” off |
| Zoom | Usable at 200% zoom and at 375px with no sideways scrolling | Browser zoom; device mode |
| Timestamps | `<time dateTime="2026-12-20T15:02:00Z">2 hours ago</time>` | Inspect element; NVDA |
| Map | Container has `aria-label="Map of places"`; markers keyboard-focusable with place names; a note points to the list view | Keyboard run; NVDA |
| Honeypot | Hidden with CSS, `aria-hidden="true"`, `tabIndex={-1}`, `autoComplete="off"` | Not reachable by Tab or NVDA |

### Tools

- **axe DevTools** browser extension: automated scan of every page
- **Lighthouse** (Chrome DevTools): accessibility score target ≥ 95
- **NVDA**: free Windows screen reader for manual testing
- **eslint-plugin-jsx-a11y**: catches problems while coding

### Definition of done

- [ ] axe: zero violations on `/` and `/places/:id`
- [ ] Lighthouse accessibility ≥ 95 on mobile
- [ ] Full flow done keyboard-only: search → filter → open place → submit report
- [ ] Same flow done with NVDA, eyes closed
- [ ] Works at 375px width and at 200% zoom

## Stage 8: 7-day task breakdown ✅

Build order: backend first, then the list, then the map. Each day ends with something working and committed. Deadline: Sat Dec 26 (confirmed on Codyza).

| Day | Date | Focus | Done when |
| --- | --- | --- | --- |
| 1 | Sun Dec 20 | Planning ✅, setup | Both apps run locally; Atlas connected |
| 2 | Mon Dec 21 | API | All 4 endpoints pass manual tests |
| 3 | Tue Dec 22 | List view | Search and filters work from the list |
| 4 | Wed Dec 23 | Place detail + reporting | A report can be submitted and appears |
| 5 | Thu Dec 24 | Map + layout + Near me | Desktop split, mobile toggle, distance sort |
| 6 | Fri Dec 25 | Accessibility pass (light day / buffer) | Stage 7 definition of done met |
| 7 | Sat Dec 26 | Deploy, README, submit | Live URL submitted on Codyza |

### Day 1: Setup

- [ ] Folders created: `client/`, `server/`, `shared/`, `docs/`
- [ ] `planning.md` saved in `docs/`; first commit
- [ ] Vite + React + TypeScript + Tailwind scaffolded in `client/`
- [ ] Express app in `server/` with `/api/health`; `.env` for `MONGODB_URI`; `.gitignore` covers `.env` and `node_modules`
- [ ] MongoDB Atlas free cluster created and connected
- [ ] Vite proxy: `/api` → `http://localhost:3001`

### Day 2: API (US-1, 2, 4–8, 12)

- [ ] `Place` and `Report` models with indexes (`2dsphere`, `placeId`)
- [ ] `shared/tags.js`
- [ ] `seed.js`: about 15 places plus about 60 reports spread over the last 2 weeks
- [ ] `GET /api/places` aggregation: recency weighting, counts, top tags, filters, `$geoNear`
- [ ] `GET /api/places/:id` with 20 newest reports
- [ ] `POST` reports with zod validation, honeypot, rate limits
- [ ] Error handler middleware with the shared error shape
- [ ] Test every endpoint in Thunder Client (VS Code extension)

### Day 3: List view (US-5, 7, 8, 10)

- [ ] `types.ts`, `api/places.ts`, `usePlaces` hook
- [ ] `lib/labels.ts` (number → word) and `lib/time.ts` (relative time)
- [ ] SearchBar, FilterBar, PlaceList, PlaceCard
- [ ] Filters stored in URL search params
- [ ] Loading, empty (“No places match”), and error states

### Day 4: Detail + reporting (US-1, 2, 3, 6, 9)

- [ ] React Router with `/` and `/places/:id`
- [ ] ScoreSummary, TagChips, ReportList, ReportItem with `<time>`
- [ ] ReportForm: radio groups, TagPicker, note with character count, honeypot
- [ ] `aria-live` confirmation; detail refreshes after submit
- [ ] Handle `400` and `429` errors in the form

### Day 5: Map + layout (US-4, 10, 11)

- [ ] PlaceMap with react-leaflet + OpenStreetMap tiles; `lib/geo.ts` converts `[lng, lat]` → `[lat, lng]`
- [ ] Desktop split layout at `md`; card hover highlights marker
- [ ] Mobile Map / List toggle, list by default
- [ ] `useGeolocation` + Near me button, with the denied-permission message

### Day 6: Accessibility pass (light day)

- [ ] Work through the Stage 7 checklist and definition of done
- [ ] Fix anything axe, Lighthouse, or NVDA finds
- [ ] Anything left over from Days 2–5

### Day 7: Ship

- [ ] Deploy API to Render, frontend to Vercel; set `MONGODB_URI` and CORS origin
- [ ] Seed the production database
- [ ] Smoke test on a real phone
- [ ] README: what it is, screenshots, features mapped to requirements, how to run locally, accessibility notes, Stretch roadmap
- [ ] Submit on Codyza

### Git workflow

- Small commits with clear messages (`feat: add report form`, `fix: handle 429 in form`)
- Push to GitHub at the end of every day
- If a day runs over, cut from Stretch, never from the four bounty requirements

## Up next

- All 8 planning stages complete. Next: Day 1 setup.
