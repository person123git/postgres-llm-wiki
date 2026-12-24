# Technical writing and examples

Part of [AGENTS.md](AGENTS.md). The root instructions and their rule precedence apply throughout this guide.

## MANDATORY Writing Style

- Lead with the answer.
- Write for a technically competent reader who does not yet understand this specific mechanism. Write as a tutorial, not as a compressed technical proof.
- Use plain language and short sentences.
- Use short paragraphs with one main causal idea each. Avoid sentences with several independent causal claims.
- Define terminology before relying on it. Introduce implementation details only when they become relevant.
- Link PostgreSQL jargon, acronyms, and advanced concepts on first substantive use to their entry in `wiki/glossary.md`; add or improve the entry when needed. Also link an existing matching-version common concept page for deeper explanation; see `MANDATORY Shared Glossary` and `MANDATORY Common Concept Documents`.
- Use active voice and name concrete subjects.
- Use lists, tables, diagrams, and small code blocks for dense material. For dependent steps, branches, interactions, or state changes, follow `MANDATORY Technical Explanations`.
- Name conditions precisely. Avoid vague hedges.
- Make causal relationships explicit: use language such as "because", "therefore", "so", "which means", "as a result", "this causes", and "this value is then used by" where it explains the connection.
- Preserve all important technical details, meaningful edge cases, formulas, and source citations. Do not remove an important qualification to make an explanation shorter.
- Repeat a fact only when the repetition helps connect two stages of the explanation. Prefer explicit relationships over elegant but compressed prose.
- Skip filler and setup prose.
- Cite every example and attach each citation to the exact claim it supports, including claims in diagrams and tables.
- Never trade citation precision for readability.
- Name the objects in examples after a real-life scenario; see `MANDATORY Example Names`.

## MANDATORY Example Names

Name the tables, columns, indexes, constraints, statistics objects, and aliases in an example after a real-life scenario the reader recognizes, such as `customers.customer_id`, `orders`, or `invoices.amount`. Do not use placeholder names such as `a`, `b`, `t1`, `t2`, `x`, `k`, `v`, or `foo`.

- Apply this rule wherever an example appears: SQL snippets, worked examples, diagrams, tables, prose, measurement script fixtures and statements, and answers given in chat without filing a page.
- Choose names that match the role the data plays in the mechanism. Name a key after what it identifies (`customer_id`), give an unindexed, unordered column a name that fits that role (`crm_ref`), and use columns that are correlated in real life for a correlated fixture (`city_id`, `zip_id`, `state_id`).
- Derive short aliases from the table name, such as `c` for `customers` and `la` for `loyalty_accounts`, never `a` and `b`.
- When a script generates the data, say so beside the example, because the names describe roles, not real data.
- Use one set of names across the page. The example, the measurement script, plan excerpts, and the prose that interprets them must agree. Do not rename objects in the prose only: an example that reports measured numbers must quote the statement that ran; see `MANDATORY Measurement Script`.
- Renaming a fixture or statement in a filed measurement script changes the script text, so re-run the script before filing, as `MANDATORY Measurement Script` requires. Record an old-to-new name map with the last-run record, so that earlier runs, dated log entries, and commits that use the old names stay readable.
- Avoid names that need quoting or collide with keywords or system objects, such as `user`, `order`, or `table`.
- Keep the original names in these cases: verbatim excerpts from the pinned source, docs, or regression tests, and plan or error output quoted from them; catalog and system objects, types, and functions, such as `pg_class` or `xid`; and the verbatim `## Question` text.
- `scripts/wiki_lint` does not check this rule. Check example names by hand before filing.

Migration note: existing pages that use placeholder names remain valid and need not be changed until they are next substantially revised or re-measured, or until the user asks for the change.

## MANDATORY Technical Explanations

Apply this rule when writing or rewriting technical material. Organize the explanation around the mechanism's causal structure, not the paragraph structure of the source material.

If an explanation contains a multi-step causal chain, branching logic, multiple interacting functions, state transitions, or several conditions that determine different outcomes, you MUST externalize that logic before explaining it in detailed prose. The short main idea and the concepts needed to read the map come first; the logic map comes before the walkthrough. Do not make the reader reconstruct control flow or a dependency graph from paragraphs.

Choose the representation that exposes the mechanism:

| Logic to explain | Required representation |
|---|---|
| Conditional or execution logic | Flowchart or decision tree, as a readable text diagram, or as Mermaid with its citations in a keyed list beside it, because links inside a Mermaid diagram are not clickable and a plain Markdown preview may show it as source |
| Linear causal chain | Sequence of numbered steps |
| Lifecycle events or state changes | State-transition table |
| Cases that differ along the same dimensions | Comparison table |
| Formulas and numerical values central to the result | Worked calculation |

Use more than one representation when needed. Show inputs, conditions, transformations, outputs, and their dependencies; a diagram that merely repeats function names is insufficient. Never compress complicated branching or causal logic into a dense paragraph when it can be represented structurally.

### Required process before drafting

Alongside the claim-to-source map, identify:

1. The main surprising behavior or result.
2. The variables, stored values, estimates, or state that matter.
3. The functions or components involved.
4. The order in which information flows between them.
5. Every important conditional branch.
6. Which values come from current/live state and which come from stored or potentially stale state.
7. The lifecycle events that alter those values.
8. The final causal chain that produces the observed behavior.

Then choose the structural representations and organize the explanation around that map. Preserve the evidence and qualifications while reorganizing material by causal role.

### Required explanation structure

Use the following sequence for a mechanism explanation. Include the conditional parts whenever the mechanism has the corresponding branches, lifecycle events, interactions, formulas, or numerical evidence; do not invent them to fill a section.

Fit the sequence into the existing document shape:

| Document | Placement |
|---|---|
| Question page or codebase navigation guide | Inside `## Answer`, with subsections as needed |
| Common concept page | Main idea in `## Definition`; mental model, logic map, and walkthrough in `## How It Works`; relevant interactions in `## Interactions with Other Concepts` |
| Shared glossary | Keep definitions concise and link deeper explanations; use a compact structural representation if an entry itself explains dependent steps or branches |

Keep the mandated headings and their order. Keep `## Measurement Script`, evidence sections, and navigation in their prescribed positions, and update `## Contents` for any new or changed subsections. This rule does not authorize changes to common concept pages during another document's work.

#### 1. Main idea

Start with a short explanation in plain language: what happens, why it is surprising, and the core reason it happens. Do not begin with low-level implementation details.

#### 2. Mental model

Introduce only the concepts needed to follow the mechanism. For each important value, explain what it represents, where it comes from, whether it is live/current or stored, and which later calculation uses it. A value table can make these relationships explicit:

| Value | Meaning | Source | Live/current or stored | Later use |
|---|---|---|---|---|

If similarly named values come from different sources, explicitly contrast their origins and explain why that distinction matters. Do not assume a stored value is stale merely because it is stored; state the condition that makes it stale.

#### 3. Logic map

Show the mechanism structurally before the detailed prose whenever any of the triggers above applies. Expose the decisions and what each branch supplies to the next stage. For a linear chain, numbered steps suffice; for branching logic, show the branches and their outcomes. Preserve important conditions and source citations in the representation or in a clearly keyed explanation immediately beside it.

#### 4. Step-by-step explanation

Walk through the mechanism in causal order. Each step should answer **Input → Decision → Calculation → Output → Consequence**, as applicable. Explain how that output becomes a later input. Prefer one main causal idea per paragraph and use explicit causal language so the reader knows why one step follows another.

#### 5. Branches and exceptional cases

Show the cases explicitly whenever conditions change behavior. Prefer this table shape:

| Condition / state | Behavior | Consequence |
|---|---|---|

Include meaningful edge and error cases. Do not bury several special cases inside a long sentence. When a case departs from default behavior, explain why it does; see `MANDATORY Non-Default Behavior`.

#### 6. Lifecycle or state changes

If creation, rebuild, reset, restart, migration, analysis, vacuuming, invalidation, caching, refresh, or another event changes relevant state, give those events their own table:

| Event | State before | State after | Effect on later calculation |
|---|---|---|---|

State which values change, which remain unchanged, and when later readers see the change.

#### 7. Key interaction

When the surprising behavior comes from subsystems using different values, explain the mismatch directly: "Component A uses X, while component B uses Y. Because X and Y are derived differently, ... Therefore ..." Name the actual components, values, and consequence.

State non-obvious cancellation, scaling, clamping, rounding, or other interactions explicitly. Do not expect the reader to notice them from a formula alone.

#### 8. Formula explanation

Define every term before showing a formula. Then show the formula and immediately explain its practical meaning in plain language. Preserve its conditions and qualifications. If two terms grow together and cancel or partially cancel, demonstrate that relationship explicitly, including any limits on the cancellation.

#### 9. Worked example

If the source material contains numerical evidence, reproduce the relevant calculation step by step. State where each number came from, separate the inputs from the calculation and the result, and explain what the result demonstrates. Keep measured values distinct from estimates and derived values, and cite their sources.

For numbers produced by running PostgreSQL, `MANDATORY Measurement Script` still applies. A worked example does not replace the published script, and a calculation does not establish the engine behavior behind it.

#### 10. Final causal summary

Finish the explanation with a concise causal chain: **initial state → input or event → transformation → interaction → observed result → relevant refresh or state change**. Use the actual mechanism and omit stages that do not apply. The reader should be able to understand the main mechanism from this summary alone, including the conditions that determine the result.

### Critical quality test

Before finalizing, ask:

- Would a reader need to draw a diagram, state table, or dependency graph themselves to understand this explanation? If yes, the explanation is unfinished: create that representation in the document or answer.
- Are multiple pieces of logic still compressed into a paragraph merely because they appeared together in the source? If yes, reorganize them by causal role.

Check these requirements by hand. A clean `scripts/wiki_lint` result does not establish that an explanation exposes its causal structure.

## MANDATORY Non-Default Behavior

Whenever a statement describes PostgreSQL functionality behaving differently from its default behavior, explain why it behaves differently. Do not leave the reader to guess what changed the behavior.

The rule follows what a statement describes, not how it is worded. It also covers a statement that reports a non-default behavior or result as a plain fact, without naming the default or calling the case an exception. For example, a statement of the form "A does B" is covered when A would not do B by default. Whatever makes A do B in this case, such as a changed setting or option, a fixture, stored state, or a special-case branch, is the cause the explanation must name.

Default behavior is what the pinned server does when nothing overrides it: every GUC, storage parameter, and command option at its default, a build with default options, no extension or hook loaded, and the code path the functionality takes in the common case.

- Apply this rule wherever the statement appears: answer prose, tables, diagrams, worked examples, measurement results, glossary entries, common concept pages, and answers given in chat without filing a page.
- Put the explanation beside the statement, or link the section of the same page that holds it.
- Give the explanation these three parts:

| Part | What to state |
|---|---|
| Default | What the functionality does by default. |
| Cause | What makes this case different, named precisely: a non-default GUC, storage parameter, command option, or build option; catalog, data, or stored state; an extension or hook; or a condition that sends the code down a special-case branch. |
| Mechanism | How the cause produces the different behavior: the code that reads the setting or tests the condition, and the path it takes instead of the default one. |

- Cite each part from the matching `raw/postgres-NN/` checkout. Establish the default from the pinned source, such as the GUC's boot value, the storage parameter's default, or the branch the code takes when the option is absent. Never take a default from model memory; see `MANDATORY Evidence`.
- A GUC can have two defaults: its compiled-in boot value, and a different value that `initdb` writes into a new cluster's configuration file, as it does for `shared_buffers`. When the two differ, say which one the statement compares against.
- When the cause is a setting, give the value in effect, the default value, and where the value was set, such as the measurement script, the configuration file, or a `SET` in the session. If you also suggest changing it, `MANDATORY GUC Changes` applies.
- When a measurement runs with a non-default setting, build option, or fixture state, name each result that depends on it, say why the script needs it, and say what the default does instead. Report the default's result as measured only if the script ran a default leg; otherwise cite the source for it.
- A behavior that differs from an earlier version's default is a cross-version claim. Support it with the target checkout's own history, as `MANDATORY Deep Inquiry` requires.
- If the pinned checkout does not establish the cause or the mechanism, do not guess. File the observed behavior, the default it departs from, and the missing reason under `## Open Questions`.
- Do not call a behavior non-default, unusual, or an exception without stating the default it departs from.
- This rule does not authorize changes to common concept pages during another document's work.
- `scripts/wiki_lint` does not check this rule. Check every such statement by hand before filing. To find the statements that never name the default, trace each setting, option, or fixture state that a page's script changes to every claim that depends on it.

Migration note: existing pages that state non-default behavior without this explanation remain valid and need not be changed until they are next substantially revised or reviewed, at which point add the explanation.
