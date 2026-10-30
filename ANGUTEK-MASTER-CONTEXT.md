# ANGUTEK™ Master Context

**Document type:** Constitution / project memory  
**Brand:** ANGUTEK™  
**Legal entity:** ABDULLAH TRADING – F.Z.C  
**Domain:** angutek.com  
**Tagline:** Adapt. Endure. Evolve.  
**Last reviewed:** 2026-10-31 (Asia/Dubai, UTC+4)

This document is the non-negotiable context for all ANGUTEK work. Agents and humans must follow it.

---

## 1. What ANGUTEK is

ANGUTEK™ is the **master brand** for an **international** technology and digital-commerce business under ABDULLAH TRADING – F.Z.C.

### Products / ecosystem (current direction)

| Area | Description |
|------|-------------|
| **ANGUTEK Mobile** | Mobile / handset-related trading and related services |
| **Wholesale parts** | Commission-based China wholesale of mobile parts, displays, tools, and accessories |
| **Flowora AI** | AI product line under the ANGUTEK master brand |
| **Future platform** | Multi-vendor wholesale platform with door-to-door delivery (planned) |

Do **not** invent products, rename brands, or merge identities without an explicit owner decision and an ADR where technical structure changes.

---

## 2. Brand identity (locked)

| Element | Value |
|---------|-------|
| Wordmark | ANGUTEK |
| Trademark notice | **™** only until registered (never ® until registration evidence exists) |
| Tagline | Adapt. Endure. Evolve. |
| Navy | `#071A33` |
| Blue | `#087BFF` |
| White | `#FFFFFF` |
| Black | `#000000` |
| Master logo | Arrow-A + wordmark — **Master Logo Kit v1.0 FROZEN** (see `brand/ANGUTEK-Master-Logo-v1.0/` and ADR-0001) |

No personal founder biography is required in public materials. Keep public copy professional and product-focused.

---

## 3. Architecture direction (v1.0)

See `docs/architecture/ARCHITECTURE-v1.0.md`.

Summary:

- **Cloudflare** — DNS, edge, and Pages (primary public edge).
- **GitHub organisation `angutek-hq`** — source control and this architecture repo.
- **Azure / Cloudflare Workers or other backend** — only when a verified operational need justifies it.
- Significant technical changes require an **ADR** before implementation.
- Do not redesign architecture v1.0 casually.

---

## 4. Cost and evidence rules

1. **Zero-cost first.** Prefer free tiers and free accounts.
2. **Nothing paid** without explicit owner approval for that spend.
3. Never claim **VERIFIED** or **LIVE** without evidence listed in `docs/evidence/EVIDENCE-REGISTER.md` (or an equivalent dated proof linked from Current Status).
4. Status labels: **VERIFIED** (with evidence), **PENDING**, **OWNER-REPORTED**, **BLOCKED**, **DEFERRED**.

---

## 5. Security and secrets

- No passwords, API tokens, private keys, session cookies, or recovery codes in this repository (or any commit message / issue / PR).
- Owner is the **final approver** for security-sensitive and irreversible actions.
- 2FA on critical accounts is required; enablement may still be **PENDING** — track in Current Status and Evidence Register.
- See `docs/security/SECURITY-POLICY.md`.

---

## 6. Email policy

| Role | Address |
|------|---------|
| Master / recovery | `Angutekai@gmail.com` |
| Public / professional | `admin@angutek.com` |

See ADR-0003. Do not invent additional “official” emails without owner decision.

---

## 7. GitHub

| Item | Value |
|------|-------|
| Owner user account | `angutek` (name `angutek` held by user account) |
| Organisation | `angutek-hq` — https://github.com/angutek-hq |
| This repository | `angutek-hq/angutek-architecture` (private) |

See ADR-0002.

---

## 8. Agent behaviour

Any AI agent working on ANGUTEK must follow `AGENTS.md`, including the mandatory end-of-task report format.

---

## 9. Out of scope for this repository

- Secrets and credentials.
- Personal legal identifiers beyond the legal entity name ABDULLAH TRADING – F.Z.C (no licence numbers, addresses, or shareholder/manager personal details in this repo).
- Unrelated brands’ private operational data.

---

*© 2026 ANGUTEK™. ANGUTEK™ is a trademark of ABDULLAH TRADING – F.Z.C. All rights reserved.*
