---
name: defi-attack-patterns
description: Use when auditing DeFi accounting, oracles, lending, vaults, governance, or bridges for economically reachable loss paths.
---

# DeFi attack patterns

Use with `solidity-bounty-audit` for code review and `foundry-fork-poc` for a local proof. Start with the program's scope, deployed version, known issues, and trust model. A pattern is a hypothesis, not a finding.

## Map value and authority

- Trace deposits, withdrawals, borrowing, liquidation, rewards, and cross-chain settlement from input to final asset balance.
- Identify who can change parameters, upgrade contracts, choose prices, or submit messages. Separate privileged actions from attacker-controlled paths.
- Record token behaviors actually supported: transfer fees, rebases, hooks, nonstandard return values, and decimals.

## Hypotheses worth testing

| Surface | Testable question |
| --- | --- |
| Oracle | Can a caller influence the consumed price within its update window? Check spot versus TWAP, staleness, bounds, and fallback behavior. |
| Vault or lending | Can rounding, donation, or share inflation transfer value across users? Compare assets and shares before and after a full cycle. |
| Liquidation | Can price timing, partial repayment, or bonus math create an undercollateralized remainder? |
| Governance | Can voting power be borrowed or moved across snapshot and execution boundaries? Check quorum and timelock behavior. |
| Bridge | Are source chain, sender, nonce, recipient, amount, and finality bound to the message consumed on destination? |
| MEV | Is the claimed ordering possible on this chain and within program rules? Quantify attacker profit after fees and slippage. |

## Evidence gate

1. Show a reachable call path from an actor the attacker controls.
2. Reproduce the state transition in unit tests or a pinned local fork. A flash loan cycle must repay in the same transaction.
3. Measure attacker gain and victim or protocol loss using actual accounting units.
4. Check mitigations, prior audits, known issues, and program exclusions before rating severity.

Adapted and condensed from the supplied `hack-skills/defi-attack-patterns` archive.
