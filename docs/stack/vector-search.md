---
id: vector-search
title: Vector search
sidebar_label: Vector search
description: Semantic search in your Postgres with pgvector, with the embeddings kept filled by the project's AI gateway. Set up a vector column once; new and changed rows are embedded within seconds, and you search with plain SQL.
---

# Vector search

Every project has [pgvector](/stack/extensions), so a table can hold embeddings next to the rows
they describe and be searched by meaning with plain SQL. What usually takes work is keeping those
embeddings current. In a SnoutData project, the [AI gateway](/stack/psyche#automatic-embeddings)
does it for you: name the text column, the vector column and a model once, and every row added or
changed is embedded within seconds.

## 1. A table with a vector column

The vector's size is the model's: 1024 for Cohere's `embed-multilingual-v3`, 1536 for OpenAI's
`text-embedding-3-small`, and so on. `model_column` is optional; it records which model made each
vector.

```sql
create table articles (
	id bigint generated always as identity primary key,
	title text not null,
	body text not null,
	-- what gets embedded; a generated column can join several
	search_text text generated always as (title || E'\n\n' || body) stored,
	embedding vector(1024),
	embedding_model text
);
```

## 2. Add an embedding model

On the dashboard, open the project's **AI** page, then **Models**, and add an embedding model: one of
SnoutData AI's (it counts against your plan's AI, like Studio), or one on your own provider key
(OpenAI, Cohere on Amazon Bedrock, any OpenAI-style server). Its name in the project, below
`cohere-multilingual`, is the name you give it there.

## 3. Keep the column filled

In the **AI** page's **Embeddings** tab choose the table's vector column, its text column and the
model, or run the same as the table's owner:

```sql
select psyche.embed_column(
	'public.articles', 'search_text', 'embedding',
	model => 'cohere-multilingual',
	input_type => 'search_document',  -- Cohere only: these are documents
	model_column => 'embedding_model'
);
```

The rows already there are embedded first, then each new row and each row whose text changes. A
change of text empties the vector in the same statement, so no row is ever searched with the vector
of its old text. `select * from psyche.embed_status()` shows each column's model, the rows still to
embed and the last error; the tab shows the same.

**The model is part of the data.** Vectors from two models never compare. The column keeps the model
it was set up with, the tab shows it, and the column stops with a message if that model name is later
pointed at another model. To change models, call `embed_column` again with `reembed => true`: it
empties the column and embeds every row again.

## 4. Search

Embed the question with **the same model**, then order by distance. From your app, with
[`@snoutdata/client`](/stack/api):

```ts
const { data } = await db.ai.embed({
	model: 'cohere-multilingual',
	input: question,
	input_type: 'search_query', // Cohere only: this is a query
});
const vector = data!.data[0].embedding;
```

Or from any language, `POST https://<ref>.api.snoutdata.com/ai/v1/embeddings` with the same body
(OpenAI's format). Then pass the vector to SQL, here as a function your app calls through the
[data API](/stack/data-api):

```sql
create function search_articles(query vector(1024), max_rows int default 10)
returns table (id bigint, title text, distance float8)
language sql stable as $$
	select id, title, embedding <=> query as distance
	from articles
	where embedding is not null
	order by embedding <=> query
	limit max_rows
$$;
```

```ts
const { data: hits } = await db.rpc('search_articles', { query: JSON.stringify(vector) });
```

The vector goes as text (`[0.012,-0.034,...]`), which is pgvector's own format.

`<=>` is cosine distance (0 is the same direction, 2 the opposite); `<#>` is negative inner product
and `<->` Euclidean distance. Use the one your model's documentation recommends; cosine is right for
most.

### Filters go inside the search

Put a filter in the same `where` as the distance (`where embedding is not null and tenant_id = $1`),
never on the top ten afterwards: filtering after the limit can leave you with nothing.

### When to add an index

Without an index, Postgres compares the query with every row. That is exact and, up to a few hundred
thousand rows, fast enough. Past that, add an HNSW index for the distance you use:

```sql
create index on articles using hnsw (embedding vector_cosine_ops);
```

An HNSW search is approximate, and a selective filter can make it return fewer rows than asked; on a
filtered search, `set hnsw.iterative_scan = relaxed_order` lets it keep looking.

### Words and meaning together

A vector finds what means the same; a word search finds the exact term, a product code or a name.
Many apps rank by both. Postgres full-text search and `pg_trgm` (for typos) sit in the same table:

```sql
alter table articles add column fts tsvector
	generated always as (to_tsvector('simple', search_text)) stored;
create index on articles using gin (fts);
```

Search each way, then merge the two lists in SQL, for example by summing `1 / (60 + rank)` from each
(reciprocal rank fusion).

## What it costs

Each batch of up to 96 rows is one ordinary call through the gateway: it appears in the AI page's
request log and counts against the project's AI budgets. A SnoutData AI model counts against your
plan's AI; a model on your own key is billed by its provider. The searches themselves run in your
database and cost nothing extra.

The [AI gateway's page](/stack/psyche#automatic-embeddings) has the details: rows the model refuses,
retries, the admin API, and exactly what `embed_column` changes on your table.
