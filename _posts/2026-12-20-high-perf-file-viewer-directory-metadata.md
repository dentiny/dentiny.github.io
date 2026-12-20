---
title: "How to Build a High-Performance File Viewer for Directory Metadata"
date: 2026-12-20 00:00:00 -0800
description: "Directories on NFS and S3 do not carry recursive size, file count, or size distributions. Here is how we built a unified, fast file viewer and HTTP metadata service backed by a native DuckDB snapshot in object storage—and the scan, indexing, and serving bottlenecks we hit along the way."
tags: [DuckDB, Object Storage, Rust, Systems]
---

**Filesystems and object stores know almost everything about individual files, and almost nothing about directories. Ask POSIX for `stat()` on a directory and you get 4 KiB; ask S3 and directories do not even exist—only key prefixes. Here is how we built a high-performance file viewer and HTTP metadata service that gives instant recursive size, file count, file-size percentiles, and timestamps across tens of millions of files, with nothing to operate except a single DuckDB database in object storage.**

<!--more-->

![Write path: scheduled indexer jobs run dir-metadata against shared NFS and S3-compatible buckets, writing native DuckDB snapshots into one object-storage bucket via duckdb_object_storage. Read path: stateless file viewer pods serve the web UI, dataset viewer deep-links, and HTTP APIs for agents and quota control, backed by a 100k-entry in-memory LRU cache, pooled 4-key IN queries, and a 2 GiB local disk SST cache.](/assets/images/file-viewer/architecture.svg)

*One writer (scheduled indexer jobs), any number of stateless read-only readers, and a single object-storage bucket as the only shared state.*

**In brief**

- **Metadata that answers real operational questions.** Every directory exposes recursive `size`, `file_count`, file-size distribution percentiles (`P50`–`P100` via Apache DataSketches KLL sketches), and four timestamps—enough to enforce team/user storage quotas, catch small-file storms, and find stale data.
- **More than a directory browser.** The viewer previews multimodal files inline, detects structured datasets such as `.lance` directories for one-click handoff to a dedicated dataset viewer, and exposes stateless HTTP endpoints so AI agents and quota scripts can query directory stats in milliseconds.
- **Zero database infrastructure.** Metadata snapshots live as native DuckDB databases inside object storage through [`duckdb_object_storage`](/posts/duckdb-on-object-storage/) and [`duckdb-session-wrapper`](https://github.com/dentiny/duckdb-session-wrapper). There is no Postgres, no metastore service, and no cross-region replication pipeline to run.
- **Engineered end to end for 50M+ files.** Making this fast took work at every layer: bounded-memory bottom-up tree streaming and adaptive S3 prefix sharding in [`dir-metadata`](https://github.com/dentiny/dir-metadata), incremental NFS listing reuse backed by a 16-bit hash-prefix flat file, Arrow `RecordBatch` staging, 4-key `IN` chunks to hit DuckDB's ART index, local disk SST caching, and viewport-driven async UI loading.

---

## Why directories need a metadata service

Anyone managing shared storage for data or ML workloads eventually hits the same wall. Data lives across multiple shared NFS mounts and S3-compatible object-storage buckets, and every week the same three questions show up:

1. **Who is using the space?** Shared NFS is at 90% capacity. You need a breakdown by team and by individual directory to enforce size-based quotas—without waiting three hours for `du -sh` to hammer the metadata server.
2. **Why is our data loader suddenly slow?** A dataset directory is 110 GiB—nothing unusual on paper—until you discover someone wrote 2.4 million 20 KiB files into it. Small files destroy both POSIX metadata throughput and S3 request efficiency, yet total directory size completely hides them.
3. **What is safe to archive or delete?** Storage accumulates old checkpoints and abandoned experiments. Knowing when the *newest* and *oldest* file inside a subtree was modified turns cleanup from guesswork into a straightforward audit.

Neither storage backend answers these questions natively. POSIX `stat()` on a directory reports only the inode's own block allocation, and `mtime` only changes when direct children are added or removed—not when files deeper in the tree change. Object storage is even sparser: `ListObjectsV2` with a `/` delimiter returns `CommonPrefixes` with no size, no count, and no `LastModified` timestamp at all.

Running ad-hoc recursive scans on demand does not scale. What you actually want is a **precomputed, periodically refreshed metadata index** paired with a fast browser and a clean HTTP API.

---

## What metadata we compute—and why each field earns its keep

Every indexed directory carries a compact record with three groups of fields:

| Metadata | What it answers | Why it matters in practice |
| --- | --- | --- |
| **`size`** (recursive bytes) | How much space does this subtree consume? | Drives team-level and per-user storage attribution, budget alerts, and automated size-based quota control. |
| **`file_count` + `P50 / P75 / P90 / P99 / P100`** | Are we storing healthy shards or millions of tiny files? | Catches the small-file problem immediately. Total size alone cannot distinguish 200 × 512 MiB files from 2,000,000 × 50 KiB files. |
| **`created_at`, `modified_at`, `oldest_file_modified_at`, `latest_file_modified_at`** | When was this subtree active? | Separates live datasets from cold checkpoints that have not been touched in months. |

Computing exact recursive percentiles across tens of millions of files would require sorting every file size in every ancestor directory—completely impractical in memory. Instead, [`dir-metadata`](https://github.com/dentiny/dir-metadata) maintains an internal [Apache DataSketches](https://datasketches.apache.org/) **KLL sketch** per active directory:

- Each sketch uses only a few kilobytes of memory regardless of whether the directory contains 1,000 files or 10 million.
- Sketches are **associative and mergeable**: when a child directory finishes scanning, its sketch merges straight into its parent (`parent.merge(&child)`), rolling up distributions across arbitrarily deep trees in a single pass.
- `P100` is always the exact maximum file size, intermediate quantiles (`P50`, `P75`, `P90`, `P99`) are exact for small directories and tightly bounded for huge ones, and the sketch is lazily allocated (`Option<KllSketch<i64>>`) so empty directories pay zero heap overhead.
- Sketches are serializable to bytes, which makes it possible to persist and reuse them across incremental scans.

---

## Beyond a table: UI, dataset visualization, and HTTP APIs

### The File Viewer UI

The web interface provides one consistent view over both multi-region NFS mounts and object-storage buckets—complete with editable path bars, shareable deep links, sorting, and inline previews for images, video, audio, PDFs, and large text files (fetched in 64 KiB byte-range pages so opening a multi-gigabyte log never stalls the browser).

Clicking any directory's `Attributes` pill opens a detail modal with its total size, file count, KLL size-distribution cards, and all four timestamps.

![Mockup of the File Viewer UI showing a directory listing with Size, Modified, Attributes file-count pills, a one-click Lance Viewer link, and the Directory Attributes modal highlighting a 2.4-million-file small-file anomaly where P50 is 18 KiB and P90 is 62 KiB.](/assets/images/file-viewer/ui-overview.svg)

*A 112 GiB directory looks harmless in a size-only report. One click on `Attributes` immediately surfaces that 90% of its 2.4 million files are under 64 KiB.*

### Special dataset visualization

Raw directory browsing is only half the workflow when a bucket stores structured ML datasets. A columnar table format like [Lance](https://lancedb.github.io/lance/) stores each dataset as a `.lance` directory containing manifests, data fragments, and index files—useful on disk, opaque as raw filenames.

When the viewer encounters a `.lance` directory (or when someone opens a deep link pointing *inside* a `.lance` subpath), it automatically resolves the enclosing dataset root and surfaces a one-click **Open in Lance Viewer** button that hands the URI and region straight to a dedicated dataset viewer, with links back to the file browser when you need to inspect raw fragments or sizes. The file viewer stays a general-purpose storage browser while still acting as a natural launchpad for format-aware tools.

### HTTP stats for agents and quota control

A UI is great for humans, but automation should not have to scrape HTML or run `du` inside a cluster pod. The viewer exposes the same metadata index over lightweight, stateless HTTP endpoints:

```bash
# Quick size check for a file or directory (used by quota checks and CLI tools)
GET /api/size?uri=s3://datasets/pretrain/raw-web-shards&region=us-east-1

# Full cached directory stats: size, file_count, timestamps, and P50-P100 percentiles
GET /api/cached-directory-stats?uri=/mnt/shared/team-a/checkpoints&region=us-east-1
```

A response returns in milliseconds directly from the cached DuckDB snapshot:

```json
{
  "uri": "s3://datasets/pretrain/raw-web-shards",
  "region": "us-east-1",
  "stats": {
    "size": 120688574464,
    "file_count": 2418920,
    "created_at": "2026-09-02T14:11:00+00:00",
    "modified_at": "2026-12-19T03:45:00+00:00",
    "oldest_file_modified_at": "2026-09-02T14:11:00+00:00",
    "latest_file_modified_at": "2026-12-19T03:45:00+00:00",
    "size_percentiles": { "p50": 18432, "p75": 34816, "p90": 63488, "p99": 245760, "p100": 14680064 }
  }
}
```

This unlocks two high-leverage workflows with almost zero extra code:

- **Size-based governance and quota control.** A scheduled audit script can poll `/api/cached-directory-stats` for every team or user directory, track week-over-week growth, flag directories violating small-file thresholds (`P50 < 1 MiB` and `file_count > 100k`), and alert owners before a shared filesystem fills up.
- **AI agents inspecting storage safely.** Before an agent kicks off a data conversion, copy, or training run, it can call `/api/cached-directory-stats` to verify whether a directory is 500 MiB or 40 TiB, how many shards it holds, and whether it needs compaction first—without ever issuing an expensive recursive listing.

---

## How metadata is updated: CronJobs + DuckDB in object storage

Keeping directory metadata fresh does not require a running database cluster. Each storage domain (an NFS mount per region, or a set of object-storage buckets) is indexed by a scheduled **Kubernetes CronJob** (every 12 hours for busy shared filesystems, daily for large object-storage buckets).

Each CronJob writes a single **native DuckDB database** directly into an object-storage bucket using [`duckdb_object_storage`](/posts/duckdb-on-object-storage/) (built on [SlateDB](https://slatedb.io/) and [Apache OpenDAL](https://opendal.apache.org/)). On the serving side, stateless viewer pods use [`duckdb-session-wrapper`](https://github.com/dentiny/duckdb-session-wrapper)'s `SnapshotReader` to attach the same database read-only and reopen it every 30 minutes to pick up new checkpoints.

The operational payoff is huge:

- **One writer, many readers, never torn.** Readers only ever see committed snapshots.
- **Stateless compute everywhere.** A viewer pod running in Europe can attach a snapshot published in US-East directly from the bucket—no ETL jobs copying SQLite files around, no Postgres replicas to fail over.
- **A real database on the read path.** DuckDB's Adaptive Radix Tree (ART) primary-key index and structured columns work identically to local disk.

---

## Engineering deep dive: the bottlenecks we hit and how we fixed them

The first prototype worked on small test directories and immediately fell apart on production trees with tens of millions of files and cross-region readers. Below are the most important performance lessons across the three stages of the pipeline: **scanning**, **indexing**, and **serving**.

---

### Act 1: Scanning tens of millions of files fast—and in bounded memory

All scanning logic lives in our open-source Rust crate [`dir-metadata`](https://github.com/dentiny/dir-metadata). Early versions collected the entire tree into a `HashMap<String, DirMetadata>` before returning. At 50 million paths, holding every directory node, path string, and sketch in RAM simultaneously blows past container memory limits long before the scan finishes.

![Three pillars of dir-metadata scan performance: (1) NodeSlab bottom-up streaming releases completed subtrees and merges KLL sketches immediately; (2) S3 adaptive multi-level prefix sharding splits skewed prefixes up to 3 levels deep for parallel ShardStreams; (3) NFS incremental reuse skips readdir on unchanged mtime using a 16-bit hash-prefix indexed flat file and a dedicated NFS worker pool.](/assets/images/file-viewer/dir-metadata-streaming.svg)

*Making scans scale meant attacking memory, S3 listing parallelism, and NFS metadata round-trips separately.*

#### 1. Bottom-up streaming release (`NodeSlab`) and allocation discipline

In `dir-metadata`, `scan_stream` stores only *in-flight* ancestor directories inside a flat arena (`NodeSlab<T>`) with a `remaining_children` reference count. The moment a directory's last child finishes:

1. Its `DirMetadata` (including its KLL sketch) merges into its parent slot in the slab.
2. The completed directory is emitted immediately to the downstream sink.
3. Its slot is returned to the slab's free list.

Peak memory drops from `O(total directories)` to `O(active tree depth × concurrency)`. We also eliminated eager `PathBuf`, `DirNode`, and `DirMetadata` clones on hot scan paths—at 50 million entries, even one redundant allocation per file shows up clearly in CPU and heap profiles.

#### 2. Adaptive multi-level prefix sharding on object storage

Object storage listing has a classic trap: `ListObjectsV2` is paginated sequentially via a continuation token. A single flat listing stream caps out around a few thousand keys per second, regardless of how many cores the indexer pod has.

Our first parallelization shallow-listed depth-1 prefixes under the root and opened one streaming `ShardStream` per prefix. That worked on wide buckets, but failed badly on **skewed buckets** where 80% of objects live under two top-level prefixes—62 of 64 concurrency slots sat idle waiting on one sequential cursor.

`dir-metadata` now solves this with **adaptive multi-level prefix sharding** inside `ListingMode::Flat` (alongside an explicit `ListingMode::Hierarchical` worker-pool mode for extreme cases):

- Whenever `active + pending` shards fall below `4 × max_concurrent_lists`, the discovery loop adaptively expands prefixes up to 3 levels deep (bounded by a small discovery budget).
- Leaf prefixes discovered during expansion emit immediately without ever opening a `ShardStream`.
- Each `ShardStream` tracks its `base_depth` and maintains a tiny depth stack of open prefixes in lexicographical order—meaning even a 10-million-object shard emits completed subdirectories bottom-up in `O(depth)` memory with zero extra `DirMetadata` clones.

#### 3. Incremental NFS scans—and replacing per-directory SQL with a flat-file hash index

On large shared NFS trees, most directories do not change between two 12-hour runs. `dir-metadata`'s `scan_stream_with_listings` checks each directory's `mtime`: if it matches the previous scan, the scanner reuses the cached direct listing (direct files and child directory names) instead of issuing a `readdir` plus a `stat` for every file inside. An unchanged directory drops from `1 + N` NFS RPCs to a single `stat()`.

Then we hit a surprise in profiling: **looking up cached listings became the new bottleneck.** Querying DuckDB with SQL once per directory meant millions of tiny SQL round-trips during a single scan.

We ripped out per-directory SQL lookups and replaced them with a **compact local indexed flat file**:

- At startup, the indexer streams the previous snapshot out of DuckDB in Arrow chunks (`stmt.stream_arrow`), writes records directly from borrowed Arrow column slices without per-row `String` or `Vec<u8>` allocations, and closes DuckDB *before* sorting the index so the two never compete for RAM.
- Lookups go through a **16-bit hash-prefix bucket table** (65,536 fixed buckets), narrowing binary search on a 50M-entry index to a tiny slice—microsecond lookups with negligible memory overhead.
- Finally, we moved blocking POSIX `stat`/`readdir` calls off Tokio's shared `spawn_blocking` pool onto a **dedicated NFS worker pool** and mounted NFS with `nconnect=16`, stopping slow metadata RPCs from starving async tasks and saturating network links.

---

### Act 2: Writing 50 million rows into DuckDB-on-S3 without OOMing

Scanning fast is only half of the CronJob; publishing 50 million rows into a DuckDB snapshot with an ART primary-key index (`PRIMARY KEY (path)`) brought its own set of surprises:

- **50M-row checkpoint OOMs and WAL amplification.** Early versions pushed rows into the remote `duckdb_objfs://` database incrementally via SQL `INSERT` / upsert statements and periodic remote checkpoints. On massive trees, building and checkpointing the ART index remotely blew past 16 GiB memory limits and created heavy write amplification against object storage.
- **Native Arrow `RecordBatch` ingestion.** Switching from row-by-row SQL inserts to [`duckdb-session-wrapper`](https://github.com/dentiny/duckdb-session-wrapper)'s `ArrowAppender` (building Arrow `STRUCT` batches directly with `serde_arrow` and explicitly flushing) cut CPU and serialization overhead dramatically.
- **Stage locally, replace atomically.** Instead of mutating the live object-storage snapshot continuously during a multi-hour scan, the indexer now stages scan batches into a local DuckDB file and **atomically publishes the completed snapshot** to object storage at the end. Readers never pay for half-written compaction churn, and a failed or OOM-killed CronJob leaves the previous snapshot completely untouched.

---

### Act 3: Making the read path feel instant—even across regions

Once the index was in S3, the next challenge was interactive latency. Opening a directory in the browser should feel as snappy as a local file manager, even when the viewer pod sits in a different region from the snapshot bucket.

#### 1. The 4-key `IN` quirk that unlocked DuckDB's ART index

When a directory has 100 subdirectories, the obvious query is a single batched `IN` clause:

```sql
SELECT path, stats FROM dir_metadata WHERE path IN (?1, ?2, ..., ?100);
```

In our profiles, that query was **painfully slow**—seconds per page load, reading far more blocks from object storage than 100 rows should ever touch.

Checking the query plan revealed why: DuckDB's optimizer has an internal threshold (`IN_CLAUSE_REWRITE_THRESHOLD = 6`, counting the column expression plus literals). Once an `IN` list has 5 or more keys, DuckDB rewrites it into a **`MARK HASH_JOIN`**, which prevents `FilterPushdown` from using the ART primary-key index's batch equality scan (`ARTScanType::BATCH_EQUALITY`) and falls back to a wide range scan or full table scan!

![Before: a 256-key IN clause crosses DuckDB's IN_CLAUSE_REWRITE_THRESHOLD (6), rewriting to a MARK HASH_JOIN and triggering a wide range or full table scan over remote SSTs. After: chunking into 4-key IN queries stays below the threshold, pushing straight into ARTScanType::BATCH_EQUALITY point lookups.](/assets/images/file-viewer/duckdb-art-in-chunks.svg)

*Smaller queries were dramatically faster: 4-key `IN` chunks stayed under DuckDB's rewrite threshold and turned table scans back into ART index point lookups.*

Chunking lookups into **4-key `IN` batches** and pipelining up to 8 concurrent chunks across a `ConnectionPool` dropped lookup latency from seconds to milliseconds.

#### 2. Decoupling directory listing from metadata—and streaming by viewport

Even with fast DuckDB lookups, the original request flow had two structural bottlenecks:

1. `POST /api/connect` validated access by running a 1-row `list()`, which needlessly opened DuckDB and fetched stats for a directory whose result was immediately thrown away.
2. `GET /api/entries` waited for DuckDB metadata on *every* subdirectory before returning a single row. Open a directory with 500 subfolders and the user stared at a blank spinner—even though only 15 rows fit on screen.

![Timeline comparison: before, POST /connect opened DuckDB and GET /entries blocked on all N subdirectories before first paint; after, probe() skips DuckDB, GET /entries?include_stats=false paints the interactive table immediately, and POST /dir-stats streams visible rows in 8-directory batches with LRU hits and IntersectionObserver scroll loading.](/assets/images/file-viewer/async-ui-waterfall.svg)

*Decoupling listing from metadata turned opening a directory from a multi-second wait into an instant render.*

We split the contract cleanly:

- `POST /api/connect` runs a lightweight `probe()` that checks storage reachability without touching DuckDB.
- `GET /api/entries?include_stats=false` returns the raw directory listing immediately along with a `has_stats` flag. The browser paints the interactive table right away so users can navigate into a subfolder without waiting.
- Once rendered, the frontend requests metadata asynchronously via `POST /api/dir-stats` in **8-directory batches (up to 2 concurrent)** for rows currently inside or near the viewport (`rootMargin: 400px`), showing `…` placeholders that pop into formatted sizes and `Attributes` pills as each batch lands. Scrolling lazily loads more batches; clicking sort-by-`Size` fetches remaining rows in 64-directory batches; navigating away aborts all in-flight requests via `AbortController`.

#### 3. Two layers of caching for cross-region reads

To avoid paying object-storage round-trips on repeated navigation—especially when a viewer pod in one continent reads a snapshot stored in another—we layered two caches:

- **In-memory 100k-entry TTL LRU cache** inside the backend (with TTL matched to the 30-minute snapshot refresh interval). Importantly, the reader distinguishes *genuine missing keys* from *transient DuckDB errors* so a temporary S3 hiccup never poisons the cache.
- **Persistent 2 GiB local disk SST cache** inside `duckdb_object_storage` (isolated per snapshot under `/tmp/file-viewer-objfs-cache/{nfs,object-storage}`). Once hot ART index blocks and data blocks land on local disk, even cache misses in the LRU resolve without crossing the WAN.

#### 4. Two humbling frontend bugs on launch day

After all the Rust, Arrow, and DuckDB engineering, two tiny frontend bugs almost hid the entire feature on rollout day:

1. **`IntersectionObserver` on `<tr>` elements.** We initially attached `data-dir-path` directly to `<tr>` rows inside a `border-collapse: separate` table. In WebKit/Safari (and certain table layouts), `IntersectionObserver` does not reliably fire for `display: table-row` elements—so pages opened instantaneously while every `Size` cell stayed `—` forever! Moving `data-dir-path` onto the inner flex `<span class="entry-name">` and synchronously enqueuing initially visible rows via `getBoundingClientRect()` on mount fixed it permanently.
2. **A leftover `hidden={isObjectStorage}` attribute.** Because directory attributes were originally built for NFS first, the `Attributes` column still had `hidden={isObjectStorage}` wired into the JSX—quietly hiding the entire column on object storage even after the backend was returning full KLL percentiles and timestamps for every bucket.

Sometimes the hardest bug to spot is the one hiding behind an attribute you wrote two weeks earlier.

---

## Takeaways

Building a fast directory metadata viewer turned out to be a tour through almost every layer of systems engineering—from POSIX syscalls and S3 pagination to probabilistic data structures, query optimizer thresholds, and browser layout quirks. Four lessons stood out:

1. **Treat directory metadata as a read-optimized analytical view.** Decoupling periodic offline indexing from live browsing—and decoupling listing from stats in the UI—eliminates almost all contention on both NFS metadata servers and S3 APIs.
2. **Pick data structures that compose bottom-up.** Combining a `NodeSlab` streaming walker with mergeable KLL sketches turns a 50-million-file distribution problem into constant-memory single-pass arithmetic.
3. **Read the query plan, not just the SQL.** A single optimizer constant (`IN_CLAUSE_REWRITE_THRESHOLD = 6`) was the difference between millisecond ART index lookups and multi-second scans.
4. **Object storage is enough of a database layer.** Putting native DuckDB snapshots directly in a bucket via [`duckdb_object_storage`](/posts/duckdb-on-object-storage/) gave us multi-region sharing, atomic single-writer consistency, and stateless scaling—without running a single database server.

All three building blocks behind this architecture are open source:

- [`dir-metadata`](https://github.com/dentiny/dir-metadata) — streaming recursive scanner with KLL file-size sketches, adaptive S3 prefix sharding, and incremental `mtime` caching.
- [`duckdb_object_storage`](https://github.com/dentiny/duckdb-object-storage) — native DuckDB databases stored directly in object storage (see the [architecture post](/posts/duckdb-on-object-storage/)).
- [`duckdb-session-wrapper`](https://github.com/dentiny/duckdb-session-wrapper) — Rust session lifecycle, connection pooling, `SnapshotReader`, and Arrow `RecordBatch` ingestion for DuckDB.
