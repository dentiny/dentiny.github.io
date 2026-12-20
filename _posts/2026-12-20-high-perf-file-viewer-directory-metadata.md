---
title: "Building a Fast File Viewer for Directory Metadata"
date: 2026-12-20 00:00:00 -0800
description: "Filesystems and object stores don't maintain recursive directory size, file counts or file-size distributions. Here's how we built a unified file viewer, HTTP metadata service and open-source DuckDB extension (filesystem_metadata) backed by DuckDB in object storage, and what it took to make scanning, indexing and reading fast."
tags: [DuckDB, Object Storage, Rust, Systems]
---

**Filesystems and object stores know almost everything about a file and almost nothing about a directory. Ask POSIX for `stat()` on a directory and you get 4 KiB. Ask S3 and directories don't even exist, only key prefixes. We built a file viewer, an HTTP metadata service and an open-source DuckDB extension, [`filesystem_metadata`](https://github.com/dentiny/duckdb_filesystem_metadata), that give instant recursive size, file counts, file-size percentiles and timestamps across tens of millions of files, with nothing to run besides a DuckDB database in a bucket.**

<!--more-->

![Write path: metadata indexer jobs (scheduled CronJobs or one-shot triggered runs) run dir-metadata against shared NFS and S3-compatible buckets, writing native DuckDB snapshots into one object-storage bucket via duckdb_object_storage. Read path: stateless file viewer pods serve the web UI and HTTP APIs for agents and quota control, backed by a 100k-entry in-memory LRU cache, pooled 4-key IN queries, and a 2 GiB local disk SST cache.](/assets/images/file-viewer/architecture.svg)

*One writer (a scheduled CronJob or one-shot triggered run), any number of stateless read-only readers, and one bucket as the only shared state.*

**In brief**

- **Directory metadata that actually answers operational questions.** Every directory carries recursive `size`, `file_count`, file-size percentiles (`P50`–`P100` from a KLL sketch) and four timestamps. That's enough for team and per-user storage quotas, spotting small-file RPS storms and finding cold checkpoints.
- **SQL, embedded Web UI, and HTTP APIs.** We packaged the whole workflow as a DuckDB extension ([`filesystem_metadata`](https://github.com/dentiny/duckdb_filesystem_metadata)) that scans local POSIX trees and S3 prefixes into DuckDB, serves an embedded Web UI (`fs_ui_start()`), supports incremental single-subtree refreshes, and powers stateless HTTP endpoints for quota scripts and AI agents.
- **Nothing to operate but a bucket.** Metadata snapshots live as native DuckDB databases in object storage through [`duckdb_object_storage`](/posts/duckdb-on-object-storage/) and [`duckdb-session-wrapper`](https://github.com/dentiny/duckdb-session-wrapper). There's no Postgres, no metastore service and no cross-region replication pipeline.
- **Fast scanning in bounded memory.** Our open-source scanner, [`dir-metadata`](https://github.com/dentiny/dir-metadata), streams completed subtrees bottom-up, merges KLL sketches on the fly, adaptively shards skewed S3 prefixes and reuses unchanged NFS listings via a flat-file hash index.
- **Instant browsing, even across regions.** Listing directories is decoupled from metadata lookup, queries use 4-key `IN` chunks so DuckDB stays on its ART primary-key index, and two caches sit in front of S3.

## The missing layer in shared storage

Shared storage for data and ML workloads usually ends up split across NFS mounts and S3-compatible buckets. Once those trees grow to tens of millions of files, the same three questions come up every week:

1. **Who owns the space?** Shared NFS is nearly full, and you need a breakdown by team and by user to enforce size-based quotas without waiting hours for `du -sh` to hammer the metadata server.
2. **Why did reads slow down?** A 36 GiB directory looks tiny next to a 13 TiB dataset, until you find out it holds 3.4 million 6 KiB files. Small files turn simple reads into massive `STAT`/`GET`/`LIST` RPS pressure, throttling and request-cost amplification, and total size alone won't warn you.
3. **What can we clean up?** Checkpoints and old experiments pile up quietly. Knowing the newest and oldest file modification time inside a subtree turns cleanup from guesswork into a quick check.

Neither POSIX nor S3 answers any of those out of the box. POSIX `stat()` on a directory returns only the inode's block size, and directory `mtime` changes only when direct children are added or removed. S3 `ListObjectsV2` with a `/` delimiter gives back `CommonPrefixes` with no size, no file count and no `LastModified` timestamp.

Scanning on demand doesn't scale. The practical answer is a precomputed metadata index updated on a schedule, paired with a browser, SQL queries and an HTTP API that read from it without touching the underlying storage.

## What a directory needs to tell you

Each indexed directory stores three groups of fields:

| Field | What it tells you | Why we keep it |
| --- | --- | --- |
| `size` | Recursive bytes under the directory | Team and individual storage attribution, budget alerts and size-based quota control |
| `file_count` and `P50 / P75 / P90 / P99 / P100` | How many files live here, and how big they are | Catches small-file RPS hotspots that total size hides |
| `created_at`, `modified_at`, `oldest_file_modified_at`, `latest_file_modified_at` | When the directory and its contents were touched | Separates active datasets from stale checkpoints |

> Total size hides small files. Percentiles expose them.

Exact recursive percentiles across 50 million files would mean keeping and sorting every file size for every ancestor directory. Instead, [`dir-metadata`](https://github.com/dentiny/dir-metadata) tracks each active directory's distribution with an [Apache DataSketches](https://datasketches.apache.org/) KLL sketch:

- Each sketch takes a few kilobytes of memory whether the directory holds a thousand files or ten million.
- Sketches merge bottom-up (`parent.merge(&child)`), so a single pass over the tree rolls up distributions for every ancestor at once.
- `P100` is always the exact maximum file size, intermediate percentiles are exact for small directories and tightly bounded for large ones, and empty directories never allocate a sketch (`Option<KllSketch<i64>>`).
- Sketches serialize cleanly to bytes and live right inside each cached row. When a single subdirectory changes, an incremental subtree scan refreshes only that subtree and re-merges sketches up its ancestor chain without rescanning untouched siblings.

## More than a file browser

### The UI

The web interface puts local/NFS directories and S3-compatible object-storage buckets behind one browser: cached roots, breadcrumb and path navigation, sorting by recursive size or timestamp, inline previews for multimodal and large text files (fetched in 64 KiB byte-range pages so opening a multi-gigabyte log doesn't freeze the tab), and one-click subtree refreshes.

![DuckDB FS Metadata locations view showing cached local directories and S3 prefixes with their total size and file count.](/assets/images/file-viewer/ui-locations.png)

*Cached roots across local POSIX trees and S3 prefixes, ready to open from one place.*

![Directory browser listing subdirectories with recursive Size, Created, Modified, file-count Attributes pills, and per-directory Refresh Subtree actions.](/assets/images/file-viewer/ui-browser.png)

*Directory listing sorted by recursive size: `fineweb-edu-parquet` holds 13.0 TiB in 14,820 files, while `token-cache-smallfiles` holds 36.2 GiB in 3,466,953 files.*

Clicking a directory's `Attributes` pill opens its breakdown: total size, file count, the five size-percentile cards and all four timestamps.

![Directory Attributes modal for token-cache-smallfiles showing 36.2 GiB across 3,466,953 files with P50 at 6.0 KiB, P75 at 12.0 KiB, P90 at 24.0 KiB, P99 at 64.0 KiB, and P100 at 512.0 KiB, plus directory and file modification timestamps.](/assets/images/file-viewer/ui-dir-attributes.png)

*A 36.2 GiB directory looks harmless in a size-only report. One click on `Attributes` shows that its median file is 6 KiB and 99% of its 3.46 million files are under 64 KiB.*

### SQL analytics and HTTP stats for agents and quota control

Because the cache is an ordinary DuckDB table (`_fs_metadata.dir_metadata` with an ART primary-key index on `path`), you can query the entire tree directly with SQL:

```sql
-- Spot small-file RPS hotspots across all indexed directories
SELECT path, stats.file_count, stats.size_bytes, stats.size_p50, stats.size_p99
FROM _fs_metadata.dir_metadata
WHERE stats.file_count >= 100000 AND stats.size_p50 < 65536
ORDER BY stats.file_count DESC;
```

For services, scripts and AI agents that don't embed DuckDB directly, the viewer exposes the same metadata index over stateless HTTP endpoints:

```bash
# Quick size lookup for a file or directory
GET /api/size?uri=s3://training-lake/raw-events&region=us-east-1

# Full cached stats: size, file_count, timestamps and P50-P100 percentiles
GET /api/cached-directory-stats?uri=/mnt/ml-storage/datasets/token-cache-smallfiles&region=us-east-1
```

Responses come straight out of the DuckDB snapshot in milliseconds:

```json
{
  "uri": "/mnt/ml-storage/datasets/token-cache-smallfiles",
  "region": "us-east-1",
  "stats": {
    "size": 38912480192,
    "file_count": 3466953,
    "created_at": "2026-06-15T04:20:00+00:00",
    "modified_at": "2026-12-19T06:05:33+00:00",
    "oldest_file_modified_at": "2026-06-15T04:21:05+00:00",
    "latest_file_modified_at": "2026-12-19T06:05:31+00:00",
    "size_percentiles": { "p50": 6144, "p75": 12288, "p90": 24576, "p99": 65536, "p100": 524288 }
  }
}
```

That supports two things we couldn't do cleanly before:

- **Automated size and small-file governance.** A scheduled job polls `/api/cached-directory-stats` for every team and user directory, tracks growth, enforces quotas and flags small-file regressions (`P50 < 1 MiB` and `file_count > 100k`) without touching NFS or listing S3.
- **Agents that check before acting.** Before an AI agent copies, converts or trains on a path, it can ask `/api/cached-directory-stats` whether that prefix is 500 MiB or 40 TiB and whether it holds 50 shards or three million tiny files.

## One bucket, no database to run

Each storage domain (a regional NFS mount, or a group of buckets) is indexed either on a schedule (a Kubernetes CronJob running every 12 hours for busy shared filesystems or daily for large object-storage buckets) or as a one-shot triggered run: kicked off from the UI (**Populate Cache** / **Refresh Subtree**), from SQL via `fs_populate_cache`, or at the end of a data pipeline to refresh just the prefix it wrote.

The indexer writes a native DuckDB database straight into an object-storage bucket using [`duckdb_object_storage`](/posts/duckdb-on-object-storage/) (built on [SlateDB](https://slatedb.io/) and [Apache OpenDAL](https://opendal.apache.org/)). Viewer pods use [`duckdb-session-wrapper`](https://github.com/dentiny/duckdb-session-wrapper)'s `SnapshotReader` to attach the same database read-only and reopen it every 30 minutes to pick up new publishes.

> The only thing to operate is a bucket.

The indexer is the only writer. Viewer pods are completely stateless and read-only, so a pod in Europe can attach a snapshot published in US-East directly from the bucket, with DuckDB's ART primary-key index working the same way it does on local disk.

### Why a database instead of file attributes?

A fair question is why store directory stats in an external database at all instead of writing them back onto each directory as extended file attributes (`xattr`), similar to how CephFS exposes `ceph.dir.rbytes`.

We skipped extended attributes so the design stays general purpose:

- **NFS version support.** Extended attributes only landed in NFSv4.2 ([RFC 8276](https://www.rfc-editor.org/rfc/rfc8276)). Managed cloud NFS services frequently still run NFSv3 or NFSv4.0/4.1 without `xattr` support.
- **Object storage has no directory objects.** S3 prefixes aren't real objects, so there's no directory inode to attach attributes to.
- **Read-only indexing and queryability.** Storing stats in DuckDB means the scanner only needs read-only access to the underlying storage and never mutates directory metadata on every run. It also gives one uniform index across NFSv3, NFSv4 and S3, where you can query across the whole tree (top largest directories, small-file audits) instead of issuing `getxattr` one directory at a time.

## Making the scan fast

Getting a prototype working on a small folder took a day. Getting it to finish reliably on 50-million-file trees took work across [`dir-metadata`](https://github.com/dentiny/dir-metadata) and the indexer around it.

![Three pillars of dir-metadata scan performance: (1) NodeSlab bottom-up streaming releases completed subtrees and merges KLL sketches immediately; (2) S3 adaptive multi-level prefix sharding splits skewed prefixes up to 3 levels deep for parallel ShardStreams; (3) NFS incremental reuse skips readdir on unchanged mtime using a 16-bit hash-prefix indexed flat file and a dedicated NFS worker pool.](/assets/images/file-viewer/dir-metadata-streaming.svg)

*Scanning fast meant solving three different problems: memory on huge trees, skewed S3 prefixes, and NFS metadata round trips.*

### Freeing the tree as it finishes

Early versions of `dir-metadata` returned a `HashMap<String, DirMetadata>` for the whole tree. At 50 million paths, holding every directory node, path string and sketch in RAM at once runs out of memory long before the scan finishes.

`scan_stream` keeps only *in-flight* ancestor directories in a flat arena (`NodeSlab<T>`), each with a `remaining_children` counter. When a directory's last child finishes, its metadata and KLL sketch merge into its parent, the directory is emitted straight to the sink, and its slot goes back on the free list. Peak memory drops from `O(total directories)` to `O(active tree depth × concurrency)`.

Cutting redundant allocations mattered just as much. Avoiding eager `PathBuf`, `DirNode` and `DirMetadata` clones on the hot path shaved significant CPU and heap churn when every extra allocation repeats tens of millions of times.

### Splitting skewed S3 buckets

`ListObjectsV2` paginates sequentially behind a continuation token. A single listing stream tops out quickly no matter how many cores you give the pod.

Our first pass shallow-listed depth-1 prefixes under the root and opened one streaming `ShardStream` per prefix. That worked when keys were spread evenly across top-level folders, and fell apart on skewed buckets where 80% of objects lived under two prefixes: 62 out of 64 concurrency slots sat idle behind one cursor.

`dir-metadata` now uses **adaptive multi-level prefix sharding** in `ListingMode::Flat` (with an opt-in `ListingMode::Hierarchical` worker pool for extreme trees):

- Whenever active plus pending shards drop below `4 × max_concurrent_lists`, the discovery loop expands prefixes up to 3 levels deep inside the same async loop, bounded by a small discovery budget.
- Leaf prefixes discovered during expansion emit immediately without opening a `ShardStream`.
- Each `ShardStream` records its `base_depth` and maintains a small stack of open prefixes in lexicographical order, so a 10-million-object shard still emits completed subdirectories bottom-up in `O(depth)` memory with zero `DirMetadata` clones.

### Reusing unchanged NFS directories

On shared NFS, most directories don't change between two 12-hour scans. `scan_stream_with_listings` checks each directory's `mtime`: if it matches the previous run, the scanner reuses the cached direct listing (its files and child directory names) instead of issuing a `readdir` plus a `stat` for every file inside. An unchanged directory drops from `1 + N` NFS RPCs to a single `stat()`.

### Replacing SQL lookups with a flat file

Once incremental reuse was wired up, profiling turned up a surprise: **looking up cached listings was now the bottleneck.** Querying DuckDB with SQL once per directory meant millions of tiny SQL queries during a scan.

We replaced per-directory SQL lookups with a local indexed flat file:

- At startup, the indexer streams the previous snapshot out of DuckDB in Arrow chunks (`stmt.stream_arrow`), encodes records straight from borrowed Arrow column slices without per-row `String` or `Vec<u8>` allocations, and closes DuckDB *before* sorting the index so the two don't compete for memory.
- Lookups go through a **16-bit hash-prefix bucket table** (65,536 fixed buckets), narrowing binary search on a 50M-entry index to a tiny slice.
- Blocking POSIX `stat` and `readdir` calls moved off Tokio's shared `spawn_blocking` pool onto a dedicated NFS worker pool, with NFS mounted at `nconnect=16` so metadata RPCs neither starve async tasks nor sit behind a single TCP stream.

## Writing 50 million rows without running out of memory

Writing the scan into a DuckDB database with `PRIMARY KEY (path)` had its own failure modes:

- **Checkpoint OOMs and remote write amplification.** Pushing tens of millions of rows into a remote `duckdb_objfs://` database via SQL upserts and periodic remote checkpoints blew past 16 GiB memory limits while building the ART index and generated heavy compaction churn on S3.
- **Arrow appender ingestion.** Switching from row-by-row SQL inserts to [`duckdb-session-wrapper`](https://github.com/dentiny/duckdb-session-wrapper)'s `ArrowAppender` (building Arrow `STRUCT` batches via `serde_arrow` and explicitly flushing) cut serialization and CPU overhead substantially.
- **Stage locally, replace atomically.** Instead of mutating the live bucket snapshot throughout a long scan, the indexer stages batches into a local DuckDB database and atomically replaces the snapshot in object storage when the scan completes. Readers never see partial churn, and a failed job leaves the previous snapshot intact.

## Making the viewer feel instant

Having the index in S3 solves the scan problem, not interactive latency. Opening a directory in the browser still has to feel fast, even when the viewer pod is on another continent from the bucket.

### Four keys beat two hundred and fifty-six

When a directory has 100 subdirectories, the obvious lookup is one batched query:

```sql
SELECT path, stats FROM dir_metadata WHERE path IN (?1, ?2, ..., ?100);
```

In practice that query took seconds and read far more remote blocks than 100 rows should ever touch.

The query plan explained why. DuckDB's optimizer rewrites an `IN` clause once the expression count (column plus literals) reaches `IN_CLAUSE_REWRITE_THRESHOLD = 6`. At 5 or more keys, DuckDB turns `IN` into a `MARK HASH_JOIN`. That stops `FilterPushdown` from pushing the keys into the ART primary-key index (`ARTScanType::BATCH_EQUALITY`), falling back to a wide range scan or a full table scan.

![Before: a 256-key IN clause crosses DuckDB's IN_CLAUSE_REWRITE_THRESHOLD (6), rewriting to a MARK HASH_JOIN and triggering a wide range or full table scan over remote SSTs. After: chunking into 4-key IN queries stays below the threshold, pushing straight into ARTScanType::BATCH_EQUALITY point lookups.](/assets/images/file-viewer/duckdb-art-in-chunks.svg)

*Smaller queries were much faster: 4-key `IN` chunks stayed below DuckDB's rewrite threshold and kept every lookup on the ART index.*

Splitting lookups into **4-key `IN` chunks** and pipelining up to 8 chunks across a `ConnectionPool` brought latency from seconds down to milliseconds.

### Show the rows first, fill the stats later

Even with fast DuckDB point lookups, the original request path blocked in two places:

1. `POST /api/connect` probed access by calling a 1-row `list()`, which opened DuckDB and fetched stats for a directory whose result was immediately discarded.
2. `GET /api/entries` waited for DuckDB metadata on every subdirectory before returning a single row. Open a folder with 500 children and the user stared at a spinner, even though only 15 rows fit on screen.

> Never block directory listing on metadata.

![Timeline comparison: before, POST /connect opened DuckDB and GET /entries blocked on all N subdirectories before first paint; after, probe() skips DuckDB, GET /entries?include_stats=false paints the interactive table immediately, and POST /dir-stats streams visible rows in 8-directory batches with LRU hits and IntersectionObserver scroll loading.](/assets/images/file-viewer/async-ui-waterfall.svg)

*Decoupling listing from stats turned opening a directory from a multi-second wait into an immediate render.*

The read path is now split in two:

- `POST /api/connect` calls a lightweight `probe()` that checks storage access without opening DuckDB.
- `GET /api/entries?include_stats=false` returns the raw directory listing immediately along with a `has_stats` flag. The browser renders the clickable table right away.
- The frontend then fetches metadata asynchronously through `POST /api/dir-stats` in **8-directory batches (up to 2 concurrent)** for rows inside or near the viewport (`rootMargin: 400px`). Cells show `…` while in flight and fill in as each batch returns. Scrolling triggers more batches; sorting by `Size` fetches the rest in 64-directory batches; navigating away aborts in-flight requests via `AbortController`.

### Two caches in front of S3

When a viewer pod in Europe reads a snapshot in US-East, every cold S3 round trip costs ~150 ms. Two layers of caching keep repeated reads off the WAN:

- **A 100k-entry in-memory TTL LRU cache** inside the viewer, with TTL matched to the 30-minute snapshot refresh interval. The reader separates genuine missing keys from transient DuckDB errors so a brief S3 hiccup never poisons the cache.
- **A 2 GiB persistent local disk SST cache** inside `duckdb_object_storage`, isolated per snapshot under a local cache directory. Once hot ART index and data blocks land on disk, even LRU misses stay local.

### Two bugs that survived until launch day

After all the Rust, Arrow and DuckDB work, two small frontend bugs almost hid the feature on rollout day:

- **`IntersectionObserver` on `<tr>` elements.** We first put `data-dir-path` on `<tr>` rows inside a `border-collapse: separate` table. In WebKit/Safari, `IntersectionObserver` doesn't reliably fire for `display: table-row` elements, so directories opened instantly while every `Size` stayed `—`. Moving `data-dir-path` onto the inner flex `<span class="entry-name">` and synchronously enqueuing initially visible rows with `getBoundingClientRect()` on mount fixed it.
- **A leftover `hidden={isObjectStorage}` attribute.** Directory attributes were built for NFS first, and the `Attributes` column still had `hidden={isObjectStorage}` on its header and cells. Even after the backend returned full KLL percentiles and timestamps for object storage, the UI quietly hid the whole column.

## What it costs

- **Metadata is eventually fresh, not live.** Stats lag behind writes until the next scheduled or triggered scan, plus up to 30 minutes before a viewer pod reopens the latest snapshot.
- **NFS `mtime` reuse misses in-place rewrites.** POSIX updates a directory's `mtime` when entries are added, removed or renamed, not when an existing file is overwritten in place. If files aren't write-once, you need to skip caching recently modified directories and run periodic full scans.
- **Percentiles are approximate except `P100`.** KLL sketches keep memory constant at the cost of a small bounded rank error on `P50`–`P99`; `P100` is always exact.
- **Cold cross-region starts still pay for the first fetch.** Until the local SST cache warms up after a pod restart, the first lookup on a fresh pod pays remote S3 latency.
- **4-key `IN` chunks mean more SQL statements.** Splitting a 200-key lookup into 50 tiny statements adds a bit of prepare/dispatch overhead, which is still far cheaper than one table scan over S3.

## Try it

If you want to run this yourself, against a local `.duckdb` file or a shared database in S3 via `duckdb_object_storage`, the whole workflow is packaged in [`duckdb_filesystem_metadata`](https://github.com/dentiny/duckdb_filesystem_metadata):

```sql
INSTALL duck_schema FROM community;
LOAD duck_schema;
LOAD filesystem_metadata;

-- Index a local directory tree or an S3 prefix (credentials come from CREATE SECRET)
SELECT * FROM fs_populate_cache('/mnt/ml-storage/datasets');

-- Or incrementally refresh one changed subdirectory and cascade updates up to the root
SELECT * FROM fs_populate_cache(
    '/mnt/ml-storage/datasets',
    target_dir := '/mnt/ml-storage/datasets/token-cache-smallfiles'
);

-- Query cached recursive metadata with SQL
SELECT name, kind, size_bytes, file_count, size_p50, modified_at
FROM fs_list('/mnt/ml-storage/datasets')
ORDER BY size_bytes DESC NULLS LAST;

-- Start the embedded Web UI on a free local port
SELECT * FROM fs_ui_start();
```

## The pieces

All the building blocks behind this setup are open source:

- [`duckdb_filesystem_metadata`](https://github.com/dentiny/duckdb_filesystem_metadata): DuckDB extension tying scanning, versioned metadata storage, incremental subtree refreshes, SQL queries and the embedded Web UI together.
- [`dir-metadata`](https://github.com/dentiny/dir-metadata): streaming recursive scanner for local filesystems and object storage, with KLL file-size sketches, adaptive S3 prefix sharding and incremental `mtime` caching.
- [`duckdb_object_storage`](https://github.com/dentiny/duckdb-object-storage): native DuckDB databases stored directly in object storage (see the [architecture post](/posts/duckdb-on-object-storage/)).
- [`duckdb-session-wrapper`](https://github.com/dentiny/duckdb-session-wrapper): Rust connection lifecycle, pooling, `SnapshotReader` and Arrow `RecordBatch` ingestion for DuckDB.
- [`duck_schema`](https://github.com/dentiny/duckdb_schema_management): versioned DuckDB schema migrations used by `filesystem_metadata`.
