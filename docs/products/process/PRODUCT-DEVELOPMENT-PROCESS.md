# ANGUTEK™ product development process

**Mission reference:** §31  
**Status:** Adopted as process guidance  
**Last updated:** 2026-10-31 14:50 (Asia/Dubai)  
**Cost:** $0

## One product at a time

Do **not** build everything simultaneously. Order is gated by ADR-0005 (first revenue = wholesale parts B2B) and validation.

## Lifecycle (mandatory)

```
DISCOVER
→ VERIFY MARKET NEED
→ DEFINE REVENUE MODEL
→ ARCHITECT
→ ADR
→ MVP
→ TEST
→ SECURITY REVIEW
→ RELEASE
→ MONITOR
→ EARN
→ REINVEST
```

## Gate rules

| Gate | Requirement |
|------|-------------|
| Discover → Verify | Written problem statement + who pays |
| Verify → Revenue model | Evidence of demand (inquiries, comps, or owner domain knowledge recorded) |
| Revenue → Architect | Zero-cost-first options listed; paid path flagged |
| Architect → ADR | ADR proposed; owner accepts before build |
| ADR → MVP | Scope in/out table; no fake features |
| MVP → Test | Test plan executed with results |
| Test → Security | Secrets scan; threat notes; privacy |
| Security → Release | Release checklist + owner approval if public/paid/irreversible |
| Release → Monitor | Health/ops hooks appropriate to complexity |
| Earn → Reinvest | Evidence of revenue before paid infra |

## Parallel allowed

Documentation, discovery, and ADR **drafts** for later products (Mobile, Flowora, Marketplace) may proceed while Parts validates — **implementation** of those products stays gated.

## Forbidden

- Presenting PLANNED/FUTURE as CURRENT/LIVE
- Inventing customers, inventory, certifications
- Spending without named owner approval
