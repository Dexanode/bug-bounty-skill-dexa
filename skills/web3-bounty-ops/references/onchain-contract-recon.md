# On-chain Contract Recon (no source provided)

Workflow for auditing an arbitrary deployed token/protocol when the user gives only an address (e.g. 'cari celah token X'). Verified live: EVM/BSC.

## Source retrieval order
1. **Sourcify API v2** is the fastest verified-source path: `curl -s "https://sourcify.dev/server/v2/contract/<chainId>/<address>?fields=all"`. ChainId numeric (BSC=56). Response includes `sources` (full file contents), `abi`, `storageLayout`, `proxyResolution`. The old `repo.sourcify.dev/contracts/...` v1 path returns 404 'API v1 is removed'. URLs must be lowercase-checksummed (mixed case can trip validation).
2. Etherscan-family pages (BscScan) are Cloudflare-walled for both web_extract and the browser session ('Just a moment' does not clear by waiting) — don't burn time there; go RPC-first.
3. If Sourcify misses, extract via RPC bytecode + 4byte directory lookup instead of fighting the explorer UI.

## RPC-first proxy/trust recon (no explorer needed)
Use a public RPC (`https://bsc-dataseed.binance.org` for BSC) with raw JSON-RPC via python urllib:
- EIP-1967 impl: storage slot `0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc`; ProxyAdmin: `0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103`.
- `eth_call` selectors: `owner()` 0x8da5cb5b, `totalSupply()` 0x18160ddd, `getOwners()` 0xa0e67e2b (Gnosis multisig signers), `getThreshold()` 0xe75270b3.
- Identify an owner/authority contract from `eth_getCode`: tiny runtime (~171 bytes) containing the `a619486e` getOwner magic + fallback = Gnosis Multisig wallet; confirm with `getOwners()` and read threshold from the returned array length + `getThreshold()`. Reverting unknown selectors on such a wallet is normal (old MultisigWallet has no fallback) — don't read it as a broken contract.
- `eth_getStorageAt` slot 0 of the owner wallet often holds the fallback owner address.

## RPC support matrix for eth_getLogs (BSC, current)
- `bsc.drpc.org`: works on free plan but only <=10k-block ranges; old blocks error 'Unknown state' — fall back for history.
- `gateway.tatum.io`: 5 req/min AND <=100-block range → tiny probes only; script ~13s backoff and never run long scans against it.
- `bsc.meowrpc.com`: no eth_getLogs at all. bsc-dataseed nodes: >10k ranges reject with 'limit exceeded'; blastapi: aggressive rate limits.
- Full-chain first-event hunt: binary-search the deploy block with eth_getCode via archive-capable RPCs (`bsc.meowrpc.com`, `bsc-mainnet.public.blastapi.io`; dataseed throws 'missing trie node' on history), then run multiple background scanners from different block offsets writing progress files, tail the outputs, and stop siblings once one hits. Keep each chunk within the RPC's range cap and dedupe overlapping ranges.
- Zero Transfer logs right after deploy does NOT mean unminted supply — mint can happen in later separate txs; scan forward, and cross-check `balanceOf` (0x70a08231) on the deployer/multisig via plain eth_call (cheap, unlimited on dataseed).

## Finding the companion portal/bridge from a token address
The auditable surface for a vanilla token is its migration portal / bridge / staking contract, not the token itself. Locate it by probing `balanceOf` on candidates (deployer, owner multisig, dead address, contracts seen in search results near the token): the bridge typically holds 5–15% of supply. Confirm via Sourcify on that address; the deployer's own block-0 events (Upgraded/OwnershipTransferred/Initialized, NO Transfer) prove mint happens post-deploy.

## Bridge/portal audit checklist (verified findings in the wild)
- `withdraw(bytes32,address)` without `msg.sender == beneficiary`: anyone can execute another user's withdrawal → frontrunning flips status to Withdrawn and permanently reverts the victim's own tx (persistent griefing DoS). Check postchain-return variants too.
- Custom ECDSA wrappers: verify the s-value lower-half guard is NOT commented out (a known 'we noticed, left it commented' bug) and that recovery is not dual-accepted against both raw hash and prefixed hash. Compute the actual BFT threshold: `validators - (validators-1)/3` = 75%, stricter than standard 2/3.
- Validator-set contract `owner()`: check `eth_getCode` — an EOA owner over the validator list is a single leaked key away from draining the bridge's full token balance.
- Unfinalized config flags (`isBlockchainRidFinalized() == false`, unset roots) mean proof-verification is still owner-redirectable — report as live risk.
- OZ v5 upgradeables use ERC-7201 namespaced slots: never assume owner at slot 0; call `owner()` through the proxy. Probe `initialize()` on the implementation — revert `0x1e4fbdf7` = initializer disabled (good).
- Selector-presence check (`selector in bytecode.lower()`) confirms a function exists even when eth_call reverts for access control; compute unknown selectors with pycryptodome keccak (`pip install pycryptodome` then keccak(sig)[:4]).

## Trust-model verdict template
For upgradeable tokens the exploitable surface is usually NOT the ERC20 logic (OZ vanilla + 0.8+ arithmetic = clean); report the control plane: mint() with/without cap, upgrade path (who holds ProxyAdmin), multisig threshold vs signer count, presence/absence of timelock, blacklist/fee hooks. Conclusion first, casual Indonesian ('bro'), then the verdict: 'contract bersih, risiko di tangan tim' — and offer next steps (mint/distribution tx history analysis) rather than padding with findings that don't exist.