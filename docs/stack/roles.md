---
id: roles
title: Roles and grants
sidebar_label: Roles and grants
description: The three roles the data API and Realtime run requests as (snout_app, snout_member, snout_server), the grants every new table in public gets, how to keep public closed until you grant each table, and how to make a login for a service with snoutdata db logins.
---

# Roles and grants

Your own connection string signs in as the project's owner, which can do anything in the project's
database. Requests that come through the [data API](/stack/data-api) and [Realtime](/stack/realtime)
run as one of three roles instead, and row level security decides which rows each one sees.

| Role | Who it is | Row level security |
| --- | --- | --- |
| `snout_app` | A request with the app key and no signed-in user. The app key ships in browsers and apps, so treat this role as anyone. | Applies |
| `snout_member` | A request carrying a signed-in user's token. | Applies |
| `snout_server` | A request with the server key, which belongs on a server you control. | Bypassed |

A connection with the connection string (`psql`, an ORM, `snoutdata db query`) never runs as these
roles.

## What a new table gets

Every project records these default grants for tables, sequences and functions the owner creates in
`public`:

| | `snout_app`, `snout_member` | `snout_server` |
| --- | --- | --- |
| Tables | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | All |
| Sequences | `SELECT`, `UPDATE`, `USAGE` | `SELECT`, `UPDATE`, `USAGE` |
| Functions | `EXECUTE` | `EXECUTE` |

The four table privileges are the ones row level security governs, so the rows a request reaches are
the ones your policies allow. **A table with row level security off is open to both client roles in
full** once the data API is on. Turn it on for every table in `public` and add policies:

```sql
alter table public.orders enable row level security;
```

Turning the data API on checks this first. If a table, view or materialized view in `public` would be
open to the app key with nothing to limit its rows, the dashboard, Studio and
`snoutdata products enable data-api` list them and ask before going on. Nothing changes until you
confirm.

## Keep public closed until you grant each table

If the data API is not how your app reaches its data, or you would rather open each table by hand,
remove the defaults. Run it as the owner:

```sql
alter default privileges in schema public revoke all on tables from snout_app, snout_member, snout_server;
alter default privileges in schema public revoke all on sequences from snout_app, snout_member, snout_server;
alter default privileges in schema public revoke all on functions from snout_app, snout_member, snout_server;
```

That changes what new tables get. Tables that already exist keep their grants until you revoke them:

```sql
revoke all on all tables in schema public from snout_app, snout_member, snout_server;
revoke all on all sequences in schema public from snout_app, snout_member, snout_server;
```

From then on a new table is reachable by the owner only, and you grant each role what it needs:

```sql
grant select on public.products to snout_app;
grant select, insert on public.orders to snout_member;
```

The defaults stay removed through failover, restores, upgrades and turning products on. The data API
and Realtime reach only the tables you grant.

## A login for a service

A backend (a function, a sync task, a serverless API) should sign in with a login of its own that can
use its own tables and nothing else, rather than with the owner's password:

```sh
snoutdata db logins create orders_api \
  --select products,orders --insert orders --update orders \
  --statement-timeout 10s
```

It prints a connection string with the new password once, so store it then. The password is made on
your machine and only its SCRAM-SHA-256 verifier is sent, so it appears in no statement, log or
statistics view. The login gets `CONNECT` on the database, `USAGE` on the schemas named, the privileges
asked for, and `USAGE` on the sequences behind the tables it may insert into.

```sh
snoutdata db logins                     # the logins the owner made, with their grants
snoutdata db logins rotate orders_api   # a new password; the old one stops signing in
snoutdata db logins revoke orders_api   # remove it, after asking
```

You can make one in SQL as well. A new login needs `CONNECT` on the project's database, which no role
has by default:

```sql
create role orders_api login password 'SCRAM-SHA-256$4096:...';
grant connect on database "<ref>" to orders_api;
grant usage on schema public to orders_api;
grant select, insert on public.orders to orders_api;
```

Without the `CONNECT` grant the first connection fails with
`permission denied for database "<ref>"`.

A login works through the [connection pool](/cloud/connection-pooling) in either mode, and on a
[cluster](/stack/lepis/overview) through its router, which copies logins to every node. On a cluster, run
`GRANT` through the connection string, so it reaches the nodes that hold the table.
