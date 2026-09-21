# Contracts & Validation

Forhemit’s machine-readable contracts turn architectural boundaries into testable implementation requirements.

> The contracts are executable design specifications. They do not prove that persistence, APIs, or runtime enforcement already exist.

## Domain contracts

The vertical-slice bundle covers objects including:

- `DesiredOutcome`
- `Nonnegotiable`
- `Fact` and provenance references
- `BusinessCurrentState`
- `ScenarioVersion`
- `ScenarioReadiness`
- `ProfessionalReviewPackage`
- `ProfessionalDetermination`
- professional-sharing `ConsentRecord`
- `DisclosureRecord`
- `ExternalAIDisclosureRecord`
- common event envelope
- Jev evaluation reference

Contracts define stable identity/versioning, required fields, source authority, sensitivity, mutability, idempotency, compatibility, and example payloads.

## Jev contracts

The Jev bundle includes:

- versioned question registry;
- versioned threshold-policy registry;
- per-question input allowlists;
- minimization-policy identifiers;
- consent and disclosure references;
- reproducibility hashes and exact runtime criteria/options snapshots;
- typed probabilities, selected answer, confidence metadata, and model version;
- authority effect, fallback, override, invalidation, actor, correlation, and causation records.

Thresholds are offline hypotheses until separately calibrated. A structurally valid record is not automatically approved for production automation.

## Why schema alone is insufficient

JSON Schema validates shape. Workflow truth also depends on relationships across objects and time.

Semantic validation therefore rejects conditions such as:

- package, consent, and disclosure recipients do not match;
- consent expires before grant or disclosure;
- included and excluded categories overlap;
- a scenario is marked ready while deterministic gates fail;
- stable identifiers are duplicated;
- an unknown fact contains a concrete value;
- returned probabilities are incoherent;
- the selected answer is absent from the probability set;
- requested authority exceeds the question’s ceiling;
- supplied Jev fields exceed the registered allowlist;
- consent purpose, disclosure, or source hashes do not align.

## Current validation baseline

The published migration foundation reports:

- one valid synthetic domain conformance aggregate;
- 18 adversarial domain/workflow cases correctly rejected;
- valid Jev registry, policy, and evaluation examples;
- 7 adversarial Jev records correctly rejected;
- 13 document-graph checks passing;
- Markdown-link, Python, Bash, ShellCheck, roster, sync, and generated-report drift checks passing.

These are repository checks—not production operating evidence.

## Implementation rule

Every protected runtime command must validate both:

1. structural contract shape; and
2. semantic invariants involving authority, references, chronology, purpose, recipients, disclosure, provenance, and state transitions.

## Canonical sources

- [Domain contracts](https://github.com/stevenknowswhy/ForhemitDYI/tree/jev-optimization-foundation/contracts)
- [Jev contracts](https://github.com/stevenknowswhy/ForhemitDYI/tree/jev-optimization-foundation/jev)
- [Second-pass review](https://github.com/stevenknowswhy/ForhemitDYI/blob/jev-optimization-foundation/Forhemit%20Jev%20Second-Pass%20Review.md)
- [Validation scripts](https://github.com/stevenknowswhy/ForhemitDYI/tree/jev-optimization-foundation/scripts)
- [Adversarial tests](https://github.com/stevenknowswhy/ForhemitDYI/tree/jev-optimization-foundation/tests)
