# Owner checklist — Cloudflare account & DNS hardening

**Cost:** $0  
**Time estimate (whole list):** 25–40 min  
**Last updated:** 2026-10-31 15:00 (Asia/Dubai)

## 1. Migrate Cloudflare off TravelTrip gmail (ownership)

**Why:** Production DNS/Pages must sit under ANGUTEK-controlled login (`admin@angutek.com` / Angutekai recovery policy).

**Steps (exact):**

1. Sign in to Cloudflare with the account that currently holds `angutek.com`.  
2. Confirm zone `angutek.com` and Pages project `angutek-web` are listed.  
3. Preferred path (pick one — do not invent credentials into chat):  
   - **A.** Change account email to `admin@angutek.com` (Cloudflare profile → email) and complete verification mail, **or**  
   - **B.** Create/use an ANGUTEK-owned Cloudflare account and **transfer domain/zone** + re-connect Pages Git deploy (more steps; dump DNS inventory first — see OPERATIONS-BASELINE §7).  
4. Ensure recovery still includes `Angutekai@gmail.com` per ADR-0003 where Cloudflare allows.  
5. Enable **2FA** on the Cloudflare account.  
6. Verify Pages still serves https://angutek.com/ (200) and www → apex 301.  
7. Tell the agent: “Cloudflare migrated” + which path (A/B) — agent will re-verify DNS/HTTPS.

**Do not** delete Zoho MX/TXT while moving.

## 2. Enable DNSSEC

1. Cloudflare → domain `angutek.com` → DNS → DNSSEC → Enable.  
2. Copy **DS** record values Cloudflare shows.  
3. At the **registrar** (where you bought the domain), add the DS record.  
4. Wait for propagation; confirm DS appears in public DNS.  
5. Re-check site HTTPS still works.

## 3. Confirm HSTS after deploy

After `audit-fixes-2026-10-31` (or successor) is on production `main`:

1. `curl -sI https://angutek.com/ | grep -i strict-transport`  
2. Expect `Strict-Transport-Security` with max-age (no preload unless intentionally queued later).

## 4. Email Address Obfuscation

If mailto shows “[email protected]” again: Cloudflare → Scrape Shield → **Email Address Obfuscation → Off** (conflicts with strict CSP).
