# Diamond + signature notes (Foundry fork PoC)

## Diamond probing
- Facet-name mismatch shows as `Diamond: selector is not registered`. Facet addresses differ per deployment — get them from the trace (`<facet>::fn [delegatecall]`) instead of guessing docs.
- Namespaced AppStorage: `eth_getStorageAt(diamond, keccak256("diamond.standard.<name>.storage") + offset)`. Struct fields map to consecutive slots in declaration order. Use for config with no public getter (price bounds, fees, caps).
- Registration functions may require stake transfers + approvals on a separate token (e.g. OFT) — read the minimum-stake getters or storage first so `deal()` amounts cover stake + fees.

## Signature formats
- Generic EIP-191 wrapper: `keccak256(abi.encodePacked("\x19Ethereum Signed Message:\n32", keccak256(payload)))`, sign that digest, pack `abi.encodePacked(r, s, v)`.
- Decoded payload shape matters: `abi.decode(bytes, (bytes32, uint256, address, uint128))` style approvals check chainId and TTL against `block.timestamp`/`block.chainid` at call time — build them in the same tx context.
- A `…SignatureMismatch`-class error coming out of ecrecover in a trace = wrong digest format, not wrong key.

## Debug loop
- Run `forge test --match-test X -vvvv`, find the deepest revert frame; ecrecover result address != expected signer points at digest encoding.
- `vm.envString: environment variable not found` in setUp = the var is not set in the same shell as `forge test`.