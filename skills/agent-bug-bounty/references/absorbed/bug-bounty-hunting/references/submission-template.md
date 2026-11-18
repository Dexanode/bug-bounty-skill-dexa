# Bug Bounty Submission Template

Example structure for Immunefi/Sherlock bug bounty submissions.
Adapt to the specific platform's requirements.

---

## Program
[PROGRAM NAME] Bug Bounty ([PLATFORM])
[PROGRAM URL]

## Target
**Asset:** [Primacy of Impact / Specific Contract Name]
**Contract/URL:** `[ADDRESS or URL]`
**Source:** [GitHub repo URL]

## Severity
**[Critical / High / Medium / Low]** — [One-line justification]
*(If doc-vs-implementation gap → typically Medium, $2,000)*

---

## Title
[Descriptive one-line title of the finding]

---

## Description

[2-3 paragraphs explaining the vulnerability. What is it? Where is it? Why does it matter?]

### Evidence

```solidity
// File: contracts/path/to/file.sol:LINE-LINE
// Code snippet showing the vulnerable code
[PASTE CODE]
```

**Key observations:**
- [Bullet 1]
- [Bullet 2]
- [Bullet 3]

### Root Cause

[Explain WHY the bug exists — deprecated feature, missing validation, doc gap, etc.]

**For "dead code / doc gap" findings:** emphasize that:
1. Documentation claims a security feature exists
2. Source code imports/hashes/functions for that feature are present but NEVER called
3. The gap means users relying on the documented protection are exposed

---

## Impact

### Direct Impact
- [What can the attacker do concretely?]

### Potential Exploit Scenarios
1. [Scenario 1]
2. [Scenario 2]

### Assets at Risk
- [Estimated value at risk, number of users affected]

---

## Proof of Concept

```bash
# 1. Clone and set up
git clone [REPO_URL]
cd [PROJECT]

# 2. Demonstrate the gap (for doc-gap findings: grep for zero usages)
grep -r "UNUSED_FUNCTION\|DEAD_TYPEHASH" contracts/
# → Found: definition only, zero callers

# 3. Verify at deployed address
# [Etherscan link showing no signature verification calls in bytecode]
```

For SC exploits: include a runnable Hardhat/Foundry test script.

---

## Remediation

**Option A: Implement the documented feature**
```solidity
// Add the missing verification
[FIX CODE]
```

**Option B: Update documentation**
Remove claims that the feature is enforced on-chain if it's not.

---

## References

- **Docs:** [URL]
- **GitHub:** [URL]
- **Affected file:** `path/to/file.sol` (lines X-Y)
- **Classification:** [Immunefi/Sherlock severity classification URL]
