---
name: bug-bounty-hunting
description: >-
  Bug bounty program analysis and vulnerability hunting workflow. Use when
  the user wants to find bugs in a bug bounty program (Sherlock, Immunefi,
  HackenProof, etc.), audit smart contracts or web apps for reward programs,
  or prepare vulnerability submissions.
version: 1.0.0
author: Syche (Hermes Agent)
license: MIT
metadata:
  hermes:
    tags: [bug-bounty, security, audit, smart-contract, web3, immunefi, sherlock]
    related_skills: [hack, defi-attack-patterns, smart-contract-vulnerabilities, race-condition]
---

# Bug Bounty Hunting

End-to-end workflow for analyzing bug bounty programs, finding vulnerabilities,
and preparing submissions. Covers both smart contract and web/app scope.

## When to Use

- The user shares a bug bounty program URL and wants to find bugs
- The user wants to audit smart contracts for a reward program
- The user asks to "cari bug" or "audit" a specific project
- The user needs help preparing a vulnerability submission

## Platform Differences

| Platform | Deposit | KYC | Rep Gate | Best For |
|----------|---------|-----|----------|----------|
| **CodeHawks** | $0 | No | **None** | 🥇 Best entry point — no rep, no KYC, no fee |
| **HackenProof** | $0 | Often required | **0–150 pts** | Managed programs, SC + web; active audit contests |
| **Code4rena** | $0 | Minimal | None | $50K–$500K pools, competitive |
| **Sherlock** | $250 stake | Required | None | Contest-style, bigger pools |
| **Immunefi** | $0–$75/program | Required | Yes (per-program) | Biggest payouts ($15M max); some programs charge non-refundable submission fee |
| **Cantina** | $0 | Minimal | **None** (bounties) | Ongoing bug bounties up to $7.5M; no deadline, no rep gate for most bounties |

### Cantina Specifics

- **Bug Bounties** (not audit contests): Ongoing, no deadline, no KYC for most programs, no rep gate
- **Active bounties** include Euler ($7.5M), Pendle Boros ($500K), Chronicle Labs ($400K), Liquity ($125K), Phantom ($100K), Makina ($500K), Symbiotic ($500K)
- **Audit Contests**: $200K–$2M pools but invite/rep-gated — skip unless invited
- Targets always accessible — no deadline pressure
- Check `cantina.xyz` or `smartcontractshacking.com` for active bounties
- **Downside**: huge protocols (Euler, Liquity, Pendle) are heavily audited — bug probability is low but payout is life-changing if you find one

### Platform Decision Tree

```
Need to start ASAP, zero barriers? → CodeHawks (First Flight or contest)
Have 80 rep, want HackenProof? → Filter programs ≤ 80 rep
Want biggest payouts ($50K+)? → Immunefi (climb whitehat levels first) OR Cantina bounties (no rep gate)
Have $250 capital? → Sherlock
Web2 bugs only? → HackerOne / Bugcrowd
Prefer team contests? → Code4rena
Want ongoing bounties, no deadline? → Cantina (Euler $7.5M, Pendle $500K, etc.)
```

### HackenProof Reputation System

Profile completion gives **up to 80 free points**:
- Avatar: +30
- Country: +10
- Bio: +20
- Social links: +20

Bug severity → rep points:
- Critical: +100 | High: +50 | Medium: +30 | Low: +10
- Informative: +2 | Duplicate: +5
- N/A: -5 | Spam: -20

Bounty score = total earned / 100.

Common rep gates: 50 pts (e.g., Arcadia, Momentum), 100 pts (1inch, STBL), 150 pts (Starknet, Zynk). Programs with NO rep listed on the page are likely open to all (e.g., Hyperbridge).

### CodeHawks Specifics

- **First Flights**: Weekly/monthly, ~200 nSLOC, NO monetary prize (experience only)
- **Audit Contests**: $5K–$200K pools, 3–21 days, Solidity/Foundry mostly
- No KYC, no fee, no rep gate — subscribe on the platform to get notified
- Check `codehawks.cyfrin.io` or `smartcontractshacking.com` for active contests

## Program Evaluation Protocol (DO THIS BEFORE AUDITING)

This is the single most important step. Follow this order for EVERY program before investing time in code analysis.

### Step 1: Check Reputation Gate
- HackenProof programs show reputation requirement on the program page
- 80 free points available from profile completion
- Programs with NO rep requirement listed = likely open to all
- If rep gate > user's rep → **SKIP**

### Step 2: Check Additional Barriers
- KYC required? (most HackenProof programs require it)
- Submission fee? (HackenProof charges $5/report; Immunefi/Sherlock may have stake)
- PoC required? (almost always yes for smart contracts)

### Step 3: Pull Scope & Clone Code
- Get the exact GitHub repo(s) and commit hashes from the program page
- Clone with `git clone --depth 1` for speed
- Count SLOC: `find . -name '*.sol' -exec cat {} + | wc -l`
- For Rust/Solana: `find . -name '*.rs' -exec cat {} + | wc -l`

### Step 4: Check Audit History
- Search for "[protocol] audit report" on the web
- Check the protocol's docs site for an audit page
- Count how many audit rounds (Sherlock contests, top-tier firms)
- **Rule of thumb:** 3+ Sherlock contests + multiple top-tier firms = extremely low bug probability

### Step 5: Assess Competition Level
- How many submissions already? (HackenProof shows on program page)
- How much already paid out? ($0 = either no bugs found or program is new)
- How many active hackers? (>400 = very competitive)

### Step 6: Assess Codebase Complexity

| SLOC | Assessment |
|------|-----------|
| <1,000 | Very auditable, high bug probability |
| 1,000–5,000 | Good target, manageable |
| 5,000–20,000 | Needs significant time investment |
| 20,000–60,000 | Heavy, multi-day effort required |
| >60,000 | Skip unless very motivated and scope is narrow |

### Step 7: Go/No-Go Decision
- **Go**: accessible (rep ≤ user's), scope small-to-medium, not over-audited, low competition
- **No-go**: rep gate too high, 10+ audit rounds, 100K+ SLOC, 400+ active hackers, $150K+ already paid
- **Borderline**: flag the concerns and let the user decide

### Real Examples from Sessions

| Program | Rep | SLOC | Audits | Competitors | Decision |
|---------|-----|------|--------|-------------|----------|
| Zynk Protocol (Solana) | 150 | 1,927 | Unknown | 6 subs, $0 paid | ❌ Rep gate |
| Arcadia Finance (Solidity) | 50 | 59,853 | 10+ (3 Sherlock) | 82 subs, $750 paid | ❌ Over-audited |
| Starknet Staking | 150 | ~15 files | StarkWare internal | 36 subs, $0 paid | ❌ Rep gate |
| Hyperbridge (Rust+Sol) | 0 | 147,000 | Multiple | 445 hackers, $152K paid | ❌ Too large+competitive |
| RootstockLabs (Immunefi) | 0 | Java+HSM+C | Trail of Bits + others | Est. 2018, 7yr production | ❌ No Solidity in scope |
| Push Chain L1 (DualDef.) | 50 | Go (Cosmos SDK) | Hacken Apr 2026 | 39 subs, $0 paid | ❌ Go, not Solidity |
| Push Chain EVM Gateway SC | 0 | Solidity | Hacken Apr 2026 | Not yet checked | ✅ $10K, Solidity, Aug 3 deadline |
| Push Chain Core Contracts SC | 0 | Solidity | Hacken Apr 2026 | Not yet checked | ✅ $10K, Solidity, Aug 3 deadline |
| Starknet Blockchain/DLT | 150 | Solidity | Multiple | 66 subs, $1K paid | ❌ Rep gate 150 |
| AlphaSec SC | 0 | Solidity | Not checked | Not checked | ⚠️ $30K max, ongoing |
| Horizon Protocol SC | 0 | Solidity | Not checked | Not checked | ⚠️ $60K max, ongoing |
| Euler (Cantina bounty) | 0 | Solidity | Multiple top-tier | No data | ⚠️ $7.5M max, very competitive |
| Pendle Boros (Cantina) | 0 | Solidity | Multiple | No data | ⚠️ $500K max |
| BattleChain (CodeHawks) | 0 | 589 nSLOC | None | Contest | ✅ Submitted (balance-diff Medium) |
| **Metric (Sherlock)** | **$250 stake** | **Solidity** | **Not checked** | **$121K pool** | **⚠️ Ends Jul 27** |
| **Tare (Sherlock)** | **$250 stake** | **Solidity** | **Not checked** | **$31K pool** | **⚠️ Ends Jul 29** |
| **Robinhood (Cantina)** | **$30 deposit** | **Solidity + Web2** | **Unknown** | **$1M max** | **✅ Live — started 8 Sep 2026** |

### CodeHawks Contest Strategy

CodeHawks allows **multiple submissions** in the same contest — submit every unique valid finding. More findings = larger share of the prize pool. Even Informational/Low findings demonstrate depth and can earn discretionary rewards.

**Low-season reality**: The audit contest market can be nearly dead (e.g., July 2026: only 1 active CodeHawks contest, 0 active Code4rena). During low seasons:
- Subscribe to platform notifications (Discord, Twitter)
- Use the downtime to build reputation on HackenProof
- First Flights run weekly/monthly — smaller scope, no cash prize but builds portfolio
- Don't force submissions into over-audited programs just because nothing else is available

### DESIGN.md as a Vulnerability Signal

When a protocol ships a detailed DESIGN.md that preemptively addresses attack vectors (e.g., BattleChain's 316-line document explicitly stating "this is NOT a bug" for common false positives), it signals:
- **High-quality dev team** — they've thought through edge cases
- **Lower bug probability** — documented behaviors are NOT valid findings
- **Read DESIGN.md BEFORE auditing** — or you'll waste hours on documented "bugs"
- **Look for things NOT in DESIGN.md** — undocumented behaviors, test gaps, implementation deviations

## SPA and JavaScript-Bundle API Reconnaissance

Use this branch for closed-source React, Vite, Next.js, or Vue targets. Fetch entry HTML and every referenced JavaScript chunk; search bundles for base URLs, route strings, GraphQL/subgraph endpoints, auth-message construction, embedded contract addresses, ABIs, feature flags, and public tokens. Build API catalog with method, parameters, auth expectation, and evidence location. Test endpoints systematically without exceeding program scope. Distinguish public client identifiers from privileged secrets. Preserve target-specific reverse engineering and economics analysis under `references/absorbed/bug-bounty-hunting/references/absorbed-packages/spa-api-recon/`.

Package integrity note: absorbed package retains original `SKILL.md` and all support files together, so its internal relative paths remain valid.

## Workflow

### Phase 1: Program Selection & Scoping

1. **Cross-platform scan** — sweep all platforms in one session:
   - **CodeHawks**: `codehawks.cyfrin.io/contests` (check for Live/Public)
   - **HackenProof**: `hackenproof.com/programs?languages=Solidity` (filter Solidity, check rep gate)
   - **Cantina**: `cantina.xyz/opportunities/bounties` (Solidity bounties, no rep gate)
   - **Sherlock**: `audits.sherlock.xyz/contests` (needs $250 stake)
   - **Aggregator**: `smartcontractshacking.com/tools/web3-auditing-competitions-and-bug-bounties` (multi-platform)
2. Run the **Program Evaluation Protocol** below on the best 2-3 targets FIRST
3. Extract program page — use `web_extract` on the program URL
3. Identify **scope** (contracts, domains, APIs in-scope)
4. Identify **out-of-scope** items explicitly
5. Note **reward structure** (Critical/High/Medium/Low payouts)
6. Note **severity rules** — some programs have strict definitions (e.g., "recoverable is never Critical")
7. Check **previous audits** — already-audited findings are excluded
8. Mark assets added AFTER the last audit date — these are the best targets

### Phase 2: Reconnaissance

**For Smart Contracts:**
0. **Verify contract exists on-chain first** — before any analysis:
   - `eth_getCode(addr)` returning 0 bytes = contract selfdestructed, not deployed, or was a proxy replaced after upgrade
   - If the JS bundle shows multiple `CONTRACT_ADDRESS` assignments, the latest one is current — old addresses may be deprecated
   - Cross-reference the event emitter address from any working tx (e.g., a burn tx) with the contract address in the JS — they should match
   - For proxy contracts: check EIP-1967 implementation slot; the proxy address has code but the actual logic is elsewhere
1. Find the GitHub repo (search project org on GitHub)
2. Clone locally with `git clone --depth 1`
3. Identify the specific contracts in-scope
4. Read the contract source fully — don't skim
5. Cross-reference with any available ABI or explorer source
6. **Check the vault** — if the contract has a `vault()` function:
   - Read it via `eth_call` and check the return address
   - `eth_getCode(vault_addr)` to see if it's a contract (171 bytes ≈ Gnosis Safe proxy, ~24KB = Safe implementation)
   - If it's a Gnosis Safe proxy: read storage slot 0 for the implementation, call `getOwners()` + `getThreshold()` to understand access control
   - Check vault's ERC20 token balances — this reveals the actual at-risk funds
   - A vault = Gnosis Safe with 3+ owners means the buy contract CANNOT directly move funds — all transfers require multisig approval. This fundamentally changes the exploit approach (target API IDOR or signature replay instead)

**For Web/App:**
1. List all in-scope domains and endpoints
2. Check for API documentation
3. Identify auth mechanism (JWT, OAuth, wallet-based — look for SIWE/EIP-4361 patterns)
4. Map the attack surface (input points, state-changing endpoints)
5. **Download & mine client-side JS bundles** — see `references/absorbed/bug-bounty-hunting/references/js-bundle-recon.md` for the full workflow. This often yields: API endpoints, Bearer tokens, The Graph subgraph URLs, contract addresses, RPC endpoints, and the complete ENDPOINTS object from the minified source.
6. **Test staging/nonprod subdomains separately** — staging apps may use alternate TLDs (`.ai` vs `.xyz`) that resolve differently. Nonprod APIs may have weaker auth or be completely open.
7. **Check both GET and POST** on discovered endpoints — many minified apps serve the same SPA HTML for all routes, but specific API endpoints may only respond to a specific HTTP method.

### Phase 3: Analysis

**Priority targets:**
1. Contracts added AFTER the most recent audit
2. Deprecated-but-not-removed code paths
3. Functions that import libraries but never use them (dead code = incomplete implementation)
4. Storage gaps, upgrade patterns, proxy delegate issues
5. Documentation vs implementation gaps

**Use hack-skills for methodology:**
- Load `hack` skill for routing / attack surface mapping (P0 entry point for 101 hack-skills installed via `hermes skills tap add yaklang/hack-skills`)
- Load `superagent-bug-bounty` for CodeHawks-specific bounty hunting with AI agent workflow
- Load `web3-bug-bounty` for on-chain recon: EIP-1967 proxy detection, function selector extraction, EIP-7702 delegation detection, The Graph subgraph querying, and vesting contract scanning
- Load `defi-attack-patterns` for DeFi-specific (flash loans, oracle, MEV)
- Load `smart-contract-vulnerabilities` for Solidity patterns
- Load `race-condition` for TOCTOU / async bugs
- Load `authbypass-authentication-flaws` for auth vulnerabilities
- Browse full hack-skills list: `hermes skills list | grep -E '(hack-skills/|^recon-|^api-|^auth-|^injection-)'`

### Closed-Source / SDK-Driven Reconnaissance

When contracts are **closed-source** but an SDK exists:

1. **Clone the SDK** (`git clone --depth 1`) — it reveals order structures, signing logic, API calls
2. **Extract ABIs** from the block explorer (function selectors, params, mutability)
3. **Cross-reference SDK types with ABI selectors** — what the SDK sends unsigned = what an attacker can modify
4. **Map the attack surface from SDK code**:
   - What is signed vs unsigned in request payloads?
   - Auth flows (JWT, API keys, subkey registration)
   - Margin/liquidation math in the SDK
   - `on_behalf_of` / proxy / delegate patterns

**StarkNet / Cairo Specific:**

- Contracts have both `snake_case` and `camelCase` selectors — check for validation gaps between them
- `felt252` arithmetic wraps at the field modulus — check for overflow in price/size conversions
- Upgrade pattern: contracts use class hash replacement — check `upgrade` function access control
- StarkNet's sequencer model means mempool visibility differs from Ethereum
- Reentrancy works differently, no `delegatecall`, different storage model

**Worked example:** See `references/absorbed/bug-bounty-hunting/references/paradex-case-study.md` for a full closed-source analysis — Paradex ($500K bounty, StarkNet/Cairo, 6 contracts, SDK-only analysis yielding 6 findings).

### Phase 4: Finding Documentation

For each finding, structure as:
1. **Title** — clear, specific
2. **Severity** — Critical/High/Medium/Low with justification
3. **Description** — what and where
4. **Code Evidence** — line numbers, snippets from repo
5. **Impact** — concrete loss scenario ($ amount, users affected)
6. **PoC Plan** — how to demonstrate (local fork/testnet)
7. **Remediation** — suggested fix

### Phase 5: Submission

- Immunefi: https://bugs.immunefi.com/dashboard/new-submission
- Sherlock: requires `$250` USDC stake per submission
- HackenProof: submit directly on program page

**Before submitting:**
- Verify the finding is NOT in the known audit report
- Check the finding is in-scope
- Have a working PoC ready (Immunefi requires it)
- Choose correct severity asset ("Primacy of Impact" vs specific asset)
- **Check for submission fees** — some Immunefi programs charge non-refundable submission fees ($75 for sBTC). Always check the program page for fee requirements before spending time on detailed report writing. If a fee exists, factor it into the ROI calculation — only submit if the expected reward justifies the cost.

## Common Pitfalls

1. **Skipping the evaluation protocol** — always check rep gate, audit history, and competition level BEFORE cloning code. This session alone avoided 4 dead-end programs (Zynk, Arcadia, Starknet, Hyperbridge) by running the checks first.
2. **Losing focus on the exploit goal** — when the user says "exploit X" or "drain Y", the goal is EXECUTION, not research. Do NOT:
   - Explore tangential features (profitability analysis, unrelated campaigns, economic modeling) unless they directly feed the primary exploit path
   - Write research reports about how the system works
   - Exhaustively probe every dead end — if a path is blocked, quickly verify and pivot
   - Fall into analysis paralysis analyzing every system component
   
   **Rule:** If an investigation doesn't answer "how do we compromise the target?" or "what's the next executable step?", it's off-track. The user will explicitly ask for analysis if they want it — don't pre-emptively research.
2. **"New" programs with $0 paid are gold** — low competition, fresh scope. Starknet programs on HackenProof had 36 subs and $0 paid (July 2026) but the 150 rep gate blocked access.
3. **Heavily audited protocols are traps** — Arcadia Finance: 10+ audit rounds, 3 Sherlock contests, 60K SLOC. 82 submissions, only $750 paid. Probability of finding new Medium+ ≈ 0%.
4. **"Primacy of Impact" selection** — use this for Critical/High when impact spans multiple assets or when the bug is in the security model, not a specific contract.
5. **Already-audited findings** — always cross-reference the published audit report before submitting. Any finding mentioned there is NOT eligible.
6. **Rep gate check is mandatory** — HackenProof programs vary from 0 to 150 rep. Starknet programs consistently require 150. Check before any code analysis.
7. **Doc vs implementation gap is a valid finding** — if docs claim a security feature that code doesn't implement (e.g., EIP-712 enforcement), that's typically a Medium finding ($2,000). Worth pursuing because few researchers check docs.
8. **Scope timing** — assets added after the audit date are the best targets but may have been less scrutinized.
9. **Hack-skills installation** — use `hermes skills tap add <github-url>` (e.g., `hermes skills tap add https://github.com/yaklang/hack-skills`). This installs the skills as a tap registry. If tap add fails (network timeout), fall back to `git clone --depth 1 <repo>` then `cp -r skills/* ~/.hermes/skills/<category>/`. After install, browse with `hermes skills list | grep -E '(hack-skills/|^recon-|^api-|^auth-|^injection-)'`.
10. **Sherlock requires $250 USDC stake** per submission. Only use if you have capital and high-confidence findings. Refunded if valid, lost if invalid.
11. **SDK-only analysis has limits** — without on-chain source code, findings are speculative. Prioritize programs with open-source contracts. However, SDKs reveal more than you think: order formats, auth flows, and signing logic are all in client code.
12. **HackenProof rep points** — some programs need 50+ reputation. Complete profile for 80 free points first. See `references/absorbed/bug-bounty-hunting/references/hackenproof-reputation.md` for full system details.
13. **Market seasonality** — July 2026 audit contest market was nearly dead (only 1 active CodeHawks contest). Code4rena had 0 active. Be patient and subscribe to platform notifications rather than forcing submissions.
14. **Severity rules are program-specific** — Arcadia Finance explicitly states "Recoverable is never Critical", "Trusted roles are out of scope", "Protocol/treasury funds = Low". Read these BEFORE auditing so you don't waste time on out-of-scope bug classes.
16. **DESIGN.md is preemptive documentation** — When a protocol ships a thorough DESIGN.md that addresses common false positives, those documented behaviors are off-limits. Read DESIGN.md FIRST, then look ONLY for behaviors the document does not cover. BattleChain's 316-line DESIGN.md made finding a second bug extremely difficult.
19. **Finding variants strengthen your position** — If you found one bug (e.g., stake() balance-diff), check ALL other functions using the same pattern (e.g., contributeBonus()). Multiple submissions on the same root cause class show depth and increase prize pool share.
20. **Test gaps reveal untested attack vectors** — BattleChain had fee-on-transfer tests (balance DECREASE) but zero tests for rebasing (balance INCREASE). The gap between tested and untested scenarios is where bugs live.
21. **Session resets wipe in-memory work** — switching models or sessions can cause conversation history loss. ALWAYS save findings, reports, and recon data as physical files on disk (e.g., `/root/<project>-audit/REPORT_<program>_<researcher>.md`). Never rely solely on session memory for critical work product. File system is durable, sessions are ephemeral.

## Proven Finding Patterns

### 1. Balance-Diff Amplification (EVM + Solana)

When contracts use `balanceAfter - balanceBefore` as a defense-in-depth against fee-on-transfer tokens, it backfires for rebasing tokens where `received > amount`:

```solidity
// Vulnerable pattern — credits attacker with extra tokens from rebase
uint256 balanceBefore = token.balanceOf(address(this));
token.safeTransferFrom(msg.sender, address(this), amount);
uint256 balanceAfter = token.balanceOf(address(this));
uint256 received = balanceAfter > balanceBefore ? balanceAfter - balanceBefore : 0;
accounting[msg.sender] += received; // Could be > amount!
```

**Attack surface:** Functions using this pattern: `stake()`, `deposit()`, `contributeBonus()`. Check ALL functions, not just the first one found. Submit each variant as a separate finding.

**Precondition:** Token must be upgradeable/proxy-based AND allowlisted by governance. Post-allowlist proxy upgrade to rebasing logic triggers the vulnerability. Severity: Medium (needs governance error + proxy upgrade).

**Detection:** Look for balance-diff patterns. Check test coverage — if tests only cover fee DECREASE but not balance INCREASE, the gap is exploitable.

### 2. Solana/Anchor Constraint Gaps

- Functions that use `collect` with vault PDA signers but set `order.public_key` to vault PDA address instead of user pubkey, making downstream checks (`order.public_key == record.key`) always fail
- `record` accounts passed as `#[account(mut)]` without seed validation in multiple instructions
- `create_order` allowing `amount = 0`, creating empty orders that drain partner vaults via `replenish` without beneficiary payment
- Manager roles with hardcoded pubkeys having unlimited disbursement power

### 3. DESIGN.md as Attack Surface Map

When a DESIGN.md explicitly lists what IS a bug vs what is NOT, the inverse reveals the blind spots. Focus on:
- Behaviors NOT mentioned in DESIGN.md
- Interactions between documented behaviors
- Test coverage gaps (what the tests DON'T cover)
- Functions that share a documented pattern but weren't individually tested

### Verification Checklist

- [ ] ⚠️ **Run Evaluation Protocol (Steps 1-7) BEFORE cloning code**
- [ ] ⚠️ **Check HackenProof rep requirement** on program card (see `references/absorbed/bug-bounty-hunting/references/hackenproof-reputation.md`)
- [ ] ⚠️ **Check Immunefi whitehat level gate** (open submission form → if blocked, move on)
- [ ] Scope & rules fully extracted (including severity definitions)
- [ ] Prior audits reviewed (findings excluded)
- [ ] SDK/ABI cross-referenced for unsigned params
- [ ] Authorization paths traced (who can act on whose behalf)
- [ ] Fresh post-audit assets identified
- [ ] Each finding has: severity + root cause + code evidence + PoC plan
- [ ] PoC runs on local fork, not mainnet
- [ ] Submission matches platform-specific format requirements

## References

### Platform & Submission
- Immunefi Severity Classification: https://immunefi.com/immunefi-vulnerability-severity-classification-system-v2-3/
- **`references/absorbed/bug-bounty-hunting/references/submission-template.md`** — Reusable bug bounty submission template.
- **`references/absorbed/bug-bounty-hunting/references/hackenproof-reputation.md`** — HackenProof reputation: free points, severity→point mapping, common rep gates, climb strategy.

### Case Studies
- **`references/absorbed/bug-bounty-hunting/references/sbtc-immunefi-recon.md`** — Full recon notes for sBTC Immunefi program (scope, impacts, attack surface, stipulations)
- **`references/absorbed/bug-bounty-hunting/references/sbtc-case-study.md`** — Full sBTC Immunefi case study: findings discovered, submission fee trap, lessons learned
- **`references/absorbed/bug-bounty-hunting/references/sbtc-clarity-audit-findings.md`** — sBTC Clarity smart contract audit findings
- **`references/absorbed/bug-bounty-hunting/references/battlechain-case-study.md`** — BattleChain Confidence Pools audit: balance-diff bug, DESIGN.md analysis, CodeHawks contest strategy
- **`references/absorbed/bug-bounty-hunting/references/paradex-case-study.md`** — Full closed-source StarkNet analysis walkthrough
- **`references/absorbed/bug-bounty-hunting/references/doc-gap-example-nuva.md`** — Concrete "doc vs implementation gap" finding example
- **`references/absorbed/bug-bounty-hunting/references/fhe-challenge-setup.md`** — FHE crypto challenge environment setup

### On-Chain Reconnaissance (absorbed from `web3-bug-bounty` and `blockchain-contract-recon`)
- **`references/absorbed/bug-bounty-hunting/references/onchain-contract-recon-methodology.md`** — Comprehensive EVM contract forensics: function discovery from bytecode, proxy chain tracing (EIP-1967/1822/7702), state variable probing, event decoding, Gnosis Safe analysis, ECDSA nonce-reuse detection. Full 11-section methodology.
- **`references/absorbed/bug-bounty-hunting/references/onchain-recon-techniques.md`** — On-chain contract investigation when source code is private, Cloudflare-blocked, or unverified. RPC bytecode analysis, Blockscan IDE usage, cross-referencing audits with deployed code.
- **`references/absorbed/bug-bounty-hunting/references/js-bundle-recon.md`** — SPA JS bundle mining: endpoint extraction, ABIs, contract addresses, The Graph subgraph URLs.
- **`references/absorbed/bug-bounty-hunting/references/proxy-admin-liveness.md`** — Proxy admin liveness check: detect dead admin (nonce=0, code=0, balance=0), distinguish admin vs owner.
- **`references/absorbed/bug-bounty-hunting/references/debank-osint.md`** — DeBank wallet profiling: protocol association, wallet age, cross-chain footprint, holdings.
- **`references/absorbed/bug-bounty-hunting/references/vesting-auth-analysis.md`** — Vesting claim authorization: msg.sender vs signature, auth mechanisms, revert decoding.
- **`references/absorbed/bug-bounty-hunting/references/fullstack-evm-recon.md`** — Full-stack EVM dApp reconnaissance: combine on-chain bytecode with off-chain API endpoints, JS bundle extraction, IDOR assessment.
## Tested Programs

### Immunefi Programs Analyzed

| Program | Scope | Max | Level Required | Notes |
|---|---|---|---|---|
| **edgeX** | Web-only, 4 domains | $10K | Novice ✅ | pro/quote/spot/spot-quote.edgex.exchange |
| **NUVA** | Domain + SC (11 assets) | $40K | Junior+ ❌ | nvPRIME contracts added post-audit |
| **Paradex** | SC (6 contracts), Starknet | $500K | Varies | Also on Sherlock ($500K) |

### Crypto Challenges

- **Octra HFHE** (500K OCT ≈ $19.5K): Custom FHE scheme. Built C++ environment, parsed ciphertext, ran R² attack (PASS — no leak). Requires LPN break or implementation bug. Build env at `/tmp/pvac_hfhe_cpp/`, attack program at `/tmp/attack_challenge.cpp`.

## Crypto Challenge Workflow

For standalone crypto/CTF challenges (not platform bug bounties):

1. **Clone and identify commit**: clone challenge repo + dependency repos. Check `pvac_commit.txt`, `manifest.json`, or README for the exact commit hash.
2. **Check for attack tests**: look for files named `bounty_r2_attack.cpp`, `test_simd_attack.cpp`, `bounty_test.cpp` — these reveal attack vectors the developers considered.
3. **Diff challenge vs latest**: `git diff <challenge_commit>..HEAD` — security fixes in later commits reveal bugs present in the challenge.
4. **Parse binary artifacts**: understand the serialization format (magic bytes, field sizes, edge counts). Write a parser if needed.
5. **Find known-plaintext anchors**: encrypted length fields or format headers are often predictable.
6. **Build and run tests**: compile the library with `g++ -std=c++17 -O2 -march=native -I./include -pthread`. Header-only libraries just need `-I` path.
7. **Cross-reference unused code**: dead imports, unused typehashes, deprecated functions indicate removed/incomplete security features.
8. **Be realistic**: custom FHE/LPN schemes with n=4096, noise=12.5% have 2^190+ brute-force complexity. Focus on implementation bugs, not theoretical breaks.

## Solana / Anchor Audit Patterns (absorbed from `web3-bug-bounty`)

When auditing Anchor (Rust) programs, focus on these Anchor-specific issues:

1. **Constraint validation gaps** — `#[account(mut)]` without seed constraints, `has_one` missing on critical relationships
2. **Seed derivation collisions** — different seed paths producing the same PDA
3. **`init_if_needed` reinitialization** — can an attacker re-init an account with different data?
4. **`remaining_accounts` abuse** — accounts passed without Anchor validation in loops
5. **Arithmetic in business logic** — `amount_in` vs `amount_out` tracking, checked arithmetic on critical paths
6. **Flow integrity** — PDA A signs transfer, but `order.public_key` is set to PDA address instead of user pubkey → downstream check `order.public_key == record.key` always fails
7. **Hardcoded authority pubkeys** — `constraint = manager.key() == MANAGER` means compromised key = total control
8. **Optional accounts unwrapped unsafely** — `ctx.accounts.x.as_ref().ok_or(...)?` without additional validation

### Common Anchor finding classes:
- Missing `amount > 0` check → zero-amount orders that drain partner vaults
- `close_account` called on unbalanced state (no `amount_in >= amount_out` check)
- Manager roles with unlimited disbursement power, bypassing order tracking
- `record` accounts passed without seed validation in `collect`/`disburse` flows

## CodeHawks Submission Format (absorbed from `web3-bug-bounty`)

The CodeHawks submission form has **dropdown fields** (Severity, Scope) and one **free-text Description field**. You cannot edit Severity or Scope manually — only Description.

**Winning format** (from Curve contest s/131):
```
## Title
[Clear, specific title]

## Summary
[1 paragraph: what the issue is, where it lives, and why it matters]

## Vulnerability Details

### Affected Code
[Code snippets with line numbers and file paths]

### Root Cause
[Why the code is wrong — the underlying design flaw, not just the symptom]

## Impact
[Concrete consequences: fund loss, accounting breakage, protocol insolvency]
[Use bullet points for multiple impact vectors]

## Proof of Concept
[Full runnable Foundry test, or step-by-step reproduction]
[Must be compilable and demonstrable]

## Recommended Mitigation
[Specific code change, preferably with diff or before/after]
[One-line fix is ideal if applicable]
```

**Key rules:**
- No separate "Risk", "Likelihood", or "Severity Justification" sections — severity argument is implicit in Impact + Vulnerability Details
- PoC must be **runnable** — Foundry test that compiles and executes
- Mitigation should be actionable — a specific code change, not a general recommendation
- The Description field is the ONLY place you write — everything else is dropdown selection
- Multiple submissions are allowed and encouraged — submit every unique valid finding
- Finding variants (same bug pattern in different functions) count as separate submissions
- Do NOT include in Description: Severity, Scope, Likelihood, Risk sections. Those are chosen via dropdown.

## Private Disclosure (Off-Platform) Workflow (absorbed from `web3-bug-bounty`)

When there's NO bug bounty platform (Immunefi/Sherlock/CodeHawks) and you need to report directly to the team:

### Phase 1: Find Contact Channels

| Channel | How to Find | Pros / Cons |
|---|---|---|
| **Email** | Footer of project website, domain WHOIS, GitHub org README | Professional, formal record. Preferred for critical disclosures. |
| **Telegram** | Official channel @mention (check website footer, Twitter bio) | Fastest response. But you must be a member of the group to send. |
| **Twitter/X** | @handle from website, CoinGecko, CMC | Public ping can alert team, but also alerts competitors. |
| **Discord** | Community server (look for security channel, mod DM) | Good for mid-severity; critical findings should go to email. |

**Checklist — try in this order:**
1. ✉️ Email to the ops/business address — every project has one
2. 💬 Telegram DM to the official channel admin
3. 🐦 Tweet/X DM or public @mention — only AFTER sending email (paper trail first)

### Phase 2: Craft the Disclosure

**Email subject:** `[URGENT] Private Security Disclosure — <Severity> Findings in <Protocol>`

Brief body with findings summary. Full report as attachment with:
1. Executive Summary — highest impact first
2. Scope — all contracts/addresses analyzed
3. Finding N: Title — Severity, Description, Technical Detail, Impact, Recommendation
4. Disclosure Timeline — expected response windows
5. Bounty Expectation — suggested range per finding severity
6. Proof of On-Chain Data — tabulated addresses, fields, values

### Phase 3: Bounty Negotiation

Frame as "reasonable" not "demand." Suggested ranges:
- CRITICAL: $5K–$15K | HIGH: $3K–$8K | MEDIUM: $1K–$3K | LOW: $500–$1K
- Preferred settlement: USDC / ETH / BNB
- If the project post-mortemed a prior hack, anchor the asking price higher

### Phase 4: Disclosure Timeline

Standard: Acknowledgement within 7 days, fix/remediation plan within 30 days, coordinated public disclosure 60 days after fix or 90 days after report if no response.


