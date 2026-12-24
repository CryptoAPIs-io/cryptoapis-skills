---
name: cryptoapis-cli
description: Run Crypto APIs blockchain commands from the terminal in this session — balances, transactions, blocks, fee estimates, AML screening, unsigned transaction building and broadcast across 19 blockchains. Preferred path for live agent work (one-off queries, checking state, local automation) when the CLI is installed. Requires `$CRYPTOAPIS_API_KEY` for blockchain commands. For wiring Crypto APIs into application code that ships, use `cryptoapis-api`. If MCP is already wired into the client and the CLI is not installed, use `cryptoapis-mcp`.
license: MIT
compatibility: Requires Node.js >= 20 and network access. `$CRYPTOAPIS_API_KEY` for blockchain commands; a separate CLI token for account commands. Works across Claude Code, Cursor, Codex, Claude Desktop and any shell.
metadata:
  author: CryptoAPIs-io
  version: "1.0"
---
# Crypto APIs CLI

Live blockchain access from the shell: 47 commands across 19 blockchains, each reporting the credits it consumed.

## When to use this skill

Use `cryptoapis-cli` when **all** of the following are true:

- The work happens **in this session** — a one-off query, checking on-chain state, inspecting a transaction, estimating a fee, local automation
- The CLI is installed, or can be installed now
- The result is for the user or for the agent's own reasoning, not code being shipped

This is the **preferred path for live agent work**, because the CLI validates the action and blockchain before spending a request, and reports credit cost on every response.

## When to use a different skill

| Situation | Use this skill instead |
| --- | --- |
| MCP is already wired into the client and the CLI is **not** installed | `cryptoapis-mcp` |
| Writing application code that runs outside this session | `cryptoapis-api` |
| Signing a transaction with a private key | Neither — see **Signing** below |

Do **not** embed CLI invocations in shipped application code. Call the REST API directly instead (`cryptoapis-api`).

## Install

```bash
npm i -g @cryptoapis-io/cli
```

Verify:

```bash
cryptoapis --version
```

## Two credentials — do not confuse them

This is the single most common mistake, and the errors it produces are unhelpful.

| Credential | Env var | Used by | Where it comes from |
| --- | --- | --- | --- |
| **API key** | `CRYPTOAPIS_API_KEY` | the 47 blockchain commands | dashboard → API-keys page |
| **CLI token** | `CRYPTOAPIS_TOKEN` | `keys`, `auth`, `whoami` | dashboard → "Generate CLI token" |

They are not interchangeable. An API key in `CRYPTOAPIS_TOKEN` fails; a CLI token in `CRYPTOAPIS_API_KEY` fails.

```bash
export CRYPTOAPIS_API_KEY=<key>          # blockchain commands
cryptoapis auth token                     # stores a CLI token, prompted or piped
```

Both are stored at `~/.config/cryptoapis/config.json` with `0600` permissions.

**Never pass credentials as flags.** `--api-key` exists but appears in shell history and `ps` output; the token and password are not accepted as flags at all.

**Password sign-in (`cryptoapis login`) is not yet available for production accounts** — the login endpoint is reCAPTCHA-protected, and a browser-handoff sign-in is on the roadmap. Generate a CLI token in the dashboard instead. The command works today against non-production hosts.

## Bootstrap — read the manifest first

Before composing any command, read the machine-readable manifest:

```bash
cryptoapis agent-prompt --json
```

It emits every command, its actions, its flags with types and accepted values, and its credit cost. **Reading it removes all guesswork about flag names and enum values** — which is the difference between one correct call and several failed ones that still burn credits.

## Execution rules

- Result JSON on **stdout**, diagnostics on **stderr** — safe to pipe into `jq`
- Exit `0` success, `1` user or API error, `2` usage error
- camelCase schema fields become kebab-case flags: `fromAddress` → `--from-address`
- Arrays are comma-separated: `--private-keys a,b` — never repeated flags
- `--json` emits compact single-line JSON; default is pretty-printed
- `--no-interactive` makes anything that would prompt fail with a usage error instead — **use this in automation**

## Command shape

```
cryptoapis <command> <action> [--flags]
```

Most commands take an action. `cryptoapis list` prints all 47; `agent-prompt --json` gives their actions.

### Reading chain state

```bash
# EVM balance
cryptoapis evm-address-latest get-balance \
  --blockchain ethereum --network mainnet --address 0x...

# UTXO balance
cryptoapis utxo-address-latest get-balance \
  --blockchain bitcoin --network mainnet --address bc1...

# Transaction details
cryptoapis transactions-data-evm get-transaction-details \
  --blockchain ethereum --network mainnet --transaction-hash 0x...
```

**`*-address-latest` covers the last 14 days.** For older history use `*-address-history`, which requires the address to be **synced first**:

```bash
cryptoapis manage-address sync --blockchain ethereum --network mainnet --address 0x...
cryptoapis evm-address-history list-transactions --blockchain ethereum --network mainnet --address 0x...
```

Querying history for an unsynced address returns an error, not an empty result. That ordering catches people out.

### Fees

```bash
cryptoapis blockchain-fees-evm get-fee-recommendations --blockchain ethereum --network mainnet
cryptoapis blockchain-fees-utxo get-fee-recommendations --blockchain bitcoin --network mainnet
```

Fee commands are per chain family — EVM, UTXO, Solana, Tezos and XRP each have their own.

### AML screening

```bash
cryptoapis aml verify-address --address 0x...
cryptoapis aml screen-transaction --blockchain ethereum --transaction-hash 0x...
```

`verify-address` takes **only** `--address` — no `--blockchain` or `--network`. `screen-transaction` takes `--blockchain` and `--transaction-hash`. **AML costs materially more credits than other endpoints**: `verify-address` costs 200,000 credits and `screen-transaction` costs 500,000 credits per call (per the 0.1.1 manifest) — check the manifest before running either in a loop.

**KYT (transfer checks, withdrawal checks, source-of-funds traces) is not in the CLI.** Use the `cryptoapis-api` skill for the REST endpoints, or the `cryptoapis-mcp` skill's `kyt` tool.

### Market data

```bash
cryptoapis market-data-exchange-rates get-exchange-rate-by-asset-symbols \
  --from-asset-symbol BTC --to-asset-symbol USD
```

### Account management

Needs a CLI token, not an API key.

```bash
cryptoapis keys list
cryptoapis keys create "my-agent"
cryptoapis keys reveal <apiKeyId>
cryptoapis keys use <apiKeyId>       # reveal and store for blockchain commands
cryptoapis auth revoke               # revokes EVERY CLI token on the account
```

`auth revoke` is **account-wide** — one counter per account, not per token — so it also kills tokens held by colleagues and CI jobs. It prompts unless `--yes`.

## Sending a transaction — prepare, sign, broadcast

The CLI **never signs**. Signing takes a private key, and argv is visible in shell history, `ps` output and CI logs, so the six signing tools are deliberately excluded.

```
prepare (this CLI) → sign (@cryptoapis-io/offline-signer) → broadcast (this CLI)
```

```bash
# 1. build the unsigned transaction
cryptoapis prepare-transactions-evm prepare-transaction-from-address \
  --blockchain ethereum --network mainnet --from-address 0x... --to-address 0x... --amount 0.01

# 2. sign locally with @cryptoapis-io/offline-signer — the key stays in your process

# 3. broadcast
cryptoapis broadcast-signed-transaction --blockchain ethereum --network mainnet --signed-transaction-hex 0x...
```

`prepare-transactions-*` exists for EVM, UTXO, Solana, Tezos, Tron, XRP and Kaspa, including token and NFT transfers.

If asked to sign with the CLI, **do not look for a hidden flag** — say the tool excludes it by design and point at `offline-signer`.

## Reading errors

| Symptom | Cause |
| --- | --- |
| `401` on a blockchain command | missing or wrong `CRYPTOAPIS_API_KEY` |
| "No credentials" on `keys`/`auth` | no CLI token — run `cryptoapis auth token` |
| "This token is no longer valid" | CLI tokens were revoked account-wide; mint a new one |
| `recaptcha_verification_failed` | `cryptoapis login` against production — use a CLI token |
| usage error, exit `2` | bad action or flag — re-read `agent-prompt --json` |

API errors carry the upstream `requestId`; quote it when escalating to support.

## Cost discipline

Every response reports `creditsConsumed` and `creditsAvailable`. Costs differ sharply by endpoint and by chain — an EVM balance is 30 credits, a UTXO fee recommendation is 160, AML is higher still.

Before looping over many addresses, check the per-action cost in the manifest and confirm the volume with the user. `system-info` is free — it makes no API call at all.
