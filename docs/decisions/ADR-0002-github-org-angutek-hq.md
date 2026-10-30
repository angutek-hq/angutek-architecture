# ADR-0002 — GitHub organisation `angutek-hq`

- **Status:** Accepted  
- **Date:** 2026-10-31 (Asia/Dubai, UTC+4)  
- **Deciders:** Owner

## Context

ANGUTEK needs an organisation container for private architecture and future product repositories. The GitHub name `angutek` is already held by the owner **user** account (`https://github.com/angutek`), so it cannot be used as the organisation login/name.

## Decision

1. Create and use GitHub organisation **`angutek-hq`** (display: ANGUTEK HQ).
2. URL: `https://github.com/angutek-hq`.
3. Plan: **GitHub Free**.
4. Place the permanent architecture / project-memory repository at **`angutek-hq/angutek-architecture`** (private).
5. Keep the user account `angutek` as the owner identity for the organisation; do not conflate user and org.

## Consequences

- All ANGUTEK source-of-truth repos should live under `angutek-hq`.
- Docs and agents must reference `angutek-hq`, not a non-existent org named exactly `angutek`.
- Repo transfer from the user account into the org must be verified before claiming the org as home (see Evidence Register E-GH-REPO-01).
