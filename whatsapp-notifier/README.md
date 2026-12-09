# WhatsApp Notifier (Surf Tracker)

Sends surf session notifications to a WhatsApp group using a **DB outbox + short-lived sender** model.

## How it works

1. When a surf session is created, the main API writes a row to `whatsapp_notification_outbox` in Postgres.
2. A GitHub Actions workflow runs every 10 minutes.
3. Each run starts the existing Fly machine (the one that already has the WhatsApp volume):
   - reads pending outbox rows
   - starts Chromium/WhatsApp only if there is work to send
   - sends messages
   - exits and stays stopped until the next run

This avoids keeping Chromium running 24/7.

## Deploy to Fly.io

### 1. Install Fly CLI and login

```bash
curl -L https://fly.io/install.sh | sh
fly auth login
```

### 2. Create persistent volume (WhatsApp session)

```bash
cd whatsapp-notifier
fly volumes create whatsapp_data --size 1 --region iad
```

### 3. Set secrets on Fly

The outbox processor needs the **real** Postgres connection string from Vercel/Neon
(not a placeholder). It must look like `postgres://...` or `postgresql://...`.

Copy it from Vercel → Project → Settings → Environment Variables (`POSTGRES_URL`
or `DATABASE_URL`), then:

```bash
fly secrets set POSTGRES_URL='postgres://USER:PASSWORD@HOST/DB?sslmode=require' -a surf-tracker-whatsapp-notifier
```

### 4. Deploy the image

```bash
fly deploy
```

### 5. Keep a single machine with the volume attached

Do **not** destroy the machine that owns `whatsapp_data`. A Fly volume can only attach to one machine, so scheduled runs start that same machine.

After deploy, stop it if it is still running the old always-on process:

```bash
fly machines list -a surf-tracker-whatsapp-notifier
fly machine stop <machine-id> -a surf-tracker-whatsapp-notifier
```

### 6. First-time / re-link WhatsApp

**From a phone (recommended if you are on mobile):**

1. Merge the PR that adds link mode (if it is not on `main` yet), then refresh Actions
2. GitHub → Actions → **Process WhatsApp Outbox** → Run workflow
3. Set **mode** to `link` and enter your WhatsApp number as international digits (e.g. `61412345678`)
4. Open the running job → **Summary** (or the live log) and copy the `XXXX-XXXX` pairing code
5. On the same phone: WhatsApp → Linked devices → Link a device → **Link with phone number instead** → enter the code
6. After it finishes, run **Process WhatsApp Outbox** again with mode `process` (or wait up to ~10 minutes)

**From a computer (QR in Fly logs):**

```bash
fly secrets set WHATSAPP_LINK_UNTIL='2026-12-09T19:00:00+11:00' -a surf-tracker-whatsapp-notifier
fly machine start <machine-id> -a surf-tracker-whatsapp-notifier
fly logs -a surf-tracker-whatsapp-notifier
```

Scan the QR code from WhatsApp → Linked devices. Clear the window when done:

```bash
fly secrets unset WHATSAPP_LINK_UNTIL -a surf-tracker-whatsapp-notifier
```

## Configure main Surf Tracker API (Vercel)

WhatsApp notifications are enabled by default. To disable them:

- `WHATSAPP_NOTIFICATIONS_ENABLED=false`

No `WHATSAPP_NOTIFIER_URL` is needed anymore.

Redeploy Vercel after changing env vars so the API creates outbox rows.

## GitHub Actions scheduler

Workflow: `.github/workflows/process-whatsapp-outbox.yml`

Required repo secret:

- `FLY_API_TOKEN` — Fly deploy token for `surf-tracker-whatsapp-notifier`

After pushing this workflow, you can also run it manually from GitHub → Actions → Process WhatsApp Outbox → Run workflow.

## Manual test

1. Log a surf session in the app.
2. Confirm a row exists in `whatsapp_notification_outbox` with `status = 'pending'`.
3. Run the GitHub Action manually or wait up to 10 minutes.
4. Confirm the row becomes `status = 'sent'`.

## Environment variables

| Variable | Description |
|----------|-------------|
| `POSTGRES_URL` | Postgres connection string (required on Fly) |
| `WHATSAPP_GROUP_ID` | Target WhatsApp group ID |
| `WHATSAPP_GROUP_NAME` | Group name (legacy fallback) |
| `WHATSAPP_GROUP_INVITE_CODE` | Invite code (legacy fallback) |
| `WHATSAPP_AUTH_PATH` | Auth data path (default `/data/.wwebjs_auth`) |
| `PUPPETEER_EXECUTABLE_PATH` | Chromium path (set in Dockerfile) |
| `WHATSAPP_INIT_TIMEOUT_MS` | Init timeout before ready (default `600000` = 10 min) |
| `WHATSAPP_QR_WAIT_MS` | Extra wait after a QR is shown for phone scan (default `600000`) |
| `WHATSAPP_MAX_ATTEMPTS` | Max send attempts per outbox row (default `5`) |
| `WHATSAPP_BATCH_SIZE` | Max rows processed per run (default `50`) |

## Troubleshooting

- **GitHub Action failing every cycle / no WhatsApp posts**
  - Open the failed Action run and check the **Recent Fly logs** section
  - If logs say `WhatsApp is not linked (session missing or logged out)`, the
    WhatsApp Web session on the Fly volume was logged out. Relink:
    1. Set a short linking window on the machine, e.g.
       `fly secrets set WHATSAPP_LINK_UNTIL='2026-12-09T12:00:00+11:00' -a surf-tracker-whatsapp-notifier`
       (use a timestamp ~30–60 minutes ahead in Sydney time)
    2. Start the machine and watch logs:
       `fly machine start <machine-id> -a surf-tracker-whatsapp-notifier`
       `fly logs -a surf-tracker-whatsapp-notifier`
    3. Scan the QR (or enter the pairing code if `WHATSAPP_PAIRING_PHONE` is set)
    4. Confirm Linked devices still shows the notifier after it stops
  - If you see `Connection string: your-neon-connection-string`, the Fly secret
    was set to the README placeholder. Replace it with the real Neon URL.
  - Check outbox rows in Postgres (`status`, `attempts`, `last_error`)
  - Confirm GitHub Action runs are succeeding *and* the machine exit code is `0`
- **QR code appears again**
  - Re-link device from WhatsApp mobile app (see steps above)
  - Confirm `/data` volume is mounted
- **`No unattached volumes in region 'iad'`**
  - The old workflow tried to create a *new* machine. The volume is already attached to the existing one.
  - Use the updated workflow, which starts that existing machine instead.
