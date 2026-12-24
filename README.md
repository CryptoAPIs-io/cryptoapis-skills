# Crypto APIs Skills

Agent Skills for [Crypto APIs](https://cryptoapis.io/) — for **live agent work** in the current
session (queries, checking chain state, local automation) and for **wiring Crypto APIs into
application code** that ships.

Skills are instructions, not executables. They teach an assistant how the API is meant to be used, so
it writes a correct call the first time instead of burning credits discovering the shape by trial.

## Decision tree

Two questions:

```mermaid
flowchart TD
    Start(["Use Crypto APIs"]) --> Q1{"Live agent work<br/>or app code?"}

    Q1 -->|"Live work<br/>queries, checks, automation<br/>in this session"| Q2{"Local setup?"}
    Q1 -->|"App code<br/>that ships and runs<br/>outside this session"| API["<b>cryptoapis-api</b><br/>REST + API key"]

    Q2 -->|"CLI installed<br/>(or installable)"| CLI["<b>cryptoapis-cli</b><br/>preferred for live work"]
    Q2 -->|"Only MCP wired in,<br/>no CLI"| MCP["<b>cryptoapis-mcp</b><br/>hosted or local"]
```

### 1. Live agent work, or app code?

**Live work** — a one-off balance check, inspecting a transaction, estimating a fee, local
automation. The result is for the user or the agent's own reasoning, and nothing ships.

**App code** — a server, worker, dApp, script or scheduled job that runs outside this session. Use
`cryptoapis-api` and call the REST API directly; never shell out to the CLI from shipped code.

### 2. For live work, route on what is installed

The CLI is **preferred over MCP**: it validates the action and blockchain before spending a request,
and reports the cost on every response (credits, for both the Blockchain API and AML). Reach for
MCP when the client is HTTP-only (n8n, a custom agent) or when no local binary can run.

## Skills

### `skills/cryptoapis-cli`

Live agent skill for `@cryptoapis-io/cli`. Maps 47 commands across 19 blockchains to
`cryptoapis <command> <action>` invocations with JSON on stdout.

- **Auth**: `CRYPTOAPIS_API_KEY` for blockchain commands; a separate CLI token for account commands
- **Setup**: `npm i -g @cryptoapis-io/cli`, then `export CRYPTOAPIS_API_KEY=<key>`
- **Entry point**: [`skills/cryptoapis-cli/SKILL.md`](skills/cryptoapis-cli/SKILL.md)

### `skills/cryptoapis-mcp`

Live agent skill for the Crypto APIs MCP servers — the hosted HTTP server at
`https://ai.cryptoapis.io/mcp`, or per-domain packages installed locally. Covers 14 domains, including
AML screening and the `kyt` tool (transfer and withdrawal checks, source-of-funds traces).

- **Auth**: `x-api-key` header on every request (hosted), or `--api-key` (local)
- **Setup**: `claude mcp add --transport http cryptoapis https://ai.cryptoapis.io/mcp --header "x-api-key: $CRYPTOAPIS_API_KEY"`
- **Entry point**: [`skills/cryptoapis-mcp/SKILL.md`](skills/cryptoapis-mcp/SKILL.md)

### `skills/cryptoapis-api`

App-integration skill for wiring Crypto APIs into code that ships, against `rest.cryptoapis.io` and
`aml.cryptoapis.io`. Covers the response envelope, chain-family path shape, data tiers, webhooks,
credits, AML checks, KYT (transfer and withdrawal checks, source-of-funds traces), and the error codes
worth handling distinctly.

- **Auth**: `x-api-key` header
- **Setup**: create a key at [app.cryptoapis.io/api-keys](https://app.cryptoapis.io/api-keys)
- **Entry point**: [`skills/cryptoapis-api/SKILL.md`](skills/cryptoapis-api/SKILL.md)

## Installation

### Install the CLI directly (recommended for live agent work)

```bash
npm i -g @cryptoapis-io/cli
export CRYPTOAPIS_API_KEY=<key>
```

### Install the skills bundle

```bash
npx skills add CryptoAPIs-io/cryptoapis-skills -y -g
```

Or copy a skill directory into your agent's skills folder — for Claude Code, `~/.claude/skills/`.

Each skill is self-contained: `SKILL.md` plus `LICENSE.txt`.

## What they cover

19 blockchains across the EVM, UTXO, Solana, XRP, Tron, Tezos and Kaspa families — balances and
history, transactions and blocks, fee estimation, unsigned transaction building, broadcast, HD
wallets/xPubs, webhooks and market data, billed in credits — plus, on its own host
`https://aml.cryptoapis.io` and billed in checks, AML address and transaction risk screening and KYT
(transfer and withdrawal checks, source-of-funds traces, rules, alerts, a webhook, customers).

## Two things every skill repeats, because they cause the most wasted calls

**Signing is deliberately excluded.** Private keys are never sent to the API and never passed on a
command line, where argv is visible in shell history, `ps` output and CI logs. Prepare the
transaction, sign it locally with
[`@cryptoapis-io/offline-signer`](https://www.npmjs.com/package/@cryptoapis-io/offline-signer), then
broadcast:

```
prepare → sign locally → broadcast
```

**Latest and historical are different surfaces.** `latest` covers roughly the last 14 days and needs
no setup. Full history requires the address to be **synced first** — querying an unsynced address
returns an error, not an empty result.

## Source of truth

[`developers.cryptoapis.io/openapi.json`](https://developers.cryptoapis.io/openapi.json) — 141
Blockchain API paths across 49 tags, plus the AML and KYT paths on the separate `aml.cryptoapis.io`
host, currently version `2024-12-12`. These skills cover the shape, the routing and the traps; the
spec covers every parameter and response. Generate a client from it rather than hand-writing paths.

## Official links

- [Developer docs](https://developers.cryptoapis.io/)
- [OpenAPI specification](https://developers.cryptoapis.io/openapi.json)
- [Create a free API key](https://app.cryptoapis.io/api-keys)
- [Crypto APIs CLI on npm](https://www.npmjs.com/package/@cryptoapis-io/cli)
- [MCP servers on npm](https://www.npmjs.com/package/@cryptoapis-io/mcp)
- [Hosted MCP server](https://ai.cryptoapis.io/mcp)
- [Offline signer](https://www.npmjs.com/package/@cryptoapis-io/offline-signer)

## License

MIT — see [LICENSE](LICENSE).
