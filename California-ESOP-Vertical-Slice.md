# California ESOP Vertical Slice

## Decision status

This is the first locked, buildable Forhemit product slice.

The target user is a controlling owner of a privately held California operating business who is considering a transition in approximately 1–3 years and wants to explore meaningful employee ownership. The owner brings an existing qualified professional for review.

California and federal references define the initial policy and review context. They do not make the platform a legal, tax, ERISA, securities, fiduciary, valuation, or lending authority.

## Intended owner outcome

At the end of the slice, the owner has:

1. a versioned desired destination;
2. a sourced, uncertainty-preserving business snapshot;
3. one attributed exploratory ESOP scenario;
4. a package authorized for a named professional and stated purpose;
5. structured questions, feedback, requests, or determinations from that professional; and
6. an explicit acknowledgment and safe next route.

The slice helps answer:

> What do I want, what do we currently know, what would an ESOP path require us to investigate, and what does my qualified professional say we should examine next?

It does **not** answer whether an ESOP is legally, financially, or tax-wise appropriate, feasible, compliant, or recommended.

## Stage map

| Stage | Owning module | Key deterministic boundary | Human authority |
| --- | --- | --- | --- |
| Destination | Destination, coordinated by Journey | Required dimensions, contradictions, disclosure acknowledgment, version confirmation | Owner defines and confirms intent |
| Business Snapshot | Business Reality | Material facts have provenance/status; unknown and conflicting facts stay visible | Owner confirms owner-stated facts; professionals verify within scope |
| ESOP Scenario Exploration | Scenario | Confirmed source versions, explicit assumptions, no failed hard gate | Owner acknowledges exploration; professionals determine feasibility |
| Professional Review Package | Review Package with Consent & Access and Policy | Exact recipient, purpose, package version, consent, manifest, disclosure | Owner authorizes sharing |
| Professional Review | Professional Review | Authenticated assignment, preserved attribution, bounded review scope | Qualified professional authors feedback; owner acknowledges it |

## Explicit non-goals

The initial slice excludes:

- transaction execution and closing;
- ESOP plan design, trust formation, administration, or fiduciary execution;
- legal, tax, valuation, investment, lending, securities, or ERISA determinations;
- valuation, tax-treatment, financing-capacity, or proceeds calculations;
- recommendation of ESOP over another path;
- professional ranking, approval, or credential verification;
- underwriting, financing requests, employee solicitation, voting, or ownership administration;
- automated access, consent, disclosure, or policy decisions;
- raw-document transmission to Jev.

Any work beyond Professional Review requires a separately approved slice.

## Gate precedence

```text
Identity
→ Role / assignment
→ Policy
→ Consent & Access
→ Contract validation
→ Domain invariants
→ Jev signal, if registered and authorized
→ Human confirmation, when required
→ Command effect
```

A Jev result cannot convert a denial, missing consent, invalid contract, unresolved hard constraint, or failed domain invariant into an allowed action.

## Architecture

Release 0 uses a **modular monolith with explicit trust boundaries**:

- private owner workspace;
- private document vault;
- transactional domain persistence and outbox;
- separately authorized professional collaboration surface;
- replaceable Jev adapter;
- append-only audit and disclosure records.

A conceptual engine becomes a module boundary first—not a microservice by default.

## Canonical specifications

- [Full vertical-slice contract](https://github.com/stevenknowswhy/ForhemitDYI/blob/jev-optimization-foundation/California%20ESOP%20Exploration%20Vertical%20Slice.md)
- [Implementation architecture](https://github.com/stevenknowswhy/ForhemitDYI/blob/jev-optimization-foundation/California%20ESOP%20Vertical%20Slice%20Implementation%20Architecture.md)
