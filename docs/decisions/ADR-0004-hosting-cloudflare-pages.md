# ADR-0004 — Host ANGUTEK.com on Cloudflare Pages

- Status: Accepted
- Date: 2026-10-31 (Asia/Dubai, UTC+4)

## Context
ANGUTEK.com V1 is a static site (HTML/CSS, no JS, no forms). DNS for angutek.com is already on Cloudflare. Zero-cost-first policy.

## Decision
- Host on **Cloudflare Pages** (free plan), project `angutek-web`, static output.
- Git-connected to `angutek-hq/angutek-web`; production branch `main` auto-deploys.
- **Apex `https://angutek.com/` is canonical**; `www` 301-redirects to apex (redirect rule "www to apex").
- SSL mode Full; Always Use HTTPS on. (Full (strict) not applicable/needed for Pages-hosted origin.)

## Consequences
- $0 hosting, global CDN, automatic TLS, one-click rollback via Pages Deployments.
- Cloudflare account currently owned by TravelTrip gmail — must migrate to an ANGUTEK-owned account.
- Cloudflare Scrape Shield features may alter HTML (email obfuscation conflicts with CSP `script-src 'none'`); keep such features off.

## Evidence
`angutek-web-evidence/PRODUCTION-RELEASE-2026-10-31.md` (E-WEB-LIVE-01).
