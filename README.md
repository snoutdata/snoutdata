<p align="center">
  <img src="https://raw.githubusercontent.com/snoutdata/.github/main/assets/logo.png" alt="SnoutData" width="180" />
</p>

<h3 align="center">Where your agents meet your data</h3>

<p align="center">
  A full-stack cloud backend to build on. SnoutData Studio, a desktop workbench to explore your data and work with coding agents.<br/>
  <b>For developers and businesses of every size.</b>
</p>

<p align="center">
  <a href="https://snoutdata.com">Website</a> ·
  <a href="https://docs.snoutdata.com">Docs</a> ·
  <a href="https://dashboard.snoutdata.com">Dashboard</a> ·
  <a href="https://snoutdata.com/blog">Blog</a> ·
  <a href="https://snoutdata.com/download">Download</a>
</p>

## SnoutData Cloud

Your app's backend in one project: **Postgres 19** with **auth**, **file storage**, **realtime**,
a **REST and GraphQL API**, **Snout Functions** (your own TypeScript), **timeseries** and **push
notifications** to iPhone, Android and the web. It sleeps when idle and wakes on the next
connection.

Push is [Snout Push](https://github.com/snoutdata/snout-push) (Apache-2.0): send from SQL or one
API, with the devices, the queue and the delivery log as tables in your own database.
[Push notifications](https://docs.snoutdata.com/stack/push).

Your app talks to it with [`@snoutdata/client`](https://github.com/snoutdata/snout-client) (Apache-2.0),
or over plain HTTP.
[Get started](https://docs.snoutdata.com/cloud/getting-started).

### The `snoutdata` CLI

You set up and run a project from a terminal, yours or your coding agent's:

```bash
npx snoutdata login
npx snoutdata init --env        # a project, and DATABASE_URL in .env
npx snoutdata functions deploy hello
npx -y snoutdata mcp            # the same operations as MCP tools for your agent
```

Its source is on GitHub at **[snoutdata/snout-cli](https://github.com/snoutdata/snout-cli)**,
open source under the Apache License 2.0: read it, build it, file issues against it. It is built to be driven by a program as much as by a
person:

- **`--json` everywhere**, with exactly one JSON value on stdout, so a pipe into `jq` needs no
  filtering. A failure is JSON too: `{"ok":false,"code":"...","error":"..."}`.
- **Typed exit codes**, so a caller knows whether to retry, sign in again or give up.
- **No prompts** outside a terminal. A command that would have to ask names the flag to pass and
  exits instead of hanging your CI.
- **An MCP server built in**, so Claude Code, Codex or opencode get the same operations as tools.
- **One bundled file, no dependencies**, so `npx snoutdata` is a download rather than an install.

[CLI reference](https://docs.snoutdata.com/developers/cli).

## SnoutData Studio

A workbench for every database and cloud log you already have, with your own coding agent running
inside it.

- **Many database engines**, relational, document and vector, plus **CloudWatch, Azure Monitor
  and Google Cloud logs** queried with SQL.
- **Claude Code, Codex and opencode** run in a dock inside the app with your connections handed
  over. The agent never receives your credentials; they stay in your OS keychain.
- **Data flows** bring in files, PDFs, web pages, S3 buckets and log groups, and keep them up to date
  on a schedule.
- **Orbit** draws your database as a 3D world with the live traffic on it.
- **Move a database** between your computer and SnoutData Cloud, in either direction, with every
  table's row count checked on both sides.

Its source is on GitHub at **[snoutdata/studio](https://github.com/snoutdata/studio)**, under the
Apache License 2.0, and the installers for Windows, macOS and Linux are on its
[releases](https://github.com/snoutdata/studio/releases/latest). Data Flows and Liby, the
assistant's butterfly, ship in the official build at no charge and are not in the source.
[Download](https://snoutdata.com/download).

<p align="center">
  <a href="https://raw.githubusercontent.com/snoutdata/.github/main/assets/screenshots/orbit.png"><img src="https://raw.githubusercontent.com/snoutdata/.github/main/assets/screenshots/orbit.png" alt="SnoutData Orbit drawing a 500-table Postgres database as a 3D world, with live queries moving through it" width="100%" /></a>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/snoutdata/.github/main/assets/screenshots/agent-console.png"><img src="https://raw.githubusercontent.com/snoutdata/.github/main/assets/screenshots/agent-console.png" alt="Claude Code running inside SnoutData and building a live dashboard" width="100%" /></a>
      <p><b>Your agent, in the app</b><br/><sub>Claude Code in the dock, asked for a dashboard, building it in the window.</sub></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/snoutdata/.github/main/assets/screenshots/move-database.png"><img src="https://raw.githubusercontent.com/snoutdata/.github/main/assets/screenshots/move-database.png" alt="Move a database: a local Postgres going into a new SnoutData Cloud project" width="100%" /></a>
      <p><b>Move a database</b><br/><sub>A local Postgres into a new cloud project, checked on both ends first.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/snoutdata/.github/main/assets/screenshots/agent-build-report.png"><img src="https://raw.githubusercontent.com/snoutdata/.github/main/assets/screenshots/agent-build-report.png" alt="The AI assistant building a multi-table sales report grounded in the real schema" width="100%" /></a>
      <p><b>Schema-grounded SQL</b><br/><sub>Ask in plain English; the assistant reads your live tables and foreign keys.</sub></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/snoutdata/.github/main/assets/screenshots/table-telemetry.png"><img src="https://raw.githubusercontent.com/snoutdata/.github/main/assets/screenshots/table-telemetry.png" alt="The per-table view showing storage, schema facts and recent queries" width="100%" /></a>
      <p><b>Know your tables at a glance</b><br/><sub>Storage, keys, indexes and the queries that touched it.</sub></p>
    </td>
  </tr>
</table>

## Why we're open source

If you're trusting us with your data, we think it's only fair that you can see what happens to it.

We publish the source code behind our stack so you can look under the hood, understand the decisions we've made and hold us accountable for what we say.

We also believe you should have the freedom to run it yourself. Whether you choose SnoutData Cloud or prefer to keep everything on your own infrastructure, that choice should always be yours.

Like many developers, we've spent much of our careers building things with open-source software. A good part of what we've built at SnoutData wouldn't exist without it. We'd like to give others the same opportunity to build something of their own with our work.

If you find SnoutData useful, a [star](https://github.com/snoutdata/snoutdata) helps others discover it. Feedback, ideas and contributions are always welcome.

## Repositories

| Repository | What it is |
| --- | --- |
| [snoutdata/snoutdata](https://github.com/snoutdata/snoutdata) | This one: the docs, runnable examples, and everything in one place |
| [snoutdata/studio](https://github.com/snoutdata/studio) | Source code and releases for SnoutData Studio, the desktop workbench |
| [snoutdata/snout-cli](https://github.com/snoutdata/snout-cli) | The `snoutdata` CLI and its MCP server |
| [snoutdata/snout-client](https://github.com/snoutdata/snout-client) | `@snoutdata/client`, the JavaScript client for a SnoutData Cloud project |
| [snoutdata/snout-stack](https://github.com/snoutdata/snout-stack) | The whole stack runs on your own machine with Docker Compose. Everything behind one gateway |
| [snoutdata/snouttime](https://github.com/snoutdata/snouttime) | The time-series extension for Postgres in every SnoutData Cloud project |
| [snoutdata/snout-storage](https://github.com/snoutdata/snout-storage) | File storage for a SnoutData Cloud project: buckets and files in S3, access by row-level security |
| [snoutdata/snout-images](https://github.com/snoutdata/snout-images) | Image resizing for SnoutData Cloud storage: imgproxy, unmodified and pinned, with our defaults |
| [snoutdata/snout-push](https://github.com/snoutdata/snout-push) | Push notifications for iPhone, Android and the web, sent from your database |
| [snoutdata/snout-realtime](https://github.com/snoutdata/snout-realtime) | Realtime over WebSockets: broadcast, presence and database changes, with row-level security |
| [snoutdata/snout-auth](https://github.com/snoutdata/snout-auth) | Sign-up, sign-in, multi-factor, OAuth and SAML single sign-on, with your users in your own Postgres |
| [snoutdata/snout-utils](https://github.com/snoutdata/snout-utils) | Superuser-only Postgres statements, delegated to the database owner |
| [snoutdata/snout-net](https://github.com/snoutdata/snout-net) | HTTP requests from SQL, sent by a background worker once the transaction commits |
| [snoutdata/snout-graphql](https://github.com/snoutdata/snout-graphql) | GraphQL answered inside Postgres, from the database's own schema |
| [snoutdata/snout-oauth](https://github.com/snoutdata/snout-oauth) | Sign in to Postgres 18 as yourself: the OAuth token validator inside the database |
| [snoutdata/snout-functions](https://github.com/snoutdata/snout-functions) | Functions runtime: TypeScript on Deno's web platform, each function in V8 isolates of its own |
| [snoutdata/snout-containers](https://github.com/snoutdata/snout-containers) | Runs OCI containers with gVisor, project-isolated networks, resource limits, restarts, and logs |
| [snoutdata/snout-lepis](https://github.com/snoutdata/snout-lepis) | Distributed Postgres across plain Postgres nodes, behind a wire-protocol router |
| [snoutdata/snout-psyche](https://github.com/snoutdata/snout-psyche) | The AI gateway for the whole stack: your own provider keys, with usage in your own Postgres |
| [snoutdata/snout-metis](https://github.com/snoutdata/snout-metis) | Placement and routing for the stack's services: which copies run on which hosts, and the table every router balances from |
| [snoutdata/snout-pheme](https://github.com/snoutdata/snout-pheme) | Sends every change in your database to SQS, RabbitMQ, a webhook or another database |
| [snoutdata/apt](https://github.com/snoutdata/apt) | The signed Debian/Ubuntu apt repository |

## License

The [examples](./examples) are under the [MIT License](./LICENSE). The [docs](./docs) are under
[CC BY 4.0](./docs/LICENSE). Every other repository carries its own licence.

Contributions are welcome: see [CONTRIBUTING.md](./CONTRIBUTING.md).
