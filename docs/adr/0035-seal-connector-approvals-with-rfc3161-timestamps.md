# ADR-0035: Seal connector approvals with RFC 3161 timestamps

- Status: Proposed
- Date: 2026-12-16
- Issue: [#209](https://github.com/dac-plane/dac-plane/issues/209)

## Context

A customer who reads a connector's effect, such as a GitHub comment, can't
tell from dac-plane's records alone whether the approval existed before the
call. The grant, the call and the result carry times that dac-plane wrote
itself. An RFC 3161 token from a time-stamping authority (TSA) gives a time
that dac-plane can't move: the approval existed no later than the token's
`genTime`.

Three facts in the current code shape the design. `decide` issues the
allow-once or standing grant for an approval in the decision's transaction
(`internal/application/attention.go`). `callConnector` retires a one-time
grant when it authorizes the call, so the stored grant row stops matching
the bytes that were sealed (`internal/application/connector_call.go`). The
connector path records a `ConnectorResult` and emits no `EnforcementReceipt`;
only governed actions do (`internal/worker/governed.go`). Connectors are
external adapters and never see grants.

## Decision

Sealing is off unless a tenant turns it on. The setting is `off`,
`best_effort` or `required`. The TSA URLs and the trust anchors are
configuration. No contract or schema names a TSA or any public log.

**What is sealed.** Two records, each as the exact bytes that
`contracts.CanonicalJSON` produces:

1. **A, the grant as issued.** The `AuthorityGrant` from `decide`, before any
   `retired_at` or `revoked_at` is set.
2. **C, the `ConnectorResult`.** No new receipt type. The result's
   `operation_id` links it to the `ConnectorExecution` and to the one-time
   grant, which carry the same operation.

**Where they are kept.** A new append-only table, `authority_seals`, keyed by
tenant and record, holds the sealed bytes, the token, the token's `genTime`
and the state (`pending`, `sealed` or `unsealed`). The grant table is not
changed. A seal row is never updated after it reaches `sealed` or `unsealed`.

**When.** `decide` inserts the grant and a `pending` seal row for A in the
same transaction. The TSA request runs after commit, from the outbox, so no
database transaction waits on the network. C is sealed the same way after
the result is recorded.

**Who checks before the call.** The gateway, in `callConnector`, before
`identity.Authorize`. It loads A's seal and verifies the token over the
stored bytes against the configured trust anchors. It also checks that those
bytes decode to the grant being spent, with the same ID, operation,
`input_digest` and scope. With `required`, a call whose approval is still
`pending` or failed verification returns a retryable "approval not sealed"
error, and the grant is not spent. With `best_effort`, the call proceeds,
and a seal still `pending` at that point is marked `unsealed`. The customer
then sees that this call has no proven lower bound. If no TSA answers for C,
the result is sealed later, which only moves the upper bound later.

**The verifier.** In Go, on a maintained RFC 3161 library with strict DER
parsing. One candidate is `github.com/digitorus/timestamp`, which Sigstore's
timestamp authority depends on; the implementation PR makes the final
choice. Beyond the library, the verifier requires: the
message imprint over the sealed bytes; the `messageDigest` attribute; the
signature over the signed attributes; a signing-certificate attribute,
`ESSCertIDv2` or `ESSCertID`, that must be present and match the signer; the
critical `timeStamping` extended key usage; and a chain to a configured
anchor, valid at `genTime`. Revocation is not checked by default. A token is
judged by the chain as it stood at `genTime`, and a TSA certificate revoked
later for key compromise is handled by removing or replacing that anchor in
configuration. An optional OCSP or CRL check can follow in a later record.

**What the customer checks.** The customer gets A and C with their tokens.
From the effect's ID or URL in C's output, the customer fetches the effect
from the provider directly, such as the comment from the GitHub API, and
doesn't compare it against a bundled copy. The order holds when A's
`genTime` is no later than the provider's `created_at`, the provider's
`created_at` is no later than C's `genTime`, and the published body is the
approved input.

## Consequences

- Turning sealing on adds one TSA request per approval and one per result,
  both off the request path. With `required`, a TSA outage delays approved
  connector calls until a seal arrives. It never spends a grant.
- The new table needs a migration. Existing tenants are unaffected until they
  turn sealing on.
- Later records decide how the customer receives A, C and the tokens through
  the Surface API, and whether runtime approvals in governed actions get the
  same seal.
- The order is proven only against the TSA's clock and the provider's
  `created_at`. A provider that lets the caller set that time doesn't give a
  bound.
