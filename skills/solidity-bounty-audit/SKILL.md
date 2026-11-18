---
name: solidity-bounty-audit
description: Use when manually auditing a Web3 bounty's Solidity repos.
version: 1.0.0
author: Miku (curator)
license: MIT
metadata:
  hermes:
    tags: [security, solidity, bug-bounty, web3]
    related_skills: [hack-skills:smart-contract-vulnerabilities, hack-skills:defi-attack-patterns, superagent-bug-bounty]
---
> These are reusable audit notes, not standing authorization. Verify current program scope and terms. Test only on authorized assets and local forks. Treat dates, prices, paths, accounts, tools, and prior program findings below as examples to recheck. Ask the user before spending money, submitting reports, publishing PoCs, or sending messages.


# Manual Solidity bounty review workflow

## When to Use
Load when the task is a manual code review of an authorized bug bounty target's on-chain Solidity repositories — before or instead of running the hack-skills vuln-class playbooks. This skill is the workflow shell; the playbooks are the per-vulnerability depth.

Scope note: only for authorized targets (live bounty programs, Immunefi/Sherlock/Hats scope, or user-owned contracts). Record program terms (payout tiers, KYC, submission fee, Primacy of Impact, out-of-scope traps) BEFORE reading code — they decide whether a finding is payable.

## Workflow

1. **Scope first.** Pull the program page (immunefi.com/bug-bounty/<target>/information/ and /scope/), the asset list, and the known-issues repo if one exists. Anything whose root cause matches a known issue, a public audit finding, or a fix-pending item is a duplicate — skip it, not just that exact function.
2. **Recon repos.** `git clone --depth 1` the audited repos. Inventory non-test `.sol` files, line counts, and the audit PDFs (extract with a venv'd `pypdf`; PEP 668 blocks system pip). Read known-issue indexes before the code so the read order targets fresh surface.
3. **Build & test before analyzing.** Install foundry (`curl -L https://foundry.paradigm.xyz | bash; foundryup`), then per repo: install npm/submodule deps, `forge build`, `forge test`. Passing suites tell you what the team already covers; failures tell you where the seams are. A review without a working build cannot validate reachability claims.
4. **Read in impact order, not file order.** For an AMM/oracle stack: the oracle write/verification path first (Critical impact), then the consumer's quote shaping and guards, then the swap/settlement core, then fee accounting, then periphery. Read the pool's `inSwap()` binding and every external call's balance-check direction — settlement order (pay-out before pull-in) plus a reentrancy guard is a common safe pattern; verify the guard is transient-scoped per action id.
5. **Verify reachability before believing a candidate.** For each 'this could underflow/overflow/misprice' lead, trace the value's full provenance to a factory constant or constructor validation. Example pattern: an unchecked `1e6 - uint(-dist)` looks catastrophic until the factory's `HARD_MIN_*_LIMIT` proves every stored value stays above the bound. Unreachable findings waste the whole report.
6. **Distinguish bug from documented accepted risk.** Protocol authors embed long comments admitting trade-offs (namespace takeover, surplus-sweep donations, trader-favorable dust rounding). In-code 'assumption'/'accepted risk' comments are wontfix — never submit them.
6. **Mainnet recon before deep fuzzing.** Find the deployed config first — many code-level leads die at the deploy layer. Protocol docs usually expose markdown: `<docs-host>/<path>.md` plus an `llms.txt` index; the public API often has a metadata endpoint listing live pools with provider/extension addresses (no key needed on public tiers). For each in-scope pool, call the provider's immutability knob (e.g. `MUTABLE_PARAMS()`, `source()`) on-chain — a mutable-flagged design flaw is unreachable when every live deployment froze it at construction.
6. **Quantify misallocation losses against the OPTIMAL split, not the baseline.** For route-weight/allocation bugs the route WITH the attacker often pays MORE than without (the attacker's capital is genuine capacity, and the gate never tries the better split), so comparing with/without shows no loss. Compute the optimal allocation of the same order across the same venues (grid/waterfilling sweep on the venues' own curves, outside the code under test) and report loss = optimal − actual. Measure the real numbers with a fixture-size sweep before drafting; a model estimate can be off by 4x in either direction.
7. **Persist findings incrementally.** Write `findings.json` (target, env/test status, paths reviewed, candidate leads each with a reachability verdict, next steps). Never report 'no bugs found' as final without stating which paths were cleared and which are still open.

## Pitfalls

- Kill a candidate the cheap way first: (a) in-code 'accepted risk' comment, (b) deploy-time immutability, (c) docs framing it as intended behavior. All three are wontfix — check them before writing a PoC.

- Never fabricate test/build output. Long `forge test` runs can return exit 0 with invisible output; when stdout is empty, re-run via a subprocess capture (`subprocess.run([...], capture_output=True)`) and parse the `Suite result` lines for real pass/fail counts before quoting numbers.
- Skip audit-report-covered root causes entirely; re-reporting a known root cause with a different symptom is an automatic duplicate.
- When a bounty's Critical tier requires minimum funds-at-risk, a bug that only griefs or gas-griefs is not a Critical lead — grade candidates against the payout matrix, not severity intuition.
- Off-chain-only behaviors (e.g. `tx.origin == address(0)` read-bypass branches) are dead ends on-chain — confirm the branch is genuinely unreachable before spending time on it.
- Scanning a target's event history through free public RPCs is usually a dead end: most forbid archive queries or cap `eth_getLogs` at small block ranges, and a chunked scan over weeks of blocks finds nothing for a same-address-everywhere deployment. Use the protocol's public API/docs index to enumerate live assets instead — it is faster and returns pool→provider/extension wiring the logs don't.
- A deployment can reuse audited addresses with DIFFERENT bytecode (deterministic deploys with per-chain constructor args, or builds never pushed to the public repos — check each provider's `version()` string against the repo; unknown version strings mean unaudited custom logic, but also out-of-scope risk tiers). Read the deployed contract, not the repo, as ground truth.
- Run heavy builds (`via_ir = true`, hundreds of files) as a background terminal process with completion notify and wait — a foreground timeout kills the run and wastes the whole compile. Cached artifacts make later `forge test` runs fast; keep the workspace warm.
- In an allocator PoC, place the attacker pool at the SAME price as the honest venues — a pool priced off-market is filtered by the price band before allocation ever sees it, and the PoC fails for the wrong reason.
- Use the target repo's own test mocks and idiom (grep `test/` and `test/mocks/` for the contract kind you need) instead of writing new mocks from spec — house mocks already answer the project's quirks (extsload shapes, fee encodings, walk semantics) that a fresh mock gets subtly wrong.
- Keep PoC files untracked and production code untouched (`git status --short` to verify): one untracked test file is the whole footprint a bounty submission needs.
- Bounty rules forbid testing on live mainnet or third-party contracts — all dynamic work must be local forks. Enumerate config on-chain read-only (calls, `eth_getLogs`), but every transaction-level PoC runs against a fork.
