# Phase 12 — Inquiry handling playbook

**Audience:** Owner / authorised agent after owner approval  
**Channel:** `admin@angutek.com` (mailto from https://angutek.com/parts/ and /contact/)  
**Cost:** $0  
**Last updated:** 2026-10-31 14:40 (Asia/Dubai)

---

## 1. Intake (same day if possible)

1. Read the inquiry; do **not** promise stock, grades, or delivery times you cannot evidence.
2. Log a new row in `INQUIRY-TRACKER.csv`: date, source, company, contact, category, volume hint, status=`new`.
3. Classify: **qualified** / **unqualified** / **spam** (see VALIDATION-CRITERIA.md).
4. Acknowledge within **1 business day** (Asia/Dubai) with a professional reply.

## 2. First reply (template — personalize)

Subject: Re: Your ANGUTEK™ parts inquiry

Body outline:
- Thank them; confirm you received category + volume notes.
- Clarify ANGUTEK role: **B2B sourcing / commission agent** (no fake “in-stock warehouse” claims).
- Ask: destination country, preferred grades (OEM / aftermarket tiers), target MOQ, Incoterm preference, timeline.
- Offer next step: supplier shortlist options + indicative lead time **after** supplier confirmation.
- Sign as ANGUTEK™ · admin@angutek.com · https://angutek.com

## 3. Qualification → quote path

| If… | Then… |
|-----|--------|
| Qualified + volume clear | Request 1–2 shortlisted suppliers for that category (no paid order yet) |
| Qualified but vague | Send clarifying questions once; mark `needs-info` |
| Consumer / single unit | Politely decline or redirect; mark unqualified |
| Spam | Mark spam; do not engage |

## 4. Logging

Update tracker on every touch: date, channel, summary, next action, owner.  
Never paste passwords, payment credentials, or private IDs into the CSV or git.

## 5. Escalation

- Legal / customs / regulated goods: pause; owner decision.
- Request to hold inventory or pay deposit: **owner approval** before any commitment.
- First paid deal: follow Phase 13 MVP ops + Phase 15 revenue templates; payments ADR still required before locking a provider.
