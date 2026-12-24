# Shared glossary and core workflows

Part of [AGENTS.md](AGENTS.md). The root instructions and their rule precedence apply throughout this guide.

## MANDATORY Shared Glossary

The wiki must have exactly one glossary at `wiki/glossary.md`, shared by every PostgreSQL version. It explains the vocabulary a reader who is not a PostgreSQL source-code developer needs to follow the wiki and the pinned source trees.

Scope and entries:

- Include PostgreSQL-specific jargon, acronyms, source-code terminology, and advanced database or systems concepts encountered in wiki work. Cover the terms needed to understand the current interaction rather than adding an unrelated vocabulary dump.
- Keep one canonical entry per term, with aliases and expanded acronyms in the same entry. Use alphabetical `###` term headings under `## Terms` and keep their anchors stable. If a term is renamed or merged, preserve its old anchor or repair every incoming link.
- Lead each entry with a short, plain-language definition. Explain why it matters when reading PostgreSQL source, name the relevant symbols or structures, and cite the evidence. Distinguish easily confused meanings and link related glossary entries when useful.
- State the PostgreSQL versions checked for each entry. Keep a shared definition where the evidence supports it, and place version-specific meanings or implementation differences inside that same entry with matching-version citations. Do not infer that a definition or behavior applies to every version merely because the glossary is shared.
- Keep entries concise and source-backed. Detailed engine walkthroughs, user questions, operational SQL, and measurements belong on their existing document types. Link matching-version common concept pages for deeper treatment when they exist; the glossary does not replace them.

Maintenance on every wiki interaction:

1. Review the glossary before answering, ingesting, creating, editing, reviewing, verifying, measuring, reorganizing, adding a version, or repinning. This also applies to wiki questions answered in chat without filing a page. If the glossary does not exist, create it as part of the next authorized wiki-content task.
2. Identify the jargon and advanced concepts the interaction uses. Check the relevant entries for missing definitions, unexplained acronyms, misleading wording, stale source links, and missing version qualifications.
3. Add or revise the affected entries in the same task. Glossary maintenance is mandatory and does not require a separate user request. Reuse existing entries; do not create duplicate glossaries or a new common concept page as a side effect.
4. Verify additions and corrections against the relevant pinned `raw/postgres-NN/` checkout. Put unresolved meanings or unsupported version applicability under `## Open Questions`; do not publish guesses as definitions. When a version is repinned, re-check every glossary citation and qualification for that version before updating its recorded pin.
5. Add or repair glossary links on the documents being worked on. Check term anchors, the glossary Contents, source references, and its pin table before finishing.
6. Record the glossary changes in the task's `wiki/log.md` entry. If the review finds nothing to change, record that outcome instead of making a cosmetic edit. For an interaction that otherwise needs no log entry, state the glossary review outcome briefly in the response; any actual glossary edit still requires normal bookkeeping and lint.

Links from wiki documents:

- Every content page other than the glossary itself must link the glossary in `## Navigation` and link relevant term entries on first substantive use in explanatory prose. Preserve verbatim `## Question` text and executable code blocks; put links in the surrounding explanation. A glossary navigation link alone does not replace useful term links.
- Link the glossary from `wiki/index.md`, `wiki/overview.md`, `wiki/versions.md`, and every `wiki/vNN/index.md`. Use `(unverified)` in navigation link text while the glossary's `verified:` is not `true`.
- Use complete page-relative Markdown links. From a categorized question page: `[MVCC](../../../glossary.md#mvcc)` and `[Wiki Glossary (unverified)](../../../glossary.md)`. From a common concept page use `../../glossary.md`; from a version-root guide or landing page use `../glossary.md`; from a wiki-root page use `glossary.md`.
- Check that each linked entry exists and that any version qualification fits the consumer page. A link supplies vocabulary, not proof of behavior: the consumer still needs its own matching-version raw citations.
- Existing pages gain the navigation link and relevant term links when next worked on. Do not mass-edit unrelated pages solely to backfill glossary links. Common concept pages gain links only during their own authorized work or a repin, preserving their read-only rule.

Evidence and document shape:

- Use `type: glossary`. This is the only shared glossary, not a question page or a version-local common concept page. Do not put it under `wiki/vNN/`, and do not copy its entries into per-version glossaries.
- Use implementation source as primary evidence and only the pinned checkouts listed in `wiki/versions.md`. Same-checkout docs, tests, and history may support definitions. Do not use model memory, external websites, or prior wiki prose as factual evidence.
- Cite every definition and behavioral qualification with a complete Markdown link. From this page the source prefix is `../raw/postgres-NN/`, for example `[file.c#Symbol](../raw/postgres-NN/path/file.c#L42-L58)`. Each citation must match the version stated for the claim it supports.
- Record every cited version and its full exact commit in `## Source Pins`, matching `wiki/versions.md`. A pin table entry does not imply that every term was checked on that version; each term carries its own checked-version scope.
- Use this front matter, in this exact order, when creating the document:

```yaml
type: glossary
verified: false
verified_by_agent: not yet
```

- Use these required headings in order, with a Contents entry for every `##` and `###` heading except Contents itself:

```md
# Wiki Glossary (unverified)

## Contents
## Scope
## Source Pins
## Terms
## Open Questions
## Source References
## Navigation
```

- Keep `## Terms` and `## Source References` non-empty. `## Scope` explains the audience, shared-document scope, and per-entry version qualifications. `## Navigation` links the global index and version manifest.
- Preserve the human-only `verified:` field. After changing definitions or their evidence, set `verified_by_agent: not yet` unless every glossary claim has been re-checked against its recorded pins. Updating a few entries does not justify an agent-verification timestamp for the entire glossary.
- Run `scripts/wiki_lint` after glossary edits. Its current checks do not enforce the glossary's existence, type, shape, pin table, per-entry evidence scope, required inbound links, or term anchors; verify those by hand rather than treating a clean lint result as complete verification.

## Core Workflows

### MANDATORY Add A Supported Version

1. Add the source checkout under `raw/postgres-NN/`.
2. Pin it to an exact commit.
3. Add it to `wiki/versions.md`.
4. Create `wiki/vNN/index.md`.
5. Create `wiki/vNN/codebase-navigation-guide.md`.
6. Review the shared glossary for the new version, adding source-backed terms or version qualifications as needed; link it from the new landing page and guide.
7. Update `wiki/index.md`.
8. Check the new pages for contradictions; see `MANDATORY Contradiction Checks`.
9. Append to `wiki/log.md` and run `scripts/wiki_lint`.

### MANDATORY Answer And File

1. Assume the primary version unless the user specifies another.
2. Use `wiki/versions.md`, `wiki/index.md`, and the version landing page as navigation only.
3. Build the deep-inquiry context envelope from the pinned checkout.
4. List the jargon and concepts the answer leans on, review `wiki/glossary.md`, and read `wiki/vNN/common-concepts/` for that version. Maintain the relevant glossary entries and plan links to both vocabulary and existing deeper explanations; see `MANDATORY Shared Glossary` and `MANDATORY Common Concept Documents`.
5. Draft a claim-to-source map and the causal map required by `MANDATORY Technical Explanations`. Mark each claim of non-default behavior with its default, cause, and mechanism; see `MANDATORY Non-Default Behavior`.
6. Move unverified claims to `## Open Questions`.
7. Answer with matching-version raw citations, following `MANDATORY Technical Explanations` and linking the concept pages instead of re-explaining their concepts. Do not edit a concept page as part of this work.
8. If the page reports a measured number, run the page's script and file it under `## Measurement Script`, then run the script's cleanup stage so no server or sandbox is left behind; see `MANDATORY Measurement Script`.
9. File the answer inline in the question page under `wiki/vNN/questions/<category>/` (`type: question`). Choose the category with `MANDATORY Question Categories`. Do not create a separate answer page; see `MANDATORY Question Documents`.
10. Include `## Context Reviewed`, `## Evidence Map`, and `## Open Questions` in every filed page; see `MANDATORY Question Documents`.
11. Add the `## Contents` table of contents; see `MANDATORY Table of Contents`.
12. Check the page for contradictions, and fix or report each one; see `MANDATORY Contradiction Checks`.
13. Check glossary term links and the glossary link in `## Navigation`, then update indexes and log. Name any missing or wrong common concept page in your response instead of changing it; glossary maintenance remains part of this task.

### MANDATORY File Or Change A Common Concept Document

Run this workflow only when the user asks for the concept page itself. Never as a step inside another document's work.

1. Confirm the target version and the exact concept boundary with the user.
2. Read `wiki/vNN/common-concepts/` for that version to check the concept has no page and no overlapping page. Review the shared glossary's related entries so its concise definitions and the concept page's deeper explanation agree.
3. Build the deep-inquiry context envelope from the pinned checkout and draft a claim-to-source map. Map the mechanism and structure its explanation according to `MANDATORY Technical Explanations`, within the required common concept headings. Explain each statement of non-default behavior as `MANDATORY Non-Default Behavior` requires.
4. File or edit `wiki/vNN/common-concepts/<concept-slug>.md` with `type: common-concept`, the required headings, and matching-version raw citations only; see `MANDATORY Common Concept Documents`.
5. Keep it source-only. Move anything unresolved to `## Open Questions`, and leave measurements to the question page that ran them.
6. Check the page for contradictions; see `MANDATORY Contradiction Checks`. Re-read the pages that link the concept page and report, without editing them, any consumer the change now contradicts.
7. Maintain the relevant glossary entries and add the concept page's term and glossary navigation links. Link the concept page from `wiki/vNN/index.md` under `## Common Concepts` and from `wiki/index.md`, then append to `wiki/log.md` and run `scripts/wiki_lint`.
