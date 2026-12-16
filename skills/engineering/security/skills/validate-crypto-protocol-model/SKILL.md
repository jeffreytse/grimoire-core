---
name: validate-crypto-protocol-model
description: Use when designing, implementing, or auditing a cryptographic protocol — handshake, key exchange, authentication, messaging, or custom token scheme — and its secrecy and authentication claims rest on informal reasoning, with no explicit message-flow model checked against an active network attacker.
source: Dolev & Yao, "On the Security of Public Key Protocols" (IEEE Trans. Inf. Theory, 1983); Bruno Blanchet, ProVerif manual and "Modeling and Verifying Security Protocols with the Applied Pi Calculus and ProVerif" (2016); Tamarin Prover manual (tamarin-prover.com); Bhargavan et al., formal analyses of TLS 1.3 and Signal (2016–2017); trailofbits/skills crypto-protocol-diagram and mermaid-to-proverif (CC-BY-SA-4.0)
tags: [cryptographic-protocols, formal-verification, proverif, tamarin, dolev-yao, authentication]
related: [validate-cryptographic-implementation, design-threat-model, design-auth-flow, apply-key-management, audit-spec-to-code-compliance]
---

# Validate Crypto Protocol Model

Extract the protocol's message flow into an explicit diagram, translate it into a formal model under a Dolev-Yao attacker, state the security goals as queries (secrecy, authentication, forward secrecy), and run a verifier to find attacks before they reach code.

## Why This Is Best Practice

**Adopted by:** TLS 1.3 was analyzed with ProVerif, Tamarin, and CryptoVerif during standardization; Signal, 5G AKA, and EMV have published formal analyses; the IETF and protocol designers increasingly expect machine-checked models for new protocols.
**Impact:** Formal analysis has found real attacks missed by expert review — for example, Lowe's 1995 man-in-the-middle attack on the Needham-Schroeder public-key protocol, found 17 years after its publication, and issues discovered in TLS drafts and 5G AKA analyses.
**Why best:** Human reasoning about interleaved sessions and an attacker who can replay, reorder, and inject messages is unreliable. Symbolic verifiers explore all interleavings automatically and return concrete attack traces.

Sources: Dolev & Yao (1983); Lowe, "Breaking and fixing the Needham-Schroeder public-key protocol using FDR" (TACAS 1996); Blanchet, ProVerif (2016); Tamarin manual; Bhargavan et al., TLS 1.3 and Signal analyses; trailofbits/skills mermaid-to-proverif

## Steps

### 1. Extract the message flow

From the spec, RFC, paper, or code, draw a sequence diagram: participants, each message and its contents, each cryptographic operation (encrypt, sign, MAC, KDF, DH), and each check a participant performs. Verify the diagram against the implementation.

### 2. Inventory primitives and keys

List long-term keys, ephemeral keys, nonces, derived keys, and labels. Note which are pre-shared, public, or fresh per session.

### 3. Choose the attacker and channels

Default: Dolev-Yao — the attacker controls the network (read, drop, replay, inject). Add key-compromise scenarios for forward secrecy and compromise resilience.

### 4. Write the model

Declare types, constructors, destructors, and equations (e.g., DH exponent commutation), then one process per role mirroring the diagram. Mark secrets and add begin/end events around authentication points.

### 5. State security queries

- **Secrecy** of session keys and sensitive payloads.
- **Authentication** as correspondence: if B ends a session with A on parameters X, then A began one with B on X (injective for replay protection).
- **Forward secrecy**: secrecy holds after long-term key compromise.

### 6. Sanity-check and run

Add a reachability query proving the honest protocol can complete (catches models that verify only because they never run). Run the verifier; for each failed query, read the attack trace and map it back to the real protocol.

### 7. Fix and re-verify

Change the protocol (bind identities into signatures/MACs, add transcript hashes, nonces, key confirmation), update the model, and re-run until all queries hold. Record the model's assumptions and limits.

## Rules

- The model must match the implementation's actual message flow.
- Every security claim is a query; unstated claims are unverified.
- Include an executability check so a broken model cannot pass vacuously.
- Attack traces are mapped back to concrete protocol fixes.
- Document what the symbolic model does not cover (side channels, implementation bugs, computational assumptions).

## Examples

**Identity misbinding:** A custom handshake signs only `g^x, g^y`. The model's authentication query fails: an attacker relays messages so A believes it talks to B while B believes it talks to the attacker. Fix: sign the transcript including both identities.

**Replay:** Non-injective authentication holds but injective fails — a captured login message can be replayed. Fix: server-issued nonce bound into the MAC.

## Common Mistakes

- **Modeling the spec, not the code** — implementations often diverge.
- **Vacuous verification** — the model never completes a session, so every property "holds."
- **Omitting key compromise**, so forward secrecy is never tested.
- **Over-abstracting primitives**, hiding the very bug (e.g., treating DH as perfectly binding).

## When NOT to Use

- Using a standard, already-verified protocol (TLS 1.3, Noise patterns) unchanged through a vetted library — review configuration instead.
- Implementation-level bugs (parsing, memory, timing) — use `validate-cryptographic-implementation` and `prevent-timing-side-channels`.
- Non-cryptographic state machines or access-control logic.
