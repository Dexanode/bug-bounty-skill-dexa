---
name: blockchain-contract-recon
description: >-
  On-chain contract analysis methodology — function discovery from bytecode,
  proxy chain tracing (EIP-1967/1822/7702), state variable probing, event
  decoding, ownership/capability mapping. Use when you have a contract address
  and need to understand what it does, who controls it, and what data it stores.
---

# SKILL: Blockchain Contract Recon — On-Chain Analysis Methodology

> **AI LOAD INSTRUCTION**: Forensics methodology for analyzing unknown EVM contracts
> from bytecode alone. Covers function selector extraction, state variable disclosure,
> proxy ownership tracing, EIP-7702 delegation analysis, and multi-chain footprinting.
> Combines RPC probing with 3rd-party signature databases.

## 0. ROUTING

- Load [smart-contract-vulnerabilities](../smart-contract-vulnerabilities/SKILL.md) when you've mapped the contract and need to audit for specific bug patterns (reentrancy, overflow, access control).
- Load [defi-attack-patterns](../defi-attack-patterns/SKILL.md) when the target is a DeFi protocol (flash loans, oracle manipulation, MEV).
- Load [recon-and-methodology](../recon-and-methodology/SKILL.md) for the web-app side (subdomains, endpoints, JS mining) of the same project.
- This skill covers the on-chain/contract side — what you learn from the bytecode, storage, and event logs.

---

## 1. FUNCTION DISCOVERY FROM BYTECODE

Given only a contract address, extract its function selectors without source code.

### 1.1 Get the Bytecode

```python
import requests
BSC = 'https://bsc-dataseed1.binance.org'  # or any EVM RPC
r = requests.post(BSC, json={
    'jsonrpc':'2.0','id':1,'method':'eth_getCode',
    'params':['0xCONTRACT_ADDRESS','latest']
})
code = r.json()['result']
```

### 1.2 Extract PUSH4 Selectors

In Solidity compiled bytecode, each public/external function appears as `PUSH4 <selector>` (`0x63`) followed by `EQ` (`0x14`).

```python
selectors = {}
for i in range(2, len(code) - 8, 2):  # skip '0x'
    if code[i:i+2] == '63':  # PUSH4 opcode
        sel = code[i+2:i+10]
        if len(sel) == 8 and all(c in '0123456789abcdef' for c in sel):
            # Count occurrences to filter noise
            selectors[sel] = selectors.get(sel, 0) + 1
```

### 1.3 Look Up on 4byte.directory

```python
import urllib.request, json

def lookup_4byte(sel_hex):
    url = f'https://www.4byte.directory/api/v1/signatures/?hex_signature=0x{sel_hex}'
    req = urllib.request.Request(url, headers={'User-Agent': 'Mozilla/5.0'})
    with urllib.request.urlopen(req, timeout=3) as resp:
        data = json.loads(resp.read())
        if data['results']:
            return data['results'][0]['text_signature']
    return None
```

### 1.4 Detecting Contract Upgrades via Selector Comparison

When you have a target's frontend JS (extracted ABI/selectors) AND the on-chain bytecode, you can determine if the contract was **upgraded to remove functions** — critical for deciding whether an exploit path is alive or dead.

**Methodology**:

```
1. Extract ABI signatures from frontend JS
   └─ Use grep/search_files for known function names → compute keccak256 selectors

2. Confirm proxy pattern and read implementation
   └─ EIP-1967 slot → implementation address (see Section 2)

3. Scan implementation bytecode for PUSH4 selectors
   └─ Check EACH ABI selector against the impl's PUSH4 values

4. Compare → three outcomes:
   ├─ SELECTOR PRESENT → function exists on-chain → viable target
   ├─ SELECTOR ABSENT → function was REMOVED in an upgrade → DEAD PATH
   └─ UNKNOWN SELECTOR → function exists but wasn't in the ABI → investigate
```

**Python Pattern**:

```python
# Step 1: compute selectors from ABI signature strings
def sig_to_selector(sig: str) -> str:
    return keccak(sig.encode())[:4].hex()

# Your ABI-derived signatures
abi_sigs = {
    'buy': 'buy(address,uint256,uint256,address,uint256,uint8,bytes32,bytes32)',
    'burn': 'burn(bytes32,address,uint256,uint256,uint256,uint8,bytes32,bytes32)',
    'claim': 'claim(bytes32,uint256,address,uint256,uint8,bytes32,bytes32)',
}
abi_selectors = {name: sig_to_selector(sig) for name, sig in abi_sigs.items()}

# Step 2: get implementation bytecode
impl_addr = '0x...'  # from EIP-1967 slot
code = w3.eth.get_code(impl_addr)

# Step 3: find all PUSH4 (0x63 opcode) in bytecode
onchain_selectors = set()
for i in range(len(code) - 4):
    if code[i] == 0x63:
        sel = code[i+1:i+5].hex()
        # Filter: valid 4-byte hex, not part of string constants
        if all(c in '0123456789abcdef' for c in sel):
            onchain_selectors.add('0x' + sel)

# Step 4: compare
for name, sel in abi_selectors.items():
    present = sel in onchain_selectors
    print(f"  {'✅' if present else '❌'} {name} ({sel}) — {'LIVE' if present else 'REMOVED'}")
```

**⚠️ PITFALL — False Negatives from Optimized Compilation**:
- Solidity 0.8.20+ with `via-ir` may inline selectors differently — PUSH4 may not appear in the dispatch table. Always fall back to an `eth_call` with dummy-packed calldata to confirm.
- Vyper contracts use a different dispatch mechanism entirely (binary search via PUSH2/PUSH4 pairs).

**⚠️ PITFALL — Proxy vs Implementation**:
- Always scan the IMPLEMENTATION bytecode (from EIP-1967 slot), not the proxy's bytecode. The proxy only has 5 admin function selectors; all other calls are forwarded blindly.
- The proxy's 2227-byte bytecode is IDENTICAL regardless of implementation. Size alone doesn't tell you what functions exist.

### 1.5 View Function Probing (eth_call)

For suspected view functions, call them on-chain with known-good inputs:

```python
def call(to, data):
    r = requests.post(RPC_URL, json={
        'jsonrpc':'2.0','id':1,'method':'eth_call',
        'params':[{'to':to,'data':data},'latest']
    })
    return int(r.json().get('result', '0x0'), 16) if 'result' in r.json() else None

# ABI-encode address parameter: selector + address (20 bytes, left-padded to 32)
selector = '0x94e11ca8'  # getUnlocked(address)
addr_padded = '0xTARGET_ADDR'[2:].lower().zfill(64)
result = call(PROXY, selector + addr_padded)
```

**⚠️ COMMON GOTCHA**: Do NOT prepend an extra `0x` — the selector already starts with `0x`, so `'0x' + selector + param` produces `'0x0x...'` (double prefix). Use `selector + param` directly (the function already returns `0x`).

### 1.6 Call with `from` Override for Access Control Testing

```python
r = requests.post(RPC_URL, json={
    'params': [{'from': ATTACKER, 'to': TARGET, 'data': '0x' + selector + param}, 'latest']
})
```

This reveals revert messages. Decode revert-reason strings:

```python
# Revert selector for string: 0x08c379a0
err_data = response['error']['message']  # find hex after "execution reverted: "
if '08c379a0' in err_data:
    idx = err_data.index('08c379a0') + 8
    raw = bytes.fromhex(err_data[idx:])
    str_len = int.from_bytes(raw[32:64], 'big')
    reason = raw[64:64+str_len].decode('utf-8')
```

**⚠️ PITFALL**: Some RPCs fail with `invalid argument 0: json: cannot unmarshal invalid hex string` — this is caused by the double-0x bug above. Always verify the data hex starts with exactly one `0x`.

---

## 2. PROXY CHAIN TRACING

Transparent proxies store critical addresses in EIP-1967 storage slots.

### 2.1 Implementation Slot

```python
IMPL_SLOT = '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
r = requests.post(RPC_URL, json={
    'params': [PROXY_ADDRESS, IMPL_SLOT, 'latest']
})
impl = '0x' + r.json()['result'][-40:]
```

### 2.2 Admin Slot

```python
ADMIN_SLOT = '0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103'
```

### 2.3 Full Chain

```
Buy Proxy (user-facing)
  ├── EIP-1967 Implementation → the logic contract (call dispatch)
  ├── EIP-1967 Admin          → often a ProxyAdmin contract
  │   └── ProxyAdmin.owner() → multisig or deployer EOA
  └── Implementation.owner()  → deployer / timelock (separate from admin!)
```

### 2.4 TUP Bytecode Fingerprint (Quick Detection)

Before reading storage slots, you can identify a TransparentUpgradeableProxy (TUP) from its entry-point bytecode alone. OpenZeppelin's TUP v4.x has a characteristic bytecode pattern that sets it apart from UUPS or minimal proxies.

**Key structural indicators** (offsets from bytecode start `0x`):

| Offset | Pattern | What it means |
|--------|---------|---------------|
| 0 | `60 80 60 40 52` | `PUSH1 0x80; PUSH1 0x40; MSTORE` — standard Solidity free-memory-pointer header |
| ~5-16 | `36 61 00 13 57` | `CALLDATASIZE; PUSH2 <offset>; JUMPI` — branch on empty calldata |
| ~32-56 | `33 60 01 60 01 60 a0 1b 03 14 15 61 01 6f 57` | **`CALLER`** → mask to 20 bytes → compare with stored admin → `ISZERO` → `JUMPI` — the admin-only check (distinctive to TUP) |
| ~57-230 | `63 1b 2c e7 f3`, `63 27 8f 79 43`, `63 08 f2 83 97`, `63 03 e1 46 91`, `63 5c 60 da 1b` | PUSH4 selectors for `upgradeTo`, `upgradeToAndCall`, `changeAdmin`, `implementation()`, `admin()` |
| ~233-330 | PUSH32 starting with `0x5472616e73706172656e745570677261646561626c6550726f78793a2061646d` | Error string `"TransparentUpgradeableProxy: admin cannot fallback to proxy target"` — definitive confirmation |

**Quick check**: Read the first 200 bytes. If you see `CALLER` compared against a stored address (the admin check), followed by at least 3 of the 5 admin selectors above, and the error string at offset ~233+, it is 100% a TUP.

**2227-byte constant**: OpenZeppelin's TUP v4.9.x compiles to **exactly 2227 bytes** on BSC/Ethereum. If you see multiple contracts with this exact code size, they are all TUP proxies — likely with **different implementations** pointed at by their EIP-1967 storage slots.

**Critical operational insight**: When three contracts (buy, nft, campaign) are all 2227-byte TUPs, the implementation code is the key discriminator. Calling a function that was in an OLD implementation (e.g., `buy()`) will succeed on the proxy because the proxy forwards all non-admin calls via DELEGATECALL — but the impl will REVERT if the function no longer exists there. The selector itself is NOT validated at the proxy layer; it's forwarded blindly.

```python
# Quick TUP check without storage reads
def is_tup(w3, addr):
    raw = w3.eth.get_code(addr)
    if len(raw) != 2227:  # exact TUP v4.9 size
        return False, f"size={len(raw)}"
    hex_code = raw.hex()
    # Check for admin selectors
    admin_sels = ['1b2ce7f3', '278f7943', '08f28397', '5c60da1b']
    hits = sum(1 for s in admin_sels if s in hex_code)
    # Check for TUP error string
    has_error = '5472616e73706172656e745570677261646561626c6550726f7879' in hex_code
    if hits >= 3 and has_error:
        return True, "TUP (v4.9, 2227 bytes)"
    if hits >= 1 and has_error:
        return True, "likely TUP"
    return False, "not TUP"
```

**⚠️ CRITICAL**: The ProxyAdmin owner and the Implementation owner are OFTEN DIFFERENT addresses. The admin can UPGRADE the proxy; the impl owner can call `setRewards`/`transferOwnership`. You need EITHER to fully compromise the contract.

Check `owner()` on BOTH:

```python
# On the implementation:
r = requests.post(RPC, json={
    'params': [{'to': PROXY, 'data': '0x8da5cb5b'}, 'latest']
})
impl_owner = '0x' + r.json()['result'][-40:]  # EIP-1967 reads through proxy

# On the ProxyAdmin (if it's a contract):
r = requests.post(RPC, json={
    'params': [{'to': PROXY_ADMIN, 'data': '0x8da5cb5b'}, 'latest']
})
admin_owner = '0x' + r.json()['result'][-40:]
```

---

## 3. EIP-7702 DELEGATION ANALYSIS

EIP-7702 lets an EOA set its code to a delegate contract. The EOA becomes a smart wallet.

### 3.1 Detect Delegation

Check if an address has delegation code:

```python
r = requests.post(RPC, json={
    'params': [EOA_ADDRESS, 'latest']
})
code = r.json()['result']

# EIP-7702 delegation code starts with 0xef0100 + 20-byte delegate address
if code[2:8] == 'ef0100':
    delegate_addr = '0x' + code[8:48]
    print(f'EIP-7702 ACTIVE → delegates to {delegate_addr}')
else:
    print(f'Not delegated ({len(code)//2} bytes of custom code)' if len(code) > 2 else 'Plain EOA')
```

### 3.2 Check Delegate Contract Health

The delegate contract must still exist and have runtime code:

```python
r = requests.post(RPC, json={
    'params': [delegate_addr, 'latest']
})
print(f'Delegate code: {"ALIVE" if len(r.json()["result"]) > 2 else "SELFDESTRUCTED"}')
```

### 3.3 Trigger Delegation

To trigger delegate's `receive()`, send any positive value to the EOA address:

```python
tx = {
    'to': EOA_ADDRESS,  # the delegated EOA, NOT the delegate contract
    'value': 1,         # 1 wei — enough to trigger receive()
    'gas': 120000,
}
```

The `msg.sender` in the delegate code = the tx sender. `address(this)` = the delegated EOA address.

### 3.4 Decode Execution Outcome from Events

After triggering, decode transaction receipt logs:

```python
# Common event signatures
sig_bnb_received    = keccak(b'BNBReceived(address,uint256)')[:32].hex()
sig_claim_skipped   = keccak(b'ClaimSkipped(address,string)')[:32].hex()
sig_nothing_to_claim= keccak(b'NothingToClaim(address)')[:32].hex()
sig_claimed         = keccak(b'Claimed(address,uint256,address)')[:32].hex()

for log in receipt['logs']:
    topic0 = log['topics'][0]
    if topic0 == '0x' + sig_bnb_received:
        amount = int(log['data'][2:66], 16)
        print(f'BNB received: {amount} wei')
    elif topic0 == '0x' + sig_claim_skipped:
        # Decode the string reason
        raw = bytes.fromhex(log['data'][2:])
        str_len = int.from_bytes(raw[32:64], 'big')
        reason = raw[64:64+str_len].decode('utf-8')
        print(f'Claim skipped: {reason}')
```

---

## 4. STATE VARIABLE PROBING

### 4.1 Constant/View Function Check

Common Solidity view functions to try:

| Selector | Function | Returns |
|---|---|---|
| `0x8da5cb5b` | `owner()` | Owner address |
| `0xfc0c546a` | `token()` | Token address |
| `0x18160ddd` | `totalSupply()` | Total supply |
| `0x5c975abb` | `paused()` | Bool |
| `0xbe9a6555` | `start()` | Timestamp |
| `0xc3cd31c7` | `totalMonths()` | Vesting duration |
| `0x9b57002f` | `tgeUnlockPercent()` | TGE % |
| `0xd5999a5c` | `MONTH()` | Month in seconds |
| `0x805d835d` | `PERCENT_BASE()` | Percentage base |
| `0xf887ea40` | `router()` | Router address |

### 4.2 Vesting-Specific Functions

| Selector | Function | Meaning |
|---|---|---|
| `0x94e11ca8` | `getUnlocked(address)` | Total unlocked EVER (may include already-claimed) |
| `0xa583024b` | `getClaimable(address)` | Currently claimable RIGHT NOW |
| `0xc884ef83` | `claimed(address)` | How much was already claimed |
| `0xab7573dd` | `totalRewards(address)` | Total allocated to address |
| `0xf6a03ebf` | `setStart(uint256)` | Set vesting start (owner-only) |
| `0x92920522` | `setRewards(address[],uint256[])` | Set reward allocations (owner-only) |
| `0xf92ad219` | `initialize(address,uint256,uint256,uint256,uint256)` | Initializer |

**⚠️ CRITICAL DISTINCTION**: `getUnlocked` ≠ `getClaimable`. `getUnlocked` shows the cumulative unlocked amount (may include TGE + monthly releases). `getClaimable` shows what's available to claim RIGHT NOW. A high `getUnlocked` but zero `getClaimable` means rewards were already claimed. Always check `claimed()` to confirm.

### 4.3 ERC-20 Balance Checks

```python
def balance_of(token, holder):
    data = '0x70a08231' + holder[2:].lower().zfill(64)
    # DO NOT add another 0x prefix!
    r = requests.post(RPC, json={
        'params': [{'to': token, 'data': data}, 'latest']
    })
    return int(r.json()['result'], 16)
```

### 4.4 Initializer Protection Check

```python
# initialize(address,uint256,uint256,uint256,uint256)
init_selector = '0xf92ad219'
# ABI-encode: (address, uint256, uint256, uint256, uint256)
data = init_selector + OWNER[2:].zfill(64) + '0000...'
r = requests.post(RPC, json={
    'params': [{'from': ANY_ADDR, 'to': PROXY, 'data': data}, 'latest']
})
# Revert with "Initializable: contract is already initialized" = safe
# Success (non-revert) = contract can be re-initialized → critical vuln!
```

---

## 5. MULTI-CHAIN FOOTPRINTING

Check if the same address has activity on other chains (indicates same PK across chains):

```python
chains = [
    ('Ethereum', 'https://api.etherscan.io/api'),
    ('Polygon',  'https://api.polygonscan.com/api'),
    ('Arbitrum', 'https://api.arbiscan.io/api'),
    ('Avalanche','https://api.snowtrace.io/api'),
]
for name, url in chains:
    r = requests.get(url, params={
        'module': 'account', 'action': 'txlist',
        'address': ADDR, 'page': 1, 'offset': 1,
    })
    if r.json().get('status') == '1' and r.json()['result']:
        print(f'  {name}: ACTIVE (same PK!)')
```

If the same PK signed transactions on two chains with the same nonce → **ECDSA nonce reuse** → private key recoverable (`k = (z1 - z2) / (r1 - r2)`).

---

## 6. EVENT LOG ANALYSIS

Decode transaction receipt events to understand what happened:

```python
# Get receipt
r = requests.post(RPC, json={
    'params': [TX_HASH]
})
receipt = r.json()['result']

# Each log: {address, topics[], data}
# topic[0] = keccak(event_signature)
# topic[1..n] = indexed parameters
# data = non-indexed parameters, ABI-encoded

# Decode string parameters (non-indexed):
# data layout: offset(32) + length(32) + value(padded)
raw = bytes.fromhex(log['data'][2:])
str_len = int.from_bytes(raw[32:64], 'big')
value = raw[64:64+str_len].decode('utf-8', errors='replace')
```

---

## 7. FORWARDER CONTRACT DETECTION

An address listed as an `owner()` may itself be a **minimal forwarder contract** that delegates to the real owner. This is a common pattern to add upgradeability or swapping without changing the parent contract.

### 7.1 Identify a Forwarder

Check if the "owner" address has code. If it does and the code is small (<300 bytes), it's likely a forwarder:

```python
r = requests.post(RPC, json={
    'params': [SUSPECT_OWNER, 'latest']
})
code = r.json()['result']
code_len = len(code) // 2
print(f'{code_len} bytes' + (' → likely forwarder' if code_len < 300 else ''))
```

A typical minimal forwarder (172 bytes) decompiles to:

```
PUSH1 0x80          ; Solidity header
PUSH1 0x40
MSTORE
PUSH20 0xFF...FF     ; bitmask to extract address from storage
PUSH1 0x00
SLOAD               ; load storage slot 0
AND                 ; mask to 20 bytes
[optional: compare calldata with a "getOwner" selector]
...
CALLDATASIZE         ; standard proxy fallback
PUSH1 0x00
DUP1
CALLDATACOPY
PUSH1 0x00
DUP1
CALLDATASIZE
PUSH1 0x00
DUP5                   ; the real owner address from storage
GAS
DELEGATECALL            ; forward everything to the real owner
...
```

### 7.2 Extract the Real Delegate

Read storage slot 0 of the forwarder — the real owner is stored there:

```python
r = requests.post(RPC, json={
    'params': [FORWARDER_ADDR, '0x0', 'latest']
})
real_owner = '0x' + r.json()['result'][-40:]
print(f'Real delegate: {real_owner}')
```

### 7.3 Verify by Calling the Forwarder

If the forwarder exposes a custom "read owner" selector (e.g., `0xa619486e00000000000000000000000000000000000000000000000000000000` — a 32-byte value matching `CALLDATALOAD(0)`), call it:

```python
r = requests.post(RPC, json={
    'params': [{'to': FORWARDER, 'data': '0xa619486e' + '00'*28}, 'latest']
})
print(f'Forwarder.getOwner() = 0x{r.json()["result"][-40:]}')
```

---

## 8. GNOSIS SAFE IDENTIFICATION & ANALYSIS

When you suspect the owner is a multisig, check for Gnosis Safe.

### 8.1 Detect Gnosis Safe from Bytecode

Extract function selectors (Section 1.2). A Safe v1.4.1+ has these distinctive selectors:

| Selector | Function | Purpose |
|---|---|---|
| `0xa0e67e2b` | `getOwners()` | List all signers |
| `0xe75235b8` | `getThreshold()` | Required sig count |
| `0xaffed0e0` | `nonce()` | Current tx nonce |
| `0x6a761202` | `execTransaction(...)` | Execute proposed tx |
| `0x694e80c3` | `changeThreshold(uint256)` | Change sig threshold |
| `0x0d582f13` | `addOwnerWithThreshold(...)` | Add signer |
| `0xf8dc5dd9` | `removeOwner(...)` | Remove signer |
| `0xe318b52b` | `swapOwner(...)` | Replace signer |
| `0xffa1ad74` | `VERSION()` | Safe version string |
| `0x468721a7` | `execTransactionFromModule(...)` | Module-executed tx |
| `0xb63e800d` | `setup(...)` | Initializer (once only) |

### 8.2 Probe Safe State

```python
def call_safe(selector):
    r = requests.post(RPC, json={
        'params': [{'to': SAFE, 'data': selector}, 'latest']
    })
    return r.json().get('result')

# Threshold & nonce
threshold = int(call_safe('0xe75235b8'), 16)
s_nonce   = int(call_safe('0xaffed0e0'), 16)

# Version string (ABI-encoded)
raw = call_safe('0xffa1ad74')
offset = int(raw[2:66], 16) * 2
length = int(raw[2+offset:66+offset], 16)
version = bytes.fromhex(raw[66+offset:66+offset+length*2]).decode('utf-8')
```

**⚠️ getOwners() may revert for some Safe versions** — the function IS in the bytecode but `eth_call` sometimes hits an `INVALID` opcode internally. Fallbacks:

1. Try calling `isOwner(address)` for known addresses:
   ```python
   sel = keccak(b'isOwner(address)')[:4].hex()
   data = '0x' + sel + suspected_owner[2:].lower().zfill(64)
   r = requests.post(RPC, json={
       'params': [{'to': SAFE, 'data': data}, 'latest']
   })
   print(f'suspected_owner is owner? {bool(int(r.json()["result"], 16))}')
   ```

2. Probe Safe storage for owner list:
   ```python
   # Safe owners are stored in a linked list. Sentinel = address(1).
   # Try common storage patterns:
   for slot in range(5):
       r = requests.post(RPC, json={
           'params': [SAFE, hex(slot), 'latest']
       })
       val = r.json()['result']
       addr = '0x' + val[-40:]
       if addr != '0x' + '0'*40:
           print(f'Storage slot {slot}: {addr}')
   ```

3. Trace the Safe's deployment transaction (via its deployer).

### 8.3 Key Attack Surface

- **Threshold = 1**: Only ONE signature needed → lowest multisig security. If you can compromise any signer, you control the Safe.
- **Nonce = 0**: No transactions ever executed through the Safe. Indicates it was set up but never actually used.
- **`setup()` re-call**: Protected by `initializer` in Safe v1.3.0+. If the initializer is absent or buggy, you can overwrite owners.
- **Owner discovery via block explorer**: The deployer of the Safe is likely also an owner or closely related.

---

## 9. WALLET OWNERSHIP RECOVERY ATTEMPTS

When you need the private key of a contract owner:

### 9.1 Cross-Chain Nonce Reuse (ECDSA k-Recovery)

If the same private key signed transactions on TWO different chains with the SAME transaction nonce, you can recover the key:

```
Sig1 = (r1, s1) from Chain A (hash z1)
Sig2 = (r2, s2) from Chain B (hash z2, with chainId in signing hash)

If k1 == k2 (same ECDSA random nonce, NOT tx nonce):
  → r1 == r2
  → private_key = (s1*z2 - s2*z1) / (r * (s1 - s2))
```

**Reality check**: Modern wallets (MetaMask, Rabby) use RFC 6979 deterministic `k` derived from the private key + message hash. Different chain IDs → different signing hashes → different `k` → DIFFERENT `r` → **NOT vulnerable**. This only works when:
- A wallet used broken/leaked RNG that produced the same `k`
- The wallet reused the same signature (impossible across EIP-155 chains)
- The wallet committed a k-leak via side-channel

**Detection**: Scan chains for same address. If it has activity on ETH + another chain with overlapping nonces, extract raw `(r, s, v)` from both and compare `r` values. If `r1 == r2`, the key is recoverable.

### 9.2 Other Recovery Methods

1. **Nonce reuse scan**: Check if the same address signed on ETH + BSC with same nonce (see 9.1)
2. **Transaction data leak**: Check if any past transaction's input data contains a PK
3. **Vanity address analysis**: If address has a pattern (e.g., starts with `0x0000`), it was generated with a tool that may have weak RNG
4. **Social footprint**: Google the address for blog posts, GitHub repos, forum mentions linking to a name

---

## 10. TOOLS & REFERENCES

| Tool | Purpose |
|---|---|
| `eth_call` with `from` override | Test access control without sending real tx |
| `eth_getStorageAt` | Read any storage slot (EIP-1967, random slots) |
| `eth_getLogs` | Query historical events |
| 4byte.directory | Signature database (function + event selectors) |
| 4byte.eth.link | Multipass lookups |
| BSCScan / Etherscan | Transaction history (rate-limited; prefer RPC) |
| Covalent API | Unified multi-chain tx history |
| Cast (Foundry) | `cast selectors`, `cast storage`, `cast 4byte` |

## 11. PITFALLS

- **Double `0x` prefix**: The most common bug. `'0x70a08231'` already starts with `0x`. NEVER do `'0x' + '0x70a08231'` — this produces `0x0x70a08231` and RPCs reject it.
- **`eth_call` vs real tx**: A view function that reverts via `eth_call` doesn't prove it's broken — it may only revert during simulation but work in a real tx (e.g., requires `msg.sender` balance that only exists at execution time).
- **RPC rate limits**: BSC public RPCs have strict limits. Use private RPCs (Blast, QuickNode) for bulk scanning.
- **BSCScan Cloudflare**: Often blocks automated access. Use RPC methods (`eth_getLogs`, `eth_getBlockByNumber`) instead.
- **Proxy vs Implementation**: Always call view functions on the PROXY address, not the implementation. Storage is in the proxy.
- **Storage slot 0**: OpenZeppelin's `Ownable` stores the owner at slot 0, but other contracts may store something else. Always verify by calling `owner()` as well.
