---
name: cryptoapis-api
description: Wire Crypto APIs into application code (server, backend, worker, dApp, script) using an API key against the REST API at rest.cryptoapis.io — blockchain data, transactions, fees, AML screening, HD wallets, webhooks and market data across 19 blockchains. Preferred path for code that ships and runs outside this session. Requires `$CRYPTOAPIS_API_KEY`. For live agent work in this session use `cryptoapis-cli` (preferred) or `cryptoapis-mcp`.
license: MIT
compatibility: Requires network access and a Crypto APIs API key. Language-agnostic — the API is HTTP + JSON.
metadata:
  author: CryptoAPIs-io
  version: "1.0"
---
# Crypto APIs REST API

Reference for wiring Crypto APIs into application code. Base URL:

```
https://rest.cryptoapis.io
```

## The spec is the source of truth

**[developers.cryptoapis.io/openapi.json](https://developers.cryptoapis.io/openapi.json)** is authoritative —
143 paths across 47 tags, currently version `2024-12-12`. This skill covers the shape and the traps;
the spec covers every path, parameter and response.

Fetch it and generate a client rather than hand-writing paths. That eliminates the two most common
classes of bug here: a deprecated path returning `410`, and a wrong chain-family segment returning `404`.

## When to use this skill

Use `cryptoapis-api` when:

- The code being written **runs outside this agent session** — a server, worker, dApp, script or scheduled job
- An API key exists, or the user is willing to create one at [app.cryptoapis.io/api-keys](https://app.cryptoapis.io/api-keys)

## When to use a different skill

| Situation | Use this skill instead |
| --- | --- |
| One-off query or check, in this session, CLI installed | `cryptoapis-cli` |
| One-off query, MCP wired into the client, no CLI | `cryptoapis-mcp` |

Do **not** shell out to the CLI from application code. Call the API directly.

## Authentication

One header on every request:

```
x-api-key: <your key>
```

Missing it returns `401` with `missing_api_key`. There is no OAuth flow and no bearer token for this surface.

**The dashboard API is a different host with different auth.** `app.cryptoapis.io` handles accounts and API-key management and uses a JWT, not `x-api-key`. Do not mix them.

## API versioning — read this before debugging a 410

Responses carry an `apiVersion` (currently `2024-12-12`). **Endpoint paths changed between versions.** An older path returns:

```
410 Gone — endpoint_deprecated
```

...not a 404, which makes it easy to misread as an outage. Two ways forward:

- **Migrate** to the current path — check [developers.cryptoapis.io/openapi.json](https://developers.cryptoapis.io/openapi.json), which is the authoritative source
- **Pin temporarily** by sending the deprecated version's `x-api-version` header, valid until that version's sunset date

Generating client code from the OpenAPI spec avoids this class of bug entirely.

## Response envelope

Every response, success or error, is wrapped:

```jsonc
// success
{
  "apiVersion": "2024-12-12",
  "requestId": "6a88...",
  "data": { "item": { /* ... */ } },      // or "items": [ ... ]
  "creditsConsumed": 30,
  "creditsAvailable": 1552576194
}

// error
{
  "apiVersion": "2024-12-12",
  "requestId": "6a88...",
  "error": { "code": "missing_api_key", "message": "..." }
}
```

Three consequences for client code:

1. **Unwrap `data.item` or `data.items`** — never read `data` directly
2. **Log `requestId`** on failures; support needs it and it is the fastest route to a diagnosis
3. **Read `creditsConsumed`** if you care about cost — it is per-response, not estimated

## Path shape

Paths are grouped by **chain family**, not one generic path per action:

```
/addresses-latest/evm/{blockchain}/{network}/{address}/balance
/addresses-latest/utxo/{blockchain}/{network}/{address}/balance
/addresses-latest/solana/{network}/{address}/balance
/addresses-latest/xrp/{network}/{address}/balance
/addresses-latest/kaspa/{network}/{address}/balance
```

**Note the asymmetry.** EVM and UTXO take a `{blockchain}` segment because they cover many chains;
Solana, XRP and Kaspa do not, because each is one chain. Assuming a uniform shape produces 404s.

The same split runs through `/prepare-transactions`, where Tron has its own branch under the EVM
family (`/prepare-transactions/evm/tron/{network}/trc20-tokens`) rather than sharing the generic EVM
paths. Check the spec rather than pattern-matching from one example.

The top-level groups, with path counts from the spec:

| Group | Paths | |
| --- | --- | --- |
| `/hd-wallets` | 24 | xPub/yPub/zPub derivation, addresses, UTXOs, sync |
| `/blocks` | 18 | blocks by height or hash, latest mined |
| `/blockchain-fees` | 18 | recommendations and gas/compute-unit estimation |
| `/addresses-latest` | 16 | balances, transactions, transfers, nonces |
| `/prepare-transactions` | 14 | unsigned transaction building |
| `/addresses-historical` | 13 | full history, plus the sync-management endpoints |
| `/blockchain-events` | 11 | webhook subscriptions |
| `/transactions` | 9 | transaction details, logs, internals |
| `/utils` | 9 | address validation, raw-transaction decoding |
| `/market-data` | 5 | exchange rates, asset metadata |
| `/aml` | 2 | address and transaction risk screening |
| `/contracts` | 2 | token contract details |
| `/simulate-transactions` | 1 | dry-run an EVM transaction |
| `/broadcast-transactions` | 1 | submit a signed transaction |

Working example:

```bash
curl -H "x-api-key: $CRYPTOAPIS_API_KEY" \
  "https://rest.cryptoapis.io/addresses-latest/evm/ethereum/mainnet/0xd8dA.../balance"
```

```json
{"data":{"item":{"confirmedBalance":{"amount":"6.640156373937894386","unit":"ETH"}}}}
```

## Data tiers — latest vs history

| Surface | Covers | Requires |
| --- | --- | --- |
| `/addresses-latest/...` | roughly the last 14 days | nothing |
| `/addresses-historical/...` | full history | the address to be **synced first** |

Syncing is an explicit action, and querying history for an unsynced address returns an error rather than an empty list. In application code, sync on first use and handle the not-synced error rather than assuming an empty result means no activity.

## Sending transactions — non-custodial by design

The API never holds private keys. The flow is three steps:

1. **Prepare** — `POST` to the relevant `prepare-transactions` endpoint, which returns an unsigned transaction
2. **Sign** — locally, in your own process, with [`@cryptoapis-io/offline-signer`](https://www.npmjs.com/package/@cryptoapis-io/offline-signer)
3. **Broadcast** — `POST` the signed payload to the broadcast endpoint

Never transmit a private key to the API. There is no endpoint that accepts one, and any code that appears to need it has taken a wrong turn.

## Webhooks

Blockchain-events endpoints register callback URLs for on-chain activity. Two things to build in from the start:

- **Verify the signature** on every incoming callback before acting on it — an unauthenticated endpoint accepting balance-change notifications is an obvious abuse target
- **Be idempotent** — deliveries can repeat. Key on the transaction identifier, not on receipt order

## Credits and rate limits

Cost varies by endpoint and by chain — an EVM balance is 30 credits, a UTXO fee recommendation 160, AML screening materially more. `creditsConsumed` on each response is the ground truth.

Responses also carry throughput usage. For batch work, prefer:

- Pagination over many single-item calls where a list endpoint exists
- Webhooks over polling for state changes — cheaper and lower latency
- Caching anything that does not change per request, such as asset metadata

## Errors worth handling explicitly

Endpoints document `400`, `401`, `402`, `403`, `409`, `415`, `422`, `429` and `500`. The ones that
need distinct handling rather than a generic retry:

| Status | Meaning |
| --- | --- |
| `401` `missing_api_key` | no `x-api-key` header |
| **`402`** | **out of credits** — a billing state, not a transient failure. Retrying makes it worse; surface it to the operator |
| `403` | key lacks access to that endpoint or blockchain |
| `410` `endpoint_deprecated` | old API version — migrate the path, or pin `x-api-version` |
| `422` | validation — usually a malformed address or a chain/network mismatch |
| **`429`** | **throughput exceeded** — back off exponentially; this is the one worth a retry policy |

Always log `requestId` alongside the code.
