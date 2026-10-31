# ANGUTEK™ Operations Baseline

**Status:** Adopted (Phase 10)  
**Last updated:** 2026-10-31 08:05 (Asia/Dubai, UTC+4)  
**Cost:** $0  
**Scope:** Production static site `https://angutek.com/` (Cloudflare Pages project `angutek-web`)

Related: ADR-0004 (hosting), Security Policy, Evidence Register, Roadmap.

---

## 1. System overview

| Item | Value |
|------|-------|
| Public site | `https://angutek.com/` (canonical apex) |
| www | `https://www.angutek.com/` → **301** to apex |
| Hosting | Cloudflare Pages, project **`angutek-web`** (free) |
| Source repo | Private GitHub `angutek-hq/angutek-web` (Git-connected; production branch `main`) |
| Production commit (brief) | `main` @ `68c3eb6` |
| Local working clone | `/workspace/angutek/angutek-web` (box; treat as secondary copy — GitHub is source of truth) |
| Architecture repo | `angutek-hq/angutek-architecture` (local staging: `/workspace/angutek/repo-staging/angutek-architecture`) |
| Mail | Zoho Mail for `@angutek.com` (MX/SPF/DKIM/DMARC) |
| Search | Google Search Console verified for `angutek.com` |
| Secrets | **None** in repos, health log, or this document |

Box limitation: plain `http://` probes from this environment may return **500**. Always use **HTTPS** for health checks.

---

## 2. Monitoring

### 2.1 Routine (zero-cost)

A **6-hourly** health-check routine runs against production and:

1. Appends a line to `/workspace/angutek/ops/health-log.md`
2. **Alerts the owner only on failure** (no noise on PASS)

### 2.2 Checks (required)

| Check | Pass criteria |
|-------|----------------|
| Apex HTTPS | `GET https://angutek.com/` → **200** |
| www HTTPS | `GET https://www.angutek.com/` → **301** with `Location: https://angutek.com/` |
| TLS validity | Certificate not expired; **>14 days** remaining |
| Contact mailto | Site exposes `mailto:admin@angutek.com` (typically `/contact/`) |

### 2.3 Baseline extras (recorded on first / periodic deep checks)

- TLS **notBefore / notAfter** (expiry date) and days remaining  
- Response times (`time_total`, TTFB/`time_starttransfer`) for apex, www, pages.dev, contact  
- Security response headers inventory (present / absent)  
- Optional: `https://angutek-web.pages.dev/` → 200 (origin Pages URL)

### 2.4 Baseline result — 2026-10-31 08:04:23 Asia/Dubai (UTC+4)

| Metric | Result |
|--------|--------|
| Overall | **PASS** |
| Apex | 200; total ≈ 360 ms |
| www | 301 → `https://angutek.com/`; total ≈ 317 ms |
| pages.dev | 200; total ≈ 320 ms |
| Contact | 200; `mailto:admin@angutek.com`; total ≈ 359 ms |
| TLS | CN=`angutek.com`; issuer=Google Trust Services **WE1**; notBefore=2026-10-31 02:34:29 GMT; **notAfter=2027-01-29 03:34:26 GMT**; **89 days** remaining |
| Headers PRESENT | `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, `Cross-Origin-Opener-Policy: same-origin` |
| Headers ABSENT (live as of 2026-10-31 13:29) | `Strict-Transport-Security` (**HSTS off** on live). Local fix on `audit-fixes-2026-10-31` `_headers` (`max-age=31536000`, no preload) — pending merge/deploy. |

Log path: `/workspace/angutek/ops/health-log.md`

### 2.5 What is not monitored (yet)

- No paid APM / error SaaS  
- No synthetic multi-region probes beyond the box routine  
- No application backend (static site only)  
- Cost: always $0; no billing alerts required while free-tier only  

---

## 3. Incident response (lightweight)

Static site — keep response proportional.

| Severity | Examples | Action |
|----------|----------|--------|
| P1 — site down / wrong content | Apex non-200; www not redirecting; TLS broken; defacement | Rollback Pages deployment (below); verify DNS; notify owner |
| P2 — degraded | Slow TTFB; intermittent 5xx; mail delivery issues | Confirm Cloudflare status; check recent deploy; owner if mail/DNS |
| P3 — hygiene | HSTS/DNSSEC still off; header drift; Search Console warnings | Log; schedule change via change management |

**Steps (P1):**

1. Confirm with HTTPS checks (not HTTP from box).  
2. Check Cloudflare Pages → Deployments for last known-good.  
3. **Rollback** to previous successful production deployment (see §4).  
4. If rollback insufficient: verify custom domains still bound; verify CNAME `@` / `www` → `angutek-web.pages.dev` (proxied).  
5. Record outcome in health log + Evidence Register when significant.  
6. Owner approval required before irreversible DNS or account ownership changes.

**Secret exposure:** follow Security Policy — stop, rotate (owner), never commit secrets; history rewrite only with owner approval.

---

## 4. Rollback (Cloudflare Pages)

GitHub `main` auto-deploys to production. To undo a bad release **without spending money**:

1. Cloudflare Dashboard → **Workers & Pages** → project **`angutek-web`** → **Deployments**.  
2. Open the last **Successful** production deployment known-good.  
3. Use **Rollback to this deployment** (or equivalent “Retry / Rollback” control).  
4. Re-run health checks (apex 200, www 301, TLS, mailto).  
5. Optionally fix `main` with a forward-fix commit after owner review (preferred long-term over leaving Git and Pages diverged).

**Full revert (DNS-level, rare):** remove custom domains `angutek.com` / `www.angutek.com` from the Pages project and restore prior DNS — **owner approval required**. Prefer Pages rollback first.

---

## 5. Backups and recovery

### 5.1 Source of truth

| Asset | Source of truth | Local / secondary |
|-------|-----------------|-------------------|
| Site source | GitHub `angutek-hq/angutek-web` | Clone: `/workspace/angutek/angutek-web` |
| Architecture / ops docs | GitHub `angutek-hq/angutek-architecture` | Staging: `/workspace/angutek/repo-staging/angutek-architecture` |
| Brand kit | Architecture repo `brand/` + evidence hashes | Box copies under `/workspace/angutek/brand*` |
| DNS / TLS | Cloudflare (config) + public DNS | This inventory (§7); TLS auto-renewed by Cloudflare |
| Mail | Zoho Mail | MX/SPF/DKIM/DMARC public DNS only in inventory |

**No customer database** in V1 — no DB backup cycle yet.

### 5.2 Backup policy (current)

- Git history on GitHub **is** the backup for code and docs.  
- Keep the local clones above in sync after accepted merges (pull; do not force-push).  
- Health log lives on the shared box at `/workspace/angutek/ops/health-log.md` (operational, not secret).  
- A backup is not considered reliable until restore is demonstrated (Mission §40).

### 5.3 Recovery steps (site)

1. Confirm GitHub `angutek-hq/angutek-web` `main` contains the desired tree.  
2. If Pages is broken but Git is good: trigger a fresh production deploy from `main`, or rollback to a prior Pages deployment.  
3. If GitHub is unavailable: rebuild from local clone `/workspace/angutek/angutek-web` into a new Pages project / reconnect Git **after owner approval**.  
4. Re-bind custom domains; confirm CNAME `@` and `www` → `angutek-web.pages.dev` (proxied).  
5. Verify: apex 200, www 301, TLS >14d, mailto, Search Console still verifies.  
6. Document in Evidence Register.

### 5.4 Recovery steps (DNS / mail)

1. Restore records from §7 inventory (names/types/targets only — no secrets).  
2. Do **not** delete Zoho MX/TXT while restoring web CNAMEs.  
3. After changes, wait for TTL/propagation; re-check DoH/public DNS + HTTPS probes.  
4. Owner must approve registrar/NS or account-ownership moves.

### 5.5 Restoration testing

At least once after any major DNS or hosting change: restore or redeploy from Git to a preview, then compare to production checks. Record date in Evidence when done.

---

## 6. Change management

Aligned with Mission §42 and AGENTS.md.

### 6.1 Standard web change path

```
branch → Cloudflare Pages preview URL → review (agents + evidence)
  → owner approval → merge to main → production auto-deploy → health check
```

1. Create a feature branch off `main` in `angutek-hq/angutek-web`.  
2. Push branch → Pages **preview** deployment (Git-connected).  
3. Review: content, CSP/headers, mobile/desktop, mailto, no secrets.  
4. **Owner approval** required before merge to `main` for production-visible changes.  
5. Merge to `main` → production deploy.  
6. Run health checks; append health log; update Current Status / Evidence if milestone.

### 6.2 ADR required before

- Primary hosting provider change  
- Database / identity / payment / backend architecture  
- DNS ownership or registrar move  
- Customer-data boundary changes  
- Deployment architecture changes  
- Master-brand architecture changes  

Do not silently rewrite architecture.

### 6.3 Documentation duty (Mission §41)

After significant milestones update:

- `ANGUTEK-MASTER-CONTEXT.md`  
- `CURRENT-STATUS.md`  
- `AGENTS.md` (if agent rules change)  
- Architecture docs / ADRs / Evidence Register / Security Policy / Roadmap  

---

## 7. DNS record inventory (no secrets)

Public DNS as observed 2026-10-31 via Cloudflare DNS-over-HTTPS. Cloudflare **proxied** CNAMEs are flattened at the edge (public answers show A/AAAA).

### 7.1 Nameservers

| Type | Value |
|------|-------|
| NS | `eve.ns.cloudflare.com` |
| NS | `ishaan.ns.cloudflare.com` |

### 7.2 Web (Cloudflare zone config / intent)

| Name | Type (zone) | Target / notes |
|------|-------------|----------------|
| `@` (apex) | CNAME (proxied) | `angutek-web.pages.dev` — public resolution flattens to Cloudflare anycast A/AAAA |
| `www` | CNAME (proxied) | `angutek-web.pages.dev` — same; HTTPS 301 → `https://angutek.com/` via redirect rule |
| Pages origin | — | `https://angutek-web.pages.dev/` |

Observed apex/www A (anycast, may change): `172.67.186.9`, `104.21.88.162` (+ corresponding AAAA under `2606:4700:...`).

### 7.3 Mail (Zoho)

| Name | Type | Value / notes |
|------|------|----------------|
| `@` | MX 10 | `mx.zoho.com` |
| `@` | MX 20 | `mx2.zoho.com` |
| `@` | MX 50 | `mx3.zoho.com` |
| `@` | TXT (SPF) | `v=spf1 include:zohomail.com ~all` |
| `zoho._domainkey` | TXT (DKIM) | Present (`v=DKIM1; k=rsa; …`) — public key by design; do not store private keys here |
| `_dmarc` | TXT | `v=DMARC1; p=none; rua=mailto:admin@angutek.com` |
| `@` | TXT | `zoho-verification=…` (Zoho domain verify) |

### 7.4 Other public TXT

| Name | Type | Notes |
|------|------|-------|
| `@` | TXT | Google Search Console site verification (`google-site-verification=…`) |

### 7.5 Not present (open risks)

| Control | State |
|---------|-------|
| DS / DNSKEY | **None** → **DNSSEC off** |
| CAA | None |
| HSTS header | **Absent** on apex responses |

---

## 8. Open risks

| Risk | Severity | Mitigation / next |
|------|----------|-------------------|
| Cloudflare account owned by non-ANGUTEK email (TravelTrip gmail) | High (ownership) | Migrate zone/Pages to ANGUTEK-owned Cloudflare account (`admin@angutek.com` / org policy); owner action |
| HSTS not enabled | Medium | Enable carefully (preload only after www+apex HTTPS solid); owner approval |
| DNSSEC off (no DS at registrar) | Medium | Enable in Cloudflare DNSSEC + add DS at registrar; owner approval |
| GitHub / Cloudflare 2FA | High if unset | Owner enables 2FA (Security Policy; Evidence E-SEC-01) |
| Local clone may lag GitHub `main` | Low | Pull after merges; never treat stale local as production truth |
| DMARC `p=none` | Low | Tighten to `quarantine`/`reject` after mail flow confirmed |
| Health log only on shared box | Low | Acceptable at $0; optional mirror into architecture ops later |

---

## 9. Cost

**$0.** Cloudflare Pages free, Cloudflare DNS free, Zoho free tier as configured, GitHub free org/private as configured, Search Console free, health routine on existing box — no paid monitors.

---

## 10. References

- ADR-0004 — Host ANGUTEK.com on Cloudflare Pages  
- `docs/security/SECURITY-POLICY.md`  
- `docs/evidence/EVIDENCE-REGISTER.md`  
- Production evidence: `/workspace/angutek/angutek-web-evidence/PRODUCTION-RELEASE-2026-10-31.md`  
- Health log: `/workspace/angutek/ops/health-log.md`  
- Mission handoff §§39–42 (Operations, Backup and Recovery, Documentation, Change Management)
