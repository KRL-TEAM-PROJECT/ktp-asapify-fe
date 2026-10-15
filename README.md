# ktp-asapify-fe

The ASAPify web app (Google Cloud AI Builder Cup 2026), live at https://hack2skill-510921.web.app. Every 10 minutes
the backend's risk engine rates 65 peat regions of Sumatra and Kalimantan from Himawari-9 and GK2A
(SAFE < WARNING < ALERT, plus NO_OBSERVABLE). This app shows them on a map with each slot's hot pixels and the VIIRS
detections beside them, plays back any archived day, explains each region, and lets operators verify an ALERT with
the Gemini agent and publish it to the team's Telegram group.

- Design rules: [docs/MOBILE_FIRST.md](docs/MOBILE_FIRST.md) (mobile first and the brand manual's visual language).
- Deployment, sign-in and the Telegram group: [docs/GCP.md](docs/GCP.md).
- The interface, code and API are English only.

## Development freeze, 15 October 2026

Development is frozen at this state for the submission (17 October 2026). Until then `main` only takes fixes for
something broken in the live demo: no new features, refactors or dependency upgrades.

## Who sees what

| Page | Everyone | Operators also |
|---|---|---|
| Regions `/` | The map, the region list, status filters, the day player and calendar | The agent's daily quota |
| Region `/regions/:id` | Status, ΔT / humidity / cloud timeline, satellites, Fuzzy MAUT utilities, status changes, the agent's latest result, the decision state | Re-verify, Publish and Reject |
| Get alerts `/join` | A Join button for each Telegram group that has an invite link | |
| About `/about` | How ASAPify works and its limits | |
| Admin `/admin` | | Telegram groups (link the bot, invite link, unlink) and Operator access |
| API contract `/api-contract` | | Every endpoint, schema and error code |

Only operators sign in (Google, custom claim `role=operator`). Signed out, the app reads the backend's public,
CDN-cached endpoints, which carry no operator names. `/notifications` from earlier builds redirects to `/join`.

## Running

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # tsc --noEmit + vite build → dist/
```

Copy `.env.example` to `.env` when you need to change the mode:

| Variable | Value | Meaning |
|---|---|---|
| `VITE_API_MODE` | `mock` (default) / `live` | `mock` = fictional data without a backend; `live` = `asapify-api` |
| `VITE_API_BASE` | URL | API base for live mode; empty = same origin (`/api` is proxied to `:8080` in dev) |
| `VITE_PROVINCES_LAYER_URL` | GeoJSON URL | Province boundary layer (live mode) |
| `VITE_FIREBASE_*` | public web config | Google sign-in in live mode |

## Deploy

GitHub Actions deploys every merge to `main` to Firebase Hosting in live mode (see [docs/GCP.md](docs/GCP.md)).

Vercel is only for mock-mode previews: settings come from `vercel.json` (Vite, `npm ci`, `npm run build`, output
`dist/`, every path to `index.html`, `/maplibre/*.mjs` served as JavaScript). Needs Node ≥ 22.12.

> The mock-mode demo login protects nothing: anyone with the URL can enter. That is fine while the data is
> fictional; live mode uses Firebase Auth.

## Mock mode

The real 65 regions and peat shapes from `public/regions.geojson` (built by the backend's `tools/build_regions.py`;
copy it here when the region list changes), with generated 10-minute slots up to 12 Oct 2026 01:10 UTC+7 and a day
archive from 5 Oct, rated by a copy of the backend rules so every status appears. Re-verify returns a sample result
after about 1.5 s; decisions live in memory. One demo Telegram group; its link only opens Telegram.

## Light map and weak networks

- Each route loads only its own code; MapLibre loads only on the map. Fonts (Plus Jakarta Sans, JetBrains Mono) are
  self-hosted through `@fontsource`.
- Lite mode switches on with data saver, RAM ≤ 2 GB, ≤ 2 cores (or ≤ 4 cores with RAM ≤ 4 GB), or reduced motion:
  plain basemap, no camera animation, pixel ratio 1, no transform motion. A choice saved on the device
  (`asapify.lite`) overrides the detection.
- Province boundaries: geoBoundaries IDN ADM1 (ODbL, © OpenStreetMap contributors), simplified, in `public/mock/`.
- Basemap: OpenFreeMap `positron` (light) / `dark` (dark), no API key.

## Motion

Animation uses [`motion`](https://motion.dev) through `m` from `src/motion` inside `LazyMotion`: a small core ships
first and the full features load later as the `features` chunk (if it fails, `<html>` gets `no-motion`). Pages and
cards fade in, the active navigation mark slides, the region list reorders in place, and the bottom sheet follows
the finger. Motion is short and settled (no bounce). Reduced motion and lite mode keep opacity fades only.

## Technical notes

- MapLibre 6 loads its module worker from a separate file: the `maplibreWorker` plugin in `vite.config.ts` serves
  `maplibre-gl-worker.mjs` and `maplibre-gl-shared.mjs` under `/maplibre/` and copies them to `dist/maplibre/`.
- The API contract data lives in `src/contract/spec.ts`; TypeScript types in `src/types.ts`.
- `notification-sw.js` is a retiring service worker from the old `/notifications` page; it clears its caches and
  unregisters itself (see [docs/GCP.md](docs/GCP.md)).
