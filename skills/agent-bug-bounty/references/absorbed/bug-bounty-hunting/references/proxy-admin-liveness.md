# Proxy Admin Liveness Check — Dead Admin Detection

> When you identify the EIP-1967 admin of a proxy, verify whether it's alive (can upgrade) or dead (proxy frozen forever).

## The Three Liveness Checks

After finding the admin address from the EIP-1967 slot, always check three things:

```python
admin = "0xYOUR_ADMIN_ADDRESS"

# 1. Nonce — has this address EVER sent a transaction?
nonce = w3.eth.get_transaction_count(admin)
#   - nonce > 0 → EOA that has been used (keys might exist)
#   - nonce = 0 → never sent a tx (dead or never-used EOA)

# 2. Code — is this a contract or EOA?
code = w3.eth.get_code(admin)
#   - code > 0 bytes → contract (check what it does)
#   - code = 0 bytes → EOA or selfdestructed contract

# 3. Balance — does it hold value?
balance = w3.eth.get_balance(admin)
```

## Interpreting the Results

| Nonce | Code | Balance | Meaning |
|---|---|---|---|
| 0 | 0 | 0 | **DEAD ADMIN** — never used, no BNB, no code. Proxy permanently frozen. |
| 0 | 0 | >0 | Funded but never used EOA. Keys might exist in a mnemonic somewhere. |
| >0 | 0 | any | Active EOA. Private key exists and has been used. |
| any | >0 | any | Contract. Check owner() or getProxyAdmin() to find who controls upgrades. |

## Nonce=0 Edge Cases

- **Nonce=0 does NOT mean "never existed"** — an address exists on-chain as soon as it receives its first wei (account is implicitly created). Nonce only increments when the account SENDS a transaction.
- **Contract selfdestruct**: a selfdestructed contract keeps its nonce (usually 1+). If nonce=0 AND code=0, it was NEVER a contract.
- **CREATE2 deployment**: if the admin was deployed via CREATE2 with a salt, the address doesn't exist until the deployment tx. After selfdestruct, nonce stays at 1+.

## Why This Matters

- **Dead admin** → proxy can NEVER be upgraded. The implementation is permanently frozen.
- **But**: the implementation's OWNER (separate address) still controls admin functions like setRewards, transferOwnership, pause, etc. Losing admin ≠ losing Owner access.
- **Exploit implication**: if admin is dead, you can't change the implementation. Focus entirely on implementation-level bugs (access control, reentrancy, logic flaws).

## Cross-Reference with Owner

Always check BOTH the proxy admin AND the implementation owner:

```python
# Implementation owner (reads from proxy storage through delegatecall)
owner_selector = '0x8da5cb5b'
r = w3.eth.call({'to': PROXY, 'data': owner_selector})
impl_owner = '0x' + r[-40:].hex()

# Proxy admin (EIP-1967 slot)
admin_slot = '0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103'
r = w3.eth.get_storage_at(PROXY, admin_slot)
proxy_admin = '0x' + r[-20:].hex()

# These are OFTEN DIFFERENT addresses:
#   - ProxyAdmin = controls UPGRADES (can change implementation)
#   - ImplOwner  = controls LOGIC functions (setRewards, transferOwnership)
```

## Architecture Diagram

```
Proxy (EIP-1967)
  ├── Implementation ─── .owner() → Owner EOA (controls: setRewards, etc.)
  └── Admin ──────────── can upgrade proxy
      └── if Admin is dead → proxy frozen FOREVER
```
