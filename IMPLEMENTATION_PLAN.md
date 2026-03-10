# irl-navigator — Implementation Plan

> Living document. Last updated: 2026-03-10.

---

## 1. Project Overview

**irl-navigator** is a route-aware discovery engine for road trips. It answers the compound, multi-dimensional questions that no existing mapping tool handles: *"What's the best sushi within 10 minutes of my route that's open when I'll be passing through, near a Supercharger?"*

### Two Core Design Goals

1. **Beautiful web UI** — A polished, delightful product that people want to use. Not a demo, not an API wrapper. The map is gorgeous, interactions are fluid, and mobile is first-class.
2. **AI-accessible API + MCP server** — Every capability exposed via clean REST endpoints and an MCP server, so AI assistants can use irl-navigator as a native tool. A bot asking "best lunch on my drive to Tahoe" gets a structured, actionable response in seconds.

These goals reinforce each other: the structured data model required for a good API also makes the UI consistent and predictable.

---

## 2. Architecture

### 2.1 System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENTS                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐   │
│  │  Web UI   │  │  Mobile  │  │ AI / Bot  │  │  MCP Client   │  │
│  │ (Next.js) │  │  (PWA)   │  │  (REST)   │  │  (Claude etc) │  │
│  └─────┬─────┘  └────┬─────┘  └─────┬─────┘  └──────┬────────┘  │
└────────┼──────────────┼──────────────┼───────────────┼──────────┘
         │              │              │               │
         └──────────────┴──────┬───────┴───────────────┘
                               │
                    ┌──────────▼──────────┐
                    │    API Gateway       │
                    │    (Next.js API +    │
                    │     MCP Server)      │
                    └──────────┬──────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
  ┌──────▼──────┐   ┌─────────▼────────┐   ┌───────▼───────┐
  │   Query     │   │   Route Engine    │   │   POI Engine  │
  │   Parser    │   │                   │   │               │
  │  (Claude)   │   │ - Route geometry  │   │ - Corridor    │
  │             │   │ - Corridor build  │   │   search      │
  │ NL → struct │   │ - Multi-stop opt  │   │ - Scoring     │
  │             │   │ - ETA calc        │   │ - Filtering   │
  └──────┬──────┘   └────────┬──────────┘   └───────┬───────┘
         │                   │                      │
         └───────────┬───────┴──────────────────────┘
                     │
         ┌───────────▼───────────┐
         │     Data Layer        │
         │                       │
         │  ┌─────────────────┐  │
         │  │ PostgreSQL +    │  │
         │  │ PostGIS +       │  │
         │  │ pgvector        │  │
         │  └─────────────────┘  │
         │  ┌─────────────────┐  │
         │  │ Redis           │  │
         │  │ (cache + queue) │  │
         │  └─────────────────┘  │
         └───────────┬───────────┘
                     │
         ┌───────────▼───────────┐
         │  External APIs        │
         │  Google Maps/Places   │
         │  OpenChargeMap        │
         │  Yelp Fusion          │
         │  Weather APIs         │
         └───────────────────────┘
```

### 2.2 Backend Services

The backend is a **monolith-first** architecture inside a Next.js app with API routes, plus a separate Python service for compute-heavy work (route optimization, vector search, spatial queries). This avoids premature microservice complexity while keeping the door open for extraction later.

| Service | Runtime | Responsibility |
|---|---|---|
| **Next.js API Routes** | Node.js | REST API, MCP server, WebSocket streaming, auth, session management, BFF for the frontend |
| **Compute Service** | Python (FastAPI) | Route optimization, corridor geometry (PostGIS queries), scoring/ranking, LLM query parsing, vector similarity search |
| **Worker** | Python (Celery via Redis) | Background data ingestion, cache warming, periodic external API sync |

**Why split Node.js + Python?** Next.js gives us the fastest path to a beautiful, SSR-capable frontend with API routes as the BFF. Python gives us PostGIS integration (via SQLAlchemy + GeoAlchemy2), the best geo/spatial libraries (Shapely, GeoPandas), and native Claude SDK support for query parsing. The Compute Service is called from Next.js API routes via internal HTTP.

### 2.3 Database Design

#### PostgreSQL + PostGIS + pgvector

One database, three capabilities: relational data, spatial queries, and vector similarity search.

```sql
-- Core tables

CREATE TABLE routes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID REFERENCES users(id),
    origin_name     TEXT NOT NULL,
    origin_point    GEOGRAPHY(POINT, 4326) NOT NULL,
    dest_name       TEXT NOT NULL,
    dest_point      GEOGRAPHY(POINT, 4326) NOT NULL,
    polyline        GEOGRAPHY(LINESTRING, 4326) NOT NULL,
    corridor        GEOGRAPHY(POLYGON, 4326),  -- buffered polyline
    distance_m      INTEGER,
    duration_s      INTEGER,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    metadata        JSONB  -- vehicle type, preferences, raw API response
);

CREATE TABLE pois (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    external_id     TEXT,           -- Google place_id, Yelp biz_id, etc.
    source          TEXT NOT NULL,  -- 'google', 'yelp', 'openchargemp', etc.
    name            TEXT NOT NULL,
    location        GEOGRAPHY(POINT, 4326) NOT NULL,
    category        TEXT[] NOT NULL, -- normalized categories
    subcategories   TEXT[],
    rating          NUMERIC(3,2),
    review_count    INTEGER,
    price_level     SMALLINT,       -- 1-4
    hours           JSONB,          -- structured hours by day
    phone           TEXT,
    website         TEXT,
    address         TEXT,
    metadata        JSONB,          -- source-specific data (charger type, fuel price, etc.)
    embedding       vector(1536),   -- pgvector: review/description embedding
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(external_id, source)
);

CREATE TABLE poi_reviews (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    poi_id          UUID REFERENCES pois(id) ON DELETE CASCADE,
    source          TEXT NOT NULL,
    author          TEXT,
    rating          NUMERIC(3,2),
    text            TEXT,
    created_at      TIMESTAMPTZ,
    embedding       vector(1536),   -- for semantic search over review text
    fetched_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE trips (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID REFERENCES users(id),
    route_id        UUID REFERENCES routes(id),
    title           TEXT,
    status          TEXT DEFAULT 'draft', -- draft, planned, active, completed
    departure_at    TIMESTAMPTZ,
    preferences     JSONB,  -- detour budget, category weights, etc.
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE trip_stops (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id         UUID REFERENCES trips(id) ON DELETE CASCADE,
    poi_id          UUID REFERENCES pois(id),
    position        SMALLINT NOT NULL,  -- order in itinerary
    arrival_est     TIMESTAMPTZ,
    duration_min    SMALLINT DEFAULT 30,
    detour_s        INTEGER,            -- seconds added to trip
    notes           TEXT,
    status          TEXT DEFAULT 'planned' -- planned, visited, skipped
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT UNIQUE,
    name            TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE user_profiles (
    user_id         UUID PRIMARY KEY REFERENCES users(id),
    vehicle         JSONB,   -- {type, make, model, year, fuel, range_miles}
    dietary         TEXT[],  -- vegetarian, vegan, gluten-free, etc.
    travel_style    TEXT[],  -- foodie, scenic, efficiency, photographer
    companions      JSONB,   -- {kids: [{age}], pets: [{type, size}]}
    preferences     JSONB    -- default detour budget, price sensitivity, etc.
);

-- Spatial indexes
CREATE INDEX idx_pois_location ON pois USING GIST (location);
CREATE INDEX idx_routes_corridor ON routes USING GIST (corridor);
CREATE INDEX idx_routes_polyline ON routes USING GIST (polyline);

-- Vector indexes
CREATE INDEX idx_pois_embedding ON pois USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
CREATE INDEX idx_reviews_embedding ON poi_reviews USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);

-- Category and rating indexes
CREATE INDEX idx_pois_category ON pois USING GIN (category);
CREATE INDEX idx_pois_rating ON pois (rating DESC NULLS LAST);
```

#### Redis

Used for three things:

1. **Response caching** — Route computations, POI search results, scored results. Keyed by normalized query hash. TTL: 1 hour for routes, 15 min for scored results.
2. **Real-time data caching** — Charger availability (5 min TTL), fuel prices (6 hr), business hours (24 hr), weather (1 hr).
3. **Task queue** — Celery broker for background workers.

### 2.4 API Design

#### REST Endpoints

All endpoints return JSON. Auth via Bearer token (JWT).

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/query` | Natural language query → structured results |
| `POST` | `/api/routes` | Create a route (origin + destination + options) |
| `GET` | `/api/routes/:id` | Get route details + geometry |
| `POST` | `/api/routes/:id/corridor-search` | Search POIs within route corridor |
| `POST` | `/api/routes/:id/optimize` | Optimize multi-stop ordering |
| `GET` | `/api/pois/:id` | Get POI details |
| `GET` | `/api/pois/search` | Search POIs by location/category/text |
| `POST` | `/api/trips` | Create a trip (route + stops) |
| `GET` | `/api/trips/:id` | Get trip details |
| `PUT` | `/api/trips/:id/stops` | Update trip stops (reorder, add, remove) |
| `GET` | `/api/user/profile` | Get user profile + preferences |
| `PUT` | `/api/user/profile` | Update profile |
| `WS` | `/api/ws/route-stream` | WebSocket for streaming route computation |

#### MCP Server

Runs as a separate process (or embedded in the Node.js server via `@modelcontextprotocol/sdk`). Exposes these tools:

| Tool | Description | Key Inputs |
|---|---|---|
| `plan_route` | Create a route between two points | `origin`, `destination`, `vehicle_type?`, `departure_time?` |
| `search_along_route` | Find POIs along an existing route | `route_id`, `categories`, `max_detour_min?`, `min_rating?`, `corridor_width_mi?` |
| `natural_language_query` | Full NL query processing | `query` (plain text), `user_context?` |
| `get_poi_details` | Get full details for a POI | `poi_id` |
| `optimize_stops` | Optimize ordering of multiple stops | `route_id`, `stop_ids[]` |
| `build_trip` | Create a trip with suggested stops | `origin`, `destination`, `stop_types[]`, `preferences?` |
| `get_trip` | Retrieve a saved trip | `trip_id` |

Each tool returns structured JSON that LLMs can parse directly. The MCP server also exposes **resources** (user profile, saved trips) and **prompts** (trip planning template).

### 2.5 Frontend Architecture

```
Next.js 15 App Router
├── app/
│   ├── layout.tsx              # Root layout, global providers
│   ├── page.tsx                # Landing / query entry
│   ├── trip/
│   │   ├── new/page.tsx        # Trip planning (wizard + NL)
│   │   ├── [id]/page.tsx       # Trip view + itinerary
│   │   └── [id]/edit/page.tsx  # Itinerary builder
│   ├── explore/page.tsx        # Map-first exploration
│   ├── profile/page.tsx        # User profile + preferences
│   └── api/                    # API routes (BFF)
├── components/
│   ├── map/                    # Map components (Mapbox GL)
│   ├── trip/                   # Trip-related components
│   ├── poi/                    # POI cards, details, reviews
│   ├── query/                  # Query box, wizard steps
│   └── ui/                     # Design system primitives
├── lib/
│   ├── api.ts                  # API client
│   ├── map.ts                  # Map utilities
│   └── stores/                 # Zustand stores
└── styles/
    └── globals.css             # Tailwind + custom design tokens
```

**State management:** Zustand for client state (map viewport, UI state, active filters). Server state via React Query (TanStack Query) for API data with caching and background refetch.

**Map rendering:** Mapbox GL JS. Chosen over alternatives because: custom styling for a beautiful map, excellent performance with large marker sets (via clustering), built-in terrain/3D, great React wrapper (`react-map-gl`), and the Optimization API for multi-stop route solving.

### 2.6 Data Pipeline

```
External APIs  →  Ingestion Workers  →  Normalize  →  PostGIS + pgvector
                  (Celery tasks)        (unified      (spatial index +
                                         POI schema)   embeddings)
```

**Ingestion strategy:**

1. **On-demand** — When a user searches a corridor, fetch POIs for that area from external APIs if not cached. Cache the results.
2. **Background refresh** — Celery workers periodically refresh stale data. Priority based on usage frequency (popular corridors refreshed more often).
3. **Real-time** — Charger availability, fuel prices fetched at query time with short TTL caching.

**Normalization** — All external POI data is mapped to the unified `pois` schema. Category mapping tables translate Google categories, Yelp categories, etc. to a common taxonomy.

---

## 3. Tech Stack Decisions

| Layer | Choice | Rationale |
|---|---|---|
| **Frontend framework** | **Next.js 15** (App Router) | SSR for fast initial load, API routes as BFF, excellent DX, huge ecosystem. App Router for streaming + suspense. |
| **Styling** | **Tailwind CSS + Radix UI + Framer Motion** | Tailwind for rapid, consistent styling. Radix for accessible, unstyled primitives (dialogs, dropdowns, etc.). Framer Motion for fluid animations (route drawing, panel transitions, card reveals). |
| **Map library** | **Mapbox GL JS** via `react-map-gl` | Most beautiful default styles, best custom styling, clustering, 3D terrain, route animation. The Mapbox "Navigation" style is gorgeous out of the box. Mapbox Directions + Optimization APIs reduce backend complexity. |
| **State management** | **Zustand** (client) + **TanStack Query** (server) | Zustand is minimal and fast for UI state. TanStack Query handles caching, deduplication, and background refetch for API data. |
| **Compute backend** | **Python 3.12 + FastAPI** | Best-in-class for geo (Shapely, GeoAlchemy2), ML (embeddings), and Claude SDK integration. FastAPI for async performance and auto-generated OpenAPI docs. |
| **Database** | **PostgreSQL 16 + PostGIS 3.4 + pgvector** | One database for relational, spatial, and vector search. pgvector avoids a separate vector DB. PostGIS `ST_DWithin`, `ST_Buffer`, `ST_Intersects` are the core corridor search primitives. |
| **Cache/Queue** | **Redis 7** | Caching with per-key TTL + Celery broker. Single dependency for both. |
| **LLM** | **Claude API** (claude-sonnet-4-6) | Query parsing, result summarization, conversational follow-up. Sonnet for speed/cost on high-volume query parsing; Opus available for complex multi-step planning. |
| **Embeddings** | **Voyage AI** (voyage-3) | High-quality embeddings for semantic POI matching. 1536 dimensions, good price/performance. |
| **MCP server** | **@modelcontextprotocol/sdk** (TypeScript) | Runs in the Node.js process alongside Next.js API routes. Native MCP protocol support. |
| **Auth** | **NextAuth.js v5** | Email magic link + Google OAuth. Simple, well-integrated with Next.js. |
| **Deployment** | **Docker Compose** (dev) → **Railway or Fly.io** (prod) | Simple deployment. Railway handles Postgres + Redis. Fly.io for edge deployment if latency matters. No Kubernetes until proven necessary. |
| **Monorepo** | **Turborepo** | Manages the Next.js app + Python compute service + shared types. |

---

## 4. Phased Build Plan

### Phase 1: Core Route + Discovery Engine

**Goal:** A user can enter an origin and destination, see the route on a beautiful map, and discover POIs along the corridor.

**Deliverables:**
- [ ] Project scaffolding (Next.js + FastAPI + Docker Compose + Postgres/PostGIS/pgvector + Redis)
- [ ] Route creation via Mapbox Directions API → store polyline in PostGIS
- [ ] Corridor construction (ST_Buffer on route polyline, configurable width)
- [ ] POI search within corridor via Google Places API (on-demand fetch + cache in PostGIS)
- [ ] POI display on map with clustering, category icons, and info popups
- [ ] Basic scoring: sort by rating × relevance, penalize by detour distance
- [ ] Beautiful map UI: Mapbox custom style, smooth route animation, responsive sidebar with POI cards
- [ ] Corridor width slider, category toggles, minimum rating filter
- [ ] REST API: `POST /api/routes`, `GET /api/routes/:id`, `POST /api/routes/:id/corridor-search`

**Dependencies:** None (foundational phase).
**Complexity:** Large.
**Demoable at end:** Enter "San Francisco" → "Lake Tahoe", see route on a gorgeous map, browse restaurants/chargers/gas stations along the corridor, filter by category and rating, click POIs to see details.

---

### Phase 2: Natural Language Query + Trip Building

**Goal:** Users can describe what they want in plain English and build a saved itinerary.

**Deliverables:**
- [ ] LLM query parsing: NL text → structured intent (Claude API with tool use for extraction)
- [ ] Natural language query box in the UI with streaming response
- [ ] Conversational follow-up ("actually, make it Sunday", "what about Mexican food instead?")
- [ ] Trip model: save route + selected stops as an itinerary
- [ ] Itinerary builder UI: drag-and-drop stop reorder, time estimates, detour costs
- [ ] Multi-stop route optimization (greedy with local refinement via Mapbox Optimization API)
- [ ] "Swap this stop" and "Add a stop like this" actions
- [ ] REST API: `POST /api/query`, `POST /api/trips`, `PUT /api/trips/:id/stops`
- [ ] Auth: sign in with email magic link or Google OAuth, save trips to account

**Dependencies:** Phase 1 (route + POI infrastructure).
**Complexity:** Large.
**Demoable at end:** Type *"Driving from SF to Tahoe, need to charge my Tesla, want great tacos near the charger"* → see parsed results on the map, select stops, build and save an itinerary with time estimates.

---

### Phase 3: AI/Bot Interface + MCP Server

**Goal:** AI assistants can use irl-navigator as a tool via REST API and MCP.

**Deliverables:**
- [ ] OpenAPI spec for all REST endpoints (auto-generated from FastAPI + Next.js routes)
- [ ] MCP server implementation: `plan_route`, `search_along_route`, `natural_language_query`, `get_poi_details`, `optimize_stops`, `build_trip`, `get_trip` tools
- [ ] MCP resource exposure: user profile, saved trips, recent routes
- [ ] WebSocket endpoint for streaming long-running route computations
- [ ] Structured response schemas optimized for LLM consumption (clear field names, enum values, nested but not deep)
- [ ] API key authentication for bot access (separate from user auth)
- [ ] Rate limiting per API key
- [ ] Example integration: Claude Desktop using irl-navigator MCP server

**Dependencies:** Phase 2 (query parsing, trip model).
**Complexity:** Medium.
**Demoable at end:** Ask Claude *"What's the best lunch spot on my drive to Tahoe?"* and get a structured answer sourced from irl-navigator. Full MCP tool integration working in Claude Desktop.

---

### Phase 4: Semantic Search + Richer Data

**Goal:** "Find a cozy cafe with great pour-over" works via semantic matching, not just category filters. More data sources.

**Deliverables:**
- [ ] Embed POI descriptions + review text via Voyage AI → store in pgvector
- [ ] Semantic search endpoint: query embedding vs. POI/review embeddings
- [ ] Integrate semantic scores into the composite ranking algorithm
- [ ] Yelp Fusion API integration (richer review data, especially for restaurants)
- [ ] OpenChargeMap integration (EV charger details, connector types)
- [ ] GasBuddy/fuel price integration
- [ ] Weather API integration (conditions along route at estimated arrival times)
- [ ] Background data ingestion workers (Celery tasks for periodic refresh)
- [ ] Cache strategy per data type (TTLs as specified in README)

**Dependencies:** Phase 1 (PostGIS + pgvector), Phase 2 (query parsing benefits from semantic search).
**Complexity:** Medium.
**Demoable at end:** Nuanced queries like *"cozy place with good vibes and pour-over coffee"* return semantically relevant results. EV charger availability is live. Fuel prices are current.

---

### Phase 5: Personalization + User Profiles

**Goal:** The system knows your vehicle, dietary preferences, and travel style — reducing input per query.

**Deliverables:**
- [ ] User profile UI: vehicle, dietary, travel style, companions, defaults
- [ ] Profile-aware query parsing (LLM receives profile context)
- [ ] Profile-aware scoring (boost results matching user preferences)
- [ ] "Detour budget" as a first-class concept: global and per-category sliders
- [ ] Trip history: past trips, favorite stops, personal notes
- [ ] Preference learning: implicit signals from trip history (which stops were visited vs. skipped)

**Dependencies:** Phase 2 (auth + trips), Phase 4 (richer data makes personalization more impactful).
**Complexity:** Medium.
**Demoable at end:** Set up profile as "Tesla Model 3, vegetarian, foodie, traveling with dog" → "Drive to Tahoe" already knows to find Superchargers near good vegetarian food with dog-friendly outdoor seating.

---

### Phase 6: Social + Sharing Features

**Goal:** Trips become shareable artifacts. Community-curated routes emerge.

**Deliverables:**
- [ ] Share trip as public link with map, stops, and mini-reviews
- [ ] "Remix" a shared trip: fork and modify for your preferences
- [ ] Trip export: Google Maps directions link, Apple Maps link, GPX file
- [ ] Collaborative trip planning: shared workspace, multiple editors
- [ ] Community routes: browse popular itineraries for common corridors
- [ ] Trip reports: rate stops after visiting, leave notes for future travelers

**Dependencies:** Phase 5 (user profiles), Phase 2 (trip model).
**Complexity:** Medium.
**Demoable at end:** Share your SF→Tahoe trip link with a friend. They remix it for their preferences. Browse "Popular SF to Tahoe routes" with community ratings.

---

### Phase 7: Offline + PWA

**Goal:** The app works on a phone with poor connectivity during an active road trip.

**Deliverables:**
- [ ] PWA manifest + service worker
- [ ] Pre-download trip data before departure (route geometry, POI details, map tiles)
- [ ] Offline itinerary view with all stop details
- [ ] Sync on reconnect (refresh real-time data)
- [ ] Push notifications: "Your next stop is in 15 minutes" (via service worker)

**Dependencies:** Phase 2 (trips), Phase 5 (personalization makes pre-download smarter).
**Complexity:** Medium.
**Demoable at end:** Start a trip in the app, turn on airplane mode, still see your full itinerary with maps and stop details.

---

## 5. Web UI — Key Screens and User Flows

### Design Language

- **Dark map, light panels.** The map uses a dark, high-contrast Mapbox style (custom variant of `mapbox://styles/mapbox/dark-v11`). Sidebars and overlays are light with subtle transparency/blur. This creates visual hierarchy: the map is immersive, UI panels float above it.
- **Typography:** Inter for UI, plus a display face (Fraunces or similar) for trip titles and hero moments.
- **Color palette:** Route line in vivid blue (#3B82F6). POI category colors: food (orange), fuel/charging (green), shopping (purple), attractions (pink). Dark backgrounds (#0F172A), light panels (#FFFFFF with backdrop-blur).
- **Motion:** Route draws onto the map with an animated stroke. POI markers pop in with staggered spring animations. Panel transitions slide and fade. Everything feels alive but not distracting.
- **Mobile-first:** Every screen works on a 375px viewport. The map is fullscreen on mobile with a bottom sheet for results.

### Screen: Home / Query Entry

The landing screen is a fullscreen map with a prominent search box at the top center.

```
┌──────────────────────────────────────────────┐
│                                              │
│   ┌──────────────────────────────────────┐   │
│   │  Where are you headed?               │   │
│   │  "SF to Tahoe, need tacos + charger" │   │
│   └──────────────────────────────────────┘   │
│                                              │
│              [ Beautiful Map ]                │
│                                              │
│                                              │
│   ┌────────┐  ┌────────┐  ┌────────────┐    │
│   │ Recent │  │ Popular│  │ Plan a Trip│    │
│   │ Trips  │  │ Routes │  │  (Wizard)  │    │
│   └────────┘  └────────┘  └────────────┘    │
│                                              │
└──────────────────────────────────────────────┘
```

- The query box accepts natural language. On submit, it streams the parsed intent back to the user ("Got it — SF to Tahoe, Tesla Supercharger + tacos nearby") and transitions to the route view.
- Quick-start cards below: recent trips, popular routes, or the guided wizard.

### Screen: Route Explorer

After a route is computed, this is the main interaction screen.

```
┌──────────────────────────────────────────────┐
│ ┌─────────────────────┐                      │
│ │ SF → Lake Tahoe     │                      │
│ │ 3h 12m · 187 mi     │   [ Map with route  │
│ │                     │     + POI markers ]  │
│ │ ┌─────────────────┐ │                      │
│ │ │ 🔍 Filter       │ │                      │
│ │ │ Corridor: ■■■□□ │ │          ★ ★        │
│ │ │ ☑ Food ☑ Charge │ │       ★     ★       │
│ │ │ ☐ Gas  ☐ Shop   │ │    ────────────      │
│ │ │ Min rating: 4.0+ │ │      ★   ★         │
│ │ └─────────────────┘ │                      │
│ │                     │                      │
│ │ ┌─────────────────┐ │                      │
│ │ │ Mikuni Sushi    │ │                      │
│ │ │ ★ 4.6 (2,341)   │ │                      │
│ │ │ +7 min detour   │ │                      │
│ │ │ [Add to Trip]   │ │                      │
│ │ └─────────────────┘ │                      │
│ │ ┌─────────────────┐ │                      │
│ │ │ Supercharger    │ │                      │
│ │ │ Rocklin · 8/12  │ │                      │
│ │ │ +3 min detour   │ │                      │
│ │ │ [Add to Trip]   │ │                      │
│ │ └─────────────────┘ │                      │
│ └─────────────────────┘                      │
└──────────────────────────────────────────────┘
```

- Left sidebar: filters at top, scrollable POI cards below. Cards show name, rating, review count, detour cost, and an "Add to Trip" button.
- Map: route polyline with animated corridor overlay. POI markers clustered by category with custom icons. Clicking a marker highlights the card and shows a popup.
- Corridor width slider adjusts the search area in real time.
- On mobile: map is fullscreen, bottom sheet pulls up to show filters + POI cards. Swipe up for full list, swipe down to explore map.

### Screen: Itinerary Builder

After adding stops, the user builds their trip.

```
┌──────────────────────────────────────────────┐
│ SF → Lake Tahoe · Sat Mar 14                 │
│ Depart 9:00 AM · Arrive ~1:30 PM            │
│──────────────────────────────────────────────│
│                                              │
│  ○ San Francisco                    9:00 AM  │
│  │  ↕ 1h 22m · 84 mi                        │
│  │                                           │
│  ● Supercharger Rocklin            10:22 AM  │
│  │  30 min charge · +3 min detour            │
│  │  [Swap] [Remove]                          │
│  │                                           │
│  │  ↕ 12 min walk                            │
│  ● Mikuni Sushi                    10:35 AM  │
│  │  45 min lunch · +7 min detour             │
│  │  ★ 4.6 · "Best sushi in Rocklin"         │
│  │  [Swap] [Remove]                          │
│  │                                           │
│  │  ↕ 1h 28m · 97 mi                        │
│  ○ Lake Tahoe                       1:28 PM  │
│                                              │
│  ┌──────────────────────────────────────┐    │
│  │ Total: 3h 42m (+30 min vs direct)   │    │
│  │ [Save Trip] [Share] [Export to Maps] │    │
│  └──────────────────────────────────────┘    │
└──────────────────────────────────────────────┘
```

- Timeline view: vertical timeline with drag handles for reordering.
- Each stop shows: estimated arrival time, duration, detour cost, rating snippet.
- "Swap" opens alternatives. "Remove" recalculates times.
- Footer: total trip time, delta vs. direct route, save/share/export actions.
- Map alongside (desktop) or behind (mobile) shows the updated route through all stops.

### Screen: POI Detail

Clicking a POI card or marker opens a detail view.

- Hero image (from Google Places photos)
- Name, rating, review count, price level, hours
- "Open now" / "Closes at 9 PM" / "Opens at 7 AM tomorrow"
- Detour analysis: "+7 min from your route" with a mini-map showing the detour
- Top reviews (3-5), with semantic highlights for relevant qualities
- "What's nearby" — other POIs within 5-minute walk (the co-location view)
- Actions: Add to Trip, Get Directions, Call, Website

### Screen: Guided Wizard

Step-by-step flow, one question per screen with beautiful transitions.

1. **Where?** — Map with origin/destination selection (autocomplete + pin drop)
2. **When?** — Date picker, departure time, "flexible" toggle
3. **Vehicle** — Car type selector with icons (sedan, SUV, truck, EV, motorcycle). For EV: model selector to determine charger network + range.
4. **Travelers** — Solo / couple / family (kid ages) / group / pets
5. **Needs** — Visual toggle grid: food, coffee, fuel, charging, restrooms, shopping, attractions
6. **Vibe** — Scenic / efficient / adventurous / balanced (slider or card selection)
7. **Review** — Summary of selections, "Find my route" CTA

Each step saves to state. Skip any step to use defaults. Animated transitions between steps.

### User Flow: End-to-End Trip Planning

1. User lands on home screen → types *"SF to Tahoe Saturday, Tesla, good lunch + charger"*
2. System parses query → shows route on map → populates corridor with POIs
3. User browses POIs, adjusts corridor width, filters to food + charging
4. User clicks "Supercharger Rocklin" → sees Mikuni Sushi is 12 min walk away → adds both
5. User clicks "Build Trip" → itinerary view shows timeline with times
6. User drags lunch before charging → times recalculate
7. User saves trip → gets shareable link
8. On Saturday, opens app on phone → sees full itinerary with directions to first stop

---

## 6. AI Interface — Detailed Design

### 6.1 REST API Schemas

#### `POST /api/query` — Natural Language Query

```json
// Request
{
  "query": "Driving from SF to Tahoe, need to charge my Tesla, want great tacos near the charger",
  "user_id": "uuid-optional",
  "context": {
    "previous_query_id": "uuid-for-follow-ups",
    "departure_time": "2026-03-14T09:00:00-08:00"
  }
}

// Response
{
  "query_id": "abc123",
  "parsed_intent": {
    "origin": { "name": "San Francisco, CA", "lat": 37.7749, "lng": -122.4194 },
    "destination": { "name": "Lake Tahoe, CA", "lat": 38.9399, "lng": -119.9772 },
    "vehicle": { "type": "electric", "brand": "Tesla", "charger_network": "supercharger" },
    "required_stops": [
      {
        "type": "ev_charger",
        "network": "Tesla Supercharger",
        "co_located_with": {
          "type": "restaurant",
          "cuisine": "mexican",
          "quality": "high"
        }
      }
    ]
  },
  "route": {
    "id": "route-uuid",
    "polyline": "encoded-polyline-string",
    "distance_m": 301000,
    "duration_s": 11520,
    "summary": "I-80 E via Sacramento"
  },
  "results": [
    {
      "cluster_id": "cluster-1",
      "label": "Rocklin Supercharger + Mikuni Sushi",
      "total_detour_s": 420,
      "score": 0.92,
      "stops": [
        {
          "poi_id": "poi-uuid-1",
          "name": "Tesla Supercharger - Rocklin",
          "category": "ev_charger",
          "location": { "lat": 38.7957, "lng": -121.2358 },
          "metadata": { "stalls": 12, "available": 8, "power_kw": 250 },
          "detour_s": 180,
          "eta": "2026-03-14T10:22:00-08:00"
        },
        {
          "poi_id": "poi-uuid-2",
          "name": "Mikuni Japanese Restaurant & Sushi Bar",
          "category": "restaurant",
          "subcategories": ["japanese", "sushi"],
          "location": { "lat": 38.7963, "lng": -121.2341 },
          "rating": 4.6,
          "review_count": 2341,
          "price_level": 2,
          "hours": { "saturday": "11:00-22:00" },
          "detour_s": 420,
          "walk_from_charger_s": 720,
          "eta": "2026-03-14T10:25:00-08:00"
        }
      ]
    },
    {
      "cluster_id": "cluster-2",
      "label": "Folsom Supercharger + Habanero Mexican Grill",
      "total_detour_s": 600,
      "score": 0.87,
      "stops": [ ... ]
    }
  ],
  "summary": "Found 4 Supercharger + restaurant combos along your route. Best option: Rocklin Supercharger with Mikuni Sushi (4.6★) a 12-minute walk away, adding only 7 minutes to your trip."
}
```

#### `POST /api/routes` — Create Route

```json
// Request
{
  "origin": "San Francisco, CA",
  "destination": "Lake Tahoe, CA",
  "options": {
    "avoid": ["tolls"],
    "departure_time": "2026-03-14T09:00:00-08:00",
    "vehicle_type": "electric"
  }
}

// Response
{
  "id": "route-uuid",
  "origin": { "name": "San Francisco, CA", "lat": 37.7749, "lng": -122.4194 },
  "destination": { "name": "Lake Tahoe, CA", "lat": 38.9399, "lng": -119.9772 },
  "polyline": "encoded-polyline-string",
  "distance_m": 301000,
  "duration_s": 11520,
  "summary": "I-80 E via Sacramento",
  "bounds": { "sw": { "lat": 37.77, "lng": -122.42 }, "ne": { "lat": 38.94, "lng": -119.97 } }
}
```

#### `POST /api/routes/:id/corridor-search` — Search Along Route

```json
// Request
{
  "categories": ["restaurant", "ev_charger"],
  "corridor_width_mi": 5,
  "min_rating": 4.0,
  "max_detour_min": 15,
  "cuisine": ["mexican", "japanese"],
  "limit": 20,
  "sort": "score"
}

// Response
{
  "route_id": "route-uuid",
  "corridor_width_mi": 5,
  "total_results": 47,
  "results": [
    {
      "poi_id": "poi-uuid",
      "name": "Mikuni Japanese Restaurant",
      "category": "restaurant",
      "subcategories": ["japanese", "sushi"],
      "location": { "lat": 38.7963, "lng": -121.2341 },
      "rating": 4.6,
      "review_count": 2341,
      "price_level": 2,
      "detour_s": 420,
      "distance_from_route_m": 1200,
      "score": 0.91,
      "score_breakdown": {
        "quality": 0.92,
        "relevance": 0.95,
        "detour_penalty": 0.88,
        "timing_fit": 0.90
      },
      "eta": "2026-03-14T10:25:00-08:00",
      "is_open_at_eta": true
    }
  ]
}
```

### 6.2 MCP Server Design

The MCP server exposes **tools**, **resources**, and **prompts**.

#### Tools

**`plan_route`**
```json
{
  "name": "plan_route",
  "description": "Plan a driving route between two locations. Returns route geometry, distance, duration, and a route ID for further operations.",
  "inputSchema": {
    "type": "object",
    "required": ["origin", "destination"],
    "properties": {
      "origin": { "type": "string", "description": "Starting location (address, city, or landmark)" },
      "destination": { "type": "string", "description": "Ending location" },
      "departure_time": { "type": "string", "format": "date-time", "description": "ISO 8601 departure time for traffic-aware routing" },
      "vehicle_type": { "type": "string", "enum": ["car", "electric", "truck", "motorcycle"], "default": "car" },
      "avoid": { "type": "array", "items": { "type": "string", "enum": ["tolls", "highways", "ferries"] } }
    }
  }
}
```

**`search_along_route`**
```json
{
  "name": "search_along_route",
  "description": "Find points of interest along an existing route within a configurable corridor width. Returns scored and ranked results.",
  "inputSchema": {
    "type": "object",
    "required": ["route_id"],
    "properties": {
      "route_id": { "type": "string", "description": "Route ID from plan_route" },
      "categories": { "type": "array", "items": { "type": "string" }, "description": "POI categories to search: restaurant, cafe, ev_charger, gas_station, grocery, shopping, attraction, park, hotel" },
      "text_query": { "type": "string", "description": "Free-text search within results (e.g., 'tacos', 'pour-over coffee')" },
      "corridor_width_mi": { "type": "number", "default": 5, "description": "How far off-route to search (miles)" },
      "max_detour_min": { "type": "number", "default": 15, "description": "Maximum acceptable detour in minutes" },
      "min_rating": { "type": "number", "default": 0, "description": "Minimum rating (0-5)" },
      "limit": { "type": "integer", "default": 10 }
    }
  }
}
```

**`natural_language_query`**
```json
{
  "name": "natural_language_query",
  "description": "Process a natural language trip planning query. Handles the full pipeline: parsing, routing, corridor search, scoring, and returns structured results with a human-readable summary.",
  "inputSchema": {
    "type": "object",
    "required": ["query"],
    "properties": {
      "query": { "type": "string", "description": "Natural language trip query (e.g., 'Driving from SF to Tahoe, need to charge my Tesla and want great tacos')" },
      "user_id": { "type": "string", "description": "Optional user ID to load profile preferences" }
    }
  }
}
```

**`optimize_stops`**
```json
{
  "name": "optimize_stops",
  "description": "Given a route and a set of desired stops, find the optimal ordering that minimizes total travel time.",
  "inputSchema": {
    "type": "object",
    "required": ["route_id", "poi_ids"],
    "properties": {
      "route_id": { "type": "string" },
      "poi_ids": { "type": "array", "items": { "type": "string" }, "description": "POI IDs to include as stops" }
    }
  }
}
```

**`get_poi_details`**
```json
{
  "name": "get_poi_details",
  "description": "Get full details for a point of interest including reviews, hours, photos, and nearby POIs.",
  "inputSchema": {
    "type": "object",
    "required": ["poi_id"],
    "properties": {
      "poi_id": { "type": "string" }
    }
  }
}
```

**`build_trip`**
```json
{
  "name": "build_trip",
  "description": "Create a complete trip with automatically suggested stops based on preferences. Returns a full itinerary with times and scores.",
  "inputSchema": {
    "type": "object",
    "required": ["origin", "destination"],
    "properties": {
      "origin": { "type": "string" },
      "destination": { "type": "string" },
      "departure_time": { "type": "string", "format": "date-time" },
      "stop_types": { "type": "array", "items": { "type": "string" }, "description": "Types of stops desired" },
      "max_total_detour_min": { "type": "number", "default": 30 },
      "preferences": {
        "type": "object",
        "properties": {
          "min_rating": { "type": "number" },
          "price_level_max": { "type": "integer" },
          "cuisine_preferences": { "type": "array", "items": { "type": "string" } },
          "avoid_chains": { "type": "boolean" }
        }
      }
    }
  }
}
```

#### Resources

| URI | Description |
|---|---|
| `irl-navigator://user/{user_id}/profile` | User's vehicle, dietary, travel preferences |
| `irl-navigator://user/{user_id}/trips` | List of saved trips |
| `irl-navigator://trip/{trip_id}` | Full trip with route, stops, and details |

#### Prompts

| Name | Description |
|---|---|
| `plan-trip` | Template for trip planning with structured parameter collection |
| `find-stops` | Template for finding specific types of stops along a route |

### 6.3 Natural Language Query Endpoint

The `/api/query` endpoint uses Claude with tool use for structured extraction. The prompt:

```
You are the query parser for irl-navigator. Extract structured trip parameters from the user's natural language query.

Use the extract_trip_intent tool to return structured data. If the query is a follow-up, merge it with the previous intent.

Previous context (if follow-up): {previous_intent}
User query: {query}
User profile (if available): {profile}
```

Claude is given a tool `extract_trip_intent` whose schema matches the structured intent format. This ensures consistent, typed output.

For follow-ups, the previous intent is included in context, and Claude produces a merged/updated intent. The conversation state (query_id chain) is stored in Redis with a 1-hour TTL.

---

## 7. Data Sources — Priority and Strategy

### Tier 1: Launch (Phase 1-2)

| Source | Data | Auth | Cache TTL | Notes |
|---|---|---|---|---|
| **Mapbox Directions API** | Route geometry, distance, duration, traffic | API key | 1 hour | Primary routing engine. Free tier: 100K requests/mo. |
| **Google Places API** | POI search, details, reviews, photos, hours | API key | Reviews: 7 days. Hours: 24 hrs. Photos: 30 days. | Primary POI source. "Nearby Search" and "Text Search" for corridor queries. |
| **OpenChargeMap** | EV charger locations, connector types, power | API key (free) | 6 hours | Free, good coverage. Supplement with real-time status where available. |

### Tier 2: Enrichment (Phase 4)

| Source | Data | Auth | Cache TTL | Notes |
|---|---|---|---|---|
| **Yelp Fusion API** | Restaurant reviews, detailed categories, photos | API key | Reviews: 7 days | Better restaurant review depth than Google. 5000 calls/day free. |
| **OpenWeather API** | Forecast along route at estimated times | API key | 1 hour | 1000 calls/day free. Show weather at each planned stop. |
| **GasBuddy** (scrape or partner API) | Fuel prices by station | Varies | 6 hours | No public API; may need to scrape or use alternative fuel price source. |

### Tier 3: Premium (Phase 5+)

| Source | Data | Auth | Cache TTL | Notes |
|---|---|---|---|---|
| **Foursquare Places** | POI tips, "tastes", popularity | API key | 7 days | Good for "vibe" matching. Complements Google/Yelp. |
| **Tesla Fleet API** | Supercharger real-time availability | OAuth | 5 min | Requires Tesla developer account. Critical for EV users. |
| **Sunrise-Sunset API** | Golden hour times along route | None (free) | 24 hours | For photographer/scenic routing use case. |

### Caching Architecture

```
Request → Redis lookup (query hash)
  ├─ HIT  → return cached result
  └─ MISS → fetch from external API
           → normalize to internal schema
           → store in PostGIS
           → embed text → store in pgvector
           → cache response in Redis with type-specific TTL
           → return result
```

---

## 8. Key Technical Challenges

### 8.1 Corridor Search Geometry

**Problem:** Given a route polyline (potentially hundreds of miles), efficiently find all POIs within N miles of the route.

**Approach:**
1. Store route polyline in PostGIS as `GEOGRAPHY(LINESTRING)`.
2. Buffer the polyline: `ST_Buffer(polyline, corridor_width)` to create a corridor polygon.
3. Query POIs: `SELECT * FROM pois WHERE ST_DWithin(location, route.polyline, corridor_width_m)`.
4. `ST_DWithin` on geography types uses a spatial index and is fast — sub-second for reasonable corridor widths.
5. For very long routes (500+ mi), segment the polyline and query in parallel chunks.

**On-demand POI fetching:** When we don't have POIs cached for a corridor area, sample points along the route every 10 miles and issue Google Places "Nearby Search" calls at each point. Deduplicate by `place_id`. This runs as a batch in the Python compute service.

### 8.2 Multi-Stop Optimization

**Problem:** Given a route and N desired stop types, find the best combination of specific POIs and visit order.

**Approach (for N ≤ 6, the common case):**
1. For each stop type, find the top 5 candidates along the route.
2. Score all valid combinations using the composite scoring function.
3. For each promising combination (top 10 by score), compute the optimized route order using Mapbox Optimization API.
4. Return the combination with the best score-adjusted-for-total-time.

This is `O(5^N × 10)` API calls worst case. For N=3 (most queries): 125 combos scored locally, 10 optimization API calls. Fast enough.

For N > 6: use greedy assignment (best stop of each type in route order) with random-restart local search (swap one stop for an alternative, check if total improves).

### 8.3 Real-Time Data Freshness

**Problem:** Charger availability changes every minute. Fuel prices change daily. Stale data erodes trust.

**Approach:**
- **Layered caching** with type-specific TTLs in Redis (as specified above).
- **Display freshness:** Every real-time data point shows "as of 3 min ago" or "updated today at 2pm". Never show stale data without indicating it.
- **Lazy refresh:** When a cached value is returned but nearing expiry, trigger an async background refresh (stale-while-revalidate pattern).
- **User-triggered refresh:** "Check availability now" button on charger/gas station cards.

### 8.4 Query Parsing Quality

**Problem:** Natural language is ambiguous. "Good food near my route" could mean many things.

**Approach:**
- Use Claude with structured tool use for extraction. The tool schema constrains the output to valid parameters.
- When the LLM is uncertain, it can return `"needs_clarification": true` with a follow-up question.
- Maintain conversation state for follow-ups. The LLM sees the full intent built so far and merges in the new input.
- User profile provides defaults that disambiguate (if your profile says Tesla, "need to charge" maps to Supercharger).
- Log parsing results and build evaluation sets over time to measure quality.

### 8.5 Offline Support (Phase 7)

**Problem:** Road trips go through dead zones. The app can't break when connectivity drops.

**Approach:**
- **Service worker** intercepts network requests and serves cached responses.
- **Trip pre-download:** Before departure, fetch and cache: route geometry, all stop details (photos, reviews, hours), and Mapbox vector tiles for the corridor.
- Mapbox GL JS supports offline tile caching via the `cacheControl` option and service worker integration.
- Trip state is stored locally (IndexedDB) and synced to server when connectivity returns.
- Design for graceful degradation: static data (details, reviews) works offline; real-time data (charger availability) shows "last known" with a staleness warning.

### 8.6 Cost Management

**Problem:** Google Places API and Mapbox calls cost money. Naive implementation hits API limits fast.

**Approach:**
- **Aggressive caching:** Most POI data doesn't change hourly. 7-day TTL for reviews, 24-hour for hours/details.
- **Corridor-based batch fetching:** One route computation pre-fetches POIs for the whole corridor, rather than individual lookups.
- **Progressive detail:** Corridor search returns summary data (name, rating, location, category). Full details (reviews, photos) fetched only when a user clicks a POI card.
- **Usage monitoring:** Track API calls per source per day. Alert at 80% of budget thresholds.
- **Fallback chain:** If Google Places is at quota, fall back to Yelp or Foursquare for POI data.

---

## 9. Open Questions

1. **Mapbox vs. Google for routing?** This plan uses Mapbox for both map rendering and routing (Directions API). Google Routes API has better traffic data. Worth benchmarking quality on common corridors (SF→Tahoe, LA→Vegas) before committing. *Lean: Start with Mapbox for simplicity (one vendor), switch routing to Google if traffic accuracy is noticeably worse.*

2. **Auth model for MCP.** MCP clients may not have a user session. Should MCP tools work anonymously (no profile, no saved trips) or require an API key linked to a user account? *Lean: API key linked to user, so the MCP server can access the user's profile and trips.*

3. **Embedding model cost at scale.** Embedding every review for every POI is expensive upfront. Should we embed on-demand (when a POI enters a corridor search) or batch-embed everything? *Lean: On-demand embedding, cached permanently. Build up the corpus over time as users query different corridors.*

4. **Multi-provider POI deduplication.** The same restaurant appears in Google, Yelp, and Foursquare with different IDs, slightly different names, and different review scores. How to merge? *Lean: Match on (name similarity + geo proximity within 50m). Keep all source IDs on the unified POI record. Aggregate scores with source weighting (Google 0.5, Yelp 0.3, Foursquare 0.2).*

5. **Monetization model.** Affects architecture (rate limiting, tiers, etc.). Free tier with limited queries? Premium for saved trips and profiles? API access pricing? *Decision needed before Phase 3 (API launch).*

6. **Mobile: PWA vs. native app?** This plan uses PWA (Phase 7) for offline support. A native app (React Native) would give better offline, push notifications, and in-car integration. *Lean: PWA first, native later only if PWA limitations are blocking real use cases.*

7. **Voice interface priority.** The README describes in-car voice interaction. Is this in scope for the initial build, or future? *Lean: Out of scope until after Phase 7. Web Speech API could be a quick add, but the real value requires deep integration with in-car systems.*

---

## Appendix: File Structure

```
irl-navigator/
├── apps/
│   └── web/                    # Next.js 15 app
│       ├── app/                # App Router pages
│       ├── components/         # React components
│       ├── lib/                # Utilities, API client, stores
│       ├── public/             # Static assets
│       ├── styles/             # Tailwind config, global CSS
│       ├── next.config.ts
│       ├── tailwind.config.ts
│       └── package.json
├── services/
│   └── compute/                # Python FastAPI service
│       ├── app/
│       │   ├── main.py         # FastAPI app
│       │   ├── routers/        # Route handlers
│       │   ├── models/         # SQLAlchemy + Pydantic models
│       │   ├── services/       # Business logic
│       │   │   ├── routing.py      # Route computation + corridor
│       │   │   ├── scoring.py      # POI scoring + ranking
│       │   │   ├── optimizer.py    # Multi-stop optimization
│       │   │   ├── query_parser.py # LLM query parsing
│       │   │   └── embeddings.py   # Vector search
│       │   ├── integrations/   # External API clients
│       │   │   ├── mapbox.py
│       │   │   ├── google_places.py
│       │   │   ├── openchargeamp.py
│       │   │   └── yelp.py
│       │   └── tasks/          # Celery background tasks
│       ├── alembic/            # DB migrations
│       ├── pyproject.toml
│       └── Dockerfile
├── packages/
│   └── shared/                 # Shared TypeScript types
│       ├── src/
│       │   ├── types.ts        # Route, POI, Trip types
│       │   └── schemas.ts      # Zod schemas
│       └── package.json
├── docker-compose.yml          # Postgres + Redis + services
├── turbo.json                  # Turborepo config
├── package.json                # Root workspace
├── README.md
└── IMPLEMENTATION_PLAN.md      # This document
```
