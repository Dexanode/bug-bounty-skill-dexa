---
name: api-authorization-and-bola
description: Use when testing an authorized API for broken object or function authorization, tenant isolation, and mass assignment.
---

# API authorization and BOLA

Use only within program scope and with accounts or data you control. Pair with `spa-api-recon` to inventory endpoints. This combines the supplied API authorization and IDOR playbooks.

## Two-account test loop

1. Create two test accounts (A and B), with separate organizations or roles when the program allows it.
2. Capture A's normal create, read, update, and delete requests. Note every object identifier in paths, queries, bodies, headers, cookies, and GraphQL variables.
3. Replay one request at a time with B's session and A's object identifier. Also test the inverse direction and nested resources.
4. Compare response status **and server-side state**. A 200 response alone is not proof of unauthorized access; a 403 alone may hide a side effect.
5. Test function authorization separately: can a lower role invoke an admin or bulk operation, including alternate HTTP methods?
6. For writable resources, test whether extra fields alter role, owner, tenant, price, or approval state. Confirm the backend persisted the change.

## Evidence and limits

Keep account IDs, request/response pairs, and before/after state. Demonstrate impact only with your own test data; redact tokens and personal information. Distinguish BOLA (another object's access), BFLA (another role's function), and mass assignment (unexpected writable field). Check documented sharing and delegation rules before reporting.

Adapted and condensed from the supplied `hack-skills/api-authorization-and-bola` and `idor-broken-object-authorization` archives.
