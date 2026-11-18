# Reference: Staged Disclosure & Bounty Negotiation

> Max leverage before revealing findings. Every disclosure is a negotiation — treat it as one.

## Principles

**Why staged disclosure?**
- Full report in first contact = team can read, extract value, and ghost
- Teaser proves you found something real without revealing methodology
- Each stage should increase their incentive to pay

**Core rules:**
1. NEVER attach full report in first message
2. ALWAYS mention specific impact ($ figure, user count, fund at risk)
3. ALWAYS set a deadline for response (7-14 days is standard)
4. ALWAYS follow up at least once before escalating

---

## Stage 1: TEASER — First Contact

**Goal:** Prove you found something critical without revealing details. Get them to acknowledge a bounty exists.

**Channel priority:**
1. Email (ops@domain, security@domain) — professional paper trail
2. Telegram DM — faster response, harder to ignore
3. Twitter/X @mention — public pressure (use sparingly)

**Email template:**
```
Subject: [SECURITY] Critical vulnerability in [Product/Contract] — $X at risk

Hello [Team Name],

We have identified CRITICAL security vulnerabilities in the
[Product/Contract name] that put approximately $X of user funds
directly at risk.

We practice responsible disclosure. Please reply to this email to:
1. Acknowledge receipt (within 48 hours)
2. Share your bug bounty policy or proposed reward range
3. We will then share the complete report with on-chain evidence

We look forward to a coordinated disclosure process.

Best regards,
Independent Security Researcher
```

**Telegram template (shorter):**
```
Hi team! Found critical vulnerability in [Product] — ~$X at risk.
Will share full report + PoC after you acknowledge and share
bounty process. Email: [email] or reply here.
```

**Key no-nos in Stage 1:**
- ❌ "Here's the full report" — zero leverage
- ❌ "I'll help you fix it" — sounds desperate, reduces perceived value
- ❌ "If you don't pay I'll publish" — extortion, can get you in legal trouble
- ✅ "We found critical issues" + "respond for details" — professional

---

## Stage 2: NEGOTIATE — Wait & Handle Responses

**Expected outcomes:**

| Response | What to do |
|----------|------------|
| **They acknowledge and ask for report** | Ask for bounty range first. "Thanks for the quick response. Could you share your bounty policy or proposed range so we can align on expectations?" |
| **They offer a number** | If acceptable → confirm → send full report → collect payment. If low → negotiate with impact argument. |
| **They say "no bounty program"** | Suggest a one-time reward. "We understand. We're open to a one-time discretionary reward based on severity — our suggested range is $X-Y given the $Z impact." |
| **They ghost (no response in 7-14 days)** | Follow up politely once. If no response after 2nd attempt, escalate to social channels or alternative contacts. |
| **They refuse to pay** | Decide: publish/no-action. If no action, at least get CVE or acknowledgment. Don't burn bridges — you may audit them again. |

**Negotiation scripts:**

*When they ask "how much?":*
> "For findings of this severity in DeFi/smart contracts, similar vulnerabilities
> have been rewarded in the $X-Y range. We're flexible — what's your typical
> range for critical-level disclosures?"

*When they lowball:*
> "We appreciate the offer. Based on the impact — $Z in user funds at risk and
> the exploit being straightforward to execute on-chain — we believe $X is
> a more appropriate valuation. Can you explain how you arrived at Y?"

*When they want to pay in tokens:*
> "We can accept [USDC/USDT/ETH] on [chain]. If paying in the protocol's
> native token, we'd value it at market price at time of transfer."

---

## Stage 3: FULL REPORT — Deliver & Collect

**Only send full report when:**
- ✅ They confirmed bounty range
- ✅ They have a formal program with published rates
- ⚠️ OR you've accepted the risk of disclosure without payment

**Delivery tips:**
- PDF format (not editable, not search-indexed)
- Password protect if sending via unencrypted email
- Include: Title → Summary → CVSS → Steps → PoC → Impact → Remediation
- Bounty expectation statement at the bottom
- Payment instructions (address, chain, preferred token)

**After sending:**
- 48-72 hours for them to verify
- Follow up if no response after 1 week
- CVE request if applicable (even if not paid)
- Public recognition (hall of fame) ask if they don't pay

---

## Pricing Framework

### Private Disclosure (no formal program)

| Impact Type | Suggested Range | Example |
|-------------|----------------|---------|
| Direct fund drain (key compromise) | $10K-$25K | Admin proxy upgrade, owner mint |
| User fund risk (SPoF) | $5K-$15K | Admin-only withdraw, no timelock |
| Logic bug (limited fund loss) | $2K-$8K | Reentrancy, missing access check |
| MEV/mempool | $500-$3K | Front-running, sandwich |
| Info leak / best practice | $100-$1K | Private keys in JS, no events |

### Contest/Platform (Immunefi, Sherlock)

For platform bounties: check the specific program's payout table first.
Immunefi typically pays based on:
- Critical: 5-10% of funds at risk (capped per program)
- High/Medium: Fixed tier amounts ($5K-$50K depending on TVL)

### Factors that increase payout:
- Proof of exploit running on mainnet fork
- Clear on-chain evidence
- Reproducible in 5 minutes
- Open-source PoC with comments
- Professional report format
- Responsive to triager questions

---

## Timeline Management

```
Day 1:   Send TEASER email/TG/Twitter
Day 7:   Follow-up #1 if no response
Day 14:  Follow-up #2 — mention escalation (CVE, public disclosure timeline)
Day 21:  Escalate — tag on social media, contact other team members
Day 30:  Public disclosure if no payment and you choose that path
```

> **Note:** Most legit teams respond within 1-3 days. If they go past 7 days
> with zero response, either the email was wrong or they're ignoring you.
> Double-check contacts before escalating.
