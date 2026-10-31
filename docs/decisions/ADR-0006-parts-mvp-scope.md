# ADR-0006 — Wholesale parts B2B MVP scope

- **Status:** ACCEPTED (local staging; owner mission authorised completing no-login work)
- **Date:** 2026-10-31 (Asia/Dubai, UTC+4)
- **Phase:** 13 (spec); build/ops hardening gated on Phase 12 pass
- **Deciders:** Owner direction via mission (zero-cost, no marketplace-first) + lead agent documentation
- **Cost of this decision document:** $0

## Context

ADR-0005 accepted wholesale mobile parts B2B commission as first revenue product. Phase 12 validation is open. Mission §33/§35 forbid pretending a marketplace exists or starting full marketplace engineering. Phase 13 requires an MVP definition.

## Decision

The **MVP** is an **asset-light sourcing / commission agent loop** supported by:

1. Existing static `/parts/` catalog + mailto inquiry  
2. Manual ops (tracker, playbook, quote template, deal log)  
3. Supplier shortlist process  
4. **No** marketplace, **no** customer accounts, **no** payment-provider lock-in, **no** inventory system  

Full specification: `docs/phase13/MVP-SPEC.md`.

## Consequences

- Positive: aligns zero-cost-first; shippable without new infra; honest public posture.  
- Negative: manual ops will not scale past modest deal volume — revisit tooling after revenue (Phase 16).  
- Follow-ups: Phase 12 validation; Phase 14 checklist before declaring MVP ops launched; payments ADR when funds flow through ANGUTEK beyond simple bank commission.

## Alternatives considered

| Alt | Why rejected now |
|-----|------------------|
| Build marketplace MVP software | Forbidden by §35; capital/liquidity risk |
| Inventory-holding distributor MVP | Breaks zero-cost validation |
| Delay all MVP docs until validation ends | Blocks readiness; docs are reversible and $0 |
