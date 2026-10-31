# Phase 13 — Wholesale parts B2B MVP specification

**Status:** SPEC READY (build gated on Phase 12 validation pass)  
**Product:** Wholesale mobile parts — commission / sourcing agent (ADR-0005, ADR-0006)  
**Last updated:** 2026-10-31 14:45 (Asia/Dubai, UTC+4)  
**Cost of this document:** $0

---

## 1. Goal

Enable ANGUTEK™ to run a **repeatable, asset-light B2B sourcing loop**:
inquiry → qualify → supplier confirm → quote → order coordination → commission invoice —
**without** building a marketplace, holding inventory, or inventing stock.

## 2. MVP in / MVP out

### In scope (MVP)

| Capability | Form |
|------------|------|
| Public category catalog | Existing `/parts/` (static) |
| Inquiry intake | `mailto:admin@angutek.com` + tracker CSV |
| Qualification checklist | Inquiry playbook |
| Supplier shortlist ops | Phase 12 shortlist + contact log |
| Quote / proposal | Markdown/PDF template (manual) |
| Commission / agency terms draft | Template (LEGAL REVIEW REQUIRED) |
| Deal log | Spreadsheet / CSV (no paid CRM) |
| Weekly scorecard | Phase 12 template continued |

### Out of scope (explicit)

- Multi-vendor marketplace UI/API
- Customer self-serve accounts / SSO
- Online payment checkout
- Inventory / warehouse management
- Paid ads automation
- Mobile apps
- Fake “live stock” feeds

## 3. User journeys

### Buyer (B2B)

1. Lands on https://angutek.com/parts/
2. Chooses category → mailto inquiry
3. Receives acknowledgment ≤1 business day
4. Provides destination, grade, volume, Incoterm preference
5. Receives indicative quote after supplier confirmation
6. Confirms order path (supplier direct or buy–sell if owner-approved capital)
7. ANGUTEK invoices commission per agreed model

### Supplier

1. Receives partnership / RFQ from ANGUTEK
2. Confirms MOQ, grades, warranty, shipping, agency/rebate terms
3. Fulfils confirmed orders
4. Settles commission/rebate per written terms

## 4. Tech for MVP

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Public web | Static Cloudflare Pages (existing) | Zero-cost; already LIVE |
| Ops data | CSV + Markdown in private architecture/ops | No paid CRM |
| Mail | Zoho `admin@angutek.com` | Existing |
| Backend | **None** | Not justified yet |
| Payments | Deferred — see `docs/products/process/PAYMENTS-EVALUATION.md` | Mission §37 |

No new public pages required for MVP unless validation proves a quote-status page is needed (then ADR + owner approval).

## 5. Success metrics (post-validation launch)

| Metric | Target (first 90 days after Phase 14 launch) |
|--------|-----------------------------------------------|
| Qualified inquiries / month | ≥8 |
| Quotes issued / month | ≥4 |
| Closed commissions | ≥1 |
| Spend | $0 unless owner approves a named cost |

## 6. Gate to start build/ops hardening

Phase 12 **pass** criteria met **or** owner explicitly authorises early MVP ops despite incomplete validation (recorded in Current Status).

## 7. Security / privacy

- No customer PII in public git beyond what the customer emailed.
- Tracker CSV may contain business emails — keep in private repo / local ops; do not publish.
- No secrets in templates.
- Public site: no location, phone, licence, personal names, legal entity scrub rules remain.

## 8. Related

- ADR-0006 (MVP scope)
- `docs/phase13/templates/`
- Phase 14 launch checklist
