# AGENTS.md — Rules for AI agents working on ANGUTEK™

You are assisting with **ANGUTEK™** only. Follow `ANGUTEK-MASTER-CONTEXT.md`, `CURRENT-STATUS.md`, this file, and the ADRs under `docs/decisions/`.

## Hard rules

1. **Scope:** ANGUTEK work only. Do not mix in unrelated brand private ops data.
2. **Zero-cost first:** Prefer free options. Do not spend money or start paid plans without explicit owner approval for that spend.
3. **Evidence:** Never claim VERIFIED or LIVE without evidence. Prefer updating `docs/evidence/EVIDENCE-REGISTER.md` and `CURRENT-STATUS.md`.
4. **Secrets:** Never write passwords, tokens, keys, cookies, OTPs, or recovery codes into the repo, commits, issues, PRs, or agent reports.
5. **Trademark:** Use ANGUTEK™ (not ®) until registration is evidenced.
6. **Logo:** Master Logo Kit v1.0 is frozen (ADR-0001). Do not redesign or recolour except mono white/black as documented.
7. **Architecture:** Follow Architecture v1.0. Significant changes need a new ADR before implementation.
8. **Approvals:** Owner is final approver for irreversible, paid, security-sensitive, public-posting, and account-ownership actions.
9. **Emails:** Master/recovery = `Angutekai@gmail.com`; public = `admin@angutek.com` (ADR-0003).
10. **GitHub:** Org is `angutek-hq`; user `angutek` is the owner user account (ADR-0002).
11. **Legal entity:** ABDULLAH TRADING – F.Z.C. Do not publish licence numbers, addresses, or shareholder/manager personal details in this repo.
12. **Language:** Write agent-facing and repo docs in English unless the owner asks otherwise.

## Working practice

- Read Master Context + Current Status + relevant ADR before changing structure or identity.
- Prefer local staging and review before push when preparing large trees.
- After any change set, run a quick secrets scan (patterns for keys, tokens, `password=`, private key headers).
- Update Evidence Register when status changes between PENDING / OWNER-REPORTED / VERIFIED.

## Required end-of-task report format

Every completed task report **must** end with exactly these sections (fill each; use `None` or `N/A` when empty):

```
TASK:
CURRENT VERIFIED STATE:
WORK COMPLETED:
FILES CHANGED:
TESTS PERFORMED:
TEST RESULTS:
SECURITY REVIEW:
EVIDENCE:
COST INCURRED:
UNRESOLVED ISSUES:
NEXT ACTION:
OWNER APPROVAL REQUIRED:
FINAL STATUS:
```

### Section guidance

| Section | Content |
|---------|---------|
| TASK | One-line description of what was requested |
| CURRENT VERIFIED STATE | What is verified *with evidence* right now |
| WORK COMPLETED | Concrete actions taken |
| FILES CHANGED | Paths added/updated/removed |
| TESTS PERFORMED | Commands / checks run |
| TEST RESULTS | Pass/fail and notable output |
| SECURITY REVIEW | Secrets scan result; 2FA / approval notes |
| EVIDENCE | Links, hashes, screenshots paths, register IDs |
| COST INCURRED | Amount (USD or local); normally `$0` |
| UNRESOLVED ISSUES | Blockers and unknowns |
| NEXT ACTION | Single clearest next step |
| OWNER APPROVAL REQUIRED | Yes/No + what needs approval |
| FINAL STATUS | e.g. COMPLETE (local only) / BLOCKED / WAITING ON OWNER |

## Do not

- Push to remote unless the owner (or parent agent with owner authority) explicitly asked to push.
- Claim Cloudflare email change, DNS A record, or 2FA as VERIFIED without proof.
- Store other brands’ secrets or private operational dumps here.
