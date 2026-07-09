# gettring.in — Tring launch website

Static one-page launch site: waitlist signup, beta downloads (iOS TestFlight + Android APK),
product features. No build step — `index.html` is the whole site.

## Edit before launch

Three constants at the top of the `<script>` block in `index.html`:

| Constant | What to put there |
|---|---|
| `API_BASE` | Public apollo base URL (waitlist POSTs to `{API_BASE}/api/v1/waitlist`) |
| `TESTFLIGHT_URL` | Public TestFlight invite link (App Store Connect → TestFlight → External Testing → Public Link) |
| `APK_URL` | Direct link to the beta `.apk` (drop the file in this repo and use `https://gettring.in/tring-beta.apk`) |

Until the links are filled, the buttons gracefully redirect to the waitlist.

## Waitlist backend

Already implemented in the NoddyAI-Brain repo — `services/apollo/app/api/waitlist.py`:

- `POST /api/v1/waitlist` — `{email?|phone?, name?, platform?, source?}` → upserts into the
  Mongo `waitlist` collection (idempotent, per-IP rate-limited, CORS already open).
- `GET /api/v1/waitlist/count` — public counter used for the social-proof line.

Redeploy apollo to activate it. Export signups:
`db.waitlist.find().sort({created_at: 1})`

## Deploy

**GitHub Pages** (simplest): repo Settings → Pages → deploy from `main` / root.
The included `CNAME` file points at `gettring.in`; at the DNS provider add:

```
A     @    185.199.108.153   (and .109/.110/.111.153)
CNAME www  <username>.github.io
```

**Vercel / Cloudflare Pages** also work as-is (framework: none, output dir: `/`).
