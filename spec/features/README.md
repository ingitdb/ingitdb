---
format: https://specscore.org/features-index-specification
---

# inGitDB Feature Index

This index lists every top-level feature that defines the inGitDB database format and its core principles. Features describe **what** the format and engine are — directory layout, schema rules, file types, and the role of Git as the storage engine. CLI behavior and REST API endpoints are specified in the `ingitdb-cli` and `ingitdb-server` repositories respectively.

## Index

| Feature | Status | Description |
|---|---|---|
| [Storage Format](storage-format/README.md) | Draft | inGitDB stores every record as a plain text file on disk encoded as YAML, JSON, TOML, Markdown-with-frontmatter, or INGR (in-Git Records). The format is human-readable, Git-diffable, and contains no proprietary binary structures, indexes, or daemon-managed state. A clone of the repository is a complete copy of the database. |
| [Collection](collection/README.md) | Draft | A collection is a directory of records validated against a single schema. Collections are addressed by an ID composed of alphanumerics and dots, and they may nest: a record in one collection can itself contain sub-collections, allowing naturally hierarchical data without joins or foreign keys. |
| [Collection Schema](collection-schema/README.md) | Draft | Every collection has a declarative schema in `.collection/definition.yaml` that defines its columns, their types, the record file storage layout, and optional metadata such as localized titles and view configuration. The schema is the authoritative description of what records the collection may hold. |
| [Record File Types](record-file-types/README.md) | Draft | A collection's `record_file.type` selects one of three on-disk layouts for its records: one file per record (`map[string]any`), a single list file containing all records (`[]map[string]any`), or a single dictionary file keyed by record ID (`map[string]map[string]any`). Each type implies a distinct directory layout and Git diff behavior. |
| [Git as Storage Engine](git-as-storage-engine/README.md) | Draft | In inGitDB, Git is not a backup or transport layer — it is the storage engine. Every write produces a commit, every isolated change set is a branch, and the full history of the database is preserved. Standard Git operations — branch, merge, bisect, revert, blame, cherry-pick — apply directly to data records. |
| [Repository Configuration](repository-configuration/README.md) | Draft | A `.ingitdb/` directory at the repository root holds an inGitDB database's configuration: which collections exist, where they live, what languages are supported, and what default namespace applies. Every file inside `.ingitdb/` is optional — an absent or empty `.ingitdb/` directory is a valid empty inGitDB database. |
| [Root Collections](root-collections/README.md) | Draft | `.ingitdb/root-collections.yaml` is a flat YAML map declaring every root collection in a database. Each entry maps a collection ID to a directory path. Namespace imports — keys ending in `.*` — pull in all root collections from another database, prefixed with the import alias. |
| [Default Namespace](default-namespace/README.md) | Draft | The optional `default_namespace` field in `.ingitdb/settings.yaml` declares a namespace prefix that is automatically applied to a database's own collection IDs when the database is opened directly. When the same database is imported by another database via a namespace import, the import alias overrides `default_namespace`. |
| [Localization](localization/README.md) | Draft | inGitDB supports multi-language record fields through the `languages` setting in `.ingitdb/settings.yaml`. Each entry declares a language code as either `required` or `optional`. Required languages must appear before optional ones, and the declared order is the display order used by tooling. |
| [Materialized Views](materialized-views/README.md) | Draft | Materialized views are pre-computed output files generated under the `$ingitdb/` directory at the repository root, mirroring the collection tree. They include collection-level views, record-level views, and root-level views, and are treated as derived artifacts: rebuilt during validation, never edited by hand, and safe to delete because they can be regenerated. |
| [Referential Integrity](referential-integrity/README.md) | Draft | A column may declare a `foreign_key` referencing another collection. Validation reports broken references — values that do not match any record ID in the referenced collection — as errors. The same metadata enables the materializer to generate FK-filtered views without a runtime query engine. |
| [Markdown Records](markdown-records/README.md) | Draft | A collection MAY declare its record file format as `markdown`, in which case records are stored as `.md` files with YAML frontmatter delimited by `---`. Frontmatter keys map flat to columns declared in the collection schema; the document body — every byte between the closing `---` and end-of-file — maps to a single configurable content column, named `$content` by default. The body is preserved byte-for-byte by both reader and writer. |
| [Computed Columns](computed-columns/README.md) | Approved | A collection column may declare an inline **formula** whose value is derived from the record's other stored fields rather than stored on disk. This Feature defines computed columns normatively — the formula language, evaluation semantics, typing, and error behavior — so that every inGitDB implementation (the Go CLI, a TypeScript client, and future ones) produces **byte-identical** results from the same schema and data. |
| [Formula Reference WASM Engine](formula-reference-wasm-engine/README.md) | Draft | A reference Starlark engine compiled to WebAssembly that any inGitDB implementation MAY embed to evaluate computed-column formulas, making byte-identical cross-implementation results structural rather than tested-after-the-fact. This Feature builds on the [`computed-columns`](../computed-columns/README.md) Feature, which defines the formula language, deterministic sandbox, and the conformance vectors that remain the single normative authority. |

## Feature Summaries

### storage-format

inGitDB stores every record as a plain text file on disk in YAML or JSON. There is no proprietary binary format, no daemon, and no index file — a clone of the repository contains the entire database. Files are designed to be readable in any editor and produce useful, line-oriented diffs in any pull request.

### collection

A collection is a directory whose records all conform to a single schema. Each collection has a unique ID composed of alphanumerics and dots, and may contain sub-collections nested within individual records. Sub-collections enable naturally hierarchical data without joins.

### collection-schema

Every collection directory contains a `.collection/definition.yaml` file declaring its columns, their types, the record file layout, optional localized titles, and view configuration. The schema is the authoritative description of what records the collection may hold and is enforced during validation.

### record-file-types

The `record_file.type` field of a collection schema selects one of three storage layouts: one file per record (`map[string]any`), a single list file containing all records (`[]map[string]any`), or a single dictionary file keyed by record ID (`map[string]map[string]any`). Each type implies a distinct on-disk layout and Git diff behavior.

### git-as-storage-engine

Git is the engine, not an accessory. Every write produces a commit, every isolated change set is a branch, and the full history of the database is preserved. Standard Git operations — branch, merge, bisect, revert, blame, cherry-pick — apply directly to data records without translation.

### repository-configuration

A `.ingitdb/` directory at the repository root holds optional configuration: `root-collections.yaml`, `settings.yaml`, and an optional `README.md`. All files are optional; an empty or absent `.ingitdb/` directory is a valid empty inGitDB database.

### root-collections

`root-collections.yaml` is a flat YAML map from collection ID to a directory path. Namespace imports — entries whose key ends with `.*` — pull in all collections from another `root-collections.yaml`, prefixed with the import alias. Paths may be relative, absolute, or `~`-prefixed.

### default-namespace

The optional `default_namespace` field in `settings.yaml` prefixes a database's own collection IDs when the database is opened directly. When a database is imported via a namespace import (e.g. `todo.*`), the import alias overrides `default_namespace`.

### localization

The `languages` setting in `settings.yaml` lists the languages a database supports, marking each as `required` or `optional`. ISO 639-1 codes are preferred; IETF BCP 47 tags are also accepted. Required languages must appear before optional ones, and the declared order is the display order.

### materialized-views

Materialized views are pre-computed output files generated under the `$ingitdb/` directory at the repository root, mirroring the collection tree. They are treated as derived artifacts: rebuilt during validation, never edited by hand, and safe to delete because they can be regenerated.

### referential-integrity

Columns may declare a `foreign_key` referencing another collection. Validation reports broken references — values that do not match any record ID in the referenced collection. The same metadata enables the materializer to generate FK-filtered views without a query engine.

## Open Questions

- How should sub-collections be discovered by the validator when they are nested inside record files of a `map[string]any` collection?
- Should referential-integrity validation be configurable (warn vs. error) per column, or is it always strict?

---
*This document follows the https://specscore.org/features-index-specification*
