# Crypto APIs Skills

Agent Skills for [Crypto APIs](https://cryptoapis.io/) — for **live agent work** in the current
session (queries, checking chain state, local automation) and for **wiring Crypto APIs into
application code** that ships.

Skills are instructions, not executables. They teach an assistant how the API is meant to be used, so
it writes a correct call the first time instead of burning credits discovering the shape by trial.

## Install

```bash
npx skills add CryptoAPIs-io/cryptoapis-skills -y -g
```

Or copy a skill directory into your agent's skills folder (for Claude Code, `~/.claude/skills/`).

## Which skill

Two questions:

```mermaid
flowchart TD
    Start(["Use Crypto APIs"]) --> Q1{"Live agent work<br/>or app code?"}

    Q1 -->|"Live work<br/>queries, checks, automation<br/>in this session"| Q2{"Local setup?"}
    Q1 -->|"App code<br/>that ships and runs<br/>outside this session"| API["<b>cryptoapis-api</b><br/>REST + API key"]

    Q2 -->|"CLI installed<br/>(or installable)"| CLI["<b>cryptoapis-cli</b><br/>preferred for live work"]
    Q2 -->|"Only MCP wired in,<br/>no CLI"| MCP["<b>cryptoapis-mcp</b><br/>60 tools, hosted or local"]
```

| Skill | For | Needs |
| --- | --- | --- |
| [`cryptoapis-cli`](skills/cryptoapis-cli/) | one-off queries, checking state, local automation | `@cryptoapis-io/cli` + API key |
| [`cryptoapis-mcp`](skills/cryptoapis-mcp/) | the same work through MCP tool calls | an MCP client + API key |
| [`cryptoapis-api`](skills/cryptoapis-api/) | servers, workers, dApps, scripts | API key |

The CLI is preferred over MCP for live work: it validates the action and blockchain before spending a
request, and reports credit cost on every response.

## What they cover

19 blockchains across EVM, UTXO, Solana, XRP, Tron, Tezos and Kaspa families — balances and history,
transactions and blocks, fee estimation, unsigned transaction building, broadcast, HD wallets/xPubs,
webhooks, AML screening and market data.

## Two things every skill repeats, because they cause the most wasted calls

**Signing is deliberately excluded.** Private keys are never sent to the API and never passed on a
command line. Prepare the transaction, sign it locally with
[`@cryptoapis-io/offline-signer`](https://www.npmjs.com/package/@cryptoapis-io/offline-signer), then
broadcast:

```
prepare → sign locally → broadcast
```

**Latest and historical are different surfaces.** `latest` covers roughly the last 14 days and needs
no setup. Full history requires the address to be **synced first** — querying an unsynced address
returns an error, not an empty result.

## Source of truth

[`developers.cryptoapis.io/openapi.json`](https://developers.cryptoapis.io/openapi.json) — 143 paths,
47 tags. These skills cover the shape, the routing and the traps; the spec covers every parameter and
response. Generate a client from it rather than hand-writing paths.

## License

MIT
