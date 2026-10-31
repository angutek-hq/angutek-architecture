# ANGUTEK Commission Pricing Model — Wholesale Mobile Parts Agent

**Date:** 2026-10-31 (Asia/Dubai)  
**Purpose:** Internal options for a B2B commission / agency structure between ANGUTEK (introducing / selling agent) and China wholesalers (displays, batteries, charging ports/flex, housings, cameras, tools, accessories).  
**Important:** All monetary figures below are **EXAMPLE NUMBERS ONLY** for illustration. They are **not** supplier quotes, market averages, or negotiated rates.

---

## 1. Roles (clarify before choosing a model)

| Role | Takes title of goods? | Typical cashflow | Fits when… |
| --- | --- | --- | --- |
| **A. Pure commission agent** | No — customer pays supplier (or pays ANGUTEK as collector under mandate) | Commission invoice after shipment/payment | Supplier has agency/rebate program (e.g. YEZONE-style) or agrees referral fee |
| **B. Buy–sell distributor** | Yes — ANGUTEK buys, resells | Needs working capital + inventory or back-to-back orders | Supplier is wholesale-only (e.g. PRSPARES T/T) with no referral fee |
| **C. Hybrid** | Sometimes | Mix of rebate on own purchases + referral fee on introduced accounts | Dropship partner (e.g. HSY-style) + own key accounts |

Most “commission model” conversations with China parts suppliers end as **B or C** unless an agency agreement is signed. Structure the commercial ask accordingly.

---

## 2. Commission structure options

### Option 1 — Flat % of order value (simplest)

| Element | Example rule |
| --- | --- |
| Base | **8%** of **FOB/ex-works goods value** (freight excluded) |
| Trigger | Paid when supplier confirms cleared funds **and** goods shipped |
| Floor | No commission under example **US$500** goods value |

**Pros:** Easy to audit. **Cons:** Ignores grade mix and freight; incentivizes low-margin high-volume junk grades unless grade is locked.

### Option 2 — Tiered % of order value (recommended default)

| Monthly GMV (goods only, EXAMPLE) | Agent commission |
| --- | ---: |
| US$0 – US$4,999 | **10%** |
| US$5,000 – US$14,999 | **8%** |
| US$15,000 – US$39,999 | **6%** |
| US$40,000+ | **5%** + quarterly volume rebate **1%** of that quarter’s GMV |

**Pros:** Rewards scale; matches supplier “more orders, more savings / rebate” language. **Cons:** Needs monthly GMV reporting and dispute rules for returns/RMA credits.

### Option 3 — Category-weighted % (protects margin by SKU risk)

| Category (EXAMPLE weights) | Commission on that line’s goods value |
| --- | ---: |
| Screens (OLED / Soft OLED) | **6%** |
| Screens (Incell / TFT) | **8%** |
| Batteries | **7%** |
| Charging ports / flex / cameras / housings | **9%** |
| Tools & accessories | **10%** |

**Pros:** Higher % on fragmented small parts where agent work is high. **Cons:** Heavier reconciliation.

### Option 4 — Buy–sell markup (distributor mode)

| Element | Example rule |
| --- | --- |
| Target gross margin on landed cost | **18–25%** screens; **25–35%** small parts/tools |
| Landed cost | Goods + international freight + insurance + duties/VAT (if not recoverable) + expected defect allowance (**e.g. 1.5%** of goods) |
| Visible “list” vs “partner” price | Optional two-tier price list to repair shops vs sub-wholesalers |

**Pros:** Full control of customer relationship. **Cons:** Capital, FX, RMA inventory, and customs risk sit with ANGUTEK.

### Option 5 — Hybrid dropship + residual

| Stream | Example |
| --- | --- |
| Dropship orders fulfilled by supplier to end customer | **7%** of goods value |
| ANGUTEK stock / back-to-back wholesale | Buy–sell markup per Option 4 |
| Introduced account that later buys direct | Residual **3%** for **12 months**, then **0%** (or renegotiate exclusivity) |

---

## 3. Worked example (EXAMPLE NUMBERS ONLY)

### Scenario
- Customer: regional repair wholesaler in **EXAMPLE** destination.
- Incoterm on supplier PI: **FOB Shenzhen** (EXAMPLE).
- Basket (EXAMPLE quantities and unit prices — **not real quotes**):

| Line | Qty | Example unit (FOB) | Line goods value |
| --- | ---: | ---: | ---: |
| iPhone Soft OLED screens (mixed models) | 40 | US$28 | US$1,120 |
| Samsung Incell screens | 30 | US$12 | US$360 |
| Batteries mixed | 50 | US$6 | US$300 |
| Charging port flex mixed | 40 | US$2.50 | US$100 |
| Housings / cameras mix | 20 | US$8 | US$160 |
| Tools / accessories | 1 set basket | US$160 | US$160 |
| **Goods subtotal (FOB)** | | | **US$2,200** |
| Express freight (EXAMPLE) | | | US$180 |
| Estimated duties/taxes if DAP (EXAMPLE) | | | US$220 |
| **Illustrative landed if agent/customer pays DAP** | | | **US$2,600** |

Defect allowance held in pricing math (EXAMPLE): **1.5% × US$2,200 = US$33**.

### A) Pure commission — Option 2 tier (first month, GMV US$2,200)
- Tier: **10%** of goods value.
- Commission = **0.10 × US$2,200 = US$220**.
- Freight/duties usually **excluded** from commission base unless contract says otherwise.
- ANGUTEK cash in: **US$220** (after supplier pays commission invoice).  
- ANGUTEK does **not** fund the US$2,200 goods (EXAMPLE).

### B) Same basket — Option 3 category-weighted
| Line goods | Rate | Commission |
| ---: | ---: | ---: |
| Soft OLED US$1,120 | 6% | US$67.20 |
| Incell US$360 | 8% | US$28.80 |
| Batteries US$300 | 7% | US$21.00 |
| Flex US$100 | 9% | US$9.00 |
| Housings/cameras US$160 | 9% | US$14.40 |
| Tools US$160 | 10% | US$16.00 |
| **Total** | | **US$156.40** |

Lower than flat 10% here because screen-heavy mix uses lower screen %.

### C) Buy–sell — Option 4 (ANGUTEK takes title)
Assume ANGUTEK sells **DDP-like all-in** to customer at EXAMPLE **US$3,150** invoice.
- Landed cost EXAMPLE: goods 2,200 + freight 180 + duties 220 + defect allowance 33 = **US$2,633**.
- Gross profit EXAMPLE: 3,150 − 2,633 = **US$517** (~**19.6%** on landed; ~**16.4%** on sell price).
- Working capital needed before customer pays: ~**US$2,600** (EXAMPLE), plus FX buffer.

### D) Hybrid dropship — Option 5
- Supplier dropships screens+parts to customer; ANGUTEK earns **7% × US$2,200 = US$154**.
- Separately ANGUTEK buys a **US$800** tools/accessories stock lot and resells at **US$1,040** (30% markup EXAMPLE) → **US$240** gross.
- Month total EXAMPLE agency income: **154 + 240 = US$394** (different risk profiles per stream).

### E) Tier step-up (quarter view, EXAMPLE)
| Month | Goods GMV (EXAMPLE) | Tier rate | Commission |
| --- | ---: | ---: | ---: |
| 1 | US$2,200 | 10% | US$220 |
| 2 | US$9,000 | 8% | US$720 |
| 3 | US$18,500 | 6% | US$1,110 |
| **Quarter GMV** | **US$29,700** | | **US$2,050** |
| Quarterly rebate if threshold were US$40k | n/a this quarter | 1% | **US$0** |

---

## 4. Contract clauses to insist on (any option)

1. **Commission base** = goods value on PI, currency, and whether RMA credits reverse commission.  
2. **Trigger & timing** = e.g. net 15 days after shipment or after customer payment clears.  
3. **Territory / non-circumvention** = 12–24 month EXAMPLE protection on introduced accounts.  
4. **Grade lock** = SKU + grade code on every line; substitutions need written OK.  
5. **Incoterm** = who pays freight, insurance, duties; DDP only if supplier can actually clear.  
6. **Audit** = monthly shipment report (invoice #, customer code, goods value).  
7. **Exclusivity** = performance minimums (EXAMPLE: US$X GMV / quarter) or exclusivity lapses.  
8. **Marketing claims** = agent may not call aftermarket parts “original OEM Apple/Samsung.”

---

## 5. Practical recommendation for ANGUTEK phase 12

1. **Primary ask** to YEZONE / Cooperat: written **agency or rebate schedule** (map to Option 2 tiers).  
2. **Parallel ask** to HSY: **dropship fee or %** (Option 5) + buy–sell for stocked A-movers (Option 4).  
3. **Benchmark quotes** from FIZON / PRSPARES on the same 20-SKU basket to sanity-check FOB before promising end prices.  
4. Until an agency agreement exists, price end customers on **landed cost + Option 4 markup**, and treat any supplier “rebate” as upside, not committed GP.  
5. Keep all internal models labeled **EXAMPLE** until real PIs replace the figures in Section 3.

---

## 6. One-page cheat sheet

| If supplier offers… | Use model… | Example headline term |
| --- | --- | --- |
| Regional agency + rebates | Option 2 (+ exclusivity) | 10% → 5% tiers on goods GMV |
| Wholesale only, T/T | Option 4 | 18–25% gross on landed screens |
| Dropship support | Option 5 | 7% dropship + markup on own stock |
| Transparent sample path | Start Option 4 on trials | Prove grades, then negotiate Option 2 |

**Reminder:** Every dollar figure in this document is an **example for modeling only**, not a quote from any of the 15 suppliers.
