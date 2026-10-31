# ANGUTEK.com — PRODUCTION RELEASE 2026-10-31

- Go-live: 2026-10-31 07:33 (Asia/Dubai, UTC+4)
- Checks run: 2026-10-31 07:38 (Asia/Dubai, UTC+4) from box via curl/openssl (HTTPS only)
- Host: Cloudflare Pages project `angutek-web`; repo `angutek-hq/angutek-web`, main `b1a7bbd`
- Status: **LIVE** (with 1 open defect — contact email obfuscation, see Failures)

## 1. Page / asset status (curl)
```
/ 200 text/html; charset=utf-8 6752
/about/ 200 text/html; charset=utf-8 6408
/story/ 200 text/html; charset=utf-8 6160
/ecosystem/ 200 text/html; charset=utf-8 6740
/contact/ 200 text/html; charset=utf-8 5439
/privacy/ 200 text/html; charset=utf-8 7514
/terms/ 200 text/html; charset=utf-8 7218
/robots.txt 200 text/plain; charset=utf-8 65
/sitemap.xml 200 application/xml 985
/favicon.ico 404 text/html; charset=utf-8 3570
/assets/img/og-image.png 200 image/png 67136
/nope 404 text/html; charset=utf-8 4684
```
Note: root `/favicon.ico` 404 — HTML references `assets/icons/favicon.ico` (200). Browsers use the HTML link; minor only.

## 2. www redirect
```
HTTP/2 301 
location: https://angutek.com/
HTTP/2 301 
location: https://angutek.com/about/?x=1
```
HTTP→HTTPS: box network returns 500 for all plain http, so not curl-tested; verified via Cloudflare setting **Always Use HTTPS = On** (owner-configured).

## 3. Response headers (https://angutek.com/)
```
HTTP/2 200 
date: Sat, 31 Oct 2026 03:36:53 GMT
content-type: text/html; charset=utf-8
nel: {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800}
access-control-allow-origin: *
cache-control: public, max-age=0, must-revalidate
speculation-rules: "/cdn-cgi/speculation"
content-security-policy: default-src 'self'; img-src 'self' data:; style-src 'self'; font-src 'self'; script-src 'none'; object-src 'none'; base-uri 'self'; form-action 'none'; frame-ancestors 'none'
cross-origin-opener-policy: same-origin
permissions-policy: accelerometer=(), camera=(), geolocation=(), gyroscope=(), magnetometer=(), microphone=(), payment=(), usb=()
referrer-policy: strict-origin-when-cross-origin
x-content-type-options: nosniff
x-frame-options: DENY
server: cloudflare
cf-cache-status: DYNAMIC
cf-ray: a52f9e391c07c06c-IAD
alt-svc: h3=":443"; ma=86400

```
No `strict-transport-security` header (HSTS not enabled) — optional follow-up.

## 4. TLS
```
issuer=C=US, O=Google Trust Services, CN=WE1
subject=CN=angutek.com
notBefore=Oct 31 02:34:29 2026 GMT
notAfter=Jan 29 03:34:26 2027 GMT
X509v3 Subject Alternative Name: 
    DNS:angutek.com
```
(notBefore 2026-10-31 06:34 UTC+4; notAfter 2027-01-29 07:34 UTC+4; auto-renewed by Cloudflare)

## 5. DNSSEC
```
{"Status":0,"TC":false,"RD":true,"RA":true,"AD":false,"CD":false,"Question":[{"name":"angutek.com.","type":43}],"Authority":[{"name":"com.","type":6,"TTL":831,"data":"a.gtld-servers.net. nstld.verisign-grs.com. 1793417776 1800 900 604800 900"}]}
```
No DS record at .com → **DNSSEC not enabled** (optional follow-up: enable in Cloudflare DNS > DNSSEC, add DS at registrar).

## 6. Internal links & assets in live HTML (all pages + 404)
Absolute refs:
```
200 /
200 /about/
404 /cdn-cgi/l/email-protection#5736333a3e39173639302223323c7934383a
404 /cdn-cgi/l/email-protection#7011141d191e30111e170504151b5e131f1d
404 /cdn-cgi/l/email-protection#badbded7d3d4fadbd4ddcfcedfd194d9d5d7
404 /cdn-cgi/l/email-protection#f49590999d9ab4959a938180919fda979b99
200 /cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js
200 /contact/
200 /ecosystem/
200 /privacy/
200 /story/
200 /terms/
200 https://angutek.com/
308 https://angutek.com/404.html
200 https://angutek.com/about/
200 https://angutek.com/assets/img/og-image.png
200 https://angutek.com/contact/
200 https://angutek.com/ecosystem/
200 https://angutek.com/privacy/
200 https://angutek.com/story/
200 https://angutek.com/terms/
```
Relative refs:
```
200 / -> assets/css/styles.css
200 / -> assets/icons/apple-touch-icon.png
200 / -> assets/icons/favicon-16.png
200 / -> assets/icons/favicon-32.png
200 / -> assets/icons/favicon.ico
200 / -> assets/icons/favicon.svg
200 / -> assets/img/angutek-mono-white.svg
200 /about/ -> ../assets/css/styles.css
200 /about/ -> ../assets/icons/apple-touch-icon.png
200 /about/ -> ../assets/icons/favicon-16.png
200 /about/ -> ../assets/icons/favicon-32.png
200 /about/ -> ../assets/icons/favicon.ico
200 /about/ -> ../assets/icons/favicon.svg
200 /about/ -> ../assets/img/angutek-mono-white.svg
200 /contact/ -> ../assets/css/styles.css
200 /contact/ -> ../assets/icons/apple-touch-icon.png
200 /contact/ -> ../assets/icons/favicon-16.png
200 /contact/ -> ../assets/icons/favicon-32.png
200 /contact/ -> ../assets/icons/favicon.ico
200 /contact/ -> ../assets/icons/favicon.svg
200 /contact/ -> ../assets/img/angutek-mono-white.svg
200 /ecosystem/ -> ../assets/css/styles.css
200 /ecosystem/ -> ../assets/icons/apple-touch-icon.png
200 /ecosystem/ -> ../assets/icons/favicon-16.png
200 /ecosystem/ -> ../assets/icons/favicon-32.png
200 /ecosystem/ -> ../assets/icons/favicon.ico
200 /ecosystem/ -> ../assets/icons/favicon.svg
200 /ecosystem/ -> ../assets/img/angutek-mono-white.svg
200 /nope -> assets/css/styles.css
200 /nope -> assets/icons/apple-touch-icon.png
200 /nope -> assets/icons/favicon-16.png
200 /nope -> assets/icons/favicon-32.png
200 /nope -> assets/icons/favicon.ico
200 /nope -> assets/icons/favicon.svg
200 /nope -> assets/img/angutek-mono-white.svg
200 /privacy/ -> ../assets/css/styles.css
200 /privacy/ -> ../assets/icons/apple-touch-icon.png
200 /privacy/ -> ../assets/icons/favicon-16.png
200 /privacy/ -> ../assets/icons/favicon-32.png
200 /privacy/ -> ../assets/icons/favicon.ico
200 /privacy/ -> ../assets/icons/favicon.svg
200 /privacy/ -> ../assets/img/angutek-mono-white.svg
200 /story/ -> ../assets/css/styles.css
200 /story/ -> ../assets/icons/apple-touch-icon.png
200 /story/ -> ../assets/icons/favicon-16.png
200 /story/ -> ../assets/icons/favicon-32.png
200 /story/ -> ../assets/icons/favicon.ico
200 /story/ -> ../assets/icons/favicon.svg
200 /story/ -> ../assets/img/angutek-mono-white.svg
200 /terms/ -> ../assets/css/styles.css
200 /terms/ -> ../assets/icons/apple-touch-icon.png
200 /terms/ -> ../assets/icons/favicon-16.png
200 /terms/ -> ../assets/icons/favicon-32.png
200 /terms/ -> ../assets/icons/favicon.ico
200 /terms/ -> ../assets/icons/favicon.svg
200 /terms/ -> ../assets/img/angutek-mono-white.svg
```
- 308 on /404.html is Cloudflare Pages pretty-URL behavior (expected).
- **404 on /cdn-cgi/l/email-protection#…** — see Failures.

## 7. Metadata
```
  <link rel="canonical" href="https://angutek.com/">
  <meta property="og:url" content="https://angutek.com/">
  <meta property="og:image" content="https://angutek.com/assets/img/og-image.png">
  <meta name="twitter:image" content="https://angutek.com/assets/img/og-image.png">
```
canonical https://angutek.com/ → 200; og:image → 200 image/png 67136 bytes. Sitemap lists 7 apex URLs, all 200. robots.txt references sitemap.

## Failures / defects
1. **Contact email broken (FAIL, non-critical):** Cloudflare *Email Address Obfuscation* (Scrape Shield) rewrites `mailto:` into `/cdn-cgi/l/email-protection#…` + decoder script; site CSP `script-src 'none'` blocks that script, so visitors see "[email protected]" and the link 404s. Fix: Cloudflare > angutek.com > Scrape Shield > Email Address Obfuscation **Off** (or a Configuration Rule disabling it), then re-check /contact/.
2. Root /favicon.ico 404 (minor; HTML icons OK).
3. Not enabled (optional): HSTS, DNSSEC.

## Release gate (Mission Handoff §26)
| Gate | Result | Evidence |
|---|---|---|
| production URL loads | PASS | §1 |
| HTTPS works | PASS | §1, §4; http→https via Always Use HTTPS setting |
| homepage works | PASS | / 200 |
| all V1 pages work | PASS | 7 pages 200; 404 page 404 |
| mobile tested | PASS | *-mobile-390.png (preview of same commit) |
| desktop tested | PASS | *-desktop-1440.png (preview of same commit) |
| navigation tested | PASS | all internal nav links 200 (§6) |
| favicon works | PASS | assets/icons/* 200 (root /favicon.ico 404 minor) |
| metadata verified | PASS | §7 |
| sitemap available | PASS | /sitemap.xml 200 |
| no critical security issue | PASS | strict CSP, XFO DENY, nosniff; contact-email defect is functional not security |
| no known secret exposure | PASS | static site, no secrets in live HTML |
| deployment evidence captured | PASS | this file |
| rollback path documented | PASS | below |
| owner approves release | PASS | owner approved 07:30 (UTC+4) |

Contact mailto defect: **FAIL (open, fix pending)** — not a release blocker.

## Rollback
1. Cloudflare dashboard > Workers & Pages > angutek-web > Deployments > choose previous deployment > **Rollback**.
2. Full revert: remove custom domains angutek.com / www.angutek.com from the Pages project and restore previous DNS records.

## DNS final state (owner-reported config)
- CNAME `@` → angutek-web.pages.dev (proxied)
- CNAME `www` → angutek-web.pages.dev (proxied)
- Zoho email records (MX/SPF/DKIM) unchanged
- Redirect rule "www to apex" 301 (verified §2)
- SSL/TLS mode: Full; Always Use HTTPS: On
- Live A answers (Cloudflare proxy): 104.21.88.162, 172.67.186.9
