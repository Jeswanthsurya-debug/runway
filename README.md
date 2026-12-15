# runway
# Runway — every crate has a clock

> A live freshness clock for harvested produce. Runway tells you how many **sellable hours** each lot has left, re-forecasts when storage warms or a heatwave hits, and reroutes the lot to the best-paying buyer it can still reach before it spoils.

Built by **Team Dune** for **PRPCEM Hackathon '27** · Problem statement **PS-08: Climate-Resilient Post-Harvest Storage & Supply Chain Optimization**.

Team leader: Jeswanth Surya

## The problem
Heat, slow transport and poor storage spoil crops, and the loss is usually found after it has already happened.

## The idea
Treat shelf life as a time-decaying asset, like a flight board.

1. Every lot gets a live clock of sellable hours, driven by storage temperature and heatwave forecast.
2. When the hours run short, Runway finds the best-paying buyer still reachable in time (with a 2-hour safety margin).
3. The farmer sees the extra money per kg compared with dumping at the local mandi.

### The model
Temperature-based (Q10) shelf-life decay:

```
runway_hours = (quality - 0.30) * L0 * 2.5 ^ ((10 - T) / 10)
```

- `quality`: 0–1, current quality of the lot
- `L0`: shelf life in hours at 10 °C for that crop
- `T`: storage temperature in °C (plus any heatwave offset)
- 0.30 is the quality floor below which the lot is unsellable

The Q10 value (2.5) and crop shelf lives are placeholders. Calibrate them per crop before relying on the numbers.

## What is in this repo

| Path | What it is |
|---|---|
| `web/index.html` | The app front end: lots board, heatwave slider, reroute. Runs in **demo mode** with sample data, or **live mode** once Clerk and the API are configured |
| `web/showcase.html` | Art-directed one-page site (stacked sections, route lap animation, timeline, live demo). Self-contained, sample data only |
| `src/index.ts` | Cloudflare Worker API (lots, readings, reroute, photos), Clerk-authenticated |
| `schema.sql` | D1 database schema |
| `wrangler.jsonc` | Worker config with D1 and R2 bindings |
| `trigger/spoilage-watch.ts` | Trigger.dev scheduled task, checks at-risk lots every 15 minutes |
| `src-main.tsx` | Clerk sign-in entry for a Vite + React front end |
| `.dev.vars.example` | Names of the secrets the Worker needs |
| `docs/` | Pitch deck (PPTX) and promo video |

## Tech stack
- **Front end:** plain HTML, CSS and JavaScript, canvas animation
- **Auth:** Clerk (email verification code and passkeys)
- **API and storage:** Cloudflare Workers, D1 (database), R2 (photos)
- **Background jobs:** Trigger.dev

## Run the demo
Open `web/showcase.html` or `web/index.html` in a browser. With no keys set, both run on built-in sample data.

## Go live
1. **Clerk:** create an application. In the Dashboard enable Email with *verification code* and enable *Passkeys*. Copy the publishable and secret keys.
2. **Cloudflare:**
   ```bash
   npm i @clerk/backend && npm i -D wrangler @cloudflare/workers-types
   npx wrangler login
   npx wrangler d1 create runway          # paste database_id into wrangler.jsonc
   npx wrangler d1 execute runway --remote --file=schema.sql
   npx wrangler r2 bucket create runway-photos
   npx wrangler secret put CLERK_SECRET_KEY
   npx wrangler secret put CLERK_PUBLISHABLE_KEY
   npx wrangler secret put INTERNAL_TOKEN
   npx wrangler deploy
   ```
3. **Front end:** in `web/index.html` set `CFG.CLERK_PK` to your publishable key and `CFG.API` to your Worker URL. Set `ALLOWED_ORIGIN` on the Worker to the address you serve the page from.
4. **Trigger.dev:**
   ```bash
   npx trigger.dev@latest login
   npx trigger.dev@latest init
   # copy trigger/spoilage-watch.ts into src/trigger/
   # set RUNWAY_API and INTERNAL_TOKEN in the Trigger.dev dashboard
   npx trigger.dev@latest dev
   ```

Never commit real keys. Use `.dev.vars` locally and `wrangler secret` in production.

## API
All routes except `/internal/at-risk` need a Clerk session token in `Authorization: Bearer <token>`.

| Method | Route | Purpose |
|---|---|---|
| GET | `/lots` | List your lots with `runway_h` |
| POST | `/lots` | Create a lot (`name`, `l0_hours`, `temp_c`, optional `quality`) |
| DELETE | `/lots/:id` | Delete a lot |
| POST | `/lots/:id/reroute` | Best reachable buyer for a lot (`heat` optional) |
| POST | `/readings` | Record a temperature reading |
| PUT | `/photos/:name` | Upload a photo to R2 |
| GET | `/internal/at-risk` | Lots under 12 sellable hours (needs `x-internal-token`) |

## Status
- The demo pages work with sample data. Prices and lots shown are illustrative, not real market data.
- The Worker, database and Trigger.dev task are written but **not yet deployed or tested end to end**.
- Alerts currently only log at-risk lots. Sending email, SMS or WhatsApp still needs a provider.

## Roadmap
- Per-crop calibration of shelf-life data
- Real mandi price feeds
- Low-cost temperature sensors and offline entry
- Regional-language UI and WhatsApp alerts

## Team
**Team Dune** · Jeswanth Surya (team leader)

## License
Add a license before publishing (for example MIT).
