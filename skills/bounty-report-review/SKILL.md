---
name: bounty-report-review
description: Use when verifying a bounty report draft pre-submission.
---
> These are reusable audit notes, not standing authorization. Verify current program scope and terms. Test only on authorized assets and local forks. Treat dates, prices, paths, accounts, tools, and prior program findings below as examples to recheck. Ask the user before spending money, submitting reports, publishing PoCs, or sending messages.


# Bounty Report Review & Pentest

## Report structure standard (community checklist, Airdropfinds thread Nov 2026 — align drafts to this)
Pre-write gates: (1) bug confirmed in scope & rules, (2) dedupe vs disclosed reports/changelog,
(3) safe testing only — own accounts, never touch other users' data, avoid DoS, (4) re-verify
before writing — no false positives.
Structure:
1. **Title** = bug type + location + impact, specific. Bad: 'XSS on website'. Good: 'Stored XSS
   in /posts/{id} comments enables session takeover'.
2. **Summary**: 2-3 sentences — what, where, consequence.
3. **Severity**: suggested Low/Med/High/Crit, ideally CVSS + justification; do NOT inflate —
   credibility is the stake (inflation = downgrade + reputation loss).
4. **Reproduction steps** — the most important section; a stranger must follow it from zero.
This maps 1:1 to our workflow above (scope/dedupe gates = steps 2, safe-testing = our PoC
rules, no-inflation = severity fit check).

## When to Use
User hands a drafted report (often PDF from another agent) for a bounty and asks you to check the bug and pentest it before sending.

## Workflow (in order)
1. **Extract the draft**: PDFs via the pypdf venv (`uv venv /tmp/pdftool && uv pip install --python /tmp/pdftool/bin/python pypdf`). Pull: affected commit, file:line claims, severity claimed, PoC claims.
2. **Fetch scope & dedupe FIRST**: read SECURITY.md, `audits/README.md` (or audit list), and any not-a-bug/known-issues file from the repo at the claimed commit. Check (a) is the affected code actually in scope (explicitly-not-covered modules are out), (b) is the finding acknowledged/known (duplicate → do not send), (c) does claimed severity match the reward table wording.
3. **Verify code claims**: clone the repo, confirm the struct/function/line claims verbatim against the current master head.
4. **Run the PoC in-repo**: reproduce in the repo's own test style; prefer locally deployed mock contracts over forks. A PoC that only 'describes' impact is rejected by most programs — the test must demonstrate the loss.
5. **Extend where the draft is weak**: test each additional claim in the report (e.g. nonce/state persistence across an operation) — confirming or killing them strengthens or prunes the draft.
6. **Report back**: verdict (valid/duplicate/out-of-scope), tests passing, gaps to fill before sending (severity fit, missing attachments, form fields).

## Pitfalls
- Bounties with an AI-agent checklist reject reports failing it: commit hash, file:line, attacker-under-trust-model, runnable Hardhat/forge PoC, one bug per report. Score the draft against that checklist before anything else.
- Hardhat repos whose default network forks mainnet with a placeholder RPC key fail with 429. Add a non-forking `edr-simulated` network to hardhat.config.ts and run `--network <that>`; do not fight the fork.
- Typechain-generated types may not exist for a fresh clone; declare minimal local `type` aliases for call structs instead of importing generated ones.
- `getContractFactory("Name")` fails when the artifact contract name differs from the file name — use the fully-qualified form `path/File.sol:ContractName`.
- Keep audit scaffolding out of the shipped report unless the program expects in-repo tests: note which mock files the PoC needs so the sender attaches them.
- Never reproduce credentials seen in drafts or configs — write [REDACTED].