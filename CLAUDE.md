# Community Events App

## Project Overview
A community-facing web app for discovering local events and cultural venues — music, art, theatre, science, and more. Audiences: adults, children, families.

- **Stack**: Next.js 16 (App Router), TypeScript, Tailwind CSS v4, React Context
- **Deployment**: Netlify (static export)
- **Deploy command**: `npm run build && npx netlify-cli deploy --prod --dir=out`

## Architecture

### Routes
- `/` — Home: hero, featured events, featured places
- `/events` — Filterable event listing (audience, category, date range)
- `/events/[slug]` — Event detail (12 events, pre-generated)
- `/places` — Cultural venues listing
- `/places/[slug]` — Place detail with upcoming events (6 places, pre-generated)

### Key Files
- `src/types/community.ts` — CommunityEvent, Place, EventFilters interfaces
- `src/data/community/events.ts` — 12 mock events (4 adults, 4 children, 4 family)
- `src/data/community/places.ts` — 6 cultural places
- `src/app/(community)/` — Route group: all community pages share layout
- `src/components/community/` — Shared components (cards, filter bar, header, footer)
- `src/app/globals.css` — Design tokens (@theme inline), skip-link, focus styles

### Design System
- Warm canvas palette: `#F8F5F0` background, `#3D5A4E` brand green
- System font stack (no external font dependency)
- WCAG 2.2 AA compliant: skip link, aria-live, aria-current, focus rings

## Today's date
Today's date is 2026-02-25.
