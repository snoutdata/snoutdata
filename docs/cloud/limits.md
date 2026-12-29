---
id: limits
title: Limits, and what is not built
sidebar_label: Limits and honesty
---

# Limits, and what is not built

This page is the one to read before you put anything you care about in SnoutData Cloud. It says
what each plan actually gets, what pauses and what that costs you, what we protect against, and
what we do not.

:::note
SnoutData Cloud is live. An account is all it takes, and a database you create is reachable from
anywhere the moment it is ready. Numbers here come from the plan rows the service runs on and from
measurements taken against the live system. Where a figure has not been
measured, this page says so rather than estimating.
:::

## What each plan gets

Per project, unless the row says otherwise.

| | Free | Plus | Pro |
| --- | --- | --- | --- |
| Projects | 1 | 2 | 5 |
| Storage | 500 MB | 5 GB | 10 GB |
| Clients connected at once, through the [pool](connection-pooling) (you can [change it](connection-pooling#how-many-clients-may-connect)) | 500 | 1,000 | 2,000 |
| Database connections in the pool | 20 | 40 | 80 |
| Connections in [session mode](connection-pooling#the-two-modes) | 50 | 100 | 200 |
| API requests a minute | 600 | 3,000 | 6,000 |
| Memory | 768 MB | 2 GB, on its own server | 4 GB, on its own server |
| CPU | 0.5 | 1.0 | 2.0 |
| Idle projects | paused after 7 days | never paused | never paused |
| Backups kept | 7 days | 7 days | 14 days |
| Point-in-time restore | no | no | 7 days |
| Deleted projects kept | 7 days | 7 days | 7 days |
| Mark a project production | no | yes | yes |
| REST and GraphQL data API | yes | yes | yes |
| Snout Functions | 5 | 25 | 100 |
| Memory per function worker | 128 MB | 256 MB | 512 MB |
| Workers per function | 2 | 4 | 8 |
| Seconds per function invocation | 10 | 30 | 55 |
| [Routines](routines) that are on | no | 5 | 20 |
| Runs of one routine, at most | no | every 15 minutes | every 5 minutes |

**The [data API](/stack/data-api) (REST and GraphQL), auth, storage, realtime, Snout Functions and
[push notifications](/stack/push) are on every plan, including free.** Two parts of them are on the
paid plans only: subscribing to table changes in realtime, and sending push at a later time.

Every plan also keeps at least two full backups whatever the retention row says, plus the
continuous write-ahead log stream between them. A full backup is taken at most every 24 hours.

A free project is the one that gets paused and then evicted, which means its data lives only in
the backup store until you come back to it. That is why it is retained for seven days like a paid
one rather than for less: a wake is a restore, so the backup is not a copy of a free project, it
is the free project.

**The three numbers above that look alike are three different budgets**, and a refusal always says
which one it was. "Clients connected at once" is how many may connect through the pool, which serves them from its database connections. "API requests a minute" is a rate
at the HTTPS door, counted per project across a minute and answered with `429` and a `retry-after`.
There is a third, separate from both: how many API requests one project may hold open at the same
instant (100 on free, 200 on Plus, 400 on Pro). Realtime websockets are not in it: they are counted
by [Realtime](/stack/realtime)'s own concurrent clients, so neither a long-lived subscription nor a burst
of requests can spend the allowance a `psql` connection needs. Going over any of them never
touches your data.

Memory and CPU are **caps, not reservations**: they are what the container is limited to, so a
runaway query in one project cannot take a machine down for everybody else on it. They are read
when the database starts, so a plan change takes effect when the project is next recreated, not
instantly.


## The API stack, honestly

A project also has an HTTPS door in front of it, serving a data API, auth, storage, realtime,
Snout Functions and push. It is deployed and serving, and a real application has been driven through all of
it, 27 checks of 27. See [the project API](/stack/api).

What is honest about it today, in one place:

- **Realtime is off until you switch it on**, like storage, and what each plan gets is on [Realtime](/stack/realtime).
- **Google is the only OAuth provider.** Email sign-up and sign-in work and really send mail, and
  Sign in with Google works with your own Google client; GitHub, Apple and the rest are not offered
  yet.
- **Nothing reports that the data API is up yet.** Switching it on writes a desire and the
  container arrives when the project next restarts, so there is a gap between asking and
  answering, and no field that says "nearly".

## Storage: over the limit means read-only

A project that grows past its plan's storage goes **read-only**. It is never refused and never
deleted.

Reading keeps working. Writing returns `cannot execute INSERT in a read-only transaction` until
the database shrinks or the plan changes. The decision is made when a size measurement arrives,
and the host samples every fifteen minutes, so there is a short window where the plan says one
thing and the database is still doing the other.

The owner is emailed when the database reaches 70%, 85% and 95% of its limit, and when it goes
read-only; the same alert shows on the dashboard and in `snoutdata cluster alerts`. `snoutdata usage`
warns from 80%, says plainly what happens at 100%, and gives the growth over the last week with the
day the limit is reached at that rate. `snoutdata db url` prints a
warning to stderr, and `projects list` shows `read-only` instead of `ready`.

## When the server's disk is nearly full

A database can also go read-only while it is well under its own limit: when the server it runs on has
less than 10% of its disk free. Reading keeps working, nothing is deleted, and writing comes back on
its own once more than 20% is free. The dashboard says which of the two it is.

- **On shared servers** that is on us: we have been alerted and will make room. You don't need to do
  anything.
- **On dedicated servers** your own data fills the disk. Delete data you don't need, or choose a
  larger server size under **Stack, Scaling, Database Autoscale**, or ask us for larger disks.

### Making room while a database is read-only

Ask for a transaction that may write. This works at the storage limit too:

```sql
begin read write;
truncate public.old_events;
commit;
```

`truncate` and `drop table` give the space back at once. After a `delete` the table keeps the space for
its next rows, so the database is no smaller until `vacuum full` has run on it. That locks the table
while it runs, and needs free disk for a copy of the rows that are left.

## Getting more storage

- **Move to a bigger plan.** Plus holds 5 GB a project, Pro 10 GB and Business 20 GB.
- **Run it on dedicated servers.** A dedicated project's limit comes from its servers, not its
  plan: it may hold what their disks have room for, less the space kept for the system and for the
  database's write-ahead log. A Small server holds about 13 GB, a Medium about 26 GB and a Large
  about 42 GB. We can give your account larger disks; ask us. `snoutdata usage` and the dashboard
  show the limit that applies to each project.
- **Need more than that?** Contact us.

## Pausing and waking

**Only Free projects pause.** Plus, Pro and Business never do.

A Free project with no connection for **7 days** is backed up and stopped. Idleness is measured
from the last connection, or from when the project was created if nothing has ever connected to
it. A project marked production is never paused, and a project that is mid-create, mid-restore or
in error is left alone.

After a further **2 days** paused, the data directory is removed from the machine and object
storage is the only copy. Nothing you asked for and nothing you are told about: it is our storage
decision, so we make it quietly.

That is the difference between the two kinds of wake:

| | What it is | Measured |
| --- | --- | --- |
| **Warm wake** | The data is still on the machine, so it is a start. | 1.1 s at 100 MB, 1.4 s at 500 MB |
| **Cold wake** | The data is only in object storage, so it is a restore, and it opens once everything in the backup has been read. | about 15 s for a small project, longer with more data |

Both were measured from the host, in region. A separate measurement of the whole path, taken on
2026-09-05, reads **10 seconds at 8 MB and 21 seconds at 172 MB** for the restore itself, and
**about 22 seconds at every size** for a resume driven by a client, which adds an API round trip
and the host's next poll to the same restore.

Those times are for a project that shares its server. A project on a server of its own has that
server stopped while it is paused, so a resume starts the server first: **about 100 seconds** from
Resume to the first query, measured on 2026-11-18.

A connection never wakes a paused project: it is refused, with the command that resumes it. Resume
it with **Resume** on the dashboard or `snoutdata projects resume --ref <ref>`. A connection made while
it resumes waits for it.

## Durability, in one paragraph

Your database lives in object storage in **`us-west-2` on AWS**, the write-ahead log is archived
continuously, and a full backup is taken at most every 24 hours. Every write is also copied to another
zone of the region as it is made, before it is confirmed. A server is a cache: losing one, its disk
or its zone loses uptime, not data. The retention row in the plan table above is how long backups are kept, and
every plan keeps at least two full ones whatever that row says.

**RPO, RTO, restore testing, Object Lock and the disaster recovery drill are on
[backups and recovery](durability).**

## Point-in-time restore

Pro only. It restores into a **new project**, never in place, and reaches any point in the last
**7 days**.

One thing worth being clear about, because it is easy to assume the opposite: **the recovery
point does not vary by plan.** A cold wake replays to the end of the archive whatever you pay, so
every plan loses the same amount. What Pro buys is the ability to *choose* a moment, which answers
"put it back to before I ran that", not "lose less".

## Deleting a project

A deleted project's data is kept for the grace period on your plan (7 days on every plan today)
and is then erased permanently.

**A free project is free for as long as it is up.** There is no clock on a project you are using,
and nothing here expires a project for being old.

The clock starts at idleness. A free project nobody connects to is paused, then evicted, and its
data then lives in the backup store. It is kept there for **180 days** from the day it goes cold,
and coming back at any point in that window restores it.

**After that it is archived, not deleted.** It moves to cheaper, slower storage and it is still
yours. Nothing in this ladder erases a database. The only thing that does is you asking us to,
and even then it is recoverable for the grace period on your plan first. (The archive step is not
built yet, so today a cold project simply stays where it is.)

**A paid project stays up for as long as it is paid**, with no pausing and no idleness clock. If a
subscription lapses, the account returns to the free rules above, including free's storage cap: a
database larger than the free limit is made read-only rather than paused or removed, and becomes
writable again as soon as the plan or the size does.

## Where a project can live

`--region` defaults to `us-west-2`, and that is the only region with a machine and a storage
cohort in it today. More regions are not built.

## Security

It has its own page: **[security](security)** covers what we hold, where it runs,
encryption, isolation, who can see your data, your audit log, what stands in front of your
project's doors, and the compliance position.

The one sentence from it that belongs here too, because it is a limit in the sense this page means:
**we hold your database password.** A hosted database is held by its host, and our terms of service
are what bind us, the same as every other cloud. If you want credentials that never leave your
machine, that is [SnoutData Studio](../getting-started/install), where they never do.

## Not built

Named here so you do not go looking:

- **Branches, read replicas, larger compute sizes, and more regions.**
- **Exporting metrics to Prometheus, OpenTelemetry or CloudWatch.** Usage, alerts and query
  statistics are in the dashboard, in the CLI with `--json`, and in `pg_stat_statements`.
- **Private connectivity (PrivateLink or VPC peering).** A project is reached over the internet at
  `<ref>.db.snoutdata.com`, always over TLS, with its password or a database token.
- **A domain of your own on a project.** Every project answers at `<ref>.db.snoutdata.com` and
  `<ref>.api.snoutdata.com`, and pointing your own name at one is built but has never issued a
  real certificate, so it is not offered.
- **Scoping an access token to particular projects.** A token is exactly as capable as the person
  who made it, which is right for a first version and wrong for a build server that only needs one
  database.
- **A per-plan list of database extensions.** Anything the image ships can be installed on any
  plan. [Extensions and cron jobs](/stack/extensions) covers pg_cron and pg_net, including the two
  limits that matter: a paused project runs no scheduled jobs, and at most three run at once.
