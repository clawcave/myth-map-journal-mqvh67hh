# Myth Map Journal

A playful mood journal that turns daily entries into a growing fantasy “map”: each day you pick a mood, add a short note, and the app generates a small themed tile (forest, cave, village, storm, etc.) that snaps onto a grid. Users can browse the map by date, filter tiles by mood/tag, and click any tile to view/edit the entry, with everything saved client-side in localStorage. Includes a lightweight “quest prompts” panel (random writing prompts) and an export/import feature to share or back up your map as JSON.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
