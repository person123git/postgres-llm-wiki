---
type: question
version: 19
pinned_commit: 5c839a2a08b9b87a349be97371fac6c5a2873b10
verified: false
verified_by_agent: not yet
---

# PostgreSQL 19 Autovacuum and VACUUM: Parallel Workers, Table Scoring, and Setting Pages All-Visible During Reads (unverified)

## Contents

- [Question](#question)
- [Answer](#answer)
  - [Short Answer](#short-answer)
  - [1. Parallel autovacuum workers](#1-parallel-autovacuum-workers)
  - [2. Autovacuum table scoring (prioritization)](#2-autovacuum-table-scoring-prioritization)
  - [3. Setting pages all-visible during read-only query scans](#3-setting-pages-all-visible-during-read-only-query-scans)
  - [Source Commit History](#source-commit-history)
- [Context Reviewed](#context-reviewed)
- [Evidence Map](#evidence-map)
- [Open Questions](#open-questions)
- [Source References](#source-references)
- [Navigation](#navigation)

## Question

Follow AGENTS.md. In PostgreSQL 19, create a question document to explain all these subjects related to autovacuum: Autovacuum can now use parallel workers, which can be configured with the new `autovacuum_max_parallel_workers` setting, and a new autovacuum scoring system helps prioritize tables to vacuum. PostgreSQL 19 further enhances VACUUM with a new strategy that can automatically reduce future vacuuming work by marking pages as all-visible in the visibility map while they're being queried.

## Answer

### Short Answer

All three statements are true for the pinned PostgreSQL 19.0 release (the `REL_19_0` tag on the `REL_19_STABLE` branch, commit `5c839a2a08b9b87a349be97371fac6c5a2873b10`, stamped `19.0`, tagged 2026-11-16). They are three independent features:

1. **Parallel autovacuum.** An autovacuum worker can now hand its **index** vacuuming and index cleanup phases to parallel workers, exactly like manual `VACUUM (PARALLEL)`. The new [GUC](../../../glossary.md#guc) `autovacuum_max_parallel_workers` caps how many parallel workers a *single* autovacuum worker may use; it defaults to `0`, which keeps autovacuum serial. A per-table reloption ([storage parameter](../../../glossary.md#storage-parameter)) `autovacuum_parallel_workers` requests a specific degree [autovacuum.c#parallel-workers](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2966-L2985) [vacuumparallel.c#compute-workers](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L786-L847) [config.sgml#autovacuum_max_parallel_workers](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L9842-L9867).

2. **Table scoring (prioritization).** When an autovacuum worker has collected the tables that need work in a database, it now computes a numeric **score** per table and processes them in descending score order, so the most urgent tables go first. Five `*_score_weight` GUCs tune the components, and setting all five to `0.0` disables sorting entirely [autovacuum.c#AutoVacuumScores](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L330-L343) [autovacuum.c#sort-by-score](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2335-L2346) [autovacuum.c#score-comparator](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1931-L1942).

3. **Setting pages all-visible during read-only scans.** Ordinary read-only query table scans (seq scan, index scan, index-only scan, sample scan, TID-range scan, bitmap heap scan) can now set all-visible bits in the [visibility map](../../../glossary.md#visibility-map) (VM) as a side effect of on-access [pruning](../../../glossary.md#pruning). That side effect has the same trigger as on-access pruning itself: the page's `pd_prune_xid` must be valid and old enough to be removable, and the page must be full or have less free space than its [fillfactor](../../../glossary.md#fillfactor) target, never less than 10% of the block. A page with plenty of free space is never marked by a read [pruneheap.c#prune-trigger](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L288-L323). Reads do not set all-frozen bits, because the read path passes `HEAP_PAGE_PRUNE_SET_VM` without `HEAP_PAGE_PRUNE_FREEZE`; `VACUUM` is the path that passes both today. Before `b46e1e54d07` added this read path, only `VACUUM` and `COPY ... FREEZE` set visibility-map bits, as the release note says [release-19.sgml#all-visible-scans](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L938-L952). A normal `VACUUM` can skip ranges of all-visible pages, which is how this "reduces future vacuuming work"; it may still scan some of them, for read-ahead or to freeze them eagerly, and an [aggressive VACUUM](../../../glossary.md#aggressive-vacuum) must still scan every page that is not all-frozen. When on-access pruning newly marks a page all-visible, it also records the page's actual free space in the [free space map](../../../glossary.md#free-space-map) (FSM); this closes a post-beta1 gap that could leave the FSM stale after `VACUUM` began skipping that page [pruneheap.c#heap_page_prune_opt](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L243-L415) [pruneheap.c#set_all_frozen](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L524-L549) [vacuumlazy.c#vacuum-uses-flag](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L2050-L2056) [execUtils.c#ScanRelIsReadOnly](../../../../raw/postgres-19/src/backend/executor/execUtils.c#L739-L758) [vacuumlazy.c#vm-skip](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L41-L67).

The three features touch different layers (the autovacuum daemon, the autovacuum scheduling logic, and the heap access method's read path), and each can be followed on its own. They do meet at one point. When reads have marked most pages all-visible, `VACUUM` scans fewer pages and may leave `pg_class.reltuples` at `-1` (unknown). The scoring code treats a negative `reltuples` as `0`, so that table's thresholds shrink and its scores grow; see [Side effect: fewer scanned pages for VACUUM's tuple-count estimate](#side-effect-fewer-scanned-pages-for-vacuums-tuple-count-estimate) [vacuum.c#vac_estimate_reltuples](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L1365-L1374) [autovacuum.c#reltuples-zero](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3289-L3291). Each feature is detailed below, followed by the per-feature [Source Commit History](#source-commit-history). The v19 release notes open with a major-features list whose last entry names "Parallel autovacuum of table indexes" and "autovacuum prioritization through a new scoring system"; `f94f8b18d3b` reworded and reordered that list after the `135b867a530` pin [release-19.sgml#major-features-autovacuum](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L67-L74).

---

### 1. Parallel autovacuum workers

#### What it does

[Parallel vacuum](../../../glossary.md#parallel-vacuum) (parallelizing the **index** bulk-delete and index cleanup phases across worker processes) has existed for manual `VACUUM` since v13. The pinned history shows this: `40d964ec99` ("Allow vacuum command to process indexes in parallel", 2020-01-20) first appears in `REL_13_BETA1`, and the 19 commit `bf42705c7d` names it as the commit that "introduced parallel vacuum in v13". PostgreSQL 19 lets the [autovacuum](../../../glossary.md#autovacuum) daemon use the same machinery. The file that implements it now says so in its header: it is "Support routines for parallel vacuum and autovacuum execution" [vacuumparallel.c#header](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1-L34).

Only the index phases are parallelized; the heap scan is not. The new GUC documentation makes this explicit: the limit "applies specifically to the index vacuuming and index cleanup phases," and it is "the per-autovacuum worker equivalent of the `PARALLEL` option of the `VACUUM` command" [config.sgml#autovacuum_max_parallel_workers](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L9842-L9867). Since `0a2e7a0b4c` (docs only, post-RC1) the same entry also says the GUC can be set only in `postgresql.conf` or on the server command line, and that the per-table storage parameter can reduce the limit for one table; that matches the `PGC_SIGHUP` [GUC context](../../../glossary.md#guc-context) and the `max_workers` cap described below.

#### How a table gets parallel workers (normal path)

`VacuumParams` carries an `nworkers` field with these semantics: `0` = choose automatically from the number of indexes, `-1` = parallelism disabled, `> 0` = request that many [vacuum.h#nworkers](../../../../raw/postgres-19/src/include/commands/vacuum.h#L245-L250).

For autovacuum, `table_recheck_autovac()` fills `nworkers` from the per-table reloption `autovacuum_parallel_workers`:

- reloption `0` → `nworkers = -1` (parallel vacuum disabled for this table);
- reloption `> 0` → `nworkers =` that value;
- reloption `-1` (the default) → falls through with `nworkers = 0` (automatic)

[autovacuum.c#nworkers-from-reloption](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2966-L2985).

The reloption itself is defined as a heap reloption with default `-1`, minimum `-1`, maximum `1024`, taking `ShareUpdateExclusiveLock` to set (so `ALTER TABLE ... SET (autovacuum_parallel_workers = N)` does not block reads/writes and takes effect on the next autovacuum of the table) [reloptions.c#reloption-def](../../../../raw/postgres-19/src/backend/access/common/reloptions.c#L239-L247) [reloptions.c#reloption-parse](../../../../raw/postgres-19/src/backend/access/common/reloptions.c#L2081-L2082).

#### The per-autovacuum-worker cap

`parallel_vacuum_compute_workers()` is where the degree is finally chosen. The key v19 change is the source of the cap: an autovacuum worker uses `autovacuum_max_parallel_workers`, while a regular backend running manual `VACUUM` uses `max_parallel_maintenance_workers` [vacuumparallel.c#compute-workers](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L786-L847):

```c
max_workers = AmAutoVacuumWorkerProcess() ?
    autovacuum_max_parallel_workers :
    max_parallel_maintenance_workers;

/* ... */
if (!IsUnderPostmaster || max_workers == 0)
    return 0;
```

So a `max_workers` of `0` short-circuits to no parallelism. Because `autovacuum_max_parallel_workers` defaults to `0`, **autovacuum is serial out of the box**; you opt in by raising the GUC [globals.c#default-0](../../../../raw/postgres-19/src/backend/utils/init/globals.c#L148). The function then counts the indexes that support parallel vacuum and have at least `min_parallel_index_scan_size` blocks; a smaller index is skipped. The leader takes one of those indexes itself, so at least two are needed for any worker. The result is capped by `max_workers` [vacuumparallel.c#cap](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L810-L846). The documentation adds that the actual number of workers is further limited by `max_parallel_workers` [config.sgml#further-limited](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L9855-L9856).

The degree therefore passes through these values, in this order:

| Value | Meaning | Source | Live or stored | Later use |
|---|---|---|---|---|
| `autovacuum_parallel_workers` | Per-table request: `-1` automatic, `0` off, `N` request `N` | table reloption in `pg_class.reloptions` | stored; read when the worker rechecks the table | mapped to `nworkers` [autovacuum.c#nworkers-from-reloption](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2966-L2985) |
| `VacuumParams.nworkers` | `0` automatic, `-1` disabled, `N` requested | `table_recheck_autovac()` | live, per table | `nrequested` argument [vacuum.h#nworkers](../../../../raw/postgres-19/src/include/commands/vacuum.h#L245-L250) |
| `max_workers` | Cap: `autovacuum_max_parallel_workers` in an autovacuum worker, else `max_parallel_maintenance_workers` | GUCs | live; `autovacuum_max_parallel_workers` changes on reload | `0` returns no parallelism; otherwise the final cap |
| `nindexes_parallel` | Eligible indexes minus the one the leader takes | index AM flags and index size | live, per table | degree is `Min(nrequested, nindexes_parallel)` when a degree was requested, else `nindexes_parallel` [vacuumparallel.c#cap](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L810-L846) |
| `max_parallel_workers` | Cluster-wide parallel worker limit | GUC | live | further limits the workers actually launched [config.sgml#further-limited](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L9855-L9856) |

#### Cost-delay propagation to parallel workers (new infrastructure)

[Cost-based vacuum delay](../../../glossary.md#vacuum-cost-delay) makes a vacuuming process nap after it has spent a cost budget. Manual `VACUUM` workers inherit static cost-delay settings. An autovacuum leader's cost-delay parameters, however, can change mid-table, through a config reload or the autovacuum balancing algorithm. So v19 added a [dynamic shared memory](../../../glossary.md#dynamic-shared-memory) struct, `PVSharedCostParams`, with a generation counter [vacuumparallel.c#cost-params-header](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L21-L26) [vacuumparallel.c#propagate](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L652-L737):

1. The leader writes its current parameters into the struct and bumps the generation.
2. Each parallel worker, at its own delay point, compares the generation with the one it last saw.
3. When the generation changed, the worker copies the shared values into its local `VacuumCost*` state.

The struct carries the cost delay, cost limit, the three page costs, and, since `fb112cbf748`, `track_cost_delay_timing`; before that fix a worker kept the timing setting it had at launch, so `pg_stat_progress_vacuum.delay_time` could miss or keep counting the workers' naps after the setting changed [vacuumparallel.c#PVSharedCostParams](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L69-L91) [vacuumparallel.c#parallel_vacuum_set_cost_parameters](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L638-L650).

The leader sets the struct up only when the parallel context actually has workers. Since `4331d20f4d5`, a context that fell back to zero workers and no DSM segment skips it, instead of registering a detach callback on a NULL segment and crashing [vacuumparallel.c#cost-params-init](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L462-L478).

A worker refreshes at the vacuum delay point, before the cost check, so a newly enabled delay takes effect promptly [vacuum.c#delay-point-refresh](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2476-L2484). Since `e7d7e047b22`, `vacuum_delay_point()` first returns at once, with no refresh and no sleep, whenever interrupts cannot be processed, for example while a lock is held [vacuum.c#no-delay-while-holding-interrupts](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2462-L2468).

There are now **three** places that push the leader's parameters into that shared struct. The first is the config-reload branch, which an autovacuum worker takes when `ConfigReloadPending` is set [vacuum.c#reload-propagate](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2495-L2506). The second was added post-beta3 by `4af0528a0e4`: after each nap, `vacuum_delay_point()` calls `AutoVacuumUpdateCostLimit()` to rebalance the limit across the currently running autovacuum workers, and an autovacuum worker now propagates that rebalanced value too [vacuum.c#rebalance-propagate](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2604-L2615). The third, from `4a80214270a`, covers the time when the leader has handed its index work to the parallel workers and is only waiting for them, so it never reaches its own delay point: on every wakeup of `WaitForParallelWorkersToFinish()`, an autovacuum leader calls `parallel_vacuum_refresh_cost_params()`, which processes a pending config reload or else recomputes its share of the cost limit, then propagates the result [parallel.c#wait-loop-refresh](../../../../raw/postgres-19/src/backend/access/transam/parallel.c#L820-L829) [vacuumparallel.c#parallel_vacuum_refresh_cost_params](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L739-L771). So that a waiting leader wakes up when the number of balanced autovacuum workers changes, `autovac_recalculate_workers_for_balance()` now sets the latch of every balanced worker whenever that count changes [autovacuum.c#wake-balanced-workers](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1819-L1846). The rebalance code at the delay point is:

```c
AutoVacuumUpdateCostLimit();

if (AmAutoVacuumWorkerProcess())
    parallel_vacuum_propagate_shared_delay_params();
```

Before that commit only a config reload could move the shared value, so between two `SIGHUP`s the parallel workers kept applying the limit captured when the DSM was set up: when a second autovacuum worker joined the balance and halved the leader's limit, the parallel workers went on spending the old, higher budget — up to twice the configured one, or half of it in the opposite direction. The `AmAutoVacuumWorkerProcess()` gate matters because parallel vacuum workers run the same delay point but are plain [background workers](../../../glossary.md#background-worker), never autovacuum workers, so they cannot overwrite the leader's shared parameters [vacuumparallel.c#parallel_vacuum_main-statusFlags](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1251-L1270).

#### One cost limit shared by the leader and its workers (`bf42705c7d`, post-RC1)

The propagation above makes every process use the same `vacuum_cost_delay` and `vacuum_cost_limit`. Until `bf42705c7d`, each process then treated that limit as its own budget, so a leader with two workers could spend up to three times the limit. The 19.0 release changes the parallel delay formula so the limit is shared. The commit message gives the reason for shipping this in 19 only: autovacuum divides `autovacuum_vacuum_cost_limit` among the autovacuum workers so their sum stays under it, and parallel workers are not counted in that division, so parallel autovacuum would otherwise overrun the budget. The release notes file it under "Migration to Version 19" and warn that `VACUUM` with parallel workers and cost-based delay enabled might run slower than in previous releases [release-19.sgml#migration](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L85-L87) [release-19.sgml#shared-parallel-cost](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L356-L379).

Terms for the formula:

- `vacuum_cost_delay` and `vacuum_cost_limit` are the process's current values. An autovacuum worker takes them from the table's storage parameters, else from `autovacuum_vacuum_cost_delay` (boot value `2` ms) and `autovacuum_vacuum_cost_limit` (boot value `-1`, meaning use `vacuum_cost_limit`, boot value `200`). It then divides the limit among the balanced autovacuum workers, but only when the table sets neither a cost-limit nor a cost-delay storage parameter, which is what makes the worker take part in balancing (`wi_dobalance`). A limit from a storage parameter is used as is, and a table with only a cost-delay storage parameter keeps the undivided GUC limit [autovacuum.c#at_dobalance](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3000-L3006) [autovacuum.c#VacuumUpdateCosts](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1682-L1701) [autovacuum.c#AutoVacuumUpdateCostLimit](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1755-L1785) [guc_parameters.dat#autovacuum_vacuum_cost](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L214-L232) [guc_parameters.dat#vacuum_cost](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3341-L3356).
- `VacuumCostBalanceLocal` is the cost this process has incurred since its last nap, and the shared balance is the sum over all participating processes.
- `nworkers` is the number of processes currently active in the parallel phase, read from `VacuumActiveNWorkers`, which counts the leader too [vacuum.c#compute_parallel_delay](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2622-L2691).

A process naps only when the shared balance has reached the limit and its own balance exceeds half its share, `0.5 * vacuum_cost_limit / nworkers`; that gate is unchanged. The nap length is what changed [vacuum.c#parallel-nap](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2666-L2683):

| | Non-parallel vacuum | Parallel vacuum before `bf42705c7d` | Parallel vacuum at 19.0 |
|---|---|---|---|
| Nap length (ms) | `delay * balance / limit` | `delay * local_balance / limit` | `delay * local_balance * nworkers / limit` |
| Cap on one nap | `delay * 4` | `delay * 4` | `Min(delay * 4 * nworkers, 1000)` |

Multiplying by `nworkers` means each process sleeps as if it alone had spent the cost of all `nworkers` processes, so together they consume roughly one limit's worth per delay period. The one-second cap exists because a longer `pg_usleep()` would keep the process from answering latches and signals promptly. The non-parallel branch keeps the old `delay * 4` cap, now applied inside that branch [vacuum.c#non-parallel-nap](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2519-L2531).

Worked example, using the boot values and no storage parameters: a single autovacuum worker runs with `vacuum_cost_delay = 2` ms and `vacuum_cost_limit = 200`. With the leader and two parallel workers active, `nworkers = 3`. A process with `local_balance = 200` used to nap `2 * 200 / 200 = 2` ms; at 19.0 it naps `2 * 200 * 3 / 200 = 6` ms, below the cap `Min(2 * 4 * 3, 1000) = 24` ms. These numbers are computed from the formula, not measured.

Manual `VACUUM (PARALLEL)` takes the same code path but is unaffected by default, because `vacuum_cost_delay` boots at `0`. `VacuumUpdateCosts()` sets `VacuumCostActive` only when the delay is above zero, and `vacuum_delay_point()` returns before computing any nap while it is false. The change matters for manual `VACUUM` only when a session or the configuration sets a non-zero `vacuum_cost_delay` (`PGC_USERSET`, so `SET` in the session is enough) [guc_parameters.dat#vacuum_cost](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3341-L3356) [autovacuum.c#VacuumCostActive](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1703-L1715) [vacuum.c:2512](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2512).

#### When no parallelism happens (edge cases)

- `autovacuum_max_parallel_workers = 0` (default) → serial [vacuumparallel.c#compute-workers](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L804-L805).
- Per-table `autovacuum_parallel_workers = 0` → `nworkers = -1` → parallel disabled for that table [autovacuum.c#nworkers-from-reloption](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2970-L2976).
- Fewer than two suitable, large-enough indexes → degree resolves to `0` [vacuumparallel.c#index-eligibility](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L807-L837).
- Standalone backend (`!IsUnderPostmaster`) → no parallelism [vacuumparallel.c#standalone](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L800-L805).
- No DSM segment can be created (the maximum number of segments is reached) → the parallel context falls back to the leader's private memory with zero workers, and since `4331d20f4d5` the leader then skips the shared cost parameters instead of crashing [vacuumparallel.c#cost-params-init](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L462-L478).

Parallel workers are plain background workers, so a test of `AmAutoVacuumWorkerProcess()` inside index-AM code returns false in them even when an autovacuum worker launched them. GIN used that test to decide whether to stop its pending-list cleanup at the tail seen at the start, as autovacuum does, or to empty the list fully, as manual `VACUUM` does, so parallel workers of an autovacuum emptied it fully. `5fd77f6bb60` added `IndexVacuumInfo.is_autovacuum`, which parallel workers copy from the shared parallel-vacuum state, and GIN now tests that field [genam.h#is_autovacuum](../../../../raw/postgres-19/src/include/access/genam.h#L57) [vacuumparallel.c:1135](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1135) [ginvacuum.c#ginbulkdelete-pending-list](../../../../raw/postgres-19/src/backend/access/gin/ginvacuum.c#L657-L667).

The same background-worker identity broke `DROP DATABASE ... WITH (FORCE)` for non-superusers until `2761a3c351` (post-RC1). `TerminateOtherDBBackends()` already let a role with `pg_signal_backend` terminate an autovacuum worker, which advertises no role in its `PGPROC`. Its parallel workers, however, advertise the bootstrap superuser, so the superuser check refused them with "permission denied to terminate process". At 19.0 a parallel worker whose lock-group leader advertises no role is checked against the leader's role instead, so the command terminates both. The check is not specific to autovacuum: per its comment, it also covers the parallel workers of a [background worker](../../../glossary.md#background-worker) that runs with no user name [procarray.c#TerminateOtherDBBackends-parallel-workers](../../../../raw/postgres-19/src/backend/storage/ipc/procarray.c#L3882-L3934).

#### GUC / reloption scope

| Setting | Kind | Context → apply scope | Default | Range |
|---|---|---|---|---|
| `autovacuum_max_parallel_workers` | GUC `int` | `PGC_SIGHUP` → **reload** | `0` | `0` … `MAX_PARALLEL_WORKER_LIMIT` |
| `autovacuum_parallel_workers` | table reloption `int` | `ShareUpdateExclusiveLock` → set via `ALTER TABLE`; effective next autovacuum | `-1` (auto) | `-1` … `1024` |

`autovacuum_max_parallel_workers` is `PGC_SIGHUP`, so a config reload (`SELECT pg_reload_conf()` or `SIGHUP`) is enough — no restart [guc_parameters.dat#autovacuum_max_parallel_workers](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L172-L178) [miscadmin.h#extern](../../../../raw/postgres-19/src/include/miscadmin.h#L183).

#### Tests

The core commit shipped a dedicated TAP test module, `src/test/modules/test_autovacuum/`, whose single test `t/001_parallel_autovacuum.pl` drives autovacuum with `autovacuum_max_parallel_workers` set and checks that parallel workers run [001_parallel_autovacuum.pl](../../../../raw/postgres-19/src/test/modules/test_autovacuum/t/001_parallel_autovacuum.pl#L1-L46). `4af0528a0e4` added a third case to it for the rebalance path: it holds the leader at the existing `autovacuum-start-parallel-vacuum` [injection point](../../../glossary.md#injection-point) after it has taken the shared-parameter snapshot (balance 1, limit 500), lets a second autovacuum worker in another database join the balance (balance 2, limit 250) and holds it at the new `autovacuum-worker-cost-balanced` point, then resumes the leader and requires the parallel workers' first parameter load to report 250 [001_parallel_autovacuum.pl#rebalance](../../../../raw/postgres-19/src/test/modules/test_autovacuum/t/001_parallel_autovacuum.pl#L181-L256) [autovacuum.c#cost-balanced-injection-point](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2506-L2513). The second hold is load-bearing: a second worker allowed to finish would put the balance back to 1 before the leader wakes. `fb112cbf748` extended the config-reload case to turn `track_cost_delay_timing` on as well and to require the worker's parameter-load message to report `track_cost_delay_timing=yes` [001_parallel_autovacuum.pl#reload-case](../../../../raw/postgres-19/src/test/modules/test_autovacuum/t/001_parallel_autovacuum.pl#L145-L169). `2761a3c351` added a fourth case: it holds a parallel worker at the new `parallel-vacuum-worker-start` injection point, runs `DROP DATABASE regress_db2 WITH (FORCE)` as a non-superuser member of `pg_signal_backend`, and requires no error and a log line showing the parallel worker was terminated [001_parallel_autovacuum.pl#drop-database-force](../../../../raw/postgres-19/src/test/modules/test_autovacuum/t/001_parallel_autovacuum.pl#L258-L298) [vacuumparallel.c#worker-start-injection-point](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1273-L1274). The wait-loop refresh from `4a80214270a` has no test at the 19.0 pin: its message says a regression test "will be added in a separate commit", and the only later commits in the pinned history that touch `src/test/modules/test_autovacuum/` are `fb112cbf748`, `2761a3c351`, and `1212d5d33b` (which lets the new test role log in on Windows), none of which tests it. The shared cost limit from `bf42705c7d` also has no test; that commit changed only `vacuum.c` and three documentation files.

#### Causal summary: parallel autovacuum

1. **Initial state.** `autovacuum_max_parallel_workers` boots at `0`, so an autovacuum worker's `max_workers` is `0` and every table is vacuumed serially [globals.c#default-0](../../../../raw/postgres-19/src/backend/utils/init/globals.c#L148).
2. **Input.** An administrator raises the GUC and reloads; a table may also carry `autovacuum_parallel_workers` [guc_parameters.dat#autovacuum_max_parallel_workers](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L172-L178).
3. **Transformation.** `table_recheck_autovac()` maps the reloption to `nworkers`, and `parallel_vacuum_compute_workers()` turns it into a degree: eligible indexes minus the leader's one, capped by `max_workers` [autovacuum.c#nworkers-from-reloption](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2966-L2985) [vacuumparallel.c#compute-workers](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L786-L847).
4. **Interaction.** The leader publishes its cost parameters in `PVSharedCostParams` at reload, after each nap's rebalance, and while it waits; the workers pick them up at their delay points [vacuum.c#rebalance-propagate](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2604-L2615) [parallel.c#wait-loop-refresh](../../../../raw/postgres-19/src/backend/access/transam/parallel.c#L820-L829).
5. **Observed result.** Index vacuuming and cleanup run in parallel, and since `bf42705c7d` the leader and its workers together spend about one cost limit per delay period [vacuum.c#parallel-nap](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2666-L2683).

---

### 2. Autovacuum table scoring (prioritization)

#### What it does

Before v19, an autovacuum worker processed the tables that needed work in the order it found them while scanning `pg_class`. The pinned history records this in the message of `d7965d65fc5`, the 19 commit that replaced it: the worker "adds it to the end of a list" and "processes the tables in the same order as the list". v19 adds "rudimentary table prioritization": the worker computes a **score** for every candidate table and sorts the work list so higher-scoring (more urgent) tables are vacuumed/analyzed first. This changes only the **order** of processing within one worker's pass; it does not change *which* tables are eligible, nor the launcher's choice of which database to visit next.

#### How the score is computed

`relation_needs_vacanalyze()` is the function that decides whether a table needs vacuum/analyze. v19 extended it to also fill an `AutoVacuumScores` out-parameter — a `max` plus five component scores [autovacuum.c#AutoVacuumScores](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L330-L343) [autovacuum.c#relation_needs_vacanalyze](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3093-L3107):

```c
typedef struct
{
    double  max;       /* maximum of all values below */
    double  xid;       /* transaction ID component */
    double  mxid;      /* multixact ID component */
    double  vac;       /* vacuum component */
    double  vac_ins;   /* vacuum insert component */
    double  anl;       /* analyze component */
} AutoVacuumScores;
```

Each component is roughly "how far past its threshold is this table," scaled by a weight:

- **Freeze components.** `xid`/`mxid` = age divided by the respective `*_freeze_max_age`, then multiplied by the weight; `mxid` measures [MultiXact](../../../glossary.md#multixact) age. If a table is past its (weight-adjusted) [failsafe](../../../glossary.md#vacuum-failsafe) age, the score is raised aggressively via `pow()` so tables near [wraparound](../../../glossary.md#wraparound) dominate [autovacuum.c#freeze-score](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3224-L3270). The `pow()` step now runs only when the unweighted component already exceeds `1.0` (`1bda0b23bce`, post-beta3). A weight above `1.0` divides the failsafe age, so a large weight can pull it below `*_freeze_max_age`; a table could then pass the failsafe age with a component below `1.0`, and raising that to a power above `1.0` would have *lowered* its score [autovacuum.c#freeze-score-pow-guard](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3251-L3265). The `mxid` divisor is the per-table-clamped `effective_multixact_freeze_max_age` (from `MultiXactMemberFreezeThreshold()`), which is driven toward `0` as multixact member space fills up; v19 therefore guards it as `Max(1, multixact_freeze_max_age)`, so when the threshold reaches `0` the `mxid` component degrades to the raw multixact age instead of dividing by zero (a post-beta1 fix, `1f2297b5487`) [autovacuum.c#mxid-divisor-guard](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3224-L3234) [autovacuum.c#mxid-max-age-clamp](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3198-L3200).
- **Dead-tuple / insert / analyze components.** `vac` = dead tuples ÷ vacuum threshold, `vac_ins` = inserts ÷ insert threshold, `anl` = modified tuples ÷ analyze threshold, each multiplied by its weight. Two of them have conditions. `vac_ins` is computed only when the insert base threshold is not negative, because `-1` disables insert-driven vacuums [guc_parameters.dat#autovacuum_vacuum_insert_threshold](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L249-L256). `anl` is never computed for [TOAST](../../../glossary.md#toast) tables or `pg_statistic`, because autovacuum does not analyze them [autovacuum.c#vac-ins-anl-score](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3319-L3347).

`scores->max` is the running maximum of the components, and that single number is the table's score. Note that the eligibility decision (`*dovacuum` / `*doanalyze`) is still threshold-based and independent of the weights — weights only affect ordering, except that anti-wraparound (`force_vacuum`) still forces a vacuum regardless [autovacuum.c#force-vacuum](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3271-L3272).

One scoring pass for one table, as `relation_needs_vacanalyze()` runs it:

```text
relfrozenxid / relminmxid age  ──► xid = xid_age / freeze_max_age            (S1)
                                   mxid = mxid_age / Max(1, mxid_freeze_max_age)
         │
         ├─ age >= weight-adjusted failsafe age AND component > 1.0 ?
         │      yes ─► component = pow(component, Max(1, age / 100,000,000))   (S2)
         │      no  ─► unchanged
         ▼
xid *= freeze weight; mxid *= multixact weight; max = Max(xid, mxid)           (S3)
force_vacuum (age past *_freeze_max_age) ─► dovacuum = true, whatever the score
         │
         ▼  (only when the table has cumulative statistics)
vac     = dead tuples / vacuum threshold      × weight ─► max = Max(max, vac)  (S4)
vac_ins = inserts / insert threshold          × weight ─► only if insert base threshold >= 0
anl     = modified tuples / analyze threshold × weight ─► not for TOAST or pg_statistic
         │
         ▼
do_autovacuum(): table that needs work ─► TableToProcess { oid, score = max }   (S5)
all five weights 0.0 ? ─► no sort ; otherwise ─► list_sort() descending by score
```

- S1–S3: [autovacuum.c#freeze-score](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3208-L3272).
- S4 runs only when the table has an entry in the [cumulative statistics](../../../glossary.md#cumulative-statistics) system: [autovacuum.c#stats-gate](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3274-L3284) [autovacuum.c#vac-ins-anl-score](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3319-L3347).
- S5: [autovacuum.c#collect](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2104-L2119) [autovacuum.c#escape-hatch](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2335-L2346).

#### How tables are sorted

`do_autovacuum()` builds a list of `TableToProcess { oid, score }`, storing `scores.max` for each table that needs work [autovacuum.c#TableToProcess](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L345-L352) [autovacuum.c#collect](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2104-L2119). After collecting both ordinary tables and TOAST tables, it sorts the list in **descending** score order [autovacuum.c#comparator](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1931-L1942):

```c
return (t2->score < t1->score) ? -1 : (t2->score > t1->score) ? 1 : 0;
```

#### The five score-weight GUCs (and the escape hatch)

There is one weight per component, all `real`, `PGC_SIGHUP` (reload), default `1.0`, range `0.0`–`10.0`:

| GUC | Component | Definition |
|---|---|---|
| `autovacuum_freeze_score_weight` | `xid` | [guc_parameters.dat#L164-L170](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L164-L170) |
| `autovacuum_multixact_freeze_score_weight` | `mxid` | [guc_parameters.dat#L197-L203](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L197-L203) |
| `autovacuum_vacuum_score_weight` | `vac` | [guc_parameters.dat#L275-L281](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L275-L281) |
| `autovacuum_vacuum_insert_score_weight` | `vac_ins` | [guc_parameters.dat#L241-L247](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L241-L247) |
| `autovacuum_analyze_score_weight` | `anl` | [guc_parameters.dat#L138-L144](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L138-L144) |

Setting **all five** weights to `0.0` is a deliberate escape hatch: `do_autovacuum()` skips `list_sort()` entirely in that case, restoring the old unsorted behavior [autovacuum.c#escape-hatch](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2335-L2346).

> Documentation note: the v19 release notes list all five score-weight parameters, including `autovacuum_vacuum_insert_score_weight` [release-19.sgml#score-weight-list](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L1752-L1762) [guc_parameters.dat#vacuum-insert-score-weight](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L241-L247), matching the source definition [autovacuum.c#weight-globals](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L137-L141). At the earlier `cdae794a` pin the release-note link text dropped the `autovacuum_` prefix from this one parameter; that typo was fixed on the v19 line by `1a7fa06dbcd` (in the `cdae794a..01c544e1` repin range).

#### Monitoring: `pg_stat_autovacuum_scores`

A companion commit added a system view, `pg_stat_autovacuum_scores`, exposing each table's overall and component scores plus the do-vacuum/do-analyze/for-wraparound decisions, sourced from `pg_stat_get_autovacuum_scores()` [system_views.sql#pg_stat_autovacuum_scores](../../../../raw/postgres-19/src/backend/catalog/system_views.sql#L798-L814):

```sql
CREATE VIEW pg_stat_autovacuum_scores AS
    SELECT
        s.oid AS relid,
        n.nspname AS schemaname,
        c.relname AS relname,
        s.score,
        s.xid_score,
        s.mxid_score,
        s.vacuum_score,
        s.vacuum_insert_score,
        s.analyze_score,
        s.do_vacuum,
        s.do_analyze,
        s.for_wraparound
    FROM pg_stat_get_autovacuum_scores() s
    JOIN pg_class c on c.oid = s.oid
    LEFT JOIN pg_namespace n ON n.oid = c.relnamespace;
```

The documentation promises that the view "generates its results the same way that autovacuum workers do", with the caveat that it reads current rather than pass-time source information [monitoring.sgml#pg_stat_autovacuum_scores](../../../../raw/postgres-19/doc/src/sgml/monitoring.sgml#L4524-L4540). Until `7ddb9c41a13` (post-beta3) that was untrue for TOAST tables: `do_autovacuum()` falls back to the *main* table's storage parameters when a TOAST table has none of its own, while the view scored each TOAST table from its own parameters alone, so the two could disagree on any table with `autovacuum_*` reloptions. The fix gives `pg_stat_get_autovacuum_scores()` the same fallback, and for the same reason as `do_autovacuum()` it needs two scans: a `pg_class` scan can reach a TOAST table before its main table, so a first pass builds a `reltoastrelid → av_relation` hash of the main tables' `AutoVacOpts`, and the scoring pass looks a parameterless TOAST table up in it [autovacuum.c#scores-toast-prepass](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3692-L3738) [autovacuum.c#scores-toast-fallback](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3763-L3785) [autovacuum.c#do_autovacuum-toast-fallback](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2185-L2203). The commit message notes this shape is v19-only: v20's `fad70a09ff` reworked TOAST parameter handling in autovacuum itself and was judged too intrusive to back-patch.

#### Not the same as the launcher's database scheduling

Do not confuse the new per-table score with the autovacuum *launcher's* long-standing per-database ordering. The launcher keeps an `avl_dbase` list whose `adl_score` field orders databases for round-robin scheduling [autovacuum.c#avl_dbase](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L181-L187) [autovacuum.c#db_comparator](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1118-L1124).

That ordering is not the launcher's whole policy. `do_start_worker()` gives absolute priority to any database whose `adw_frozenxid`/`adw_minmulti` (copied from `pg_database.datfrozenxid`/`datminmxid`) precedes `xidForceLimit`/`multiForceLimit`, and only for the remaining databases does it consult the `DatabaseList` — there, to skip a database processed less than `autovacuum_naptime` ago — before choosing the one with the oldest `last_autovac_time` [autovacuum.c#do_start_worker](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1213-L1275) [autovacuum.c#oldest-autovac-time](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1287-L1294) [autovacuum.c#get_database_list](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1911-L1912).

The sort direction was also wrong until recently: `db_comparator()` had passed its arguments to `pg_cmp_s32()` in the wrong order since `3b42bdb471`, so at the earlier `99e47536` pin the launcher list sorted by `adl_score` **ascending**. `b3331578b58` (2026-07-31, Nathan Bossart, back-patched through 17) swaps the arguments and restores **descending** order [autovacuum.c#db_comparator](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1118-L1124). That is a claim about sort direction only; which database a given launcher pass actually visits first still follows the `do_start_worker()` rules above. Either way, `adl_score` is unrelated to v19's table `AutoVacuumScores`.

#### Tests

The scoring *algorithm* itself ships without a dedicated regression or TAP test — the core commit touched only C, GUC data, docs, and headers (see [Source Commit History](#source-commit-history)). The `pg_stat_autovacuum_scores` *view definition* is covered by the standard `rules` regression test [rules.out#view](../../../../raw/postgres-19/src/test/regress/expected/rules.out#L1863).

#### Causal summary: table scoring

1. **Initial state.** All five weights boot at `1.0`, so sorting is on [guc_parameters.dat#L164-L170](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L164-L170).
2. **Input.** A worker scans `pg_class` in one database and calls `relation_needs_vacanalyze()` for each table, using the table's frozen-XID and MultiXact ages, its cumulative statistics counters and its stored `reltuples` [autovacuum.c#relation_needs_vacanalyze](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3093-L3107).
3. **Transformation.** Each component is a ratio to its threshold, times its weight; freeze components past the failsafe age are raised by `pow()`; the table's score is the maximum [autovacuum.c#freeze-score](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3208-L3272) [autovacuum.c#vac-ins-anl-score](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3319-L3347).
4. **Interaction.** Eligibility stays threshold-based; the score only orders the work list, and a stored `reltuples` of `-1` is read as `0`, which shrinks thresholds and raises scores [autovacuum.c#reltuples-zero](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3289-L3291).
5. **Observed result.** The worker processes its tables in descending score order, unless all five weights are `0.0` [autovacuum.c#escape-hatch](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2335-L2346).
6. **Refresh.** Scores are recomputed on every worker pass from current counters; `pg_stat_autovacuum_scores` computes them the same way on demand [monitoring.sgml#pg_stat_autovacuum_scores](../../../../raw/postgres-19/doc/src/sgml/monitoring.sgml#L4524-L4540).

---

### 3. Setting pages all-visible during read-only query scans

#### What it does

PostgreSQL maintains a per-relation visibility map (VM) with two bits per heap page: all-visible and all-frozen. These bits let [index-only scans](../../../glossary.md#index-only-scan) skip heap fetches and let `VACUUM` skip pages. Before `b46e1e54d07`, only `VACUUM` and `COPY ... FREEZE` set visibility-map bits; the release note for that commit says so ("Previously only VACUUM and COPY ... FREEZE could do this") [release-19.sgml#previously](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L946-L950). v19 lets ordinary **read-only query scans** set the all-visible bit as a side effect of *on-access pruning*, the opportunistic page cleanup that already happens while reading.

On-access pruning does not run on every page a scan reads, so neither does the VM setting. `heap_page_prune_opt()` returns early, without touching the page, unless all of these hold [pruneheap.c#prune-trigger](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L280-L323):

| Condition | Source of the value | When it fails |
|---|---|---|
| The server is not in recovery | live | a standby never prunes or sets VM bits on access |
| `pd_prune_xid` is valid | stored in the page header; set by an update, a delete, or (since `378a216187a`) an insert of non-frozen tuples [heapam.c#heap_insert-pd_prune_xid](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L2083-L2098) | a page nobody modified since its last prune is left alone |
| `pd_prune_xid` is old enough to be removable for every snapshot | live horizon (`GlobalVisTestIsRemovableXid`) | recent changes still visible to some transaction block pruning |
| The page is full, or its free space is below `Max(fillfactor target, BLCKSZ / 10)` | page header, table fillfactor | a page with plenty of free space is never pruned on access, so a read never marks it |
| The cleanup lock is available without waiting | live buffer state | a pinned or locked page is skipped |

The `pg_visibility` tests depend on this: their tables are built with "too little free space to escape on-access pruning" [pg_visibility.sql#on-access-vm](../../../../raw/postgres-19/contrib/pg_visibility/sql/pg_visibility.sql#L117-L151). Read-only scans do **not** set the all-frozen bit, because `heap_page_prune_opt()` passes `HEAP_PAGE_PRUNE_SET_VM` but not `HEAP_PAGE_PRUNE_FREEZE`; `VACUUM` passes both options [pruneheap.c#heap_page_prune_opt](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L364-L369) [pruneheap.c#set_all_frozen](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L524-L549) [vacuumlazy.c#vacuum-uses-flag](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L2050-L2056). The release note phrases the feature as "Allow query table scans to mark pages as all-visible in the visibility map" [release-19.sgml#all-visible-scans](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L938-L952).

#### Normal path

1. **Plan time / scan setup — is the scan read-only?** `ScanRelIsReadOnly()` returns true when the scanned relation is neither a result (modified) relation nor a row-mark relation [executor.h#decl](../../../../raw/postgres-19/src/include/executor/executor.h#L698) [execUtils.c#ScanRelIsReadOnly](../../../../raw/postgres-19/src/backend/executor/execUtils.c#L739-L758). All the heap-scanning executor nodes consult it: sequential [nodeSeqscan.c#read-only](../../../../raw/postgres-19/src/backend/executor/nodeSeqscan.c#L67-L85), index and index-only [nodeIndexscan.c#read-only](../../../../raw/postgres-19/src/backend/executor/nodeIndexscan.c#L117) [nodeIndexonlyscan.c#read-only](../../../../raw/postgres-19/src/backend/executor/nodeIndexonlyscan.c#L100), sample [nodeSamplescan.c#read-only](../../../../raw/postgres-19/src/backend/executor/nodeSamplescan.c#L302), TID-range [nodeTidrangescan.c#read-only](../../../../raw/postgres-19/src/backend/executor/nodeTidrangescan.c#L249), and bitmap heap [nodeBitmapHeapscan.c#read-only](../../../../raw/postgres-19/src/backend/executor/nodeBitmapHeapscan.c#L149).

2. **Flag travels on the scan descriptor.** A read-only seq scan begins with `SO_HINT_REL_READ_ONLY` set [nodeSeqscan.c#flag](../../../../raw/postgres-19/src/backend/executor/nodeSeqscan.c#L67-L85).

3. **Heap read path forwards it to pruning.** When preparing a page for a page-mode scan, `heap_prepare_pagescan()` calls on-access pruning, passing the read-only hint through [heapam.c#heap_prepare_pagescan](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L612-L641):

   ```c
   heap_page_prune_opt(scan->rs_base.rs_rd, buffer, &scan->rs_vmbuffer,
                       sscan->rs_flags & SO_HINT_REL_READ_ONLY);
   ```

   The index-fetch and other heap read entry points pass the flag the same way [heapam_handler.c#prune-opt](../../../../raw/postgres-19/src/backend/access/heap/heapam_handler.c#L2560) [heapam_indexscan.c#prune-opt](../../../../raw/postgres-19/src/backend/access/heap/heapam_indexscan.c#L260).

4. **On-access pruning requests VM-setting.** `heap_page_prune_opt()` gained a `rel_read_only` parameter; when true it adds `HEAP_PAGE_PRUNE_SET_VM` to the prune options [pruneheap.c#heap_page_prune_opt](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L243-L369) [heapam.h#flag-def](../../../../raw/postgres-19/src/include/access/heapam.h#L45):

   ```c
   params.options = HEAP_PAGE_PRUNE_ALLOW_FAST_PATH;
   if (rel_read_only)
       params.options |= HEAP_PAGE_PRUNE_SET_VM;
   ```

   Once the page passes the prune heuristic (the conditions in the table under [What it does](#what-it-does-2)), `heap_page_prune_opt()` pins the VM page *before* it tries for the heap cleanup lock, because pinning may need I/O (`b3609cd2db8`, post-beta3; the headline commit pinned it after taking the lock) [pruneheap.c#pin-vm-before-lock](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L323-L338). `prune_freeze_setup()` then asserts that the caller pinned the VM page covering this heap block, since `visibilitymap_get_status()` would otherwise silently swap the pin and leave the caller holding a stale buffer (`40cc0662ed7`) [pruneheap.c#vm-pin-assert](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L446-L452).

#### How the VM bits get set

Inside pruning, `HEAP_PAGE_PRUNE_SET_VM` becomes `PruneState.attempt_set_vm`, which seeds `set_all_visible`; `set_all_frozen` additionally requires that freezing is being attempted (only `VACUUM` freezes today, so a read scan sets all-visible but not all-frozen) [pruneheap.c#prune-state-init](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L430-L549). After scanning the page, `heap_page_will_set_vm()` decides whether to actually set the bits and, if so, what `new_vmbits` to write [pruneheap.c#will_set_vm](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L971-L1041). The same `HEAP_PAGE_PRUNE_SET_VM` flag is what `VACUUM` passes, so both paths share one VM-setting implementation [vacuumlazy.c#vacuum-uses-flag](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L2055).

#### The read-query safety valve

The feature avoids making read queries pay for an extra heap [full-page image](../../../glossary.md#full-page-image) (FPI) in [WAL](../../../glossary.md#wal). At this pin the check skips setting the VM in only one case: an on-access call that neither prunes nor freezes, on a WAL-logged relation, with WAL-logged [hint bits](../../../glossary.md#hint-bits), whose heap buffer is **already dirty** and has not been WAL-logged since the current [checkpoint](../../../glossary.md#checkpoint) began [pruneheap.c#safety-valve](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L993-L1027):

```c
if (reason == PRUNE_ON_ACCESS && !do_prune && !do_freeze &&
    RelationNeedsWAL(prstate->relation) && XLogHintBitIsNeeded())
{
    if (BufferIsDirty(prstate->buffer) &&
        XLogCheckBufferNeedsBackup(prstate->buffer))
    {
        prstate->set_all_visible = prstate->set_all_frozen = false;
        return false;
    }
}
```

The source comment gives the reasoning. An all-visible page always has its `pd_prune_xid` cleared, and that clear is a hint update:

| Condition / state | Behavior | Consequence |
|---|---|---|
| Relation not WAL-logged: temp or unlogged, or created or truncated in the current transaction under `wal_level = minimal` | the outer test fails | the VM is set; no FPI is possible |
| Hint bits not WAL-logged: data checksums off **and** `wal_log_hints = off` | the outer test fails; the VM record passes `REGBUF_NO_IMAGE` for the heap page | the VM is set; the comment ignores, on purpose, a heap page that has never been WAL-logged |
| Hint bits WAL-logged, heap buffer **clean** | inner test fails | the VM is set; clearing `pd_prune_xid` would emit any FPI the page needs anyway |
| Hint bits WAL-logged, heap buffer **already dirty**, no FPI since the checkpoint began | inner test passes | the VM is **not** set, because clearing `pd_prune_xid` on a dirty buffer emits no FPI and setting the VM would add one |

`XLogHintBitIsNeeded()` is `wal_log_hints || DataChecksumsEnabled()` [xlog.h#XLogHintBitIsNeeded](../../../../raw/postgres-19/src/include/access/xlog.h#L135). `RelationNeedsWAL()` is false for a non-permanent relation, and also when `wal_level = minimal` and the relation was created or truncated in the current transaction [rel.h#RelationNeedsWAL](../../../../raw/postgres-19/src/include/utils/rel.h#L630-L642).

Which of these rows a cluster is in depends on how it was created, so the default matters:

| Part | What the source shows |
|---|---|
| Default | A cluster made by `initdb` without options has [data checksums](../../../glossary.md#data-checksums) on: `initdb.c` initializes `data_checksums` to `true` and passes `-k` to the bootstrap backend, which sets the control file's checksum version [initdb.c:167](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L167) [initdb.c#bootstrap-k](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1614-L1617) [bootstrap.c#k](../../../../raw/postgres-19/src/backend/bootstrap/bootstrap.c#L327-L329). `DataChecksumsEnabled()` reads that version, so `XLogHintBitIsNeeded()` is true and a permanent table in a default cluster reaches the dirty-buffer check [xlog.c#DataChecksumsEnabled](../../../../raw/postgres-19/src/backend/access/transam/xlog.c#L4670-L4674). |
| Cause of the "hint bits not WAL-logged" row | The cluster was created with `initdb --no-data-checksums`, which sets `data_checksums = false`, **and** `wal_log_hints` keeps its boot value `false` [initdb.c#no-data-checksums](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L3396-L3398) [guc_parameters.dat#wal_log_hints](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3522-L3526). `wal_log_hints` is `PGC_POSTMASTER`, so changing it needs a restart. |
| Mechanism | With both off, `XLogHintBitIsNeeded()` is false, so the outer `if` above is skipped, and `heap_page_will_set_vm()` sets the VM whenever the page it examined is all-visible [pruneheap.c#safety-valve](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L993-L1027). |

This heuristic changed after the `19beta4` stamp. `13243ae44cf` replaced the earlier test, which also refused when the heap buffer was still clean and applied to temp, unlogged, and no-hint-logging clusters. The commit message gives the reason for the backpatch to 19: since `378a216187a` sets `pd_prune_xid` on insert, a prune cycle that wrongly skipped the VM added wasted work in PostgreSQL 19. So a read query now sets the VM whenever the page is all-visible, except in the dirty-buffer case above.

#### Why this reduces future vacuuming work

`VACUUM` uses the VM to skip pages, and the source distinguishes two kinds of vacuum [vacuumlazy.c#vm-skip](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L41-L67):

| Vacuum kind | What it does with an all-visible, not all-frozen page | Saving from a read having set the bit |
|---|---|---|
| Normal | may skip it; still scans it when the skippable range is shorter than `SKIP_PAGES_THRESHOLD` (for read-ahead), or as an eagerly scanned page it tries to freeze, up to a capped success rate | the pages it skips need no re-scan, no visibility recheck and no VM write |
| [Aggressive](../../../glossary.md#aggressive-vacuum) | must scan every unfrozen page to advance `relfrozenxid` | none for these pages, because a read sets all-visible but **not** all-frozen (only `VACUUM` freezes) |

So the saving falls on normal vacuums, and only on the pages they do not scan eagerly or for read-ahead. Marking pages during reads also benefits index-only scans at once, because they can skip heap visibility checks for all-visible pages.

#### Keeping the free space map current

The original on-access VM feature could make a heap page newly all-visible without refreshing its free space map (FSM) entry. A later `VACUUM` could then skip that page because of the VM bit and never repair its leaf-level FSM value. Commit `e9eaeb04248` fixes this in the same caller: after `heap_page_prune_and_freeze()` reports `PruneFreezeResult.newly_all_visible`, `heap_page_prune_opt()` captures `PageGetHeapFreeSpace()` while it still holds the heap-buffer cleanup lock, releases that lock, and calls `RecordPageWithFreeSpace()` [heapam.h#PruneFreezeResult](../../../../raw/postgres-19/src/include/access/heapam.h#L317-L323) [pruneheap.c#record-newly-all-visible-FSM](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L323-L414).

The update is deliberately narrow. On-access pruning still does not publish free space after every prune, because reserving that space for same-page [HOT](../../../glossary.md#hot) updates is useful; it records free space only when this call newly made the page all-visible. `RecordPageWithFreeSpace()` writes the page's FSM category, and a later `FreeSpaceMapVacuum()` propagates an increased value to upper FSM levels; skipped VACUUM ranges still receive that FSM-vacuum pass [pruneheap.c#FSM-policy](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L389-L413) [freespace.c#RecordPageWithFreeSpace](../../../../raw/postgres-19/src/backend/storage/freespace/freespace.c#L186-L204).

#### Side effect: fewer scanned pages for VACUUM's tuple-count estimate

Skipping pages has a cost that four post-RC2 commits by Vaibhav Jain and Melanie Plageman address, all naming `b46e1e54d` as the cause. `VACUUM` estimates the table's live tuple count, [`pg_class.reltuples`](../../../glossary.md#reltuples-and-relpages), from the pages it scanned plus the old tuple density for the pages it skipped. When read queries have already marked most pages all-visible, `VACUUM` may scan only a few pages, often new or nearly empty ones at the end of the table, and an estimate built on them can be badly wrong.

`vac_estimate_reltuples()` takes these inputs:

| Value | Meaning | Source | Live or stored |
|---|---|---|---|
| `total_pages` | Current table size | this `VACUUM` | live |
| `scanned_pages` | Pages this `VACUUM` read | this `VACUUM` | live |
| `scanned_new_pages` | Scanned pages that were all-zero (`PageIsNew`), added by `e2b2267d24` | this `VACUUM` | live |
| `scanned_tuples` | Live tuples found in the scanned pages | this `VACUUM` | live |
| `relpages`, `reltuples` | Size and count from the last `VACUUM` or `ANALYZE` | `pg_class` | stored; `reltuples = -1` means never measured |

It subtracts the new pages from both the sample and the population, then branches [vacuum.c#vac_estimate_reltuples](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L1341-L1408) [vacuumlazy.c#scanned_new_pages](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L1899-L1902):

| Condition | Result at 19.0 | Before these fixes |
|---|---|---|
| Every page scanned | the count found | same |
| No stored density, and at most one sampled page or under 2% of the sampleable pages | `-1`, unknown (`ab79429c26`) | extrapolated from the tiny sample |
| No stored density, larger sample | scanned density × sampleable pages | same, but new pages counted in the sample (`e2b2267d24`) |
| Same size as stored, and at most one sampled page or under 2% | stored `reltuples` kept | same, except that a scan of at most one page kept the stored value even when the size had changed; at 19.0 that case scales the old density to the new size (`baa86d46a1`) |
| Otherwise | old density × unscanned pages + scanned tuples | same, but new pages counted (`e2b2267d24`) |

An unknown estimate now also leaves the cumulative statistics alone: `heap_vacuum_rel()` passes `-1` to `pgstat_report_vacuum()`, which keeps the existing `n_live_tup` instead of overwriting it with `0` as before `9693c831c1` [vacuumlazy.c#unknown-live-tuples](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L958-L984) [pgstat_relation.c#pgstat_report_vacuum](../../../../raw/postgres-19/src/backend/utils/activity/pgstat_relation.c#L236-L239).

This interacts with the table scoring in section 2. `relation_needs_vacanalyze()` treats a negative `reltuples` as `0`, so a table left at `-1` gets its vacuum, insert and analyze thresholds from the base thresholds alone, and its scores divide by those smaller thresholds [autovacuum.c#reltuples-zero](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3290-L3317). The fixes ship with regression tests in `vacuum.sql` (`e2b2267d24`); `contrib/pgstattuple`'s `pgstatapprox.c` was adjusted for the new argument.

#### Clearing VM bits: WAL and incremental-backup correctness

The current pin also contains adjacent fixes for the opposite transition: heap modifications clearing VM bits. They do not change the read-only `HEAP_PAGE_PRUNE_SET_VM` path above [pruneheap.c#on-access-SET_VM](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L345-L366). `visibilitymap_clear()` requires its caller to pass the already-pinned VM buffer while holding its exclusive content lock. If the buffer is invalid or belongs to the wrong VM block, the function now raises `ERROR` in every build instead of relying on an assertion-only check; the exclusive-lock check remains an assertion [visibilitymap.c#visibilitymap_clear](../../../../raw/postgres-19/src/backend/access/heap/visibilitymap.c#L145-L184). For example, `heap_insert()` locks that buffer before its critical section, clears the VM bits, registers the VM buffer in the heap WAL record when it changed, assigns the same record LSN to the VM page, and releases the VM lock only after WAL insertion [heapam.c#heap_insert-VM-WAL](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L2060-L2199). An UPDATE can clear the old and new heap pages' VM bits; named block-reference IDs distinguish the two VM pages, and the update WAL record registers each modified VM buffer [heapam_xlog.h#update-VM-block-IDs](../../../../raw/postgres-19/src/include/access/heapam_xlog.h#L213-L245) [heapam.c#update-VM-locks](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L4124-L4185) [heapam.c#update-VM-registration](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L9248-L9266).

Redo now reads the registered VM block, applies its full-page image when present or clears the requested bits itself, and sets the VM page LSN [heapam_xlog.c#heap_xlog_vm_clear](../../../../raw/postgres-19/src/backend/access/heap/heapam_xlog.c#L32-L67). This also makes VM clears visible to WAL summaries and therefore to incremental backups. The new TAP test starts with `VACUUM (FREEZE)`, exercises INSERT, DELETE, same-page and cross-page UPDATE, `SELECT FOR UPDATE`, and COPY, then combines a full and incremental backup and checks both VM counts and `pg_check_visible()` on the restored server [012_vm_consistency.pl#operations](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/012_vm_consistency.pl#L1-L95) [012_vm_consistency.pl#verification](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/012_vm_consistency.pl#L116-L168) [012_vm_consistency.pl#backup-restore](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/012_vm_consistency.pl#L171-L253). The WAL-record change bumped `XLOG_PAGE_MAGIC` to `0xD121`. At this pin it reads `0xD122`, because `4a9a6c5a69c` bumped it again for the online-checksum revert (`c05d5ce1236`), which is unrelated to VM clears [xlog_internal.h#XLOG_PAGE_MAGIC](../../../../raw/postgres-19/src/include/access/xlog_internal.h#L32-L35).

The stronger protocol can hold the VM content lock through the heap critical section and WAL insertion, and a registered VM buffer may require a VM full-page image. That is a correctness cost for writers that actually clear VM bits; it does not relax the separate FPI-avoidance check used when read-only scans try to set bits [heapam.c#heap_insert-VM-WAL](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L2060-L2199) [heapam_xlog.c#FPI-or-redo](../../../../raw/postgres-19/src/backend/access/heap/heapam_xlog.c#L49-L64) [pruneheap.c#safety-valve](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L993-L1027).

One more adjacent fix, `dde54ecde2` (post-RC1, back-patched through 17), covers VM bits cleared by heap **truncation**. When `VACUUM` truncates a table, `visibilitymap_prepare_truncate()` clears the bits for the removed heap blocks in the last remaining VM page. It writes a full-page image of that page only when the relation needs WAL and `XLogHintBitIsNeeded()` is true; otherwise the page change rides on the higher-level truncation record alone [visibilitymap.c#prepare-truncate-fpi](../../../../raw/postgres-19/src/backend/access/heap/visibilitymap.c#L492-L502). As shown under [The read-query safety valve](#the-read-query-safety-valve), a default `initdb` cluster has data checksums on and so takes the logged path; the unlogged path needs a cluster created with `--no-data-checksums` and `wal_log_hints = off`. In that case the WAL summarizer recorded only the VM truncation limit, so an [incremental backup](../../../glossary.md#incremental-backup) could reuse that page's old contents and restore stale all-visible bits. The summarizer now marks the last remaining VM page as modified for every VM truncation, and `t/014_vm_truncation.pl` tests it [walsummarizer.c#SummarizeSmgrRecord-vm-truncation](../../../../raw/postgres-19/src/backend/postmaster/walsummarizer.c#L1459-L1477) [014_vm_truncation.pl](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/014_vm_truncation.pl#L1-L85). Its commit message warns that WAL summaries written before the fix are not regenerated, so it recommends a new full backup as the base for later incremental backups.

#### Edge cases

- **Recovery.** On-access pruning (and thus VM-setting) is skipped during recovery, since standbys cannot write WAL for it [pruneheap.c#recovery](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L280-L286).
- **`INSERT ... SELECT` from the same table.** The scanned relation is *not* recorded as a result relation, so it is reported read-only even though the statement modifies it. The code comments note this is harmless in practice: pages it inserts into rarely meet the prune heuristic, and those that do usually have in-progress inserts that keep them from being all-visible [pruneheap.c#insert-select-note](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L260-L269) [execUtils.c#caveats](../../../../raw/postgres-19/src/backend/executor/execUtils.c#L739-L758).
- **Row-marked relations.** If any relation in the query has a modifying row mark, the others get a `ROW_MARK_REFERENCE` and are conservatively reported *not* read-only [execUtils.c#rowmark-note](../../../../raw/postgres-19/src/backend/executor/execUtils.c#L745-L758).

#### Tests

The headline commit `b46e1e54d` changed only heap access-method code and headers; it added no dedicated regression or isolation test of its own (see [Source Commit History](#source-commit-history)). The follow-up FSM fix `e9eaeb04248` likewise changed only `pruneheap.c` and added no direct test. The new `012_vm_consistency.pl` TAP test directly covers heap operations that **clear** VM bits and the incremental-backup restore path, but it seeds those bits with `VACUUM (FREEZE)` rather than an ordinary read scan [012_vm_consistency.pl#setup-and-modify](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/012_vm_consistency.pl#L116-L205). The make build installs `contrib/pg_visibility` for this test, and the Meson test list registers `t/012_vm_consistency.pl` (at 19.0 it also lists `t/013_summary_order.pl` and the adjacent `t/014_vm_truncation.pl`); no generated catalog or header artifact is involved [pg_combinebackup/Makefile#EXTRA_INSTALL](../../../../raw/postgres-19/src/bin/pg_combinebackup/Makefile#L12-L19) [pg_combinebackup/meson.build#tests](../../../../raw/postgres-19/src/bin/pg_combinebackup/meson.build#L32-L46).

The on-access set-VM path got its first dedicated regression test after the `19beta4` stamp, in `contrib/pg_visibility` (`13243ae44cf`). It has three temp-table cases:

- a read-only `count(*)` after HOT updates prunes the pages and sets them all-visible;
- a read-only scan of freshly inserted rows sets them all-visible;
- an `UPDATE` that matches no rows scans its own result relation and sets nothing.

Each case checks the result with `pg_visibility_map_summary()` and `pg_check_visible()` [pg_visibility.sql#on-access-vm](../../../../raw/postgres-19/contrib/pg_visibility/sql/pg_visibility.sql#L117-L151) [pg_visibility.out#on-access-vm](../../../../raw/postgres-19/contrib/pg_visibility/expected/pg_visibility.out#L262-L327). The temp tables are not WAL-logged, so the tests never reach the dirty-buffer FPI branch of the heuristic, and no test checks the newly-all-visible FSM update.

#### Causal summary: setting pages all-visible during reads

1. **Initial state.** A heap page has a valid, removable `pd_prune_xid` and is full or below its free-space threshold; its VM all-visible bit is clear [pruneheap.c#prune-trigger](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L280-L323).
2. **Input.** A read-only scan of a relation that is neither a result relation nor row-marked reads the page, with `SO_HINT_REL_READ_ONLY` set [execUtils.c#ScanRelIsReadOnly](../../../../raw/postgres-19/src/backend/executor/execUtils.c#L739-L758).
3. **Transformation.** `heap_page_prune_opt()` adds `HEAP_PAGE_PRUNE_SET_VM`, prunes, and `heap_page_will_set_vm()` decides whether the page is all-visible [pruneheap.c#heap_page_prune_opt](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L243-L369) [pruneheap.c#will_set_vm](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L971-L1041).
4. **Interaction.** On a WAL-logged relation with WAL-logged hint bits, the default with data checksums on, the VM is not set when the heap buffer is already dirty and would need a full-page image [pruneheap.c#safety-valve](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L993-L1027).
5. **Observed result.** The page becomes all-visible, not all-frozen, and its free space is recorded in the FSM [pruneheap.c#record-newly-all-visible-FSM](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L389-L413).
6. **Later effect.** A normal `VACUUM` can skip the page; an aggressive one still scans it to freeze it; and with fewer pages scanned, `VACUUM` may leave `reltuples` unknown rather than extrapolate from a tiny sample [vacuumlazy.c#vm-skip](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L41-L67) [vacuum.c#vac_estimate_reltuples](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L1365-L1374).

---

### Source Commit History

All hashes are ancestors of the pinned `REL_19_0` release tag, commit `5c839a2a08b9b87a349be97371fac6c5a2873b10` (stamped `19.0`, tagged 2026-11-16).

How to read the tables:

- **Stamp labels.** A label such as "post-beta3" means the commit came after that release stamp and before the next one. The stamps are `REL_19_BETA1` `4b0bf0788b` (2026-06-01), `REL_19_BETA2` `7873db5369` (2026-07-13), `REL_19_BETA3` `3638289fb5` (2026-08-10), `REL_19_BETA4` `b73d13c32c8` (2026-09-21), `REL_19_RC1` `0b8bff042a9` (2026-10-12) and `REL_19_RC2` `dffcca2e3c8` (2026-11-09).
- **Dates** are author dates.
- **Subject** quotes the commit's subject line, without a trailing period. Bold marks a commit that changes one of the three features. The parenthesis after a subject is this page's annotation, not part of the subject.
- **Range history.** How each repin range touched these features is recorded under [Context Reviewed](#context-reviewed).

#### Parallel autovacuum workers

| Date | Commit | Subject |
|---|---|---|
| 2026-03-19 | `adcdbe93860` | Add parallel vacuum worker usage to VACUUM (VERBOSE) and autovacuum logs |
| 2026-04-06 | `1ff3180ca01` | **Allow autovacuum to use parallel vacuum workers** (core) |
| 2026-04-09 | `8030b839d3d` | Remove an unstable wait from parallel autovacuum regression test |
| 2026-04-10 | `2a3d2f9f68d` | doc: Improve consistency of parallel vacuum description |
| 2026-04-10 | `c22d115f1d1` | Fix unstable log verification in test_autovacuum |
| 2026-07-29 | `4ee0ccfd55f` | Fix stale comment in `parallel_vacuum_main()` ("Oversight in commit 1ff3180ca01") |
| 2026-07-30 | `b1aeda3ec93` | pgindent fix for `4ee0ccfd` |
| 2026-08-28 | `4af0528a0e4` | **Propagate rebalanced cost limit to parallel vacuum workers** (post-beta3) |
| 2026-09-24 | `5fd77f6bb60` | **Don't fully empty GIN pending list in parallel autovacuum workers** (post-beta4) |
| 2026-09-28 | `4331d20f4d5` | **Fix crash in parallel autovacuum when no DSM segment can be created** (post-beta4) |
| 2026-10-01 | `4a80214270a` | **Refresh autovacuum costs while waiting for parallel workers** (post-beta4) |
| 2026-10-05 | `e7d7e047b22` | Don't sleep with `vacuum_delay_point()` while holding locks (adjacent, all vacuum delay points) |
| 2026-10-05 | `fb112cbf748` | **Fix parallel autovacuum workers ignoring `track_cost_delay_timing` changes** (post-beta4) |
| 2026-10-08 | `2604c28bf50` | Fix parallel vacuum I/O timing reporting (adjacent logging fix, back-patched through 17) |
| 2026-10-15 | `2761a3c351` | **Fix DROP DATABASE FORCE failing on parallel autovacuum workers** (post-RC1, v19 only) |
| 2026-10-16 | `1212d5d33b` | Allow role created by new test to log in on Windows (test follow-up to `2761a3c351`) |
| 2026-10-16 | `0a2e7a0b4c` | doc: Clarify where `autovacuum_max_parallel_workers` can be set (post-RC1) |
| 2026-11-02 | `bf42705c7d` | **Make parallel vacuum processes share the cost limit** (post-RC1, back-patched to 19 only) |
| 2026-11-06 | `d60d7f4261` | doc PG 19 relnotes: add item about shared parallel vacuum cost |
| 2026-11-11 | `1db7119ac6` | Fix the type of heap tuple count passed to parallel vacuum (post-RC2, v19 only) |

The core commit `1ff3180ca01` (committed by Masahiko Sawada; the v19 release notes credit Daniil Davydov) added the `autovacuum_max_parallel_workers` GUC, the `autovacuum_parallel_workers` reloption, the autovacuum-vs-maintenance worker cap in `parallel_vacuum_compute_workers()`, the `PVSharedCostParams` cost-delay propagation, and the `test_autovacuum` TAP module [vacuumparallel.c#compute-workers](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L786-L847). `adcdbe93860` is supporting infrastructure that reports parallel-worker usage in `VACUUM (VERBOSE)` and autovacuum logs.

`4af0528a0e4` (Daniel Gustafsson; patch by Zsolt Parragi) was the first behavioral change to this feature after beta3: the rebalanced cost limit now reaches the parallel workers instead of waiting for a `SIGHUP` (see [Cost-delay propagation to parallel workers](#cost-delay-propagation-to-parallel-workers-new-infrastructure)) [vacuum.c#rebalance-propagate](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2604-L2615).

Four more fixes followed after the `19beta4` stamp, all committed by Masahiko Sawada, all marked "Oversight in commit 1ff3180ca01" or back-patched to 19 "where parallel autovacuum was introduced", and all described in the sections above:

- `5fd77f6bb60` (author Jingtang Zhang) gives index AMs `IndexVacuumInfo.is_autovacuum`, so GIN in a parallel worker stops its pending-list cleanup the way the autovacuum leader does [genam.h#is_autovacuum](../../../../raw/postgres-19/src/include/access/genam.h#L57) [ginvacuum.c#ginbulkdelete-pending-list](../../../../raw/postgres-19/src/backend/access/gin/ginvacuum.c#L657-L667).
- `4331d20f4d5` (author Bharath Rupireddy) sets up the shared cost parameters only for a parallel context with workers [vacuumparallel.c#cost-params-init](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L462-L478).
- `4a80214270a` (author Bharath Rupireddy) refreshes and propagates the leader's parameters while it waits for its workers, and wakes waiting leaders when the balance count changes [parallel.c#wait-loop-refresh](../../../../raw/postgres-19/src/backend/access/transam/parallel.c#L820-L829) [autovacuum.c#wake-balanced-workers](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1819-L1846).
- `fb112cbf748` (author Sami Imseih) adds `track_cost_delay_timing` to the shared parameters and reports a worker's remaining delay time at exit whenever any was accumulated [vacuumparallel.c#PVSharedCostParams](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L69-L91) [vacuumparallel.c#residual-delay-report](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1376-L1379).

Three more changes landed between `19rc1` and the `19.0` stamp:

- `bf42705c7d` (author Bharath Rupireddy, committed by Masahiko Sawada) scales each process's nap by the number of active processes, so the leader and its parallel workers share one cost limit; it applies to manual parallel `VACUUM` too, and `d60d7f4261` files it in the release notes' migration section (see [One cost limit shared by the leader and its workers](#one-cost-limit-shared-by-the-leader-and-its-workers-bf42705c7d-post-rc1)) [vacuum.c#parallel-nap](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2666-L2683).
- `2761a3c351` (author Bharath Rupireddy) checks a parallel worker against its leader's role in `TerminateOtherDBBackends()` when the leader advertises none, and adds a TAP case; `1212d5d33b` adjusts that test for Windows [procarray.c#TerminateOtherDBBackends-parallel-workers](../../../../raw/postgres-19/src/backend/storage/ipc/procarray.c#L3882-L3934).
- `1db7119ac6` (author Baji Shaik) declares the heap tuple count passed to parallel index bulk-delete and cleanup as `double` instead of `long`; on platforms with a 32-bit `long`, such as Windows, a count above `LONG_MAX` could reach the index AMs as a bogus value [vacuumparallel.c#num_table_tuples](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L599-L625). `0a2e7a0b4c` is documentation only.

Two adjacent commits are listed but change no claim specific to parallel autovacuum. `e7d7e047b22` (Heikki Linnakangas) makes every `vacuum_delay_point()` call return without sleeping or refreshing while interrupts cannot be processed [vacuum.c#no-delay-while-holding-interrupts](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2462-L2468). `2604c28bf50` makes the `VACUUM (VERBOSE)` and autovacuum log take its I/O timings from the same buffer-usage delta as its block counts, so the parallel workers' I/O time is included [vacuumlazy.c#io-timings-from-bufferusage](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L1170-L1185).

`4ee0ccfd55f` (with its `b1aeda3ec93` reindent) changes only a comment, but the comment mattered: it had justified the parallel worker's single `PROC_IN_VACUUM` status flag with "we don't support parallel vacuum for autovacuum", which `1ff3180ca01` invalidated. The new wording explains why the `Assert(MyProc->statusFlags == PROC_IN_VACUUM)` still holds — the leader (backend or autovacuum worker) sets `PROC_IN_VACUUM` before taking its snapshot and the worker inherits only the `PROC_XMIN_FLAGS` bits when importing it, so `PROC_VACUUM_FOR_WRAPAROUND` never carries over and `PROC_IS_AUTOVACUUM` is never set on a parallel worker, which runs as a regular background worker [vacuumparallel.c#parallel_vacuum_main-statusFlags](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1251-L1270).

#### Autovacuum table scoring

| Date | Commit | Subject |
|---|---|---|
| 2026-03-27 | `d7965d65fc5` | **Add rudimentary table prioritization to autovacuum** (core) |
| 2026-04-03 | `8261ee24fe3` | Refactor relation_needs_vacanalyze() |
| 2026-04-03 | `53b8ca6881a` | Teach relation_needs_vacanalyze() to always compute scores |
| 2026-04-06 | `87f61f0c828` | Add pg_stat_autovacuum_scores system view |
| 2026-04-09 | `71ff232a5bc` | Fix double-free in pg_stat_autovacuum_scores |
| 2026-06-18 | `1f2297b5487` | Avoid division-by-zero when calculating autovacuum MXID score (post-beta1) |
| 2026-07-31 | `b3331578b58` | Fix autovacuum's database sorting (adjacent launcher fix, back-patched through 17) |
| 2026-08-28 | `7ddb9c41a13` | **Fix `pg_stat_autovacuum_scores` for TOAST tables** (post-beta3, v19 only) |
| 2026-09-01 | `1bda0b23bce` | **Fix scaling of autovacuum freeze scores** (post-beta3, back-patched through 19) |

All by Nathan Bossart. `d7965d65fc5` introduced `AutoVacuumScores`, `TableToProcess`, the descending sort with its all-weights-zero escape hatch, and the five `*_score_weight` GUCs. `87f61f0c828` added the `pg_stat_autovacuum_scores` view and `pg_stat_get_autovacuum_scores()`; `71ff232a5bc` fixed a double-free in it. `1f2297b5487` is a post-beta1 fix that guards the `mxid` score divisor against a zero `effective_multixact_freeze_max_age` (see [How the score is computed](#how-the-score-is-computed)). `b3331578b58` is listed here as an adjacent entry only: it fixes the *launcher's* `adl_score` sort direction, not the per-table scoring math (see [Not the same as the launcher's database scheduling](#not-the-same-as-the-launchers-database-scheduling)) [autovacuum.c#db_comparator](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1118-L1124). `7ddb9c41a13` is a post-beta3 fix to the *view* rather than to the scoring math: it teaches `pg_stat_get_autovacuum_scores()` the main-table reloption fallback that `do_autovacuum()` already applied to TOAST tables, so the view matches what a worker would compute (see [Monitoring: `pg_stat_autovacuum_scores`](#monitoring-pg_stat_autovacuum_scores)) [autovacuum.c#scores-toast-fallback](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3763-L3785). `1bda0b23bce` ("Oversight in commit d7965d65fc") does change the scoring math: it exponentiates a freeze component only when that component exceeds `1.0`, so large freeze weights cannot lower a score (see [How the score is computed](#how-the-score-is-computed)) [autovacuum.c#freeze-score-pow-guard](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3261-L3265).

#### Setting pages all-visible during reads

This feature is the v19 tail of a longer, multi-release pruning/freezing/visibility-map refactor by Melanie Plageman. The v19-cycle commits that build up to and include the headline change:

| Date | Commit | Subject |
|---|---|---|
| 2025-10-13 | `add323da40a` | Eliminate XLOG_HEAP2_VISIBLE from vacuum phase III |
| 2025-11-20 | `65ec565b19f` | Update PruneState.all_[visible|frozen] earlier in pruning |
| 2026-03-05 | `34cb4254bdb` | Prefix PruneState->all_{visible,frozen} with set_ |
| 2026-03-15 | `99bf1f8aa6c` | Save vmbuffer in heap-specific scan descriptors for on-access pruning |
| 2026-03-22 | `01b7e4a46d0` | Add pruning fast path for all-visible and all-frozen pages |
| 2026-03-22 | `4f7ecca84dd` | Detect and fix visibility map corruption in more cases |
| 2026-03-24 | `dd5716f3c74` | Use GlobalVisState in vacuum to determine page level visibility |
| 2026-03-24 | `9ba3ec076a6` | Keep newest live XID up-to-date even if page not all-visible |
| 2026-03-24 | `1252a4ee286` | WAL log VM setting during vacuum phase I in XLOG_HEAP2_PRUNE_VACUUM_SCAN |
| 2026-03-24 | `a759ced2f1e` | WAL log VM setting for empty pages in XLOG_HEAP2_PRUNE_VACUUM_SCAN |
| 2026-03-30 | `50eb5faea29` | Pass down information on table modification to scan nodes |
| 2026-03-30 | `378a216187a` | Set pd_prune_xid on insert |
| 2026-03-30 | `b46e1e54d07` | **Allow on-access pruning to set pages all-visible** (core) |
| 2026-07-10 | `e9eaeb04248` | **Update FSM after updating VM on-access** (post-beta1 fix) |
| 2026-07-15 | `56bf5fa5d67` | Introduce macros for WAL block reference IDs of some heap record types (adjacent VM-clear infrastructure) |
| 2026-07-15 | `b01c31eef9c` | **Fix VM clear WAL logging by registering VM blocks** (adjacent post-19beta2-stamp fix) |
| 2026-07-15 | `9171f77db23` | Test that VM clear registers VM buffers (adjacent test of WAL summaries and incremental-backup restore) |
| 2026-07-17 | `3180ce3d7a8` | Turn visibilitymap_clear() Assert back into an error (adjacent VM-clear hardening) |
| 2026-08-04 | `2f768dda531` | Silence Coverity warning about unused visibilitymap_clear() result (adjacent VM-clear cleanup, back-patched through 19) |
| 2026-09-11 | `b3609cd2db8` | **Make on-access pruning pin visibility map before locking heap page** (post-beta3 fix) |
| 2026-09-14 | `41a8548ad41` | Avoid setting `pd_prune_xid` when inserting frozen tuples (post-beta3 fix to `378a216187a`) |
| 2026-09-14 | `d69b06e5abe` | Handle no-op visibility map set during redo (adjacent redo fix) |
| 2026-09-14 | `f4b511ae93a` | Update FSM in COPY FREEZE replay (adjacent redo fix) |
| 2026-09-22 | `40cc0662ed7` | Assert correct VM page passed to pruning (post-beta4-stamp hardening) |
| 2026-09-22 | `1139b7effdd` | Avoid replay cleanup locks for freeze-only and VM-only records (adjacent redo fix, back-patched through 17) |
| 2026-09-23 | `13243ae44cf` | **Correct on-access VM setting heuristic** (post-beta4-stamp fix, with tests) |
| 2026-11-05 | `dde54ecde2` | Fix stale visibility maps in incremental backups after heap truncation (adjacent, post-RC1, back-patched through 17) |
| 2026-11-12 | `9693c831c1` | **Preserve n_live_tup when VACUUM cannot estimate it** (post-RC2 follow-up) |
| 2026-11-12 | `ab79429c26` | **Avoid extrapolating reltuples from tiny VACUUM samples** (post-RC2 follow-up) |
| 2026-11-12 | `baa86d46a1` | **Scale VACUUM reltuples estimates after relation growth** (post-RC2 follow-up) |
| 2026-11-13 | `e2b2267d24` | **Exclude new pages from VACUUM reltuples estimates** (post-RC2 follow-up, with tests) |

The headline commit `b46e1e54d07` added the `rel_read_only` parameter to `heap_page_prune_opt()` and the `HEAP_PAGE_PRUNE_SET_VM` option [pruneheap.c#heap_page_prune_opt](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L243-L369). `50eb5faea29` is the executor plumbing (`ScanRelIsReadOnly()` / `SO_HINT_REL_READ_ONLY`); `99bf1f8aa6c` saved the `rs_vmbuffer` so scans can pin the VM page; `01b7e4a46d0` added the all-visible/all-frozen fast path. The post-beta1 `e9eaeb04248` follow-up records free space when that path newly sets the page all-visible, preventing the VM-driven VACUUM skip from leaving a stale FSM entry [pruneheap.c#record-newly-all-visible-FSM](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L389-L413). The three July 15 entries, `3180ce3d7a8`, and `2f768dda531` are listed separately as adjacent current-source correctness work: they govern clearing bits after writes, preserving those clears through WAL/incremental backup, and enforcing the clear caller's buffer contract, not the read path that sets bits [heapam_xlog.c#heap_xlog_vm_clear](../../../../raw/postgres-19/src/backend/access/heap/heapam_xlog.c#L32-L67) [visibilitymap.c#wrong-buffer-error](../../../../raw/postgres-19/src/backend/access/heap/visibilitymap.c#L145-L173) [012_vm_consistency.pl#purpose](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/012_vm_consistency.pl#L1-L6). `2f768dda531` is a readability change with no behavioral effect: `heap_page_fix_vm_corruption()` was the one caller left discarding `visibilitymap_clear()`'s return value, so it now casts the call to `(void)` and comments that the value is not needed because this VM clear is not WAL-logged [pruneheap.c#heap_page_fix_vm_corruption-void-clear](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L959-L968). This list is the cluster identified for the v19 cycle; it builds on the pre-v19 WAL-record unification (`f83d709760d`, 2024, Heikki Linnakangas) noted under [Open Questions](#open-questions).

The September 2026 entries are all by Melanie Plageman and all back-patched to 19. Four change the feature itself:

- `13243ae44cf` narrows the on-access FPI-avoidance check to the dirty-buffer case and adds the `pg_visibility` tests (see [The read-query safety valve](#the-read-query-safety-valve)) [pruneheap.c#safety-valve](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L993-L1027).
- `b3609cd2db8` moves the VM pin ahead of the heap cleanup lock [pruneheap.c#pin-vm-before-lock](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L328-L338).
- `40cc0662ed7` asserts the caller's VM pin [pruneheap.c#vm-pin-assert](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L446-L452).
- `41a8548ad41` makes `heap_multi_insert()` set `pd_prune_xid` only for non-frozen tuples, so a frozen bulk load no longer invites on-access pruning [heapam.c#heap_multi_insert-pd_prune_xid](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L2498-L2504).

The other three are adjacent redo fixes and leave the read path alone. `d69b06e5abe` sets the VM page LSN during redo only when `visibilitymap_set()` changed the page [heapam_xlog.c#prune-freeze-vm-set](../../../../raw/postgres-19/src/backend/access/heap/heapam_xlog.c#L289-L290). `f4b511ae93a` records free space when COPY FREEZE replay sets a page all-frozen [heapam_xlog.c#multi-insert-fsm](../../../../raw/postgres-19/src/backend/access/heap/heapam_xlog.c#L693-L705). `1139b7effdd` requests a cleanup lock in prune/freeze redo only when the record actually prunes [pruneheap.c#redo-cleanup-lock](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L1363).

The four November 2026 follow-ups were all committed by Melanie Plageman after `19rc2`, with Vaibhav Jain as author or co-author, and back-patched to 19 only. They leave the read path alone and instead repair `VACUUM`'s `reltuples` and `n_live_tup` estimates, which on-access VM setting made easier to get wrong (see [Side effect: fewer scanned pages for VACUUM's tuple-count estimate](#side-effect-fewer-scanned-pages-for-vacuums-tuple-count-estimate)) [vacuum.c#vac_estimate_reltuples](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L1341-L1408). `dde54ecde2` (Fujii Masao) is listed as adjacent VM-clear work, like the July entries: it concerns VM bits cleared by truncation and their survival through incremental backups, not the read path that sets bits [walsummarizer.c#SummarizeSmgrRecord-vm-truncation](../../../../raw/postgres-19/src/backend/postmaster/walsummarizer.c#L1459-L1477).

## Context Reviewed

- Prompt hygiene at filing: the `## Question` restates the prompt with three small wording fixes the asker approved. The GUC name is shown in code font, "vacuum" and "visible" are made precise ("VACUUM" the command; "all-visible in the visibility map"), and a terminal period is added. No meaning was changed. This note sat above the Question until the 2026-12-14 review moved it here.
- `wiki/versions.md`, `wiki/index.md`, `wiki/v19/index.md`, and the last ~20 `wiki/log.md` entries for navigation and the v19 pin.
- Autovacuum daemon: `src/backend/postmaster/autovacuum.c` (score weights, `AutoVacuumScores`, `TableToProcess`, `relation_needs_vacanalyze`, `do_autovacuum`, comparator, `table_recheck_autovac` worker selection, launcher `avl_dbase`/`adl_score`).
- Parallel vacuum: `src/backend/commands/vacuumparallel.c` (`parallel_vacuum_compute_workers`, `PVSharedCostParams`), `src/backend/commands/vacuum.c` (delay-point refresh), `src/include/commands/vacuum.h` (`nworkers`).
- GUC/reloption definitions: `src/backend/utils/misc/guc_parameters.dat`, `src/backend/access/common/reloptions.c`, `src/backend/utils/init/globals.c`, `src/include/miscadmin.h`.
- Heap read/prune path: `src/backend/access/heap/pruneheap.c`, `heapam.c`, `heapam_handler.c`, `heapam_indexscan.c`, `vacuumlazy.c`, `src/include/access/heapam.h`, and `src/backend/storage/freespace/freespace.c`.
- VM-clear WAL/recovery boundary: `heapam.c`, `heapam_xlog.c`, `visibilitymap.c`, `heapam_xlog.h`, `xlog_internal.h`, the WAL-summary test, and `src/bin/pg_combinebackup/t/012_vm_consistency.pl`.
- Executor scan nodes and `ScanRelIsReadOnly`: `src/backend/executor/execUtils.c`, `nodeSeqscan.c`, `nodeIndexscan.c`, `nodeIndexonlyscan.c`, `nodeSamplescan.c`, `nodeTidrangescan.c`, `nodeBitmapHeapscan.c`, `src/include/executor/executor.h`.
- Catalog/monitoring: `src/backend/catalog/system_views.sql`, `src/test/regress/expected/rules.out`.
- Same-checkout docs (`doc/src/sgml/config.sgml`, `release-19.sgml`) used to locate features and their commits; behavioral claims are cited to source.
- `git log` on the pinned checkout for the three commit clusters above, plus changed-file and commit-body reviews of the `cdae794a..01c544e1`, `01c544e1..8055e337`, and `8055e337..3aa54433` repin ranges.
- Repin range `3aa54433..99e47536`: reviewed all 52 commits and changed paths. `3180ce3d7a8` restores the unconditional wrong-buffer error in `visibilitymap_clear()` and is included as adjacent VM-clear hardening. `1d4c81ad626` changes index-only tuple deformation, not the `ScanRelIsReadOnly()` setup used by this page; its include insertion shifts that citation by one line. `99e47536bbf` changes logical-decoding activation, outside all three feature scopes. Release-note editing shifts the two cited v19 entries without changing their feature descriptions. No commit changes parallel-autovacuum or scoring code.
- 2026-08-17 repin, range `99e47536..67342a148`: reviewed all 152 commits and changed paths. Exactly one commit each touches `autovacuum.c` (`b3331578b58`, the launcher `adl_score` sort-direction fix) and `pruneheap.c` (`2f768dda531`, the `(void)` cast in `heap_page_fix_vm_corruption()`), and two touch `vacuumparallel.c` (`4ee0ccfd55f` plus its `b1aeda3ec93` reindent, comment-only). `vacuumlazy.c` changed twice, in `fd90c322185` and `55d01a10f2b`, both about VACUUM's failsafe buffer-access strategy rather than VM setting; that is what moved the cited `HEAP_PAGE_PRUNE_SET_VM` line from 2036 to 2050. `visibilitymap.c`, `execUtils.c`, the scan nodes, `system_views.sql`, and the five `*_score_weight` GUC definitions are unchanged, and `0c57a40694d` adds the release notes' new major-features list. All four commits are listed under [Source Commit History](#source-commit-history).
- 2026-09-01 repin, range `67342a148..135b867a530`: reviewed all 104 commits and changed paths. Two touch this page's features, both post-beta3 and both listed under [Source Commit History](#source-commit-history): `4af0528a0e4` (`vacuum.c` + `autovacuum.c` + the TAP test) and `7ddb9c41a13` (`autovacuum.c`, view only). They are the only commits in the range that touch `autovacuum.c` or `vacuum.c`. Every other file this page cites for behavior — `vacuumparallel.c`, `pruneheap.c`, `vacuumlazy.c`, `heapam.c`, `heapam_handler.c`, `heapam_indexscan.c`, `heapam_xlog.c`, `visibilitymap.c`, `freespace.c`, `execUtils.c`, the six scan nodes, `reloptions.c`, `guc_parameters.dat`, `system_views.sql`, and `012_vm_consistency.pl` — is byte-identical across the range, so the scoring math, the worker cap, and the read-path VM-setting algorithm are unchanged. Release-note editing (`ffb7e3af79b`, `da8da391027`, `59335b5e71d`) moved the two cited v19 entries without changing their feature text. `adf440cbe69` / `6ee9a8b398c` / `b13fd289988` fix GIN VACUUM bugs in `ginvacuum.c`/`ginfast.c`, outside all three features.
- 2026-09-24 repin, range `135b867a530..dae3463fa96` (crosses the `19beta4` stamp `b73d13c32c8`): reviewed all 159 commits. 30 touch a file this page cites.
  - **9 change a filed claim.** `13243ae44cf` (safety valve, new tests), `b3609cd2db8` (VM pin order), `40cc0662ed7` (VM-pin assert), `41a8548ad41` (frozen inserts), `1bda0b23bce` (freeze-score `pow()` guard), `4a9a6c5a69c` (`XLOG_PAGE_MAGIC` now `0xD122`, following the online-checksum revert `c05d5ce1236`), `f94f8b18d3b` (major-features wording), and the adjacent redo fixes `d69b06e5abe` and `f4b511ae93a`, which are added to the commit table.
  - **21 touch a cited file without changing a claim.** `1139b7effdd` is added to the table as an adjacent redo fix. `d0518cb3e40` reverts an FSM change, but only in the recovery-side `XLogRecordPageWithFreeSpace()`, not in `RecordPageWithFreeSpace()`. `741f9d741e6` (TOAST `NO_LOGICAL`) and `ad230d58883` (TID-range block accounting) change unrelated `heapam.c` paths. `60feb4bc2e3` edits GUC descriptions only. `c05d5ce1236`, `6b0760a10a3`, `a9d2f728240`, `2b9e1aff4d3`, `db169985c10`, `25649d6e791`, and the other release-note, `monitoring.sgml`, `system_views.sql`, and `rules.out` edits (`d1f742d5d12`, `e418e8eb92a`, `8a2beb5f15f`, `e31766933ad`, `1a562a2661b`, `6351dadfcf9`, `c586a5336a5`, `e7c1b57012b`, `f0b40d33a65`, `f5b23444b08`) are outside all three features and only moved anchors.
  - **129 are unrelated.**
  - `vacuumparallel.c`, `vacuum.c`, `vacuum.h`, `reloptions.c`, `globals.c`, `execUtils.c`, the six scan nodes, `heapam_indexscan.c`, and the `test_autovacuum` and `012_vm_consistency.pl` tests are byte-identical across the range.
- 2026-10-09 repin, range `dae3463fa96..1ecc48b9bcc`: reviewed all 99 commits and their changed paths. 10 touch a file this page cites.
  - **6 change or add a filed claim**, all added to the parallel-autovacuum commit table: `4a80214270a` (a third propagation point while the leader waits, plus the latch wake-up; adds `parallel.c` to the files read), `fb112cbf748` (`track_cost_delay_timing` propagation and its test), `4331d20f4d5` (no-DSM fallback), `5fd77f6bb60` (`IndexVacuumInfo.is_autovacuum` for GIN; adds `genam.h` and `ginvacuum.c`), `e7d7e047b22` (the delay point returns at once while interrupts cannot be processed), and `2604c28bf50` (log I/O timings).
  - **4 touch a cited file without changing a claim.** `2f7bf51b7b0` and `a72542b7937` change logical-replication apply and its `executor.h` prototypes; `d26295f12ee` edits the `log_line_prefix` text in `config.sgml`; `720d03d59bc` adds the release notes' acknowledgments list.
  - **89 are unrelated.**
  - One cited range changed content: the worker-update and leader-propagate functions in `vacuumparallel.c` moved from L644-L726 to L651-L736 and gained `track_cost_delay_timing`. Every other citation, including the two release-note entries, is byte-identical at its shifted range. The pruning, VM, scan-node, scoring, reloption, view, and GUC sources are byte-identical across the range.
- 2026-12-14 repin to the `REL_19_0` release tag, range `1ecc48b9bcc..5c839a2a08b` (356 commits, through `19rc1` and `19rc2`): ran `git log` over the 43 files this page cites, plus `procarray.c`, `walsummarizer.c`, and `pgstat_relation.c` for the new claims. 38 commits touch a cited file.
  - **11 change or add a filed claim**, all added to the commit tables: `bf42705c7d` (shared cost limit; new subsection), `2761a3c351` and its test follow-up `1212d5d33b` (`DROP DATABASE ... WITH (FORCE)` and TAP case 4), `1db7119ac6` (tuple-count type), `0a2e7a0b4c` (GUC doc), `d60d7f4261` (release note), the four `reltuples` follow-ups `e2b2267d24` / `baa86d46a1` / `ab79429c26` / `9693c831c1` (new subsection), and the adjacent `dde54ecde2` (truncation and incremental backups).
  - **27 touch a cited file without changing a claim.** The release-note edits (`2f15cec90d` reindented the whole file) moved the two cited v19 entries without changing their text. `79ddf5bb83` (attribute versioning), `ad56a7f09a` (multixact updater checks), `23c6161587`, `270caee04f`, `aad7261318`, `ec41a0cf88`, `0da632e084`, `2bae29d7e4`, `6c6c33ef18`, and translation updates touch other paths of `heapam.c`, `reloptions.c`, `guc_parameters.dat`, `executor.h`, `xlog.h`, `rules.out`, or `config.sgml`.
  - `autovacuum.c`, `pruneheap.c`, `visibilitymap.c`, `heapam_xlog.c`, `xlog_internal.h`, `parallel.c`, `execUtils.c`, and the six scan nodes are byte-identical across the range, so the scoring math, the on-access VM algorithm, and `XLOG_PAGE_MAGIC` are unchanged.
  - Citations: the mechanical shift moved 52 ranges with unchanged content. Ten citations sat in changed text and were re-read and re-anchored by hand: the `autovacuum_max_parallel_workers` doc entry (three places), the two release-note entries, the TAP test's header and rebalance case (four places), and the `pg_combinebackup` Meson test list. Fourteen whole-file references were updated to the new lengths, and 17 link labels (two `file:line`, fifteen `file#L` labels in the Evidence Map, some stale from earlier repins) were corrected to match their targets.
- 2026-12-14 review and fix in place, at the same `REL_19_0` pin: re-read `initdb.c` (`data_checksums` default and `--no-data-checksums`), `bootstrap.c` (`-k`), `xlog.c` (`DataChecksumsEnabled()`), the `wal_log_hints` and `autovacuum_vacuum_insert_threshold` definitions, the on-access prune trigger in `pruneheap.c`, `visibilitymap_prepare_truncate()`, the `at_dobalance` rule and `AutoVacuumUpdateCostLimit()`, the scoring code and `relation_needs_vacanalyze()` stats gate, `TerminateOtherDBBackends()`, `vacuumlazy.c`'s normal and aggressive scanning comment, and the messages of `40d964ec99`, `d7965d65fc5` and `bf42705c7d`. Git was run with lazy fetching disabled, so no object was downloaded.
- Range-by-range summary, moved on 2026-12-14 from the lead of [Source Commit History](#source-commit-history), where it had grown with each repin. Two feature-code fixes landed after `REL_19_BETA1` (tagged 2026-06-01): the autovacuum MXID-score division-by-zero guard `1f2297b5487` and the on-access VM/FSM correction `e9eaeb04248`, each listed under its feature below. Parallel-autovacuum code then stayed unchanged until after beta3, when `4af0528a0e4` fixed cost-limit propagation. In the `cdae794a..01c544e1` repin range (the 2026-07-09 move from the former `master` pin onto the new `REL_19_STABLE` branch), no scoring/parallel-vacuum/VM feature code changed; the one touch to this page's area was the release-note prefix typo fix `1a7fa06dbcd` in `release-19.sgml`. In the 12-commit `01c544e1..8055e337` range, only `e9eaeb04248` changed these three feature scopes. The 31-commit `8055e337..3aa54433` range changes neither parallel autovacuum nor scoring and leaves the on-access VM-setting algorithm intact; it adds the adjacent three-commit VM-clear WAL sequence `56bf5fa5d67` / `b01c31eef9c` / `9171f77db23`. The 52-commit `3aa54433..99e47536` range also leaves parallel autovacuum, scoring, and the on-access VM-setting algorithm unchanged; `3180ce3d7a8` hardens the adjacent VM-clear caller contract, while `99e47536bbf` changes logical-decoding activation outside all three feature scopes. The 152-commit `99e47536..67342a148` range likewise leaves the on-access VM-setting algorithm, the scoring math, and the parallel-worker cap untouched; it adds the four commits listed below (`4ee0ccfd55f` / `b1aeda3ec93` comment-only, the launcher sort fix `b3331578b58`, and the Coverity cleanup `2f768dda531`), and its `fd90c322185` / `55d01a10f2b` pair changes VACUUM's failsafe buffer-access-strategy handling in `vacuumlazy.c` — no page-level claim on this page — which is what shifted the cited `HEAP_PAGE_PRUNE_SET_VM` line [vacuumlazy.c#vacuum-uses-flag](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L2050-L2056). The 104-commit `67342a148..135b867a530` range is the first since beta1 to change parallel-autovacuum behavior: `4af0528a0e4` propagates the rebalanced cost limit, and `7ddb9c41a13` gives `pg_stat_autovacuum_scores` autovacuum's TOAST reloption fallback. It leaves the scoring math, the worker cap, and the on-access VM-setting algorithm untouched — `pruneheap.c`, `visibilitymap.c`, `vacuumlazy.c`, `heapam.c`, `execUtils.c`, and the scan nodes are byte-identical across it. The 159-commit `135b867a530..dae3463fa96` range, which crosses the `19beta4` stamp, is the first since beta1 to change the on-access VM-setting algorithm. `13243ae44cf` corrects its FPI-avoidance heuristic and adds its first regression test. `b3609cd2db8` pins the VM before the heap cleanup lock, `40cc0662ed7` asserts that the right VM page is pinned, and `41a8548ad41` stops frozen inserts from setting `pd_prune_xid`. On the scoring side, `1bda0b23bce` fixes the freeze-score `pow()` scaling. Parallel autovacuum is untouched: `vacuumparallel.c`, `vacuum.c`, `reloptions.c`, and the `test_autovacuum` module are byte-identical across the range. The 99-commit `dae3463fa96..1ecc48b9bcc` range is the second since beta1 to change parallel-autovacuum behavior: `5fd77f6bb60`, `4331d20f4d5`, `4a80214270a`, and `fb112cbf748` fix GIN pending-list cleanup in parallel workers, the no-DSM crash, the waiting leader's stale cost parameters, and `track_cost_delay_timing` propagation, while `e7d7e047b22` and `2604c28bf50` are adjacent. It leaves the scoring math and the on-access VM-setting algorithm untouched: `pruneheap.c`, `visibilitymap.c`, the `heapam*.c` files, `execUtils.c`, the six scan nodes, `reloptions.c`, `system_views.sql`, `freespace.c`, and `guc_parameters.dat` are byte-identical across it, and its only `autovacuum.c` change is the latch wake-up from `4a80214270a`. The 356-commit `1ecc48b9bcc..5c839a2a08b` range runs through `19rc1` and `19rc2` to the `19.0` stamp. It changes parallel-vacuum behavior twice: `bf42705c7d` makes the leader and its workers share one cost limit, and `2761a3c351` lets a non-superuser's `DROP DATABASE ... WITH (FORCE)` terminate parallel autovacuum workers. `1db7119ac6` corrects a parameter type, and `0a2e7a0b4c` and `d60d7f4261` are documentation. On the VM side, four post-RC2 commits repair `VACUUM`'s tuple-count estimate after on-access VM setting, and `dde54ecde2` is an adjacent incremental-backup fix for truncation. It leaves the scoring code and the on-access VM-setting algorithm untouched: `autovacuum.c`, `pruneheap.c`, `visibilitymap.c`, `parallel.c`, `execUtils.c`, and the six scan nodes are byte-identical across it.

## Evidence Map

| Claim | Evidence |
|---|---|
| Autovacuum can use parallel index-vacuum workers | [vacuumparallel.c#L1-L34](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1-L34) [vacuumparallel.c#L786-L847](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L786-L847) |
| Cap source differs: autovacuum vs manual VACUUM | [vacuumparallel.c#L796-L798](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L796-L798) |
| `autovacuum_max_parallel_workers` GUC, PGC_SIGHUP, default 0 | [guc_parameters.dat#L172-L178](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L172-L178) [globals.c#L148](../../../../raw/postgres-19/src/backend/utils/init/globals.c#L148) [config.sgml#L9842-L9867](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L9842-L9867) |
| Per-table `autovacuum_parallel_workers` reloption; -1/0/N mapping | [reloptions.c#L239-L247](../../../../raw/postgres-19/src/backend/access/common/reloptions.c#L239-L247) [autovacuum.c#L2966-L2985](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2966-L2985) [vacuum.h#L245-L250](../../../../raw/postgres-19/src/include/commands/vacuum.h#L245-L250) |
| Cost-delay propagation to parallel autovacuum workers | [vacuumparallel.c#L21-L26](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L21-L26) [vacuumparallel.c#L652-L737](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L652-L737) [vacuum.c#L2476-L2484](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2476-L2484) |
| A rebalanced cost limit is propagated after each nap, not only on config reload (`4af0528a0e4`) | [vacuum.c#L2604-L2615](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2604-L2615) [vacuum.c#L2495-L2506](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2495-L2506) [001_parallel_autovacuum.pl#L181-L256](../../../../raw/postgres-19/src/test/modules/test_autovacuum/t/001_parallel_autovacuum.pl#L181-L256) |
| A waiting leader refreshes and propagates on every wakeup, and balance changes wake it (`4a80214270a`) | [parallel.c#L820-L829](../../../../raw/postgres-19/src/backend/access/transam/parallel.c#L820-L829) [vacuumparallel.c#L739-L771](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L739-L771) [autovacuum.c#L1819-L1846](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1819-L1846) |
| `track_cost_delay_timing` is part of the shared parameters (`fb112cbf748`) | [vacuumparallel.c#L69-L91](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L69-L91) [vacuumparallel.c#L638-L650](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L638-L650) [vacuumparallel.c#L1376-L1379](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1376-L1379) [001_parallel_autovacuum.pl#L145-L169](../../../../raw/postgres-19/src/test/modules/test_autovacuum/t/001_parallel_autovacuum.pl#L145-L169) |
| A zero-worker, no-DSM parallel context skips the shared parameters (`4331d20f4d5`) | [vacuumparallel.c#L462-L478](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L462-L478) |
| GIN in a parallel worker cleans its pending list like autovacuum (`5fd77f6bb60`) | [genam.h:57](../../../../raw/postgres-19/src/include/access/genam.h#L57) [vacuumparallel.c:1135](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1135) [ginvacuum.c#L657-L667](../../../../raw/postgres-19/src/backend/access/gin/ginvacuum.c#L657-L667) |
| `vacuum_delay_point()` returns at once while interrupts cannot be processed (`e7d7e047b22`) | [vacuum.c#L2462-L2468](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2462-L2468) |
| The leader and its parallel workers share one cost limit: each nap is scaled by the active process count and capped at `Min(delay * 4 * nworkers, 1000)` ms (`bf42705c7d`) | [vacuum.c#L2622-L2691](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2622-L2691) [vacuum.c#L2519-L2531](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2519-L2531) [release-19.sgml#L356-L379](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L356-L379) |
| Cost-delay inputs and their boot values; delay `0` disables cost-based delay | [autovacuum.c#L1682-L1715](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1682-L1715) [autovacuum.c#L1755-L1785](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1755-L1785) [guc_parameters.dat#L214-L232](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L214-L232) [guc_parameters.dat#L3341-L3356](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3341-L3356) [vacuum.c:2512](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L2512) |
| `DROP DATABASE ... WITH (FORCE)` checks a parallel worker against its role-less leader (`2761a3c351`) | [procarray.c#L3882-L3934](../../../../raw/postgres-19/src/backend/storage/ipc/procarray.c#L3882-L3934) [001_parallel_autovacuum.pl#L258-L298](../../../../raw/postgres-19/src/test/modules/test_autovacuum/t/001_parallel_autovacuum.pl#L258-L298) |
| Parallel index vacuum receives the heap tuple count as `double` (`1db7119ac6`) | [vacuumparallel.c#L599-L625](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L599-L625) |
| Parallel autovacuum TAP test | [001_parallel_autovacuum.pl#L1-L46](../../../../raw/postgres-19/src/test/modules/test_autovacuum/t/001_parallel_autovacuum.pl#L1-L46) |
| Per-table score struct and components | [autovacuum.c#L330-L343](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L330-L343) [autovacuum.c#L3093-L3107](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3093-L3107) |
| Freeze/dead/insert/analyze score formulas; `mxid` divisor guarded by `Max(1, ...)` (post-beta1 `1f2297b5487`) | [autovacuum.c#L3224-L3270](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3224-L3270) [autovacuum.c#L3319-L3347](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3319-L3347) [autovacuum.c#L3198-L3200](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3198-L3200) |
| Freeze components are exponentiated only when they exceed `1.0`, so a large freeze weight cannot lower a score (`1bda0b23bce`) | [autovacuum.c#L3251-L3265](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3251-L3265) |
| Descending sort; all-weights-zero escape hatch | [autovacuum.c#L1931-L1942](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1931-L1942) [autovacuum.c#L2335-L2346](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2335-L2346) |
| Five `*_score_weight` GUCs (PGC_SIGHUP, 1.0, 0.0–10.0) | [guc_parameters.dat#L138-L144](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L138-L144) [guc_parameters.dat#L164-L170](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L164-L170) [guc_parameters.dat#L197-L203](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L197-L203) [guc_parameters.dat#L241-L247](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L241-L247) [guc_parameters.dat#L275-L281](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L275-L281) |
| `pg_stat_autovacuum_scores` view | [system_views.sql#L798-L814](../../../../raw/postgres-19/src/backend/catalog/system_views.sql#L798-L814) [rules.out#L1863](../../../../raw/postgres-19/src/test/regress/expected/rules.out#L1863) |
| The view applies autovacuum's TOAST-to-main reloption fallback, via a pre-pass over `pg_class` (`7ddb9c41a13`) | [autovacuum.c#L3692-L3738](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3692-L3738) [autovacuum.c#L3763-L3785](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3763-L3785) [autovacuum.c#L2185-L2203](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L2185-L2203) [monitoring.sgml#L4524-L4540](../../../../raw/postgres-19/doc/src/sgml/monitoring.sgml#L4524-L4540) |
| Launcher `adl_score` is separate database scheduling; `b3331578b58` restores its descending sort | [autovacuum.c#L181-L187](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L181-L187) [autovacuum.c#L1118-L1124](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1118-L1124) |
| Wraparound-risk databases outrank the `DatabaseList` ordering in `do_start_worker()` | [autovacuum.c#L1213-L1275](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1213-L1275) [autovacuum.c#L1287-L1294](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1287-L1294) |
| A parallel vacuum worker carries only `PROC_IN_VACUUM`, inherited via `PROC_XMIN_FLAGS` (`4ee0ccfd55f`) | [vacuumparallel.c#L1251-L1270](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1251-L1270) |
| `heap_page_fix_vm_corruption()`'s VM clear is not WAL-logged, so its result is explicitly discarded (`2f768dda531`) | [pruneheap.c#L959-L968](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L959-L968) |
| Release notes' major-features entry names parallel autovacuum and scoring (`0c57a40694d`, reworded by `f94f8b18d3b`) | [release-19.sgml#L67-L74](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L67-L74) |
| Read-only scans flagged via `ScanRelIsReadOnly` | [execUtils.c#L739-L758](../../../../raw/postgres-19/src/backend/executor/execUtils.c#L739-L758) [nodeSeqscan.c#L67-L85](../../../../raw/postgres-19/src/backend/executor/nodeSeqscan.c#L67-L85) |
| Flag forwarded into on-access pruning → SET_VM | [heapam.c#L612-L641](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L612-L641) [pruneheap.c#L243-L369](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L243-L369) [heapam.h#L45](../../../../raw/postgres-19/src/include/access/heapam.h#L45) |
| VM-bit decision + read-query safety valve | [pruneheap.c#L430-L549](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L430-L549) [pruneheap.c#L971-L1041](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L971-L1041) |
| The safety valve skips the VM only for a dirty, not-yet-logged heap buffer on a WAL-logged relation with WAL-logged hints (`13243ae44cf`) | [pruneheap.c#L993-L1027](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L993-L1027) [xlog.h#L135](../../../../raw/postgres-19/src/include/access/xlog.h#L135) [rel.h#L639-L642](../../../../raw/postgres-19/src/include/utils/rel.h#L639-L642) |
| On-access pruning pins the VM before the heap cleanup lock, and pruning asserts the right VM page (`b3609cd2db8`, `40cc0662ed7`) | [pruneheap.c#L328-L338](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L328-L338) [pruneheap.c#L446-L452](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L446-L452) |
| Frozen inserts no longer set `pd_prune_xid` (`41a8548ad41`) | [heapam.c#L2498-L2504](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L2498-L2504) |
| Read-only scans setting the VM have regression tests on temp tables (`13243ae44cf`) | [pg_visibility.sql#L117-L151](../../../../raw/postgres-19/contrib/pg_visibility/sql/pg_visibility.sql#L117-L151) [pg_visibility.out#L262-L327](../../../../raw/postgres-19/contrib/pg_visibility/expected/pg_visibility.out#L262-L327) |
| `XLOG_PAGE_MAGIC` is `0xD122` at this pin (`4a9a6c5a69c`) | [xlog_internal.h#L32-L35](../../../../raw/postgres-19/src/include/access/xlog_internal.h#L32-L35) |
| A newly all-visible page records its free space so a later VM-based VACUUM skip does not leave stale FSM state (`e9eaeb04248`) | [pruneheap.c#L323-L414](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L323-L414) [heapam.h#L317-L323](../../../../raw/postgres-19/src/include/access/heapam.h#L317-L323) [freespace.c#L186-L204](../../../../raw/postgres-19/src/backend/storage/freespace/freespace.c#L186-L204) |
| Heap operations register modified VM pages in WAL; redo and incremental-backup tests preserve clears (`56bf5fa5d67` / `b01c31eef9c` / `9171f77db23`) | [heapam.c#L2060-L2199](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L2060-L2199) [heapam_xlog.c#L32-L67](../../../../raw/postgres-19/src/backend/access/heap/heapam_xlog.c#L32-L67) [012_vm_consistency.pl#L1-L6](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/012_vm_consistency.pl#L1-L6) [012_vm_consistency.pl#L224-L253](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/012_vm_consistency.pl#L224-L253) |
| `visibilitymap_clear()` errors on an invalid or wrong-block VM buffer (`3180ce3d7a8`) | [visibilitymap.c#L145-L173](../../../../raw/postgres-19/src/backend/access/heap/visibilitymap.c#L145-L173) |
| `reltuples` estimate excludes new pages, refuses tiny samples without stored density, and scales by size change; unknown `n_live_tup` is preserved (`e2b2267d24`, `ab79429c26`, `baa86d46a1`, `9693c831c1`) | [vacuum.c#L1341-L1408](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L1341-L1408) [vacuumlazy.c#L1899-L1902](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L1899-L1902) [vacuumlazy.c#L958-L984](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L958-L984) [pgstat_relation.c#L236-L239](../../../../raw/postgres-19/src/backend/utils/activity/pgstat_relation.c#L236-L239) |
| Scoring treats a negative `reltuples` as `0` | [autovacuum.c#L3290-L3317](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3290-L3317) |
| The WAL summarizer marks the last remaining VM page modified on truncation (`dde54ecde2`) | [walsummarizer.c#L1459-L1477](../../../../raw/postgres-19/src/backend/postmaster/walsummarizer.c#L1459-L1477) [014_vm_truncation.pl#L1-L85](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/014_vm_truncation.pl#L1-L85) |
| A normal VACUUM may skip all-visible pages but may scan some for read-ahead or eager freezing; an aggressive VACUUM scans every unfrozen page | [vacuumlazy.c#L41-L67](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L41-L67) |
| A read sets the VM only when on-access pruning's trigger holds: not in recovery, removable `pd_prune_xid`, page full or below `Max(fillfactor target, BLCKSZ/10)`, cleanup lock free | [pruneheap.c#L280-L323](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L280-L323) [pruneheap.c#L336-L338](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L336-L338) [heapam.c#L2083-L2098](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L2083-L2098) [pg_visibility.sql#L117-L151](../../../../raw/postgres-19/contrib/pg_visibility/sql/pg_visibility.sql#L117-L151) |
| A default `initdb` cluster has data checksums on, so hint bits are WAL-logged; the other case needs `--no-data-checksums` and `wal_log_hints = off` (`PGC_POSTMASTER`, boot `false`) | [initdb.c:167](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L167) [initdb.c#L1614-L1617](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1614-L1617) [initdb.c#L3396-L3398](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L3396-L3398) [bootstrap.c#L327-L329](../../../../raw/postgres-19/src/backend/bootstrap/bootstrap.c#L327-L329) [xlog.c#L4670-L4674](../../../../raw/postgres-19/src/backend/access/transam/xlog.c#L4670-L4674) [guc_parameters.dat#L3522-L3526](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3522-L3526) |
| VM truncation writes a full-page image of the last VM page only when the relation needs WAL and hint bits are WAL-logged | [visibilitymap.c#L492-L502](../../../../raw/postgres-19/src/backend/access/heap/visibilitymap.c#L492-L502) |
| The autovacuum cost limit is divided among balanced workers only when the table sets no cost storage parameter | [autovacuum.c#L3000-L3006](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3000-L3006) [autovacuum.c#L1755-L1785](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1755-L1785) |
| `vac_ins` is scored only with a non-negative insert base threshold; `anl` never for TOAST tables or `pg_statistic` | [autovacuum.c#L3319-L3347](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L3319-L3347) [guc_parameters.dat#L249-L256](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L249-L256) |
| Before 19, parallel vacuum (since `40d964ec99`, first in `REL_13_BETA1`) was manual only, tables were processed in list order (`d7965d65fc5` message), and only VACUUM and COPY FREEZE set VM bits (release note for `b46e1e54d07`) | [vacuumparallel.c#L1-L34](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1-L34) [release-19.sgml#L946-L950](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L946-L950) |

## Open Questions

- **On-access VM commit list is a cluster, not a verified-exhaustive count.** Unlike the self-contained `pg_plan_advice` and `REPACK` features, "setting pages all-visible during reads" is the v19 portion of a long-running pruning/freezing/VM refactor. The table above lists the v19-cycle commits I identified as building the capability; it is not claimed to be exhaustive, and it explicitly excludes the pre-v19 foundation `f83d709760d` (2024, "Merge prune, freeze and vacuum WAL record formats"). A full commit-by-commit attribution would need a deeper history pass.
- **Score tuning guidance is not derivable from source.** The source defines the score math and weight ranges but gives no recommended non-default weights; choosing weights for a given workload is an operational question outside this checkout.
- **A header comment lags the code.** `PruneFreezeResult.newly_all_visible` is described in `heapam.h` as set "during phase I of vacuuming", but on-access pruning also reads it to decide whether to record free space in the FSM [heapam.h#PruneFreezeResult](../../../../raw/postgres-19/src/include/access/heapam.h#L317-L321) [pruneheap.c#record-newly-all-visible-FSM](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L389-L413). The code sets the field in any prune-and-freeze pass that sets the VM on a page whose all-visible bit was clear, whichever caller ran it [pruneheap.c#newly_all_visible](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L1423-L1432). Whether the comment is meant to be updated is not settled by this checkout.
- **Verification status.** This page is filed from a claim-to-source map against pinned raw source but has not had an independent claim-by-claim re-verification pass, so `verified_by_agent` remains `not yet` and the title keeps `(unverified)`.

## Source References

- [autovacuum.c](../../../../raw/postgres-19/src/backend/postmaster/autovacuum.c#L1-L3807) — autovacuum daemon: score-weight globals, `AutoVacuumScores`/`TableToProcess`, `relation_needs_vacanalyze`, `do_autovacuum` collection and descending sort, `table_recheck_autovac` parallel-worker selection, and the launcher's separate `avl_dbase`/`adl_score`.
- [vacuumparallel.c](../../../../raw/postgres-19/src/backend/commands/vacuumparallel.c#L1-L1424) — parallel vacuum/autovacuum support: `parallel_vacuum_compute_workers` cap, `PVSharedCostParams` cost-delay propagation.
- [parallel.c#WaitForParallelWorkersToFinish](../../../../raw/postgres-19/src/backend/access/transam/parallel.c#L820-L829) — the waiting autovacuum leader's cost refresh (`4a80214270a`).
- [genam.h#IndexVacuumInfo](../../../../raw/postgres-19/src/include/access/genam.h#L52-L63) / [ginvacuum.c#ginbulkdelete](../../../../raw/postgres-19/src/backend/access/gin/ginvacuum.c#L657-L667) — `is_autovacuum` and GIN's pending-list cleanup in parallel workers (`5fd77f6bb60`).
- [vacuum.c](../../../../raw/postgres-19/src/backend/commands/vacuum.c#L1-L2763) / [vacuum.h](../../../../raw/postgres-19/src/include/commands/vacuum.h#L1-L448) — `VacuumParams.nworkers` semantics, the delay-point cost refresh, the shared parallel cost limit in `compute_parallel_delay()`, and `vac_estimate_reltuples()`.
- [procarray.c#TerminateOtherDBBackends](../../../../raw/postgres-19/src/backend/storage/ipc/procarray.c#L3840-L3962) — `DROP DATABASE ... WITH (FORCE)` permission checks for parallel autovacuum workers.
- [pgstat_relation.c#pgstat_report_vacuum](../../../../raw/postgres-19/src/backend/utils/activity/pgstat_relation.c#L207-L277) — keeping `n_live_tup` when VACUUM's estimate is unknown.
- [walsummarizer.c#SummarizeSmgrRecord](../../../../raw/postgres-19/src/backend/postmaster/walsummarizer.c#L1420-L1479) / [014_vm_truncation.pl](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/014_vm_truncation.pl#L1-L85) — VM truncation in WAL summaries and its test.
- [reloptions.c](../../../../raw/postgres-19/src/backend/access/common/reloptions.c#L1-L2392) — `autovacuum_parallel_workers` heap reloption definition and parse mapping.
- [guc_parameters.dat](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1-L3675) / [globals.c](../../../../raw/postgres-19/src/backend/utils/init/globals.c#L1-L170) / [miscadmin.h](../../../../raw/postgres-19/src/include/miscadmin.h#L1-L550) — `autovacuum_max_parallel_workers` and the five `*_score_weight` GUC definitions and defaults.
- [pruneheap.c](../../../../raw/postgres-19/src/backend/access/heap/pruneheap.c#L1-L2793) — `heap_page_prune_opt` read-only path, `PruneState` VM fields, `heap_page_will_set_vm` decision, on-access safety valve, and newly-all-visible FSM update.
- [freespace.c](../../../../raw/postgres-19/src/backend/storage/freespace/freespace.c#L1-L945) — `RecordPageWithFreeSpace()` and upper-level FSM propagation boundary.
- [heapam.c](../../../../raw/postgres-19/src/backend/access/heap/heapam.c#L1-L9556) / [heapam_handler.c](../../../../raw/postgres-19/src/backend/access/heap/heapam_handler.c#L1-L2726) / [heapam_indexscan.c](../../../../raw/postgres-19/src/backend/access/heap/heapam_indexscan.c#L1-L298) / [heapam.h](../../../../raw/postgres-19/src/include/access/heapam.h#L1-L547) — heap read paths forwarding `SO_HINT_REL_READ_ONLY`, the `HEAP_PAGE_PRUNE_SET_VM` flag, and writer-side VM clearing/WAL registration.
- [heapam_xlog.c](../../../../raw/postgres-19/src/backend/access/heap/heapam_xlog.c#L1-L1460) / [visibilitymap.c](../../../../raw/postgres-19/src/backend/access/heap/visibilitymap.c#L1-L636) / [heapam_xlog.h](../../../../raw/postgres-19/src/include/access/heapam_xlog.h#L1-L529) / [xlog_internal.h](../../../../raw/postgres-19/src/include/access/xlog_internal.h#L1-L400) — VM-clear redo, caller-held VM locking, named WAL block references, and the WAL-format magic.
- [012_vm_consistency.pl](../../../../raw/postgres-19/src/bin/pg_combinebackup/t/012_vm_consistency.pl#L1-L258) / [pg_combinebackup/Makefile](../../../../raw/postgres-19/src/bin/pg_combinebackup/Makefile#L1-L55) / [pg_combinebackup/meson.build](../../../../raw/postgres-19/src/bin/pg_combinebackup/meson.build#L1-L49) — VM-clear coverage across heap operations, WAL summaries, combined incremental-backup restore, VM counts, `pg_check_visible()`, and the test's make/Meson wiring.
- [pg_visibility.sql](../../../../raw/postgres-19/contrib/pg_visibility/sql/pg_visibility.sql#L1-L232) / [pg_visibility.out](../../../../raw/postgres-19/contrib/pg_visibility/expected/pg_visibility.out#L1-L400) — the on-access VM regression tests added by `13243ae44cf`.
- [xlog.h](../../../../raw/postgres-19/src/include/access/xlog.h#L1-L345) / [rel.h](../../../../raw/postgres-19/src/include/utils/rel.h#L1-L731) — `XLogHintBitIsNeeded()` and `RelationNeedsWAL()`, the two gates on the on-access FPI-avoidance check.
- [initdb.c](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1-L3568) / [bootstrap.c](../../../../raw/postgres-19/src/backend/bootstrap/bootstrap.c#L1-L1196) / [xlog.c#DataChecksumsEnabled](../../../../raw/postgres-19/src/backend/access/transam/xlog.c#L4670-L4674) — the data-checksum default of a new cluster and how `XLogHintBitIsNeeded()` reads it, which decides the safety-valve branch.
- [vacuumlazy.c](../../../../raw/postgres-19/src/backend/access/heap/vacuumlazy.c#L1-L3914) — VACUUM's VM-skip behavior (the future-work reduction) and its own use of `HEAP_PAGE_PRUNE_SET_VM`.
- [execUtils.c](../../../../raw/postgres-19/src/backend/executor/execUtils.c#L1-L1525) / [executor.h](../../../../raw/postgres-19/src/include/executor/executor.h#L1-L822) and the scan nodes [nodeSeqscan.c](../../../../raw/postgres-19/src/backend/executor/nodeSeqscan.c#L1-L534), [nodeIndexscan.c](../../../../raw/postgres-19/src/backend/executor/nodeIndexscan.c#L1-L1861), [nodeIndexonlyscan.c](../../../../raw/postgres-19/src/backend/executor/nodeIndexonlyscan.c#L1-L931), [nodeSamplescan.c](../../../../raw/postgres-19/src/backend/executor/nodeSamplescan.c#L1-L366), [nodeTidrangescan.c](../../../../raw/postgres-19/src/backend/executor/nodeTidrangescan.c#L1-L621), [nodeBitmapHeapscan.c](../../../../raw/postgres-19/src/backend/executor/nodeBitmapHeapscan.c#L1-L674) — `ScanRelIsReadOnly` and where read-only scans set the hint.
- [system_views.sql](../../../../raw/postgres-19/src/backend/catalog/system_views.sql#L1-L1541) / [rules.out](../../../../raw/postgres-19/src/test/regress/expected/rules.out#L1-L4105) — `pg_stat_autovacuum_scores` view and its regression coverage.
- [001_parallel_autovacuum.pl](../../../../raw/postgres-19/src/test/modules/test_autovacuum/t/001_parallel_autovacuum.pl#L1-L301) — parallel autovacuum TAP test.
- [config.sgml](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L1-L13735) / [release-19.sgml](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L1-L4669) — same-checkout documentation for `autovacuum_max_parallel_workers`, score-weight release-note wording, and the all-visible read-scan release-note entry (used to locate features; behavior cited to source).

## Navigation

- [v19/index](../../index.md) — PostgreSQL 19 version landing page.
- [versions](../../../versions.md) — version index and source pin manifest.
- [wiki index](../../../index.md) — global catalog.
- [Wiki Glossary (unverified)](../../../glossary.md) — shared vocabulary for every version.
