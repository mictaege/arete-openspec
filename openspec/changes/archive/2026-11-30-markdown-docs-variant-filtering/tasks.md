# Tasks

## 1. MarkdownWriter rendering fix (arete-gradle)

- [x] 1.1 In `MarkdownWriter.renderNode`, skip steps with `resultState.hidden` (all `hiddenIfDisabled` steps) — verify with a new `MarkdownWriterTest` case using a variable-journey fixture where only the matching variant's step is rendered and disabled steps are absent from Scenarios/Descriptions too (`./gradlew test --tests MarkdownWriterTest` in arete-gradle passes)
- [x] 1.2 Sort rendered children by step order (same `max(value, order)` / seq-step-value convention as `AreteOrderer`, display name as tie-break) and sort container children (variant sections) by display name — verify with a `MarkdownWriterTest` case asserting steps appear in order 1,2,3 and variant sections alphabetically

## 2. Verification

- [x] 2.1 Run the full arete-gradle test suite (`./gradlew test` in ~/projects/arete-gradle) and confirm all tests pass, including existing `MarkdownWriterTest`/`MarkdownTemplateTest` cases
- [x] 2.2 Run the arete-gradle-test consumer (`./gradlew test` in ~/projects/arete-gradle-test) to confirm end-to-end report/markdown generation still works with the plugin change (consumer runs end-to-end; its failing travel_agency demo specs fail identically without this change — pre-existing intentional demo failures)
