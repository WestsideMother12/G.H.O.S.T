# Per-Program Research Plan Template

Copy this for each program you take on. One file per program, stored in `research/<program-name>/`.

> Security testing only within the program's published scope and rules. Refer to the
> parent `BUG_BOUNTY.md`'s "Research Plans" section for the phase model.

## Header
- Platform: HackerOne / Bugcrowd / Intigriti / YesWeHack
- Program name & URL
- Enrollment: in / scoped / dropped
- Researcher handle / account
- Time-box start date

## Asset inventory
| Asset | Type | In scope | Out of scope | Notes |
|---|---|---|---|---|
|  | url/api/suite/other | ✔/✘ | ✔/✘ |  |
|  |  |  |  |  |

## Phase plan (time-boxed)
| Phase | Estimated hours | Target | Blocker |
|---|---|---|---|
| Recon |  |  |  |
| Triage |  |  |  |
| Targeted testing |  |  |  |
| Validation |  |  |  |
| Reporting |  |  |  |

## Risk surface focus (top-down order)
1. Authentication & session management
2. Authorization (IDOR / BOLA / privilege escalation)
3. API (injection, object exposure, missing auth)
4. SSRF & cloud metadata exposure
5. Business logic abuse
6. File upload / storage
7. CORS / information disclosure

## Out-of-scope list
- Explicitly state what is NOT testable (e.g., DDoS, social engineering, physical, third-party accounts you do not own/control).

## Notes / observations so far
- [ ]

## Next action + owner
- Next concrete step:
- Owner: Tesko (always)
- Date:
