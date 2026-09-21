# Jev Decision Layer

## What Jev is

Jev—TypeSafe System One—is a typed, probabilistic decision primitive for bounded ambiguity.

It accepts authorized, minimized state and a caller-defined question, then returns one of three typed forms:

- **Noul:** probability of a yes/no proposition.
- **Choice:** a selected caller-defined option plus the complete probability distribution.
- **Score:** a probability-weighted position on a caller-defined ordered rubric.

Jev does not generate prose, extract fields, calculate financial outputs, enforce authorization, or invent candidate options.

## Architectural position

```text
Authorized domain state
→ Owning module
→ Deterministic preconditions
→ Consent + minimization
→ Versioned Jev question
→ Typed result + full probabilities
→ Versioned threshold policy
→ Signal, confirmation, reversible route, or abstention
→ Owning module records the outcome
```

Jev never writes source-of-truth domain state directly.

## Permitted uses

| Workflow point | Jev may assist with | Maximum initial posture |
| --- | --- | --- |
| Destination | Completeness, contradiction, next clarification | Signal or owner-confirmed proposal |
| Journey | Next step among already-permitted routes | Shadow mode before any reversible routing |
| Scenario | Readiness, missing context, escalation | Signal only |
| Review package | Unsupported claims, attribution gaps, conflicts, advice-like language | Signal only |
| Professional review | Organizing already-recorded feedback | Never a professional determination |

## Prohibited authority

Jev must not be the final authority for:

- identity, roles, permissions, authentication, or tenant isolation;
- consent, disclosure, access grants, expiry, or revocation;
- policy or compliance enforcement;
- valuation, tax, proceeds, DSCR, financing, or other exact calculations;
- legal, tax, securities, ERISA, lending, fiduciary, credential, or professional determinations;
- modifying owner intent or relaxing a nonnegotiable;
- selecting a winning scenario, professional, lender, buyer, or closing path;
- converting model output into fact or provenance;
- deciding whether private data may leave the owner workspace.

A deterministic rule always overrides a Jev result.

## Required controls

Every evaluation requires:

- a registered, versioned question;
- a separately versioned threshold policy;
- declared maximum authority and fallback;
- purpose-specific external-AI consent;
- a machine-readable input allowlist and minimization policy;
- an immutable disclosure record made before transmission;
- source object/version references and reproducibility hashes;
- full typed probabilities and returned model version;
- actor, correlation, causation, action, fallback, override, and invalidation records;
- a complete manual path.

Initial pilot contracts prohibit excerpts and raw documents.

## Rollout

1. Build [[Release 0]] without a Jev dependency.
2. Run selected questions in shadow mode.
3. Compare results with labeled human outcomes.
4. Measure calibration, abstention, fallback, false advancement, and boundary violations.
5. Enable only evidence-supported, low-risk, reversible effects.

## Canonical sources

- [Jev Decision Layer Architecture](https://github.com/stevenknowswhy/ForhemitDYI/blob/jev-optimization-foundation/Jev%20Decision%20Layer%20Architecture.md)
- [Jev contract registry](https://github.com/stevenknowswhy/ForhemitDYI/tree/jev-optimization-foundation/jev)
- [Second-pass adversarial review](https://github.com/stevenknowswhy/ForhemitDYI/blob/jev-optimization-foundation/Forhemit%20Jev%20Second-Pass%20Review.md)
