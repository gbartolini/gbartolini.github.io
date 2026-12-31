---
title: "CloudNativePG in 2026: Incubation, three releases and an ecosystem"
date: 2026-12-31T09:20:28+01:00
description: "CNCF Incubation, three minor releases, Klio and a plan for Graduation: how CloudNativePG grew from a single operator into an ecosystem of projects."
tags: ["postgresql", "postgres", "kubernetes", "k8s", "cloudnativepg", "cnpg", "dok", "data on kubernetes", "cncf", "incubation", "governance", "community", "backup", "klio", "extensions", "security", "year-in-review"]
cover: cover.jpg
coverAlt: "Gabriele Bartolini on stage delivering the closing keynote at Cloud Native Denmark 2026, in front of a screen showing the talk title"
coverCaption: "Closing keynote at Cloud Native Denmark 2026. [Photo](https://www.picdrop.com/kim-yennguyen/PtE1CyXcQm?file=99a9e4ffbac4de502d31c4ee4d212370) from the event gallery, cropped."
thumb: thumb.jpg
draft: false
---

_In 2026 CloudNativePG became a CNCF Incubating project and grew well beyond
the operator itself. We shipped three minor releases (1.29, 1.30 and 1.31),
brought Klio to 0.1 and the Headlamp plugin to 1.0, and proposed a Steering
Committee based on balanced voting. This is a look back at the year, a thank
you to everyone involved and a first look at 2027, including our plan to apply
for Graduation._

<!--more-->

---

I ended the
[review of CloudNativePG in 2025]({{< relref "../20251231.cloudnativepg-in-2025/index.md" >}})
with my usual AC/DC line: _“It’s a long way to the top (if you wanna rock ’n’
roll)”_. In 2026 we climbed one more rung.

Some numbers first, taken from GitHub and the git history. The operator
repository received 1,035 commits (880 in 2025), our sixth consecutive year
above 800, and went from over 7,700 to nearly 9,800 stars. Downloads of the
[operator image](https://github.com/cloudnative-pg/cloudnative-pg/pkgs/container/cloudnative-pg)
grew from 132 million at the end of 2025 to 273 million, and the
[PostgreSQL operand images](https://github.com/cloudnative-pg/postgres-containers/pkgs/container/postgresql)
passed 310 million. Across the 35 active repositories of the organisation
(forks excluded) there were about 7,400 commits. About two thirds of them came
from automation: dependency updates, generated manifests, documentation sync and
our own bot, Peggie. The rest, about 2,400 commits, were written by people.

## Incubation

On 2 November the CNCF Technical Oversight Committee
[voted](https://github.com/cncf/toc/pull/2333#issuecomment-6571504869)
to move CloudNativePG from Sandbox to Incubation. We applied in November 2025,
almost a year earlier, and had been accepted into the Sandbox in January 2025.
We were one of
[eight projects](https://www.cncf.io/project-metrics/) that moved up to
Incubation in 2026. I wrote about the road to Incubation and what the CNCF
reviewed in
[CloudNativePG reaches CNCF Incubation]({{< relref "../20261102-cloudnativepg-cncf-incubation/index.md" >}}).
The CNCF also published its
[own announcement](https://www.cncf.io/blog/2026/11/10/cloudnativepg-becomes-a-cncf-incubating-project/),
which notes that more than 50 organisations are now listed in
[`ADOPTERS.md`](https://github.com/cloudnative-pg/cloudnative-pg/blob/main/ADOPTERS.md),
ten of them added in 2026.

{{< figure src="images/incubated-projects-2026.jpg"
    caption="CloudNativePG among the newly incubated projects congratulated on stage (photo courtesy of Jeff Gowan from EDB)"
    alt="Two speakers on a conference stage in front of a screen reading Congratulations, Incubated Projects, with the CloudNativePG elephant logo first among the projects shown" >}}

## Three releases

We kept a cadence of one minor release roughly every three months, with 19
operator tags in 2026 (patch releases and release candidates included).

**CloudNativePG 1.29** (31 March) was about extensions and supply chain
security. It introduced image catalogs together with a dedicated ecosystem of
PostgreSQL extensions packaged as images, signed release artefacts with SLSA
provenance and SBOMs, and dynamic network access control: `podSelectorRefs`
lets `pg_hba.conf` rules follow pods selected by label. Community contributors
added support for a shared `ServiceAccount` and finer TLS settings for
PgBouncer. See the [release notes](https://cloudnative-pg.io/releases/cloudnative-pg-1-29.0-released/).

**CloudNativePG 1.30** (29 June) was about declarative security and safer
primary election. The `DatabaseRole` resource manages roles declaratively and
can generate and renew TLS client certificates for passwordless authentication,
which I covered in
[Recipe 25]({{< relref "../20260706-databaserole-tls-client-certificates/index.md" >}}).
A primary lease, a Kubernetes `Lease` that acts as a promotion mutex, protects
the election of a new primary. The release also added in-place major upgrades
with image volume extensions and fixed three security issues, listed in the
[release notes](https://cloudnative-pg.io/releases/cloudnative-pg-1-30.0-released/).

**CloudNativePG 1.31** (10 December) brought PostgreSQL 19. The change I care
about most is a review of failover and switchover, led by Leonardo Cecchi, that
makes clusters using asynchronous replication more resilient to isolated
primaries, diverged replicas and lost quorum. It comes with a formal TLA+ model
of the primary lease. The release also added stricter defaults, declarative
privileges, generated and rotating role passwords
([Recipe 28]({{< relref "../20261024-generated-role-passwords/index.md" >}})),
in-place resizing and OpenTelemetry log export. The
[1.31 article]({{< relref "../20261210-cloudnativepg-1-31/index.md" >}}) has the
details and the upgrade notes. It is also the last release with native Barman
Cloud support.

The supported minor releases are now 1.31 and 1.30, which reaches end of life on
10 March 2027. 1.29 reached it on 29 September. The
[supported releases](https://cloudnative-pg.io/docs/current/supported_releases/)
page has the full table, and releases up to 1.31 keep native Barman Cloud
support for as long as they are supported.

## Security

In the spring we completed all five objectives of the
[Security Slam](https://openssf.org/blog/2026/04/10/security-slam-2026-celebrating-our-security-champions-and-project-milestones/)
and I received the Security Champion designation at KubeCon EU in Amsterdam. In
the autumn Jonathan Battiato was our Security Champion for the CNCF Fall Slam,
where we earned
[all six badges](https://cloudnative-pg.io/blog/securityslam-2026-badges/),
including the new CRA-Readiness badge. The OpenSSF
[case study](https://openssf.org/blog/2026/12/10/case-study-cloudnativepg-strengthens-security-with-osps-baseline-and-gemara/)
describes how we combined the OSPS Baseline, Security Insights and Gemara. All
33 Baseline Level 2 controls are reported complete in a public self-assessment,
and a GitHub Action checks them every week. The Linux Foundation's
[project insights](https://insights.linuxfoundation.org/project/cloudnativepg)
page rates the health of CloudNativePG at 87 out of 100 ("Excellent"), with an
OpenSSF Scorecard of 7.7 out of 10.

## Beyond the operator

Much of the new work this year happened outside the operator repository.

Backup is moving into plugins built on the
[CNPG-I](https://cloudnative-pg.io/docs/current/cnpg_i/) interface. The
[Barman Cloud plugin](https://cloudnative-pg.io/plugin-barman-cloud/) shipped
seven releases, from 0.11 to 0.16. [Klio](https://cloudnative-pg.io/klio/), a
plugin led by
Francesco Canovai that keeps recent backups on a volume in the Kubernetes
cluster and copies them to an object store in the background, reached 0.1 on 14
December. In
[Klio in numbers]({{< relref "../20261230-klio-backup-benchmarks/index.md" >}})
I measured it on a 3 TB database: the first backup took 50 minutes and a full
restore just over an hour.

[Headlamp](https://headlamp.dev/) is the official GUI of Kubernetes, and the
[CloudNativePG plugin for Headlamp](https://github.com/cloudnative-pg/cnpg-headlamp-plugin)
went from its first tag in September to version 1.0 on 21 December. The
[Helm charts](https://github.com/cloudnative-pg/charts) published 22 releases.

The community extension images live in
[`postgres-extensions-containers`](https://github.com/cloudnative-pg/postgres-extensions-containers).
[From proposal to PR]({{< relref "../20260307-extensions-contributions/index.md" >}})
explains how to contribute one, and
[Recipe 26]({{< relref "../20260805-image-catalog-extensions/index.md" >}})
shows how an image catalog resolves extension images by name.

Around them sit the [documentation](https://github.com/cloudnative-pg/docs),
the [API types](https://github.com/cloudnative-pg/api), the shared Go libraries
([`machinery`](https://github.com/cloudnative-pg/machinery),
[`barman-cloud`](https://github.com/cloudnative-pg/barman-cloud) and
[`cnpg-i-machinery`](https://github.com/cloudnative-pg/cnpg-i-machinery)), the
[CNPG-I specification](https://github.com/cloudnative-pg/cnpg-i) and the
[CI tooling](https://github.com/cloudnative-pg/ci-machinery), each in its own
repository. The full list is on the
[organisation page](https://github.com/cloudnative-pg).

CloudNativePG also kept working with the rest of the ecosystem. In
[Recipe 27]({{< relref "../20260817-openbao-secrets-cloudnativepg/index.md" >}}),
written with Rob Kenefeck (ControlPlane), we run OpenBao on Kubernetes with
CloudNativePG as its synchronously replicated PostgreSQL backend, with no
passwords anywhere in the stack. The recipe was republished on the
[CNCF blog](https://www.cncf.io/blog/2026/09/16/running-openbao-on-kubernetes-with-a-cloudnativepg-postgresql-backend/).

## Governance

Governance was one of the areas the CNCF reviewed for Incubation. On 14
September we [merged](https://github.com/cloudnative-pg/governance/pull/71) a
change that splits technical authority into four subproject committees: Core,
Supply Chain, Extensibility, and Community, Docs and Ecosystem. In October the
members of the last two were
[ratified unanimously](https://github.com/cloudnative-pg/governance/issues/100),
and the full roster is in
[`MAINTAINERS.md`](https://github.com/cloudnative-pg/governance/blob/main/MAINTAINERS.md).

The Steering Committee is still the original group of five maintainers. Two
days later I opened a
[proposal](https://github.com/cloudnative-pg/governance/pull/81) to change that:
five to seven seats, one selected by each subproject and one to three elected
Community Representatives, with no more than two seats for any organisation and
one vote per organisation on governance decisions. We plan to approve it in
January, and the first Steering Committee will then be seated within 90 days.

## Community

I spoke at KubeCon EU in Amsterdam and at the PGConf US Summit in New York City,
and organised Kubernetes Community Days Melbourne. The year ended with the
closing keynote at
[Cloud Native Denmark](https://2026.cloudnativedenmark.dk/archive),
_“Beyond the DBaaS Trap: Achieving Data Sovereignty With Kubernetes and
CloudNativePG”_, which builds on
[Owning the pipe]({{< relref "../20260414-dbaas-trap-sovereignty/index.md" >}}).

On the blog I published six recipes (24 to 29) and a few pieces about the world
around the project: how to
[migrate from Crunchy PGO]({{< relref "../20260513-crunchy-to-cloudnativepg-pg18/index.md" >}})
and an [honest comparison]({{< relref "../20260518-cloudnativepg-vs-crunchy-pgo/index.md" >}})
of the two operators, and
[why the cycle of open-source sustainability needs to be virtuous]({{< relref "../20260428-virtuous-cycle/index.md" >}}),
written after the end of life of pgBackRest.

The CloudNativePG project has 14 maintainers. Eleven of us work at EDB:
Francesco Canovai, Leonardo Cecchi, Marco Nenciarini, Armando Ruocco, Jonathan
Battiato, Niccolò Fei, Tao Li, Gabriele Fedi, Floor Drees, Tamara Nocentini and
myself. The other three work elsewhere: Itay Grudev (Verito Digital), Jeremy
Schneider (GEICO) and Philippe Scorsolini (Upbound). EDB is still by far the
largest contributor, and its sustained investment made the project's consistency
possible. Widening the circle is the aim of the governance work above.

Many more people shaped the project this year. In the operator repository alone,
over 80 people contributed commits, 62 of them for the first time. Across the
organisation, 177 people contributed, 141 of them for the first time. Thank you
to everyone who wrote code, reviewed a pull request, opened an issue, improved
the documentation or helped another user, whether once or a hundred times.

These counts come from commits, which are a weak proxy for impact: reviews,
issues, design discussions, support and documentation do not show up in them.

## Looking ahead to 2027

Work on 1.32, expected around March, is already under way. Native Barman Cloud
support is gone from the core, in a
[pull request](https://github.com/cloudnative-pg/cloudnative-pg/pull/12233)
that removed roughly 13,000 lines from the operator, so all backups except
volume snapshots go through plugins. Options support in the database
specification is merged and roles will follow. The other main themes are better
control over restarts and maintenance windows, which you can follow on the
[public project board](https://github.com/orgs/cloudnative-pg/projects/1/views/1).

On the project side, we want to seat the first Steering Committee, raise our
compliance with the OpenSSF OSPS Baseline to level 3 and apply for CNCF
Graduation in 2027, with the goal of achieving it in 2028. As the
[CNCF announcement](https://www.cncf.io/blog/2026/11/10/cloudnativepg-becomes-a-cncf-incubating-project/)
says, we also plan to publish blueprints that integrate PostgreSQL with
OpenTelemetry, Keycloak and SPIFFE/SPIRE, to ship a distributable test suite
followed by a conformance programme, and to resume our participation in the LFX
Mentorship programme.

I will be speaking at KubeCon in Barcelona about OpenBao with Rob Kenefeck, my
co-author on that recipe, and I look forward to meeting many of you there.

If you use CloudNativePG, adding your organisation to
[`ADOPTERS.md`](https://github.com/cloudnative-pg/cloudnative-pg/blob/main/ADOPTERS.md)
is the most useful thing you can do. If you want to contribute, you can
[get in touch](https://github.com/cloudnative-pg#getting-in-touch) with us.

Sandbox in 2025, Incubation in 2026, Graduation next. It is still a long way to
the top.

---

Stay tuned for the upcoming recipes! For the latest updates, consider
subscribing to my [LinkedIn](https://www.linkedin.com/in/gbartolini/) and
[Twitter](https://twitter.com/_GBartolini_) channels.

If you found this article informative, feel free to share it within your
network on social media using the provided links below. Your support is
immensely appreciated!

_This article was drafted and refined with the assistance of Claude (Anthropic).
All technical content, corrections and editorial direction are the author's own._

<!--
_Cover Picture: ["Closing keynote at Cloud Native Denmark 2026"](https://www.picdrop.com/kim-yennguyen/PtE1CyXcQm?file=99a9e4ffbac4de502d31c4ee4d212370), event gallery, cropped._
-->
