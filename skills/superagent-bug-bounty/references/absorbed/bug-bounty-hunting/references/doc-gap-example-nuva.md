# Example: NUVA EIP-712 Dead Code Submission

Concrete example of a "doc-vs-implementation gap" finding for Immunefi.
This finding was prepared but NUVA required higher whitehat level (not novice-accessible).

---

## The Pattern

1. Find a security claim in official docs (e.g., "enforced at the contract level via EIP-712 signing")
2. Clone the source repo and search for the claimed mechanism
3. If you find imports, typehashes, and helper functions that are NEVER used → Dead Code
4. Submit as Medium — doc gap that creates false sense of security

## Verification Commands

```bash
git clone <repo>
cd <project>

# Check for unused security imports
grep -r "ECDSA\|MessageHashUtils" contracts/  # imports exist
grep -r "ECDSA\.\|MessageHashUtils\." contracts/  # zero usages

# Check for unused typehashes
grep -r "DEPOSIT_TYPEHASH\|REDEEM_TYPEHASH" contracts/
# → definition found, zero references in function bodies

# Check for unused domain separator
grep -r "_getDomainSeparator" contracts/
# → definition found, never called

# Verify deprecated state
grep -r "__deprecated" contracts/
# → old AML variables renamed but never removed
```

## Evidence Chain

1. **Doc claim**: "All contract interactions must be signed... enforced at the contract level via EIP-712 signing" (nuva.finance/docs/security-trust)
2. **Dead imports**: `ECDSA` and `MessageHashUtils` imported but unused
3. **Dead constants**: `DEPOSIT_TYPEHASH`, `REDEEM_TYPEHASH` defined but unreferenced
4. **Dead function**: `_getDomainSeparator()` exists but never called
5. **Deprecated state**: `__deprecated_authorizedCallers`, `__deprecated_amlSigner`, `__deprecated_usedSignatures`
6. **Result**: Any EOA can call `deposit()`/`withdraw()` directly — no EIP-712 signature required

## Why Medium Not High/Low

- **Not Critical**: No direct fund loss from this alone
- **Not High**: Requires additional conditions (user approval) to exploit
- **Not Low**: Creates false security assumption that integrators/users rely on
- **Medium**: Security model gap with concrete evidence
