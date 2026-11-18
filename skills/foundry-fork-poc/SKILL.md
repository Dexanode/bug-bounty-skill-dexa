---
name: foundry-fork-poc
description: Use when writing a Foundry fork PoC for a bounty.
---
> These are reusable audit notes, not standing authorization. Verify current program scope and terms. Test only on authorized assets and local forks. Treat dates, prices, paths, accounts, tools, and prior program findings below as examples to recheck. Ask the user before spending money, submitting reports, publishing PoCs, or sending messages.


# Foundry Fork PoC (deployed protocols)

Standalone-interfaces workflow to prove a candidate bug on REAL deployed bytecode (often required by bounty programs — repo tests alone are not proof).

## Procedure
1. **Prefer a standalone project over building the target repo.** New dir with `forge-std` in `lib/`, one `Interfaces.sol` with just the needed selectors, one test file. Faster, and keeps the target repo untouched (audit hygiene).
2. **Probe live config via RPC before writing asserts.** Selector-existence check (`eth_call`; "Diamond: selector is not registered" = wrong facet name) + read diamond namespaced storage slots (`keccak256("diamond.standard.<x>.storage")` + offset) for values with no public getter. Use these to pick in-bounds exploit parameters.
3. **Keep env var for RPC in the test**: `vm.createSelectFork(vm.envString("BASE_RPC_URL"))` — do not hardcode the RPC in the test. Pass `BASE_RPC_URL=...` in the same command as `forge test`.
4. **Write the test, then iterate with `-vvvv` traces.** Read the trace's exact revert frame (which facet, which precompile) before changing anything — most failures are signature/format, not logic.
5. Quantify: log the economic numbers (`emit log_named_uint`) so the report can cite them; assert the invariant break (`assertGe`/`assertGt`), don't just print.

## Pitfalls
- `vm.sign(key, digest)` returns `(uint8 v, bytes32 r, bytes32 s)` — assemble the 65-byte sig with `abi.encodePacked(r, s, v)`. Never assign the tuple to `bytes`.
- Contracts that verify off-chain-signed receipts usually recover over `toEthSignedMessageHash(keccak256(bytes))`. Signing `keccak256(payload)` raw reverts `SignatureMismatch`-style errors — wrap: `keccak256(abi.encodePacked("\x19Ethereum Signed Message:\n32", keccak256(payload)))`.
- `deal()` sets the balance slot but NOT allowance — every `transferFrom` path in the flow needs its own `vm.prank(user); token.approve(...)` before use. Do all approves in `setUp` with max allowance.
- When tuning exploit parameters (e.g. session duration = stipend/price), compute the required value from the LIVE numbers probed in step 2, not from repo defaults — deployed config often differs (caps, fees, price bounds).
- `vm.warp` across reads of `block.timestamp` triggers lint `environment-read-across-mutation`; capture the timestamp into a local before warping if it matters.
- Read the claim/payout function's time gate BEFORE asserting a drawn amount: many reward paths pay only once `block.timestamp >= sessionEnd` (or similar anchor) and SILENTLY return 0 before it — a claim asserted mid-window fails as `0 <= 0` and looks like 'bug disproven'. Warp strictly PAST the end anchor (`end + 1`), never to `end - x`.
- Assert the two claims that carry the bug, not every intermediate quantity. Intermediate asserts can pass trivially (e.g. a lock check evaluated after the warp already released the lock) and add noise; the report cites 2–3 log_named numbers max.
- For a recycle/compounding claim, the strongest honest assert is 'second cycle drew value with zero net new capital' (balance delta of the sink across both cycles), not 'windows overlap' — overlap geometry depends on durations and can invert.
- Vendor `lib/forge-std` WITHOUT its `.git` (delete `lib/forge-std/.git` before `git add`) — otherwise git records an embedded repo and clones come up empty.

See references/diamond-and-signature-notes.md for diamond-specific depth.