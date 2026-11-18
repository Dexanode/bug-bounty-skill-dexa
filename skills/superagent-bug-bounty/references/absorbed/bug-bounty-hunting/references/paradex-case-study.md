# Paradex Bug Bounty — Closed-Source Analysis Case Study (2026)

## Target Profile

- **Protocol**: Paradex — perpetual DEX on StarkNet ZK-rollup L2
- **Language**: Cairo (compiled, no public source)
- **Bounty**: Sherlock + Immunefi, $500K USDC max
- **In-scope**: 6 contracts (Oracle, Registry, Vault Factory, Paraclear, Staking, Assets Manager)
- **SDK**: `tradeparadex/paradex-py` (Python, open source)
- **Previous audit**: Cairo Security Clan (issues from it are out of scope)

## In-Scope Contracts

| # | Contract | Address | Key Functions |
|---|----------|---------|---------------|
| 1 | Oracle | `0x0662...a0d3` | Price feeds |
| 2 | Registry | `0x0355...e4e8` | Contract registry |
| 3 | Vault Factory | `0x0714...dfc3` | Deploy vault, RBAC, burn admin |
| 4 | Paraclear | `0x03ca...1a0c` | **Core**: accounts, margin, settle, deposits, withdrawals |
| 5 | Staking | `0x1328...2243` | Staking rewards |
| 6 | Assets Manager | `0x6c6c...6b01` | Asset management |

## SDK Analysis — Key Attack Surface Discoveries

### 1. recv_window NOT in Signed Message
**File**: `paradex_py/message/order.py:18-31`
```python
"Order": [
    {"name": "timestamp", "type": "felt"},
    {"name": "market", "type": "felt"},
    {"name": "side", "type": "felt"},
    {"name": "orderType", "type": "felt"},
    {"name": "size", "type": "felt"},
    {"name": "price", "type": "felt"},
]
# recv_window is MISSING — sent separately, unsigned
```
→ Attacker can modify `recv_window` after signature

### 2. Dual Selector Pattern
Paraclear ABI exposes both `snake_case` and `camelCase` for every function:
- `add_account` (0x1e80) vs `addAccount` (0x2438)
- `remove_account` vs `removeAccount`
→ Validation gaps between selector pairs possible

### 3. on_behalf_of_account Parameter
Multiple endpoints accept proxy account targeting:
- `AccountMarginRequest.on_behalf_of_account`
- Order requests
- `deposit_on_behalf_of` contract function
→ Authorization check consistency risk

### 4. Margin Type Switching
`AccountMarginRequest` allows CROSS ↔ ISOLATED switching
→ Potential for margin requirement gaming if switching mid-position

### 5. Subkey Flow: Create → Activate
Two-step process with StarkNet signature verification
→ Race condition: dual activation in same timestamp second

### 6. JWT 30s Refresh Buffer
`_REFRESH_BUFFER_SECONDS = 30` in `api_client.py`
→ Concurrent refresh could issue duplicate tokens

## Tools Used
- `browser_navigate` + `browser_click` for SPA scope extraction (Sherlock loads scope dynamically)
- `git clone --depth 1` for SDK analysis
- `web_extract` for docs + bounty page
- hack-skills: `hack` (routing), `defi-attack-patterns`, `race-condition`, `smart-contract-vulnerabilities`, `authbypass-authentication-flaws`
