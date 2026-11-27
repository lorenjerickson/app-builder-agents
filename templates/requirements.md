# Application requirements contract
Definition-set template: 0.8.0 (candidate, unpromoted).

Status: draft / accepted. Revision: __. Owner: __. Platform profile revision: __.
Unfilled release-critical fields prevent acceptance; they are not permission to guess.

## Purpose and boundaries

- Intended users and their primary task:
- Observable successful outcome:
- Included capabilities:
- Explicit exclusions:
- Constraints and permitted defaults:
- Required integrations and environment dependencies:

## Product slice binding

- Current slice ID and [slice contract](product-slice.md):
- Smallest demonstrable, releasable outcome and why it cannot be split further:
- Existing shared requirement/constraint references reused unchanged:
- Later slices: outcome/dependencies only; detailed design deferred:

All sections below cover the current slice plus explicitly referenced shared constraints,
not the full future roadmap. Complete its required quality and recovery criteria.

## Cross-cutting rules

| ID | Rule | Tag ([S]/[D]/[A]/[P]/[K]) | Basis | Governs |
|---|---|---|---|---|

## Actors and data

- Actor profiles (purpose, goals, responsibilities, pressures, information boundary,
  lifecycle and situational variants, capacity/coverage, state awareness (aggregates,
  scope, freshness, attention condition), validation question; no invented demographics):
- Roles, resource ownership, and permission matrix:
- Entities, fields, types, validation, relationships, and uniqueness rules:
- State transitions and business invariants:
- Concurrency, retry, and duplicate-submission behavior:
- Retention, deletion, export, and audit requirements:

## Requirement (repeat with stable IDs)

### REQ-001 — [observable capability]

- Actor and desired outcome:
- Preconditions:
- Trigger and normal flow:
- Inputs and validation:
- State changes and outputs:
- Denied, invalid, empty, and failure outcomes:
- Recovery behavior:
- Acceptance scenarios (Given / When / Then):
- Dependencies and priority:
- Source and unresolved questions:

## Brand constraints

- Existing brand identity, audience/positioning inputs, and external owner:
- Naming, voice, style, factual claims, and asset constraints to preserve:
- Brand authority or delegated decision policy:

## User experience

- Navigation and complete user journeys:
- Screen/state inventory, content, and interaction rules:
- Accessibility and responsive behavior acceptance criteria:

## Quality and operations

- Performance thresholds with workload, dataset size, and measurement conditions:
- Availability and monitoring objectives, observation period, and alert rules:
- Authorization and data-protection acceptance cases:
- Deployment targets, release authority, migration and recovery requirements:
- Recovery time and acceptable data-loss limits (with measurement windows; consistent
  with availability and degraded-operation limits; essential functions listed):
- Configurable targets (dimensions, shipped defaults, overrides, legal precedence):
- Configurable rules (rule key, rule owner, scope levels, workflow steps, `[K]` seed set
  labelled "starting point, not legal advice"):
- Telemetry needed to measure user-task success:

## Traceability and decisions

| Requirement | Acceptance scenarios | Architecture / experience artifacts | Implementation | Test evidence | Runtime signals where applicable |
|---|---|---|---|---|---|
| REQ-001 | | | | | |

| Question or conflict | Owner | Resolution | Affected requirements |
|---|---|---|---|

## Acceptance

- Product intent accepted by:
- Required ambiguities resolved:
- Platform compatibility established:
- Requirement revision frozen for this run:
