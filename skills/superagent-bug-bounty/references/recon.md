# Reference: Reconnaissance Methodology (v2)

> Unrestricted reconnaissance. Map everything. Leave no asset undiscovered.

## Principles
Recon = mapping the **full attack surface**. Goal: know everything exposed, what's interesting,
where bugs are most likely. Order: **passive → active → targeted**. Passive doesn't touch
target directly; active probes directly. Go as deep as needed.

---

## 1. Passive Recon (no direct target contact)

- **Certificate Transparency**: crt.sh, censys — discover subdomains from certificates.
- **DNS & WHOIS history**: passive DNS, DNS archives for old/forgotten assets.
- **Search engine dorking**: `site:`, `inurl:`, `filetype:` operators for exposed files.
- **Wayback / archives**: historical endpoints & parameters that may still be alive.
- **Public code repos**: GitHub/GitLab for org repos, leaked secrets, TODO comments, configs.
- **Passive tech fingerprint**: BuiltWith, public headers, favicon hashes.
- **ASN & IP ranges**: map IP blocks owned by org from public data.

**Output**: candidate subdomain list, suspected technologies, historical assets, info leaks.

---

## 2. Active Enumeration

- **Subdomain enumeration**: brute force + resolve. Verify which are alive.
- **Port & service discovery**: open ports + service/version banners.
- **Content discovery**: hidden directories/endpoints via wordlists. Start small, scale up.
- **Parameter discovery**: hidden parameters on endpoints (arjun, param-miner).
- **Crawling / spidering**: map application flow, forms, JS endpoints, API calls from frontend.
- **JS analysis**: parse JavaScript for endpoints, frontend API keys, feature flags, logic.
- **Source map extraction**: unpack `.js.map` files to recover original source.
- **Swagger/GraphQL discovery**: `/swagger.json`, `/api-docs`, introspection queries.
- **.git / .env hunting**: exposed git repos, environment files, backup files.

---

## 3. Attack Surface Mapping

| Aspect | What to record |
|--------|---------------|
| Entry points | All endpoints/params accepting user input |
| Auth surface | Login, password reset, SSO, tokens, session management |
| Roles & tenancy | Different access levels, multi-tenant boundaries |
| Sensitive data | Where money/PII/secrets flow |
| Tech stack | Frameworks, versions, dependencies (for known CVEs) |
| Trust boundaries | Where data crosses trust zones |
| **Staging/nonprod infra** | Testnet contract addresses, debug endpoints, env files |

---

## 5. Staging & Nonprod Recon — Hidden Attack Surface

Staging/nonprod environments often have weaker security, debug endpoints,
test contracts with free funds, and accidentally exposed credentials.

### Discovery via crt.sh
```
https://crt.sh/?q=%25.targetdomain.xyz&output=json
→ Look for: staging, dev, nonprod, test, qa, uat, sandbox prefixes
```

### Common naming patterns:
- `staging.app.target.com`, `dev.target.com`, `nonprod.target.com`
- `api.staging.target.com`, `api.dev.target.com`
- `testnet.target.com`, `sandbox.target.com`

### What to check on staging environments:
1. **Different token/contract addresses** — dev/test contracts often deployed separately
2. **Testnet identification** — query addresses on all testnets (BSC testnet, Sepolia, Holesky, etc.)
3. **Private testnets** — check `eth_chainId` via RPC; if unknown chain, it's likely private
4. **Debug endpoints** — `/debug`, `/api/debug`, `/__debug__`, `/status`, `/health`
5. **Environment files** — `/`.env`, `/`.env.local`, `/`.env.production, `/config.js`
6. **Swagger/OpenAPI** — `/api/swagger.json`, `/api/openapi.json`, `/api/docs`
7. **Source maps** — frontend JS bundles may expose API keys, contract ABIs, internal endpoints
8. **Less secure auth** — staging often has simpler passwords, SMS-only 2FA, or no auth at all

### Test contract analysis:
- Extract any 0x addresses found in staging/nonprod HTML/JS
- Compare with production addresses — if different, likely test contracts
- Check test contracts on ALL public testnets (BSC testnet, Sepolia, etc.)
- If not found on any public testnet → **private testnet** (requires RPC discovery)
- Test contracts may have: pre-loaded test funds, simplified access control, debug functions

### API endpoint probing on staging:
```bash
# Test authenticated endpoints without auth
curl -s https://staging.target.com/api/user/profile
curl -s https://staging.target.com/api/admin/users

# Test for debug/unauthorized access
curl -s https://staging.target.com/api/v1/info
curl -s https://staging.target.com/api/health

# Test for env/config leaks
curl -s https://staging.target.com/.env
curl -s https://staging.target.com/config.js
```

---

## 4. Prioritization

Rank by:
1. **High-value functions**: payments, auth, uploads, admin panels, internal APIs.
2. **Complexity**: new/complex features more fragile than mature ones.
3. **Trust boundaries**: role/tenant/user transitions = IDOR/authz bug goldmine.
4. **Forgotten assets**: old subdomains, leaked staging, deprecated API versions.

**Output**: ranked test candidates, each with vulnerability class hypothesis.

---

## Anti-patterns
- Collecting thousands of subdomains but never analyzing any deeply.
- Running every tool at once without reading output.
- Active scanning wildcards that include out-of-scope assets.
- Skipping passive recon and going straight aggressive (loses context + noisy).