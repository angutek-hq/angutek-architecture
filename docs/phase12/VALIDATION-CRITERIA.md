# Phase 12 — Wholesale parts B2B validation criteria

**Status:** ACTIVE  
**Window:** 2026-10-31 → 2026-11-30 (Asia/Dubai, UTC+4)  
**Product:** Wholesale mobile parts B2B commission (ADR-0005)  
**Public surface:** https://angutek.com/parts/  
**Cost rule:** $0 validation — no paid ads, no inventory purchase, no paid SaaS  
**Last updated:** 2026-10-31 14:40 (Asia/Dubai)

---

## Pass (any one is enough)

1. **≥5 qualified B2B inquiries** logged in `INQUIRY-TRACKER.csv` during the window, **or**
2. **1 written engagement** (signed LOI / agency / referral / buy-sell terms with a supplier or buyer), **or**
3. **1 commission** earned on a fulfilled sourcing order (any size).

### Qualified inquiry definition

A row counts as **qualified** only if all are true:

- Buyer is a **business** (repair shop, wholesaler, distributor, or reseller) — not a consumer retail request.
- Category is in scope (displays, batteries, flex/ports, housings, cameras, tools, accessories).
- Contact includes a reachable business email or verified business channel.
- Request names a product class and approximate volume **or** destination market.
- Not spam / not duplicate of the same sender within 7 days.

## Kill (recommend stop or pivot before/at window end)

Recommend **kill or major pivot** if:

- **&lt;2 qualified inquiries** by 2026-11-30, **or**
- Validation can only continue with **paid inventory float** or **paid ads**, **or**
- Owner decides capital/legal constraints block commission/agency path.

Kill is a **recommendation** with evidence — owner decides.

## Watch metrics (weekly)

| Metric | Source | Target trajectory by 2026-11-07 |
|--------|--------|----------------------------------|
| Outreach touches sent | Tracker | First batch sent (owner) |
| Replies | Tracker | ≥1 reply |
| Qualified inquiries | Tracker | ≥1 |
| Supplier responses (MOQ/grade/ship) | Shortlist notes | ≥2 of top-5 replied |
| Site `/parts/` health | Ops health log | Always PASS |

## Explicit non-actions during validation

- No agent-sent email without owner approval of that send.
- No inventory purchase.
- No paid advertising.
- No payment-provider lock-in.
- No marketplace engineering.
- No fake stock claims on the public site.

## Related

- `docs/phase12/` pack (targets, suppliers, drafts, pricing, tracker)
- Working copies: `/workspace/angutek/phase12/`
- Weekly scorecard: `docs/phase12/WEEKLY-SCORECARD.md`
- Inquiry playbook: `docs/phase12/INQUIRY-PLAYBOOK.md`
