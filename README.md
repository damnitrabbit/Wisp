# N0TRACE

**Talk to strangers. Leave no trace.**

An anonymous, ephemeral place for late nights. Talk 1:1 or drop into voice pods with kind strangers, vent and burn it, or leave an echo that fades in 24 hours. No sign-up, no accounts, nothing about you stored.

🌙 **Live at [notrace.chat](https://notrace.chat)** · open nightly 10pm–2am (India time)

<!-- SCREENSHOTS: add 2–3 images here once captured.
     Suggested: the home/board, a 1:1 voice call with the live waveform, the echoes wall.
     e.g.  ![Home](docs/screenshots/home.png)  -->
> _Screenshots coming soon._

---

## What it is

- **1:1 talk** — Text first, matched with whoever's waited longest. Either side can ask to switch to voice; both must agree.
- **Voice pods** — 25 themed rooms, up to 10 people each. The first two people in are mods; everyone else listens and can raise a hand. Stay on stage 2.5 minutes and you become a mod yourself.
- **Echoes** — A wall of short voice notes (≤30s) and text that disappears after 24 hours.
- **Tonight's question** — One shared prompt everyone sees, changing each night.
- **Burn & time capsule** — Vent and let it go; or send one note to your future self.

Everything is anonymous (you get a name like `quiet_otter_42`) and nearly everything lives only in memory — gone when a chat ends, a room empties, or the server restarts.

## Stack

| Part | Tech |
|---|---|
| Web | Next.js 15 (App Router), React 19 — hosted on **Vercel** |
| Realtime server | Node + **Socket.IO** signaling — hosted on **Northflank** (single instance) |
| Voice | **WebRTC** peer-to-peer audio, with **Cloudflare TURN** as fallback relay |
| Durable echoes | **Redis** (write-through, 24h TTL) — optional; memory-only without it |
| Shared rules | `packages/shared` — limits, room list, error codes, pod hours |

```
apps/server      Node + Socket.IO signaling server (Northflank)
apps/web         Next.js site (Vercel)
packages/shared  limits, channels, error codes, pod hours used by both
design/v5        the design generators — the source of truth for the UI
```

## How it works

- **Audio is peer to peer** (WebRTC). The server only passes connection messages between browsers, so it never carries voice — calls fall back to a Cloudflare TURN relay only when a direct connection is impossible.
- **Nothing is stored.** All session state lives in memory and disappears when a room empties, a chat ends, or the server restarts. The one exception — the 24h echoes wall — is a write-through Redis cache whose TTL equals the note's own lifetime, so storage forgets a note at the exact moment the app does.
- **The design is the source of truth.** Screens are generated from design files in `design/v5/` and rendered as live React by `apps/web/v5/Screen.js`, so the UI never drifts from the design.

## Run locally

```bash
npm install
npm run dev:server     # signaling on http://localhost:8080
npm run dev:web        # site on http://localhost:3000
npm test               # server tests
```

Copy `apps/server/.env.example` and `apps/web/.env.example` to `.env` files and fill in as needed. Everything has sensible local defaults — it runs with no configuration (echoes are memory-only and voice is STUN-only until you add Redis / TURN credentials).

## Deploy

**Server → Northflank** (free Developer Sandbox)
- New service → combined (build + deploy) → this repo, branch `main`
- Build: Dockerfile, path `/apps/server/Dockerfile`, context `/`
- Port `8080`, HTTP, public
- Instances: **1** (state is in memory; more than one would split the rooms)
- Env: see `apps/server/.env.example`

**Site → Vercel** (free Hobby plan)
- Import this repo, Root Directory `apps/web` (framework: Next.js, defaults are fine)
- Env: `NEXT_PUBLIC_SIGNAL_URL` = the Northflank URL
- Then add the Vercel URL to the server's `ALLOWED_ORIGINS`

## How it was built

N0TRACE was built by a **product designer**, with AI pair-programming for the implementation. The distinctive part is its design pipeline: the UI is **generated from design files** (`design/v5/*.py`) and rendered as live React by `apps/web/v5/Screen.js`, so the design is the source of truth rather than something re-implemented by hand. The "leave no trace" promise is an architectural constraint, not a tagline — voice goes browser-to-browser so the server never carries it, session state lives only in memory, and the one thing that persists forgets itself after 24 hours.

---

© 2026 N0TRACE · dug up by Damn_It_Rabbit
