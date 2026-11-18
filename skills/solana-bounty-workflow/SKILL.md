---
name: solana-bounty-workflow
description: Use when auditing a Solana/Anchor bug bounty end to end.
---
> These are reusable audit notes, not standing authorization. Verify current program scope and terms. Test only on authorized assets and local forks. Treat dates, prices, paths, accounts, tools, and prior program findings below as examples to recheck. Ask the user before spending money, submitting reports, publishing PoCs, or sending messages.


# Solana / Anchor Bounty Workflow

Class-level procedure for auditing any Solana/Anchor bug bounty. Target-specific facts (repo layout, build commands, known-issues lists) belong in per-target recon files or target references, not here.

## Step 1 — establish what source actually exists
- Find the public repo (GitHub org page, docs "audits" page), `git clone --depth 1`, and record the last commit date: a repo still being published is the only place fresh findings can live.
- **Inventory before trusting the docs' architecture diagram.** Closed-source programs are common: a monorepo may publish only the core program + admin registry while CLMM / orderbook / tranching / strategy vaults ship as IDLs only. `ls programs/ libraries/` shows the real surface in one call.
- Read the bounty page for: submission channel (often email-only), payout tier split (contracts vs app), severity scale, and the explicit out-of-scope list (third-party deps, already-audited/public findings, DoS without fund impact).

## Step 2 — extract audits, then MAP COVERAGE BY GREPPING IDENTIFIERS
Scope prose in an audit PDF and the audit's actual reach are different things. Do not read the "Audit Scope" paragraph and conclude a module is covered.

1. Extract every audit PDF to text in one directory. Recipe (works for any target, keeps the system Python clean):
   `uv venv /tmp/pdftool --python 3.11 && uv pip install --python /tmp/pdftool/bin/python pypdf`, then a small pypdf loop over `audits/*.pdf` writing `.txt` alongside.
2. For each module you plan to hunt, grep the extracted text for its own identifiers — type names, instruction names, crate names:
   `for f in *.txt; do echo "== $f"; grep -a -c -i "MarketTwo\\|trade_pt\\|buy_yt\\|sell_yt" "$f"; done`
   Use `-a`: pypdf output can trip binary detection and grep silently skips the file otherwise.
3. Zero hits across every report = that module is unaudited, regardless of what the audit titles imply. Cross-check with a hit that SHOULD exist (a type the report quotes in a code excerpt) to prove the grep itself works.
4. Separate "audited at the integration layer" from "audited": a strategy/vault integration audit that greps the AMM instruction name only validates the caller's hook, not the AMM math.

The highest-value lane on a well-covered target is usually the most fundamental module nobody audited — the pricing/AMM math every other program relies on.

## Step 3 — lane order for a fresh target
1. Pricing / trade math (curve, fee decay, rounding, state precision).
2. Liquidity add/remove + LP share accounting.
3. Emissions / farm index math and claim paths.
4. Admin surface (registry, tiering, settings actions).
5. Value-precision lanes last (f64 in account state, cumulative drift, manipulation via many micro-ops).

Report per lane, not per file: verdict, what was verified clean and why, candidates with severity, next lane. Give a running verdict, not a file-by-file walkthrough.

## Method (dedupe-first)
Known-issues file (SECURITY.md / docs page) + extracted audit texts **before** any report. Post-audit-fix code that reintroduces an ACK'd issue is still a duplicate. Verify a candidate in code end-to-end, then PoC before claiming. Keep candidate notes in a per-target recon file outside the repo (`~/<target>/recon_notes.md`) so lanes accumulate across sessions.

## Pitfalls that cost time
- Rounding is only provably pro-protocol if you check BOTH sides of every conversion: input magnitude, output magnitude, and the fee conversion separately. One direction favoring the user is a finding; all favoring the pool means the lane is clean — stop looking there.
- Tracked-balance designs (account struct tracks `x_balance` separately from the token escrow) are not automatically safe: verify every mutation goes through the tracked field, and check what a direct token donation does (usually unclaimable dust, not profit).
- "Leftover / dust / surplus is gifted to the pool" is a user-loss pattern, not protocol loss. At most Low, usually inside "no fund impact" exclusions — note it, don't build a report around it.
- Yield-index math: advance the global index BEFORE any balance change, and `checked_div(delta, staked).unwrap_or(ZERO)` silently burns accrual whenever `staked == 0` — ask whether protocol-owned emissions are discarded, not whether users can steal.
- Admin tiering: verify a "pause" role can only clear flags (`(new & !current) == 0`) and that value-moving settings require the higher tier. A tier that can enable flags is a design choice to note, not a bug.
- PoCs live OUTSIDE the repo (`~/<target>/audit/`), keep the repo tree clean.
- Shell: run downloads sequentially in the foreground. Backgrounded `curl ... &` loops closed with `wait` inside one terminal call returned no usable output; a plain sequential loop does.

## Toolchain + build/test
- Check `which anchor cargo solana` before assuming anything is installed; install order rustup → cargo → avm → `avm install <version>` → Agave CLI.
- **Two separate .so builds per target, never shared**: TS tests (LiteSVM) need the LOCALNET program ID baked in; Rust integration tests need the MAINNET ID. Anchor error 0x1004 / `DeclaredProgramIdMismatch` = .so program ID vs test binary mismatch — pick the right build for the right stack.
- Fast syntax check without SBF: `cargo check -p <program> --no-default-features --features custom-heap`. Lib unit tests without .so: `cargo test -p <program> --no-default-features --features custom-heap --lib`.
- First full compile of a host test binary links the program crate: expect 5–15 min; reuse the target dir cache.

## Precision-type facts to check per target
- I80F48 fixed-point (marginfi-style) vs f64 (exponent curve math, and f64 persisted in account state): check what precision the target uses before reasoning about manipulation or drift.
- Flash-loan/flash-swap flag sets: order-blocking flags include an in-flash-loan marker; PT/YT flash swaps charge the fee on YT value rather than full notional.
