# Wiki document types and structure

Part of [AGENTS.md](AGENTS.md). The root instructions and their rule precedence apply throughout this guide.

## MANDATORY Codebase Navigation Guide

Every supported version must have one codebase navigation guide:

```text
wiki/vNN/codebase-navigation-guide.md
```

- Use `type: codebase-navigation-guide`.
- File it at the version root, not under `questions/`, `common-concepts/`, or `answers/`.
- Treat it as version-local content and as a question-style document. It must have front matter, a `## Contents` table of contents, `## Question`, inline `## Answer`, matching-version raw source citations, `## Context Reviewed`, `## Evidence Map`, `## Open Questions`, `## Source References`, and `## Navigation`.
- Apply every `MANDATORY Question Documents` rule unless it conflicts with the fixed `type:` or fixed root-level path for this guide.
- If a user-requested guide prompt exists, restate that prompt verbatim under `## Question` after applying `MANDATORY Prompt Hygiene`. If the guide is generated as a mandatory per-version scaffold without a user prompt, use this canonical question text: `Create a codebase navigation guide document for PostgreSQL NN.`
- The guide must orient readers to the pinned checkout's source layout, normal SQL statement path, utility-command path, generated files and catalog/parser/header implications, key data structures, extension/contrib boundaries, tests, and docs.
- Update the guide when adding a supported version, repinning a supported version, or making a meaningful source-tree coverage change that affects codebase navigation.
- Link the guide from `wiki/index.md` and the matching `wiki/vNN/index.md`.

## MANDATORY Question Documents

When a user asks a question, the deliverable is a single `type: question` page that holds both the question and its answer. Do not spin off a separate answer document.

- File the page under `wiki/vNN/questions/<category>/`, using a category from `MANDATORY Question Categories`. Never file a question directly under `wiki/vNN/questions/`.
- Restate the user prompt verbatim under `## Question`, with any corrections made under `MANDATORY Prompt Hygiene`.
- Put the full answer, with matching-version raw citations, inline under `## Answer`.
- Add `## Measurement Script` when the page reports a measured number; see `MANDATORY Measurement Script`.
- Always include `## Context Reviewed`, `## Evidence Map`, and `## Open Questions` on the same page. When nothing is open, say so under `## Open Questions`.
- Scaffold a new page from `templates/question.md`.

Why one document per question, not a question page plus an answer page:

- A user's question is the canonical entry point. The answer belongs with the question that motivated it, so a reader sees both without a second hop.
- One page per Q&A removes duplicate, drifting pages. A separate answer document forces two titles, two `(unverified)` hints, two `pinned_commit:` values, and two index entries to keep in sync.
- It keeps verification honest. One page carries one `verified:` / `verified_by_agent:` state over one claim-to-source map, instead of a question page that silently goes stale against its answer page.

`type: answer` is retired, and no answer page remains. Do not file one.

## MANDATORY Question Categories

Every `type: question` page lives in exactly one category directory:

```text
wiki/vNN/questions/<category>/<page>.md
```

A question page filed directly under `wiki/vNN/questions/` is misfiled. There is no uncategorized location.

The category set is closed. Use exactly these six directory names, in every version:

| Directory | Covers |
|---|---|
| `query-planning` | Planner and optimizer behavior: cost and selectivity estimation, the statistics the planner reads, join and scan strategy, partition pruning, plan caching and re-planning, plan shape, and planner-visible expression and routine semantics. |
| `indexing` | Index access methods and their on-disk structure: index builds and rebuilds, index-specific DDL, bloat and page density, index-only scans, and per-AM behavior such as B-tree, GIN, GiST, BRIN, and hash. |
| `storage-and-vacuum` | How rows and pages are stored and reclaimed: heap and page layout, TOAST, the buffer manager, the free space and visibility maps, VACUUM and autovacuum, REPACK and CLUSTER, and MVCC bookkeeping such as MultiXact and the xid horizon. |
| `replication-and-wal` | WAL generation and replay: checkpoints, crash recovery, archiving, and physical and logical replication including slots, origins, and apply workers. |
| `observability` | How the server reports on itself: cumulative and dynamic statistics views, `pg_stat_statements`, EXPLAIN instrumentation output, progress reporting, wait events, and logging. |
| `server-administration` | The server as an installation rather than as a query: GUC configuration, security and access control, extension and hook surfaces, contrib inventory, client tools, and operational runbooks. |

Pick the category in this order and stop at the first rule that decides:

1. File by the subsystem the question is *about*, not by the tool used to observe it. B-tree page density is `indexing` even when `pgstatindex` supplies the numbers; what the statistics interface itself exposes is `observability`.
2. If two categories still fit, file under the subsystem that supplies most of the page's source citations. Vacuum extension hooks are `storage-and-vacuum` because the cited symbols are vacuum and autovacuum code.
3. If it is still tied, take the first matching category in the table order above.

Category rules:

- One page, one category directory. Do not copy, symlink, or re-file the same page under a second category. When a page matters to a second category, link it from that category's group on the version landing page.
- The same question basename uses the same category in every version, so `wiki/v12/questions/indexing/create-index-concurrently.md` and `wiki/v18/questions/indexing/create-index-concurrently.md` stay parallel and cross-version comparison is a directory diff.
- Create a category directory when its first page is filed. Do not create empty category directories.
- Never invent a category name. Adding, renaming, or removing a category is a repo-wide change: update this section, move every affected page, fix the page-relative links in and to those pages, update `wiki/index.md`, every `wiki/vNN/index.md`, and `wiki/versions.md`, then append to `wiki/log.md` and run `scripts/wiki_lint`.
- `scripts/wiki_lint` does not check category placement, so verify the directory name against the table above before filing.

Index grouping:

- `wiki/vNN/index.md` groups its `## Questions` list under one `### <Category label>` heading per non-empty category, in the table order above.
- `wiki/index.md` uses the same grouping one level deeper, as `#### <Category label>` under each `### PostgreSQL NN` section.
- Category labels are the title-cased directory name: Query Planning, Indexing, Storage and Vacuum, Replication and WAL, Observability, Server Administration.

## MANDATORY Common Concept Documents

A common concept document is the wiki's detailed explanation of one PostgreSQL concept for one version. Other pages link it instead of repeating that explanation. The shared glossary supplies concise vocabulary across versions; common concept pages retain their version-local depth and read-only rules.

- Use `type: common-concept`.
- File it at `wiki/vNN/common-concepts/<concept-slug>.md`.
- Create a concept page only when the user asks for that page. It is never a side effect of another document and never a mandatory per-version scaffold, unlike `MANDATORY Codebase Navigation Guide`. A version with no concept page is a valid state.
- Common concept pages are not categorized. `MANDATORY Question Categories` does not apply to them.
- One page per concept per version. The page is pinned to that version like any other page, and every citation comes from the matching `raw/postgres-NN/` checkout.
- Use the same basename for the same concept in every version, so `wiki/v17/common-concepts/visibility-map.md` and `wiki/v18/common-concepts/visibility-map.md` stay parallel.
- Name the page for the concept, not for a question: `visibility-map.md`, `multixact.md`, `shared-buffer-mapping.md`.
- Create the `common-concepts/` directory when its first page is filed. Do not create it empty.

What belongs on a concept page, one concept per page:

- What it is, in the lead, in one paragraph.
- Why the engine has it.
- How it works on the normal path, plus the edge and error paths that change its meaning.
- Where it lives in the pinned source tree.
- The structs, macros, functions, catalogs, and GUCs that carry it.
- Where it meets neighboring concepts, and where that boundary is.

What does not belong on a concept page:

- A user's question or its answer. That is a `type: question` page, and it links the concept page.
- Measured numbers. A concept page is source-only, so `MANDATORY Measurement Script` never applies to it. Measurements belong on the question page that ran them.
- A list of the pages that use the concept. Links run from consumer to concept only, never back, so adding a consumer never edits the concept page.
- Cross-version comparison. Each version's page describes that version; a "changed in NN" answer is a question page.

Read-only from other work. A common concept page changes only when the user asks for a change to that concept page:

- While creating or editing any other document, do not create, edit, rename, re-scope, split, merge, or delete a common concept page. Use it as a source and link it.
- Filing, revising, or verifying a question page or a navigation guide is never a reason to touch a concept page, not to add a backlink, not to fix wording, not to widen a definition so it covers the new page.
- If a concept page is wrong, incomplete, or missing for the document you are writing, do not fix it in passing. Write what the current document needs on the current document, record the gap under that document's `## Open Questions`, and tell the user the concept page needs its own change.
- A change to a concept page is its own task, with the user's go-ahead, its own `wiki/log.md` entry, and a re-read of the pages that link it.
- Repinning a version is the only exception. A repin rewrites `pinned_commit:` and citation line ranges across that version's pages, concept pages included, as part of the repin task.

Use the concept layer when you file a document:

- Before drafting any page, list the concepts the answer leans on, then read `wiki/vNN/common-concepts/` for that version and link the pages that already cover them.
- Link the glossary entry on first substantive use of the term and also link the matching-version concept page for its deeper explanation; see `MANDATORY Writing Style`. Keep the consumer page's own coverage to what its question needs.
- Link only your own version's concept page. If the concept has no page for that version, explain what the consumer page needs inline and do not link another version's page.
- When a document needs a concept that has no page yet, say so in your response and propose the page. Do not create it as a side effect of the other document's work.

Evidence boundary:

- Every claim on a concept page cites matching-version raw source, like on any other content page.
- A consumer page may link a concept page instead of repeating the explanation, but every behavioral claim the consumer page makes still needs its own matching-version raw citation. `MANDATORY Evidence` still forbids uncited wiki prose as factual support.
- A concept page never cites a wiki page as evidence, including another concept page. It links wiki pages for navigation only.

Concept page shape. Front matter, in this exact order:

```yaml
type: common-concept
version: NN
pinned_commit: abc123...
verified: false
verified_by_agent: not yet
```

Required headings, in this order and with this exact text:

```md
# Concept Name (unverified)

## Contents
## Definition
## Why It Exists
## How It Works
## Where It Appears in Source
## Related Structures and Functions
## Interactions with Other Concepts
## Open Questions
## Source References
## Navigation
```

- Scaffold a new page from `templates/common-concept.md`, which carries this front matter and these headings.
- `## Definition` must be non-empty and must lead with the definition.
- Add `## Context Reviewed` and `## Evidence Map` before `## Open Questions` when the claim-to-source map is large.
- Do not drop or rename a required heading. `scripts/wiki_lint` matches each one by exact text.
- `MANDATORY Table of Contents`, `MANDATORY Citations`, `MANDATORY Writing Style`, and `MANDATORY Verification Fields` apply unchanged. From `wiki/vNN/common-concepts/`, the citation prefix is `../../../raw/postgres-NN/...`.

Bookkeeping and lint:

- `wiki/vNN/index.md` lists its concept pages under a `## Common Concepts` section, placed after `## Questions`.
- `wiki/index.md` lists them under a `#### Common Concepts` heading inside that version's `### PostgreSQL NN` section, after the question-category groups.
- `scripts/wiki_lint` checks front matter presence and key order, `version:` and `pinned_commit:` against `wiki/versions.md`, citations from the matching checkout only, complete Markdown citation form, a non-empty `## Source References`, the required headings above, a non-empty `## Definition`, the `(unverified)` title hint, and that `type: common-concept` and `wiki/vNN/common-concepts/` always pair.
- Lint cannot check that a consumer links an existing concept page, that a concept page stays source-only, or that another document's work left concept pages untouched. Check those by hand.

`type: concept` under `wiki/vNN/concepts/` is retired and replaced by this type. Do not file one. If an old-style concept page appears, refile it as `type: common-concept` under `wiki/vNN/common-concepts/`, fix the links into it, and log the move.

## MANDATORY Table of Contents

- Every content page must open with a `## Contents` table of contents: `type: question`, `type: codebase-navigation-guide`, `type: common-concept`, and `type: glossary` pages, regardless of page length.
- Navigation pages are exempt: `wiki/index.md`, `wiki/versions.md`, `wiki/log.md`, `wiki/overview.md`, and the `wiki/vNN/index.md` version landing pages.
- Place the `## Contents` block between the page title (`# ...`) and the first content section. On a question-style page, including `type: codebase-navigation-guide`, that means immediately before `## Question`.
- List every `##` and `###` section in document order as a nested Markdown bullet list: each `##` is a top-level bullet and its `###` subsections are indented two spaces beneath it. Do not list `####` or deeper headings.
- The `## Contents` section never lists itself.
- Keep it in sync with the page: update the table of contents whenever a `##`/`###` section is added, removed, renamed, or reordered.
- Link with page-internal Markdown anchors `[Section title](#slug)`. Build each `#slug` with the VS Code Markdown-preview rule: trim, lowercase, replace each whitespace run with `-`, then strip punctuation such as backticks and em dashes (`—`), but preserve underscores. So `### The three pg_index state flags` -> `#the-three-pg_index-state-flags`, `### How maintenance_work_mem is used` -> `#how-maintenance_work_mem-is-used`, and `## Open Questions` -> `#open-questions`. Suffix later duplicate slugs with `-1`, `-2`, and so on.
- `scripts/wiki_lint` does not validate `#`-anchor links, so every Contents link must be checked to resolve to its heading in VS Code Markdown preview.

Example (question page):

```md
# Page Title (unverified)

## Contents

- [Question](#question)
- [Answer](#answer)
  - [First answer subsection](#first-answer-subsection)
  - [Second answer subsection](#second-answer-subsection)
- [Context Reviewed](#context-reviewed)
- [Evidence Map](#evidence-map)
- [Open Questions](#open-questions)
- [Source References](#source-references)
- [Navigation](#navigation)

## Question
```

Migration note: existing content pages without a `## Contents` block remain valid and need not be changed until they are next substantially revised, at which point add the table of contents.

## MANDATORY Wiki Structure

- Keep the mandatory shared glossary at `wiki/glossary.md`, with `type: glossary`. It is the single vocabulary reference for the entire wiki; see `MANDATORY Shared Glossary`.
- Keep version-specific pages under `wiki/vNN/`.
- Each `wiki/vNN/` root must contain `index.md` and the mandatory `codebase-navigation-guide.md`.
- Within each `wiki/vNN/`, file pages by `type:` into a per-type subdirectory:
  - `wiki/vNN/questions/<category>/` for `type: question` pages. A question page carries its own answer inline; see `MANDATORY Question Documents`. The category directory is mandatory; see `MANDATORY Question Categories`.
  - `wiki/vNN/common-concepts/` for `type: common-concept` pages. Concept pages are not categorized, and other documents only read them; see `MANDATORY Common Concept Documents`.
- Do not create `wiki/vNN/answers/` or `wiki/vNN/concepts/`: `type: answer` and `type: concept` are retired.
- The version landing page `wiki/vNN/index.md` and `wiki/vNN/codebase-navigation-guide.md` are the only Markdown pages allowed at the version root.
- `wiki/vNN/questions/` itself holds only category directories, never Markdown pages.
- Use page-relative Markdown links for wiki page navigation, e.g. `[v18/index](../../index.md)` and `[versions](../../../versions.md)` from a `wiki/v18/questions/<category>/` page. `scripts/wiki_lint` checks that local Markdown wiki links resolve and rejects Obsidian wikilinks for wiki page navigation.
- Include the version segment, the type subdirectory, and the question category in links into per-version typed directories, e.g. `wiki/v18/questions/indexing/create-index-concurrently.md`. The mandatory codebase navigation guide is the root-level exception, e.g. `wiki/v18/codebase-navigation-guide.md`.
- Create a page only when the work justifies it.
- Do not create standalone call-chain or source-trace document families.
- Treat generated pages as drafts until source references are checked.
- Use a unicode/ASCII tree for visual directory representations.
