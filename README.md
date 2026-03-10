# irl-navigator

**Tools for designing car trips — finding interesting, useful, or best-in-class things along routes.**

---

## Problem Statement

Planning a road trip is deceptively hard. Not the "get from A to B" part — that's been solved. The hard part is everything *between* A and B.

When you're driving from San Francisco to Garden Valley, you don't just want the fastest route. You want to know: where should I stop? What's worth pulling off for? Where can I combine errands efficiently? Current mapping tools are built around two paradigms — **turn-by-turn navigation** and **area-based search** — but neither one answers the questions real travelers actually ask.

Google Maps will show you restaurants near a point, or along a very rough corridor, but it can't reason about *combinations* of stops, *quality* of stops, or the *trade-offs* between detour time and stop quality. Yelp can tell you the best sushi in a city, but not the best sushi that happens to be within 10 minutes of your route. No tool today lets you express and solve the kind of compound, route-aware queries that real trip planning demands.

Here are the kinds of questions people actually want to ask:

- **"I'm driving from San Francisco to Garden Valley, CA in a Tesla. What Supercharger stations along the way are adjacent to excellent grocery stores, so I can shop while I charge?"** — This combines EV infrastructure data, route geometry, business proximity, and quality ratings.

- **"From SF to Garden Valley, find me a route that passes by a highly-rated sushi restaurant and an excellent shoe store."** — The route itself should adapt to accommodate stops, not just find things along a pre-set path.

- **"I need to pick up a good bottle of wine and some artisan cheese between here and there — what's the best combination of stops?"** — Co-location and errand-combining logic.

- **"Road trip from LA to Portland: find me the most scenic route that also passes a good coffee roaster and a used bookstore in each state."** — Multi-state routing with per-segment constraints and scenic preference.

- **"Driving SF to Tahoe: which Supercharger has the best-rated Mexican food nearby?"** — Ranking infrastructure by the quality of adjacent amenities.

- **"Family road trip: find stops with playgrounds, gas stations under $4/gal, and decent fast food every 2 hours."** — Interval-based stop planning with price constraints and family-friendly filtering.

- **"Motorcycle run from Sacramento to the coast: winery + lunch spot combo with good parking and views."** — Vehicle-specific concerns (parking), scenic preference, and stop pairing.

- **"Weekend drive through Gold Country: which small towns along Highway 49 have both a good antique store and somewhere to get a great breakfast?"** — Town-level filtering by co-located business types.

- **"Driving cross-country with a dog: find me parks or rest stops with off-leash areas every 3 hours, plus pet-friendly restaurants nearby."** — Interval-based stops filtered by pet-specific amenities.

- **"I'm moving from Denver to Austin with a U-Haul. Find truck-friendly gas stations, restaurants with big parking lots, and the flattest possible route."** — Vehicle-type constraints affecting both routing and stop selection.

- **"Planning a brewery tour: what's the best loop route from Portland that hits 5 highly-rated craft breweries, keeps total drive time under 4 hours, and includes somewhere great for lunch?"** — Loop routing with capacity constraints, category targeting, and optimization.

- **"Headed from Sacramento to Reno on a Friday evening. Where's a good spot to stop for dinner that I'll actually hit around 6:30-7pm based on traffic?"** — Time-of-arrival estimation combined with business hours and meal-timing logic.

- **"I'm a photographer driving the Pacific Coast Highway. Show me pull-offs and viewpoints with the best sunset angles for this time of year, plus somewhere to get a late dinner after."** — Highly specialized interest combined with temporal/astronomical data and food.

The underlying problem is that real travel decisions involve the intersection of many dimensions simultaneously:

| Dimension | Examples |
|---|---|
| **Route geometry** | Where am I actually driving? How far off-route is acceptable? |
| **Business type & category** | Grocery, restaurant, coffee, bookstore, charger, gas station |
| **Quality & reviews** | Ratings, review counts, specific praise (e.g., "great espresso") |
| **Personal preferences** | Dietary needs, vehicle type, traveling companions, interests |
| **Timing & duration** | When will I arrive at a point? Is the place open? How long is the stop? |
| **Specialized data** | Charger availability, fuel prices, parking situation, accessibility |
| **Co-location & pairing** | Stops that are near each other to combine errands |
| **Budget & trade-offs** | Willingness to detour, price sensitivity, time constraints |

No single existing tool lets you express queries across all of these dimensions. That's the gap irl-navigator aims to fill.

---

## Resources

Existing services, APIs, and data sources that could serve as building blocks:

### Routing & Maps

| Resource | What it provides | How it could contribute |
|---|---|---|
| **Google Maps Platform** (Routes API, Places API, Directions API) | Industry-standard routing, place search, reviews, photos, real-time traffic | Core routing engine + primary place/review database. Places API supports nearby search along a route (via waypoints). The Routes API provides polyline geometry for corridor-based searching. |
| **OpenStreetMap / Overpass API** | Open, community-maintained map data with rich tagging (amenities, road types, surfaces) | Free alternative for route geometry and POI data. Overpass API allows complex spatial queries (e.g., "all cafes within 500m of this way"). Excellent for specialized tags like `parking:motorcycles` or `wheelchair=yes`. |
| **HERE Maps** | Routing, geocoding, traffic, fleet/logistics APIs, isoline routing | Strong alternative routing engine. Isoline routing (reachable area from a point given time/fuel) is particularly useful for "corridor" searches. |
| **Mapbox** | Custom map rendering, Directions API, Optimization API (multi-stop), isochrone API | Great for frontend map rendering. The Optimization API solves the traveling salesman problem for multi-stop routes. Isochrone API defines reachable areas by drive-time. |
| **Apple Maps / MapKit** | Routing, place search, ETA, native iOS integration | Important for iOS-native experiences. MapKit JS available for web. |
| **Waze** | Real-time traffic, road closures, community-reported hazards, routing | Live traffic data and community reports. Waze is owned by Google but has a distinct routing personality that often finds creative shortcuts. Limited API access. |
| **OpenTripPlanner** | Open-source multi-modal trip planner (transit, bike, walk, car) | Useful if expanding beyond car trips. Can be self-hosted for full control. Graph-based architecture is extensible. |

### Places, Reviews & Points of Interest

| Resource | What it provides | How it could contribute |
|---|---|---|
| **Google Places API** | Comprehensive business database, reviews, ratings, photos, hours, price levels | Primary source for business data and reviews. The "Text Search" and "Nearby Search" endpoints are directly relevant. |
| **Yelp Fusion API** | Business search, reviews (often more detailed than Google), categories, transactions | Strong review data, especially for restaurants. Category taxonomy is detailed. Good for quality signals. |
| **Foursquare Places API** | POI database, categories, tips, tastes, popularity data | Large POI database with good category coverage. "Tastes" feature (e.g., "good for groups", "cozy") enables preference-based matching. |
| **TripAdvisor API** | Reviews, ratings, rankings for restaurants, hotels, attractions | Particularly strong for tourist-oriented stops. "Traveler ranking" provides a different quality signal than pure star ratings. |
| **Roadtrippers** | Curated road trip stops, scenic points, quirky attractions, user-submitted routes | Great source of "interesting stops you wouldn't find otherwise" — offbeat attractions, scenic overlooks, roadside curiosities. |
| **AllTrails** | Hiking trails, scenic viewpoints, difficulty ratings, user photos | Useful for scenic routing and outdoor-oriented travelers. Could inform "most scenic route" calculations. |
| **iNaturalist / eBird** | Biodiversity observations, birding hotspots | Niche but valuable for nature-focused travelers wanting to stop at notable wildlife areas. |

### Specialized Data

| Resource | What it provides | How it could contribute |
|---|---|---|
| **OpenChargeMap** | Open database of EV charging stations worldwide, connector types, power levels | Free, community-maintained EV charger data. Covers many networks. |
| **PlugShare** | EV charger locations, real-time availability, user reviews of chargers | Best community-sourced charger data. Reviews often include info about nearby amenities (the exact kind of pairing irl-navigator needs). |
| **ChargePoint / OCPI** | ChargePoint network data; OCPI is an open protocol for charger data exchange | Real-time charger availability. OCPI standard enables integration with multiple networks. |
| **Tesla Supercharger API** | Supercharger locations, stall count, availability | Essential for Tesla-specific routing queries. Often the best-placed chargers for corridor stops. |
| **GasBuddy** | User-reported fuel prices by station, station amenities | Real-time fuel pricing data. Enables "cheapest gas along my route" queries. |
| **OPIS (Oil Price Information Service)** | Wholesale and retail fuel pricing data | More authoritative fuel pricing data (used by GasBuddy and others). Commercial API. |
| **Weather APIs** (OpenWeather, NWS) | Forecasts, current conditions, severe weather alerts | Relevant for timing-aware routing ("avoid the pass if it's snowing") and outdoor stop recommendations. |
| **Dark Sky / sunrise-sunset.org** | Hyper-local weather, sunrise/sunset times | Useful for scenic/photography-oriented routing. |

### Proprietary & Aggregator Services

| Resource | What it provides | How it could contribute |
|---|---|---|
| **Proprietary review aggregators** (The Infatuation, Eater, Michelin) | Curated, editorial restaurant reviews and guides | Higher-signal quality data than crowd-sourced reviews for food-focused queries. Could be scraped or accessed via partnerships. |
| **Happy Cow** | Vegetarian/vegan restaurant database | Niche dietary preference data. |
| **BringFido / GoPetFriendly** | Pet-friendly businesses, parks, hotels | Essential for the "traveling with pets" use case. |
| **iOverlander** | Camping spots, water sources, dump stations | Overlanding and camping-focused travel data. |
| **Campendium / The Dyrt** | Campground reviews, pricing, amenities | Campground data for road trip overnights. |

---

## Design Principles

### Dual Interface: Beautiful Web App + AI-Accessible API

irl-navigator is designed for two audiences simultaneously, and both must be first-class:

**1. Human web interface — beautiful, polished, delightful**

The web UI is not a demo or a wrapper around an API. It is a product. People should want to use it. Visual design matters: the map should be gorgeous, typography should be considered, interactions should feel fluid, and the overall experience should feel like something a designer cared about deeply. This means:
- A compelling, modern visual aesthetic — not just functional
- Smooth map animations and transitions
- Thoughtfully designed trip-building flows
- Mobile-responsive — it will be used on phones before and during trips
- Fast — perceived performance is part of the UX

**2. Bot/AI interface — clean, structured, efficient**

Alongside the web UI, every capability must be accessible via a well-designed API that AI assistants and bots can use naturally. This means:
- A REST/JSON API with predictable, well-documented endpoints
- Natural language query endpoint — bots can pass a plain English query and get structured results back
- Structured response schemas that are easy for LLMs to parse and act on
- An MCP (Model Context Protocol) server so AI assistants like Claude can use irl-navigator as a tool natively
- WebSocket endpoint for streaming results during long route computations

The AI interface is not an afterthought. When David's personal assistant gets asked "what's the best stop for lunch on my drive to Tahoe today?", it should be able to call irl-navigator's API and get a structured, actionable answer in seconds. The system should be as pleasant to program against as the web UI is to use.

These two audiences reinforce each other: the structured data model required for a clean AI API also makes the web UI more consistent and predictable. Build them together from the start.

---

## Interaction Design Ideas

How would a person actually use a tool like this? The interface needs to handle both the simplicity of casual queries and the complexity of detailed multi-stop planning.

### Natural Language Query Box

The primary interface: a text box where you type what you want in plain English.

> *"Driving from SF to Tahoe this Saturday, need to charge my Tesla and want great tacos near the charger"*

The system parses this into structured components (origin, destination, date, vehicle, charger need, food preference, proximity constraint) and returns results. This is the most expressive interface and the hardest to build well — but it's the one that matches how people actually think about trips.

The query box should support follow-up refinement:
- "Actually, make it Sunday instead"
- "What if I'm willing to add 20 minutes?"
- "Show me options that avoid I-80"

### Wizard / Guided Flow

A step-by-step flow for users who don't know what to ask or want structured guidance:

1. **Where are you going?** Origin and destination (or loop / multi-city)
2. **When?** Date, departure time, flexibility
3. **What are you driving?** Vehicle type (matters for EV charging, truck routing, motorcycle parking)
4. **Who's coming?** Solo, couple, family with kids, group, pets
5. **What do you need along the way?** Fuel/charging, food, groceries, restrooms, stretch breaks
6. **What do you *want* along the way?** Interests, hobbies, "surprise me"
7. **How flexible is your route?** Strict (fastest), moderate (up to 30 min detour), adventurous (take the scenic way)

Each step narrows the search space and produces better results. The wizard could learn preferences over time.

### Map-First Interaction

Start with a map. Draw or select a route. Then the map populates with filtered, ranked points of interest along the corridor.

- **Layer toggles**: Show/hide categories (food, fuel, charging, attractions, shopping)
- **Corridor width slider**: Adjust how far off-route to search (1 mile vs. 5 miles vs. 20 miles)
- **Quality filter**: Minimum rating, minimum review count
- **Click a stop** to see details, reviews, detour time cost, and what else is nearby

This is the most visual and explorable interface. Good for people who want to browse and discover rather than search for something specific.

### Profile-Based Personalization

Let users define a profile that persists across trips:

- **Vehicle**: "2023 Tesla Model 3 Long Range" (affects range, charger network, parking)
- **Dietary**: "Vegetarian, loves coffee, no chain restaurants"
- **Travel style**: "Foodie", "Photographer", "Efficiency-first", "Scenic explorer"
- **Companions**: "Usually traveling with a 4-year-old and a golden retriever"
- **Fuel/charge preferences**: "Prefer Superchargers over other networks", "Always want gas under $4/gal"

Profiles reduce the amount of input needed per query. "Drive to Tahoe" with a loaded profile already knows to find Superchargers near good vegetarian food with dog-friendly outdoor seating.

### Itinerary Builder

Once the system suggests stops, let users build and refine a full itinerary:

- **Drag-and-drop** to reorder stops
- **Time estimates** auto-update as you rearrange
- Each stop shows: arrival time, duration, detour cost, ratings, notes
- **"Add a stop like this"** — find another option similar to one you liked
- **"Swap this"** — show alternatives for a specific stop
- **Export** to Google Maps, Apple Maps, or a shared link
- **Calendar integration** — block out the drive time and stops

### Voice Interface (In-Car)

For use while actually driving:

> *"Hey navigator, I'm getting hungry. What's the best lunch spot in the next 30 minutes of driving?"*

> *"Find me a Supercharger with a coffee shop nearby — I need to charge soon."*

> *"How far to the next rest stop with a playground? The kids need to run around."*

Voice interaction needs to be concise in both directions — short queries, short answers with the option to hear more detail.

### "Detour Budget"

A core UX concept: **how many minutes off-route are you willing to go for something great?**

- "0 minutes" = only show things directly on my route
- "10 minutes" = willing to take a small detour for something good
- "30 minutes" = I'll go out of my way for something excellent
- "I have all day" = optimize for interesting stops, not speed

The detour budget could be global or per-category ("I'll detour 30 minutes for great food, but only 5 minutes for gas").

### Collaborative Trip Planning

Road trips often involve multiple people with different preferences:

- **Shared trip workspace** where multiple people add preferences and vote on stops
- **Preference merging**: "Alice wants sushi, Bob wants BBQ — here are places that satisfy both, or a route that hits one of each"
- **Role assignment**: "Driver picks the charging stops, passengers pick the food"
- **Comment and react** on proposed stops

### Share + Remix Itineraries

Completed trips become shareable artifacts:

- **Share a trip** as a link with map, stops, photos, and mini-reviews
- **"Remix" someone else's trip** — use it as a starting point and adjust for your own preferences
- **Community routes** — browse popular or highly-rated itineraries for common corridors (SF to Tahoe, LA to Vegas, PCH)
- **Trip reports** — "Here's what we actually did, here's what we'd change"

---

## Implementation Ideas

### Core Architecture

The fundamental pipeline:

```
User Query
    → Query Parsing (NL → structured intent)
    → Route Generation (origin/destination → polyline geometry)
    → Corridor Construction (polyline → searchable geographic band)
    → POI Discovery (corridor → candidate stops)
    → Filtering & Scoring (candidates → ranked results)
    → Route Optimization (ranked stops → optimal ordering & updated route)
    → Presentation (results → map + itinerary)
```

Each stage is a distinct module that can be developed, tested, and improved independently.

### The "Corridor" Concept

The central geometric idea: given a route polyline, construct a **buffer zone** (corridor) around it where POI search is relevant.

- **Fixed-width corridor**: Buffer the polyline by N miles on each side. Simple, but doesn't account for highway exits, access roads, or the practical reachability of businesses.
- **Drive-time corridor**: For each point along the route, compute the area reachable within N minutes of detour. More accurate but much more expensive to compute. Could use isochrone APIs (Mapbox, HERE).
- **Adaptive corridor**: Wider near highway exits and interchanges, narrower on rural stretches where there's nothing to find. Width could adapt based on POI density.
- **Segmented corridor**: Different corridor widths for different parts of the trip (wider near the midpoint when you're likely to stop, narrower near origin/destination).

Implementation approach: sample points along the route polyline at regular intervals (e.g., every 2-5 miles), perform radius-based POI searches at each sample point, then deduplicate results. This approximates a corridor search using available "nearby search" APIs.

### LLM-Based Query Parsing

Use a large language model to convert natural language queries into structured search parameters:

```
Input:  "Driving from SF to Tahoe, need to charge my Tesla,
         want great tacos near the charger"

Output: {
  "origin": "San Francisco, CA",
  "destination": "Lake Tahoe, CA",
  "vehicle": {"type": "electric", "brand": "Tesla"},
  "required_stops": [
    {
      "type": "ev_charger",
      "network": "Tesla Supercharger",
      "co_located_with": {
        "type": "restaurant",
        "cuisine": "Mexican/tacos",
        "quality": "high"
      }
    }
  ]
}
```

The LLM handles ambiguity, implicit preferences, and the wide variety of ways people express the same intent. A structured schema constrains the output to something the rest of the pipeline can process.

Follow-up queries are handled as context-aware refinements — the LLM maintains conversation state and produces incremental updates to the structured query.

### Scoring and Ranking

Each candidate stop (or combination of stops) gets a composite score based on:

- **Detour cost**: How many minutes does this stop add to the trip? Heavily penalized — people hate detours more than they think.
- **Quality signal**: Aggregate rating, review count, recency of reviews, sentiment analysis of review text.
- **Relevance**: How well does this stop match what was asked for? A 4.8-star Thai place is great, but not if the user asked for tacos.
- **Co-location bonus**: Extra points if this stop is near another desired stop (charge + food, gas + playground).
- **Timing fit**: Is this place open when the user would arrive? Does it fit meal times?
- **Uniqueness / interest**: Is this a one-of-a-kind place worth stopping for, or a generic chain?

Scoring weights should be tunable per user (some people optimize for speed, others for experience).

### Multi-Stop Optimization

When a user wants multiple stops, the problem becomes combinatorial:

- **Given**: Route A→B, desire for stops of types [coffee, bookstore, lunch]
- **Find**: The combination of specific businesses and visit order that minimizes total trip time while maximizing stop quality

This is a variant of the **orienteering problem** (or prize-collecting traveling salesman problem). Approaches:

- **Greedy**: Find the best stop of each type along the base route, add them as waypoints, recompute.
- **Branch and bound**: For small numbers of stops (< 8-10), enumerate promising combinations and pick the best.
- **Genetic algorithms / simulated annealing**: For larger multi-stop problems, use metaheuristics to search the solution space.
- **Dynamic programming on route segments**: Divide the route into segments, find the best stop of each type in each segment, then select the best assignment of types to segments.

For most practical queries (2-5 desired stops), a greedy approach with local refinement will produce good-enough results quickly.

### Real-Time Data Integration

Some data is only useful if it's fresh:

- **Charger availability**: Is this Supercharger actually free right now, or are all stalls occupied?
- **Fuel prices**: Gas prices change daily. Stale prices are misleading.
- **Business hours**: Is this place actually open? Holiday hours, temporary closures.
- **Traffic conditions**: A stop that's "5 minutes off route" in light traffic might be 25 minutes in rush hour.
- **Wait times**: Some restaurants or attractions have real-time wait time data.

Architecture: a caching layer with different TTLs per data type. Charger availability: 5-minute TTL. Fuel prices: 6-hour TTL. Business hours: 24-hour TTL. Reviews and ratings: 7-day TTL.

### Offline-Capable Mobile Use

Road trips often go through areas with poor connectivity. The app should work offline:

- **Pre-download**: Before departure, download the route geometry, corridor POI data, and key details for all recommended stops.
- **Progressive detail**: Download summaries first, full details on demand while connected.
- **Offline routing**: Use pre-computed route data for navigation prompts even without connectivity.
- **Sync on reconnect**: When connectivity returns, refresh charger availability, prices, and any changed data.

### Semantic POI Matching with Vector Search

Beyond keyword-based category matching, use embeddings to match user intent to POI descriptions:

- Embed review text and business descriptions into a vector space.
- Embed the user's query in the same space.
- Find POIs whose embeddings are semantically close to the query.

This handles queries like "a cozy place with good vibes and pour-over coffee" — which is hard to express as category filters but easy to match against review text that says "super cozy atmosphere, they do an amazing pour-over."

### Potential Tech Stack

**Backend:**
- Python (FastAPI) — quick to build, strong ecosystem for geo and ML
- PostGIS — spatial queries on route corridors and POI locations
- Redis — caching layer for real-time data with per-key TTLs
- Celery / async workers — background tasks for route computation and data refresh

**AI/ML:**
- LLM (Claude API) for query parsing, follow-up handling, and result summarization
- Embedding model for semantic POI matching
- Vector database (pgvector in PostGIS, or Pinecone/Weaviate) for similarity search

**Frontend:**
- React (web) / React Native (mobile)
- Mapbox GL JS or Deck.gl for map rendering
- Zustand or similar for state management

**Data pipeline:**
- Periodic ingestion from places APIs, charger networks, fuel price sources
- ETL into a unified POI schema with normalized ratings and categories
- Incremental updates for real-time data (prices, availability)

**AI/Bot Interface:**
- REST/JSON API with OpenAPI spec — every feature accessible programmatically
- Natural language query endpoint (POST /query with plain text in, structured results out)
- MCP server for native tool use by Claude, GPT, and other AI assistants
- WebSocket endpoint for streaming results during long route computations
- Structured response schemas optimized for LLM parsing (clear field names, no ambiguity)

**Infrastructure:**
- Container-based deployment (Docker / Kubernetes)
- CDN for static map tiles and assets
- WebSocket or SSE for streaming route computation results to the frontend

---

## Status

This project is in the early planning phase. This README is the starting point — a living document to capture ideas, resources, and design thinking as the project takes shape.
