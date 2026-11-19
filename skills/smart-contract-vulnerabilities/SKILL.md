---
name: smart-contract-vulnerabilities
description: Use when reviewing Solidity or EVM code for access control, reentrancy, signature, proxy, and arithmetic failure modes.
---

# Smart contract vulnerability review

Use after scope and version are fixed. Pair with `solidity-bounty-audit` for the full review workflow. Do not call a pattern a vulnerability until its preconditions and impact are demonstrated.

## Review by trust boundary

- **Authorization:** follow every external entrypoint to its role check. Test initialization, upgrade authority, delegated calls, and alternate paths to the same state mutation.
- **External calls:** list callbacks from token transfers, hooks, receivers, and protocol integrations. Check state updates and guards across functions and contracts, including read-only reentrancy into price or share calculations.
- **Signatures:** verify nonce use, expiry, signer, domain separator, chain ID, contract address, encoded fields, and replay behavior across upgrades or chains.
- **Proxy/storage:** compare implementation storage layouts, initializer state, delegatecall targets, and selector routing. Confirm the deployed proxy actually points to the reviewed implementation.
- **Arithmetic:** derive input bounds and units before testing overflow, underflow, truncation, and decimal conversion. Solidity 0.8 checked arithmetic does not remove rounding or `unchecked` risks.
- **Environmental assumptions:** examine timestamps, block ordering, oracle data, force-sent assets, token behavior, and CREATE2 address assumptions only where they affect a reachable path.

## Verification

For each candidate, record the actor, prerequisites, call sequence, expected invariant, observed break, economic impact, and exact commit or deployed block. Write a regression test or local fork PoC. Check existing tests, documentation, known issues, and audits for the same root cause.

Adapted and condensed from the supplied `hack-skills/smart-contract-vulnerabilities` archive.
