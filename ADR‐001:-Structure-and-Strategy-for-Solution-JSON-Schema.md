## Status

Proposed

## Context

The project requires structured metadata to describe reusable solution examples for publishing, collaboration, and educational purposes. These examples span multiple files and must be merged, versioned, and validated automatically.

To support this, a custom JSON schema is needed to:

- Describe solution metadata (name, author, description, downloads, images)
- Support educational, runtime, and publishing metadata
- Enable schema evolution via versioning
- Validate merged data for publishing pipelines (e.g., Jekyll)

## Decision

A custom JSON schema is introduced using [JSON Schema Draft 2020-12]. Key characteristics:

- **Top-level properties**:
  - `schema_version` (e.g., `"0.0.1"`)
  - `solution_examples` (object of UUID-keyed entries)

- **Each solution entry contains**:
  - `Name`, `CreatedAt` (metadata)
  - `solution` (implementation details and projects)
  - `publishing` (audience, visibility, authorship, permalink)
  - `educational` (goals, prerequisites, estimated time)
  - `runtime_construct` (semantic classification, compatibility, tags)

- **Loose validation** in early stages (only top-level required fields)

- **Schema file versioning and publishing**:
  - Located in: `/collections/_schemas/solution-examples/vX.Y.Z.schema.json`
  - Symlinked (or duplicated) to: `latest.schema.json` for convenience
  - Referenced via `$id` for in-data validation

## Rationale

| Reason                       | Explanation                                                    |
|-----------------------------|----------------------------------------------------------------|
| 🧱 Future-proof structure    | Nested keys support educational, publishing, runtime angles    |
| 🛠 Validatable + mergeable   | Each JSON file can be validated and merged automatically       |
| 🔍 Data is publishing-focused| Schema aligns with learning and public dissemination goals     |
| 🪜 Schema evolution enabled  | `schema_version` supports upgrades and transformation          |

## Alternatives Considered

- **Flat structure**: Discarded due to poor modularity and hard-to-evolve keys
- **Multiple schemas per use case**: Too complex for contributors and merging logic
- **OpenAPI**: Not expressive enough for non-API assets

## Consequences

- Authors must maintain consistent structure in solution files
- Schema evolution will be version-controlled via `$id` and `schema_version`
- Merging/validation is script-driven and tested in CI or pre-publish steps

## Related

- Merge script: `scripts/webpage/merge_solutions.py`
- Schema path: `collections/_schemas/solution-examples/v0.0.1.schema.json`

## Owner

Christian Prior-Mamulyan <cprior@gmail.com>
