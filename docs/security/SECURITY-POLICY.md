# ANGUTEK™ Security Policy

**Status:** Adopted  
**Last updated:** 2026-10-31 (Asia/Dubai)

## Rules

1. **No secrets in the repository.**  
   Forbidden in git history, files, issues, PRs, and agent reports: passwords, API tokens, PATs, private keys, session cookies, OTP/2FA codes, recovery codes, webhook secrets, connection strings with credentials.

2. **Owner is the final approver** for:
   - Paid purchases and plan upgrades  
   - Account ownership / recovery email changes  
   - Production DNS cutovers claimed as LIVE  
   - Publishing irreversible public statements about verification status  
   - Sharing credentials or granting third-party app access  

3. **2FA** must be enabled on critical accounts (GitHub, Cloudflare, primary mailboxes, domain registrar if separate).  
   Current state: **PENDING** (see Evidence E-SEC-01). Do not mark complete without evidence.

4. **Least privilege.** Prefer org teams and fine-grained tokens stored outside git when automation is needed.

5. **Evidence honesty.** Never mark security controls VERIFIED without listed proof in `docs/evidence/EVIDENCE-REGISTER.md`.

6. **Incident response (lightweight).** If a secret is accidentally committed: stop, rotate the secret immediately (owner), remove from future commits, treat history rewrite as owner-approved only.

## Emails

- Master/recovery: `Angutekai@gmail.com`  
- Public: `admin@angutek.com`  

Do not place mailbox passwords in this repo.

## Related

- ADR-0003 Email policy  
- Architecture v1.0 backend/secrets notes  
- `AGENTS.md` security review section in every task report
