# Anivexa Edge API — simplified Cloudflare build

A lightweight edge-compatible edition for Cloudflare Workers and Pages. No Node.js server, database, environment variables, or proxy required.

## Routes
- `GET /` — API information
- `GET /health` — health check
- `GET /search?q=naruto` — AniList search (`page` and `limit` optional)
- `GET /anime/1` — anime by AniList ID

## Workers deployment
1. Create a Worker in the Cloudflare dashboard.
2. Paste `worker.js` into the editor and deploy. The API is available at `https://YOUR-WORKER.workers.dev`.

CLI: `npm install`, `npx wrangler login`, then `npm run deploy`.

## Pages deployment
Deploy this folder as a Pages project. Set build command to empty and output directory to `public`. Keep the `functions` folder at project root. The API is available under `/api/*`, for example `/api/search?q=naruto`.

## Compatibility note
The uploaded original is a Node.js scraper with provider extractors and playback resolvers. Modules use Node filesystem, child-process, VM, SOCKS, and browser tooling that do not run as-is in Cloudflare Workers. This edge edition deliberately provides AniList metadata endpoints only; it does not claim to preserve the original provider scraping, watch, or stream routes. Those require separate provider-by-provider ports.
