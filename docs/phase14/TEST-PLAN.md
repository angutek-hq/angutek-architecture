# Phase 14 — MVP test plan (manual, zero-cost)

**Last updated:** 2026-10-31 14:45 (Asia/Dubai)

## 1. Site regression (run before declaring launch)

```bash
# From a machine with HTTPS egress
for p in / /about/ /story/ /ecosystem/ /parts/ /contact/ /privacy/ /terms/; do
  code=$(curl -sS -o /dev/null -w '%{http_code}' "https://angutek.com$p")
  echo "$p $code"
done
curl -sSI https://www.angutek.com/ | head -5
curl -sS https://angutek.com/sitemap.xml | head -20
curl -sS https://angutek.com/robots.txt
```

Expected: all listed paths **200**; www **301** → apex; sitemap/robots 200.

## 2. Content integrity

- Grep public HTML: no `ABDULLAH`, `F.Z.C`, `master brand`, phone numbers, licence IDs, personal names.
- No ® on ANGUTEK.
- No claims of live marketplace, fake customers, fake inventory.

## 3. Inquiry dry-run (owner)

1. Send a test mailto from /parts/ to admin@angutek.com (self).  
2. Log in tracker as `test`.  
3. Reply using playbook; mark closed-test.  
4. Confirm no secrets stored in git.

## 4. Quote dry-run

1. Fill QUOTE-PROPOSAL.md with clearly marked EXAMPLE numbers.  
2. Do **not** send to a real buyer until supplier-confirmed figures exist.

## 5. Record

Append results to Evidence Register (new ID e.g. E-P14-LAUNCH-01) when actually executed.
