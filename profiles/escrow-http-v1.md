# `pontmore/escrow-http@1`: Common Escrow Service Contract

## Status

- Status: Experimental
- Profile identifier: `pontmore/escrow-http@1`
- Compatible descriptor: [PIP-01](../PIP-01-escrow-descriptor.md)
- Compatible kernel: [PIP-02 version 2](../PIP-02-coordination-event-chains.md)
- Interoperability claim: none until independent implementations exist

## Purpose

This profile defines the common HTTPS interface a generic client uses to quote, fund, observe, settle, and recover a PIP-02 coordination against any conforming escrow.

It does not define custody, storage, fee formulas, or operator tooling. Request and response shapes are in [`openapi.json`](./escrow-http-v1/openapi.json) and [`messages.schema.json`](./escrow-http-v1/messages.schema.json). If this document and those artifacts disagree, this document wins.

Schema-only PIP-01 descriptors remain valid. This contract is optional advertisement.

## Descriptor

Descriptor content stays PIP-01 shaped: `service` contains only `schema`. A conforming escrow MUST add:

```text
["t", "pontmore-contract:pontmore/escrow-http@1"]
```

`service.schema.url` MUST point to this contract's OpenAPI document. The operation prefix is that document's `servers[0].url`. It MUST be present, have no trailing slash, use `https://` in production, and MAY use `http://` in development only for `localhost`, `127.0.0.1`, or `::1`.

Before selection, the client MUST call `GET /interface` at that prefix. The interface document supplies `contract`, `auth`, `required_capabilities`, and `optional_capabilities`. `required_capabilities` MUST include `pontmore/escrow-http@1`, `pontmore/quote@1`, at least one funding capability, and at least one payout capability. A client MUST reject the escrow if any required capability is unknown or unsupported, and MUST ignore unknown optional capabilities.

## Authentication

Every operation except `GET /interface` and `GET /openapi.json` MUST use NIP-98: `Authorization: Nostr <base64 kind-27235 event>` with matching `u` and `method` tags, a `payload` hash when a body is present, a 60-second freshness window, and no reuse of the auth event id.

The authenticated pubkey is the caller. Authorization still comes from the PIP-02 root and the pinned coordination profile. The bound `core/escrow` pubkey MUST equal the interface `escrow_pubkey`.

## Operations

Paths are relative to the OpenAPI `servers[0].url` prefix. `{coordination_id}` is the kind `7300` root event id. `{digest}` is the 64 hex characters of `commitments.quote` without the `sha256:` prefix.

| Operation | Method and path | Auth |
| --- | --- | --- |
| Interface | `GET /interface` | none |
| Schema | `GET /openapi.json` | none |
| Quote | `POST /quotes` | NIP-98 |
| Quote retrieval | `GET /quotes/{digest}` | NIP-98 |
| Bind | `POST /coordinations` | NIP-98 |
| Status | `GET /coordinations/{coordination_id}` | NIP-98 |
| Action | `POST /coordinations/{coordination_id}/actions` | NIP-98 |
| Refund target | `PUT /coordinations/{coordination_id}/refund-target` | NIP-98 |
| Funding instructions | `GET /coordinations/{coordination_id}/funding-instructions` | NIP-98 |
| Funding submit | `POST /coordinations/{coordination_id}/funding` | NIP-98 |
| Payout target | `PUT /coordinations/{coordination_id}/payout` | NIP-98 |
| Recovery | `GET /coordinations/{coordination_id}/recovery` | NIP-98 |

Rules:

- A quote is required before the root is published. The root binds the exact signed-quote envelope bytes in `commitments.quote`.
- The accepting participant MUST verify the quote before `core/accept`, using the committed bytes or `GET /quotes/{digest}`.
- Bind is idempotent by root id. Participant binding comes from the root `p` tags.
- Status MUST NOT include invoices, tokens, proofs, or payout instructions.
- The escrow publishes `core/secure`, `core/settle`, and `core/refund` after the matching custody work succeeds.
- `PUT .../payout` sets the settlement destination. `PUT .../refund-target` sets the refund destination. The first accepted value is immutable; an identical retry is idempotent.
- For `pontmore/funding-cashu-p2pk@1`, the refund participant MUST set a refund target before funding instructions are issued. The instruction `refund_pubkey` MUST be that key.
- `POST .../funding` is required for Cashu token submission and is not required for BOLT11 funding.
- Recovery material MUST NOT be delivered during a dispute or fork. `expiry_recovery` does not authorize `core/refund`.

## Capabilities

Funding:

- `pontmore/funding-bolt11@1`
- `pontmore/funding-cashu-p2pk@1`

Payout:

- `pontmore/payout-lightning-address@1`
- `pontmore/payout-bolt11@1`
- `pontmore/payout-cashu-p2pk@1`

Optional:

- `pontmore/coordination-relay@1`
- `pontmore/multi-funder@1`
- `pontmore/release-decision@1`
- `pontmore/funding-hold-invoice@1`

Cashu P2PK keys MUST be accepted as 32-byte x-only hex or 33-byte compressed hex beginning with `02` or `03`. Cashu `mint_url` follows the same HTTPS and loopback rules as the operation prefix.

## Quotes

Canonical quote key order:

```text
contract, profile, network, amount, funding_capability, payout_capability,
gross, operator_fee, network_fee, payout, fee_bearer, expires_at,
terms_digest, direction
```

Omit `terms_digest` or `direction` only when the request omitted that field. Amount objects use `value`, then `unit`. The signed envelope order is `quote`, `pubkey`, `signature`. The signature is BIP-340 over SHA-256 of the canonical quote bytes. The service MUST retain a quote until `expires_at`.

## Errors

Clients MUST branch on `code`:

- `unauthorized`
- `forbidden`
- `not_found`
- `conflict`
- `idempotency_conflict`
- `quote_expired`
- `descriptor_unselectable`
- `invalid_request`
- `unsupported_capability`
- `funding_invalid`
- `rate_limited`
- `unavailable`
- `internal`

Error bodies MUST NOT include tokens, invoices, proofs, or credentials. Retry only when `retryable` is true.

## Example Flow

```text
POST /quotes
publish PIP-02 root with commitments.quote
POST /coordinations
core/accept
PUT .../refund-target          # required for Cashu
GET .../funding-instructions
pay BOLT11, or POST .../funding with a Cashu token
core/secure
PUT .../payout
... profile settlement or refund authorization ...
core/settle or core/refund
GET .../recovery               # when the mechanism requires pickup
```

A client that supports both funding capabilities can use a custodial Lightning escrow or a Cashu escrow with the same operations. See [`examples/`](./escrow-http-v1/examples/).

## Migration

An existing escrow adds this contract by republishing its descriptor with the contract tag and a schema URL for this OpenAPI document. It MAY keep its old schema-defined API. Clients that see no contract tag SHOULD keep using the published schema. A future `pontmore/escrow-http@2` MUST use a new identifier and MUST NOT change `@1` semantics.

## Conformance

Before this profile is marked stable, implementations SHOULD show quote issue and retrieval, Lightning and Cashu funding, refund-target and payout-target immutability, both Cashu key encodings, settlement, refund, recovery, and schema-only fallback.

Implementations MUST describe support for this profile as experimental.
