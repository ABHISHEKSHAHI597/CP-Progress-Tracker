# CP Progress Tracker

Tracks a group of Codeforces handles: ratings, solved problems, contest history,
and a 30-day form leaderboard, plus a calendar of upcoming contests on
Codeforces, LeetCode, CodeChef and AtCoder.

**Live:** https://cp-progress-tracker-red.vercel.app

| Layer | Stack |
| --- | --- |
| Frontend | React 19, Vite 8, Tailwind CSS 4, React Router 7, Recharts |
| Backend | Express 5, Mongoose 9 (MongoDB), node-cron, Helmet, express-rate-limit |
| Hosting | Vercel (frontend and `/api` proxy), Render (backend) |

## Pages

| Path | Page | What it shows |
| --- | --- | --- |
| `/` | Overview | The roster on a rating ladder, with live search by handle |
| `/leaderboard` | Standings | Everyone ranked by 30-day form score, searchable |
| `/contests` | Progress | Rating history charts for each handle |
| `/calendar` | Calendar | Upcoming contests across the four platforms |
| `/login`, `/admin` | Admin | Add and remove tracked handles (admin session required) |

### The form score

Standings are ranked by a score over the last 30 days
(`frontend/src/lib/score.js`):

```text
score = Q · (A/1000)² · 2^((A − U)/400) · (1 + 0.05·C)

Q  distinct rated problems solved in the last 30 days
A  their average difficulty
U  the user's current rating (800 if unrated)
C  contests entered in the last 30 days
```

Solving above your own rating is worth exponentially more, so volume alone does
not carry anyone to the top.

---

## Run it

```bash
git clone <repository-url>
cd cp-progress-tracker

cp backend/.env.example backend/.env   # then fill it in — see below
./script.sh                            # installs, starts both, opens the browser
```

`./script.sh` checks your Node version, creates any missing env files from the
examples, installs dependencies on first run, starts the API on port 5000 and
the web app on port 3000, waits for both to answer, and opens
http://localhost:3000. Ctrl-C stops both. It refuses to start while
`backend/.env` still has `<placeholder>` values.

| Command | What runs |
| --- | --- |
| `./script.sh` | Development. Hot reload on both sides. Web on `:3000` |
| `./script.sh prod` | Production. Built frontend served by Vite preview on `:4173`, API with `NODE_ENV=production` |

Set `NO_OPEN=1` to skip opening the browser.

Requires Node.js 20.19 or newer (Vite 8's floor) and a MongoDB connection string.

---

## Environment files

All local, none committed. Only `backend/.env` is required; `./script.sh`
creates it and both frontend files from the `.env.example` files.

The backend loads, highest precedence first, `.env.<mode>.local`,
`.env.<mode>`, then `.env`, where the mode is `NODE_ENV` (default
`development`). The first file to define a value wins.

### `backend/.env` — secrets, shared by every mode

```env
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/cpProgressTracker
JWT_SECRET=<a long random string>
ADMIN_USERNAME=<admin login name>
ADMIN_PASSWORD=<admin login password>
# PROXY_SECRET=<a long random string>   production only, see Deployment
```

`MONGODB_URI` comes from MongoDB Atlas under Connect → Drivers. Generate
`JWT_SECRET` and `PROXY_SECRET` with `openssl rand -hex 32`. The admin pair is
read only by `npm run seed`, which creates or resets that account.

### `backend/.env.development` — optional, loaded by `npm run dev`

```env
PORT=5000
FRONTEND_URL=http://localhost:3000,http://localhost:4173
```

### `backend/.env.production` — loaded by `npm run start:prod`

```env
PORT=5000
FRONTEND_URL=https://your-site.vercel.app
```

`FRONTEND_URL` is the CORS allowlist and accepts a comma-separated list, so one
file can cover the dev server and the deployed site at once. It is optional in
development (an empty list allows every origin) and required in production,
where the API refuses to boot without it.

| Backend variable | Default | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | required | MongoDB connection string |
| `JWT_SECRET` | required | Signs the admin session token |
| `FRONTEND_URL` | required in production | CORS allowlist, comma-separated |
| `PORT` | `5000` | API port |
| `PROXY_SECRET` | unset | When set, `/api` only answers calls carrying it (see Deployment) |
| `TRUST_PROXY` | `2` | Proxy hops in front of the API, for `req.ip` |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | — | Read only by `npm run seed` |

### `frontend/.env.development` and `frontend/.env.production`

```env
VITE_API_URL=/api
```

A path, not a URL. The app calls its own origin and something in front forwards
the request: Vite's proxy in development and local preview, and the rewrite in
`frontend/vercel.json` in production. The API's hostname never reaches the
browser, which keeps the site working on networks that cannot resolve it, and
makes every request same-origin.

Vite picks the file by mode: `npm run dev` reads the first, `npm run build`
reads the second. Values are baked into the bundle at build time, so never put a
secret in a `VITE_` variable.

Anything already exported in the shell, or set in a hosting dashboard, beats
every file. On Vercel and Render, set the variables there and skip the files.

---

## Create the admin account

```bash
cd backend
npm run seed
```

Reads `ADMIN_USERNAME` and `ADMIN_PASSWORD` from `backend/.env`. Running it
again resets the password for that account.

## Rebuild every handle

```bash
cd backend
node scripts/resync.mjs
```

Refreshes profiles, then rebuilds each handle's stats from its full Codeforces
history (about 4 seconds a handle) and prints what changed. Run it after
changing how any 30-day figure is derived, since the incremental sync never
revisits submissions it has already counted.

---

## Running the parts by hand

```bash
cd backend  && npm install && npm run dev        # API  → :5000
cd frontend && npm install && npm run dev        # web  → :3000
```

Production:

```bash
cd backend  && npm run start:prod
cd frontend && npm run build && npm run preview  # web → :4173
```

---

## Layout

```text
backend/
  server.js                 entry point
  seedAdmin.js              creates or resets the admin account
  scripts/resync.mjs        full rebuild of every handle
  src/app.js                Express app: Helmet, CORS, proxy gate, routes
  src/config/               env loading and validation, session cookie options
  src/routes/               users, admin, contests, calendar
  src/controllers/          request handlers for each route
  src/middleware/           admin auth, proxy gate, login and refresh limiters
  src/models/               User and Admin schemas
  src/services/             Codeforces client and sync, contest schedules
  src/utils/                30-day window stats, stat builder, schedule helpers
  src/cron/                 scheduled refresh of tracked users
frontend/
  middleware.js             Vercel edge middleware that forwards /api
  vercel.json               /api rewrite, SPA fallback, security headers
  src/lib/rank.js           the Codeforces tier scale the UI is built on
  src/lib/score.js          the 30-day form score
  src/lib/search.js         handle search
  src/components/           nav, ladder, roster rows, figures, search box
  src/pages/                Overview, Standings, Progress, Calendar, Login, Admin
  src/services/             API clients
script.sh                   starts everything
```

## How the data refreshes

Three jobs at three cadences, because the data moves at three speeds.

| Job | Every | Cost |
| --- | --- | --- |
| Profiles | 5 min | one request for the whole roster |
| Submissions | 30 min | one small page per handle, only what is new |
| Repair | hourly | a full rebuild of the two stalest handles |

Contest history is not on a timer. It is fetched only for handles whose rating
moved, which the profile job reports.

Every call goes through one queue that holds to the Codeforces limit of a
request every two seconds, and retries on 403 rather than dropping the handle.

Anyone can also refresh a single handle from the site, which is one request for
that person rather than a faster timer for everyone. It is capped by a one
minute per-handle cooldown and a per-address limit, and it joins a sync already
in progress instead of starting a second one.

Submissions sync against a stored watermark, so a handle with nothing new costs
one small request and no database write. The repair pass exists because a
watermark cannot notice a rejudge; rebuilding the oldest handles keeps the
incremental state honest. A handle with no watermark is rebuilt from scratch,
which is also how an existing database migrates itself after this is deployed.

Each job skips a tick rather than stacking on a run that is still going. On
start the server runs one profile refresh immediately.

The calendar takes Codeforces contests from its API. LeetCode, CodeChef and
AtCoder contests are computed from their fixed weekly and biweekly schedules.

## API

```http
GET    /health
GET    /api/users
POST   /api/users            admin session required
POST   /api/users/:id/refresh   rate limited, no session
DELETE /api/users/:id        admin session required
POST   /api/admin/login      sets the session cookie
POST   /api/admin/logout     clears it
GET    /api/admin/session    reports whether the cookie is still valid
GET    /api/calendar
GET    /api/contests/leaderboard
```

The admin session is a JWT in an HttpOnly, SameSite=Strict cookie, so no
script on the page can read it and the browser will not attach it to a request
from anyone else's site. The app cannot see the cookie either, which is why it
asks `/api/admin/session` on load instead of checking storage. The session
lasts one hour.

Login is limited to 5 attempts per address every 15 minutes. Separately, 8
failed attempts lock the account itself for 15 minutes, so rotating addresses
does not help. The public refresh endpoint allows 12 calls a minute per
address on top of its per-handle cooldown.

## Deployment

Frontend on Vercel, backend on Render. Set the environment variables in each
dashboard rather than shipping the files, and add the deployed site's origin to
`FRONTEND_URL` so CORS lets it through.

The browser only talks to Vercel. `frontend/vercel.json` rewrites `/api` to
the Render backend and sets the security headers (CSP, `X-Frame-Options`, and
others). When `API_ORIGIN` and `PROXY_SECRET` are set on Vercel,
`frontend/middleware.js` forwards `/api` itself instead, adding the secret and
the visitor's IP as headers.

| Vercel variable | Purpose |
| --- | --- |
| `VITE_API_URL` | `/api` |
| `API_ORIGIN` | The backend's URL |
| `PROXY_SECRET` | Same value as on the backend |

With `PROXY_SECRET` set on the backend, it refuses API calls that skip the
proxy, and the rate limiters key on the forwarded visitor IP instead of
counting proxy hops. `/health` stays open for the host's health check. Neither
Vercel variable may carry the `VITE_` prefix, which would bake it into the
public bundle.

## Licence

MIT. Built by Abhishek Shahi.
