<!--
SYNC IMPACT REPORT
==================
Version change: (none) → 1.0.0
New constitution — initial ratification.

Modified principles: N/A (first version)

Added sections:
  - Core Principles (I–VI)
  - Compliance & Legal Requirements
  - Development Workflow
  - Governance

Removed sections: N/A

Templates reviewed:
  - .specify/templates/plan-template.md       ⚠ pending — review for Constitution Check alignment
  - .specify/templates/spec-template.md       ⚠ pending — verify mandatory sections match principles
  - .specify/templates/tasks-template.md      ⚠ pending — confirm task categories reflect testing & compliance principles

Deferred TODOs: None
-->

# Kassensystem Constitution

## Core Principles

### I. Data Integrity & Immutability

Every financial transaction recorded in the system MUST be immutable once committed.
No transaction record may be deleted or silently overwritten.
All mutations MUST pass through explicit, audited write paths.
Storage layer MUST guarantee durability (fsync / WAL / equivalent) before confirming a transaction to the caller.

### II. Compliance by Design (KassenSichV / TSE)

The system MUST comply with the German Kassensicherungsverordnung (KassenSichV).
Every transaction MUST be signed by a certified Technical Security Device (TSE) before the receipt is printed.
Transaction numbers MUST be sequential and gap-free within a TSE context.
All DSFinV-K export fields MUST be derivable from stored data without reconstruction or approximation.
Compliance requirements override convenience; no shortcut that breaks fiscal law is acceptable.

### III. Offline-First Operation

The POS terminal MUST remain fully operational when network connectivity is unavailable.
All critical workflows (sale, refund, receipt printing) MUST function without an active internet connection.
Data synchronisation to a back-office or cloud service MUST be eventual and conflict-safe.
The system MUST queue TSE-signed transactions locally and sync them once connectivity is restored.

### IV. Test-First (NON-NEGOTIABLE)

TDD is mandatory for all business logic and fiscal paths:
  1. Write failing tests describing the required behaviour.
  2. Obtain approval that the tests correctly capture the requirement.
  3. Only then write production code to make the tests pass.
Red-Green-Refactor cycle MUST be enforced.
Fiscal transaction paths (sale, void, refund, end-of-day) MUST have ≥ 90 % branch coverage.
Integration tests MUST cover TSE signing, receipt generation, and DSFinV-K export.

### V. Modularity & Separation of Concerns

The codebase MUST be structured into independent modules with explicit contracts:
  - `core/` — domain logic (cart, pricing, discounts)
  - `fiscal/` — TSE integration, receipt numbering, DSFinV-K
  - `storage/` — persistence layer abstraction
  - `ui/` — operator-facing interface
  - `sync/` — back-office / cloud synchronisation

No module may import from a sibling module's internal packages; only published interfaces are allowed.
Each module MUST be independently testable in isolation.

### VI. Observability & Auditability

Every transaction and system event MUST be written to a structured, append-only audit log.
Log entries MUST include: timestamp (ISO-8601, UTC), operator ID, transaction ID, event type, and outcome.
Errors MUST be written to stderr / a dedicated error log; they MUST NOT be silently swallowed.
The system MUST expose health and diagnostic endpoints consumable by back-office tooling.

## Compliance & Legal Requirements

- **KassenSichV** (Kassensicherungsverordnung) is binding from day one; no feature may be released to production that would cause a non-compliant state.
- **DSFinV-K** (Digitale Schnittstelle der Finanzverwaltung für Kassensysteme) export MUST be supported and validated against the official schema.
- **GoBD** (Grundsätze zur ordnungsmäßigen Führung und Aufbewahrung von Büchern) record-retention rules (10 years) MUST be considered in the storage and archival design.
- Changes that affect fiscal output require a dedicated compliance review step before merging.

## Development Workflow

1. **Specification first** — every feature starts with a spec in `.specify/memory/specs/`.
2. **Compliance review** — specs touching fiscal paths require explicit sign-off against Principle II before implementation begins.
3. **Test-first** — follow Principle IV without exception.
4. **Code review** — all PRs require at least one reviewer; fiscal-path PRs require two.
5. **Integration gate** — PRs MUST pass the full integration test suite (including TSE mock) before merge.
6. **Changelog** — every merged PR MUST update `CHANGELOG.md` following Keep a Changelog conventions.

## Governance

This constitution supersedes all other practices, guidelines, and conventions.
Amendments follow semantic versioning (see below) and MUST be documented in this file.

**Amendment procedure:**
1. Open a discussion describing the proposed change and its rationale.
2. Reach consensus among active contributors (majority vote if needed).
3. Update this document, increment the version, and set `LAST_AMENDED_DATE` to the amendment date.
4. Communicate the change to all contributors and update any impacted templates or agent files.

**Versioning policy:**
- MAJOR — backward-incompatible removal or redefinition of an existing principle.
- MINOR — new principle or section added, or materially expanded guidance.
- PATCH — clarifications, wording improvements, typo fixes, non-semantic refinements.

All PRs and reviews MUST verify compliance with this constitution.
Complexity MUST be justified; when in doubt, favour the simpler, more auditable solution (YAGNI + fiscal safety).

**Version**: 1.0.0 | **Ratified**: 2026-02-25 | **Last Amended**: 2026-02-25
