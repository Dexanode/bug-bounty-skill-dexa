# Reference: Web3 / Smart Contract Exploitation (v2)

> Full coverage: finding, exploiting, and proving vulnerabilities in smart contracts,
> dApps, and on-chain systems. PoC in Foundry/Hardhat fork — prove exploits work safely.

## Platform Landscape
- **Immunefi** — largest smart contract bounty; rewards based on impact (% of funds at risk).
- **Code4rena / Sherlock / Cantina** — competitive time-boxed audit contests.
- **HackenProof, protocol in-house programs** — check individual policies.

## Core Exploit Verification
- **PoC in fork/local/testnet.** Fork mainnet to Foundry/Hardhat.
- **Funds-at-risk estimation** must be realistic.
- **Whitehat rescue** only through official program procedures.

---

## Smart Contract Vulnerability Classes

### Reentrancy
- **Single-function**: external call before state update, CEI violated.
- **Cross-function**: state shared across functions.
- **Cross-contract**: via token hooks (ERC777, ERC721, ERC1155).
- **Read-only**: view returns stale state during reentrant call.
- **Detection**: grep for external calls before state writes.
- **Fix**: checks-effects-interactions, reentrancy guard, pull-over-push.

```solidity
// Attacker contract
function attack() external {
    target.deposit{value: 1 ether}();
    target.withdraw(1 ether);
}
receive() external payable {
    if (address(target).balance >= 1 ether) {
        target.withdraw(1 ether);
    }
}
```

### Access Control Failures
- **Detection**: sensitive functions without modifiers; uninitialized implementation; init callable multiple times.
- **Exploitation**: call protected functions from unauthorized accounts, reinitialize.
- **Fix**: Ownable/AccessControl, `_disableInitializers()`, init protection.

### Oracle / Price Manipulation
- **Detection**: price from single DEX spot price; no TWAP; stale Chainlink feeds.
- **Exploitation**: flash loan → swap to manipulate pool → trigger target.
- **Fix**: TWAP, multi-source oracle, sanity bounds, staleness checks.

### Integer / Accounting Errors
- **Detection**: rounding favoring attacker, unchecked math (<0.8), share inflation (ERC4626 donation attack), rebase token incompatibility, fee-on-transfer accounting.
- **Exploitation**: precision attacks, first-deposit frontrun.
- **Fix**: round in protocol's favor, virtual shares, invariant validation.

### Logic / Invariant Violations
- **Detection**: invariants (total supply, collateralization ratio) broken by specific sequences.
- **Exploitation**: Foundry invariant tests to find violation paths.
- **Fix**: enforce invariants on-chain, restrict state transitions.

### DoS / Griefing
- **Detection**: unbounded loops, gas griefing, external call dependency.
- **Exploitation**: make function consume all gas, revert via external dependency.
- **Fix**: avoid unbounded loops, pull pattern, gas limits.

### Signature Vulnerabilities
- **Detection**: signatures without nonce/domain/expiry; cross-chain replay; malleability.
- **Exploitation**: replay signatures, forge via malleability, recover keys.
- **Fix**: EIP-712, nonce, deadline, chainId in digest.

### Front-running / MEV
- **Detection**: sensitive operations without ordering protection.
- **Exploitation**: sandwich, liquidation frontrunning, NFT mint sniping.
- **Fix**: slippage bounds, commit-reveal, private mempool/Flashbots.

### Upgradeability & Proxy
- **Detection**: storage collision; uninitialized implementation; exposed admin.
- **Exploitation**: self-destruct + CREATE2 to replace implementation.
- **Fix**: proven proxy patterns (UUPS/Transparent), timelock, storage gaps.

### Flash Loan Attack Vectors
- **Detection**: price from pool balances, governance voting from holdings.
- **Exploitation**: borrow → manipulate → extract → repay in one tx.
- **Common targets**: oracle-dependent protocols, token-based governance.

### Cross-chain / Bridge
- **Detection**: message validation gaps, replay across chains, missing finality checks.
- **Exploitation**: forge messages, replay deposits, exploit race conditions.
- **Fix**: replay protection (nonce + chainId), validate proofs, finality delays.

---

## Contract Analysis Workflow
1. Get verified source from explorer or program repo.
2. Map architecture: actors, fund flows, external calls, trust assumptions.
3. Form hypotheses per vulnerability class above.
4. Prove with **Foundry PoC on fork** (test that fails = invariant broken).
5. Estimate funds at risk → severity.
6. Report with full exploit scenario, PoC code, financial impact.

## Unverified Contract Analysis (Bytecode Reverse Engineering)

When source code is NOT available (unverified, self-destructed, or non-open-source contracts).

### Step 1: Check Proxy Nature
```python
# EIP-1967 storage slots to check:
beacon_slot   = '0xa3f0ad74e5423aebfd80d3ef4346578335a9a72aeaee59ff6cb3582b35133d50'
impl_slot     = '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
admin_slot    = '0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103'

# Call eth_getStorageAt with each slot
# If impl slot is non-zero → UUPS/Transparent proxy
# If beacon slot is non-zero → Beacon proxy
# If code size > 2000 AND impl slot = 0 → standalone contract (EIP-1967 not forced)
```

### Step 2: Bytecode Size & Compiler Fingerprinting
```python
code = get_code(contract_address)
size = len(code) // 2  # in bytes

# Size heuristics:
# < 100 bytes     → EOA/minimal proxy (ERC-1167 clone)
# 100-2000 bytes  → Minimal contract (simple token, basic storage)
# 2000-10000 bytes→ Standard contract (ERC20, vault, vesting)
# 10000-45000 bytes→ Complex contract (DEX, lending, bridge)
# > 45000 bytes   → Multi-contract or proxy with high overhead
```

### Step 3: Function Selector Extraction
```python
from pyevmasm import disassemble_all
from eth_hash.auto import keccak

# Disassemble bytecode → find PUSH4+EQ pattern pairs
# Modern Solidity dispatch: PUSH4 <selector> → EQ → PUSH <offset> → JUMPI
# Extract all PUSH4 constants that are function selectors

# Known selector database:
# 4byte.directory API: https://www.4byte.directory/api/v1/signatures/?hex_signature=0x...
# Common selectors: owner()=0x8da5cb5b, claim()=0x4e71d92d, transfer()=0xa9059cbb
```

### Step 4: Look Up Unknown Selectors
```bash
# Batch lookup on 4byte.directory:
curl -s "https://www.4byte.directory/api/v1/signatures/?hex_signature=0xXXXXXXXX"
# Multiple results possible — use context to determine the right one
# If 4byte returns nothing, try brute-force common function patterns
```

### Step 5: Query Contract State
```python
# Call each identified function with sample inputs
# For read functions (view/pure):
def eth_call(data):
    return requests.post(rpc, json={
        'jsonrpc': '2.0', 'method': 'eth_call',
        'params': [{'to': contract, 'data': data}, 'latest'], 'id': 1
    }).json().get('result')

# For write functions → encode calldata and simulate via eth_call
# (eth_call runs the logic without state changes, safe to probe)

# Probe with zero address to see if function requires auth:
result = eth_call(selector + '0000000000000000000000000000000000000000000000000000000000000000')
# If reverts → function has access control or input validation
# If returns a value → we can understand the contract's storage layout
```

### Step 6: Build Function Map
Create a complete interface of the contract:
- Write functions → likely need special access (owner, admin, role)
- Read functions → query without restrictions
- Initialize functions → test if re-initializable (critical bug!)
- Unknown selectors → document and investigate

### Step 7: Critical Bug Checks
1. **Re-initialize**: Call `initialize(...)` via eth_call — if it doesn't revert with "already initialized", the contract can be hijacked
2. **Selfdestruct**: Check bytecode for `0xff` (SELFDESTRUCT opcode) — if present and callable by anyone → contract can be killed
3. **Storage collision**: If proxy + implementation, check if both use same storage slots
4. **Backdoor functions**: Unknown selectors that write state without proper access control

## Anti-patterns
- "Just test small on mainnet" → NO. Always fork/testnet.
- Overclaiming "critical, all funds stolen" without full exploit path proof.
- Missing scope check: many programs only cover specific contracts.