---
name: solana-bounty-hunting
description: Use for Solana/Anchor bounty audit setup and historical marginfi-v2 examples; recheck current program facts.
---
> These are reusable audit notes, not standing authorization. Verify current program scope and terms. Test only on authorized assets and local forks. Treat dates, prices, paths, accounts, tools, and prior program findings below as examples to recheck. Ask the user before spending money, submitting reports, publishing PoCs, or sending messages.


# Solana Bounty Hunting (Project 0 / marginfi-v2)

## When to Use
Load when auditing, PoC-ing, or submitting reports for a Solana/Anchor bounty — currently Project 0 (marginfi-v2). Covers repo build/test, toolchain install, PoC conventions, and dedupe method.

## Repo facts (marginfi-v2)
- Repo: `~/p0/marginfi-v2` (shallow clone — no git history). Bounty: email-only `security@mrgn.group`, severity per Immunefi, Critical 2% FaR $50k–500k, High $10k–50k, **PoC on localnet required, mainnet-only**.
- `SECURITY.md` (~53k chars) is the known-issues list — READ FULLY before reporting. It even credits accepted findings; items on it are duplicates.
- `AGENTS.md` in repo root has authoritative build/test notes (see below).
- 16 audits in `audits/` (PDFs — extract text with a venv pypdf: `uv venv /tmp/pdftool && uv pip install --python /tmp/pdftool/bin/python pypdf`). ackee Jun26 FULL (M6 stop-loss slippage ACK'd), sec3 Aug26 CB+orders, adevar Sep26 rebalance+premium+oracles, sec3 Dec26 fixedPrice draft. Dedupe against audit findings before reporting.

## Toolchain (NOT yet installed on this host — install first)
Rust 1.90.0 (`rust-toolchain.toml` handles via rustup), Anchor CLI 1.0.2, Agave/Solana CLI 3.1.13, Node 24, Yarn 4. Install order: rustup → cargo → avm → `avm install 1.0.2` → Agave CLI. Verify with `anchor --version && solana --version`.

## Build/test — two separate .so builds, never share them
- **TS tests (LiteSVM, `tests/*.spec.ts`)** need the LOCALNET program ID baked in:
  `anchor build -p marginfi -- --no-default-features --features custom-heap` → `target/deploy/marginfi.so` + refreshes `target/idl/marginfi.json`, `target/types/marginfi.ts`.
- **Rust integration tests** (`programs/marginfi/tests/`) need the MAINNET ID `.so`: `./scripts/build-workspace.sh` → `target/sbf/deploy/`, host cache in `target/host/`. Run: `SBF_OUT_DIR="$PWD/target/sbf/deploy" CARGO_TARGET_DIR="$PWD/target/host" cargo nextest run -p marginfi --features=test,test-bpf`.
- Fast syntax check, no SBF: `cargo check -p marginfi --no-default-features --features custom-heap`.
- Lib unit tests (no .so): `cargo test -p marginfi --no-default-features --features custom-heap --lib`.
- Build fix: if `found invalid metadata files for crate juplend_mocks`, delete stale rlibs then `anchor build -p mocks --ignore-keys` before `anchor build -p marginfi ...`.
- Run single TS spec: `yarn run ts-mocha -p ./tsconfig.json -t 1000000 tests/16_orders.spec.ts --exit --require tests/rootHooks.ts`.
- TS error "Unresolved accounts" in AccountsResolver = stale IDL → rerun `anchor build -p marginfi`.
- Test slices: `anchor run basic-tests|kamino-tests|drift-tests|solend-tests|juplend-tests|emode-tests|pyth-tests|limits-tests|staked-tests|bankruptcy-tests|all-tests`.

## Other Solana targets (session learnings)

### Hastra (provenance-io/hastra-sol-vault) — CLOSED 0-reportable, Nov 2026
- Bounty: $100k USDC, free email/form submission at bugbounty.hastra.io, local-fork testing only (SECURITY.md in .github/). Programs: vault-mint (USDC→wYLDS 1:1, merkle reward epochs, admin 2-step redeem), vault-stake (wYLDS→PRIME at Chainlink Data Streams V7 price; same crate built per-pool via `pool-*` features → different program IDs; AUTO/SMB = same code, own program id).
- Dedup pool: Informal Systems Q3 2025 (9 findings ALL fixed: vault-account ownership Critical + inflation attack Medium), Sherlock Apr 2026 (staleness from observations_timestamp), audit-fix Aug 2026 (complete_redeem expected_amount + LastRewardsEpoch succession), Trident stateful fuzz Oct 2026 (invariants per flow, coverage gate). ~5.5k lines, hardened: stack-height CPI gating, seed-pinned vault/config PDAs, 4-layer reward caps (bps/period/cooldown/lifetime), overflow-checks=true release.
- Known-by-design (don't report): complete_redeem/cancel/sweep NOT gated on pause (README pause table, fuzz asserts it); admin centralization (≤5 admins freeze/burn/sweep); wYLDS minted on claim without USDC backing (off-chain-funded rewards by design).
- Lesson: fresh bounty (12 days old) ≠ fresh code — check audit PDFs (project site) + git log audit-fix commits BEFORE hunting.

### General method add-ons
- GitHub API rate-limit (403 unauthenticated) → use `git ls-remote` for PR watching instead of API; cron watch pattern: ls-remote refs/pull/*/head, diff vs cached file, alert only when contract-logic .sol files change.
- Solana review order: guard.rs (auth/CPI gating) → account_structs.rs constraints (seed pins, owner checks, init vs init_if_needed) → processor.rs → state.rs (LEN math vs Borsh vecs) → tests (grep it( = dedup map) → fuzz/regression harness.
- Solana checks to always sweep: delegate overwrite on approve (single-delegate SPL), close-account rent targets, UncheckedAccount + manual seeds (bypasses Anchor constraints), feature-gated declare_id! per build, direct-only vs CPI-only stack-height pairs, seeds::program = calling_program PDA-signer CPI auth.

## PoC conventions
- Store PoCs OUTSIDE the repo (pattern: `~/p0/audit/`), keep repo tree clean.
- First `cargo nextest` compile takes 5–15 min (host test binary links the marginfi crate); reuse `target/host/` cache.
- Anchor error 0x1004 / `DeclaredProgramIdMismatch` = .so program ID vs test binary ID mismatch — pick the right build for the right stack.
- Key domain facts: I80F48 fixed-point math throughout; ORDER_BLOCKING_FLAGS includes ACCOUNT_IN_FLASHLOAN; premium accrues in NATIVE token units (debt_tokens × rate × time); partial repay settles premium FIRST then principal; liquidation premium cap 25% (patch 0.1.12a); receivership liquidation measures seized/repaid in equity terms with cached prices.

## Method (carry over from EVM skills)
Dedupe-first: SECURITY.md + audit texts before any report. Verify candidates in code, then PoC on localnet before claiming. Fresh surfaces as of Nov 2026 first pass: kamino/drift/juplend integration accounting (deposit/withdraw/harvest_reward/add_pool), staked-collateral oracle paths, price.rs (3.7k lines, fixed-price + pulses + CB). Reviewed & clean-ish: order/liquidate/withdraw/borrow/repay/rebalance/premium/rate_limiter/admin ixs — see `~/p0/p0_recon_notes.md`.
