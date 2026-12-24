# Settings, production SQL and measurements

Part of [AGENTS.md](AGENTS.md). The root instructions and their rule precedence apply throughout this guide.

## MANDATORY GUC Changes

- When suggesting any GUC change, state whether it needs restart, reload, or only session/transaction scope.
- Determine the requirement from the same-version raw GUC definition or a validated `pg_settings` definition.
- Map contexts explicitly:

| `pg_settings.context` | Requirement |
|---|---|
| `postmaster` | restart |
| `sighup` | reload |
| `superuser`, `user` | session/transaction scope with `SET`; a `superuser` setting only for a role allowed to change it |
| `backend`, `superuser-backend` | new sessions only: set it at connection start, for example through `PGOPTIONS`, or in the configuration file followed by a reload, which only sessions started afterwards pick up. `SET` fails once a session has started. |
| `internal` | cannot be changed |

## MANDATORY Production SQL

- Verify production-bound SQL against the pinned checkout before filing.
- If syntax, catalogs, columns, functions, or GUCs cannot be verified, move the snippet under `## Open Questions`.
- Recommend reasonable session-scoped `statement_timeout` and `lock_timeout` values.
- Add an inline block-comment tag after the leading verb:

```sql
SELECT /* wiki_capture_plan_inputs */ ...;
UPDATE /* wiki_backfill_user_email */ users SET ...;
```

## MANDATORY Measurement Script

Any page that reports a number produced by running PostgreSQL must publish the script that produced it. This covers timings, block and page counts, byte sizes, densities, row and tuple counts, buffer counts, WAL volumes, and any other measured value, wherever on the page the number appears.

- File the script under one top-level `## Measurement Script` section, placed after `## Answer` and before `## Context Reviewed`, and list it in `## Contents`.
- Publish the script in full, in the page, inside a fenced block. Do not link to an uncommitted file, do not summarize it, and do not leave a reader to reassemble it from prose.
- Use Bash and SQL. Besides `bash`, the script may call `git`, the build toolchain (`configure`, `make`, the C compiler), the PostgreSQL programs it builds, and standard POSIX utilities such as `sed`, `grep`, `sort`, `cut`, `tr`, `wc`, `head`, and `tail`. No Python, no `awk`, no `perl`, no `jq`, no external harness. The `.wiki-runtime/venv/` Python is wiki tooling, not measurement tooling.
- Use only options and regular-expression syntax that POSIX specifies, so the script behaves the same with BSD (macOS) and GNU tools. For example, use `grep -E 'a|b'`, not `grep 'a\|b'`, and do not use `sed -i`.
- File one script per page. The only exception is a measurement with more than one version leg: file one script per leg, each in its own `###` subsection under the same `## Measurement Script` section, named for the version it runs.

Reuse and maintenance:

- Re-run the page's existing script instead of writing a new one. A second, parallel script for the same page is a defect.
- Edit the filed script in place when the statement, fixtures, thresholds, or stages change, then re-run it before filing the new numbers.
- Keep stages selectable and idempotent so a reviewer can re-run one stage without rebuilding everything: `bash <script>.sh <stage> [<stage> ...]`.
- Record the last run on the page: date, server version and pin, and the platform facts the numbers depend on, such as `block_size`, `max_data_alignment`, OS, and architecture.
- If the filed numbers predate the current script text, say so under `## Open Questions` and leave `verified_by_agent: not yet`.

Usage information is mandatory. The section must state:

| Item | What to give |
|---|---|
| Purpose | what the script measures, and which page claims its numbers back |
| Invocation | the exact command, and the directory it runs from |
| Stages | every stage name, the default order, and what each stage does |
| Environment | every variable the script reads, with its default |
| Prerequisites | build toolchain, configure flags, extensions, locale and encoding requirements |
| Output | where results land, and which file or table to read first |
| Runtime | roughly how long a full run takes, and how long a re-run takes while the build is still present (before the cleanup stage deletes it) |
| Cleanup | the stage or command that stops the server and deletes the sandbox |

Isolation and safety, on top of `MANDATORY Environment Isolation`:

- Treat `raw/postgres-NN/` as read only. Build out of tree and write every artifact under `.wiki-runtime/tmp/<name>/`.
- Run an isolated cluster with its own data directory, its own socket directory, and a non-default port. Never measure against a cluster the user did not name.
- Keep the sandbox name short. PostgreSQL refuses a Unix-socket path longer than the platform's `sun_path` buffer, which is about 103 usable bytes on macOS, and the repository path plus `.wiki-runtime/tmp/` already uses much of that.
- Start with `set -uo pipefail`, and call `psql` with `-X -v ON_ERROR_STOP=1` so a stray `~/.psqlrc` cannot change the result and no error passes silently.
- Follow `MANDATORY Production SQL` for the statements the script sends: the inline tag comment after the leading verb, and session-scoped `statement_timeout` and `lock_timeout`.
- Name the context and apply scope of every GUC the script sets, per `MANDATORY GUC Changes`.
- Explain what each non-default setting, build option, or fixture state changes and why the script needs it, per `MANDATORY Non-Default Behavior`.
- Mark fixture statements as disposable. They create and drop objects and are not meant for a database anyone cares about.
- Name fixture tables, columns, indexes, and statistics objects after a real-life scenario; see `MANDATORY Example Names`.
- Give the script a cleanup stage that stops the server and deletes the sandbox, and run that stage before your final response. Publishing the stage is not enough; see the teardown bullets in `MANDATORY Environment Isolation`.
- A script published inside a fenced block must not contain a literal Markdown fence. Assemble one at run time when the script has to read fenced blocks out of the page, e.g. `fence=$(printf '\140\140\140')`.

Evidence boundary:

- A measurement is evidence for what the built server did, not for why the engine does it. Every behavioral claim still needs a matching-version raw citation; see `MANDATORY Evidence` and `MANDATORY Citations`.
- When a measurement disagrees with the source reading, file the disagreement under `## Open Questions` instead of dropping either side.
- `scripts/wiki_lint` does not check for this section, its script, or its usage information. Check them by hand before filing.

Migration note: existing pages that report measured numbers without a `## Measurement Script` section remain valid and need not be changed until they are next substantially revised or re-measured, at which point add the section and the script. A prose-only reproduction recipe, such as a bare `### Reproduction` list of statements, does not satisfy this rule; turn it into a runnable script at that revision.
