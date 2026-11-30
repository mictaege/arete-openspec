# Spec Delta

## MODIFIED Requirements

### Requirement: Markdown files contain the specification structure
Each generated Markdown file SHALL contain the spec display name and description, the narrative prose with diagrams as fenced code blocks, and the feature/scenario hierarchy with Given/When/Then steps as a structured list. Steps that are disabled for the rendered container — in particular `@Step`s of other variants in a `@VariableJourney` variant section, but also any other hidden/disabled step in Scenarios, Descriptions or Journeys — SHALL NOT be rendered.

#### Scenario: Structure is rendered
- **WHEN** a spec class with a `@Narrative`, one `@Feature`, and one `@Scenario` with Given/When/Then steps is documented
- **THEN** the Markdown file contains the narrative text, the feature and scenario as headings, and each step labeled as Given, When, or Then

#### Scenario: Variant section shows only its own steps
- **WHEN** a `@VariableJourney` has variant-specific steps (`@Step(variant = "A", ...)` and `@Step(variant = "B", ...)`) and Markdown documentation is generated
- **THEN** the section for variant A contains only the step with `variant = "A"` (plus variant-independent steps), and the section for variant B only the step with `variant = "B"`

#### Scenario: Disabled steps are excluded in all container types
- **WHEN** a step is disabled (e.g. by a disabled execution condition) inside a `@Scenario`, `@Describe` or `@Journey` and Markdown documentation is generated
- **THEN** that step does not appear in the generated Markdown file

### Requirement: Output ordering is deterministic
Generated Markdown SHALL order specs, features, scenarios, steps, and references deterministically so that structural changes produce minimal diffs. Steps within a container SHALL be ordered by their step order attribute; variant sections of a variable journey SHALL be ordered by variant name.

#### Scenario: Repeated runs produce identical files
- **WHEN** the same spec classes are documented in two separate runs without source changes
- **THEN** the generated Markdown files are byte-identical

#### Scenario: Steps are ordered by step order
- **WHEN** a container has steps with step orders 3, 1 and 2 and Markdown documentation is generated
- **THEN** the steps appear in the Markdown file in the order 1, 2, 3

#### Scenario: Variant sections are ordered by name
- **WHEN** a `@VariableJourney` produces variant sections "Variant: PayPal", "Variant: Invoice" and "Variant: DebitEntry" and Markdown documentation is generated
- **THEN** the sections appear in the Markdown file ordered alphabetically by variant name (DebitEntry, Invoice, PayPal)

#### Scenario: Whitespace-only differences are not written
- **WHEN** the existing Markdown file differs from the newly rendered content in whitespace only
- **THEN** the file is left untouched; only new files or files with non-whitespace changes are written
