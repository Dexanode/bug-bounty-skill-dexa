# Findings-Tracker Farming (multi-round hunting on desks with public trackers)

Applies to self-run bounty desks that publish every filed report (the pattern: a tracker site listing ticket IDs, titles, status, tier). Also usable for audit competitions with public leaderboards.

## Round workflow
1. **Scrape first, hunt second.** Pull the full tracker table (curl + regex the `<tr>` rows; one page usually holds all rows server-rendered) into a workspace `tracker_all.json` with {id, title, status, tier}. Count tier and status distributions up front.
2. **Build a gap map before dispatching anything.** Bucket existing titles by component/keyword. Areas with 0-2 findings are white space; areas with 10+ (especially several 'Accepted'/'Awarded') are burned — those reporters already hold priority. Write the gap map to a file so subagent prompts can cite it.
3. **Check your own previous submissions against the tracker too.** An identical finding filed even two days earlier by someone else makes your report a guaranteed merge. File-date priority wins — hunt white space instead of racing a crowd on a head everyone read.
4. **Inject the blacklist into every subagent lane** (existing finding titles + crowded-area list), and require each returned finding to carry a `tracker_check` justification. Then verify candidates personally line-by-line before drafting any report.
5. **Draft only after tracker grep.** Grep the tracker for the candidate's root-cause keywords AND read the nearest 2-3 similar tickets in full — a reporter's own 'suggested fix' section often names your exact mechanism, which makes it a dupe even with different file paths.

## White-space candidates that recur across code-audit desks
- Lifecycle state machines: keyset/config rotation racing concurrent value ops; partial unwind leaving ghost state.
- Reputation/credit ledgers that gate or record value: events applied on rolled-back operations, double-credit on retry paths.
- Claim/refund balance ledgers: claim after rollback, claim-before-finalize ordering.
- Canonical encoding collisions beyond the already-reported one (mixed-case identifiers are usually found first; next: hash-field composition, address normalization).
- Phase/mode transition gates (maintenance windows, phased activations) — often documented but unprobed.
- Attestation/signed-time windows: reuse across related operations on the same object, skew-window vs grace-window interactions.

## Reading tracker verdicts for calibration
- 'Accepted'/'Awarded' with a proposed award = what the desk actually pays; compare against the claimed tier to learn their downgrade habits.
- A cluster of near-identical titles under different IDs means either the desk dedupes loosely or reporters resubmit variations — check whether merged tickets share a root cause before assuming dupes are tolerated.
- 'Fixing' status means the affected code is mid-patch: re-clone the repo before hunting that component.