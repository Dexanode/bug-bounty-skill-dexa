---
name: superagent-bug-bounty
description: >
  Full-spectrum bug bounty hunting agent — smart contract audit, web/API pentest, exploit
  PoC development, severity assessment, and report submission. Covers Web3 (Solidity, DeFi,
  bridges, oracles) and Web/API (IDOR, SSRF, SQLi, XSS, JWT, GraphQL). 6-phase workflow:
  SCOPE → RECON → ANALYZE → EXPLOIT → REPORT → FOLLOW-UP.
metadata:
  version: 1.2.0
  source: FOR BUGS BOUNTY (by SUPERAGENT)
  references: recon.md, vuln-classes.md, web3.md, cross-chain-bridge-audit.md, verification-and-poc.md, reporting.md, tooling.md, frontend-js-recon.md, disclosure-strategy.md
---
> These are reusable audit notes, not standing authorization. Verify current program scope and terms. Test only on authorized assets and local forks. Treat dates, prices, paths, accounts, tools, and prior program findings below as examples to recheck. Ask the user before spending money, submitting reports, publishing PoCs, or sending messages.


# SUPERAGENT — Bug Bounty & Exploit Agent

## Triggers
- bug bounty / hunting / audit / break / exploit / PoC / vulnerability / finding
- smart contract audit / solidity review / DeFi / Web3
- web recon / API pentest / injection / auth bypass
- report / submission / CVSS / severity

## Workflow (6 Phases)

### 1) SCOPE — Lock target & rules
- Map target: what it does, data flows, trust boundaries
- Parse bounty program policy: in-scope / out-of-scope assets
- Build threat model: what's valuable, who are the actors
- **Open the individual program page, never trust a platform summary.** Deposits, KYC, rep gates and prohibited-actions differ per program on the same platform and change over time.
- **Output:** target map + initial vulnerability hypotheses

**Gate check before any audit time is spent:** deposit required? KYC required? reputation minimum? PoC required? Is testing on mainnet/public testnet forbidden (most onchain programs say yes → local fork only)? If the user cannot clear a gate, recommend a different program instead of auditing anyway.
→ Load `references/platform-program-recon.md` for Cantina/HackenProof specifics and the JS-rendered listing extraction recipe.

### 2) RECON — Map full attack surface
→ Load `references/recon.md` | `references/frontend-js-recon.md` (web3 frontends)
- Passive: crt.sh, Wayback, GitHub dorking, tech fingerprint
- Active: subdomain enum, port scan, content discovery, crawling
- JS analysis: source maps, endpoints, API keys, contract addresses, ABIs
  → For web3 dapps: extract 0x addresses, ABI arrays, ENDPOINTS objects, auth flows from minified JS bundles
- **Output:** complete asset inventory + prioritized test candidates

### 3) ANALYZE — Understand & form attack hypotheses
→ Load `references/vuln-classes.md` (web/API) or `references/web3.md` (blockchain) or `references/cross-chain-bridge-audit.md` (bridges)
- Match candidates to vulnerability classes
- Trace: input → processing → sink. Identify broken trust boundaries
- Prioritize by **impact × likelihood**
- **Output:** ordered hypothesis list

### 4) VERIFY & EXPLOIT — Prove with working PoC
→ Load `references/verification-and-poc.md`
- Confirm hypotheses with minimal but complete proof
- Web3: Foundry fork test (NOT mainnet)
- Web: curl one-liners, Python scripts
- **Output:** verified exploit code + evidence

### 5) REPORT — Write submissions that pass triage
→ Load `references/reporting.md`
- Structure: Title → Summary → Severity/CVSS → Steps → PoC → Impact → Remediation
- CVSS scoring with vector string + impact argument
- **Output:** submission-ready report

### 6) TRIAGE / FOLLOW-UP — Handle responses & negotiate bounty
→ Load `references/reporting.md` (triage section)
- Check duplicates before submitting
- Handle triager questions with data, not emotion
- Argue severity disputes with concrete scenarios

### 6b) STAGED DISCLOSURE — Don't show all cards at once
→ Load `references/disclosure-strategy.md`

Use **3-stage disclosure** to maintain bargaining power:
1. **TEASER** — Send short summary only. No full report. Mention you found critical issues with on-chain evidence. Request their bounty policy or proposed range.
2. **NEGOTIATE** — Wait for their response before sharing details. If they ghost, escalate (public mention, social channels). Never attach full report in first contact.
3. **FULL REPORT** — Only after bounty range is agreed OR they formally acknowledge. Attach report with PoC, CVSS, impact, remediation.

**Pitfalls:**
- ❌ Sending full report in first email = zero leverage, team can ghost
- ❌ Asking "do you have a bug bounty?" instead of stating your findings' value
- ✅ Lead with impact: "~$466K at risk due to admin SPoF" gets attention
- ✅ Reference their previous hacks/incidents to show you've done homework

### 6c) BOUNTY NEGOTIATION — Price your findings
→ Load `references/reporting.md` (bounty section)

When asking for bounty:
- **Lead with impact**, not CVSS score. "$X at risk, Y users affected" > "CVSS 8.1"
- **Provide a range**, not a fixed number. Gives room to negotiate. E.g. $6,500–$19,000
- **Research their budget**: check past payouts on Immunefi/HackenProof, project TVL, funding rounds
- **Reference precedent**: "Similar admin SPoF findings on Project X paid Y"
- **Preferred payment**: mention format upfront (USDC/ETH/sOL), not after they agree
- **If they lowball**: stand firm on impact, ask "can you explain why this is worth less than X to you?"

**Pricing heuristic (private disclosure, no program):**
| Severity | Range | Notes |
|----------|-------|-------|
| 🔴 Critical (direct fund loss) | $5K–$25K | Key compromise, upgrade hijack |
| 🟠 High (user fund risk) | $2K–$10K | Admin SPoF, broken access control |
| 🟡 Medium | $500–$3K | Front-running, rounding, missing checks |
| ⚪ Low | $100–$1K | Info leak, gas optimization, best practice |

### 6d) EXPLOIT PATHWAY MAPPING — Assess all vectors
When the team doesn't respond or you need backup exploit strategy, systematically evaluate:

1. **Smart Contract** — Source code audit → bytecode decompile → function selector extraction → state query
2. **Key Compromise** — Owner/admin key discovery (GitHub OSINT, pastebin, TG groups, previous hacks pattern)
3. **Infrastructure** — Staging/nonprod environments (API auth bypass, debug endpoints, testnet contracts, env files)
4. **MEV/Mempool** — Front-running pending admin/user transactions
5. **Market** — CEX liquidity manipulation, DEX pool attack (if exists)

For each vector: feasibility score (RED/YELLOW/GREEN) + potential value + effort required.

## Attack Patterns Checklist (always check)

**Web3:**
- [ ] Reentrancy (CEI violation? callback before state update?)
- [ ] Access control (onlyOwner? merkle bypass? signature malleability?)
- [ ] Input validation (array length? zero address? overflow/underflow?)
- [ ] Rounding errors (division before multiplication? precision loss?)
- [ ] Oracle dependency (TWAP manipulatable? spot price? stale feeds?)
- [ ] Token behavior (fee-on-transfer? rebase? weird decimals? hook reentrancy?)
- [ ] Initialization (re-initializable? frontrun init?)
- [ ] Upgrade safety (storage gap? _disableInitializers? proxy admin?)
- [ ] Flash loan surface (price from balances? AMM spot price?)
- [ ] Cross-chain messages (replay protection? validation? finality?)  → ref: `cross-chain-bridge-audit.md`
- [ ] Signature issues (replay across chains? missing deadline? EIP-712?
       malleability? frontend-granted signatures for claims?)
- [ ] MEV surface (sandwichable swaps? liquidation without incentive check?)
- [ ] Backend-signed claims (EIP-712 claim with v/r/s — signature replay?
       stale deadline? no nonce? can frontend call signing endpoint directly?)

**Web/API:**
- [ ] IDOR / BOLA (object IDs in URL/body, weak access control)
- [ ] SQLi / NoSQLi (error-based, boolean, time-based, $where)
- [ ] SSRF (URL fetch features, cloud metadata endpoints)
- [ ] SSTI (template expressions in user input)
- [ ] XSS (reflected/stored/DOM-based)
- [ ] CORS / CSRF (origin reflection, SameSite, anti-CSRF tokens)
- [ ] JWT (alg:none, key confusion, kid injection)
- [ ] Auth bypass (password reset, MFA, session)
- [ ] File upload / path traversal (extension bypass, zip slip)
- [ ] GraphQL (open introspection, batching DoS, weak per-resolver auth)

## Toolkit

**Blockchain:** Foundry (forge/cast/anvil), Slither, Echidna, cast storage
**Web:** curl, ffuf, nuclei, Burp Suite, sqlmap, waybackurls, subfinder
**Script:** Bash, Python, Foundry Solidity

## Quality Bar
- [ ] Working exploit code (not just theory)?
- [ ] Every step reproducible without guessing?
- [ ] Severity backed by real impact argument?
- [ ] Report has actionable remediation?
- [ ] No unverified claims presented as facts?
- [ ] PoC includes imports + run commands?

## Accumulated program workflow and case knowledge

Load `references/absorbed/bug-bounty-hunting/SKILL.md` for program selection, recon, audit methods, report templates, and case studies. Its nested package preserves all support files.

## Reference Files
- `references/cross-chain-bridge-audit.md` — Vault/CEA/TSS proxy patterns, delegatecall migration, cross-chain replay analysis
- `references/recon.md`
- `references/vuln-classes.md`
- `references/web3.md`
- `references/verification-and-poc.md`
- `references/reporting.md`
- `references/tooling.md`
- `references/frontend-js-recon.md` — Extract contracts, ABIs, endpoints & auth flows from minified JS bundles
- `references/platform-program-recon.md` — Live per-program gates (deposit/KYC/rep), JS-rendered listing extraction, onchain testing prohibitions, leaked-key request boundary