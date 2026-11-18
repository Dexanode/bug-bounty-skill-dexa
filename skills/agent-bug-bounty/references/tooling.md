# Reference: Tooling — Standard, Production-Ready (v2)

> Industry-standard security research tools. Power is not in the tool — it's in how you
> wield it with discipline and depth.

---

## Recon & Enumeration

| Category | Tools |
|----------|-------|
| Subdomain/asset | subfinder, amass, assetfinder, crt.sh, censys, dnsx |
| Port/service | nmap, masscan, naabu, rustscan |
| Content/param discovery | ffuf, feroxbuster, gobuster, dirsearch, arjun |
| Crawling/JS analysis | katana, gospider, hakrawler, gau, waybackurls, linkfinder |
| JS source maps | source-map-unpack |
| Fingerprint | httpx, whatweb, wappalyzer, builtwith |
| Search dorking | Google/Bing operators, GitHub dorking (truffleHog, gitleaks) |

## Analysis & Interception

| Category | Tools |
|----------|-------|
| Intercepting proxy | Burp Suite, OWASP ZAP |
| Out-of-band | interactsh, Burp Collaborator, dnslog.cn |
| Template scanning | nuclei (with custom templates) |
| API | Postman, Insomnia, GraphQL voyager |

## Exploitation

| Category | Tools |
|----------|-------|
| SQL injection | sqlmap, ghauri |
| SSTI | tplmap, SSTImap |
| Command injection | commix |
| XXE | XXEinjector, custom DTD |
| Deserialization | ysoserial (Java), PHPGGC (PHP), ysoserial.net (.NET) |
| WebSocket | wscat |
| General web | curl, httpie, Python requests |

## Web3 / Smart Contract

| Category | Tools |
|----------|-------|
| Development | Foundry (forge/cast/anvil) — primary, Hardhat — alternative |
| Static analysis | Slither, Aderyn, Mythril, Semgrep |
| Fuzzing | Echidna, Medusa, Foundry invariant fuzz |
| Explorer | Etherscan, Blockscout |
| Simulation | Tenderly, Phalcon, anvil fork |
| Storage | cast storage, slot-by-slot analysis |
| Disassembly | evm.codes, Dedaub, Heimdall |

## Network / Infra

| Category | Tools |
|----------|-------|
| Cloud recon | cloud_enum, S3Scanner, GCPBucketBrute |
| CI/CD | truffleHog, git-secrets, gitleaks |
| DNS recon | dnsrecon, dnsdumpster, fierce |
| Container | Docker enum scripts, kube-hunter |

## Healthy Workflow
1. Passive recon first (safe, context-rich).
2. Active enumeration → map surface.
3. **Manual analysis** of candidates (tools assist, brain decides).
4. Manual verification + PoC (code proves).
5. Report.

## What NOT To Do
- Submit findings directly from scanner output without manual verification.
- Run destructive/DoS scanners against production.
- Trust any tool's output blindly — always verify.