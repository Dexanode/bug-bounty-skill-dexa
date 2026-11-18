# Reference: Reporting, Severity & Triage (v2)

> The report is the final product. A great bug with a weak report = rejected/underpaid.
> A clear report with credible impact = accepted and paid properly.

## Standard Report Structure
1. **Title** — concise & specific: `[Class] in [component] allowing [impact]`.
2. **Summary** — 2–3 sentences: what the bug is, where, why it matters.
3. **Severity** — rating + CVSS vector + impact argument.
4. **Steps to Reproduce** — numbered, precise, reproducible without guessing.
5. **Proof of Concept** — request/response, screenshots, or script (Web3 fork test).
6. **Impact** — real business/user impact. Explain realistic attack scenario.
7. **Remediation** — actionable fix recommendation.
8. **Supporting material** — references, notes, environment.

### Traits of Accepted Reports
- 100% reproducible from written steps.
- Impact explained from business perspective, not just technical.
- Neutral & professional — no hype, no threats.
- One bug per report (unless interdependent chain).
- Sensitive data redacted.

---

## Severity & CVSS (v3.1 / v4.0)

**Base metrics (v3.1) quick reference:**
- **AV** Attack Vector: Network (N) / Adjacent (A) / Local (L) / Physical (P)
- **AC** Attack Complexity: Low (L) / High (H)
- **PR** Privileges Required: None (N) / Low (L) / High (H)
- **UI** User Interaction: None (N) / Required (R)
- **S** Scope: Unchanged (U) / Changed (C)
- **C/I/A** Confidentiality/Integrity/Availability: None (N) / Low (L) / High (H)

**Score ranges:** 0.0 None · 0.1–3.9 Low · 4.0–6.9 Medium · 7.0–8.9 High · 9.0–10.0 Critical

**Example argument:**
> High (CVSS 8.1 / AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N). An attacker with a basic account
> can read and modify invoice data of other tenants without victim interaction.

---

## Deduplication (before submitting)
- Is this already documented? (changelogs, public security advisories)
- For contests (C4/Sherlock): assume "obvious" bugs will have many reports
- If unsure: report anyway with clear angle/impact — let triager judge.

## Triage & Follow-up
- **Request for more info** → provide clearer steps, don't get defensive.
- **Severity dispute** → argue with concrete impact + CVSS, not emotion.
- **Marked duplicate/informative** → ask for clarification politely.
- **Need deeper PoC** → coordinate, offer controlled demo.
- **Timeline & disclosure**: follow coordinated disclosure.

## Template Report
```
# [Class] in [component] — [impact summary]

## Summary
[2–3 sentences]

## Severity
[Rating] — CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_ (score _)
[1–2 sentence impact argument]

## Steps to Reproduce
Prerequisites: [setup details]
1. ...
2. ...
3. ...

## Proof of Concept
[request/response/screenshot/script output]

## Impact
[realistic attack scenario + business impact]

## Remediation
[actionable fix suggestion]
```