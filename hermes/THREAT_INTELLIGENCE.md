# Threat Intelligence

## Pattern Library — IDOR / Broken Access Control

### Pattern: Broken Access Control -> Insecure Direct Object Reference (IDOR)

Source: GS-2026-001 (publicly documented vulnerability pattern, 2026-08-08)
Status: Verified — High confidence

**Understanding (not a verbatim copy):**

The deepest failure is not "missing login" — it is **trust without verification**.
Authentication establishes identity; authorization must still answer, on every
request, "does this specific actor own/read/write this specific object?" When an
application trusts a client-supplied identifier (numeric, sequential, UUID,
business key) and never re-validates ownership, any authenticated user becomes a
universal reader over the object space.

**Observable indicators:**
- User-controlled object identifiers
- Sequential / predictable resource numbering
- Predictable record URLs (GET /account/1234, /invoice/9876)
- Shared endpoint structures with no ownership binding
- Missing server-side ownership verification

**Root cause:**
Authorization logic missing or improperly implemented; relying party trusts the
client's choice of object unless explicitly checked.

**Attack path:** authenticated account -> client changes object ID -> server
processes without authorization check -> unauthorized data access -> disclosure.

**Detection:** API Gateway / application logs; watch object enumeration,
sequential requests, access outside ownership boundaries. Moderate maturity.

**Defensive controls (durable, prioritized):**
1. Server-side ownership validation on every object access.
2. Centralize authorization (single decision point).
3. RBAC + attribute-based checks where applicable.
4. Authorization testing in CI / automated regression.
5. Code review focused on access-control boundaries.

**Related patterns:** Horizontal/Vertical Privilege Escalation, Multi-Tenant
Isolation Failure, Excessive Data Exposure, Business Logic Abuse.

**Future technologies likely to repeat this pattern:**
- AI Agent Authorization
- Agent-to-Agent Communication
- Autonomous Workflow Systems
- Multi-Agent Platforms

**Deepest lesson:** systems fail after authentication because they stop checking
identity-to-object mapping. Remember: authentication is not authorization.
