# Reference: Cross-Chain Bridge Audit Patterns

> Solidity patterns specific to bridge/Vault/CEA architectures with TSS-controlled
> outbound flows, proxy+delegatecall migration, and deterministic CREATE2 deployments.
> Derived from Push Chain DualDefense audit analysis (Jul 2026).

## Audit Workflow for Bridge Codebases

```
Scope Docs → git clone → CLAUDE.md / README → Interface files (IVault, IGateway)
→ Core contracts (Gateway, Vault, Factory) → Proxy contracts → Migration contracts
→ Cross-reference: signature scheme, rate limits, oracle, token handling
```

### Step-by-step

1. **Clone target commit** — scope specifies the exact commit hash
2. **Read CLAUDE.md** — modern audits embed architecture docs in CLAUDE.md (push-chain-core repo had one). This is gold — skip reading general docs, go straight here.
3. **Map actors & trust boundaries**:
   - Who can call what? (TSS_ROLE, OPERATOR_ROLE, VAULT_ROLE, UEModule)
   - What's trusted? (TSS address, oracle address, vault address)
   - What's permissionless? (deposit, swap, UEA deployment)
4. **Read interface files first** — `IUniversalGateway`, `IVault`, `ICEA`, `IPRC20` — understand the function signatures and intended behavior before reading implementation
5. **Read critical core contracts**: Factory (deployment logic), Vault (fund custody), Gateway (deposit/routing), Proxy (storage layout), Implementation (execution logic)
6. **Apply vulnerability patterns** — see sections below
7. **Prioritize by exploitability** — not just "could this happen" but "how would an attacker actually trigger this profitably"

## Bridge-Specific Vulnerability Patterns

### 1. Proxy Storage Collision

**Risk:** Implementation contract storage overlaps with proxy's implementation slot.

**Check:**
- What slot does the proxy use for `_implementation`? (e.g. `keccak256("uea.proxy.implementation") - 1`)
- What slot does the implementation start at? (slot 0 for first state variable)
- Are they the same? Proxy uses high slot (`0x868a...`), implementation uses low slots → safe.

**Exploit:** If collision exists, a delegatecall'd migration can overwrite the proxy's implementation address without going through the factory.

### 2. Delegatecall Migration | Slot-Writer Pattern

**Risk:** The migration contract (called via delegatecall from proxy) can write to ANY storage slot of the proxy.

**Check:**
- Migration contract hardcodes the new implementation address (`immutable` in constructor)
- Migration contract ONLY writes to the `_LOGIC_SLOT` (one `sstore`)
- `migrateUEAEVM.selector` is hardcoded in `_handleMigration` — user cannot call arbitrary migration functions
- Check `onlyDelegateCall` modifier: `address(this) != migrationImplementation` prevents direct calls

**Anti-pattern:** Migration contract stores mutable state that could change between signing and execution.

**Exploit path:** If migration contract has mutable addresses or functions beyond slot-writer, attacker could trigger migration with a malicious implementation that takes over the proxy.

### 3. EIP-712 Domain Separator — Cross-Chain Replay Protection

**Check:**
- `domainSeparator()` includes `block.chainid` as salt → prevents cross-DEPLOYMENT replay
- `address(this)` (proxy address) → prevents cross-PROXY replay
- Chain namespace/ID from `_universalAccountId` → scopes to origin chain

**Anti-pattern:** Domain separator missing `block.chainid` → same deployment on multiple chains can replay signatures.

### 4. CREATE2 Deterministic Deployment

**Risk:** Pre-computed addresses, collision, front-running.

**Check:**
- What salt is used? (hash of account ID → deterministic per-user)
- Can same account be deployed twice? Check if factory checks `UOA_to_UEA[salt]` or `_hasCode(existing)` before deploying
- What if contract is selfdestructed and CREATE2 re-deploys at same address with different code?

**Push Chain-specific:**
- `CEAFactory.deployCEA` checks `pushAccountToCEA[pushAccount]` + `_hasCode()` before deploying ✓
- `UEAFactory.deployUEA` does NOT check mapping — just calls `cloneDeterministic()` which reverts if code exists (CREATE2 opcode behavior)
- No selfdestruct in UEA/CEA → no re-deploy risk

**Exploit path (low prob):** If a proxy has `selfdestruct` upgrade, attacker destroys old proxy → redeploys malicious code at same address via factory → hijacks user's account. Mitigated if factory checks `_hasCode()` AND migration doesn't add selfdestruct.

### 5. Vault Fund Custody — TSS-Controlled Outbound

**Risk:** TSS_ROLE can move ALL funds from Vault (single point of compromise).

**Check:**
- `finalizeUniversalTx` — TSS can send any amount to any CEA → any recipient
- `rescueFunds` — TSS can push funds to ANY `revertRecipient` without CEA interaction
- `revertUniversalTx` — TSS can return funds to revertRecipient
- Is there a `isExecuted[subTxId]` check at the Vault level? (No — in Push Chain, check is only at the Gateway level; Vault relies on atomic revert)

**Exploit path (high impact, needs TSS compromise):** TSS key leaked → attacker drains all Vault funds.

**Replay risk:** Vault.revertUniversalTx/Vault.rescueFunds transfer tokens to Gateway FIRST, then Gateway checks `isExecuted`. Atomic revert protects this in a single tx, but a malicious TSS can replay the same `subTxId` with different params — the Gateway check catches this, but the Vault doesn't have its own replay protection.

### 6. CEA Force-Funding — Stuck Native Tokens

**Risk:** Native ETH sent to CEA via selfdestruct or coinbase transaction becomes permanently locked.

**Check:**
- CEA blocks `recipient == address(this)` in `_handleSingleCall` and `_handleMulticall` (self-call prevention)
- No withdraw/take function in CEA
- `rescueFunds` only available via TSS-signed Vault transaction, not CEA-level

**Impact:** Native tokens sent directly to CEA (not via Vault) cannot be moved by anyone. This is a permanent fund sink, not an exploit path.

### 7. Rate Limit Cross-Contamination

**Check:** When a FUNDS transaction includes native gas (batching), does it consume BOTH gas rate limits AND fund rate limits?

**Push Chain pattern:** In `_sendTxWithFunds`, if `nativeValue > 0` and `token != address(0)`, it calls `_sendTxWithGas` (consumes block USD cap) AND `_consumeRateLimit` for the token. This is by design but could allow:
- Gas limit depleted by fund transactions → blocks pure gas transactions
- Both limits must be checked independently

### 8. Oracle Dependency in Rate Limits

**Check:**
- Chainlink ETH/USD price used for instant route (GAS/GAS_AND_PAYLOAD) caps
- Staleness: `chainlinkStalePeriod >= MIN_CHAINLINK_STALE_PERIOD` (10 min)
- `answeredInRound < roundId` check prevents stale round data
- `priceInUSD > 0` prevents negative/zero price
- L2 sequencer uptime feed (optional) with grace period

**Exploit path:** If oracle returns manipulated/freshly-malicious data (very rare), instant route caps are wrong → too much gas deposited or blocked.

### 9. Fee-on-Transfer Token Handling

**Check:**
- `_handleDeposits` uses `balanceBefore / balanceAfter` check → rejects fee-on-transfer tokens explicitly (hard revert, not silent)
- `_swapToNative` also checks `balanceOf(address(this)) - balBefore != amountIn` → same protection
- Not all bridges do this — the safe pattern is: pull tokens → verify received amount == expected amount → revert if mismatch

### 10. Migration — Atomic Upgrade Without Validation

**Check:**
- Migration is a one-step delegatecall with no sanity check on the new implementation
- If the new implementation has a different storage layout, proxy storage is corrupted
- If migration contract address is updated while user's migration payload is pending, the old signature authorizes migration to a COMPLETELY DIFFERENT implementation than intended

**Mitigation:** Migration contract is `immutable` (address set once in constructor, slot-writer pattern), so even if factory's `CEA_MIGRATION_CONTRACT` changes, old migrations still update to the ORIGINAL new implementation.

## Key Question Checklist for Each Bridge

- [ ] Cross-chain message replay protection (nonce + chainId + origin)?
- [ ] TSS is single point of failure?
- [ ] Proxy storage collides with implementation?
- [ ] Migration contract can write arbitrary storage?
- [ ] CREATE2 can be front-run or re-deployed after selfdestruct?
- [ ] Fee-on-transfer tokens silently underflow accounting?
- [ ] Oracle price can be manipulated within a single tx (flash loan)?
- [ ] Rate limits share context between gas and fund paths?
- [ ] Rescue/revert paths have replay protection?
- [ ] Who can deploy a user's account (permissionless factory)?
- [ ] Self-call blocking — can funds be stuck in proxy contracts?
