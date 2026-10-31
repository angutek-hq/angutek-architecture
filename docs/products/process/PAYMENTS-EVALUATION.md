# Payments provider evaluation framework

**Mission:** §37  
**Status:** FRAMEWORK ONLY — **no provider chosen**  
**Last updated:** 2026-10-31 14:55 (Asia/Dubai)  
**Cost:** $0

## Rule

Do **not** choose a payment provider prematurely. When payments are required (ANGUTEK takes or moves funds), complete this matrix and publish an **ADR** before integration.

## When payments become required

| Scenario | Need |
|----------|------|
| Pure commission paid by supplier to ANGUTEK bank | May need only bank transfer — card PSP optional |
| Buy–sell (ANGUTEK takes title) | Inbound buyer pay + outbound supplier pay |
| Marketplace | Checkout + seller payouts + refunds |
| Flowora retainers | Invoices; optional card links |

## Evaluation criteria

| Criterion | Questions |
|-----------|-----------|
| Countries | UAE entity settlement? Buyer countries supported? |
| Currencies | USD / AED / multi-currency FX fees |
| Fees | % + fixed; payout fees; FX markup |
| Subscriptions | Needed? |
| Marketplace payouts | Split payments / connected accounts? |
| Refunds / chargebacks | Process + liability |
| Security | PCI scope; 3DS; fraud tools |
| Regulatory | UAE / cross-border constraints |
| Cost tier | Free/test vs paid — zero-cost-first |
| Ownership | Account under ANGUTEK-controlled email |

## Candidates to research when gated (examples — not endorsements)

- Bank wire / local transfer (baseline)
- Stripe / PayPal / regional acquirers / marketplace-specific tools

Research at decision time with **current** public docs; do not rely on this file for fees.

## ADR contents (when chosen)

Provider name, countries, fee summary, PCI approach, refund policy fit, cost approval reference, rollback (how to stop taking cards).
