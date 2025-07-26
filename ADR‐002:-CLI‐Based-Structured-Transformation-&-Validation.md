## Status

Proposed

## Context

The project processes `.uis` archives containing structured solution artifacts (JSON, XML) and transforms them into versioned, schema-compliant `.json` outputs used for publishing and reuse. 

The CLI must:

- Accept heterogeneous, versioned input (`.json`, `.uipx`, `.uiproj`, `.xaml`, `.bpmn`)
- Apply rules for extracting metadata and transforming it into a known schema structure
- Be schema-aware but allow flexible development of new transformations
- Balance maintainability, user experience, and precision

## Decision

A **CLI-based transformation engine** is introduced with these properties:

### Core Features

- **Framework**: [Typer](https://typer.tiangolo.com) for composable command-line interface
- **Input**: `.uis` archive (ZIP) containing known file types (JSON, XML)
- **Extraction Scope**:
  - Root-level `.json`, `.uipx`
  - One-level deep `.json`, `.uiproj`, `.xaml`, `.bpmn`
- **Processing Pipeline**:
  - `source_file` → decompress
  - identify `source_artifacts`
  - route by `source_doc_version` and `target_entity`
  - apply transformation `spec`
- **Schema Handling**:
  - `target_schema_name` + `target_schema_version`
  - Used for output validation and scaffold generation
- **Output**:
  - `target_file` = `webpage/_data/solution_examples/{slug}.json`
  - `output_path_collection` = collection file for publishing
- **Logging**:
  - Dual-stream logger: concise to terminal (`cli.terminal`), detailed to file (`cli`)

### Commands (User-Facing)

- `extract`: Preview extractable structured fields
- `transform`: Convert `.uis` to schema-compliant `.json`
- `validate`: Confirm output validity against schema
- `migrate`: Convert existing file to new schema version
- `scaffold`: Create empty shell for new data entry
- `diff`, `set`, `format`: Developer utilities

## Rationale

| Goal                           | Justification                                                          |
|--------------------------------|------------------------------------------------------------------------|
| 🎛 User-focused CLI            | Encourages precise, low-effort manual testing and automation           |
| 📐 Schema-aware transformation | Guarantees quality, compatibility, and correctness                    |
| 🪄 Declarative specs           | Keeps transformation logic composable and testable                     |
| 🧠 Version-aware processing    | Enables structured support for multiple source and schema versions     |
| 🔧 Composable commands         | Supports one-step (`transform`) and staged (`extract` + `validate`) use|

## Alternatives Considered

- **GUI**: Would delay automation and complicate testability
- **Hardcoded transforms**: Not viable for schema evolution or reuse
- **Multiple schemas per format**: Unnecessary fragmentation of validation logic

## Consequences

- Initial developer burden to structure transformation specs
- Requires discipline around schema versioning and UUID/slug management
- CLI must remain transparent but allow future automation integration
- XML extraction adds complexity (handled via `xml.etree.ElementTree` or `lxml`)

## Related

- `source_file`, `source_artifact`, `target_entity`, `spec` (taxonomy terms)
- `cli/__main__.py`, `cli/commands/`
- `webpage/_data/solution_examples/`, `webpage/collections/_schemas/`

## Owner

Christian Prior-Mamulyan <cprior@gmail.com>
