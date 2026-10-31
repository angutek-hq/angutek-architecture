# Owner checklist — Deploy audit-fixes branch to production

**Cost:** $0  
**Time estimate:** 10–20 min  
**Branch (local):** `audit-fixes-2026-10-31` in `/workspace/angutek/angutek-web`  
**Why:** Legal-entity scrub + HSTS/headers/a11y audit fixes — **live may still lag until merge**

## Steps

1. On an authorised ANGUTEK machine/account (`angutek` / org), add remote for `angutek-hq/angutek-web` if needed.  
2. Push branch `audit-fixes-2026-10-31` (do **not** use unrelated personal accounts).  
3. Open PR → merge to `main` (Pages auto-deploy).  
4. Wait for Cloudflare Pages production deploy success.  
5. Verify:  
   - https://angutek.com/ footer has **no** ABDULLAH / F.Z.C  
   - `curl -sI https://angutek.com/ | grep -i strict-transport` shows HSTS  
   - /parts/ still 200; mailto intact  
6. Notify agent with production commit SHA for Evidence update.
