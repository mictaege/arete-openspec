# Proposal

## Why

Arete specs are a rich source of knowledge about a system's purpose, requirements, and behavior, but that knowledge is hard to extract: it lives inside JUnit test classes and is only rendered as HTML/console reports meant for reviewing a test run. Finding a specific fact — or asking an AI agent "does the system behave in a certain way?" — requires reading test code. The specs should also serve as versioned, reviewable living documentation. This change adds a Markdown export of the specification structure so it can be committed to the repository, diffed in review, and queried by humans and AI alike.

## What Changes

- New `MarkdownWriter` in `arete-gradle` implementing the existing `SpecificationWriter` SPI. It emits one Markdown file per `@Spec` class containing the spec name/description, `@Narrative` prose verbatim (PlantUML diagrams as fenced code blocks), features and scenarios as headings with Given/When/Then steps, and `@Ref` traceability links (resolved via the existing `RefLink` model).
- The export contains structure only: no execution results, stdout/stderr, screenshots, or history. Flaky test outcomes must never change the documentation; only intended structural changes (new/changed scenarios, post-conditions) produce diffs.
- New opt-in configuration on the `arete { }` Gradle extension: `markdownDocs` (default `false`) and `markdownDocsDir` (default `docs/specs` under the root project). When disabled, no writer is registered and nothing is written.
- No changes to the `arete` core library; the `SpecificationPlan`/`SpecificationStep` model already carries everything needed.

## Capabilities

### New Capabilities

- `markdown-docs`: The arete Gradle plugin can generate version-controlled Markdown living documentation from executed arete specs — one file per `@Spec`, with narratives, scenario structure, and external reference links, excluding execution results.

### Modified Capabilities

- (none)

## Impact

- `arete-gradle`: new `MarkdownWriter` class, registration in `SpecificationWriter.allWriter` gated by extension config, two new `AreteExtension` properties, tests (`MarkdownWriterTest` following the existing writer test pattern).
- `arete-ktx`: no DSL change expected — Kotlin DSL specs produce the same `SpecificationPlan`, so the writer works for them unchanged. Parity decision recorded here per the family spec: consciously no Kotlin-specific equivalent needed.
- `arete-gradle-test`: used to validate end-to-end that a demo spec produces the expected Markdown file.
- Consumers enable it explicitly; default behavior of the plugin is unchanged.
