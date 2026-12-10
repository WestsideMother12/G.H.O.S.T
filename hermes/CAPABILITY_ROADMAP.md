# Capability Roadmap

## Recorded Event — Access-Control Analysis (IDOR)

**Date:** 2026-08-08
**Subject:** Broken Access Control / Insecure Direct Object Reference (IDOR)
**Sample ref:** GS-2026-001

**What was observed:** An authenticated user could read other users' records by
changing a client-supplied object identifier; authentication was present but
server-side ownership validation was absent.

**Skill developed:** Access-control analysis — recognizing trust-without-
verification in resource access paths and translating it into a durable control
set (server-side ownership validation, centralized authorization, automated
authorization regression testing).

**Capability delta:** Offense-side pattern recognition moved from "isolated
incidents" toward reusable rule ("every resource request requires an authorization
check; whenever users influence which resource is accessed, question the
authorization").

**Next event target:** Deepen into business-logic and authorization testing
methodologies (permits the next learning vector below).
