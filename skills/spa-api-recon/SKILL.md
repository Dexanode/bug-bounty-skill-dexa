---
name: spa-api-recon
description: Use to map an authorized web app's API, documentation, frontend bundles, and authentication flows before focused testing.
---

# SPA and API reconnaissance

Inventory what the app exposes, then verify which routes are live and in scope. Public JavaScript can reveal endpoints and configuration; a value found in a bundle is not automatically a secret or valid credential.

## Workflow

1. Record the program scope, allowed hosts, test accounts, and rate limits.
2. Inspect the app HTML and loaded JavaScript chunks, including framework manifests and source maps where publicly exposed. Keep original URLs and bundle versions.
3. Extract candidate API bases, routes, HTTP methods, GraphQL operations, WebSocket URLs, and contract addresses. Deduplicate and mark provenance for each.
4. Compare with published OpenAPI/Swagger, GraphQL schema, developer docs, and older API versions. Do not assume a documented route is still deployed.
5. Build an endpoint table: host, path, method, authentication, parameters, object IDs, response shape, and whether it was observed or inferred.
6. Test the smallest safe read-only request first. Use only your own session to map authentication. Never reuse a token discovered in someone else's content.
7. Hand confirmed routes to `api-authorization-and-bola` or `business-logic-vulnerabilities` for focused tests.

## Output

Provide the endpoint table, high-value trust boundaries, uncertain leads, and evidence URLs. Redact credentials and avoid publishing raw bundles that contain sensitive user data.

Adapted and condensed from the supplied `security/spa-api-recon` and `hack-skills/api-recon-and-docs` archives. Target-specific case studies were left out.
