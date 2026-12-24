---
name: cryptoapis-mcp
description: Use Crypto APIs through MCP tool calls — blockchain data, transactions, fees, AML screening, the `kyt` tool (hosted name `aml__kyt`; transfer and withdrawal checks, source-of-funds traces — 2 checks for check-transfer and check-withdrawal-attempt, 5 for get-source-of-funds, all other actions free), HD wallets, market data and transaction signing across 19 blockchains. Use when an MCP client (Claude Code, Claude Desktop, Cursor, n8n) is wired to a Crypto APIs MCP server, or when the client can reach the hosted server at https://ai.cryptoapis.io/mcp. For terminal work where the CLI is installed, `cryptoapis-cli` is preferred. For wiring Crypto APIs into application code that ships, use `cryptoapis-api`.
license: MIT
compatibility: Requires an MCP-compatible client and a Crypto APIs API key. The hosted server needs network access only; local servers need Node.js >= 20.
metadata:
  author: CryptoAPIs-io
  version: "1.0"
---
# Crypto APIs MCP

Tools across 14 domains, reachable either from a hosted HTTP server or as locally-installed packages.

## When to use this skill

Use `cryptoapis-mcp` when:

- MCP is already wired into the client, **and** the Crypto APIs CLI is not installed, or
- The client is HTTP-only (n8n, a custom agent) and cannot run a local binary

Tool calls return structured results directly to the model, with no shell parsing in between. That is the advantage over the CLI; the disadvantage is that per-call cost (credits, or checks for AML) is less visible, so read **Cost** below.

## When to use a different skill

| Situation | Use this skill instead |
| --- | --- |
| A terminal is available and the CLI is installed | `cryptoapis-cli` — preferred for live work |
| Writing application code that runs outside this session | `cryptoapis-api` |

## Two ways to connect

### Hosted (no installation)

Official remote server, HTTP Streamable transport, multi-tenant:

```
https://ai.cryptoapis.io/mcp
```

Authenticate by sending the API key as an **`x-api-key` header on every request**. There is no OAuth flow and no per-session login — a missing header is the most common cause of unexplained 404s and empty tool lists.

In Claude Code:

```bash
claude mcp add --transport http cryptoapis https://ai.cryptoapis.io/mcp \
  --header "x-api-key: $CRYPTOAPIS_API_KEY"
```

Use this for n8n, custom agents, or any client that cannot run a local process.

### Local (per-domain packages)

Each domain ships as its own npm package, so a client can load only what it needs:

```bash
npx @cryptoapis-io/mcp-address-latest --api-key YOUR_API_KEY
```

Or install the meta-package for all of them:

```bash
npm install @cryptoapis-io/mcp
```

Local servers are worth it when the client should expose a **narrow** tool surface — loading every domain is a lot of context to hand a model that only needs balances.

## The tool domains

| Domain | What it covers |
| --- | --- |
| `address_latest` | balances, recent transactions, token transfers, nonces (last 14 days) |
| `address_history` | full history — **requires the address to be synced first** |
| `transactions_data` | transaction details, logs, internal transactions, raw data |
| `block_data` | blocks by height or hash, latest mined |
| `blockchain_fees` | fee recommendations and gas/compute-unit estimation |
| `prepare_transactions` | unsigned transaction building, 7 chain families |
| `broadcast` | submit a signed transaction |
| `hd_wallet` | xPub/yPub/zPub derivation, addresses, UTXOs |
| `blockchain_events` | webhook subscriptions |
| `aml` | address and transaction risk screening (`aml` tool), and Know Your Transaction — transfer and withdrawal checks, source-of-funds traces, rules, alerts, webhook, customers (`kyt` tool, hosted name `aml__kyt`; check-transfer and check-withdrawal-attempt 2 checks, get-source-of-funds 5, all other actions free) — both ship in `@cryptoapis-io/mcp-aml` (0.5.0+), call `https://aml.cryptoapis.io`, billed in checks, not credits |
| `contracts` | token contract details |
| `market_data` | exchange rates, asset metadata |
| `simulate` | dry-run an EVM transaction without broadcasting |
| `utils` | address validation, raw-transaction decoding |

Each domain exposes several tools, usually one per action. Call `tools/list` for the exact names in the connected server — they differ slightly between the hosted server and local packages.

## Rules that prevent wasted calls

**Query the right tier.** `address_latest` covers roughly the last 14 days. Older data needs `address_history`, and that requires syncing the address first via the address-management tool. Calling history on an unsynced address returns an error, not an empty result.

**Match the tool family to the chain.** Tools are grouped by chain family, not one generic tool per action — `evm_*`, `utxo_*`, `solana_*`, `xrp_*`, `kaspa_*`. Passing `bitcoin` to an EVM tool fails; there is no automatic routing.

**Pass `network` explicitly.** Most chains have mainnet and testnets. Omitting it does not reliably default to mainnet.

**`system_info` is free.** It makes no API call and consumes no credits — use it to check supported blockchains, error codes, credit costs, callback behaviour and rate limits before guessing.

## Signing

Signing tools take a private key as a parameter. In an MCP context that key passes through the client and appears in tool-call transcripts and logs.

Prefer the non-custodial flow:

```
prepare (MCP) → sign locally (@cryptoapis-io/offline-signer) → broadcast (MCP)
```

`@cryptoapis-io/mcp-signer` exists for cases where signing genuinely must happen in-session. Treat it as the exception, and never pass a key belonging to a real, funded account into a tool call you would not want written to a log.

## Cost

Every underlying Blockchain API endpoint consumes credits, and the cost varies sharply by chain and action. The `aml` and `kyt` tools are billed separately, in **checks** from the AML host (`CRYPTOAPIS_AML_BASE_URL` overrides the default `https://aml.cryptoapis.io`) — not credits.

The `kyt` tool's 23 actions are `list-risk-categories`, `check-transfer`, `get-transfer`, `list-transfers`, `check-withdrawal-attempt`, `get-withdrawal-attempt`, `list-withdrawal-attempts`, `get-source-of-funds`, `get-source-of-funds-result`, `list-rules`, `create-rule`, `update-rule`, `delete-rule`, `list-alerts`, `get-alert`, `update-alert`, `create-webhook`, `get-webhook`, `update-webhook`, `delete-webhook`, `get-customer`, `list-customers` and `delete-customer-data`. Of these, `check-transfer` and `check-withdrawal-attempt` each cost 2 checks per call, `get-source-of-funds` (the source-of-funds trace) costs 5 checks per call, and the other 20 actions (reading back a transfer/withdrawal attempt, rules, alerts, the webhook, customers) are free. An alert raised during a check is included in that check; an alert raised later costs 1 check when it is sent to the webhook.

Because MCP tool results do not always surface the credit figure as prominently as the CLI does, **check `system_info` credits, or for the `aml`/`kyt` tools the checks per action in their description, before running either in a loop**, and confirm the volume with the user first.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| 404 from `ai.cryptoapis.io/mcp` on a plain GET | expected — the endpoint speaks HTTP Streamable MCP and requires POST |
| Empty tool list, or auth errors | missing `x-api-key` header on the request |
| Tool not found | wrong chain family, or that domain's server is not loaded in this client |
| "not synced" error on a history query | sync the address first, then retry |
