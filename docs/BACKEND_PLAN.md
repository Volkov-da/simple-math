# Phase 4 plan: backend, auth and problem data (Hetzner)

**Status:** draft, 2026-12-13.

**Decisions this plan follows** (from `BACKLOG.md`):
- **Hosting:** everything self-hosted on one Hetzner Cloud VPS: Python FastAPI and PostgreSQL behind Caddy, run with Docker Compose. No Supabase.
- **Sign-in:** Google, implemented by our own backend.
- **Game loop:** stays in the browser.
- **Persistence:** all of it goes through `src/lib/storage.ts`.

## Goal

- Users sign in with Google before they can practise.
- Every session and **every answered problem** is stored in Postgres, along with its canonical key, its features, the typed answer, whether it was correct and the response time.
- Settings and history follow the user across devices.
- That data can answer "which problems and calculation types are hardest".

Out of scope: server-generated problem batches and adaptive selection. The schema leaves room for both (`selection_reason`, canonical keys).

## Architecture

```
Browser (GitHub Pages: volkov-da.github.io/simple-math)
  │  1. Google button (Google Identity Services) → Google ID token
  │  2. POST /auth/google {id token} → our access + refresh tokens
  │  3. API calls with  Authorization: Bearer <access token>
  ▼
Hetzner VPS (Ubuntu 24.04, Docker Compose)        api.<your-domain>
  ├─ caddy     :80/:443  HTTPS (automatic Let's Encrypt), reverse proxy
  ├─ api       FastAPI + uvicorn (internal network only)
  └─ db        PostgreSQL 17 (internal network only, data on a volume)
     + nightly pg_dump backups (systemd timer)
```

- **Frontend hosting:** the frontend stays on GitHub Pages. Only the API moves to the VPS.
- **Exposed ports:** only Caddy's ports 80 and 443 are open to the internet. Postgres has **no published port**; to reach it from your PC, use an SSH tunnel.
- **Firewall:** the **Hetzner Cloud Firewall** filters traffic before it reaches the server. Docker writes its own iptables rules and bypasses `ufw`, so `ufw` alone is not enough.

### Repository layout

```
simple-math/
  backend/
    app/
      main.py            app, CORS, routers
      config.py          settings from environment (pydantic-settings)
      db.py              async engine and session
      models.py          SQLAlchemy tables
      schemas.py         Pydantic request/response models
      security.py        JWT issue/verify, refresh tokens, Google ID-token check
      problems.py        problem key, features, answer check (mirror of src/lib/problems.ts)
      routers/ auth.py, me.py, sessions.py, stats.py
    migrations/          Alembic
    tests/
    Dockerfile
    pyproject.toml
  deploy/
    compose.yml          production stack (caddy, api, db)
    Caddyfile
    backup.sh            pg_dump + rotation
    .env.example         names of required secrets, no values
  compose.dev.yml        local Postgres (+ api) for development
  shared/problem-fixtures.json   cases both TS and Python tests check
  src/lib/api.ts, src/lib/api-types.ts (generated), src/lib/auth.ts
```

## Authentication design

1. **Google button.** The frontend loads Google Identity Services and shows the "Sign in with Google" button. Google returns an **ID token**, a JWT signed by Google that identifies the user.
2. **`POST /auth/google { credential }`.** The backend checks the token with `google.oauth2.id_token.verify_oauth2_token(token, request, GOOGLE_CLIENT_ID)`: the signature, the audience (our client id), the issuer and the expiry. It also requires `email_verified`.
3. **User lookup.** The backend finds or creates the user by Google's `sub`, a stable id. It does **not** use the email, because emails can change.
4. **Token pair.** The backend returns two tokens:
   - **Access token:** a JWT signed with our own HS256 secret, valid **15 minutes**, with `sub` set to our user UUID.
   - **Refresh token:** 32 random bytes, valid **60 days**. Only its SHA-256 hash is stored in `refresh_tokens`.
5. **Refresh.** `POST /auth/refresh` **rotates** the token: the old one is revoked and a new pair is returned. If a revoked token is ever used again, all of that user's refresh tokens are revoked, because the token has probably been stolen.
6. **Logout.** `POST /auth/logout` revokes the current refresh token.
7. **Token storage.** The frontend keeps both tokens in localStorage.
   - **Not cookies:** the frontend (`github.io`) and the API (your domain) are different sites, so cookies would be third-party and Safari blocks them.
   - **The risk** is that a cross-site scripting (XSS) bug could steal the tokens. It is reduced by short-lived access tokens and by loading no third-party scripts except Google's.

Rate limiting: add `slowapi` to the `/auth/*` endpoints, for example 10 requests per minute per IP.

## Data model

All ids are UUIDs unless noted. Every table with a `user_id` has `user_id REFERENCES users ON DELETE CASCADE`, so deleting a user deletes all their data.

**`users`**: `id`, `google_sub` (unique), `email`, `display_name`, `avatar_url`, `created_at`, `last_login_at`.

**`refresh_tokens`**: `id`, `user_id`, `token_hash` (unique), `expires_at`, `revoked_at`, `replaced_by`, `created_at`, `user_agent`.

**`user_settings`**: `user_id` (PK), `length_sec`, `ops` jsonb, `digits` jsonb, `updated_at`. The same shapes as `PracticeSettings`, validated with the same rules as `migrateDigits`.

**`sessions`**

| column | notes |
|---|---|
| `id` | **client-generated** UUID (already made in `endSession`): makes uploads idempotent |
| `user_id` | |
| `started_at`, `ended_at`, `end_reason` | |
| `length_sec`, `skills text[]`, `digits jsonb` | settings used |
| `attempted`, `correct`, `avg_time_ms`, `max_streak`, `final_streak`, `per_skill jsonb` | **recomputed by the server** from the attempts |
| `client_version`, `created_at` | |

**`attempts`**: one row per answered problem. This is the "data about tasks".

| column | notes |
|---|---|
| `id` bigint identity | |
| `session_id`, `user_id` | `unique (session_id, position)` |
| `position` | 0-based index in the session |
| `skill`, `operator`, `a`, `b` | the problem |
| `problem_key` | ordered, e.g. `mul:7x8`, `add:47+38`, `pct:15%of60` |
| `problem_key_merged` | commutative form for `+` and `×` (7×8 and 8×7 → `mul:7x8`) |
| `answer_text` | what the user typed (shows the kind of mistake) |
| `correct` | **recomputed by the server** |
| `response_ms` | time from showing the problem to submitting it, excluding pauses |
| `selection_reason` | `random` for now; `targeted` later |
| `digits_a`, `digits_b`, `carries`, `has_6789`, `crosses_ten`, `result_digits` | feature tags, computed by the server |
| `answered_at` | |

Indexes: `attempts (user_id, answered_at desc)`, `attempts (problem_key_merged)`, `attempts (skill, digits_a, digits_b)`, `sessions (user_id, started_at desc)`.

Volume: a session has at most about 150 attempts, about 150 bytes each. Millions of rows fit easily on the VPS disk.

## API

All endpoints except `/health` and `/auth/*` require `Authorization: Bearer <access token>`.

| method | path | purpose |
|---|---|---|
| GET | `/health` | liveness check (also checks the database connection) |
| POST | `/auth/google` | exchange a Google ID token for our token pair |
| POST | `/auth/refresh` | rotate the refresh token, get a new pair |
| POST | `/auth/logout` | revoke the refresh token |
| GET | `/me` | profile and settings |
| PUT | `/me/settings` | save settings |
| DELETE | `/me` | delete the account and all its data |
| POST | `/sessions` | upload one finished session **with its attempts**; idempotent on `id` |
| GET | `/sessions?before=&limit=` | history, newest first, paginated |
| GET | `/sessions/{id}` | one session summary |
| GET | `/stats` | the user's per-skill and per-feature aggregates |

**Validation in `POST /sessions`**
- Operands are valid for their skill: non-negative integers of at most 4 digits, divisible for `/`, an integer result for `%`.
- `correct` and all totals are recomputed by the server.
- At most 300 attempts, and `response_ms` is between 0 and the session length.

**CORS:** `https://volkov-da.github.io` and `http://localhost:5173`.

## Step-by-step plan

Each stage ends with a check that it works. **[you]** marks steps you do yourself (accounts, payments, secrets); everything else I can do. Stages 1–5 can go to `main` as they finish, because nothing in the live frontend calls the backend yet. **Stages 7 and 8 go to `main` together**, because accounts are required and every push to `main` deploys the frontend.

### Stage 0: Accounts and prerequisites [you]

1. **Buy a domain.** Any registrar works; Cloudflare and Porkbun sell at near cost (~€10/year). The API will live at `api.<domain>`.
2. **Install Docker Desktop on Windows.** It's needed for the local Postgres and for running the same containers as production.
3. **Create the Google OAuth client** in Google Cloud Console:
   1. Create a project.
   2. Set up the **OAuth consent screen**: user type *External*, scopes `openid`, `email` and `profile`, and your support email.
   3. **Credentials → Create OAuth client ID → Web application.**
   4. Under *Authorized JavaScript origins*, add `https://volkov-da.github.io` and `http://localhost:5173`. No redirect URI is needed for the button flow.
   5. Copy the **Client ID**. It is public, not a secret.
   6. Move the consent screen from *Testing* to *In production* before launch. Testing allows only listed test users. The basic scopes don't need Google's verification.
4. **Create a Hetzner Cloud account** and add your SSH public key (`ssh-keygen -t ed25519` if you don't have one).

**Check:** you have the domain, the Google Client ID, a Hetzner project with your SSH key, and `docker run hello-world` works.

### Stage 1: Client-side attempt log (PR 1, no backend)

1. In `src/lib/problems.ts`, add `problemKey(item)` and `problemKeyMerged(item)` with tests.
2. Add `shared/problem-fixtures.json` (operator, a, b → key, merged key, answer), which the Python tests will reuse later.
3. In `src/lib/types.ts`, add an `Attempt` type and an optional `attempts?: Attempt[]` on `SessionSummary`.
4. In `Practice.tsx`, record each submit into a ref next to `statsRef`: position, skill, operator, operands, answer text, pause-adjusted response time, timestamp. `endSession()` saves the attempts with the session.

**Check:** `npm test`, `npm run lint` and `npm run build` pass. A finished session in localStorage contains its attempts.

### Stage 2: Backend skeleton, running locally (PR 2)

1. **Project:** `backend/pyproject.toml` with FastAPI, uvicorn, pydantic-settings, SQLAlchemy 2 (async), asyncpg, Alembic, PyJWT, google-auth and slowapi; dev tools pytest, httpx and ruff. Python 3.13 in Docker; the local 3.14 venv also works.
2. **App setup:** `config.py`, `db.py`, and `main.py` with CORS and `/health`.
3. **Database:** `models.py` with all tables above, and Alembic set up with the first migration creating them.
4. **Image and local stack:** a `Dockerfile` (multi-stage `python:3.13-slim`, non-root user, uvicorn on port 8000), and `compose.dev.yml` with Postgres and the API for local runs.
5. **Tests:** pytest against a real Postgres test database. Fixtures create the schema with Alembic and roll back after each test.
6. **CI:** `.github/workflows/backend.yml`, triggered on `backend/**`: ruff, then pytest with a `postgres:17` service container.

**Check:** `docker compose -f compose.dev.yml up` runs, `curl localhost:8000/health` returns ok, and CI is green.

### Stage 3: Auth backend (PR 3)

1. In `security.py`: verify Google ID tokens, issue and check access JWTs, generate, hash and rotate refresh tokens, and revoke them all when a revoked token is reused.
2. Add `/auth/google`, `/auth/refresh`, `/auth/logout` and `/me`, plus a `current_user` dependency.
3. Rate-limit `/auth/*`.
4. Write tests with Google verification mocked: first login creates the user, a second login reuses it, refresh rotates, reusing an old refresh token revokes everything, expired and tampered access tokens get 401.

**Check:** the tests pass. Then test by hand: get a real ID token from a scratch HTML page on `localhost:5173`, exchange it with `curl`, and call `/me`.

### Stage 4: Server setup [you + me]

I'll write a step-by-step runbook (`deploy/README.md`) and the config files. You run the commands that need your accounts.

1. **[you] Create the server.**
   - **Plan:** the smallest shared-vCPU x86 plan (2 vCPU, 4 GB RAM, about €4–6/month).
   - **Location** in the EU, image Ubuntu 24.04, your SSH key.
   - **Enable Hetzner Backups** (+20% of the server price): daily snapshots kept for 7 days.
2. **[you] Firewall.** Create a Hetzner Cloud Firewall that allows incoming TCP 22, 80 and 443 only, and attach it to the server.
3. **[you] DNS.** Add an `A` record from `api.<domain>` to the server's IPv4 address, and an `AAAA` record to its IPv6 address.
4. **Harden the server** (from the runbook):
   - **Admin user:** create a `deploy` user with sudo and your SSH key.
   - **SSH:** disable root login and password login (`/etc/ssh/sshd_config.d/hardening.conf`).
   - **Updates:** `unattended-upgrades` for security patches.
   - **Clock:** timezone UTC.
5. **Install Docker** Engine and the Compose plugin from Docker's apt repository.
6. **Put the stack on the server.** Copy `deploy/compose.yml`, `Caddyfile` and `backup.sh` to `/opt/simple-math/`, and create `/opt/simple-math/.env` (permissions `600`, never in git) with these values:
   - `POSTGRES_PASSWORD`
   - `DATABASE_URL`
   - `JWT_SECRET` (random, 64 bytes)
   - `GOOGLE_CLIENT_ID`
   - `CORS_ORIGINS`
7. **Set limits:** Docker log rotation (`max-size: 10m`, `max-file: 3`) and `restart: unless-stopped` on all services.
8. **Start it:** `docker compose up -d`. Caddy gets the HTTPS certificate on its own.

**Check:** `https://api.<domain>/health` returns ok with a valid certificate. `nmap` from outside shows only 22, 80 and 443 open. `ssh root@…` is refused.

### Stage 5: Deploy pipeline (PR 4)

1. **Build the image.** Extend `backend.yml`: on push to `main` with tests green, build the image and push it to **GHCR** (`ghcr.io/volkov-da/simple-math-api:<sha>` and `:latest`). Make the package public: the image contains code only, no secrets.
2. **Deploy job:** connect to the server over SSH and run:
   1. `docker compose pull api`
   2. `docker compose run --rm api alembic upgrade head`
   3. `docker compose up -d api`
   4. `curl -f https://api.<domain>/health`
3. **[you] GitHub secrets:** add `DEPLOY_HOST`, `DEPLOY_USER` and `DEPLOY_SSH_KEY`. Use a separate SSH key that can only log in as `deploy`.
4. **Rollback:** the runbook says how to deploy the previous `<sha>` tag. Migrations stay backward-compatible for one release: add columns first, remove them in a later release.

**Check:** merging a trivial backend change deploys it automatically, and `/health` reports the new version (`GIT_SHA` is added to the response).

### Stage 6: Backups and monitoring

1. **Nightly backup.** `deploy/backup.sh` runs `pg_dump -Fc` into `/opt/simple-math/backups/`, keeps 14 daily dumps, and runs nightly from a systemd timer.
2. **Off-server copy** (recommended): a **Hetzner Storage Box** (~€3–4/month), with dumps copied over `rsync`/SSH after each backup.
3. **Restore drill:** restore the latest dump into a scratch database (`pg_restore`) and count rows. Do it once now; the runbook says to repeat it after schema changes.
4. **Uptime alert:** a free UptimeRobot or Better Stack check on `/health` that emails you when it's down.

**Check:** a dump exists after the timer fires, its copy is on the Storage Box, and the restore drill worked.

### Stage 7: Frontend auth (PR 5, merge together with stage 8)

1. **Config:** `VITE_API_URL` and `VITE_GOOGLE_CLIENT_ID` in `.env.local`, and as repository variables used by `deploy.yml`.
2. **`src/lib/auth.ts`:**
   - Load the Google Identity Services script.
   - Call `/auth/google` and store the tokens.
   - Refresh shortly before expiry, and also after a 401 response, with a single shared refresh in flight.
   - Sign out.
3. **`AuthContext`:** provides `user`, `status`, `signIn` and `signOut`.
4. **Pages:** a `/login` route with the Google button, a `RequireAuth` wrapper around all other routes, and sign-out on Settings.
5. **API client:** `src/lib/api.ts` adds the token. Types are generated into `src/lib/api-types.ts` with `openapi-typescript` from the backend's `/openapi.json`; CI checks the generated file is current.

**Check:** you can sign in on localhost against the local and the deployed backend, a page reload keeps you signed in, and sign-out works.

### Stage 8: Session and settings sync (PR 6, together with PR 5)

1. **Backend:** `POST /sessions` with validation, server-side features and recalculation, plus `GET /sessions`, `GET /sessions/{id}`, `PUT /me/settings` and `DELETE /me`, each with tests. The Python `problems.py` is tested against `shared/problem-fixtures.json`.
2. **`storage.ts` becomes the sync layer:**
   - **Async API.** The functions return Promises.
   - **Per-user cache.** localStorage keys like `u:<userId>:settings` and `u:<userId>:sessions`.
   - **Outbox.** `saveSession()` writes to the cache and the outbox at once, so the summary opens immediately, then uploads.
   - **Flush** the outbox on app start, after sign-in, and on the browser's `online` event.
   - **Legacy keys** are removed once (no migration, per the decision).
3. **Pages:**
   - **Practice:** reads settings from the cache synchronously, so it starts instantly.
   - **Start, Statistics, Summary:** show cached data at once, then refresh from the server.
4. **Update the docs:** `CLAUDE.md` (backend commands and architecture) and the decisions in `BACKLOG.md`.

**Check:**
- **Cross-device:** a session played in Chrome appears in Firefox signed in as the same user.
- **Offline:** a session played with the network off uploads when it comes back.
- **No duplicates:** sending the same upload twice creates no second row.
- **Release:** then merge PRs 5 and 6 to `main`, which puts sign-in live.

### Stage 9: Privacy page and launch checks

1. **Privacy page:** a `/privacy` page stating what is stored (Google name and email, practice data), why, and how to delete the account. Link it from Login and Settings, and on Google's consent screen.
2. **Google:** move the OAuth consent screen to *In production*.
3. **Test on real devices:** a phone browser and Safari.

### Stage 10: Analytics (PR 7)

1. **SQL views:**
   - `problem_stats`: per merged key, attempts, accuracy, median and p90 response time.
   - `feature_stats`: per skill, digits, carries and has_6789, the same metrics.
2. **`GET /stats`** returns the user's own weakest problems and features.
3. **Statistics page:** a "hardest problems" panel.

### Later

Server-generated batches and targeted problem selection (see `BACKLOG.md`). Phase 3 engagement features (streaks, goals, achievements) can then be computed on the server from session timestamps.

## Monthly cost (approximate, check current prices)

| item | cost |
|---|---|
| Hetzner VPS (2 vCPU / 4 GB) | ~€4–6 |
| Hetzner Backups (+20%) | ~€1 |
| Storage Box (optional, off-server dumps) | ~€3–4 |
| Domain | ~€1 (≈€10/year) |
| **Total** | **~€6–12** |

## Open questions

1. **Domain:** which domain? Everything from stage 4 onwards needs it.
2. **Server location:** Falkenstein, Nuremberg or Helsinki. Pick the one closest to most of your users.
3. **Off-server backups:** add the Storage Box now, or rely on Hetzner Backups at first?
