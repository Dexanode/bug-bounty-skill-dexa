---
name: business-logic-vulnerabilities
description: Use when assessing authorized app workflows for state transition, accounting, redemption, or timing bugs that scanners miss.
---

# Business logic review

Map the intended workflow before changing parameters. Identify its states, transitions, actors, invariants, and the value each transition moves. Use test accounts and avoid real payments or other users' data.

## Build a state matrix

For each operation, record: required starting state, caller, input bounds, server-side checks, side effects, and expected ending state. Then test:

- **Step order:** skip, repeat, reverse, or resume a transition after expiry or cancellation.
- **Value accounting:** change quantity, currency, price, discount, or precision; compare the final charged and credited amounts.
- **One-time rights:** redeem, refund, withdraw, or claim twice; verify idempotency across retries.
- **Concurrency:** send only a small, program-permitted pair of concurrent requests and check whether both consumed the same balance or entitlement.
- **Cross-account edges:** transfer ownership, use shared resources, or change tenant between creation and completion.

## Confirm the finding

Prove the invariant break with before/after records and a repeatable minimal sequence. Separate a harmless UI inconsistency from a persisted backend effect. Recheck documented rules, compensating controls, and actual loss or unauthorized gain before assigning severity.

Adapted and condensed from the supplied `hack-skills/business-logic-vulnerabilities` archive.
