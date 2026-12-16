---
name: audit-state-changing-entry-points
description: Use when starting a smart contract or protocol security review and you need a complete map of the attack surface — every externally callable function that can change state, grouped by who may call it (anyone, specific roles, other contracts) — before deciding where to look for bugs.
source: Trail of Bits, "Building Secure Contracts" (secure-contracts.com) and Slither entry-points printer; OpenZeppelin, "Access Control" documentation; OWASP Smart Contract Top 10 (2025) — SC01 Access Control Vulnerabilities; Howard & LeBlanc, "Writing Secure Code" (2nd ed., 2003) — attack surface reduction; trailofbits/skills entry-point-analyzer (CC-BY-SA-4.0)
tags: [smart-contracts, attack-surface, entry-points, access-control, security-audit, solidity]
related: [review-smart-contract-security, apply-smart-contract-access-control, apply-audit-context-building, design-threat-model, prevent-reentrancy]
---

# Audit State-Changing Entry Points

Enumerate every externally reachable function that can modify state, classify each by access level — public, role-restricted, contract-only, or needs review — and use the resulting table to prioritize the audit.

## Why This Is Best Practice

**Adopted by:** Trail of Bits ships an entry-points printer in Slither and lists entry-point review in its secure-development workflow; OpenZeppelin and other audit firms start engagements by mapping externally callable functions and roles. OWASP's Smart Contract Top 10 ranks access-control vulnerabilities first.
**Impact:** Many large DeFi losses trace to a single unprotected state-changing function (an initializer callable by anyone, a missing `onlyOwner`, an unchecked callback). Read-only functions cannot directly move funds, so excluding them focuses effort where loss happens.
**Why best:** An explicit table exposes anomalies at a glance — a "public" function that mints, a callback with no caller check, a role nobody documented — which narrative reading of the code misses.

Sources: Trail of Bits, Building Secure Contracts; Slither documentation; OpenZeppelin Access Control docs; OWASP Smart Contract Top 10 (2025); Howard & LeBlanc (2003); trailofbits/skills entry-point-analyzer

## Steps

### 1. Fix scope

List in-scope contracts/modules and language(s) (Solidity, Vyper, Rust-based chains, Move, Cairo). Note filters in the report header.

### 2. Bootstrap with tooling where available

For Solidity, run Slither's entry-points printer as a base. Supplement manually — tools miss callbacks, dynamic access control, and fallback/receive functions.

### 3. Extract state-changing externally callable functions

Include `external`/`public` non-view functions, `fallback`/`receive`, hooks and callbacks (`onERC721Received`, flash-loan callbacks, bridge message handlers), initializers, and upgrade functions. Exclude view/pure functions.

### 4. Classify access

- **Public (unrestricted)** — any address can call.
- **Role-restricted** — owner, admin, governance, guardian, minter, pauser, keeper, relayer; record the exact check (`onlyRole(X)`, `require(msg.sender == owner)`).
- **Contract-only** — callable by specific contracts (callbacks, internal integrations); a check against a configurable address is "restricted — review required."
- **Review required** — ambiguous or dynamic checks.

Treat `msg.sender != tx.origin` as a call-path condition, not authentication. A callback without a caller check is public.

### 5. Flag anomalies

Public functions that mint, burn, transfer funds, set prices/oracles, pause, upgrade, or initialize; initializers not protected against re-initialization; roles with no revocation path; callbacks trusting `msg.sender` implicitly.

### 6. Produce the report

A table per contract: function, signature, access class, exact restriction, state touched, and notes. Feed it into threat modeling and the detailed review.

## Rules

- Every state-changing externally callable function appears in the table.
- When unsure, classify as "review required," never as restricted.
- Callbacks and fallbacks are entry points.
- Record the exact restriction expression, not just the role name.
- Read-only functions are out of scope for this map.

## Examples

**Unprotected initializer:** `initialize(address _owner)` on an upgradeable implementation is public and the implementation was never initialized → anyone can become owner of the implementation contract. Flagged as critical anomaly.

**Callback trust:** `uniswapV3SwapCallback()` transfers tokens to `msg.sender` without verifying it is the expected pool → classified public; leads to a drain finding.

## Common Mistakes

- **Relying solely on tool output** and missing callbacks or dynamic checks.
- **Treating `tx.origin` checks as access control.**
- **Labelling configurable-address checks as safe** without reviewing who can set the address.
- **Forgetting inherited functions** from base contracts and libraries.

## When NOT to Use

- Finding vulnerabilities directly — this produces the map; use `review-smart-contract-security` or `apply-audit-context-building` next.
- Non-contract codebases — use `design-threat-model` for general attack surface analysis.
- Gas optimization or code-quality review.
