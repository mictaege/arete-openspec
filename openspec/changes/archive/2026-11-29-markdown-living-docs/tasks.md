# Tasks

## 1. Extension configuration

- [x] 1.1 Add `markdownDocs` (default `false`) and `markdownDocsDir` (default `null` → `docs/specs` under rootDir) to `AreteExtension` in arete-gradle; verify `./gradlew test` in arete-gradle still passes

## 2. MarkdownWriter implementation

- [x] 2.1 Implement `MarkdownWriter : SpecificationWriter` in arete-gradle emitting one `.md` per `@Spec` (name, desc, narrative verbatim, PlantUML as fenced blocks, feature/scenario headings, Given/When/Then lists, ref links); verify new `MarkdownWriterTest` passes with `./gradlew test`
- [x] 2.2 Exclude results/stdout/screenshots/history from the writer output; verify a failing-then-passing scenario produces byte-identical Markdown in `MarkdownWriterTest`
- [x] 2.3 Register `MarkdownWriter` in `SpecificationWriter.allWriter` only when `markdownDocs` is true, writing to `markdownDocsDir`; verify disabled-by-default writes nothing in plugin tests

## 3. End-to-end validation

- [x] 3.1 Enable the feature in arete-gradle-test, run `./gradlew test` there, and verify the demo travel_agency specs produce the expected Markdown files under the configured directory

## Workflow follow-up

- Create same-named `markdown-living-docs` changes in the affected repos (arete-gradle; record arete-ktx parity decision) and archive together at release time per the family spec
