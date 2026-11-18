# On-Chain Recon Techniques — DeFi Vulnerability Research

> When source code is private, block explorers are Cloudflare-blocked, or you need to verify deployed code matches audit reports. Produced from a SuperFortune/GUA investigation session (Jul 2026).

## 1. Finding Contract Addresses Without GitHub

**Starting point:** the project's app URL (e.g., `app.superfortune.xyz`).

| Source | What to search | Example |
|---|---|---|
| CoinMarketCap | `<projectName>` → scroll to Contracts section | Shows token contract per chain |
| CoinGecko | Same as CMC | May show different circulating supply |
| CertiK Skynet | `skynet.certik.com/projects/<projectName>` | Shows token addr, owner privileges, concentration |
| DEX Screener | `<tokenName>` | Shows LP pools → token address |
| Web search | `"<project>" contract address BSC` | Community posts often share addresses |
| Block explorer search | Search the project name on BSCScan/Etherscan | Find verified contracts by name |

## 2. Bypassing Cloudflare on Block Explorers

### Method A: Blockscan IDE (best for verified source)
```
https://vscode.blockscan.com/{chainId}/{contractAddress}
```
- chainId: 1=Ethereum, 56=BSC, 137=Polygon, 10=Optimism, etc.
- Opens a VS Code-like interface showing the full source tree
- No API key needed, no Cloudflare challenge
- Note: Client-side rendered — first load shows `AccessControlUpgradeable.sol` as default. Navigate the file tree to find the actual project contracts.

### Method B: BSCScan/Etherscan API V2
```
https://api.etherscan.io/v2/api?chainid=56&module=contract&action=getsourcecode&address=<addr>&apikey=<key>
```
- Requires a **single Etherscan API key** (works across all 60+ supported chains)
- Legacy V1 API (`api.bscscan.com/api?module=contract...`) was **deprecated Aug 15, 2025** — returns `NOTOK` with a migration message
- Free tier: 5 calls/sec, 100K calls/day

## 3. EIP-1967 Proxy Detection via RPC

Use any RPC endpoint (public nodes work fine — no auth needed):

```python
import requests

slot = '0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc'

# UUPS / Transparent Proxy — implementation address
rpc = 'https://bsc-dataseed1.binance.org/'
payload = {
    'jsonrpc': '2.0',
    'method': 'eth_getStorageAt',
    'params': [contract_address, slot, 'latest'],
    'id': 1
}
resp = requests.post(rpc, json=payload, timeout=10).json()
impl = '0x' + resp['result'][-40:] if resp.get('result') else None

# Beacon proxy slot
beacon_slot = '0xa3f0ad74e5423aebfd80d3ef4346578335a9a72aeaee59ff6cb3582b35133d50'
```

**Interpreting results:**
- Non-zero `impl` → it's a proxy. Check that implementation's code too.
- Zero impl + code > 2000 bytes → not a proxy, this IS the contract
- Zero impl + code < 200 bytes → might be minimal proxy (EIP-1167) or selfdestructed

**Code size check:**
```python
code_payload = {
    'jsonrpc': '2.0', 'method': 'eth_getCode',
    'params': [address, 'latest'], 'id': 1
}
code = requests.post(rpc, json=code_payload, timeout=10).json().get('result', '0x')
is_contract = len(code) > 2 and code != '0x'
size_bytes = len(code) // 2
```

## 4. Function Selector Extraction from Bytecode

When source is unavailable and ABI isn't published, extract function selectors from the runtime bytecode:

```python
import re

code = "0x6080..."  # from eth_getCode
selectors = set()

# PUSH4 + EQ pattern (most common in Solidity dispatch)
for m in re.finditer(r'63([0-9a-f]{8})', code[2:]):
    selectors.add(m.group(1))
for m in re.finditer(r'14([0-9a-f]{8})', code[2:]):
    selectors.add(m.group(1))

# Look up known selectors
known_funcs = {
    'c884ef83': 'claim()',
    '9b57002f': 'pendingReward(address)',
    'd5999a5c': 'setVault(address)',
    'f2fde38b': 'transferOwnership(address)',
    '8da5cb5b': 'owner()',
    '715018a6': 'renounceOwnership()',
    '4f1ef286': 'upgradeToAndCall(address,bytes)',
    '42966c68': 'burn(uint256)',  # not upgradeToAndCall — common misidentification
    '3ccfd60b': 'withdraw()',
    '40c10f19': 'mint(address,uint256)',
    'a9059cbb': 'transfer(address,uint256)',
    '23b872dd': 'transferFrom(address,address,uint256)',
    '70a08231': 'balanceOf(address)',
    '277d5b3f': 'whitelist(address,bool)',
    'c2bc2efc': 'whitelisted(address)',
    '41f63d74': 'unpause()',
    '9b57002f': 'pause()',
}
```

**Limitations:**
- Regex only catches PUSH4+EQ in control flow dispatch; `delegatecall`-based proxies don't reveal implementation selectors
- Solidity >=0.8.24+ uses custom ImmutableLinearAging or jump-table dispatch that may not match PUSH4 patterns
- Cross-reference with the Beosin/CertiK audit report — they often list function signatures

## 5. Audit Report Analysis — Finding Undocumented Issues

**Where to find audits:**
- Search: `<projectName> audit Beosin`, `<projectName> audit CertiK`, `<projectName> security audit`
- CertiK Skynet shows whether any audit exists, but NOT the findings
- Beosin audit reports are published as PDFs on `beosin.com/audits/`

**What to extract from an audit report:**
1. **Unfixed (Acknowledged) issues** — these are HIGH priority. The project acknowledged them but didn't patch.
2. **Fixed issues** — check if the fix was actually applied to the DEPLOYED contract (not just the private audit branch)
3. **Audit scope** — what was IN scope vs OUT of scope. Omitted contracts are untested.
4. **Audit duration** — 2 days for a $100M project is a red flag (Beosin audit on SuperFortune-EVM was 2 days)
5. **Commit hash** — if the audit was on a branch like `feat/audit`, the deployed code may differ from audited code

**Cross-reference checklist:**
- [ ] Does Deployed contract have the same functions as the audited version?
- [ ] Was the fix commit actually deployed? (Check the commit date vs deploy date)
- [ ] Are there additional contracts deployed that weren't in scope?
- [ ] Does CertiK centralization scan flag owner privileges that contradict audit claims?

## 6. Known Incident Research

**Where to find security incidents:**
1. **Project's X/Twitter** — search `site:x.com <projectName> security`, `site:x.com <projectName> incident`, `site:x.com <projectName> exploit`
2. **Web3 security feeds** — The Block, Rekt News, DeFiLlama hacks dashboard
3. **Blockchain explorer** — trace large token transfers from the contract to unknown addresses
4. **Due diligence reports** — GitHub repos like `Stengarl/DeFi_Bullshit_Detector` may predict upcoming unlocks and risks

**What to note for vulnerability disclosure:**
- How was the hack executed? (Smart contract bug vs operational/process error)
- Was it patched? If process error (e.g., multisig poisoning), the **contracts are unchanged** and still vulnerable to admin key compromise
- Did the project add timelocks/multisig AFTER the hack? If not, same vector remains exploitable

## 8. EIP-7702 Delegation Detection & Exploitation

EIP-7702 lets EOAs delegate execution to a contract via a Type-4 (SET_CODE) transaction. Once active, all calls to the EOA run the delegate contract's bytecode. If the original private key is lost/drained but the delegation remains active, the wallet is still exploitable.

### Detection Flow

```python
# 1. Check code at the EOA address
r = requests.post(RPC, json={
    "method": "eth_getCode",
    "params": [worker_addr, "latest"],
    "id": 1
})
code = r.json()["result"]  # 0x-prefixed hex

# 2. EIP-7702 delegation prefix = 0xef0100 + 20-byte address
if code[2:8] == "ef0100":
    delegate_addr = "0x" + code[8:48]
    print(f"EIP-7702 ACTIVE → delegate: {delegate_addr}")
elif code == "0x":
    print("EOA with no delegation")
else:
    print(f"Custom code: {len(code)} chars")
```

### Nonce Verification

The delegation persists until the EOA sends a transaction. Check the nonce hasn't been incremented since delegation was set:

```python
nonce = int(requests.post(RPC, json={
    "method": "eth_getTransactionCount",
    "params": [worker_addr, "latest"]
}).json()["result"], 16)
# If nonce == 0 after delegation or matches last known delegation nonce → active
```

### Triggering the Delegation

If the delegate contract has a `receive()` external payable function that auto-claims and forwards tokens:

1. Any EOA can send 1 wei to the worker address via `eth_sendRawTransaction`
2. The worker's code executes the delegate contract's logic
3. The TX SENDER pays gas — no need for the worker wallet to have ETH/BNB
4. The delegate contract's `receive()` triggers `claimAndForward()` → tokens go to the contract's hardcoded recipient

**Data requirement:** data field in `eth_call`/transaction payload must have EXACTLY ONE `0x` prefix. Double prefix (`0x0x...`) crashes RPC nodes with "invalid argument 0: json: cannot unmarshal".

### EIP-7702 Authorization Script Pattern

Projects using EIP-7702 delegation typically have a `deploy.py` with two steps:

```python
# Step 1: Deploy the delegate contract (DEPLOYER pays gas)
deploy_tx = {"chainId": 56, "data": BYTECODE, ...}
deployer.sign_transaction(deploy_tx)

# Step 2: WORKER signs authorization OFF-CHAIN (free, no gas)
auth = {
    "chainId": 56,
    "address": delegate_address,
    "nonce": worker_nonce,
    "yParity": sig.v,
    "r": sig.r,
    "s": sig.s,
}

# Step 3: DEPLOYER sends Type-4 tx embedding worker's signature
# Type-4 tx format: [chain_id, nonce, max_priority_fee, max_fee, gas_limit, to, value, data, access_list, authorization_list]
```

Once deployed, sending BNB (even 0 ETH) to the worker address triggers the delegation if `receive()` exists.

## 9. The Graph Subgraph Querying from SPA Recon

SPA frontends often embed The Graph subgraph URLs and Bearer tokens in their JS bundles. These provide on-chain entity data without direct RPC calls and may expose data not visible via standard contract queries.

### Finding the Subgraph

Extract from the JS bundle:
- Grep pattern: `subgraphs?id=` or `gateway.thegraph.com` or `thegraph.com`
- The subgraph ID is part of the URL: `https://gateway.thegraph.com/api/subgraphs/id/<ID>`
- Look for `Authorization: Bearer <token>` near the subgraph URL

### Basic Query

```python
import requests

SUBGRAPH = "https://gateway.thegraph.com/api/subgraphs/id/<ID>"
BEARER = "your_bearer_token_here"

query = {"query": """
{
    entityName(first: 1000) {
        id
        field1
        field2
        field3
    }
}
"""}

r = requests.post(SUBGRAPH, json=query, headers={
    "Authorization": f"Bearer {BEARER}",
    "Content-Type": "application/json"
})
data = r.json()["data"]["entityName"]
```

### Pagination

Subgraphs return max 1000 records per query. Use `skip` for pagination:

```python
all_records = []
skip = 0
while True:
    query = {"query": f"{{ entityName(first: 1000, skip: {skip}) {{ id field1 field2 }} }}"}
    r = requests.post(SUBGRAPH, json=query, headers=headers)
    records = r.json().get("data", {}).get("entityName", [])
    if not records:
        break
    all_records.extend(records)
    skip += 1000
    if len(records) < 1000:
        break
```

### Entity Discovery via Introspection

If you don't know the entity names, use GraphQL introspection:

```graphql
# List all types
{ __schema { types { name kind } } }

# Get fields for a specific entity
{ __type(name: "Sweep") { fields { name type { name kind } } } }
```

### Cross-Referencing with On-Chain Data

Subgraph addresses are full 42-char hex strings (unlike API responses that may truncate to `0xabc...def`). Use full subgraph addresses to:
- Match on-chain activity with app-level accounts
- Cross-reference with leaderboard (match by prefix/suffix of truncated addresses)
- Build a complete user activity dataset without hitting RPC rate limits

### Block/State Info

Subgraph queries include the indexed block number. Check this matches the latest RPC block to confirm data freshness. If the subgraph is lagging, RPC queries give more recent state.

```
1. Start: app.superfortune.xyz
2. Web search → found GUA token at 0xA5C8e151... on BSC
3. CertiK Skynet → 35/100 score, centralization: mint/pause/blacklist/self-destruct active
4. BSCScan blocked by Cloudflare → used Blockscan IDE (vscode.blockscan.com/56/0x6c1000c3...)
5. RPC proxy check → Shop is NOT a proxy (zero EIP-1967 slot, 8470 bytes code)
6. RPC proxy check → Vesting IS a proxy (impl at 0x8fb0e464...)
7. Beosin audit found → 1 High (fixed), 1 Low (ACKNOWLEDGED — still unpatched)
8. Known incident found → May 27, 2026 hack: ~$17M via multisig address poisoning
9. Cross-reference → contracts unchanged post-hack, no timelock on admin functions
10. Key finding: admin key compromise = instant total loss (upgradeToAndCall, setVault, setHandler)
```

## Reference: Common Chain IDs for Blockscan IDE

| Chain | chainId | Base URL |
|---|---|---|
| Ethereum Mainnet | 1 | `vscode.blockscan.com/1/<addr>` |
| BNB Smart Chain | 56 | `vscode.blockscan.com/56/<addr>` |
| Polygon | 137 | `vscode.blockscan.com/137/<addr>` |
| Arbitrum | 42161 | `vscode.blockscan.com/42161/<addr>` |
| Optimism | 10 | `vscode.blockscan.com/10/<addr>` |
| Avalanche C-Chain | 43114 | `vscode.blockscan.com/43114/<addr>` |
| Base | 8453 | `vscode.blockscan.com/8453/<addr>` |
| Solana | N/A (not EVM) | Use `solscan.io` or `solana.fm` |
