---
description: "Task list template for feature implementation"
---

# Tasks: [FEATURE NAME]

**Input**: Design documents from `/specs/[###-feature-name]/`

**Prerequisites**: plan.md (required), spec.md (required for user stories),
research.md, data-model.md, contracts/

**Tests**: Include verification tasks whenever behavior changes. Prefer
`flutter analyze` plus targeted unit, widget, or integration tests. If
automation is not practical, add explicit manual verification tasks.

**Organization**: Tasks are grouped by user story to enable independent
implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Flutter app**: `lib/`, `test/`, `assets/`, platform folders at repository
  root
- **Feature code**: `lib/features/<feature_name>/presentation|domain|data`
- **Shared code**: `lib/core/` and `lib/shared/`
- **Tests**: `test/features/<feature_name>/...` or the closest existing test
  path

<!--
  ============================================================================
  IMPORTANT: The tasks below are SAMPLE TASKS for illustration purposes only.

  The /speckit-tasks command MUST replace these with actual tasks based on:
  - User stories from spec.md (with their priorities P1, P2, P3...)
  - Feature requirements from plan.md
  - Entities from data-model.md
  - Endpoints from contracts/

  Tasks MUST be organized by user story so each story can be:
  - Implemented independently
  - Tested independently
  - Delivered as an MVP increment

  DO NOT keep these sample tasks in the generated tasks.md file.
  ============================================================================
-->

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm structure, shared inputs, and verification approach before
feature work starts

- [ ] T001 Confirm affected feature paths and target layers from `plan.md`
- [ ] T002 Add or update localization keys, config entries, or shared constants
      required for the feature
- [ ] T003 [P] Prepare verification scaffolding such as test files, mocks,
      fixtures, or a manual QA checklist

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before any user story
can be implemented

**CRITICAL**: No user story work can begin until this phase is complete

Examples of foundational tasks (adjust based on your project):

- [ ] T004 Define or update entities and repository contracts only where the
      feature truly needs them
- [ ] T005 [P] Implement or extend remote and local data sources plus safe
      model mapping in `lib/features/[feature_name]/data/`
- [ ] T006 [P] Add or update state management and orchestration outside the UI
      layer in `lib/features/[feature_name]/presentation/manager/`
- [ ] T007 Add error mapping so user-facing messages stay clear and
      non-technical
- [ ] T008 Add shared responsive helpers or reusable widgets only if the
      feature needs them in more than one place
- [ ] T009 Review dependencies, permissions, tracking, payments, or other
      store-compliance impact before UI completion

**Checkpoint**: Foundation ready - user story implementation can now begin in
parallel

---

## Phase 3: User Story 1 - [Title] (Priority: P1)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 1

- [ ] T010 [P] [US1] Add unit, cubit, repository, or mapper coverage in
      `test/features/[feature_name]/[path].dart`
- [ ] T011 [P] [US1] Add widget, integration, or explicit manual verification
      coverage for the primary user journey

### Implementation for User Story 1

- [ ] T012 [P] [US1] Implement domain or data changes in
      `lib/features/[feature_name]/domain/` and `lib/features/[feature_name]/data/`
- [ ] T013 [US1] Implement state updates in
      `lib/features/[feature_name]/presentation/manager/`
- [ ] T014 [US1] Build or update screens and widgets in
      `lib/features/[feature_name]/presentation/views/` and `widgets/`
- [ ] T015 [US1] Add loading, empty, error, and success states with localized
      copy
- [ ] T016 [US1] Apply responsive sizing, reusable constants, and safe
      validation rules
- [ ] T017 [US1] Run `flutter analyze` and story-specific verification

**Checkpoint**: User Story 1 should now be functional and testable on its own

---

## Phase 4: User Story 2 - [Title] (Priority: P2)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 2

- [ ] T018 [P] [US2] Add unit, cubit, repository, or mapper coverage in
      `test/features/[feature_name]/[path].dart`
- [ ] T019 [P] [US2] Add widget, integration, or explicit manual verification
      coverage for the primary user journey

### Implementation for User Story 2

- [ ] T020 [P] [US2] Implement domain or data changes in the required feature
      paths
- [ ] T021 [US2] Implement state updates in the required manager path
- [ ] T022 [US2] Implement UI changes in the required view and widget paths
- [ ] T023 [US2] Integrate with existing shared components without leaking
      business logic into the UI

**Checkpoint**: User Stories 1 and 2 should both work independently

---

## Phase 5: User Story 3 - [Title] (Priority: P3)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 3

- [ ] T024 [P] [US3] Add unit, cubit, repository, or mapper coverage in
      `test/features/[feature_name]/[path].dart`
- [ ] T025 [P] [US3] Add widget, integration, or explicit manual verification
      coverage for the primary user journey

### Implementation for User Story 3

- [ ] T026 [P] [US3] Implement domain or data changes in the required feature
      paths
- [ ] T027 [US3] Implement state updates in the required manager path
- [ ] T028 [US3] Implement UI changes in the required view and widget paths

**Checkpoint**: All user stories should now be independently functional

---

[Add more user story phases as needed, following the same pattern]

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] TXXX [P] Update documentation or quickstart guidance
- [ ] TXXX Remove dead code, unused imports, and temporary scaffolding
- [ ] TXXX Improve performance hotspots or rebuild behavior if needed
- [ ] TXXX [P] Add extra automated coverage for shared risky paths
- [ ] TXXX Re-run `flutter analyze` and final verification

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - blocks all user
  stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
- User stories can then proceed in parallel if capacity allows
- Or sequentially in priority order (P1 -> P2 -> P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational - no dependencies on
  other stories
- **User Story 2 (P2)**: Can start after Foundational - may integrate with US1
  but should stay independently testable
- **User Story 3 (P3)**: Can start after Foundational - may integrate with US1
  and US2 but should stay independently testable

### Within Each User Story

- Write tests or define manual verification before implementation when the risk
  justifies it
- Data and state management before final UI wiring
- Core implementation before integration
- Story complete before moving to the next priority

### Parallel Opportunities

- Setup tasks marked [P] can run in parallel
- Foundational tasks marked [P] can run in parallel within Phase 2
- Once Foundational completes, user stories can start in parallel if team
  capacity allows
- Verification tasks marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team
  members

---

## Parallel Example: User Story 1

```text
Task: "Add unit, cubit, repository, or mapper coverage in test/features/[feature_name]/[path].dart"
Task: "Add widget, integration, or explicit manual verification coverage for the primary user journey"
Task: "Implement domain or data changes in lib/features/[feature_name]/domain/ and data/"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational
3. Complete Phase 3: User Story 1
4. Stop and validate User Story 1 independently
5. Demo or ship if ready

### Incremental Delivery

1. Complete Setup + Foundational -> foundation ready
2. Add User Story 1 -> test independently -> demo or ship
3. Add User Story 2 -> test independently -> demo or ship
4. Add User Story 3 -> test independently -> demo or ship
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps the task to a specific user story for traceability
- Each user story should be independently completable and testable
- Record what was verified and what was not verified before marking work done
- Commit after each task or logical group
- Stop at checkpoints to validate the story independently
- Avoid vague tasks, same-file conflicts, and cross-story dependencies that
  break independence
