# sBTC Immunefi Recon Notes

**Date:** 29 July 2026
**Program URL:** https://immunefi.com/bug-bounty/sbtc/
**Max Bounty:** $250,000
**Live Since:** 02 July 2026 (~27 days old — still fresh!)
**Requirements:** PoC Required, KYC Required

## Program Summary

sBTC is a 1:1 Bitcoin-backed asset on Stacks. Users lock BTC on Bitcoin L1 to mint sBTC on Stacks L2. Powered by a signer network using WSTS (threshold signatures).

Categories: Bitcoin, Infrastructure, Blockchain, Bridge, Rust, Clarity, Bitcoin Script

## Rewards

| Threat Level | Max | Min | Primacy |
|---|---|---|---|
| Critical (Blockchain/DLT) | $250,000 | $25,000 | Rules |
| Critical (Smart Contract) | $250,000 | $25,000 | Rules |
| High | $25,000 | $5,000 | Rules |
| Medium | $5,000 | $1,000 | Rules |
| Low | $1,000 | flat | Rules |

**Critical reward calculation:** 10% of funds directly affected, capped at $250K. Minimum $25K to discourage withholding.

## Assets in Scope

| # | Asset | Repo Path | Added |
|---|---|---|---|
| 1 | sBTC smart contracts | `sbtc/tree/main/contracts/contracts` | 2 July 2026 |
| 2 | Emily implementation | `sbtc/tree/main/emily` | 2 July 2026 |
| 3 | Signer implementation | `sbtc/tree/main/signer` | 2 July 2026 |
| 4 | Deposit library | `sbtc/tree/main/sbtc` | 2 July 2026 |
| 5 | WSTS library | `sbtc/tree/main/wsts` | 13 July 2026 |

**Repo:** https://github.com/stacks-sbtc/sbtc

## Impacts in Scope

### Critical
- Direct loss of funds
- Permanent freezing of funds (fix requires hardfork)
- Direct theft of any user funds (at-rest or in-motion), other than unclaimed yield
- Protocol insolvency

### High
- Signers not being able to confirm new transactions (sustained total sBTC shutdown)
- Temporary freezing of funds

### Medium
- Emily API crash preventing correct processing of deposits/withdrawals
- Temporarily freezing sBTC transactions

### Low
- DoS by brute-force or simple resource exhaustion
- Modification of STX transaction fees outside design parameters

## Stipulations (Important!)
- Non-Critical vulns affecting <1% users → downgrade 1 severity
- Non-Critical impacts requiring malicious signer → downgrade 1 severity
- Non-Critical DoS requiring malicious signer → downgrade 1+ severity

## Out of Scope
- Attacks on 3rd party services (AWS, Datadog)
- Sub-optimal default config
- Phishing / social engineering
- Findings already in GitHub issues, PRs, or previous audits
- Known CVEs, security advisories, public forum disclosures
- Findings from active third-party assessments
- Duplicates from: stacks.org/audits, stacks-ii-attackathon, stacks-i-attackathon
- Novel attack methods → same impact ALLOWED
- Attacks requiring Bitcoin miner cooperation
- Theoretical attacks without PoC
- Automated scanner results without functional PoC

## Attack Surface Analysis

### High-Value Targets
1. **Bridge peg-in/peg-out flow** — where BTC gets locked on Bitcoin and sBTC minted on Stacks. If we can mint sBTC without locking BTC, that's direct theft → Critical.
2. **Signer threshold** — how many signers needed? Can we bypass? (Note: malicious signer stipulation might downgrade)
3. **WSTS library** — threshold signature scheme. New addition (13 July), least audited. Key generation, signing, verification — bugs here could be catastrophic.
4. **Deposit library (`sbtc/`)** — Rust code handling deposit validation. Integer overflow, validation bypass.
5. **Emily API** — off-chain service processing deposits/withdrawals. API crash is only Medium, but could be entry point for something bigger.

### Tech Stack
- **Stacks L2:** Clarity smart contracts (non-EVM, Lisp-like)
- **Signer/SBTC/WSTS:** Rust
- **Emily:** Rust (likely Actix or Axum web framework)
- **Bitcoin L1:** Bitcoin Script for peg-out transactions

## Documentation
- Official docs: https://docs.stacks.co/learn/sbtc
- Repo: https://github.com/stacks-sbtc/sbtc

## Research Priority
1. Clone repo → map architecture → read all in-scope code
2. Focus on WSTS (newest, least audited) and bridge flow
3. Check existing GitHub issues and PRs for disclosed but un-fixed bugs
4. Build threat model for peg-in/peg-out