# `pontmore/escrow-http@1`: Common Escrow Service Contract

## Status

- Status: Experimental
- Profile identifier: `pontmore/escrow-http@1`
- Kind: service-interface profile
- Compatible descriptor: [PIP-01](../PIP-01-escrow-descriptor.md)
- Compatible coordination kernel: [PIP-02 version 2](../PIP-02-coordination-event-chains.md)
- Interoperability claim: none until independent custodial and Cashu implementations exchange the baseline operations with one generic client

## Purpose

This profile defines the client-facing HTTPS contract that lets one generic client create, fund, observe, settle, and recover a PIP-02 coordination against any conforming escrow.

It standardizes:

- the canonical contract identifier a PIP-01 descriptor advertises
- the HTTPS wire binding, NIP-98 authentication, and baseline operations
- request and response shapes, participant binding, authorization, lifecycle, errors, and idempotency
- required baseline semantics and advertised optional capabilities
- explicit rejection of unknown required capabilities

It does not define custody backends, mint or wallet selection, database schemas, operator dashboards, fee formulas, or private investigation. A published OpenAPI document MUST describe a conforming interface. It MUST NOT redefine this contract.

A client that supports this contract and a set of funding and payout capabilities can select and switch escrows at runtime from the descriptor and advertised capabilities alone. Provider-specific operation names, enrollment tokens, and release-decision formats are outside the baseline.

This profile is additive to PIP-01 and PIP-02. Schema-only descriptors, and coordinations pinned to those descriptors, remain valid without implementing this contract.

## Non-goals

This profile does not:

- make a signed descriptor proof of availability, solvency, or custody safety
- replace PIP-02 as the public coordination record
- require every escrow mechanism to share one funding instruction payload
- bind schema artifact bytes; that remains the subject of descriptor schema identity
- define a second PIP or a new Nostr event kind

## Repository Artifacts

| Artifact | Path |
| --- | --- |
| This specification | [`profiles/escrow-http-v1.md`](./escrow-http-v1.md) |
| Normative OpenAPI 3.1 binding | [`profiles/escrow-http-v1/openapi.json`](./escrow-http-v1/openapi.json) |
| Descriptor `service` object schema | [`profiles/escrow-http-v1/descriptor-service.schema.json`](./escrow-http-v1/descriptor-service.schema.json) |
| Shared message schemas | [`profiles/escrow-http-v1/messages.schema.json`](./escrow-http-v1/messages.schema.json) |
| Conformance examples | [`profiles/escrow-http-v1/examples/`](./escrow-http-v1/examples/) |

When this Markdown specification and a machine-readable artifact disagree, this specification is authoritative. Implementations MUST still publish an OpenAPI document that matches the binding defined here.

## Contract Identifier and Versioning

The canonical identifier is `pontmore/escrow-http@1`.

A semantic change to a baseline operation, error code, capability rule, quote canonicalization, or required descriptor field requires a new positive integer version and a new profile file. Additive optional capabilities MAY be registered in a later revision of this version only when they do not change baseline request or response meaning.

A future `pontmore/escrow-http@2` MUST NOT silently change `@1` semantics. Clients and services that support `@1` continue to apply `@1` rules to `@1` advertisements and coordinations.

An active coordination remains bound to the contract identifier advertised by the descriptor revision pinned in its PIP-02 root. If that revision advertised no contract, the coordination remains on the schema-defined service path. A service MUST NOT silently reinterpret an in-flight coordination under a later contract version.

Clients MUST reject an unsupported contract identifier before any economic action on the generic-interchange path. Rejection of an unsupported contract MUST NOT by itself invalidate a schema-only descriptor.

## Descriptor Advertisement

A descriptor that offers this contract MUST use PIP-01 `service` fields defined in [PIP-01 Service Contract](../PIP-01-escrow-descriptor.md#service-contract). The required advertisement is:

- `service.contract`: `pontmore/escrow-http@1`
- `service.base_url`: absolute operation prefix
- `service.auth`: `nip98`
- `service.required_capabilities`: non-empty array of capability identifiers
- `service.optional_capabilities`: array of capability identifiers, which MAY be empty
- `service.schema`: OpenAPI pointer as already required by PIP-01

`content.service` is canonical. The descriptor SHOULD also carry:

```text
["t", "pontmore-contract:pontmore/escrow-http@1"]
```

Clients MUST reject a descriptor when a `pontmore-contract:` tag claims a value other than `content.service.contract`.

`service.base_url`:

- MUST use `https://` in production
- MAY use `http://` in development only when the host is `localhost`, `127.0.0.1`, or `::1`
- MUST NOT include a trailing slash
- MUST be the prefix to which this profile's relative paths are appended
- MUST NOT resolve to a private, link-local, multicast, or otherwise unsafe destination
- MAY resolve to loopback only for the development `http://` exception above

Clients MUST apply the same fetch-safety checks used for `service.schema.url` before calling `service.base_url`. Production clients MUST reject non-loopback `http://` base URLs.

The OpenAPI `servers[0].url` MUST equal `service.base_url`. A client MUST call operations against the descriptor `base_url`. It MUST NOT invent a provider-specific prefix from `escrow_type`.

### Capability identifiers

Every capability identifier MUST have the form `<namespace>/<capability>@<positive-integer-version>`.

The `pontmore` namespace is reserved for capabilities defined by this repository. Unknown identifiers in another namespace MAY appear only in `optional_capabilities`.

`required_capabilities` MUST include:

- `pontmore/escrow-http@1`
- `pontmore/quote@1`
- at least one funding capability defined by this profile
- at least one payout capability defined by this profile

`required_capabilities` and `optional_capabilities` MUST be disjoint. Duplicate identifiers are invalid.

A funding or payout capability that a client must understand in order to complete a coordination MUST be listed in `required_capabilities`. A capability that some clients may ignore MUST be listed in `optional_capabilities`.

### Client selection

Before selecting a descriptor for this contract, a client MUST:

1. validate the descriptor under PIP-01
2. require `service.contract` equal to a contract version the client supports
3. require `service.auth` equal to `nip98`
4. reject the descriptor if any `required_capabilities` identifier is unknown to the client or unsupported by the client
5. ignore unknown `optional_capabilities`
6. fetch and validate `service.schema` under PIP-01 fetch-safety rules
7. confirm that the schema `servers[0].url` equals `service.base_url` and that the schema declares this contract
8. confirm that the client's wallet or token support includes at least one advertised funding capability and one advertised payout capability needed for the intended coordination

A client MAY select among several conforming descriptors by network, escrow type, required capabilities, and local trust policy. Switching from one conforming escrow to another MUST NOT require provider-specific operation names.

Unknown required capabilities are a hard rejection of that contract-advertising descriptor. The client MUST NOT guess a fallback behavior for the missing capability. The client MAY instead select a different escrow, including a schema-only escrow invoked through its published schema.

## Wire Binding

The first shared binding is mandatory for this contract version: HTTPS, JSON, and NIP-98. Development deployments MAY use HTTP on loopback as defined for `service.base_url`.

- Requests and responses MUST use `application/json` except `GET` requests with no body and `204` responses
- Relative paths in this profile are appended to `service.base_url`
- Additional transports MAY be defined by a later contract version; they MUST NOT be mixed into this version

### Authentication

Every operation except `GET /interface` and `GET /openapi.json` MUST require NIP-98.

The client sends:

```text
Authorization: Nostr <base64-encoded kind-27235 event>
```

The auth event MUST:

- be kind `27235`
- contain exactly one `u` tag equal to the full request URL, including scheme, host, path, and query
- contain exactly one `method` tag equal to the HTTP method in uppercase
- contain a `payload` tag equal to the lowercase hex SHA-256 of the exact request body bytes when a body is present
- omit the `payload` tag when the request has no body
- have `created_at` within 60 seconds of the service's validation time
- verify under the claimed pubkey

The authenticated pubkey is the caller identity. Services MUST reject a reused auth event id.

NIP-98 authenticates the caller. It does not by itself authorize an economic action. Authorization is derived from the bound PIP-02 root, this profile, and the pinned coordination profile.

### Public reads

`GET /interface` and `GET /openapi.json` MUST be callable without authentication. They MUST NOT return invoices, tokens, payout instructions, credentials, or custody internals.

## Baseline Operations

A conforming service MUST implement every baseline operation. Paths are relative to `service.base_url`.

| Operation | Method and path | Auth | Purpose |
| --- | --- | --- | --- |
| Interface | `GET /interface` | none | Live contract, identity, and capability document |
| Schema | `GET /openapi.json` | none | Immutable OpenAPI artifact for this contract version |
| Quote | `POST /quotes` | NIP-98 | Signed exact quote |
| Quote retrieval | `GET /quotes/{digest}` | NIP-98 | Exact signed quote envelope for an accepting participant |
| Bind | `POST /coordinations` | NIP-98 | Bind a signed PIP-02 root to this service |
| Status | `GET /coordinations/{coordination_id}` | NIP-98 | Safe public and custody-status facts |
| Action | `POST /coordinations/{coordination_id}/actions` | NIP-98 | Submit a signed PIP-02 action |
| Funding instructions | `GET /coordinations/{coordination_id}/funding-instructions` | NIP-98 | Private funding instruction envelope |
| Funding submit | `POST /coordinations/{coordination_id}/funding` | NIP-98 | Submit client-held funding material when required |
| Payout target | `PUT /coordinations/{coordination_id}/payout` | NIP-98 | Set the settlement payout target |
| Refund target | `PUT /coordinations/{coordination_id}/refund-target` | NIP-98 | Set the refund or recovery destination |
| Recovery | `GET /coordinations/{coordination_id}/recovery` | NIP-98 | Private refund or recovery material |

`{coordination_id}` MUST be the lowercase hex kind `7300` root event id.

Operator, dashboard, mint-admin, and wallet-backend routes MAY exist. They are not part of this contract and MUST NOT be required for a generic client.

### `GET /interface`

The response MUST contain:

- `contract`: `pontmore/escrow-http@1`
- `base_url`: equal to the descriptor `service.base_url`
- `auth`: `nip98`
- `escrow_pubkey`: 64-character lowercase hex pubkey that will be bound as `core/escrow` and that signs quotes
- `networks`: the descriptor networks
- `required_capabilities`
- `optional_capabilities`

The live interface document MUST match the selected descriptor revision. A client MUST reject a mismatch before economic action.

### `POST /quotes`

A quote is required before a coordination root is published whenever this contract is advertised.

Request fields:

- `profile`: pinned coordination profile identifier
- `network`: network identifier present in the descriptor
- `amount`: `{ "value": "<positive base-10 integer string>", "unit": "sat" }`
- `funding_capability`: one advertised funding capability
- `payout_capability`: one advertised payout capability
- `terms_digest`: optional `sha256:` digest; REQUIRED when the pinned profile defines `commitments.private_terms`
- `direction`: optional; REQUIRED when the pinned profile is `pontmore/swap@1`

The service MUST reject a request whose funding or payout capability is not advertised, or whose network is not declared.

The signed quote envelope MUST contain `quote`, `pubkey`, and `signature`:

- `pubkey` MUST equal the interface `escrow_pubkey`
- `signature` MUST be a BIP-340 Schnorr signature over the SHA-256 of the canonical quote bytes
- canonical quote bytes are the UTF-8 JSON serialization of `quote` with object keys in the order listed in [Quote Canonicalization](#quote-canonicalization) and with no insignificant whitespace

The quote object MUST contain:

- `contract`, `profile`, `network`
- `amount`, `funding_capability`, `payout_capability`
- `gross`, `operator_fee`, `network_fee`, `payout` as satoshi amount objects
- `fee_bearer`: `funder` or `recipient`
- `expires_at`
- `terms_digest` when the request supplied one
- `direction` when the request supplied one

`gross.value` MUST equal the funder's required contribution. When `fee_bearer` is `recipient`, `payout.value` MUST equal `amount.value` minus fees according to the service's disclosed quote, and the quote MUST state exact amounts rather than a formula.

A coordination root that uses this contract MUST bind the accepted quote through `commitments.quote` using PIP-02 `sha256-bytes@1` over the exact UTF-8 signed-quote envelope bytes returned by the service. No JSON reserialization is permitted.

The accepting participant MUST verify the quote signature, expiry, capability match, and digest before `core/accept`.

The accepting participant obtains the exact signed-quote envelope bytes by either:

- receiving those bytes from the proposer over a private channel; or
- calling `GET /quotes/{digest}`, where `{digest}` is the 64 lowercase hex characters of the root `commitments.quote` digest without the `sha256:` prefix.

`GET /quotes/{digest}` MUST return the exact envelope bytes whose `sha256-bytes@1` digest equals that commitment. The service MUST retain a quote at least until `expires_at`. An unknown or expired digest MUST return `not_found` or `quote_expired`.

### `POST /coordinations`

Request:

- `root`: the signed kind `7300` event
- `descriptor_event`: the signed kind `30361` event pinned by that root

The service MUST:

- authenticate the caller
- require the caller to be a participant or authority bound by the root
- validate the root and descriptor under PIP-01 and PIP-02
- require the root to pin this descriptor revision and this contract's advertised `core/escrow` identity
- require a still-valid accepted quote when `commitments.quote` is present
- persist the binding idempotently by `coordination_id`

The success response MUST return the same safe status object as `GET /coordinations/{coordination_id}`.

Repeating the same root MUST return the existing binding. Submitting a different root for an already bound `coordination_id` is impossible because the id is the root event id. Submitting a root that fails validation MUST NOT create a binding.

Participant binding comes from the PIP-02 root `p` tags. This contract does not use enrollment tokens.

### `GET /coordinations/{coordination_id}`

The caller MUST be a bound participant or authority.

The response MUST contain only safe facts:

- `coordination_id`
- `profile`
- `state`: the PIP-02 derived public state, or `bound` before acceptance completes
- `funding`: `unfunded`, `pending`, `partial`, or `secured`
- `payout_set`: boolean
- `terminal`
- `forked`
- `escrow_pubkey`

The response MUST NOT contain invoices, payment hashes, Cashu tokens, proofs, preimages, payout instructions, or refund material.

### `POST /coordinations/{coordination_id}/actions`

Request: `{ "event": <signed kind 7301 event> }`

The service MUST validate the action under PIP-02 and the pinned profile, append it when valid, and return the resulting safe status. Exact retries of the same action event id MUST be idempotent. A different action that violates linkage or authorization MUST be rejected.

A service MAY also learn actions from relays. Relay observation MUST NOT change the meaning of a successfully submitted action. Clients MAY use either path; a generic client that uses this contract MAY submit actions over HTTPS.

The bound escrow authority remains the only publisher of `core/secure`, `core/settle`, and `core/refund`. After the corresponding custody work succeeds, the service MUST publish those actions. Clients MUST treat the PIP-02 chain as the public outcome record.

### `GET /coordinations/{coordination_id}/funding-instructions`

Available after the coordination is accepted and before the funding deadline. The caller MUST be the participant required to fund under the pinned profile. For `pontmore/funding-cashu-p2pk@1`, the service MUST NOT issue instructions until the refund participant has set a refund target.

The response is a funding-instruction envelope:

- `coordination_id`
- `capability`: the funding capability used
- `expires_at`
- `amount`
- `instruction`: object whose schema is defined by that capability

A generic client dispatches on `capability`. It MUST reject an instruction whose capability was not advertised or is unsupported.

Baseline funding capabilities:

- `pontmore/funding-bolt11@1`
  - `instruction.invoice`: BOLT11 payment request
  - `instruction.payment_hash`: optional lowercase hex payment hash
  - the client pays the invoice with its Lightning wallet and polls status
- `pontmore/funding-cashu-p2pk@1`
  - `instruction.mint_url`
    - production MUST use `https://`
    - development MAY use `http://` only for `localhost`, `127.0.0.1`, or `::1`
  - `instruction.operator_pubkey`
  - `instruction.refund_pubkey`
    - MUST identify the same key as the accepted refund target
  - `instruction.locktime`
  - the client locks tokens to those keys and submits the token with `POST .../funding`

A Cashu P2PK key MUST be accepted in either form:

- 32-byte x-only lowercase hex, 64 characters
- 33-byte compressed lowercase hex, 66 characters, beginning with `02` or `03`

Services MUST treat the two encodings of the same key as equal.

A later revision MAY register `pontmore/funding-hold-invoice@1` for hold-invoice mechanisms. This version does not require it.

Funding instructions are private application data. They MUST NOT be copied into PIP-01 descriptors or PIP-02 public content.

### `POST /coordinations/{coordination_id}/funding`

Required when the selected funding capability needs client-submitted material. For `pontmore/funding-cashu-p2pk@1`, the request MUST contain:

- `capability`: `pontmore/funding-cashu-p2pk@1`
- `material.token`: the locked Cashu token

The service MUST verify the material against the issued instructions before it may publish `core/secure`. Exact retry of the same accepted material MUST be idempotent. Different material after acceptance MUST return `idempotency_conflict` or `funding_invalid`.

For `pontmore/funding-bolt11@1`, the service observes invoice payment. A client MUST NOT be required to call this operation for that capability. If called, the service MAY return current status or `unsupported_capability`.

### `PUT /coordinations/{coordination_id}/payout`

The settlement recipient, as derived by the pinned profile, MUST set a payout target before the service may publish `core/settle`.

Request:

- `capability`: one advertised payout capability
- `target`: object defined by that capability

Baseline payout capabilities:

- `pontmore/payout-lightning-address@1` — `target.address` is `user@domain`
- `pontmore/payout-bolt11@1` — `target.invoice` is a BOLT11 invoice
- `pontmore/payout-cashu-p2pk@1` — `target.pubkey` is a Cashu P2PK key in either accepted encoding

The first accepted target is immutable. An identical retry is idempotent. A different later target MUST return `conflict`.

Payout targets are private. Status responses MUST expose only `payout_set`.

`PUT .../payout` sets the settlement destination only. It does not set the refund destination.

### `PUT /coordinations/{coordination_id}/refund-target`

The refund or recovery participant, as derived by the pinned profile, sets the refund destination. The request uses the same capability-typed envelope as payout:

- `capability`: one advertised payout capability
- `target`: object defined by that capability

For `pontmore/swap@1`, the Bitcoin provider MUST set this target before Cashu funding instructions are issued. The Cashu `refund_pubkey` in those instructions MUST be this key.

The first accepted refund target is immutable. An identical retry is idempotent. A different later target MUST return `conflict`. Refund targets are private.

### `GET /coordinations/{coordination_id}/recovery`

Available to the participant entitled to refund or recovery material under the pinned profile.

The response MUST contain:

- `coordination_id`
- `kind`: `authorized_refund` or `expiry_recovery`
- `status`: `pending`, `available`, or `delivered`
- `capability`: payout or funding capability describing `material`, when material is present
- `material`: private recovery object, present only when `status` is `available`

`expiry_recovery` MUST NOT assert or authorize `core/refund`. During an active dispute or fork, the service MUST withhold recovery material and return `conflict` or `status: pending`.

A custodial Lightning service that refunds by paying the previously set refund target MAY return `status: delivered` with no token. A Cashu service returns the refund or original token in `material`.

## Lifecycle

Public lifecycle follows PIP-02. This contract adds only the private service overlay needed to fund and pay out:

```text
quoted
  -> bound
  -> accepted
  -> refund target set when the funding capability requires it
  -> funding instructions issued
  -> funding pending or submitted
  -> core/secure
  -> payout target set
  -> settlement or refund authorization
  -> core/settle or core/refund
  -> recovery material delivered when the mechanism requires pickup
```

Rules:

- no funding instructions before acceptance
- no Cashu funding instructions before a refund target is set
- no `core/secure` before the advertised security condition is met
- no `core/settle` before settlement authorization and a payout target
- no `core/refund` before refund authorization or a valid `authorize_refund` resolution
- `core/settle` and `core/refund` remain mutually exclusive
- cancel before `core/secure` follows the pinned profile; any already funded amount MUST be refunded
- disputes and forks freeze ordinary settlement, refund publication, and recovery-material delivery

Service-local names such as `created`, `active`, or `release_pending` MUST NOT appear as required client states. A client reconstructs public state from PIP-02.

## Authorization

| Operation | Who may call |
| --- | --- |
| Quote, quote retrieval | any authenticated caller |
| Bind | a pubkey bound by the root |
| Status, action submit | a bound participant or authority |
| Funding instructions, funding submit | the profile-derived funding participant |
| Payout target | the profile-derived settlement recipient |
| Refund target, recovery | the profile-derived refund or recovery participant |

The service MUST reject a caller who is authenticated but not authorized with `forbidden`.

The descriptor publisher is not implicitly `core/escrow` unless the root binds that publisher, or the interface `escrow_pubkey`, as the escrow authority. For this contract, the bound `core/escrow` pubkey MUST equal `escrow_pubkey`.

## Errors

Every error response MUST use this object:

```json
{
  "code": "unauthorized",
  "message": "NIP-98 authentication failed",
  "coordination_id": null,
  "retryable": false
}
```

`code` MUST be one of:

| Code | HTTP | Retryable | Meaning |
| --- | --- | --- | --- |
| `unauthorized` | 401 | no | NIP-98 missing or invalid |
| `forbidden` | 403 | no | caller is not authorized for this operation |
| `not_found` | 404 | no | coordination or resource is unknown to this caller |
| `conflict` | 409 | no | operation conflicts with chain, funding, or payout state |
| `idempotency_conflict` | 409 | no | retry does not match the previously accepted request |
| `quote_expired` | 409 | no | quote is expired or does not match the coordination |
| `descriptor_unselectable` | 409 | no | pinned descriptor is not selectable for this bind |
| `invalid_request` | 422 | no | body, parameters, or event failed validation |
| `unsupported_capability` | 422 | no | capability is unknown, unadvertised, or unsupported |
| `funding_invalid` | 422 | no | funding material does not match the issued instructions |
| `rate_limited` | 429 | yes | caller exceeded a published quota |
| `unavailable` | 503 | yes | relay, mint, Lightning, or durable store unavailable |
| `internal` | 500 | yes | unexpected failure; details MUST be redacted |

`message` is diagnostic. Clients MUST branch on `code`. Error bodies MUST NOT include tokens, invoices, proofs, credentials, or internal exception text.

Unknown error codes MUST be treated as failure. A client MAY retry only when `retryable` is true or the HTTP status is 429 or 503.

## Idempotency

- Bind is idempotent by root event id
- Action submit is idempotent by action event id
- Funding submit is idempotent for identical accepted material
- Payout target is idempotent for an identical capability and target
- Refund target is idempotent for an identical capability and target
- Quote retrieval is a safe read of previously issued quote bytes
- Quote creation is not required to be idempotent; each successful response is a distinct expiring quote
- Clients MUST retry a timed-out mutating request with the same body; they MUST NOT invent a second economic action to recover from uncertainty

## Optional Capabilities

Optional capabilities extend the baseline. They MUST NOT change baseline path names, status fields, or error codes.

Defined optional capabilities in this version:

- `pontmore/coordination-relay@1`
  - the service also observes PIP-02 events from relays
  - HTTPS action submit remains baseline
- `pontmore/multi-funder@1`
  - more than one participant funds
  - status MAY use `funding: partial`
  - funding instructions remain per caller
- `pontmore/release-decision@1`
  - legacy signed release or refund decisions
  - MUST NOT be required to settle or refund a PIP-02 coordination
- `pontmore/funding-hold-invoice@1`
  - reserved identifier for hold-invoice funding instructions
  - not part of the baseline in this version

A service MAY advertise additional optional capabilities in another namespace. A client that does not understand them MUST ignore them.

A service MUST NOT list an optional capability as required unless this profile later promotes it.

## Schema Conformance

The published OpenAPI document:

- MUST be OpenAPI 3.1
- MUST declare `info` title and version
- MUST set `servers[0].url` to `service.base_url`
- MUST include every baseline path and method, including quote retrieval and refund-target
- MUST use the error object and codes defined here
- MUST document NIP-98 as the authenticated scheme
- MAY document capability-specific `instruction`, `material`, and `target` objects
- MUST NOT rename baseline operations, require enrollment tokens, or require a provider-specific release-decision call for settlement or refund

Clients MUST validate the schema before relying on service behavior. Schema validation does not replace descriptor capability checks.

Exact-byte schema identity is not defined by this profile. Clients SHOULD prefer versioned schema URLs. A later PIP-01 revision may require a digest binding.

## Public and Private Boundary

This contract's private responses MAY contain funding instructions, payout targets, tokens, and recovery material. Those values MUST remain in authenticated service responses or profile-defined private channels.

They MUST NOT appear in:

- PIP-01 descriptor content
- PIP-00 Agent definitions
- PIP-02 root or action content
- `GET /interface`, `GET /openapi.json`, or coordination status

Custody backend identifiers, mint admin keys, node macaroons, database URLs, and operator notes are implementation overlays.

## Quote Canonicalization

Canonical quote key order:

```text
contract
profile
network
amount
funding_capability
payout_capability
gross
operator_fee
network_fee
payout
fee_bearer
expires_at
terms_digest
direction
```

Omit `terms_digest` or `direction` only when the quote request omitted that field. Nested amount objects use key order `value`, `unit`.

The signed envelope key order is `quote`, `pubkey`, `signature`.

## Interchange Example

A generic client supports `pontmore/escrow-http@1`, `pontmore/quote@1`, `pontmore/funding-bolt11@1`, `pontmore/funding-cashu-p2pk@1`, `pontmore/payout-lightning-address@1`, and `pontmore/payout-cashu-p2pk@1`.

Escrow A is a custodial Lightning service:

```json
{
  "version": 1,
  "escrow_type": "custodial_escrow",
  "networks": ["lightning"],
  "service": {
    "contract": "pontmore/escrow-http@1",
    "base_url": "https://escrow-a.example/pontmore/escrow-http/v1",
    "auth": "nip98",
    "required_capabilities": [
      "pontmore/escrow-http@1",
      "pontmore/quote@1",
      "pontmore/funding-bolt11@1",
      "pontmore/payout-lightning-address@1"
    ],
    "optional_capabilities": [
      "pontmore/coordination-relay@1"
    ],
    "schema": {
      "type": "openapi",
      "url": "https://escrow-a.example/pontmore/escrow-http/v1/openapi.json"
    }
  },
  "expires_at": 1780000000
}
```

Escrow B is a Cashu service:

```json
{
  "version": 1,
  "escrow_type": "cashu_escrow",
  "networks": ["cashu", "lightning"],
  "service": {
    "contract": "pontmore/escrow-http@1",
    "base_url": "https://escrow-b.example/pontmore/escrow-http/v1",
    "auth": "nip98",
    "required_capabilities": [
      "pontmore/escrow-http@1",
      "pontmore/quote@1",
      "pontmore/funding-cashu-p2pk@1",
      "pontmore/payout-cashu-p2pk@1"
    ],
    "optional_capabilities": [
      "pontmore/payout-bolt11@1",
      "pontmore/coordination-relay@1"
    ],
    "schema": {
      "type": "openapi",
      "url": "https://escrow-b.example/pontmore/escrow-http/v1/openapi.json"
    }
  },
  "expires_at": 1780000000
}
```

The client selects either descriptor, rejects any descriptor whose required capabilities it does not support, quotes, binds the PIP-02 root, sets a refund target when required, obtains funding instructions, and later sets a payout target. For escrow A it pays a BOLT11 invoice. For escrow B it supplies a Cashu refund pubkey, locks a Cashu token, and submits that token. The accepting participant verifies the quote from the committed envelope bytes or from `GET /quotes/{digest}`. Settlement and refund still complete only when the bound escrow publishes the corresponding PIP-02 action. The client does not branch on `escrow_type` to choose operation names.

If escrow B later advertised an unknown required capability, the same client would reject B and could select A.

## Backward Compatibility and Migration

This contract is optional advertisement on top of PIP-01.

An existing escrow keeps serving its current schema-defined API and publishes a replacement descriptor that adds the contract fields. The old paths MAY remain available for clients that still use legacy invocation. New generic clients use `service.base_url` and the baseline operations.

A client detects support as follows:

1. validate the PIP-01 descriptor
2. if `service.contract` is absent, use legacy schema invocation when the client supports that schema
3. if `service.contract` is `pontmore/escrow-http@1` and the required capabilities are supported, use this contract
4. if `service.contract` is present but unsupported, do not use generic interchange; legacy schema invocation remains allowed when the client understands the schema
5. when both a conforming contract escrow and a schema-only escrow are available, the client MAY prefer the contract escrow

Coordinations already pinned to a schema-only descriptor continue under that revision. Republishing a descriptor with contract fields does not rewrite an accepted coordination.

`@1` semantics stay frozen for `@1` advertisements. A later `@2` is a separate identifier.

## Conformance Examples

The files in [`examples/`](./escrow-http-v1/examples/) are public fixtures for descriptor advertisement, capability selection, quotes, funding envelopes, payout targets, recovery, and errors.

They are specification examples, not a runnable client, mock escrow, or custody test.

Before this profile can be marked stable, independent implementations SHOULD exchange at least:

- descriptor selection and unknown-required-capability rejection
- quote issue, retrieval, expiry, and root binding
- custodial Lightning funding by BOLT11 observation
- Cashu refund-target submission before funding instructions
- Cashu funding by token submission
- acceptance of both Cashu P2PK key encodings
- payout-target and refund-target immutability
- schema-only descriptor fallback
- settlement and refund publication after PIP-02 authorization
- recovery pickup or delivered refund
- unauthorized, forbidden, conflict, and idempotent retry cases
- public/private separation of instructions, tokens, and payout targets

## Open Questions

1. Should a later revision require a schema digest in the descriptor?
2. Should hold-invoice funding become a baseline capability after a conforming implementation exists?
3. Should HTTPS action submission remain baseline if relay observation becomes universal?
