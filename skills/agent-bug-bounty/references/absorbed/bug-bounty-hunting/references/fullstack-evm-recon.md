# Full-Stack EVM dApp Reconnaissance

Combines on-chain contract analysis with off-chain API recon for comprehensive attack surface mapping. Used when source code is unverified, private, or the app uses multiple interacting contracts.

## Phase 0: Surface Discovery

### Find the App
- If only a contract address is known, find the frontend via: block explorer label, social media (Twitter/Discord), CoinGecko/CMC links, CertiK Skynet, DeBank protocol association.
- If only the URL is known, extract contract addresses from: browser DevTools (React devtools inspect state → contract objects), JS bundle minified code, network tab (RPC calls), or block explorer.

### Extract JS Bundle
- From Chrome DevTools: Network tab → JS → sort by size (largest is usually the app bundle). Save via Response tab → "Copy all".
- From build artifacts: `/_next/static/chunks/pages/`, `/static/js/main.*.js`, `/assets/index-*.js`
- Cek page source (`view-source:`) — often references the bundle URL directly.
- Non-prod bundles (`.uat.`, `.staging.` subdomains) are often unminified and easier to grep.

### JS Bundle Analysis
```
rg 'ENDPOINTS\s*=' /tmp/bundle.js      # Find all API endpoints in one shot
rg '0x[a-fA-F0-9]{40}' /tmp/bundle.js  # Find contract addresses
rg 'chainId|bsc|BSC' /tmp/bundle.js    # Find chain configuration
rg 'subgraph|thegraph' /tmp/bundle.js  # Find The Graph subgraph URLs
rg 'Bearer|apiKey' /tmp/bundle.js      # Find hardcoded API keys
```

For 10MB+ minified bundles, use specific patterns — full grep will timeout.

### Auth Flow Recon
- EVM dApps typically use EIP-4361 (Sign-In with Ethereum) or custom EIP-712 typed signatures.
- Endpoint pattern: `/auth/auth-message` (or `/auth/nonce`) → `/auth/sign-in` (or `/auth/login`).
- Parameters: `{address, account_type: "EVM", signature, message}`
- Response: Set-Cookie (session). Carry this for all subsequent requests.
- **Key check**: Does the auth cookie expire? Is there session renewal logic?

## Phase 1: Contract Architecture Mapping

### Identify All Contracts
- Collect addresses from: JS bundle, web_search, block explorer, The Graph subgraph.
- Map relationships: Which contracts call which? (Events, approvals, DELEGATECALL addresses)

### Proxy Detection (for each address)
```python
# EIP-1967 TransparentUpgradeable Proxy / UUPS
IMPLEMENTATION_SLOT = '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'
ADMIN_SLOT = '0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103'

code = w3.eth.get_code(address)
impl_raw = w3.eth.get_storage_at(address, IMPLEMENTATION_SLOT)
impl_addr = '0x' + impl_raw[-20:].hex()
admin_raw = w3.eth.get_storage_at(address, ADMIN_SLOT)

print(f'Code size: {len(code)} bytes')
print(f'Implementation: {impl_addr}')
print(f'Admin: {admin_raw[-20:].hex()}')
```

- Code size <250 bytes = minimal proxy (all logic in impl)
- Code size ~2200-2300 bytes = TUP proxy standard code
- Code size >5000 bytes = implementation or standalone contract

### Implementation Function Analysis
For each implementation, extract function selectors via PUSH4 scanning:
```python
code = w3.eth.get_code(impl_address)
hex_code = code.hex()

for i in range(len(code) - 4):
    if code[i] == 0x63:  # PUSH4 opcode
        sel = code[i+1:i+5].hex()
        # Check against known selectors
        known = {
            '8da5cb5b': 'owner()',
            '16afcd45': 'buy(address,uint256,uint256,address,uint256,uint8,bytes32,bytes32)',
            'a67fcb57': 'claimGift(bytes32,bytes32,uint256,uint8,bytes32,bytes32)',
            '6419e1c1': 'burn(bytes32,address,uint256,uint256,uint256,uint8,bytes32,bytes32)',
            'c4cc81ec': 'claim(bytes32,uint256,address,uint256,uint8,bytes32,bytes32)',
            '23b872dd': 'transferFrom(address,address,uint256)',
            'a9059cbb': 'transfer(address,uint256)',
            '3740bf52': 'executedOrders(bytes32)',
            '89ff4c9d': 'executedClaims(bytes32)',
            'fbfa77cf': 'vault()',
            'f698da25': 'domainSeparator()',
            '5c975abb': 'paused()',
            '8456cb59': 'pause()',
            '3f4ba83a': 'unpause()',
            '715018a6': 'renounceOwnership()',
            'f2fde38b': 'transferOwnership(address)',
        }
```

Key patterns to look for:
- **`transfer()` + `executedClaims()`** = claim/reward distribution contract
- **`burn()` + `executedOrders()`** = buy/burn/redemption contract
- **`claimGift()`** = NFT gift claim contract
- **`vault()`** = treasury/external vault reference

### Cross-Contract Relationship Mapping
- Does the same admin address control multiple proxies?
- Does proxy A have a `vault()` address that appears elsewhere?
- Are implementations the SAME size for different proxies? (Standardized proxy pattern)
- Which functions exist in THEORY (from ABI/JS) but not in ACTUAL bytecode?

## Phase 2: Off-Chain API Recon

### EVM Auth
```python
import urllib.request, json
from eth_account import Account
from eth_account.messages import encode_defunct

# Step 1: Get auth message
msg = json.loads(o.open(urllib.request.Request(f'{BASE}/auth/auth-message',
    data=json.dumps({'address': user_addr, 'account_type': 'EVM'}).encode(),
    headers={'Content-Type':'application/json'}), timeout=10).read())['data']

# Step 2: Sign and authenticate
sig = '0x' + Account.from_key(pk).sign_message(encode_defunct(text=msg)).signature.hex()
o.open(urllib.request.Request(f'{BASE}/auth/sign-in',
    data=json.dumps({'address': user_addr, 'signature': sig, 'message': msg, 'account_type': 'EVM'}).encode(),
    headers={'Content-Type':'application/json'}), timeout=10)
# o now has auth cookies
```

### Endpoint Testing Strategy
1. **Catalog all endpoints** from JS bundle `ENDPOINTS` constant
2. **Classify by HTTP method**: GET (read) vs POST (write/mutate)
3. **Test IDOR candidates** — endpoints with user-controllable IDs:
   - `/campaign/user-chance?campaign_id=X` — change X to access other campaigns
   - `/user/user-info` — check if `?user_id=X` param changes response
   - `/campaign/period-winners?campaign_id=X&round=Y` — private winner data
4. **Test signature-generating endpoints** — these return EIP-712 signatures that can be used on-chain:
   - `/campaign/generate-claim-rewards-signature` — POST with campaign_id + round
   - `/payments/crypto/get_signature` — POST with order details
   - `/nft-gift/generate-claim-gift-signature` — GET with order_id
5. **Error code analysis**:
   - `code: 0` = success
   - `code: 1000/1009` = auth/param error (not exploitable directly)
   - `code: -1` = server error
   - `HTTP 400` = endpoint exists but wrong params
   - `HTTP 404` = endpoint doesn't exist

### Signature Endpoint Key Insight
- Some signature endpoints return VALID EIP-712 signatures WITHOUT checking if the user actually paid/owns the item
- Test: request signatures for items you haven't purchased
- If signature is returned, the exploit path is: forge claim parameters → get signature → execute on-chain
- Counter-check: does the on-chain contract verify the signature against a signer address? If signer is the backend, you can't forge your own.

## Phase 3: API IDOR Testing

### Campaign Endpoint IDOR
Campaign endpoints often return different data based on `campaign_id`:
```python
endpoints_to_test = [
    ('GET', '/campaign/user-chance', {'campaign_id': X}),
    ('GET', '/campaign/tasks', {'campaign_id': X}),
    ('GET', '/campaign/task-activities', {'campaign_id': X, 'round': Y}),
    ('GET', '/campaign/campaign-summary', {'campaign_id': X}),
    ('POST', '/campaign/generate-claim-rewards-signature', {'campaign_id': X, 'round': Y}),
]
```

Compare responses for YOUR user_id vs other numeric/sequential IDs.

### User-ID Endpoint IDOR
- If user IDs are sequential integers, loop through them
- If user IDs are EVM addresses (0x...), test different known addresses
- Check for: balance info, reward status, personal data, referral/invite codes

### Gift/Claim Endpoint IDOR
- `/nft-gift/create-claim-gift-tx-order` — test with different gift_ids
- `/nft-gift/un-opened-data` — test with different user_ids
- `/nft-gift/sending-list` / `receiving-list` — test with params

## Phase 4: Documentation Workflow

Document as you go to avoid context loss when switching between on-chain and off-chain.

### Memory-Saving Structure
```
# Target Documentation

## Overview
- Platform URL
- Auth mechanism
- Chain & RPC

## Contract Architecture
| Contract | Address | Type | Impl | Functions |
|----------|---------|------|------|-----------|

## API Surface
| Endpoint | Method | Auth | Returns | IDOR? |
|----------|--------|------|---------|-------|

## Attack Surface
| Target | Feasibility | Condition | Next Step |
|--------|-------------|-----------|-----------|

## Key Discoveries
- Token ≠ what frontend calls it
- Contract relationship not obvious from source
- Dead functions in ABI not in bytecode
```

## Patterns & Pitfalls

### Common Patterns
- **Buy function removed on upgrade** — contract upgraded to remove buy(), but signature API still live. Dead end unless old impl is still usable.
- **API endpoint 404 means deprecated path** — check JS bundle for old vs new path names. The constant may have changed.
- **Campaign completed = backend still returns data** — no-active-campaigns doesn't mean no-exploitable-data.
- **All contracts are TUP proxies** — check if admin wallet is same across proxies. Single admin = single point of failure.

### Pitfalls
- ❌ Assuming ABI in JS matches current contract (implementation may be upgraded)
- ❌ Assuming function selector = function exists in current impl (proxy may forward, impl may be stale)
- ❌ Assuming 404 means endpoint removed (path may have changed slightly)
- ❌ Assuming all contracts at known addresses (some may be separate or on different chains)
- ❌ Getting lost in technical detail — step back regularly: "what can I ACTUALLY exploit?"
- ❌ Going deep on one path without documenting others — always snapshot current state before switching focus

## Case Study: SuperFortune BSC (GUA Token)

### Architecture
- 3 TransparentUpgradeableProxies: Buy, NFT, Campaign — all different implementations
- All controlled by DIFFERENT admin wallets (no single point of compromise)
- Fortune Token = GUA ($0.05 value)

### Key Discoveries
- Buy() function REMOVED from current implementation despite being in ABI/JS
- claimGift() selector ✅ found in NFT implementation (13824 bytes)
- Campaign contract has transfer() function — can drain tokens if any held
- All campaigns completed (status=3) — no active campaign data to exploit

### Dead Ends
- Buy signature API returns valid EIP-712 sigs but on-chain contract rejects the call
- NFT gift endpoints 404 or return code 1000 (need proper params/data)
- IDOR on campaign/user-chance returns 0 for all campaign IDs (user not eligible)

### Lessons
- Implementation != what frontend/ABI shows — ALWAYS verify on-chain bytecode
- Multi-contract architecture means coverage is split — verify each independently
- API signature ≠ exploitable — must cross-check with contract state
