# Forhemit

Forhemit is a proposed **local-first ownership-transition platform** for business owners exploring a sale to employees.

The first product slice focuses on a controlling owner of a privately held California operating business exploring an **Employee Stock Ownership Plan (ESOP)** within a 1–3 year horizon. It ends after qualified-professional feedback and owner acknowledgment—not transaction execution or closing.

> **Current status:** implementation specification and executable contracts. There is not yet a runnable product.

## Start here

| If you want to understand… | Read |
| --- | --- |
| What Forhemit is building now | [[Product Direction]] |
| The complete five-stage owner workflow | [[California ESOP Vertical Slice]] |
| Where Jev fits—and where it cannot decide | [[Jev Decision Layer]] |
| The first implementation milestone | [[Release 0]] |
| Privacy, consent, and advice boundaries | [[Security, Consent & Professional Boundaries]] |
| Machine-readable contracts and validation | [[Contracts & Validation]] |

## The first workflow

```text
Destination
→ Business Snapshot
→ ESOP Scenario Exploration
→ Professional Review Package
→ Professional Review
→ Owner Acknowledgment / Safe Next Route
```

The owner brings the goal. The platform organizes the goal. Qualified professionals determine the path. A transaction team—not this initial product slice—would execute it.

## Core boundaries

- Owner intent, platform scenarios, and professional determinations remain separate.
- Nonnegotiables are never silently relaxed.
- The platform organizes and explores; it does not provide legal, tax, valuation, lending, investment, or fiduciary advice.
- Jev supplies bounded typed signals inside an owning module. It is not an advisor, autonomous agent, engine, or source of truth.
- Deterministic policy, authorization, consent, and domain gates always take precedence.
- Sensitive information is purpose-limited, minimized, disclosed before transmission, and auditable.

## Canonical sources

The Wiki is an orientation layer, not a replacement for the repository’s versioned specifications and contracts.

- [Repository](https://github.com/stevenknowswhy/ForhemitDYI)
- [Current Jev migration branch](https://github.com/stevenknowswhy/ForhemitDYI/tree/jev-optimization-foundation)
- [README](https://github.com/stevenknowswhy/ForhemitDYI/blob/jev-optimization-foundation/README.md)
- [Document Index](https://github.com/stevenknowswhy/ForhemitDYI/blob/jev-optimization-foundation/DOCUMENT-INDEX.md)

Nothing in this Wiki constitutes legal, tax, investment, valuation, lending, securities, ERISA, or fiduciary advice.
