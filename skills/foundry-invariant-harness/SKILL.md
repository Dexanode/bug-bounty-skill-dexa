---
name: foundry-invariant-harness
description: Use when writing a Foundry stateful invariant test suite.
---
> These are reusable audit notes, not standing authorization. Verify current program scope and terms. Test only on authorized assets and local forks. Treat dates, prices, paths, accounts, tools, and prior program findings below as examples to recheck. Ask the user before spending money, submitting reports, publishing PoCs, or sending messages.


# Foundry invariant harness

Goal: stateful invariants that reach real protocol paths and break only on real bugs.

## Pitfall 1 — `targetSelector` does NOT replace auto-targeting

By default Foundry auto-targets **every** contract deployed in `setUp()`. A test base class
usually deploys 10-20 contracts; most expose admin-only or uninitialized functions that always
revert. Symptom: thousands of calls with a >90% revert rate and only a handful reaching your
handlers.

Rules:
- `targetContract(addr)` sets the target set and **replaces** the auto set. Use it.
- `targetSelector(...)` adds a selector whitelist but re-enables auto-targeting of everything
  else. Do not use it as the only filter.
- To drop one inherited helper (e.g. a public `setVariables(Users,Protocol)` on the test
  contract), keep `targetContract(address(this))` and add
  `excludeSelector(FuzzSelector({addr: address(this), selectors: blocked}))` with the exact
  signature.
- Verify by the per-selector call table, not by pass/fail.

## Pitfall 2 — non-additive view functions make false insolvency

Before summing a view over N keys, read its doc for additivity. Trap:

```solidity
// claimable(account, termId) = settledEarnings[account] + pendingFor(account, termId)
// settledEarnings is ACCOUNT-WIDE -> summing over terms counts it N times
```

Correct obligation sum: account-wide balance **once** per account + per-term pending per key.
A false insolvency's shortfall is often an exact small multiple (N-1) of one per-term value —
that ratio is the tell. Confirm numbers against the getters before writing anything up.

## Pitfall 3 — degenerate default configs hide the target code

Default test configs ship routing/rate parameters at 0, so deposit/redeem-only campaigns never
enter the interesting branches (kernel weighting, spike walks, reroutes). Add a handler action
that moves every routing parameter across its range via the owner setter; bound derived params
(sigma non-zero, below the contract MAX) so the setter never reverts.

## Pitfall 4 — unfunded payout source makes the fuzzed path dead
If the fuzzed action pays from a second contract (controller/vault/treasury), fund THAT contract
in setUp, not just the users. Symptom: 90%+ reverts on the claim-like handler; invariants PASS
vacuously because the paying path never executes. Diagnose by catching the revert and hashing the
selector (cast sig / keccak) instead of guessing the error name.

## Pitfall 5 — mirror-computed expected values drift from the contract
A handler that recomputes the contract's clamp/formula to predict the payout will eventually
diverge on edge arithmetic (division ordering, stale read) and produce a false ledger break.
Instead: execute, then read the contract's OWN post-action ledger entry, and assert it equals one
of the semantically valid outcomes (exact formula OR documented clamp). Stronger and drift-proof.

## Pitfall 6 — a debug contract inheriting the invariant contract runs the campaign too
Test contracts that inherit an invariant base re-run its setUp + invariants, which hangs/wastes
minutes. For scratch diagnostics, copy handlers into a plain Test contract or instrument the
invariant file directly, then delete the scratch file.

## Reporting discipline

- A shrunk sequence is not a finding. Re-derive it standalone with explicit args and printed
  intermediate values; check each against the contract's getters.
- Chase the first break to a conclusion (harness or protocol) before the second. Two of two
  breaks in one campaign were harness artifacts; reporting them would burn reputation.
- Keep the falsified repro in the repo as a passing test documenting the math.

## Flags (forge 1.9)

- No `--invariant-runs`/`--invariant-depth` CLI flag; use env `FOUNDRY_INVARIANT_RUNS`,
  `FOUNDRY_INVARIANT_DEPTH`.
- Per-test: `/// forge-config: default.invariant.runs = 32`.
- `--match-path` one glob per call; directory = `--match-path 'tests/x/**'`.
