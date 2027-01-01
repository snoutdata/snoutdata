---
id: change-streams
title: Change streams (Pheme)
sidebar_label: Change streams (Pheme)
description: Send every change in your tables to a webhook, an Amazon SQS queue or RabbitMQ, and bring another database's changes into your project. How to turn it on, each connector, verifying a webhook, how long changes are kept, row by row or in batches, and what to do after a gap.
---

# Change streams (Pheme)

A change stream sends every insert, update and delete in the tables you choose to a destination of
yours: an HTTPS webhook, an Amazon SQS queue or a RabbitMQ exchange. It can also run the other way, and
bring another database's changes into your project.

Each change is kept in the stream's own log for the days you choose, 7 unless you say otherwise. A
destination that is down or slow catches up from there, and your database never holds changes on its
behalf.

## What it needs

Change streams are in early access. [Write to us](https://snoutdata.com/contact) to have them on your project.

They run on every paid plan, for projects on servers of their own. Sharded projects are next.

If the project moves to the Free plan or off servers of its own, its streams pause and its connectors are
kept. They go on once it has both again.

A stream reads with one replication slot, and a project has three.

## Turn it on

- **Dashboard:** open the project, then **Change streams** under **Database**. Name the tables,
  choose how many days changes are kept, and **Turn on**.
- **CLI:**

  ```
  snoutdata pheme enable public.orders,public.customers --retention 7
  ```

SnoutData Studio shows each stream's state in the project's **Settings** and links to the dashboard to
change it.

Turning it on, changing it and turning it off need Full access or the owner. Changing the tables later:
the same card, or `snoutdata pheme tables public.orders,public.items`.

**Give each table a primary key.** A change carries its row's key, and a destination recognises the row
by it.

One row can be up to 16 MB of text, or 8 MB of binary data (bytea). A larger one stops the stream, and the
stream says which table it is in.

## What a change looks like

One JSON object per row change, the same for every destination:

```json
{
  "id": "home/00000000016B3748/3",
  "node": "home",
  "lsn": "0/16B3748",
  "seq": 3,
  "xid": 812,
  "commit_time": "2026-12-20T21:04:05.123456Z",
  "schema": "public",
  "table": "orders",
  "op": "update",
  "key": { "id": 42 },
  "before": { "id": 42, "total": 9.0 },
  "after": { "id": 42, "total": 9.5 },
  "source": "project"
}
```

- `op` is `insert`, `update`, `delete`, `truncate`, `read` for a row sent by a first copy, or `copy_start`,
  sent once before a table's first copy: clear what you hold of that table, its rows follow.
- `id` is unique to the change. Delivery is at least once: after a restart a destination can get a change
  again, and `id` tells you it is a repeat.
- `before` is the old row when the table sends it (`replica identity full`); otherwise it is null or holds
  only the key.
- `unchanged`, when present, lists large columns that did not change and were not sent. Keep the values you
  have.
- A connector set to **Keys only** sends `before` and `after` as null: the table and the key say which row
  changed, and you read it yourself.
- Numbers, booleans and JSON columns are JSON values; `numeric` and everything else are strings.

## A webhook

Add a connector of kind **Webhook** with your HTTPS address:

```
snoutdata pheme connector add webhook --settings '{"url":"https://example.com/changes"}'
```

A signing secret is made for it and shown once, in the dashboard or on the CLI's standard output. Keep it
where your receiver can read it.

Each delivery is a `POST` with the body `{"events": [ … ]}` and these headers:

- `Pheme-Signature: t=<unix time>,v1=<hex>`: an HMAC-SHA256, made with the signing secret, of the time,
  a dot and the raw body.
- `Pheme-Batch`: the batch's id, the same when a batch is sent again.

Any `2xx` answer means received. Anything else, or no answer within 10 seconds, is tried again.

Check the signature before you trust a call, on the body exactly as it arrived:

```js
import { createHmac, timingSafeEqual } from 'node:crypto'

function verify(header, rawBody, secret) {
	const parts = Object.fromEntries(header.split(',').map((part) => part.split('=')))
	const expected = createHmac('sha256', secret).update(`${parts.t}.${rawBody}`).digest('hex')
	const fresh = Math.abs(Date.now() / 1000 - Number(parts.t)) < 300
	return fresh && expected.length === (parts.v1 ?? '').length && timingSafeEqual(Buffer.from(expected), Buffer.from(parts.v1))
}
```

To send a header of your own with every call, such as `Authorization`, give it as the connector's
secret. On the CLI the secret is a JSON object on standard input, never on the command line:

```
echo '{"headers":{"Authorization":"Bearer <token>"}}' | snoutdata pheme connector add webhook --settings '{"url":"https://example.com/changes"}' --stdin
```

## Amazon SQS

The stream sends to your queue through a role in your AWS account, so no AWS key of yours is stored with
us. The role's external id is the stream's id, such as `p_x7k2ab9q`: the dashboard shows it on the
connector form, and `snoutdata pheme` lists it.

1. Create a role that our role may assume with that external id. The connector form shows this policy
   filled in, ready to paste, and `snoutdata pheme trust-policy` prints it:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": { "AWS": "<the principal on the connector form>" },
       "Action": "sts:AssumeRole",
       "Condition": { "StringEquals": { "sts:ExternalId": "p_x7k2ab9q" } }
     }]
   }
   ```

2. Let it send to the queue:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{ "Effect": "Allow", "Action": "sqs:SendMessage", "Resource": "arn:aws:sqs:us-west-2:123456789012:orders" }]
   }
   ```

3. Add the connector:

   ```
   snoutdata pheme connector add sqs --settings '{"queue_url":"https://sqs.us-west-2.amazonaws.com/123456789012/orders","role_arn":"arn:aws:iam::123456789012:role/snoutdata-changes"}'
   ```

Each change is one message. A queue whose name ends in `.fifo` keeps each row's changes in order (its
message group is the table and the key) and drops repeats by the change's `id`. A change over 256 KiB is
not sent; it waits as any refused change does (below), so use **Keys only** for tables
with very large rows.

## RabbitMQ

Give the broker's address without the user and password, and the exchange; the user and password go on
standard input:

```
echo '{"username":"changes","password":"<password>"}' | snoutdata pheme connector add rabbitmq --settings '{"url_public":"amqps://broker.example.com:5671/prod","exchange":"changes"}' --stdin
```

Each change is a persistent message with the change's `id` as its message id, published with the routing
key `{schema}.{table}` unless you give your own `routing_key`. A batch counts as delivered once the broker
confirms every message in it.

## Row by row, or in batches

Each connector delivers **row by row** by default: one change a call, so a destination sees changes in
order and as soon as they happen. That is the slowest way for a busy table.

To send more at once, raise the connector's batch size (1 to 1,000 changes a call) and how long it may wait
to fill one (0 to 60,000 ms): **Edit** in the dashboard, or

```
snoutdata pheme connector update c_a1b2c3d4 --max-batch 100 --max-wait-ms 500
```

A batch is sent when it is full or the wait is over, whichever comes first.

## When a destination refuses a change

A change your destination keeps refusing waits: it is tried again, after 1 second and then up to every
minute, and the changes after it wait too, so nothing arrives out of order. The dashboard shows the
connector as **Retrying** with the destination's answer, and we alert you.

If you would rather go on, set **Set aside after** to a number of tries
(`--set-aside-after 5`). After that many tries the change is set aside, kept with the error, and delivery
goes on with the next one.

## How long changes are kept

1 to 30 days, 7 by default: the same card, or `snoutdata pheme retention 14`. Older changes are deleted.

## A gap, and Copy again

A destination that is away longer than changes are kept has missed some of them. Its connector stops,
shows **Needs a new copy**, and we alert you. It never skips ahead on its own.

**Copy again** (or `snoutdata pheme connector copy-again c_a1b2c3d4`) sends every row of its tables once
more, as `read` changes, then the changes from there. Your destination gets rows it may already have, so
write by key.

A new connector starts the same way: a first copy of every row, then the changes. To start with the
changes from now instead, turn off **Copy existing rows first** (`--copy-mode none`).

## From another database into your project

A change stream can also run the other way. It copies the tables you name from another database into your
project, then follows every change. We can run it, or you run it in your own network when that database is private.
Every step is in [From another database into your project](./from-another-database.md).

## Pause one destination

**Pause** stops one destination and leaves the others running. Changes are kept for it as long as you keep
changes: resume within that time and it goes on from where it stopped. After that it needs a new copy.

## Turn it off

**Turn off**, or `snoutdata pheme disable`. Delivery stops and the stream's place in your database goes.
Connectors and their settings are kept; when you turn it on again, each starts with a new first copy.

Remove one connector with **Remove**, or `snoutdata pheme connector remove c_a1b2c3d4`: its settings and
secret are deleted.
