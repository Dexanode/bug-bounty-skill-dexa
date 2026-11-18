# Frontend JS Recon — Extracting Contracts, ABIs & API Flows

> Technique: reverse-engineer minified production JS to extract smart contract addresses,
> function ABIs, API endpoints, and authentication flows — without source maps.

## When to Use
- Target is a web3 dapp/game with no public contract source on explorer
- Need to find the exact contract address + ABI for testing
- Need to understand the off-chain signature/claim flow
- API endpoints not documented

---

## 1. Get the Main JS Bundle

Find the entry JS in the page HTML:
```bash
# From browser console
document.querySelectorAll('script').forEach(s => console.log(s.src || '[inline]'))
```

Or curl from terminal:
```bash
curl -sL "https://app.target.com/" | grep -oP 'src="[^"]*\.js"' | sort -u
```

---

## 2. Extract Contract Addresses

Grep for 0x-prefixed 40-byte hex addresses:
```bash
curl -sL "https://app.target.com/assets/index-xxxx.js" | \
  grep -oP '0x[a-fA-F0-9]{40}' | sort -u
```

**Filter out noise** (common addresses to ignore):
```
0x000...000, 0xEee...EeeE (ETH), 0xdAC17... (USDT), 0xA0b86... (USDC),
0x000...001/2, 0xFfF...Fff, 0xEeeee... (native ETH marker)
```

**Identity meaningful contracts** by looking at context around them:
```bash
curl -sL app.js | grep -oP '.{60}0x[a-fA-F0-9]{40}.{60}' | \
  grep -iP '(contract|address|campaign|airdrop|reward|token|nft|pool|vault|staking)'
```

---

## 3. Extract ABI Definitions

ABIs in minified JS are usually arrays of function/event descriptors:
```bash
# Find ABI-like structures
curl -sL app.js | grep -oP '\w+Abi=\[.*?\]' | head -5

# Or search for function selectors (4-byte hashes)
curl -sL app.js | grep -oP '0x[a-f0-9]{8}' | sort -u
```

**Pattern:** `ContractNameAbi=[{inputs:[...],name:"functionName"...}]`

When found, extract with context to identify function signatures:
```bash
curl -sL app.js | grep -oP 'ClaimAbi|CampaignAbi|AirdropAbi.{0,3000}' | head -c 3000
```

---

## 4. Extract API Endpoints

Look for URL-building patterns (template literals or string concat):
```bash
# Find API base URL config
curl -sL app.js | grep -oP 'API_BASE_URL["\': ]+[^,\}]+' 
curl -sL app.js | grep -oP 'BASE_URL[=:][^,;\}]+'

# Extract ENDPOINTS object (key: template literal pairs)
curl -sL app.js | grep -oP 'ENDPOINTS=\{[^}]+}'
curl -sL app.js | grep -oP 'getClaimSignature|claimReward|airdrop|claim.*endpoint.{0,200}'
```

**Common config object names:** `config`, `ENDPOINTS`, `API`, `APP_CONFIG`, `commonConfig`, `prodConfig`

---

## 5. Extract Auth Flow

Search for authentication patterns:
```bash
# SIWE / EIP-4361 pattern
curl -sL app.js | grep -oP '(auth|sign|login|message).{0,300}' | grep -iP '(sign|wallet|message|auth)'
```

**Look for:**
- `authMessage` / `auth-message` — endpoint to get challenge
- `signMessage` — wallet.signMessage() call
- `login` / `sign-in` — endpoint that verifies signed message
- `credentials: "include"` — cookie-based session
- `account_type` — may distinguish wallet types (eoa, safe, etc.)

---

## 6. Reconstruct Contract Interaction

Find where contracts are called (ethers/wagmi pattern):
```bash
# Find contract reads/writes
curl -sL app.js | grep -oP 'functionName:"(claim|deposit|withdraw|stake|mint)".{0,500}'
curl -sL app.js | grep -oP 'address:(config|CONTRACT|const)[^,]+'
```

**Reconstruct call arguments** from the writeContract/simulateContract call sites:
```javascript
// Pattern found in minified code:
functionName:"claim", args:[campaignId, roundId, tokenAddresses, 
                          tokenAmounts, deadline, v, r, s]
```

---

## 7. Common Web3 Frontend Patterns

| Pattern | What It Tells You |
|---------|-------------------|
| `credentials: "include"` | Requires session cookie (wallet auth SIWE) |
| `{v, r, s}` in API response | EIP-712 typed signature (back-end signed) |
| `generateCampaignClaimRewardsSignature` | Backend signs the claim authorization off-chain |
| `simulateContract` before `writeContract` | Standard wagmi two-phase tx pattern |
| `TGE_START_TIME` / `FIRST_AIRDROP_TIME` | Airdrop has a start timestamp |
| `chainId: 56` or `bsc` in config | BSC network target |

---

## Complete Example (SuperFortune)

```bash
# Step 1: Get JS
curl -sL "https://app.superfortune.xyz/" | grep -oP 'src="[^"]*\.js"'

# Step 2: Extract contracts
curl -sL "https://app.superfortune.xyz/assets/index-xxxxx.js" | \
  grep -oP '0x[a-fA-F0-9]{40}' | sort -u

# Step 3: Find campaign contract address
curl -sL app.js | \
  grep -oP 'CAMPAIGN_CONTRACT_ADDRESS[^,]+'

# Step 4: Find ABI
curl -sL app.js | \
  grep -oP 'CampaignAbi.{0,5000}' | head -c 5000

# Step 5: Find claim endpoint  
curl -sL app.js | \
  grep -oP 'generateCampaignClaimRewardsSignature[^,]+'
```
