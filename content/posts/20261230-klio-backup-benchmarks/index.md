---
title: "Klio in numbers: backing up a 3 TB PostgreSQL database on Kubernetes"
date: 2026-12-30T12:21:01+01:00
description: "Benchmarks of Klio 0.1.2 with CloudNativePG 1.31 on EKS: base backups, deduplication, WAL streaming and restores, compared with the Barman Cloud plugin."
tags: ["postgresql", "postgres", "kubernetes", "k8s", "cloudnativepg", "cnpg", "dok", "data on kubernetes", "klio", "barman", "backup", "recovery", "disaster-recovery", "business-continuity", "vldb", "deduplication", "wal", "wal-streaming", "object-storage", "s3", "eks", "aws", "cnpg-i", "benchmark", "comparison"]
cover: cover.jpg
coverAlt: "Marble statue of Clio, the Muse of history, against a red wall"
coverCaption: "[Clio](https://www.worldhistory.org/image/1296/clio/), the Muse of history, Vatican Museums. Photo by Mark Cartwright, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), cropped."
thumb: thumb.jpg
draft: false
---

_Klio is a new backup and recovery plugin for CloudNativePG. It keeps recent
backups on a volume in the same Kubernetes cluster and copies them to an object
store in the background. I tested it on Amazon EKS with a 3 TB PostgreSQL
database: the first backup took 50 minutes, the second, after a million
transactions, less than 4, and a full restore just over an hour. This article
explains what those numbers depend on, where Klio does not help, and how it
compares with the Barman Cloud plugin._

<!--more-->

---

PostgreSQL has supported continuous backup since version 8.0, in 2005, by
combining physical base backups with an archive of the write-ahead log (WAL).
Backup tools differ in how they copy that data, where they store it, and how
quickly they can restore it. With a few gigabytes the differences are small.
With a few terabytes, they can add hours to a recovery.

In CloudNativePG, backup tools are now plugins. Version 1.31 is
[the last one with native Barman Cloud support]({{< relref "../20261210-cloudnativepg-1-31/index.md" >}}):
from 1.32, everything except volume snapshots goes through the
[CNPG-I](https://cloudnative-pg.io/docs/current/cnpg_i/) interface. The
CloudNativePG organisation, of which I am a maintainer, hosts two such plugins:
the [Barman Cloud plugin](https://cloudnative-pg.io/plugin-barman-cloud/) and
the newer [Klio](https://cloudnative-pg.io/klio/), led by Francesco Canovai,
which reached version 0.1 in December.

## How Klio works

Klio is named after Clio, the Muse of history in Greek mythology. It stores
backups in two places, called tiers.

Tier 1 is a volume attached to the Klio server, which runs in the same
Kubernetes cluster as PostgreSQL. A sidecar in the PostgreSQL pod streams the
WAL to this server continuously, as if the server were a standby, instead of
waiting for each WAL file to be complete as `archive_command` does. Base backups
go through [Kopia](https://kopia.io/), which splits them into chunks and stores
each distinct chunk only once, compressed and encrypted.

Tier 2 is an object store, such as S3. The Klio server copies base backups and
WAL files there in the background. You normally restore from Tier 1, which is
faster, and use Tier 2 if you lose the volume or the whole Kubernetes cluster.

This is the relevant part of the `Server` resource I used for the 3 TB database:

```yaml
apiVersion: klio.cnpg.io/v1alpha1
kind: Server
metadata:
  name: klio-bench
spec:
  image: ghcr.io/cloudnative-pg/klio:v0.1.2
  storage:
    pvcTemplate:
      storageClassName: bench-gp3
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 6000Gi
  tier2:
    s3:
      bucketName: <bucket>
      prefix: klio
      region: eu-central-1
  # ... TLS, encryption keys and scheduling
```

Base backups are not compressed by default, so I set `compression.algorithm` to
`zstd` for both tiers in the `PluginConfiguration` resource. The
[documentation](https://cloudnative-pg.io/klio/) covers the rest of the setup.

## The test

I used PostgreSQL 19, CloudNativePG 1.31, Klio 0.1.2 and Kubernetes 1.37.
PostgreSQL, Klio and the restored cluster each ran on their own c8g.8xlarge node
(32 vCPUs), in the same availability zone. The volumes were gp3, with 16,000
IOPS and 1,000 MiB/s.

I created the database with `pgbench`, at two sizes: 300 GB and 3 TB. By
default, `pgbench` fills most of its largest table with blanks, which compress
far better than real data. I replaced them with less repetitive text, and the
backups compressed by about 3.3 to 1.

Each run had the same steps:

1. A first backup, into an empty repository
2. One million transactions
3. A second backup
4. A restore into a new cluster, to compare its data with the original

The transactions updated only the first 5% of the accounts, to imitate a
database where recent rows change and older ones do not.

## Backing up 3 TB

| | 300 GB (median of 5) | 3 TB (one run) |
|---|---|---|
| First backup, to Tier 1 | 5.0 min (299 s) | 49.9 min (2,993 s) |
| First backup, copy to S3 | 4.2 min (251 s) | 37.8 min (2,266 s) |
| First backup, space used | 96 GB | 963 GB |
| Second backup, to Tier 1 | 43 s | 3.9 min (231 s) |
| Second backup, to Tier 1, without the checkpoint | 21 s | 2.5 min (152 s) |
| Second backup, copy to S3 | 48 s | 4.5 min (268 s) |
| Second backup, space added | 5.3 GB (5.5%) | 48.6 GB (5.0%) |

The copy to S3 starts when the backup to Tier 1 is complete, so the two times
add up.

The first backup read the database at about 1,050 MB/s, the maximum speed of the
volume. That is why ten times the data took ten times as long.

The second backup was much faster because Kopia skips files that have not
changed, and only stores chunks it does not already have. **On the 3 TB
database, it added 49 GB instead of 963.** At this point, the checkpoint that
PostgreSQL runs at the start of every backup becomes a large part of the total:
79 of the 231 seconds.

If you run Klio on AWS, put its node and the PostgreSQL one in the same
[cluster placement group](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-network-bandwidth.html).
Outside one, AWS limits a single connection to 5 Gbit/s. My first run at 3 TB
hit that limit, and the first backup took 85 minutes instead of 50.

## Where deduplication stops helping

I repeated the test at 300 GB with the same number of transactions, but spread
over the whole table. The second backup took 382 seconds instead of 43, and
**added 96.7 GB, as much as the first one**.

This is because of the size of the chunks, about 4 MB on average. A 300 GB
database has at most 75,000 of them, so a million updates in random places touch
practically every chunk. Changing a single page is enough for Kopia to store the
whole chunk again. When the updates were limited to 5% of the table, the chunks
in the other 95% stayed the same.

How much you save therefore depends mostly on where your database changes.
Tables that grow over time, with older rows that are never updated, deduplicate
very well. With random updates over a whole table, every backup can take as much
space as a full one.

## WAL streaming

The WAL that has left the PostgreSQL server determines how much data you can
lose in a disaster. I measured how far behind Klio was by reading
`pg_stat_replication` once a second. During the million transactions, PostgreSQL
generated 35 to 40 MB/s of WAL, and Klio confirmed that it was safely stored
with a median delay of less than 4 milliseconds. The longest delay, at 3 TB, was
31 milliseconds. Streaming was asynchronous, so transactions did not wait for
it. Klio can also act as a synchronous standby, which I did not test.

The copy of the WAL from Tier 1 to S3 is slower. Klio 0.1.2 uploads one file at
a time, and in my tests it handled about 95 MB/s of WAL. That was enough for the
transactions, but not for the initial load of the 3 TB database, which generated
134 MB/s for 13 hours. After the load, Klio needed another 6 hours and 15
minutes to finish the copy. Until then, the most recent WAL was only on Tier 1.

I shared these results with Francesco, who opened a
[draft pull request](https://github.com/cloudnative-pg/klio/pull/935) the next
day. When I tested it, the copy reached about 207 MB/s, which would have been
enough for that load. It is not in any release yet.

## Restoring

I restored 14 clusters with Klio, and the data matched the original every time.

| | 300 GB (median of 5) | 3 TB (one run) |
|---|---|---|
| Restore from Tier 1 | 7.3 min (437 s) | 62.8 min (3,766 s) |
| Restore from S3 | 21.7 min (1,301 s) | 4.4 h (15,843 s) |

The 3 TB restore from S3 comes from the first run, outside the placement group.
I did not repeat it, because at about 200 MB/s it was well below the network
limit.

With a database of this size, having a Tier 1 is the difference between about
one hour of recovery and more than four.

## Klio and Barman Cloud

I worked on [Barman](https://pgbarman.org/) long before CloudNativePG existed.
The Barman Cloud plugin has a simpler design than Klio: there is no server, and
a sidecar sends base backups and WAL files straight to the object store.

I ran both plugins on the same nodes and the same 300 GB database. Both used
`zstd` and an immediate checkpoint, and Barman Cloud had 8 parallel jobs. The
backup times below are the total until the backup is in S3. They are medians of
two runs, except for the changes over the whole table, which I ran once.

| | Klio | Barman Cloud |
|---|---|---|
| First backup | 551 s | 2,207 s |
| Second backup, changes in 5% of the table | 87 s | 2,227 s |
| Second backup, changes over the whole table | 665 s | 2,314 s |
| Space added, changes in 5% of the table | 5.2 GB | 98 GB |
| Space added, changes over the whole table | 96.7 GB | 98.2 GB |
| Restore from S3 | 1,326 s | 1,089 s |
| Restore from Tier 1 | 436 s | not available |

Klio took backups faster in every case, even when it could not deduplicate.
Barman Cloud writes the whole database as a single compressed stream, and its
parallel jobs only help with the upload. I also tried `lz4`, in case `zstd` was
slowing it down. Backups were 19% faster but 78% larger, and the restore took
twice as long.

Barman Cloud was faster at restoring from S3, and we are looking into why. It
also needs fewer resources: it used less than one CPU, next to PostgreSQL. Klio
needs a volume large enough for your backups and WAL, and a server to run and
monitor. In these tests, that server had 32 vCPUs and used up to half of them
during a backup. I would like to repeat the tests with a smaller node, to see
how much Klio really needs.

## Limits of these tests

The data is synthetic, and most of it is in one very large table. All the 3 TB
figures come from single measurements. I tested Barman Cloud only at 300 GB, and
always after Klio. Expect different numbers with your own hardware, data and
workload.

I did not test volume snapshots, which CloudNativePG supports natively and which
remain an excellent option for very large databases when your storage has them.
We plan to integrate them in Klio in 2027, as
[Tier 0](https://github.com/cloudnative-pg/klio/issues/83). Klio will copy the
data from the snapshot to Tier 1 and Tier 2, without reading it from the running
database.

## Conclusions

If your database is small, or you want to use only an object store, the Barman
Cloud plugin remains a solid choice. Consider Klio when backup and restore times
start to worry you, especially if most of your data does not change between one
backup and the next.

Klio 0.1 is only two weeks old, and there is work to do on the object store
side, for both the WAL copy and the restores. Even so, I am happy to see an open
source tool restore 3 TB of PostgreSQL in about an hour, on Kubernetes and with
ordinary cloud volumes.

If you try Klio, use your own data and always test your restores. Then let us
know how it goes through the
[community channels](https://github.com/cloudnative-pg#getting-in-touch). And if
you like it, please give it a
[star on GitHub](https://github.com/cloudnative-pg/klio).

---

Stay tuned for the upcoming recipes! For the latest updates, consider
subscribing to my [LinkedIn](https://www.linkedin.com/in/gbartolini/) and
[Twitter](https://twitter.com/_GBartolini_) channels.

If you found this article informative, feel free to share it within your
network on social media using the provided links below. Your support is
immensely appreciated!

_This article was drafted and refined with the assistance of Claude
(Anthropic). All technical content, corrections and editorial direction are
the author's own._

<!--
_Cover Picture: ["Clio"](https://www.worldhistory.org/image/1296/clio/) by Mark Cartwright, licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), cropped._
-->
