# PIP-01: Escrow Descriptor

## Status

- Status: Draft
- Implementation: Required for the Escrow Discovery, Escrow Service, and Swap Coordination conformance profiles
- Scope: public escrow compatibility, service-schema discovery, and common service-contract advertisement
- Related:
  - [PIP-00-agent-definition.md](./PIP-00-agent-definition.md)
  - [PIP-02-coordination-event-chains.md](./PIP-02-coordination-event-chains.md)
  - [profiles/escrow-http-v1.md](./profiles/escrow-http-v1.md)

## Purpose

This document defines the public escrow descriptor event referenced by Agent definitions and coordination roots.

An escrow descriptor is a compatibility object. It identifies an escrow mechanism, its supported networks, its selection lifetime, and an optional machine-readable service schema. When the descriptor also advertises a common service contract, a generic client can invoke any conforming escrow through that contract.

The descriptor is not an administrative state machine, fee language, custody description, or record of an escrow instance. Service-operation semantics live in the advertised contract, not in provider-specific descriptor fields.

## Event Type

- kind: `30361`
- addressable
- `d` tag: stable identifier for one escrow configuration

## Minimum Content

`content` MUST be a JSON object with these fields:

- `version`
  - integer descriptor schema version
- `escrow_type`
  - non-empty, lowercase mechanism identifier
- `networks`
  - non-empty array of lowercase settlement or invoice network identifiers
- `expires_at`
  - Unix timestamp after which the descriptor cannot be selected for a new coordination

The descriptor MAY include `service` as defined below.

A descriptor without `service` supplies compatibility facts only.

A descriptor whose `service` object contains only `schema` supplies a provider-specific service interface. A generic client cannot assume that interface is interchangeable with another escrow of the same type and network.

A descriptor that advertises [`pontmore/escrow-http@1`](./profiles/escrow-http-v1.md) supplies the common service contract. A conforming client that supports that contract and the descriptor's required capabilities can invoke the escrow without provider-specific operation names.

Example of a common-contract descriptor:

```json
{
  "version": 1,
  "escrow_type": "cashu_escrow",
  "networks": ["cashu"],
  "service": {
    "contract": "pontmore/escrow-http@1",
    "base_url": "https://example.com/pontmore/escrow-http/v1",
    "auth": "nip98",
    "required_capabilities": [
      "pontmore/escrow-http@1",
      "pontmore/quote@1",
      "pontmore/funding-cashu-p2pk@1",
      "pontmore/payout-cashu-p2pk@1"
    ],
    "optional_capabilities": [],
    "schema": {
      "type": "openapi",
      "url": "https://example.com/pontmore/escrow-http/v1/openapi.json"
    }
  },
  "expires_at": 1780000000
}
```

The event MUST include a `d` tag. Each value in `content.networks` SHOULD also appear as a repeated `t` tag for relay filtering:

```text
["d", "cashu-main"]
["t", "pontmore-network:cashu"]
```

`content.networks` is canonical. Clients MUST reject a descriptor when its `pontmore-network:` tags claim values absent from `content.networks`.

## Descriptor Lifecycle

A descriptor is selectable for a new coordination only when:

- it is the current addressable event at its kind, pubkey, and `d` coordinate; and
- the client's validation time is earlier than `expires_at`.

The publisher renews or changes a descriptor by republishing the addressable event. The publisher immediately expires it by publishing a replacement whose `expires_at` is not later than the replacement event's `created_at`.

A coordination MUST bind both the descriptor coordinate and the exact descriptor event ID it accepted. Republishing or expiring the address does not alter an existing coordination.

Replacement pointers, disable reasons, operator-facing status, and administrative history are outside PIP-01.

## Service Interoperability

PIP-01 defines three service-discovery levels:

| Level | Descriptor `service` | Client expectation |
| --- | --- | --- |
| Compatibility only | absent | Discover mechanism, networks, and lifetime. No service invocation. |
| Provider-specific service | `schema` only | Invoke the escrow only through the referenced schema. Two such escrows MAY expose incompatible operations. |
| Common contract | `contract`, `base_url`, `auth`, capabilities, and `schema` | A generic client that supports the advertised contract and required capabilities can invoke any conforming escrow. |

A signed descriptor still proves authorship only. Common-contract conformance does not prove availability, solvency, or custody safety.

Standalone invocation requires a service-backed descriptor. Generic standalone invocation requires the common-contract level.

## Service Schema

When `service` is present, `service.schema` MUST contain:

- `type`
  - `openapi` or `asyncapi`
- `url`
  - absolute `https://` URL for the schema artifact

If `service.contract` is absent, `service` MUST contain only `schema`. The referenced schema then owns provider-specific service behavior, including participant binding, transport, authentication, funding, release, refund, errors, quotes, and recovery.

If `service.contract` is present, the descriptor MUST also contain the common-contract fields defined below. The referenced schema MUST describe that contract. It MUST NOT redefine baseline operations, error codes, authentication, or capability rules.

Clients MUST validate the referenced schema before relying on service behavior. A descriptor without `service.schema` supplies compatibility facts but no PIP-01 service interface.

Additional schema languages MAY be added by a later revision when concrete interoperability requires them. Clients MAY reject an unsupported schema type or version.

## Service Contract

The common client-facing contract is defined by the service-interface profile [`pontmore/escrow-http@1`](./profiles/escrow-http-v1.md). That profile is the source of truth for baseline operations, optional capabilities, wire binding, errors, and idempotency.

When a descriptor advertises the common contract, `service` MUST contain:

- `contract`
  - `pontmore/escrow-http@1`
- `base_url`
  - absolute `https://` operation prefix with no trailing slash
- `auth`
  - `nip98`
- `required_capabilities`
  - non-empty array of capability identifiers
- `optional_capabilities`
  - array of capability identifiers, which MAY be empty
- `schema`
  - OpenAPI pointer; `type` MUST be `openapi`

`content.service` is canonical. The descriptor SHOULD include:

```text
["t", "pontmore-contract:pontmore/escrow-http@1"]
```

Clients MUST reject a descriptor when a `pontmore-contract:` tag claims a value other than `content.service.contract`.

A client that requires generic interchange MUST reject a descriptor whose `service.contract` is missing or unsupported. It MUST reject a descriptor if any `required_capabilities` identifier is unknown or unsupported. It MUST ignore unknown `optional_capabilities`.

The profile defines the required baseline capability set, funding and payout capability identifiers, and the HTTPS operations a conforming service MUST implement. Custody, storage, mint selection, and operator tooling remain outside PIP-01.

Exact schema-byte identity is not defined by this revision. Clients SHOULD prefer versioned schema URLs.

### Schema Fetch Safety

Clients MUST apply fetch-safety checks before dereferencing `service.schema.url`.

The URL:

- MUST use `https://`
- MUST NOT resolve to a private, loopback, link-local, multicast, or otherwise unsafe destination
- SHOULD identify an immutable or versioned artifact

Clients SHOULD apply bounded fetches, redirect limits, content-type checks, and response-size limits. They MAY reject mutable or unsafe schema URLs and schemas outside their trust or capability requirements.

## Fees and Quotes

PIP-01 does not define a fee-calculation language. A descriptor MUST NOT require clients to derive an exact charge from a mutable pricing formula.

When a service charges a fee or the economic terms can vary, it MUST issue a signed, expiring quote containing exact amounts.

If the descriptor advertises `pontmore/escrow-http@1`, the quote format and signature rules are defined by that profile. Otherwise the referenced schema owns the quote format and signature verification rules.

A coordination root binds the accepted quote through its `commitments.quote` field; it does not copy a mutable pricing policy from the descriptor.

## Public and Private Boundary

The descriptor is public protocol state. It MUST NOT include:

- wallet or custody-backend identifiers
- private credentials, API keys, or bearer secrets
- private payment or payout instructions
- raw invoices or Cashu token strings
- settlement secrets or preimages
- internal routing, review, scoring, or reconciliation records
- evidence payloads

Those facts belong in private application channels or in authenticated responses of the advertised service contract.

## Escrow Types

The initial escrow type identifiers are:

- `lightning_hold_invoice`
  - `networks` MUST include `lightning`
- `custodial_escrow`
  - network-generic; `networks` declares the supported networks
- `cashu_escrow`
  - `networks` MUST include `cashu`
- `fedimint_escrow`
  - `networks` MUST include `fedimint`

These identifiers communicate mechanism compatibility only. They do not imply a shared service interface. Subtype funding payloads, timeouts, and settlement mechanics belong to the advertised service contract, the referenced schema when no contract is advertised, or the selected coordination profile.

## Selection Rules

Before selecting a descriptor, a client MUST validate:

- the event signature and address
- the descriptor version
- `expires_at`
- the required network and escrow type
- any service-schema requirements of the selected coordination profile

For a service-backed flow, the client MUST also support and validate `service.schema`.

For generic interchange, the client MUST also validate the advertised contract, `base_url`, authentication method, and required capabilities as specified by [`pontmore/escrow-http@1`](./profiles/escrow-http-v1.md). A client MAY switch from one conforming escrow to another at runtime using those descriptor facts alone.

A client MUST NOT infer availability, solvency, custody safety, resolver trustworthiness, or successful operation from a signed descriptor. Those are application trust decisions, not PIP-01 facts.

## Open Questions

1. Which additional schema languages have demonstrated interoperability need?
2. Does any compatibility fact need relay filtering strongly enough to justify a new canonical descriptor field rather than remaining in a service schema?
3. Should a later revision require an exact-byte digest of `service.schema`?
4. Should a later descriptor version make `pontmore/escrow-http@1` mandatory for every service-backed descriptor?
