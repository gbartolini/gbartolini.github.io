---
title: "CloudNativePG 1.31: resilient failover, secure defaults and PostgreSQL 19"
date: 2026-12-10T13:18:00+01:00
description: "A massive release: PostgreSQL 19, failover on the primary lease, stricter defaults, declarative privileges, in-place resizing and upgrade notes."
tags: ["postgresql", "postgres", "kubernetes", "k8s", "cloudnativepg", "cnpg", "dok", "data on kubernetes", "release", "postgresql-19", "failover", "switchover", "high-availability", "security", "tls", "opentelemetry", "logging", "synchronous-replication", "databaserole", "operator", "tla-plus", "upgrade"]
cover: cover.jpg
thumb: thumb.jpg
draft: false
---

_CloudNativePG 1.31 is a massive release: PostgreSQL 19, stricter defaults for
new clusters, declarative database privileges and generated role passwords,
in-place resizing, OpenTelemetry log export and a security advisory fix, among
much else. The change I care about most is less visible: a review of failover
and switchover, led by Leonardo Cecchi, that strengthens clusters using
asynchronous replication when things go wrong. This article covers the main
changes and what to check before you upgrade._

<!--more-->

---

CloudNativePG 1.31.0 is released today, 10 December 2026, and it brings
PostgreSQL 19 to Kubernetes. I want to start from something that does not fit in
a single line of the release notes, because it is spread across a dozen of them.

## Growing with our users

When we started CloudNativePG in 2019, very few people believed that running
PostgreSQL inside Kubernetes was the right direction. We made deliberate
decisions: manage the volumes and the full lifecycle of PostgreSQL directly,
with a leaner and lighter system connected straight to the Kubernetes
controller. We chose not to build on the tools that were comfortable for us,
even though the people who started the project had created
[repmgr](https://github.com/EnterpriseDB/repmgr) and
[Barman](https://pgbarman.org/). That is simply our history. It came with design
invariants that we have never broken: no StatefulSets, the instance manager as
PID 1 and the Kubernetes API as the single source of truth.

Like Kubernetes, which was not designed for stateful workloads at the start,
CloudNativePG grew incrementally from the centre, a little on every front rather
than deeply on one: self-healing, high availability, disaster recovery (native
with volume snapshots, and pluggable through
[CNPG-i](https://cloudnative-pg.io/docs/current/cnpg_i/)), logging, metrics and
security first, then image catalogs, extensions, declarative roles and major
version upgrades. The growth followed what the customers of the day needed, not
a purely technical agenda.

Rome was not built in a day. We could never have imagined such a sudden growth
and success, and we made the decisions that fitted each moment. Backup is a good
example. To deliver it early we spread Barman Cloud calls across the code: a
deliberate choice that created technical debt, but at the time we had no other
option. It took us several months of refactoring to turn those calls into a
generic interface, and then to build a pluggable one, CNPG-i. 1.31 is the last
version to ship native Barman Cloud support. From 1.32 it is removed from the
core and available only as a plugin, and the entire backup and recovery story,
except volume snapshots, goes through CNPG-i, starting with the [Barman Cloud
plugin](https://cloudnative-pg.io/plugin-barman-cloud/) and
[Klio](https://github.com/cloudnative-pg/klio).

Another area of growth, one that many underestimate, is vendor-neutral
governance and community. It has been an important and time-consuming activity
in the last couple of years: we contributed actively to the [CNCF Mentorship
Program](https://github.com/cncf/mentoring), joined the CNCF Sandbox, took part
in the OpenSSF [Security Slam
2026](https://openssf.org/blog/2026/04/10/security-slam-2026-celebrating-our-security-champions-and-project-milestones/)
and recently joined Incubation. It is part of the same organic growth. Today the
[GitHub organisation](https://github.com/cloudnative-pg) hosts more than 30
active repositories.

Replication followed the same path, in three phases. In the first, from 2019, we
made PostgreSQL easy for Kubernetes administrators, and told our large customers
that [synchronous
replication](https://cloudnative-pg.io/docs/current/replication/#synchronous-replication)
is the safest way to avoid data loss. Asynchronous replication follows the
Kubernetes self-healing paradigm and prioritises RTO over RPO.

The second phase started in 2024, when adoption brought DBAs and many users
running asynchronous replication. The first report of possible split-brain came
in a [discussion in
2025](https://github.com/cloudnative-pg/cloudnative-pg/discussions/7462). A
[reproduction by Coroot in
2026](https://coroot.com/blog/reproducing-split-brain-on-cloudnativepg/),
reported as [issue
#11280](https://github.com/cloudnative-pg/cloudnative-pg/issues/11280),
followed. We gradually added features to reduce the risk of data loss in
asynchronous clusters. Every report was valuable feedback, and we acted on it.

## Failover and switchover for asynchronous clusters

The third phase started this year and is about closing the failure modes end to
end. A team led by Leonardo Cecchi, CloudNativePG co-founder and maintainer and
Kubernetes storage developer, reviewed the architecture of failover and
switchover with one goal: making clusters that rely on asynchronous replication
even more resilient. What happens if the old primary was partitioned and still
has WAL that nobody received? Or if the replica we promote is not the most
advanced one?

There are several changes, all building on the primary `Lease` introduced in
1.30 (see
[failover](https://cloudnative-pg.io/docs/1.31/failover/#tuning-the-primary-lease)).
They cover isolated primaries, switchovers, diverged replicas and the failover
quorum, and you can find them all in the [release
notes](https://cloudnative-pg.io/docs/1.31/release_notes/v1.31/).

The repository now also has a [formal TLA+
model](https://github.com/cloudnative-pg/cloudnative-pg/tree/main/tla/primary-lease)
of the primary lease. I hope Leonardo will find the time to present this work at
conferences and in webinars: it deserves a proper stage. Until then, *thank you*
to him and to the whole team.

Synchronous replication improves too. The new `podFailureDomainKeys` and
`nodeFailureDomainKeys` options in `.spec.postgresql.synchronous` keep
synchronous standbys out of the failure domain of the primary, such as the
availability zone, so that a single outage cannot take both down. My article
on [data durability]({{< relref "../20241226-data-durability/index.md" >}})
has the background.

## Stricter defaults for new clusters

New clusters are now more restrictive out of the box.
[Certificates](https://cloudnative-pg.io/docs/current/certificates/) use ECDSA
on the P-384 curve. `CONNECT` is revoked from `PUBLIC` on the databases that the
operator creates. Instance Pods no longer mount the service account token
automatically, so they comply with admission policies that forbid it: review any
sidecar that relied on the automatic mount. The liveness probe has a termination
grace period of 5 seconds instead of 1800, so a stuck instance manager is
stopped quickly.

Existing clusters keep their certificates and the privileges on their existing
databases. However, the service account token and the liveness probe change the
Pod specification, so each cluster goes through a one-time rolling update. Read
the ["Upgrading to
1.31.0"](https://cloudnative-pg.io/docs/1.31/installation_upgrade#upgrading-to-1310)
section of the documentation, especially if you have a
[`Pooler`](https://cloudnative-pg.io/docs/current/connection_pooling/) with a
custom authentication method: the role that runs its `auth_query` now needs
`CONNECT` on `postgres`.

Revoking `CONNECT` goes together with a new feature: the
[`Database`](https://cloudnative-pg.io/docs/current/declarative_database_management/)
resource has a `.spec.permissions` stanza to grant and revoke `CONNECT`,
`CREATE` and `TEMPORARY`, and schemas accept a `permissions` field for `USAGE`
and `CREATE`. No more SQL scripts after creating a database. A
[`DatabaseRole`](https://cloudnative-pg.io/docs/current/declarative_role_management/)
can also generate and rotate its own password, as I described in [CNPG Recipe
28]({{< relref "../20261024-generated-role-passwords/index.md" >}}).

## Also in this release

With Kubernetes 1.33 or later, setting `.spec.resourcesUpdateStrategy` to
`inPlace` ([resource
management](https://cloudnative-pg.io/docs/current/resource_management/))
resizes a running Pod without restarting it, so you do not need a switchover to
give your primary more memory.
[Logs](https://cloudnative-pg.io/docs/current/logging/) can also be exported via
OpenTelemetry directly to a collector, with no DaemonSet in between.

New clusters that do not set an image default to PostgreSQL 19
(`19.0-system-trixie`), while existing clusters keep theirs. This release
supports PostgreSQL 19 to 15 on Kubernetes 1.35 to 1.37 (see [supported
releases](https://cloudnative-pg.io/docs/current/supported_releases/)). Support
for PostgreSQL 15 ends on 11 November 2027. CloudNativePG 1.31.x is supported
until about June 2027, and 1.30.x until 10 March 2027.

## Security advisory

Both 1.31.0 and the maintenance release 1.30.3 fix
[GHSA-725c-v6f3-3fwv](https://github.com/cloudnative-pg/cloudnative-pg/security/advisories/GHSA-725c-v6f3-3fwv).
A `bootstrap.initdb.import` of type `monolith` with a non-empty `roles` list
wrote the password verifiers of all the user-created roles of the source
database to the logs of the import. The import no longer logs them, and the
suppression of statement logging for statements that carry a password now also
covers duration, sampled and parse tree logging. If you ran such an import on an
affected version and retained its logs, change the passwords of the source roles
that have one and of the imported roles on the destination, and purge the logs.
The advisory has the details. 1.30.3 also backports PostgreSQL 19 support, the
Cosign signing of the image manifests and the `Pooler` hardening, and we
recommend that all 1.30 users upgrade to it.

## Before you upgrade

Four changes need your attention. The default `smartShutdownTimeout` is now 0
for new clusters, because the smart shutdown rarely completes with long-lived
connections and only delays node drains. Online volume snapshot backups no
longer include a dedicated WAL volume, so restoring one requires a `source` that
points to a working WAL archive. New instances are bootstrapped by an init
container instead of a separate `Job`, so any tooling that watches those `Job`s
must be updated. And the `observed` value of `cnpg_collector_sync_replicas` now
counts the standbys in the `sync` or `quorum` state, so an alert that compares
it with `expected` using `!=` must use `<`.

Two more things need planning. The legacy synchronous replication fields
(`minSyncReplicas`, `maxSyncReplicas` and `syncReplicaElectionConstraint`) are
deprecated and will be removed in 1.33. Move to `.spec.postgresql.synchronous`:
the webhook already warns you. And if you have not yet moved from native Barman
Cloud support to the [Barman Cloud
plugin](https://cloudnative-pg.io/plugin-barman-cloud/docs/migration/), do it
before 1.32. Releases up to and including 1.31 keep native support for as long
as they are supported.

## Conclusions

1.31 is the 32nd minor release of Cloud Native Postgres. The first, 1.0, came
out on 4 February 2021 as a closed source product, and 1.15 in April 2022 was
the first to be released as the open source CloudNativePG project. It is also
the first release since CloudNativePG became a
[CNCF Incubating project]({{< relref "../20261102-cloudnativepg-cncf-incubation/index.md" >}}).

It was a long cycle, about five months instead of three: 479 commits from 50
contributors, many of them for the first time. *Thank you* to everyone who
contributed pull requests, reported issues, reviewed and tested along the way.
The [release
announcement](https://cloudnative-pg.io/releases/cloudnative-pg-1-31.0-released/)
has the highlights, and the full list of changes is in the [release
notes](https://cloudnative-pg.io/docs/1.31/release_notes/v1.31/). If you try
1.31, let us know how it goes through the [community
channels](https://github.com/cloudnative-pg#getting-in-touch).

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
_Cover Picture: ["Herd of African bush elephants drinking in Etosha National Park"](https://commons.wikimedia.org/wiki/File:079_Herd_of_African_bush_elephants_drinking_in_Etosha_National_Park_Photo_by_Giles_Laurent.jpg) by Giles Laurent, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), cropped._
-->
