---
type: codebase-navigation-guide
version: 19
pinned_commit: 5c839a2a08b9b87a349be97371fac6c5a2873b10
verified: false
verified_by_agent: not yet
---

# PostgreSQL 19 Codebase Navigation Guide (unverified)

## Contents

- [Question](#question)
- [Answer](#answer)
  - [Fast Map](#fast-map)
  - [SQL Statement Path](#sql-statement-path)
  - [Utility Command Example: REPACK](#utility-command-example-repack)
  - [Generated And Catalog Files](#generated-and-catalog-files)
  - [Key Data Structures](#key-data-structures)
  - [Tests And Docs](#tests-and-docs)
  - [Navigation Checklist](#navigation-checklist)
- [Context Reviewed](#context-reviewed)
- [Evidence Map](#evidence-map)
- [Open Questions](#open-questions)
- [Source References](#source-references)
- [Navigation](#navigation)

## Question

Create a codebase navigation guide document for PostgreSQL 19.

Prompt note: this is the canonical mandatory guide prompt for `type: codebase-navigation-guide`.

## Answer

Use the PostgreSQL 19 checkout as a set of subsystem maps. The top-level `src/Makefile` names the major source families, and the backend makefile narrows server code into backend subsystems, helper libraries, generated headers, and the `postgres` target [src/Makefile#SUBDIRS](../../raw/postgres-19/src/Makefile#L15-L36) [backend/Makefile#SUBDIRS](../../raw/postgres-19/src/backend/Makefile#L19-L31) [backend/Makefile#all](../../raw/postgres-19/src/backend/Makefile#L84-L84).

### Fast Map

| Need | Start here | Evidence |
|---|---|---|
| Server subsystems | `src/backend/` | `src/backend/Makefile` is the short ownership map for backend directories and build-time generated headers [backend/Makefile#SUBDIRS](../../raw/postgres-19/src/backend/Makefile#L19-L31). |
| [Access methods](../glossary.md#access-method) | `src/backend/access/` | The access makefile separates access-method and transaction subdirectories under `src/backend/access` [access/Makefile#SUBDIRS](../../raw/postgres-19/src/backend/access/Makefile#L11-L27). |
| Storage and locks | `src/backend/storage/` | Storage is split by the storage makefile into directories such as [buffer](../glossary.md#buffer-manager), file, IPC, lock-manager, page, smgr, and sync code [storage/Makefile#SUBDIRS](../../raw/postgres-19/src/backend/storage/Makefile#L11-L21). |
| Client programs | `src/bin/` | Client and maintenance programs are listed under `src/bin`, with Windows `pgevent` added conditionally [bin/Makefile#SUBDIRS](../../raw/postgres-19/src/bin/Makefile#L16-L40). |
| Frontend APIs | `src/interfaces/` | PostgreSQL 19 builds `libpq` and `ecpg`, and conditionally adds `libpq-oauth`, from `src/interfaces` [interfaces/Makefile#SUBDIRS](../../raw/postgres-19/src/interfaces/Makefile#L15-L18). |
| [Extensions](../glossary.md#extension) | `contrib/` | The contrib makefile lists built [contrib](../glossary.md#contrib) modules and adds platform/language-conditional modules such as `pgcrypto`, `uuid-ossp`, `xml2`, `sepgsql`, and PL transform modules [contrib/Makefile#SUBDIRS](../../raw/postgres-19/contrib/Makefile#L7-L89). |

### SQL Statement Path

1. For the simple-query protocol, start in `exec_simple_query()`. It parses the query string with `pg_parse_query()`, then proceeds through analysis, rewrite, planning, [portal](../glossary.md#portal) setup, and execution for each raw statement [postgres.c#exec_simple_query](../../raw/postgres-19/src/backend/tcop/postgres.c#L1029-L1225) [postgres.c#pg_parse_query](../../raw/postgres-19/src/backend/tcop/postgres.c#L616-L645).
2. Parse analysis and rewrite live behind the `pg_analyze_and_rewrite_*()` wrappers and `pg_rewrite_query()`. The normal statement path reaches `QueryRewrite()` before planning [postgres.c#pg_analyze_and_rewrite](../../raw/postgres-19/src/backend/tcop/postgres.c#L682-L851) [rewriteHandler.c#QueryRewrite](../../raw/postgres-19/src/backend/rewrite/rewriteHandler.c#L4683-L4737).
3. [Planning](../glossary.md#planner) begins at `pg_plan_queries()`. Normal queries enter `planner()`, which either uses `planner_hook` or `standard_planner()`, and `subquery_planner()` builds the per-query planner state [postgres.c#pg_plan_queries](../../raw/postgres-19/src/backend/tcop/postgres.c#L987-L1025) [planner.c#planner](../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L339-L381) [planner.c#subquery_planner](../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L781-L856).
4. Execution is portal-driven. `PortalRun()` dispatches portal execution, and the [executor](../glossary.md#executor) entry points are `ExecutorStart()` and `ExecutorRun()` with hook-aware standard implementations [pquery.c#PortalRun](../../raw/postgres-19/src/backend/tcop/pquery.c#L685-L854) [execMain.c#ExecutorStart-Run](../../raw/postgres-19/src/backend/executor/execMain.c#L124-L345).
5. [Utility commands](../glossary.md#utility-command) are routed outside normal plan execution. `ProcessUtility()` exposes `ProcessUtility_hook`; without a [hook](../glossary.md#hook) it calls `standard_ProcessUtility()` [utility.c#ProcessUtility](../../raw/postgres-19/src/backend/tcop/utility.c#L501-L597).

### Utility Command Example: REPACK

PostgreSQL 19's new [`REPACK`](../glossary.md#repack) command shows how one utility command can span several source families. Read it in this order:

1. **Dispatch.** `standard_ProcessUtility()` sends a `T_RepackStmt` to `ExecRepack()` [utility.c#T_RepackStmt](../../raw/postgres-19/src/backend/tcop/utility.c#L863-L865).
2. **Command code.** `ExecRepack()`, `cluster_rel()` and the rewrite engine live in `src/backend/commands/repack.c` [repack.c#ExecRepack](../../raw/postgres-19/src/backend/commands/repack.c#L259-L260) [repack.c#cluster_rel](../../raw/postgres-19/src/backend/commands/repack.c#L509-L715).
3. **Decoding worker.** `REPACK (CONCURRENTLY)` starts a [background worker](../glossary.md#background-worker) whose entry point, `RepackWorkerMain()`, is in `src/backend/commands/repack_worker.c`. The worker is registered by name in the postmaster's internal worker table [repack_worker.c#RepackWorkerMain](../../raw/postgres-19/src/backend/commands/repack_worker.c#L58-L178) [bgworker.c#RepackWorkerMain](../../raw/postgres-19/src/backend/postmaster/bgworker.c#L149-L152).
4. **Output plugin.** The worker decodes WAL with the `pgrepack` [logical decoding](../glossary.md#logical-decoding) output plugin in `src/backend/replication/pgrepack/`. That plugin is a loadable shared library built next to `pgoutput`, not a `contrib` module [src/Makefile#SUBDIRS](../../raw/postgres-19/src/Makefile#L15-L36) [pgrepack.c#_PG_output_plugin_init](../../raw/postgres-19/src/backend/replication/pgrepack/pgrepack.c#L38-L46).
5. **Observability and tests.** Progress appears in `pg_stat_progress_repack`, defined in `system_views.sql` [system_views.sql#pg_stat_progress_repack](../../raw/postgres-19/src/backend/catalog/system_views.sql#L1349-L1378). The concurrent-mode tests live in `contrib/test_decoding` and in the `injection_points` isolation specs, because they need logical decoding and timing control [test_decoding/sql/repack.sql](../../raw/postgres-19/contrib/test_decoding/sql/repack.sql#L1-L111).

The [REPACK question page (unverified)](questions/storage-and-vacuum/repack-command.md) explains the mechanism.

### Generated And Catalog Files

Treat generated headers and [catalog](../glossary.md#catalog) artifacts as part of the navigation surface. The backend `generated-headers` target depends on [LWLock](../glossary.md#lwlock) names, catalog headers, node headers, utility headers, and `parser/gram.h` [backend/Makefile#generated-headers](../../raw/postgres-19/src/backend/Makefile#L183-L188). Catalog headers generate through `src/include/catalog/Makefile`, and `pg_index.h` shows the catalog-header pattern with `CATALOG()` plus generated index declarations [catalog/Makefile#generated-headers](../../raw/postgres-19/src/include/catalog/Makefile#L127-L131) [pg_index.h#CATALOG](../../raw/postgres-19/src/include/catalog/pg_index.h#L31-L78).

### Key Data Structures

Keep these structs open when tracing behavior:

| Structure | Why it matters |
|---|---|
| `RawStmt` and `Query` | Raw [parse trees](../glossary.md#parse-tree) become analyzed `Query` trees before rewrite and planning [parsenodes.h#Query](../../raw/postgres-19/src/include/nodes/parsenodes.h#L120-L259) [parsenodes.h#RawStmt](../../raw/postgres-19/src/include/nodes/parsenodes.h#L2086-L2094). |
| `PlannedStmt` | [Planner output](../glossary.md#plannedstmt) and utility wrappers are represented as `PlannedStmt` nodes [plannodes.h#PlannedStmt](../../raw/postgres-19/src/include/nodes/plannodes.h#L59-L135). |
| `PlannerGlobal`, `RelOptInfo`, and `Path` | These are the planner's global state, [relation state](../glossary.md#reloptinfo), and alternative access/join [path](../glossary.md#path) records [pathnodes.h#PlannerGlobal](../../raw/postgres-19/src/include/nodes/pathnodes.h#L168-L245) [pathnodes.h#RelOptInfo](../../raw/postgres-19/src/include/nodes/pathnodes.h#L1012-L1098) [pathnodes.h#Path](../../raw/postgres-19/src/include/nodes/pathnodes.h#L1986-L2027). |
| `QueryDesc`, `EState`, and `PlanState` | Executor entry points receive a `QueryDesc`, build query-wide `EState`, and execute a `PlanState` tree [execdesc.h#QueryDesc](../../raw/postgres-19/src/include/executor/execdesc.h#L33-L58) [execnodes.h#EState](../../raw/postgres-19/src/include/nodes/execnodes.h#L668-L763) [execnodes.h#PlanState](../../raw/postgres-19/src/include/nodes/execnodes.h#L1174-L1244). |
| `RelationData`, `TableAmRoutine`, and `IndexAmRoutine` | [Relation cache](../glossary.md#relcache) state points at table and index access-method callback tables [rel.h#RelationData](../../raw/postgres-19/src/include/utils/rel.h#L55-L135) [tableam.h#TableAmRoutine](../../raw/postgres-19/src/include/access/tableam.h#L321-L420) [amapi.h#IndexAmRoutine](../../raw/postgres-19/src/include/access/amapi.h#L233-L320). |
| `MemoryContextData` | [Memory contexts](../glossary.md#memory-context) form the allocation tree used by backend code [memnodes.h#MemoryContextData](../../raw/postgres-19/src/include/nodes/memnodes.h#L117-L134). |

### Tests And Docs

Use `src/test/Makefile` to choose between Perl/[TAP](../glossary.md#tap-test), postmaster, [regression](../glossary.md#regression-test), [isolation](../glossary.md#isolation-test), modules, authentication, recovery, and subscription test areas [test/Makefile#SUBDIRS](../../raw/postgres-19/src/test/Makefile#L15-L35). SQL regression tests build `pg_regress` and expose `check`/`installcheck` targets, while isolation tests build `isolationtester` and `pg_isolation_regress` [regress/GNUmakefile#targets](../../raw/postgres-19/src/test/regress/GNUmakefile#L36-L103) [isolation/Makefile#targets](../../raw/postgres-19/src/test/isolation/Makefile#L21-L64). Test-only extension modules live under `src/test/modules` [test/modules/Makefile#SUBDIRS](../../raw/postgres-19/src/test/modules/Makefile#L7-L85). Developer docs in `doc/src/sgml/filelist.sgml` include [BKI](../glossary.md#bki), catalogs, table AM, index AM, source-layout, storage, and contrib docs [filelist.sgml#developer-docs](../../raw/postgres-19/doc/src/sgml/filelist.sgml#L87-L120).

### Navigation Checklist

1. Confirm the target version and pin before reading source.
2. Use makefiles to find ownership before following call graphs.
3. For SQL behavior, separate the normal query path from `ProcessUtility()`.
4. Keep the relevant node structs open while reading planner or executor code.
5. Check generated-header, catalog, and test surfaces before drafting behavioral claims.

## Context Reviewed

- Version navigation: `wiki/versions.md`, `wiki/index.md`, recent `wiki/log.md`, and `wiki/v19/index.md`.
- Source layout: top-level, backend, access, storage, bin, interfaces, contrib, and test makefiles.
- Query path: `postgres.c`, `pquery.c`, `utility.c`, `rewriteHandler.c`, `planner.c`, and `execMain.c`.
- Data structures: parser, planner, executor, relation cache, table AM, index AM, and memory-context headers.
- Generated and test surfaces: backend generated-header rules, catalog generation rules, catalog headers, regression tests, isolation tests, test modules, and SGML file lists.
- Repin range `01c544e1..8055e337`: reviewed all 12 commits and changed paths against this guide. The `FOR PORTION OF` rewriter fix shifted `QueryRewrite()` by eight lines without changing this page's routing claim; the tree-wide `pg_always_inline` rename touched executor/storage files but not the guide's described boundaries.
- Repin range `8055e337..3aa54433`: reviewed all 31 commits and changed paths against this guide. The range stamped the source as `19beta2` in both supported build systems and adds a VM-consistency TAP test under the existing `pg_combinebackup` test tree [012_vm_consistency.pl#purpose](../../raw/postgres-19/src/bin/pg_combinebackup/t/012_vm_consistency.pl#L1-L6). Those two version lines have since moved on, so the current stamp citations live in the `135b867a530..dae3463fa96` note below. Neither change touches the guide's subsystem ownership map. All 58 existing source ranges remained content-identical at the same lines.
- Repin range `3aa54433..99e47536`: reviewed all 52 commits and changed paths against this guide. The range adds no top-level source family and does not alter the parse/analyze/rewrite/plan/portal/utility routing described here. The `GROUP BY ALL` revert removes one `Query`/`SelectStmt` field, the `FOR PORTION OF` fix removes one executor-state field, the injection-point makefile adds the existing `nbtree` test module to autoconf builds, and the final commit hardens concurrent logical-decoding activation; affected structure anchors were refreshed.
- Repin range `99e47536..67342a148`: reviewed all 152 commits and changed paths against this guide. The range adds no top-level source family and does not alter the parse/analyze/rewrite/plan/portal/utility routing described here. `f3a116a26ff` (WITH CHECK OPTION on `DELETE FOR PORTION OF` leftovers) shifted `QueryRewrite()` down by six lines [rewriteHandler.c#QueryRewrite](../../raw/postgres-19/src/backend/rewrite/rewriteHandler.c#L4683-L4737). `93b93f28fb1` and `424fb7160bc` add work only inside `ProcessUtilitySlow()`, so `ProcessUtility()` did not move [utility.c#ProcessUtility](../../raw/postgres-19/src/backend/tcop/utility.c#L501-L597), and `64a65ead123` changes `FillPortalStore()` one line for one, so `PortalRun()` did not move either [pquery.c#PortalRun](../../raw/postgres-19/src/backend/tcop/pquery.c#L685-L854). A 35-commit security batch dated 2026-08-10 precedes `3638289fb57` ("Stamp 19beta3."), so that range moved `REL_19_STABLE` to `19beta3` in both supported build systems (superseded by `19beta4`; see the `135b867a530..dae3463fa96` note below).
- Repin range `67342a148..135b867a530`: reviewed all 104 commits and changed paths against this guide. No release stamp moved in that range, so the source stayed `19beta3`, and no top-level source family, subsystem makefile, or generated-header rule changed — `src/Makefile`, the backend/access/storage/bin/interfaces/contrib makefiles, `src/include/catalog/Makefile`, `pg_index.h`, and the regression/isolation makefiles are byte-identical across the range. The parse/analyze/rewrite/plan/portal/utility routing is unchanged, but three anchors moved: `0ab90a5c941` reimplements join removal by editing the query jointree and re-deriving planner state, shortening `subquery_planner()` by one line [planner.c#subquery_planner](../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L781-L856); `3e8bcc8644f` reverts `ALTER TABLE ... MERGE/SPLIT PARTITION(S)`, dropping the `SinglePartitionSpec` node, the `PartitionCmd.partlist` field, and two `AlterTableType` values, which moves the `RawStmt` anchor up by 26 lines [parsenodes.h#RawStmt](../../raw/postgres-19/src/include/nodes/parsenodes.h#L2086-L2094); and `0ec36f4ba32` adds the `test_wait_lsn` module to `src/test/modules` [test/modules/Makefile#SUBDIRS](../../raw/postgres-19/src/test/modules/Makefile#L7-L85). `4f0af2635be` changes relation handling for AFTER triggers inside `execMain.c` without moving the executor entry points [execMain.c#ExecutorStart-Run](../../raw/postgres-19/src/backend/executor/execMain.c#L124-L345).
- Repin range `135b867a530..dae3463fa96` (2026-09-24): reviewed all 159 commits and changed paths against this guide.
  - **Stamp.** `b73d13c32c8` ("Stamp 19beta4.", tagged `REL_19_BETA4`, 2026-09-21) moves `REL_19_STABLE` to `19beta4` in both supported build systems. That pin was 17 commits past the tag [configure.ac#AC_INIT](../../raw/postgres-19/configure.ac#L20) [meson.build#project](../../raw/postgres-19/meson.build#L9-L12).
  - **No routing or ownership change.** No top-level source family, subsystem makefile, or backend generated-header rule changed. `src/Makefile`, the backend/access/storage/bin/interfaces/contrib makefiles, `pg_index.h`, `postgres.c`, `pquery.c`, and the regression/isolation makefiles are byte-identical across the range.
  - **Three feature reverts shrink the tree without changing the paths described here.** `2b9e1aff4d3` reverts SQL Property Graph Queries (SQL/PGQ). It deletes `propgraphcmds.c`, `parse_graphtable.c`, and `rewriteGraphTable.c`, and it removes the five `pg_propgraph_*` headers from the catalog header list; the generated-header rule itself is unchanged [catalog/Makefile#CATALOG_HEADERS](../../raw/postgres-19/src/include/catalog/Makefile#L20-L86) [catalog/Makefile#generated-headers](../../raw/postgres-19/src/include/catalog/Makefile#L127-L131). `a9d2f728240` reverts `UPDATE/DELETE FOR PORTION OF` and drops its executor, planner, and parse-node fields. `c05d5ce1236` reverts online data-checksum transitions: it deletes `src/backend/postmaster/datachecksum_state.c` and removes the `test_checksums` module from `src/test/modules` [test/modules/Makefile#SUBDIRS](../../raw/postgres-19/src/test/modules/Makefile#L7-L85). `db169985c10` also deletes `ddlutils.c`, which held the reverted `pg_get_*_ddl()` functions.
  - **Anchors moved.** The reverts and planner fixes (`22a8f53397e`, `2d48d0f153d`) moved these anchors:
    - `QueryRewrite()` moved up 146 lines [rewriteHandler.c#QueryRewrite](../../raw/postgres-19/src/backend/rewrite/rewriteHandler.c#L4683-L4737).
    - `ProcessUtility()` moved up 3 [utility.c#ProcessUtility](../../raw/postgres-19/src/backend/tcop/utility.c#L501-L597).
    - `planner()` and `subquery_planner()` moved down 10 [planner.c#planner](../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L339-L381) [planner.c#subquery_planner](../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L781-L856).
    - `RawStmt` moved up 75 [parsenodes.h#RawStmt](../../raw/postgres-19/src/include/nodes/parsenodes.h#L2086-L2094).
  - **Two struct ranges tightened.** The `Query` and `RawStmt` ranges now cover exactly their struct definitions; before, they had cut `Query` short and run past `RawStmt` into `InsertStmt` [parsenodes.h#Query](../../raw/postgres-19/src/include/nodes/parsenodes.h#L120-L259).
  - **Classification.** 9 commits touch a file this guide cites. `b73d13c32c8` changes a filed claim (the stamp). `2b9e1aff4d3`, `a9d2f728240`, `c05d5ce1236`, `22a8f53397e`, `2d48d0f153d`, `2ad89964202`, `7635a320679`, and `91ff666f1d8` touch cited files without changing the guide's claims. The other 150 are unrelated to it.
- Repin range `dae3463fa96..1ecc48b9bcc` (2026-10-09): reviewed all 99 commits and changed paths against this guide. No stamp moved, so the new pin, `REL_19_BETA4-116-g1ecc48b9bcc`, is still `19beta4` in both build systems [configure.ac#AC_INIT](../../raw/postgres-19/configure.ac#L20) [meson.build#project](../../raw/postgres-19/meson.build#L9-L12). No top-level source family, subsystem makefile, or generated-header rule changed. Three commits touch a file this guide cites, and none changes its routing or ownership claims: `651893c2270` fixes join-alias expansion in lateral `TABLESAMPLE` clauses inside `planner.c`, which moves `planner()` and `subquery_planner()` down one line [planner.c#planner](../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L339-L381) [planner.c#subquery_planner](../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L781-L856); `7166a1d0205` fixes describing a `FETCH` whose cursor is gone inside `pquery.c`, which moves `PortalRun()` down four [pquery.c#PortalRun](../../raw/postgres-19/src/backend/tcop/pquery.c#L685-L854); and `80db5ca9ece` adds one field to `ElidedNode` at the end of `plannodes.h`. All 77 citations are byte-identical at their shifted ranges.
- Repin range `1ecc48b9bcc..5c839a2a08b` (2026-12-14): reviewed all 356 commits and changed paths against this guide. The pin is now the 19.0 release tag `REL_19_0`.
  - **Stamp.** `0b8bff042a9` ("Stamp 19rc1.", tagged `REL_19_RC1`), `dffcca2e3c8` ("Stamp 19rc2.", tagged `REL_19_RC2`) and `5c839a2a08b` ("Stamp 19.0.", tagged `REL_19_0`, 2026-11-16) move both supported build systems from `19beta4` to `19.0`, so the stamp links in the two notes above now show `19.0` [configure.ac#AC_INIT](../../raw/postgres-19/configure.ac#L20) [meson.build#project](../../raw/postgres-19/meson.build#L9-L12).
  - **No routing or ownership change.** No top-level source family, subsystem makefile other than the test-module list, catalog makefile, or backend generated-header rule changed. `src/Makefile`, the backend/access/storage/bin/interfaces/contrib/test makefiles, `src/include/catalog/Makefile`, `pg_index.h`, and the regression/isolation makefiles are byte-identical across the range.
  - **Build-system changes outside the routing.** `e90a17e11f5` makes Meson's `headerscheck` targets depend on the generated-header stamps and the parser outputs, so the headers they compile are generated first, and `ab5a39e1672` routes the `tmp_install` test's dependency through one stamp target, to keep Windows `PATH` short. Neither changes which headers are generated.
  - **Test modules.** `c4117066ba9` adds the `hash` module to the injection-point-dependent group in `src/test/modules` [test/modules/Makefile#SUBDIRS](../../raw/postgres-19/src/test/modules/Makefile#L7-L85).
  - **Anchors moved.** `de903547c7` adds one `PlannerInfo` reset line inside `subquery_planner()`, which now ends one line later [planner.c#subquery_planner](../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L781-L856). Other fixes in cited files (`253252429c` in `rewriteHandler.c`, `execMain.c` and `parsenodes.h`; `b63c8123e6` in `postgres.c`; planner fixes in `pathnodes.h`; executor fixes in `execnodes.h` and `plannodes.h`; an allocation-overflow guard in `tableam.h`) change none of the cited text or this guide's claims; some of them moved the `QueryRewrite()`, `RawStmt`, `RelOptInfo`, `Path` and `PlanState` anchors.
  - **Classification.** 18 commits touch a file this guide cites. The three stamp commits change a filed claim (the version stamp); the other 15 do not. The remaining 338 commits are unrelated to it. Of the 77 citations, 73 are byte-identical at their old or shifted ranges; `subquery_planner()` was re-anchored, and the test-module list and the two stamp lines changed text in place.
- 2026-12-14 review fix: added [Utility Command Example: REPACK](#utility-command-example-repack), because the guide did not yet point at PostgreSQL 19's new `REPACK` utility command. It traces the dispatch in `utility.c`, the command code in `repack.c`, the decoding worker in `repack_worker.c` and its `bgworker.c` registration, the `pgrepack` output plugin and its build entry in `src/Makefile`, the progress view in `system_views.sql`, and the `test_decoding` tests. No routing or ownership claim changed.

## Evidence Map

| Claim area | Primary evidence |
|---|---|
| Source layout | `src/Makefile`, `src/backend/Makefile`, subsystem makefiles, `contrib/Makefile`. |
| Normal SQL path | `exec_simple_query()`, `pg_parse_query()`, `pg_analyze_and_rewrite_*()`, `pg_rewrite_query()`, `pg_plan_queries()`, `PortalRun()`, executor entry points. |
| Utility path | `ProcessUtility()` and `standard_ProcessUtility()`; the `REPACK` example adds `ExecRepack()`, `RepackWorkerMain()`, the `pgrepack` plugin and `pg_stat_progress_repack`. |
| Generated/catalog artifacts | backend generated-header target, catalog generated-header target, `pg_index.h`. |
| Key structs | `RawStmt`, `Query`, `PlannedStmt`, planner structs, executor structs, `RelationData`, AM routines, memory contexts. |
| Tests/docs | regression, isolation, test modules, and SGML file-list entries. |

## Open Questions

None for this navigation-scope page. Subsystem pages still need fresh caller/callee, struct, macro, generated-file, error-path, and test review for their exact behavior.

## Source References

- [src/Makefile#SUBDIRS](../../raw/postgres-19/src/Makefile#L15-L36)
- [backend/Makefile#SUBDIRS](../../raw/postgres-19/src/backend/Makefile#L19-L31)
- [postgres.c#exec_simple_query](../../raw/postgres-19/src/backend/tcop/postgres.c#L1029-L1225)
- [postgres.c#pg_plan_queries](../../raw/postgres-19/src/backend/tcop/postgres.c#L987-L1025)
- [pquery.c#PortalRun](../../raw/postgres-19/src/backend/tcop/pquery.c#L685-L854)
- [utility.c#ProcessUtility](../../raw/postgres-19/src/backend/tcop/utility.c#L501-L597)
- [planner.c#planner](../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L339-L381)
- [planner.c#subquery_planner](../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L781-L856)
- [execMain.c#ExecutorStart-Run](../../raw/postgres-19/src/backend/executor/execMain.c#L124-L345)
- [backend/Makefile#generated-headers](../../raw/postgres-19/src/backend/Makefile#L183-L188)
- [pg_index.h#CATALOG](../../raw/postgres-19/src/include/catalog/pg_index.h#L31-L78)
- [parsenodes.h#RawStmt](../../raw/postgres-19/src/include/nodes/parsenodes.h#L2086-L2094)
- [pathnodes.h#RelOptInfo](../../raw/postgres-19/src/include/nodes/pathnodes.h#L1012-L1098)
- [execnodes.h#PlanState](../../raw/postgres-19/src/include/nodes/execnodes.h#L1174-L1244)
- [tableam.h#TableAmRoutine](../../raw/postgres-19/src/include/access/tableam.h#L321-L420)
- [amapi.h#IndexAmRoutine](../../raw/postgres-19/src/include/access/amapi.h#L233-L320)
- [regress/GNUmakefile#targets](../../raw/postgres-19/src/test/regress/GNUmakefile#L36-L103)
- [isolation/Makefile#targets](../../raw/postgres-19/src/test/isolation/Makefile#L21-L64)
- [repack.c#ExecRepack](../../raw/postgres-19/src/backend/commands/repack.c#L259-L260)
- [repack_worker.c#RepackWorkerMain](../../raw/postgres-19/src/backend/commands/repack_worker.c#L58-L178)
- [pgrepack.c#_PG_output_plugin_init](../../raw/postgres-19/src/backend/replication/pgrepack/pgrepack.c#L38-L46)
- [system_views.sql#pg_stat_progress_repack](../../raw/postgres-19/src/backend/catalog/system_views.sql#L1349-L1378)

## Navigation

- [PostgreSQL 19 index](index.md)
- [Wiki index](../index.md)
- [Versions](../versions.md)
- [Wiki Glossary (unverified)](../glossary.md)
