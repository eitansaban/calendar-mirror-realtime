# Calendar Mirror (Real-time)

Keep a second calendar honest about when you're busy — **the instant your
schedule changes, without leaking what you're doing.**

If you live in two calendars (say a personal Google account and a work one),
people scheduling on the work calendar can't see your personal commitments, so
they book right over them. This service subscribes to **Google Calendar push
notifications**: the moment your source calendar changes, Google POSTs to a
webhook and a private **"busy" block** is created, updated, or removed on the
target calendar within seconds — even while your laptop is asleep. The target
only ever sees a generic title like `Personal — Busy`; never the real event,
its attendees, or its details.

```
  Google Calendar ──push──▶  https://your-subdomain/api/calendar-webhook
                                    │ incremental sync (syncToken in Supabase)
                                    ▼
                           create / update / delete the busy-block
                                    │  (invites the target address)
   daily cron ─▶ /api/cron/renew-watch   (re-registers the ~weekly channel)
```

It **self-heals** (move or delete the source event and the block follows) and
**de-dupes** (never stacks blocks). Deploys as a small **Next.js app on Vercel**;
state (the incremental `syncToken` + active watch channel) lives in one
**Supabase** table.

> Want the dead-simple version with no server or database? See the polling
> sibling: **https://github.com/eitansaban/calendar-mirror**

---

## Setup

### 1. Mint a calendar-only token
```bash
pip install google-auth-oauthlib
python scripts/mint-calendar-token.py /path/to/client_secret.json
```
Get `client_secret.json` from Google Cloud Console → Credentials → OAuth client
ID → **Desktop app**, with the **Calendar API** enabled. The script prints
`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REFRESH_TOKEN` — it requests
**only** the calendar scope so the cloud-stored credential has minimal blast radius.

### 2. Create the state table
Run [`schema.sql`](schema.sql) in your Supabase project's SQL editor. Grab the
project URL and **service-role** key.

### 3. Deploy + attach a verified domain
```bash
npm install
vercel link
vercel --prod
vercel domains add your-subdomain.example.com   # CNAME it to Vercel
```
Push notifications only deliver to a **domain you've verified** in Google Cloud
Console (*APIs & Services → Domain verification*) — `*.vercel.app` won't work, so
use a subdomain of a domain you own.

### 4. Set environment variables
Copy [`.env.example`](.env.example) into your Vercel project settings — the three
`GOOGLE_*` values, `WEBHOOK_URL`, two random secrets (`WEBHOOK_SECRET`,
`CRON_SECRET`), `MIRROR_INVITE_EMAIL`, and the Supabase pair.

### 5. Register the watch
```bash
curl -H "Authorization: Bearer $CRON_SECRET" https://your-subdomain.example.com/api/cron/renew-watch
curl https://your-subdomain.example.com/api/health
```
`channelActive: true` + `hasSyncToken: true` means it's live. Add a weekday event
on the source calendar and watch the block appear within seconds.

The bundled `vercel.json` runs the renewal cron daily (channels expire ~weekly).

## Endpoints
- `POST /api/calendar-webhook` — Google push receiver (verifies the channel token)
- `GET /api/cron/renew-watch` — re-register channel + re-sweep (cron / manual, Bearer-protected)
- `GET /api/health` — channel + sync status

## Configuration

Environment-driven (see [`.env.example`](.env.example)):

| Variable | Default | What it does |
|---|---|---|
| `MIRROR_INVITE_EMAIL` | **(required)** | Address invited onto every block (your target calendar) |
| `WEBHOOK_URL` | **(required)** | Public HTTPS URL Google pushes to (verified domain) |
| `WEBHOOK_SECRET` / `CRON_SECRET` | **(required)** | Channel-token check + cron auth |
| `SOURCE_CALENDAR_ID` | `primary` | Calendar to read from |
| `TIMEZONE` | `America/Los_Angeles` | IANA timezone |
| `MIRROR_TITLE` | `Personal — Busy` | Title shown on the target calendar |
| `BUFFER_MINUTES` | `15` | Padding added before/after each event |
| `MIN_DURATION_MIN` | `20` | Ignore events shorter than this |
| `WEEKDAYS_ONLY` | `true` | Only mirror Mon–Fri |
| `SKIP_KEYWORDS` | _(empty)_ | Skip titles containing any of these words |
| `SKIP_CALENDAR_IDS` | `hebcal,holiday,birthdays` | Skip these organizers (substring match) |

---

## Security & privacy

- **No secrets in the repo.** `.env`, `token.json`, and `client_secret.json` are
  git-ignored; nothing personal is hard-coded — it's all config.
- **Least detail crosses over.** The target sees only the generic `MIRROR_TITLE`;
  the real event's title, attendees, and notes never leave the source calendar.
  Blocks are `visibility: private`.
- **Calendar-only credential**, stored encrypted in your host's env.
- **The webhook is authenticated** — Google echoes a shared secret in the
  `X-Goog-Channel-Token` header, which the endpoint verifies; the cron endpoint
  is Bearer-protected.
- **Revoke anytime** from your [Google Account permissions](https://myaccount.google.com/permissions).

---

## License

MIT — see [LICENSE](LICENSE). Built by [@eitansaban](https://github.com/eitansaban).
