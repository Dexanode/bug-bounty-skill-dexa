# JS Bundle Reconnaissance — Staging & Production

Step-by-step workflow for extracting API endpoints, auth tokens, contract addresses, and infrastructure secrets from client-side JavaScript bundles. Tested on SuperFortune staging (`staging.app.superfortune.xyz`, 9.8MB bundle).

## Workflow

### 1. Fetch & Size the Bundle

```bash
# Get the SPA page HTML, find all <script src=...>
curl -s 'https://target.com' | grep -oP 'src="([^"]*\.js[^"]*)"'

# Download the main JS bundle
curl -s 'https://target.com/assets/main-xxxxx.js' -o /tmp/bundle.js
ls -la /tmp/bundle.js
```

**Heuristic:** The biggest JS file (by `wc -c`) is usually the main bundle containing API configs, auth tokens, and business logic.

### 2. Check for Source Maps

```bash
# Check HTML for #sourceMappingURL
grep -o 'sourceMappingURL=[^"]*' /tmp/bundle.js

# Try appending .map to the bundle URL
curl -s 'https://target.com/assets/main-xxxxx.js.map' -o /tmp/bundle.js.map
```

Source maps = full source code leak (rare in production, occasionally found in staging).

### 3. Mining the Bundle — What to Extract

Use `python3` to search the minified JS programmatically:

#### a) API Endpoints & Base URLs

```python
# Find hardcoded API URLs
re.findall(r'https?://[^"\'\\s,)]{15,100}(?:api|backend|graph)[^"\'\\s,)]{0,60}', js)

# Find template-based BASE_URL (minified: `$}` interpolation)
re.findall(r'BASE_URL\s*=\s*["\']([^"\']+)["\']', js)

# Find the ENDPOINTS object — requires bracket-depth parsing for minified JS
# Minified ENDPOINTS={authMsg:`${BASE_URL}/auth/...`...} can be 3M+ chars
# Use character-by-character parsing with depth tracking
```

#### b) Auth Tokens & API Keys

```python
# Bearer tokens in plaintext
re.findall(r'Bearer\s+([\\w\\d]{20,60})', js)

# API key pattern
re.findall(r'["\'][A-Za-z0-9_-]{32,64}["\']', js)

# GraphQL headers block (often contains hardcoded tokens)
# Search for: GRAPH_HEADERS, Authorization, "Bearer"
```

#### c) Contract Addresses

```python
# Find all EVM addresses
re.findall(r'0x[A-Fa-f0-9]{40}', js)

# Filter out known contracts (zero addr, common tokens) to find project-specific ones
```

#### d) RPC Endpoints

```python
re.findall(r'https?://[^"\'\\s,)]{10,70}(?:rpc|infura|alchemy|node|chain|bsc)[^"\'\\s,)]{0,30}', js)
```

#### e) The Graph Subgraph Endpoints

```python
re.findall(r'https://gateway.thegraph.com/api/subgraphs/id/[A-Za-z0-9]+', js)
```

Subgraph endpoints often require the same Bearer token found in `GRAPH_HEADERS`.

#### f) Admin / Hidden Routes

```python
re.findall(r'["\'](admin|log|debug|monitor|dashboard|audit|backup|migrate)[^"\']*["\']', js)
```

#### g) process.env / Config Variables

```python
# Check if env vars were inlined (good sign = no process.env)
# If not found, config is either inlined or in a separate chunk
"process.env" in js  # False = all config is hardcoded
```

### 4. Extracting Minified ENDPOINTS Object

When the ENDPOINTS object uses template literals (`${BASE_URL}/path`):

```python
# Use bracket-depth parsing to extract the full object
idx = js.find('ENDPOINTS={')
if idx >= 0:
    end_idx = idx + 1
    depth = 1
    in_string = False
    while depth > 0 and end_idx < len(js):
        c = js[end_idx]
        if in_string:
            if c == '\\\\': end_idx += 1  # skip escaped
            elif c == '`' and last_char != '\\\\': in_string = False
        elif c == '`': in_string = True
        elif c == '{': depth += 1
        elif c == '}': depth -= 1
        end_idx += 1
    endpoints_obj = js[idx:end_idx]
```

This yields the complete endpoint map. The object can be 50K+ chars for complex apps.

### 5. Testing Found Endpoints

```bash
# Test health/status endpoints
curl -s 'https://api.target.com/health' | jq .

# Test endpoints with found Bearer token
curl -s 'https://api.target.com/user/user-info' \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json"

# Try both GET and POST — minified apps often use static paths
# that 404 on GET but work on POST
```

### 6. The Graph Subgraph Querying

```bash
# Auth test with found Bearer token
curl -s 'https://gateway.thegraph.com/api/subgraphs/id/<SUBGRAPH_ID>' \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ _meta { block { number } } }"}'

# Discover schema types
curl -s '...' -d '{"query":"{ __schema { queryType { fields { name } } } }"}'

# Query specific entities (guess entity names based on contract events)
curl -s '...' -d '{"query":"{ sweeps(first: 5) { id user timestamp } }"}'
```

## Pitfalls

1. **SPA HTML doesn't contain API routes** — staging SPAs return the same index.html for all routes. Real API endpoints are only reachable with proper POST bodies or query params.

2. **Bearer tokens from GRAPH_HEADERS are often subgraph-only** — the main API may use a different auth scheme (SIWE/EIP-4361 wallet auth). Don't assume one token works everywhere.

3. **Bundle can be 10MB+** — grep for targeted patterns rather than reading the whole thing. A 9.8MB bundle with 8,948 lines is normal for Web3 dapps with embedded token lists.

4. **Nonprod DNS may not resolve** — `api.nonprod.app.target.xyz` may fail but `api.nonprod.app.target.ai` (different TLD) may work. Always check alternate domains.

5. **Minified code has 862+ hex addresses**— most are common token addresses from PancakeSwap token list. Filter by checking against known lists or looking for addresses unique to the project.

6. **Auth flow for wallet-based dapps** — typically SIWE (Sign-In With Ethereum):
   - `POST /auth/auth-message` → get challenge
   - Sign challenge with wallet PK
   - `POST /auth/sign-in` → get JWT session
   - Reuse JWT for authenticated endpoints

7. **Multiple subdomains may run different apps** — Share/microsite sites (e.g., `share.target.xyz`) may be a completely separate Next.js app with different API keys. Download and mine their bundles too.

## Real Example: SuperFortune Staging

| Target | URL | Result |
|--------|-----|--------|
| Staging SPA | `staging.app.superfortune.xyz` | 9.8MB bundle |
| API | `api.app.superfortune.xyz` | Health OK, needs SIWE auth |
| Auth Token | Bearer `965502a593f79cf5de379a356fe874e6` | The Graph subgraph access |
| Subgraph | `DSo6ytpcZiCEkDpYVC5EZPBNFXLnLZgzV6czhYRV2ASx` | Sweep entity type |
| Endpoints Mapped | ~70 (auth, charm, game, payments, leaderboard) | POST/POST-bearer |
| Nonprod | `api.nonprod.app.superfortune.ai` | Health OK, separate TLD |
| Nonprod DNS fail | `api.nonprod.app.superfortune.xyz` | ❌ DNS doesn't resolve |
