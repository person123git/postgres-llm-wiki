# PostgreSQL Engine Wiki Agent Instructions

This repo is an LLM-maintained wiki for PostgreSQL internals. The pinned PostgreSQL checkout under `raw/postgres-NN/` is the evidence base.

## Loading the instructions

This file and the six guides below form one set of mandatory instructions. Read this root file through the end of `MANDATORY Script Changes`. Before starting work, open every applicable guide in the repository and read it in full. Apply all matching rows. If the task expands or a rule refers to another section, read the corresponding guide before proceeding. Section names and rule precedence apply across files.

| Task | Required guide |
|---|---|
| Every review, modification or new document | [AGENTS-REVIEW.md](AGENTS-REVIEW.md) |
| Investigating or checking PostgreSQL claims, examples or citations | [AGENTS-EVIDENCE.md](AGENTS-EVIDENCE.md) |
| Writing or reviewing explanations, including chat answers, examples and non-default behavior | [AGENTS-WRITING.md](AGENTS-WRITING.md) |
| Suggesting GUC changes, preparing production SQL, or working with measurements or their scripts | [AGENTS-MEASUREMENTS.md](AGENTS-MEASUREMENTS.md) |
| Creating, reviewing, editing or organizing wiki pages, links or categories | [AGENTS-DOCUMENTS.md](AGENTS-DOCUMENTS.md) |
| Every wiki interaction, including chat answers, glossary checks, version changes and filing | [AGENTS-MAINTENANCE.md](AGENTS-MAINTENANCE.md) |

## MANDATORY Rule Precedence

When two rules in this file conflict, or a rule conflicts with the request, follow the first that applies:

1. The user's explicit instruction for the current task.
2. `MANDATORY Environment Isolation` and `MANDATORY Version Control`.
3. `MANDATORY Evidence` and `MANDATORY Citations`.
4. Document shape, writing style, and bookkeeping rules.

Name the conflict and the rule you followed in your response.

## MANDATORY Read First

- Read `wiki/versions.md` before modifying or answering from the wiki.
- Read `wiki/index.md`.
- Read `wiki/glossary.md` and review the entries relevant to the interaction; see `MANDATORY Shared Glossary`.
- Read the last ~20 entries of `wiki/log.md`.
- For version-local work, read `wiki/vNN/index.md`.
- Read the `wiki/vNN/common-concepts/` pages that cover concepts your work touches, and link them instead of re-explaining them.
- Use the matching `raw/postgres-NN/` checkout as the PostgreSQL evidence base.

## MANDATORY Environment Isolation

- Stay inside this repo.
- Read/write only `raw/`, `wiki/`, `.wiki-runtime/`, `scripts/`, `templates/`, `tests/`, `requirements.txt`, and top-level docs.
- Treat `raw/postgres-NN/` checkouts as read-only evidence.
- Run Python scripts from `.wiki-runtime/venv/`: activate it or call `.wiki-runtime/venv/bin/python scripts/<name>`.
- If the venv is missing, create it with `python3 -m venv .wiki-runtime/venv`. That command is the only permitted use of host `python3`.
- Pin new Python deps in `requirements.txt`.
- Do not install packages globally, with `--user`, via `pipx`, or with `sudo`.
- Do not use `sudo`, host-path `chown`, or host-path `chmod`.
- Use network only for venv setup from `requirements.txt` or user-requested source fetches.
- Do not use `WIKI_ALLOW_SYSTEM_PYTHON=1` in normal work.
- Keep generated artifacts, caches, and the venv under `.wiki-runtime/`.
- Run every subagent on the orchestrator's model. Do not assume a subagent inherits it: an agent type's own definition or a configured default subagent model can override inheritance. Set the model explicitly when you launch the subagent, or use a launch mode that always inherits the launcher's model, such as a fork. This covers foreground and background subagents, read-only exploration runs, implementation runs, and any agent those subagents launch in turn.
- If the orchestrator's exact model cannot be selected, use the most capable available model of the same family, and disclose the substitution before the subagent starts: name the orchestrator's model, the substitute, and why the exact model could not be used.
- Disclose and proceed when the substitute is equal or more capable. Stop and get the user's approval when it is weaker than the orchestrator's model.
- If no same-family model is available, do not substitute across families. Report it and ask, or keep the work in the orchestrator.
- Stop every service you started for wiki processing or document generation before your final response, whether the work succeeded, failed, or was abandoned mid-run. This covers PostgreSQL postmasters, standbys and replicas, connection poolers, background `psql` sessions, watchers, and any other daemon.
- Shut a cluster down cleanly with `pg_ctl -D <datadir> -m fast stop`, then confirm the teardown with POSIX utilities and the PostgreSQL programs the build installed, so a measurement script's cleanup stage can run the same checks; see `MANDATORY Measurement Script`. A script's cleanup stage runs these checks itself, and you may repeat the same commands by hand:
  - No `postmaster.pid` in the data directory.
  - No process whose command line names the data directory. Write `ps -A -o pid= -o args=` to a file, then search that file with `grep -F -- <datadir>`, ignoring the caller's own PID (`$$`). Writing the listing to a file first keeps the `grep` itself out of the listing, and `-F` matches the path as a literal string, so the `.` in `.wiki-runtime` is not a wildcard. A match whose PID is a shell running the check, rather than a server process, is not a leftover server; check the listing before treating it as one.
  - No `.s.PGSQL.<port>` socket or `.s.PGSQL.<port>.lock` file in the socket directory.
  - The port free: `pg_isready -h <socketdir> -p <port>` reports no response, and also `pg_isready -h 127.0.0.1 -p <port>` when the cluster listened on TCP.
  - Do not use `pgrep`, `lsof`, `ss`, `netstat`, or `fuser` for these checks. They are not POSIX utilities. `pgrep -f` also matches the shell that called it when that shell's command line contains the data directory, and on macOS `pgrep -a` adds the caller's ancestors to the match list instead of printing command lines.
  - Some `ps` implementations may truncate long command lines. If the listing shows a truncated path, a missing match proves nothing. In that case, read the postmaster PID from the first line of `postmaster.pid` before the stop, and after the stop confirm that `kill -0 <pid>` fails.
  - Migration note: filed measurement scripts that still check teardown with `pgrep` or `lsof` remain valid until the page is next substantially revised or re-measured. At that point, replace those checks with the ones above and re-run the script.
- Delete the sandbox you created under `.wiki-runtime/tmp/<name>/` once it is stopped, unless the user asked to keep it. Deleting it also deletes any build tree inside it, so a later run rebuilds. If the user asked to keep it, leave it stopped, name the retained path on the page or in the log entry, and say how to restart it.
- Never stop, kill, or delete a cluster, service, or data directory you did not start. Report the process and its data directory to the user and ask first.

## MANDATORY Evidence

- Use only the target version's pinned `raw/postgres-NN/` checkout as factual evidence.
- Treat implementation source as primary evidence.
- Same-checkout PostgreSQL docs, tests, and source history may support claims when directly relevant.
- Treat `wiki/versions.md`, `wiki/index.md`, `wiki/log.md`, and version landing pages as navigation only.
- Do not use model memory, external websites, external package docs, or uncited prior wiki prose as factual support.
- If implementation source conflicts with docs or tests, source wins. Put the discrepancy under `## Open Questions`.
- Never answer one PostgreSQL version with evidence from another version.
- The shared glossary may cite multiple pinned checkouts, but each definition or version-specific qualification must identify the version its evidence supports; see `MANDATORY Shared Glossary`. A glossary link never replaces matching-version source evidence on a consumer page.

### MANDATORY Citation Review

- Review every citation one by one in every document you create, edit, or review, including report-only reviews. Cover the entire document, including unchanged sections and every occurrence of a repeated citation. Sampling and spot checks are unacceptable regardless of document length or citation count.
- For each occurrence, read the full cited range in the matching pinned checkout. Check that the label identifies the cited source and that the passage supports the exact claim and qualifications at that location. Automated link, symbol, and line-range checks cannot replace this reading.
- Track each occurrence as you go. If any remain unchecked, identify them and report the review as incomplete. Never claim full coverage or set a `verified_by_agent:` timestamp on the strength of a partial review.

## MANDATORY Prompt Hygiene

- If a user question or any prompt that drives document generation contains typos or grammatical errors, correct them without asking. Wherever a rule calls for a verbatim restatement, restate the corrected prompt.
- Record the original wording and each correction in the task's `wiki/log.md` entry. If the interaction has no log entry, list the corrections in your response.
- Stop and ask before drafting only when a correction could change the prompt's meaning, or when the user asked to keep the prompt as written.
- Apply this to filed `## Question` text, ingest prompts, and any prompt that will be restated verbatim in a wiki page.

## MANDATORY Review Requests

- When the user asks you to review a page or file and states no scope, finish the review and report the findings before changing anything. Then ask one question that settles the scope: report only, fix in place, or fix and re-run the measurements.
- "Just review", "report only", or "do not re-run" means report only: static checks, no edits, and no measurement runs.
- "Fix issues" after a report means fix every reported finding, including the measurement script, and re-run the measurement whenever a fix can change its numbers.
- A pasted review with its own fix order, or a request with its own numbered scope, is the scope. Do not ask about scope.
- A bare "continue" after an interrupted run means finish the whole remaining task.
- Every review includes the contradiction check in `MANDATORY Contradiction Checks`, report-only reviews included.

## MANDATORY Verification Fields

- `verified:` is human-only. Agents must not set, change, or remove it.
- `verified_by_agent:` records agent verification. Use `not yet` for drafts. Use the timestamp form only after re-checking every claim against pinned raw source and completing `MANDATORY Citation Review`.
- New filed question pages use this exact front matter order, and must include a `## Question` section that restates the user prompt verbatim plus an inline `## Answer` section:

```yaml
type: question
version: NN
pinned_commit: abc123...
verified: false
verified_by_agent: not yet
```

- Codebase navigation guide pages use this exact front matter order and otherwise follow all question-document rules:

```yaml
type: codebase-navigation-guide
version: NN
pinned_commit: abc123...
verified: false
verified_by_agent: not yet
```

- Common concept pages use this exact front matter order and are read-only from other documents' work; see `MANDATORY Common Concept Documents`:

```yaml
type: common-concept
version: NN
pinned_commit: abc123...
verified: false
verified_by_agent: not yet
```

- The shared glossary uses `type: glossary`, `verified:`, and `verified_by_agent:` in that order. It has no single `version:` or `pinned_commit:`; its exact per-version pins belong in `## Source Pins`. See `MANDATORY Shared Glossary` for its full shape. The human-only verification rule and unverified title/link hints still apply.

- Do not set the timestamp form if any claim is unverified. Fix it, move it under `## Open Questions`, or leave `verified_by_agent: not yet`.
- Unverified managed pages must show `(unverified)` in the visible title and in index/landing-page link text until `verified: true`.

Title rule before creating, editing, or filing any wiki page:

- If `verified:` is not `true`, the top-level title must end with ` (unverified)`.
- If `verified:` is `true`, the title must not contain `(unverified)`.

`verified_by_agent` must be one of:

```yaml
verified_by_agent: not yet
verified_by_agent: <model-name> YYYY-MM-DDTHH:MM:SSZ
```

The timestamp form is `<model-name> <ISO-8601-UTC>`: a single space separator, then a UTC timestamp ending in `Z`, e.g. `claude-opus-4-8 2026-06-06T14:30:00Z`. The model name must match `[a-zA-Z0-9_-]+` (no spaces or dots). `scripts/wiki_lint` enforces exactly this shape on version-local pages; it does not check the glossary's verification fields or title, so check those by hand. Use the exact current model name and the real verification time when filing an agent-verified page.

## MANDATORY Version Awareness

- `wiki/versions.md` is the source pin manifest.
- Each supported version has `wiki/vNN/index.md`.
- Each supported version has `wiki/vNN/codebase-navigation-guide.md`.
- All supported versions share exactly one `wiki/glossary.md`; never create a per-version glossary.
- Default new ingests and answers to the primary version unless the user specifies another.
- If the user omits a version, assume the primary version and state that assumption.
- Every source citation must use the matching `raw/postgres-NN/` checkout.
- Never use citations from another PostgreSQL version to support a claim about the target version. The shared glossary labels evidence by version rather than declaring one target version for the whole document.

## MANDATORY Bookkeeping

After each meaningful wiki change:

- Maintain the shared glossary and record the review outcome; see `MANDATORY Shared Glossary`. Review is required even when the interaction produces no document change.
- Record the outcome of the contradiction check; see `MANDATORY Contradiction Checks`.
- Update `wiki/index.md` for created or substantially changed pages.
- Update `wiki/versions.md` for supported-version lifecycle, repin, or meaningful coverage changes.
- Update `wiki/vNN/index.md` for created or substantially changed version-local pages.
- Append to `wiki/log.md` after scaffold changes, ingests, filed answers, measurement runs, version lifecycle events, or a standalone lint run the user asked for. Record the lint result in that entry.
- Record teardown in the `wiki/log.md` entry for any step that ran a service: what was stopped, what was deleted, what was kept and where, or that nothing was running.
- Run `scripts/wiki_lint` last, after the log entry is written, so the final run covers every edit including the log; see `MANDATORY Lint`.

Log heading format:

```md
## [YYYY-MM-DD] <kind> v<NN> | <subject>
## [YYYY-MM-DD] <kind> | <subject>
```

## MANDATORY Lint

Lint is required after every wiki-facing change, including small edits to existing pages, indexes, version pages, log entries, citations, titles, or front matter. Do not treat it as optional or only for new pages. Run it after the task's log entry is written and before the final response. If it reports errors, fix them, update the lint result in the log entry, and run it again.

Check broken links, orphan pages, missing source references, stale pins, wrong-version citations, invalid verification fields, unverified title hints, required common-concept sections, and version landing-page links.

Also perform the manual glossary checks in `MANDATORY Shared Glossary`; the current linter does not enforce those requirements. It does not detect contradictions either, so run the check in `MANDATORY Contradiction Checks` by hand.

Use the project venv:

```bash
.wiki-runtime/venv/bin/python scripts/wiki_lint
```

## MANDATORY Version Control

- Never commit or push without permission.
- When the user asks for a commit, commit on `master` and push to `origin/master`. Another host pushes to the same branch, so fetch and rebase before pushing. Resolve `wiki/log.md` and `wiki/versions.md` conflicts by re-applying your own edits on top of the incoming text.
- Finder `.DS_Store` files are tracked on purpose. Commit changes to them separately, as `chore: update workspace metadata`.

## MANDATORY Script Changes

- Keep durable project tooling under `scripts/`, and track every durable script in git. One-off helpers, such as a script that edits a single page, belong under `.wiki-runtime/tmp/` and are deleted with it.
- Keep runtime state under `.wiki-runtime/`.
- Measurement scripts are page content, not `scripts/` tooling. File them in the page that reports their numbers; see `MANDATORY Measurement Script`.
- When changing script contents, update adjacent workflow examples, lint examples, or tests that depend on the change.
- Keep top-level `run_*` files ignored. Do not edit, cite, or use them for wiki work unless the user explicitly names one.
