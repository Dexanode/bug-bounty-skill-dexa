# BattleChain Confidence Pools — Audit Case Study

CodeHawks contest (2026-07), 589 nSLOC, 7.25 ETH prize pool, Foundry + Solidity.
Only 1 active contest across all platforms during this period (July 2026 low season).

## Codebase

- `ConfidencePool.sol` (840 lines) — core pool: stake, withdraw, contributeBonus, flagOutcome, claimSurvived, claimCorrupted, claimAttackerBounty, claimExpired, k=2 bonus formula
- `ConfidencePoolFactory.sol` (175 lines) — UUPS-upgradeable factory, clone pools, token allowlist
- `PoolStates.sol` — state enum
- `DESIGN.md` (316 lines) — preemptive documentation anticipating auditor questions

## Key Finding: Balance-Diff Over-Credits on Token Rebase

### Root Cause

`stake()` L236-242 uses balance-diff (`balanceAfter - balanceBefore`) as defense-in-depth against fee-on-transfer tokens:

```solidity
uint256 balanceBefore = stakeToken.balanceOf(address(this));
stakeToken.safeTransferFrom(msg.sender, address(this), amount);
uint256 balanceAfter = stakeToken.balanceOf(address(this));
uint256 received = balanceAfter > balanceBefore ? balanceAfter - balanceBefore : 0;
// No ceiling check: received can exceed amount
```

When token rebases +5% between the two `balanceOf` calls, `balanceAfter` includes both the transfer AND the pool's rebase gain. `received > amount`.

### Attack Walkthrough

1. Pool holds 1000 tokens from prior stakers
2. Token proxy-upgraded → introduces positive rebase (+5%)
3. Rebase triggers: `balanceOf(pool)` silently becomes 1050
4. Attacker calls `stake(100)`: `balanceBefore=1050`, transfer=100, `balanceAfter=1150`
5. `received = 1150 - 1050 = 150` → attacker credited 150 instead of 100
6. Extra 50 was pool's pre-existing rebase gain, not attacker's deposit

### Why the allowlist doesn't prevent this

Factory checks `allowedStakeToken` at `createPool` time (L77). Factory's OWN COMMENT (L26-31, L233-234) acknowledges proxy upgrade risk: "proxy-token upgrade post-allowlist". De-listing doesn't affect existing pools.

### Impact

| Resolution Path | Impact |
|----------------|--------|
| SURVIVED | Attacker's inflated `eligibleStake` captures disproportionate bonus share, diluting honest stakers |
| CORRUPTED (good-faith) | `bountyEntitlement` fixed at flag time; attacker withdraws inflated share, reducing whitehat bounty |
| CORRUPTED (bad-faith) | Recovery receives less than intended due to inflated withdrawals |
| Accounting | `totalEligibleStake` permanently exceeds actual pool balance |

### Finding Variants

1. **`stake()` (L236-242)** — over-credits `eligibleStake`
2. **`contributeBonus()` (L275-279)** — inflates `totalBonus` using same balance-diff

Both submitted as separate findings in CodeHawks.

### Severity: Medium

- Direct fund loss against stakers/whitehats
- Requires proxy-upgradeable token (standard DeFi infrastructure — USDC, USDT, DAI)
- Governance-introduced rebasing is realistic
- Factory comment explicitly names this vector

### Test Gap

`test/unit/ConfidencePool.fot.t.sol` has 7 tests for fee-on-transfer (`received < amount`):
- `testStakeWithFeeOnTransferCreditsReceivedAmount`
- `testContributeBonusWithFeeOnTransferCreditsReceivedAmount`
- `testTotalStakedMatchesBalanceAfterMultipleFoTStakes`
- `testStakeRevertsNoTokensReceivedWith100PercentFee`
- `testContributeBonusRevertsNoTokensReceivedWith100PercentFee`
- `testStakeWithStandardTokenCreditsExactAmount`
- `testStakeFoTBelowMinStakePostFeeReverts`

**Zero tests for `received > amount` (rebasing).** This asymmetry in test coverage is the strongest evidence that the rebase vector was not considered.

### PoC Structure

Used a `RebaseToken` mock that overrides `balanceOf` to return `base + (base * 5) / 100` after `triggerRebase()` is called. Full Foundry test with setup + assertions:

```solidity
function testRebaseInflatesStake() public {
    // Alice stakes 1000 legitimately
    // Trigger +5% rebase
    // Bob stakes 100 during rebase
    // Assert: bob.eligibleStake > 100 (over-credited)
    // Assert: totalEligibleStake > actual balance (accounting broken)
}
```

### Mitigation

One line: `if (received > amount) revert ExcessiveTokensReceived();`

Or cap: `uint256 credited = received > amount ? amount : received;`

## DESIGN.md as a Double-Edged Sword

The 316-line DESIGN.md preemptively addresses virtually every common false positive:

- Registry-state vocabulary (UNDER_ATTACK ≠ "breach in progress")
- Why EXPIRED while attackable is correct
- Deposits during UNDER_ATTACK intentionally allowed
- Re-flag window closing on first claim (by design, not front-runnable)
- Principal resolution decoupled from risk observation
- Auto-CORRUPTED backstop scope blindness (accepted trust assumption)
- k=2 bonus formula and T anchoring
- Scope locking mechanics
- Withdraw lifecycle and escape hatch
- Sponsor trust surface
- External registry trust assumption (DAO-controlled singleton)
- CORRUPTED bounty mechanics
- claimExpired race (documented and accepted)

**Strategic lesson:** When a protocol ships a DESIGN.md this thorough, finding a second bug is extremely difficult. The document covers ~95% of what an auditor would question. Focus exclusively on:

1. **Behaviors NOT mentioned in DESIGN.md** — the rebase vector was never covered
2. **Test gaps** — what the tests DON'T test is where bugs live
3. **Implementation deviations from documented intent**
4. **Interactions between documented behaviors**

## CodeHawks Submission Mechanics

- **Multiple submissions allowed** — submit every unique valid finding
- **Form structure:** Severity dropdown, Scope dropdown, Description (free text)
- **Only Description is manually editable** — other fields are pre-populated dropdowns
- **Description format** (from winning Curve s/131): Title → Summary → Vulnerability Details (affected code + root cause) → Impact → PoC → Mitigation
- **PoC should be runnable Foundry test** — not just pseudo-code
- **No separate "Risk" or "Severity Justification" sections** in Description — keep it focused
- **Severity justification is implicit** in Impact and Vulnerability Details

## Lessons from This Session

1. **Read DESIGN.md FIRST** — it tells you what NOT to report (316 lines of preemptive documentation)
2. **Test gaps are gold** — FOT tested, rebase not tested → finding opportunity
3. **Finding variants strengthen your position** — `stake()` + `contributeBonus()` share the same pattern
4. **Multiple submissions increase prize pool share** — CodeHawks allows unlimited submissions
5. **Factory comments can be used as evidence** — L26-31 and L233-234 explicitly name the attack vector
6. **During low season, be patient** — July 2026 had only 1 active contest; don't force submissions
7. **Don't dilute with weak findings** — Finding #2 (contributeBonus rebase) and #3 (claimExpired race) were both dropped as too weak/duplicate. Focus energy on the strongest finding.
8. **Submission format matters** — studied winning Curve submission (s/131) to match expected CodeHawks format
