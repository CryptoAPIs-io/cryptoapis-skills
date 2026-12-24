---
name: cryptoapis-api
description: Wire Crypto APIs into application code (server, backend, worker, dApp, script) using an API key against the REST API at rest.cryptoapis.io — blockchain data, transactions, fees, HD wallets, webhooks and market data across 19 blockchains — and against the AML API at aml.cryptoapis.io for address and transaction risk screening plus KYT (check an incoming or outgoing transfer, check a withdrawal attempt before you send it, trace the source of funds behind an address), billed in checks. Preferred path for code that ships and runs independently. Requires `$CRYPTOAPIS_API_KEY`. For live, interactive agent work use `cryptoapis-cli` (preferred) or `cryptoapis-mcp`.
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
141 Blockchain API paths across 49 tags, currently version `2024-12-12`. This skill covers the shape
and the traps; the spec covers every path, parameter and response.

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

Every Blockchain API response, success or error, is wrapped (AML uses the same envelope without the credits fields):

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
3. **Read `creditsConsumed`** if you care about cost — it is per-response, not estimated. AML reports checks in the `X-Checks-*` response headers instead (see **AML** below)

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

## AML — a separate product on a separate host

AML screening is its own product on its own host, billed in **checks**, not credits:

```
https://aml.cryptoapis.io
```

Paths have **no `/aml` prefix**:

| Path | What it does | Cost |
| --- | --- | --- |
| `GET /addresses/{address}` | Verify Address | 1 check |
| `GET /exposure/{blockchain}/{address}` | Get Address Exposure | 1 check |
| `GET /exposure/{blockchain}/{address}/paths` | List Address Exposure Paths (cursor `startingAfter`, `limit`) | 0.5 check per page |
| `GET /transactions/{blockchain}/{transactionHash}` | Screen Transaction | 2 checks (every chain) |

Monitoring lives under the same host: `POST`/`GET /monitoring/addresses` (create/list), `GET`/`DELETE /monitoring/addresses/{referenceId}` (get/delete), and `POST /monitoring/addresses/{referenceId}/activate` or `.../deactivate`. Each monitoring callback costs 1 check.

Same `x-api-key` and `x-api-version` headers and the same response envelope as the REST API. Only answered calls (HTTP `200`) are charged, and checks come from the AML plan, then prepaid packs.

```bash
curl -H "x-api-key: $CRYPTOAPIS_API_KEY" \
  "https://aml.cryptoapis.io/addresses/0xd8dA..."
```

Checks consumed and remaining are reported in response headers, not in the body:

```
X-Checks-Consumed: 1
X-Checks-Available: 4999
```

`creditsConsumed` and `X-Credits-*` do not appear on AML responses — those are Blockchain API fields only.

## KYT

KYT (Know Your Transaction) is a second product on the same `https://aml.cryptoapis.io` host, with the
same `x-api-key` header, the same response envelope and the same `X-Checks-Consumed` /
`X-Checks-Available` headers as AML above. It checks individual transfers and withdrawal attempts for
risk, traces where the funds behind an address came from, and manages the rules, alerts, webhook and
customer data behind those checks.

**The spec's `servers` entry lists only `https://rest.cryptoapis.io`** — every KYT path (like every AML
path) is actually served by `https://aml.cryptoapis.io`, with no `/aml` prefix: send the `/kyt/...` paths
below to that host as-is. A client generated from the spec without overriding the server
will send KYT requests to the wrong host.

| Path | Method | What it does | Cost |
| --- | --- | --- | --- |
| `/kyt/{blockchain}/transfers` | POST | Check KYT Transfer | 2 checks |
| `/kyt/{blockchain}/withdrawal-attempts` | POST | Check KYT Withdrawal Attempt | 2 checks |
| `/kyt/{blockchain}/source-of-funds` | POST | Get Source of Funds (trace) | 5 checks |
| `/kyt/source-of-funds/{referenceId}` | GET | Get Source of Funds Result | free |
| `/kyt/categories` | GET | List KYT Risk Categories | free |
| `/kyt/transfers` | GET | List transfers | free |
| `/kyt/transfers/{referenceId}` | GET | Get a transfer | free |
| `/kyt/withdrawal-attempts` | GET | List withdrawal attempts | free |
| `/kyt/withdrawal-attempts/{referenceId}` | GET | Get a withdrawal attempt | free |
| `/kyt/rules` | GET | List rules | free |
| `/kyt/rules` | POST | Create a rule | free |
| `/kyt/rules/{referenceId}` | PATCH | Update a rule | free |
| `/kyt/rules/{referenceId}` | DELETE | Delete a rule | free |
| `/kyt/alerts` | GET | List alerts | free |
| `/kyt/alerts/{referenceId}` | GET | Get an alert | free |
| `/kyt/alerts/{referenceId}` | PATCH | Update an alert's status | free |
| `/kyt/webhook` | POST | Register the webhook | free |
| `/kyt/webhook` | GET | Get the webhook | free |
| `/kyt/webhook` | PATCH | Update the webhook | free |
| `/kyt/webhook` | DELETE | Delete the webhook | free |
| `/kyt/customers` | GET | List customers | free |
| `/kyt/customers/{customerId}` | GET | Get a customer | free |
| `/kyt/customers/{customerId}` | DELETE | Delete KYT Customer Data | free |

That is all 23 KYT operations (16 paths) in the spec. "Free" means 0 checks, not unmetered — it still
counts against rate limits.

### Which check to run

- **Incoming deposit — "check this transfer before I credit it":** Check KYT Transfer with
  `direction: incoming`, `recipient` set to the customer's own deposit address.
- **Before sending a customer's withdrawal:** Check KYT Withdrawal Attempt first, before broadcast. Once
  the withdrawal is on chain, optionally follow up with a Check KYT Transfer with `direction: outgoing`
  and the same `withdrawalId`, to link the two.
- **"Where did the money behind this address come from / go":** Get Source of Funds (the trace — 5
  checks), then poll Get Source of Funds Result (free) for the outcome, as the docs describe.
- **Address risk with no specific transfer in hand:** use the AML calls above (Verify Address, Get
  Address Exposure), not KYT.

Request bodies, from the spec:

- **Check KYT Transfer** (`CheckKYTTransferRB`) — required `transactionHash`, `recipient`, `direction`
  (`incoming` or `outgoing`); optional `contract` (token; omit for the native coin), `amount`,
  `customerId`, `withdrawalId`.
- **Check KYT Withdrawal Attempt** (`CheckKYTWithdrawalAttemptRB`) — required `recipient`, `amount` (in
  the coin's or token's own unit), `withdrawalId`; optional `contract`, `customerId`.
- **Get Source of Funds** (`GetSourceOfFundsRB`) — required `address`. The trace supports fewer chains
  than the transfer and withdrawal checks — check the spec's per-path `blockchain` enum before calling.

`customerId` is your own reference — never an email address, a name or other personal data (the spec
says so).

### Rules and alerts

A rule (`/kyt/rules`) matches on a risk category, exposure type and direction, with optional
amount/exposure thresholds; its `riskBand` sets the level (low, medium, high or severe) of the alert it
raises. A transfer or withdrawal check that matches an active rule raises an alert at that level.
Alerts (`/kyt/alerts`) carry a status you update with `PATCH /kyt/alerts/{referenceId}`.

An alert raised **during** a check is included in that check's cost, at no extra charge. An alert raised
**later** — an address turns bad after the original check — costs 1 check when it is sent to the
webhook; with no checks left, it is kept in the alerts list but not sent.

### Webhook, customers and data deletion

There is one KYT webhook (`/kyt/webhook`); its callback URL must be verified in the Dashboard before
alerts are sent to it. Set a `callbackSecretKey` and every KYT webhook delivery is signed the same way
the AML monitoring webhooks are.

Customers (`/kyt/customers`) aggregate the KYT history checked under a given `customerId`.
`DELETE /kyt/customers/{customerId}` (Delete KYT Customer Data) permanently removes everything stored for
that customer — irreversible.

### Example: check a transfer

```bash
curl -X POST -H "x-api-key: $CRYPTOAPIS_API_KEY" -H "Content-Type: application/json" \
  "https://aml.cryptoapis.io/kyt/ethereum/transfers" \
  -d '{
    "data": {
      "item": {
        "transactionHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "recipient": "0x0000000000000000000000000000000000000000",
        "direction": "incoming",
        "customerId": "customer-4821"
      }
    }
  }'
```

### Docs

- [KYT overview](https://developers.cryptoapis.io/v-2.2024-12-12/RESTapis/kyt/kyt-overview)
- [KYT concepts](https://developers.cryptoapis.io/v-2.2024-12-12/RESTapis/kyt/kyt-concepts)
- [Check a deposit](https://developers.cryptoapis.io/v-2.2024-12-12/RESTapis/kyt/check-a-deposit)
- [Check a withdrawal](https://developers.cryptoapis.io/v-2.2024-12-12/RESTapis/kyt/check-a-withdrawal)
- [Trace an unknown sender](https://developers.cryptoapis.io/v-2.2024-12-12/RESTapis/kyt/trace-an-unknown-sender)
- [Handle alerts and the webhook](https://developers.cryptoapis.io/v-2.2024-12-12/RESTapis/kyt/handle-alerts-and-the-webhook)
- [When an address turns bad later](https://developers.cryptoapis.io/v-2.2024-12-12/RESTapis/kyt/when-an-address-turns-bad-later)
- [Your KYT data](https://developers.cryptoapis.io/v-2.2024-12-12/RESTapis/kyt/your-kyt-data)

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

Cost varies by endpoint and by chain — an EVM balance is 30 credits, a UTXO fee recommendation 160. `creditsConsumed` on each response is the ground truth. AML (`aml.cryptoapis.io`) is billed separately in **checks** — see **AML** above.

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
| **`402`** | **out of credits** (on the AML host: out of checks) — a billing state, not a transient failure. Retrying makes it worse; surface it to the operator |
| `403` | key lacks access to that endpoint or blockchain |
| `410` `endpoint_deprecated` | old API version — migrate the path, or pin `x-api-version` |
| `422` | validation — usually a malformed address or a chain/network mismatch |
| **`429`** | **throughput exceeded** — back off exponentially; this is the one worth a retry policy |

Always log `requestId` alongside the code.
