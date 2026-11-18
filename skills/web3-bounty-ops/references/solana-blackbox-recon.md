# Black-Box Solana Program Recon (closed source, no IDL)

Use when a Solana bounty target has **no public program source**: the org GitHub holds only SDKs/MCP wrappers, the program shows `is_verified: false`, and there is no Anchor IDL account on-chain. Source-audit playbooks do not apply — you reconstruct the interface from the ELF and from live transactions.

## 1. Confirm closed-source before committing
- `curl -s https://verify.osec.io/status/<PROGRAM_ID>` → `{"is_verified": false, ..., "is_frozen": false}` means no verified build exists. Re-run for every program in the custody chain, not just the headline one.
- List the org's repos: `curl -s 'https://api.github.com/orgs/<org>/repos?per_page=100'`. SDK-only (python-sdk / mcp / intel) confirms black-box mode. `search/repositories?q=<project>.fi+in:name,description` finds community SDKs — useful for endpoint shapes, never for program internals.
- A closed-source program is not disqualifying when it custodies real funds; it changes the mode to behavioral testing, and the payout cap should be weighed against the funds at risk before investing days.

## 2. Pull the ELF off-chain (no solana CLI needed)
Plain JSON-RPC is enough. Program account data = `u32 enum` + 32-byte programdata pubkey; the programdata account = `u32 enum` + `u64 slot` + `u8 has_authority` + 32-byte authority + **ELF at offset 45**.

```python
acc  = rpc("getAccountInfo", [PID, {"encoding": "base64"}])["result"]["value"]
raw  = base64.b64decode(acc["data"][0])
pd   = b58e(raw[4:36])                      # programdata address
praw = base64.b64decode(rpc("getAccountInfo", [pd, {"encoding":"base64"}])["result"]["value"]["data"][0])
slot      = int.from_bytes(praw[4:12], "little")
authority = b58e(praw[13:45]) if praw[12] else None
elf       = praw[45:]
assert elf[:4] == b"\x7fELF"
```

Record `upgrade_authority` and `last_deploy_slot` — they are the trust model (see step 7) and the freshness signal.

## 3. Recover the instruction set from panic strings
Rust bakes module paths into every `unwrap`/`expect`/`assert` site, so a release Solana binary leaks its instruction module names:

```python
import re
mods = set(re.findall(rb'programs/([\w\-]+)/src/(?:instructions/)?(\w+)\.rs', elf))
```

Typical yield: `deposit_sol`, `deposit_token`, `batch_withdraw`, `set_withdrawer`, `transfer_ownership`, `initialize`, `add_token`, plus fallback paths (`withdraw_from_fallback_*`). Error/log strings beside them (`Bridge is paused`, `bridge_authority`, `ConstraintHasOne`, `ConstraintSigner`) sketch the guards.

## 4. Compute Anchor discriminators, then match them against live data
```python
sha = lambda s: hashlib.sha256(s.encode()).digest()[:8]
ix_disc   = {n: sha("global:" + n) for n in ix_names}
acct_disc = {n: sha("account:" + n) for n in ["BridgeConfig", "Config", "State", "Global"]}
```
- A hit on the target's owned account discriminator names the state struct without any source (`getProgramAccounts(program)` returns only accounts **owned** by the program — for a custody program that is usually the single config account).
- **Do not conclude the names are wrong because the 8 disc bytes are absent from the ELF**: Anchor compiles discriminators into inline comparisons and constants, so a literal byte search usually finds nothing even when the computed value is correct. Verify against account data or live tx payloads instead.
- Decode the config layout by testing offsets rather than trusting a spec: a confirmed shape worth trying is `disc(8) | pubkey@8 | pubkey@40 | pubkey@72 | bool | trailing bump 0xff`, which yields the cold-vault / withdrawer / owner keys directly.

## 5. Decode real transactions — the `programIdIndex` trap
`encoding: "json"` returns **`programIdIndex`** (an index into `accountKeys`) and numbered `accounts`, not `programId`/pubkeys. Filtering on `ix.get("programId")` yields `None` for every instruction and silently reports zero activity:

```python
keys  = [k if isinstance(k, str) else k["pubkey"] for k in msg["accountKeys"]]
nsign = msg["header"]["numRequiredSignatures"]     # index < nsign ⇒ signer
if keys[ix["programIdIndex"]] != PID: continue
data = b58decode(ix["data"]); disc = data[:8].hex()
```
Use `encoding: "jsonParsed"` only for spl-token/system transfers — it drops raw `data` on custom programs.

## 6. When the program shows no direct invocations, follow the vault
A custody program's own signature history can be near-empty while hundreds of withdrawals settle daily, because the value-moving path lives in a *different* program (an operator/withdrawer program invoked by a keeper key). Find it from the funds side:

1. `getSignaturesForAddress(<vault token account>, limit=...)` — the account the docs call the deposit bridge.
2. Per tx, collect every program touched, top-level **and** `meta.innerInstructions`.
3. The recurring non-token program in that set is the real mover; dump its ELF and repeat steps 2–5.

Same trap in the docs: an address labelled "deposit/withdraw bridge" may be the vault owner (authority) rather than the program executing withdrawals — resolve the token account's `owner` and the withdrawer key in the config before trusting labels.

## 7. Quantify with token-balance deltas, not payload guesses
- `meta.preTokenBalances` / `postTokenBalances` keyed by `accountIndex`: `delta = post.uiAmount - pre.uiAmount` (both can be `None` for freshly-created accounts — coerce to `0.0` or the subtraction raises `TypeError`).
- Cross-check the payload: a batch-withdraw shape observed live is `disc(8) | u32 count | u64 amount × count` — decoded amounts matched the vault delta exactly, which is what validates the layout.
- **A withdraw-shaped instruction with vault Δ = 0 is the interesting case**: either a fee/refund path or an accounting mismatch. Chase it before anything else; it is the cheapest place a real finding hides.
- Trust model from step 2: if the upgrade authority's owner is `SQDS4ep65T869zMMBKyuUq6aD6EgTu8psMjkvj52pCf` it is a Squads multisig. Walk `getSignaturesForAddress(<authority>)` for `setAuthority` (programId `BPFLoaderUpgradeab1e11111111111111111111111`) to date the migration off a hot key — a recent migration means freshly-shipped code.

## 8. PoC environment for black-box replay: LiteSVM, not a fork
A closed-source program cannot be rebuilt or forked onto anvil-style infra; replay the **actual mainnet ELF** in a local Solana VM instead:
- Use the **Node** `litesvm` package (the PyPI `litesvm` is a non-functional stub) with `@solana/kit`; it embeds the SVM and loads the dumped `.so` directly (`svm.addProgram(PID, ...)`) — see section 9 for harness details. This gives byte-exact program behavior offline: probe unexercised instruction paths (e.g. fallback-withdraw ixs that have never been called on mainnet), fuzz guard flags (paused/frozen/amount clamps), and map which signer each path requires — all without touching mainnet.
- Anchor account layouts can be constructed with `solders` Keypair/Pubkey plus the confirmed byte offsets from step 4; no IDL or cargo-build-sbf needed.
- **Check the program exists on the cluster the program rules mandate for asset testing before building the PoC** (`getAccountInfo` of the program ID on testnet/devnet). A docs page can point at a testnet app whose API returns the MAINNET program ID — i.e. the program is not deployed to testnet at all. In that case 'test asset features on testnet' is literally impossible for this surface: the defensible PoC is an offline replay of the mainnet ELF in LiteSVM, and the report should state that explicitly.

## Pitfalls
- **Budget the RPC before the sweep.** `getSignaturesForAddress` + per-tx `getTransaction` over hundreds of signatures gets HTTP 429 on the public endpoint; ask the user for a keyed RPC (Helius free tier is sufficient) up front instead of shrinking the window and drawing conclusions from 20 samples.
- Inline Python heredocs and f-strings do not mix with byte literals: `f"{seg == b'\x00'*32}"` is a `SyntaxError` (backslash inside an f-string expression). Precompute the comparison into a name first.
- Write every confirmed offset into a recon notes file (`~/<proj>/<proj>_recon_notes.md`) as you confirm it; black-box layout work is guess-and-check and re-deriving an offset costs another RPC budget.

## 9. LiteSVM harness details (Node, not Python)
- PyPI `litesvm` is a stub. Use the **Node** package `litesvm` with `@solana/kit` + `bs58` in a scratch dir; `svm.addProgram(PROG_ID, base58String, elfBytes)`.
- `svm.sendTransaction(tx)` does NOT throw on failure — it RETURNS a `FailedTransactionMetadata` value. Always check the returned string for `FailedTransactionMetadata`/`InstructionError`; both success and failure carry `logs`. Stringify with a bigint replacer (`JSON.stringify(x,(k,v)=>typeof v==='bigint'?v.toString():v)`).
- `svm.getAccount(addr)` may return `{exists:false}` and data may be nested — normalize with `Buffer.from(acc.data.data || acc.data)` after checking `.exists`.
- `@solana/kit`: `generateKeyPairSigner()` is async (await it); `getProgramDerivedAddress` takes **Uint8Array seeds**; there is no `getAssociatedTokenAddressSync` — derive ATAs via `getProgramDerivedAddress({programAddress: ATAP, seeds:[owner, tokenProgram, mint]})`. `svm.latestBlockhash()` returns a string — wrap manually with `lastValidBlockHeight: 999999999n`; fee payer must be WRITABLE_SIGNER and airdropped.
- Clone the accounts of ONE real mainnet tx (state, mints, token accounts) into the SVM: the real tx gives the exact account order (= Anchor struct order) and a real payload — prefer this over guessing layouts blind.
- **Error oracle:** Anchor names the failing account (`caused by account: <name>`) and prints `Left`/`Right` logs (Left = actual/supplied, Right = expected). Constraint semantics: `AccountOwnedByWrongProgram` = owner check at that slot; `InvalidAccountData` = right owner wrong type/size; `ConstraintHasOne` = field equality vs another account; `ConstraintSeeds` = PDA mismatch, and its Left prints the expected PDA — vary candidate seeds and re-run to find them. Regex these out of the FULL log; never truncate it.
- **Slot resolution:** grow the account list with SYS fillers until `AccountNotEnoughKeys` stops; then probe each position with one distinctive account type while all other slots stay SYS — the named error changes only when the probe hits the right slot. Greedy-resolve slots left to right: keep the first candidate that moves the named error past it. Named slots are NOT guaranteed in layout order — one slot may satisfy an early check while the named account sits later; re-probe positions before re-deriving seeds.
- **Arg size:** Anchor deserializes args before checks — sweep data length; the first length producing a named-account error (instead of `InstructionDidNotDeserialize`) is the exact arg size. Zero-filled args of the right size often pass, which then reveals what the init actually writes.
- **Authorized-path testing without the real key:** clone the real state account and overwrite the authority field at its confirmed offset with a local keypair, then sign with it. This proves the gate is field-based and enables behavior tests (sweep semantics, pause interplay). Re-init of a live state is blocked at runtime (`allocate: already in use`) — an Anchor program that CPI-creates its state PDA cannot overwrite it.
- **Guard-asymmetry angle on black-box programs:** if a global pause/emergency flag gates deposit and batch-withdraw but not a fallback/rescue instruction, quantify it (drain the fallback while paused in the SVM) — but if the ungated path requires the same authorized key as the gated ones, it is an admin-rescue design question, not a standalone exploit; rate it Low/Informational and expect a design-intent rebuttal.
- **Closing an instruction-coverage lane on a replayed program: write the per-instruction findings file as you go, not after.** One file per program listing each instruction → discriminator → final unlocked account layout → guard checks verified → verdict. The last two instructions of a lane often take the most slot-probing iterations; without the file, a later session re-derives layouts from dozens of probe scripts. Name probing artifacts `p<prog>_h<NN>.js` and keep a one-line note per handle in the findings file (which handle locked which layout) so the mapping survives compaction.
