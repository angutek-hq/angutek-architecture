# ANGUTEK™ Roadmap

**Last updated:** 2026-10-31 13:40 (Asia/Dubai, UTC+4)

Ordered foundation track (zero-cost first):

| # | Milestone | Status |
|---|-----------|--------|
| 1 | Accounts (master/public email policy; GitHub user) | **Done** (policy + user; 2FA still pending) |
| 2 | Domain `angutek.com` | **Done / VERIFIED** — Cloudflare DNS; apex+www CNAME → `angutek-web.pages.dev` (proxied). Old A record removed. |
| 3 | Logo locked (Master Logo Kit v1.0) | **Done** (frozen; ADR-0001) |
| 4 | Architecture v1.0 | **Done** (documented this repo; ADRs 0001–0005) |
| 5 | GitHub organisation `angutek-hq` created | **Done** (owner-reported 2026-10-31; free plan) |
| 6 | Repo transfer into `angutek-hq/angutek-architecture` | **In progress** — initiated 2026-10-31 00:38 Asia/Dubai; **pending verification** |
| 7 | Master Context / Status / Evidence in repo | **Local staging ready** — upload after transfer verified |
| 8 | ANGUTEK.com build | **Done** — static V1 in `angutek-hq/angutek-web` |
| 9 | Test | **Done** (local + live evidence); full re-audit 2026-10-31 on branch `audit-fixes-2026-10-31` (not pushed) |
| 10 | Live | **LIVE** since 2026-10-31 07:33 (UTC+4) — E-WEB-LIVE-01 |
| 11 | First revenue product selection | **Done** — ADR-0005 wholesale parts B2B (ACCEPTED) |
| 12 | Validate wholesale parts B2B | **VALIDATION OPEN** 2026-10-31→2026-11-30; `/parts/` LIVE |

## Near-term owner actions

- Enable 2FA on critical accounts.
- Migrate Cloudflare account off TravelTrip gmail → ANGUTEK-controlled login; verify `admin@angutek.com`.
- Enable DNSSEC in Cloudflare dashboard (and registrar DS if required).
- Merge/push `audit-fixes-2026-10-31` (legal scrub + HSTS/audit) to `angutek-hq/angutek-web` main when approved.
- Complete Google Search Console verification (TXT already present) and submit sitemap.
- Owner-approved outreach only for Phase 12 validation (no agent send).

## Cost gate

Any paid milestone requires explicit owner approval before spend.
