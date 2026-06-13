# concerts

Go to more shows you'll actually love. This tool learns your taste from
**Spotify** (and optionally **SoundCloud**) — the artists you follow, your top
artists, your liked songs and their genres — then casts a wide net for **concerts
and club nights** across **Resident Advisor**, **Bandsintown/Songkick**, and
(opt-in) **DICE / Shotgun**; scores each by how well its lineup and genres match
your taste; drops the best few per week on your **Google Calendar** with the
ticket link; and pings your **iPhone and desktop** at once via **Telegram** to
**🎟 Get ticket**, mark **👍 Going**, or **🗑 bin it** — tapping bin removes it
from your calendar automatically.

It's the `network-event` design applied to music: one canonical `Concert` model,
a pure deterministic curation pipeline, swappable source/calendar/notifier
adapters, and a single `serve` process for always-on hosting. The one new idea is
a **taste profile** — see `ARCHITECTURE.md`.

## How it decides

Two complementary ways to find a show:

- **Artist-driven** (Bandsintown, Songkick): for each artist you like, is there a
  gig near you? Every hit is a guaranteed match — highest precision, highest trust.
- **Scene-driven** (Resident Advisor, DICE, Shotgun): pull a city's listings, then
  match each lineup against your taste. Wider, noisier, great for discovery.

The `match.mode` knob in `config.yaml` sets strictness:
`artist` (only known acts) · `genre` (also genre matches, the default) · `any`
(everything in-city, ranked by score).

## Install

```bash
python -m venv .venv && .venv\Scripts\activate      # Windows
pip install -e .
mkdir data
copy .env.example data\.env                          # secrets live in data/ (git-ignored)
```

Secrets always live in **`data/.env`** (same convention as network-event): the
loader reads `data/.env` first, so the same file works locally and in the
mounted Docker volume. `service_account.json` and `state.db` go in `data/` too.

## Configure

- `config.yaml` — city, `lookahead_days`, `max_per_week`, `match.mode`, weights,
  and which taste/event sources are on. No secrets here.
- `.env` — `TELEGRAM_*`, `SPOTIFY_*`, `BANDSINTOWN_APP_ID`, optional source keys.

### Spotify (the taste backbone)
1. developer.spotify.com → **Create app** → copy **Client ID** + **Client Secret**.
2. In the app settings add the Redirect URI exactly: `http://127.0.0.1:8888/callback`.
3. Put the ID/secret in `.env`, then mint a refresh token **once**:
   ```bash
   python scripts/spotify_auth.py
   ```
   Log in, approve (read-only scopes), and paste the printed
   `SPOTIFY_REFRESH_TOKEN=…` into `.env`. The app refreshes access tokens itself
   thereafter — nothing expires, nothing to renew.

### Bandsintown (artist → event bridge)
Register a free `app_id` at artists.bandsintown.com/support/public-api and set
`BANDSINTOWN_APP_ID` in `.env`. This is the most reliable event source.

### Resident Advisor
GraphQL, no key. Set `sources.resident_advisor.areas` to your city's RA area id
(Paris is commonly **44** — confirm it from the area in any `ra.co/events/…` URL).

### Telegram (5 min)
1. Message **@BotFather** → `/newbot` → copy the token into `.env`.
2. Message your new bot once, then open
   `https://api.telegram.org/bot<TOKEN>/getUpdates` and copy `chat.id` into `.env`.

### Google Calendar (one-time, no browser)
A **service account** writes to your calendar — no OAuth consent, no expiry.
1. Google Cloud Console → enable **Calendar API** → **Service Accounts → Create**
   → **Keys → Add key → JSON** → download it.
2. Save it as `data/service_account.json` (and `service_account.json` locally).
3. Copy its `client_email`; in **Google Calendar → Settings → [your calendar] →
   Share with specific people**, add it with **“Make changes to events”**.
4. In `config.yaml`, set `calendar_id` to **your** calendar address (your gmail).

### SoundCloud / DICE / Shotgun (optional, quarantined)
Off by default. They target undocumented endpoints, so enable them only after
verifying on a `scan --dry-run`. SoundCloud needs your session `SOUNDCLOUD_*`
values; DICE/Shotgun take a verified `endpoint`/`query` in `config.yaml` (see the
commented blocks there). If one breaks, the per-source guard keeps the rest running.

## Run

```bash
concerts taste                 # preview your taste profile — no calendar/Telegram/Google
concerts scan --dry-run        # preview the picks it would schedule — no side effects
concerts scan                  # discover → curate → calendar; reconciles reschedules
concerts remind                # nudge for shows within reminder_hours (run on a timer)
concerts listen                # resident: react to Going / Not-interested taps
concerts serve                 # all-in-one: scan + remind on a schedule AND listen
```

Start with `concerts taste` then `concerts scan --dry-run` — both need only your
taste-source secrets, so you can validate matching before wiring Google/Telegram.

## Deploy

### A) One always-on container — recommended, works when your PC is off
```bash
mkdir -p data
cp config.yaml data/config.yaml      # set calendar_id, RA area, sources
cp .env.example data/.env            # fill TELEGRAM_*, SPOTIFY_*, BANDSINTOWN_APP_ID
cp service_account.json data/        # optional Google Calendar; share the calendar
docker compose up -d --build
docker compose logs -f
```
All state (config, `.env`, `state.db`, key) lives in `./data`, mounted at `/data`.

**Free 24/7:** the same image runs on an always-free VM (e.g. Oracle Cloud) or a
Raspberry Pi. For managed, `fly.toml` is included (`fly deploy`).

### B) Local Windows, split processes (no Docker)
Task Scheduler: `concerts scan` daily, `concerts remind` hourly, and `concerts
listen` resident (restart on failure) — or just run `concerts serve` under one
task/`nssm` service.

## How a tap behaves
- **🎟 Get ticket ↗** — opens the ticket page; the show stays on your calendar.
- **👍 Going** — marks it `CONFIRMED` (tracked) without leaving Telegram.
- **🗑 Not interested** — deletes it from Google Calendar (`CANCELLED`).

`scan` is idempotent and reconciles reschedules: if a known show's time changes,
its calendar entry is patched and the reminder re-armed.

## Test
```bash
pytest                    # offline: pipeline matching, taste profile, source
                          # parsers on fixtures, orchestrator scan/serve/cancel
```
All deterministic and network-free — sources are faked, parsers run on fixtures.

## Project layout
```
src/concerts/
  models.py          Concert model + identity/normalization (title + artist)
  taste.py           TasteSignal → TasteProfile (artist/genre affinities, matching)
  config.py          yaml + .env loader (match mode, weights, schedule)
  store.py           SQLite state (uid ↔ gcal_id ↔ status)
  pipeline.py        filter → score → dedupe → weekly resolution (pure)
  calendar_sync.py   Google Calendar adapter (ticket link in body)
  notifier.py        Telegram send + long-poll (Get ticket / Going / bin)
  orchestrator.py    taste() / scan() / remind() / listen() / serve()
  cli.py             entrypoints
  sources/
    spotify · soundcloud                         (taste)
    resident_advisor · bandsintown · songkick · dice · shotgun   (events)
    _http · _util · _parse                       (shared)
scripts/spotify_auth.py    one-time refresh-token minter
tests/                     pipeline · taste · sources · orchestrator
Dockerfile · docker-compose.yml · fly.toml   one-container deploy
```

## Source status (built 2026-06 — verify live sources on first run)
| Source | Type | Method | Status |
|---|---|---|---|
| Spotify | taste | Official Web API, refresh-token | ✅ stable; mint token once |
| SoundCloud | taste | Internal api-v2 + session token | ⚠️ off by default, quarantined |
| Resident Advisor | event | GraphQL `eventListings` by area | ⚠️ confirm area id + schema on first run |
| Bandsintown | event | Official-ish REST per artist | ✅ free app_id; most reliable |
| Songkick | event | Official REST per artist | ⚠️ off; needs key by request |
| DICE | event | Undocumented endpoint (config-driven) | ⚠️ off, quarantined; set verified endpoint |
| Shotgun | event | Undocumented GraphQL (config-driven) | ⚠️ off, quarantined; paste verified query |

> Built from known API shapes without live calls. The pipeline, parsers and
> taste logic are unit-tested; confirm each live source with `concerts scan
> --dry-run -v` and watch the source-errors section. Per-source isolation means
> an unverified source fails safe without dropping the others.
#   C o n c e r t s  
 