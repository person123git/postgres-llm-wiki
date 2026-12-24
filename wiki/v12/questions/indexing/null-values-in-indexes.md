---
type: question
version: 12
pinned_commit: 45b88269a353ad93744772791feb6d01bc7e1e42
verified: false
verified_by_agent: not yet
---

# How NULL Values Are Handled in PostgreSQL 12 Indexes (unverified)

## Contents

- [Question](#question)
- [Answer](#answer)
  - [Short Answer](#short-answer)
  - [Shared Index API](#shared-index-api)
  - [B-tree](#b-tree)
  - [Hash](#hash)
  - [GiST](#gist)
  - [SP-GiST](#sp-gist)
  - [GIN](#gin)
  - [BRIN](#brin)
  - [Contrib Bloom](#contrib-bloom)
  - [Practical Summary](#practical-summary)
  - [Test Coverage](#test-coverage)
- [Context Reviewed](#context-reviewed)
- [Evidence Map](#evidence-map)
- [Open Questions](#open-questions)
- [Source References](#source-references)
- [Navigation](#navigation)

## Question

How are NULL values handled in indexes? Create a section by type of index.

Prompt note: the original request had typos. The user approved correcting the prompt before filing this page.

## Answer

In the pinned PostgreSQL 12.2 checkout, B-tree, GiST, SP-GiST, and BRIN can use `IS NULL` and `IS NOT NULL` as index conditions on a matching key. BRIN uses a [bitmap scan](../../../glossary.md#bitmap-scan) over heap page ranges, and two summary-update paths at this pin can cause `IS NULL` to miss rows. Hash, GIN, and contrib Bloom do not accept the generic NULL test as an index condition. The [access method](../../../glossary.md#access-method) determines both how it represents NULL and which scan operations the planner may use. [indxpath.c#NULL-test-matching](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L2429-L2444) [brin.c#brinhandler](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L88-L120) [BRIN range updates](#brin-range-updates-that-can-miss-nulls) [Access method comparison](#short-answer)

PostgreSQL 12 ships [B-tree](../../../glossary.md#b-tree), [hash](../../../glossary.md#hash-index), [GiST](../../../glossary.md#gist), [SP-GiST](../../../glossary.md#sp-gist), [GIN](../../../glossary.md#gin), and [BRIN](../../../glossary.md#brin) as built-in index access methods. When `CREATE INDEX` omits `USING`, the grammar selects B-tree. [pg_am.dat#built-in-index-methods](../../../../raw/postgres-12/src/include/catalog/pg_am.dat#L18-L35) [gram.y#access-method](../../../../raw/postgres-12/src/backend/parser/gram.y#L7413-L7417) [index.h:21](../../../../raw/postgres-12/src/include/catalog/index.h#L21)

### Short Answer

| Index type | NULL storage or summary | Generic `IS NULL` / `IS NOT NULL` index condition | Important consequence |
| --- | --- | --- | --- |
| B-tree | Stores NULLs in index tuples, with NULL ordering controlled by scan/index options. [nbtutils.c#_bt_mkscankey](../../../../raw/postgres-12/src/backend/access/nbtree/nbtutils.c#L95-L154) [nbtsearch.c#_bt_compare](../../../../raw/postgres-12/src/backend/access/nbtree/nbtsearch.c#L545-L625) | Yes, because `amsearchnulls = true`. [nbtree.c#bthandler](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L102-L130) | Unique B-tree indexes allow multiple rows where any indexed key column is NULL. [nbtinsert.c#_bt_doinsert](../../../../raw/postgres-12/src/backend/access/nbtree/nbtinsert.c#L90-L116) |
| Hash | Does not insert NULL values. [hashutil.c#_hash_convert_tuple](../../../../raw/postgres-12/src/backend/access/hash/hashutil.c#L312-L343) | No, because `amsearchnulls = false`. [hash.c#hashhandler](../../../../raw/postgres-12/src/backend/access/hash/hash.c#L54-L83) | A NULL equality search key is treated as unable to match. [hashsearch.c#_hash_first](../../../../raw/postgres-12/src/backend/access/hash/hashsearch.c#L325-L330) |
| GiST | Stores NULL markers in index tuples and avoids opclass compression for NULL key attributes. [gistutil.c#gistFormTuple](../../../../raw/postgres-12/src/backend/access/gist/gistutil.c#L576-L624) | Yes, because `amsearchnulls = true`. [gist.c#gisthandler](../../../../raw/postgres-12/src/backend/access/gist/gist.c#L55-L82) | Internal GiST decisions treat `IS NULL` conservatively on non-leaf pages because a child union can hide NULL entries. [gistget.c#gistindex_keytest](../../../../raw/postgres-12/src/backend/access/gist/gistget.c#L173-L191) |
| SP-GiST | Stores NULL entries in a separate NULL tree rooted at block 2. [spgist_private.h#SPGIST_NULL_BLKNO](../../../../raw/postgres-12/src/include/access/spgist_private.h#L24-L62) [spgdoinsert.c#spgdoinsert](../../../../raw/postgres-12/src/backend/access/spgist/spgdoinsert.c#L1963-L2058) | Yes, because `amsearchnulls = true`. [spgutils.c#spghandler](../../../../raw/postgres-12/src/backend/access/spgist/spgutils.c#L36-L62) | SP-GiST core handles NULLs before opclass methods see the value. [spgist.sgml#null-values](../../../../raw/postgres-12/doc/src/sgml/spgist.sgml#L272-L280) |
| GIN | Stores special categories for NULL items, NULL keys, and empty items. The empty-query marker belongs to scan state. [ginblock.h#GinNullCategory](../../../../raw/postgres-12/src/include/access/ginblock.h#L199-L216) [ginutil.c#ginExtractEntries](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L484-L600) | No generic column NULL-test condition, because `amsearchnulls = false`. [ginutil.c#ginhandler](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L33-L58) | GIN handles NULL elements through key extraction and operator class query semantics. [ginscan.c#ginNewScanKey](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L296-L365) |
| BRIN | Stores per-range `hasnulls` and `allnulls` flags. [brin_tuple.c#tuple-layout](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L15-L24) [brin_tuple.h#BrinValues](../../../../raw/postgres-12/src/include/access/brin_tuple.h#L23-L45) | Yes, because `amsearchnulls = true`. [brin.c#brinhandler](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L81-L107) | Returns a lossy page bitmap for heap recheck. At this pin, some summary updates can drop ranges with NULL rows. [BRIN range updates](#brin-range-updates-that-can-miss-nulls) [brin.sgml#intro](../../../../raw/postgres-12/doc/src/sgml/brin.sgml#L14-L40) |
| Contrib Bloom | Skips NULL columns when building the Bloom signature. [blutils.c#BloomFormTuple](../../../../raw/postgres-12/contrib/bloom/blutils.c#L286-L305) | No, because `amsearchnulls = false`. [blutils.c#blhandler](../../../../raw/postgres-12/contrib/bloom/blutils.c#L101-L122) | The Bloom documentation explicitly says Bloom does not support searching NULL values. [bloom.sgml#limitations](../../../../raw/postgres-12/doc/src/sgml/bloom.sgml#L228-L259) |

### Shared Index API

An index entry and an index condition carry NULL information at different stages.

1. **Build or insert.** `FormIndexDatum()` fills parallel `values[]` and `isnull[]` arrays for the index attributes. It reads a column from the row or evaluates an [index expression](../../../glossary.md#expression-index). On insertion, `ExecInsertIndexTuples()` passes both arrays to `index_insert()`, which dispatches to the access method's `aminsert` callback. Index builds also pass the arrays to the access method's build callback. [index.c#FormIndexDatum](../../../../raw/postgres-12/src/backend/catalog/index.c#L2598-L2648) [execIndexing.c#ExecInsertIndexTuples](../../../../raw/postgres-12/src/backend/executor/execIndexing.c#L314-L400) [indexam.c#index_insert](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L165-L189) [heapam_handler.c#build-callback](../../../../raw/postgres-12/src/backend/access/heap/heapam_handler.c#L1617-L1667)
2. **Store.** An access method that uses the common index [tuple](../../../glossary.md#tuple) format can pass those flags to `index_form_tuple()`. A NULL attribute sets `INDEX_NULL_MASK` and gets a bit in the NULL bitmap. `index_getattr()` reads that bitmap when extracting the attribute. [indextuple.c#index_form_tuple](../../../../raw/postgres-12/src/backend/access/common/indextuple.c#L112-L188) [itup.h#index_getattr](../../../../raw/postgres-12/src/include/access/itup.h#L100-L127)
3. **Match the query.** The planner accepts a generic `NullTest` as an index condition if the handler advertises `amsearchnulls`, the tested operand matches the index key, and `argisrow` is false. A row-wise test also inspects a composite value's fields, so the scalar index test would not implement it. [indxpath.c#match_clause_to_indexcol](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L2429-L2444) [parse_expr.c#row-type-test](../../../../raw/postgres-12/src/backend/parser/parse_expr.c#L318-L331) [execExprInterp.c#ExecEvalRowNullInt](../../../../raw/postgres-12/src/backend/executor/execExprInterp.c#L2460-L2533)
4. **Choose a path and scan.** An ordinary [Index Scan](../../../glossary.md#index-scan) requires `amgettuple`. A bitmap path requires `amgetbitmap`. When the plan includes a NULL index condition, the executor creates a scan key with `SK_ISNULL` plus `SK_SEARCHNULL` or `SK_SEARCHNOTNULL`. If an ordinary comparison against a NULL argument reaches scan-key setup, its scan key has `SK_ISNULL` without either search flag. [indxpath.c#get_index_paths](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L785-L800) [nodeIndexscan.c#ExecIndexBuildScanKeys](../../../../raw/postgres-12/src/backend/executor/nodeIndexscan.c#L1573-L1610) [nodeIndexscan.c#comparison-constant](../../../../raw/postgres-12/src/backend/executor/nodeIndexscan.c#L1251-L1262) [skey.h#ScanKey-flags](../../../../raw/postgres-12/src/include/access/skey.h#L115-L122)

A [partial index](../../../glossary.md#partial-index) can qualify for a scan through its predicate. For example, a GIN index over shipment tags with a predicate on a missing delivery timestamp can provide a keyless bitmap path when the query implies that predicate. GIN's `amoptionalkey` permits this path, and `amsearchnulls` still governs which tests can become scan keys. [ginutil.c#ginhandler](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L40-L56) [indxpath.c#first-key-requirement](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L964-L974) [indxpath.c#path-creation](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L1030-L1047)

To execute that path, GIN creates a `GIN_SEARCH_MODE_EVERYTHING` scan key. Fresh indexes use format version 2. If a scan opens a legacy format-0 index, GIN raises an error because the index can lack NULL and placeholder entries needed for a full scan. [ginscan.c#keyless-scan-and-format-check](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L376-L405) [ginutil.c#metapage-version](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L368-L375) [ginblock.h:102](../../../../raw/postgres-12/src/include/access/ginblock.h#L102)

### B-tree

B-tree indexes store NULLs as index tuple attributes. `_bt_mkscankey` reads each key attribute with `index_getattr`; if the attribute is NULL, it marks the scan key with `SK_ISNULL` and records that the insertion key has a NULL component. [nbtutils.c#_bt_mkscankey](../../../../raw/postgres-12/src/backend/access/nbtree/nbtutils.c#L95-L154)

For a B-tree NULL test, scan-key setup assigns equality strategy to `IS NULL`. It assigns `IS NOT NULL` the boundary before NULL for `NULLS LAST` or after NULL for `NULLS FIRST`. An ordinary comparison with a NULL argument takes the unsatisfiable branch. [nbtree.c#bthandler](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L102-L130) [nbtutils.c#NULL-scan-strategy](../../../../raw/postgres-12/src/backend/access/nbtree/nbtutils.c#L1216-L1255)

B-tree puts NULL keys in a defined position in the index order. Its comparator treats two NULL keys as equal for ordering and uses `SK_BT_NULLS_FIRST` for a comparison between a NULL and a non-NULL key. With no options, an ascending index puts NULLs last, and scanning it backward reverses both the direction and the NULL placement. `DESC` defaults to NULLs first. An explicit `NULLS FIRST` or `NULLS LAST` overrides the default when `ComputeIndexAttrs()` sets the per-key flags. [nbtsearch.c#_bt_compare](../../../../raw/postgres-12/src/backend/access/nbtree/nbtsearch.c#L545-L625) [indexcmds.c#key-sort-options](../../../../raw/postgres-12/src/backend/commands/indexcmds.c#L1802-L1825) [indices.sgml#indexes-ordering](../../../../raw/postgres-12/doc/src/sgml/indices.sgml#L505-L529)

During insertion into a unique B-tree, `btinsert()` forms the tuple and calls `_bt_doinsert()`. If a key attribute is NULL, `_bt_doinsert()` bypasses duplicate checking. `_bt_mkscankey()` uses only key attributes for that decision, so a NULL in an `INCLUDE` column has no effect on uniqueness. During a unique index build, the sort comparator reports a duplicate only when all keys compare equal and no key is NULL. [nbtree.c#btinsert](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L193-L212) [nbtutils.c#_bt_mkscankey](../../../../raw/postgres-12/src/backend/access/nbtree/nbtutils.c#L95-L154) [nbtinsert.c#_bt_doinsert](../../../../raw/postgres-12/src/backend/access/nbtree/nbtinsert.c#L79-L115) [tuplesort.c#comparetup_index_btree](../../../../raw/postgres-12/src/backend/utils/sort/tuplesort.c#L3996-L4044)

### Hash

Hash indexes do not store NULL index entries. `hashinsert` converts the table value to the stored hash key by calling `_hash_convert_tuple`; that helper returns `false` for a NULL input, and `hashinsert` returns without inserting an index tuple. [hash.c#hashinsert](../../../../raw/postgres-12/src/backend/access/hash/hash.c#L239-L269) [hashutil.c#_hash_convert_tuple](../../../../raw/postgres-12/src/backend/access/hash/hashutil.c#L312-L343)

Hash indexes do not support generic `IS NULL` or `IS NOT NULL` index conditions because the handler sets `amsearchnulls = false`. When an equality scan argument is NULL, hash scan startup returns no match. [hash.c#hashhandler](../../../../raw/postgres-12/src/backend/access/hash/hash.c#L54-L83) [hashsearch.c#_hash_first](../../../../raw/postgres-12/src/backend/access/hash/hashsearch.c#L325-L330)

### GiST

GiST stores NULL key attributes as NULL attributes in the index tuple. `gistFormTuple` puts a zero datum placeholder in the compressed-attribute array for NULL key values and does not call the [operator class](../../../glossary.md#operator-class) compression function for that key; the original `isnull[]` value is then passed to `index_form_tuple`. [gist.c#gistinsert](../../../../raw/postgres-12/src/backend/access/gist/gist.c#L146-L183) [gistutil.c#gistFormTuple](../../../../raw/postgres-12/src/backend/access/gist/gistutil.c#L576-L624)

GiST supports indexed `IS NULL` and `IS NOT NULL` searches because its handler sets `amsearchnulls = true`. During scan setup, a normal operator qual with a NULL comparison constant is treated as impossible unless the key is explicitly `SK_SEARCHNULL` or `SK_SEARCHNOTNULL`. [gist.c#gisthandler](../../../../raw/postgres-12/src/backend/access/gist/gist.c#L55-L82) [gistscan.c#gistrescan](../../../../raw/postgres-12/src/backend/access/gist/gistscan.c#L242-L272)

GiST checks the stored NULL state directly on leaf pages. An internal downlink can have a non-NULL union even when its subtree includes NULL values, so `IS NULL` cannot prune on the downlink's NULL state. For `IS NOT NULL`, a NULL downlink proves that all its children are NULL and GiST can prune the subtree. [gistget.c#gistindex_keytest](../../../../raw/postgres-12/src/backend/access/gist/gistget.c#L167-L196) [gistutil.c#gistMakeUnionItVec](../../../../raw/postgres-12/src/backend/access/gist/gistutil.c#L151-L210)

### SP-GiST

SP-GiST stores NULL entries separately from non-NULL entries. Its private header defines `SPGIST_ROOT_BLKNO` as the normal root and `SPGIST_NULL_BLKNO` as the NULL root, and the page flag `SPGIST_NULLS` marks pages that store NULL entries. [spgist_private.h#SPGIST-layout](../../../../raw/postgres-12/src/include/access/spgist_private.h#L24-L62)

`spgbuild()` creates both the normal root page and the NULL root page. The NULL root page is initialized as a leaf page with the `SPGIST_NULLS` flag. [spginsert.c#spgbuild](../../../../raw/postgres-12/src/backend/access/spgist/spginsert.c#L75-L106)

Insertion chooses the NULL root when the indexed value is NULL and the normal root when it is not. The core insertion path skips opclass choose/compress work for NULLs, verifies that each page matches the expected NULL-vs-non-NULL kind, and forms the leaf tuple with the stored NULL flag. [spginsert.c#spginsert](../../../../raw/postgres-12/src/backend/access/spgist/spginsert.c#L207-L232) [spgdoinsert.c#spgdoinsert-null-opclass-boundary](../../../../raw/postgres-12/src/backend/access/spgist/spgdoinsert.c#L1890-L1925) [spgdoinsert.c#spgdoinsert-null-root](../../../../raw/postgres-12/src/backend/access/spgist/spgdoinsert.c#L1963-L2058) [spgdoinsert.c#choose](../../../../raw/postgres-12/src/backend/access/spgist/spgdoinsert.c#L2120-L2155)

SP-GiST supports indexed `IS NULL` and `IS NOT NULL` searches because its handler sets `amsearchnulls = true`. Scan preprocessing separates `SK_SEARCHNULL` and `SK_SEARCHNOTNULL` from regular operator keys, marks ordinary NULL operator arguments as impossible, and chooses whether to search the NULL tree, the non-NULL tree, or both. [spgutils.c#spghandler](../../../../raw/postgres-12/src/backend/access/spgist/spgutils.c#L36-L62) [spgscan.c#spgPrepareScanKeys](../../../../raw/postgres-12/src/backend/access/spgist/spgscan.c#L192-L297) [spgscan.c#resetSpGistScanOpaque](../../../../raw/postgres-12/src/backend/access/spgist/spgscan.c#L145-L168) [spgscan.c#spgAddStartItem](../../../../raw/postgres-12/src/backend/access/spgist/spgscan.c#L121-L133)

SP-GiST opclasses do not handle SQL NULL values directly. The SGML documentation states that SP-GiST core stores NULL entries, hides NULL values from opclass methods, and assumes indexed operators are strict. [spgist.sgml#null-values](../../../../raw/postgres-12/doc/src/sgml/spgist.sgml#L272-L280)

### GIN

GIN is an inverted index: it stores keys extracted from an indexed item and maps each key to [posting information](../../../glossary.md#posting-list) for rows that contain that key. The GIN documentation describes this key/posting-list model rather than storing the full indexed item as the lookup key. [gin.sgml#intro](../../../../raw/postgres-12/doc/src/sgml/gin.sgml#L14-L36)

`GinNullCategory` distinguishes ordinary keys, NULL keys, empty-item placeholders, and NULL-item placeholders in the index. The scan uses a separate `GIN_CAT_EMPTY_QUERY` marker for hidden entries that drive full scans. That marker is never written to disk. [ginblock.h#GinNullCategory](../../../../raw/postgres-12/src/include/access/ginblock.h#L199-L216) [ginscan.c#ginFillScanKey](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L178-L207)

Insertion uses those categories. If the whole indexed item is SQL NULL, `ginExtractEntries` does not call the opclass extract function and emits one `GIN_CAT_NULL_ITEM` placeholder. If a non-NULL item extracts no keys, it emits `GIN_CAT_EMPTY_ITEM`. If the opclass reports per-key NULL flags, GIN stores those keys with `GIN_CAT_NULL_KEY` rather than the normal category. [ginutil.c#ginExtractEntries](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L484-L600) [gininsert.c#ginHeapTupleInsert](../../../../raw/postgres-12/src/backend/access/gin/gininsert.c#L466-L485)

GIN does not support the planner's generic `IS NULL` or `IS NOT NULL` index qualification for the indexed column, because its handler sets `amsearchnulls = false`. A plain `NullTest` on the indexed expression therefore is not matched to a GIN index by the generic planner path. [ginutil.c#ginhandler](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L33-L58) [indxpath.c#match_clause_to_indexcol](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L2408-L2444)

For an operator search, `ginNewScanKey()` rejects a NULL query argument before calling the operator class. A non-NULL query item can still contain NULL keys. For example, the built-in array support routines extract per-element NULL flags. A NULL query element alone cannot prove overlap, and containment requires all query elements to match with no NULL query element. [ginscan.c#ginNewScanKey](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L295-L321) [ginarrayproc.c#ginqueryarrayextract](../../../../raw/postgres-12/src/backend/access/gin/ginarrayproc.c#L82-L112) [ginarrayproc.c#ginarrayconsistent](../../../../raw/postgres-12/src/backend/access/gin/ginarrayproc.c#L154-L185) [ginarrayproc.c#ginarraytriconsistent](../../../../raw/postgres-12/src/backend/access/gin/ginarrayproc.c#L230-L270)

### BRIN

BRIN summarizes ranges of heap blocks. Its handler sets `amsearchnulls = true` and supplies `amgetbitmap` and leaves `amgettuple` unset. A retained range adds each page to a [lossy bitmap](../../../glossary.md#lossy-bitmap), so the executor rechecks the predicate against the heap rows. An unsummarized range or a placeholder under [summarization](../../../glossary.md#brin-summarization) always enters the bitmap. [brin.c#brinhandler](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L88-L120) [brin.c#bringetbitmap](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L434-L541) [nodeBitmapHeapscan.c#BitmapHeapNext](../../../../raw/postgres-12/src/backend/executor/nodeBitmapHeapscan.c#L312-L331)

Each indexed column has two summary flags. `allnulls` starts true and indicates that the summary has no non-NULL value. Both an empty summary and an all-NULL summary can have that flag. The minmax and inclusion `addValue` callbacks set `hasnulls` when they process a NULL and clear `allnulls` when they process the first non-NULL value. When the scan invokes the consistency callback, that callback accepts the range for `IS NULL` when either bit is set and for `IS NOT NULL` when `allnulls` is clear. [brin_tuple.c#brin_memtuple_initialize](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L383-L405) [brin_minmax.c#add-value-and-test](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L75-L106) [brin_minmax.c#brin_minmax_consistent](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L158-L186) [brin_inclusion.c#brin_inclusion_add_value](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L148-L177) [brin_inclusion.c#brin_inclusion_consistent](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L270-L300)

Normally, `bringetbitmap()` checks a completed summary against the scan keys. At this pin, it reuses one in-memory tuple across ranges. Reading a placeholder sets `bt_placeholder` to true, and the reset and decode code leave it true when reading a later completed summary. The scan then adds that later range to the bitmap without invoking its consistency callbacks. [brin.c#range-loop](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L402-L464) [brin_tuple.c#reset-and-decode](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L383-L439)

#### BRIN range updates that can miss NULLs

| Starting state | Update at the 12.2 pin | Effect on a later `IS NULL` bitmap scan |
| --- | --- | --- |
| A completed summary covers rows that all have NULL in the indexed column. | The first non-NULL insert reads the stored summary. `brin_deform_tuple()` skips restoring `hasnulls` for an all-NULL column, leaving it false. The operator class clears `allnulls` and writes the new non-NULL summary state. | Both flags are false, so the consistency check can exclude the range even though NULL rows remain. [brin.c#brininsert](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L236-L261) [brin.c#summary-writeback](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L295-L309) [brin_tuple.c#brin_deform_tuple](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L434-L481) [brin_minmax.c#brin_minmax_add_value](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L79-L105) [brin_inclusion.c#brin_inclusion_add_value](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L150-L177) |
| The heap scan summarizes at least one non-NULL value and no NULLs for the column. A concurrent insert records a NULL in the placeholder for that column, and the placeholder has no non-NULL value for it. | If summarization retries the replacement, it merges the placeholder into the scan summary. The union functions copy the source's `hasnulls` when it is set. Decoding the all-NULL placeholder column leaves that bit clear, so the union has no NULL flag to copy and leaves the destination flags as they were. | Both flags can stay clear, so the consistency callback can exclude the range. [brin.c#summarization-retry](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L1272-L1294) [brin.c#union_tuples](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L1428-L1455) [brin_tuple.c#brin_deform_tuple](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L434-L481) [brin_minmax.c#brin_minmax_union](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L252-L278) [brin_inclusion.c#brin_inclusion_union](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L518-L544) |
| The heap scan summarizes no rows. A concurrent insert records a NULL in the placeholder, with no non-NULL value for the column. | If the retry merges that placeholder, the destination keeps its initial `allnulls = true`. | The consistency callback accepts the range for `IS NULL` because `allnulls` is true. [brin_tuple.c#initial-flags](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L383-L405) [brin_minmax.c#union-and-test](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L252-L260) [brin_minmax.c#NULL-test](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L158-L175) [brin_inclusion.c#union](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L518-L526) [brin_inclusion.c#NULL-test](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L270-L287) |

When both flags are false and the scan invokes the consistency callback, the callback rejects the range for `IS NULL`. If the scan has already encountered a placeholder, the retained placeholder flag bypasses that check for the range. Heap recheck can recover qualifying rows only from pages present in the bitmap. [brin_minmax.c#brin_minmax_consistent](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L158-L175) [brin_inclusion.c#brin_inclusion_consistent](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L270-L287) [brin.c#bringetbitmap](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L445-L541) [nodeBitmapHeapscan.c#heap-recheck](../../../../raw/postgres-12/src/backend/executor/nodeBitmapHeapscan.c#L312-L331)

### Contrib Bloom

PostgreSQL 12 ships the Bloom index access method as an extension. `CREATE EXTENSION bloom` registers the access method, and `USING bloom` selects it in place of the default B-tree. Bloom uses [signatures based on a Bloom filter](../../../glossary.md#bloom-filter) for equality searches. [bloom--1.0.sql#access-method](../../../../raw/postgres-12/contrib/bloom/bloom--1.0.sql#L4-L18) [index.h:21](../../../../raw/postgres-12/src/include/catalog/index.h#L21) [bloom.sgml#operator-classes](../../../../raw/postgres-12/doc/src/sgml/bloom.sgml#L214-L225)

The Bloom handler sets `amsearchnulls = false`, so the generic planner path cannot turn a plain `IS NULL` or `IS NOT NULL` clause into a Bloom index condition. When building a Bloom signature, `BloomFormTuple()` skips NULL columns. It still returns a tuple with the heap row address, even when all indexed columns are NULL and the signature stays zero. During scan startup, a NULL search key makes the scan return no matches. [blutils.c#blhandler](../../../../raw/postgres-12/contrib/bloom/blutils.c#L101-L122) [blutils.c#BloomFormTuple](../../../../raw/postgres-12/contrib/bloom/blutils.c#L286-L305) [blscan.c#blgetbitmap](../../../../raw/postgres-12/contrib/bloom/blscan.c#L89-L113)

### Practical Summary

B-tree can use NULLs as keys, order them, and allow repeated NULL-containing unique keys. GiST and SP-GiST can evaluate generic NULL tests using their own tree layouts. BRIN can evaluate a NULL test using its summary flags and then recheck the retained pages in the heap. At the 12.2 pin, the [two BRIN update cases](#brin-range-updates-that-can-miss-nulls) can make those flags reject a qualifying range when the scan consults its summary. Hash, GIN, and Bloom rely on other index conditions or an eligible scan path to participate in a query with a NULL predicate. [Access method comparison](#short-answer) [Shared index API](#shared-index-api)

### Test Coverage

The pinned regression files provide the following coverage. They use session-local planner settings to exercise particular paths. The default scan settings are on. Turning `enable_seqscan`, `enable_indexscan`, or `enable_bitmapscan` off adds a cost penalty to the corresponding scan type. [guc.c#scan-defaults](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L882-L925) [costsize.c#cost_seqscan](../../../../raw/postgres-12/src/backend/optimizer/path/costsize.c#L228-L234) [costsize.c#cost_index](../../../../raw/postgres-12/src/backend/optimizer/path/costsize.c#L529-L535) [costsize.c#cost_bitmap_heap_scan](../../../../raw/postgres-12/src/backend/optimizer/path/costsize.c#L958-L974)

| Test | What the fixture shows |
| --- | --- |
| B-tree NULL predicates | The fixture builds unique indexes with different NULL ordering options and checks result counts. It sets `enable_seqscan = off` and keeps ordinary and bitmap index scans enabled for these counts. There is no `EXPLAIN` in this block. [create_index.sql#btree-null-tests](../../../../raw/postgres-12/src/test/regress/sql/create_index.sql#L603-L676) [create_index.out#btree-null-tests](../../../../raw/postgres-12/src/test/regress/expected/create_index.out#L1566-L1781) |
| Unique expression indexes | Both expression forms reject a repeated non-NULL result and accept one insert whose omitted second column yields NULL. Neither fixture tries a second NULL result. [create_index.sql#unique-expression-tests](../../../../raw/postgres-12/src/test/regress/sql/create_index.sql#L393-L423) [create_index.out#unique-expression-tests](../../../../raw/postgres-12/src/test/regress/expected/create_index.out#L1273-L1315) |
| GiST and SP-GiST NULL predicates | With `enable_seqscan = off`, `enable_indexscan = on`, and `enable_bitmapscan = off`, the expected plans show [index-only scans](../../../glossary.md#index-only-scan) with both NULL-test forms as index conditions. The GiST `IS NOT NULL` case also supplies an order-by operator. [create_index.sql#scan-settings](../../../../raw/postgres-12/src/test/regress/sql/create_index.sql#L157-L160) [create_index.sql#point-null-queries](../../../../raw/postgres-12/src/test/regress/sql/create_index.sql#L238-L244) [create_index.out#point-null-plans](../../../../raw/postgres-12/src/test/regress/expected/create_index.out#L538-L559) [create_index_spgist.sql#scan-settings-and-tests](../../../../raw/postgres-12/src/test/regress/sql/create_index_spgist.sql#L96-L106) [create_index_spgist.out#point-null-plans](../../../../raw/postgres-12/src/test/regress/expected/create_index_spgist.out#L177-L202) |
| GIN arrays | `array_index_op_test` has a GIN index, and the expected plan shows a bitmap index scan for array containment with a non-NULL element. The test disables sequential and ordinary index scans and enables bitmap scans. The array operations with NULL elements query the separate `array_op_test` fixture and show SQL operator results. [create_index.sql#gin-and-array-fixtures](../../../../raw/postgres-12/src/test/regress/sql/create_index.sql#L273-L301) [create_index.out#gin-array-index-plan](../../../../raw/postgres-12/src/test/regress/expected/create_index.out#L676-L690) [create_index.out#array-null-semantics](../../../../raw/postgres-12/src/test/regress/expected/create_index.out#L903-L923) |
| BRIN NULL predicates | The test compares bitmap and sequential results using opposite `enable_seqscan` and `enable_bitmapscan` settings. The test loop exercises populated ranges and checks the plan and matching rows. It does not exercise the two update paths above. [brin.sql#brin-null-operators](../../../../raw/postgres-12/src/test/regress/sql/brin.sql#L276-L282) [brin.sql#brin-test-loop](../../../../raw/postgres-12/src/test/regress/sql/brin.sql#L292-L366) |
| Hash and contrib Bloom | The general access-method properties test records `search_nulls = false` for hash and GIN, and true for B-tree, BRIN, GiST, and SP-GiST. The reviewed hash and Bloom regression files provide no direct NULL-predicate result test. [amutils.out#column-properties](../../../../raw/postgres-12/src/test/regress/expected/amutils.out#L96-L108) [hash_index.sql](../../../../raw/postgres-12/src/test/regress/sql/hash_index.sql#L1) [bloom.sql#bloom-basic-tests](../../../../raw/postgres-12/contrib/bloom/sql/bloom.sql#L1-L30) |

## Context Reviewed

- The version manifest, both navigation entries, wiki log, and the PostgreSQL 12 glossary entries for the access methods and scan types.
- `raw/postgres-12/src/include/catalog/pg_am.dat` and `raw/postgres-12/doc/src/sgml/ref/create_index.sgml` for PostgreSQL 12 index access-method inventory.
- Shared index executor, catalog, tuple, planner, and scan-key code: `src/backend/catalog/index.c`, `src/backend/executor/execIndexing.c`, `src/backend/access/index/indexam.c`, `src/backend/access/common/indextuple.c`, `src/include/access/itup.h`, `src/include/access/skey.h`, `src/include/access/amapi.h`, and `src/backend/optimizer/path/indxpath.c`.
- B-tree source, docs, and tests: `src/backend/access/nbtree/*`, `doc/src/sgml/indices.sgml`, `doc/src/sgml/ref/create_table.sgml`, `doc/src/sgml/ref/create_index.sgml`, and `src/test/regress/sql|expected/create_index.*`.
- Hash source: `src/backend/access/hash/*`.
- GiST source, docs, and tests: `src/backend/access/gist/*`, `doc/src/sgml/gist.sgml`, and `src/test/regress/sql|expected/create_index.*`.
- SP-GiST source, docs, and tests: `src/backend/access/spgist/*`, `src/include/access/spgist_private.h`, `doc/src/sgml/spgist.sgml`, and `src/test/regress/sql|expected/create_index_spgist.*`.
- GIN source, docs, and tests: `src/backend/access/gin/*`, `src/include/access/ginblock.h`, `doc/src/sgml/gin.sgml`, and `src/test/regress/sql|expected/create_index.*`.
- BRIN source, docs, and tests: `src/backend/access/brin/*`, `src/include/access/brin_tuple.h`, `doc/src/sgml/brin.sgml`, and `src/test/regress/sql|expected/brin.*`.
- Contrib Bloom source, docs, and tests: `contrib/bloom/*` and `doc/src/sgml/bloom.sgml`.

## Evidence Map

| Claim | Primary evidence |
| --- | --- |
| The index build callback and insert callback receive parallel arrays of values and NULL flags. | [index.c#FormIndexDatum](../../../../raw/postgres-12/src/backend/catalog/index.c#L2578-L2648), [execIndexing.c#ExecInsertIndexTuples](../../../../raw/postgres-12/src/backend/executor/execIndexing.c#L314-L400), [indexam.c#index_insert](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L165-L189), [heapam_handler.c#build-callback](../../../../raw/postgres-12/src/backend/access/heap/heapam_handler.c#L1617-L1667) |
| Generic NULL-test matching requires a matching key, `amsearchnulls`, and a non-row-wise test. The scan callback controls the path type. | [indxpath.c#match_clause_to_indexcol](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L2429-L2444), [indxpath.c#get_index_paths](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L785-L800), [nodeIndexscan.c#ExecIndexBuildScanKeys](../../../../raw/postgres-12/src/backend/executor/nodeIndexscan.c#L1573-L1610) |
| B-tree stores NULLs, can search them, orders them, and treats them as distinct for uniqueness. | [nbtree.c#bthandler](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L102-L130), [nbtutils.c#_bt_mkscankey](../../../../raw/postgres-12/src/backend/access/nbtree/nbtutils.c#L95-L154), [nbtsearch.c#_bt_compare](../../../../raw/postgres-12/src/backend/access/nbtree/nbtsearch.c#L545-L625), [nbtinsert.c#_bt_doinsert](../../../../raw/postgres-12/src/backend/access/nbtree/nbtinsert.c#L90-L116) |
| Hash skips NULL entries and cannot search NULLs. | [hash.c#hashhandler](../../../../raw/postgres-12/src/backend/access/hash/hash.c#L54-L83), [hash.c#hashinsert](../../../../raw/postgres-12/src/backend/access/hash/hash.c#L239-L269), [hashutil.c#_hash_convert_tuple](../../../../raw/postgres-12/src/backend/access/hash/hashutil.c#L312-L343), [hashsearch.c#_hash_first](../../../../raw/postgres-12/src/backend/access/hash/hashsearch.c#L325-L330) |
| GiST stores NULL index attributes and supports NULL tests with page-level caveats. | [gist.c#gisthandler](../../../../raw/postgres-12/src/backend/access/gist/gist.c#L55-L82), [gistutil.c#gistFormTuple](../../../../raw/postgres-12/src/backend/access/gist/gistutil.c#L576-L624), [gistget.c#gistindex_keytest](../../../../raw/postgres-12/src/backend/access/gist/gistget.c#L173-L191) |
| SP-GiST stores NULLs in a separate NULL tree and supports NULL tests. | [spgutils.c#spghandler](../../../../raw/postgres-12/src/backend/access/spgist/spgutils.c#L36-L62), [spgist_private.h#SPGIST-layout](../../../../raw/postgres-12/src/include/access/spgist_private.h#L24-L62), [spgdoinsert.c#spgdoinsert-null-root](../../../../raw/postgres-12/src/backend/access/spgist/spgdoinsert.c#L1963-L2058), [spgscan.c#spgPrepareScanKeys](../../../../raw/postgres-12/src/backend/access/spgist/spgscan.c#L192-L297), [spgscan.c#resetSpGistScanOpaque](../../../../raw/postgres-12/src/backend/access/spgist/spgscan.c#L145-L168) |
| GIN stores item and key categories, uses a separate empty-query marker at scan time, and has no generic NULL-test matching. A keyless scan errors on version-0 indexes. | [ginutil.c#ginhandler](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L33-L58), [ginblock.h#GinNullCategory](../../../../raw/postgres-12/src/include/access/ginblock.h#L199-L216), [ginscan.c#ginFillScanKey](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L178-L207), [ginutil.c#ginExtractEntries](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L484-L600), [ginscan.c#ginNewScanKey](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L296-L405) |
| BRIN uses a lossy bitmap. At this pin an insert or a summary merge can lose NULL information. The range can be skipped if the scan consults the summary. A prior placeholder can bypass that check. | [brin.c#bringetbitmap](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L402-L541), [brin_tuple.c#reset-and-decode](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L383-L481), [brin_minmax.c#brin_minmax_consistent](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L158-L186), [brin.c#summarization-retry](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L1272-L1294), [brin_minmax.c#brin_minmax_union](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L252-L278) |
| Contrib Bloom skips NULL columns and does not support NULL search. | [blutils.c#blhandler](../../../../raw/postgres-12/contrib/bloom/blutils.c#L101-L122), [blutils.c#BloomFormTuple](../../../../raw/postgres-12/contrib/bloom/blutils.c#L286-L305), [blscan.c#blgetbitmap](../../../../raw/postgres-12/contrib/bloom/blscan.c#L89-L113), [bloom.sgml#limitations](../../../../raw/postgres-12/doc/src/sgml/bloom.sgml#L228-L259) |

## Open Questions

The cited PostgreSQL 12.2 BRIN regression block compares bitmap and sequential results on its fixture. Runtime coverage for the two [BRIN range-update cases](#brin-range-updates-that-can-miss-nulls) and for a scan that reads a placeholder before a completed summary remains open. [brin.sql#brin-test-loop](../../../../raw/postgres-12/src/test/regress/sql/brin.sql#L292-L366)

## Source References

- [indxpath.c#NULL-test-matching](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L2429-L2444)
- [brin.c#brinhandler](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L88-L120)
- [pg_am.dat#built-in-index-methods](../../../../raw/postgres-12/src/include/catalog/pg_am.dat#L18-L35)
- [gram.y#access-method](../../../../raw/postgres-12/src/backend/parser/gram.y#L7413-L7417)
- [index.h:21](../../../../raw/postgres-12/src/include/catalog/index.h#L21)
- [nbtutils.c#_bt_mkscankey](../../../../raw/postgres-12/src/backend/access/nbtree/nbtutils.c#L95-L154)
- [nbtsearch.c#_bt_compare](../../../../raw/postgres-12/src/backend/access/nbtree/nbtsearch.c#L545-L625)
- [nbtree.c#bthandler](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L102-L130)
- [nbtinsert.c#_bt_doinsert](../../../../raw/postgres-12/src/backend/access/nbtree/nbtinsert.c#L90-L116)
- [hashutil.c#_hash_convert_tuple](../../../../raw/postgres-12/src/backend/access/hash/hashutil.c#L312-L343)
- [hash.c#hashhandler](../../../../raw/postgres-12/src/backend/access/hash/hash.c#L54-L83)
- [hashsearch.c#_hash_first](../../../../raw/postgres-12/src/backend/access/hash/hashsearch.c#L325-L330)
- [gistutil.c#gistFormTuple](../../../../raw/postgres-12/src/backend/access/gist/gistutil.c#L576-L624)
- [gist.c#gisthandler](../../../../raw/postgres-12/src/backend/access/gist/gist.c#L55-L82)
- [gistget.c#gistindex_keytest](../../../../raw/postgres-12/src/backend/access/gist/gistget.c#L173-L191)
- [spgist_private.h#SPGIST_NULL_BLKNO](../../../../raw/postgres-12/src/include/access/spgist_private.h#L24-L62)
- [spgdoinsert.c#spgdoinsert](../../../../raw/postgres-12/src/backend/access/spgist/spgdoinsert.c#L1963-L2058)
- [spgutils.c#spghandler](../../../../raw/postgres-12/src/backend/access/spgist/spgutils.c#L36-L62)
- [spgist.sgml#null-values](../../../../raw/postgres-12/doc/src/sgml/spgist.sgml#L272-L280)
- [ginblock.h#GinNullCategory](../../../../raw/postgres-12/src/include/access/ginblock.h#L199-L216)
- [ginutil.c#ginExtractEntries](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L484-L600)
- [ginutil.c#ginhandler](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L33-L58)
- [ginscan.c#ginNewScanKey](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L296-L365)
- [ginscan.c#keyless-scan-and-format-check](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L376-L405)
- [brin_tuple.c#tuple-layout](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L15-L24)
- [brin_tuple.h#BrinValues](../../../../raw/postgres-12/src/include/access/brin_tuple.h#L23-L45)
- [brin.c#brinhandler](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L81-L107)
- [brin.sgml#intro](../../../../raw/postgres-12/doc/src/sgml/brin.sgml#L14-L40)
- [blutils.c#BloomFormTuple](../../../../raw/postgres-12/contrib/bloom/blutils.c#L286-L305)
- [blutils.c#blhandler](../../../../raw/postgres-12/contrib/bloom/blutils.c#L101-L122)
- [bloom.sgml#limitations](../../../../raw/postgres-12/doc/src/sgml/bloom.sgml#L228-L259)
- [index.c#FormIndexDatum](../../../../raw/postgres-12/src/backend/catalog/index.c#L2598-L2648)
- [execIndexing.c#ExecInsertIndexTuples](../../../../raw/postgres-12/src/backend/executor/execIndexing.c#L314-L400)
- [indexam.c#index_insert](../../../../raw/postgres-12/src/backend/access/index/indexam.c#L165-L189)
- [heapam_handler.c#build-callback](../../../../raw/postgres-12/src/backend/access/heap/heapam_handler.c#L1617-L1667)
- [indextuple.c#index_form_tuple](../../../../raw/postgres-12/src/backend/access/common/indextuple.c#L112-L188)
- [itup.h#index_getattr](../../../../raw/postgres-12/src/include/access/itup.h#L100-L127)
- [indxpath.c#match_clause_to_indexcol](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L2429-L2444)
- [parse_expr.c#row-type-test](../../../../raw/postgres-12/src/backend/parser/parse_expr.c#L318-L331)
- [execExprInterp.c#ExecEvalRowNullInt](../../../../raw/postgres-12/src/backend/executor/execExprInterp.c#L2460-L2533)
- [indxpath.c#get_index_paths](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L785-L800)
- [nodeIndexscan.c#ExecIndexBuildScanKeys](../../../../raw/postgres-12/src/backend/executor/nodeIndexscan.c#L1573-L1610)
- [nodeIndexscan.c#comparison-constant](../../../../raw/postgres-12/src/backend/executor/nodeIndexscan.c#L1251-L1262)
- [skey.h#ScanKey-flags](../../../../raw/postgres-12/src/include/access/skey.h#L115-L122)
- [ginutil.c#ginhandler](../../../../raw/postgres-12/src/backend/access/gin/ginutil.c#L40-L56)
- [indxpath.c#first-key-requirement](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L964-L974)
- [indxpath.c#path-creation](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L1030-L1047)
- [nbtutils.c#NULL-scan-strategy](../../../../raw/postgres-12/src/backend/access/nbtree/nbtutils.c#L1216-L1255)
- [indexcmds.c#key-sort-options](../../../../raw/postgres-12/src/backend/commands/indexcmds.c#L1802-L1825)
- [indices.sgml#indexes-ordering](../../../../raw/postgres-12/doc/src/sgml/indices.sgml#L505-L529)
- [nbtree.c#btinsert](../../../../raw/postgres-12/src/backend/access/nbtree/nbtree.c#L193-L212)
- [nbtinsert.c#_bt_doinsert](../../../../raw/postgres-12/src/backend/access/nbtree/nbtinsert.c#L79-L115)
- [tuplesort.c#comparetup_index_btree](../../../../raw/postgres-12/src/backend/utils/sort/tuplesort.c#L3996-L4044)
- [hash.c#hashinsert](../../../../raw/postgres-12/src/backend/access/hash/hash.c#L239-L269)
- [gist.c#gistinsert](../../../../raw/postgres-12/src/backend/access/gist/gist.c#L146-L183)
- [gistscan.c#gistrescan](../../../../raw/postgres-12/src/backend/access/gist/gistscan.c#L242-L272)
- [gistget.c#gistindex_keytest](../../../../raw/postgres-12/src/backend/access/gist/gistget.c#L167-L196)
- [gistutil.c#gistMakeUnionItVec](../../../../raw/postgres-12/src/backend/access/gist/gistutil.c#L151-L210)
- [spgist_private.h#SPGIST-layout](../../../../raw/postgres-12/src/include/access/spgist_private.h#L24-L62)
- [spginsert.c#spgbuild](../../../../raw/postgres-12/src/backend/access/spgist/spginsert.c#L75-L106)
- [spginsert.c#spginsert](../../../../raw/postgres-12/src/backend/access/spgist/spginsert.c#L207-L232)
- [spgdoinsert.c#spgdoinsert-null-opclass-boundary](../../../../raw/postgres-12/src/backend/access/spgist/spgdoinsert.c#L1890-L1925)
- [spgdoinsert.c#spgdoinsert-null-root](../../../../raw/postgres-12/src/backend/access/spgist/spgdoinsert.c#L1963-L2058)
- [spgdoinsert.c#choose](../../../../raw/postgres-12/src/backend/access/spgist/spgdoinsert.c#L2120-L2155)
- [spgscan.c#spgPrepareScanKeys](../../../../raw/postgres-12/src/backend/access/spgist/spgscan.c#L192-L297)
- [spgscan.c#resetSpGistScanOpaque](../../../../raw/postgres-12/src/backend/access/spgist/spgscan.c#L145-L168)
- [spgscan.c#spgAddStartItem](../../../../raw/postgres-12/src/backend/access/spgist/spgscan.c#L121-L133)
- [gin.sgml#intro](../../../../raw/postgres-12/doc/src/sgml/gin.sgml#L14-L36)
- [ginscan.c#ginFillScanKey](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L178-L207)
- [gininsert.c#ginHeapTupleInsert](../../../../raw/postgres-12/src/backend/access/gin/gininsert.c#L466-L485)
- [indxpath.c#match_clause_to_indexcol](../../../../raw/postgres-12/src/backend/optimizer/path/indxpath.c#L2408-L2444)
- [ginscan.c#ginNewScanKey](../../../../raw/postgres-12/src/backend/access/gin/ginscan.c#L295-L321)
- [ginarrayproc.c#ginqueryarrayextract](../../../../raw/postgres-12/src/backend/access/gin/ginarrayproc.c#L82-L112)
- [ginarrayproc.c#ginarrayconsistent](../../../../raw/postgres-12/src/backend/access/gin/ginarrayproc.c#L154-L185)
- [ginarrayproc.c#ginarraytriconsistent](../../../../raw/postgres-12/src/backend/access/gin/ginarrayproc.c#L230-L270)
- [brin.c#bringetbitmap](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L434-L541)
- [nodeBitmapHeapscan.c#BitmapHeapNext](../../../../raw/postgres-12/src/backend/executor/nodeBitmapHeapscan.c#L312-L331)
- [brin_tuple.c#brin_memtuple_initialize](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L383-L405)
- [brin_tuple.c#reset-and-decode](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L383-L439)
- [brin_minmax.c#add-value-and-test](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L75-L106)
- [brin_minmax.c#brin_minmax_consistent](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L158-L186)
- [brin_inclusion.c#brin_inclusion_add_value](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L148-L177)
- [brin_inclusion.c#brin_inclusion_consistent](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L270-L300)
- [brin.c#brininsert](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L236-L261)
- [brin.c#summary-writeback](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L295-L309)
- [brin_tuple.c#brin_deform_tuple](../../../../raw/postgres-12/src/backend/access/brin/brin_tuple.c#L434-L481)
- [brin_minmax.c#brin_minmax_add_value](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L79-L105)
- [brin_inclusion.c#brin_inclusion_add_value](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L150-L177)
- [brin.c#summarization-retry](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L1272-L1294)
- [brin.c#union_tuples](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L1428-L1455)
- [brin_minmax.c#brin_minmax_union](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L252-L278)
- [brin_inclusion.c#brin_inclusion_union](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L518-L544)
- [brin_minmax.c#brin_minmax_consistent](../../../../raw/postgres-12/src/backend/access/brin/brin_minmax.c#L158-L175)
- [brin_inclusion.c#brin_inclusion_consistent](../../../../raw/postgres-12/src/backend/access/brin/brin_inclusion.c#L270-L287)
- [brin.c#bringetbitmap](../../../../raw/postgres-12/src/backend/access/brin/brin.c#L516-L541)
- [bloom--1.0.sql#access-method](../../../../raw/postgres-12/contrib/bloom/bloom--1.0.sql#L4-L18)
- [bloom.sgml#operator-classes](../../../../raw/postgres-12/doc/src/sgml/bloom.sgml#L214-L225)
- [blscan.c#blgetbitmap](../../../../raw/postgres-12/contrib/bloom/blscan.c#L89-L113)
- [guc.c#scan-defaults](../../../../raw/postgres-12/src/backend/utils/misc/guc.c#L882-L925)
- [costsize.c#cost_seqscan](../../../../raw/postgres-12/src/backend/optimizer/path/costsize.c#L228-L234)
- [costsize.c#cost_index](../../../../raw/postgres-12/src/backend/optimizer/path/costsize.c#L529-L535)
- [costsize.c#cost_bitmap_heap_scan](../../../../raw/postgres-12/src/backend/optimizer/path/costsize.c#L958-L974)
- [create_index.sql#btree-null-tests](../../../../raw/postgres-12/src/test/regress/sql/create_index.sql#L603-L676)
- [create_index.out#btree-null-tests](../../../../raw/postgres-12/src/test/regress/expected/create_index.out#L1566-L1781)
- [create_index.sql#unique-expression-tests](../../../../raw/postgres-12/src/test/regress/sql/create_index.sql#L393-L423)
- [create_index.out#unique-expression-tests](../../../../raw/postgres-12/src/test/regress/expected/create_index.out#L1273-L1315)
- [create_index.sql#scan-settings](../../../../raw/postgres-12/src/test/regress/sql/create_index.sql#L157-L160)
- [create_index.sql#point-null-queries](../../../../raw/postgres-12/src/test/regress/sql/create_index.sql#L238-L244)
- [create_index.out#point-null-plans](../../../../raw/postgres-12/src/test/regress/expected/create_index.out#L538-L559)
- [create_index_spgist.sql#scan-settings-and-tests](../../../../raw/postgres-12/src/test/regress/sql/create_index_spgist.sql#L96-L106)
- [create_index_spgist.out#point-null-plans](../../../../raw/postgres-12/src/test/regress/expected/create_index_spgist.out#L177-L202)
- [create_index.sql#gin-and-array-fixtures](../../../../raw/postgres-12/src/test/regress/sql/create_index.sql#L273-L301)
- [create_index.out#gin-array-index-plan](../../../../raw/postgres-12/src/test/regress/expected/create_index.out#L676-L690)
- [create_index.out#array-null-semantics](../../../../raw/postgres-12/src/test/regress/expected/create_index.out#L903-L923)
- [brin.sql#brin-null-operators](../../../../raw/postgres-12/src/test/regress/sql/brin.sql#L276-L282)
- [brin.sql#brin-test-loop](../../../../raw/postgres-12/src/test/regress/sql/brin.sql#L292-L366)
- [amutils.out#column-properties](../../../../raw/postgres-12/src/test/regress/expected/amutils.out#L96-L108)
- [hash_index.sql](../../../../raw/postgres-12/src/test/regress/sql/hash_index.sql#L1)
- [bloom.sql#bloom-basic-tests](../../../../raw/postgres-12/contrib/bloom/sql/bloom.sql#L1-L30)
- [index.c#FormIndexDatum](../../../../raw/postgres-12/src/backend/catalog/index.c#L2578-L2648)

## Navigation

- [PostgreSQL 12 index](../../index.md)
- [PostgreSQL 12 codebase navigation guide](../../codebase-navigation-guide.md)
- [Wiki Glossary (unverified)](../../../glossary.md)
- [Wiki index](../../../index.md)
- [Versions](../../../versions.md)
