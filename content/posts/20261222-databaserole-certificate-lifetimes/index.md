---
title: "CNPG Recipe 29 - Controlling the lifetime of PostgreSQL client certificates in CloudNativePG 1.31"
date: 2026-12-22T15:07:23+01:00
description: "Give each DatabaseRole its own TLS client certificate lifetime and renewal window, and see what rotation does to clients that are still connected."
tags: ["postgresql", "postgres", "kubernetes", "k8s", "cloudnativepg", "cnpg", "dok", "data on kubernetes", "databaserole", "roles", "tls", "mtls", "certificates", "certificate-rotation", "cert-authentication", "security", "declarative-configuration", "operator", "tutorial", "guide"]
cover: cover.jpg
thumb: thumb.jpg
draft: false
---

_CloudNativePG can issue TLS client certificates for your PostgreSQL roles, so
that applications connect without a password. Until now, their lifetime was a
single setting for the whole operator, 90 days by default. With version 1.31 you
can override it for each role, and the operator still renews the certificates
for you. But what happens to your applications when a certificate changes? I set
one to expire after five minutes to find out._

<!--more-->

---

In
[Recipe 25]({{< relref "../20260706-databaserole-tls-client-certificates/index.md" >}})
I showed how a `DatabaseRole` can request a TLS client certificate, so that an
application connects to PostgreSQL without a password. In CloudNativePG 1.30,
where the feature first appeared, all those certificates follow the
operator-wide settings: they last 90 days (`CERTIFICATE_DURATION`) and are
renewed 7 days before they expire (`EXPIRING_CHECK_THRESHOLD`). You cannot give
a sensitive role a shorter lifetime without changing it for every cluster the
operator manages.

CloudNativePG 1.31 adds two optional fields to the `clientCertificate` stanza,
`duration` and `renewBefore`, which override those settings for a single role.
They work like the fields of the same name that I covered for passwords in
[Recipe 28]({{< relref "../20261024-generated-role-passwords/index.md" >}}),
with one important difference: after a renewal, the old certificate keeps
working until it expires.

For reference, the feature is described in the
[certificate renewal](https://cloudnative-pg.io/docs/current/declarative_role_management#certificate-renewal)
section of the documentation, and the
[1.31 release notes](https://cloudnative-pg.io/docs/current/release_notes/v1.31/)
list everything else that is new in this version.

## Setting up a local test environment

You need a Kubernetes cluster with CloudNativePG 1.31. A plain kind cluster is
enough, and
[Recipe 1]({{< relref "../20240303-recipe-local-setup/index.md" >}})
explains how to create one step by step. In short:

```sh
kind create cluster --name cnpg

kubectl apply --server-side -f \
  https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.31/releases/cnpg-1.31.0.yaml

kubectl rollout status deployment \
  -n cnpg-system cnpg-controller-manager
```

This version of the operator deploys PostgreSQL 19 by default. When you have
finished, `kind delete cluster --name cnpg` removes everything.

## The cluster, the database and the role

Start with a single-instance cluster and one additional `pg_hba.conf` rule,
which lets `brian` connect to the `app` database with a certificate:

```yaml
{{< include "yaml/cluster.yaml" >}}
```

You have to add this rule yourself, because the operator issues the certificate
but does not change `pg_hba.conf` for you. The role has no password, so
PostgreSQL refuses any connection that the rule does not cover, such as one
without TLS or to a different database.

Wait for the cluster to be ready before you continue:

```sh
kubectl wait --for=condition=Ready cluster/acdc --timeout=5m
```

If you create the role too early, you might see a
`ClientCertificateIssuanceSkipped` warning among its events, saying that the
`acdc-ca` Secret was not found. It is harmless: the operator issues the
certificate as soon as the client CA of the new cluster exists.

The cluster comes with the `app` database, owned by the `app` role. From 1.31,
new clusters no longer let every role connect to it, so `brian` needs the
`CONNECT` privilege. You can grant it through the new
[`permissions` stanza](https://cloudnative-pg.io/docs/current/declarative_database_management#managing-database-permissions)
of the `Database` resource:

```yaml
{{< include "yaml/database.yaml" >}}
```

Finally, create the role. I chose a very short lifetime for teaching purposes,
so that you can watch a full rotation in a few minutes. Do not use these values
in production: I suggest more realistic ones [below](#choosing-a-lifetime).

```yaml
{{< include "yaml/brian.yaml" >}}
```

Within a few seconds, the operator stores the certificate and its private key
in a Secret called `brian-client-cert`. The expiration appears in the list of
roles:

```sh
kubectl get databaseroles.postgresql.cnpg.io
```

The output is similar to:

```console
NAME    AGE   CLUSTER   PG NAME   APPLIED   MESSAGE   PASSWORD EXPIRATION   CERTIFICATE EXPIRATION
brian   12s   acdc      brian     true                                      2026-12-22T13:01:23Z
```

You can also inspect the certificate directly. The subject is the name of the
role, and the issuer is the client CA of the cluster:

```sh
kubectl get secret brian-client-cert -o jsonpath='{.data.tls\.crt}' | \
    base64 -d | openssl x509 -noout -subject -issuer -dates
```

In my case, it returned:

```console
subject=CN=brian
issuer=OU=default, CN=acdc
notBefore=Dec 22 12:56:23 2026 GMT
notAfter=Dec 22 13:01:23 2026 GMT
```

## Watching the rotation

Every renewal is recorded as an event on the role, together with its reason:

```sh
kubectl get events --field-selector involvedObject.name=brian \
    --sort-by=.lastTimestamp
```

After almost eight minutes, `brian` had gone through two renewals:

```console
LAST SEEN   TYPE     REASON                     OBJECT               MESSAGE
7m43s       Normal   ClientCertificateIssued    databaserole/brian   Issued a client certificate for role "brian" into Secret "brian-client-cert"
4m13s       Normal   ClientCertificateRenewed   databaserole/brian   Renewed the client certificate of role "brian" in Secret "brian-client-cert", since it is inside the 1m0s renewal window of the 2026-12-22T13:01:23Z expiry
43s         Normal   ClientCertificateRenewed   databaserole/brian   Renewed the client certificate of role "brian" in Secret "brian-client-cert", since it is inside the 1m0s renewal window of the 2026-12-22T13:04:53Z expiry
```

You might expect a renewal every four minutes (five minutes of `duration` minus
one of `renewBefore`), but here they are three and a half minutes apart. The
missing 30 seconds are a clock skew allowance: the operator sets the start of
the validity slightly in the past, so that a machine whose clock runs behind
still accepts a new certificate. The allowance is a tenth of `duration`, up to
five minutes, so you will not notice it with a lifetime of days.

Your intervals can be up to 30 seconds longer than mine, because the operator
does not check the certificate continuously. It does so twice per `renewBefore`
window, and at least once an hour: every 30 seconds in this example.

PostgreSQL is not involved in the renewal. It trusts any certificate signed by
the client CA, which has not changed, so there is nothing to reload or restart
on the server.

## What happens to the clients

To see the effect on clients, I saved a copy of the first certificate and ran
`psql` from inside the instance Pod with this connection string:

```text
host=acdc-rw dbname=app user=brian sslmode=verify-full
sslrootcert=ca.crt sslcert=tls.crt sslkey=tls.key
```

The `tls.crt` and `tls.key` files come from `brian-client-cert`, while `ca.crt`
comes from the `acdc-ca` Secret and verifies the server. I then ran three tests
in parallel:

- one session, opened with the first certificate and left running
- a new connection every 15 seconds with the first certificate (`old`)
- a new connection every 15 seconds with the certificate that was in the Secret
  at that moment (`current`)

The first certificate expired at 13:01:23. This is what happened to the new
connections around that time:

```console
13:01:05 old: ok | current (until 13:04:53): ok
13:01:20 old: ok | current (until 13:04:53): ok
13:01:36 old: psql: error: connection to server at "acdc-rw" (10.96.182.246), port 5432 failed: SSL error: ssl/tls alert certificate expired | current (until 13:04:53): ok
13:01:51 old: psql: error: connection to server at "acdc-rw" (10.96.182.246), port 5432 failed: SSL error: ssl/tls alert certificate expired | current (until 13:04:53): ok
```

Between the renewal and 13:01:23 both certificates worked. After that,
PostgreSQL accepted only the current one. The open session was still running
when I stopped the test, a minute after its certificate had expired:

```console
long session, 13:01:12
long session, 13:01:27
long session, 13:01:42
long session, 13:01:57
long session, 13:02:12
```

PostgreSQL checks credentials only when a connection starts, so open sessions
survive the rotation of a password too. New connections are where the two
differ. A role has a single password, and the old one stops working as soon as
the new one is applied. With certificates, clients have up to the whole
`renewBefore` window to switch.

They do need to switch, though. Take the application Pod from
[Recipe 25]({{< relref "../20260706-databaserole-tls-client-certificates/index.md#passwordless-connections-with-tls-client-certificates" >}}),
which mounts the client certificate Secret as a volume and sets `PGSSLCERT` and
`PGSSLKEY` to the paths of the two files. After a renewal, Kubernetes updates
the files in the running container, usually within a couple of minutes, and the
paths stay the same. Every time you run `psql` in that Pod, it reads the files
again and presents the new certificate, so you do not have to restart anything.

This works because the Secret is mounted as a whole directory. If you mount a
single file with `subPath`, or copy the certificate into an environment
variable, the container
[keeps the old value until it restarts](https://kubernetes.io/docs/concepts/configuration/secret/).

A real application also has to read the files again, and that depends on your
driver or connection pool. The simplest approach is to read them every time a
new connection is opened. If your driver loads them only at startup, the
application works until the old certificate expires, then fails the next time
it opens a connection, possibly weeks after the deployment. In that case, have
it watch the mounted directory and reload when the files change, or plan a
rolling restart within the `renewBefore` window. There is no need to watch the
Secret through the Kubernetes API, which would require additional permissions
for the application. Every renewal replaces the private key as well, so always
reload `tls.crt` and `tls.key` together.

## Changing the lifetime

You can change both fields at any time. Here I moved `brian` to 30 days, with
renewal one day before expiry:

```yaml
{{< include "yaml/brian-monthly.yaml" >}}
```

The operator noticed that the existing certificate had a different lifetime and
replaced it within seconds:

```console
Normal  ClientCertificateRenewed  databaserole/brian  Renewed the client
certificate of role "brian" in Secret "brian-client-cert", since the requested
lifetime 720h0m0s differs from the issued 5m0s
```

This does not interrupt clients, because the previous certificate remains valid
until its own expiry. For the same reason, shortening `duration` has no effect
on copies that are already in circulation: a certificate issued for 90 days
lasts 90 days, even if its replacement lasts one.

The API server rejects values that do not make sense. An easy mistake is to
write the duration in days, which Go duration units do not support:

```sh
kubectl patch databaserole brian --type merge \
    -p '{"spec":{"clientCertificate":{"duration":"90d"}}}'
```

The request fails with a clear explanation:

```console
The DatabaseRole "brian" is invalid: spec.clientCertificate: Invalid value:
duration must be expressed in Go duration units, where a day is not a unit:
90 days is 2160h
```

The other rules are:

- `duration` must be at least one minute.
- `renewBefore` must be at least 30 seconds and at most half of `duration`.
- `renewBefore` requires `duration`. If you set only `duration`, the operator
  uses its own threshold (7 days by default), or half of `duration` if that is
  shorter.

## Choosing a lifetime

The two fields address different risks. `duration` limits how long a stolen key
is useful. `renewBefore` limits how long clients have to pick up the new
certificate, so keep it comfortably longer than the interval at which your
slowest client reloads its files.

I am not aware of any standard that recommends a lifetime for database client
certificates. The public web offers a useful comparison: the CA/Browser Forum
[has decided](https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/)
to reduce the maximum validity of TLS server certificates to 200 days from March
2026, 100 days from March 2027 and 47 days from March 2029. Those rules do not
apply to the private CA of a CloudNativePG cluster, but they show that lifetimes
of a few weeks are becoming normal where renewal is automated.

In the absence of a standard, these are my suggestions:

- Keep the default (90 days, renewed 7 days before expiry) until you know how
  your clients reload certificates.
- Move to 30 days, renewed one day before expiry, once you have verified that
  they reload them several times a day.
- Consider a few days or hours only for sensitive roles whose clients read the
  files every time they connect.

## Limits to keep in mind

CloudNativePG does not manage certificate revocation lists. If a key is stolen,
deleting the Secret gives you a new certificate, but the stolen one stays valid
until it expires. The same is true if you disable `clientCertificate`, which
also deletes the Secret. To invalidate a certificate early you have to rotate
the client CA, after which the operator re-issues the certificates of all the
roles in the cluster. This is the best argument for a short `duration`.

The operator also needs the private key of the client CA to sign certificates.
If you provide your own CA through `spec.certificates.clientCASecret` and leave
the key out, `duration` and `renewBefore` have no effect: the operator explains
why in `status.clientCertificate.message`, and you have to issue and renew the
certificates yourself.

## Conclusion

Setting `duration` and `renewBefore` takes two lines of YAML, and the operator
does the rest on the PostgreSQL side. Most of the work is on the client side:
before you shorten a lifetime, make sure that your applications reload their
certificates, and test it with a lifetime of a few minutes as I did here.

If you try it, let us know how it goes by opening an issue or joining the
CloudNativePG community on
[CNCF Slack](https://github.com/cloudnative-pg#getting-in-touch).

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

_Cover picture: ["Large herd of African elephants in the dry lake bed of
Amboseli National Park"](https://media.imaraafricasafaris.com/uploads/1775644687152-Large_herd_of_African_elephants_in_the_dry_lake_bed_of_Amboseli_National_Park.jpg).
Photo: [Imara Africa Safaris](https://imaraafricasafaris.com), licensed under
[CC BY 4.0](https://imaraafricasafaris.com/content-license). Cropped and
resized._
