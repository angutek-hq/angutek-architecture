# Flowora AI — discovery pack

**Mission:** §34  
**Status:** DISCOVERY — problem/MVP/cost/privacy before any AI infra  
**Brand:** Flowora AI under ANGUTEK™ master brand  
**Last updated:** 2026-10-31 14:50 (Asia/Dubai)  
**Cost of this document:** $0  
**Rule:** Do **not** activate expensive AI infrastructure before ADR acceptance.

## 1. Customer problem (working statement)

**Small and mid-size operators** waste hours on repetitive digital workflows (lead intake, follow-ups, document summarisation, simple reporting) and cannot justify a full-time ops hire or a heavy enterprise automation suite.

Flowora’s intended wedge: **practical AI-assisted workflows** with clear human oversight — not “AGI” claims, not fake case studies.

## 2. ICP (initial)

| Attribute | Target |
|-----------|--------|
| Size | Solo operators → ~50 staff |
| Sectors (examples) | Trade, repair networks, light logistics, professional services |
| Geography | Start where ANGUTEK can support in English; expand later |
| Buyer | Owner-operator or ops lead |

## 3. MVP definition (candidate)

**Flowora Workflow Assist v0** — agency-style delivery, not a self-serve SaaS yet:

1. Discovery call / written brief  
2. Map 1–2 workflows (e.g. inquiry triage, quote drafting aid, weekly summary)  
3. Build using **free-tier** tools where possible  
4. Human review checklist before any client-facing send  
5. Monthly retainer **or** fixed project fee (pricing below)

**Out of MVP:** custom model training, on-prem LLMs, multi-tenant SaaS, marketplace of agents.

## 4. Model / provider requirements (evaluation — none activated)

| Need | Free-first option | Paid risk |
|------|-------------------|-----------|
| LLM API | Defer; use local/manual until paid approved | Token costs scale with abuse |
| Orchestration | Manual SOPs + existing mail | Zapier/Make paid tiers |
| Hosting | None for agency MVP | App hosting later |
| Data store | Client-owned docs; no ANGUTEK DB in v0 | Privacy boundary |

**Decision:** No provider locked. Choosing a paid API requires owner approval + ADR.

## 5. Operating cost (estimates — not commitments)

| Mode | Monthly est. | Notes |
|------|--------------|-------|
| Pure agency, manual | ~$0 infra | Time cost only |
| Light API assist | Variable | Requires spend approval |
| Productised SaaS | Significant | Deferred |

## 6. Pricing / revenue (sketch)

| Offer | Example price band (EXAMPLE ONLY) |
|-------|-----------------------------------|
| Fixed workflow setup | US$300–1,500 one-time |
| Monthly assist retainer | US$150–800 / month |
| Usage-based API pass-through | Cost + margin — only if approved |

Examples are **not** published offers.

## 7. Privacy / security assessment (baseline)

| Topic | Control |
|-------|---------|
| Client data | Process under written instructions; prefer client-owned accounts |
| Secrets | Never in git; never in prompts logged to public tools |
| Training data | Do **not** opt client data into public model training |
| Retention | Define per engagement; delete on request |
| Public site | No fake “AI customers” or unverifiable accuracy claims |
| PII | Minimise; no UAE ID/passport in Flowora notes repos |

A full security review is mandatory before any client production use.

## 8. Architecture ADR prerequisite

Before implementation, accept an ADR covering: problem, MVP scope, provider, cost ceiling, privacy, and brand relationship (Flowora under ANGUTEK™).

## 9. Why not first revenue

ADR-0005: crowded agency market + unproven ANGUTEK delivery history vs parts know-how; API cost risk vs zero-cost-first.

## 10. Re-open criteria

- Parts validation yielding time/capital, **or**
- Owner brings a paying design partner for Flowora, **or**
- Free-tier-only MVP can be delivered with evidence of demand.
