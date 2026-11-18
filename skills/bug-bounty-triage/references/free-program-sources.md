# Free-Submission Program Sources (Web3)

Aggregation sources checked when the user asks for live, free-to-submit Web3 bounties.

## Sources
- smartcontractshacking.com/tools/web3-auditing-competitions-and-bug-bounties — aggregates Immunefi/Cantina/HackenProof/Code4rena/Sherlock/CodeHawks, refreshed daily, filterable by platform and contest status.
- bbradar.io — program tracker with fee display and 'free submissions only' filter (filter is Pro; fee amounts visible free).
- bountyhunte.rs/tech/solidity — large tracker with launch dates and payouts, useful for spotting fresh programs (sort by newest).
- dapp.ing/bounties/programs — flat ranked list of open programs by max reward.
- Cantina bounties list (`cantina.xyz/opportunities/bounties`) — scrape with web_extract at char_limit 40k and regex-split on '## '; each entry carries amount, deposit flag, and Started-on date. Most entries are deposit-required, so treat it as a screening feed, not a destination.
- Immunefi 'Live Since' freshness: filter search results with `site:immunefi.com "Live Since" "November 2026"`-style month queries to surface programs listed this month — the Explore page does not actually sort by newest regardless of the `?sort=latest` parameter.
- bbradar.io programs list is JS-rendered and 404s under path-based pagination — use the root URL `https://bbradar.io/?page=N` with a browser for pages 2+.
- Audit contests (Immunefi, Code4rena, Sherlock, Cantina) are free-to-join and good for building track record.

## Selection heuristics
- Prefer programs launched within the last few weeks — fresh mainnet deployments mean the easiest findings and the least report competition.
- Confirm 'no KYC' or per-report fees on the program page itself; aggregators lag.
- Match protocol domain to the user's chains (Solana, HyperEVM, EVM L2s) for leverage.
- Aggregator max-reward numbers are ceilings only; the actual payout follows the program's own formula.
