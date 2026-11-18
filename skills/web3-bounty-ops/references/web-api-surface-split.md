# Web/API surface split — mandatory recon step

Lesson (Pacifica, 2026-11): a full on-chain audit (7 ix PCFA + SOL bridge, LiteSVM replay,
error-oracle, all CLEAN, honest zero) scored 0, while a peer earned 500 USDC Low from
`POST /api/v1/orders/create_market` on `test-api.pacifica.fi` — an unauthenticated
oracle/delegation check in the REST order-entry layer. Same program, different world.

## Rule: split scope into two lanes before declaring anything
At recon, split the program's attack surface into:
1. **On-chain** — programs/contracts (the usual pipeline).
2. **Web/API** — REST/gRPC endpoints, order entry, auth/delegation tables, oracle feeds,
   admin panels, websocket streams. Especially for CEX-style / hybrid perp / trading platforms
   (Pacifica, Hyperliquid-style, any 'test-api' or 'api.' host listed in scope).

An 'honest zero' verdict is only valid per-lane: say 'on-chain CLEAN' — never plain 'CLEAN' —
until the API lane has been scouted at least once (or explicitly confirmed absent from scope).

## API lane quick scout (1 pass, ~30-60 min)
- Enumerate endpoints from docs/OpenAPI/swagger, JS bundles, or public docs site.
- Probe order/position endpoints WITHOUT auth headers, with foreign user IDs, and with
  mismatched delegation/keys (IDOR/BOLA-style).
- Check whether price/oracle responses leak data they shouldn't (unauthenticated oracle reads,
  internal flags, other users' orders).
- Check rate limiting and replay (same signed order submitted twice).
- Verify testnet/api hosts are actually IN the program's scope table before investing time —
  testnet assets are often excluded, and 'test-api' findings get triaged down if out of scope.

## Why it pays
API findings are cheap to write, fast to triage, and Low severity on trading platforms is
frequently flat-funded (e.g. 500 USDC). On-chain rigor does not transfer: auth/enumeration bugs
have no invariant to fuzz and no replay to build.
