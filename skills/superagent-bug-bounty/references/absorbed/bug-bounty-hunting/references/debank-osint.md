# DeBank OSINT for Wallet Profiling

> DeBank (debank.com) is the fastest way to profile any EVM wallet — protocol association, chain activity, age, holdings, and transaction history — without API keys or chain-specific explorers.

## Quick Profile Check

```text
https://debank.com/profile/0x<ADDRESS>
```

## What DeBank Reveals

| Field | Example | What It Tells You |
|---|---|---|
| **Protocol Tag** | `SUPERFORTUNE` | The wallet is officially associated with this dApp (protocol wallet, not personal) |
| **Wallet Age** | "272 days" | Created ~Oct 2025 — useful for timeline correlation |
| **Net Worth** | $446 | Total value across all chains |
| **Chain Activity** | "BNB Chain only" | No cross-chain usage → same PK not exposed on other chains |
| **Holdings** | 0.7886 BNB ($445.82) | Current balances — check if target tokens still held or moved |
| **Account Type** | Wallet / Contract | Distinguish between EOA wallets and smart contract wallets |
| **Followers/Following** | 0 F, 0 F | Indicates personal wallet (0 social connections) vs promoted address |

## How to Use in Recon

### 1. Identify Protocol Association
The "Protocol: XYZ" badge on DeBank instantly tells you which dApp owns the wallet. This is faster than tracing all 89 transactions.

### 2. Assess Key Risk Level
- **Personal wallet** (no protocol tag, has social) → likely has PK in a hot wallet → more hackable
- **Protocol wallet** (tagged, no social) → likely multisig or cold storage → harder to compromise directly
- **Old wallets** (2+ years) → more likely to have appeared in leaks/breaches
- **New wallets** (<1 year) → likely purpose-created for the project, key security unknown

### 3. Check Cross-Chain Footprint
DeBank automatically aggregates multi-chain data. If a wallet ONLY appears on BSC:
- No ETH mainnet activity → PK never used on Ethereum
- No cross-chain bridge usage → harder to trace via bridging
- Likely a BSC-native wallet created specifically for this project

### 4. Transaction History
The "Transactions" tab sorts by chain and token. Use it to find:
- First-in transaction (funding source)
- Large outflows (CEX deposits → KYC link)
- Contract interactions (which dApps, which pools)
- Approval patterns (ERC20 approve + transferFrom calls)

## Limitations

- **No private key leak detection** — DeBank doesn't scan for exposed keys
- **Wallet age is approximate** — based on first tx on ANY chain, not when the key was generated
- **Protocol tags require verification** — the tag is crowd-sourced, could be misleading
- **Doesn't show internal txs** — you still need RPC for trace_transaction or parity-style tracing
- **Some wallets are unlisted** — if the wallet has zero tx history on any chain, DeBank won't show it
