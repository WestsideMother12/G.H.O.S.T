# Active Operations

## Bug Bounty Triage — Active Programs

### 8x8 Bug Bounty
- **Handle:** 8x8-bounty
- **URL:** https://hackerone.com/8x8-bounty
- **Status:** 🔄 triage (automated testing complete)
- **Start date:** 2026-11-27
- **Targets:** 117
- **Phase:** Automated testing complete (Vercel checkpoint blocking)
- **Next action:** Browser-based testing or VPN for bypass

### Capital One Bug Bounty
- **Handle:** capital-one-bounty
- **URL:** https://hackerone.com/capital-one-bounty
- **Status:** 🔄 triage (automated testing complete - finding submitted)
- **Start date:** 2026-11-27
- **Targets:** 10
- **Phase:** Automated testing complete - finding: Missing CSP header (IP-leak claim invalidated)
- **Finding:** Missing Content-Security-Policy on https://www.capitalone.com/ (CVSS 3.1: 4.3 Low). IP-leak claim (6.8.6.6) invalidated - appears only in SVG <path d='...'> arc-command data.
- **Next action:** Triage platform response; test API endpoints for auth bypass / IDOR.

### KOHO Bug Bounty (Complete)
- **Handle:** koho
- **Status:** ✅ Complete - No vulnerabilities found

### KOHO Research Folder
- **Path:** /run/media/tesko/GHOSTSAN/ghost-persona/OPERATIONS/bounty/research/koho/
- **Status:** Triage complete, no findings
