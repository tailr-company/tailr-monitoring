# tailr-monitoring

External uptime + TLS monitoring for **https://www.tailr.uk**, via a scheduled GitHub Action.

## What it checks (every ~5 min)
- `GET /api/health` returns `{"ok":true}`
- `/`, `/app`, `/pricing` return `200`
- apex `tailr.uk` → `308` redirect
- TLS certificate has > 12 days left (Caddy auto-renews at ~30 days)

Each check **retries 3×** before failing, so a momentary blip doesn't page you.

## Alerting
When a check fails, the workflow:
1. Opens a single tracked **incident issue** (`🔴 Tailr production is DOWN`) — or comments on the existing one — and
2. **fails the run**.
Both notify you by email (GitHub sends issue + failed-run notifications). When the
site recovers, the issue is auto-commented and **closed**.

> **To actually get the emails:** watch this repo (Watch → All Activity) and make sure
> GitHub → Settings → Notifications → Actions is on.

## Notes / limitations
- This is a **lightweight** monitor: GitHub cron can be delayed 5–15 min, so it is not
  a real-time SLA monitor. For instant alerts (email/SMS/Slack), pair it with a free
  dedicated service like **UptimeRobot** or **Better Uptime** pointed at `/api/health`.
- Public repo on purpose: GitHub Actions minutes are unlimited for public repos (a 5-min
  cron would exceed the 2,000-min/mo private-repo free allowance). No secrets live here.
