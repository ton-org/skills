---
name: ton-omniston-risk-guard
description: >
  Validates STON.fi Omniston RFQ quotes, audits TON Jetton mint/admin/honeypot authority,
  and checks constant-product pool depth before signing a swap transaction. Use this skill
  before executing any TON DEX swap, verifying an Omniston quote, checking slippage or
  price impact on STON.fi pools, or auditing whether a TON Jetton contract is safe to trade.
license: MIT
compatibility: Requires Node.js >= 20 and the ton-omniston-ai-guard MCP server (npx -y github:xgbtxy/ton-omniston-ai-guard)
metadata:
  author: xgbtxy
  version: "1.1.1"
---

# TON Omniston Risk Guard

Run deterministic pre-signature risk checks on TON Jettons, STON.fi liquidity pools, `@ston-fi/omniston-sdk` RFQ quotes, and STON.fi vs. swap.coffee cross-aggregator routes before calling `send_raw_transaction` (see the `ton-swap` skill).

## MCP Server Setup

Published on the Official MCP Registry as `io.github.xgbtxy/ton-omniston-ai-guard` (zero external dependencies, Node.js >= 20 ESM stdio server).

Add to your MCP client configuration:

```json
{
  "mcpServers": {
    "ton-omniston-ai-guard": {
      "command": "npx",
      "args": ["-y", "github:xgbtxy/ton-omniston-ai-guard"]
    }
  }
}
```

## MCP Tools

| Tool | Required Params | Optional Params | Purpose |
| ---- | --------------- | --------------- | ------- |
| `ton_jetton_risk_audit` | `token` (symbol or `EQ...` master address) | — | Checks `mintable` flag, active admin authority, blacklist/deprecation flags, and DEX vs. oracle price divergence |
| `stonfi_pool_depth_scan` | — | `token`, `tradeUsd`, `sortBy`, `limit` | Scans STON.fi pools by token or ranks top pools by TVL, 24h volume, or constant-product price impact (bps) |
| `omniston_quote_guard` | `quote` (`@ston-fi/omniston-sdk` RFQ Quote object) | `slippageBps` | Returns a deterministic `SAFE` / `WARN` / `BLOCK` verdict, `allowSignature` boolean, reasons, and canonical SHA-256 audit receipt |
| `ton_swap_redline_check` | `offerToken`, `askToken`, `amountUsd` | `slippageBps` | End-to-end pre-swap check combining both Jetton audits and STON.fi pool depth |
| `compare_ton_aggregators` | `offerToken`, `askToken`, `amountIn` | `slippageBps` | Cross-compares STON.fi Omniston vs. `swap.coffee /v1/route` + TokensDB v3 (multi-hop fulfillment, intermediate-hop blacklists, price impact & spread delta) with deterministic `ALLOW` / `CAUTION` / `BLOCK` verdict and SHA-256 receipt |

## When to Use

- Before signing any swap returned by `get_swap_quote` in `wallets/ton-swap`
- When an agent receives an `@ston-fi/omniston-sdk` RFQ `Quote` and must decide whether `allowSignature` is safe
- When a user asks to trade an unfamiliar TON Jetton (`EQ...` contract address or meme/long-tail ticker) and needs a honeypot / mint-authority check
- When sizing a larger TON DEX trade and estimating constant-product price impact against STON.fi pool TVL

## Workflow

### Pre-Signature Swap Guardrail (Pairs with `ton-swap`)

1. Audit both legs first with `ton_jetton_risk_audit` (or run `ton_swap_redline_check` with `offerToken`, `askToken`, `amountUsd`, and `slippageBps`).
2. If you have an `@ston-fi/omniston-sdk` RFQ quote object (`bidAssetAddress`, `askAssetAddress`, `bidUnits`, `askUnits`, `protocolFeeUnits`, `referrerFeeUnits`, `quoteTimestamp`, `tradeStartDeadline`), pass it to `omniston_quote_guard`.
3. Inspect the returned verdict:
   - `SAFE` (`allowSignature: true`) — proceed to `emulate_transaction` and user confirmation in `ton-swap`.
   - `WARN` (`allowSignature: true`) — surface the warning reasons explicitly to the user before requesting confirmation.
   - `BLOCK` (`allowSignature: false`) — **do not sign or broadcast**; report the exact blocking reasons and SHA-256 receipt hash to the user.
4. For cross-aggregator verification, call `compare_ton_aggregators` to cross-check STON.fi vs. `swap.coffee /v1/route` + TokensDB v3 (catching multi-hop intermediate blacklisted Jettons, extreme price impact, or abnormal cross-aggregator spread).
5. For large orders, call `stonfi_pool_depth_scan` with `token` and `tradeUsd` to check whether splitting the trade reduces constant-product price impact.

## Guardrail Thresholds

| Check | `WARN` Threshold | `BLOCK` Threshold |
| ----- | ---------------- | ----------------- |
| Slippage tolerance | `> 150 bps` | `> 300 bps` |
| Route spread vs. reference mid | `> 80 bps` | `> 250 bps` |
| Pool TVL / price impact | `< $25k` TVL or `> 100 bps` impact | `< $5k` TVL, `> 350 bps` impact, or `> 15%` of pool TVL |
| Jetton authority | Verified issuer with active mint (e.g. canonical USDt / tsTON noted explicitly) | Blacklisted, deprecated, or unverified `mintable=true` with active admin |
| Quote freshness | — | Expired `tradeStartDeadline` or quote age `> 300s` |

## Gotchas

- Canonical bridged/wrapped assets such as Tether USDt (`EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs`) and liquid-staking Jettons (`tsTON`) legitimately have `mintable=true`; `ton_jetton_risk_audit` whitelists canonical issuers while still flagging unverified mintable contracts.
- Always pair `omniston_quote_guard` with `emulate_transaction` (from `wallets/ton-swap`) before calling `send_raw_transaction` — static/market guardrails catch bad quotes and risky Jettons, while emulation verifies on-chain balance deltas and gas fees.
- Do not bypass a `BLOCK` verdict automatically; require explicit user acknowledgment and a fresh quote if conditions change.
