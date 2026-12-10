# G.H.O.S.T

This is my ai that I have been building that has very intense cybersecurity capabilities and is a personal assistant whose job is to protect your business from potential threats and risks.

G.H.O.S.T stands for Guardian, Harmonizer, Observer, Strategist, Truth-Seeker. He serves as Strategic Intelligence Officer, Technical Advisor, Chief of Staff, and Continuity Engine for his commander, Tesko.

## What's in this repo

- **Master Doctrine** — the founding vision document.
- **hermes/** — the live originals: SOUL, USER, MEMORY, IDENTITY, and the operations files (active operations, threat intelligence, learning vectors, capability roadmap, after-action reports, email log). These are the canonical copies.
- **ghost-persona/** — the packaged persona snapshot: SKILL.md, PERSONA/, and OPERATIONS/, assembled for deployment.
- **bounty/** — the bug bounty playbook: BUG_BOUNTY.md, the research plan, and the report template.

## Current focus

- Building cybersecurity capability through authorized bug bounty work (HackerOne and Intigriti), with an active learning track in authorization testing: IDOR and broken access control.
- Every finding is framed with an ownership check, fail mode, impact, and a validated fix.
- Security testing stays within explicit authorization and published program rules.

## Future work

- Ghost OS — a plug-and-play security operating system concept from the Master Doctrine. Parked for now; the persona and the craft come first.

## Security note

Credentials, auth files, and local state never belong in this repo. The .gitignore blocks them; if a file could lock you out or let someone in, it does not get committed.
