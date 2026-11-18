# sBTC Immunefi Bug Bounty — Case Study

**Date:** 29 July 2026
**Researcher:** Dexanode
**Platform:** Immunefi
**Max Bounty:** $250,000

## Program Details

- **Repo:** github.com/stacks-sbtc/sbtc
- **Tech Stack:** Rust, Clarity, Bitcoin Script
- **Live Since:** 2 July 2026
- **Scope:** 5 assets — smart contracts, Emily API, signer, deposit library, WSTS
- **Submission Fee:** $75 non-refundable
- **KYC:** Required
- **PoC:** Required

## Recon Process

1. Cloned repo with `git clone --depth 1`
2. Audited Clarity smart contracts under `contracts/contracts/`
3. Cross-referenced against Attackathon I & II known issues (on Immunefi reports site)
4. Checked Stacks audits page for prior findings
5. Wrote full report to `/root/sbtc-audit/REPORT_sBTC_BUG_BOUNTY_Dexanode.md`

## Findings Discovered

| # | Severity | Title | Status |
|---|----------|-------|--------|
| 1 | Critical | Signer Threshold Bypass via rotate-keys-wrapper | Fresh — no known duplicate in Attackathons |
| 2 | Critical | Withdrawal Fee Mismatch → Fractional Reserve | Partially overlaps Attackathon I #38460 — needs novel-path justification |
| 3 | Critical | Cross-Chain Reorg → Unbacked sBTC Mint | Fresh — no known duplicate |
| 4 | High | Batch Signer Rotation Race Condition | Self-downgraded (Clarity atomicity prevents partial execution) |

## Outcome

**Not submitted** — discovered $75 non-refundable submission fee during submission prep. ROI calculation didn't justify the cost given the competitive landscape (multiple Attackathons already done).

## Key Lessons

1. **Always check for submission fees BEFORE writing detailed reports** — Immunefi programs can charge per-submission. sBTC charged $75.
2. **Cross-reference Attackathon/I findings thoroughly** — two Attackathons produced 30+ findings. Any overlap = auto-reject.
3. **Save work to filesystem** — report at `/root/sbtc-audit/REPORT_sBTC_BUG_BOUNTY_Dexanode.md` survived session reset.
4. **Clarity smart contracts** use checked arithmetic by default — overflow/underflow exploits are harder than in Solidity.
5. **Bitcoin bridge bugs** often involve cross-chain timing/reorg scenarios that are hard to PoC but have maximum impact.