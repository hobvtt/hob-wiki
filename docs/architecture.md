# Hob Wiki — architecture

## Architecture

- Parse typed notes with maintained Markdown/YAML libraries; register schemas and resolve stable identifiers, links, scoped references and dependencies.
- Compile to a validated, queryable representation with diagnostics; derive indexes and caches that can be deleted and rebuilt.
- Keep the original documents readable and editable by humans or agents. Support incremental changes only when required; no model needed for compilation.
- Prefer Unified/Remark, YAML, JSON Schema and SQLite FTS5 for search when needed. Use native Git for version control; evaluate QMD only when semantic search is required.
- No tabletop, game rules, rendering, or application-specific schema in this package. Consumers register their own note types.

First slice: load a small vault, validate typed notes, resolve links, report actionable errors and query the compiled result through a library API.

## Consumer-authored automation and presentation content

Support registered note types, reusable typed definitions, stable references, asset links, scoped overrides and diagnostics for consumers' scene/cue/behaviour recipes, presentation recipes and appearance profiles. Consumers own schemas, semantic validation, override policy and execution; the wiki remains game/renderer-neutral. Preserve readable Markdown/YAML and authored prose; compile structured definitions and reference graphs deterministically, without AI. Support references to existing recipes, parameters and variation pools through normal typed data, not a bespoke VFX DSL or separate storage system. Validate representative synthetic generic nested definitions, broken references and scoped overrides; do not add tabletop-specific fields to wiki core. Distinguish authored definitions from live state and runtime event logs; keep private content under consumer authorization.

## Development baseline

Use a minimal TypeScript/pnpm setup, strict types, native ESM, standard package exports and focused CI. Adopt dependencies only when the first slice needs them. License selection and compatibility must be confirmed before importing prototype code or publishing packages.
