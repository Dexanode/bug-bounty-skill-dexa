# Solana/Anchor account-validation patterns (pre-processor checklist)

Read `#[derive(Accounts)]` structs and the guard module BEFORE processor business logic. Most Anchor bugs live in constraint omissions, not in the instruction body. Walk this checklist on a fresh repo — each item either closes a lane in minutes or points at it.

## CPI-origin proof
- The standard pattern for 'which program is calling me': the caller passes a PDA derived with `seeds::program = calling_program.key()` marked `signer` — only the named program can produce a valid signature for that PDA, so a valid signature proves CPI origin. Check the processor verifies the calling program id against an allow-list (config field or PDA list). A direct-call impersonation lane dies here.
- The inverse guard is stack height: `get_stack_height() == TRANSACTION_LEVEL_STACK_HEIGHT` = direct invocation required (privileged ixs reject CPI); `> TRANSACTION_LEVEL_STACK_HEIGHT` = CPI required (mint entrypoints reject direct calls). Both directions are cheap to grep in the guard module.

## Token-account pinning
- Vault flows are safe only when the vault token account is pinned to a config-PDA-stored address + mint + owner triple (`vault_token_account.key() == config.vault_token_account`, `token::mint = config.vault`, `owner == vault_authority`). A missing pin lets a caller substitute an account they own and mint/withdraw against it — check EVERY flow struct (deposit, redeem, sweep, reward mint) independently; a pin added to Deposit does not protect Sweep.
- Self-transfer guard: user account != vault account, otherwise depositing to yourself mints shares without moving funds.

## Admin-settled request substitution
- When an admin settles a user request (redeem/withdraw queue) whose PDA is keyed on the user alone, the user can cancel and re-create the request at the SAME address with a different amount between admin review and settlement. Closed by requiring the caller to restate the approved amount and comparing it against the stored one. Check the burn delegate also matches the one the request actually granted before revoking on cancel.

## Merkle-claim caps
- Double-claim guard: per-claim marker account created with `init` (existence = claimed). Aggregate epoch cap: cumulative counter account deserialized manually from an UncheckedAccount — verify it (a) rejects empty data, (b) increments BEFORE the mint, (c) was created by the epoch-create instruction (if claim can pass an arbitrary account with matching seeds the counter is forged). Single-claim marker accounts created via `init` in the same struct are attacker-initiated but seed-bound to (epoch, user), which is fine.
- Unbounded-mint guard on epoch creation: index must be >= the cap-boundary and contiguous with a counter PDA, and total <= global cap; legacy indices below the boundary must be unreachable for NEW epochs.

## Oracle ingestion
- Chainlink Data Streams style: CPI-verify the signed report, require the return data's program id equals the verifier, decode V7, then check feed id, validity window, internal timestamp ordering, monotonic observations, and that semantics-changing config updates zero the stored price (staleness gate then blocks deposits/redeems until the next verify).

## The `testing` feature leak
- `#[cfg(feature = "testing")]` instructions (set_price, apply_report) must be absent from the deployed .so. Verify against the release artifacts' checksums/build commit, not the source tree — a mainnet build compiled WITH the feature is an instant Critical. Also note which instructions are feature-gated in lib.rs when planning a PoC build (`anchor build -- --features testing` for localnet).

## else-branch authority patterns
- 'Only set authority if not already X' in initialize (set_authority conditionally) is fine; unconditional admin setters behind upgrade-authority checks are design intent. Freeze/thaw/reward-admin lists: max-length + no-duplicates validation belongs in the shared guard — its absence is a config-hygiene note, not theft.