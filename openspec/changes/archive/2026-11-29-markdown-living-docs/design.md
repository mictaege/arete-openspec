# Design

## Context

See proposal.md (Why) for motivation and specs/markdown-docs/spec.md for the behavior contract. The arete-gradle plugin already assembles every executed arete spec into a `SpecificationPlan` tree of `SpecificationStep` nodes (names, hierarchy, `@Narrative` sections, `refLinks`, results) and renders it through the `SpecificationWriter` SPI (`ConsoleWriter`, `HtmlWriter`). The core library needs no changes.

## Goals / Non-Goals

- **Goals**: emit one stable, diff-friendly Markdown file per `@Spec` into a versioned directory, with structure and traceability only.
- **Non-Goals**: no execution results, stdout/stderr, screenshots, or history in the Markdown; no changes to the `arete` core API; no Kotlin DSL changes in arete-ktx (Kotlin specs produce the same plan, so the writer covers them unchanged — parity decision recorded per the family spec).

## Decisions

- **Reuse the `SpecificationWriter` SPI.** Add `MarkdownWriter` and register it in `SpecificationWriter.allWriter` only when enabled. Alternative considered: a separate task/listener — rejected because the plan is already built once and shared; a third writer is the minimal seam.
- **One file per `@Spec` class.** File name derived from the spec class name (normalized like existing report file naming). Alternative: one file per feature — rejected, fragments related scenarios and complicates diffs.
- **Structure only, no results.** The writer reads names, `desc()`, narrative lines, PlantUML blocks, step labels, and `refLinks`; it ignores `resultState`, stdout/stderr, screenshots, and history. This makes output byte-stable across runs (spec requirement) — a flaky test never changes docs.
- **Narrative embedded verbatim.** `@Narrative` lines are already Markdown; PlantUML sources are emitted as fenced ` ```plantuml ` blocks so they render on GitHub/GitLab.
- **Deterministic ordering.** Spec/feature/scenario/step order comes from `AreteOrderer` at execution time; refs are sorted via `RefLink`'s `Comparable`. No extra sorting needed in the writer.
- **Opt-in via extension.** `AreteExtension` gains `markdownDocs: Boolean = false` and `markdownDocsDir: File? = null` (default `docs/specs` under rootDir), matching the existing `historyDir` pattern (property/env fallback optional, same style).

## Risks / Trade-offs

- [Risk] Markdown drift vs. code if teams forget to commit regenerated docs → Mitigation: docs are generated on every test run when enabled; CI can diff-check them.
- [Risk] Large specs produce large files → Mitigation: acceptable for v1; one-file-per-spec keeps navigation simple.
- [Trade-off] Excluding results means docs can't show "last known state" — accepted by design; CI reports remain the source for execution status.

## Migration Plan

None required — the feature is opt-in and off by default; existing consumers are unaffected.

## Open Questions

- Whether to also support Gradle property/env overrides for `markdownDocsDir` (like `ARETE_HISTORY_DIR`) — can be added later without changing behavior.
