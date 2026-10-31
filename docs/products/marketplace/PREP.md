# Future multi-vendor wholesale marketplace — preparation pack

**Mission:** §35  
**Status:** PREP ONLY — **do not begin full marketplace engineering**  
**Last updated:** 2026-10-31 14:50 (Asia/Dubai)  
**Cost:** $0

## Intent (Master Context)

Later-phase **multi-vendor wholesale platform** with door-to-door delivery ambition. Strategic destination — not first revenue vehicle (ADR-0005).

## Definitions to complete before architecture + MVP

### 1. Seller model

- Who can sell (vetted wholesalers only vs open)?  
- Onboarding KYC / business licence checks  
- Grade taxonomy enforcement  
- Commission / subscription / listing fees  
- Territory and exclusivity rules  

### 2. Buyer model

- Trade-only accounts vs public retail  
- Credit terms vs prepaid  
- MOQ rules per category  

### 3. Product catalogue

- Category tree (align with /parts/ as seed)  
- SKU identity (brand/model/grade)  
- Media rules (no stolen images)  
- Availability: real stock vs lead-time offers only  

### 4. Order lifecycle

```
Browse → RFQ/Cart → Confirm → Pay → Fulfil → Deliver → Complete → Review/Dispute
```

Document state machine before coding.

### 5. Payment model

- Escrow vs direct  
- Currencies (USD / AED / other)  
- Payout schedule to sellers  
- See `PAYMENTS-EVALUATION.md` — separate ADR when choosing provider  

### 6. Commission structure

- Platform take rate target (industry often ≤5% B2B — validate)  
- Who pays shipping  
- Chargebacks / refunds impact  

### 7. Fulfilment

- Seller-shipped vs ANGUTEK consolidated  
- Door-to-door / DDP promises — only with evidenced partners  
- Customs responsibility matrix  

### 8. Returns / refunds / disputes

- RMA windows by grade  
- Evidence (photos/video)  
- Arbitration path  

### 9. Identity

- Customer accounts ADR (Mission §36) before shared login  

### 10. Fraud controls

- Velocity limits, device/IP signals, manual review queues  
- Sanctioned-party screening where required  

### 11. Data model (logical — not implemented)

Entities (draft): User, Organisation, SellerProfile, Listing, Offer, Order, OrderLine, Shipment, Payment, Payout, Dispute, GradeDefinition.

### 12. Security

- Secrets outside git  
- PCI scope minimisation (hosted checkout)  
- Audit logs  
- Backup/restore demonstrated before claiming reliability  

### 13. Legal / compliance

- UAE entity obligations  
- Cross-border consumer vs B2B rules  
- Trademark / brand use by sellers  
- **LEGAL REVIEW REQUIRED** before launch claims  

## Phased approach (when unlocked)

| Phase | Outcome |
|-------|---------|
| M0 | This prep complete + owner capital thesis |
| M1 | Architecture ADR + threat model |
| M2 | Manual multi-vendor ops (spreadsheet + Parts MVP) proving liquidity |
| M3 | Thin software MVP (catalogue + order states) on free/cheap stack |
| M4 | Payments + payouts |
| M5 | Scale / door-to-door network |

## Explicit non-actions now

- No marketplace repo scaffold required for “completeness.”  
- No fake seller seed data on angutek.com.  
- No paid cloud for marketplace.
