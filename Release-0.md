# Release 0

## Goal

Release 0 implements the complete deterministic California ESOP exploration workflow **without depending on Jev**.

The purpose is to prove that the owner can move safely from destination capture through professional feedback using explicit authority, consent, provenance, disclosure, invalidation, and audit controls.

## Required capabilities

### Domain workflow

- persist immutable destination versions and owner-authored nonnegotiables;
- persist business facts with provenance, status, effective date, sensitivity, freshness, uncertainty, and conflicts;
- create immutable exploratory scenario versions under explicit assumptions;
- calculate deterministic readiness separately from any future model signal;
- create versioned, purpose-specific professional review packages;
- preserve attributed professional questions, requests, feedback, and determinations;
- record owner acknowledgment and safe next route.

### Authority and privacy

- enforce identity, assignment, policy, consent, contract, and domain gates in order;
- separate professional-sharing consent from external-AI consent;
- show exactly what will be shared, with whom, for what purpose, and for how long;
- create immutable disclosure records before transmission;
- support revocation and downstream invalidation;
- ensure the private owner workspace is not exposed to the professional collaboration surface.

### Reliability and audit

- use transactional writes for aggregate version, audit event, and outbox message;
- use idempotency keys for externally retriable commands;
- deduplicate boundary deliveries with inbox records;
- preserve append-only audit, causation, correlation, actor, source, and version metadata;
- keep the manual workflow complete when external services are unavailable.

## Suggested implementation order

1. **Application skeleton:** modular monolith, module interfaces, database migrations, configuration, and test harness.
2. **Destination:** versioning, nonnegotiables, contradiction handling, owner confirmation.
3. **Business Snapshot:** facts, provenance, unknown states, conflicts, owner confirmation.
4. **Scenario:** immutable scenario/readiness versions and deterministic gates.
5. **Consent and Package:** recipient/purpose binding, package manifest, disclosure-before-transmission.
6. **Professional collaboration:** assignments, attributed responses, owner acknowledgment.
7. **Audit and delivery:** outbox/inbox, idempotency, invalidation, tamper-evident event history.
8. **End-to-end acceptance suite:** happy path plus adversarial authorization, chronology, recipient, purpose, conflict, and revocation cases.

## Definition of done

Release 0 is complete only when:

- all five stages work end to end through the manual path;
- every protected transition is enforced at runtime, not only documented;
- invalid consent, recipients, purposes, chronology, categories, gates, and authority states are rejected;
- disclosure occurs before external transmission;
- changes to source state invalidate dependent outputs;
- failures are recoverable and do not duplicate delivery;
- professional output remains attributed and distinct from platform state;
- no Jev call is required for successful completion.

## What follows

**Release 1** introduces selected registered Jev questions in shadow mode. Shadow evaluations may be measured and audited but cannot alter workflow state.

## Canonical sources

- [Migration checklist](https://github.com/stevenknowswhy/ForhemitDYI/blob/jev-optimization-foundation/Jev%20Repository%20Migration%20Checklist.md)
- [Vertical-slice specification](https://github.com/stevenknowswhy/ForhemitDYI/blob/jev-optimization-foundation/California%20ESOP%20Exploration%20Vertical%20Slice.md)
- [Implementation architecture](https://github.com/stevenknowswhy/ForhemitDYI/blob/jev-optimization-foundation/California%20ESOP%20Vertical%20Slice%20Implementation%20Architecture.md)
