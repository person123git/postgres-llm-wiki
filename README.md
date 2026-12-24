# PostgreSQL Engine Wiki

This LLM-maintained wiki explains PostgreSQL internals. Each question page pairs a question with an answer grounded in the pinned source for its target version. Unresolved points appear under `## Open Questions`.

The project adapts [Andrej Karpathy’s LLM wiki concept](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) to version-specific technical documentation.

## Supported Versions

Use the [Supported Versions table](wiki/versions.md#supported-versions) for the exact branch and commit that each version’s citations refer to. The primary version is the default for new questions.

| PostgreSQL | Status | Selected topics |
|---|---|---|
| [19](wiki/v19/index.md) | Active | `pg_plan_advice`, `REPACK`, parallel autovacuum, configuration defaults |
| [18](wiki/v18/index.md) | Primary | Buffer partitioning, custom statistics, vacuum hooks, logical replication, row-level security |
| [17](wiki/v17/index.md) | Active | Query planner tutorial, index bloat, concurrent index builds, partitioning |
| [14](wiki/v14/index.md) | Active | Functions in `WHERE` clauses, MultiXact performance, row-level security |
| [12](wiki/v12/index.md) | Legacy | Join selectivity, expression index statistics, `pgstatindex`, corruption checks, `psql` |

## Getting Started

Open a fresh working copy in VS Code or another Markdown viewer that follows relative links. You can read, search and follow wiki links without installing tools or downloading PostgreSQL.

- Browse the [global catalog](wiki/index.md) or choose a version above for its questions and codebase navigation guide.
- Look up terms in the [Wiki Glossary (unverified)](wiki/glossary.md). Each entry names the versions it covers.
- Use the indexes for navigation. For evidence, follow the source citations on content pages. These links need the matching local checkout described below.

A title marked `(unverified)` means a human has yet to mark the page as verified. The separate `verified_by_agent` field records whether an agent has completed a full source check. See the [verification rules](AGENTS.md#mandatory-verification-fields).

Read [AGENTS.md](AGENTS.md) before asking an agent to add or change a page.

### Query the wiki with an LLM CLI harness

Give a terminal agent read and write access to the working copy. If the source is missing, explicitly request the fetch first. For example, to ask about PostgreSQL 18, use these prompts in order.

```text
Follow AGENTS.md. Fetch PostgreSQL 18 into raw/postgres-18/ at the exact commit in the Supported Versions table in wiki/versions.md.
```

```text
Follow AGENTS.md. In PostgreSQL 18, how does VACUUM decide to truncate a relation?
```

If you omit the version, the agent uses the primary version and states that assumption. It files your question and the cited answer together under `wiki/vNN/questions/<category>/`, updates the indexes and appends to [the log](wiki/log.md).

The agent corrects typos and grammar before restating your question verbatim. It records the original wording and corrections in the log, or in its reply when there is no log entry. It asks first if a correction could change the meaning or you requested that the wording stay unchanged.

### What a clone does not carry

Git excludes the PostgreSQL checkouts and the project runtime. What you need depends on the task.

| Task | Prerequisites |
|---|---|
| Open source citations, answer a question or verify claims | The matching `raw/postgres-NN/` checkout at the exact manifest commit. Treat its files as read-only. |
| Investigate historical changes | The relevant Git history and file contents. A shallow or partial clone may lack them. Request any additional fetch explicitly. |
| Run a page’s measurements | The source checkouts and build tools listed in its `## Measurement Script`. The script creates its sandbox under `.wiki-runtime/tmp/`. |
| Lint the wiki | The project virtual environment. Lint checks **every supported version**, so each missing checkout produces errors even if you edited only one version. |

### If you will edit pages

```bash
python3 -m venv .wiki-runtime/venv                # once per clone (no packages required)
.wiki-runtime/venv/bin/python scripts/wiki_lint   # after every wiki-facing change
```

`scripts/wiki_lint` checks links, required front matter, registered versions and source pins,
question/answer sections, common-concept sections, verification fields and dates, and
landing-page coverage. Managed source citations must point to files with positive, ordered
line ranges within the file. The parser accepts code-formatted link labels and angle-bracket
destinations, ignores fenced examples, and rejects retired Obsidian source citations.

Errors produce a failing exit status. Add `--warnings-as-errors` to fail on warnings too.
The linter reports dirty source checkouts as warnings. It creates `.wiki-runtime/cache/wiki_lint/` and `.wiki-runtime/logs/`. It scans Markdown under `wiki/`, so check README links separately. Review citation support, glossary entries and contradictions by hand as [AGENTS.md](AGENTS.md#mandatory-lint) requires.

## Project Structure

- `wiki/`: Wiki content
- `raw/`: PostgreSQL source checkouts
- `scripts/`: Tooling scripts
- `.wiki-runtime/`: Generated artifacts and venv

## More Information

- [The Idea](idea.md) describes the LLM wiki approach.
- [Wiki log](wiki/log.md) records recent work and validation results.
