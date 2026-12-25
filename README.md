# PULSE AFTER DARK

**The night, live around you.**

Privacy-first, real-time social discovery for gay men — merging a live map and profile grid into one split-canvas screen, without the bots, stale pins, paywalled filters, or weak privacy of the incumbents.

Domain: pulseafterdark.app (purchased Dec 24, 2026)

## What's here
- `index.html` — interactive launch preview (split map+grid, draggable sheet, free filters, Signal Match, spots, chat, Drop Pin, Ghost Mode, Panic Lock). Illustrative profiles.
- `docs/backend-schema-and-api.md` — full production design: PostgreSQL + PostGIS schema, Redis TTL/presence, REST + WebSocket contract, privacy architecture, Docker deployment.

## Differentiators
- Zero-stale pins: 90-minute auto-expire
- Fuzzy Location Vault: randomized offset, user-controlled radius, Ghost Mode
- Verified real-human liveness badge, no stored ID/selfie
- Free core filters, forever
- Panic Lock decoy, expiring photos, safety check-ins

## Roadmap
1. Launch preview live on domain
2. Real backend (accounts, PostGIS, WebSockets) per docs/
3. Reno-first invite launch, city by city
4. PWA install; app-store decision later

## Run locally
Open `index.html` in a browser, or: `npx serve .`
