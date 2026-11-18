# Reference: Verification & PoC — Exploit Development (v2)

> Goal: prove the bug is real and exploitable with clean, working code.

## PoC Principles
1. **Minimal but complete** — Fewest steps that prove the exploit path end-to-end.
2. **Working code** — Runnable Foundry test, bash one-liner, or Python script.
3. **Full path** — Show the complete attack: setup → trigger → impact.
4. **Reproducible** — Someone else can clone and run it without guessing.
5. **Documented** — Every step explained, every command included.

## What Makes a PoC "Enough"

| Bug | Sufficient proof |
|-----|-----------------|
| IDOR | Access another user's resource |
| SQLi | Extract data via UNION or blind exfiltration |
| SSRF | Hit internal service or metadata endpoint |
| RCE | Execute command, return output |
| XSS | Execute arbitrary JavaScript in target context |
| Web3 Reentrancy | Drain funds in Foundry fork test |
| Web3 Oracle | Manipulate price + extract via flash loan in fork |
| Web3 Access Control | Call protected function from unauthorized address |

## Reproduction Documentation
- Prerequisites: accounts/roles needed, initial state, environment setup.
- Numbered steps: every action + relevant request/response.
- Observed vs expected results (why it's a bug).
- Artifacts: screenshots, logs, request dumps.

## PoC Template (for reports)
```
## Reproduction
Prerequisites: [setup details]

1. [Step one — with exact command/request]
2. [Step two]
3. [Step three]
4. [Observe result — exploit succeeded]

Evidence: [screenshot/log/script output]
Impact note: [what this means for the system/protocol]
```

## For Web3: Foundry Fork PoC Template
```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.19;

import "forge-std/Test.sol";
import "forge-std/console.sol";

contract ExploitTest is Test {
    ITarget target;
    IERC20 token;
    address attacker = address(0xBAD);
    
    function setUp() public {
        vm.createSelectFork("MAINNET_RPC_URL", BLOCK_NUMBER);
        vm.deal(attacker, 10 ether);
    }
    
    function testExploit() public {
        vm.startPrank(attacker);
        // Step 1: Setup
        // Step 2: Trigger vulnerability
        // Step 3: Extract funds
        assertGt(token.balanceOf(attacker), initialBalance);
        vm.stopPrank();
    }
}
```

## For Web: Curl PoC Template
```bash
# Step 1: Authenticate
curl -X POST https://target.com/api/login -d '{"user":"test","pass":"test"}'
# Step 2: Exploit
curl -X GET https://target.com/api/users/999 -H "Authorization: Bearer TOKEN"
# Step 3: Observe
```

## Redaction
- Censor tokens, cookies, PII, keys in all artifacts.
- For Web3: include PoC script + fork instructions only.