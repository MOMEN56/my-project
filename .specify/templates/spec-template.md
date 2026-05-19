# Feature Specification: [FEATURE NAME]

**Feature Branch**: `[###-feature-name]`

**Created**: [DATE]

**Status**: Draft

**Input**: User description: "$ARGUMENTS"

## Constitution Alignment *(mandatory)*

### Architecture & Ownership

- **Affected Layers**: [List which parts of `presentation`, `domain`, `data`,
  `core`, or `shared` will change]
- **Boundary Plan**: [Explain how business logic, async work, and side effects
  stay out of widgets]

### UX & Content Guardrails

- **User-Facing Copy**: [List new or changed text and how it will be localized
  or centralized]
- **Responsive Behavior**: [Explain screen-size, spacing, and layout concerns,
  including any shared helper reuse]
- **UI States**: [List loading, empty, error, and success states that must be
  handled]

### Safety & Verification

- **Policy / Privacy / Permissions**: [Call out permissions, tracking,
  payments, external links, background behavior, or note N/A]
- **Verification Plan**: [List `flutter analyze`, automated tests, and manual
  checks that will prove the change works]

## User Scenarios & Testing *(mandatory)*

<!--
  IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
  Each user story/journey must be INDEPENDENTLY TESTABLE - meaning if you implement just ONE of them,
  you should still have a viable MVP (Minimum Viable Product) that delivers value.

  Assign priorities (P1, P2, P3, etc.) to each story, where P1 is the most critical.
  Think of each story as a standalone slice of functionality that can be:
  - Developed independently
  - Tested independently
  - Deployed independently
  - Demonstrated to users independently
-->

### User Story 1 - [Brief Title] (Priority: P1)

[Describe this user journey in plain language]

**Why this priority**: [Explain the value and why it has this priority level]

**Independent Test**: [Describe how this can be tested independently - e.g.,
"Can be fully tested by [specific action] and delivers [specific value]"]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]
2. **Given** [initial state], **When** [action], **Then** [expected outcome]

---

### User Story 2 - [Brief Title] (Priority: P2)

[Describe this user journey in plain language]

**Why this priority**: [Explain the value and why it has this priority level]

**Independent Test**: [Describe how this can be tested independently]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]

---

### User Story 3 - [Brief Title] (Priority: P3)

[Describe this user journey in plain language]

**Why this priority**: [Explain the value and why it has this priority level]

**Independent Test**: [Describe how this can be tested independently]

**Acceptance Scenarios**:

1. **Given** [initial state], **When** [action], **Then** [expected outcome]

---

[Add more user stories as needed, each with an assigned priority]

### Edge Cases

- How does the UI behave in loading, empty, error, and success states?
- What user-facing message appears when the action fails?
- What happens on smaller screens, larger screens, or with longer translated
  text?
- How does the feature react when required API fields are missing, null, or
  incorrectly typed?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST [specific capability, e.g., "allow vendors to review
  new orders"]
- **FR-002**: System MUST [specific capability, e.g., "validate required input
  before submitting changes"]
- **FR-003**: Users MUST be able to [key interaction, e.g., "retry a failed
  network action"]
- **FR-004**: System MUST [data requirement, e.g., "persist or refresh data
  from the correct source"]
- **FR-005**: System MUST [behavior, e.g., "surface clear user-facing feedback
  for success and failure"]

*Example of marking unclear requirements:*

- **FR-006**: System MUST authenticate users via [NEEDS CLARIFICATION: auth
  method not specified - email/password, SSO, OAuth?]
- **FR-007**: System MUST retain user data for [NEEDS CLARIFICATION: retention
  period not specified]

### Quality Constraints *(mandatory)*

- **QC-001**: [Define where user-facing text will live and how localization or
  centralization will be handled]
- **QC-002**: [Define responsive layout expectations and any shared sizing
  helper usage]
- **QC-003**: [Define how technical failures will be mapped to short,
  user-friendly messages]
- **QC-004**: [List dependency, permission, privacy, or store-compliance
  constraints]
- **QC-005**: [List the minimum verification needed before the work can be
  called done]

### Key Entities *(include if feature involves data)*

- **[Entity 1]**: [What it represents, key attributes without implementation]
- **[Entity 2]**: [What it represents, relationships to other entities]

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: [Measurable metric, e.g., "Vendors complete the primary flow in
  under 2 minutes"]
- **SC-002**: [Measurable metric, e.g., "Primary screen shows correct loading,
  success, and failure feedback in every tested path"]
- **SC-003**: [User metric, e.g., "90% of test users complete the flow without
  guidance on the first attempt"]
- **SC-004**: [Quality metric, e.g., "No new analyzer errors or critical
  regressions are introduced"]

## Assumptions

- [Assumption about target users, e.g., "Users have stable internet
  connectivity during the primary flow"]
- [Assumption about scope boundaries, e.g., "The existing authentication flow
  remains unchanged"]
- [Assumption about data/environment, e.g., "The current API contract is still
  valid"]
- [Dependency on existing system/service, e.g., "Requires access to the
  existing vendor orders endpoint"]
