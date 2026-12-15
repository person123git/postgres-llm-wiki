---
type: common-concept
version: 12
pinned_commit: 45b88269a353ad93744772791feb6d01bc7e1e42
verified: false
verified_by_agent: not yet
---

# Statistics Collector (unverified)

## Contents

- [Definition](#definition)
- [Why It Exists](#why-it-exists)
- [How It Works](#how-it-works)
  - [Mental model](#mental-model)
  - [Logic map](#logic-map)
  - [Writing side: from a backend to the collector](#writing-side-from-a-backend-to-the-collector)
  - [The collector loop](#the-collector-loop)
  - [Reading side: stats files and snapshots](#reading-side-stats-files-and-snapshots)
  - [Lifecycle events](#lifecycle-events)
  - [Branches and exceptional cases](#branches-and-exceptional-cases)
  - [Final causal summary](#final-causal-summary)
- [Where It Appears in Source](#where-it-appears-in-source)
- [Related Structures and Functions](#related-structures-and-functions)
- [Interactions with Other Concepts](#interactions-with-other-concepts)
- [Open Questions](#open-questions)
- [Source References](#source-references)
- [Navigation](#navigation)

## Definition

In PostgreSQL 12, the statistics collector is a separate server process that owns the [cumulative statistics](../../glossary.md#cumulative-statistics): per-table, per-index, per-function and per-database activity counters, plus a few cluster-wide counters. [Backends](../../glossary.md#backend) do not update those totals themselves. They count locally, then send the counts to the collector as UDP messages on a loopback socket. The collector adds them up in its own memory and periodically writes them to stats files, and any process that wants the totals reads those files ([pgstat.c:1-17](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1-L17), [pgstat.c#pgstat_init](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L356-L633), [monitoring.sgml:199-210](../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L199-L210)).

The `pg_stat_*` views that report counts, such as [`pg_stat_all_tables`](../../glossary.md#pg_stat_all_tables), and autovacuum's threshold tests all read the collector's data. The live "what is each process doing now" data behind [`pg_stat_activity`](../../glossary.md#pg_stat_activity) is a different facility, kept in shared memory; the collector has no access to it ([pgstat.h:1018-1021](../../../raw/postgres-12/src/include/pgstat.h#L1018-L1021)).

## Why It Exists

The design lets many processes report activity without ever waiting on each other or on the collector:

- **No shared counters to lock.** Each backend keeps its counts in private memory and hands them over in batches. The collector forks without access to shared memory: `pgstat_start()` detaches it from the main shared memory segment and all dynamic shared memory before it runs `PgstatCollectorMain()` ([pgstat.c:774-778](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L774-L778)).
- **Senders never block.** The socket is non-blocking, so "if the collector falls behind, statistics messages will be discarded; backends won't block waiting to send messages to the collector" ([pgstat.c:568-579](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L568-L579)).
- **Lossy by choice.** The code accepts losing data: "Use of UDP protocol means that we are willing to lose data under heavy load". It only tries to make the receive buffer at least 100 kB so that loss does not come from a tiny default buffer ([pgstat.c:581-606](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L581-L606), [pgstat.c:96](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L96)). The documentation calls the resulting counts "semi-accurate" ([maintenance.sgml:779-784](../../../raw/postgres-12/doc/src/sgml/maintenance.sgml#L779-L784)).
- **Optional.** If the postmaster cannot set up a working socket, the server still starts, without statistics. `pgstat_init()` logs "disabling statistics collector for lack of working socket" and forces `track_counts` off ([pgstat.c:614-633](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L614-L633)).

The cost of this design is staleness and imprecision: totals lag behind activity, and readers see a file snapshot, not live values ([monitoring.sgml:229-239](../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L229-L239)).

## How It Works

### Mental model

The same counter passes through several stores, each with its own owner and freshness.

| Store | What it holds | Owner | Live or stored | Next consumer |
|---|---|---|---|---|
| Pending table entries (`PgStat_TableStatus`, with per-transaction `PgStat_TableXactStatus`) | This backend's counts since its last send | Each backend, private memory ([pgstat.h#PgStat_TableStatus](../../../raw/postgres-12/src/include/pgstat.h#L154-L160), [pgstat.h#PgStat_TableXactStatus](../../../raw/postgres-12/src/include/pgstat.h#L166-L181)) | Live for that backend only | `pgstat_report_stat()` |
| Messages (`PgStat_MsgHdr` plus a payload, at most 1,000 bytes) | One batch of counts, or one event such as "table analyzed" | In flight on the UDP socket ([pgstat.h#PgStat_MsgHdr](../../../raw/postgres-12/src/include/pgstat.h#L194-L208)) | In flight; may be dropped | The collector's `recv()` |
| Collector hash tables (`PgStat_StatDBEntry`, `PgStat_StatTabEntry`) | Running totals | The collector process ([pgstat.h#PgStat_StatDBEntry](../../../raw/postgres-12/src/include/pgstat.h#L591-L626), [pgstat.h#PgStat_StatTabEntry](../../../raw/postgres-12/src/include/pgstat.h#L633-L662)) | Live, authoritative | Written to the temporary stats files |
| Temporary stats files, `stats_temp_directory` (default `pg_stat_tmp`) | `global.stat` and one `db_<oid>.stat` per database | Written by the collector on request ([pgstat.c#get_dbstat_filename](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4980-L4991), [pgstat.h:34](../../../raw/postgres-12/src/include/pgstat.h#L34)) | Stored; as fresh as the last write | Readers |
| A reader's snapshot | A copy of the files, cached in the reader | Each reading process ([pgstat.c:5636-5640](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5636-L5640)) | Stored; frozen until the reader's transaction ends | `pg_stat_*` functions, autovacuum |
| Permanent stats files, `pg_stat/` | The same data, saved across a restart | Written when the collector exits, read and deleted when it starts ([pgstat.h:29-31](../../../raw/postgres-12/src/include/pgstat.h#L29-L31)) | Stored | The next collector |

### Logic map

**Write path (numbered steps):**

1. A backend counts an event in its pending entry. Transactional counts wait for commit or abort ([pgstat.c#AtEOXact_PgStat](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2094-L2172)).
2. Outside a transaction, `pgstat_report_stat()` packs non-zero entries into tabstat messages and sends them, at most once per 500 ms unless forced ([pgstat.c#pgstat_report_stat](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L813-L914)).
3. Event reporters send single messages at once: `pgstat_report_vacuum()`, `pgstat_report_analyze()`, resets, drops, deadlocks, temp files and others ([pgstat.c:1388-1580](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1388-L1580)).
4. The collector's inner loop receives each message and dispatches it by `m_type` to a `pgstat_recv_*()` function that updates its hash tables ([pgstat.c:4520-4636](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4520-L4636)).

**Read path (decision tree, in `backend_read_statsfile()`):**

```text
snapshot already loaded in this transaction?                 (5649-5651)
 ├─ yes ─> use it unchanged
 └─ no  ─> min_ts = now - 500 ms (autovacuum worker: now - 10 ms)   (5682-5706)
            loop up to 10 s, every 10 ms:                        (5670-5750)
              file timestamp for my database >= min_ts?
               ├─ yes ─> stop waiting
               └─ no  ─> every 640 ms send an inquiry to the collector; sleep 10 ms
            timed out? ─> LOG "using stale statistics ..." and read the old file  (5752-5755)
            read files: launcher = all databases, shallow;
                        others = own database + shared catalogs, deep          (5757-5765)
```

All line numbers in the diagram are in [pgstat.c#backend_read_statsfile](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5642-L5766). The timing constants are [pgstat.c:77-94](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L77-L94).

### Writing side: from a backend to the collector

**Input:** a counted event. **Output:** a UDP datagram.

A relation is counted only if its relcache entry was linked to a pending entry by `pgstat_initstats()`. That happens only for relations with storage, and only while the socket works and `track_counts` is on ([pgstat.c#pgstat_initstats](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1751-L1784)). Counts that depend on the transaction outcome stay in per-nesting-level records until commit or abort decides what reaches the pending totals ([pgstat.c#AtEOXact_PgStat](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2094-L2172), [pgstat.c#AtEOSubXact_PgStat](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2181-L2269)).

`pgstat_report_stat()` is called with `force = false` when a backend becomes idle. It returns early unless 500 ms have passed since its last send. Otherwise it copies every non-zero pending entry into tabstat messages of up to `PGSTAT_NUM_TABENTRIES` entries each, sends them, and zeroes the pending entries ([postgres.c:4168](../../../raw/postgres-12/src/backend/tcop/postgres.c#L4168), [pgstat.c:831-838](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L831-L838), [pgstat.c:872-899](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L872-L899), [pgstat.h:264-278](../../../raw/postgres-12/src/include/pgstat.h#L264-L278)). A backend's exit hook calls it with `force = true` ([pgstat.c#pgstat_beshutdown_hook](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L3083-L3094)).

`pgstat_send()` sets the message size in the header and calls `send()` once, retrying only on `EINTR`. Every other failure is ignored, so a full socket buffer drops the message silently ([pgstat.c#pgstat_send](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4341-L4360)).

### The collector loop

**Input:** datagrams and inquiries. **Output:** updated totals and fresh files.

At start, the collector loads the permanent files, or starts empty when they are missing ([pgstat.c:4456-4460](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4456-L4460), [pgstat.c:5169-5185](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5169-L5185)). It then deletes them, because "the in-memory status is now authoritative, and the files would be out of date" ([pgstat.c:5121-5123](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5121-L5123), [pgstat.c:5335-5339](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5335-L5339)).

Its inner loop runs as long as messages keep arriving. On each pass it reloads configuration after `SIGHUP`, writes the stats files if a reader has asked for a newer one, and receives one message ([pgstat.c:4491-4522](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4491-L4522)). A message whose size disagrees with its header is skipped; otherwise a `switch` on `m_type` calls the matching receive function ([pgstat.c:4546-4636](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4546-L4636)). When the socket is empty, it sleeps until a message, a latch set or postmaster death ([pgstat.c:4640-4672](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4640-L4672)).

Files are written only on demand. A reader that needs fresher data sends an inquiry with its cutoff time. `pgstat_recv_inquiry()` ignores requests that the last write already satisfies, and otherwise queues the database in `pending_write_requests` ([pgstat.c#pgstat_recv_inquiry](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5817-L5900)). The writer goes through a temporary file and `rename()`, so a reader never sees a half-written file ([pgstat.c#pgstat_write_statsfiles](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4855-L4973)).

### Reading side: stats files and snapshots

**Input:** a call such as `pg_stat_get_mod_since_analyze()`. **Output:** a value from a cached snapshot.

The first statistics read in a transaction calls `backend_read_statsfile()`. It waits until the file for its database is recent enough, then loads it into memory ([pgstat.c#backend_read_statsfile](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5642-L5766)). The snapshot stays until `pgstat_clear_snapshot()` runs at transaction end, or the SQL function `pg_stat_clear_snapshot()` calls it ([pgstat.c#pgstat_clear_snapshot](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5796-L5807), [pgstat.c:2167-2171](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2167-L2171)). Therefore two reads in one transaction agree with each other, and neither sees changes made in between.

How fresh is "recent enough" depends on the reader. A normal backend accepts a file up to 500 ms old; an autovacuum worker accepts at most 10 ms, because it must not act on stale counts ([pgstat.c:5682-5706](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5682-L5706)). The autovacuum launcher reads all databases shallowly, without per-table data; every other reader reads its own database and the shared catalogs in full ([pgstat.c:5757-5765](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5757-L5765)).

### Lifecycle events

| Event | State before | State after | Effect on later reads |
|---|---|---|---|
| Postmaster start | No socket | `pgstat_init()` creates, binds and tests the loopback socket, or disables statistics ([postmaster.c:1308](../../../raw/postgres-12/src/backend/postmaster/postmaster.c#L1308), [pgstat.c#pgstat_init](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L356-L633)) | Without a socket, nothing is counted and `track_counts` reads off |
| Collector start | Permanent files from the last exit, or none | Totals loaded, permanent files deleted ([pgstat.c:4456-4460](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4456-L4460), [pgstat.c:5335-5339](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5335-L5339)) | Counts continue from the saved values |
| Collector exit by `SIGQUIT` or postmaster death | Totals in memory | Permanent files written to `pg_stat/`, temporary file removed ([pgstat.c#pgstat_exit](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4686-L4694), [pgstat.c:4675-4678](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4675-L4678), [pgstat.c:4964-4965](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4964-L4965)) | The next collector loads them |
| Collector dies abnormally (for example killed) | Totals in memory, no permanent files | The postmaster logs it and starts a new collector, at most once per 60 s, without a system-wide reset ([postmaster.c:3138-3151](../../../raw/postgres-12/src/backend/postmaster/postmaster.c#L3138-L3151), [pgstat.c:741-751](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L741-L751)) | The new collector finds no permanent files and starts from zero |
| Clean shutdown | Running | The postmaster sends `SIGQUIT` to the collector once no backends are left ([postmaster.c:3048-3061](../../../raw/postgres-12/src/backend/postmaster/postmaster.c#L3048-L3061)) | Totals survive the restart |
| Startup that performs recovery: crash, immediate shutdown, archive recovery, standby | Any files | `StartupXLOG()` calls `pgstat_reset_all()`, which deletes the temporary and permanent files ([xlog.c:6843-6846](../../../raw/postgres-12/src/backend/access/transam/xlog.c#L6843-L6846), [pgstat.c#pgstat_reset_all](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L686-L690)) | Every counter starts at zero |
| `pg_stat_reset()`, `pg_stat_reset_single_table_counters()` | Entries exist | The collector drops the database's entries, or the one entry ([pgstat.c#pgstat_recv_resetcounter](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6093-L6122), [pgstat.c#pgstat_recv_resetsinglecounter](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6159-L6178)) | Readers see zeros; autovacuum treats a missing table entry as "no data" |
| Object dropped | Entry exists | `VACUUM` and autovacuum run `pgstat_vacuum_stat()`, which sends purge messages for objects no longer in the catalogs ([vacuum.c:271-276](../../../raw/postgres-12/src/backend/commands/vacuum.c#L271-L276), [autovacuum.c:1978](../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L1978), [pgstat.c#pgstat_recv_tabpurge](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L6017-L6040)) | Dead entries disappear only after such a run |

### Branches and exceptional cases

| Condition or state | Behavior | Consequence |
|---|---|---|
| Collector socket buffer full | `send()` fails, the error is ignored ([pgstat.c#pgstat_send](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4341-L4360)) | Those counts are lost |
| Backend committed within 500 ms of its last send and stays idle | Nothing sends the counts until the next idle point or exit ([pgstat.c:831-838](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L831-L838)) | Totals lag by that backend's last transaction |
| Collector does not answer within 10 s | The reader logs "using stale statistics instead of current ones because stats collector is not responding" and reads the old file ([pgstat.c:5752-5755](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5752-L5755), [pgstat.c:83](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L83)) | Readers continue with stale data |
| No stats file yet | Readers and the collector treat counters as zero ([pgstat.c:5169-5185](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5169-L5185)) | New databases read as empty |
| Stats file from another format version | Reported as corrupted; the data is not used ([pgstat.c:5188-5195](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5188-L5195), [pgstat.h:576-585](../../../raw/postgres-12/src/include/pgstat.h#L576-L585)) | Counters start over |
| `track_counts = off` (boot value `on`) | `pgstat_initstats()` links no pending entries ([guc.c#track_counts](../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1393-L1400), [pgstat.c:1768-1773](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1768-L1773)) | Table and index counts stop for that session or the cluster, and threshold-based autovacuum stops ([autovacuum.c#AutoVacuumingActive](../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3207-L3212)) |

`track_counts` is `PGC_SUSET` (see [GUC context](../../glossary.md#guc-context)), so a superuser can change it with `SET` for a session, or in the configuration file with a reload ([guc.c#track_counts](../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1393-L1400)). `stats_temp_directory` is `PGC_SIGHUP`, so a new location takes effect after a reload ([guc.c#stats_temp_directory](../../../raw/postgres-12/src/backend/utils/misc/guc.c#L4076-L4084)).

### Final causal summary

Backend activity → counted in private pending entries, settled at transaction end → sent as non-blocking UDP datagrams at idle, at most every 500 ms, or at once for events → added by the collector to in-memory totals, with drops under load → written to `pg_stat_tmp` files only when a reader asks for fresher data → loaded by the reader into a snapshot frozen for its transaction → used by `pg_stat_*` views and autovacuum. The totals survive a clean restart through `pg_stat/`, are lost when the collector dies abnormally, and are wiped by any startup that performs recovery.

## Where It Appears in Source

```text
raw/postgres-12/
├── src/backend/postmaster/pgstat.c      collector, send/receive, files, readers, backend status array
├── src/include/pgstat.h                 message types and structs, file names, counting macros
├── src/backend/postmaster/postmaster.c  pgstat_init(), start, restart, shutdown of the collector
├── src/backend/postmaster/autovacuum.c  main reader for vacuum and analyze decisions
├── src/backend/utils/adt/pgstatfuncs.c  pg_stat_get_*() and pg_stat_reset*() SQL functions
├── src/backend/catalog/system_views.sql pg_stat_* views over those functions
├── src/backend/access/transam/xlog.c    pgstat_reset_all() during recovery
└── doc/src/sgml/monitoring.sgml         "The Statistics Collector" chapter
```

Citations: [pgstat.c](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1-L17), [pgstat.h#StatMsgType](../../../raw/postgres-12/src/include/pgstat.h#L48-L69), [postmaster.c:1308](../../../raw/postgres-12/src/backend/postmaster/postmaster.c#L1308), [autovacuum.c#relation_needs_vacanalyze](../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2958-L3096), [pgstatfuncs.c#pg_stat_get_mod_since_analyze](../../../raw/postgres-12/src/backend/utils/adt/pgstatfuncs.c#L184-L196), [system_views.sql#pg_stat_all_tables](../../../raw/postgres-12/src/backend/catalog/system_views.sql#L552-L581), [xlog.c:6843-6846](../../../raw/postgres-12/src/backend/access/transam/xlog.c#L6843-L6846), [monitoring.sgml#monitoring-stats](../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L132-L155).

## Related Structures and Functions

| Symbol | Role | Source |
|---|---|---|
| `StatMsgType`, `PgStat_MsgHdr`, `PGSTAT_MAX_MSG_SIZE` | Message kinds and header; 1,000-byte cap keeps datagrams under the loopback MTU | [pgstat.h#StatMsgType](../../../raw/postgres-12/src/include/pgstat.h#L48-L69), [pgstat.h:194-208](../../../raw/postgres-12/src/include/pgstat.h#L194-L208) |
| `PgStat_TableStatus`, `PgStat_TableXactStatus`, `PgStat_TableCounts` | Backend-side pending counts | [pgstat.h:98-181](../../../raw/postgres-12/src/include/pgstat.h#L98-L181) |
| `PgStat_StatDBEntry`, `PgStat_StatTabEntry` | Collector-side totals | [pgstat.h:591-662](../../../raw/postgres-12/src/include/pgstat.h#L591-L662) |
| `pgstat_init()`, `pgstat_start()` | Socket setup in the postmaster; forking the collector | [pgstat.c#pgstat_init](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L356-L633), [pgstat.c#pgstat_start](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L728-L788) |
| `pgstat_report_stat()`, `pgstat_send()` | Batched and single sends | [pgstat.c#pgstat_report_stat](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L813-L914), [pgstat.c#pgstat_send](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4341-L4360) |
| `PgstatCollectorMain()`, `pgstat_recv_*()` | Collector loop and per-message handlers | [pgstat.c#PgstatCollectorMain](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4428-L4681) |
| `pgstat_write_statsfiles()`, `pgstat_read_statsfiles()`, `get_dbstat_filename()` | File writing and loading | [pgstat.c#pgstat_write_statsfiles](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4855-L4973), [pgstat.c#pgstat_read_statsfiles](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5129-L5342) |
| `backend_read_statsfile()`, `pgstat_send_inquiry()`, `pgstat_clear_snapshot()` | Reader freshness wait and snapshot lifetime | [pgstat.c#backend_read_statsfile](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5642-L5766), [pgstat.c#pgstat_send_inquiry](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1605-L1616), [pgstat.c#pgstat_clear_snapshot](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5796-L5807) |
| `pgstat_vacuum_stat()`, `pgstat_reset_all()` | Purging dropped objects; wiping all files | [pgstat.c#pgstat_vacuum_stat](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1023-L1192), [pgstat.c#pgstat_reset_all](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L686-L690) |
| GUCs `track_counts`, `track_functions`, `track_io_timing`, `stats_temp_directory` | Switch counting on and off; file location | [guc.c#track_counts](../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1393-L1400), [guc.c#track_io_timing](../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1402-L1409), [guc.c#track_functions](../../../raw/postgres-12/src/backend/utils/misc/guc.c#L4400-L4407), [guc.c#stats_temp_directory](../../../raw/postgres-12/src/backend/utils/misc/guc.c#L4076-L4084) |

## Interactions with Other Concepts

- **[Autovacuum](../../glossary.md#autovacuum).** Autovacuum is the collector's most important reader. The worker's vacuum and analyze decisions use `n_dead_tuples` and `changes_since_analyze` from the collector, and `reltuples` from `pg_class` ([autovacuum.c:3060-3080](../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3060-L3080)). Because the counts are lossy and lag, autovacuum's timing is approximate. Without collector data for a table, autovacuum only performs wraparound vacuums on it ([autovacuum.c:3082-3091](../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L3082-L3091)). See [n_mod_since_analyze](../../glossary.md#n_mod_since_analyze).
- **Backend status array.** `pg_stat_activity`'s data is kept in a `PgBackendStatus` array in shared memory, which `pgstat.c` also manages, but "the collector process has no involvement in, or even access to, these structs" ([pgstat.h:1018-1027](../../../raw/postgres-12/src/include/pgstat.h#L1018-L1027), [pgstat.c:2629-2639](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L2629-L2639)). `track_activities` controls that array, not the collector ([guc.c#track_activities](../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1382-L1389)).
- **Planner [statistics](../../glossary.md#statistics).** The collector's activity counters are unrelated to the column statistics that `ANALYZE` stores in `pg_statistic` for the planner. `ANALYZE` reports to the collector only that it ran and how many live and dead rows it estimated ([pgstat.c#pgstat_report_analyze](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1438-L1482)).
- **Crash recovery.** Recovery treats the stats as invalid and deletes them ([xlog.c:6843-6846](../../../raw/postgres-12/src/backend/access/transam/xlog.c#L6843-L6846)). So any decision driven by accumulated counts, such as the next auto-analyze, starts over after a crash.
- **[Postmaster](../../glossary.md#postmaster).** The postmaster creates the socket, forks and restarts the collector, and stops it during shutdown. A collector failure never forces the rest of the system to restart ([postmaster.c:3138-3151](../../../raw/postgres-12/src/backend/postmaster/postmaster.c#L3138-L3151)).

## Open Questions

- **Docs vs source on when the permanent copy is written.** [monitoring.sgml:206-210](../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L206-L210) says the permanent copy is stored "when the server shuts down cleanly". In the source, the collector writes it whenever its loop ends: on `SIGQUIT`, which the postmaster also sends during crash handling, and on postmaster death ([pgstat.c:4640-4678](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4640-L4678), [postmaster.c:3606-3613](../../../raw/postgres-12/src/backend/postmaster/postmaster.c#L3606-L3613)). After a crash, `StartupXLOG()` deletes those files anyway, so the documented outcome holds; the wording is narrower than the mechanism.
- **Message ordering.** The page assumes the collector processes datagrams from one sender in the order sent. That is a property of the loopback socket, not of PostgreSQL code, so the pinned source cannot establish it.
- **`EXEC_BACKEND` builds** (Windows) start the collector through `pgstat_forkexec()`, and the Windows wait loop uses a 2-second timeout ([pgstat.c:4650-4664](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4650-L4664)). This page does not trace those paths further.

## Source References

- [pgstat.c:1-17](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L1-L17)
- [pgstat.c#pgstat_init](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L356-L633)
- [pgstat.c#PgstatCollectorMain](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L4428-L4681)
- [pgstat.c#backend_read_statsfile](../../../raw/postgres-12/src/backend/postmaster/pgstat.c#L5642-L5766)
- [pgstat.h#PgStat_MsgHdr](../../../raw/postgres-12/src/include/pgstat.h#L194-L208)
- [pgstat.h:1018-1027](../../../raw/postgres-12/src/include/pgstat.h#L1018-L1027)
- [postmaster.c:3138-3151](../../../raw/postgres-12/src/backend/postmaster/postmaster.c#L3138-L3151)
- [autovacuum.c#relation_needs_vacanalyze](../../../raw/postgres-12/src/backend/postmaster/autovacuum.c#L2958-L3096)
- [xlog.c:6843-6846](../../../raw/postgres-12/src/backend/access/transam/xlog.c#L6843-L6846)
- [guc.c#track_counts](../../../raw/postgres-12/src/backend/utils/misc/guc.c#L1393-L1400)
- [monitoring.sgml#monitoring-stats](../../../raw/postgres-12/doc/src/sgml/monitoring.sgml#L132-L155)
- [maintenance.sgml:779-784](../../../raw/postgres-12/doc/src/sgml/maintenance.sgml#L779-L784)

## Navigation

- [v12/index](../index.md)
- [wiki index](../../index.md)
- [versions](../../versions.md)
- [PostgreSQL 12 Codebase Navigation Guide (unverified)](../codebase-navigation-guide.md)
- [Wiki Glossary (unverified)](../../glossary.md)
