---
name: bug-bounty-triage
version: 1.1.0
author: hermes-curator
license: MIT
description: Use when the user starts a Web3 bug bounty target.
tags: [web3, security, bounty]
related_skills: [superagent-bug-bounty, hack]
---
> These are reusable audit notes, not standing authorization. Verify current program scope and terms. Test only on authorized assets and local forks. Treat dates, prices, paths, accounts, tools, and prior program findings below as examples to recheck. Ask the user before spending money, submitting reports, publishing PoCs, or sending messages.


# Bug Bounty Triage

Workflow for vetting and starting a Web3 bug bounty target. Hunting technique lives in the user-installed `superagent-bug-bounty` / `hack-skills` packs — this skill covers getting from 'a program link' to 'a clean, prioritized attack surface'.

## User context
- User is 0xDexa: casual Indonesian ('bro/gue/lu' register), wants fast conclusions, Web3 focus (EVM, Solana, DeFi).
- Prefers FREE-submission programs — filter out any program with a deposit, submission fee, or burn requirement before presenting options.
- Report in his casual style but keep technical content dense and structured.

## When to Use
- The user names a bounty program, gives an Immunefi/Cantina link, or asks to hunt/audit a protocol with a live bounty.
- Not for: general security research without a bounty, or CTFs.

## Procedure
1. **Vet the program page itself, never a platform summary.** Extract from the program page: max/min payouts, submission fee or deposit (Cantina programs often charge $10–$500; flag them), KYC requirement, PoC requirements, prohibited activities (mainnet testing is usually banned — local fork only), and Primacy of Impact vs Rules.
2. **Capture in-scope impacts verbatim** (the severity-tiered impact list) and the out-of-scope exclusions. The exclusions are the traps: trusted roles, oracle data assumed correct, MEV within slippage, attacker-created-pool downgrades, rounding thresholds. A finding that lands in an exclusion is wasted effort.
3. **Clone ALL scoped repos upfront** into a per-protocol workspace dir (`~/<protocol>-bounty/`) with `git clone --depth 1`. Count Solidity files and list non-test/mock contracts to map the attack surface.
4. **Read known issues AND the public findings tracker BEFORE hunting.** Programs publish a known-issues repo/README (e.g. `<protocol>xyz/Known_issues`) with audit report PDFs, contest results, and a 'fix pending' table. Self-run bounty desks additionally expose a public tracker of every filed report — scrape the full list (title + status + tier) into `tracker_all.json` before drafting anything. Issues listed there — and anything sharing a ROOT CAUSE with them — are ineligible. List the excluded root causes explicitly to the user before deep-dives.
5. **Prioritize attack surface by the program's own Critical impact definitions**, mapping each impact to concrete contracts (e.g. 'oracle accepts update without valid signature' → the oracle/verification contracts). Prefer fresh surfaces: recently launched programs mean fewer prior reports.
6. Present the summary: payouts, traps, known-issue red zones, ranked attack-surface list with contract names. Ask before starting deep-dives.

## Multi-lane audit file (per-protocol known-issues cache)
When the workspace has a local blacklist of prior audit findings (e.g. `~/<protocol>/known_issues_blacklist.md` with per-contract findings from audit PDFs), maintain it as the single dedupe source across lanes: append each lane's conclusion as a compact section (finding → fix status at HEAD, one line each). Always cite the exact fix mechanism found in HEAD (e.g. 'selector rejected via FlashLoanInBatch', 'tombstone checked in _lzReceive') when marking a finding closed — the blacklist entry must prove the fix was verified in code, not assumed from a report's 'RESOLVED' label. Every lane starts by reading the blacklist; every lane ends by appending its verdict so parallel lanes don't rediscover the same issues.

## Multi-round farming
After the first submission batch, move to tracker-farming mode: see references/tracker-farming.md (scrape the desk's public tracker, gap-map it, dispatch subagents only into white space with the blacklist injected).

## Pitfalls
- Check submission cost on the actual program page, not the platform — the same platform (Cantina) hosts both free and deposit-gated programs.
- Treat the known-issues 'fix pending' table as a root-cause exclusion zone, not a component list — a different bug caused by the same flawed code is still a duplicate.
- Note audit-report links at vetting time; unpatched disclosed vulnerabilities in them are ineligible by default.
- NEVER draft or submit a report before grepping the scraped tracker titles for the same root cause — self-run desks accumulate hundreds of public findings, and a dupe costs the submission and your credibility. When a prior reporter's own 'suggested fix' names your exact mechanism, it is a dupe even if the file paths differ.
- When dispatching audit subagents, inject the scraped tracker blacklist into every task prompt AND require a `tracker_check` field in each finding — a subagent cannot dedupe against findings it was never told about.
- Use tracker triage stats as an EV gate: many submissions with tiny total paid-out means the desk rejects aggressively — factor that into target ranking alongside payout ceilings.
- For 'is this program actually paying' questions on audit competitions: verify the prize pool is escrowed on-chain (a public vault address with funds held) rather than a promised figure; a vault-backed pot with an 'unlocks if ≥1 valid bug' clause is the strong signal.
- Severity-label latent bugs honestly: if a flaw is gated behind a config constant that is currently zero/disabled, say so in the report — a 'Critical once X is enabled' claim without the caveat gets downgraded and burns trust; the caveat plus any live divergence angle survives triage.

## References
- references/free-program-sources.md — aggregation sources and heuristics for finding live free-submission programs.
- references/immunefi-vetting-checklist.md — what to extract from an Immunefi program page.
- references/tracker-farming.md — multi-round hunting on desks with public findings trackers; per-protocol known-issues cache maintenance.
- references/foundry-audit-env.md — Foundry repo setup (submodules, node_modules, forge PATH) and PoC/dedupe discipline for auditing at a pinned HEAD.
