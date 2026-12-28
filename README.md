# Bora

Travel itinerary planner for organizing trips with friends: plan days, places and costs on a map, and share the trip with other participants. Built for group travel planning.

**Live demo:** https://bora-sigma.vercel.app

## Features

- Trips with invite links and participant management (`/convite/[code]`, trip members with roles)
- Day-by-day itinerary with places, schedules and costs per day
- Interactive map (MapLibre GL) with place pins and geocoding search (OpenStreetMap Nominatim)
- Lodging and flight details per trip
- Checklist and notes per trip
- Expense tracking with cost splitting between participants
- Authentication through Supabase Auth (Google sign-in), with data access controlled by Postgres Row Level Security policies

## Tech stack

- Next.js 15 (App Router) + React 19 + TypeScript
- Supabase (Postgres, Auth, RLS) via `@supabase/supabase-js` and `@supabase/ssr`
- MapLibre GL for maps, Tailwind CSS 4 for styling, Lucide icons, date-fns

## Getting started

Prerequisites: Node.js and a Supabase project.

```bash
npm install
```

Create a `.env.local` file with your Supabase project values:

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

Run `schema.sql` in the Supabase SQL editor to create the tables, indexes, RLS policies and triggers, then start the dev server:

```bash
npm run dev
```

Other scripts: `npm run build`, `npm run start`, `npm run lint`.

## Project structure

```text
app/          Next.js App Router pages (login, dashboard, trip detail, invite)
components/   UI components (map, itinerary, expenses, checklist)
lib/          Supabase clients, data layer, geocoding and formatting helpers
schema.sql    Database schema, RLS policies and triggers
```
