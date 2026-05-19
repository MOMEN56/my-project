<!--
Sync Impact Report
Version change: template -> 1.0.0
Modified principles:
- Placeholder Principle 1 -> I. Simple, Teachable Code
- Placeholder Principle 2 -> II. Clear Flutter Layer Boundaries
- Placeholder Principle 3 -> III. Reusable, Localized, Responsive UI
- Placeholder Principle 4 -> IV. Production Safety Over Demo Convenience
- Placeholder Principle 5 -> V. Verify the Root Cause
Added sections:
- Delivery Guardrails
- Workflow & Quality Gates
Removed sections:
- None
Templates requiring updates:
- updated: .specify/templates/plan-template.md
- updated: .specify/templates/spec-template.md
- updated: .specify/templates/tasks-template.md
Follow-up TODOs:
- None
-->
# Makanak Vendors Constitution

## Core Principles

### I. Simple, Teachable Code
Code MUST stay small, readable, and easy to explain in a junior-level
interview. New abstractions, layers, files, or packages are allowed only when
they solve a real repeated problem. Large files, clever patterns, and
architecture for its own sake are violations because they slow learning,
reviews, and production maintenance.

### II. Clear Flutter Layer Boundaries
Presentation code MUST render state, forward user actions, and observe state
changes only. Business rules, async workflows, and side effects MUST live
outside widgets. Data code MUST focus on API calls, local storage, mapping, and
persistence. Shared cross-feature helpers belong in `lib/core/`; feature code
belongs under `lib/features/<feature_name>/`. `usecases/` MAY be added only
when the feature clearly benefits from them.

### III. Reusable, Localized, Responsive UI
User-facing text MUST not be hardcoded in widgets, and new copy MUST be ready
for localization or centralized constants until localization is wired. Reusable
dimensions, spacing, padding, radius, and text scaling SHOULD use a shared
responsive helper in `core` when that improves consistency. UI work MUST define
loading, empty, error, and success states, and ellipsis MUST be used only when
layout constraints actually require it.

### IV. Production Safety Over Demo Convenience
Every change MUST protect user trust and store compliance. Sensitive data MUST
stay out of source, logs, and UI. External data MUST be validated before use.
User-facing errors MUST be short, clear, and non-technical, while technical
details stay in safe internal logging only. New permissions, tracking,
payments, background behavior, or policy-sensitive SDKs require explicit
product need and a compliance check before shipping.

### V. Verify the Root Cause
Changes MUST solve the underlying problem with the smallest safe diff.
Engineers MUST read the existing implementation before editing, preserve the
repository style, remove dead code they touch, and avoid breaking changes
unless approved. Work is not complete until the affected behavior is checked
with analysis, tests, or documented manual verification, and status reports
MUST clearly separate what was verified from what was not.

## Delivery Guardrails

- Follow Flutter and Dart best practices practically, not dogmatically: prefer
  composition, null-safe code, `const` where it helps, and isolated
  platform-specific code.
- Do not add a dependency when the same outcome can be achieved cleanly with
  existing code. Any new dependency MUST be stable, maintained, and justified in
  the spec or plan.
- Avoid magic numbers, magic strings, and raw user-facing literals. Centralize
  reusable values where that improves clarity.
- Keep performance in mind for release builds: avoid unnecessary rebuilds,
  unnecessary allocations, blocking work on the UI thread, and state changes
  inside build methods.
- Preserve backward compatibility by default. If a risky or breaking change is
  truly needed, stop and get approval first.

## Workflow & Quality Gates

- Start every feature by reading the affected code, identifying the root cause
  or actual user need, and choosing the simplest maintainable solution.
- Plans and specs for UI work MUST state localization needs, responsive
  behavior, affected app states, and any store- or privacy-sensitive surfaces.
- Plans and tasks MUST map work to the current Flutter structure: `lib/core`,
  `lib/shared`, and `lib/features/<feature>/presentation|domain|data`, using
  extra layers only when justified.
- Before merge or handoff, run the highest-value verification available for the
  change, which normally includes `flutter analyze` plus targeted tests or
  clear manual checks.
- Reviews MUST call out architecture leaks, hidden hardcoding, unsafe error
  handling, policy risk, and unverified claims before style nits.

## Governance

This constitution overrides conflicting local habits for the Makanak Vendors
codebase and its Spec Kit artifacts. Every amendment MUST update
`.specify/memory/constitution.md` and any affected templates, guidance files,
or workflow docs in the same change. Versioning follows semantic rules: MAJOR
for incompatible governance changes or removed principles, MINOR for new
principles or materially expanded requirements, PATCH for clarifications and
wording-only updates. Compliance review is required in every plan,
implementation, and review: confirm layer boundaries, localization and
responsive expectations, safe error handling, dependency justification, and
honest verification status before calling work complete.

**Version**: 1.0.0 | **Ratified**: 2026-05-19 | **Last Amended**: 2026-05-19
