---
type: question
version: 12
pinned_commit: 45b88269a353ad93744772791feb6d01bc7e1e42
verified: false
verified_by_agent: not yet
---

# How n_mod_since_analyze Is Updated and Triggers Auto-Analyze, and Whether It Can Be Set by Hand, in PostgreSQL 12 (unverified)

## Contents

- [Question](#question)
- [Answer](#answer)
  - [Short answer](#short-answer)
  - [Mental model](#mental-model)
  - [Logic map](#logic-map)
  - [Stage 1: the backend counts committed row changes](#stage-1-the-backend-counts-committed-row-changes)
  - [Stage 2: the backend sends its counts to the statistics collector](#stage-2-the-backend-sends-its-counts-to-the-statistics-collector)
  - [Stage 3: the collector adds the counts to the table entry](#stage-3-the-collector-adds-the-counts-to-the-table-entry)
  - [Stage 4: an autovacuum worker compares the counter with the threshold](#stage-4-an-autovacuum-worker-compares-the-counter-with-the-threshold)
  - [Stage 5: ANALYZE resets the counter](#stage-5-analyze-resets-the-counter)
  - [Worked example: the default threshold](#worked-example-the-default-threshold)
  - [Measured results](#measured-results)
  - [Branches and exceptional cases](#branches-and-exceptional-cases)
  - [Lifecycle events](#lifecycle-events)
  - [Can n_mod_since_analyze be set by hand?](#can-n_mod_since_analyze-be-set-by-hand)
  - [What to do instead](#what-to-do-instead)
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

In PostgreSQL 12: how is n_mod_since_analyze updated, and how does it trigger auto analyze? Can n_mod_since_analyze be manually updated to trigger an auto analyze?

## Answer

### Short answer

- **How it is updated.** While `track_counts` is on (the default) and the backend has a socket to the collector, every `INSERT`, `UPDATE` and `DELETE` on a heap table is counted in the session's own memory ([pgstat.c#pgstat_initstats](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1751-L1784)). At commit, the session adds those counts to the table's local `t_changed_tuples`. When the session next goes idle, and at most once every 500 ms, it sends them to the **statistics collector** process over a UDP socket. The collector adds the number to the table's `changes_since_analyze`. `n_mod_since_analyze` in [`pg_stat_all_tables`](../../../glossary.md#pg_stat_all_tables) is that collector field ([pgstat.c#AtEOXact_PgStat](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2138-L2158), [pgstat.c#pgstat_report_stat](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L813-L914), [pgstat.c:5986](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5986), [system_views.sql:568](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L568), [pgstatfuncs.c#pg_stat_get_mod_since_analyze](../../../../raw/postgres-12/src/backend/utils/adt/pgstatfuncs.c#L184-L196)).
- **How it triggers auto-analyze.** An [autovacuum](../../../glossary.md#autovacuum) worker reads the counter and analyzes the table when `changes_since_analyze > autovacuum_analyze_threshold + autovacuum_analyze_scale_factor * pg_class.reltuples`. The defaults are 50 and 0.1. The test applies only to an ordinary table or materialized view that is not temporary, whose `autovacuum_enabled` storage parameter is not false (unless the table is at wraparound risk), and that has a collector entry, and only while the `autovacuum` and `track_counts` settings are both on ([autovacuum.c:2065-2091](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2065-L2091), [autovacuum.c:3046-3051](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3046-L3051), [autovacuum.c#AutoVacuumingActive](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3207-L3212)); see [Branches and exceptional cases](#branches-and-exceptional-cases). A complete `ANALYZE` then sets the counter back to 0 ([autovacuum.c:3060-3080](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3060-L3080), [guc.c#autovacuum_analyze_threshold](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2957-L2964), [guc.c#autovacuum_analyze_scale_factor](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3404-L3411), [pgstat.c#pgstat_recv_analyze](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6255-L6261)).
- **Can it be set by hand? No.** PostgreSQL 12 has no SQL function, command, catalog column or setting that writes the counter. The SQL surface offers only a reader, `pg_stat_get_mod_since_analyze()`, and reset functions. A reset makes things worse: it deletes the table's statistics entry, and autovacuum never analyzes a table that has no entry ([pg_proc.dat:5063-5067](../../../../raw/postgres-12/src/include/catalog/pg_proc.dat#L5063-L5067), [pgstat.c#pgstat_recv_resetsinglecounter](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6159-L6178), [autovacuum.c:3082-3091](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3082-L3091)).
- **What to do instead.** Run `ANALYZE` yourself, which is the same code an autovacuum worker runs. Or lower the threshold for one table with the `autovacuum_analyze_threshold` and `autovacuum_analyze_scale_factor` [storage parameters](../../../glossary.md#storage-parameter), so the counter already crosses it. See [What to do instead](#what-to-do-instead).

The explanation comes from the pinned source. An isolated 12.2 server built from the pin then confirmed each main claim; see [Measured results](#measured-results) and the [Measurement Script](#measurement-script). The measurement is evidence of what the built server did, while the source citations explain why.

### Mental model

PostgreSQL 12 keeps activity counters in a separate **statistics collector** process, not in shared memory; the [Statistics Collector](../../common-concepts/statistics-collector.md) concept page explains it in depth. Backends send it messages; it keeps the totals in memory and writes them to stats files; other processes read those files ([Cumulative statistics](../../../glossary.md#cumulative-statistics), [Shared-memory statistics](../../../glossary.md#shared-memory-statistics), [pgstat.c:1-17](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1-L17)). The counter therefore passes through four stores before autovacuum sees it.

| Value | Meaning | Where it lives | Live or stored | Later use |
|---|---|---|---|---|
| `trans->tuples_inserted`, `tuples_updated`, `tuples_deleted` | Rows this (sub)transaction inserted, updated or deleted in one table | Backend memory, one `PgStat_TableXactStatus` per table and nesting level ([pgstat.c#pgstat_count_heap_insert](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1948-L1963)) | Live, private to the session | Folded into `t_changed_tuples` at top-level commit |
| `t_counts.t_changed_tuples` | Committed changes not yet sent | Backend memory, `PgStat_TableCounts` ([pgstat.h#PgStat_TableCounts](../../../../raw/postgres-12/src/include/pgstat.h#L98-L117)) | Live, private to the session | Sent in a tabstat message, then zeroed |
| `changes_since_analyze` | Changes received since the last complete analyze | Collector memory, `PgStat_StatTabEntry` ([pgstat.h#PgStat_StatTabEntry](../../../../raw/postgres-12/src/include/pgstat.h#L633-L662)) | Live in the collector | Written to the stats file; shown as `n_mod_since_analyze` |
| Stats file snapshot | A copy of the collector's tables | Files the collector writes; each reader caches one copy until its transaction ends ([pgstat.c:5636-5640](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5636-L5640)) | Stored; can be up to about 500 ms old for a normal backend, about 10 ms for an autovacuum worker ([pgstat.c:5682-5705](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5682-L5705)) | Read by `pg_stat_*` views and by autovacuum |
| `pg_class.reltuples` | Estimated row count written by the last `VACUUM`, `ANALYZE` or some DDL | Catalog ([reltuples and relpages](../../../glossary.md#reltuples-and-relpages)) | Stored; stale once the table has changed since that write | Scales the analyze threshold |
| `autovacuum_analyze_threshold`, `autovacuum_analyze_scale_factor` | Base and scale of the threshold | [GUC](../../../glossary.md#guc), unless the table's storage parameter of the same name is set | Configuration | The threshold formula |

Two values have similar names and different origins. `n_mod_since_analyze` is a running count of row *changes*, from the collector. `reltuples` is a row *count* estimate, from the catalog. The threshold mixes the two: the counter must grow past a fraction of a stored, possibly stale, table size.

### Logic map

The update path is a linear chain. The trigger is a decision tree.

**Update path (numbered steps):**

1. A heap `INSERT`, `UPDATE` or `DELETE` succeeds, and `pgstat_count_heap_*()` adds one to the current (sub)transaction's counts for that table ([heapam.c:2029](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L2029), [heapam.c:2830](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L2830), [heapam.c:3746](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L3746)).
2. At top-level **commit**, `AtEOXact_PgStat()` adds inserted + updated + deleted to `t_changed_tuples`. At **abort** it adds nothing to it ([pgstat.c:2138-2165](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2138-L2165)).
3. When the session goes idle, `pgstat_report_stat(false)` sends the non-zero table counts to the collector, unless it already sent within the last 500 ms ([postgres.c:4168](../../../../raw/postgres-12/src/backend/tcop/postgres.c#L4168), [pgstat.c:831-838](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L831-L838)).
4. The collector's `pgstat_recv_tabstat()` adds `t_changed_tuples` to `changes_since_analyze`, or creates the entry with that value ([pgstat.c:5953](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5953), [pgstat.c:5986](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5986)).
5. When a reader asks for fresher data, the collector writes the stats file. The reader sees the new value in its next snapshot ([pgstat.c:4506-4507](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4506-L4507), [pgstat.c#backend_read_statsfile](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5642-L5766)).

**Trigger decision (autovacuum worker, per table):**

```text
relkind is 'r' or 'm', and the table is not temporary?            (autovacuum.c:2065-2091)
 ├─ no  ─> never auto-analyzed (TOAST: vacuum only; 'p', temp: skipped)
 └─ yes ─> autovacuum_enabled storage parameter false, and no wraparound risk?   (3046-3051)
            ├─ yes ─> no analyze
            └─ no  ─> collector has an entry for the table, and autovacuum and track_counts are on?   (3060)
                       ├─ no  ─> no analyze (doanalyze = false)                  (3082-3091)
                       └─ yes ─> anlthresh = base + scale * reltuples            (3067)
                                  changes_since_analyze > anlthresh?             (3080)
                                   ├─ no  ─> no analyze this round
                                   └─ yes ─> table goes on the worker's list;
                                             recheck with fresh stats             (2789-2827)
                                             ├─ still over ─> vacuum() with VACOPT_ANALYZE,
                                             │                skip if the lock is busy  (2888-2891, 3117)
                                             └─ not over  ─> skipped
```

Key to the citations in the diagram: all line numbers are in [autovacuum.c](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2065-L2091). The relkind and temp-table filter is [autovacuum.c:2065-2091](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2065-L2091); the TOAST pass that ignores analyze is [autovacuum.c:2188-2190](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2188-L2190); the disabled-table exit is [autovacuum.c:3046-3051](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3046-L3051); the threshold branch is [autovacuum.c:3060-3091](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3060-L3091); the recheck is [autovacuum.c:2789-2827](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2789-L2827); the options and the call are [autovacuum.c:2888-2891](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2888-L2891) and [autovacuum.c:3117](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3117).

### Stage 1: the backend counts committed row changes

**Input:** a heap row operation. **Output:** a per-transaction count.

Counting happens only for a relation whose [relcache](../../../glossary.md#relcache) entry has a `pgstat_info` link. `pgstat_initstats()` sets that link for tables, materialized views, indexes, [TOAST](../../../glossary.md#toast) tables and sequences. It leaves it NULL for a partitioned table, which has no storage. It also leaves it NULL for every relation when `track_counts` is off, or when the backend has no socket to the collector (`pgStatSock` is `PGINVALID_SOCKET`) ([pgstat.c#pgstat_initstats](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1751-L1784)).

The heap access method then counts each successful row operation:

| Operation | Counter call | Source |
|---|---|---|
| `INSERT`, including each row of an `INSERT ... ON CONFLICT` speculative insertion | `pgstat_count_heap_insert(rel, 1)` | [heapam.c:2028-2029](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L2028-L2029) |
| `COPY` and other multi-row inserts | `pgstat_count_heap_insert(rel, ntuples)` | [heapam.c:2371](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L2371) |
| `DELETE` | `pgstat_count_heap_delete(rel)` | [heapam.c:2830](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L2830) |
| `UPDATE`, [HOT](../../../glossary.md#hot) or not | `pgstat_count_heap_update(rel, hot)` | [heapam.c:3746](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L3746) |
| A [speculative insertion](../../../glossary.md#speculative-insertion) killed after a conflict | `pgstat_count_heap_delete(rel)`, so the row counts as one insert plus one delete | [heapam.c:5687-5688](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L5687-L5688) |

Each call adds to `trans->tuples_*` at the current nesting level, not straight into the table's totals. That is because the change may still roll back ([pgstat.c#pgstat_count_heap_insert](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1948-L1963), [pgstat.c#pgstat_count_heap_update](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1969-L1988), [pgstat.c#pgstat_count_heap_delete](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1994-L2009)). An `UPDATE` that writes the same values is still an update and still counts, because the count sits on the heap update path and does not compare values.

**Transaction end decides what counts.** At top-level commit, `AtEOXact_PgStat()` adds `tuples_inserted + tuples_updated + tuples_deleted` to `t_changed_tuples`. The comment states the rule: "insert, update, delete each count as one change event". At abort, it adds nothing, because "an aborted xact generates no changed_tuple events" ([pgstat.c:2134-2165](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2134-L2165)). A rolled-back [subtransaction](../../../glossary.md#subtransaction) behaves like an abort: its counts reach the attempted-operation counters and the [dead tuple](../../../glossary.md#dead-tuple) count `n_dead_tup`, never `t_changed_tuples` ([pgstat.c:2247-2264](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2247-L2264)). A [prepared transaction](../../../glossary.md#two-phase-commit) contributes its counts on `COMMIT PREPARED` and nothing on `ROLLBACK PREPARED` ([pgstat.c#pgstat_twophase_postcommit](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2362-L2389), [pgstat.c#pgstat_twophase_postabort](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2398-L2419)).

### Stage 2: the backend sends its counts to the statistics collector

**Input:** committed counts in `t_counts`. **Output:** a UDP message.

`pgstat_report_stat()` runs only outside a transaction. A normal backend calls it with `force = false` just before it reports idle to the client ([pgstat.c:803-812](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L803-L812), [postgres.c:4168](../../../../raw/postgres-12/src/backend/tcop/postgres.c#L4168)). If less than `PGSTAT_STAT_INTERVAL`, 500 ms, has passed since its last send, it returns without sending, and the counts wait in the backend ([pgstat.c:77](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L77), [pgstat.c:831-838](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L831-L838)). Otherwise it copies every non-zero table entry into tabstat messages, sends them, and zeroes its local entries ([pgstat.c#pgstat_report_stat](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L813-L914)).

Two consequences follow:

- **Waiting counts can stay unsent for a long time.** The core backend calls `pgstat_report_stat()` from the idle point of `PostgresMain()`, from the logical replication apply and table-sync workers, and with `force = true` from the backend exit hook ([postgres.c:4168](../../../../raw/postgres-12/src/backend/tcop/postgres.c#L4168), [worker.c:492](../../../../raw/postgres-12/src/backend/replication/logical/worker.c#L492), [tablesync.c:131](../../../../raw/postgres-12/src/backend/replication/logical/tablesync.c#L131), [tablesync.c:528](../../../../raw/postgres-12/src/backend/replication/logical/tablesync.c#L528), [tablesync.c:868](../../../../raw/postgres-12/src/backend/replication/logical/tablesync.c#L868), [pgstat.c#pgstat_beshutdown_hook](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L3083-L3094)). Outside core, the `worker_spi` test module calls it after each of its transactions ([worker_spi.c:293-294](../../../../raw/postgres-12/src/test/modules/worker_spi/worker_spi.c#L293-L294)); any other background worker that changes rows must call it itself, or its counts wait until it exits. There is no idle timer. So a session that commits within 500 ms of its previous send and then sits idle keeps those counts until it finishes another transaction or disconnects.
- **Messages can be lost.** `pgstat_send()` retries only on `EINTR` and ignores every other send failure ([pgstat.c#pgstat_send](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4341-L4360)). So a lost tabstat message also loses its `t_changed_tuples`. The documentation states the loss only for the dead-tuple count, which travels in the same messages: it calls that count "semi-accurate" because "some information might be lost under heavy load" ([maintenance.sgml:779-784](../../../../raw/postgres-12/doc/src/sgml/maintenance.sgml#L779-L784)).

### Stage 3: the collector adds the counts to the table entry

**Input:** a tabstat message. **Output:** a new `changes_since_analyze`.

`pgstat_recv_tabstat()` looks up the table in the database's hash. If the entry is new, it sets `changes_since_analyze` to the message's `t_changed_tuples`. Otherwise it adds the value ([pgstat.c:5938-5953](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5938-L5953), [pgstat.c:5986](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5986)). Note what it does not do: a committed `TRUNCATE` resets `n_live_tup` and `n_dead_tup` here, but leaves `changes_since_analyze` alone ([pgstat.c:5979-5986](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5979-L5986)).

The SQL function `pg_stat_get_mod_since_analyze(oid)` reads this field from the caller's stats snapshot and returns 0 when the table has no entry. The view column `n_mod_since_analyze` is that function ([pgstatfuncs.c#pg_stat_get_mod_since_analyze](../../../../raw/postgres-12/src/backend/utils/adt/pgstatfuncs.c#L184-L196), [system_views.sql:568](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L568)). So **0 in the view can mean two different states**: an entry whose counter is 0, or no entry at all. Autovacuum treats them differently; see Stage 4.

Because the snapshot is cached until the reader's transaction ends, repeating the query inside one transaction shows the same value ([pgstat.c:5636-5640](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5636-L5640)).

### Stage 4: an autovacuum worker compares the counter with the threshold

**Input:** the worker's stats snapshot and `pg_class`. **Output:** analyze, or not.

The launcher starts workers for each database in turn, aiming at one worker per database every `autovacuum_naptime` seconds; the default is 60 ([maintenance.sgml:731-748](../../../../raw/postgres-12/doc/src/sgml/maintenance.sgml#L731-L748), [guc.c#autovacuum_naptime](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2938-L2946)). A worker scans `pg_class`. For each table or materialized view, it reads the reloptions and the collector entry, then calls `relation_needs_vacanalyze()` ([autovacuum.c:2065-2093](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2065-L2093), [autovacuum.c:2095-2102](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2095-L2102)).

That function first picks the threshold inputs. A table's storage parameter wins when it is set (its stored value is `>= 0`); otherwise the GUC applies ([autovacuum.c:3010-3016](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3010-L3016)). The two storage parameters default to -1, meaning "use the GUC" ([reloptions.c:226-234](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L226-L234), [reloptions.c:378-386](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L378-L386)).

Then it decides:

```text
anltuples  = changes_since_analyze                       (from the collector)
anlthresh  = anl_base_thresh + anl_scale_factor * reltuples  (reltuples from pg_class)
doanalyze  = anltuples > anlthresh                        (strictly greater)
```

The worker holds both sides of the comparison in `float4`: `anltuples` and `anlthresh` are declared `float4`, so the 64-bit counter is converted on assignment ([autovacuum.c:2979-2984](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2979-L2984), [autovacuum.c:3064-3067](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3064-L3067)). A `float4` represents every integer only up to 2^24 = 16,777,216. Above that, the counter and the threshold are both rounded before the comparison, so a counter that exceeds the threshold by a few changes can compare as equal and not trigger yet.

The decision runs only when the table has a collector entry and `AutoVacuumingActive()` is true, which needs both `autovacuum` and `track_counts` on ([autovacuum.c:3060-3080](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3060-L3080), [autovacuum.c#AutoVacuumingActive](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3207-L3212)). Without an entry, `doanalyze` is false ([autovacuum.c:3082-3091](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3082-L3091)). `pg_statistic` itself is never analyzed ([autovacuum.c:3094-3095](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3094-L3095)).

A table that passes goes on the worker's list. Before it processes the table, the worker discards its stats snapshot, re-reads the `pg_class` row and the collector entry, and runs the same test again, because another worker may have processed the table meanwhile ([autovacuum.c:2395-2414](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2395-L2414), [autovacuum.c:2789-2827](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2789-L2827)). If it still passes, the worker calls `vacuum()` with `VACOPT_ANALYZE`. Unless the table is at [wraparound](../../../glossary.md#wraparound) risk, it also sets `VACOPT_SKIP_LOCKED`, so a table whose lock is held is skipped for this round instead of waited for ([autovacuum.c:2888-2891](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2888-L2891), [autovacuum.c:3117](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3117), [vacuum.c:576-584](../../../../raw/postgres-12/src/backend/commands/vacuum.c#L576-L584), [vacuum.c:638-649](../../../../raw/postgres-12/src/backend/commands/vacuum.c#L638-L649)). A skipped table keeps its counter, so the next round tries again.

### Stage 5: ANALYZE resets the counter

**Input:** a finished `ANALYZE` of the table's own rows. **Output:** `changes_since_analyze = 0`.

`do_analyze_rel()` ends by calling `pgstat_report_analyze(onerel, totalrows, totaldeadrows, va_cols == NIL)`. The last argument asks the collector to reset the counter only when every column was analyzed. The comment explains why: after a column-list `ANALYZE`, "there is still work for auto-analyze to do" ([analyze.c:632-640](../../../../raw/postgres-12/src/backend/commands/analyze.c#L632-L640)). The inheritance pass (`inh = true`) sends nothing ([analyze.c:637-638](../../../../raw/postgres-12/src/backend/commands/analyze.c#L637-L638)).

The collector's `pgstat_recv_analyze()` sets `changes_since_analyze` to 0 when asked. It also updates `last_analyze` or `last_autoanalyze`, depending on whether the sender was an autovacuum worker ([pgstat.c#pgstat_recv_analyze](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6240-L6273), [pgstat.c:1476](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1476)). The reset is a plain assignment, so it also wipes changes that other sessions committed while the `ANALYZE` was sampling. The source says so: "This forgets any changes that were committed while the ANALYZE was in progress" ([pgstat.c:6255-6261](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6255-L6261)). Changes still waiting in other backends (Stage 2) arrive after the reset and count toward the next analyze.

A manual `ANALYZE`, a `VACUUM ANALYZE` and an autovacuum analyze all reach this same `do_analyze_rel()` call, so all of them reset the counter. A plain `VACUUM` does not: `pgstat_recv_vacuum()` writes only the live and dead tuple counts and the vacuum timestamps ([pgstat.c#pgstat_recv_vacuum](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6206-L6231)).

### Worked example: the default threshold

This is a calculation from the source formula, not a measurement. Take a table `orders` whose `pg_class.reltuples` is 1,000,000, with no storage parameters set.

| Input | Value | Source |
|---|---|---|
| `autovacuum_analyze_threshold` | 50 (boot value) | [guc.c#autovacuum_analyze_threshold](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2957-L2964) |
| `autovacuum_analyze_scale_factor` | 0.1 (boot value) | [guc.c#autovacuum_analyze_scale_factor](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3404-L3411) |
| `reltuples` | 1,000,000 (assumed for the example) | — |

1. `anlthresh = 50 + 0.1 * 1,000,000 = 100,050` ([autovacuum.c:3067](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3067)).
2. The test is strictly greater, so `n_mod_since_analyze` must reach **100,051** ([autovacuum.c:3080](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3080)).
3. Each committed inserted, updated or deleted row adds 1. So 100,051 single-row updates, or one `UPDATE` touching 100,051 rows, crosses it once the counts reach the collector.
4. The next worker visit to the database, about `autovacuum_naptime` later if workers are free, sees the crossing and analyzes `orders`.

With `autovacuum_analyze_threshold = 0` and `autovacuum_analyze_scale_factor = 0` set on `orders`, `anlthresh` is 0 and **one** committed change is enough. With no change at all, the counter is 0, and `0 > 0` is false, so even a zero threshold does not trigger an analyze.

### Measured results

These numbers come from the [Measurement Script](#measurement-script), last run on 2026-12-15 against a 12.2 server built from the pin. The script generates the fixture tables `orders`, `order_imports`, `payments` and `invoices`; the names describe their role, not real data. Each statement runs in its own `psql` session, so its counts are sent when the session exits, and each reading opens a fresh session one second later. The script ran the counting stages with autovacuum off and the trigger stage with a 1 s `autovacuum_naptime`; [Non-default settings in the measurement](#non-default-settings-in-the-measurement) says which results depend on that.

**Counting (stage `s1`, autovacuum off).** Every row matches Stage 1:

| Step on `orders` | `n_mod_since_analyze` | `n_dead_tup` | What it shows |
|---|---|---|---|
| `INSERT` 1,000 rows, committed | 1,000 | 0 | Each inserted row counts 1 |
| `UPDATE orders SET status = status WHERE order_id <= 200` | 1,200 | 200 | A same-value update still counts |
| `DELETE` 100 rows | 1,300 | 300 | Each deleted row counts 1 |
| `INSERT` 500 rows, then `ROLLBACK` | 1,300 | 800 | A rollback adds nothing to the counter, though its rows become dead |
| `SAVEPOINT`, `INSERT` 40, `ROLLBACK TO SAVEPOINT`, `INSERT` 7, `COMMIT` | 1,307 | 840 | Only the 7 committed rows count |

On `order_imports`, a committed `INSERT` of 100 rows gave 100. Then one transaction ran `INSERT` 30, `TRUNCATE`, `INSERT` 5, `COMMIT`. That gave `n_mod_since_analyze` 105 and `n_live_tup` 5. So the 30 rows before the `TRUNCATE` were not counted, and the committed `TRUNCATE` reset `n_live_tup` but not the counter.

**An idle session holds its counts (stage `s2`).** Session A stayed connected and ran two autocommit `INSERT`s back to back, of 10 and then 20 rows. Readings in other sessions:

| Moment | `n_mod_since_analyze` |
|---|---|
| Before | 1,307 |
| A idle for 3 s | 1,317 |
| A idle for 9 s | 1,317 |
| A disconnected | 1,337 |

The first commit was sent when A went idle. The second came within 500 ms of that send, so it stayed in A until A exited, as [Stage 2](#stage-2-the-backend-sends-its-counts-to-the-statistics-collector) predicts.

**Resets (stage `s3`).** Starting from 1,337 on `orders`:

| Step | `n_mod_since_analyze` | Other counters |
|---|---|---|
| `ANALYZE orders (status)` | 1,337 | `analyze_count` 1, `reltuples` 937 |
| `ANALYZE orders` | 0 | `analyze_count` 2 |
| `UPDATE` 50 rows | 50 | `n_dead_tup` 890 |
| `VACUUM orders` | 50 | `n_dead_tup` 0 |
| `pg_stat_reset_single_table_counters('orders'::regclass)` | 0 | `n_live_tup` 0 and `analyze_count` 0 although the table holds 937 rows: the whole entry is gone |

**Auto-analyze (stage `s4`, autovacuum on, naptime 1 s).** Readings and waits:

| Leg | Table and threshold | Changes | Auto-analyze? |
|---|---|---|---|
| A1 | `payments`, defaults, `reltuples` 0: 50 + 0.1 × 0 = 50 | 1,000 inserts | Yes, after 1 s; counter back to 0, `reltuples` 1,000 |
| A2 | `payments`, defaults: 50 + 0.1 × 1,000 = 150 | 150 | No, within 6 s; counter 150 |
| A3 | same | 151 | Yes, after 1 s in the first two runs and 2 s in the last two |
| B1 | `invoices`, storage parameters 100 + 0 × `reltuples` | 100 | No, within 6 s; counter 100 |
| B2 | same | 101 | Yes, after 2 s in all four runs |
| C1 | `invoices` with `autovacuum_enabled = false` | 150 | No, within 6 s; counter 150 |
| C2 | then `pg_stat_reset_single_table_counters` | — | Counter 0, entry gone |
| C3 | then `autovacuum_enabled = true` | — | No, within 6 s |

A2/A3 and B1/B2 show the strict `>` at the exact threshold, for both the default GUCs and per-table storage parameters. C1 shows the disabled-table exit. C3 shows that after a reset the lost changes never trigger an analyze. The server log has three `automatic analyze of table` lines, two for `payments` and one for `invoices`, which match A1, A3 and B2.

In C1, `n_dead_tup` reads 66, not 150. That is because heap pruning during the updates reclaimed dead versions and reported them, which lowers `n_dead_tup` ([pruneheap.c:297-302](../../../../raw/postgres-12/src/backend/access/heap/pruneheap.c#L297-L302)). It does not affect `n_mod_since_analyze`.

### Branches and exceptional cases

| Condition or state | Behavior | Consequence |
|---|---|---|
| Transaction or subtransaction rolls back | Its counts never reach `t_changed_tuples` ([pgstat.c:2160-2163](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2160-L2163), [pgstat.c:2247-2264](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2247-L2264)) | Aborted work does not push toward auto-analyze, though it adds dead tuples |
| `TRUNCATE` in the same transaction as earlier DML | The pending insert/update/delete counts at that level are zeroed, and restored if the truncate rolls back ([pgstat.c#pgstat_count_truncate](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2049-L2067), [tablecmds.c:1843](../../../../raw/postgres-12/src/backend/commands/tablecmds.c#L1843)) | Changes made before the truncate in that transaction are not counted |
| Committed `TRUNCATE` | The collector resets live and dead counts only ([pgstat.c:5979-5986](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5979-L5986)) | `n_mod_since_analyze` keeps its earlier value |
| `REFRESH MATERIALIZED VIEW` without `CONCURRENTLY` | Counted as a truncate plus the inserted rows ([matview.c:338-346](../../../../raw/postgres-12/src/backend/commands/matview.c#L338-L346)) | A refresh adds the new row count to the counter |
| Partitioned table (`relkind = 'p'`) | No counter (`pgstat_initstats()` skips it), and the worker's scan skips it ([pgstat.c:1757-1766](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1757-L1766), [autovacuum.c:2065-2067](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2065-L2067)) | Autovacuum never analyzes the parent of a [declarative partitioning](../../../glossary.md#declarative-partitioning) tree; each partition has its own counter and threshold |
| [Inheritance](../../../glossary.md#inheritance) parent with children | The parent's counter counts only rows changed in the parent itself, because each relation gets its own counting entry, keyed by its own OID, and the heap counts each row against the relation that stores it ([pgstat.c:1783](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1783), [heapam.c:2029](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L2029)). The collector keeps only per-table counts, so the inherited pass reports nothing ([analyze.c:632-640](../../../../raw/postgres-12/src/backend/commands/analyze.c#L632-L640)) | Changes in children do not trigger an analyze of the parent's inheritance statistics |
| TOAST table | Counter exists, but the TOAST pass and the recheck both drop analyze ([autovacuum.c:2188-2190](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2188-L2190), [autovacuum.c:2825-2827](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2825-L2827)) | TOAST tables are vacuumed, never analyzed |
| Temporary table | The worker skips it ([autovacuum.c:2071-2091](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2071-L2091), [maintenance.sgml:801-805](../../../../raw/postgres-12/doc/src/sgml/maintenance.sgml#L801-L805)) | Analyze temp tables yourself |
| `ANALYZE orders (some_column)` (column list, not the default whole-table form) | Counter is **not** reset ([analyze.c:632-640](../../../../raw/postgres-12/src/backend/commands/analyze.c#L632-L640)) | Auto-analyze still fires later. Default: a whole-table `ANALYZE` resets. Cause: the column list. Mechanism: `va_cols == NIL` is false, so `resetcounter` is false |
| `autovacuum_enabled = false` storage parameter (default true) | `relation_needs_vacanalyze()` returns no work unless the table is at wraparound risk ([reloptions.c:107-115](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L107-L115), [autovacuum.c:3026](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3026), [autovacuum.c:3046-3051](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3046-L3051)) | No auto-analyze. At wraparound risk the function goes on to the normal threshold test, so an over-threshold table can be analyzed in that same run |
| `autovacuum = off` or `track_counts = off` (both default on) | `AutoVacuumingActive()` is false, so `doanalyze` is false even for a forced wraparound vacuum ([guc.c#autovacuum](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1426-L1433), [guc.c#track_counts](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1393-L1400), [autovacuum.c:3060](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3060)) | No auto-analyze. With `track_counts` off, backends also stop counting, so the counter stops growing ([pgstat.c:1768-1773](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1768-L1773)) |
| Table lock busy when the worker arrives | `VACOPT_SKIP_LOCKED` makes `vacuum()` skip it ([vacuum.c:576-584](../../../../raw/postgres-12/src/backend/commands/vacuum.c#L576-L584)) | Counter untouched; retried on a later visit |
| Collector has no entry for the table | `doanalyze = false` ([autovacuum.c:3082-3091](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3082-L3091)) | No auto-analyze while the entry is missing. Any later activity on the table recreates it: a tabstat message, including one carrying only the scan counts of a read, or a `VACUUM` or `ANALYZE` report ([pgstat.c:5938-5953](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5938-L5953), [pgstat.c:6216](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6216), [pgstat.c:6250](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6250)). The new entry starts from that message's committed changes, or from 0 ([pgstat.c#pgstat_get_tab_entry](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4797-L4837)), so auto-analyze still waits until the changes made after the loss exceed the threshold |

### Lifecycle events

| Event | State before | State after | Effect on the next auto-analyze decision |
|---|---|---|---|
| DML commits and the backend sends its counts | Counter = N | Counter = N + committed changes ([pgstat.c:5986](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5986)) | Closer to the threshold |
| Complete `ANALYZE`, manual or automatic | Counter = N | Counter = 0; `last_analyze` or `last_autoanalyze` set ([pgstat.c:6255-6271](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6255-L6271)) | Starts again from 0. The non-inherited pass also rewrites `reltuples`, which moves the threshold ([analyze.c:587-604](../../../../raw/postgres-12/src/backend/commands/analyze.c#L587-L604)) |
| Plain `VACUUM` | Counter = N | Unchanged ([pgstat.c#pgstat_recv_vacuum](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6206-L6231)) | None from the counter. VACUUM rewrites `reltuples`, which moves the threshold ([vacuumlazy.c:356](../../../../raw/postgres-12/src/backend/access/heap/vacuumlazy.c#L356)) |
| `pg_stat_reset_single_table_counters('orders'::regclass)` | Entry exists | Entry deleted ([pgstatfuncs.c#pg_stat_reset_single_table_counters](../../../../raw/postgres-12/src/backend/utils/adt/pgstatfuncs.c#L1894-L1901), [pgstat.c:6170-6174](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6170-L6174)) | No analyze while the entry is missing. Later activity, even a read, `VACUUM` or `ANALYZE`, recreates it, but the count then holds only changes committed after the reset, so auto-analyze waits until those exceed the threshold (see the missing-entry row of [Branches and exceptional cases](#branches-and-exceptional-cases)) |
| `pg_stat_reset()` | Database's entries exist | All table entries in the database dropped ([pgstat.c#pgstat_recv_resetcounter](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6093-L6122)) | Same as above, for every table in the database |
| Clean shutdown and restart | Counter = N | Collector saves its permanent file at exit and reloads it when it starts again ([pgstat.c:4675-4678](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4675-L4678), [pgstat.c:4460](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4460), [pgstat.c:5138](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5138)) | Unchanged |
| Crash, immediate shutdown, or any startup that runs recovery | Counter = N | All statistics discarded ([xlog.c:6843-6846](../../../../raw/postgres-12/src/backend/access/transam/xlog.c#L6843-L6846)) | Like a reset of every table: no table is auto-analyzed until the changes committed after the restart exceed its threshold |

### Can n_mod_since_analyze be set by hand?

No. The pinned source gives no way to write the value:

- **No SQL setter.** Apart from `pg_stat_file()`, which reports file metadata, the `pg_stat_*` functions in `pg_proc.dat` are readers (`pg_stat_get_*`), resets (`pg_stat_reset*`) and `pg_stat_clear_snapshot()`. The only function that touches this counter is the reader `pg_stat_get_mod_since_analyze` ([pg_proc.dat:5063-5067](../../../../raw/postgres-12/src/include/catalog/pg_proc.dat#L5063-L5067), [pg_proc.dat:5453](../../../../raw/postgres-12/src/include/catalog/pg_proc.dat#L5453), [pg_proc.dat:5456-5473](../../../../raw/postgres-12/src/include/catalog/pg_proc.dat#L5456-L5473)).
- **Not a catalog column.** `n_mod_since_analyze` is a view column computed by that function, so `UPDATE` has nothing to write ([system_views.sql#pg_stat_all_tables](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L552-L581)).
- **Only the collector writes it.** The collector changes `changes_since_analyze` in exactly these places: a new entry starts at 0 or at the first message's count; a tabstat message adds to it; an analyze message may set it to 0; a reset or a dropped table removes the entry ([pgstat.c#pgstat_get_tab_entry](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4797-L4837), [pgstat.c:5953](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5953), [pgstat.c:5986](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5986), [pgstat.c:6260-6261](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6260-L6261), [pgstat.c#pgstat_recv_resetsinglecounter](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6159-L6178), [pgstat.c#pgstat_recv_tabpurge](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6017-L6040)). The message types are fixed in `StatMsgType` ([pgstat.h#StatMsgType](../../../../raw/postgres-12/src/include/pgstat.h#L48-L69)).
- **The stats files are not an interface.** They are internal binary structures stamped with `PGSTAT_FILE_FORMAT_ID`, and the collector overwrites them as it runs ([pgstat.h:576-585](../../../../raw/postgres-12/src/include/pgstat.h#L576-L585)).
- **Resetting goes the wrong way.** The reset functions are revoked from `PUBLIC` by default ([system_views.sql:1311-1314](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L1311-L1314)). Even when allowed, they delete the entry, and a table with no entry is never auto-analyzed (see [Lifecycle events](#lifecycle-events)). The same reset also discards `n_dead_tup`, which delays autovacuum's vacuum decision for that table.

The only way to raise the counter is to commit real row changes. A no-op `UPDATE orders SET status = status` does count, as Stage 1 shows, but it writes a new row version for every row, so it creates dead tuples and [WAL](../../../glossary.md#wal). It is a costly way to get an analyze you could run directly.

### What to do instead

| Goal | Do this | What changes | Takes effect |
|---|---|---|---|
| Fresh planner statistics now | `ANALYZE orders` | Same `do_analyze_rel()` path; counter reset to 0; `last_analyze` (not `last_autoanalyze`) updated | Immediately |
| Auto-analyze this table sooner, now and later | Lower its `autovacuum_analyze_threshold` and/or `autovacuum_analyze_scale_factor` storage parameters | The worker uses them instead of the GUCs ([autovacuum.c:3010-3016](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3010-L3016)) | At the next worker visit to the database, if `n_mod_since_analyze` already exceeds the new threshold |
| Auto-analyze every table sooner | Change the `autovacuum_analyze_threshold` or `autovacuum_analyze_scale_factor` GUC | Affects every table without its own storage parameter | After a **reload**: both are `sighup` ([guc.c#autovacuum_analyze_threshold](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2957-L2964), [guc.c#autovacuum_analyze_scale_factor](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3404-L3411)) |

The per-table storage parameters are a non-default setting, so here is what they change:

| Part | Explanation |
|---|---|
| Default | Both parameters are unset (-1). The worker then uses the GUCs, whose boot values are 50 and 0.1 ([reloptions.c:226-234](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L226-L234), [reloptions.c:378-386](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L378-L386), [guc.c#autovacuum_analyze_threshold](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2957-L2964), [guc.c#autovacuum_analyze_scale_factor](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3404-L3411)). |
| Cause | `ALTER TABLE orders SET (...)` stores the values in `pg_class.reloptions` ([gram.y:2499-2513](../../../../raw/postgres-12/src/backend/parser/gram.y#L2499-L2513)). |
| Mechanism | The worker reads the reloptions from the `pg_class` row on each visit and on the recheck, and `relation_needs_vacanalyze()` takes any value `>= 0` in place of the GUC ([autovacuum.c#extract_autovac_opts](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2721-L2739), [autovacuum.c:2800-2814](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2800-L2814), [autovacuum.c:3010-3016](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3010-L3016)). |

Changing the storage parameters takes a `ShareUpdateExclusiveLock` on the table, the lock level both parameters declare ([reloptions.c:226-234](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L226-L234), [reloptions.c:378-386](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L378-L386), [reloptions.c#AlterTableGetRelOptionsLockLevel](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L1596-L1625)). `ANALYZE` and autovacuum take the same lock, which conflicts with itself ([analyze.c:142-152](../../../../raw/postgres-12/src/backend/commands/analyze.c#L142-L152)), so keep a short `lock_timeout`.

Check where a table stands first. This read-only query recomputes the worker's test from the same inputs. It uses only objects that exist at the pin: the `pg_stat_user_tables` columns, `pg_options_to_table()` and the two GUCs ([system_views.sql#pg_stat_all_tables](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L552-L581), [pg_proc.dat:3604-3608](../../../../raw/postgres-12/src/include/catalog/pg_proc.dat#L3604-L3608)). It compares the exact `bigint` counter with a `float8` threshold, while the worker rounds both the counter and the threshold to `float4` (see [Stage 4](#stage-4-an-autovacuum-worker-compares-the-counter-with-the-threshold)), so a counter within rounding distance of the threshold may compare differently, which becomes possible above 16,777,216.

```sql
BEGIN;
SET LOCAL statement_timeout = '30s';
SET LOCAL lock_timeout = '5s';
SELECT /* wiki_auto_analyze_threshold_check */
       s.schemaname,
       s.relname,
       s.n_mod_since_analyze,
       c.reltuples,
       t.analyze_threshold,
       s.n_mod_since_analyze > t.analyze_threshold AS over_threshold,
       coalesce(o.autovacuum_enabled::boolean, true) AS autovacuum_enabled,
       s.last_analyze,
       s.last_autoanalyze
FROM pg_stat_user_tables AS s
JOIN pg_class AS c ON c.oid = s.relid
CROSS JOIN LATERAL (
    SELECT max(option_value) FILTER (WHERE option_name = 'autovacuum_analyze_threshold')    AS base_threshold,
           max(option_value) FILTER (WHERE option_name = 'autovacuum_analyze_scale_factor') AS scale_factor,
           max(option_value) FILTER (WHERE option_name = 'autovacuum_enabled')              AS autovacuum_enabled
    FROM pg_options_to_table(c.reloptions)
) AS o
CROSS JOIN LATERAL (
    SELECT coalesce(o.base_threshold::float8, current_setting('autovacuum_analyze_threshold')::float8)
         + coalesce(o.scale_factor::float8, current_setting('autovacuum_analyze_scale_factor')::float8)
           * c.reltuples AS analyze_threshold
) AS t
WHERE s.relid = 'orders'::regclass;
COMMIT;
```

To make autovacuum analyze `orders` on its next visit, lower the per-table threshold, wait for `last_autoanalyze` to advance, then remove the override. With both parameters at 0, any committed change makes the table eligible, as the worked example shows. Leave them in place only if you want that.

```sql
BEGIN;
SET LOCAL statement_timeout = '30s';
SET LOCAL lock_timeout = '5s';
ALTER /* wiki_lower_orders_analyze_threshold */ TABLE orders
    SET (autovacuum_analyze_threshold = 0, autovacuum_analyze_scale_factor = 0);
COMMIT;

-- After last_autoanalyze has advanced:
BEGIN;
SET LOCAL statement_timeout = '30s';
SET LOCAL lock_timeout = '5s';
ALTER /* wiki_restore_orders_analyze_threshold */ TABLE orders
    RESET (autovacuum_analyze_threshold, autovacuum_analyze_scale_factor);
COMMIT;
```

When you only need the statistics, `ANALYZE` is simpler. It runs inside a transaction block, because only `VACUUM` refuses one ([vacuum.c:243-246](../../../../raw/postgres-12/src/backend/commands/vacuum.c#L243-L246)). `ANALYZE` reads a sample of rows, not the whole table, but give it more time than a catalog query:

```sql
BEGIN;
SET LOCAL statement_timeout = '15min';
SET LOCAL lock_timeout = '5s';
ANALYZE /* wiki_manual_analyze_orders */ orders;
COMMIT;
```

`statement_timeout` and `lock_timeout` are `user` settings, so `SET LOCAL` limits them to this transaction ([statement_timeout and lock_timeout](../../../glossary.md#statement_timeout-and-lock_timeout), [GUC context](../../../glossary.md#guc-context)).

Settings this answer names, and how a change to each takes effect:

| Setting | Context | Change needs | Source |
|---|---|---|---|
| `autovacuum_analyze_threshold` (50) | `sighup` | reload | [guc.c#autovacuum_analyze_threshold](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2957-L2964) |
| `autovacuum_analyze_scale_factor` (0.1) | `sighup` | reload | [guc.c#autovacuum_analyze_scale_factor](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3404-L3411) |
| `autovacuum_naptime` (60 s) | `sighup` | reload | [guc.c#autovacuum_naptime](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2938-L2946) |
| `autovacuum` (on) | `sighup` | reload | [guc.c#autovacuum](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1426-L1433) |
| `track_counts` (on) | `superuser` | session or transaction `SET`, superuser only | [guc.c#track_counts](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1393-L1400) |
| `autovacuum_max_workers` (3) | `postmaster` | restart | [guc.c#autovacuum_max_workers](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2988-L2995) |

### Final causal summary

Committed `INSERT`/`UPDATE`/`DELETE` rows → counted per transaction in the backend, dropped on rollback → sent to the statistics collector when the session goes idle, at most every 500 ms, by unreliable UDP → added to `changes_since_analyze`, shown as `n_mod_since_analyze` → an autovacuum worker, about once per `autovacuum_naptime` per database, analyzes the table when the counter is **strictly greater** than `base + scale * reltuples`, provided the table is an ordinary table or materialized view, not temporary, has a collector entry, and does not have the `autovacuum_enabled` storage parameter set to false (unless it is at wraparound risk), and provided the `autovacuum` and `track_counts` settings are on → the complete `ANALYZE` sets the counter back to 0, forgetting changes committed during it. No interface writes the counter; resets only delete it, so the changes made before the reset are lost and auto-analyze waits until the changes made after it exceed the threshold. To get an analyze, run `ANALYZE`, or lower the table's analyze threshold storage parameters.

## Measurement Script

### Usage

| Item | Value |
|---|---|
| Purpose | Measures what changes `n_mod_since_analyze`, when an idle session's counts reach the collector, what resets the counter, and at which counter value autovacuum analyzes a table. It backs every number under [Measured results](#measured-results). |
| Invocation | Save the script below as `.wiki-runtime/tmp/nmsa.sh`, then run `bash .wiki-runtime/tmp/nmsa.sh [stage ...]` from the root of this wiki repository. With no stage it runs the default order. |
| Stages | Default order `build cluster s1 s2 s3 s4 stop`. `build` configures, builds and installs the pinned checkout out of tree; it is skipped when the install records the pin. `cluster` runs `initdb` (no data checksums), starts the server with autovacuum off and creates database `shop`. `s1` counts commits, a same-value `UPDATE`, a `DELETE`, a rollback, a rolled-back savepoint and a `TRUNCATE` inside a transaction. `s2` keeps one session open and idle after two quick commits. `s3` runs `ANALYZE` with and without a column list, `VACUUM`, and `pg_stat_reset_single_table_counters()`. `s4` restarts with autovacuum on and a 1 s naptime and tests the default threshold, a per-table threshold, `autovacuum_enabled = false` and a reset. `stop` stops the server, runs the teardown checks and writes `summary.txt`. `clean`, not in the default order, stops the server, runs the checks and deletes the sandbox. `s1` recreates its tables; `s2` and `s3` continue from `s1`'s `orders` table and `s4` creates its own, so re-run `s1 s2 s3` together. |
| Environment | `WIKI_ROOT` (`$PWD`), `SRC` (`$WIKI_ROOT/raw/postgres-12`), `SANDBOX` (`$WIKI_ROOT/.wiki-runtime/tmp/nmsa`, which must lie under `.wiki-runtime/tmp`), `PORT` (`55472`), `JOBS` (`8`). The script clears `PGSERVICE`, `PGSERVICEFILE`, `PGHOSTADDR`, `PGOPTIONS`, `PGTZ`, `PGDATESTYLE` and `PGCLIENTENCODING`, and exports `PGHOST`, `PGPORT`, `PGUSER=postgres`, `PGDATABASE=shop` and `PGAPPNAME=wiki_nmsa`. |
| Prerequisites | `bash`, `git`, a C compiler that accepts `-std=gnu99`, `make`, `flex`, `bison`, `perl`, and the POSIX `ps`, `grep -F`, `mkfifo`, `sleep` and `kill -0` that the stages and teardown checks use. No readline or zlib headers are needed, because the build disables both. About 140 MB of disk. The pinned checkout must be at the pin with no changed tracked files. |
| Output | `$SANDBOX/out/summary.txt`, read first: the pin, `JOBS`, platform facts, then every stage's statements and readings. Per-stage files `s1.txt` to `s4.txt`, `server.log` (with the autovacuum log lines) and the build logs sit beside it. |
| Runtime | About 100 seconds from an empty sandbox on the last-run host with `JOBS=16`, of which the stages take about 65 seconds, mostly fixed waits. A re-run of `cluster s1 s2 s3 s4 stop` with the build present takes about 66 seconds. |
| Cleanup | `bash .wiki-runtime/tmp/nmsa.sh clean` stops the server and deletes `$SANDBOX`, refusing a directory without the script's `.nmsa-sandbox` mark; then delete `.wiki-runtime/tmp/nmsa.sh`. Every invocation also stops the server on exit and runs the POSIX teardown checks: no `postmaster.pid`, no postgres process in a `ps -A -o pid= -o args=` listing that names the data directory (any other match, such as a shell, is printed for a hand check), `kill -0` failing for the remembered postmaster PID, no `.s.PGSQL.55472` socket or lock file, and `pg_isready` returning 2. The server never listens on TCP, so no `127.0.0.1` check is needed. |

To extract the script from this page without retyping it, run this from the repository root. It builds the Markdown fence at run time:

```bash
fence=$(printf '\140\140\140')
sed -n '/^### The script/,$p' wiki/v12/questions/storage-and-vacuum/n-mod-since-analyze-and-auto-analyze.md \
  | sed -n "/^${fence}bash\$/,/^${fence}\$/p" | sed '1d;$d' > .wiki-runtime/tmp/nmsa.sh
```

### Last run

| Item | Value |
|---|---|
| Date | 2026-12-15. The latest run, a full run from an empty sandbox after the review fixes, ran from 20:57:11Z to 20:58:53Z (102 seconds) with `JOBS=16`. |
| Script | The text filed on this page, MD5 `da4f7f96006df6a5a0d94cabf4a34577` as extracted with the command above. It differs from the earlier text (MD5 `d71116dcf270b2274ad6a36ee28ced7d`) only by one `echo` that writes `JOBS` into `summary.txt`. Three earlier runs the same day used older texts: a full run whose last loop line made a successful run exit with status 1 (20:28:41Z to 20:30:22Z), a re-run of `cluster s1 s2 s3 s4 stop` (20:30:36Z to 20:31:42Z, 66 seconds), and a full run from an empty sandbox with the `d71116dc…` text (20:31:49Z to 20:33:31Z, 102 seconds). All four runs used `JOBS=16` and gave the same readings; only the A3 wait differed: 1 s, 1 s, 2 s and 2 s. No fixture was renamed. |
| Server | PostgreSQL 12.2 built from pin `45b88269a353ad93744772791feb6d01bc7e1e42` with `--without-readline --without-zlib CFLAGS="-O2 -std=gnu99"`, compiled by gcc 15.2.0 (Ubuntu 15.2.0-16ubuntu1). |
| Platform | Linux 6.18.58.1-microsoft-standard-WSL2, x86_64. `pg_controldata`: block size 8192, maximum data alignment 8, data page checksum version 0. |
| Disk | 135,596 kB for the sandbox at the end of the latest run, the same as before. |
| Timing-dependent values | The seconds until each auto-analyze (A1, A3, B2) depend on when a worker reaches the database. The "no auto-analyze within 6 s" legs (A2, B1, C1, C3) waited six naptimes. |
| Teardown | Every invocation's `stop` stage and exit trap found no `postmaster.pid`, no postgres process naming the data directory, no surviving postmaster PID, no socket or lock file, and `pg_isready` status 2. The `clean` stage then deleted the sandbox, and the extracted script and run logs were deleted. |

### Non-default settings in the measurement

| Setting or state | Value in the script | Default | Context and scope | Why the script needs it | Results that depend on it |
|---|---|---|---|---|---|
| `port`, `unix_socket_directories`, `listen_addresses` | `55472`, `$SANDBOX/sock`, empty, on the `pg_ctl` command line | 5432, the configure-time socket directory, `localhost` | `postmaster`: set at server start ([guc.c:2177](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2177), [guc.c:3936](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3936), [guc.c:3951](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3951)) | Isolate the cluster | None |
| `autovacuum` | `off` for `cluster`, `s1`, `s2` and `s3`, on the command line | `on` | `sighup`: reload ([guc.c#autovacuum](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1426-L1433)) | With it on, a worker would analyze `orders` as soon as its counter passed 50 + 0.1 × `reltuples`, and that analyze would reset the counter between two readings ([autovacuum.c:3060-3080](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3060-L3080)) | Every `s1`, `s2` and `s3` reading. With the default, the counter could read 0 at any step after the first, and `autoanalyze_count` would rise |
| `autovacuum_naptime` | `1` in `s4`, on the command line | `60` (seconds) | `sighup`: reload ([guc.c#autovacuum_naptime](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2938-L2946)) | A worker visits the database about every second, so each leg can wait a few seconds instead of minutes ([maintenance.sgml:731-748](../../../../raw/postgres-12/doc/src/sgml/maintenance.sgml#L731-L748)) | The wait times in A1, A3 and B2, and the 6-second windows of A2, B1, C1 and C3. With the default, an analyze would come up to about a minute later. Whether it comes depends only on the threshold test, which the naptime does not enter |
| `log_autovacuum_min_duration` | `0` in `s4` | `-1`, no logging | `sighup`: reload ([guc.c#log_autovacuum_min_duration](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2716-L2724)) | Puts each automatic analyze in `server.log` | Only the log lines |
| `statement_timeout`, `lock_timeout` | `2min` and `10s` through `PGOPTIONS` | `0`, no limit | `user`: session ([guc.c:2378](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2378), [guc.c:2389](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2389)) | Stop a stuck statement | None |
| `autovacuum_analyze_threshold = 100`, `autovacuum_analyze_scale_factor = 0` on `invoices` | storage parameters at `CREATE TABLE` | unset (-1), so the GUCs 50 and 0.1 apply ([reloptions.c:226-234](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L226-L234), [reloptions.c:378-386](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L378-L386)) | table property; `relation_needs_vacanalyze()` uses any value `>= 0` instead of the GUC ([autovacuum.c:3010-3016](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3010-L3016)) | They are the per-table override being measured, with a threshold that does not depend on `reltuples` | B1 and B2. The default leg is A, on `payments` |
| `autovacuum_enabled = false` on `invoices` | storage parameter in leg C | `true` ([reloptions.c:107-115](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L107-L115)) | table property; read at [autovacuum.c:3026](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3026) | It is the disabled-table case, and it stops a worker from analyzing the table before the reset in C2 | C1 and C2 |
| Build: `--without-readline --without-zlib` | configure options | readline and zlib on ([configure.in:867-868](../../../../raw/postgres-12/configure.in#L867-L868), [configure.in:966-967](../../../../raw/postgres-12/configure.in#L966-L967)) | build option | The last-run host has neither library's headers, so `configure` stops without these options | None: readline is psql line editing and zlib is compression; neither is used by the statistics or autovacuum code |
| Build: `CFLAGS="-O2 -std=gnu99"` | configure variable | `-O2` for gcc, in the compiler's default C dialect ([configure.in:408-415](../../../../raw/postgres-12/configure.in#L408-L415)) | build option | gcc 15 defaults to C23, where `bool` is a keyword. On the last-run host, a default-dialect build stopped at 12.2's `typedef unsigned char bool`. `c.h` uses that typedef only when `HAVE_STDBOOL_H && SIZEOF_BOOL == 1` is false ([c.h:302-308](../../../../raw/postgres-12/src/include/c.h#L302-L308)), and `configure`'s `AC_HEADER_STDBOOL` probe sets `HAVE_STDBOOL_H` ([configure.in:1312](../../../../raw/postgres-12/configure.in#L1312)). Why that probe left it unset under C23 is not established from the pin; see [Open Questions](#open-questions). Pinning `-std=gnu99` stays inside what 12.2 requires, C99 ([configure.in:354-360](../../../../raw/postgres-12/configure.in#L354-L360)) | None: the optimization level stays `-O2`, and only the language dialect is pinned |
| Data checksums | off, the `initdb` default | off | fixed at `initdb` | — | None |

### The script

```bash
#!/usr/bin/env bash
# nmsa.sh - how n_mod_since_analyze is updated, reset and used by autovacuum
# to trigger auto-analyze, in PostgreSQL 12.2.
#
# Usage, from the root of the wiki repository:
#   bash .wiki-runtime/tmp/nmsa.sh [stage ...]
# Stages, default order: build cluster s1 s2 s3 s4 stop
#   build    configure, build and install the pinned checkout out of tree;
#            skipped when the install records the pin
#   cluster  initdb and start an isolated server with autovacuum off
#   s1       counting: commit, no-op UPDATE, DELETE, rollback, rolled-back
#            savepoint, TRUNCATE inside a transaction
#   s2       an idle session that committed twice within 500 ms
#   s3       ANALYZE with and without a column list, VACUUM, single-table reset
#   s4       restart with autovacuum on and a 1 s naptime; default threshold,
#            per-table threshold, autovacuum_enabled = false, reset
#   stop     stop the server, run the teardown checks, write summary.txt
#   clean    stop, check, and delete the sandbox
# Every fixture is disposable: it lives in a throw-away cluster.
# Results: $SANDBOX/out/<stage>.txt; read summary.txt first.
# Environment: WIKI_ROOT ($PWD), SRC ($WIKI_ROOT/raw/postgres-12),
#   SANDBOX ($WIKI_ROOT/.wiki-runtime/tmp/nmsa), PORT (55472), JOBS (8).
set -uo pipefail

WIKI_ROOT="${WIKI_ROOT:-$PWD}"
SRC="${SRC:-$WIKI_ROOT/raw/postgres-12}"
SANDBOX="${SANDBOX:-$WIKI_ROOT/.wiki-runtime/tmp/nmsa}"
PORT="${PORT:-55472}"
JOBS="${JOBS:-8}"
PIN=45b88269a353ad93744772791feb6d01bc7e1e42
MARKER=.nmsa-sandbox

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
export PGHOST="$SOCK" PGPORT="$PORT" PGUSER=postgres PGDATABASE=shop PGAPPNAME=wiki_nmsa
# Session scope only (both GUCs are PGC_USERSET): applied at connection start.
SESSION_OPTS="-c statement_timeout=2min -c lock_timeout=10s"

pg() { PGOPTIONS="$SESSION_OPTS" "$BIN/psql" -X -v ON_ERROR_STOP=1 "$@" || die "psql failed: $*"; }
# q <sql>: one value, unaligned.
q()  { PGOPTIONS="$SESSION_OPTS" "$BIN/psql" -X -A -t -q -v ON_ERROR_STOP=1 -c "$1" || die "psql failed: $1"; }
# run <stage> <sql>: run one statement list in its own session, echo it to the
# stage file. The session exits at the end, which forces its counts out.
run() { printf '\n%s\n' "$2" >> "$OUT/$1.txt"
        PGOPTIONS="$SESSION_OPTS" "$BIN/psql" -X -q -v ON_ERROR_STOP=1 -c "$2" >> "$OUT/$1.txt" 2>&1 \
          || die "psql failed in stage $1, see $OUT/$1.txt"; }
# show <stage> <table> <label>: the table's counters, read in a fresh session.
# The 1 s pause lets the collector receive messages sent by sessions that
# just exited; the reader's own snapshot is new because the session is new.
show() {
  sleep 1
  printf '%-58s %s\n' "$3" "$(q "SELECT /* wiki_nmsa_read */ format(
      'n_mod_since_analyze=%s n_live_tup=%s n_dead_tup=%s analyze_count=%s autoanalyze_count=%s reltuples=%s',
      s.n_mod_since_analyze, s.n_live_tup, s.n_dead_tup, s.analyze_count,
      s.autoanalyze_count, c.reltuples)
    FROM pg_stat_user_tables AS s JOIN pg_class AS c ON c.oid = s.relid
    WHERE s.relname = '$2'")" >> "$OUT/$1.txt"
}
# wait_autoanalyze <table> <old count> <max seconds>: seconds until
# autoanalyze_count differs from <old count>, or "none".
wait_autoanalyze() {
  local i=0 c
  while [ "$i" -lt "$3" ]; do
    c=$(q "SELECT /* wiki_nmsa_poll */ autoanalyze_count FROM pg_stat_user_tables WHERE relname = '$1'")
    [ "$c" != "$2" ] && { echo "$i"; return 0; }
    sleep 1; i=$((i + 1))
  done
  echo none
}

running() { [ -x "$BIN/pg_ctl" ] && "$BIN/pg_ctl" -D "$DATA" status >/dev/null 2>&1; }
PM_PID=""
remember_pid() {
  if [ -f "$DATA/postmaster.pid" ]; then
    PM_PID=$(head -n 1 "$DATA/postmaster.pid")
    case "$PM_PID" in ''|*[!0-9]*) PM_PID="" ;; esac
  fi
}
# start_server <extra -c options>: own port and socket directory, no TCP
# listener (postmaster context, command line). The caller chooses autovacuum.
start_server() {
  running && return 0
  "$BIN/pg_ctl" -D "$DATA" -l "$OUT/server.log" -w \
    -o "-p $PORT -k $SOCK -c listen_addresses= $1" start >/dev/null \
    || die "server did not start, see $OUT/server.log"
  remember_pid
}
stop_server() {
  remember_pid
  running && "$BIN/pg_ctl" -D "$DATA" -m fast -w stop >/dev/null 2>&1
  return 0
}
# Non-default: autovacuum off in the cluster, s1, s2 and s3 stages, so no
# worker analyzes or vacuums a fixture between two readings.
AV_OFF="-c autovacuum=off"
# Non-default, all sighup context: autovacuum on (the default), a 1 s naptime
# instead of 60 s so a worker visits the database every second, and every
# autovacuum action logged.
AV_ON="-c autovacuum=on -c autovacuum_naptime=1 -c log_autovacuum_min_duration=0"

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
      && make -s install > "$OUT/install.log" 2>&1 ) \
    || die "build failed, see $OUT/*.log"
  echo "$PIN" > "$INST/.pin"
}

stage_cluster() {
  say "cluster"
  [ "$(cat "$INST/.pin" 2>/dev/null)" = "$PIN" ] || die "run the build stage first"
  stop_server; rm -rf "$DATA"; rm -f "$OUT"/s?.txt "$OUT/summary.txt" "$OUT/server.log"
  "$BIN/initdb" -D "$DATA" -U postgres -A trust -E UTF8 --no-locale > "$OUT/initdb.log" 2>&1 \
    || die "initdb failed, see $OUT/initdb.log"
  start_server "$AV_OFF"
  pg -d postgres -q -c "CREATE /* wiki_nmsa_cluster */ DATABASE shop" >/dev/null
}

stage_s1() {
  say "s1: what counts toward n_mod_since_analyze"
  stop_server; start_server "$AV_OFF"
  : > "$OUT/s1.txt"
  run s1 "DROP /* wiki_nmsa_s1 */ TABLE IF EXISTS orders, order_imports"
  run s1 "CREATE /* wiki_nmsa_s1 */ TABLE orders (order_id int PRIMARY KEY,
            customer_id int NOT NULL, status text NOT NULL)"
  run s1 "CREATE /* wiki_nmsa_s1 */ TABLE order_imports (import_id int, order_id int)"
  run s1 "INSERT /* wiki_nmsa_s1 */ INTO orders
            SELECT g, g % 97, 'new' FROM generate_series(1, 1000) AS g"
  show s1 orders "1. INSERT 1000, committed"
  run s1 "UPDATE /* wiki_nmsa_s1 */ orders SET status = status WHERE order_id <= 200"
  show s1 orders "2. UPDATE 200 rows to the same value"
  run s1 "DELETE /* wiki_nmsa_s1 */ FROM orders WHERE order_id > 900"
  show s1 orders "3. DELETE 100"
  run s1 "BEGIN;
          INSERT /* wiki_nmsa_s1 */ INTO orders
            SELECT g, g % 97, 'new' FROM generate_series(2001, 2500) AS g;
          ROLLBACK"
  show s1 orders "4. INSERT 500, rolled back"
  run s1 "BEGIN;
          SAVEPOINT /* wiki_nmsa_s1 */ before_batch;
          INSERT /* wiki_nmsa_s1 */ INTO orders
            SELECT g, g % 97, 'new' FROM generate_series(2501, 2540) AS g;
          ROLLBACK /* wiki_nmsa_s1 */ TO SAVEPOINT before_batch;
          INSERT /* wiki_nmsa_s1 */ INTO orders
            SELECT g, g % 97, 'new' FROM generate_series(2541, 2547) AS g;
          COMMIT"
  show s1 orders "5. savepoint: 40 rolled back, 7 committed"
  run s1 "INSERT /* wiki_nmsa_s1 */ INTO order_imports
            SELECT g, g FROM generate_series(1, 100) AS g"
  show s1 order_imports "6. order_imports: INSERT 100, committed"
  run s1 "BEGIN;
          INSERT /* wiki_nmsa_s1 */ INTO order_imports
            SELECT g, g FROM generate_series(101, 130) AS g;
          TRUNCATE /* wiki_nmsa_s1 */ order_imports;
          INSERT /* wiki_nmsa_s1 */ INTO order_imports
            SELECT g, g FROM generate_series(131, 135) AS g;
          COMMIT"
  show s1 order_imports "7. order_imports: INSERT 30, TRUNCATE, INSERT 5, commit"
}

stage_s2() {
  say "s2: counts held by an idle session"
  stop_server; start_server "$AV_OFF"
  : > "$OUT/s2.txt"
  local fifo="$SANDBOX/s2.fifo" bgpid
  rm -f "$fifo"; mkfifo "$fifo" || die "mkfifo failed"
  show s2 orders "0. before"
  # Session A reads statements from the FIFO and stays connected while the
  # FIFO's writer (fd 3) stays open.
  PGOPTIONS="$SESSION_OPTS" "$BIN/psql" -X -q -v ON_ERROR_STOP=1 -f "$fifo" >> "$OUT/s2.txt" 2>&1 &
  bgpid=$!
  exec 3> "$fifo"
  # Wait past 500 ms after any send A made while connecting, so its first
  # commit is sent at once.
  sleep 2
  printf '%s\n' \
    "INSERT /* wiki_nmsa_s2 */ INTO orders SELECT g, g % 97, 'new' FROM generate_series(3001, 3010) AS g;" \
    "INSERT /* wiki_nmsa_s2 */ INTO orders SELECT g, g % 97, 'new' FROM generate_series(3011, 3030) AS g;" >&3
  printf '\nSession A, kept open: two autocommit INSERTs sent together (10 rows, then 20 rows)\n' >> "$OUT/s2.txt"
  sleep 3
  show s2 orders "1. A committed 10 + 20 rows, A idle for 3 s"
  sleep 5
  show s2 orders "2. A idle for 9 s"
  exec 3>&-
  wait "$bgpid"
  show s2 orders "3. A disconnected"
  rm -f "$fifo"
}

stage_s3() {
  say "s3: what resets the counter"
  stop_server; start_server "$AV_OFF"
  : > "$OUT/s3.txt"
  show s3 orders "0. before"
  run s3 "ANALYZE /* wiki_nmsa_s3 */ orders (status)"
  show s3 orders "1. ANALYZE orders (status)"
  run s3 "ANALYZE /* wiki_nmsa_s3 */ orders"
  show s3 orders "2. ANALYZE orders"
  run s3 "UPDATE /* wiki_nmsa_s3 */ orders SET status = 'paid' WHERE order_id <= 50"
  show s3 orders "3. UPDATE 50"
  run s3 "VACUUM /* wiki_nmsa_s3 */ orders"
  show s3 orders "4. VACUUM orders"
  run s3 "SELECT /* wiki_nmsa_s3 */ pg_stat_reset_single_table_counters('orders'::regclass)"
  show s3 orders "5. pg_stat_reset_single_table_counters"
}

stage_s4() {
  say "s4: autovacuum's analyze decision"
  stop_server; start_server "$AV_ON"
  : > "$OUT/s4.txt"
  local t
  # Leg A: default thresholds, 50 + 0.1 * reltuples.
  run s4 "DROP /* wiki_nmsa_s4 */ TABLE IF EXISTS payments, invoices"
  run s4 "CREATE /* wiki_nmsa_s4 */ TABLE payments (payment_id int PRIMARY KEY,
            invoice_id int NOT NULL, amount numeric NOT NULL)"
  run s4 "INSERT /* wiki_nmsa_s4 */ INTO payments
            SELECT g, g, 10 FROM generate_series(1, 1000) AS g"
  t=$(wait_autoanalyze payments 0 30)
  printf 'A1. seconds until auto-analyze after INSERT 1000 (threshold 50 + 0.1 * 0): %s\n' "$t" >> "$OUT/s4.txt"
  show s4 payments "A1. after that auto-analyze"
  run s4 "UPDATE /* wiki_nmsa_s4 */ payments SET amount = 11 WHERE payment_id <= 150"
  t=$(wait_autoanalyze payments 1 6)
  printf 'A2. auto-analyze within 6 s after 150 changes (threshold 50 + 0.1 * 1000 = 150): %s\n' "$t" >> "$OUT/s4.txt"
  show s4 payments "A2. after 150 changes and the wait"
  run s4 "UPDATE /* wiki_nmsa_s4 */ payments SET amount = 12 WHERE payment_id = 151"
  t=$(wait_autoanalyze payments 1 30)
  printf 'A3. seconds until auto-analyze after the 151st change: %s\n' "$t" >> "$OUT/s4.txt"
  show s4 payments "A3. after that auto-analyze"
  # Leg B: per-table storage parameters, threshold 100 + 0 * reltuples.
  run s4 "CREATE /* wiki_nmsa_s4 */ TABLE invoices (invoice_id int PRIMARY KEY,
            customer_id int NOT NULL, total numeric NOT NULL)
          WITH (autovacuum_analyze_threshold = 100, autovacuum_analyze_scale_factor = 0)"
  run s4 "INSERT /* wiki_nmsa_s4 */ INTO invoices
            SELECT g, g % 97, 100 FROM generate_series(1, 100) AS g"
  t=$(wait_autoanalyze invoices 0 6)
  printf 'B1. auto-analyze within 6 s after 100 changes (threshold 100): %s\n' "$t" >> "$OUT/s4.txt"
  show s4 invoices "B1. after 100 changes and the wait"
  run s4 "UPDATE /* wiki_nmsa_s4 */ invoices SET total = 101 WHERE invoice_id = 1"
  t=$(wait_autoanalyze invoices 0 30)
  printf 'B2. seconds until auto-analyze after the 101st change: %s\n' "$t" >> "$OUT/s4.txt"
  show s4 invoices "B2. after that auto-analyze"
  # Leg C: autovacuum_enabled = false, then a reset, then enabled again.
  run s4 "ALTER /* wiki_nmsa_s4 */ TABLE invoices SET (autovacuum_enabled = false)"
  run s4 "UPDATE /* wiki_nmsa_s4 */ invoices SET total = 102"
  run s4 "UPDATE /* wiki_nmsa_s4 */ invoices SET total = 103 WHERE invoice_id <= 50"
  t=$(wait_autoanalyze invoices 1 6)
  printf 'C1. auto-analyze within 6 s with autovacuum_enabled = false and 150 changes: %s\n' "$t" >> "$OUT/s4.txt"
  show s4 invoices "C1. disabled, 150 changes, after the wait"
  run s4 "SELECT /* wiki_nmsa_s4 */ pg_stat_reset_single_table_counters('invoices'::regclass)"
  show s4 invoices "C2. after pg_stat_reset_single_table_counters"
  run s4 "ALTER /* wiki_nmsa_s4 */ TABLE invoices SET (autovacuum_enabled = true)"
  t=$(wait_autoanalyze invoices 0 6)
  printf 'C3. auto-analyze within 6 s after re-enabling: %s\n' "$t" >> "$OUT/s4.txt"
  show s4 invoices "C3. enabled again, after the wait"
  printf '\nautovacuum log lines:\n' >> "$OUT/s4.txt"
  grep -E 'automatic (analyze|vacuum) of table "shop\.public\.(payments|invoices)' "$OUT/server.log" \
    | cut -c1-160 >> "$OUT/s4.txt"
}

stage_stop() {
  say "stop"
  local problems
  stop_server
  if problems=$(teardown_problems); then die "teardown incomplete: $problems"; fi
  {
    echo "nmsa summary, $(date -u +%Y-%m-%dT%H:%M:%SZ)"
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

- `src/backend/postmaster/pgstat.c`: counting (`pgstat_count_heap_*`, `pgstat_count_truncate`, `pgstat_initstats`), transaction end (`AtEOXact_PgStat`, `AtEOSubXact_PgStat`, two-phase post-commit and post-abort), sending (`pgstat_report_stat`, `pgstat_send`, `pgstat_beshutdown_hook`), collector receive functions (`pgstat_recv_tabstat`, `pgstat_recv_analyze`, `pgstat_recv_vacuum`, `pgstat_recv_resetcounter`, `pgstat_recv_resetsinglecounter`, `pgstat_get_tab_entry`), snapshot reading (`backend_read_statsfile`), and the reset API.
- `src/include/pgstat.h`: `PgStat_TableCounts`, `PgStat_StatTabEntry`, `PgStat_MsgAnalyze`, `StatMsgType`, `PGSTAT_FILE_FORMAT_ID`.
- `src/backend/postmaster/autovacuum.c`: `do_autovacuum` table and TOAST passes, `table_recheck_autovac`, `extract_autovac_opts`, `relation_needs_vacanalyze`, `autovacuum_do_vac_analyze`, `AutoVacuumingActive`, `autovac_refresh_stats`.
- `src/backend/commands/analyze.c` (`analyze_rel`, `do_analyze_rel`), `vacuum.c` (`vacuum`, `vacuum_open_relation`), `tablecmds.c` (truncate counting), `matview.c` (refresh counting).
- `src/backend/access/heap/heapam.c`: the counting call sites in `heap_insert`, `heap_multi_insert`, `heap_delete`, `heap_update` and `heap_abort_speculative`.
- `src/backend/tcop/postgres.c` idle loop; logical replication `worker.c` and `tablesync.c` callers.
- `src/backend/utils/adt/pgstatfuncs.c`, `src/backend/catalog/system_views.sql`, `src/include/catalog/pg_proc.dat`: the SQL surface.
- `src/backend/utils/misc/guc.c` and `src/backend/access/common/reloptions.c`: GUC and storage parameter definitions; `src/backend/parser/gram.y` for `ALTER TABLE ... SET/RESET (...)`.
- `src/backend/access/transam/xlog.c`: statistics reset during recovery.
- Docs: `maintenance.sgml` (autovacuum daemon), `monitoring.sgml` (statistics collector and `n_mod_since_analyze`), `ref/analyze.sgml` (inheritance).
- Tests: `n_mod_since_analyze` appears under `src/test` only in the view definitions printed by [rules.out:1773](../../../../raw/postgres-12/src/test/regress/expected/rules.out#L1773). No test checks the counter's value or the auto-analyze threshold, so this mechanism has no regression coverage at the pin.
- Generated files: `pg_proc.dat` generates the function catalog entries at build time; no generated header matters for this path.
- Common concepts: [Statistics Collector](../../common-concepts/statistics-collector.md), linked from the Mental model; it was filed after this page in the same task.
- Related v12 pages read for consistency: [Planner statistics sources](../query-planning/query-planner-statistics-sources.md), [Database health checklist](../server-administration/database-health-checklist.md), [B-tree bloat with core SQL](../indexing/btree-index-bloat-core-sql-only.md).

## Evidence Map

| Claim | Evidence |
|---|---|
| Heap DML calls the per-table counters | [heapam.c:2028-2029](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L2028-L2029), [heapam.c:2371](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L2371), [heapam.c:2830](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L2830), [heapam.c:3746](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L3746), [heapam.c:5687-5688](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L5687-L5688) |
| Counts are kept per (sub)transaction level | [pgstat.c#pgstat_count_heap_insert](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1948-L1963) |
| Commit adds i+u+d to `t_changed_tuples`; abort adds none | [pgstat.c:2134-2165](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2134-L2165), [pgstat.c:2247-2264](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2247-L2264) |
| Two-phase commit and rollback | [pgstat.c#pgstat_twophase_postcommit](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2362-L2389), [pgstat.c#pgstat_twophase_postabort](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2398-L2419) |
| Counting is off for relations without storage, with `track_counts` off, and without a collector socket | [pgstat.c#pgstat_initstats](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1751-L1784) |
| Sending happens at idle, throttled to 500 ms, forced at exit | [pgstat.c:77](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L77), [pgstat.c:831-838](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L831-L838), [postgres.c:4168](../../../../raw/postgres-12/src/backend/tcop/postgres.c#L4168), [pgstat.c#pgstat_beshutdown_hook](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L3083-L3094) |
| Send failures are ignored, so changes can be lost; the docs state the loss for the dead-tuple count | [pgstat.c#pgstat_send](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4341-L4360), [maintenance.sgml:779-784](../../../../raw/postgres-12/doc/src/sgml/maintenance.sgml#L779-L784) |
| Collector sets or adds `changes_since_analyze`; truncate does not reset it | [pgstat.c:5953](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5953), [pgstat.c:5979-5986](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5979-L5986) |
| View column and reader function; 0 for no entry | [system_views.sql:568](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L568), [pgstatfuncs.c#pg_stat_get_mod_since_analyze](../../../../raw/postgres-12/src/backend/utils/adt/pgstatfuncs.c#L184-L196) |
| Stats snapshot cached per transaction; worker freshness 10 ms | [pgstat.c:5636-5640](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5636-L5640), [pgstat.c:5682-5705](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5682-L5705) |
| Threshold formula, strict comparison, missing entry, active check | [autovacuum.c:3010-3016](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3010-L3016), [autovacuum.c:3060-3091](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3060-L3091), [autovacuum.c#AutoVacuumingActive](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3207-L3212) |
| Relkind, temp and TOAST filters | [autovacuum.c:2065-2091](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2065-L2091), [autovacuum.c:2188-2190](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2188-L2190), [autovacuum.c:2825-2827](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2825-L2827) |
| Recheck, options and skip-locked | [autovacuum.c:2789-2827](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2789-L2827), [autovacuum.c:2888-2891](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2888-L2891), [vacuum.c:576-584](../../../../raw/postgres-12/src/backend/commands/vacuum.c#L576-L584) |
| `autovacuum_enabled` and wraparound | [autovacuum.c:3026](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3026), [autovacuum.c:3046-3051](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3046-L3051) |
| ANALYZE resets only for a whole-table, non-inherited pass | [analyze.c:632-640](../../../../raw/postgres-12/src/backend/commands/analyze.c#L632-L640), [pgstat.c#pgstat_recv_analyze](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6240-L6273) |
| VACUUM does not touch the counter | [pgstat.c#pgstat_recv_vacuum](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6206-L6231) |
| Resets delete entries; reset functions revoked from PUBLIC | [pgstat.c#pgstat_recv_resetsinglecounter](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6159-L6178), [pgstat.c#pgstat_recv_resetcounter](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6093-L6122), [system_views.sql:1311-1314](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L1311-L1314) |
| No setter exists | [pg_proc.dat:5063-5067](../../../../raw/postgres-12/src/include/catalog/pg_proc.dat#L5063-L5067), [pg_proc.dat:5453](../../../../raw/postgres-12/src/include/catalog/pg_proc.dat#L5453), [pg_proc.dat:5456-5473](../../../../raw/postgres-12/src/include/catalog/pg_proc.dat#L5456-L5473), [pgstat.h#StatMsgType](../../../../raw/postgres-12/src/include/pgstat.h#L48-L69) |
| Restart keeps, recovery discards statistics | [pgstat.c:4675-4678](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4675-L4678), [xlog.c:6843-6846](../../../../raw/postgres-12/src/backend/access/transam/xlog.c#L6843-L6846) |
| GUC defaults and contexts; storage parameter defaults and lock | [guc.c#autovacuum_analyze_threshold](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2957-L2964), [guc.c#autovacuum_analyze_scale_factor](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L3404-L3411), [reloptions.c:226-234](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L226-L234), [reloptions.c:378-386](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L378-L386) |

## Open Questions

- **Docs vs source on inheritance.** [ref/analyze.sgml:253-263](../../../../raw/postgres-12/doc/src/sgml/ref/analyze.sgml#L253-L263) says autovacuum considers "inserts or updates on the parent table itself". The source counts deletes too, because `t_changed_tuples` adds `tuples_deleted` ([pgstat.c:2153-2156](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2153-L2156)). Source wins; the docs sentence is incomplete.
- **Docs vs source on the 500 ms interval.** [monitoring.sgml:232-236](../../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L232-L236) attributes the `PGSTAT_STAT_INTERVAL` limit to the collector's report. In the source the same constant also throttles each backend's sends ([pgstat.c:831-838](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L831-L838)) and sets the freshness a normal backend accepts when reading the file ([pgstat.c:5682-5705](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5682-L5705)). Both are true; the docs describe only one use.
- **Still source-only.** The [Measurement Script](#measurement-script) covers counting, the idle-session hold, the resets and the threshold decision. These claims remain source-only: two-phase commit counting (it needs a non-zero `max_prepared_transactions`), speculative-insertion counting (it needs a concurrent conflict), materialized-view refresh counting, the TOAST, temporary-table and partitioned-table exclusions, `VACOPT_SKIP_LOCKED`, UDP message loss, and the statistics reset at recovery.
- **Build options differ from the earlier v12 measurements.** This host has no readline or zlib headers, and its gcc 15 defaults to C23, under which a default-dialect build of 12.2 stopped at the `typedef unsigned char bool` in `c.h`. That typedef is compiled only when `HAVE_STDBOOL_H` is unset or `SIZEOF_BOOL` is not 1 ([c.h:302-308](../../../../raw/postgres-12/src/include/c.h#L302-L308)). `HAVE_STDBOOL_H` comes from autoconf's `AC_HEADER_STDBOOL` probe ([configure.in:1312](../../../../raw/postgres-12/configure.in#L1312)), whose test program is generated by autoconf and is not in the pinned tree, so the pin does not show why the probe failed under C23. The build failure is observed, not explained from source. So the script configures with `--without-readline --without-zlib CFLAGS="-O2 -std=gnu99"`. Other v12 pages used default `configure` options. None of these options touches the statistics or autovacuum code; see [Non-default settings in the measurement](#non-default-settings-in-the-measurement).
- **How quickly the launcher reaches a given database** depends on the number of databases, `autovacuum_max_workers` and how long workers stay busy. This page gives the documented target (one worker per database per `autovacuum_naptime`) but does not trace the launcher's scheduling code (`launcher_determine_sleep()`, `rebuild_database_list()`, `do_start_worker()`).

## Source References

- [pgstat.c#pgstat_report_stat](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L813-L914)
- [pgstat.c#AtEOXact_PgStat](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2094-L2172)
- [pgstat.c#AtEOSubXact_PgStat](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2181-L2269)
- [pgstat.c#pgstat_report_analyze](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1438-L1482)
- [pgstat.c#pgstat_recv_tabstat](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5910-L6007)
- [pgstat.c#pgstat_recv_analyze](../../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6240-L6273)
- [pgstat.h#PgStat_StatTabEntry](../../../../raw/postgres-12/src/include/pgstat.h#L633-L662)
- [autovacuum.c#do_autovacuum](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L1933-L2609)
- [autovacuum.c#table_recheck_autovac](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2774-L2918)
- [autovacuum.c#relation_needs_vacanalyze](../../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2958-L3096)
- [analyze.c#do_analyze_rel](../../../../raw/postgres-12/src/backend/commands/analyze.c#L295-L691)
- [heapam.c#heap_update](../../../../raw/postgres-12/src/backend/access/heap/heapam.c#L2893-L3768)
- [pgstatfuncs.c#pg_stat_get_mod_since_analyze](../../../../raw/postgres-12/src/backend/utils/adt/pgstatfuncs.c#L184-L196)
- [system_views.sql#pg_stat_all_tables](../../../../raw/postgres-12/src/backend/catalog/system_views.sql#L552-L581)
- [guc.c#autovacuum_analyze_threshold](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L2957-L2964)
- [reloptions.c#autovacuum_analyze_threshold](../../../../raw/postgres-12/src/backend/access/common/reloptions.c#L226-L234)
- [maintenance.sgml#autovacuum](../../../../raw/postgres-12/doc/src/sgml/maintenance.sgml#L715-L805)

## Navigation

- [v12/index](../../index.md)
- [wiki index](../../../index.md)
- [versions](../../../versions.md)
- [PostgreSQL 12 Codebase Navigation Guide (unverified)](../../codebase-navigation-guide.md)
- [Wiki Glossary (unverified)](../../../glossary.md)
- [n_mod_since_analyze glossary entry](../../../glossary.md#n_mod_since_analyze)
