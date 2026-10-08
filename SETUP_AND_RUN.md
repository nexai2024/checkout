# LedgerSync — Setup & Run Guide (platform-independent)

This guide explains how to configure and run the **FastAPI backend** and the **React frontend** on any machine or server, without depending on the Emergent platform. For the meaning of every environment variable, see `ENVIRONMENT_VARIABLES.md`.

---

## 1. Architecture at a glance

```
frontend/   React 19 app (Create React App + CRACO), talks to the backend over HTTP
backend/    FastAPI app (server.py), all routes prefixed with /api
MongoDB     Database (local, Docker, or Atlas)
```

- Frontend calls the backend using `REACT_APP_BACKEND_URL` + `/api/...`.
- Backend listens on `0.0.0.0:8001` by convention; frontend dev server on `3000`.
- Auth uses httpOnly cookies (`access_token`, `refresh_token`) that are `Secure`; see the HTTPS note in §6.

---

## 2. Prerequisites

Install these first:

| Tool | Version | Notes |
|---|---|---|
| Python | 3.11+ | For the FastAPI backend |
| Node.js | 18 or 20 LTS | For the React frontend |
| Yarn | 1.22.x (classic) | **Use Yarn, not npm** (`npm i -g yarn`) |
| MongoDB | 5.0+ | Local service, Docker, or MongoDB Atlas |

Quick MongoDB via Docker (optional):
```bash
docker run -d --name ledgersync-mongo -p 27017:27017 -v ledgersync_data:/data/db mongo:7
```

---

## 3. Backend — configure & run

```bash
cd backend

# 3.1 Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# 3.2 Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

### 3.3 Create `backend/.env`
Minimum required to boot locally:
```ini
MONGO_URL="mongodb://localhost:27017"
DB_NAME="ledgersync"
CORS_ORIGINS="*"

# Auth / security (generate your own!)
JWT_SECRET="<python -c 'import secrets;print(secrets.token_hex(32))'>"
ADMIN_EMAIL="you@example.com"
ADMIN_PASSWORD="change-me-strong"
TOKEN_ENCRYPTION_KEY="<python -c 'from cryptography.fernet import Fernet;print(Fernet.generate_key().decode())'>"

# URLs (local dev)
FRONTEND_URL="http://localhost:3000"
APP_BASE_URL="http://localhost:8001"

# Email (optional — leave EMERGENT_EMAIL_KEY empty to just log reset links)
EMERGENT_EMAIL_KEY=""
EMAIL_FROM_NAME="LedgerSync"

# Web3 / Base
BASE_RPC_URL="https://mainnet.base.org"
BASE_CHAIN_ID="8453"
USDC_CONTRACT="0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"

# Background cron auth (generate your own)
WEBHOOK_CRON_SECRET="<python -c 'import secrets;print(secrets.token_hex(32))'>"

# ERP OAuth (leave blank to run in MOCK mode)
QBO_CLIENT_ID=""
QBO_CLIENT_SECRET=""
QBO_ENV="sandbox"
QBO_REDIRECT_URI="http://localhost:8001/api/accounting/qbo/callback"
XERO_CLIENT_ID=""
XERO_CLIENT_SECRET=""
XERO_REDIRECT_URI="http://localhost:8001/api/accounting/xero/callback"
```

Generate the secrets:
```bash
python -c "import secrets; print('JWT_SECRET', secrets.token_hex(32))"
python -c "import secrets; print('WEBHOOK_CRON_SECRET', secrets.token_hex(32))"
python -c "from cryptography.fernet import Fernet; print('TOKEN_ENCRYPTION_KEY', Fernet.generate_key().decode())"
```

### 3.4 Run the backend (development, auto-reload)
```bash
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```
On first start the app seeds the admin/founder account (from `ADMIN_EMAIL`/`ADMIN_PASSWORD`) with demo data and starts the Base onchain-listener task.

Smoke test:
```bash
curl -X POST http://localhost:8001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"you@example.com","password":"change-me-strong"}'
```

### 3.5 Run the backend (production)
```bash
uvicorn server:app --host 0.0.0.0 --port 8001 --workers 4
```
> Run it behind a reverse proxy (nginx/Caddy) terminating HTTPS. Because the listener task holds in-memory state, if you scale to multiple workers/replicas the listener will run per-worker — fine for reads, but run just **one** instance of the auto-invoicing cron (§5).

---

## 4. Frontend — configure & run

```bash
cd frontend
```

### 4.1 (Recommended for non-Emergent installs) remove Emergent-only dev tooling
The `devDependencies` include two optional Emergent packages (`@emergentbase/overlay`, `@emergentbase/visual-edits`) served from Emergent asset URLs. The app runs fine without them (the build "fails open"). For a clean install off-platform, either:

- Delete those two lines from `frontend/package.json` `devDependencies`, **or**
- Keep them but disable at runtime with `DISABLE_EMERGENT_OVERLAY=true` in `frontend/.env`.

### 4.2 Create `frontend/.env`
```ini
REACT_APP_BACKEND_URL=http://localhost:8001
WDS_SOCKET_PORT=3000
ENABLE_HEALTH_CHECK=false
# DISABLE_EMERGENT_OVERLAY=true   # if keeping the emergent devDeps
```
> `REACT_APP_BACKEND_URL` must point at the backend's public base URL **without** a trailing `/api` (the app appends `/api`). In local dev that is `http://localhost:8001`.

### 4.3 Install & run (development)
```bash
yarn install
yarn start           # serves on http://localhost:3000 with hot reload
```

### 4.4 Build & serve (production)
```bash
yarn build           # outputs static files to frontend/build
npx serve -s build -l 3000      # or serve build/ via nginx/Caddy/S3+CDN
```
Set `REACT_APP_BACKEND_URL` to your API's public URL **before** `yarn build` (CRA inlines env vars at build time).

---

## 5. Auto-invoicing cron (without the Emergent scheduler)

The recurring billing job is just an authenticated HTTP call. Schedule it with system `cron` (or any scheduler) to run hourly. It is safe to run repeatedly — only subscriptions whose `nextBillingDate` has passed are billed, and the advance is atomic.

Example crontab entry (runs at the top of every hour):
```cron
0 * * * * curl -s -X POST https://api.yourdomain.com/api/cron/bill-subscriptions \
  -H "Authorization: Bearer YOUR_WEBHOOK_CRON_SECRET" \
  -H "X-Webhook-Id: cron-$(date +\%Y\%m\%d\%H)" >/dev/null 2>&1
```
- `Authorization` must match `WEBHOOK_CRON_SECRET`.
- `X-Webhook-Id` gives idempotency: the same id is processed once (duplicate calls return `{"status":"duplicate"}`).
- The endpoint returns `202/200 {"status":"accepted"}` immediately and does the work in the background.

---

## 6. HTTPS & auth cookies (important)

Auth cookies are set with `Secure` + `SameSite=None`. Consequences:

- **Local dev:** Chrome treats `http://localhost` as a secure context, so cookies work over `http://localhost:3000` → `http://localhost:8001`. The backend CORS allow-list already includes `http://localhost:3000` and `FRONTEND_URL`, with credentials enabled.
- **Production:** you **must** serve both frontend and API over **HTTPS**, or browsers will silently drop the cookies (login will appear to fail). Terminate TLS at your reverse proxy.
- Keep `FRONTEND_URL` (backend) and `REACT_APP_BACKEND_URL` (frontend) pointing at the real public origins so CORS + cookies line up.

---

## 7. Enabling live ERP (QuickBooks / Xero)

ERP sync runs in **MOCK mode** until you provide OAuth credentials. To go live:

1. **QuickBooks:** create a sandbox app at https://developer.intuit.com → copy Client ID/Secret into `QBO_CLIENT_ID`/`QBO_CLIENT_SECRET`; set `QBO_ENV=sandbox`.
2. **Xero:** create a web app at https://developer.xero.com → copy Client ID/Secret into `XERO_CLIENT_ID`/`XERO_CLIENT_SECRET`.
3. Register the **exact** redirect URIs (must match `QBO_REDIRECT_URI` / `XERO_REDIRECT_URI` byte-for-byte):
   - `https://<your-app>/api/accounting/qbo/callback`
   - `https://<your-app>/api/accounting/xero/callback`
4. Restart the backend, then in the app: **Dashboard → ERP Sync → Connect**.

See `ENVIRONMENT_VARIABLES.md` for details.

---

## 8. Running tests (backend)

```bash
cd backend
pytest tests/ -v -o addopts=''
```

---

## 9. Common issues

| Symptom | Likely cause / fix |
|---|---|
| Login "works" then bounces back / `/auth/me` 401 | Cookies dropped — serve over HTTPS in prod, or check `REACT_APP_BACKEND_URL`/`FRONTEND_URL` origins match. |
| CORS error in browser console | Add your frontend origin to the backend allow-list (`FRONTEND_URL`) and restart backend. |
| `yarn install` fails fetching `@emergentbase/*` | Remove those two devDependencies (see §4.1) or ensure network access to the asset URLs. |
| Backend won't start: Mongo connection error | Ensure MongoDB is running and `MONGO_URL` is correct. |
| Reset-password email not sent | `EMERGENT_EMAIL_KEY` empty/invalid → link is written to the backend log instead (fine for dev). |
| Onchain listener errors / rate limited | Public Base RPC is rate-limited; set `BASE_RPC_URL` to a dedicated Alchemy/Infura/QuickNode endpoint. |
| ERP "Connect" button disabled ("Awaiting credentials") | `QBO_*`/`XERO_*` keys not set — see §7. |

---

## 10. Quick start (copy/paste)

```bash
# --- backend ---
cd backend && python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# create backend/.env per §3.3
uvicorn server:app --host 0.0.0.0 --port 8001 --reload &

# --- frontend ---
cd ../frontend
# create frontend/.env per §4.2 (REACT_APP_BACKEND_URL=http://localhost:8001)
yarn install && yarn start
# open http://localhost:3000  — log in with ADMIN_EMAIL / ADMIN_PASSWORD
```
