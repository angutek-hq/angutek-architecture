# ADR-0005 — First revenue-producing ANGUTEK™ product

- **Status:** ACCEPTED
- **Accepted:** 2026-10-31 (Asia/Dubai, UTC+4) — owner decision: wholesale parts B2B commission first, step by step  
- **Date:** 2026-10-31 (Asia/Dubai, UTC+4)  
- **Phase:** 11 (Select first revenue product) → feeds Phase 12 (validate)  
- **Deciders:** Owner  
- **Cost of this decision document:** $0  

## Context

Corporate foundation for ANGUTEK™ is in place (brand locked, angutek.com LIVE on Cloudflare Pages free tier — see ADR-0004 / E-WEB-LIVE-01). Mission handoff §46 Phase 11 requires selecting **one** first revenue-producing product before building an MVP. Rules that constrain the choice:

- **Zero-cost first** (§3): no paid subscriptions, inventory float, or paid AI infra without explicit owner approval.
- **One product at a time** (§31): DISCOVER → VERIFY MARKET NEED → DEFINE REVENUE MODEL → ADR → MVP…
- **Wholesale parts** (§33): support confirmed direction; do **not** pretend a marketplace already exists.
- **ANGUTEK Mobile** (§32): distinct vertical; do not invent inventory or suppliers.
- **Flowora AI** (§34): define problem, MVP, cost, pricing, privacy **before** expensive AI infra.
- **Future marketplace** (§35): major later phase — do **not** begin full marketplace engineering.
- **Payments** (§37): do not lock a payment provider prematurely; ADR when payments are required.
- TravelTrip.world is a **separate brand** — out of scope.
- Public copy: use **™**; no public location / phone / licence numbers.

**Existing know-how (Master Context):** commission-based China wholesale of mobile parts / displays / tools / accessories; planned multi-vendor wholesale platform with door-to-door delivery; Flowora AI; ANGUTEK Mobile.

### Candidates evaluated

| ID | Candidate | Model sketched for evaluation |
|----|-----------|-------------------------------|
| **A** | Wholesale mobile parts B2B (commission / sourcing) | Category catalog + inquiry path on angutek.com; commission on fulfilled sourcing orders; **no** inventory held by ANGUTEK in validation |
| **B** | ANGUTEK Mobile | Device / handset trading or wholesale as a distinct vertical |
| **C** | Flowora AI | AI / automation service (agency-style workflows for SMBs) |
| **D** | Multi-vendor wholesale marketplace | Platform with sellers, buyers, catalogue, payments, fulfilment (door-to-door later) |

## Research summary (public sources only)

Market-size figures below are **third-party estimates**, not ANGUTEK measurements. They indicate direction of demand; they are **not** revenue forecasts for ABDULLAH TRADING – F.Z.C. Competitors and cost ranges are industry-public guidance, not ANGUTEK quotes.

### A — Wholesale mobile parts B2B (commission / sourcing)

- **Demand:** WiseGuyReports estimates global mobile spare parts at **USD 15.1B (2024)** and **USD 15.8B (2025)**, projecting **USD 25B by 2035** at ~**4.7% CAGR (2026–2035)**; end users include repair shops, OEMs, wholesalers, and consumers. ([WiseGuyReports — Mobile Spare Parts Market](https://www.wiseguyreports.com/reports/mobile-spare-part-market)). Dataintelo publishes a **broader** “mobile spare part” estimate of **USD 78.2B in 2025** (different scope — cite with caution). ([Dataintelo](https://dataintelo.com/report/mobile-spare-part-market)). Industry commentary cites ~**240M** smartphone screens replaced annually and strong MEA/Europe repair demand. ([Ander Parts aftermarket overview](https://www.ander-parts.com/unlocking-opportunities-in-the-smartphone-aftermarket/)).
- **Competition:** Crowded (OEM channels, China platforms, regional wholesalers, many sourcing agents). Differentiation for a lean entrant is **relationship + reliability + category focus**, not platform scale.
- **Startup cost (commission model):** Near-**$0** for a catalog + inquiry surface on the existing free Pages site. Inventory-holding models are **not** required for A. Industry China sourcing-agent commissions are commonly cited in the **~3–10%** range (often ~**5%** for standard sourcing packages). ([YiwuAgent commission guide](https://yiwuagent.com/sourcing-agent-commission-different-rates-guide/)).
- **Time-to-first-revenue:** Depends on closing a first paid sourcing deal after inquiry; asset-light path can start without buying stock.
- **Risk:** Quality disputes, logistics, FX, payment settlement, and trust — mitigated by **no inventory float** in validation and clear inquiry-only public posture (no fake stock).
- **Skill fit:** **Highest** — matches Master Context “commission-based China wholesale of mobile parts/displays/tools/accessories.”

### B — ANGUTEK Mobile (devices / handsets)

- **Demand:** Large global telephone / handset wholesale trade exists (commercial market reports cover telephones wholesale by region; paid report examples e.g. Kentley Insights 2024 telephones wholesale). Exact free public global GMV figure not relied on here.
- **Competition:** Intense (authorized distributors, gray-market wholesalers, refurbished aggregators). ([Alibaba buyer guide on wholesale channels](https://www.alibaba.com/product-insights/how-to-choose-mobile-phone-wholesale-a-complete-buyer-s-guide.html)).
- **Startup cost:** Public guides cite **USD ~5,000–15,000** for tiny test lots and **~USD 25,000–50,000+** as a more realistic first-deal floor; sustainable working capital often cited **~USD 100,000–250,000**. ([TG Wireless starting budget](https://tgwireless.com/wholesale-phones-blog/starting-budget-how-much-money-to-buy-wholesale-phones-profitably/); [Aikon distributor guide 2026](https://aikon.app/blog/how-to-become-a-mobile-phone-distributor)). **Conflicts with zero-cost-first** unless owner funds inventory.
- **Time-to-first-revenue:** Blocked on capital + supplier MOQs before meaningful deals.
- **Risk:** Price volatility, grading disputes, import/compliance, capital lock-up.
- **Skill fit:** Related to mobile commerce know-how, but capital-heavy vs commission parts model.

### C — Flowora AI (automation service)

- **Demand:** HTF estimates global **AI business process automation** at **USD 18.95B in 2025** (forecast growth thereafter). ([HTF Market Intelligence](https://www.htfmarketintelligence.com/report/global-ai-business-process-automation-market)). The Business Research Company estimates **automation outsourcing** at **USD 10.18B in 2025** → **USD 13.48B in 2026**. ([TBRC](https://www.thebusinessresearchcompany.com/report/automation-outsourcing-market-report)).
- **Competition:** Crowded “AI automation agency” segment in 2025–2026; many solo/SMB entrants.
- **Startup cost:** Practitioner guides claim bootstrap **USD 0–500** using free tiers. ([RichTactic 2026 guide](https://richtactic.com/tactic/ai-automation-agency); [Ciela AI 2026 guide](https://ciela.ai/blogs/how-to-start-ai-automation-agency-2026)). **Caution:** paid model/API usage can break the zero-cost rule if activated without approval (§34).
- **Time-to-first-revenue:** Guides claim first client in ~1–2 months — **unverified** for ANGUTEK; treat as industry claim only.
- **Risk:** Delivery quality, privacy/security for client data, brand trust from zero, cost creep on AI APIs. §34 requires problem/MVP/cost/privacy ADR before infra.
- **Skill fit:** Flowora is a **named direction**, but Master Context does **not** claim proven paid delivery history comparable to China parts wholesale.

### D — Future multi-vendor marketplace

- **Demand:** Strategic long-term fit with Master Context “multi-vendor wholesale platform with door-to-door delivery.”
- **Competition / economics:** B2B marketplace take rates often cited ~**≤5%**; early gross margins can be very thin; cold-start liquidity is the core failure mode. ([Nuwa Capital — B2B marketplace margins](https://www.nuwacapital.io/insights/musings-on-margins-the-case-of-b2b-marketplaces-2)).
- **Startup cost / time:** Custom / wholesale MVP builds commonly cited from **tens of thousands to hundreds of thousands USD** and **many months**; full wholesale platforms often **12–18+ months**. ([Clarity Ventures marketplace costs](https://www.clarity-ventures.com/marketplace-ecommerce/how-to-build-a-multi-vendor-marketplace); [Cmarix Faire-like build](https://www.cmarix.com/blog/how-to-build-wholesale-marketplace-like-faire/)).
- **Risk:** Highest among candidates (two-sided liquidity, payments, disputes, fulfilment, legal). Explicitly deferred by mission §35.
- **Skill fit:** Future architecture destination — **not** first revenue vehicle.

## Scoring

Scale **1–5** where **5 = most favourable for selecting as the *first* revenue product** under zero-cost-first constraints.

| Criterion | A Wholesale parts (commission) | B ANGUTEK Mobile | C Flowora AI | D Marketplace |
|-----------|-------------------------------:|-----------------:|-------------:|--------------:|
| Market demand | 5 | 4 | 5 | 4 |
| Competition (favourable for lean entrant) | 2 | 2 | 2 | 1 |
| Startup cost (near $0) | 5 | 1 | 5 | 1 |
| Time-to-first-revenue | 4 | 2 | 3 | 1 |
| Risk (5 = lower risk) | 4 | 2 | 3 | 1 |
| Fit with existing skills | 5 | 3 | 2 | 2 |
| **Total (max 30)** | **25** | **14** | **20** | **10** |

## Decision (ACCEPTED)

**Recommend candidate A — Wholesale mobile parts B2B via commission / sourcing**, surfaced as a **category catalog + inquiry** offer on angutek.com (and matching professional outreach), with **no** public claim of marketplace, stocked inventory, or live multi-vendor platform.

### Rationale

1. Highest total score and **best skill fit** to confirmed know-how.  
2. Only parts path that stays **zero-cost** for validation (reuse live site + email; no inventory float; no paid AI).  
3. Aligns with §31–§35 sequencing: earn via A → later reinvest → marketplace remains **FUTURE**.  
4. B requires working capital that violates zero-cost-first without owner cash approval.  
5. C has demand and low listed bootstrap cost but weaker proven fit and §34 gate before AI spend.  
6. D is explicitly “later” (§35) and capital/time incompatible with Phase 11–12.

**Not decided yet:** payment provider (§37), inventory holding, paid ads, paid AI APIs, legal entity marketing claims beyond ABDULLAH TRADING – F.Z.C name, public phone/address/licence.

## Consequences (if owner accepts)

- Phase 12 runs the **30-day zero-cost validation** below.  
- Phase 13 MVP (if validation passes) stays inquiry/commission-scoped — **not** a marketplace.  
- Ecosystem / site copy must mark wholesale parts as **CURRENT direction / inquiry**, marketplace as **FUTURE**.  
- No fake SKUs, fake stock, fake partners, or fake revenue (§17).  
- A later ADR is required before any payment provider, inventory warehouse, or marketplace build.

## Phase 12 — 30-day zero-cost validation plan (ACCEPTED)

**Cost target:** **$0** (existing angutek.com, `admin@angutek.com`, free GitHub/Cloudflare tiers, owner’s existing outreach channels). Any paid tool, sample purchase, or ad spend needs **owner approval first**.

### Offer

- **Name (working):** ANGUTEK™ Wholesale Parts — B2B sourcing / commission.  
- **Promise:** Help repair shops, regional wholesalers, and resellers source mobile **parts, displays, tools, and accessories** from China supply channels on a **commission / service** basis.  
- **Public surface:** Category-level catalog (screens, batteries, charging ports, tools, accessories — **no** invented brand stock counts). Clear **inquiry** CTA to `admin@angutek.com` (or approved form later).  
- **Out of offer:** Retail consumer storefront, live marketplace checkout, guaranteed in-stock claims, door-to-door platform.

### Target customers (validation)

1. Independent **mobile repair shops** (international; not UAE-only).  
2. Small **regional wholesalers / parts traders**.  
3. Accessories / tools resellers who already buy from China but want a **trusted intermediary**.

Do **not** publish private location or personal founder details.

### Channel (zero-cost)

- Update / add angutek.com ecosystem (or dedicated `/wholesale` when approved) copy: CURRENT inquiry offer; FUTURE marketplace labelled clearly.  
- Outreach via existing professional networks, LinkedIn/X (organic only), and replies to inbound `admin@angutek.com`.  
- Optional: simple PDF one-pager generated locally (no paid design tools required).  
- **No** paid ads, **no** purchased leads, **no** paid directories in the 30 days unless owner approves.

### Success metric (day 30)

**Pass if ANY of:**

1. **≥5 qualified B2B inquiries** (named business, category of parts needed, rough volume or order intent), **or**  
2. **≥1 written commission / sourcing engagement** (email agreement or signed simple terms — owner-approved wording), **or**  
3. **≥1 paid commission** received (any amount) from a completed sourcing assistance deal.

Record counts in Evidence Register (new evidence IDs when Phase 12 runs). Do not invent inquiry numbers.

### Kill criteria (stop or pivot)

**Kill / pause A and reopen Phase 11 if by day 30:**

1. **Fewer than 2** qualified inquiries **and** zero engagement discussions, despite documented outreach attempts, **or**  
2. Validation requires **paid inventory float or paid ads** with no owner approval path, **or**  
3. Owner determines legal/compliance blockers for the commission model in target markets, **or**  
4. Owner redirects priority to another candidate (B/C) with explicit decision.

On kill: document outcome in Current Status + Evidence; do **not** silently start marketplace engineering.

### Explicit non-goals for the 30 days

- No payment-provider selection ADR completion required unless a deal is ready to invoice online.  
- No Azure / paid AI activation for Flowora.  
- No multi-vendor seller onboarding.  
- No TravelTrip.world changes.

## Alternatives considered

- **Start with Flowora AI:** Rejected as *first* product due to weaker confirmed delivery know-how and §34 cost/privacy gate; remains a later candidate if A fails kill criteria.  
- **Start with ANGUTEK Mobile inventory trading:** Rejected under zero-cost-first without owner capital.  
- **Start with marketplace:** Rejected per §35 and cost/time/risk scores.

## Sources cited

1. WiseGuyReports — Mobile Spare Parts Market: https://www.wiseguyreports.com/reports/mobile-spare-part-market  
2. Dataintelo — Mobile Spare Part Market: https://dataintelo.com/report/mobile-spare-part-market  
3. Ander Parts — Smartphone aftermarket opportunities: https://www.ander-parts.com/unlocking-opportunities-in-the-smartphone-aftermarket/  
4. YiwuAgent — Sourcing agent commission ranges: https://yiwuagent.com/sourcing-agent-commission-different-rates-guide/  
5. TG Wireless — Wholesale phones starting budget: https://tgwireless.com/wholesale-phones-blog/starting-budget-how-much-money-to-buy-wholesale-phones-profitably/  
6. Aikon — Become a mobile phone distributor (2026): https://aikon.app/blog/how-to-become-a-mobile-phone-distributor  
7. Alibaba.com product insights — Choosing mobile phone wholesale: https://www.alibaba.com/product-insights/how-to-choose-mobile-phone-wholesale-a-complete-buyer-s-guide.html  
8. HTF Market Intelligence — AI Business Process Automation: https://www.htfmarketintelligence.com/report/global-ai-business-process-automation-market  
9. The Business Research Company — Automation Outsourcing: https://www.thebusinessresearchcompany.com/report/automation-outsourcing-market-report  
10. RichTactic — AI automation agency startup cost claims: https://richtactic.com/tactic/ai-automation-agency  
11. Ciela AI — AI automation agency 2026 guide: https://ciela.ai/blogs/how-to-start-ai-automation-agency-2026  
12. Clarity Ventures — Multi-vendor marketplace costs: https://www.clarity-ventures.com/marketplace-ecommerce/how-to-build-a-multi-vendor-marketplace  
13. Cmarix — Wholesale marketplace like Faire: https://www.cmarix.com/blog/how-to-build-wholesale-marketplace-like-faire/  
14. Nuwa Capital — B2B marketplace margins: https://www.nuwacapital.io/insights/musings-on-margins-the-case-of-b2b-marketplaces-2  

## Owner decision

**Status:** ACCEPTED — 2026-10-31 (Asia/Dubai, UTC+4)

**Decision:** Proceed with candidate **A** — wholesale mobile parts B2B via commission / sourcing as the first revenue-producing product. Build step by step (catalog + inquiry validation before any inventory, payments, or marketplace work).

**Reason (owner):** Wholesale parts B2B commission first; execute Phase 12 validation step by step.

**Cost:** $0 to accept; Phase 12 remains $0 unless owner later approves spend.

