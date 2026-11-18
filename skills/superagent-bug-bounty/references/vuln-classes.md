# Reference: Vulnerability Classes — Web / API (v2)

> Full attack surface coverage. Detection → exploitation → fix for every class.
> Based on: OWASP Top 10, API Security Top 10, real-world research.

## Broken Access Control / IDOR
- **Detection**: objects referenced via ID in URL/body; weak access control; role/tenant boundary transitions.
- **Exploitation**: access/modify resources across authorization boundaries. Enumerate.
- **Impact**: unauthorized data access, privilege escalation, full account takeover.
- **Fix**: per-object server-side authorization check, deny-by-default.

## Broken Authentication / Session
- **Detection**: flawed login/password reset/MFA/session flows; weak tokens; logout doesn't invalidate.
- **Exploitation**: session token reuse after logout, brute-force, MFA bypass, JWT manipulation (alg:none, key confusion).
- **Impact**: account takeover (ATO).
- **Fix**: proper session invalidation, strong random tokens, rate limiting + lockout, MFA.

## Server-Side Request Forgery (SSRF)
- **Detection**: features that fetch URLs from user input (webhooks, importers, image fetchers, PDF renderers).
- **Exploitation**: request internal services, cloud metadata (169.254.169.254), port scan via timing.
- **Bypass**: URL parser confusion, DNS rebinding, redirect chains, IPv6/IP decimal encoding.
- **Impact**: internal service access, cloud metadata exfiltration, RCE via internal services.
- **Fix**: destination allowlist, block internal IPs, reject redirects, network isolation.

## Injection (SQL / NoSQL / Command / Template)
- **SQLi**: error-based (`'`), boolean-based, time-based (SLEEP), UNION-based. Fix: parameterized queries.
- **NoSQLi**: MongoDB $where/$regex injection, $gt/$ne operators, JS injection in $where.
- **Command injection**: `;`, `|`, `&&`, backticks, `$(...)`. Fix: avoid shell execution.
- **SSTI**: detect via `{{7*7}}`, `${7*7}`, `<%=7*7%>`. Fix: sandboxed templates.

## Cross-Site Scripting (XSS)
- **Detection**: reflected/stored/DOM-based. Input echoed without encoding; dangerous DOM sinks.
- **Exploitation**: session theft, keylogging, phishing overlays, crypto wallet drainer UI.
- **Bypass**: encoding tricks, mutation XSS (mXSS), dangling markup, CSP bypass.
- **Fix**: contextual output encoding, CSP, HTML sanitization.

## Cross-Site Request Forgery (CSRF)
- **Detection**: state-changing actions without anti-CSRF tokens, no origin/referer check.
- **Exploitation**: forged form submission, XHR/fetch from attacker origin.
- **Fix**: anti-CSRF tokens, SameSite=Lax/Strict cookies, origin/referer verification.

## Insecure Deserialization
- **Detection**: serialized data from user input (cookies, params, uploads).
- **Exploitation**: gadget chains for RCE. ysoserial (Java), PHPGGC (PHP), node-specific.
- **Fix**: avoid deserializing untrusted data, use safe formats (JSON), type allowlisting.

## XXE (XML External Entity)
- **Detection**: XML parser accepting user input (upload, SOAP, SAML, RSS).
- **Exploitation**: file read via SYSTEM entity, SSRF via external DTD, DoS via billion laughs.
- **Fix**: disable external entity resolution, use safe parsers.

## File Upload & Path Traversal
- **Upload**: bypass extension filters (double extension, null byte, case variants), polyglot files.
- **Path Traversal**: `../`, URL-encoded variants, absolute paths, symlinks, zip slip.
- **Impact**: RCE (web shell), arbitrary file read, source code disclosure.
- **Fix**: validate content type, store outside webroot, normalize paths.

## Business Logic Flaws
- **Detection**: race conditions, negative prices, skipped steps, coupon reuse, quota bypass.
- **Exploitation**: race with Turbo Intruder, parameter pollution, workflow bypass.
- **Impact**: financial loss, feature abuse, inventory manipulation.
- **Fix**: server-side validation, atomic operations, state machine enforcement.

## API-Specific (REST / GraphQL)
- **REST**: BOLA (IDOR for APIs), mass assignment, excessive data exposure.
- **GraphQL**: open introspection, nested query/aliasing DoS, weak per-resolver auth.
- **Fix**: per-object & per-field authorization, disable introspection in production, query cost limiting.

## Misconfiguration & Info Disclosure
- **Detection**: missing security headers, directory listing, debug/stack trace, exposed backups, public S3 buckets.
- **Exploitation**: dump exposed data, use leaked credentials, access debug endpoints.
- **Fix**: config hardening, disable debug in production, rotate leaked secrets.

## Known Vulnerable Components
- **Detection**: outdated library/framework/CMS versions with public CVEs.
- **Exploitation**: Metasploit, public PoCs, custom adaptation.
- **Fix**: patch/upgrade, SCA in CI/CD, monitor advisories.

## WebSocket & Real-time
- **Detection**: ws:// endpoints, missing auth handshake, CSWSH.
- **Exploitation**: hijack connections, inject messages, auth bypass.
- **Fix**: origin check, auth tokens in connection, rate limiting.

## OAuth 2.0 / OIDC Attacks
- **Detection**: redirect_uri validation, state parameter missing, PKCE absence, scope confusion.
- **Exploitation**: redirect_uri bypass, CSRF linking attacker account, scope upgrade.
- **Fix**: strict redirect_uri validation, PKCE, state parameter, CSRF protection.

## JWT Attacks
- **Detection**: JWT in Authorization header, weak/absent signature verification.
- **Exploitation**: alg:none, HMAC key confusion, kid injection, JWK header injection.
- **Fix**: enforce algorithm, validate claims, use strong keys.