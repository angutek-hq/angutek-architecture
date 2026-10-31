# Phase 15 — Generate revenue (ops templates)

**Status:** TEMPLATES READY — execution waits for real deals  
**Last updated:** 2026-10-31 14:45 (Asia/Dubai)  
**Cost:** $0 for templates

## Principles

- Revenue comes from **commission / agreed markup** on fulfilled B2B parts deals (ADR-0005).
- Do not invent revenue figures in public materials or Evidence Register.
- Payment provider choice requires ADR when money must move through ANGUTEK accounts (Mission §37).

## Minimum revenue loop

1. Qualified inquiry → quote → buyer/supplier confirm  
2. Written commercial basis (agency or buy–sell)  
3. Fulfilment evidence (shipment / supplier confirmation)  
4. Commission trigger per pricing model  
5. Invoice + payment received  
6. Log in Deal Log + Evidence (private amounts OK in private ops; public claims need care)

## Invoice outline (manual)

Fields: invoice #, date, bill-to, description (“Sourcing agency commission — ref [deal_id]”), amount, currency, payment instructions (**owner-approved account only**), due date, ANGUTEK™ / entity block (internal docs may name ABDULLAH TRADING – F.Z.C; public web stays scrubbed per audit).

**LEGAL / ACCOUNTING REVIEW REQUIRED** for tax invoices in UAE.

## Tracking

| Artifact | Path |
|----------|------|
| Deal log | `docs/phase13/templates/DEAL-LOG.csv` |
| Inquiry tracker | `docs/phase12/INQUIRY-TRACKER.csv` |
| Weekly scorecard | `docs/phase12/WEEKLY-SCORECARD.md` |

## First-dollar evidence

When first commission clears, add Evidence Register entry with date, deal_id, and proof type (bank credit screenshot path — **no full account numbers in git**). Update Current Status Phase 15.
