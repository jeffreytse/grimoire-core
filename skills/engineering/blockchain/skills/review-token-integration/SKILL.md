---
name: review-token-integration
description: Use when a smart contract protocol accepts, holds, or transfers external ERC20 or ERC721 tokens — vaults, DEXes, lending markets, bridges, staking — or when issuing a new token, and the code assumes every token behaves like the textbook standard.
source: EIP-20 and EIP-721 specifications; Trail of Bits, "Building Secure Contracts" token integration checklist (secure-contracts.com); d-xo, "Weird ERC20 Tokens" (github.com/d-xo/weird-erc20); OpenZeppelin SafeERC20 documentation; trailofbits/skills token-integration-analyzer (CC-BY-SA-4.0)
tags: [erc20, erc721, token-integration, weird-tokens, defi-security, smart-contracts]
related: [review-smart-contract-security, prevent-reentrancy, audit-state-changing-entry-points, design-oracle-security, apply-smart-contract-access-control]
---

# Review Token Integration

Check how the protocol handles tokens that deviate from the standard — missing return values, fees on transfer, rebasing balances, hooks, blocklists, unusual decimals — and either defend against each behavior or explicitly exclude such tokens.

## Why This Is Best Practice

**Adopted by:** Trail of Bits' token integration checklist is a standard pre-audit artifact; the community-maintained "Weird ERC20" catalog documents real tokens with non-standard behavior; OpenZeppelin's `SafeERC20` exists specifically to handle tokens like USDT that return nothing from `transfer`.
**Impact:** Non-standard tokens have caused repeated losses: ERC777 hooks enabling reentrancy (e.g., the 2020 imBTC/Uniswap V1 and Lendf.me incidents), fee-on-transfer tokens breaking accounting, and rebasing tokens desynchronizing internal balances.
**Why best:** EIP-20 leaves key behaviors loosely specified and many deployed tokens predate or ignore it. Assuming compliance is the bug; enumerating deviations converts implicit assumptions into explicit defenses or documented exclusions.

Sources: EIP-20; EIP-721; Trail of Bits token integration checklist; d-xo/weird-erc20; OpenZeppelin SafeERC20; trailofbits/skills token-integration-analyzer

## Steps

### 1. Establish context

Is this a token implementation, an integration with arbitrary tokens, or an integration with a fixed allowlist? Which chains and standards?

### 2. Check standard conformance

ERC20: `transfer`/`transferFrom`/`approve` return values, `decimals`/`name`/`symbol` types, approval race. ERC721: transfer to zero address, `safeTransferFrom` receiver checks, approval clearing on transfer, immutable token IDs. Use automated conformance checkers where available (e.g., `slither-check-erc`).

### 3. Walk the weird-token patterns

For each, decide: handled, excluded by allowlist, or vulnerable.
- Missing return values (USDT) / returning `false` instead of reverting
- Fee on transfer; transfer less than amount
- Balance changes outside transfers (rebasing, yield-bearing)
- Reentrant hooks (ERC777, ERC721 `onERC721Received`)
- Upgradeable tokens; pausable tokens; blocklists (USDC, USDT)
- Flash-mintable supply
- Approval quirks: must approve 0 first, revert on large approvals, revert on zero-value transfer/approval
- Low (2, 6) or high (24) decimals
- Multiple addresses for one token; non-string metadata; native-currency ERC20 representations

### 4. Check integration defenses

`SafeERC20` (or equivalent) for all calls; balance-before/after accounting instead of trusting `amount`; checks-effects-interactions and reentrancy guards around token calls; decimals normalization; token allowlist where arbitrary tokens are not needed.

### 5. Review owner privileges of the token itself

Minting, pausing, blocklisting, upgradeability — and who controls them. Centralized token powers become protocol risks.

### 6. Report

Checklist with verdict per item, evidence (file/line), and prioritized recommendations.

## Rules

- Never assume a token is standard-compliant.
- Use safe-transfer wrappers for every token call.
- Account using actual balance deltas, not requested amounts.
- Treat every token transfer as a potential reentrancy point.
- If a token behavior is unsupported, enforce exclusion on-chain (allowlist), not only in docs.

## Examples

**Fee-on-transfer:** Vault credits `deposit(amount)` with `amount`, but a 2% fee token delivers 98% → last withdrawers cannot exit. Fix: credit `balanceAfter - balanceBefore`.

**Missing return:** `require(token.transfer(to, amt))` reverts for USDT because it returns nothing → use `SafeERC20.safeTransfer`.

**Rebasing:** Lending pool caches `balances[user]` for stETH-like tokens; positive rebases accumulate unaccounted → use share-based wrappers (e.g., wstETH) or exclude.

## Common Mistakes

- **Trusting `amount` parameters** for accounting.
- **Checking only ERC777 for hooks** — ERC721/1155 receivers are hooks too.
- **Hard-coding 18 decimals.**
- **"We only list blue-chip tokens"** without enforcing an allowlist in code.

## When NOT to Use

- Contracts that never interact with external tokens.
- Full protocol audits — this is one input; use `review-smart-contract-security` for the rest.
- Token economics or market analysis without code review.
