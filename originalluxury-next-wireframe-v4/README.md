# ORIGINALLUXURY — Next.js + Tailwind + Sanity (wireframe)
Upload the *contents* of this folder to the **root** of your GitHub repo (no extra nesting).

## Required env vars on Vercel
NEXT_PUBLIC_SANITY_PROJECT_ID=...
NEXT_PUBLIC_SANITY_DATASET=production
SANITY_API_VERSION=2023-10-10
# SANITY_READ_TOKEN=... (only if dataset is private)

## Paths
- app/ (layout.tsx, page.tsx, events/, studio/, globals.css)
- lib/ (sanity.client.ts, queries.ts)
- schemas/ (index.ts, event.ts, series.ts)
- sanity.config.ts
- tailwind/postcss configs, tsconfig, package.json
