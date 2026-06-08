# Socket.Kill — V2

Real-time EVE Online killmail feed. Kills stream to the browser the
moment they're processed, no refresh, no polling. 

This repo is the **frontend only**. It connects to a private backend
over WebSocket for the live kill stream and to a REST API for kill
detail and archive lookups. The backend is not public.

## How it works

The frontend opens a Socket.io connection to a whitelisted web socket connection and
listens for kill events. Each kill is filtered through a normalized into the feed, side car 
had been running alongside the backend caching images to improve performance further 
alongside client side rules on the edge to further cache killmails and data. Data is ran through multiple caching
layers and filters to allow for data manipulation and presentation.

Numerous aspects of the front end were AI assisted mainly because I hate doing front end coding.

## Stack

- **Astro** — static shell and routing
- **Svelte 5** (runes) — reactive components, feed and filter logic
- **Tailwind 4** — styling
- **Cloudflare Pages** — hosting and edge

