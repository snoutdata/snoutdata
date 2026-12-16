---
id: change-data-capture
title: Change data capture
sidebar_label: Change data capture
description: Stream every change in your tables to Debezium, Kafka Connect or another logical replication client, over Postgres logical replication. How to turn it on, the Debezium settings, how much change log is kept, and what happens when the project moves to another server.
draft: true
---

# Change data capture

Change data capture streams every insert, update and delete in the tables you choose to a client such
as [Debezium](https://debezium.io), which can write them to Kafka, a warehouse or a search index. It is
Postgres logical replication with the `pgoutput` plugin, on your project's ordinary database address.

It has a login of its own, `<ref>_cdc`, with its own password. That login reads the stream and only the
tables you grant it.

## What it needs

A project that runs as a cluster with a replica. The replica keeps a copy of each slot, so the stream
goes on from where it was when the project moves to another server or fails over to its replica.

A project split over data nodes is not covered yet, and a data node cannot be added while change data
capture is on.

## Turn it on

- **Dashboard:** open the project, then **Settings**, **Database access**, **Change data capture**,
  **Turn on**.
- **CLI:**

  ```
  snoutdata db cdc enable --wal-keep 20GB
  ```

Both show the password once. A new one replaces it: **New password**, or `snoutdata db cdc password`.
Turning it on, changing it and turning it off need Full access or the owner.

Then, as the project's own login, say which tables to stream and let the login read them for the
client's first snapshot:

```sql
create publication cdc for table public.orders, public.customers;
grant usage on schema public to "<ref>_cdc";
grant select on public.orders, public.customers to "<ref>_cdc";
```

**Give each table a primary key first.** Postgres finds an updated or deleted row by it, and refuses
`update` and `delete` on a published table that has none. Where a table cannot have one, run
`alter table … replica identity full` before you publish it, which also sends every old column.

## Debezium

```properties
connector.class=io.debezium.connector.postgresql.PostgresConnector
database.hostname=<ref>.db.snoutdata.com
database.port=5432
database.dbname=<ref>
database.user=<ref>_cdc
database.password=<the password>
database.sslmode=require
topic.prefix=orders
plugin.name=pgoutput
slot.name=cdc_orders
publication.name=cdc
publication.autocreate.mode=disabled
table.include.list=public.orders,public.customers
heartbeat.interval.ms=10000
```

- `slot.name` starts with `cdc_`, then lower-case letters, digits and underscores. A project has up to
  three slots, so up to three clients.
- `publication.autocreate.mode=disabled`: the publication is the one you made.
- `heartbeat.interval.ms` keeps the slot moving while your tables are quiet. Without it, writes to other
  tables keep adding change log that the slot holds.

If the project has an [IP allow-list](./security.md), add the addresses your client connects from.

## How much change log is kept

While a client is behind or away, the database keeps the changes it has not read. You choose how much:
1 GB to start with, up to a fifth of the project's storage. Change it on the same card or with
`snoutdata db cdc wal-keep 20GB`. It applies within seconds, without a restart, and it uses the
project's disk.

A client further behind than that loses its slot and has to start again with a new snapshot. We email
you before that: when a slot holds half of what is kept, again at 80 %, and when nothing has read a slot
for 15 minutes. `snoutdata db cdc` and the dashboard card show what each slot holds.

## When the project moves

- **A change of size:** the slots move with the project, also when their client is stopped. A client that
  is connected is disconnected for a few seconds, connects again and reads on from its last confirmed
  position. The change never goes ahead without a slot. If one cannot be moved, the project stays at its
  size, and we email you why. The dashboard and `snoutdata db cdc` say it too.
- **A smaller size** is refused when its servers cannot hold the database, or the change log a slot
  holds. Start that slot's client so that it catches up, or turn change data capture off.
- **A failover to the replica:** the same, once the replica has taken over. That can take several minutes
  when a whole server is lost.
- **A restore from a backup:** the slots are not in it. Let the client take a new snapshot.

A client can get a change it already had after it reconnects, as with any Postgres logical replication.
Debezium's events carry the position (`source.lsn`) to tell them apart.

## Turn it off

**Turn off**, or `snoutdata db cdc disable`. The login goes and its client is disconnected. The slots
stay, so turning it back on carries on where the client was, and they go on holding change log up to the
limit. While it is off, a change of size or a failover does not keep them. `--drop-slots` removes them too; a client that comes back then starts with a new snapshot.
