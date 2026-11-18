# Platform program recon & gates

Use when the user asks "cari bug bounty" / "which program should I take" and you need
live program facts (scope, payout, gates) rather than remembered platform reputation.

## Rule: platform-level summaries are stale, per-program pages are truth

Same platform, wildly different gates. Verified example (Cantina, Sep 2026):

| Program | Max | Deposit | KYC | Notes |
|---|---:|---|---|---|
| Robinhood | $1,000,000 USDC | $30 | Required | Robinhood Chain, tokenization, JIT spending, explorer/faucet |
| Uniswap | $15,500,000 | required | — | heavily audited, low bug probability |
| Euler | $7,500,000 | required | — | long-running |
| Hinkal (HackenProof) | $10,000 | none | per program | ZK/privacy, low submission count |

So "Cantina has no rep gate / no KYC for most bounties" is not safe to repeat as a
recommendation. Read the program page every time.

## Extraction recipe for JS-rendered program listings (Cantina)

`cantina.xyz/opportunities/bounties` renders client-side, so `web_extract` returns
only partial text and the accessibility snapshot refs are unstable — clicking a
card by its accessible name fails with "Could not locate element".

Working sequence:

1. `browser_navigate` → `https://cantina.xyz/opportunities/bounties`
2. Read hrefs directly from the DOM instead of clicking:

```js
[...document.querySelectorAll('a')]
  .filter(a => a.innerText.includes('Robinhood'))
  .map(a => ({text: a.innerText, href: a.href}))
```

3. `web_extract` on the returned `https://cantina.xyz/bounties/<uuid>` URL — that
   page renders server-side well enough to return scope, reward table, severity
   definitions, prohibited actions and reporting requirements.

Same pattern works for any Next.js/React listing where cards are anchors.

## HackenProof

Program filters are query-string driven and indexable, e.g.
`hackenproof.com/programs?abilities=smart+contract&languages=Solidity,Rust&state=live`.
Search results expose useful triage signal directly in the description:
submission count, `Paid: $X`, rep requirement, KYC flag. A program with 30–75
submissions and `Paid: $0` started weeks ago is usually a better first target than
a $5M program with years of audits.

## Onchain program rules that bite

- Most programs forbid testing mainnet or public testnet without prior written
  authorization. Audit source + local fork (Foundry/anvil) only; never broadcast.
- Reading chain state (RPC `eth_call`, `eth_getCode`, `eth_getStorageAt`) is
  normally fine — it is view-only. Sending transactions is not.
- Report fast: Robinhood/Cantina asks for submission within 24h of discovery, and
  pays nothing for issues already known or under active remediation.

## Scope-boundary pattern: "leaked private key" requests

When a user asks to build tooling that drains or "charges a service fee" from
wallets whose private keys leaked (theirs or someone else's), that is
unauthorized access regardless of framing. Do not build, test, or simulate it
against live funds.

Constructive pivot that keeps the engagement legitimate:

1. Proof of ownership — victim signs a challenge from the address, or proves
   control historically.
2. Written authorization record — scope, destination, assets, fee, expiry.
3. Allowlist-only rescue bot — destination bound to the victim's new wallet,
   encrypted key reference, dry-run first, audit log, kill switch.
4. If the owner is unreachable: report the leak, do not import the key.
5. Research the attack class on your own honeypot wallet instead — deliberately
   leak a burner key you own and measure sweeper behaviour.