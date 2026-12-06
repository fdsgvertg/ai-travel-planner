# AI Travel Planner

A clean, practical AI-powered travel planner built with **Next.js**, **OpenAI**, and modern React.

Users enter a destination and budget → the app generates a complete trip plan including:

- Places to visit (with cost & duration estimates)
- Restaurant recommendations
- Realistic day-by-day itinerary
- Packing & local tips
- Ability to save trips (localStorage)

## Features

- 🎯 Budget-aware recommendations
- 📅 Practical day-by-day schedules (not overcrowded)
- 🍽️ Curated restaurant picks with “must-try” dishes
- 💾 Save / load trips locally
- 🎨 Clean, responsive UI with Tailwind CSS
- ⚡ Uses `gpt-4o-mini` for fast, cost-effective generation

## Tech Stack

- **Next.js 16** (App Router) + TypeScript
- **OpenAI API** (structured JSON itineraries)
- **Tailwind CSS v4**
- **lucide-react** icons
- Client-side persistence via `localStorage`

> Google Maps API is prepared for (env variable present) but the current version relies on OpenAI’s knowledge of real places for speed and simplicity. You can easily extend the API route to enrich results with Google Places.

## Getting Started

### 1. Clone & install

```bash
cd travel-planner
npm install
# or: pnpm install / yarn
```

### 2. Configure environment

```bash
cp .env.example .env.local
```

Edit `.env.local` and add your OpenAI key:

```
OPENAI_API_KEY=sk-your-key-here
```

### 3. Run the dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Usage

1. Enter a destination (e.g. “Kyoto, Japan”, “Lisbon”, “Bali”).
2. Set total budget (excluding international flights), number of days, travelers, and style.
3. Optionally pick interests.
4. Click **Generate Trip Plan**.
5. Review places, restaurants, and the day-by-day itinerary.
6. Click **Save Trip** to keep it in your browser for later.

## Project Structure

```
src/
├── app/
│   ├── api/generate-plan/route.ts   # OpenAI itinerary generation
│   ├── page.tsx                     # Main UI
│   ├── layout.tsx
│   └── globals.css
├── components/
│   ├── PlanForm.tsx
│   ├── PlanDisplay.tsx
│   ├── SavedTrips.tsx
│   └── ui/                          # Button, Input, Card, Badge, Select
├── lib/
│   ├── storage.ts                   # localStorage helpers
│   └── utils.ts
└── types/
    └── index.ts
```

## Extending with Google Maps

1. Enable **Maps JavaScript API** + **Places API** in Google Cloud.
2. Add `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` to `.env.local`.
3. In the generate-plan route (or a new enrichment step), call the Places API to validate/add photos, ratings, and coordinates.
4. Render an interactive map in `PlanDisplay` using `@react-google-maps/api` or the official loader.

## Notes

- The AI is instructed to stay realistic with budgets and avoid packing the schedule too tightly.
- Saved trips are stored only in the browser (no backend DB).
- For production, add rate limiting, auth, and a real database if you need multi-device sync.

---

Built for practical travel planning.
