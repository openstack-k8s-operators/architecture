# Branch strategy

The `architecture` repository serves the RHOSO 18 and RHOSO 19 release lines
from separate branches. Jobs that consume the repository pin it to the branch
for the release line they validate, so a change must land on the correct
branch.

## Branches

| Branch | Release line | Purpose |
| --- | --- | --- |
| `main` | RHOSO 19 | Development branch. All merges here are implicitly 19-only as of this time. |
| `stable` | RHOSO 19 | Stable baseline promoted from `main`. |
| `18-stable` | RHOSO 18 | Maintenance branch for RHOSO 18. |
| `18.0-frN`, `18.0.0-proposed` | RHOSO 18 | Historical release snapshots. Only change these through the release/backport process. |

## Rules

1. **All PRs to `main` are implicitly only for RHOSO 19.** Do not target
   `main` with a change that is only needed for RHOSO 18.
2. **Any RHOSO 18-only change should be PR'd to `18-stable`.**
3. **A change needed in both 18 and 19 lands on `main` first, then is
   cherry-picked to `18-stable`.** See
   [Getting a change into 18-stable](cherry-picking.md).

`18-stable` is never merged from `main` or `stable`; only individual commits
are cherry-picked into it. This is what keeps 19-only changes out of the 18
line.

`18-stable` is baselined from `stable` once, before the 19-only changes
diverge. After that it is maintained only by cherry-picks.

## Consumption

If a deployment consumes the architecture repository, pin it to the branch for
the release line it validates. Use 18-stable for RHOSO 18, and stable (or main,
which currently tracks 19, when testing the latest content) for RHOSO 19.
