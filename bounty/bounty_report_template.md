# Finding / Submission Workflow

## 3.1 Internal SOP (template — follow before every submission)

1. **Reproduce** with minimal, ordered steps. No self-XSS unless you can amplify it.
2. **Validate** on a clean/separate test account where possible.
3. **Rate severity** (CVSS 3.1 / PRE-AUTH guidance) with evidence attached.
4. **Check scope + privacy/legal**: no PII, no DoS, no auth-withheld, no excessive data.
5. **Check duplicates**: search open reports and program notes for the same finding.
6. **Submit** using the external template below.
7. **Triage follow-up**: reply to the platform triage ask, track fix timers.
8. **Close the loop** once remediated (test again, then resolve/retire the note).
9. **Log** the finding in a findings register for pattern analysis (e.g., IDOR trends, repeated API flaws).

## 3.2 Findings register fields
- program, researcher, title, severity, CVSS, surface, date filed, status, days to verify, days to fix, resolve notes.

## 3.3 External report template (what you paste into the platform)

- **Title** — concise (< 100 chars), focused on what matters.
- **Severity** — CVSS + 1-line justification.
- **Description** — what, where, impact.
- **Steps to reproduce** — minimal, ordered, copy-pasteable.
- **Proof of concept** — screenshot or HTTP capture (mask sensitive data).
- **Impact** — real-world consequence, no speculation.
- **Remediation** — suggested fix (brief).
- **References** — related disclosures/advisories, if any.
- **Disclosure preferences** — embargo / public, if any.
