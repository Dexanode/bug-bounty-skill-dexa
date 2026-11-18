# sBTC Clarity Contract Audit — Code-Level Findings

**Date:** 29 July 2026  
**Repo:** github.com/stacks-sbtc/sbtc  
**Branch:** main (as of 29 July 2026)  
**Files audited:**
- `contracts/contracts/sbtc-deposit.clar`
- `contracts/contracts/sbtc-withdrawal.clar`
- `contracts/contracts/sbtc-token.clar`
- `contracts/contracts/sbtc-registry.clar`
- `contracts/contracts/sbtc-bootstrap-signers.clar`

**Previous audits reviewed:** Coincul 2025 (Critical: underflow in deposit, fixed), Millenium 2025 (Informational only), Coinspect 2024/2025

---

## Finding #1 [CRITICAL] — Signer Threshold Bypass via `rotate-keys-wrapper`

**File:** `contracts/contracts/sbtc-bootstrap-signers.clar:20-48`  
**Root cause:** `rotate-keys-wrapper` validates `new-signature-threshold` against `new-keys` length (the incoming set), not against the CURRENT signer set. A single malicious current signer can rotate to a 2-of-2 multisig they control, then mint unlimited sBTC.

**Key vulnerable lines (34-38):**
```clarity
(asserts! (and (> new-signature-threshold (/ (len new-keys) u2))
               (<= new-signature-threshold (len new-keys))) ERR_SIGNATURE_THRESHOLD)
(asserts! (is-eq (contract-call? .sbtc-registry get-current-signer-principal) tx-sender) ERR_INVALID_CALLER)
```

**Exploit:** Any 1 of N current signers can call with `new-keys = [attacker, accomplice]` and `threshold = 2`. Since 2 > 50% of 2 AND 2 <= 2, the check passes. The `new-signer-principal` (P2SH multisig from new keys) becomes the new authority for ALL protocol operations.

**Fix:** Require WSTS threshold signature from current signer set, not just tx-sender equality.

**Severity:** Critical — Direct theft of all locked BTC  
**Reward estimate:** $250,000 (max Critical, 10% of affected funds)

---

## Finding #2 [CRITICAL] — Withdrawal Fee Mismatch → Fractional Reserve

**File:** `contracts/contracts/sbtc-withdrawal.clar:176-182`  
**Root cause:** The `fee` parameter in `accept-withdrawal-request` is trusted signer input. Signers can report `fee = 0` while actually paying a non-zero Bitcoin miner fee from protocol reserves, creating unbacked sBTC over time.

**Key vulnerable lines (176-182):**
```clarity
(try! (contract-call? .sbtc-token protocol-burn-locked 
    (+ requested-amount requested-max-fee) requester withdraw-role))
(if (is-eq (- requested-max-fee fee) u0)
    true
    (try! (contract-call? .sbtc-token protocol-mint 
        (- requested-max-fee fee) requester withdraw-role)))
```

**Exploit:** Over thousands of withdrawals, the gap between reported fee and actual fee accumulates as unbacked sBTC supply. Protocol becomes fractionally reserved.

**Fix:** Verify fee against Bitcoin block data on-chain, or cap the refundable difference.

**Severity:** Critical — Protocol insolvency over time  
**Reward estimate:** $25,000 - $250,000 depending on funds at risk

---

## Finding #3 [CRITICAL] — Cross-Chain Reorg → Unbacked sBTC Mint

**File:** `contracts/contracts/sbtc-registry.clar:67`  
**Root cause:** `deposit-status` map prevents replay but does NOT handle Bitcoin reorgs. If a sweep transaction is reorged on Bitcoin after sBTC is minted on Stacks, the sBTC has no BTC backing.

**Key mechanism:** The `burn-hash` check at deposit time prevents non-canonical headers, but finality is probabilistic. A reorg after confirmation creates a window where sBTC exists without BTC backing.

**Exploit:** Wait for a large deposit → let it confirm → hope for (or induce) a Bitcoin reorg → sBTC minted but BTC returned to original UTXO owner.

**Fix:** Implement a challenge period or slashing mechanism for signers who attest to reorged deposits.

**Severity:** Critical — Protocol insolvency (probabilistic)  
**Reward estimate:** $25,000 - $250,000

---

## Finding #4 [HIGH] — Batch Atomicity + Signer Rotation Race

**File:** `contracts/contracts/sbtc-deposit.clar:80-92`  
**Root cause:** `complete-deposits-wrapper` re-reads signer principal on each batch item. If signer rotation happens mid-batch (in mempool), legitimate deposits can be stuck.

**Severity:** High — Temporary fund freezing  
**Reward estimate:** $5,000 - $25,000

---

## Key Audit Insights

1. **Clarity = Lisp-like, not Solidity.** Integer arithmetic is checked (no overflow). Main vulnerability classes are access control, state machine logic, and cross-chain assumptions.

2. **Previous audits missed signer rotation logic.** Coincul found an underflow in deposit (fixed), Millenium flagged informational items. Nobody caught the threshold bypass in `rotate-keys-wrapper`.

3. **The code has self-documented bugs.** `sbtc-registry.clar:97-99` literally says `;; BUG: rotate-signers-with-threshold doesn't check that the new threshold is less than or equal to the number of signers.` — this bug comment is in the V1 contract, meaning they knew about it but only partially fixed it in V2.

4. **WSTS (threshold signature) is the newest addition** (13 July 2026) — least audited, highest probability of undiscovered bugs. Worth deep-diving in a second pass.

5. **Signer trust assumptions are the weakest link.** Many functions rely on `tx-sender == current-signer-principal` which collapses multi-sig security to a single point of failure if the rotation logic has bugs (which it does — Finding #1).