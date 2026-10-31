# ANGUTEK™ Architecture v1.0

**Status:** Adopted  
**Date:** 2026-10-30 / 2026-10-31 (Asia/Dubai)  
**Change control:** Significant changes require a new ADR before implementation.

## Goals

- International-ready master brand presence for ANGUTEK™.
- Zero-cost-first hosting and tooling.
- Clear separation of DNS/edge, source control, and optional backends.
- Auditable decisions via ADRs and an evidence register.

## Stack summary

| Layer | Choice | Notes |
|-------|--------|-------|
| DNS | Cloudflare | Domain `angutek.com` |
| Edge / CDN / WAF | Cloudflare | Edge security and routing |
| Static / marketing site | Cloudflare Pages (preferred) | Or equivalent free static hosting behind Cloudflare |
| Source control | GitHub organisation `angutek-hq` | Private architecture repo; future product repos |
| Backend compute | Azure **or** Cloudflare Workers / similar | **Only when justified** by a verified operational need |
| Email (public) | `admin@angutek.com` | See ADR-0003 |
| Secrets | Outside git | Vault / platform secret stores; never in repo |

## Principles

1. **Do not redesign casually.** Architecture v1.0 is the baseline.
2. **ADR required** for significant changes (new cloud vendor as primary, DNS provider change, identity model change, paid platform adoption, public production cutover process change).
3. **Backend only when justified.** Prefer static + edge. Introduce Azure/Cloudflare backend only with a written need (traffic, API, auth, data) and owner approval if cost > $0.
4. **Evidence before LIVE.** Apex production claims need Evidence Register entries.
5. **Org-owned code.** Repositories live under `angutek-hq`, not personal forks as the source of truth.

## Out of scope for v1.0

- Full multi-vendor marketplace implementation.
- Paid Microsoft Startups / Azure credits activation (deferred until justified).
- Trademark filing (research only; see `docs/trademark-registration-research.md`).

## Related documents

- ADR-0001 Logo master freeze  
- ADR-0002 GitHub organisation `angutek-hq`  
- ADR-0003 Email policy  
- ADR-0004 Cloudflare Pages hosting  
- ADR-0005 First revenue product (wholesale parts B2B)  
- ADR-0006 Parts MVP scope  
- ADR-0007 Analytics deferred  
- `docs/security/SECURITY-POLICY.md`  
- `docs/roadmap/ROADMAP.md`  
- `docs/products/README.md`  
- `docs/operations/OPERATIONS-BASELINE.md`  
- `docs/checklists/OWNER-ACTION-LIST.md`
