# LedgerSync — Environment Variables Reference

This document describes every environment variable used by LedgerSync, what it does, and how to obtain it. Secrets are stored in `.env` files and must **never** be committed to source control or hardcoded in application code.

- **Backend file:** `/app/backend/.env`
- **Frontend file:** `/app/frontend/.env`

> ⚠️ Rules
> - Always edit `.env` files directly (never paste secrets into code).
> - Keep the pre-provisioned platform keys (`MONGO_URL`, `DB_NAME`, `REACT_APP_BACKEND_URL`) exactly as-is.
> - After changing any `.env` value, restart the affected service: `sudo supervisorctl restart backend` (or `frontend`).
> - Frontend variables **must** be prefixed with `REACT_APP_` to be exposed to the React build, and they are **public** (visible in the browser bundle) — never put secrets there.

---

## Backend — `/app/backend/.env`

### Core infrastructure (platform-managed — do not change)

| Variable | Example / Current | What it's used for | How to obtain |
|---|---|---|---|
| `MONGO_URL` | `mongodb://localhost:27017` | Connection string for the MongoDB instance that stores all app data (founders, customers, products, subscriptions, invoices, ERP sync logs, OAuth tokens, sessions). | Pre-provisioned by the Emergent platform. Keep as-is. For external Mongo (e.g. Atlas), use the SRV string from your Mongo provider. |
| `DB_NAME` | `test_database` | Name of the Mongo database the app reads/writes. The app reads this from the env and never hardcodes it. | Pre-provisioned. Keep as-is. |
| `CORS_ORIGINS` | `*` | Reserved/legacy CORS origin list. Actual CORS allow-list in code is driven by `FRONTEND_URL` + localhost. | Set by platform. Leave as-is unless you add extra trusted origins. |

### Authentication & security

| Variable | Example / Current | What it's used for | How to obtain |
|---|---|---|---|
| `JWT_SECRET` | 64-char hex string | Secret key used to sign & verify JWT access/refresh tokens for founder login (HS256). Changing it invalidates all existing sessions. | Generate your own: `python -c "import secrets; print(secrets.token_hex(32))"`. Keep it private. |
| `ADMIN_EMAIL` | `nexai.coach@gmail.com` | Email of the seeded owner/founder account created on first startup (pre-loaded with demo data). | Your own email. Set before first boot (or reseed). |
| `ADMIN_PASSWORD` | `LedgerSync2026!` | Password for the seeded admin/founder account. Used to log in at `/login`. | Choose your own strong password. Change after first login in production. |
| `TOKEN_ENCRYPTION_KEY` | Fernet key (base64) | Symmetric key (Fernet / AES) that **encrypts ERP OAuth access & refresh tokens** before they are stored in Mongo. Required for QuickBooks/Xero live connections. | Generate: `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`. Keep secret; rotating it invalidates stored ERP connections. |

### URLs & routing

| Variable | Example / Current | What it's used for | How to obtain |
|---|---|---|---|
| `FRONTEND_URL` | `https://checkout-engine-5.preview.emergentagent.com` | The app's public origin. Used for (a) the CORS allow-list, (b) building password-reset email links, (c) the post-OAuth redirect back into the dashboard. | Your deployed frontend/app URL. In the Emergent preview this is pre-set; update it when you deploy to a custom domain. |
| `APP_BASE_URL` | `https://checkout-engine-5.preview.emergentagent.com` | Base URL used to construct the default ERP OAuth redirect URIs (`/api/accounting/{provider}/callback`). | Same as your app's public URL. Keep in sync with `FRONTEND_URL`. |

### Email (password reset) — Emergent-managed

| Variable | Example / Current | What it's used for | How to obtain |
|---|---|---|---|
| `EMERGENT_EMAIL_KEY` | `ek_...` | API key for Emergent's managed email (Resend) service, used to send password-reset emails. If absent/invalid, reset links are logged instead of emailed. | Provided by the Emergent platform (managed Resend integration). No external signup needed. |
| `EMAIL_FROM_NAME` | `LedgerSync` | Display name shown as the sender ("From") on outgoing emails. | Choose any brand/sender name. |

### Web3 / Base blockchain

| Variable | Example / Current | What it's used for | How to obtain |
|---|---|---|---|
| `BASE_RPC_URL` | `https://mainnet.base.org` | JSON-RPC endpoint the backend uses to read the Base chain: verify payment transactions (`eth_getTransactionReceipt`) and poll for USDC transfers (`eth_getLogs`) in the onchain listener. | Public Base RPC works out of the box (no key). For higher rate limits/reliability, get a dedicated endpoint from Alchemy, Infura, QuickNode, or Coinbase CDP and paste the URL here. |
| `BASE_CHAIN_ID` | `8453` | Base Mainnet chain ID. Surfaced to the checkout page so the wallet switches to the correct network. (Base Sepolia testnet would be `84532`.) | Fixed network constant: `8453` = Base Mainnet. |
| `USDC_CONTRACT` | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` | The USDC ERC-20 token contract address on Base. Used to match Transfer events and to build the checkout payment transaction (6 decimals). | Official Circle USDC on Base (fixed). Only change if targeting a testnet USDC address. |

### Background jobs (cron)

| Variable | Example / Current | What it's used for | How to obtain |
|---|---|---|---|
| `WEBHOOK_CRON_SECRET` | 64-char hex string | Shared secret the platform cron must send as `Authorization: Bearer <secret>` to call `POST /api/cron/bill-subscriptions`. Protects the auto-invoicing endpoint from public access. | Generate: `python -c "import secrets; print(secrets.token_hex(32))"`. Must match the value the cron uses (configured in `/app/.emergent/crons.yml`). |

### ERP integration — QuickBooks Online (OAuth2)

> These are **empty by default** → the app runs ERP sync in **MOCK mode**. Fill them in to enable live QuickBooks reconciliation.

| Variable | Example / Current | What it's used for | How to obtain |
|---|---|---|---|
| `QBO_CLIENT_ID` | `""` (empty) | OAuth2 client ID of your Intuit (QuickBooks) developer app. Identifies LedgerSync to QuickBooks. | Create an app at **https://developer.intuit.com** → your app → **Keys & credentials**. Copy the Client ID (use the Development/Sandbox keys for testing). |
| `QBO_CLIENT_SECRET` | `""` (empty) | OAuth2 client secret paired with the client ID; used to exchange auth codes for tokens and to refresh them. Keep secret. | Same Intuit app → **Keys & credentials** → Client Secret. |
| `QBO_ENV` | `sandbox` | Selects the QuickBooks API host: `sandbox` → `sandbox-quickbooks.api.intuit.com`, anything else → production. | Set `sandbox` while testing; switch to `production` when going live (and use production keys). |
| `QBO_REDIRECT_URI` | `.../api/accounting/qbo/callback` | The exact OAuth redirect/callback URL QuickBooks sends the user back to after authorization. Must match **byte-for-byte** what you register in the Intuit app. | Keep the default (derived from `APP_BASE_URL`). Register this identical URL in your Intuit app → **Redirect URIs**. |

### ERP integration — Xero (OAuth2)

> Empty by default → **MOCK mode**. Fill in to enable live Xero reconciliation.

| Variable | Example / Current | What it's used for | How to obtain |
|---|---|---|---|
| `XERO_CLIENT_ID` | `""` (empty) | OAuth2 client ID of your Xero developer app. | Create an app at **https://developer.xero.com** → **My Apps** → New app (Web app) → copy the Client ID. |
| `XERO_CLIENT_SECRET` | `""` (empty) | OAuth2 client secret for the Xero app; used for token exchange/refresh. Keep secret. | Same Xero app → **Configuration** → Generate a Client Secret. |
| `XERO_REDIRECT_URI` | `.../api/accounting/xero/callback` | Exact OAuth callback URL Xero redirects to after consent. Must match the one registered in the Xero app. | Keep the default and add this identical URL under the Xero app's **Redirect URIs**. |

---

## Frontend — `/app/frontend/.env`

> All frontend vars are **public** (compiled into the browser bundle). Never store secrets here.

| Variable | Example / Current | What it's used for | How to obtain |
|---|---|---|---|
| `REACT_APP_BACKEND_URL` | `https://checkout-engine-5.preview.emergentagent.com` | Base URL the React app calls for every API request (all backend routes are under `/api`). The app always uses this — no hardcoded hosts. | Pre-provisioned by the platform (your app's public URL). Keep as-is in preview; update on custom-domain deploys. Must remain the `REACT_APP_`-prefixed form. |
| `WDS_SOCKET_PORT` | `443` | Port the Webpack Dev Server uses for its hot-reload websocket. Set to `443` so live-reload works behind the HTTPS ingress/proxy. | Platform default. Leave as-is. |
| `ENABLE_HEALTH_CHECK` | `false` | Toggles an optional dev health-check probe in the frontend tooling. | Platform default. Leave as-is. |

---

## Quick setup checklists

### Enable live QuickBooks sync
1. Create a Sandbox app at https://developer.intuit.com.
2. Register redirect URI: `https://<your-app>/api/accounting/qbo/callback`.
3. Put the Client ID/Secret into `QBO_CLIENT_ID` / `QBO_CLIENT_SECRET`, set `QBO_ENV=sandbox`.
4. `sudo supervisorctl restart backend` → go to Dashboard → ERP Sync → **Connect QuickBooks**.

### Enable live Xero sync
1. Create a Web app at https://developer.xero.com.
2. Register redirect URI: `https://<your-app>/api/accounting/xero/callback`.
3. Put the Client ID/Secret into `XERO_CLIENT_ID` / `XERO_CLIENT_SECRET`.
4. `sudo supervisorctl restart backend` → Dashboard → ERP Sync → **Connect Xero**.

### Secrets you should regenerate for production
- `JWT_SECRET` — `python -c "import secrets; print(secrets.token_hex(32))"`
- `WEBHOOK_CRON_SECRET` — same command (and update `/app/.emergent/crons.yml`)
- `TOKEN_ENCRYPTION_KEY` — `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`
- `ADMIN_PASSWORD` — set a strong, unique password
