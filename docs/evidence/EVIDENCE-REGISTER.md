# ANGUTEK™ Evidence Register

**Rule:** Mark **VERIFIED** only when evidence is listed below and still applicable. Otherwise use **PENDING** or **OWNER-REPORTED**.  
**Timezone:** Asia/Dubai (UTC+4)  
**Last updated:** 2026-10-31 15:10 (Asia/Dubai)

---

## E-GH-USER-01 — GitHub user `angutek`

| Field | Value |
|-------|-------|
| Status | **OWNER-REPORTED / prior-session verified notes** — treat profile set as evidenced in prior work; re-verify on next GitHub session |
| Claim | User `angutek` exists; profile name ANGUTEK; avatar official logo; bio/URL set toward angutek.com |
| Evidence | Prior session notes 2026-10-30 (profile avatar/name/bio/URL). URL: https://github.com/angutek |
| Not claimed | Org ownership of all repos until transfer verified |

## E-GH-ORG-01 — GitHub organisation `angutek-hq`

| Field | Value |
|-------|-------|
| Status | **OWNER-REPORTED** (created 2026-10-31) |
| Claim | Org `angutek-hq` created on GitHub Free plan |
| Evidence listed | URL https://github.com/angutek-hq ; created 2026-10-31; free plan; reason: name `angutek` held by owner user account (ADR-0002) |
| VERIFIED? | **No** until an agent re-opens the org page this session with screenshot/API proof attached. Keep **OWNER-REPORTED** for now. |

## E-GH-REPO-01 — `angutek-architecture` transfer

| Field | Value |
|-------|-------|
| Status | **PENDING** verification |
| Claim | Transfer of private repo `angutek-architecture` into `angutek-hq` initiated |
| Evidence listed | Initiated **2026-10-31 00:38 Asia/Dubai**; destination `angutek-hq/angutek-architecture` |
| VERIFIED? | **No** — pending verification that the org owns the repo |

## E-LOGO-01 — Master Logo Kit v1.0 hashes

| Field | Value |
|-------|-------|
| Status | **VERIFIED** (local file hashes) |
| Claim | 16 final logo files frozen in `brand/ANGUTEK-Master-Logo-v1.0/` |
| Evidence | SHA-256 of each file (also in brand README): |

```
3e886e6acb20a8756befa6d77a58ed783a30479c278b91d0324e6e9376c9437f  angutek-logo-dark.svg
3e886e6acb20a8756befa6d77a58ed783a30479c278b91d0324e6e9376c9437f  angutek-logo.svg
3f87dba13bf6aee2b1b35bf6cdc85bce786e1d91195dcb226d421272d512ee20  angutek-mono-black.svg
a2462b7fd0ffba298333e3cd0078959e6d96cbf4c0bf94a23bdc478a34096927  angutek-mono-white.svg
bfe9c99515882d4aeae57a67f18824f349b463d3bac5f03d79c42fe88c43e79f  angutek-symbol-white.svg
db88bc0f8f2c17932dc69242894303cd68dfe3a7937dd29d42a9caf4372e8842  angutek-symbol.svg
28729bc43856c6ccd623ecf4b1c4baa33781d5c2db9cd507ac282a33f672bace  apple-touch-icon.png
2a804c713abe15ed18c5e76fe943b31c1078fbc9ee9444109422689e703706cd  favicon-16.png
17be00b3a6e20c2f5d2feb774d29cf358dbcbdc8e4ee4af5325e448667c49e66  favicon-32.png
e6161442d597e6cc02384276c9e630a588b9e92f115ec986bf594dc4e9956fd6  favicon.ico
db88bc0f8f2c17932dc69242894303cd68dfe3a7937dd29d42a9caf4372e8842  favicon.svg
3808b14e2842df3bff052771d7c0d53d2b0757cb878bfd0847471162611080bf  icon-192.png
a03653795619b6c589e3d96dccbad7aaaa9225bd13672661121bf3438235c538  icon-512.png
7252420f356d639ee857952f5a7457c12025810bf6939bacde3b6c203e624cbd  og-image.png
703232e5f6099f72429bdfff35655a2f315a8d557ca17fdbf86885ac0f9e60a7  preview.png
9bfaa9a7a022d65991032b939639d25bb359aa62190ad93ebf990f5ef343ac3b  profile-1024.png
```

| Kit zip (workspace) | SHA-256 `583d68f2f00f5afcfe17b11d3069b98c9d74e69fc14f903cef333d918ef8bd0f` for `ANGUTEK-Logo-Kit.zip` (source archive; not necessarily committed) |

## E-CF-01 — Cloudflare account / email

| Field | Value |
|-------|-------|
| Status | **OWNER-REPORTED** complete for account control of `angutek.com`; email change **PENDING** |
| Claim | Cloudflare holds DNS for angutek.com; intended login/email `admin@angutek.com` |
| Evidence | Owner-reported. Email change to `admin@angutek.com` **PENDING / unverified** |
| VERIFIED? | **No** for email change |

## E-DNS-01 — Domain `angutek.com` and A record

| Field | Value |
|-------|-------|
| Status | Domain **VERIFIED** on Cloudflare (2026-10-31) |
| Claim | Domain `angutek.com` on Cloudflare DNS; apex+www CNAME → `angutek-web.pages.dev` (proxied); old A removed |
| Evidence | Live HTTPS 200; www 301→apex; DoH NS `eve`/`ishaan`.ns.cloudflare.com; A/AAAA are Cloudflare anycast. **No DS** → DNSSEC still off. |
| VERIFIED? | A record **not** verified as published |

## E-EMAIL-01 — Email policy addresses

| Field | Value |
|-------|-------|
| Status | Policy **VERIFIED** as owner decision (ADR-0003); mailbox 2FA/access checks may remain PENDING |
| Claim | Master/recovery `Angutekai@gmail.com`; public `admin@angutek.com` |
| Evidence | Owner decision 2026-10-30; ADR-0003 |

## E-SEC-01 — 2FA foundation

| Field | Value |
|-------|-------|
| Status | **PENDING** |
| Claim | 2FA enabled on critical ANGUTEK accounts |
| Evidence | None yet |
| VERIFIED? | **No** |

## E-ARCH-01 — Architecture staging tree

| Field | Value |
|-------|-------|
| Status | **VERIFIED** local-only |
| Claim | Complete staging tree prepared at `/workspace/angutek/repo-staging/angutek-architecture/` on 2026-10-31 |
| Evidence | Local filesystem tree; secrets scan clean (this session) |
| Not claimed | Remote GitHub contents until upload/push evidenced |

---

### How to upgrade a row to VERIFIED

Attach dated proof: screenshot path, `gh` API JSON excerpt (no tokens), DNS query output, or commit SHA on the org repo — then change Status to **VERIFIED** and cite the proof path here.

## E-WEB-LIVE-01 — ANGUTEK.com production release

| Field | Value |
|-------|-------|
| Status | **VERIFIED** (live curl/openssl checks 2026-10-31 ~07:40 Asia/Dubai) |
| Claim | angutek.com LIVE on Cloudflare Pages `angutek-web`, repo `angutek-hq/angutek-web` main `b1a7bbd`, went live 2026-10-31 07:33 (UTC+4) |
| Evidence | `/workspace/angutek/angutek-web-evidence/PRODUCTION-RELEASE-2026-10-31.md`; ADR-0004 |
| Results | 7 V1 pages 200; /nope 404; www→apex 301; TLS Google Trust Services WE1, expires 2027-01-29; sitemap/robots/og-image 200; release gate §26 all PASS |
| Open defect (historical) | Contact mailto obfuscation — previously fixed/owner-configured; re-check after next deploy |
| Not claimed (as of live audit 13:29) | DNSSEC (no DS); HSTS absent on live until `_headers` deploy; Search Console submit may still be pending |
| Follow-up | Local branch `audit-fixes-2026-10-31` adds HSTS + legal scrub — **not pushed** (E-WEB-AUDIT-01) |

## E-WEB-AUDIT-01 — Full audit + legal scrub (local branch)

| Field | Value |
|-------|-------|
| Status | **VERIFIED** local; live deploy **PENDING** |
| Claim | Legal entity scrub + HSTS/audit fixes on branch `audit-fixes-2026-10-31` |
| Evidence | Commits `abcf71f`, `ff0fce6`; `/workspace/angutek/angutek-web-evidence/FULL-AUDIT-2026-10-31.md` |
| Not claimed | Production equals this branch until owner merge |

## E-P12-PACK-01 — Phase 12 validation pack

| Field | Value |
|-------|-------|
| Status | **VERIFIED** local docs |
| Claim | Targets, suppliers, shortlist, pricing, outreach drafts, tracker, criteria, scorecard, playbook prepared; **no emails sent** |
| Evidence | `/workspace/angutek/phase12/` and `docs/phase12/` |
| Window | 2026-10-31 → 2026-11-30 Asia/Dubai |

## E-P13-SPEC-01 — Phase 13 MVP specification

| Field | Value |
|-------|-------|
| Status | **VERIFIED** local spec |
| Claim | MVP scope documented; ADR-0006; templates for quote/commission/deal log |
| Evidence | `docs/phase13/MVP-SPEC.md`, `docs/decisions/ADR-0006-parts-mvp-scope.md` |
| Not claimed | MVP ops launched |

## E-P17-DISC-01 — Later product discovery packs

| Field | Value |
|-------|-------|
| Status | **VERIFIED** local docs |
| Claim | Process + Mobile + Flowora + marketplace prep + payments/accounts/Azure defer + ADR-0007 analytics |
| Evidence | `docs/products/**`, `docs/phase14–16/**`, `docs/decisions/ADR-0007-analytics-deferred.md` |
| Not claimed | Any of these products LIVE or under construction |

## E-OWNER-LIST-01 — Owner action list

| Field | Value |
|-------|-------|
| Status | **VERIFIED** local |
| Claim | Consolidated owner one-sitting list written |
| Evidence | `/workspace/angutek/docs/OWNER-ACTION-LIST.md` |

**Register last updated:** 2026-10-31 15:10 (Asia/Dubai)
