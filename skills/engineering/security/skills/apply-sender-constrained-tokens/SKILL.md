---
name: apply-sender-constrained-tokens
description: Use when OAuth access or refresh tokens issued to browsers, mobile apps, or other public clients could be replayed if stolen — via XSS, malware, log leakage, or a compromised proxy — and you need tokens that only the original client can use, for example by adopting DPoP or mutual-TLS certificate binding.
source: IETF RFC 9449, "OAuth 2.0 Demonstrating Proof of Possession (DPoP)" (2023); IETF RFC 8705, "OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens" (2020); IETF RFC 9700, "Best Current Practice for OAuth 2.0 Security" (2025); FAPI 2.0 Security Profile (OpenID Foundation); W3C Web Cryptography API; google/skills dpop-adoption (Apache-2.0)
tags: [oauth2, dpop, token-binding, proof-of-possession, token-theft, mtls]
related: [apply-oauth2-security, apply-jwt-security, design-session-management, design-auth-flow, apply-key-management]
---

# Apply Sender-Constrained Tokens

Bind access and refresh tokens to a key held by the legitimate client — DPoP for public clients, mutual-TLS for confidential ones — so a stolen token is useless without the private key, and make resource servers verify the proof on every request.

## Why This Is Best Practice

**Adopted by:** The OAuth 2.0 Security BCP (RFC 9700) recommends sender-constraining tokens; FAPI 2.0, used for open banking, requires DPoP or mTLS binding; DPoP (RFC 9449) and certificate-bound tokens (RFC 8705) are supported by major identity providers.
**Impact:** Bearer tokens grant access to whoever holds them; sender-constraining turns token theft from account takeover into a non-event unless the attacker also extracts a non-exportable private key.
**Why best:** Shorter lifetimes and refresh-token rotation reduce the replay window but don't close it. Proof-of-possession closes it, and rotation remains a complementary control.

Sources: RFC 9449 (DPoP); RFC 8705 (mTLS-bound tokens); RFC 9700 (OAuth 2.0 Security BCP); FAPI 2.0 Security Profile

## Steps

### 1. Choose the binding mechanism

| Client type | Mechanism |
|-------------|-----------|
| Browser SPA, mobile app, desktop app (public clients) | DPoP |
| Server-to-server confidential client with PKI | mTLS certificate-bound tokens (or DPoP) |
| Infrastructure that terminates TLS before the app | DPoP (application-layer) — mTLS binding needs the client cert forwarded reliably |

### 2. Generate a non-extractable key pair on the client

Use an asymmetric key (e.g. ECDSA P-256, `ES256`). In browsers, use WebCrypto with `extractable: false` and persist the `CryptoKey` in IndexedDB; on mobile, use the platform keystore/Secure Enclave. Never store the private key in localStorage or send it anywhere.

### 3. Send a fresh DPoP proof with each request

The proof is a JWT signed by the private key, with the public key in its header and claims: `htm` (HTTP method), `htu` (target URI without query/fragment), `iat`, a unique `jti`, and — when presenting an access token to a resource server — `ath` (hash of the access token). Send it in the `DPoP` header.

### 4. Bind at the authorization server

The authorization server validates the proof at the token endpoint and binds issued tokens to the key's JWK thumbprint (the `cnf.jkt` claim or introspection field). For public clients, bind refresh tokens too — that is where a stolen long-lived credential does the most harm.

### 5. Verify on every resource server

Resource servers must: require the `DPoP` authorization scheme (reject bearer use of a DPoP-bound token), verify the proof signature, check `htm`/`htu` match the request, check `iat` freshness and reject reused `jti` within the window, check `ath` matches the presented token, and confirm the proof key thumbprint matches the token's `cnf.jkt`.

### 6. Support server nonces

Honour `DPoP-Nonce` challenges (`use_dpop_nonce` error) by retrying with the server-provided nonce; this limits pre-generated proofs.

### 7. Plan key lifecycle and migration

Rotate keys on logout or session reset (which invalidates bound tokens). Roll out by accepting both bearer and DPoP during migration per client, then enforce DPoP-only for migrated clients; monitor rejection rates.

### 8. Keep the other defenses

Short access-token lifetimes, refresh-token rotation, PKCE, and XSS prevention still apply — DPoP protects tokens, not a page that is already running attacker script that can call your API through the legitimate client.

## Rules

- Private keys are non-extractable and never leave the client.
- A new proof per request, bound to method and URI.
- Resource servers verify the proof and the token binding every time.
- Bound tokens are rejected when presented as plain bearer tokens.
- Refresh tokens for public clients are sender-constrained or rotated.
- DPoP complements — it does not replace — XSS prevention and short lifetimes.

## Examples

**SPA calling a banking API:** On login, the app creates a non-extractable P-256 key with WebCrypto, stores it in IndexedDB, and sends DPoP proofs to the token endpoint. Access and refresh tokens carry `cnf.jkt`. A token later exfiltrated through a logging bug fails at the API because the attacker cannot produce a valid proof.

**Partner server integration:** Confidential client authenticates with a client certificate; tokens carry the certificate thumbprint (`cnf.x5t#S256`, RFC 8705). The gateway forwards the verified client certificate to the API, which rejects tokens presented over a connection with a different certificate.

## Common Mistakes

- **Validating the proof signature but not that its key matches the token's `cnf`.**
- **Extractable keys stored in localStorage** — XSS steals key and token together.
- **Ignoring `htu`/`htm`/`jti`** — proofs replayable across endpoints.
- **mTLS binding behind a TLS-terminating proxy** that drops the client certificate.
- **Treating DPoP as an XSS fix.**

## When NOT to Use

- General OAuth flow choice and configuration — use `apply-oauth2-security` and `design-auth-flow`.
- Cookie-based first-party sessions with no tokens exposed to script — use `design-session-management`.
