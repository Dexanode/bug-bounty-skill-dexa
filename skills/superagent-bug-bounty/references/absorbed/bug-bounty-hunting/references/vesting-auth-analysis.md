# Vesting Claim Auth Analysis

> Determine WHO can call `claim()` in a vesting contract — this is the single most important permission to understand. If claim() accepts msg.sender, only the recipient can claim. If it accepts arbitrary addresses, anyone can drain the contract.

## Step 1: Identify the claim() Function

From extracted function selectors, look for:
- `0x4e71d92d` = `claim()` — typically takes no params, uses msg.sender
- `0x3791c1b3` = `getClaimable(address)` — view function, shows claimable for address
- `0x94e11ca8` = `getUnlocked(address)` — shows total unlocked (may include already-claimed)

## Step 2: Test the Auth Mechanism

Call `claim()` from a random address and decode the revert:

```python
# Call claim() from a known-non-recipient address
RANDOM = '0x000000000000000000000000000000000000dEaD'
try:
    r = w3.eth.call({
        'from': RANDOM,
        'to': VESTING_PROXY,
        'data': '0x4e71d92d'  # claim()
    })
    # If it succeeds → claim() has NO access control! Critical bug!
    print(f'CLAIM SUCCESS — anyone can claim!')
except Exception as e:
    err = str(e)
    # Decode the revert string
    if '08c379a0' in err:  # Error(string) selector
        idx = err.index('08c379a0') + 8
        raw = bytes.fromhex(err[idx:])
        str_len = int.from_bytes(raw[32:64], 'big')
        reason = raw[64:64+str_len].decode('utf-8', errors='replace')
        print(f'Revert: "{reason}"')
    elif '4e487b71' in err:  # Panic(uint256)
        print(f'Panic: arithmetic error or assertion failure')
    else:
        print(f'Revert (custom error or empty): {err[:80]}')
```

### Common Revert Messages & Their Meaning

| Revert String | Meaning | Exploit Potential |
|---|---|---|
| `"Nothing to claim"` | Function checks msg.sender's allocation — standard msg.sender auth. Need PK of recipient. | 🟢 Low |
| `"not owner"` / `"Ownable: caller is not the owner"` | Only contract owner can claim (unusual). | 🔴 Need Owner PK |
| `"already claimed"` | One-time claim per address. | 🟡 Check if re-claimable under different conditions |
| Custom error (no string) | Could be `onlyAdmin`, `onlyDelegate`, or custom auth. | 🟢 Need bytecode analysis |
| **No revert (success)** | **CRITICAL BUG** — anyone can drain. | 🟢 Exploit immediately |

## Step 3: Confirm msg.sender-Based Auth

To verify claim() uses msg.sender:

1. Call `getClaimable()` for a known recipient → get non-zero value
2. Call `claim()` with `from` override set to that recipient → should succeed (in simulation)
3. Call `claim()` with `from` override set to a random address → should revert with "Nothing to claim"

```python
RECIPIENT = '0x...'  # Address known to have allocation
RANDOM = '0x0000...000dEaD'

# Test from recipient
try:
    w3.eth.call({'from': RECIPIENT, 'to': PROXY, 'data': '0x4e71d92d'})
    print('Recipient can claim ✅')
except:
    print('Recipient cannot claim ❌ (may need state or gas)')

# Test from random
try:
    w3.eth.call({'from': RANDOM, 'to': PROXY, 'data': '0x4e71d92d'})
    print('Random can claim ⚠️')
except:
    print('Random cannot claim ✅ (expected)')
```

## Step 4: Architectural Implications

### If claim() uses msg.sender:
- Only the recipient address itself (or its authorized delegate via EIP-7702) can claim
- **Need the recipient's private key** to claim their allocation
- Exception: EIP-7702 delegation allows code execution under the recipient's address without the PK
- **Mass scan is useless** without PKs or delegation

### If claim() has alternative auth:
- Could use `onlyOwner` modifier → need Owner PK
- Could check `msg.sender == delegate` → EIP-7702 specific
- Could check arbitrary caller without ownership check → CRITICAL BUG

### Escape Hatches
- **EIP-7702 delegation**: if the recipient has active delegation (code prefix `0xef0100`), you can execute claim() through the delegate contract WITHOUT the recipient's PK
- **delegatecall-based claim**: some vesting contracts allow claiming through a delegate contract that forwards to the vesting — check if the delegate's `msg.sender` is accepted
- **Re-init attack**: if `initialize()` has a bug or wasn't locked, you can re-init as owner → call setRewards → allocate to your address → claim (very rare in proxy + initializer pattern)
