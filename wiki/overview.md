# PostgreSQL Engine Wiki Overview

This wiki is an LLM-maintained knowledge base for PostgreSQL engine internals.

It is source-backed: durable claims should cite PostgreSQL source files, functions, structs, documentation, commits, or saved design discussions. The wiki should preserve uncertainty under `Open Questions` instead of inventing intent.

## Current Status

[PostgreSQL 18](v18/index.md) is the primary version. New questions and ingests default to this version unless you specify another.

## Source Evidence

Use the matching pinned checkout under `raw/postgres-NN/` for source evidence.

Behavioral claims still need citations to matching raw source files or symbols under `raw/postgres-NN/`.

Use the [Wiki Glossary (unverified)](glossary.md) for PostgreSQL jargon and source-code terms. It is shared by every version, and each entry names the pinned checkout it was checked on.

## Source Checkouts

Find the branch and exact commit for each checkout in the [Supported Versions table](versions.md#supported-versions). Check that the local checkout’s `HEAD` matches that commit before following source citations. Line numbers can change between commits.

| Wiki home | Local checkout |
|---|---|
| [PostgreSQL 19](v19/index.md) | `raw/postgres-19/` |
| [PostgreSQL 18](v18/index.md) | `raw/postgres-18/` |
| [PostgreSQL 17](v17/index.md) | `raw/postgres-17/` |
| [PostgreSQL 14](v14/index.md) | `raw/postgres-14/` |
| [PostgreSQL 12](v12/index.md) | `raw/postgres-12/` |

## Maintenance Tooling

- `scripts/wiki_lint` - broken links, metadata drift, source-reference checks, and orphan warnings.

## Operating Principles

- Trace source code before summarizing behavior.
- Use the matching pinned checkout for raw source evidence.
- Prefer narrow, source-backed filed answer pages over broad unsourced summaries.
- Keep version-local content under `wiki/vNN/`.
- Keep runtime dependencies and generated state under `.wiki-runtime/`.
