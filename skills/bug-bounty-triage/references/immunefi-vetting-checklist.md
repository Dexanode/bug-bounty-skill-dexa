# Immunefi Program Vetting Checklist

What to pull from an Immunefi program page before committing to it.

## Economics
- Max/min bounty per severity tier; reward formula (e.g. % of funds at risk, caps and floors per tier).
- Minimum funds-at-risk threshold to stay Critical (commonly $10k) — below it, the report downgrades to High.
- Repeatable-attack decay: if the vulnerable contract can be upgraded or paused, only the initial attack counts, with value reduced 50% per 24h of delay.
- Permanent-freezing often has its own lower cap than theft.

## Rules that shape the hunt
- Primacy of Impact vs Primacy of Rules: Impact rewards findings in affected assets outside the literal asset list; Rules binds strictly to listed assets. Submit under the right one.
- PoC requirements: usually a runnable local-fork PoC for ALL severities; mainnet/testnet testing is prohibited.
- KYC: some programs exempt payouts from KYC entirely — a selling point for the user.
- Prohibited activities: default Immunefi list (no mainnet testing, no DoS, no phishing) plus program-specific ones.

## Scope notes to copy verbatim
- The impact table (Critical/High/Medium titles) — findings must map to a listed impact title.
- Out-of-scope exclusions — these decide whether a candidate finding is eligible before any code is read.
- Known-issues links (repo + audit PDFs + contest results) — root causes there are ineligible.
- 'Completed at' dates on the audit table: a recent audit can cover different repos than the ones in scope — count audits PER SCOPED REPO (e.g. a v1.0.2 folder in the org's audits repo may hold 5 PDFs while v1 holds 8); a program page that just links a monolithic audits repo hides the real count. List the audits repo contents via the GitHub contents API before judging freshness.
- A program listed days ago can still be a re-listing of an older codebase — cross-check repo creation dates (`api.github.com/repos/<org>/<repo>` → created_at) against 'Live Since'; genuinely fresh repos (created within weeks of listing) are the real fresh surface.
- Repo star count is a competition proxy: <10 stars on a $500k program means little researcher attention has arrived yet — flag it as a plus.
