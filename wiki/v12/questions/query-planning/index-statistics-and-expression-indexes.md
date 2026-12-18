---
type: question
version: 12
pinned_commit: 45b88269a353ad93744772791feb6d01bc7e1e42
verified: false
verified_by_agent: not yet
---

# Statistics PostgreSQL 12 Keeps for Indexes, Especially Expression Indexes (unverified)

## Contents

- [Question](#question)
- [Answer](#answer)
  - [Short answer](#short-answer)
  - [Mental model](#mental-model)
  - [Logic map](#logic-map)
  - [Family 1: size estimates in pg_class](#family-1-size-estimates-in-pg_class)
  - [Family 2: value statistics in pg_statistic, for expression columns only](#family-2-value-statistics-in-pg_statistic-for-expression-columns-only)
  - [How the planner uses expression-index statistics](#how-the-planner-uses-expression-index-statistics)
  - [Worked example: an expression with and without statistics](#worked-example-an-expression-with-and-without-statistics)
  - [Family 3: statistics inside the index metapage](#family-3-statistics-inside-the-index-metapage)
  - [Family 4: cumulative usage counters](#family-4-cumulative-usage-counters)
  - [Measured results](#measured-results)
  - [Branches and exceptional cases](#branches-and-exceptional-cases)
  - [Lifecycle events](#lifecycle-events)
  - [Inspecting and tuning the statistics](#inspecting-and-tuning-the-statistics)
  - [Final causal summary](#final-causal-summary)
- [Measurement Script](#measurement-script)
  - [Usage](#usage)
  - [Last run](#last-run)
  - [Non-default settings in the measurement](#non-default-settings-in-the-measurement)
  - [The script](#the-script)
- [Context Reviewed](#context-reviewed)
- [Evidence Map](#evidence-map)
- [Open Questions](#open-questions)
- [Source References](#source-references)
- [Navigation](#navigation)

## Question

In PostgreSQL 12, what statistics does PostgreSQL keep for indexes, especially if the index is on an expression?

## Answer

### Short answer

PostgreSQL 12 keeps four separate families of statistics for an index. Different code writes each family, and different code reads it.

| Family | Where it lives | What it holds | Written by | Expression index? |
|---|---|---|---|---|
| 1. Size estimates | the index's own [`pg_class`](../../../glossary.md#pg_class) row | [`relpages`, `reltuples`](../../../glossary.md#reltuples-and-relpages) | `CREATE INDEX`, `REINDEX`, `VACUUM`, `ANALYZE` | Same as any index |
| 2. Value statistics | [`pg_statistic`](../../../glossary.md#pg_statistic), shown by `pg_stats` | null fraction, width, distinct count, [most-common values, histogram](../../../glossary.md#most-common-values-and-histogram), [correlation](../../../glossary.md#correlation) | `ANALYZE` of the table | **Only for expression columns.** A plain column gets no index row. |
| 3. Access-method bookkeeping | the index's [metapage](../../../glossary.md#metapage) | B-tree: tree level, heap count at last cleanup. GIN: page and entry counts. | the access method itself | Same as any index |
| 4. Usage counters | the [statistics collector](../../common-concepts/statistics-collector.md), shown by `pg_stat_all_indexes` and `pg_statio_all_indexes` | scans, entries returned, rows fetched, blocks read and hit | every backend that uses the index | Same as any index |

The expression case differs from the plain case only in family 2.

- **Plain column.** For an index on `customers (email)`, `ANALYZE` stores no index row in `pg_statistic`. The planner already has the table's statistics for `customers.email` ([catalogs.sgml#catalog-pg-statistic](../../../../raw/postgres-12/doc/src/sgml/catalogs.sgml#L6346-L6354)).
- **Expression column.** For an index on `customers (lower(email))`, the table has no column holding `lower(email)`. So `ANALYZE` computes the expression over its sample rows and stores the result as a `pg_statistic` row. That row is keyed by the **index's OID** and the index column number ([analyze.c:413-467](../../../../raw/postgres-12/src/backend/commands/analyze.c#L413-L467), [analyze.c:1452-1454](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1452-L1454)).
- **Why it matters.** The planner finds that row when a query's `WHERE` clause contains the same expression. Without the row, it falls back to built-in defaults, or, when a matching unique index exists, to the assumption that every value is distinct, so an equality with a constant matches one row ([selfuncs.c:4524-4697](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4524-L4697), [selfuncs.c#var_eq_const](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L317-L327), [selfuncs.c#get_variable_numdistinct](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4997-L5117)). An expression index can therefore improve row estimates even when the plan never scans the index. Core PostgreSQL 12 has no other source of statistics for an expression written in a query, because `CREATE STATISTICS` accepts only plain column references ([statscmds.c:190-207](../../../../raw/postgres-12/src/backend/commands/statscmds.c#L190-L207)). Only an extension that installs a statistics hook can add one; see [Branches and exceptional cases](#branches-and-exceptional-cases).

The explanation comes from the pinned source. An isolated 12.2 server built from the pin then confirmed the main claims; see [Measured results](#measured-results) and the [Measurement Script](#measurement-script). A measurement shows what the built server did; the source citations explain why.

### Mental model

An [expression index](../../../glossary.md#expression-index) stores the result of an expression, such as `lower(email)`, instead of a column value. In `pg_index`, each expression column has `0` in `indkey`, and its expression tree is in `indexprs`. Code that walks index columns therefore treats "key number 0" as "this column is an expression" ([pg_index.h#FormData_pg_index](../../../../raw/postgres-12/src/include/catalog/pg_index.h#L47-L57)).

The values that matter:

| Value | Meaning | Source | Live or stored | Later use |
|---|---|---|---|---|
| index `pg_class.relpages` | index page count at the last update | `vac_update_relstats()` or `index_update_stats()` | stored | sizing a **partial** index only ([plancat.c:388-404](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L388-L404)) |
| index `pg_class.reltuples` | estimated index entries, in a unit that depends on the last writer | same | stored | sizing a partial index only |
| current index block count | real file length in blocks | `RelationGetNumberOfBlocks()` at plan time | live | `IndexOptInfo.pages` for every index ([plancat.c:396-404](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L396-L404)) |
| `pg_statistic` row with `starelid` = index OID | distribution of one expression column's values | `ANALYZE` of the table | stored; stale once the data changes after `ANALYZE` | selectivity of a matching expression; B-tree and BRIN correlation |
| `pg_attribute.attstattarget` of the index column | how detailed that row should be | `ALTER INDEX ... SET STATISTICS`, else `-1` | stored | sample size and MCV/histogram length at the next `ANALYZE` |
| B-tree `btm_fastlevel` | height of the tree | the B-tree metapage, cached in the relcache | stored; the planner reads the relcache copy, which the source deliberately does not refresh because "slightly-stale data is fine" ([nbtpage.c:575-583](../../../../raw/postgres-12/src/backend/access/nbtree/nbtpage.c#L575-L583)) | descent cost in `btcostestimate()` |
| collector counters `numscans`, `tuples_returned`, `tuples_fetched`, `blocks_fetched`, `blocks_hit` | how the index was used | backends, through the collector | cumulative; never read by the core planner | monitoring only |

Two pairs of similar-sounding values come from different places:

- **Index `reltuples` against `IndexOptInfo.tuples`.** For an ordinary, non-partial index, the planner ignores the index's stored `reltuples`. It sets the index tuple count to the table's estimate and the page count to the current file length ([plancat.c:388-404](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L388-L404)). Only a [partial index](../../../glossary.md#partial-index) goes through `estimate_rel_size()`, which reads `relpages` and `reltuples` ([plancat.c#estimate_rel_size](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L956-L1033)).
- **`pg_statistic` against the collector's counters.** Both are called "statistics", but `pg_statistic` describes the **data**, while the collector describes the **workload**. The core planner reads only the first ([selfuncs.c#examine_variable](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4436-L4697), [pgstatfuncs.c#pg_stat_get_numscans](../../../../raw/postgres-12/src/backend/utils/adt/pgstatfuncs.c#L40-L52)). The [Query Planner Statistics Sources](query-planner-statistics-sources.md) page traces that separation in detail.

### Logic map

```text
                       WRITERS                                    READERS
CREATE INDEX / REINDEX
  index_build -> index_update_stats ---------> pg_class(index): relpages, reltuples
VACUUM                                          |  read only for a PARTIAL index:
  lazy_cleanup_index -> vac_update_relstats --->|  get_relation_info -> estimate_rel_size
  (only if the AM says the count is exact)      |  (non-partial: current blocks + table tuples)
ANALYZE table (not inside VACUUM, not inh pass) |
  vac_update_relstats(index, blocks,  --------->+
    ceil(tupleFract * totalrows))
                                                
ANALYZE table, no column list, not inh pass
  for each index with an expression column:
    examine_attribute(index, col, expr)
    sample heap rows -> keep rows passing the index predicate
    FormIndexDatum -> expression values
    compute_stats -> update_attstats(index OID) --> pg_statistic(starelid = index OID,
                                                      staattnum = index column, stainherit = false)
                                                     |
       query has an expression on one table -------->+ examine_variable: equal() to an index expression?
                                                     |   yes, non-partial, row exists -> use it
                                                     |   yes, partial               -> uniqueness only
                                                     |   no                         -> defaults
                                                     + btcostestimate: first column is an expression?
                                                     |   -> read its correlation (no partial check)
                                                     + brincostestimate: clause on an expression column?
                                                         -> read its correlation (no partial check)

B-tree / GIN code ---------------------------> metapage: btm_fastlevel, btm_last_cleanup_num_heap_tuples,
                                                GIN nTotalPages / nEntryPages / nDataPages / nEntries
                                                  -> btcostestimate descent cost, gincostestimate,
                                                     B-tree cleanup decision

index scans (amgettuple / amgetbitmap) ------> collector: numscans, tuples_returned, tuples_fetched,
buffer manager                                 blocks_fetched, blocks_hit
                                                  -> pg_stat_all_indexes, pg_statio_all_indexes (monitoring)
```

Keyed citations for the map:

- Writers of `pg_class`: [index.c:2977-2986](../../../../raw/postgres-12/src/backend/catalog/index.c#L2977-L2986), [vacuumlazy.c#lazy_cleanup_index](../../../../raw/postgres-12/src/backend/access/heap/vacuumlazy.c#L1775-L1815), [analyze.c:607-628](../../../../raw/postgres-12/src/backend/commands/analyze.c#L607-L628).
- Reader of `pg_class`: [plancat.c:388-404](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L388-L404).
- `ANALYZE` expression statistics: [analyze.c:413-467](../../../../raw/postgres-12/src/backend/commands/analyze.c#L413-L467), [analyze.c#compute_index_stats](../../../../raw/postgres-12/src/backend/commands/analyze.c#L696-L867), [analyze.c:566-574](../../../../raw/postgres-12/src/backend/commands/analyze.c#L566-L574).
- Planner readers: [selfuncs.c:4524-4697](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4524-L4697), [selfuncs.c:6118-6213](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L6118-L6213), [selfuncs.c:7088-7131](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L7088-L7131).
- Metapage: [nbtree.h#BTMetaPageData](../../../../raw/postgres-12/src/include/access/nbtree.h#L97-L110), [ginblock.h:76-82](../../../../raw/postgres-12/src/include/access/ginblock.h#L76-L82).
- Counters: [indexam.c:541](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L541), [indexam.c:575-576](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L575-L576), [indexam.c:667](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L667), [bufmgr.c:664-668](../../../../raw/postgres-12/src/backend/storage/buffer/bufmgr.c#L664-L668), [system_views.sql:658-698](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L658-L698).

### Family 1: size estimates in pg_class

Every index has its own `pg_class` row with `relpages` and `reltuples`. The catalog header calls both values "not always up-to-date" ([pg_class.h:59-63](../../../../raw/postgres-12/src/include/catalog/pg_class.h#L59-L63)). Three operations write them:

1. **`CREATE INDEX` and `REINDEX`.** `index_build()` calls `index_update_stats()` with the count the access method's build returned. That function stores the current block count as `relpages` and sets `relallvisible` to 0 for an index ([index.c:2977-2986](../../../../raw/postgres-12/src/backend/catalog/index.c#L2977-L2986), [index.c#index_update_stats](../../../../raw/postgres-12/src/backend/catalog/index.c#L2677-L2785)).
2. **`VACUUM`.** After the index pass, `lazy_cleanup_index()` writes the access method's `num_pages` and `num_index_tuples`, but only when the access method reports that the count is exact (`estimated_count` is false) ([vacuumlazy.c#lazy_cleanup_index](../../../../raw/postgres-12/src/backend/access/heap/vacuumlazy.c#L1775-L1815)). A B-tree can skip its cleanup scan altogether and return nothing; then nothing is written ([nbtree.c#btvacuumcleanup](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L897-L942)).
3. **`ANALYZE` of the table.** When it does not run inside `VACUUM` and is not the inheritance-tree pass, `ANALYZE` writes the current block count and `ceil(tupleFract * totalrows)`. Here `tupleFract` is 1.0 for a non-partial index. For a partial index it is the fraction of sampled rows that pass the index predicate ([analyze.c:607-628](../../../../raw/postgres-12/src/backend/commands/analyze.c#L607-L628), [analyze.c:817-822](../../../../raw/postgres-12/src/backend/commands/analyze.c#L817-L822)). Inside `VACUUM ANALYZE` it skips this write, because the vacuum pass already stored a count ([analyze.c:607-611](../../../../raw/postgres-12/src/backend/commands/analyze.c#L607-L611)).

The unit of `reltuples` therefore depends on which operation wrote it last. The [Physical Index Statistics](../indexing/physical-index-statistics-tuple-counts-and-bytes.md) page lists the unit for each access method.

The planner uses these stored values for **partial indexes only**. For a non-partial index, `get_relation_info()` sets `pages` to the current block count and `tuples` to the table's row estimate. For a partial index, it calls `estimate_rel_size()`, which scales the stored density `reltuples / relpages` to the current block count. It then caps the result at the table's estimate ([plancat.c:388-404](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L388-L404), [plancat.c#estimate_rel_size](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L956-L1033)). An expression index follows exactly the same rules: whether the index is partial matters here, not whether it has expressions.

### Family 2: value statistics in pg_statistic, for expression columns only

#### Which index columns get a row

`do_analyze_rel()` builds statistics slots for an index only when two conditions both hold: the index has expressions (`ii_Expressions != NIL`), and the `ANALYZE` command named no column list (`va_cols == NIL`). Even then, it prepares a slot only for columns whose key number is 0, which are the expression columns ([analyze.c:429-467](../../../../raw/postgres-12/src/backend/commands/analyze.c#L429-L467)). The source comment says that plain columns are skipped deliberately. The catalog documentation gives the reason: such a row "would be redundant with the entry for the underlying table column" ([analyze.c:904-910](../../../../raw/postgres-12/src/backend/commands/analyze.c#L904-L910), [catalogs.sgml#catalog-pg-statistic](../../../../raw/postgres-12/doc/src/sgml/catalogs.sgml#L6346-L6354)).

| Index definition (example names) | Index column | Gets its own `pg_statistic` row? | What the planner uses instead |
|---|---|---|---|
| `customers_email_idx ON customers (email)` | 1 `email` | No | `customers.email` table statistics |
| `customers_email_lower_idx ON customers (lower(email))` | 1 `lower` | Yes, `starelid` = index OID, `staattnum` = 1 | — |
| `orders_region_total_idx ON orders (region_id, (net_amount + tax_amount))` | 1 `region_id` | No | `orders.region_id` table statistics |
| same | 2 `expr` | Yes, `staattnum` = 2 | — |
| `... INCLUDE (...)` column that is a plain column | included column | No: an included column is never an expression, because `CREATE INDEX` rejects one with "expressions are not supported in included columns" ([indexcmds.c:1616-1619](../../../../raw/postgres-12/src/backend/commands/indexcmds.c#L1616-L1619)) | table statistics |

The index column names come from the parser: a function call is named after the function (`lower`), and an expression it cannot name becomes `expr`, with a digit added when names collide ([parse_utilcmd.c:2645-2650](../../../../raw/postgres-12/src/backend/parser/parse_utilcmd.c#L2645-L2650), [parse_target.c#FigureIndexColname](../../../../raw/postgres-12/src/backend/parser/parse_target.c#L1664-L1678), [indexcmds.c#ChooseIndexColumnNames](../../../../raw/postgres-12/src/backend/commands/indexcmds.c#L2279-L2324)). Those names appear as `pg_stats.attname`.

#### How ANALYZE computes the row

These steps run inside one `ANALYZE` of the table:

1. **Prepare the column.** `examine_attribute(index, column, expression)` skips the column when its `attstattarget` is 0. Otherwise it takes the data type and typmod from the **expression**, not from the index column, because the index column may hold an operator-class storage type. The collation comes from the index column if one was specified, else from the expression ([analyze.c:891-893](../../../../raw/postgres-12/src/backend/commands/analyze.c#L891-L893), [analyze.c:904-926](../../../../raw/postgres-12/src/backend/commands/analyze.c#L904-L926)). The type's `typanalyze` function, or `std_typanalyze()`, then picks the algorithm and the minimum sample size ([analyze.c:955-964](../../../../raw/postgres-12/src/backend/commands/analyze.c#L955-L964)).
2. **Size the sample.** The sample size is the largest `minrows` over all table columns and all index expression columns, with a floor of 100 rows. A large target on one index expression therefore enlarges the sample for the whole table ([analyze.c:470-491](../../../../raw/postgres-12/src/backend/commands/analyze.c#L470-L491)). `std_typanalyze()` sets `minrows = 300 * attstattarget`, and replaces a target of `-1` with `default_statistics_target` ([analyze.c:1656-1659](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1656-L1659), [analyze.c:1700](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1700)).
3. **Sample the heap once.** The same sampled heap rows serve the table columns and every index. The rows are returned in physical order ([analyze.c:494-505](../../../../raw/postgres-12/src/backend/commands/analyze.c#L494-L505), [analyze.c:985-986](../../../../raw/postgres-12/src/backend/commands/analyze.c#L985-L986)).
4. **Filter and evaluate.** `compute_index_stats()` loads each sampled row into a slot. For a partial index, it drops rows that fail the predicate. For each remaining row, it calls `FormIndexDatum()` to compute the expression values, which is the same routine that builds real index entries ([analyze.c:771-806](../../../../raw/postgres-12/src/backend/commands/analyze.c#L771-L806)).
5. **Compute.** `tupleFract` = rows kept / rows sampled, and the estimated index row count is `ceil(tupleFract * totalrows)`. If at least one row was kept, the standard algorithm runs over the expression values ([analyze.c:817-855](../../../../raw/postgres-12/src/backend/commands/analyze.c#L817-L855), [analyze.c#ind_fetch_func](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1572-L1580)).
6. **Store.** `update_attstats()` writes one row per computed column, with `starelid` = the index OID, `staattnum` = the index column number and `stainherit` = false ([analyze.c:566-574](../../../../raw/postgres-12/src/backend/commands/analyze.c#L566-L574), [analyze.c:1452-1454](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1452-L1454)).

The row has the same shape as a table-column row: `stanullfrac`, `stawidth`, `stadistinct`, and up to five kind-coded slots ([pg_statistic.h#FormData_pg_statistic](../../../../raw/postgres-12/src/include/catalog/pg_statistic.h#L29-L126)). For a sortable type, the slots hold the MCV list, the histogram and the correlation ([pg_statistic.h:178](../../../../raw/postgres-12/src/include/catalog/pg_statistic.h#L178), [pg_statistic.h:198](../../../../raw/postgres-12/src/include/catalog/pg_statistic.h#L198), [pg_statistic.h:210](../../../../raw/postgres-12/src/include/catalog/pg_statistic.h#L210)).

The correlation compares the order of the expression values with the physical order of the heap rows, because the sample is in physical order. A correlation near +1 or −1 therefore means that an index scan in expression order reads heap pages close to sequentially ([analyze.c:2613-2647](../../../../raw/postgres-12/src/backend/commands/analyze.c#L2613-L2647), [analyze.c:985-986](../../../../raw/postgres-12/src/backend/commands/analyze.c#L985-L986)).

`stawidth` is the average width of the **expression result**, not the size of an index entry. The [Physical Index Statistics](../indexing/physical-index-statistics-tuple-counts-and-bytes.md) page explains why it cannot be used for byte accounting.

#### Per-column settings on the index

Two per-column settings change the row. Both are stored on the index's own `pg_attribute` row:

| Setting | Default | Cause of non-default behavior | Mechanism |
|---|---|---|---|
| Statistics target, `ALTER INDEX ... ALTER COLUMN n SET STATISTICS t` | `-1`, which means `default_statistics_target`, whose boot value is 100 ([index.c:310](../../../../raw/postgres-12/src/backend/catalog/index.c#L310), [guc.c:1986-1994](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1986-L1994)) | The DDL stores `t` in `attstattarget`, from 0 to 10000. It works only on an expression column. A plain column fails with "cannot alter statistics on non-expression column", and an `INCLUDE` column fails too ([tablecmds.c#ATExecSetStatistics](../../../../raw/postgres-12/src/backend/commands/tablecmds.c#L6787-L6868), [alter_table.out:99-121](../../../../raw/postgres-12/src/test/regress/expected/alter_table.out#L99-L121)) | `examine_attribute()` skips the column at 0. `std_typanalyze()` uses `t` for `minrows` and for the MCV and histogram sizes ([analyze.c:891-893](../../../../raw/postgres-12/src/backend/commands/analyze.c#L891-L893), [analyze.c:1656-1700](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1656-L1700)) |
| `n_distinct` attribute option, `ALTER INDEX ... ALTER COLUMN name SET (n_distinct = d)` | unset, so the computed estimate is kept | The grammar accepts this form for `ALTER INDEX`, and the permission check allows indexes ([gram.y:1887](../../../../raw/postgres-12/src/backend/parser/gram.y#L1887), [gram.y:2152](../../../../raw/postgres-12/src/backend/parser/gram.y#L2152), [tablecmds.c:3970-3972](../../../../raw/postgres-12/src/backend/commands/tablecmds.c#L3970-L3972)) | `compute_index_stats()` replaces `stadistinct` with `d`. For an index it always uses `n_distinct`, never `n_distinct_inherited` ([analyze.c:830-851](../../../../raw/postgres-12/src/backend/commands/analyze.c#L830-L851)) |

`ref/alter_index.sgml` documents `SET STATISTICS` for expression columns but does not list `ALTER COLUMN ... SET (n_distinct)`; see [Open Questions](#open-questions) ([ref/alter_index.sgml:138-155](../../../../raw/postgres-12/doc/src/sgml/ref/alter_index.sgml#L138-L155)).

#### Viewing the row: pg_stats and its privilege filter

`pg_stats` joins `pg_statistic` to `pg_class` on `starelid`. An expression-index row therefore shows the **index name** in the `tablename` column and the index column name in `attname`. The view returns a row only when `has_column_privilege(c.oid, a.attnum, 'select')` is true ([system_views.sql#pg_stats](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L189-L251)).

For an index, that check is narrower than for a table:

- `column_privilege_check()` first checks privileges on the relation, which here is the index ([acl.c#column_privilege_check](../../../../raw/postgres-12/src/backend/utils/adt/acl.c#L2465-L2515)).
- An index always has a null ACL, because `GRANT` on an index fails with "is an index" ([aclchk.c:1827-1833](../../../../raw/postgres-12/src/backend/catalog/aclchk.c#L1827-L1833)).
- A null ACL becomes the default table ACL, which grants privileges to the owner only ([aclchk.c:3884-3905](../../../../raw/postgres-12/src/backend/catalog/aclchk.c#L3884-L3905)). The index's owner is the table's owner ([index.c:954](../../../../raw/postgres-12/src/backend/catalog/index.c#L954)).

As a result, superusers and roles with the table owner's privileges see expression-index rows in `pg_stats`. A role that was only granted `SELECT` on the table does not. The planner applies a different check; see the next section.

### How the planner uses expression-index statistics

`examine_variable()` is the function that selectivity estimators call to find statistics for an operand ([selfuncs.c#examine_variable](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4400-L4436)). The following decision tree shows the expression branch.

```text
operand of a clause
 ├─ plain Var? ── yes ─> examine_simple_variable: table column statistics       [selfuncs.c:4456-4473]
 └─ no: which tables does it reference?
     ├─ none / several ─> no expression-index search                            [selfuncs.c:4483-4515]
     └─ exactly one table: for each index with expressions, for each expression column:
         equal(operand, index expression)?  (RelabelType stripped on both sides)  [selfuncs.c:4545-4563]
          ├─ no ─> next column / next index; none matched ─> no stats ─> defaults
          └─ yes:
              ├─ unique index, one key column, column 1, (non-partial or predOK)
              │      ─> isunique = true                                          [selfuncs.c:4565-4573]
              ├─ get_index_stats_hook set and it takes over ─> hook's tuple      [selfuncs.c:4584-4596]
              ├─ partial index ─> no stats from it (uniqueness only)             [selfuncs.c:4575-4583]
              └─ non-partial ─> STATRELATTINH(index OID, column, false)          [selfuncs.c:4597-4603]
                    row found ─> acl_ok = SELECT on the whole table, checked     [selfuncs.c:4605-4633]
                                 for checkAsUser (view owner) or the current
                                 user, and no security quals (RLS / barrier)
                                 failed on an inheritance child or partition?
                                   ─> repeat the check on the parent the     [selfuncs.c:4635-4678]
                                      query names
                    no row    ─> acl_ok = true (nothing to protect)              [selfuncs.c:4681-4685]
```

Keyed citations: [selfuncs.c:4456-4473](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4456-L4473), [selfuncs.c:4483-4515](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4483-L4515), [selfuncs.c:4545-4563](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4545-L4563), [selfuncs.c:4565-4573](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4565-L4573), [selfuncs.c:4575-4603](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4575-L4603), [selfuncs.c:4605-4685](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4605-L4685).

The steps, in causal order:

1. **The match is structural.** The planner compares expression trees with `equal()`. Both sides are normalized first: the relcache runs index expressions through `eval_const_expressions()` ([relcache.c#RelationGetIndexExpressions](../../../../raw/postgres-12/src/backend/utils/cache/relcache.c#L4610-L4656)), and `get_relation_info()` renumbers their table references to the query's range-table index ([plancat.c:366-375](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L366-L375)). A query must therefore write the same expression as the index definition, for example `lower(email)` and not `lower(email || '')`, or no match happens.
2. **The first matching column with a row wins.** The loop stops as soon as it has a statistics tuple ([selfuncs.c:4687-4694](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4687-L4694)).
3. **A partial index supplies no distribution.** The source comment gives the reason: a partial index's statistics "probably don't reflect whole-relation statistics". The only information taken from a matching partial index is uniqueness ([selfuncs.c:4575-4583](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4575-L4583)).
4. **The privilege check differs from `pg_stats`.** The planner asks whether a role has `SELECT` on the **table** and whether the table has no security quals. It does not ask about the index. The role is the range-table entry's `checkAsUser` when it is set, which is the view owner when the table is reached through a view, and otherwise the current user ([selfuncs.c:4605-4633](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4605-L4633)). If the check fails on an inheritance child or a partition, the planner repeats it on the parent table that the query names, so `SELECT` on that parent is enough ([selfuncs.c:4635-4678](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4635-L4678)). When `acl_ok` is false, `statistic_proc_security_check()` lets only a [leakproof](../../../glossary.md#leakproof-function) operator function read the slot values ([selfuncs.c#statistic_proc_security_check](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4968-L4983)). The regression test `privileges.sql` covers this: a user without table-wide `SELECT` does not get the expression index's statistics ([privileges.sql:192-202](../../../../raw/postgres-12/src/test/regress/sql/privileges.sql#L192-L202)).

The planner also reads expression-index statistics in three more places:

- **Correlation for B-tree costing.** If the B-tree index's first column is an expression, `btcostestimate()` reads row `(index OID, 1, false)` and takes its correlation slot. The correlation is multiplied by 0.75 when the index has more than one key column. This lookup has no partial-index test and no privilege test ([selfuncs.c:6118-6213](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L6118-L6213)). So it uses a partial index's correlation, which was computed over the rows that pass the predicate.
- **Correlation for BRIN costing.** For each index clause on a BRIN expression column, `brincostestimate()` reads that column's row from the index and keeps the largest absolute correlation. It has no partial-index test either ([selfuncs.c:7088-7131](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L7088-L7131)).
- **Histogram end points.** When an inequality estimate touches the first or last histogram bucket, `get_actual_variable_range()` probes a B-tree for the real current minimum or maximum. It uses only non-partial B-trees whose first column matches the operand, and `match_index_to_operand()` also accepts an expression column ([selfuncs.c:888-935](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L888-L935), [selfuncs.c#get_actual_variable_range](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L5263-L5310), [indxpath.c#match_index_to_operand](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L3825-L3883)). That probe is a real index scan, so it also increments the index's `idx_scan` counter; see [Family 4](#family-4-cumulative-usage-counters).

### Worked example: an expression with and without statistics

This calculation applies the source formulas. Rows A3, E1 and E3 of [Measured results](#measured-results) then reproduced cases A and B on a 12.2 server. Assume `customers` has an estimated 1,000,000 rows, and a query has `WHERE lower(email) = 'ana@example.com'`.

**Inputs.** The table estimate `rel->tuples` = 1,000,000. The constant default `DEFAULT_NUM_DISTINCT` = 200 ([selfuncs.h:45](../../../../raw/postgres-12/src/include/utils/selfuncs.h#L45)).

**Case A: no expression index, or a non-unique expression index that was never analyzed.** `examine_variable()` finds no statistics tuple. `var_eq_const()` then uses `selectivity = 1 / get_variable_numdistinct()` ([selfuncs.c:417-425](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L417-L425)). The operand is not a plain column and is not a boolean, so `stadistinct` is 0, meaning unknown. The table has at least 200 rows, so the function returns 200 ([selfuncs.c#get_variable_numdistinct](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L5038-L5117)).

```text
selectivity    = 1 / 200            = 0.005
estimated rows = 0.005 * 1,000,000  = 5,000
```

**Case B: a unique expression index.** A unique index on `lower(email)` with one key column sets `isunique`, even with no `pg_statistic` row ([selfuncs.c:4565-4573](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4565-L4573)). For an equality with a constant, `var_eq_const()` tests `isunique` first. When it is set and the table estimate is at least 1, the function returns `1 / rel->tuples` at once: it assumes exactly one matching row and never consults `get_variable_numdistinct()` or any statistics row ([selfuncs.c:317-327](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L317-L327)).

```text
selectivity     = 1 / rel->tuples = 1 / 1,000,000
estimated rows  = 1
```

Other estimators that do go through `get_variable_numdistinct()` reach the same conclusion by a different route: that function replaces `stadistinct` with `-1 * (1 - stanullfrac)`, meaning "every non-null row distinct" ([selfuncs.c:5070-5078](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L5070-L5078)).

**Case C: a non-unique, analyzed expression index.** Now the estimate comes from the index's own MCV list, null fraction and `n_distinct`. The estimator code is the same that serves a table column; the only difference is where the tuple came from ([selfuncs.c:302-415](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L302-L415)).

**What this shows.** Without the index row, every equality on the expression gets the same 0.5 % guess, whatever the data. The expression index replaces that guess with measured distribution data, and that also helps plans that never scan the index.

### Family 3: statistics inside the index metapage

Some access methods keep their own figures in the index's [metapage](../../../glossary.md#metapage). These are part of the index data, not catalog rows, and they behave the same for expression and plain indexes.

| Access method | Field | Meaning | Who reads it |
|---|---|---|---|
| [B-tree](../../../glossary.md#b-tree) | `btm_fastlevel` | level of the fast root, which is the effective tree height | `_bt_getrootheight()` caches it in the relcache and returns it to `get_relation_info()` as `tree_height`. `btcostestimate()` charges `(tree_height + 1) * 50 * cpu_operator_cost` per descent ([nbtpage.c#_bt_getrootheight](../../../../raw/postgres-12/src/backend/access/nbtree/nbtpage.c#L575-L626), [plancat.c:409-418](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L409-L418), [selfuncs.c:6114](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L6114)) |
| B-tree | `btm_last_cleanup_num_heap_tuples` | heap tuple count at the last cleanup scan | `_bt_vacuum_needs_cleanup()`. It decides whether a `VACUUM` that deleted nothing still scans the index; see the next paragraph ([nbtree.h#BTMetaPageData](../../../../raw/postgres-12/src/include/access/nbtree.h#L97-L110), [nbtree.c#_bt_vacuum_needs_cleanup](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L788-L845)) |
| [GIN](../../../glossary.md#gin) | `nTotalPages`, `nEntryPages`, `nDataPages`, `nEntries` | page and key counts "accurate as of last VACUUM" | written at build and by `ginvacuumcleanup()`; read by `gincostestimate()`. It scales them to the current size only when they look sane: the index has pages, the stored `nTotalPages` is no larger than the current size and more than a quarter of it (at most 4× growth), and the entry counts are non-zero. Otherwise it ignores them and invents counts from the current page count ([selfuncs.c:6716-6750](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L6716-L6750), [selfuncs.c:6751-6770](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L6751-L6770), [ginblock.h:76-82](../../../../raw/postgres-12/src/include/access/ginblock.h#L76-L82), [gininsert.c:406](../../../../raw/postgres-12/src/backend/access/gin/gininsert.c#L406), [ginvacuum.c:779-781](../../../../raw/postgres-12/src/backend/access/gin/ginvacuum.c#L779-L781), [selfuncs.c:6699-6740](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L6699-L6740)) |

The cleanup decision matters for family 1. It applies when `VACUUM` removed no index entries from the B-tree, so `btbulkdelete()` was not called. `_bt_vacuum_needs_cleanup()` then asks for a cleanup scan in any of these cases ([nbtree.c:788-845](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L788-L845)):

| Condition | Source |
|---|---|
| The metapage predates `BTREE_NOVAC_VERSION`, so it has no cleanup fields yet | [nbtree.c:799-806](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L799-L806) |
| The oldest deleted page's `btm_oldest_btpo_xact` precedes `RecentGlobalXmin`, so at least one deleted page can be recycled | [nbtree.c:807-816](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L807-L816) |
| The cleanup scale factor is 0 or less, or no earlier heap count was recorded | [nbtree.c:837-838](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L837-L838) |
| The heap tuple count has grown by at least that fraction since the last cleanup | [nbtree.c:839-841](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L839-L841) |

The scale factor is `vacuum_cleanup_index_scale_factor`, whose boot value is 0.1; an index can override it with a storage parameter of the same name ([guc.c:3424-3431](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3424-L3431), [nbtree.c:830-835](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L830-L835)). When none of the conditions holds, no scan runs, `btvacuumcleanup()` returns NULL, and `VACUUM` leaves the index's `relpages` and `reltuples` unchanged ([nbtree.c:913-919](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L913-L919), [vacuumlazy.c:1798-1801](../../../../raw/postgres-12/src/backend/access/heap/vacuumlazy.c#L1798-L1801)).

### Family 4: cumulative usage counters

Each index has its own entry in the [statistics collector](../../common-concepts/statistics-collector.md), the same kind of entry a table has. `pgstat_initstats()` accepts `RELKIND_INDEX` ([pgstat.c#pgstat_initstats](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1751-L1771)). These are [cumulative statistics](../../../glossary.md#cumulative-statistics): counts of what happened, not descriptions of the data.

| View column | Collector field | Incremented by |
|---|---|---|
| `pg_stat_all_indexes.idx_scan` | `numscans` | the access method when a scan starts: B-tree, hash, GiST, GIN and BRIN ([nbtsearch.c:768](../../../../raw/postgres-12/src/backend/access/nbtree/nbtsearch.c#L768), [hashsearch.c:304](../../../../raw/postgres-12/src/backend/access/hash/hashsearch.c#L304), [gistget.c:629](../../../../raw/postgres-12/src/backend/access/gist/gistget.c#L629), [gistget.c:754](../../../../raw/postgres-12/src/backend/access/gist/gistget.c#L754), [ginscan.c:409](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L409), [brin.c:388](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L388)) |
| `idx_tup_read` | `tuples_returned` | `index_getnext_tid()`, once per returned TID, and `index_getbitmap()`, by the bitmap's TID count ([indexam.c:541](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L541), [indexam.c:667](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L667)) |
| `idx_tup_fetch` | `tuples_fetched` | `index_fetch_heap()`, when the heap tuple it fetches is visible ([indexam.c:569-576](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L569-L576)) |
| `pg_statio_all_indexes.idx_blks_hit` and `idx_blks_read` | `blocks_hit`, and `blocks_fetched` − `blocks_hit` | `ReadBufferExtended()`, around its call to `ReadBuffer_common()`, for every block request on the index ([bufmgr.c:664-668](../../../../raw/postgres-12/src/backend/storage/buffer/bufmgr.c#L664-L668)) |

Keyed citations: [macros](../../../../raw/postgres-12/src/include/pgstat.h#L1369-L1393), [view definitions](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L658-L698), [reader functions](../../../../raw/postgres-12/src/backend/utils/adt/pgstatfuncs.c#L40-L230), [monitoring.sgml#pg-stat-all-indexes-view](../../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L2884-L2939).

Details that change how to read the counters:

- **Bitmap scans** add to the index's `idx_tup_read`, but never to its `idx_tup_fetch`. The heap fetch is counted on the **table** instead, in `heapam_scan_bitmap_next_tuple()` ([heapam_handler.c:2317](../../../../raw/postgres-12/src/backend/access/heap/heapam_handler.c#L2317), [monitoring.sgml:2914-2925](../../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L2914-L2925)).
- **SP-GiST and the contrib `bloom` method never increment `idx_scan`.** The pinned tree has no `pgstat_count_index_scan()` call under `src/backend/access/spgist/` or `contrib/bloom/`, while the generic `indexam.c` code still increments `idx_tup_read` for them. The documentation describes `idx_scan` without this exception; see [Open Questions](#open-questions).
- **The planner's end-point probe counts as a scan.** `get_actual_variable_endpoint()` opens a real index scan, so planning alone can raise `idx_scan` ([selfuncs.c:5492-5500](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L5492-L5500), [monitoring.sgml:2926-2928](../../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L2926-L2928)).
- **Table-level totals are sums.** `pg_stat_all_tables.idx_scan` is the sum of the table's per-index `numscans` ([system_views.sql:559-561](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L559-L561)).
- **Partitioned indexes have no row.** The index views keep only indexes of tables with relkind `r`, `t` or `m`. A partitioned table's parent index is therefore not listed, while each partition's index is ([system_views.sql:670](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L670)).
- **Counting can be switched off.** With `track_counts` off, `pgstat_initstats()` attaches no counters, so nothing is counted. Its boot value is `on` ([guc.c:1393-1400](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1393-L1400), [pgstat.c:1767-1771](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1767-L1771)).

Being an expression index changes nothing here. The counters are keyed by the index OID and are incremented by access-method and buffer-manager code that never looks at `indexprs`.

### Measured results

The [Measurement Script](#measurement-script) built 12.2 from the pin and ran these checks on 2026-12-18; the current script text was re-run the same day after a review. The fixtures are generated by the script:

- `customers` has 1,000,000 rows and 50,000 distinct mixed-case `email` values, so `lower(email)` has 50,000 values of 20 rows each.
- `loyalty_accounts` has 1,000,000 distinct `member_email` values.
- `app_owner` owns the tables and their indexes. `clerk` has only `SELECT` on `customers`.

Autovacuum was off, so no automatic `ANALYZE` ran between readings; see [Non-default settings](#non-default-settings-in-the-measurement). The labels match the script's output.

**Family 2 and the planner (stage `s1`)**

| Reading | Value | Claim it checks |
|---|---|---|
| A2, D4. `pg_statistic` rows keyed by the plain index `customers_email_idx`, after each `ANALYZE` | 0, 0 | Plain index columns get no row |
| A3. Estimate for `lower(email) = 'customer7@example.com'`, no expression index | 5000 | Worked example case A: 1/200 × 1,000,000 |
| B1, B2. After `CREATE INDEX customers_email_lower_idx`: `relpages reltuples`; statistics rows | `6058 1e+06`; 0 | The build writes `pg_class` but no `pg_statistic` row |
| B3. Same estimate, index built but not analyzed | 5000 | The match finds no row, so the default stays |
| C1. Rows after `ANALYZE customers (email)` | 0 | A column list skips index expressions |
| D1, D2. Rows after `ANALYZE customers`; `staattnum stainherit stanullfrac stadistinct` | 1; `1 false 0 49525` | Keyed by the index OID and column 1; `stainherit` false |
| D3. `pg_stats` row | `tablename` = `customers_email_lower_idx`, `attname` = `lower`, histogram present | `tablename` holds the index name; column named after the function |
| D6, D7. Estimate after `ANALYZE`; actual rows | 20; 20 | The planner now uses the index's statistics |
| E1, E2, E3. `loyalty_accounts`: estimate without an index; statistics rows after `CREATE UNIQUE INDEX ... (lower(member_email))`; estimate then | 5000; 0; 1 | Worked example case B: uniqueness alone gives 1 row, with no statistics row |

**Visibility and per-column settings (stage `s2`)**

| Reading | Value | Claim it checks |
|---|---|---|
| A. `pg_stats` rows for the expression index / for `customers`, as `postgres`, `app_owner`, `clerk` | `1 / 3`, `1 / 3`, `0 / 3` | Index rows are hidden from a role that has only table `SELECT` |
| A4. `clerk`'s planner estimate for the same query | 20 | The planner checks table `SELECT`, not the index, so `clerk` still benefits |
| `GRANT SELECT ON customers_email_lower_idx TO clerk` | `ERROR: "customers_email_lower_idx" is an index` | An index cannot be granted privileges |
| `ALTER INDEX customers_email_idx ALTER COLUMN 1 SET STATISTICS 500` | `ERROR: cannot alter statistics on non-expression column "email"` | `SET STATISTICS` works only on expression columns |
| B1. `attstattarget` after `SET STATISTICS 500` on the expression column | 500 | Stored on the index's `pg_attribute` row |
| B2, B3. `pg_stats.n_distinct` with `SET (n_distinct = 1234)`; after `RESET` and `ANALYZE` | 1234; 49973 | The undocumented `n_distinct` option works on an index column |
| `ANALYZE customers_email_lower_idx` | `WARNING: skipping ... cannot analyze non-tables or special system tables` | An index cannot be analyzed directly |

B2 also prints the MCV list length (19 in both runs of the current script; 11 and 10 in the two runs of the earlier script text). The script has no default-target leg to compare it with, so the page draws no conclusion from it.

**REINDEX (stage `s3`)**

| State | Index OID | Statistics rows | `attstattarget` | Counters |
|---|---|---|---|---|
| A. Before | 16396 | 1 | 500 | `idx_scan=6 idx_tup_read=120 idx_tup_fetch=0` |
| B. After plain `REINDEX` | 16396 | 1 | 500 | same |
| C. After `REINDEX CONCURRENTLY` | 16407 | 0 (and 0 for old OID 16396) | -1 | same, copied |
| D. After the next `ANALYZE customers` | 16407 | 1 | -1 | — |

The six scans in row A are the five `enable_seqscan=off` queries of `s3`, plus the `D7` count in `s1`, which used the index under default settings. Each scan returned 20 entries, so `idx_tup_read` = 6 × 20 = 120. `idx_tup_fetch` is 0 because all six were bitmap scans, which count heap fetches on the table instead ([heapam_handler.c:2317](../../../../raw/postgres-12/src/backend/access/heap/heapam_handler.c#L2317)).

**`idx_scan` by access method (stage `s4`)**

| Index | Access method | After three scans (bitmap for SP-GiST and bloom, index scan for B-tree) |
|---|---|---|
| `store_locations_geo_spgist` | SP-GiST | `idx_scan=0 idx_tup_read=297` (3 × 99 rows) |
| `shipments_codes_bloom` | bloom | `idx_scan=0 idx_tup_read=87` (3 × 29 rows) |
| `store_locations_pkey` | B-tree | `idx_scan=3 idx_tup_read=3 idx_tup_fetch=3` |

`customers_pkey` read `idx_scan=0` before, and `idx_scan=1 idx_tup_read=1 idx_tup_fetch=1` after, a plain `EXPLAIN` of `customer_id > 999990` that was never executed. That is the planner's end-point probe. `idx_tup_fetch` also rose because the probe fetches the heap tuple whenever the visibility map does not mark its page all-visible. `customers` was never vacuumed, so no page was marked ([selfuncs.c:5500-5517](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L5500-L5517)).

**Repeatability.** A re-run of every non-build stage repeated each reading exactly, except the `n_distinct` estimates, which come from the random `ANALYZE` sample. D2 and D3 moved from 49,525 to 50,380, and B3 from 49,973 to 49,912. The D6 estimate stayed 20, and the B2 MCV length stayed 19. The earlier script text, run twice before the review, gave the same non-sample readings.

### Branches and exceptional cases

| Condition / state | Behavior | Consequence |
|---|---|---|
| Index has only plain columns | No `pg_statistic` row for the index ([analyze.c:439](../../../../raw/postgres-12/src/backend/commands/analyze.c#L439)) | Planner uses table column statistics |
| `ANALYZE customers (email)`, with a column list | Index expression slots are not prepared ([analyze.c:439](../../../../raw/postgres-12/src/backend/commands/analyze.c#L439)) | Expression-index rows keep their old values. Index `pg_class` values are still updated, because that step does not check the column list ([analyze.c:607-628](../../../../raw/postgres-12/src/backend/commands/analyze.c#L607-L628)) |
| `ANALYZE customers_email_lower_idx`, naming the index | `analyze_rel()` skips it with "cannot analyze non-tables or special system tables" ([analyze.c:236-245](../../../../raw/postgres-12/src/backend/commands/analyze.c#L236-L245)) | Index statistics come only from analyzing the table |
| Inheritance-tree pass of `ANALYZE` | Indexes are not opened ([analyze.c:414-425](../../../../raw/postgres-12/src/backend/commands/analyze.c#L414-L425)) | Expression-index rows always have `stainherit = false` ([catalogs.sgml:6346-6354](../../../../raw/postgres-12/doc/src/sgml/catalogs.sgml#L6346-L6354)) |
| Partitioned table | Only the inheritance pass runs on the parent ([analyze.c:231-268](../../../../raw/postgres-12/src/backend/commands/analyze.c#L231-L268)), and the planner builds no index list for an inheritance parent ([plancat.c:153-161](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L153-L161)) | The partitioned (parent) index has no expression statistics. Each partition's index gets its own row when that partition is analyzed; `ANALYZE` of the parent adds every partition to its work list ([vacuum.c:750-770](../../../../raw/postgres-12/src/backend/commands/vacuum.c#L750-L770)). |
| Partial expression index | `ANALYZE` evaluates only predicate-passing sample rows ([analyze.c:771-776](../../../../raw/postgres-12/src/backend/commands/analyze.c#L771-L776)) | `examine_variable()` ignores the row; `btcostestimate()` still uses its correlation |
| No sampled row passes the predicate, or the table is empty | `compute_stats` does not run, or `compute_index_stats()` is not reached ([analyze.c:512](../../../../raw/postgres-12/src/backend/commands/analyze.c#L512), [analyze.c:827](../../../../raw/postgres-12/src/backend/commands/analyze.c#L827)) | No new row; any old row stays |
| `attstattarget = 0` on the expression column | Column skipped ([analyze.c:891-893](../../../../raw/postgres-12/src/backend/commands/analyze.c#L891-L893)) | No row computed for it |
| Expression type has no `=` or `<` operator | `std_typanalyze()` falls back to distinct-only or trivial statistics ([analyze.c:1677-1716](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1677-L1716)) | Fewer slots (no histogram or correlation) |
| A `get_index_stats_hook` is loaded (default: none, [selfuncs.c:148](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L148)) | Hook may supply its own tuple, including for partial indexes ([selfuncs.c:4584-4596](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4584-L4596)) | Behavior depends on the extension |
| The checked role (`checkAsUser`, else the current user) lacks `SELECT` on the table, and, for an inheritance child or partition, also on the parent the query names; or RLS / security-barrier quals apply | `acl_ok` false ([selfuncs.c:4619-4633](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4619-L4633), [selfuncs.c:4651-4677](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4651-L4677)) | Only leakproof operators see slot values |
| Same expression in two indexes | The first matching index whose row exists wins ([selfuncs.c:4687-4694](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4687-L4694)); the source notes a FIXME about opfamilies ([selfuncs.c:4537-4539](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4537-L4539)) | Estimates come from one index's row |

### Lifecycle events

| Event | State before | State after | Effect on later calculation |
|---|---|---|---|
| `CREATE INDEX ... (lower(email))` | no index | `pg_class` `relpages`/`reltuples` set from the build ([index.c:2977-2986](../../../../raw/postgres-12/src/backend/catalog/index.c#L2977-L2986)); index columns get `attstattarget = -1` ([index.c:310](../../../../raw/postgres-12/src/backend/catalog/index.c#L310)); **no `pg_statistic` row**, because entries "are created by ANALYZE" ([catalogs.sgml:6324-6330](../../../../raw/postgres-12/doc/src/sgml/catalogs.sgml#L6324-L6330)) | Until the next `ANALYZE` of the table, the planner can match the expression but gets no distribution (worked example case A or B) |
| `ANALYZE customers`, manual or autovacuum | old or no row | new expression rows; index `relpages`/`reltuples` updated unless inside `VACUUM` | New selectivity and correlation inputs at the next planning |
| `VACUUM customers` | old size values | index `relpages`/`reltuples` replaced only if the access method returned an exact count | Affects partial-index sizing only; `pg_statistic` untouched |
| `ALTER INDEX ... ALTER COLUMN 1 SET STATISTICS 1000` | target `-1` | `attstattarget = 1000` ([tablecmds.c#ATExecSetStatistics](../../../../raw/postgres-12/src/backend/commands/tablecmds.c#L6787-L6868)) | Nothing until the next `ANALYZE`, which then samples more rows |
| `REINDEX INDEX` (plain) | rows keyed by index OID | same OID, new relfilenode ([index.c:3526-3530](../../../../raw/postgres-12/src/backend/catalog/index.c#L3526-L3530)); size values rewritten by `index_build()` | Expression rows and target survive |
| `REINDEX INDEX CONCURRENTLY` | rows keyed by the old OID | new index with a new OID. The swap copies the collector counters when the old index has a collector entry ([index.c:1682-1705](../../../../raw/postgres-12/src/backend/catalog/index.c#L1682-L1705)), but dropping the old index deletes its `pg_statistic` rows ([indexcmds.c:3310-3328](../../../../raw/postgres-12/src/backend/commands/indexcmds.c#L3310-L3328), [dependency.c:1352](../../../../raw/postgres-12/src/backend/catalog/dependency.c#L1352), [index.c:2230-2236](../../../../raw/postgres-12/src/backend/catalog/index.c#L2230-L2236)), and the new columns start with `attstattarget = -1` ([index.c:310](../../../../raw/postgres-12/src/backend/catalog/index.c#L310)) | At this pin, the expression statistics and any custom target are lost until the next `ANALYZE` and `SET STATISTICS`; usage counters are kept |
| `DROP INDEX` | rows exist | `RemoveStatistics(index, 0)` when the index has expressions ([index.c:2230-2236](../../../../raw/postgres-12/src/backend/catalog/index.c#L2230-L2236)) | Expression falls back to defaults |
| `pg_stat_reset()` or `pg_stat_reset_single_table_counters(index)` | counters | counters gone ([pgstatfuncs.c#pg_stat_reset](../../../../raw/postgres-12/src/backend/utils/adt/pgstatfuncs.c#L1872-L1879), [pgstatfuncs.c#pg_stat_reset_single_table_counters](../../../../raw/postgres-12/src/backend/utils/adt/pgstatfuncs.c#L1892-L1901)) | Monitoring only; the planner is unaffected |

### Inspecting and tuning the statistics

These snippets are verified against the pinned catalogs and grammar. The table and index names describe roles in the example, not real data. Set session-scoped timeouts first. The `ALTER INDEX` step runs with `ShareUpdateExclusiveLock` ([tablecmds.c:3776-3782](../../../../raw/postgres-12/src/backend/commands/tablecmds.c#L3776-L3782)), and `ANALYZE` takes one on the table ([analyze.c:142-152](../../../../raw/postgres-12/src/backend/commands/analyze.c#L142-L152)).

```sql
SET statement_timeout = '60s';
SET lock_timeout = '5s';

-- Family 2: expression statistics. tablename holds the INDEX name.
SELECT /* wiki_index_expression_stats */
       s.tablename AS index_name, s.attname, s.null_frac, s.avg_width,
       s.n_distinct, s.correlation, s.most_common_vals, s.histogram_bounds
FROM pg_stats AS s
WHERE s.schemaname = 'public'
  AND s.tablename = 'customers_email_lower_idx';

-- Families 1 and 4 for every index on one table.
SELECT /* wiki_index_size_and_usage */
       i.relname AS index_name, i.relpages, i.reltuples,
       x.indexprs IS NOT NULL AS has_expressions,
       u.idx_scan, u.idx_tup_read, u.idx_tup_fetch,
       io.idx_blks_read, io.idx_blks_hit
FROM pg_index AS x
JOIN pg_class AS i ON i.oid = x.indexrelid
LEFT JOIN pg_stat_all_indexes AS u ON u.indexrelid = x.indexrelid
LEFT JOIN pg_statio_all_indexes AS io ON io.indexrelid = x.indexrelid
WHERE x.indrelid = 'public.customers'::regclass;

-- Raise the detail of one expression column, then refresh.
ALTER /* wiki_expr_index_stats_target */ INDEX customers_email_lower_idx
  ALTER COLUMN 1 SET STATISTICS 1000;
ANALYZE /* wiki_refresh_expr_index_stats */ customers;
```

Source checks: the `pg_stats` columns ([system_views.sql#pg_stats](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L189-L251)); `pg_index.indexprs` ([pg_index.h#FormData_pg_index](../../../../raw/postgres-12/src/include/catalog/pg_index.h#L47-L57)); the index views ([system_views.sql:658-698](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L658-L698)); `ALTER INDEX ... ALTER COLUMN n SET STATISTICS` ([gram.y:2136](../../../../raw/postgres-12/src/backend/parser/gram.y#L2136)); `ANALYZE` syntax ([ref/analyze.sgml:24-25](../../../../raw/postgres-12/doc/src/sgml/ref/analyze.sgml#L24-L25)).

Notes:

- The first query returns rows only for a superuser or a role with the table owner's privileges; see [Viewing the row](#viewing-the-row-pg_stats-and-its-privilege-filter).
- `SET STATISTICS 1000` is a non-default target. The default is `-1`, which means `default_statistics_target` (100). The larger target raises `minrows` to 300,000 for the whole table's sample, so `ANALYZE customers` reads more rows for every column ([analyze.c:470-491](../../../../raw/postgres-12/src/backend/commands/analyze.c#L470-L491), [analyze.c:1700](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1700)).
- Raising `default_statistics_target` instead changes every column without its own target. Its context is `user` (`PGC_USERSET`), so `SET default_statistics_target = ...` in the session that runs `ANALYZE` is enough; no reload or restart is needed ([guc.c:1986-1994](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1986-L1994)).

### Final causal summary

An index starts with build-time size values in `pg_class` and no value statistics. When the table is analyzed without a column list, `ANALYZE` evaluates each **expression** column of each index over the sampled heap rows (only the predicate-passing rows for a partial index). It stores the result in `pg_statistic` under the index's OID, and also refreshes the index's size values. Plain index columns never get a row, because the table column already has one. At planning time, an expression in a `WHERE` clause that is `equal()` to the expression of a non-partial index picks up that row, so its selectivity comes from real data instead of the 1/200 default. A B-tree whose first column is an expression, and a BRIN index with a clause on an expression column, also take their correlation from the row, even when the index is partial. The index's `reltuples` matters only for partial indexes. The B-tree tree height and the GIN page counts come from the metapage. The scan and block counters in `pg_stat_all_indexes` and `pg_statio_all_indexes` describe usage only, and the planner never reads them. A fresh `CREATE INDEX`, a `REINDEX CONCURRENTLY` at this pin, or a `DROP INDEX` leaves the expression without statistics until the next `ANALYZE` of the table.

## Measurement Script

### Usage

| Item | Value |
|---|---|
| Purpose | Checks which statistics PostgreSQL 12.2 keeps for an index and how an expression index differs: when `pg_statistic` rows appear and how they are keyed, the planner's row estimate without and with them, the unique-index shortcut, `pg_stats` visibility, `SET STATISTICS` and `n_distinct` on index columns, plain against concurrent `REINDEX`, and `idx_scan` for SP-GiST, bloom, B-tree and a planner probe. It backs every number under [Measured results](#measured-results). |
| Invocation | Save the script below as `.wiki-runtime/tmp/ixst.sh`, then run `bash .wiki-runtime/tmp/ixst.sh [stage ...]` from the root of this wiki repository. With no stage it runs the default order. |
| Stages | Default order `build cluster s1 s2 s3 s4 stop`. `build` configures, builds and installs the pinned checkout out of tree, plus `contrib/bloom`; it is skipped when the install records the pin. `cluster` runs `initdb` (no data checksums), starts the server with autovacuum off, and creates database `shop` and roles `app_owner` and `clerk`. `s1` creates and loads `customers` and `loyalty_accounts` as `app_owner` and reads statistics rows, `pg_class` values and estimates around `CREATE INDEX` and `ANALYZE`. `s2` grants `clerk` `SELECT` on `customers`, reads `pg_stats` as three roles, and tries `GRANT` on an index, `SET STATISTICS` on both index kinds, `n_distinct` and `ANALYZE` of an index. `s3` scans the expression index and compares plain and concurrent `REINDEX`. `s4` creates `store_locations` (SP-GiST) and `shipments` (bloom), scans them, and probes `customers_pkey` with `EXPLAIN`. `stop` stops the server, runs the teardown checks and writes `summary.txt`. `clean`, not in the default order, stops the server, runs the checks and deletes the sandbox. `s2`, `s3` and `s4` continue from `s1`'s tables, so re-run from `cluster` or `s1` onward. |
| Environment | `WIKI_ROOT` (`$PWD`), `SRC` (`$WIKI_ROOT/raw/postgres-12`), `SANDBOX` (`$WIKI_ROOT/.wiki-runtime/tmp/ixst`, which must lie under `.wiki-runtime/tmp`), `PORT` (`55473`), `JOBS` (`8`). The script clears `PGSERVICE`, `PGSERVICEFILE`, `PGHOSTADDR`, `PGOPTIONS`, `PGTZ`, `PGDATESTYLE` and `PGCLIENTENCODING`, and exports `PGHOST`, `PGPORT`, `PGUSER=postgres`, `PGDATABASE=shop` and `PGAPPNAME=wiki_ixst`. |
| Prerequisites | `bash`, `git`, a C compiler that accepts `-std=gnu99`, `make`, `flex`, `bison`, `perl`, and the POSIX `ps`, `grep`, `sed`, `head`, `tr`, `sleep`, `date`, `uname`, `ls` and `kill -0`. No readline or zlib headers are needed, because the build disables both. About 950 MB of disk. The pinned checkout must be at the pin with no changed tracked files. |
| Output | `$SANDBOX/out/summary.txt`, read first: the pin, `JOBS`, platform facts, then every stage's statements and readings. Per-stage files `s1.txt` to `s4.txt`, `server.log` and the build logs sit beside it. |
| Runtime | About 50 seconds from an empty sandbox on the last-run host with `JOBS=16`, most of it the build. A re-run of `cluster s1 s2 s3 s4 stop` with the build present takes about 14 seconds. |
| Cleanup | `bash .wiki-runtime/tmp/ixst.sh clean` stops the server and deletes `$SANDBOX`, refusing a directory without the script's `.ixst-sandbox` mark; then delete `.wiki-runtime/tmp/ixst.sh`. Every invocation also stops the server on exit and runs the POSIX teardown checks: no `postmaster.pid`, no postgres process in a `ps -A -o pid= -o args=` listing that names the data directory (any other match, such as a shell, is printed for a hand check), `kill -0` failing for the remembered postmaster PID, no `.s.PGSQL.55473` socket or lock file, and `pg_isready` returning 2. The server never listens on TCP, so no `127.0.0.1` check is needed. |

To extract the script from this page without retyping it, run this from the repository root. It builds the Markdown fence at run time:

```bash
fence=$(printf '\140\140\140')
sed -n '/^### The script/,$p' wiki/v12/questions/query-planning/index-statistics-and-expression-indexes.md \
  | sed -n "/^${fence}bash\$/,/^${fence}\$/p" | sed '1d;$d' > .wiki-runtime/tmp/ixst.sh
```

### Last run

| Item | Value |
|---|---|
| Date | 2026-12-18. A full run from an empty sandbox ran from 16:21:40Z to 16:22:30Z (50 seconds) with `JOBS=16`, then a re-run of `cluster s1 s2 s3 s4 stop` from 16:22:36Z to 16:22:50Z (14 seconds). Both exited 0. Earlier runs the same day (16:09Z) used the script text before the review fixes. |
| Script | The text filed on this page, MD5 `988d02a58c544272d86bc22f0257bc37` as extracted with the command above. Both runs used this text. The previous text (MD5 `1e14372e29f6bdcf5b1012620531fd9f`) differed only in `est()` (it used the non-POSIX `grep -o`), in comments, and in `-v ON_ERROR_STOP=1` on the three expected-failure probes; no fixture or statement was renamed. |
| Server | PostgreSQL 12.2 built from pin `45b88269a353ad93744772791feb6d01bc7e1e42` with `--without-readline --without-zlib CFLAGS="-O2 -std=gnu99"`, plus `contrib/bloom`, compiled by gcc 15.2.0 (Ubuntu 15.2.0-16ubuntu1). |
| Platform | Linux 6.18.58.1-microsoft-standard-WSL2, x86_64. `pg_controldata`: block size 8192, maximum data alignment 8, data page checksum version 0. |
| Disk | 937,024 kB for the sandbox at the end of the runs, mostly the build tree. |
| Sample-dependent values | `n_distinct` in D2, D3 and B3 and the MCV length in B2 come from `ANALYZE`'s random sample; `n_distinct` differed between the two runs; see [Measured results](#measured-results). OIDs 16396 and 16407 depend on the order of object creation in a fresh cluster. |
| Teardown | Both invocations' `stop` stage and exit trap found no `postmaster.pid`, no postgres process naming the data directory, no surviving postmaster PID, no socket or lock file, and `pg_isready` status 2. The `clean` stage then deleted the sandbox, and the script and run logs were deleted. |

### Non-default settings in the measurement

| Setting or state | Value in the script | Default | Context and scope | Why the script needs it | Results that depend on it |
|---|---|---|---|---|---|
| `port`, `unix_socket_directories`, `listen_addresses` | `55473`, `$SANDBOX/sock`, empty, on the `pg_ctl` command line | 5432, the configure-time socket directory, `localhost` | `postmaster`: set at server start ([guc.c:2177](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2177), [guc.c:3936](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3936), [guc.c:3951](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3951)) | Isolate the cluster | None |
| `autovacuum` | `off`, on the command line | `on` | `sighup`: reload ([guc.c#autovacuum](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1426-L1433)) | With it on, a worker could analyze `customers` after the 1,000,000-row load, once its change count passed the analyze threshold ([autovacuum.c:3060-3080](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3060-L3080)). That would create the expression-index row between readings | B2, B3, C1: with the default, a worker's `ANALYZE` could already have written the row, and the estimate could read about 20 instead of 5000. D1 to D7 and everything later do not depend on it |
| `enable_seqscan` | `off`, through `PGOPTIONS`, only in the sessions that run the `s3` and `s4` scans (`scan` helper) | `on` ([guc.c#enable_seqscan](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L884-L892)) | `user`: session | `cost_seqscan()` adds `disable_cost` to a sequential scan ([costsize.c:231-232](../../../../raw/postgres-12/src/backend/optimizer/path/costsize.c#L231-L232)), so the planner takes an index path whatever a sequential scan would cost on the 100,000-row `s4` tables or the 1,000,000-row `customers`, and the counters read are those of that index | The counters in `s3` rows A to C and `s4` A1 to A3. With the default, the planner might choose a sequential scan and the counters would not move. Every row estimate uses default settings |
| `statement_timeout`, `lock_timeout` | `5min` and `10s` through `PGOPTIONS` | `0`, no limit | `user`: session ([guc.c:2378](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2378), [guc.c:2389](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2389)) | Stop a stuck statement | None |
| `SET STATISTICS 500` on `customers_email_lower_idx` column 1 | from `s2` on | `-1`, meaning `default_statistics_target` 100 ([index.c:310](../../../../raw/postgres-12/src/backend/catalog/index.c#L310)) | index column property | It is the target being measured, and `s3` checks whether it survives `REINDEX` | B1, B2, B3, `s3` A to C. B3 is analyzed with target 500; with the default, the sample would be 30,000 rows instead of 150,000 ([analyze.c:1700](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1700)) |
| `n_distinct = 1234` on that column | B2 only, then reset | unset ([analyze.c:830-851](../../../../raw/postgres-12/src/backend/commands/analyze.c#L830-L851)) | index column option | It is the override being measured | B2 |
| Build: `--without-readline --without-zlib`, `CFLAGS="-O2 -std=gnu99"` | configure options | readline and zlib on, compiler-default C dialect ([configure.in:867-868](../../../../raw/postgres-12/configure.in#L867-L868), [configure.in:966-967](../../../../raw/postgres-12/configure.in#L966-L967), [configure.in:408-415](../../../../raw/postgres-12/configure.in#L408-L415)) | build option | The last-run host lacks readline and zlib headers, and its gcc 15 defaults to C23, under which 12.2's `bool` typedef fails to compile. The same options and reason are recorded on the [n_mod_since_analyze page](../storage-and-vacuum/n-mod-since-analyze-and-auto-analyze.md#non-default-settings-in-the-measurement) | None: neither library nor the dialect enters the statistics code |
| Data checksums | off, the `initdb` default | off | fixed at `initdb` | — | None |

### The script

```bash
#!/usr/bin/env bash
# ixst.sh - which statistics PostgreSQL 12.2 keeps for indexes, and what is
# special about an expression index.
#
# Usage, from the root of the wiki repository:
#   bash .wiki-runtime/tmp/ixst.sh [stage ...]
# Stages, default order: build cluster s1 s2 s3 s4 stop
#   build    configure, build and install the pinned checkout out of tree,
#            plus contrib/bloom; skipped when the install records the pin
#   cluster  initdb, start an isolated server with autovacuum off, create
#            database shop, the fixture owner app_owner and the non-owner
#            role clerk
#   s1       expression statistics: when pg_statistic rows appear, their key,
#            the planner's row estimate without and with them, the
#            unique-index shortcut, and the index pg_class values
#   s2       visibility in pg_stats for the owner, a superuser and clerk;
#            SET STATISTICS and n_distinct on index columns; ANALYZE of an index
#   s3       plain REINDEX against REINDEX CONCURRENTLY: index OID, statistics
#            rows, statistics target and usage counters
#   s4       idx_scan for SP-GiST, bloom and B-tree scans, and for a planner
#            end-point probe made by EXPLAIN alone
#   stop     stop the server, run the teardown checks, write summary.txt
#   clean    stop, check, and delete the sandbox
# Every fixture is disposable: it lives in a throw-away cluster, and all data
# is generated by the script.
# Results: $SANDBOX/out/<stage>.txt; read summary.txt first.
# Environment: WIKI_ROOT ($PWD), SRC ($WIKI_ROOT/raw/postgres-12),
#   SANDBOX ($WIKI_ROOT/.wiki-runtime/tmp/ixst), PORT (55473), JOBS (8).
set -uo pipefail

WIKI_ROOT="${WIKI_ROOT:-$PWD}"
SRC="${SRC:-$WIKI_ROOT/raw/postgres-12}"
SANDBOX="${SANDBOX:-$WIKI_ROOT/.wiki-runtime/tmp/ixst}"
PORT="${PORT:-55473}"
JOBS="${JOBS:-8}"
PIN=45b88269a353ad93744772791feb6d01bc7e1e42
MARKER=.ixst-sandbox

say()  { printf '\n== %s\n' "$*" >&2; }
note() { printf '   %s\n' "$*" >&2; }
die()  { printf '!! %s\n' "$*" >&2; exit 1; }

[ -f "$WIKI_ROOT/AGENTS.md" ] && [ -d "$WIKI_ROOT/raw" ] \
  || die "WIKI_ROOT=$WIKI_ROOT is not the wiki repository"
case "$SANDBOX" in "$WIKI_ROOT"/.wiki-runtime/tmp/?*) ;; *) die "SANDBOX must be under .wiki-runtime/tmp" ;; esac
case "$SANDBOX" in *..*) die "SANDBOX must not contain .." ;; esac

BUILD="$SANDBOX/build"; INST="$SANDBOX/install"; BIN="$INST/bin"
DATA="$SANDBOX/data"; SOCK="$SANDBOX/sock"; OUT="$SANDBOX/out"
unset PGSERVICE PGSERVICEFILE PGHOSTADDR PGOPTIONS PGTZ PGDATESTYLE PGCLIENTENCODING
export PGHOST="$SOCK" PGPORT="$PORT" PGUSER=postgres PGDATABASE=shop PGAPPNAME=wiki_ixst
# Session scope only (both GUCs are PGC_USERSET): applied at connection start.
SESSION_OPTS="-c statement_timeout=5min -c lock_timeout=10s"
# Non-default, session scope (PGC_USERSET): used only by the sessions that
# must scan an index, so the planner cannot choose a sequential scan.
SCAN_OPTS="$SESSION_OPTS -c enable_seqscan=off"

# q <sql>: one value or plain lines, unaligned, in a fresh session.
q()  { PGOPTIONS="$SESSION_OPTS" "$BIN/psql" -X -A -t -q -v ON_ERROR_STOP=1 -c "$1" || die "psql failed: $1"; }
# run <stage> <sql>: run a statement list in its own session and echo it and
# its output to the stage file. The session exits at the end, which forces its
# activity counts out to the collector.
run() { printf '\n%s\n' "$2" >> "$OUT/$1.txt"
        PGOPTIONS="$SESSION_OPTS" "$BIN/psql" -X -q -v ON_ERROR_STOP=1 -c "$2" >> "$OUT/$1.txt" 2>&1 \
          || die "psql failed in stage $1, see $OUT/$1.txt"; }
# scan <stage> <sql>: like run, but with enable_seqscan off.
scan() { printf '\n[enable_seqscan=off] %s\n' "$2" >> "$OUT/$1.txt"
         PGOPTIONS="$SCAN_OPTS" "$BIN/psql" -X -q -v ON_ERROR_STOP=1 -c "$2" >> "$OUT/$1.txt" 2>&1 \
           || die "psql failed in stage $1, see $OUT/$1.txt"; }
# line <stage> <label> <sql>: write "label  value" for a one-value query.
line() { printf '%-64s %s\n' "$2" "$(q "$3" | tr '\n' ' ')" >> "$OUT/$1.txt"; }
# est <sql>: the planner's row estimate on the top plan node (EXPLAIN only,
# default settings).
est() { q "EXPLAIN $1" | head -n 1 | sed -n 's/.*rows=\([0-9][0-9]*\).*/\1/p'; }
# stat_rows <index>: pg_statistic rows keyed by that index, read as superuser.
stat_rows() { echo "SELECT /* wiki_ixst_read */ count(*) FROM pg_statistic WHERE starelid = '$1'::regclass"; }
# counters <index>: usage counters, read in a fresh session after a 1 s pause
# so the collector has received the reports of sessions that just exited.
counters() { sleep 1; echo "SELECT /* wiki_ixst_read */ format('idx_scan=%s idx_tup_read=%s idx_tup_fetch=%s',
                 idx_scan, idx_tup_read, idx_tup_fetch) FROM pg_stat_all_indexes WHERE indexrelname = '$1'"; }

running() { [ -x "$BIN/pg_ctl" ] && "$BIN/pg_ctl" -D "$DATA" status >/dev/null 2>&1; }
PM_PID=""
remember_pid() {
  if [ -f "$DATA/postmaster.pid" ]; then
    PM_PID=$(head -n 1 "$DATA/postmaster.pid")
    case "$PM_PID" in ''|*[!0-9]*) PM_PID="" ;; esac
  fi
}
# Non-default: autovacuum off (sighup context, given on the command line), so
# no automatic ANALYZE replaces statistics between two readings. Own port and
# socket directory, no TCP listener (postmaster context, command line).
start_server() {
  running && return 0
  "$BIN/pg_ctl" -D "$DATA" -l "$OUT/server.log" -w \
    -o "-p $PORT -k $SOCK -c listen_addresses= -c autovacuum=off" start >/dev/null \
    || die "server did not start, see $OUT/server.log"
  remember_pid
}
stop_server() {
  remember_pid
  running && "$BIN/pg_ctl" -D "$DATA" -m fast -w stop >/dev/null 2>&1
  return 0
}

# teardown_problems: POSIX checks; prints problems, returns 0 if any found.
teardown_problems() {
  local found=1 listing="$SANDBOX/ps.txt" pid args rc
  running && { echo "pg_ctl still reports a server"; found=0; }
  [ -f "$DATA/postmaster.pid" ] && { echo "postmaster.pid is still present"; found=0; }
  if ps -A -o pid= -o args= > "$listing" 2>/dev/null; then
    grep -F -- "$DATA" "$listing" > "$listing.hits"
    while read -r pid args; do
      [ "$pid" = "$$" ] && continue
      case "$args" in
        "$BIN/postgres"*|"$BIN/postmaster"*|postgres\ *|postmaster\ *)
          echo "server process $pid still names $DATA: $args"; found=0 ;;
        *) note "not a server process, check by hand: $pid $args" ;;
      esac
    done < "$listing.hits"
    rm -f "$listing" "$listing.hits"
  else
    echo "ps failed"; found=0
  fi
  if [ -n "$PM_PID" ] && kill -0 "$PM_PID" 2>/dev/null; then echo "postmaster $PM_PID still exists"; found=0; fi
  [ -e "$SOCK/.s.PGSQL.$PORT" ] && { echo "socket still present"; found=0; }
  [ -e "$SOCK/.s.PGSQL.$PORT.lock" ] && { echo "socket lock file still present"; found=0; }
  if [ -x "$BIN/pg_isready" ]; then
    "$BIN/pg_isready" -q -h "$SOCK" -p "$PORT"; rc=$?
    [ "$rc" -eq 2 ] || { echo "pg_isready returned $rc, not 2"; found=0; }
  fi
  return $found
}
on_exit() {
  local st=$? problems
  trap - EXIT
  if [ -f "$SANDBOX/$MARKER" ]; then
    stop_server
    if problems=$(teardown_problems); then
      printf '!! teardown incomplete:\n%s\n' "$problems" >&2; [ "$st" -ne 0 ] || st=1
    fi
  fi
  exit "$st"
}
trap on_exit EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

claim() {
  if [ -e "$SANDBOX" ] && [ ! -f "$SANDBOX/$MARKER" ] && [ -n "$(ls -A "$SANDBOX")" ]; then
    die "refusing $SANDBOX: not created by this script"
  fi
  mkdir -p "$SANDBOX" "$OUT" "$SOCK" && : > "$SANDBOX/$MARKER" || die "cannot create $SANDBOX"
  export TMPDIR="$SANDBOX"
}

stage_build() {
  say "build"
  [ "$(git -C "$SRC" rev-parse HEAD)" = "$PIN" ] || die "$SRC is not at $PIN"
  [ -z "$(git -C "$SRC" --no-optional-locks status --porcelain --untracked-files=no)" ] \
    || die "$SRC has changed tracked files"
  if [ "$(cat "$INST/.pin" 2>/dev/null)" = "$PIN" ]; then note "already built"; return 0; fi
  rm -rf "$BUILD" "$INST"; mkdir -p "$BUILD"
  ( cd "$BUILD" && "$SRC/configure" --prefix="$INST" --without-readline --without-zlib CFLAGS="-O2 -std=gnu99" > "$OUT/configure.log" 2>&1 \
      && make -s -j "$JOBS" > "$OUT/make.log" 2>&1 \
      && make -s install > "$OUT/install.log" 2>&1 \
      && make -s -C contrib/bloom install > "$OUT/bloom.log" 2>&1 ) \
    || die "build failed, see $OUT/*.log"
  echo "$PIN" > "$INST/.pin"
}

stage_cluster() {
  say "cluster"
  [ "$(cat "$INST/.pin" 2>/dev/null)" = "$PIN" ] || die "run the build stage first"
  stop_server; rm -rf "$DATA"; rm -f "$OUT"/s?.txt "$OUT/summary.txt" "$OUT/server.log"
  "$BIN/initdb" -D "$DATA" -U postgres -A trust -E UTF8 --no-locale > "$OUT/initdb.log" 2>&1 \
    || die "initdb failed, see $OUT/initdb.log"
  start_server
  PGDATABASE=postgres q "CREATE /* wiki_ixst_cluster */ DATABASE shop" >/dev/null
  # app_owner owns the fixtures; clerk only gets SELECT on them.
  q "CREATE /* wiki_ixst_cluster */ ROLE app_owner LOGIN" >/dev/null
  q "CREATE /* wiki_ixst_cluster */ ROLE clerk LOGIN" >/dev/null
  q "GRANT /* wiki_ixst_cluster */ CREATE ON SCHEMA public TO app_owner" >/dev/null
}

stage_s1() {
  say "s1: expression statistics and the planner's estimate"
  start_server
  : > "$OUT/s1.txt"
  run s1 "DROP /* wiki_ixst_s1 */ TABLE IF EXISTS customers, loyalty_accounts"
  # 1,000,000 customers; 50,000 distinct e-mail addresses in mixed case, so
  # lower(email) has 50,000 distinct values of 20 rows each.
  PGUSER=app_owner run s1 "CREATE /* wiki_ixst_s1 */ TABLE customers (customer_id int PRIMARY KEY,
            email text NOT NULL, crm_ref int NOT NULL)"
  PGUSER=app_owner run s1 "INSERT /* wiki_ixst_s1 */ INTO customers
            SELECT g, 'Customer' || (g % 50000) || '@Example.COM', g % 1000
            FROM generate_series(1, 1000000) AS g"
  PGUSER=app_owner run s1 "CREATE /* wiki_ixst_s1 */ INDEX customers_email_idx ON customers (email)"
  PGUSER=app_owner run s1 "ANALYZE /* wiki_ixst_s1 */ customers"
  line s1 "A1. customers reltuples after ANALYZE" \
    "SELECT /* wiki_ixst_read */ reltuples FROM pg_class WHERE relname = 'customers'"
  line s1 "A2. pg_statistic rows keyed by customers_email_idx (plain)" "$(stat_rows customers_email_idx)"
  printf '%-64s %s\n' "A3. estimate, lower(email) = const, no expression index" \
    "$(est "SELECT * FROM customers WHERE lower(email) = 'customer7@example.com'")" >> "$OUT/s1.txt"
  PGUSER=app_owner run s1 "CREATE /* wiki_ixst_s1 */ INDEX customers_email_lower_idx ON customers (lower(email))"
  line s1 "B1. index relpages, reltuples after CREATE INDEX" \
    "SELECT /* wiki_ixst_read */ relpages || ' ' || reltuples FROM pg_class WHERE relname = 'customers_email_lower_idx'"
  line s1 "B2. pg_statistic rows keyed by customers_email_lower_idx" "$(stat_rows customers_email_lower_idx)"
  printf '%-64s %s\n' "B3. estimate, same query, expression index not analyzed" \
    "$(est "SELECT * FROM customers WHERE lower(email) = 'customer7@example.com'")" >> "$OUT/s1.txt"
  PGUSER=app_owner run s1 "ANALYZE /* wiki_ixst_s1 */ customers (email)"
  line s1 "C1. rows keyed by the expression index after ANALYZE customers (email)" "$(stat_rows customers_email_lower_idx)"
  PGUSER=app_owner run s1 "ANALYZE /* wiki_ixst_s1 */ customers"
  line s1 "D1. rows keyed by the expression index after ANALYZE customers" "$(stat_rows customers_email_lower_idx)"
  line s1 "D2. their staattnum, stainherit, stanullfrac, stadistinct" \
    "SELECT /* wiki_ixst_read */ string_agg(staattnum || ' ' || stainherit || ' ' || stanullfrac || ' ' || stadistinct, '; ')
       FROM pg_statistic WHERE starelid = 'customers_email_lower_idx'::regclass"
  line s1 "D3. pg_stats tablename, attname, n_distinct, has histogram" \
    "SELECT /* wiki_ixst_read */ tablename || ' ' || attname || ' ' || n_distinct || ' ' || (histogram_bounds IS NOT NULL)
       FROM pg_stats WHERE tablename = 'customers_email_lower_idx'"
  line s1 "D4. rows keyed by customers_email_idx (plain) after ANALYZE" "$(stat_rows customers_email_idx)"
  line s1 "D5. index relpages, reltuples after ANALYZE" \
    "SELECT /* wiki_ixst_read */ relpages || ' ' || reltuples FROM pg_class WHERE relname = 'customers_email_lower_idx'"
  printf '%-64s %s\n' "D6. estimate, same query, expression index analyzed" \
    "$(est "SELECT * FROM customers WHERE lower(email) = 'customer7@example.com'")" >> "$OUT/s1.txt"
  line s1 "D7. actual rows for that query" \
    "SELECT /* wiki_ixst_read */ count(*) FROM customers WHERE lower(email) = 'customer7@example.com'"
  # Unique expression index with no statistics row: 1,000,000 distinct
  # member e-mails; the table is analyzed before the index exists.
  PGUSER=app_owner run s1 "CREATE /* wiki_ixst_s1 */ TABLE loyalty_accounts (account_id int, member_email text)"
  PGUSER=app_owner run s1 "INSERT /* wiki_ixst_s1 */ INTO loyalty_accounts
            SELECT g, 'Member' || g || '@Example.COM' FROM generate_series(1, 1000000) AS g"
  PGUSER=app_owner run s1 "ANALYZE /* wiki_ixst_s1 */ loyalty_accounts"
  printf '%-64s %s\n' "E1. estimate, lower(member_email) = const, no index" \
    "$(est "SELECT * FROM loyalty_accounts WHERE lower(member_email) = 'member7@example.com'")" >> "$OUT/s1.txt"
  PGUSER=app_owner run s1 "CREATE /* wiki_ixst_s1 */ UNIQUE INDEX loyalty_accounts_email_lower_key
            ON loyalty_accounts (lower(member_email))"
  line s1 "E2. pg_statistic rows keyed by the unique expression index" "$(stat_rows loyalty_accounts_email_lower_key)"
  printf '%-64s %s\n' "E3. estimate, same query, unique index, no statistics row" \
    "$(est "SELECT * FROM loyalty_accounts WHERE lower(member_email) = 'member7@example.com'")" >> "$OUT/s1.txt"
}

stage_s2() {
  say "s2: pg_stats visibility and per-column settings"
  start_server
  : > "$OUT/s2.txt"
  q "GRANT /* wiki_ixst_s2 */ SELECT ON customers TO clerk" >/dev/null
  printf '\nGRANT SELECT ON customers TO clerk\n' >> "$OUT/s2.txt"
  for who in postgres app_owner clerk; do
    printf '%-64s %s\n' "A. $who sees pg_stats rows: expression index / table customers" \
      "$(PGUSER=$who q "SELECT /* wiki_ixst_read */ (SELECT count(*) FROM pg_stats WHERE tablename = 'customers_email_lower_idx')
                || ' / ' || (SELECT count(*) FROM pg_stats WHERE tablename = 'customers')")" >> "$OUT/s2.txt"
  done
  printf '%-64s %s\n' "A4. clerk's planner estimate, lower(email) = const" \
    "$(PGUSER=clerk est "SELECT * FROM customers WHERE lower(email) = 'customer7@example.com'")" >> "$OUT/s2.txt"
  # Expected-failure probes: GRANT on an index and SET STATISTICS on a plain
  # index column must fail, and ANALYZE of an index only warns. Each runs in
  # its own session; the error or warning text in s2.txt is the reading, and
  # "(succeeded)" is written only if the statement unexpectedly works, so the
  # stage does not stop on these errors.
  printf '\nGRANT SELECT ON customers_email_lower_idx TO clerk\n' >> "$OUT/s2.txt"
  PGOPTIONS="$SESSION_OPTS" "$BIN/psql" -X -q -v ON_ERROR_STOP=1 -c "GRANT /* wiki_ixst_s2 */ SELECT ON customers_email_lower_idx TO clerk" \
    >> "$OUT/s2.txt" 2>&1 && echo "(succeeded)" >> "$OUT/s2.txt"
  printf '\nALTER INDEX customers_email_idx ALTER COLUMN 1 SET STATISTICS 500\n' >> "$OUT/s2.txt"
  PGOPTIONS="$SESSION_OPTS" "$BIN/psql" -X -q -v ON_ERROR_STOP=1 -c "ALTER /* wiki_ixst_s2 */ INDEX customers_email_idx ALTER COLUMN 1 SET STATISTICS 500" \
    >> "$OUT/s2.txt" 2>&1 && echo "(succeeded)" >> "$OUT/s2.txt"
  run s2 "ALTER /* wiki_ixst_s2 */ INDEX customers_email_lower_idx ALTER COLUMN 1 SET STATISTICS 500"
  line s2 "B1. attstattarget of the expression column" \
    "SELECT /* wiki_ixst_read */ attstattarget FROM pg_attribute WHERE attrelid = 'customers_email_lower_idx'::regclass AND attnum = 1"
  run s2 "ALTER /* wiki_ixst_s2 */ INDEX customers_email_lower_idx ALTER COLUMN lower SET (n_distinct = 1234)"
  run s2 "ANALYZE /* wiki_ixst_s2 */ customers"
  line s2 "B2. pg_stats n_distinct and MCV count after n_distinct = 1234, target 500" \
    "SELECT /* wiki_ixst_read */ n_distinct || ' ' || coalesce(array_length(most_common_vals::text::text[], 1), 0)
       FROM pg_stats WHERE tablename = 'customers_email_lower_idx'"
  run s2 "ALTER /* wiki_ixst_s2 */ INDEX customers_email_lower_idx ALTER COLUMN lower RESET (n_distinct)"
  run s2 "ANALYZE /* wiki_ixst_s2 */ customers"
  line s2 "B3. pg_stats n_distinct after RESET (n_distinct) and ANALYZE" \
    "SELECT /* wiki_ixst_read */ n_distinct FROM pg_stats WHERE tablename = 'customers_email_lower_idx'"
  printf '\nANALYZE customers_email_lower_idx\n' >> "$OUT/s2.txt"
  PGOPTIONS="$SESSION_OPTS" "$BIN/psql" -X -q -v ON_ERROR_STOP=1 -c "ANALYZE /* wiki_ixst_s2 */ customers_email_lower_idx" >> "$OUT/s2.txt" 2>&1
}

stage_s3() {
  say "s3: plain REINDEX against REINDEX CONCURRENTLY"
  start_server
  : > "$OUT/s3.txt"
  # Five index scans on the expression index, each in the same session.
  scan s3 "SELECT /* wiki_ixst_s3 */ count(*) FROM customers WHERE lower(email) = 'customer1@example.com';
           SELECT /* wiki_ixst_s3 */ count(*) FROM customers WHERE lower(email) = 'customer2@example.com';
           SELECT /* wiki_ixst_s3 */ count(*) FROM customers WHERE lower(email) = 'customer3@example.com';
           SELECT /* wiki_ixst_s3 */ count(*) FROM customers WHERE lower(email) = 'customer4@example.com';
           SELECT /* wiki_ixst_s3 */ count(*) FROM customers WHERE lower(email) = 'customer5@example.com'"
  state() {
    line s3 "$1 oid" "SELECT /* wiki_ixst_read */ 'customers_email_lower_idx'::regclass::oid"
    line s3 "$1 pg_statistic rows" "$(stat_rows customers_email_lower_idx)"
    line s3 "$1 attstattarget" \
      "SELECT /* wiki_ixst_read */ attstattarget FROM pg_attribute WHERE attrelid = 'customers_email_lower_idx'::regclass AND attnum = 1"
    line s3 "$1 counters" "$(counters customers_email_lower_idx)"
  }
  state "A. before REINDEX:"
  OLD=$(q "SELECT /* wiki_ixst_read */ 'customers_email_lower_idx'::regclass::oid")
  run s3 "REINDEX /* wiki_ixst_s3 */ INDEX customers_email_lower_idx"
  state "B. after plain REINDEX:"
  run s3 "REINDEX /* wiki_ixst_s3 */ INDEX CONCURRENTLY customers_email_lower_idx"
  state "C. after REINDEX CONCURRENTLY:"
  line s3 "C. pg_statistic rows still keyed by the old OID $OLD" \
    "SELECT /* wiki_ixst_read */ count(*) FROM pg_statistic WHERE starelid = $OLD"
  # Restore the statistics for later readers of this cluster.
  run s3 "ANALYZE /* wiki_ixst_s3 */ customers"
  line s3 "D. pg_statistic rows after the next ANALYZE" "$(stat_rows customers_email_lower_idx)"
}

stage_s4() {
  say "s4: idx_scan by access method and for a planner probe"
  start_server
  : > "$OUT/s4.txt"
  run s4 "DROP /* wiki_ixst_s4 */ TABLE IF EXISTS store_locations, shipments"
  run s4 "CREATE /* wiki_ixst_s4 */ EXTENSION IF NOT EXISTS bloom"
  run s4 "CREATE /* wiki_ixst_s4 */ TABLE store_locations (location_id int PRIMARY KEY, geo_point point)"
  run s4 "INSERT /* wiki_ixst_s4 */ INTO store_locations
            SELECT g, point(g % 1000, g / 1000) FROM generate_series(1, 100000) AS g"
  run s4 "CREATE /* wiki_ixst_s4 */ INDEX store_locations_geo_spgist ON store_locations USING spgist (geo_point)"
  run s4 "CREATE /* wiki_ixst_s4 */ TABLE shipments (shipment_id int, origin_code int, destination_code int)"
  run s4 "INSERT /* wiki_ixst_s4 */ INTO shipments
            SELECT g, g % 500, g % 700 FROM generate_series(1, 100000) AS g"
  run s4 "CREATE /* wiki_ixst_s4 */ INDEX shipments_codes_bloom ON shipments USING bloom (origin_code, destination_code)"
  run s4 "ANALYZE /* wiki_ixst_s4 */ store_locations; ANALYZE /* wiki_ixst_s4 */ shipments"
  scan s4 "EXPLAIN (COSTS OFF) SELECT /* wiki_ixst_s4 */ count(*) FROM store_locations WHERE geo_point <@ box '((0,0),(9,9))'"
  for i in 1 2 3; do
    scan s4 "SELECT /* wiki_ixst_s4 */ count(*) FROM store_locations WHERE geo_point <@ box '((0,0),(9,9))'"
  done
  scan s4 "EXPLAIN (COSTS OFF) SELECT /* wiki_ixst_s4 */ count(*) FROM shipments WHERE origin_code = 7 AND destination_code = 7"
  for i in 1 2 3; do
    scan s4 "SELECT /* wiki_ixst_s4 */ count(*) FROM shipments WHERE origin_code = 7 AND destination_code = 7"
  done
  for i in 1 2 3; do
    scan s4 "SELECT /* wiki_ixst_s4 */ count(*) FROM store_locations WHERE location_id = $i"
  done
  line s4 "A1. SP-GiST store_locations_geo_spgist after 3 scans" "$(counters store_locations_geo_spgist)"
  line s4 "A2. bloom shipments_codes_bloom after 3 scans" "$(counters shipments_codes_bloom)"
  line s4 "A3. B-tree store_locations_pkey after 3 scans" "$(counters store_locations_pkey)"
  # Planner end-point probe: EXPLAIN only, a constant above the histogram.
  line s4 "B1. B-tree customers_pkey before EXPLAIN" "$(counters customers_pkey)"
  printf '\nEXPLAIN SELECT * FROM customers WHERE customer_id > 999990 (not executed)\n' >> "$OUT/s4.txt"
  est "SELECT * FROM customers WHERE customer_id > 999990" > /dev/null
  line s4 "B2. B-tree customers_pkey after EXPLAIN" "$(counters customers_pkey)"
}

stage_stop() {
  say "stop"
  local problems
  stop_server
  if problems=$(teardown_problems); then die "teardown incomplete: $problems"; fi
  {
    echo "ixst summary, $(date -u +%Y-%m-%dT%H:%M:%SZ)"
    echo "pin: $(cat "$INST/.pin" 2>/dev/null)"
    echo "JOBS: $JOBS (make parallelism; used only when the build stage builds)"
    "$BIN/postgres" --version
    echo "platform: $(uname -s) $(uname -r) $(uname -m)"
    "$BIN/pg_controldata" -D "$DATA" | grep -E 'Database block size|Maximum data alignment|Data page checksum version'
    for f in s1 s2 s3 s4; do
      [ -f "$OUT/$f.txt" ] && { printf '\n---- %s\n' "$f"; cat "$OUT/$f.txt"; }
    done
    echo; echo "teardown: no postmaster.pid, no server process, no socket, pg_isready 2"
  } > "$OUT/summary.txt"
}

stage_clean() {
  say "clean"
  local problems
  stop_server
  if problems=$(teardown_problems); then die "teardown incomplete: $problems"; fi
  [ -f "$SANDBOX/$MARKER" ] || die "refusing to delete $SANDBOX: no marker"
  rm -rf "$SANDBOX"
  note "deleted $SANDBOX"
}

[ $# -gt 0 ] || set -- build cluster s1 s2 s3 s4 stop
for s in "$@"; do
  case "$s" in build|cluster|s1|s2|s3|s4|stop|clean) ;; *) die "unknown stage $s" ;; esac
done
claim
for s in "$@"; do
  "stage_$s"
  if [ "$s" = clean ]; then exit 0; fi
done
```

## Context Reviewed

- Wiki navigation: [versions](../../../versions.md), [wiki index](../../../index.md), [v12 index](../../index.md), the last 20 entries of [log](../../../log.md).
- Glossary entries reviewed: [Expression index](../../../glossary.md#expression-index), [pg_statistic](../../../glossary.md#pg_statistic), [Statistics](../../../glossary.md#statistics), [Most common values and histogram](../../../glossary.md#most-common-values-and-histogram), [Correlation](../../../glossary.md#correlation), [reltuples and relpages](../../../glossary.md#reltuples-and-relpages), [pg_class](../../../glossary.md#pg_class), [Partial index](../../../glossary.md#partial-index), [Cumulative statistics](../../../glossary.md#cumulative-statistics), [Extended statistics](../../../glossary.md#extended-statistics), [Metapage](../../../glossary.md#metapage), [B-tree](../../../glossary.md#b-tree), [GIN](../../../glossary.md#gin), [Leakproof function](../../../glossary.md#leakproof-function).
- Common concept: [Statistics Collector](../../common-concepts/statistics-collector.md) (linked, not changed).
- Related v12 pages read for consistency: [Query Planner Statistics Sources](query-planner-statistics-sources.md), [Physical Index Statistics](../indexing/physical-index-statistics-tuple-counts-and-bytes.md), [REINDEX INDEX CONCURRENTLY](../indexing/reindex-index-concurrently.md).
- Source, all at pin `45b88269a353ad93744772791feb6d01bc7e1e42` (12.2): `analyze.c` (relkind dispatch, index setup, sampling, `compute_index_stats`, `examine_attribute`, `update_attstats`, `std_typanalyze`, correlation), `selfuncs.c` (`examine_variable`, `statistic_proc_security_check`, `get_variable_numdistinct`, `var_eq_const`, histogram end points, `btcostestimate`, `gincostestimate`), `plancat.c`, `relcache.c`, `indxpath.c`, `index.c` (`ConstructTupleDescriptor`, `index_build`, `index_update_stats`, `index_concurrently_swap`, `index_drop`, `reindex_index`), `indexcmds.c`, `parse_utilcmd.c`, `parse_target.c`, `tablecmds.c`, `gram.y`, `statscmds.c`, `vacuumlazy.c`, `vacuum.c`, `nbtree.c`, `nbtpage.c`, `nbtree.h`, `ginblock.h`, `ginutil.c`, `ginvacuum.c`, `gininsert.c`, `indexam.c`, the scan-start sites of every core access method, `bufmgr.c`, `heapam_handler.c`, `pgstat.h`, `pgstat.c`, `pgstatfuncs.c`, `system_views.sql`, `acl.c`, `aclchk.c`, `guc.c`, `pg_statistic.h`, `pg_class.h`, `pg_index.h`, `selfuncs.h`.
- Docs: `catalogs.sgml` (`pg_statistic`), `ref/alter_index.sgml`, `ref/analyze.sgml`, `monitoring.sgml` (index views).
- Measurement: an isolated 12.2 server built from the pin, with the [Measurement Script](#measurement-script) filed on this page.
- Tests: `alter_table.sql`/`.out` (`SET STATISTICS` on index columns), `privileges.sql` (planner privilege check for expression-index statistics), `stats.sql` (table-level `idx_scan` sums). No regression test reads an index's rows from `pg_statistic` or `pg_stats`.
- Build and generated files: none of these statistics needs a generated header beyond the catalog headers; `pg_statistic` and `pg_class` row layouts come from `pg_statistic.h` and `pg_class.h` through the normal catalog build.

## Evidence Map

| Claim | Evidence |
|---|---|
| Expression columns get `pg_statistic` rows keyed by index OID; plain columns do not | [analyze.c:429-467](../../../../raw/postgres-12/src/backend/commands/analyze.c#L429-L467), [analyze.c:1452-1454](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1452-L1454), [catalogs.sgml:6346-6354](../../../../raw/postgres-12/doc/src/sgml/catalogs.sgml#L6346-L6354) |
| A column list in `ANALYZE` skips index expressions | [analyze.c:439](../../../../raw/postgres-12/src/backend/commands/analyze.c#L439) |
| Expression type, collation and target rules | [analyze.c:891-926](../../../../raw/postgres-12/src/backend/commands/analyze.c#L891-L926), [analyze.c:1656-1700](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1656-L1700) |
| Partial index: predicate filtering and `tupleFract` | [analyze.c:771-822](../../../../raw/postgres-12/src/backend/commands/analyze.c#L771-L822) |
| Index `pg_class` writers | [index.c:2977-2986](../../../../raw/postgres-12/src/backend/catalog/index.c#L2977-L2986), [vacuumlazy.c#lazy_cleanup_index](../../../../raw/postgres-12/src/backend/access/heap/vacuumlazy.c#L1775-L1815), [analyze.c:607-628](../../../../raw/postgres-12/src/backend/commands/analyze.c#L607-L628) |
| Planner sizes only partial indexes from `pg_class` | [plancat.c:388-404](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L388-L404) |
| Expression match, partial exclusion, hook, privilege check | [selfuncs.c:4524-4697](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4524-L4697) |
| `pg_stats` hides index rows from non-owners | [system_views.sql#pg_stats](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L189-L251), [acl.c#column_privilege_check](../../../../raw/postgres-12/src/backend/utils/adt/acl.c#L2465-L2515), [aclchk.c:1827-1833](../../../../raw/postgres-12/src/backend/catalog/aclchk.c#L1827-L1833), [aclchk.c:3884-3905](../../../../raw/postgres-12/src/backend/catalog/aclchk.c#L3884-L3905), [index.c:954](../../../../raw/postgres-12/src/backend/catalog/index.c#L954) |
| B-tree and BRIN correlation from expression columns, no partial test | [selfuncs.c:6118-6213](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L6118-L6213), [selfuncs.c:7088-7131](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L7088-L7131) |
| Default 1/200 without statistics; unique-index shortcut | [selfuncs.c:317-327](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L317-L327), [selfuncs.c:417-425](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L417-L425), [selfuncs.c#get_variable_numdistinct](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4997-L5117), [selfuncs.h:45](../../../../raw/postgres-12/src/include/utils/selfuncs.h#L45) |
| No expressions in `CREATE STATISTICS` | [statscmds.c:190-207](../../../../raw/postgres-12/src/backend/commands/statscmds.c#L190-L207) |
| `SET STATISTICS` only on expression key columns | [tablecmds.c#ATExecSetStatistics](../../../../raw/postgres-12/src/backend/commands/tablecmds.c#L6787-L6868), [alter_table.out:99-121](../../../../raw/postgres-12/src/test/regress/expected/alter_table.out#L99-L121) |
| Metapage statistics (B-tree, GIN) and their readers | [nbtree.h#BTMetaPageData](../../../../raw/postgres-12/src/include/access/nbtree.h#L97-L110), [nbtpage.c#_bt_getrootheight](../../../../raw/postgres-12/src/backend/access/nbtree/nbtpage.c#L575-L626), [nbtree.c#_bt_vacuum_needs_cleanup](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L788-L845), [ginblock.h:76-82](../../../../raw/postgres-12/src/include/access/ginblock.h#L76-L82), [selfuncs.c:6699-6740](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L6699-L6740) |
| Usage counters and their increment sites | [pgstat.h:1369-1393](../../../../raw/postgres-12/src/include/pgstat.h#L1369-L1393), [indexam.c:541](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L541), [indexam.c:569-576](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L569-L576), [indexam.c:667](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L667), [bufmgr.c:664-668](../../../../raw/postgres-12/src/backend/storage/buffer/bufmgr.c#L664-L668), [system_views.sql:658-698](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L658-L698) |
| `REINDEX CONCURRENTLY` keeps counters, loses expression rows and target | [index.c:1682-1705](../../../../raw/postgres-12/src/backend/catalog/index.c#L1682-L1705), [index.c:2230-2236](../../../../raw/postgres-12/src/backend/catalog/index.c#L2230-L2236), [index.c:310](../../../../raw/postgres-12/src/backend/catalog/index.c#L310), [indexcmds.c:3310-3328](../../../../raw/postgres-12/src/backend/commands/indexcmds.c#L3310-L3328) |
| Measured: no row before `ANALYZE` or with a column list, a row keyed by the index after it, estimates 5000 / 20 / 1, `pg_stats` hidden from `clerk`, `REINDEX CONCURRENTLY` losing the row and target, `idx_scan=0` for SP-GiST and bloom, and the `EXPLAIN` probe counted | [Measured results](#measured-results), [Measurement Script](#measurement-script) |

## Open Questions

- **Undocumented `n_distinct` on index columns.** The grammar and `ATExecSetOptions()` accept `ALTER INDEX ... ALTER COLUMN name SET (n_distinct = ...)`, and `compute_index_stats()` applies it, but `ref/alter_index.sgml` lists only `SET STATISTICS` for index columns ([gram.y:2152](../../../../raw/postgres-12/src/backend/parser/gram.y#L2152), [tablecmds.c:3970-3972](../../../../raw/postgres-12/src/backend/commands/tablecmds.c#L3970-L3972), [analyze.c:830-851](../../../../raw/postgres-12/src/backend/commands/analyze.c#L830-L851), [ref/alter_index.sgml:138-155](../../../../raw/postgres-12/doc/src/sgml/ref/alter_index.sgml#L138-L155)). Source wins: the option works, and the measurement read `n_distinct` 1234 after setting it (B2 in [Measured results](#measured-results)). Whether the docs omit it on purpose is not established.
- **`idx_scan` for SP-GiST and bloom.** `monitoring.sgml` defines `idx_scan` as "Number of index scans initiated on this index" with no exception ([monitoring.sgml:2884-2888](../../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L2884-L2888)). The pinned SP-GiST and `contrib/bloom` code has no `pgstat_count_index_scan()` call, and the measurement read `idx_scan=0` for both after three bitmap scans each, while `idx_tup_read` rose ([Measured results](#measured-results)). Source and measurement agree; the documentation omits the exception. Plain index scans on SP-GiST were not measured, but they go through the same access-method code, which has no counting call.
- **`REINDEX CONCURRENTLY` and attribute options.** The page shows that the new index's `attstattarget` starts at `-1`. It does not establish whether an `n_distinct` option on the old index's column survives, because the copy path for `pg_attribute.attoptions` was not traced.
- **Comment against code in `update_attstats()`.** Its header comment says "The pg_class values are updated by VACUUM, not here", while `do_analyze_rel()` does update the table's and indexes' `pg_class` values ([analyze.c:1394-1400](../../../../raw/postgres-12/src/backend/commands/analyze.c#L1394-L1400), [analyze.c:589-628](../../../../raw/postgres-12/src/backend/commands/analyze.c#L589-L628)). The comment is about `update_attstats()` itself, which indeed does not touch `pg_class`, so this is wording, not a behavior conflict.
- **What stays source-only.** The measurement covered the claims listed under [Measured results](#measured-results). These remain unmeasured: the planner's partial-index exclusion in `examine_variable()`, the B-tree and BRIN correlation lookups, the `VACUUM` and B-tree cleanup behavior of index `pg_class` values, the GIN metapage figures, the partitioned-index rows, and the leakproof fallback when `acl_ok` is false.

## Source References

- [analyze.c](../../../../raw/postgres-12/src/backend/commands/analyze.c#L196-L974)
- [selfuncs.c#examine_variable](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L4400-L4697)
- [selfuncs.c#btcostestimate](../../../../raw/postgres-12/src/backend/utils/adt/selfuncs.c#L6114-L6213)
- [plancat.c#get_relation_info](../../../../raw/postgres-12/src/backend/optimizer/util/plancat.c#L153-L418)
- [index.c](../../../../raw/postgres-12/src/backend/catalog/index.c#L2655-L2785)
- [vacuumlazy.c#lazy_cleanup_index](../../../../raw/postgres-12/src/backend/access/heap/vacuumlazy.c#L1775-L1830)
- [nbtree.c](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L788-L942)
- [tablecmds.c#ATExecSetStatistics](../../../../raw/postgres-12/src/backend/commands/tablecmds.c#L6787-L6868)
- [system_views.sql](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L189-L251)
- [indexam.c](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L520-L670)
- [pgstat.h](../../../../raw/postgres-12/src/include/pgstat.h#L1369-L1393)
- [catalogs.sgml#catalog-pg-statistic](../../../../raw/postgres-12/doc/src/sgml/catalogs.sgml#L6320-L6354)
- [ref/alter_index.sgml](../../../../raw/postgres-12/doc/src/sgml/ref/alter_index.sgml#L138-L155)
- [monitoring.sgml#pg-stat-all-indexes-view](../../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L2847-L2939)

## Navigation

- [v12/index](../../index.md)
- [wiki index](../../../index.md)
- [versions](../../../versions.md)
- [Wiki Glossary (unverified)](../../../glossary.md)
- [Statistics Collector (unverified)](../../common-concepts/statistics-collector.md)
- [Query Planner Statistics Sources in PostgreSQL 12 (unverified)](query-planner-statistics-sources.md)
