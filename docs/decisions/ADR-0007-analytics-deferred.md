# ADR-0007 — Analytics deferred for V1

- **Status:** ACCEPTED
- **Date:** 2026-10-31 (Asia/Dubai, UTC+4)
- **Phase:** Mission §28
- **Cost:** $0

## Context

ANGUTEK.com V1 is live as a static corporate + parts inquiry site. Analytics is optional. Adding trackers can imply cookies/consent obligations and CSP changes (`script-src` is currently restrictive — production CSP uses `script-src 'none'`).

## Decision

**Do not** add third-party analytics (Google Analytics, etc.) or other tracking pixels to angutek.com at this time.

Prefer: Cloudflare/Pages native traffic views if available on free tier (dashboard-only, no site JS) — owner may check in Cloudflare UI without changing the repo.

## Consequences

- No cookie banner required solely for analytics.  
- CSP remains strict.  
- Traffic insights limited until owner opts in via a future ADR.  

## Revisit when

Owner requests analytics **and** accepts privacy/CSP implications documented in a new ADR.
