# portfolio-config

Hosted remote config for the Portfolio iOS app (ADR-0006). The app fetches
`config.json` from this repo's raw URL at launch (throttled to every ~6 h),
caches it in the App Group container, and falls back to compiled-in defaults
if it has never fetched successfully. **Editing this file is the escape hatch**
when Yahoo changes the unofficial API contract — no App Store update needed.

Raw URL consumed by the app:
`https://raw.githubusercontent.com/ryan-fung/portfolio-config/main/config.json`

## Editing procedure

1. Edit `config.json` on `main` (commit directly or via the GitHub web UI).
2. `raw.githubusercontent.com` caches for ~5 minutes; devices pick it up on
   their next launch-time refresh (cached copies live up to 6 hours).
3. Only include the keys you override — every missing field falls back to the
   app's bundled default. Keep `schemaVersion: 1`; bumping it beyond what a
   build supports makes that build ignore the file entirely (by design).

## Knobs

| Key | Effect |
|---|---|
| `schemaVersion` | Must be ≤ the version the app build supports (currently 1). Required. |
| `yahoo.quoteBase` | Batched quote endpoint (`v7/finance/quote`). E.g. switch `query1` → `query2`. |
| `yahoo.chartBase` | Chart/history endpoint (`v8/finance/chart`), also used for FX. |
| `yahoo.crumbURL` | Crumb-mint endpoint. Must share an auth realm with the data hosts. |
| `yahoo.consentURL` | Cookie-bootstrap URL fetched before minting a crumb. |
| `yahoo.userAgent` | User-Agent sent on every Yahoo request. |
| `yahoo.extraHeaders` | Extra headers (object of string → string) sent on every Yahoo request. |
| `status.degraded` | `true` shows a passive "prices may be stale" banner; fetching continues. |
| `status.killSwitch` | `true` stops all Yahoo traffic — the app serves caches only. Use when requests are being blocked and retries make it worse. |
| `status.message` | User-facing text shown with either flag (optional; a default is built in). |
| `minSupportedBuild` | Reserved for future forced-upgrade messaging. Leave `null`. |

Endpoint/header knobs take effect on the **next app launch** (the Yahoo session
is composed once per launch); `status.*` applies live on the launch that fetches it.

## Rules

- Knobs only, never code. Additive schema changes only within a version.
- Keep this file valid JSON — a malformed file is ignored by every device
  (last good cached copy wins), so a bad edit fails safe but silently.
