# Hob Wiki — architecture

## Architecture

- Parse typed notes with maintained Markdown/YAML libraries; register schemas and resolve stable identifiers, links, scoped references and dependencies.
- Compile to a validated, queryable representation with diagnostics; derive indexes and caches that can be deleted and rebuilt.
- Keep the original documents readable and editable by humans or agents. Support incremental changes only when required; no model needed for compilation.
- Prefer Unified/Remark, YAML, JSON Schema and SQLite FTS5 for search when needed. Use native Git for version control; evaluate QMD only when semantic search is required.
- No tabletop, game rules, rendering, or application-specific schema in this package. Consumers register their own note types.

First slice: load a small vault, validate typed notes, resolve links, report actionable errors and query the compiled result through a library API.

## Development baseline

Use a minimal TypeScript/pnpm setup, strict types, native ESM, standard package exports and focused CI. Adopt dependencies only when the first slice needs them. License selection and compatibility must be confirmed before importing prototype code or publishing packages.
