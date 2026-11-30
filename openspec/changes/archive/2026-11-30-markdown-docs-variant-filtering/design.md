# Design

## Context

`MarkdownWriter` (arete-gradle) renders the JUnit report tree built in `SpecificationPlan` into one Markdown file per `@Spec` class. The tree is built from `TestIdentifier` parent/child relations: a `@VariableJourney` produces one container per variant ("Variant: X"), and arete core registers *every* `@Step` method under *every* variant, disabling non-matching ones via `JourneyVariantCondition` (`VariableJourneyExtension.java`). Disabled steps end up with `resultState == HIDDEN` in `SpecificationPlan` because `hiddenIfDisabled` is true for every `@Step`-annotated identifier. The HTML copy template already skips them (`markdown-macros.ftlh`); `MarkdownWriter.renderNode` does not, and it also renders children in raw discovery order. See proposal.md for motivation.

## Goals / Non-Goals

**Goals:**
- Generated Markdown shows, per variant section, only the steps that variant executes.
- Deterministic output: children sorted by step order, variant sections sorted by name.
- No change to the HTML report, the arete core API, or the report tree itself.

**Non-Goals:**
- Changing which steps are registered/disabled in the JUnit tree (core behavior stays as-is).
- Execution-result rendering in Markdown (already excluded by spec).
- arete-ktx parity: no annotation or DSL change, so no Kotlin DSL equivalent is needed.

## Decisions

**D1: Filter hidden steps at render time in `MarkdownWriter.renderNode`, not at tree-build time.**
Rationale: the report tree is shared with the HTML report, which relies on hidden steps for its own logic (e.g. `allTestTags`, history). Filtering only in the Markdown writer keeps the change minimal and mirrors the existing ftlh guard (`<#if step.resultState.hidden>`). Alternative considered: pruning hidden children in `SpecificationPlan.add` — rejected because it would change HTML report behavior.

**D2: "Hidden" means `resultState == HIDDEN`, which covers all `hiddenIfDisabled` steps.**
`SpecificationStep.resultState` maps `testResult == null` + `hiddenIfDisabled` to `HIDDEN`; `hiddenIfDisabled` is true for any `@Step`-annotated (or `@HiddenIfDisabled`) identifier. So one check `step.resultState.hidden` excludes disabled variant steps in Journeys and disabled steps in Scenarios/Descriptions alike, as required.

**D3: Sort children by the step order attribute using the same convention as `AreteOrderer`.**
`AreteOrderer` orders methods with `max(value(), order())` for `@Step`/`@ItShould` and a seq/step/value combination for `@Given`/`@When`/`@Then`. The Markdown writer applies the same effective order per leaf step (read from `step.testId` annotations), with display name as tie-break for stability. Container children (variants) are sorted by display name. Alternative considered: sorting only by display name — rejected because it would not reflect execution order (steps 1..22).

**D4: Variant sections are just container children sorted by name.**
No special "variant" type exists in `StepType`; variant containers are ordinary journey children with display name "Variant: X". Sorting all container children of a journey by display name yields alphabetical variant order for free and stays deterministic.

## Risks / Trade-offs

- [Risk] Steps without any order annotation all default to order 1, so their relative order falls back to the display-name tie-break rather than discovery order. → Mitigation: tie-break is deterministic, which is what the spec requires; arete's own specs always set explicit orders.
- [Risk] Filtering by `HIDDEN` could hide steps a user intentionally marked `@HiddenIfDisabled` in non-variant contexts. → Mitigation: this matches the HTML report's existing behavior, so Markdown and HTML stay consistent.

## Migration Plan

No migration needed: the fix only affects newly generated Markdown files. Existing generated docs are corrected on the next spec run (whitespace-insensitive write guard already handles unchanged files).

## Open Questions

- None.
