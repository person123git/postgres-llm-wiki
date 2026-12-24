# Deep inquiry and citations

Part of [AGENTS.md](AGENTS.md). The root instructions and their rule precedence apply throughout this guide.

## MANDATORY Deep Inquiry

Deep inquiry is the default unless the user explicitly asks for a quick answer.

- Confirm the target PostgreSQL version.
- Locate primary source files and symbols.
- Inspect adjacent callers, callees, structs, macros, includes, generated headers visible in raw source, reverse include users, tests, docs, catalogs, grammar, error paths, GUCs, and extension/contrib boundaries.
- If evidence lookup fails or is untrustworthy, stop before drafting. Fix it, rerun it, or report the target version and error.
- Inspect history when the user asks why, when intent matters, or when making a regression/change claim.
- For cross-version claims on a version-local page, support each other version's value or behavior through the target checkout's own git history. Name the commit by abbreviated hash, say what it changed, and cite the current code at the target pin. You may read another version's checkout to cross-check, but never cite it on that page. If the target history cannot establish a claim, for example because the checkout is a shallow clone, put the claim under `## Open Questions`.
- Draft from a claim-to-source map. Put unresolved claims under `## Open Questions`.
- Before drafting the explanation, map the values, information flow, branches, and lifecycle events required by `MANDATORY Technical Explanations`.
- For every statement of non-default behavior, including one that never names the default, establish the default, the cause, and the mechanism required by `MANDATORY Non-Default Behavior`.
- Minimum engine answer: normal path, edge/error path, key data structures, caller/callee boundary, build/generated-header implications visible from raw source, and tests or explicit test absence.
- For planner, WAL, crash recovery, MVCC, storage, or corruption topics, missing caller/callee or data-structure context is a verification gap.

## MANDATORY Citations

- Cite every behavioral claim.
- Use page-relative Markdown links for source citations, not Obsidian wikilinks or bare raw-file links. Canonical shapes:

  ```md
  [file.c#Symbol](../../../../raw/postgres-NN/path/file.c#L42-L58)
  [file.c:42](../../../../raw/postgres-NN/path/file.c#L42)
  ```

  A source citation is a complete Markdown inline link, not a link fragment. The opening `[`, closing `]`, opening `(`, and closing `)` are mandatory.

  ```md
  [<label>](<relative-path-to-raw-file>#L<start>-L<end>)
  [<label>](<relative-path-to-raw-file>#L<line>)
  ```

  Invalid citation fragments include:

  ```md
  file.c#Symbol](../../../../raw/postgres-NN/path/file.c#L42-L58
  [file.c#Symbol]../../../../raw/postgres-NN/path/file.c#L42-L58
  raw/postgres-NN/path/file.c#L42-L58
  [[raw/postgres-NN/path/file.c]]
  ```

  When asked to describe the citation format, show complete Markdown inline-link examples. Do not omit the delimiter characters.

  - Link text: short human label, typically `file.ext#Symbol` (function, struct, macro, GUC, or doc-section name). Use `file.ext:line` for a single-line citation.
  - URL: page-relative path to the file in the matching `raw/postgres-NN/` checkout, with a `#Lstart-Lend` line-range fragment. Single-line citations use `#L42`.
  - Use enough `../` segments to make the link open from the current wiki page in VS Code. For root-level version pages such as `wiki/vNN/codebase-navigation-guide.md`, that prefix is `../../raw/postgres-NN/...`. For question pages under `wiki/vNN/questions/<category>/`, that prefix is `../../../../raw/postgres-NN/...`; see `MANDATORY Question Categories`. For common concept pages under `wiki/vNN/common-concepts/`, that prefix is `../../../raw/postgres-NN/...`; see `MANDATORY Common Concept Documents`.
  - New or edited source citations must use this page-relative format. `scripts/wiki_lint` may normalize repo-relative `raw/postgres-NN/...` URLs for validation, but that is compatibility behavior, not the citation style for new work.
  - Line numbers are stable because each version-local page pins an exact commit via `pinned_commit:`; the shared glossary records its per-version commits under `## Source Pins`. They jump correctly in VS Code and editors that understand Markdown line fragments.
- Include full extensions for non-Markdown files (`.c`, `.h`, `.sgml`, `.sql`, `.out`).
- Cite from the `raw/postgres-NN/` checkout matching the page `version:`. Never cite across versions on a version-local page. The shared glossary follows its explicit per-entry version scope and `## Source Pins` instead.
- Do not use the retired `[[raw/...]]` wikilink citation form.
- Page-to-page wiki navigation uses the same page-relative Markdown link syntax so it opens in plain VS Code Markdown preview. Do not use Obsidian wikilinks for wiki page navigation.
- Do not state a claim as fact unless it is backed by a source file, symbol, test file, documentation page, commit, or saved design discussion.
- Put uncertainty under `## Open Questions`.

Examples, as written from a question page such as `wiki/v18/questions/observability/explain-analyze-buffers-output.md`:

```md
[explain.c#ExplainOnePlan](../../../../raw/postgres-18/src/backend/commands/explain.c#L494-L598)
[instrument.h#BufferUsage](../../../../raw/postgres-18/src/include/executor/instrument.h#L24-L42)
[ref/explain.sgml#BUFFERS](../../../../raw/postgres-18/doc/src/sgml/ref/explain.sgml#L181-L208)
[bufmgr.c:4397](../../../../raw/postgres-18/src/backend/storage/buffer/bufmgr.c#L4397)
```
