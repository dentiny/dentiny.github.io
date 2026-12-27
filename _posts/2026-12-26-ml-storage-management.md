---
title: "Who Owns These Bytes? Managing Storage for ML Workloads"
date: 2026-12-26 00:00:00 -0800
description: "How we split ML workloads between NFS and object storage, account for usage by user and team, and track the lifetime of a Lance dataset revision."
tags: [ML Infrastructure, Object Storage, NFS, DuckDB, Lance]
---

**TL;DR**

1. **Store all datasets, checkpoints and other large files in object storage.** Share data exclusively through object storage, regardless of file size. Reserve NFS for small files in personal development workspaces.
2. **Set a storage quota for every user and every team.** Track usage at both levels so users and teams can see how much space they have left.

<!--more-->

**Imagine getting an alert that your team is out of space. You find a directory called `checkpoints/old/`, owned by `root`, last modified six months ago. Would you delete it?**

I'd start by asking who wrote it, which run it belongs to, and whether anyone still needs it to resume training. Six months after the run, the person who named the directory `old` might have trouble answering all three.

## Why we stopped putting everything on NFS

A shared mount works well for editing code and running scripts. Once we started storing datasets and checkpoints there too, we ran into six problems.

- **Custom file attributes vary across mounts.** Suppose we want to tag a directory with `user.team=vision` so a quota scanner knows which team to charge. [NFSv3](https://www.rfc-editor.org/rfc/rfc1813.html#section-2.3) has no standard operation for reading or writing custom attributes. [NFSv4](https://www.rfc-editor.org/rfc/rfc7530.html#section-5.3) defines named attributes, and [RFC 8276](https://www.rfc-editor.org/rfc/rfc8276.html) adds optional support for extended attributes (xattrs) like `user.team`. Even on a v4 mount, both the client and server need to support xattrs. That's why we can't rely on a custom tag alone to assign storage usage to a team.
- **Shared container identities make NFS permissions hard to enforce.** Suppose Alice should be able to write to her workspace and Bob should have no access to it. With `AUTH_SYS`, the NFS server checks the UID and group IDs sent by the client. It doesn't know who submitted the Kubernetes job. If both jobs use an image that runs as root and neither overrides the user in its [security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/), both send UID 0. [Root squashing](https://man7.org/linux/man-pages/man5/exports.5.html) maps that UID to an anonymous user. If the jobs also share the same group IDs, ordinary Unix permissions give them identical access. Granting Alice's job write access grants it to Bob's job too.
- **Links complicate cleanup and quota accounting.** Deleting `runs/42/model` breaks a symlink like `latest` that points to it. A hard link like `archive/best` still gives you access to the [same file](https://man7.org/linux/man-pages/man2/unlink.2.html), so deleting the original path frees no space. If different teams own the two directories, scanning them separately can charge both teams for the same bytes.
- **Deep directory trees can slow down both file access and directory listings.** Before opening a file or listing its parent directory, the client [resolves the path](https://man7.org/linux/man-pages/man7/path_resolution.7.html) one component at a time, looking up each name in the preceding directory. When the [NFS lookup cache](https://man7.org/linux/man-pages/man5/nfs.5.html) is cold, those lookups can require extra requests to the server. A recursive listing also has to read every intermediate directory, even if each contains only one subdirectory.
- **The management features we need vary by vendor.** A volume dashboard might tell us how full a mount is. We also want a breakdown by owner, a history of which directories grew, alerts before a quota is exhausted, lifecycle rules and automatic tiering. Even a provider that offers tiering can't tell us which checkpoint a training run needs for recovery.
- **Cache cleanup can delay pod startup or shutdown.** The tricky part was what happened between jobs, even when the previous job had only read data. The [NFS mount options](https://man7.org/linux/man-pages/man5/nfs.5.html) we tried moved the cost around.
  - **Per node.** Pods on the same node reused a cache for the same export. When the last pod unmounted it, a new pod trying to mount that export could stall while the kernel tore down the old cache. Keeping a mount open on each node avoids that teardown between jobs.
  - **Per pod.** With a separate mount per pod, `nosharecache` let the next pod start without waiting. The departing pod could still spend a long time in `Terminating` while the kernel freed directory entries, inodes and clean data pages. There didn't have to be a single dirty page to flush.
  - **No data cache.** Bypassing the client data cache would mean fetching the same bytes over the network on each pass unless the application buffered them. That might be fine for a one-pass scan, but it gets expensive when workers revisit the same shards.

For training data, we'd rather read directly from object storage and let the data loader decide what to keep. For example, it can cache a small index across epochs and prefetch the next few batches into a bounded buffer. Once it consumes a batch, it can reuse that memory immediately. A one-pass scan of a large shard then leaves room for the index we'll need again.

Moving large artifacts to object storage gives us a place to apply lifecycle rules by prefix. It also makes it very easy to leave a few terabytes under a forgotten prefix. We needed a way to find those bytes on both backends.

## Start with a directory index

In [Building a Fast File Viewer for Directory Metadata](/posts/high-perf-file-viewer-directory-metadata/), I covered the scanner and the read path in detail. The part that matters for quotas is that we can look up a team's usage without walking its entire tree every time someone starts a job.

```text
NFS directory walk ──┐
                     ├── dir-metadata ── DuckDB snapshot in object storage
S3 prefix listing ───┘                         │
                                               ▼
                                        metadata service
                                         /            \
                                  file viewer      quota checks
```

A scheduled scan walks the configured roots. As each subtree finishes, [`dir-metadata`](https://github.com/dentiny/dir-metadata) rolls its byte count, file count and file-size distribution into its parent. The scanner can emit the completed row immediately. A reader can then query the snapshot for a single path or drill down into its children. After a large cleanup, we can refresh just the affected subtree.

On a mounted filesystem the scanner skips symlinks and counts a hard-linked file once within a single `LocalBackend` scan. On object storage it counts each listed object. These are useful measures of **logical usage**. They won't necessarily match a provider's bill or tell you how much space deleting a path will free.

## Give each path an owner

Here's an illustrative layout. The names and numbers throughout this example are fictional.

```text
/nfs/dev/vision/
    users/alice/              # personal development files
    users/bob/

s3://example-ml/vision/
    users/alice/              # personal experiments
    users/bob/
    checkpoints/run-42/       # team-owned training output
    datasets/images/          # published dataset
```

On NFS, the team directory groups personal workspaces for quota accounting. There is no shared team folder. The recursive size of `/nfs/dev/vision/` already includes Alice’s and Bob’s files, so adding their individual totals again would double-count them.

**All data sharing goes through object storage.** If Alice wants Bob to use a dataset, she publishes it under `s3://example-ml/vision/datasets/images/` and gives him the URI. Bob can read the published copy without access to Alice's NFS workspace. The same rule applies even if all they need to share is a small test file.

## Where the NFS toolbox comes in

We use a common toolbox to guard access to NFS and check personal and team quotas. The directory index supplies the usage figures. The toolbox is where we can connect the person requesting a workspace to their team and the paths they're allowed to use.

Here's how a check could look for the example above. Assume a development task wants to stage another 4 GiB in Alice's workspace.

| Scope | Current usage | Quota | After staging |
| --- | ---: | ---: | ---: |
| Alice | 7 GiB | 10 GiB | 11 GiB |
| Vision, including Alice | 82 GiB | 100 GiB | 86 GiB |

Alice is 1 GiB short even though the team has room. If she finds a 5 GiB checkpoint in her workspace, the useful response is to show her the path, move the checkpoint to object storage, verify the copy and clean up the NFS copy. After a refresh, the same request fits both budgets. If the team were already at 99 GiB, a user with an empty workspace would also have a reason to care.

There are two limits to what this check buys us.

First, **the toolbox only governs operations that go through it**. If every pod can mount the whole export read-write as the same user, a path check in a CLI offers little protection. Mount scope and server-side permissions have to agree with the ownership model.

Second, **usage snapshots can lag behind writes and deletions.** We keep snapshots as up to date as possible. If you've just cleaned up your workspace and the quota check still shows the old usage, you can manually refresh your own usage. The updated total usually appears in about five minutes.

## A dataset needs more than a path

Consider `s3://example-ml/vision/datasets/images/`. The index can tell us how much data lives there. Now someone asks, “Can I delete the version we used for last month's evaluation?” The prefix alone can't answer that. A newer revision may still refer to files written months ago.

The best time to capture that context is when the pipeline publishes the dataset. Here's how the open-source [`lance-dataset-management`](https://github.com/dentiny/lance-dataset-management) implementation handles it.

1. **Commit, then register.** Once the Lance commit succeeds, the publisher calls [`RegisterRevision`](https://github.com/dentiny/lance-dataset-management/blob/main/proto/dataset_manager/v1/catalog.proto). The identity is `(root_uri, branch, version)`. The publisher also supplies the creator, pipeline, creation time, storage provider and retention policy.
2. **Inspect the revision.** The manager verifies that the revision exists and records its size and estimated monthly cost. The UI lets an owner find revisions by creator, inspect the details and extend retention while a revision is active.
3. **Schedule cleanup.** For finite retention, the catalog writes the revision and its cleanup task in one transaction. A revision retained forever has no scheduled task. A separate worker leases due tasks and records the outcome of each cleanup.

There's an important detail in step three. **The catalog identifies a revision, but the cleanup operation deletes a Lance branch.** If you want to expire one experiment independently, give it a dedicated branch. Pointing that cleanup operation at a long-lived branch with several valuable versions would put all of them at risk. And a successful branch deletion alone tells you nothing about how many underlying bytes were reclaimed.

That's also why I wouldn't add up the sizes of all the revisions in the catalog to compute the team's quota. Two revisions can share most of their data. Use the catalog to find the experiment and its owner, then measure the storage prefix to see what actually changed.

## What about checkpoints?

For a training run, I'd use the run ID as the unit of ownership and keep a small manifest next to the checkpoints. Take a run that writes one shard per worker. Step 9,000 might have a newer timestamp than step 8,000 but be missing a shard because a worker died. A rule that keeps only the newest directory could delete the last usable recovery point.

A simple policy is to mark a step complete only after all expected shards have been verified, keep the last two complete steps, and pin any step selected for evaluation. Treat abandoned partial uploads separately. In this example, step 8,000 stays until we have enough verified successors. An object lifecycle rule can expire disposable staging data, while the training job decides what counts as recoverable.

## Back to the full team volume

I'd like the person on call to be able to go from “Vision is out of space” to “Alice's run wrote these checkpoints, here's how much space they occupy, and here's the recovery point we still need.”

The directory index answers *where* and *how much*. The workspace layout tells us whose budget is affected. The publishing pipeline and the training job have the context to tell us what we can safely retire. If the only evidence we have is a directory named `old`, I'd still leave it alone.
