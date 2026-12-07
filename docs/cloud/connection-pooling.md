---
id: connection-pooling
title: Connection pooling
sidebar_label: Connection pooling
description: Every SnoutData Cloud project has a connection pool. What transaction mode and session mode each do, how to choose with the dashboard or snoutdata db pool, how many clients may connect and how to change it, what keeps working in transaction mode, and which connections go straight to the database.
---

# Connection pooling

Every project has a connection pool, and your connection string already goes through it. A client
holds a database connection only during a transaction, so a lot of clients cost your database very
little. A plain project's pool is [PgBouncer](https://www.pgbouncer.org), running beside
its database. A [cluster](/stack/lepis/operations#connection-pooling) pools in its router.

## The two modes

| Mode | What a client holds | Use it for |
| --- | --- | --- |
| **Transaction**, the default | A database connection only during a transaction | Web apps, APIs, functions, and most drivers and ORMs |
| **Session** | A database connection of its own for as long as it is connected | LISTEN, temporary tables that outlive a transaction, session advisory locks and SQL `PREPARE` |

## How big the pool is

The pool grows with the project's plan, and many clients use each of its database connections.

| | Free | Plus | Pro |
| --- | --- | --- | --- |
| Clients connected at once | 500 | 1,000 | 2,000 |
| Database connections in the pool | 20 | 40 | 80 |

Each plan's pool has 20 database connections for every 512 MB of the project's memory, and a dedicated
project's follows the memory of its size. A cluster has this many on each of its nodes. In session mode, each client has a connection of its own, up
to the session mode number on [limits](limits).

### How many clients may connect

The clients row is the default: 25 for each database connection in the pool, up to 5,000. You can set
your own number, from 20 up to 5,000 on a paid plan, or up to 500 on Free. A client connected to the
pool holds no database connection until it starts a transaction, so many clients cost the pool memory,
not your database. A client that connects past the number is refused.

In the [dashboard](https://dashboard.snoutdata.com), the project's **Settings**, **Database access**,
**Connection pooling**, **Clients connected at once**. From the CLI (0.29.0 and up):

```sh
snoutdata db pool clients 1500      # your own number
snoutdata db pool clients default   # back to 25 per database connection
```

Changing it needs Full access or the owner. On a plain project it applies within a minute. A
cluster's router restarts once to take it, and its clients connect again.

Count every pool your services keep open, at the most instances you run, including a rolling deploy
that adds instances for a while. Twenty instances with a pool of 50 each are 1,000 clients.

## Choose the mode

In the [dashboard](https://dashboard.snoutdata.com), the project's **Settings**, **Database access**,
**Connection pooling**. From the CLI (0.23.0 and up):

```sh
snoutdata db pool                # which mode the project is in
snoutdata db pool session
snoutdata db pool transaction
```

Reading the mode needs the project's infrastructure settings. Changing it needs Full access or the
owner. The connection string stays the same in both modes.

## What works in transaction mode

- **Transactions**, whole, along with what lasts as long as one: `SET LOCAL` and
  `pg_advisory_xact_lock`.
- **Drivers' prepared statements**, the ones a driver sends through the Postgres protocol.
- **These settings, per client:** `search_path`, `TimeZone`, `DateStyle`, `IntervalStyle`,
  `application_name`, `client_encoding` and `standard_conforming_strings`.

## What goes straight to the database

- A person using [database sign-in](/cloud/database-sign-in).
- The dashboard's SQL editor.
- The project's own services, such as the data API and Auth.
- The project's [containers](/stack/containers), over their internal address.

## Idle connections and serverless clients

Neither the pool nor a cluster's router closes a client connection for being idle, so there is no idle
timeout to set. A connection with no traffic for 5 minutes gets TCP keepalives from our side, so a
firewall or NAT between you and the database does not forget it. A client that stops answering them,
such as a serverless container frozen between requests, is disconnected.

When the pool or the router restarts, for an upgrade or a move, its open connections end and clients
connect again.

For AWS Lambda and other serverless functions:

- Use transaction mode, the default, and a pool of 1 or 2 connections per container.
- Close connections idle for less than your network's idle cutoff. An AWS NAT gateway forgets a flow
  idle for 350 seconds, so 4 minutes is a good value.
- Turn on TCP keepalive in the driver (`keepAlive: true` in node-postgres).
- When a statement fails with a connection error (`Connection terminated unexpectedly`, `ECONNRESET`),
  run it once more on a new connection if it is safe to repeat.
