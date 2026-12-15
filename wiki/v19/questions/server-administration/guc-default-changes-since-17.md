---
type: question
version: 19
pinned_commit: 5c839a2a08b9b87a349be97371fac6c5a2873b10
verified: false
verified_by_agent: not yet
---

# GUC Default-Value Changes from PostgreSQL 17 to PostgreSQL 19 (unverified)

## Contents

- [Question](#question)
- [Answer](#answer)
  - [Short answer](#short-answer)
  - [Where a default comes from](#where-a-default-comes-from)
  - [Scope and method](#scope-and-method)
  - [effective_io_concurrency and maintenance_io_concurrency: 16 (PostgreSQL 18)](#effective_io_concurrency-and-maintenance_io_concurrency-16-postgresql-18)
  - [log_lock_waits: on (PostgreSQL 19)](#log_lock_waits-on-postgresql-19)
  - [jit: off (PostgreSQL 19)](#jit-off-postgresql-19)
  - [max_locks_per_transaction: 128 (PostgreSQL 19)](#max_locks_per_transaction-128-postgresql-19)
  - [default_toast_compression: lz4 when built with LZ4 (PostgreSQL 19)](#default_toast_compression-lz4-when-built-with-lz4-postgresql-19)
  - [ssl_groups, formerly ssl_ecdh_curve: X25519:prime256v1 (PostgreSQL 18)](#ssl_groups-formerly-ssl_ecdh_curve-x25519prime256v1-postgresql-18)
  - [Defaults that initdb changes in new clusters](#defaults-that-initdb-changes-in-new-clusters)
  - [Changes that look like default changes but are not](#changes-that-look-like-default-changes-but-are-not)
  - [Parameters added since 17.0, with their defaults](#parameters-added-since-170-with-their-defaults)
  - [When a new default takes effect](#when-a-new-default-takes-effect)
  - [Checking a running server, and restoring 17 behavior](#checking-a-running-server-and-restoring-17-behavior)
  - [Final causal summary](#final-causal-summary)
- [Context Reviewed](#context-reviewed)
- [Evidence Map](#evidence-map)
- [Open Questions](#open-questions)
- [Source References](#source-references)
- [Navigation](#navigation)

## Question

In PostgreSQL 19, summarize all GUC default-value changes since PostgreSQL 17.

## Answer

### Short answer

Between the PostgreSQL 17.0 release (`REL_17_0`) and the PostgreSQL 19.0 release (`REL_19_0`, the pin of this page), seven built-in [GUC](../../../glossary.md#guc) parameters changed their compiled-in default, the [boot value](../../../glossary.md#boot-value). Three changed in PostgreSQL 18, and one of those, `ssl_ecdh_curve`, was also renamed to `ssl_groups`. Four changed in PostgreSQL 19. Two more defaults changed in what `initdb` writes or builds into a new cluster. No contrib or PL parameter that existed in 17.0 changed its default.

Boot-value changes:

| Parameter | 17.0 default | 19.0 default | Release | Commit | Apply scope ([context](../../../glossary.md#guc-context)) |
|---|---|---|---|---|---|
| `effective_io_concurrency` | 1, or 0 on builds without prefetch support | 16 on every build | 18 | `ff79b5b2ab`, `2a5e709e72` | session (`user`) |
| `maintenance_io_concurrency` | 10, or 0 on builds without prefetch support | 16 on every build | 18 | `cc6be07ebd`, `2a5e709e72` | session (`user`) |
| `ssl_groups`, formerly `ssl_ecdh_curve` | `prime256v1` | `X25519:prime256v1` | 18 | `3d1ef3a15c` (rename and list), `daa02c6bd9` (X25519) | reload (`sighup`) |
| `log_lock_waits` | `off` | `on` | 19 | `2aac62be8c` | session, superuser or `SET` privilege (`superuser`) |
| `jit` | `on` | `off` | 19 | `7f8c88c2b8` | session (`user`) |
| `max_locks_per_transaction` | 64 | 128 | 19 | `79534f9065` | restart (`postmaster`) |
| `default_toast_compression` | `pglz` | `lz4` if the server was built with LZ4, otherwise `pglz` | 19 | `34dfca2934` | session (`user`) |

Defaults that `initdb` changes in new clusters:

| What | 17 | 19 | Release | Commit |
|---|---|---|---|---|
| Data checksums, so `data_checksums` reports `on` | off unless `--data-checksums` | on unless `--no-data-checksums` | 18 | `04bec894a0` |
| `effective_io_concurrency` on builds without prefetch support | `initdb` wrote a commented `effective_io_concurrency = 0` line | no special case; 16 like every other build | 18 | `2a5e709e72` |

Citations for every row are in the sections below. Two parameters changed type but kept the same default behavior, `log_connections` (boolean `off` to the empty list `''`) and `log_min_messages` (enum `warning` to the list `'warning'`). One parameter was removed: `escape_string_warning`. Those, and other changes that only look like default changes, are in [Changes that look like default changes but are not](#changes-that-look-like-default-changes-but-are-not).

### Where a default comes from

A parameter has more than one "default", and the changes above live in different places. This table separates them.

| Value | Meaning | Source | Live or stored | Later use |
|---|---|---|---|---|
| Boot value (`boot_val`) | The compiled-in default | The `boot_val` field of the parameter's record in `guc_parameters.dat`, built into the server binary ([guc_parameters.dat:15-34](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L15-L34), [guc_parameters.dat#jit](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1453-L1458)) | Fixed in the binary | Copied into the C variable and into `reset_val` at startup ([guc.c#InitializeOneGUCOption](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L1522-L1553)) |
| C variable initializer | The value the variable holds before GUC initialization | The variable's definition, for example `bool jit_enabled = false;` ([jit.c:33](../../../../raw/postgres-19/src/backend/jit/jit.c#L33)) | Fixed in the binary | Overwritten by the boot value at startup. Assert-enabled builds check that the two agree ([guc.c:1297-1316](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L1297-L1316)) |
| Commented line in `postgresql.conf.sample` | Documentation of the boot value | The sample file, whose header says the commented settings "represent the default values" ([postgresql.conf.sample:13-15](../../../../raw/postgres-19/src/backend/utils/misc/postgresql.conf.sample#L13-L15)) | Text only; a commented line sets nothing | Copied by `initdb` into the new cluster's `postgresql.conf` |
| Line that `initdb` writes | A cluster-specific value, live or commented | `initdb`'s `setup_config()` rewrites lines with `replace_guc_value()`, live or prefixed with `#` ([initdb.c#replace_guc_value](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L526-L556), [initdb.c:1291-1299](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1291-L1299)) | Stored in the cluster's `postgresql.conf` | A live line overrides the boot value at every startup and reload |
| `reset_val` | The value `RESET` returns to in a session | Starts as the boot value, then takes the configuration-file value ([system-views.sgml#view-pg-settings](../../../../raw/postgres-19/doc/src/sgml/system-views.sgml#L3835-L3852)) | Live, per server process | Shown in `pg_settings.reset_val` |

Two consequences matter for an upgrade.

- A boot-value change reaches every cluster whose configuration does not set the parameter. This is because the server starts from the boot value and only a live setting overrides it ([guc.c#InitializeOneGUCOption](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L1522-L1553)).
- A cluster whose configuration sets the parameter keeps its setting. For `max_locks_per_transaction` this still changes behavior, because the lock table is sized differently in 19; see [its section](#max_locks_per_transaction-128-postgresql-19).

The decision for one parameter at server start or reload is:

```text
server start or configuration reload
│
├─ live setting from postgresql.conf, postgresql.auto.conf or the command line?
│     yes ──► that value is used; a boot-value change has no effect
│     no
│      ▼
├─ was the line just removed from the file (reload only)?
│     yes ──► the value reverts to the boot value
│             (a postmaster-context value instead waits for a restart)
│     no
│      ▼
└─ the boot value from guc_parameters.dat is used
      └─ for a macro boot value, the build's own macro value, for example
         lz4 or pglz for default_toast_compression
```

Keyed citations: startup initialization ([guc.c#InitializeOneGUCOption](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L1522-L1553)); revert on removal from the file, and the restart rule for `postmaster` context ([guc.c:448-498](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L448-L498)); macro boot value for TOAST compression ([toast_compression.h:55-63](../../../../raw/postgres-19/src/include/access/toast_compression.h#L55-L63)).

### Scope and method

"PostgreSQL 17" here means the 17.0 release tag `REL_17_0` (commit `d7ec59a63d`). "PostgreSQL 19" means `REL_19_0` (`5c839a2a08`), the pin of this page. Both endpoints were read in the pinned `raw/postgres-19` checkout, which carries the full history, including the 17 tags.

The comparison went like this.

1. The 17.0 boot values came from `REL_17_0:src/backend/utils/misc/guc_tables.c`, read with `git show` in the v19 checkout: 393 parameters in five typed C arrays.
2. The 19.0 boot values came from `src/backend/utils/misc/guc_parameters.dat`: 439 records. PostgreSQL 19 generates its GUC tables from this file. The conversion was commit `6359989654` ("Generate GUC tables from .dat file"), first released in 19.
3. For each name present at both tags, the boot values were compared. Where a boot value is a macro, the macro's value was compared too. That is how the I/O concurrency change was found: the boot value text `DEFAULT_EFFECTIVE_IO_CONCURRENCY` is unchanged, but the macro changed ([bufmgr.h:170-171](../../../../raw/postgres-19/src/include/storage/bufmgr.h#L170-L171)).
4. Unit flags were compared, because a unit change would change the effective default even with the same number. No parameter present at both tags changed its unit.
5. `postgresql.conf.sample`, `initdb.c` and every commit touching the GUC tables between the 17 branch point (`7dcc6f8e6d`, 2024-07-01) and `REL_19_0` were reviewed. Commit subjects across the whole range were also searched for "default".
6. Parameters that contrib and PL modules define with `DefineCustom*Variable()` were compared value by value between `REL_17_0` and `REL_19_0`. At `REL_17_0`, 12 of the 176 contrib and PL `.c` files define such parameters, 41 in all. Every one still exists in 19 with an identical boot value. The 19 tree adds 13; see [Parameters added since 17.0](#parameters-added-since-170-with-their-defaults).

Each 17.0 value on this page is cited from `REL_17_0:src/backend/utils/misc/guc_tables.c` with its line range in that tagged file. Those references are plain text, not links, because the 17.0 file exists only in history. The links point at the current 19 code.

Out of scope: changes of [GUC context](../../../glossary.md#guc-context), minimum or maximum, and description, and defaults that are not GUCs. The adjacent non-GUC default changes in this range include `EXPLAIN ANALYZE` turning on `BUFFERS` (`c2a4078eba`), the subscription `streaming` option defaulting to `parallel` (`1bf1140be8`) and `pg_dump`'s statistics export (`34eb2a80d5`).

### effective_io_concurrency and maintenance_io_concurrency: 16 (PostgreSQL 18)

Both parameters now default to 16. Each boot value is a macro, and only the macros changed ([guc_parameters.dat#effective_io_concurrency](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L854-L862), [guc_parameters.dat#maintenance_io_concurrency](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1946-L1955), [bufmgr.h:170-171](../../../../raw/postgres-19/src/include/storage/bufmgr.h#L170-L171)). The C variables start from the same macros ([bufmgr.c:200](../../../../raw/postgres-19/src/backend/storage/buffer/bufmgr.c#L200), [bufmgr.c:207](../../../../raw/postgres-19/src/backend/storage/buffer/bufmgr.c#L207)).

The history, in commit order:

1. `ff79b5b2ab` ("Increase default effective_io_concurrency to 16") raised `effective_io_concurrency` from 1 to 16 on builds with `USE_PREFETCH`. Its message says the default "has been 1 since it was introduced" and that 1 "actually performs worse than 0", because it issues extra system calls without prefetching enough.
2. `cc6be07ebd` ("Increase default maintenance_io_concurrency to 16") raised `maintenance_io_concurrency` from 10 to 16 on the same builds, to keep the two defaults equal. Its diff changes `#define DEFAULT_MAINTENANCE_IO_CONCURRENCY 10` to `16` inside the `USE_PREFETCH` branch.
3. `2a5e709e72` ("Enable IO concurrency on all systems") lets both parameters exceed 0 on systems without `posix_fadvise` support. Its message explains that [asynchronous I/O](../../../glossary.md#asynchronous-io) provides concurrency there through `io_method=worker`. Its diff removes the `#else` branch that set both macros to 0, and the `initdb` code that wrote a commented `effective_io_concurrency = 0`; see [Defaults that initdb changes in new clusters](#defaults-that-initdb-changes-in-new-clusters).

So the 17.0 default was conditional, while the 19 default is not:

| Part | 17.0 | 19.0 |
|---|---|---|
| Default | `effective_io_concurrency` 1 and `maintenance_io_concurrency` 10 when `USE_PREFETCH` is defined (`REL_17_0:src/include/storage/bufmgr.h` lines 157-164) | 16 and 16 on every build ([bufmgr.h:170-171](../../../../raw/postgres-19/src/include/storage/bufmgr.h#L170-L171)) |
| Cause of the other value | A build without `USE_PREFETCH`. In 19, as in 17, `USE_PREFETCH` follows `USE_POSIX_FADVISE`, which requires a declared `posix_fadvise()` ([pg_config_manual.h:140-153](../../../../raw/postgres-19/src/include/pg_config_manual.h#L140-L153)). In 17.0 that included macOS: its `fcntl(F_RDADVISE)` path came only in 18 with `6654bb9204` ("macOS doesn't have posix_fadvise()"), which now defines `USE_PREFETCH` there ([darwin.h:10-13](../../../../raw/postgres-19/src/include/port/darwin.h#L10-L13)) | No longer relevant to the defaults |
| Mechanism | The `#else` branch defined both macros as 0, and `initdb` wrote `#effective_io_concurrency = 0` (`REL_17_0:src/bin/initdb/initdb.c` lines 1319-1322) | `2a5e709e72` removed both; the macros are unconditional |

All three first shipped in 18.0. The same-checkout docs agree: "The default is 16" for both ([config.sgml#guc-effective-io-concurrency](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L2832-L2848), [config.sgml#guc-maintenance-io-concurrency](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L2871-L2884)).

What the change affects: the number of I/Os issued ahead. According to `2a5e709e72`, only subsystems that use the [read stream](../../../glossary.md#read-stream) API benefit on systems without fadvise. Recovery [prefetch](../../../glossary.md#prefetch), which uses OS advice directly, still does not benefit there. `cc6be07ebd` adds that `maintenance_io_concurrency` also controls each vacuum worker's I/O concurrency.

### log_lock_waits: on (PostgreSQL 19)

`log_lock_waits` now defaults to `on` in both the GUC record and the C variable ([guc_parameters.dat#log_lock_waits](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1753-L1757), [proc.c:67](../../../../raw/postgres-19/src/backend/storage/lmgr/proc.c#L67)). In 17.0 it defaulted to `false` (`REL_17_0:src/backend/utils/misc/guc_tables.c` lines 1503-1511). The commit is `2aac62be8c` ("Default to log_lock_waits=on"). Its reasoning: a session stuck behind a lock for more than a second is "almost always a problem that is worth a log entry".

The mechanism uses the [deadlock](../../../glossary.md#deadlock) timer:

1. A backend that waits for a [heavyweight lock](../../../glossary.md#heavyweight-lock) arms the deadlock-check timeout for `deadlock_timeout`, whose default is 1000 ms ([proc.c:1405](../../../../raw/postgres-19/src/backend/storage/lmgr/proc.c#L1405), [guc_parameters.dat#deadlock_timeout](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L634-L641)).
2. After the deadlock check has run, `ProcSleep()` measures the wait. If `log_lock_waits` is on, it builds a log report about the wait ([proc.c:1594-1620](../../../../raw/postgres-19/src/backend/storage/lmgr/proc.c#L1594-L1620)).
3. So with both defaults, a 19 server logs every lock wait that lasts longer than one second. A 17 server logged none unless an administrator turned the setting on.

The docs agree: "The default is on" ([config.sgml#guc-log-lock-waits](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L8473-L8486)), and the 19 release notes list the change ([release-19.sgml:1582-1592](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L1582-L1592)).

### jit: off (PostgreSQL 19)

`jit` now defaults to `off` in both the GUC record and the C variable ([guc_parameters.dat#jit](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1453-L1458), [jit.c:33](../../../../raw/postgres-19/src/backend/jit/jit.c#L33)). In 17.0 it defaulted to `true` (`REL_17_0:src/backend/utils/misc/guc_tables.c` lines 1914-1923). The commit is `7f8c88c2b8` ("jit: Change the default to off."). Its message gives the reason. JIT costing cannot estimate LLVM compilation cost, so a small cost increase can switch JIT on and cause "a performance cliff". It also notes that large deployments already disable JIT by default.

How the default acts, in order:

1. The planner marks a plan for [JIT compilation](../../../glossary.md#jit-compilation) only when `jit_enabled` is true and the plan's total cost exceeds `jit_above_cost` ([planner.c:710-712](../../../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L710-L712)). `jit_above_cost` keeps its default of 100000 ([guc_parameters.dat:1460-1465](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1460-L1465)).
2. The executor's provider loader does not even try to load the JIT library when `jit_enabled` is false ([jit.c#provider_init](../../../../raw/postgres-19/src/backend/jit/jit.c#L67-L75)).
3. Therefore, with the 19 default, no query is JIT-compiled, whatever its cost.

The 17 default of `on` had an effect only when the server was built with LLVM support and the provider library could be loaded. Without it, `provider_init()` finds no provider library, disables JIT for the session and returns false ([jit.c:86-99](../../../../raw/postgres-19/src/backend/jit/jit.c#L86-L99)). So on such a build the change makes no observable difference. The docs say "The default is off" ([config.sgml#guc-jit](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L6930-L6944)), and the release notes ask sites with many large analytical queries to enable JIT manually ([release-19.sgml:335-352](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L335-L352)).

### max_locks_per_transaction: 128 (PostgreSQL 19)

`max_locks_per_transaction` now defaults to 128 ([guc_parameters.dat#max_locks_per_transaction](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2022-L2029)). In 17.0 it defaulted to 64 (`REL_17_0:src/backend/utils/misc/guc_tables.c` lines 2718-2728). The commit is `79534f9065` ("Change default of max_locks_per_transactions to 128"). It is a `postmaster` parameter, so a change needs a restart.

This change is unusual because it compensates for a capacity loss. A raw comparison of 64 and 128 misleads.

| Value | Meaning | Source | Later use |
|---|---|---|---|
| `max_locks_per_xact` | The parameter's value | Boot value 128 or the configuration | Sizes the shared lock table and the fast-path arrays |
| `NLOCKENTS()` | Entries in the shared `LOCK` hash | `max_locks_per_xact × (MaxBackends + max_prepared_xacts)` ([lock.c:59-60](../../../../raw/postgres-19/src/backend/storage/lmgr/lock.c#L59-L60)) | `LOCK` hash size; the `PROCLOCK` hash gets twice as many ([lock.c#LockManagerShmemRequest](../../../../raw/postgres-19/src/backend/storage/lmgr/lock.c#L451-L485)) |
| `FastPathLockGroupsPerBackend` | Per-backend [fast-path lock](../../../glossary.md#fast-path-lock) groups of 16 slots | `max(min(nextpow2(max_locks_per_xact) / 16, 1024), 1)` ([postinit.c#InitializeFastPathLocks](../../../../raw/postgres-19/src/backend/utils/init/postinit.c#L590-L611), [proc.h:95-104](../../../../raw/postgres-19/src/include/storage/proc.h#L95-L104)) | How many weak relation locks a backend can take without the shared table |

The causal chain behind the change:

1. In 19, two commits made the shared lock table stricter. `3e854d2ff1` removed a 10% safety margin from the hash-table size estimates. `e1ad034809` made the `LOCK` and `PROCLOCK` tables fixed-size, so one table can no longer borrow space estimated for the other. Its message says that "in many cases you can acquire far fewer locks than before". Both first shipped in 19.0.
2. `79534f9065` doubles the default to compensate. Its message says that with 128 "there is a little more space" in both tables than the effective maximum before those commits.
3. A cluster that sets the parameter explicitly does not get that compensation. The commit message and the release notes both say so: "if you double max_locks_per_transactions, you should be able to get as many locks as before", and "settings must now be doubled to match their capacity in previous releases" ([release-19.sgml:299-316](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L299-L316)).

A second effect reaches fast-path locking. Since 18 (`c4d5cb71d2`, "Increase the number of fast-path lock slots"), the per-backend fast-path array is sized at startup from `max_locks_per_transaction`. Before that commit it was a fixed 16 slots, according to its message. Worked calculation with the formula above:

| Version and default | `nextpow2(value)` | ÷ 16 = groups | × 16 = slots per backend |
|---|---|---|---|
| 17.0 (fixed array, per `c4d5cb71d2`) | — | — | 16 |
| 18 code with the old default 64 | 64 | 4 | 64 |
| 19.0 default 128 | 128 | 8 | 128 |

The code comment states the 19 result directly: "The default max_locks_per_transaction = 128 means 8 groups by default" ([postinit.c:603](../../../../raw/postgres-19/src/backend/utils/init/postinit.c#L603)). `79534f9065` also changed `pg_resetwal`: when it has to guess control-file values, it now writes 128 ([pg_resetwal.c:731](../../../../raw/postgres-19/src/bin/pg_resetwal/pg_resetwal.c#L731), [pg_resetwal.c:940](../../../../raw/postgres-19/src/bin/pg_resetwal/pg_resetwal.c#L940)). The docs give "The default, 128" ([config.sgml#guc-max-locks-per-transaction](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L11855-L11865)).

### default_toast_compression: lz4 when built with LZ4 (PostgreSQL 19)

The boot value is now the macro `DEFAULT_TOAST_COMPRESSION` ([guc_parameters.dat#default_toast_compression](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L791-L796)). In 17.0 the boot value was the literal `TOAST_PGLZ_COMPRESSION` (`REL_17_0:src/backend/utils/misc/guc_tables.c` lines 4787-4796).

The 19 default depends on the build, so this is a conditional change:

| Part | What the source shows |
|---|---|
| Default | `pglz` on a build without LZ4: `DEFAULT_TOAST_COMPRESSION` is `TOAST_PGLZ_COMPRESSION` when `USE_LZ4` is undefined ([toast_compression.h:55-63](../../../../raw/postgres-19/src/include/access/toast_compression.h#L55-L63)) |
| Cause | A build with LZ4 support defines `USE_LZ4`. Meson's `lz4` option is `auto`, so it is defined whenever the library is found. `configure` defines it only with `--with-lz4`, which defaults to `no` ([meson_options.txt:124-125](../../../../raw/postgres-19/meson_options.txt#L124-L125), [meson.build:1177-1188](../../../../raw/postgres-19/meson.build#L1177-L1188), [configure.ac:1183-1186](../../../../raw/postgres-19/configure.ac#L1183-L1186)) |
| Mechanism | With `USE_LZ4` the macro is `TOAST_LZ4_COMPRESSION`, so the boot value is `lz4`. `initdb` also rewrites the sample's commented `#default_toast_compression = pglz` line to a commented `lz4`, so the file matches the boot value ([toast_compression.h:59-60](../../../../raw/postgres-19/src/include/access/toast_compression.h#L59-L60), [postgresql.conf.sample:805](../../../../raw/postgres-19/src/backend/utils/misc/postgresql.conf.sample#L805), [initdb.c:1422-1425](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1422-L1425)) |

The history has three commits, all first in 19.0:

1. `7c1849311e` made `lz4` the default and replaced `--with-lz4` with `--without-lz4`, which required LZ4 in every build.
2. `4f0b3afab4` reverted it the next day. According to its message, "more than 60% of the buildfarm members do not have lz4 installed".
3. `34dfca2934` ("..., take two") made `lz4` the default "only when --with-lz4 is defined", leaving the build option alone.

The parameter sets the method for newly compressed values only, and a column's `COMPRESSION` option overrides it ([config.sgml#guc-default-toast-compression](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L10506-L10519)). [TOAST](../../../glossary.md#toast) data already stored keeps the method it was compressed with; this page does not trace that path in detail.

### ssl_groups, formerly ssl_ecdh_curve: X25519:prime256v1 (PostgreSQL 18)

PostgreSQL 17.0 had `ssl_ecdh_curve`, with default `prime256v1` on SSL builds and `none` otherwise (`REL_17_0:src/backend/utils/misc/guc_tables.c` lines 4597-4610). Two commits changed it, both first in 18.0:

1. `3d1ef3a15c` ("Support configuring multiple ECDH curves") made the parameter accept a colon-separated list. It also renamed it `ssl_groups`, after the TLS "groups" extension.
2. `daa02c6bd9` ("Add X25519 to the default set of curves") added X25519 to the default. Its message says this avoids an extra round trip for the many clients that offer X25519 first.

In 19.0 the record's boot value is `DEFAULT_SSL_GROUPS`, which is `"X25519:prime256v1"` on SSL builds and `"none"` otherwise ([guc_parameters.dat#ssl_groups](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2809-L2815), [libpq.h:137-141](../../../../raw/postgres-19/src/include/libpq/libpq.h#L137-L141)). The OpenSSL code passes the string to `SSL_CTX_set1_groups_list()` ([be-secure-openssl.c:2178](../../../../raw/postgres-19/src/backend/libpq/be-secure-openssl.c#L2178)). The old name still works: `map_old_guc_names[]` maps `ssl_ecdh_curve` to `ssl_groups` ([guc.c#map_old_guc_names](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L192-L197)). The docs give "The default is X25519:prime256v1" ([config.sgml#guc-ssl-groups](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L1582-L1597)).

### Defaults that initdb changes in new clusters

These changes do not touch a boot value. They change what a cluster created by the new `initdb` starts with.

| Change | Default in 19 | Cause and mechanism | Commit |
|---|---|---|---|
| Data checksums on | `initdb`'s `data_checksums` flag starts `true`, and `--no-data-checksums` clears it ([initdb.c:167](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L167), [initdb.c:2544](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L2544)) | With the flag set, `initdb` passes `-k` to the bootstrap backend ([initdb.c:1612-1617](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1612-L1617)). At startup the server sets the `internal` parameter `data_checksums` from the control file ([xlog.c:4632](../../../../raw/postgres-19/src/backend/access/transam/xlog.c#L4632)). Its boot value is still `false` ([guc_parameters.dat#data_checksums](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L590-L595)), but a new cluster reports `on` | `04bec894a0` ("initdb: Change default to using data checksums."), after `983a588e0b` added `--no-data-checksums`; both 18 |
| No `effective_io_concurrency = 0` special case | Every build gets the boot value 16 | `2a5e709e72` changed `initdb.c` as part of enabling I/O concurrency on all systems. The current `setup_config()` writes no `effective_io_concurrency` line at all ([initdb.c:1291-1440](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1291-L1440)) | `2a5e709e72`, 18 |

[Data checksums](../../../glossary.md#data-checksums) matter beyond the setting's value. They make page verification active, and in 19 they cannot be turned on or off in a running cluster; see the glossary entry. An existing cluster keeps the checksum state it was created with, because the server reads that state from the control file at startup ([xlog.c:4632](../../../../raw/postgres-19/src/backend/access/transam/xlog.c#L4632)). The `initdb` TAP test checks both the new default and `--no-data-checksums` ([001_initdb.pl:72-76](../../../../raw/postgres-19/src/bin/initdb/t/001_initdb.pl#L72-L76), [001_initdb.pl:315-321](../../../../raw/postgres-19/src/bin/initdb/t/001_initdb.pl#L315-L321)).

A new parameter is also probed by `initdb`. `autovacuum_worker_slots` (new in 18, boot value 16) is written as `max_connections / 6` for the `max_connections` value that `initdb` selects. With the usual 100 connections that is 16 ([initdb.c:1122-1131](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1122-L1131), [initdb.c:1297-1299](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1297-L1299), [guc_parameters.dat#autovacuum_worker_slots](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L303-L309)). It is listed here because the parameter did not exist in 17. The probe comes from `6d01541960`, and `2b49492eda` stopped `initdb` from reporting the chosen value.

### Changes that look like default changes but are not

| Parameter | What changed | Why the default behavior is the same, or differs | Commit, release |
|---|---|---|---|
| `log_connections` | Boolean `false` in 17.0 (`REL_17_0` `guc_tables.c` lines 1199-1207) became a list string with boot value `''` ([guc_parameters.dat#log_connections](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1662-L1669)) | The empty string disables all connection logging, like `off` did ([backend_startup.c:1077-1079](../../../../raw/postgres-19/src/backend/tcop/backend_startup.c#L1077-L1079)). `on`, `true` and `yes` map to `LOG_CONNECTION_ON`, which is receipt, authentication and authorization; the commit keeps these values "for backwards compatibility" ([backend_startup.c:1064-1072](../../../../raw/postgres-19/src/backend/tcop/backend_startup.c#L1064-L1072), [backend_startup.h:74-89](../../../../raw/postgres-19/src/include/tcop/backend_startup.h#L74-L89)). Abbreviations such as `of` are no longer accepted, according to the commit | `9219093cab`, 18 |
| `log_min_messages` | Enum `WARNING` in 17.0 (`REL_17_0` `guc_tables.c` lines 4850-4859) became a list string with boot value `'warning'` ([guc_parameters.dat#log_min_messages](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1787-L1795)) | A bare level applies to every process type that the list does not name ([elog.c#check_log_min_messages](../../../../raw/postgres-19/src/backend/utils/error/elog.c#L2374-L2393)), so the default still logs `WARNING` and above everywhere | `38e0190ced`, 19 |
| `escape_string_warning` | Removed; it defaulted to `true` in 17.0 (`REL_17_0` `guc_tables.c` lines 1735-1743) | It warned only when `standard_conforming_strings` was off. That setting can no longer be turned off: its check hook rejects `false` ([variable.c#check_standard_conforming_strings](../../../../raw/postgres-19/src/backend/commands/variable.c#L1283-L1295), [guc_parameters.dat#standard_conforming_strings](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2894-L2900), [release-19.sgml:159-195](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L159-L195)) | `4576208454`, 19 |
| `wal_compression` | The meaning of `on` changed from `pglz` to the first available of `zstd`, `lz4` and `pglz` | The default is still off (`WAL_COMPRESSION_NONE`) ([guc_parameters.dat#wal_compression](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3465-L3470)). The commit says so: "The default value for wal_compression remains off" | `5838806ce6`, 19 |
| `max_files_per_process` | Still 1000 ([guc_parameters.dat#max_files_per_process](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1986-L1992)), but now counts only files a process opens beyond those it inherited from the postmaster | According to the commit, the limit used to include inherited files, so the same default now allows somewhat more open files per process | `adb5f85fa5`, 18 |
| `ssl_ciphers`, `ssl_library`, `debug_discard_caches` | The boot value text moved into macros (`DEFAULT_SSL_CIPHERS`, `SSL_LIBRARY`, `DEFAULT_DEBUG_DISCARD_CACHES`) | The macros expand to the same conditional values as 17.0's inline `#ifdef` branches (`REL_17_0` `guc_tables.c` lines 4582-4595, 4496-4509 and 3599-3620) ([libpq.h:125-135](../../../../raw/postgres-19/src/include/libpq/libpq.h#L125-L135), [inval.h:26-39](../../../../raw/postgres-19/src/include/utils/inval.h#L26-L39)) | refactors |
| `file_extend_method`, `output_plugin_libraries` | New relative to 17.0, but back-patched into 17.x | They first appear in 17.8 (`4dac22aa10`) and 17.11 (`01992176e0`). Those commits' messages give the same defaults as 19: `posix_fallocate` if available (the first available method), and `'pgoutput, test_decoding'` ([guc_parameters.dat#file_extend_method](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1101-L1106), [fd.h:58-67](../../../../raw/postgres-19/src/include/storage/fd.h#L58-L67), [guc_parameters.dat#output_plugin_libraries](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2320-L2328)) | back-patches |

### Parameters added since 17.0, with their defaults

A new parameter has no 17 default to change from. It does add default behavior, so the full list is given here for completeness. The boot values come from `guc_parameters.dat`, at the line range in each link. Units follow the record's `GUC_UNIT_*` flag.

| Parameter | 19.0 boot value | Context |
|---|---|---|
| [`autovacuum_analyze_score_weight`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L138-L144) | 1.0 | sighup |
| [`autovacuum_freeze_score_weight`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L164-L170) | 1.0 | sighup |
| [`autovacuum_max_parallel_workers`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L172-L178) | 0 | sighup |
| [`autovacuum_multixact_freeze_score_weight`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L197-L203) | 1.0 | sighup |
| [`autovacuum_vacuum_insert_score_weight`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L241-L247) | 1.0 | sighup |
| [`autovacuum_vacuum_max_threshold`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L258-L265) | 100000000 | sighup |
| [`autovacuum_vacuum_score_weight`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L275-L281) | 1.0 | sighup |
| [`autovacuum_worker_slots`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L303-L309) | 16 (`initdb` may write less) | postmaster |
| [`composite_type_mismatch`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L512-L519) | `error` ([guc_tables.c:308-311](../../../../raw/postgres-19/src/backend/utils/misc/guc_tables.c#L308-L311)) | superuser |
| [`debug_copy_parse_plan_trees`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L650-L656) | off unless built with `COPY_PARSE_PLAN_TREES` ([guc.h:263-266](../../../../raw/postgres-19/src/include/utils/guc.h#L263-L266)) | superuser |
| [`debug_exec_backend`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L676-L681) | on only in an `EXEC_BACKEND` build ([guc_tables.c:661-664](../../../../raw/postgres-19/src/backend/utils/misc/guc_tables.c#L661-L664)) | internal |
| [`debug_print_raw_parse`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L729-L733) | off | user |
| [`debug_raw_expression_coverage_test`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L741-L747) | off unless built with `RAW_EXPRESSION_COVERAGE_TEST` ([guc.h:275-278](../../../../raw/postgres-19/src/include/utils/guc.h#L275-L278)) | superuser |
| [`debug_write_read_parse_plan_trees`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L749-L755) | off unless built with `WRITE_READ_PARSE_PLAN_TREES` ([guc.h:269-272](../../../../raw/postgres-19/src/include/utils/guc.h#L269-L272)) | superuser |
| [`effective_wal_level`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L864-L871) | `replica` (reports the level in effect) | internal |
| [`enable_distinct_reordering`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L887-L892) | on | user |
| [`enable_eager_aggregate`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L894-L899) | on | user |
| [`enable_self_join_elimination`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1022-L1027) | on | user |
| [`extension_control_path`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1069-L1075) | `$system` | superuser |
| [`file_copy_method`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1094-L1099) | `copy` ([guc_tables.c:507-508](../../../../raw/postgres-19/src/backend/utils/misc/guc_tables.c#L507-L508)) | user |
| [`hosts_file`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1236-L1241) | unset (`NULL`) | postmaster |
| [`idle_replication_slot_timeout`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1305-L1313) | 0 s (disabled) | sighup |
| [`io_max_combine_limit`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1382-L1390) | `DEFAULT_IO_COMBINE_LIMIT`: 128 kB worth of blocks, capped at `PG_IOV_MAX` ([bufmgr.h:175-176](../../../../raw/postgres-19/src/include/storage/bufmgr.h#L175-L176)) | postmaster |
| [`io_max_concurrency`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1392-L1400) | -1 (automatic) | postmaster |
| [`io_max_workers`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1402-L1408) | 8 | sighup |
| [`io_method`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1410-L1416) | `worker` ([aio.h:42](../../../../raw/postgres-19/src/include/storage/aio.h#L42)) | postmaster |
| [`io_min_workers`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1418-L1424) | 2 | sighup |
| [`io_worker_idle_timeout`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1426-L1433) | 60000 ms | sighup |
| [`io_worker_launch_interval`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1435-L1442) | 100 ms | sighup |
| [`log_autoanalyze_min_duration`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1628-L1636) | 600000 ms | sighup |
| [`log_lock_failures`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1747-L1751) | off | superuser |
| [`max_active_replication_origins`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L1970-L1976) | 10 | postmaster |
| [`max_repack_replication_slots`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2117-L2123) | 5 | postmaster |
| [`md5_password_warnings`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2212-L2216) | on | user |
| [`min_eager_agg_group_size`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2227-L2234) | 8.0 | user |
| [`num_os_semaphores`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2295-L2302) | 0 (computed at startup) | internal |
| [`oauth_validator_libraries`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2304-L2309) | `''` | sighup |
| [`password_expiration_warning_threshold`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2363-L2371) | 604800 s (7 days) | sighup |
| [`ssl_sni`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2875-L2881) | off | sighup |
| [`ssl_tls13_ciphers`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L2883-L2889) | `''` | sighup |
| [`timing_clock_source`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3107-L3116) | `auto` ([guc_tables.c:386-387](../../../../raw/postgres-19/src/backend/utils/misc/guc_tables.c#L386-L387)) | superuser |
| [`track_cost_delay_timing`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3215-L3219) | off | superuser |
| [`vacuum_max_eager_freeze_failure_rate`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3406-L3413) | 0.03 | user |
| [`vacuum_truncate`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3439-L3443) | on | user |
| [`wal_sender_shutdown_timeout`](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L3578-L3586) | -1 | user |

That is 45 genuinely new parameters. With `ssl_groups` (a rename, covered above) and the two 17.x back-patches, it accounts for all 48 names present at `REL_19_0` and absent at `REL_17_0`. Three of the debug parameters existed in 17 only as compile-time macros. `a292c98d62` ("Convert node test compile-time settings into run-time parameters") turned them into parameters whose defaults follow the same macros, so a standard build keeps them off. Contrib modules added these parameters: `auto_explain.log_io` off and `auto_explain.log_extension_options` unset ([auto_explain.c:206-217](../../../../raw/postgres-19/contrib/auto_explain/auto_explain.c#L206-L217), [auto_explain.c:285-296](../../../../raw/postgres-19/contrib/auto_explain/auto_explain.c#L285-L296)); `isn.weak` off ([isn.c:921-932](../../../../raw/postgres-19/contrib/isn/isn.c#L921-L932)); `passwordcheck.min_password_length` 8 bytes ([passwordcheck.c:151-162](../../../../raw/postgres-19/contrib/passwordcheck/passwordcheck.c#L151-L162)); `pgcrypto.builtin_crypto_enabled` `on` ([pgcrypto.c:51-80](../../../../raw/postgres-19/contrib/pgcrypto/pgcrypto.c#L51-L80)); and the parameters of the new modules `pg_plan_advice` and `pg_stash_advice` ([pg_plan_advice.c:69-125](../../../../raw/postgres-19/contrib/pg_plan_advice/pg_plan_advice.c#L69-L125), [pg_stash_advice.c:97-135](../../../../raw/postgres-19/contrib/pg_stash_advice/pg_stash_advice.c#L97-L135)). `isn.weak` replaces a mode that 17 set through function calls (`4489044239`, "Make weak mode a GUC setting"). PostgreSQL 18's `io_workers` existed only between the two endpoints. `d1c01b79d4` replaced it with `io_min_workers` and `io_max_workers` in 19, and the release notes list its removal ([release-19.sgml:318-331](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L318-L331)).

### When a new default takes effect

| Event | State before | State after | Effect on the default in use |
|---|---|---|---|
| `initdb` with the 19 binaries | No cluster | `postgresql.conf` copied from the sample, with lines rewritten by `setup_config()` ([initdb.c:1291-1440](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1291-L1440)); checksums on unless `--no-data-checksums` | The new boot values apply because the changed parameters stay commented; checksums are fixed for the cluster's life |
| Server start | Variables hold their C initializers | Every parameter initialized from its boot value, then from the configuration files ([guc.c#InitializeOneGUCOption](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L1522-L1553)) | A parameter not set in the files gets the 19 boot value; this is the only point where a `postmaster` parameter such as `max_locks_per_transaction` changes |
| Configuration reload | Old file values in effect | A line removed from the file reverts to the boot value, except for `postmaster` parameters, which wait for a restart ([guc.c:448-498](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L448-L498)) | Deleting an explicit `jit = on` reverts to `off` on reload |
| `SET` / `RESET` in a session | Session value | `RESET` returns to `reset_val`, the file value or else the boot value ([system-views.sgml#view-pg-settings](../../../../raw/postgres-19/doc/src/sgml/system-views.sgml#L3835-L3852)) | Session-scoped only |

### Checking a running server, and restoring 17 behavior

This query lists the changed parameters with their boot value, current value and where the value came from. All columns exist in the 19 `pg_settings` view, which is `pg_show_all_settings()` ([system_views.sql:646-647](../../../../raw/postgres-19/src/backend/catalog/system_views.sql#L646-L647), [pg_proc.dat#pg_show_all_settings](../../../../raw/postgres-19/src/include/catalog/pg_proc.dat#L6579-L6585)). Set a short timeout first, as for any production query.

```sql
SET statement_timeout = '5s';
SET lock_timeout = '1s';
SELECT /* wiki_guc_default_changes_17_to_19 */
       name, setting, boot_val, reset_val, source, context
FROM pg_settings
WHERE name IN ('effective_io_concurrency', 'maintenance_io_concurrency',
               'ssl_groups', 'log_lock_waits', 'jit',
               'max_locks_per_transaction', 'default_toast_compression',
               'data_checksums', 'log_connections', 'log_min_messages')
ORDER BY name;
```

To keep a 17 default on 19, set it explicitly in `postgresql.conf` or with `ALTER SYSTEM`. The apply scope follows each parameter's context ([guc.c#set_config_with_handle](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L3435-L3520)):

| Parameter | 17 value | Context | Needs |
|---|---|---|---|
| `effective_io_concurrency` | 1 (0 on builds without prefetch support) | `user` | session `SET`, or a reload for the server-wide value |
| `maintenance_io_concurrency` | 10 (0 on builds without prefetch support) | `user` | session `SET`, or a reload |
| `ssl_groups` | `prime256v1` | `sighup` | reload |
| `log_lock_waits` | `off` | `superuser` | session `SET` by a superuser or a role granted `SET` on it, or a reload |
| `jit` | `on` | `user` | session `SET`, or a reload |
| `max_locks_per_transaction` | 64, but 64 gives less lock capacity in 19 than in 17, so to keep 17's capacity, double the old value | `postmaster` | restart |
| `default_toast_compression` | `pglz` | `user` | session `SET`, or a reload; affects only values compressed afterwards |

Data checksums cannot be changed by a setting. A new cluster gets the 17 behavior only from `initdb --no-data-checksums` ([initdb.c:2544](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L2544)).

### Final causal summary

The 19 binaries carry seven new boot values compared with 17.0: from 18, `effective_io_concurrency` and `maintenance_io_concurrency` 16 and `ssl_groups` (renamed from `ssl_ecdh_curve`) `X25519:prime256v1`; from 19, `log_lock_waits` on, `jit` off, `max_locks_per_transaction` 128 and, on LZ4 builds only, `default_toast_compression` `lz4`. At server start each parameter takes its boot value unless a configuration line sets it. So any cluster that leaves these parameters unset runs with the new defaults after the upgrade. `max_locks_per_transaction` is the exception to the simple picture. The 19 lock table is fixed-size and has lost its safety margin, so the new 128 gives a little more room than 17's effective maximum, while an explicit old value must be doubled. Separately, `initdb` from 18 on creates clusters with data checksums on, which makes `data_checksums` report `on`. No commit changes an existing contrib default. `log_connections` and `log_min_messages` changed type but kept their default behavior.

## Context Reviewed

- Target and baseline: PostgreSQL 19 at `5c839a2a08b9b87a349be97371fac6c5a2873b10` (`REL_19_0`), and the `REL_17_0` tag (`d7ec59a63d`) in the same checkout's history. The question names no version for the page; "In PostgreSQL 19" sets it.
- Evidence access: `raw/postgres-19` is a blobless partial clone (`blob:none`), so reading historical file contents can download blobs from the upstream remote. Two such downloads happened before the user had approved any: `REL_17_0:src/backend/utils/misc/guc_tables.c` and, through one `git log -S` search, versions of `src/backend/utils/init/postinit.c`. After the user approved fetching on 2026-12-15, these were downloaded: `REL_17_0:src/include/storage/bufmgr.h` and `REL_17_0:src/bin/initdb/initdb.c`; the diffs of `ff79b5b2ab`, `cc6be07ebd`, `2a5e709e72`, `2aac62be8c`, `7f8c88c2b8`, `79534f9065`, `34dfca2934`, `daa02c6bd9`, `3d1ef3a15c` and `04bec894a0` on the GUC, header and `initdb` files; and 70 distinct `REL_17_0` contrib and PL `.c` files. Of the 176 contrib and PL `.c` files at `REL_17_0`, 114 have the same blob hash as the local v17 working-tree file, so they were read locally with the content proven identical by hash. The other 62 were downloaded, together with the 15 files used for the value comparison; 7 files were in both groups. The `raw/postgres-17` working tree is not cited.
- GUC tables: all 393 `REL_17_0` entries and all 439 `REL_19_0` records were parsed by a one-off helper and compared by name, boot value, type and unit flags. Every macro boot value was resolved at both ends.
- Commits: every commit touching `guc_tables.c` or `guc_parameters.dat` from the 17 branch point `7dcc6f8e6d` to `REL_19_0` (105), every `initdb.c` commit in the range, the commits on `bufmgr.h` and `toast_compression.h`, the `REL_17_0..REL_17_11` commits on GUC and `initdb` files, and a keyword search of all commit subjects in the range.
- Code: `guc.c` (initialization, reload, old-name map, context switch), `guc_tables.h`, `initdb.c` (`setup_config()`, `replace_guc_value()`, `test_config_settings()`, the bootstrap command), `bufmgr.h`/`bufmgr.c`, `jit.c`, `planner.c`, `proc.c`, `lock.c`, `postinit.c`, `proc.h`, `pg_resetwal.c`, `toast_compression.h`, `libpq.h`, `be-secure-openssl.c`, `backend_startup.c`/`.h`, `elog.c`, `variable.c`, `xlog.c`, `fd.h`, `inval.h`, `guc.h`, `aio.h`, `system_views.sql`, `pg_proc.dat`.
- Contrib and modules: every `DefineCustom*Variable()` call in the contrib and PL `.c` files at `REL_17_0` (12 defining files, 41 parameters) and at `REL_19_0` (17 defining files, 54 parameters), compared by name and boot value. Outside `src/pl/`, `src/test/` and the `DefineCustom*Variable()` definitions in `guc.c`, no 19 source file under `src/` defines a custom parameter.
- Docs: `config.sgml` entries for each changed parameter, `system-views.sgml` (`pg_settings`), `release-19.sgml`, and `postgresql.conf.sample`.
- Build: `meson_options.txt`, `meson.build` and `configure.ac` for LZ4.
- Tests: no SQL regression file under `src/test/regress/sql` selects `boot_val`, and no SQL test under `src/test` or `contrib` runs `SHOW` on a changed parameter. Of the change commits, only two touched tests: `04bec894a0` updated the `initdb` TAP test for the checksum default ([001_initdb.pl:72-76](../../../../raw/postgres-19/src/bin/initdb/t/001_initdb.pl#L72-L76)), and `daa02c6bd9` touched `src/test/ssl/t/SSL/Server.pm`. `7c1849311e` and `4f0b3afab4` also changed CI configuration.
- Glossary: reviewed [GUC](../../../glossary.md#guc), [GUC context](../../../glossary.md#guc-context), [JIT compilation](../../../glossary.md#jit-compilation), [Data checksums](../../../glossary.md#data-checksums), [TOAST](../../../glossary.md#toast), [Heavyweight lock](../../../glossary.md#heavyweight-lock), [Prefetch](../../../glossary.md#prefetch), [Read stream](../../../glossary.md#read-stream), [Asynchronous I/O](../../../glossary.md#asynchronous-io) and [Deadlock](../../../glossary.md#deadlock); added [Boot value](../../../glossary.md#boot-value) and [Fast-path lock](../../../glossary.md#fast-path-lock).
- Common concepts: PostgreSQL 19 has no common concept pages. A `guc` concept page would serve this page's "Where a default comes from" section.

## Evidence Map

| Claim | Evidence |
|---|---|
| 19 boot values of the changed parameters | `guc_parameters.dat` records cited in each section |
| 17.0 boot values | `REL_17_0:src/backend/utils/misc/guc_tables.c` lines cited per parameter; `REL_17_0:src/include/storage/bufmgr.h` lines 157-164; `REL_17_0:src/bin/initdb/initdb.c` lines 1319-1322; the diffs of every change commit in the short-answer tables |
| Contrib and PL defaults unchanged | 41 `REL_17_0` parameters in 12 files compared by name and boot value with the 19 tree |
| I/O concurrency macros are 16 | [bufmgr.h:170-171](../../../../raw/postgres-19/src/include/storage/bufmgr.h#L170-L171) |
| `log_lock_waits` reports after the deadlock check | [proc.c:1594-1620](../../../../raw/postgres-19/src/backend/storage/lmgr/proc.c#L1594-L1620) |
| `jit` off stops JIT planning and provider loading | [planner.c:710-712](../../../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L710-L712), [jit.c#provider_init](../../../../raw/postgres-19/src/backend/jit/jit.c#L67-L75) |
| Lock table and fast-path sizing | [lock.c:59-60](../../../../raw/postgres-19/src/backend/storage/lmgr/lock.c#L59-L60), [lock.c#LockManagerShmemRequest](../../../../raw/postgres-19/src/backend/storage/lmgr/lock.c#L451-L485), [postinit.c#InitializeFastPathLocks](../../../../raw/postgres-19/src/backend/utils/init/postinit.c#L590-L611); commits `3e854d2ff1`, `e1ad034809`, `79534f9065`, `c4d5cb71d2` |
| TOAST default depends on `USE_LZ4` | [toast_compression.h:55-63](../../../../raw/postgres-19/src/include/access/toast_compression.h#L55-L63), [initdb.c:1422-1425](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1422-L1425) |
| `ssl_groups` default and old name | [libpq.h:137-141](../../../../raw/postgres-19/src/include/libpq/libpq.h#L137-L141), [guc.c#map_old_guc_names](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L192-L197) |
| `initdb` turns checksums on | [initdb.c:167](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L167), [initdb.c:1612-1617](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L1612-L1617), [xlog.c:4632](../../../../raw/postgres-19/src/backend/access/transam/xlog.c#L4632) |
| Boot value applies at startup, and on reload after removal | [guc.c#InitializeOneGUCOption](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L1522-L1553), [guc.c:448-498](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L448-L498) |
| Release of each commit | `git tag --contains <commit>` in the v19 checkout: the first of `REL_18_0` or `REL_19_0` |

## Open Questions

- **Release note drops the build condition.** `release-19.sgml` says the default TOAST method changed "from pglz to the more efficient lz4" ([release-19.sgml:1045-1062](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L1045-L1062)). The source makes `lz4` the default only when `USE_LZ4` is defined ([toast_compression.h:55-63](../../../../raw/postgres-19/src/include/access/toast_compression.h#L55-L63)). `config.sgml` keeps the condition ("if available"). Source wins, and the release note claims more than the source supports.
- **Resolved on 2026-12-15 by fetching history:** the 17.0 `maintenance_io_concurrency` value, the 17 `initdb` line for builds without prefetch support, the per-value contrib comparison, and the change-commit diffs. All are now stated above with their `REL_17_0` or commit evidence. The diffs confirm every boot-value change in the short-answer table.
- **Effect on existing TOAST data.** The page says that stored values keep their compression method. It does not trace the decompression path in the 19 source.

## Source References

- [guc_parameters.dat:15-34](../../../../raw/postgres-19/src/backend/utils/misc/guc_parameters.dat#L15-L34)
- [guc.c#InitializeOneGUCOption](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L1522-L1553)
- [guc.c:448-498](../../../../raw/postgres-19/src/backend/utils/misc/guc.c#L448-L498)
- [guc_tables.c:308-311](../../../../raw/postgres-19/src/backend/utils/misc/guc_tables.c#L308-L311)
- [postgresql.conf.sample:13-15](../../../../raw/postgres-19/src/backend/utils/misc/postgresql.conf.sample#L13-L15)
- [initdb.c#replace_guc_value](../../../../raw/postgres-19/src/bin/initdb/initdb.c#L526-L556)
- [bufmgr.h:170-171](../../../../raw/postgres-19/src/include/storage/bufmgr.h#L170-L171)
- [bufmgr.c:200](../../../../raw/postgres-19/src/backend/storage/buffer/bufmgr.c#L200)
- [proc.c:1594-1620](../../../../raw/postgres-19/src/backend/storage/lmgr/proc.c#L1594-L1620)
- [jit.c#provider_init](../../../../raw/postgres-19/src/backend/jit/jit.c#L67-L75)
- [planner.c:710-712](../../../../raw/postgres-19/src/backend/optimizer/plan/planner.c#L710-L712)
- [lock.c#LockManagerShmemRequest](../../../../raw/postgres-19/src/backend/storage/lmgr/lock.c#L451-L485)
- [postinit.c#InitializeFastPathLocks](../../../../raw/postgres-19/src/backend/utils/init/postinit.c#L590-L611)
- [proc.h:95-104](../../../../raw/postgres-19/src/include/storage/proc.h#L95-L104)
- [pg_resetwal.c:731](../../../../raw/postgres-19/src/bin/pg_resetwal/pg_resetwal.c#L731)
- [toast_compression.h:55-63](../../../../raw/postgres-19/src/include/access/toast_compression.h#L55-L63)
- [meson_options.txt:124-125](../../../../raw/postgres-19/meson_options.txt#L124-L125)
- [meson.build:1177-1188](../../../../raw/postgres-19/meson.build#L1177-L1188)
- [configure.ac:1183-1186](../../../../raw/postgres-19/configure.ac#L1183-L1186)
- [libpq.h:125-141](../../../../raw/postgres-19/src/include/libpq/libpq.h#L125-L141)
- [be-secure-openssl.c:2178](../../../../raw/postgres-19/src/backend/libpq/be-secure-openssl.c#L2178)
- [backend_startup.c:1064-1079](../../../../raw/postgres-19/src/backend/tcop/backend_startup.c#L1064-L1079)
- [backend_startup.h:74-89](../../../../raw/postgres-19/src/include/tcop/backend_startup.h#L74-L89)
- [elog.c#check_log_min_messages](../../../../raw/postgres-19/src/backend/utils/error/elog.c#L2374-L2393)
- [variable.c#check_standard_conforming_strings](../../../../raw/postgres-19/src/backend/commands/variable.c#L1283-L1295)
- [xlog.c:4632](../../../../raw/postgres-19/src/backend/access/transam/xlog.c#L4632)
- [fd.h:58-67](../../../../raw/postgres-19/src/include/storage/fd.h#L58-L67)
- [inval.h:26-39](../../../../raw/postgres-19/src/include/utils/inval.h#L26-L39)
- [guc.h:263-278](../../../../raw/postgres-19/src/include/utils/guc.h#L263-L278)
- [aio.h:42](../../../../raw/postgres-19/src/include/storage/aio.h#L42)
- [system_views.sql:646-647](../../../../raw/postgres-19/src/backend/catalog/system_views.sql#L646-L647)
- [pg_proc.dat#pg_show_all_settings](../../../../raw/postgres-19/src/include/catalog/pg_proc.dat#L6579-L6585)
- [system-views.sgml#view-pg-settings](../../../../raw/postgres-19/doc/src/sgml/system-views.sgml#L3835-L3852)
- [config.sgml#guc-max-locks-per-transaction](../../../../raw/postgres-19/doc/src/sgml/config.sgml#L11855-L11865)
- [release-19.sgml:299-316](../../../../raw/postgres-19/doc/src/sgml/release-19.sgml#L299-L316)

## Navigation

- [v19/index](../../index.md) — PostgreSQL 19 version landing page.
- [versions](../../../versions.md) — version index and source pin manifest.
- [wiki index](../../../index.md) — global catalog.
- [Wiki Glossary (unverified)](../../../glossary.md) — shared vocabulary for every version.
