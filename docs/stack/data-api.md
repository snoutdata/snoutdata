---
id: data-api
title: REST and GraphQL
sidebar_label: REST and GraphQL
---

# REST and GraphQL

Your schema becomes an API. `https://<ref>.api.snoutdata.com/v1/data` serves REST over your tables,
views and functions, and `/v1/graph` serves the same data over GraphQL, both generated from the
database rather than written by you, and both governed by the same row-level security as a query.

**It is on every plan, including free**, and it is a switch you throw:

```bash
snoutdata products enable data-api
```

Or use the switch under the project's Data API tab in the dashboard, on its Settings tab. Its Docs tab is the reference for your own tables, with `@snoutdata/client` snippets for each one.

## REST, with no dependency

Two headers and a URL. Filters, ordering and paging are query parameters:

```bash
curl "https://<ref>.api.snoutdata.com/v1/data/todos?select=id,title&done=eq.false&order=id.desc&limit=20" \
  -H "Snout-Key: <your app key>" \
  -H "Authorization: Bearer <your app key>"
```

```bash
curl -X POST "https://<ref>.api.snoutdata.com/v1/data/todos" \
  -H "Snout-Key: <your app key>" \
  -H "Authorization: Bearer <your app key>" \
  -H "Content-Type: application/json" \
  -H "Prefer: return=representation" \
  -d '{"title":"write the docs","done":false}'
```

A few that save a round trip: `Prefer: return=representation` gives you the row back,
`Prefer: resolution=merge-duplicates` makes a POST an upsert, `select=*,author(*)` embeds a
related row through a foreign key, and `Range: 0-19` with `Prefer: count=exact` pages with a total.

## GraphQL, the same data and the same policies

```bash
curl -X POST "https://<ref>.api.snoutdata.com/v1/graph" \
  -H "Snout-Key: <your app key>" \
  -H "Authorization: Bearer <your app key>" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ todosCollection(filter: {done: {eq: false}}) { edges { node { id title } } } }"}'
```

The schema is derived from your tables and their foreign keys. Nothing to define, nothing to keep
in step. [GraphQL](/stack/graphql) covers filtering, paging, mutations, functions, and the comments that
rename and extend the schema, including switching introspection on for GraphiQL and code
generators.

## What decides who sees what

**Row-level security, on every read and every write.** Not application code that could be asked to
skip it:

```sql
alter table public.todos enable row level security;

create policy "a todo belongs to whoever made it"
  on public.todos for select
  using (owner_id = snout_identity.user_id());
```

A table with **no policy returns nothing** to the app key. That is the safe default and it is
also the commonest reason a new project's first query comes back empty, so it is worth saying
outright rather than leaving somebody to debug it.

Signed out, the app key goes in both headers. Once a user signs in, **their** access token goes
in `Authorization` and `Snout-Key` stays as it was: that is what makes `snout_identity.user_id()` the person rather
than nobody. The server key bypasses policies entirely and belongs on a server you control
and nowhere else.

Turning the data API on lists any table in `public` that would be open to the app key with row level
security off, and asks before going on. [Roles and grants](/stack/roles) says which role each request
runs as, what a new table is granted, and how to keep `public` closed until you grant each table.

## Which tables appear

The ones in the schemas the API is exposed on (`public` by default). A table you do not want on the
API does not have to be there: keep it in a schema the API does not serve, and it is reachable from
your own connection and nothing else.

## How long a request may run

A request through the data API runs as `snout_app` or `snout_member`, and each has a statement timeout:
**3 seconds for `snout_app`, 8 seconds for a signed-in user**, the same as other hosted Postgres
services. Past it the request answers `500` with code `57014` ("canceling statement due to
statement timeout") and the database connection is free again. A function that needs longer can
say so for itself (`create function ... set statement_timeout = '30s'`), or you can change a role's
for the whole project, which we then leave alone:

```sql
alter role snout_member set statement_timeout = '15s';
notify pgrst, 'reload config';
```

Your own connections (`DATABASE_URL`, `psql`, the SQL editor) are not limited by these.

## Types for your codebase

```bash
snoutdata gen types typescript > database.types.ts
```

Generated from the live schema, so a column you renamed shows up as a type error rather than a
runtime surprise.

## The one rough edge, stated

**Nothing reports that the data API is up yet.** Switching it on writes a desire, and the container
arrives when the project next restarts, so there is a gap between asking and answering with no
field that says "nearly". If a call 404s shortly after you enabled it, that is what you are
seeing.

## Also read

- [The project API](/stack/api), for the two keys and every path prefix.
- [Authentication](/stack/auth), which issues the tokens these policies read.
- [Realtime](/stack/realtime), for the same rows arriving as they change.
