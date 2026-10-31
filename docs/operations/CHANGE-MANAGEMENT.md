# ANGUTEK™ change management

**Mission:** §42  
**Extends:** `OPERATIONS-BASELINE.md` §6  
**Last updated:** 2026-10-31 14:55 (Asia/Dubai)

## Standard path (website)

```
branch → Pages preview → review → owner approval → merge main → health check → status/evidence if milestone
```

## ADR required before

- Primary hosting provider  
- Database / identity / payment / backend architecture  
- DNS ownership / registrar move  
- Customer-data boundary  
- Deployment architecture  
- Master-brand architecture  

## Classification

| Class | Examples | Approval |
|-------|----------|----------|
| 0 — docs only (private architecture) | ADRs, scorecards, discovery | Agent may commit locally; push per owner process |
| 1 — public copy/CSS | Typo, scrub, headers | Owner before production merge |
| 2 — DNS / account ownership | Cloudflare migrate, DNSSEC DS | Owner only |
| 3 — spend | Any paid plan | Owner named approval |
| 4 — outreach send | Emails to targets/suppliers | Owner only |

## Rollback

Prefer Cloudflare Pages rollback; then forward-fix `main`. DNS rollback only with owner approval.
