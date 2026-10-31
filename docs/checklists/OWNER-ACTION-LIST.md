# ANGUTEK™ — Owner action list (one sitting)

**Prepared:** 2026-10-31 ~15:05 (Asia/Dubai, UTC+4)  
**Purpose:** Every remaining item that needs **your** login, 2FA, approval, spend, or outreach send — in recommended order.  
**Agent work:** All no-login docs/specs/ADRs/templates for Phases 12–17 + products (§31–35) are prepared locally; nothing below was done by the agent.  
**Total estimated time:** ~2.5–3.5 hours if done in one session (excluding waiting on DNS/email verify).  
**Spend in this list:** **$0** (no purchases).

Do these in order. After each block, you can message the agent with “done: &lt;item id&gt;” so evidence can be verified.

---

## A. Security foundation (~25 min)

### A1. GitHub 2FA + org check — ~10–15 min

1. Sign in as GitHub user **`angutek`**.  
2. Settings → Password and authentication → enable **2FA** (authenticator app).  
3. Save recovery codes **offline only** (never paste into chat/git).  
4. Open https://github.com/angutek-hq — confirm you own/admin the org.  
5. Confirm repos `angutek-architecture` and `angutek-web` are under the org (finish any pending transfer).  
6. Optional: org Settings → require 2FA for members.

**Detail doc:** `repo-staging/angutek-architecture/docs/checklists/GITHUB-2FA-OWNER.md`

### A2. Cloudflare 2FA — ~5 min

1. Sign in to the Cloudflare account that holds `angutek.com`.  
2. Enable **2FA** on that account.  
3. Confirm you can still open Workers & Pages → **`angutek-web`**.

### A3. Mail 2FA (Zoho / Google as used) — ~5–10 min

1. Enable 2FA on Zoho for `admin@angutek.com`.  
2. Confirm 2FA on `Angutekai@gmail.com` (master/recovery).

---

## B. Cloudflare ownership migration (~20–40 min)

### B1. Move Cloudflare off TravelTrip gmail — ~15–30 min

**Why:** DNS + Pages must not depend on a non-ANGUTEK personal login.

1. Prefer **change account email** to `admin@angutek.com` and verify the email Cloudflare sends, **or** create ANGUTEK-owned Cloudflare account and transfer the zone (harder — export DNS first).  
2. Keep Zoho **MX/TXT** untouched.  
3. Keep Pages project `angutek-web` connected to `angutek-hq/angutek-web`.  
4. Test: https://angutek.com/ → 200; www → 301 to apex.

**Detail:** `docs/checklists/CLOUDFLARE-OWNER.md` (in architecture staging)

### B2. Enable DNSSEC — ~10 min

1. Cloudflare → `angutek.com` → DNS → DNSSEC → **Enable**.  
2. Copy DS values → add DS at your **registrar**.  
3. Confirm site still loads over HTTPS.

---

## C. Ship legal scrub + audit headers (~10–20 min)

### C1. Push/merge `audit-fixes-2026-10-31` → production — ~10–20 min

**Why:** Public site must not show ABDULLAH TRADING – F.Z.C; HSTS is on this branch locally.

1. From authorised `angutek` / org context only (not unrelated accounts; no agent `gh`).  
2. Push local branch `audit-fixes-2026-10-31` from `/workspace/angutek/angutek-web` (or upload equivalent commits).  
3. PR → merge to **`main`** → wait for Cloudflare Pages deploy.  
4. Verify footer scrub + `Strict-Transport-Security` header present.  
5. Reply with production commit SHA.

**Detail:** `docs/checklists/WEB-DEPLOY-OWNER.md`

---

## D. Search Console (~10–15 min)

### D1. Verify + submit sitemap

1. Google Search Console with ANGUTEK Google account.  
2. Verify `angutek.com` (DNS TXT already on zone).  
3. Submit sitemap: `https://angutek.com/sitemap.xml`.  
4. Tell agent when done.

**Detail:** `docs/checklists/SEARCH-CONSOLE-OWNER.md`

---

## E. Architecture repo upload (~15–30 min)

### E1. Upload local architecture staging to `angutek-hq/angutek-architecture`

1. Ensure transfer into org is complete.  
2. Push/upload local `main` from `/workspace/angutek/repo-staging/angutek-architecture` (contains Phase 12–17 docs, ADRs 0006–0007, product discovery packs).  
3. Confirm private repo; no secrets.

*(Agent did not push.)*

---

## F. Phase 12 validation outreach (~45–90 min)

### F1. Send first buyer outreach batch — ~30–60 min

1. Open `/workspace/angutek/phase12/OUTREACH-DRAFTS.md` + `TARGET-LIST.csv`.  
2. Personalize **5–10** emails.  
3. Send from **`admin@angutek.com` only**.  
4. Log every send in `INQUIRY-TRACKER.csv`.  

### F2. Contact 3–5 shortlisted suppliers — ~20–30 min

1. Use `SUPPLIER-SHORTLIST.md` (YEZONE, Cooperat, HSY, FIZON, PRSPARES).  
2. Ask MOQ / grades / shipping / agency or rebate terms (draft #3).  
3. Log responses.  
4. Update `WEEKLY-SCORECARD.md` (Week 1).

**Detail:** `docs/checklists/OUTREACH-OWNER.md`  
**Do not** buy inventory or run paid ads.

---

## G. Optional same sitting (~30–60 min) — Phase 9 social

Skipped by agents. If you want it now:

1. Create company profiles with display name **ANGUTEK**, site https://angutek.com, frozen logo assets.  
2. Handle `@ANGUTEK` or closest available.  
3. No ®, no fake claims.

**Detail:** `docs/checklists/PHASE9-SOCIAL-OWNER.md`

---

## H. Not in this sitting (later / gated)

| Item | Why later |
|------|-----------|
| Trademark filing | Paid fees + legal choice (research already in repo) |
| Payment provider signup | Needs ADR when money flows; framework ready |
| Azure / paid AI for Flowora | Deferred; discovery pack ready |
| Marketplace engineering | Prep pack only until capital + ADR |
| Analytics JS on site | ADR-0007 deferred |
| Any paid Cloudflare/GitHub plan | Not required |

---

## Quick order card (print this)

1. GitHub 2FA + org/repos check  
2. Cloudflare 2FA  
3. Mail 2FA  
4. Cloudflare email/account migration off TravelTrip gmail  
5. DNSSEC (+ registrar DS)  
6. Merge/deploy `audit-fixes-2026-10-31`  
7. Search Console verify + sitemap  
8. Upload architecture staging to org  
9. Send outreach batch + supplier intros; log tracker  
10. (Optional) Social accounts  

**After the sitting:** tell the agent what finished; agent will re-verify live headers/DNS/Search evidence and update CURRENT-STATUS.
