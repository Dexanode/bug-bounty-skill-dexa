# Foundry Audit Environment Setup & Dedupe-PoC Workflow

Setup steps and verification habits for auditing a Foundry repo at a pinned HEAD during a bounty lane.

## Environment setup (do this once per repo, in background)
1. `git submodule update --init --recursive` — run as a background process with notify; it can take several minutes. Foreground timeout kills it mid-way and leaves submodules half-populated (an empty `lib/<dep>/` dir is the tell).
2. npm-based deps (`node_modules/`) install with `npm i --legacy-peer-deps --no-audit --no-fund --ignore-scripts` in the background. If a nested lib (e.g. a toolchain package under node_modules) has its own unfetched submodule, clone the missing repo directly into its expected `lib/` path.
3. Verify build with `forge build` BEFORE reading code deeply — compile errors reveal remapping gaps that would otherwise be discovered at test time.
4. Run the scoped test suite with `PATH=$PATH:~/.foundry/bin forge test --match-path "<lane>/*"`. Foundry may not be on the default PATH in fresh sessions; prefix the PATH rather than assuming failure.
5. Fork tests failing on missing `MAINNET_RPC_URL` are expected without an RPC endpoint — they don't block unit/integration verification. Note them as env failures, not code failures.

## PoC discipline
- Write PoC tests under a temp dir in the test tree so `forge test --match-contract <Poc>` compiles against the repo's remappings; move the final file OUT to the audit workspace afterwards and delete scratch artifacts (package-lock.json etc.) so `git status` on the repo stays clean.
- Reuse the repo's own test fixtures (mock tokens, mock endpoints, deploy helpers) instead of hand-rolling mocks — hand-rolled mocks drift from the real interfaces and waste compile cycles.
- When PoC confirms behavior that matches an existing audit finding, keep the PoC file as DUPLICATE EVIDENCE in the audit workspace, labeled with the original finding ID — never submit it as new.
- When a PoC contradicts the expected exploit (reverts with the intended guard error), that is a finding of 'closed' — record the guard mechanism in the blacklist entry.

## Dedupe heuristics for known-audit repos
- Check the pinned library versions for the class of bug (e.g. OZ ECDSA >= v5 enforces low-s, closing malleability) before hunting that class.
- A fix that pattern-matches one selector/function often leaves sibling entrypoints: check the sibling selector/flag path explicitly (e.g. nested-callback guards that only cover one initiator flag or intent-hash preimage) — either it is a real gap (report) or recording it as verified-closed strengthens the blacklist.
- Report honestly when a lane yields nothing: state which attack classes were verified closed and which are duplicates. A clean verdict with named closed lanes is valuable output, not a failure.
