# Bug Bounty Operations

Cross-platform program tracking, research plans, and finding/submission workflows.

> Security testing remains limited to explicit authorization and published program rules.

---

## 1. Program Tracking

### Platforms
- **HackerOne** (hackerone.com): Crowdsourced. No public bounty ceilings.
- **Bugcrowd** (bugcrowd.com): Crowdsourced. Publishes max_payout USD.
- **Intigriti** (intigriti.com): EU, EUR. Publishes min/max bounty.

### Capital One Program (Active - Triage Testing)
- **Handle:** capital-one-bounty
- **URL:** https://hackerone.com/capital-one-bounty
- **Status:** In progress (Phase 3: Triage Testing - Recon Complete)
- **Start date:** 2026-11-27
- **Targets:** 10
- **Payout:** 40s
- **Response:** 0h (immediate)
- **Resolution:** 861h
- **Efficiency:** 68%

### KOHO Program (Complete - No Findings)
- **Handle:** koho
- **URL:** https://hackerone.com/koho
- **Status:** ✅ Complete - No vulnerabilities found
- **Results:** Clean program

### 8x8 Bug Bounty (Pending)
- **Handle:** 8x8-bounty
- **URL:** https://hackerone.com/8x8-bounty
- **Ceiling:** N/A
- **Targets:** 117
- **Response:** 0h
- **Payout:** 29s

---

## 2. Current Testing Summary

### Capital One (In Progress)
| Phase | Status |
|---|---|
| Recon | ✅ Complete |
| Session Management | ✅ Complete |
| Authorization | ✅ Complete |
| GraphQL Testing | 🔄 Investigation |
| Business Logic | ⚪ Pending |

### KOHO (Complete)
| Phase | Status |
|---|---|
| Recon | ✅ Complete |
| Session Management | ✅ Complete |
| Authorization | ✅ Complete |
| Web App Testing | ✅ Complete |
| Business Logic | ⚪ Pending |

---

## 3. Open Items

Category A — Platforms: Complete
Category B — Experience level: Capital One (Intermediate)
Category C — Focus areas: API Testing, Business Logic
Category D — Active enrollment: Capital One (Phase 3)

---

## 4. Submission Guidelines

### Finding Template
See `bounty_report_template.md` for the required format.

### Severity Rating
Use CVSS 3.1 guidelines.

### Evidence
Include:
- Screenshots
- HTTP requests/responses
- Steps to reproduce
- Impact assessment
- Remediation suggestions
