# Firebase Hosting + Google sign-in

Live mode sends an operator's Firebase token to the Cloud Run API; signed out, it reads the public endpoints.
Mock mode stays available; live mode never reads the demo login from localStorage.
Status at the freeze, 15 October 2026: live at https://hack2skill-510921.web.app (project `hack2skill-510921`),
`main` `b772bf9`. Routine deploys go through GitHub Actions, not a laptop; see "Deploy" below. Manual steps 1–5
are only for a new project.

1. Follow the backend setup in `ktp-asapify-be/docs/GCP.md`. The Firebase project id must match the backend.
2. Create a Firebase Web App, enable the Google provider and Authorized domains, then fill `.env.local`:

```dotenv
VITE_API_MODE=live
VITE_API_BASE=
VITE_FIREBASE_API_KEY=COPY_FROM_FIREBASE_WEB_APP
VITE_FIREBASE_AUTH_DOMAIN=COPY_FROM_FIREBASE_WEB_APP
VITE_FIREBASE_PROJECT_ID=SAME_PROJECT_ID
VITE_FIREBASE_APP_ID=COPY_FROM_FIREBASE_WEB_APP
VITE_PROVINCES_LAYER_URL=/mock/provinces.geojson
```

The bundled province boundary file comes from geoBoundaries; although it sits in the `mock` folder, it holds
boundary geometry, not detection points. Check the attribution before publishing.

3. Install dependencies from the lockfile and build:

```bash
npm ci
npm run build
```

4. Run the official Firebase CLI with an authorised account, then deploy to an explicit project:

```bash
npx firebase-tools login
npx firebase-tools deploy --only hosting --project "$ASAPIFY_PROJECT_ID"
```

`firebase.json` rewrites `/api/**` to `asapify-api` in Jakarta before the SPA fallback.
Make sure Cloud Run accepts public invokers at the transport layer and that **the API verifies the
Firebase ID token on every `/operator/**`**. `/api/v1/public/**` is open by design and marked CDN-cacheable. A Firebase token does not replace Cloud Run IAM;
without public transport, Hosting gets a 403 before the request reaches the app.

5. The first sign-in creates the Firebase user, but operator access is only granted after an admin
adds the custom claim `role=operator`. The admin checks the UID/email, then uses `tools/set_operator.py`
from the BE repository; the user signs out and in again. After that, operators add others by email in the Admin tab.
No team email is allowed automatically.

## Checks

- An old mock login never opens live-mode routes.
- While the Firebase session restores, the page waits instead of rushing to the login page.
- Operator requests send `Authorization: Bearer <ID token>`; the Firebase SDK refreshes the token.
- Signed out or as a non-operator: the map, region pages, Get alerts and About work read-only; `/admin` and
  `/api-contract` send you to sign in.
- Without engine data, the "data not available" message appears; never read it as safe data.
- The region detail page and its `/regions/:id` deep link work; the MapLibre worker is served as JavaScript.

Proven on the live project: Google sign-in, the `/api/**` rewrite, live engine data on the
map, the day player, the public read-only views and linking the Telegram group. Still to record: one published
alert arriving in the group. The MapLibre chunk size warning stays: it is lazily loaded on the map route.

## Deploy

The `.github/workflows/deploy-firebase.yml` workflow runs on every push to `main` (docs-only changes are skipped).
It builds live mode, deploys Hosting through Workload Identity Federation (account `asapify-firebase-deployer`,
no key file), then checks that the site serves the new bundle and that `/api/v1/health` still answers through
the rewrite. The only repository secret is `VITE_FIREBASE_API_KEY`. To redeploy `main` without a new commit:

```bash
gh workflow run "Deploy ASAPify Frontend" --repo KRL-TEAM-PROJECT/ktp-asapify-fe --ref main
```

Merge only reviewed changes to `main`. This workflow never changes the backend, Firestore rules or IAM.
If a release misbehaves, roll it back in the Firebase console (Hosting → release history → Roll back).

References: https://firebase.google.com/docs/hosting/cloud-run and
https://firebase.google.com/docs/auth/admin/custom-claims.

## Alerts in Telegram

Alerts go to the team's Telegram group, nowhere else. In the **Admin** tab (Telegram groups), an operator gets a
one-time `/start@<bot> <code>` message, sends it in the group (the bot answers "Linked."), and saves the group's
invite link; the ASAPify bot then posts every published alert there. The public **Get alerts** page (`/join`, no
sign-in) shows a Join button for each group that has an invite link. The group "ASAPify Notified" is linked; its
invite link still has to be saved. The backend side is in the BE repository's `docs/NOTIFICATIONS.md`.

`notification-sw.js` is the retired service worker of the old /notifications page (offline inbox and push). It now
deletes its caches, unregisters itself and reloads open tabs, so no browser keeps an old cached build. Firebase
Hosting serves it no-cache. Delete it, its build entry and the Hosting header once no browser can still hold it.

Project: `hack2skill-510921` (number `950889990251`). The Firebase Web App is registered; its configuration is in the deploy workflow.
