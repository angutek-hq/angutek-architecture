# ADR-0003 — ANGUTEK email policy

- **Status:** Accepted  
- **Date:** 2026-10-30 (Asia/Dubai, UTC+4)  
- **Deciders:** Owner

## Context

ANGUTEK accounts must not depend on unrelated personal or other-brand mailboxes. A clear split between recovery and public mail reduces lockout and professional-contact risk.

## Decision

| Role | Address | Use |
|------|---------|-----|
| Master / recovery | `Angutekai@gmail.com` | Account ownership, recovery, critical identity |
| Public / professional | `admin@angutek.com` | Public contact, professional login where appropriate (e.g. GitHub login as configured) |

1. Prefer dedicating ANGUTEK cloud accounts to these identities.
2. Do not invent additional “official” addresses without owner decision.
3. Cloudflare account email change to `admin@angutek.com` is desired; treat as **PENDING** until verified (Evidence E-CF-01).

## Consequences

- Agents must not set recovery to unrelated brand emails.
- Evidence and Current Status track verification of mailbox access and Cloudflare email change separately from the policy decision itself.
