---
id: changelog
title: SnoutData Cloud changelog
sidebar_label: Changelog
description: What changed in SnoutData Cloud, dated and newest first. The dashboard, hosted projects, the snoutdata CLI and @snoutdata/client.
---

# SnoutData Cloud changelog

What changed in SnoutData Cloud: the dashboard, your hosted projects, the `snoutdata` CLI and
`@snoutdata/client`. Newest first. Studio, the desktop app, has
[its own changelog](../changelog).

## 2026-12-13

- Adding a model ends on what your app needs: the base URL, the model's name and a key for just that
  model, shown once. Bedrock embedding models added by the guide now serve `/embeddings`.
  `snoutdata ai keys create` takes `--env` and `--copy`.
- **SnoutData is in Claude's connector directory.** Open
  [SnoutData in Claude](https://claude.ai/directory/connectors/snoutdata) or search for it under
  Connectors, choose Connect and sign in with your SnoutData account. Other MCP apps connect with the
  address `https://mcp.snoutdata.com/mcp`. [How to connect](./chat-apps.md).

## 2026-12-12

- Automatic embeddings: on the AI page's new Embeddings tab, or with `psyche.embed_column` in SQL, name a
  text column, a vector column and a model, and the project's AI gateway keeps the vectors filled as rows
  are added and their text changes. Each column keeps one model, and the tab shows which, so search
  queries can be embedded with the same one.

## 2026-12-11

- Autoscaling: on the Scaling page, a project on Pro or Business, or with its own servers, sets when it adds
  or removes instances and, with its own servers, its smallest and largest server size. It is on by default:
  an instance is added after 10 minutes at 70 % CPU and removed after 6 hours under 25 %, within the plan's
  limits.

## 2026-12-09

- While a project's database is restarting or scaling, a new connection is refused with SQLSTATE `57P03`,
  "the database cannot be reached right now: it may be restarting or scaling", detail
  `LEPIS-HOME-UNREACHABLE`. Drivers and connection pools retry on it.

## 2026-12-08

- The assistant in Slack can run read queries in a direct message: she shows you each query on a card and
  runs it when you allow it.

## 2026-12-07

- SnoutData in Slack: add the app to a workspace, connect your account, and ask the assistant about your
  projects in a channel or a direct message. `/snoutdata alerts <project ref>` sends a project's
  alerts to a channel, and a mention in an alert's thread asks about it.
  [Liby in Slack](./slack.md) shows each step.
- The assistant can create a project for you, in the dashboard or in Slack, once you allow it.
- Access tokens now work for accounts that sign in with single sign-on.
- You can set how many clients may connect to a project at once, from 20 up to 5,000 on a paid plan
  (500 on Free), on the dashboard's Connection pooling card or with `snoutdata db pool clients`. A
  client waiting in the pool holds no database connection, so this costs memory in the pool, not in
  your database.

## 2026-12-05

- Turning on the data API lists any table in `public` the app key could read and change with row
  level security off, and asks before going on. `snoutdata db logins` makes a database login for a
  service with only the grants it needs. Turning on auth keeps the default grants a project
  removed. The CLI tries a read again when the network edge gives no answer, and names the host and
  ray id when it fails.
- Users who sign in to your own app can use Realtime: register your backend's public signing key
  with `snoutdata keys signing set` (a JWKS URL, a JWKS file or a PEM), and Realtime accepts the
  tokens it signs, with your own claims in `snout_identity.claims()`. In `@snoutdata/client`,
  `realtime.accessToken` joins with them.
- Tokens your backend signs with a registered signing key also work with the data API and storage
  while Realtime is on for the project. Before a database router or the front door restarts, open
  connections are told with error `57P01`, so clients connect again at once. A login without
  CONNECT on the database is told how to grant it.

## 2026-12-02

- **Container logs keep what matters.** A line repeated within a minute is kept once with a count,
  and a container's last five minutes are kept when it stops, even past the day's allowance.
- **Each container's memory over time.** The Memory button draws the last 24 hours or 7 days, with
  each time it ran out of memory.
- **On your own server, set the memory of each part.** In Resources, cap the database, each service
  and each container.
- **Team owners can now remove their team** from Team billing.

## 2026-12-01

- **Your project page shows your containers, and your own server as yours.** Each container is on
  the stack map, in Services and in Resources, with its memory cap and what it holds; one that ran
  out of memory turns the status amber and says when. On a paid plan's own server every service is
  shown as your project's, a service your project does not use reads Off (Functions: No functions
  deployed), Resources shows everything the server runs, and Your servers splits its memory into
  what the server keeps, services, databases and what is free.
- **Resources on your own server shows what each part uses, measured by the server.** Nothing is set
  aside per part: the database, each container and each service show what they use now (a container
  against its memory cap), Reserved is what the server uses to run your project, and Free is what is
  left for any part to use.

## 2026-11-30

- **SnoutData is in ChatGPT's plugin directory.** Open
  [SnoutData in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af8b83560c08191b429e364eae3c294)
  or search for it under Plugins, choose Try in chat and sign in with your SnoutData account.
  Claude and other MCP apps connect with the address `https://mcp.snoutdata.com/mcp`.
  [How to connect](./chat-apps.md).

## 2026-11-27

- **Realtime has a switch, and starts off.** Turn it on from your project's Realtime tab, Studio's
  project tab, or `snoutdata products enable realtime`. It starts within about a minute, and turning
  it off leaves your publication and tables as they are. What each plan gets stays the same: signals
  and the roster on every plan, table changes on Plus, Pro and Business.

- **On dedicated servers, only the services your projects use run.** Storage and image resizing run
  while a project on the server has Storage on, Realtime while one has Realtime on, Functions while
  one has a function, and Containers while one has a container. The memory they would reserve goes
  to your services, and the Resources card shows only what runs.

## 2026-11-26

- **A Resources card on the project overview.** Under Storage, one bar for each part of your
  project, the database and each service: what it reserves of your servers' memory and what it
  uses. Click a bar to see where each copy runs and the most it used recently. On dedicated servers
  it also shows what the server keeps for itself and the services it runs beside your projects.

## 2026-11-22

- **A self-hosted stack's metadata store runs Postgres 19.** The small database storage and
  Realtime keep their list of projects in now runs 19, on a volume of its own, `metadata-data-19`.
  It holds nothing of yours: `setup` registers the project again on the next start, and the
  `metadata-data-18` volume is left as it was, for you to remove.

- **Project alert emails look like the rest of our mail.** An alert about your project now arrives
  in the same layout as the pause notices, with a button to the project and a line saying why you
  got it.

- **Every project on SnoutData Cloud runs Postgres 19.** Projects made before 2026-11-21 were
  upgraded in place, with their data, statistics and backups.

## 2026-11-21

- **New projects on SnoutData Cloud run Postgres 19.** A project created from today runs Postgres
  19.0, with data checksums on. New to build with: `REPACK`, `INSERT ... ON CONFLICT DO SELECT`,
  `IGNORE NULLS` and `COPY ... (FORMAT json)`.

- **A new self-hosted stack runs Postgres 19 too.** The [self-hosted stack](/stack/self-hosting)'s
  database image is `ghcr.io/snoutdata/snoutpod-postgres:19`, for amd64 and arm64.

## 2026-11-19

- **The security page corrected on where things run.** It said everything ran on AWS in Oregon.
  Since October 2026 the control plane, which holds your account, project metadata, your deployed
  function code and its encrypted secrets, and function logs, has run on Oracle Cloud in Toronto,
  Canada, with a standby on AWS in Oregon; your projects and their backups have not moved. The page
  now says so, and names who else handles hosted data: Cloudflare (API traffic in transit, and Sites
  files) and AWS Bedrock (the assistant's models). It also no longer says our health checks cannot
  report their own failure: an independent heartbeat has watched them since November 7. The CSA
  CAIQ it offers is being brought up to date for a public CSA STAR Level 1 listing.
  [Security](security#where-it-runs).

## 2026-11-18

- **Resume starts a paused project.** A paused Free project starts when you resume it: **Resume** on
  the dashboard, or `snoutdata projects resume`. A connection to a paused project is refused, and the
  refusal names that command. The CLI says so before it connects. A project on a server of its own
  takes about 100 seconds to resume, since its server starts first.
  [Pausing](limits#pausing-and-waking).
- **Clusters are on Pro and Business.** Clustering is on Pro (five slots) and Business; a Free or
  Plus project is one database.
  [Lepis on SnoutData Cloud](../stack/lepis/cloud).
- **New plan prices.** Plus is $15 a month and Pro is $30 a month. Business is $100 a month with 5
  seats included, and $20 a month for each seat after that. What each plan includes is the same.
  [Pricing](https://snoutdata.com/pricing).

## 2026-11-16

- **The assistant checks its own work.** After it writes a table's policies or publishes a site, the
  assistant in the dashboard reads the table the way your app does, with the app key, and reads the
  published page back before it tells you it works. The policies and grants it writes name the roles
  your project's keys carry: `snout_app` for the app key, `snout_member` for a signed-in person.
- **A policy or grant written to `anon`, `authenticated` or `service_role` reaches your keys.** It is
  written to `snout_app`, `snout_member` or `snout_server` as you make it, so a policy copied from a
  tutorial lets the app key read what it says.
- **A site's files can be read from any origin.** Sites at `<name>.snoutpages.dev` send
  `Access-Control-Allow-Origin: *`.
- **Sites: publish your front end at `<name>.snoutpages.dev`.** A project's HTML, CSS and JavaScript,
  or a built single-page app, served by SnoutData: from the new **Sites** page in the dashboard (a
  folder or one HTML file), with `snoutdata sites deploy dist --name my-app`, or by asking the
  assistant to build and publish it. Roll back to an earlier deployment from the same page. Sites per
  project: 1 on Free, 2 on Plus, 5 on Pro, 50 on Business. For development and demos, not for
  production yet. [Sites](/stack/sites).
- **A dedicated project shows its own servers.** Scaling (under Stack) has a Your servers section: each
  server's zone, size, whether it is live, its memory (what the server keeps, the databases, the
  services and what is free), how busy its CPU is, and how many more copies of each of the project's
  services fit. A project on shared servers shows whether it has room to grow in its region.
- **Recent pages are in search.** Search (Ctrl+K or Cmd+K) in the dashboard opens on the last three
  pages you visited.
- **Your projects come first in the side menu,** as a card above the pages. Inside a project the side menu
  has a light green tint.

## 2026-11-15

- **The assistant suggests your next step.** The assistant's first suggestions in the dashboard follow
  what your project has: open alerts, tables without row-level security, a first table or function when
  there is none, sign-in when it is off, and questions about the tables you have.

## 2026-11-14

- **Project names are letters, numbers, hyphens and underscores.** A new project's name starts with a
  letter or number and has no spaces, in the dashboard, Studio, the CLI and the API alike. The form shows
  the rule while you type.
- **Testing a function from a chat is a read or a write.** In ChatGPT and Claude, a GET to your function
  runs without asking; a request with a body asks first.
- **Connecting an app shows which account it gets.** The consent page names the signed-in account,
  with "Use another account" beside it.
- **Sign in with a password.** The dashboard also signs in with an email and a password, for
  accounts that have one.
- **A welcome, and a tour.** The dashboard now opens, once per account, on a welcome that shows
  where everything starts (a project) and the three steps from there: create it, connect your app,
  build your backend. "Show me around" walks you through the home page, and you can take the tour
  again any time from the account menu or the search (Ctrl K, or Cmd K on a Mac). An account with no project yet sees
  a Create your first project card at the top of its home page, and Settings, Getting started,
  shows the welcome again.
- **Build your backend from ChatGPT or Claude.** Connect SnoutData to ChatGPT, Claude or any app
  that speaks MCP at `https://mcp.snoutdata.com/mcp`, sign in with your SnoutData account, and the
  chat creates projects, writes tables with row-level security, deploys and tests functions and
  sets up auth, with a card for each result. Connected apps are listed on the Access tokens page,
  where one click disconnects them. [How to connect](./chat-apps.md).
- **The assistant sees each table's row-level security.** When it reads your schema it is told whether
  row-level security is on for each table and every policy on it, so what it says about who can
  read a table matches your database.

## 2026-11-13

- **Your language follows your account.** The language you pick in the dashboard's account menu is
  kept on your account, so the dashboard opens in it on any browser or device you sign in from.
- **Test a function from the dashboard.** Under Functions, Code, Test runs the deployed function
  once with the method, path, headers and body you write, called with the app key or the server
  key, and shows its status, answer and what it printed.
- **Functions, Code opens on your first function's code**, also when you come to it from Deployed.
- **The dashboard's own dropdowns.** Every list you pick from opens a menu in the dashboard's style
  instead of the browser's, and typing jumps to an option.

## 2026-11-12

- **A function's log says when the runtime stopped a call.** A call stopped at the function's memory
  limit, one that ran past its wall clock limit (while the function was still starting, too) and a
  response cut off at that limit each write an error line to the function's log, naming the limit.
- **The dashboard's assistant builds with you.** It can now work on your database, write and deploy
  your functions, turn on auth and set it up, and show you each change on the page as it makes it. It
  asks before every change, and always before anything that removes data.
- **A function editor on the dashboard**, under Functions, Code.
- **[Host your front end](../stack/host-your-front-end)**: putting your app's front end on Cloudflare
  Pages, Vercel or Netlify.

## 2026-11-11

- **Functions resolve DNS with the fixes for RUSTSEC-2026-0487, 0489, 0490 and 0491.** The DNS library
  behind `fetch` and `Deno.resolveDns` in a function carries them.

## 2026-11-10

- **SnoutData AI inside a project.** Add the models in your plan to a project's AI gateway from AI, Models.
  They sit beside your own keys and in your routes, and calls are paid from your plan.
- **Internet control for each model.** From AI, Models, choose whether a model reaches nothing, only
  its provider, or its provider and the web. Web search and fetch tools need the last.
- **Routes and every model setting on the dashboard.** A new Routes tab in AI lets you name a group
  of models, choose how calls are shared between them and set what each must meet. Editing a model
  covers its prices, limits per minute, what it can take and who may use it. Rate limits and
  key expiry are there too.
- **Grant a model to chosen users and groups.** A model set to "Only those granted access" lists
  who it is granted to in its editor, on the dashboard and in Studio, where you add a user or a
  group and take a grant back. The admin API does the same at `/ai/v1/admin/grants`.
- **Functions run SQLite 3.54.1.** What a function opens with `node:sqlite`, Deno KV, `localStorage` or
  the Cache API is SQLite 3.54.1, which fixes CVE-2026-119375.

## 2026-11-09

- **The Team screen tells an owner when members exceed paid seats**, and how many to remove.
- **A failed renewal keeps your plan while the card is retried.** Your plan, or your team's, returns to
  Free when the retries end without a payment.
- **An account is deleted once its projects are.** Delete account in your profile sends you to your
  projects first, and is available when none remain.
- **The dashboard's assistant logs its conversations for 30 days to improve the service.** Nothing is
  logged in Studio. The [Privacy Policy](https://snoutdata.com/privacy) has the details.

## 2026-11-08

- **The dashboard is in English, French, Spanish and Portuguese.** It opens in your browser's
  language; pick another under Language in the account menu and it is kept, on the dashboard and on
  snoutdata.com alike. The assistant answers in your language too.
- **The Language list opens when you ask for it.** Point at or click Language in the account menu and
  the list appears beside it.

## 2026-11-07

- **Backups and recovery and the dashboard's Plan page say plainly when writes can be lost:** only if the cloud provider loses a server's disk or a whole availability zone, a rare and
  catastrophic failure, and the Terms of Service (section 13) say the same.

## 2026-11-06

- **Adding a node to a cluster with spread tables finishes on its own.** The move compares every row
  it hands over, then each node clears what it no longer owns.
- **A project's Permissions page lists the people invited to its team,** who get the team default when
  they join.
- **Rate an answer in the dashboard's assistant.** Thumbs up or down under an answer, and after a thumbs
  down you can tell us what you were trying to do.
- **A planned restart of the database front door shows in your project's alerts,** on the dashboard, in
  the CLI and on your alert hooks.
- **A project's connection pool grows with its plan.** Free has 20 database connections for 500 clients
  at once, Plus 40 for 1,000, and Pro 80 for 2,000. [Connection pooling](./connection-pooling).
- **A cluster's router holds the same number on each node,** and a client waits its turn for a connection.
- **`snoutdata cluster status` shows the pool mode,** the same one `cluster settings` and `--json` report.
- **A cluster's router that has been gone for an hour leaves its router list.**
- **Docs: [a map of a cluster](../stack/lepis/overview)**, from the front door to the nodes and their
  backups, and [connection pooling on a cluster](../stack/lepis/operations#connection-pooling).
- **Docs: [connection pooling](./connection-pooling)** on a plain project, and `snoutdata db pool` in
  the [CLI reference](../developers/cli#db-pool).

## 2026-11-05

- **A new version of the database front door leaves open connections alone.** It takes the new
  connections, and the version it replaced keeps the open ones until they end, for up to 6 hours.
- **A connection error says only that the project cannot be reached,** and to try again in a moment.
- **Every project has a connection pool.** Clients share a few database connections and hold one only
  during a transaction. Session mode keeps each client on its own, for LISTEN, temporary tables that
  outlive a transaction, session advisory locks and SQL `PREPARE`: `snoutdata db pool session`, or
  Settings, Connection pooling. A cluster's is `snoutdata cluster settings --pool-mode session`, or its
  Connection pooling card.
- **pgJDBC gets its rows from the first statement of a transaction through a cluster's router**, when
  that statement names no table.
- **A project without storage keeps a clean Postgres log.** Its size reading asks about storage only
  when the project has it.
- **A dedicated project moves up a size when its data outgrows memory.** Data read back from disk soon
  after leaving memory counts as pressure on the server, along with busy CPUs and low available memory.
- **`snoutdata` names what it could not reach.** A network failure says the address and the reason, and
  a read that fails on the network is tried again.
- **`snoutdata upgrade` on a global npm install.** It recognises the install and upgrades it with npm.
- **Settings, Permissions shows the page again.** It had been blank for every project since it
  shipped on 2026-11-04.
- **Settings, Permissions picks a team from tiles.** "Shared with" lists Just me and each of your
  teams as a choice, then Developer or Viewer for what the team starts with, and its button says
  what it does: Share with, Move it to, or Stop sharing.
- **A project's page tabs mark the current one with a single pill.**
- **A password reset with a grace period.** A project has two owner logins, `<ref>_owner` and
  `<ref>_owner_b`, that take turns: a reset puts the new password on the one not in use, so the
  user name changes with the password, and the old password keeps working for a grace you choose. `snoutdata db reset-password --grace MINUTES` (default 60, up to 1440),
  and a choice in the dashboard's and Studio's reset; 0 stops the old password at once and ends its
  connections, for a leaked password. Both logins act as the owner, so what they create belongs to
  `<ref>_owner`. The reset email says until when the old password works, and Snout Containers start
  again on the new URL by themselves.
- **Containers reach your database inside their machine.** A container's `DATABASE_URL` points at
  `198.18.54.32:5432` with `sslmode=disable`, a way in that never leaves the machine the container
  runs on and that only your own project's containers can use. Your
  [IP allow-list](security#choose-which-addresses-may-connect) does not apply to it. A
  `DATABASE_URL` secret of your own should point at the same address when the project has an
  allow-list ([how](../stack/containers#the-database)).

## 2026-11-04

- **Alerts to Slack or your own webhook.** Settings, Alert destinations (or `snoutdata alerts hooks
  add <url> [--slack]`) sends every alert the owner is mailed about to up to five Slack channels or
  `https://` webhooks as well. A webhook's JSON is signed (`X-SnoutData-Signature`, HMAC-SHA256
  under a secret shown once), and each destination shows its last send.
- **Docs: [designing a high-write table](../stack/lepis/high-write-tables)**, for a table that
  grows without stopping: keys, unique constraints and upserts on a cluster, lookup tables,
  partitioning or spreading, indexes and storage. Tables and queries say how a partitioned table
  behaves on a cluster, and Limits lists metrics export and private connectivity as not built.
- **Storage on dedicated servers.** A dedicated project's storage limit now comes from its servers'
  disks instead of its plan, and rises when the disks grow.
- **Storage warnings by email.** The owner is emailed when a database reaches 70%, 85% and 95% of
  its storage limit, and when it goes read-only, with the same alert on the dashboard and in
  `snoutdata cluster alerts`. The limit shown by `usage` and the dashboard's storage card is the
  project's own, also for a teammate on a lower plan.
- **Durability warnings by email, with times.** A copy in a second zone (or a node's replica) that
  fell behind is mailed to the owner, also when it caught up again within the minute, if it lasted
  30 seconds or more. Every alert mail says when it started and ended.
- **`snoutdata usage` says where the size is heading:** growth a day over the last week and, at that
  rate, the day the plan's storage is full; from 80% it links to what happens at the limit. It also
  says what its compute and connections figures count.
- **`snoutdata cluster alerts` says when:** each alert's start and end in UTC and how long it lasted,
  or how long one still open has been going.
- **`snoutdata profile use NAME`** makes a signed-in profile this machine's default, so commands need
  no `--profile`; `snoutdata profile` says which profile a command would use and why.
- **`snoutdata --version`** says when a newer release is out, and to run `snoutdata upgrade`.
- **`cluster spread --help`** says that every unique constraint, not only the primary key, must
  include the distribution key, and that a spread is refused otherwise.
- **Docs:** which authority signs the database's certificate (Let's Encrypt, so `verify-full` works
  with the system's roots), and how psql and Node check it.
- **Run SQL from the CLI with no `psql` installed.** `snoutdata db query "SQL"` runs a statement and
  prints its rows as a table, and `snoutdata db run file.sql` runs a whole file in one transaction:
  if a statement fails, nothing is changed, and the error says which statement and which line.
  Both connect to the database themselves, as `db push` does, and take `--json`.
- **`snoutdata db slow`** lists the statements that took the most time in all, from
  `pg_stat_statements`: total and mean time, calls, rows and each one's share.
- **`snoutdata usage --tables`** lists the largest tables, with their indexes and an estimate of
  their rows, a partitioned table counted once with all its partitions.
- **A storage card on the project overview.** How much of the plan's storage the database uses,
  how fast it grew over the last seven days, and the day it is full at that rate, with a link to
  [what happens at the limit](./limits#storage-over-the-limit-means-read-only). Ask for the largest
  tables and it lists them with their indexes, a partitioned table counted once with all of its
  partitions.
- **Partitions fold under their table.** The table browser lists a partitioned table once, with
  its partitions under it, closed until you open them, each labelled as a partition with its range.
- **Cluster alerts say when.** Each alert on the Cluster page shows when it started, when it ended
  or that it is still going on, and how long it lasted.
- **Reserved schemas, kept out of your lists.** `snout_ext` (the query statistics) and `lepis` (a
  cluster's catalog) belong to SnoutData. The dashboard's table browser, API reference and
  assistant leave them out, the project's roles hold nothing in `lepis`, and
  [Extensions](../stack/extensions#reserved-schemas) says what each one is.
- **An email when the database password is reset.** Whether from `snoutdata db reset-password`,
  the dashboard or Studio, the project's owner, and on a team project everyone with Full access,
  get an email saying when the password was reset and by whom. The email never contains the
  password.
- **Plan names.** Realtime table changes, containers, your own domain and never pausing are on Plus,
  Pro and Business, and `projects show`, `products`, the dashboard, Studio and the error messages
  say so.
- **IP allow-list.** Choose which addresses may connect to a project's database: IPv4 and IPv6
  addresses and ranges, up to 50, each with a note, in Settings, Database access, or with
  `snoutdata db allow add|remove|clear`. Anyone else is turned away before they can try the
  password. An empty list, which every project starts with, lets every address in. The dashboard
  shows your own address, and the CLI warns when the list leaves it out.
- **Metrics for every server.** A project's new **Metrics** page (under Stack) shows how hard each
  of its servers is working, a minute at a time, for the last hour, day or week: CPU and memory
  against the server's limits, disk reads and writes, connections against the number allowed,
  commits and rollbacks per second, mean statement time, and how far a replica and the copy in
  another zone are behind. A cluster lists every node and replica. From a terminal,
  `snoutdata metrics` prints each figure now and its minimum, mean and maximum over the window.
  Eight days are kept. [Metrics](metrics).
- **Permissions for team projects.** Settings, Permissions shows which team a project is shared
  with, and you can change it after the project is made. Everyone on the team has a team default
  (Developer, Viewer, or chosen area by area: Database, Auth, Storage, Functions, Realtime and push,
  AI, Logs, Infrastructure), and anyone can be given access of their own, up to Full access.
  Teammates on an existing team project keep what they could already do.
- **Sign in to the database as yourself from any tool.** Log in as `snout_token` with a database
  token as the password; `snoutdata db token` prints one. Below Full access this is how a teammate
  reaches the database, the SQL editor included, and their Database permission decides what they
  can read and change.
- **The stack map fits its card.** A project spread over two zones no longer scrolls sideways: the
  map keeps room for a label only at the end of a zone where one goes.
- **Search every log.** The audit log, team history, function logs, container logs, cron job runs
  and Postgres statements each have a search box: type three characters or more and the search runs
  on the server, across the whole history, a page at a time. A field you are typing in now shows
  focus by its darker border alone.
- **Every log pages.** A project's function logs, container logs, cron job runs and heaviest
  Postgres statements show 10 at a time, newest first, with Previous, Next and a choice of 10, 25, 50
  or 100 a page, like the audit log. Each page is read from the database on its own, so a long
  history no longer loads all at once, and the cron and statement lists now reach past their old 25
  and 50.
- **Clearer project settings.** A project's **Maintenance window** card shows its hours large, the
  next window in your time and the day as a 24-hour bar with the window on it, which redraws as you
  pick new hours. The **Liby** card shows what the AI sees of the project, with the three choices as
  tiles. The **Audit log** is one card with its search, filters and rows lined up.
- **Dedicated servers.** A Business or Enterprise account can run its projects on servers of its own:
  each dedicated project has two, in two zones, with its database on one and a copy on the other that
  takes over if the first stops. The **New project** form chooses **Servers** (Shared or Dedicated), the
  **Size** (Small, Medium or Large) and the size it **Grows up to**: under sustained load a project
  moves up a size on its own, and back down when it is quiet, inside its maintenance window. The
  **Dedicated servers** card sets the most servers the account runs. Ask us to turn them on for your
  account.
- **CLI profiles.** The `snoutdata` CLI stays signed in to more than one account, a profile each:
  `snoutdata login --profile acme` keeps a second sign-in beside the first, and any command takes
  `--profile acme` (or `SNOUTDATA_PROFILE=acme` for a whole shell) to run as it. A folder linked with a
  profile (`link --ref REF --profile acme`) remembers it, so every command there runs as that account.
  `whoami --all` lists the profiles signed in on the machine, and `logout --all` signs out of all of
  them. Each profile renews its own session; `SNOUTDATA_ACCESS_TOKEN` still wins over every profile.
  [Profiles](/developers/cli#profiles).
- **A sign-in page for the CLI.** `snoutdata login` opens a page in the dashboard's design with every
  way in: Google, GitHub, and your work email (your company's identity provider, or a code sent to the
  address). It used to go straight to Google. When you are in, the page says which account and which
  profile, and the command to type next. `--provider google` or `--provider github` still goes
  straight to one.

## 2026-11-02

- **The design check.** The Cluster tab has a **Design check** card, and Studio's Cluster section a
  **Design check** group. Each reads your tables, foreign keys and indexes and says what to change
  so related rows stay on one node: a table in a chain with no distribution key column (with the SQL
  that adds and fills it), a foreign key that leaves the key out, a lookup that should be copied to
  every node, a foreign key or key with no index (with the `create index`). A finding that an
  operation fixes has a **Review** button. The plan of every table operation shows the same check
  for its tables before anything moves. In the CLI, `snoutdata cluster check` (and `cluster_check`
  for agents) arrives in `snoutdata` 0.20.0, which also renames `--column` to `--distribution-key`
  (the old name keeps working). [Distribution keys](../stack/lepis/keys).

## 2026-10-31

- **When a project's server is not answering.** A running project whose server is not answering
  says so beside its state: on the dashboard's project card, project list and project page, in
  Studio's Dashboard panel and project tab, and in `snoutdata projects list` and `projects show`
  (`serverSilent` in `--json`). The state shown is the last one its server sent before it stopped answering.
  [CLI](../developers/cli#projects).
- **Maintenance windows.** Each project has a **maintenance window**, the hours when we may move its
  database to another server while it runs. The default is 2 to 6 AM in the owner's timezone, which
  is taken from the browser, Studio or `snoutdata login` at each sign-in, or set by hand on the
  **Account** page and then kept. Before any timezone is known, the window follows the project
  region's local time. An owner can give a project its own hours and timezone under **Settings**,
  **General**, where the next window is shown in your local time, or from Studio's project tab.
  [Maintenance window](./infrastructure#maintenance-window).

## 2026-10-30

- **Metis, the servers and instances behind your app's API.** A project scaled to more than one
  instance now runs on **Metis**: it starts a server when one is needed, places the instances and
  keeps them running, moves an instance to another server only after the new one has run and
  answered for 30 seconds (so a project never has fewer instances than it was scaled to), and drains
  and retires servers. The routing every router holds, sending each call to a running instance (and
  to another one when an instance refuses), is its output. Nothing to switch on: it is what runs when
  you use Scale. [Servers and instances (Metis)](../stack/metis).

## 2026-10-28

- **Logs in Stack, and the Audit log.** **Logs** is the last item under Stack, a tab per service
  (Postgres, Data API, Auth, Storage, Functions). What was Activity is the **Audit log**, under
  Settings: who did what to the project, and when. Old links still open both, and Recents stays
  folded until you open it.
- **Scaling, one page.** Scale and Where it runs are one page, **Scaling**, first under Stack: the
  project's map, with Scale (the number of instances) and **Two-zone writes** in a small panel
  beside it, and each service on one line under it. *Never lose a write* is now called **two-zone
  writes**, and *Stay available* is **one zone**: the same settings, named for what they do. The database's own copies and nodes are on the
  map, the Overview and the Cluster page. The Overview's map card is now called **Stack map**. Small
  maps are tighter too: on the Cluster page and the Overview, a mark's name sits beside it rather
  than under it, so the map takes less room.
- **A shorter project menu.** The menu's groups are now Data and **Stack**, with Settings last.
  **Database** also holds Cluster (first, for a project with a cluster), Backups and **Access** (the
  password and who may sign in to the database). **Stack** is what was Build, plus Containers, and
  starts with **Scale**: the number of instances, with **Never lose a write** as a switch on the same
  page, and a **Where it runs** tab with the map, the nodes and the services. **Settings** holds
  General, Domains, Activity, Logs and Delete project. There is no Infrastructure or Operate any more,
  and old links still open the page they meant.
- **A project's menu, in groups.** The menu down the side of a project is now grouped as Data, Build
  and Operate, and an item with pages of its own opens them under it: **Database** holds Tables, SQL
  editor, Extensions, Cron jobs and Time series; **Auth** holds Users, Sign-in methods and Email
  templates; **Observability** holds Activity and Logs; **Infrastructure** holds Overview, Scale,
  Durability and, for a project with a cluster, Cluster; **Settings** holds General, Database access
  and Delete project. The same pages show as tabs across the top of each one. **Recents** under
  Overview lists the last pages you opened, and the search finds every page of the project you are in.
  Some things moved: export and restoring to a moment are on **Backups**, Durability is under
  Infrastructure, the Container network card is on **Containers**, and the control plane's log is
  **Activity**. Old links still open the page they meant.
- **Long pages in tabs.** Realtime (Overview, Streamed tables, Subscriptions), AI (Overview, Models,
  Calling from your app, Keys, Usage), Push (Overview, Apple, Android), Functions (Deployed, Calls),
  Logs (one tab per service) and the Data API (Settings, Docs) are split into tabs instead of one long
  scroll. Each tab has its own link, and the search finds it.
- **The autopilot can run moves on its own.** The Autopilot setting on the Cluster tab's
  Recommendations card now has **Auto**, and `snoutdata cluster autopilot auto` is no longer refused:
  every minute, when nothing else is running, the cluster runs the advisor's recommendation as a job
  of its own, through the same checks as a move of yours (no split on its own over 1 GB, and room on
  every node). A move the checks refuse is not tried again until the advisor recommends something
  else, and a keyspace you placed by hand is never touched. It is off until you choose it, and asks
  first. [Operating a cluster](../stack/lepis/operations#the-autopilot).
- **The CLI shows the Cloud's autopilot.** `snoutdata` 0.19.1: on a Cloud cluster,
  `snoutdata cluster autopilot` shows the mode you chose and what the Cloud last did with the
  recommendation (ran it as a job, did not run it and why, or is starting it), where 0.19.0 read
  Auto as advise.
- **More room on a new node.** When no other node can take it, **Give it more room** and **Take load
  off** on the Cluster tab's Detailed view add a cluster node instead, if your plan has a project slot
  free: it joins and takes an even share of every distributed table. Each says so and opens the plan
  first. [Operating a cluster](../stack/lepis/operations#ranges).

## 2026-10-27

- **Scale your app's API.** **Scale**, on a project's Infrastructure tab, gives auth, the data API
  and the router more capacity: up to 2 instances on Pro and 3 on Business. Your database is not
  copied by this, and it is not failover, which is ours to keep on every plan. The plan is shown before
  anything changes, the instances appear on the map and in their own card, and
  `snoutdata projects scale <ref> --instances N` does the same from a terminal.
  [Scale](./infrastructure#scale).
- **The CLI has a cluster's new commands.** `snoutdata` 0.19.0 adds `cluster table auto`, which
  chooses every table's distribution key and says why for each, and `cluster autopilot`, which says
  the autopilot's mode and sets it (in SnoutData Cloud it advises only, and `auto` is refused with the
  reason). [CLI reference](../developers/cli#cluster-table-auto-cluster-autopilot).
- **A cluster chooses its own keys.** **Choose keys for me**, on the Tables card of the Cluster
  tab's Detailed view, reads your schema and picks every table's distribution key: the column most
  tables reference (an account or tenant id), or else the primary key. Small tables the others join
  become copies on every node, and anything that cannot be spread safely stays on the home node. The
  plan says what it chose for every table and why before anything moves. Tables linked by foreign
  keys now move together, which one at a time was refused. A foreign key between two distributed
  tables must also join their distribution keys, as the docs said; one that does not is refused
  instead of putting a row and the row it references on different nodes.
  [Operating a cluster](../stack/lepis/operations#let-the-router-choose-the-keys).
- **An autopilot for a cluster, off until you turn it on.** The Autopilot setting on the
  Recommendations card, in the Cluster tab's Detailed view, set to **advise**, has the router note
  the recommendation it would run every minute, without running it; **off** turns it back off, and
  the card says which it is. It never touches a keyspace you placed by hand. In SnoutData Cloud it
  advises only. [Operating a cluster](../stack/lepis/operations#the-autopilot).
- **Step in from the map.** On the Cluster tab's Detailed view, pick the home or a node on the
  cluster map, and what you can do with it (Take load off, Drain, Remove) appears under the map,
  each opening its plan first. [Operating a cluster](../stack/lepis/operations#nodes).
- **Step in on a cluster in one click.** On the Cluster tab's Detailed view, **Give it more room**
  on a distributed table splits its biggest range and sends half to the emptiest node, and **Take
  load off** on a node moves its biggest range to the emptiest node. Each opens the usual plan first,
  and says why when it cannot help. [Operating a cluster](../stack/lepis/operations#ranges).
- **The cluster map shows the data.** On the Cluster tab's map, each node says how much data it
  holds, and is drawn a little larger or smaller for it. While a job moves rows, a moving line runs
  from the node they leave to the node they go to, saying how far it has got: copying, catching up,
  cutting over, checking. [Clusters in SnoutData Cloud](../stack/lepis/cloud).
- **A node standing by says so.** A cluster node with no spread table to take a share of holds a
  copy of your database and serves nothing until you spread one. The Cluster tab's node lists now
  say **Standing by** beside it, with a grey dot and a note saying why, where they showed the word
  "joining"; green is only for a node serving its share.
  [Clusters in SnoutData Cloud](../stack/lepis/cloud#add-a-node).

## 2026-10-26

- **The whole project on its Overview.** A project's Overview now opens with one map of everything it
  runs: the database with its backups beside it, a cluster's router and every node, its copy in
  another zone, and each service as a small tile in the zone where it runs, shared ones marked so.
  Each zone is a panel, and a note per zone says what runs there and how it is ("in sync", "standing
  by", "reported 10 s ago"), green only for what is live. **Details** opens the tab that was called
  Where it runs, now **Infrastructure**, with the same map over its cards.
  [Your project's infrastructure](./infrastructure).
- **The network drawings, redrawn.** The Cluster tab's map and Where it runs now draw each copy of
  your database as a database and the cluster's router as a small switch with its lights. Every
  link is one continuous line with data moving along it and its words beside it. A server's last
  report is a quiet note after each mark's words, turning amber or red only when it is late. A
  project in one zone gets no frame inside the card. On a phone the drawing keeps its size and,
  when it does not fit, scrolls sideways inside its card.
- **Where it runs.** Every project has a new tab under Manage: where its database runs (region and
  zone), its copy in another zone when it is set to Never lose a write, its nodes, and each service
  beside it, with whether each is well and how long ago its server last reported. Keeper and replica
  states read as plain sentences, nodes roll up to one line until one differs, and a server is never
  named. [Your project's infrastructure](./infrastructure).
- **Making a project a cluster no longer restarts its database.** The cluster router and your
  project's own services (the data API, auth, push and the AI gateway) now start in pods of their
  own beside the database, which keeps running; the services may refuse a request for a few seconds
  while they move. Turning clustering off moves the services back into the database's pod, which
  can restart the database once. See [clusters in SnoutData Cloud](/stack/lepis/cloud).
- **A map of your cluster.** The Cluster tab opens with a drawing of the cluster on both the Simple
  and Detailed views: the router, the home node, every node and replica, and how each is joined,
  each with its state in words and how recently its server reported. A node that has joined but
  holds no data yet says it is standing by. The tab now names what does the clustering, Lepis,
  with a link to its documentation.
- **Never lose a write, described as it works: one copy in another zone.** Since 2026-10-22 a
  project on *Never lose a write* (Pro and Business, the default there) has one copy of every write
  in another availability zone, not two, and the backups page now says so. A commit is confirmed
  once that copy has it. If the copy is down, commits wait for it for up to 20 seconds, then go on,
  confirmed on the database's own disk and in object storage within a minute, until the copy is
  restarted or replaced, which happens by itself (measured at two minutes and four and a half); then
  commits wait for it again.
- **The dashboard's Durability setting says the same.** Under **Settings, Durability** and in the
  dialog that changes it, *Never lose a write* still described a copy in two other zones with writes
  waiting while neither answered. It now describes the one copy in another zone and the 20-second
  wait, as above.

## 2026-10-25

- **Your project's own models in the dashboard's assistant.** When the project on screen has its AI
  gateway switched on, the assistant's model list shows its models after SnoutData AI's, each group
  saying who pays: SnoutData AI's use your plan's balance, your project's are billed by its provider
  on your project's own key, and its budgets and request log apply. A paused project's models are
  not listed, and listing them never wakes it.
- **Adding a model to your project's AI gateway: pick it from the provider's list.** In the
  dashboard's "Add a model" guide, the model's id is now a searchable list of the models your
  provider offers, read with the key you gave (OpenAI and every service that speaks its API,
  Anthropic, and Amazon Bedrock, inference profiles included). Choosing one fills in the name your
  app asks for, which you can still change. An id that is not listed can still be typed, and so can
  any id when the provider cannot list its models. The same list is in the AI gateway's admin API,
  `GET /ai/v1/admin/providers/<name>/upstream-models`.

## 2026-10-22

- **Maintenance restarts are gentler.** When we have to restart a project's database (a new image,
  a service switched on), new connections now wait for it instead of being refused, queries
  already running get up to 10 seconds to finish, and idle connections are closed cleanly so your
  pool reopens them. A connection your pool holds open can still have one statement refused with
  error `57P01` if it is sent at the moment that connection closes; retrying on `57P01` makes a
  restart invisible to your app. In our tests no write was lost, and the longest wait was 10 seconds.
- **A plan change reaches your database without a restart.** The storage cap, WAL size and
  temporary-file limit of your plan now apply to a running database within a minute.
- **A container sees its own memory.** Inside, it used to see the whole machine's, so Node set a
  heap limit larger than the container and could fill it before collecting. It now sees its memory
  less the sandbox's share (448 MB of a Pro container's 512 MB); this applies to each container the
  next time it is deployed or restarted. See [containers](/stack/containers).
- **Containers warn before they run out of memory.** At 80% of its memory a container opens an
  alert on the project and emails you, at 90% the alert is critical, and a container stopped for
  running out says so for an hour.
- **Storage per project is now 5 GB on Plus and 10 GB on Pro and Business** (it was 8 GB and
  20 GB); Free stays at 500 MB. Files keep the same allowance as the database. See
  [limits](/cloud/limits).
- **The AI gateway's errors reach you again.** A provider that refuses the gateway's key, fails or
  does not answer in time is now a 503 with the gateway's sentence and its `code`
  (`provider_auth`, `provider_billing`, `upstream_error`, `timeout`). Since yesterday these were
  502 and 504, which Cloudflare's edge in front of your project replaces with its own "error code:
  502" page. The same goes for "This project's service could not be reached" and the container
  upload errors.
- **`snoutdata` 0.18.3** reads the AI gateway's `code`, so a refused provider key exits as a server
  failure instead of "not ready, ask again", and a provider with no credit left exits as `quota`.
- **Functions:** a 502 or 504 your function returns reaches the caller as Cloudflare's own page;
  [answer with another status](/stack/functions#how-it-runs) to keep your body.

## 2026-10-21

- **Free and Plus: every write on the server's disk at once and in object storage within a
  minute.** The copy of every write in another availability zone is now part of *Never lose a
  write* on Pro and Business only. On Free and Plus, a server that fails keeps its disk; losing the
  disk itself or its zone can cost up to about a minute of confirmed writes, as the backups page
  says.
- **`@snoutdata/client` 0.5.0: `db.ai` calls your project's AI gateway.** List the models it
  serves, get a chat reply whole or as it is written, and make embeddings, with the signed-in
  person's own token from a browser, or the server key or a `psy_` gateway key from a server. A
  refusal comes back as `error`, with the gateway's own sentence and its code
  (`budget_exceeded`, `model_not_found`).

- **A self-hosted stack's metadata store runs Postgres 18.** The small database storage and
  Realtime keep their list of projects in now runs 18, on a volume of its own, `metadata-data-18`.
  It holds nothing of yours: `setup` registers the project again on the next start, and the old
  `metadata-data` volume is left as it was, for you to remove. Your project's own database is not
  touched and keeps the major it was made with.

- **Images built from a Dockerfile upload straight to storage.** `snoutdata containers deploy
  --dockerfile` and Studio's **Deploy from a folder** now send the built image to your project's own
  storage and the project picks it up from there, so an image of any allowed size (up to the 1 GB
  compressed limit) uploads the same way wherever you are. Update the CLI and Studio to get it; older
  versions keep working as before.

- **A model that keeps failing is stepped around.** Your AI gateway now measures each model from its
  own calls, and one that fails three times in a row (its provider down, slow, unreachable,
  rate-limiting or out of credit) is cooled down, so a route asks a model that answers first; a test
  call brings it back once its provider recovers. Routes can also be sorted by `latency` or
  `throughput`, as measured. The dashboard's **AI** tab shows each model's last five minutes beside
  it in **Models**: answering or cooling down, its calls, failures and time to the first byte. See
  [Health](/stack/psyche#what-works-today).

- **`auto` chooses the model for you.** Tell your AI gateway what a model can take (its window, and
  whether it takes tools, images and a JSON schema, as `fits` on the model), then send
  `"model": "auto"`: it leaves out every model that cannot take the request and tries the rest
  cheapest first, or in the order a route named `auto` sets. `auto:floor` and `auto:nitro` are the
  cheapest and the fastest. Routes check the same facts before they try a model, and each request
  log row says which models were left out and why. See [auto](/stack/psyche#what-works-today).

## 2026-10-20

- **AI in your project.** Every project can now run its own AI gateway (Psyche), on every plan: open
  the project in the dashboard, choose **AI** and turn it on. A guide adds models from Amazon Bedrock,
  Anthropic, OpenAI, OpenRouter, your own Ollama or any OpenAI-compatible server, with your own keys,
  which stay in the project. Keys for servers and tools, two hard budgets that open it to your
  signed-in users' browsers, and 30 days of usage by model are on the same tab. See
  [In SnoutData Cloud](/stack/psyche#in-snoutdata-cloud).

- **A provider key is checked at the right address.** Before your AI gateway stores a provider key it
  tries it on the provider. An address that serves nothing (a base URL missing its `/v1`, say) used
  to let any key through; now the key is refused with the address that was called and what to check.

- **Routes and fallbacks in your AI gateway.** A route is one name for several models, tried in turn
  when one fails for a reason that is not your request's (a rate limit, a provider error, an account
  out of credit). Make one with `snoutdata ai routes set chat --models claude-sonnet,gpt-4o` (CLI
  0.18.1 or newer) or `PUT /ai/v1/admin/routes/chat`, and call `chat` as you would a model. OpenRouter's
  `models` fallback list works too. See [routes and fallbacks](/stack/psyche#what-works-today).

- **Out of credit is no longer a rate limit.** When the provider account behind your AI gateway's key
  has no credit or quota left (OpenAI's `insufficient_quota`, a 402 from OpenRouter, Anthropic's low
  credit balance), calls now fail with a 502 `provider_billing` and no `retry-after`, instead of a
  429 that told clients to wait and try again.

- **Monthly budgets, and whose limit refused.** Your AI gateway's budgets can now run a month at a
  time from a day you choose (`"period": "monthly"` with `"starts_on"`), starting again on their own
  on each anniversary, so a budget kept to a billing period never needs resetting. A refusal from a
  budget or a rate limit now says whose it was in `scope` (`project`, `key`, `user` or `group`).
  See [budgets](/stack/psyche).

- **Clearer messages when the assistant is out of budget.** The dashboard's assistant now says whose
  budget stopped a request (yours, your team's, or SnoutData AI's own daily limit, which is not
  yours) and, for too many requests at once, when to try again, instead of the gateway's raw text.

- **The AI tab's model guide** spaces its fields, ends on **Save**, and the models table shows each
  price to the cent ($0.10 rather than $0.1).

- **Anthropic models from the guide reach Anthropic.** The guide gave Anthropic's address without
  `/v1`, so every call to a model added that way failed, and the key check passed whatever was typed.
  It now uses `https://api.anthropic.com/v1`; a provider added before this needs its address changed
  or adding again.

- **`snoutdata ai`** (CLI 0.18.1): the AI tab from a terminal. Switch the gateway on, add models with
  their provider and key (the key on stdin, checked by the provider first), make keys for servers,
  set the project's and every user's budgets, read usage, and `ai test` one call through the
  project's own address. See [the CLI reference](/developers/cli#ai).

- **The self-hosted stack has the AI gateway too.** `snout-stack` 0.1.12 adds it as the `ai` profile at
  `/ai/v1`, on by default in a new stack. See [Self-hosting](/stack/self-hosting).

## 2026-10-19

- **Psyche: when a key was last used.** The key list gives each key's last call (from the request
  log) and its last day of use (from the daily totals, kept for good), beside when it was made. The
  request log's next page no longer repeats the last row of the page before.

- **Psyche: credits, model access and billing-period budgets.** A signed-in user's credits pay once
  their own budgets are full; a model can be limited to the users and groups granted it; and a
  budget can count from a billing period's first day. See
  [Credits and model access](/stack/psyche#credits-and-model-access).

## 2026-10-18

- **Psyche keeps its providers and models in your database.** Add a provider or a model, change a
  price or stop serving a model through the admin API or in SQL, and the next call sees it with no
  restart; the providers file becomes optional and only seeds the tables. See
  [Providers and models in your database](/stack/psyche#providers-and-models-in-your-database).
- **Psyche, an AI gateway, is open source.** One OpenAI-compatible endpoint, `/ai/v1`, in front of
  OpenAI-style providers, Anthropic and Amazon Bedrock, with your own provider keys and a request log
  in your own Postgres. Build it yourself from
  [snoutdata/snout-psyche](https://github.com/snoutdata/snout-psyche). See
  [AI Gateway (Psyche)](/stack/psyche).
- **Psyche stores provider credentials.** A provider can take its key from Psyche rather than the
  environment: set it once through the admin API, where it is checked against the provider before
  it is kept and never shown again, and the next call uses it without a restart. See
  [Stored credentials](/stack/psyche#stored-credentials).
- **Psyche takes calls from your app's signed-in users.** With the anon key and their own token,
  straight from the browser, once the project has a hard budget of its own and one for every user.
  Budgets and rate limits can now be set per user (a default for everyone, overridable for one) and
  per group, and each user can read their own usage through row-level security. See
  [Calling from the browser](/stack/psyche#calling-from-the-browser).
- **Psyche gains prices, keys, budgets and rate limits.** Every call in its request log carries
  what it cost. Keys of its own (`psy_…`, stored hashed) can be limited to some models; budgets per
  project or key reserve a call's worst case before it is sent, so calls in flight together cannot
  spend past one, and a reply with no cap of its own is sent one that fits; and rate limits answer with OpenAI's `x-ratelimit-*` headers. See
  [AI Gateway (Psyche)](/stack/psyche#keys-budgets-and-rate-limits).
- **Every write is copied to a second zone before it is confirmed.** A project's writes are sent as
  they are made to a server of ours in another availability zone of the region, and a commit is
  confirmed only once that server holds it. Losing a server, its disk or its zone no longer loses
  the last minute of writes the backup archive had not received: driven with a disk destroyed under
  load, 0 of 4,231 confirmed writes were lost, and the machine restored it by itself in 89 seconds.
  Each commit takes about a millisecond longer. See [backups and recovery](durability).
- **Never lose a write, on Pro and Business.** Settings, Durability chooses what happens when the
  second-zone copy cannot keep up: *Stay available* (the default) lets writes go on and tells you;
  *Never lose a write* keeps a copy in two other zones, either one enough, and only if neither
  answers do writes wait, with reads going on.

## 2026-10-17

- **Ready and running show green in the dashboard.** The dot beside a project that is ready, a
  product that is on, a token that is live or a step that is done was the same near-black as the
  text; it is green now, so a healthy project is told apart from a paused one at a glance.
- **A function stopped for its CPU limit says so in its log.** A request whose function kept the
  CPU past its limit was answered 500 "it reached its CPU limit", but when the function never let
  its event loop turn (a tight loop), nothing appeared in the Logs tab, `snoutdata functions logs`
  or MCP `function_logs`. It now shows there as an error: "Stopped by the runtime: it used more
  than N ms of CPU for each request it was given."
- **`snoutdata db push` refuses a migration that ends its own transaction** (CLI 0.17.5). A
  file with a `COMMIT`, `END` or `ROLLBACK` in it ended the transaction `db push` wraps it in, so
  when a later statement failed, what ran before the `COMMIT` stayed and the push said nothing had.
  It is refused before anything runs now, naming the line; `-- snoutdata:no-transaction` at the top
  of the file still runs it as written. A statement Postgres will not run in a transaction (`CREATE
  INDEX CONCURRENTLY`) now says how to run it outside one.
- **A container allowlist entry with a bad port says so** (next CLI release). `host:99999` was
  refused for its name; the port is checked first now, and a name with no domain (`localhost`,
  `api`) is told to give its domain. MCP `set_container_egress` no longer gives an example range
  that it refuses.
- **The Containers page says where their network is set:** Settings, under Container network.

## 2026-10-16

- **A team's members are changed only by inviting, removing and changing a role.** A team admin
  could also write member rows directly through the data API, with no invite and nothing on the
  team's history; those writes are refused now. Reading the roster is unchanged.
- **After you remove somebody from a team, the team page offers to take back database access.**
  Removing a member signs them out, but a password or server key they copied from a team project
  still works; the page now says so and lists the team's projects with Reset password and Rotate
  keys beside each one you own.
- **Your projects are the same whichever way you sign in.** A project made after signing in with an
  emailed code is yours, and counts against the same plan, when you sign in with Google or your
  company's single sign-on, and the other way round.
- **Many requests for the data API's description at once are all answered.** The data API's root
  (`/v1/data/`, the OpenAPI document) is the dearest thing it builds, and twenty-five at once could
  hold every database connection the API has, so most were answered 504 and requests for your
  tables waited behind them. Identical requests now share one answer and a project's descriptions
  are built one at a time; one that would wait too long is answered 429 with `Retry-After`.
- **A function's log lines can only land in its own project's log.** A function that wrote to its
  stderr directly, past `console`, could name another project in what it wrote, and the line was
  filed in that project's log if it ran on the same host. Each project's output now reaches the
  log through the runtime, which says whose it is; a line naming another project is refused.
- **A Business project can add its own domain from the dashboard.** The Domains tab offered an
  upgrade to Business projects, which include custom domains; it shows the form now, as it does on
  Plus and Pro.
- **The first request to a paused project's data API is answered, not refused.** The request that
  woke a project was often answered 503 ("Could not query the database for the schema cache"),
  because the API was let through the moment the database was up and loads its schema a moment
  later. That request now waits for it, about half a second.
- **Creating several projects at once can no longer go past your plan's number.** Creates sent
  together were each counted before any of them existed, so they all succeeded; they are now
  counted one at a time, and the ones over the plan are refused with the usual sentence (the CLI
  exits 8).
- **A password reset says how long it really takes to apply: usually fifteen seconds, longer while
  the host is busy.** It said "a few seconds", and the MCP server's `reset_password` told an agent to
  wait five; it was measured at 5 to 10 seconds, and once at over a minute, so an agent that
  connected on time was refused. Until it applies, the new password is refused and the old one
  still works; the MCP server now says to retry a refusal for up to two minutes.
- **A region that does not exist is refused as a mistake, not as a full region.** `projects create
  --region` with a name we do not run (a typo, or a region not open) said the region was "full right
  now" and to try again later. It now says there is no such region and names the ones there are; the
  CLI exits 2 for it (CLI 0.17.4).
- **`snoutdata push credentials` speaks in sentences when push cannot answer.** With push off it
  printed "404 Not Found"; it now says push is off and how to switch it on. Right after switching
  push on, while the database restarts, it could print a page of HTML; it now says push is still
  starting. The CLI also never prints markup for an answer it cannot read (CLI 0.17.4).

- **A cluster tells you when its home node is down, and when a node stops answering.** If the home
  node of a cluster stops and cannot be started again, the whole cluster is unavailable, and you now
  get a "home down" alert (on the project, in `snoutdata cluster status`, and by email) until it runs
  again. A data node that is still running but does not answer for 15 seconds (hung, or cut off from
  the network) opens a "node not answering" alert, closed with how long it lasted when it answers.
  An alert that opened and closed between two emails is still emailed when it lasted 30 seconds or
  more, with how it ended.
- **pg_cron and pg_net no longer restart every second on a cluster's nodes.** Their background
  workers looked for a database named after the node rather than the cluster's; they now use the
  cluster's database on every node.
- **`snoutdata db push` no longer needs `psql`** (CLI 0.17.4). It connects to the database itself
  and sends each migration a statement at a time, cut where `psql` would cut it, with the same
  ledger and the same refusals; `--dry-run` included. A file holding a `psql` command such as
  `\i` is refused before anything runs. The MCP server's `push_migrations` tool works the same way.
- **The MCP server can show and change where containers may send** (CLI 0.17.4):
  `container_egress` and `set_container_egress`, the same as `snoutdata containers egress`.
- **A function's log now says why the runtime stopped it.** A worker ended for using too much CPU,
  or because the host ran short of memory, and an error thrown where no request was waiting (with
  its stack), appear under the function's name as errors, on the Logs tab and in
  `snoutdata functions logs`.
- **A cluster node that fails never takes acknowledged writes with it.** When a node of a cluster
  stops working while its replica is behind, its last writes are now copied from its disk to the
  replica before the replica takes its place. If they cannot be, the replica is not put in its place
  automatically: the node's share of the data stays unavailable, nothing is given up, and you get a
  "failover held" alert. A broken node with a replica is now replaced after one minute rather than
  three.
- **Containers can be held to an allowlist.** By default a project's Snout Containers reach the
  public internet; you can now list the destinations they may reach instead (host names, IPv4
  addresses or ranges, with ports), and everything else is refused. `snoutdata containers egress`
  (CLI 0.17.3) shows, sets and clears it, and the dashboard has a Container network card on the project's
  Settings tab. Containers also no longer send over IPv6 at all, so every limit on what they send
  applies to everything they send.
- **The table browser no longer offers a Next page that is empty.** On a table whose rows came to
  an exact multiple of the page size, the last full page still had Next, and it led to a page
  saying the statement "returned no columns". Next now appears only when there is another row,
  and an empty table shows its columns with no rows under them. In the SQL editor, a `select` that
  finds nothing says "No rows."
- **Logs: the data API's card is headed "The data API"** rather than starting in lower case.
- **Rotating a project's keys answers in a second or two** on a project whose data API and auth
  are off. It waited half a minute for a restart those projects do not have.

## 2026-10-15

- **Resume starts a paused project sooner.** Resume on the dashboard, `snoutdata projects resume`
  and Studio now start the project at once, the way a connection to a paused project does, rather
  than on the host's next check a few seconds later.
- **`snoutdata upgrade` downloads from github.com/snoutdata/studio** (CLI 0.17.2), the release
  feed's current name. The earlier address still redirected; nothing to change.
- **`@snoutdata/client` 0.4.1: a live message that is not a JSON object is ignored** rather than
  thrown on, so one malformed frame no longer breaks a channel.
- **New project keys carry `snout_app` and `snout_server`.** A project created from today, or
  whose keys you rotate, gets an app key whose `role` claim is `snout_app` and a server key with
  `snout_server`. Keys issued earlier keep `anon` and `service_role` and keep working, so there is
  nothing to change. With a new key the data API runs as `snout_app`, so write grants and policies
  for `snout_app` and `snout_member` rather than `anon` and `authenticated`.
  [Your two keys](/stack/api#your-two-keys).
- **A function's address is `/v1/fn/<name>`.** `snoutdata functions deploy`, `functions list`, the
  dashboard and Studio print `https://<ref>.api.snoutdata.com/v1/fn/<name>`. The earlier
  `/functions/v1/<name>` still answers. [Functions](/stack/functions).
- **`snoutdata domains verify` fails when the domain did not verify** (CLI 0.17.1). It exits 4
  ("not ready yet") with the records to publish, and `--json` returns `{"ok": false, "code":
  "not-ready", ...}` with the domain, so `snoutdata domains verify api.example.com && ...` stops
  there. It used to exit 0. [`domains`](/developers/cli#domains).
- **An unverified custom domain no longer holds the name.** Adding a domain to a project used to
  reserve it for that project even before it was verified, so a name could be held by somebody
  who did not control it. Now only a verified domain is exclusive: several projects may add the
  same name, the first to verify it (by publishing its TXT record) gets it and the other claims
  are removed, and a domain left unverified for 7 days is released. A name already verified on
  another project is still refused when you add it. [`domains`](/developers/cli#domains).

## 2026-10-14

- **`--dockerfile` uploads the image instead of pushing it.** `snoutdata containers deploy <name>
  --dockerfile <dir>` (from the CLI release after 0.16.1) and Studio's Deploy from a folder build an
  image archive with your Docker and upload it to your project's own address with a link that works
  once, for 15 minutes. No registry login is handed to Docker, and nothing about where SnoutData
  keeps the image is shown to you. An upload may be at most 2 GB.
  [From a Dockerfile](/stack/containers#from-a-dockerfile-with-no-registry).
- **Liby knows Snout Containers.** Ask her in the dashboard how to build, deploy, connect or debug a
  container: she knows the commands, the limits and the environment, sees what runs on the project
  (its status and the host's last report), and knows which tab you are on.
- **Redeploy a container from the dashboard.** Each container's card has a Redeploy button: an
  image from a registry resolves its tag again, and one built with `--dockerfile` starts that same
  build again. A built image now shows as "built from a Dockerfile" in the dashboard, the CLI and
  the audit log.
- **Connecting a container to your project, documented.** Which role `DATABASE_URL` connects as,
  how to give a container a role of its own that sees only what you grant, which key to use with
  `@snoutdata/client`, and why its pool should stay small.
  [Connecting to your project](/stack/containers#connecting-to-your-project).
- **Self-hosted: image resizing works.** The stack's `compose.yaml` now turns on storage's render
  routes; before, the `images` service ran and every `/v1/files/image/...` request answered
  404. `git pull` then `docker compose up -d`. And the stack's size is measured, no longer
  estimated: about 170 MB of memory idle, about 360 MB under a modest load, 1.9 GB of images (a
  670 MB download). [Run the stack yourself](/stack/self-hosting).
- **Deploy a container from a Dockerfile.** `snoutdata containers deploy <name> --dockerfile <dir>`
  (CLI 0.16.1) builds the folder for linux/arm64 with your own Docker and pushes it into your project's own
  repository in SnoutData's registry, so a container needs no registry of yours.
  [From a Dockerfile](/stack/containers#from-a-dockerfile-with-no-registry).
- **A container's image is copied into SnoutData's registry** the first time it starts, and every
  restart or move after that runs the copy, so your registry and its tokens are needed at deploy and
  not after. A copy no container runs any more is deleted within a few hours. An image may be at
  most 1 GB compressed. [Where it runs from](/stack/containers#where-it-runs-from).
- **A monthly allowance for what containers send.** A project's containers may send 5 GB a month on
  Plus and 60 GB on Pro, together; what reaches them does not count. You are emailed at 80%, and at
  the allowance they stop until the 1st, then start again on their own.
  [Each month's allowance](/stack/containers#each-months-allowance).

## 2026-10-13

- **Snout Containers.** A Docker image of yours runs all the time beside your project, at
  `/containers/v1/<name>/`: for the process a request cannot hold, such as a WhatsApp client or a
  broker subscription. `snoutdata containers deploy <name> <image>` (CLI 0.16.0) pins the tag to
  its digest, and the project's Containers tab shows each one's status, URL and logs. Each runs
  under gVisor with its own memory and CPU limits and a network of its own, gets `DATABASE_URL` and
  your secrets, and is stateless: what it writes inside itself is lost on a restart.
  [Containers](/stack/containers). Plus runs one, Pro three.
- **Limits on what a container sends.** A container may open 20 connections a second (bursts of
  200), hold 1,000 open and send 2 MB a second on them, and port 25 is closed; past a limit a
  connection is refused at once. Connections to your container are not limited. A container that
  keeps hitting them, or sends more than 4 GB in an hour, emails you.
  [What a container may send](/stack/containers#what-a-container-may-send).
- **snout-containers is open source.** The runner behind Containers is Apache-2.0 at
  [github.com/snoutdata/snout-containers](https://github.com/snoutdata/snout-containers), and an
  opt-in profile of the self-hosted stack.
- **Realtime handlers.** `snout_live.on('send', 'public.send_message(jsonb)', 'room:*')` makes a
  SQL function of yours run when a client sends that event: as that user, under your row-level
  security, in one transaction, and what it returns is the reply. `channel.call(event, payload)`
  in `@snoutdata/client` waits for it. What the function sends with `snout_live.emit()` goes out
  only if it commits. [Handlers](/stack/realtime#handlers-your-code-on-a-message). Paid plans.
- **Socket.IO.** The official `socket.io-client` connects to your project unmodified, at
  `path: '/v1/live/socket.io/'`. Your server's `socket.on(...)` listeners become handlers,
  acks are their return values, and a room is a Realtime topic that `snout_live.signal()` from any
  SQL reaches. [Socket.IO](/stack/socketio), with a guide to moving a Node Socket.IO server.
  Paid plans.
- **`snout_live.signal()` from your own SQL is delivered.** Run as the project's owner (the SQL editor,
  your triggers and cron jobs), it was refused and only logged a warning, so the signal reached
  nobody. The owner role now has the same rights on `snout_live.signals` as the API roles.
- **Self-hosted: snout-realtime 0.1.9** in the stack's `compose.yaml`, with handlers, Socket.IO and
  the fix above.

## 2026-10-12

- **Function logs.** What your Snout Functions print with `console.log` and `console.error` is
  kept for seven days, with the function's name and the time. Read it on a project's Logs tab
  under Functions, or with `snoutdata functions logs [name] [--errors] [--follow]`. Before this,
  that output was not kept anywhere you could read it. [Logs](/stack/functions#logs) has the limits.
- **Custom domains are open on paid plans.** A project's Domains tab now adds a domain, shows the
  three DNS records to publish with copy buttons, verifies them and shows when the certificate is
  live. `snoutdata domains add` does the same from a terminal.
- **A deleted project no longer counts toward your usage meters.** Database size, file storage
  and backups on Home and on the Usage page are read from the projects you have now. A project
  deleted earlier in the period could make an account look close to its limit. Hours, connections
  and calls still include it, since that use happened.
- **Access tokens are listed newest first**, on the dashboard and in `snoutdata tokens list`, so the
  token you just made is on the first page rather than after every one you revoked.

## 2026-10-11

- **A cluster node with damaged pages is failed over to its replica on its own.** Readings of a
  node's health (damaged pages found, whether its replica keeps up) were not being stored, so this
  never happened; it does now. The alert about damaged data now says how many reads have failed
  their checksum rather than calling each one a damaged page.
- **The dashboard's assistant is Liby.** Ask AI is now Liby, the same butterfly as in Studio: "Ask
  Liby" in the sidebar opens her panel, she peeks over its message box when a statement runs or
  fails in the SQL tab, says hello when the dashboard opens, and answers when a message names her.
  Ctrl+Shift+H (Cmd+Shift+H on a Mac), or "Liby: Help Me Here" in search, brings her to what you
  are looking at; drag her onto anything and she helps with it. Settings has a Hide Liby switch.
- **The dashboard wears the website's drawings.** Every page, and every tab of a project, has its
  own drawing beside its title, empty lists show one too, and buttons carry an icon saying what
  they do.

## 2026-10-08

- **The dashboard has a Usage page, and the landing page shows more than AI.** Usage (in the
  sidebar, or `#/usage`) lists what your projects have used against your plan: database size,
  file storage, projects, compute, connections, backups, function invocations and Realtime, for
  the current billing cycle or the last 7, 30 or 90 days, for one project or all of them, with a
  daily chart for each and a per-project table. The landing page now has a Cloud usage card beside
  your plan and AI budget, and shows your projects as cards; "View all as a list" opens the full
  table with search and paging.
- **`curl -fsSL https://snoutdata.com/install.sh | sh` installs the newest CLI again.** Since
  2026-10-02 it installed 0.9.1, which has no `snoutdata upgrade`, while npm had moved on to 0.11.0.
  It now reads the newest version from npm, as `snoutdata upgrade` does.
- **A CLI older than 0.10.2 is refused, with the command that fixes it.** Those versions have no
  `snoutdata upgrade` and cannot read the warning newer ones get, so every command now fails with
  "This version of the snoutdata CLI (…) is out of date: 0.10.2 or later is required" and the
  install command. 0.10.2 and later are unaffected.
- **CLI 0.11.1: `snoutdata <command> <subcommand> --help` is about that subcommand.**
  `snoutdata auth anonymous --help` printed the help for all of `auth` and never showed that it takes `on` or `off`. It now
  prints just that command with its arguments, and `--help --json` carries them as `args`.
- **Realtime (snout-realtime 0.1.6): a channel's close says which join it belongs to.** With
  `vsn=1.0.0`, a client that sends no `join_ref` now finds its join's `ref` on the server's `phx_close` and `system` messages,
  so the close of a channel it already replaced can be told from the close of the new one.
  `realtime logs` now shows that replacement as a closed channel.
- **Realtime: a join that asks for the roster sees who is already there.** A join with a
  `config.roster` that does not say `enabled` gets `roster_state` straight away, not only after
  its first `track`.
- **Realtime: messages on a channel the server closed say why.** Each one still gets "unmatched
  topic", now with a `message` naming the reason the channel was closed (for example "Too many
  messages per second").

## 2026-10-05

- **Teams work again.** Earlier today, everyone on a team lost their team in the dashboard and the
  CLI: Members offered to set up a new team, Billing showed no subscription, account activity
  showed "permission denied for table accounts", and a new project could not be shared with the
  team. Fixed; nothing was lost, and team projects stayed reachable.
- **Point-in-time restore works again.** Earlier today, reading a project's restore window, and
  so every restore, failed with "permission denied for function effective_tier". Fixed.
- **status.snoutdata.com shows "Creating and managing projects" as down only while it is.** A
  single create turned away for lack of room used to mark it as an outage for six hours, even
  when room came back minutes later, and leave that outage in the history. Now it reads as an
  outage exactly while new databases cannot be created in a region; past ones of that kind are
  gone from the history, since they never were outages.
- **Dashboard.** A project's overview shows which Postgres it runs. At your plan's project limit,
  the Projects page says so and links to the plans, and "New project" in the quick search says so
  too instead of doing nothing; "New project" and "New access token" from the quick search now
  also work from the page they open on. An extension that can't be switched on or off says why on
  its own row, once. Recent activity no longer fills up with the host's hourly "fetched what it
  needs to run it", which is still in the log and found by searching "podspec". A cron schedule the
  database refuses is said once, in the dialog, and goes as soon as you change it. The SQL tab's
  warning before a delete no longer offers a point-in-time restore on a plan that has none.
- **A full region says so.** When a region has no room for a new project, the refusal now says
  the region is full right now, that nothing was created, and that we have been told. It said "No
  host capacity in us-west-2 yet", which read like a region that had not opened.
- **The CLI no longer tells a script to retry a full region.** That refusal now exits 12 with
  `"code":"no-capacity"`. It exited 4 with `"code":"not-ready"`, which the CLI documents as "ask
  again shortly", so an agent or a script following the exit codes retried it in a loop.
- **`snoutdata init --ref` links the folder.** In a folder that was not linked yet it said "This
  folder is already linked" and wrote no link, so a later `snoutdata db url` there failed. It now
  links the folder, and says "already linked" only when it is.
- **The CLI shows which Postgres a project runs**: in `snoutdata projects show`, as a column in
  `snoutdata projects list`, and as `postgresVersion` in `--json`.
- **Auth: four security fixes.** Every project's auth server is now snout-auth 0.1.8, from a
  review of its code against a checklist of how sign-in gets broken.
  - **Emailed links can't be worked out from the code.** The token in a confirmation, recovery,
    invite or magic link is now keyed with your project's secret, so knowing an address no longer
    lets anyone compute a link for it, and the limit of five wrong guesses at a code now covers
    links as well. Links mailed before the update stop working: the user asks for another.
  - **A redirect only goes where your allow list says.** A `redirect_to` that holds a user name, a
    backslash or a control character is refused, and the user is sent to your site URL instead.
  - **With email confirmation off, signing up again doesn't open someone else's account.** For the
    address of an invited or unconfirmed user, only that account's own password signs in; anyone
    else is told the address is already registered.
  - **Google, GitHub or SAML sign-in joins an existing account only on a verified address.** An
    address the provider has not verified signs in as a new account instead.
- **`snoutdata` CLI 0.10.5.** `psql`, `pg_dump` and `pg_restore` started by the CLI now check the
  database's certificate (`sslmode=verify-full`), so nothing between you and the database can
  stand in for it; set `SNOUTDATA_DB_SSLMODE=require` to go back to encryption without the check.
  The CLI only hands Studio's access token to a Studio running as you on this machine, and a
  `.env` it creates is readable by you alone.
- **`@snoutdata/client` 0.3.3.** With the PKCE flow (the default for apps that sign in through a
  redirect), a link carrying a session in its `#access_token` fragment no longer replaces the
  signed-in session, so a crafted link cannot sign a user into somebody else's account. The
  `Snout-Key` and `Authorization` headers are not carried across a redirect to another origin, and
  storage paths with `.` or `..` segments are refused.
- **More security fixes, from a review of the whole platform.**
  - **SAML sign-in only for your own domains.** A SAML provider's users sign in only with an
    address in the domains registered for that provider; any other address is refused. If your
    provider sends addresses outside them, add those domains to the provider first.
  - **Realtime stays up when one client misbehaves.** A connection that stops reading is closed
    after 30 seconds instead of queueing without end, one that sends nothing for 60 seconds is
    closed (client libraries send a heartbeat well inside that), and roster and message sizes
    have the same limits as the protocol's reference server. The roster on a private channel only
    reaches members your policies let read it.
  - **Your project's API address never sees our sign-in cookie,** so a function or file on
    `<ref>.api.snoutdata.com` cannot read a dashboard session.
  - **Wrong passwords no longer lock a project out for everyone.** Failed sign-ins count against
    the address they come from, not against the project, and a failed attempt no longer keeps a
    paused project awake.
  - **Functions and database extensions hardened.** A function's CPU limit now covers its whole
    run, not only the time a request is open, and function code can no longer write files on the
    host. The database extensions that run with elevated rights now resolve every name from the
    system catalog only. Nothing your code relies on changes.
  - **Email templates are kept as text.** A template's HTML is never served as a page on our
    sign-in domain.
- **The self-hosted stack has the same fixes.** [snout-stack](https://github.com/snoutdata/snout-stack)
  0.1.4 carries every fix above, for Intel and Arm, with push notifications included. Its README's
  Changelog lists what changed and Upgrades says how to take it.
- **Storage: three security fixes.** Every host's storage service is now snout-storage 0.2.3.
  - **One upload can no longer take storage down for everyone on a host.** A form field other than
    the file is limited to 1 MiB, and a form to 32 fields before the file; the form our client
    libraries send has four at most.
  - **Uploaded HTML, SVG and XML can't run script on your project's API address.** HTML is served
    as plain text whatever the capitalisation of its type, and SVG and XML keep their type but
    are served with a policy that blocks script, so an SVG still shows in an `<img>`. Copying an
    object is now held to the destination space's allowed types, as an upload is.
  - **A signed download URL can't be used to upload, and a signed upload URL can't be used to
    download.** Signed URLs you have already handed out keep working for what they were made for.

## 2026-10-04

- **Sign in to the database as yourself.** On a Postgres 18 project, the owner gives a person
  access in the dashboard (Settings, Database access) or with `snoutdata db access grant`, and that
  person opens the database with psql 18 and their own SnoutData account: psql prints a code, they
  approve it at dashboard.snoutdata.com, and the database lets them in as their own role, with
  their name in its logs. No shared password, a sign-in lasts at most an hour, and taking access
  away is a click in the dashboard or `snoutdata db access revoke`. Two levels: `full`, and `read` (the project's
  own tables, including rows row-level security would hide, never the `auth` or `storage`
  schemas). psql 18 and other libpq 18 programs only for now; node-postgres, JDBC and most BI
  tools keep using the password, and a project on 17 keeps working as it does. Every plan, free
  included. See [Sign in to the database as yourself](/cloud/database-sign-in).
- **status.snoutdata.com checks from outside us too.** Every minute, from Cloudflare as well as
  from our own systems, so an outage of our sign-in service shows even when that service cannot
  report it, and the database port is checked as well as the APIs. An incident now runs from the
  first failed check to the first passing one, so its times are the real ones.
- **SnoutTime 0.1.7, a security fix.** Background jobs, and two of SnoutTime's triggers, now
  always run with the privileges of the table's owner and nothing more. Every running project
  was restarted onto it today (a few seconds each), and projects that had SnoutTime installed
  were updated in place. Nothing to do on your side.
- **Local and self-hosted databases keep SnoutTime current too.** The database image now updates
  SnoutTime to its own version in every database each time it starts, as hosted projects always
  have. `snoutdata start` checks for a newer database image of the same Postgres version and moves
  a stopped local database onto it, keeping its data. A self-hosted stack gets the new image with
  `docker compose pull` before `docker compose up -d` (see [upgrades](/stack/self-hosting)).
- **The REST and GraphQL data API is on every plan, including Free.** Switch it on with
  `snoutdata products enable data-api`, in the dashboard's Data API tab or in Studio's project tab,
  and `/v1/data` and `/v1/graph` answer for a free project the way they do for a paid one. See
  [REST and GraphQL](/stack/data-api) and [what each plan gets](/cloud/limits#what-each-plan-gets).
- **Guest sign-in.** Switch it on with `snoutdata auth anonymous on` or on the dashboard's Auth tab,
  and `guestSignIn()` gives a browser a real session with no email or password, so
  `snout_identity.user_id()` works in your policies and the token says `is_anonymous`. A guest who adds an email
  address with `changePerson` becomes a full account with the same user id. At most 30 guests an hour
  from one address. See [guest sign-in](/stack/auth#guest-sign-in).
- **See what Realtime is doing.** `snoutdata realtime inspect` shows the channels open now, who is
  on each, the roster, when each client was last heard from, and the last minute of messages
  (`--watch` follows joins and leaves as they happen). `snoutdata realtime logs --since 10m` lists
  connections, joins, leaves and disconnects with the reason each ended, such as a client's
  heartbeat timeout, a lost connection or "Too many messages per second". The dashboard's Realtime
  page has the same under **Live channels**.
- **The Realtime limit, stated exactly.** A signal counts once however many clients receive it,
  against the whole project's messages a second; the roster and signals sent from the database do
  not count. Past the limit the sending channel gets "Too many messages per second" and is closed,
  and nothing is dropped silently. See [Realtime](/stack/realtime).
- **The Realtime wire protocol is documented**, as a stable interface, with a hand-written client
  in 40 lines. See [the wire protocol](/stack/realtime#the-wire-protocol).
- **`@snoutdata/client` from a CDN, with no build step.** A page can import it from
  `https://cdn.jsdelivr.net/npm/@snoutdata/client@0.3.2/dist/index.js` in a
  `<script type="module">`. See [the client library](/stack/api#in-a-page-with-no-build-step).
- **`@snoutdata/client` 0.3.2: a rejoined channel announces its roster entry again.** When a channel
  was closed and rejoined (the message limit, a dropped connection), the others saw that client
  leave and never come back. The rejoin now announces whatever it last announced. And
  `guestSignIn({ options: { profile_data } })` keeps the profile data, which 0.3.1 dropped.
- **`snoutdata upgrade`** installs the newest CLI the way it was installed: a binary downloads the
  release, checks its SHA-256 and replaces itself; an npm install runs npm. `--check` only looks.
- **An out-of-date CLI says what to do.** It exits 11 with `"code":"outdated"`, naming the version
  installed, the version required and the command to run. A version that is deprecated but still
  works warns on every command first. A CLI too old to have `upgrade` is now told the install
  commands themselves rather than "download the latest from snoutdata.com".
- **`snoutdata projects create` no longer prints the database password.** It prints the ref, and
  `snoutdata db url` prints the connection string when you want it; `--show-url` brings back the
  old output. `snoutdata init --env` writes the URL to `.env` without printing it.
- **`snoutdata login --email you@example.com`** signs in as that account: Google offers it, SSO
  takes the domain from it, and a different account coming back is reported at once and by every
  `whoami` after.
- **`snoutdata products` and `projects show` list Realtime**, as always on: signals and the roster
  on every plan, table changes on Plus and Pro.
- **`snoutdata <command> --help` explains each flag**, one line each, and `--help --json` carries
  them as `flagHelp`.
- **Self-hosted: snout-auth 0.1.6 and snout-realtime 0.1.4** in the stack's `compose.yaml`, with
  guest sign-in behind `AUTH_ANONYMOUS_USERS_ENABLED` (off by default) and Realtime's inspect and
  connection log. Pull the new `compose.yaml` and `docker compose up -d`.

## 2026-10-03

- **Pairing a terminal ends on a clearer screen.** Once you approve a `snoutdata login --device`
  request, the dashboard shows what was issued in one box (the token's prefix, its name and when it
  expires), with **Pair another** and a link to **Access tokens** below it.
- **Projects run Postgres 18.** Every project created from today runs 18: on SnoutData Cloud, in
  a new self-hosted stack, and from `snoutdata start` or a new Local project in Studio.
  - **New to build with:** `uuidv7()`, virtual generated columns, temporal keys
    (`WITHOUT OVERLAPS`), `OLD` and `NEW` in `RETURNING`, and `NOT ENFORCED` constraints.
  - **On without asking:** asynchronous I/O and data checksums. Measured on a host like ours, a
    cold bitmap scan over a tenth of a 2.6 GB table was 4.3x faster on 18 (from larger reads, not
    from asynchronous I/O), a sequential scan was the same, and vacuum was slower, consistent with
    the checksums. The numbers and the method are in
    [the research note](https://snoutdata.com/research/what-made-postgres-18-faster).
  - **One thing to check in DDL written for 17:** a generated column with neither `STORED` nor
    `VIRTUAL` is now virtual, so add `STORED` where you meant it.
  - **Existing databases keep the version they were made with**: a Cloud project, a self-hosted
    stack or a local database made on 17 keeps running on 17, supported like any other, and needs
    nothing from you.
  - **The front door speaks 18's protocol 3.2** too (below), and `snoutdata` 0.10.1 starts a local
    database on the major its files were written by.

  See [Postgres 18](/stack/postgres).
- **The front door accepts protocol 3.2.** A client that asks for it (libpq 18's
  `max_protocol_version=3.2`) connects, and cancelling a query works with its longer cancel keys.
- **SnoutTime is in the self-hosted stack and the local database.** The Postgres image the
  stack's compose file and `snoutdata start` run now includes SnoutTime, the same as a hosted
  project, so `create extension snouttime` works locally too.
- **Realtime counts socket signals against your plan's messages a second.** Only signals sent
  over HTTP were counted, so one client on a socket could send without limit. Past the limit the
  channel is closed with "Too many messages per second".
- **A free project's table-changes refusal names the plan**: "Table changes (postgres_changes) are
  part of the Plus and Pro plans, and this project is not on one of them." It said "not enabled
  for this project", which read as a fault.
- **Self-hosted: snout-realtime 0.1.3** in the stack's `compose.yaml`, with the same signal limit.

- **`snoutdata projects pause`, `resume` and `delete` wait until it is true.** They printed
  "resumed." while the project was still paused; now they show each state and finish when the
  project is paused, ready or gone. `--no-wait` returns at once.
- **The MCP server serves local projects.** `list_projects` lists them under `local`, and
  `get_connection_url`, `push_migrations`, `get_project` and the function tools act on them. A
  Cloud-only tool asked about one says which tools work instead.
- **The MCP server's `list_projects` and `get_project` no longer carry the export download link**
  (or its role script) on every project; `export_status` has it. `reset_password` returns the new
  URL, and `restore_window` says why a restore is not available.
- **A `--file` or `--p8` that is not there says `no file at …`** and exits 2, instead of Node's
  error.

- **The CLI works against a self-hosted stack on your machine.** `snoutdata link --local` links a
  project you set up in Studio, or any stack folder, and then `db url`, `db psql`, `db push`,
  `gen types`, `keys`, `start`, `stop`, `status`, `functions` and `secrets` act on it, with no
  sign-in. Cloud-only commands say they are about SnoutData Cloud.
- **`snoutdata init --env` on a folder that is already linked now writes `.env`**, and in a git
  repository `.env` is added to `.gitignore` the first time, since it holds the password.

- **Ask AI says when your plan does not include what you are asking about** (Realtime table
  changes, the data API) before it gives you SQL for it.
- **Clearing the Ask AI conversation no longer reads your project's tables** when your setting says
  the assistant may see nothing.
- **Creating a project past your plan's limit says what to do next**: delete one, or move up a plan.
- **Terminal sign-ins read as sentences in the activity list.**

- **The functions docs say where the CPU limit actually stops a request** (one and a half times
  the plan's figure, plus half a second), and list two things not built yet: websockets served by
  a function, and `EdgeRuntime.waitUntil`.

- **`snoutdata gen types typescript` types a column the database fills itself as `never` on writes**:
  a `generated always as identity` column and a computed (`generated always as (...) stored`) column
  are `?: never` in `Insert` and `Update`, as other generators write them, so the compiler stops an
  insert Postgres would refuse. A `generated by default` identity stays optional.
- **`snoutdata domains verify` says why a domain is not verified yet** (the record it could not
  find) and prints the records again; it printed nothing. Adding a domain that is already on the
  project gives its records again instead of a refusal.
- **Point-in-time restore's refusal names the plans that include it.**
- **`snoutdata projects show` lists push** beside auth, storage and the data API.

## 2026-10-02

- **Requests through the data API have statement timeouts**: 3 seconds for `snout_app`, 8 for a signed-in
  user, as on other hosted Postgres services. A slow anonymous call used to hold a database
  connection for as long as it ran. A timeout you set on those roles yourself is kept.
  [Data API](/stack/data-api) says how to change them.
- **`snoutdata secrets set` and `unset` answer once your functions see the change**, and
  `functions delete` once the function has stopped. The old value used to be served for a few seconds.
- **A two-factor code works once.** Using the same six digits again within its thirty seconds is
  refused; the next code works. [Auth](/stack/auth) now covers two-factor sign-in.
  Self-hosted: snout-auth 0.1.5.
- **The Realtime docs say the publication is `snoutdata_realtime`**, for migrations written against
  another name.
- **A project without storage switched on says so** ("This project does not have the storage
  service enabled.") instead of an internal "Missing tenant config" error.
- **The dashboard's activity list describes every host action in words**, and a switch that needs
  a paid plan links to your plan.
- **A scheduled push notification goes out at its `send_at`.** It could arrive up to 30 seconds
  late, or up to a minute early.
- **Your project's log shows what you did, not every page the dashboard drew.** Opening a tab used
  to add a dozen "You ran a statement here" lines; the dashboard's own reads are now kept apart and
  found by searching for `sql.read`.
- **Your files now count toward your plan's files allowance**, and the Storage tab shows how much
  you hold against it.
- **A signed upload URL takes the upload with no key**, as the client describes, so a server can
  hand one to a browser or a device. Self-hosted: snout-stack 0.1.3.
- **Realtime connections no longer count against your API's open-request limit**, so a Plus project
  can hold the 500 realtime clients its plan includes.
- **A refused realtime connection says why**, for example "Too many connections from this address".
  One address may hold 100 of a project's realtime clients; [Realtime](/stack/realtime) has the table.
- **The storage docs are corrected**: files have their own allowance beside your database's,
  resumable (tus) and signed uploads are documented, and the Cron tab says its run times are in your
  own time zone.
- **Changing an auth setting no longer interrupts your data API.** Only the auth server restarts
  now; REST and GraphQL used to drop requests for about a second.
- **Signing in, signing up and password recovery need your project's app key**, like every other
  call, so a rotated key stops them too. Links in auth emails still work without one.
- **The dashboard's Realtime page stops counting subscribers a key rotation disconnected.**
- **Self-hosted: snout-stack 0.1.2 and snout-realtime 0.1.2**, with the same two fixes.
- **A function answers as soon as `snoutdata functions deploy` says it is deployed.** The URL it
  printed used to answer "There is no function" for a few seconds.
- **The keys `snoutdata keys rotate` prints work the moment it prints them.** They used to be
  refused for a few seconds. Rotating does not sign your users out: their sessions carry on once
  your app has the new app key.
- **Deleting a project frees its place on your plan at once**, so creating another straight after
  is no longer refused.
- **`@snoutdata/client` in Node reports a table-changes subscription as SUBSCRIBED as soon as it is
  live**, instead of ten seconds later.
- **The dashboard's Settings no longer suggests a Free or Plus project can be restored from its
  latest backup by you.** Backups on those plans are what a lost machine is rebuilt from.
- **A function under a burst of CPU-heavy calls no longer fails healthy requests** with "it reached
  its CPU limit". The limit now applies to each request on its own.
- **Connecting to a paused project that is paused again while it starts answers at once**, instead
  of waiting a minute, and the project shows as paused rather than pausing.
- **status.snoutdata.com reports a problem that hits most databases at once**, such as backups
  failing across the service, even though each one is about a single project.
- **status.snoutdata.com now sees an outage of a couple of minutes.** It checks each public address
  every minute instead of every fifteen, and short outages now appear in its history.
- **Resetting a database password no longer restarts the database.** The new password works within
  a few seconds and connections already open stay connected. It used to back up and restart the
  project, dropping every connection.
- **`snoutdata db restore` moves an export into another of your projects.** It used to report
  dozens of errors and a failed restore, and a restored project could not switch Auth on afterwards.
  It now restores your own tables plus your users, spaces and push devices, and tells you which
  products to switch on first.
- **The SQL editor shows large rows without stalling.** A result now stops at 500 rows or 8 MB,
  whichever comes first, and still tells you how many rows there are in all. Selecting a table of
  images or documents shows the first rows that fit instead of trying to bring back all of them.
- **A function you deploy again answers as soon as its new build is ready.** It could keep
  refusing with "has not been prepared yet" until the service restarted.
- **`snoutdata gen types typescript --ref` works without `psql` installed.** It reads your hosted
  project's schema through your sign-in, so it runs on a machine with no Postgres tools.
- **A function whose imports cannot be fetched says why in plain text**, without terminal colour
  codes in the message.
- **A function that requires a key now checks the token it is called with.** The `Authorization`
  token must be signed by your project and not expired: the app key, the
  service key and a signed-in user's token all work, and anything else gets `401 Invalid JWT`.
  Functions deployed with `--no-verify-jwt` are unchanged.
- **After you rotate keys, your functions get the new keys too.** `SNOUTDATA_APP_KEY` and
  `SNOUTDATA_SERVER_KEY` inside a function kept the old ones, so a function calling its own
  project was refused until it was deployed again.
- **A burst of API requests is limited cleanly.** Past your plan's requests per minute you get
  `429` with `retry-after`, and other projects are unaffected. Before, a large burst could briefly
  drop connections for every project on the same server.
- **Rotating keys or changing an auth setting no longer restarts your database.** Connections
  stay up; the data API and auth pick up the change within a few seconds. It used to restart the
  whole project, about half a minute without a database.
- **An upload refused for its size no longer breaks your next request.** After a `413`, the next
  request on the same connection could fail with a connection reset.

## 2026-10-01

- **You choose what Ask AI may see of your data**: nothing from your databases, or the schema of
  the project you are looking at (never its rows). Ask AI asks once; after that it is on your
  Account page, and a project can have its own setting on its Settings tab, for example nothing
  from production.
- **Rotating your API keys no longer interrupts Storage or Realtime.** Uploads failed and database
  changes stopped arriving after a rotation until the service restarted. Both now pick up the new
  keys on their own.
- **Production projects ask before every change.** The confirmation before a statement that
  changes data now recognises every way a statement can do that, not only the ones that start with
  the command's name. The same check guards Studio's read-only connections and its agent tools.
- **Tables anyone can reach are flagged.** A table in `public` with row-level security off is
  readable and writable with your app key once the data API is on. The table browser now marks it
  RLS off, and the Data API tab lists every such table with a one-click switch to turn row-level
  security on, and an example policy to start from.
- **The SQL tab handles long and large queries.** A statement is given its full 30 seconds and
  stops with the database's own message, where one over ten seconds used to fail with "This
  function could not be run". A very large result shows its first 500 rows and counts the rest
  without slowing anything down. A write says what it changed ("10 rows deleted", not "0 rows"),
  and a refusal says what is in the way, such as the table still using an extension you are
  switching off.
- **Cron jobs delete.** Delete on a job answered "could not find valid entry" and left it
  running. A schedule the database refuses is now explained inside the dialog.
- **The dashboard no longer goes blank after an update.** A page opened while a new version was
  going out could stay empty for hours. It now loads the new version.
- **Smaller fixes.** The activity log names every action in words, and what the CLI does is filed
  under CLI rather than You. Resetting the password and removing a push key or service account ask
  first. A refused extension says so where you clicked, and messages clear on their own. The Data
  API log tab knows when the API is on. The heaviest-statements list says which role ran a
  statement whose text is hidden. Time series shows dates, intervals and run times in plain units.
  `snoutdata products` suggests enabling only a product that is off.
- **A project's first tab is now Overview**, in the dashboard and in Studio: its state, size,
  connections, keys and recent activity, where it said Dashboard before.
- **API docs is now Data API** in the dashboard, under Services, with two tabs: Settings for the
  switch that turns REST and GraphQL on, and Docs for the reference to your own tables, whose
  snippets now use `@snoutdata/client`.
- **The project menu is regrouped.** Extensions, Cron and Time series sit under Database, since
  they run inside Postgres; Services is the servers beside it (Auth, Storage, Data API, Functions,
  Realtime, Push); Manage is Logs, Domains and Settings.
- **Run the whole stack yourself.** Postgres, auth, the REST and GraphQL API, storage, Realtime and
  functions on one machine with Docker Compose, behind one gateway, from the same open-source
  servers Cloud runs. Three commands, keys made for your stack alone, and your client code works
  unchanged. [Run the stack yourself](/stack/self-hosting), source at
  [snoutdata/snout-stack](https://github.com/snoutdata/snout-stack).
- **The desktop app is now SnoutData Studio**, and the dashboard says so: your account, your plan
  and your team read Studio and Cloud. The `snoutdata` CLI says it too from its next release, in
  its help, its sign-in and the tools `snoutdata mcp` borrows. Nothing about either product
  changes. See [Cloud projects in Studio](/studio/projects).

## 2026-09-30

- **Every function is given `SNOUTDATA_URL`, `SNOUTDATA_APP_KEY` and `SNOUTDATA_SERVER_KEY`**,
  so it can call its own project with no configuration. The variables functions were given before
  are still set, so a deployed function keeps working. See [Snout Functions](/stack/functions#secrets).
- **`snoutdata` CLI 0.9.0.** `functions deploy` reads a function from `functions/<name>/`, or from the
  folder `--dir` names. `gen types typescript` writes the schemas and the helper types and nothing
  else; `--data-api-version` is still accepted and does nothing.
- **Snout Functions run on a new runtime.** A warm call takes about 2 ms and a function holds
  any number of waiting requests at once, where 100 held for 20 seconds used to lose most of them.
  A function that runs out of memory, CPU or time is now told which one, and a changed secret
  reaches the very next request. It is our own, open source as
  [snout-functions](https://github.com/snoutdata/snout-functions). Nothing to change in your code:
  [Snout Functions](/stack/functions).
- **Your functions run in a process of their own.** Each project's functions now run apart from
  every other project's on the machine, confined to your project's code and secrets as a user of
  their own, so even code that escaped its sandbox could not reach another project. A first call
  to a project that has been idle takes a few milliseconds more. [Security](security).
- **One function that keeps growing no longer takes the others down.** When the functions on a
  host near their shared memory, the one holding the most is stopped and its caller is told why; the
  rest keep answering.
- **An emailed sign-in code can no longer be guessed.** After five wrong tries a code stops working
  and answers as an expired code does, so your app needs no change; the person asks for a new one.
- **Keeping a session signed in is faster.** Refreshing a session now takes about 3 milliseconds on
  its own, and a project answers roughly twice as many refreshes a second as it did a day ago, so a
  busy app's sign-ins stay quick when many devices refresh at once. Nothing to change.
- **GraphQL can do more, when you ask it to.** Filter by related rows (`some`, `every`, `none`),
  order by a related field or by how many related rows there are, upsert with `onConflict`,
  `distinctOn`, keep a table off the root, read domains, composites, enum arrays and PostGIS
  columns (as GeoJSON, with spatial filters), reflect overloaded functions and computed fields that
  take arguments, cap what one document may ask for, run only registered documents for the public
  key (with persisted queries), see the SQL and plan behind a request, and ask why a table is not in
  the schema. Each is off until a comment on the table or schema switches it on, so nothing changes
  for a project that does not: [GraphQL](/stack/graphql#more-when-you-switch-it-on) lists them.
- **GraphQL checks every request against the specification before running it**, with the same
  error sentences as GraphQL's reference implementation. A document it used to answer despite a
  mistake is now refused with the reason, most often an enum value written as a string
  (`{plan: {eq: "free"}}` instead of `{plan: {eq: free}}`) or a variable declared with the wrong
  type. [GraphQL](/stack/graphql#requests-are-checked-before-they-run) shows the fixes, and how a schema
  can switch the checks off while a client catches up.
- **GraphQL refuses a document that spreads fragments over a million times**, where it used to work
  through all of them before answering.

## 2026-09-29

- **Authentication runs on our own server.** Sign-up, sign-in, sessions, email links, multi-factor,
  Google and GitHub sign-in and SAML single sign-on now run on
  [snout-auth](https://github.com/snoutdata/snout-auth), open source, for every project with
  auth on and for SnoutData itself. Nothing to change: the same endpoints, the same tokens, the
  same `auth` schema and your existing users and sessions. It uses about a megabyte of memory where
  the previous server used over ten. What behaves better: a sign-up sent twice at once no longer
  fails with a server error, one emailed link or one authenticator code can no longer be spent
  twice at the same moment, a single sign-on that fails now returns to your app's own address with
  the error rather than to your site's home page, and a refused SAML response is no longer echoed
  back into the error.
- **HTTP from SQL (pg_net) sends each request on its own.** A request queued behind a slow one no
  longer waits for it (a request now reaches the server in about a millisecond after COMMIT, where
  it could take a second or more), responses appear as they arrive, and an endpoint that never
  answers can no longer stop every later request in the project. A request to an internal address
  is refused with a sentence saying which address and why, a header containing a line break is
  refused rather than sent, and `headers` now holds the final response's headers after a redirect.
  Same functions, same tables, nothing to migrate. See
  [How a request is sent](/stack/extensions#how-a-request-is-sent).
- **GraphQL is faster, and has its own page.** A query after a schema change answers several
  times sooner, a connection's memory no longer grows with every change it lives through, and
  creating a temporary table or refreshing a materialized view no longer makes the next GraphQL
  request read the whole schema again. A `BigInt` or `UUID` argument that is not one is now refused
  with a GraphQL error naming the type, instead of reaching the database. A role granted to a user
  takes effect on their next request. [GraphQL](/stack/graphql) documents the whole API, including how to
  switch introspection on for GraphiQL and code generators.
- **Each Snout Function has its own memory and concurrency.** On the dashboard's **Functions**
  tab, choose the memory one worker may use and how many workers a function may run at once,
  within your plan (up to 2 on Free, 4 on Plus, 8 on Pro). Memory × workers may not exceed your
  project's memory, and the tab shows the total before you save. The same from the CLI
  (`snoutdata functions size <name> --memory 256 --concurrency 4`, and `functions list` shows each
  function's size), Studio's project tab, and the MCP tool `size_function`. See
  [Memory and concurrency](/stack/functions#memory-and-concurrency).
- **An access token can be limited to one project.** `snoutdata tokens create --project REF`, or
  the Project picker under Access tokens in the dashboard, makes a token that reaches that project
  and nothing else, so a leaked CI secret costs one project rather than the account. `tokens list`
  and the dashboard show which project each token reaches. See [the CLI](/developers/cli#tokens).
- **An expiry set through the MCP `create_token` tool is kept.** It was dropped, so those tokens
  never expired. Tokens made that way before today still do not; revoke and remake any that should.
- **Updating an extension works.** `alter extension <name> update` on an extension the image
  carries (pgvector, pg_graphql, PostGIS and the rest) used to fail with `pgaudit stack is not
  empty`; it now updates. See [Extensions](/stack/extensions).
- **Only the owner role manages extensions.** Other login roles you create follow Postgres's own
  rules and can no longer create or drop the extensions the image carries.

## 2026-09-28

- **The dashboard links to the status page.** Your account menu now has **Status**, which opens
  [status.snoutdata.com](https://status.snoutdata.com).
- **[status.snoutdata.com](https://status.snoutdata.com) covers more.** Besides hosted databases
  and creating projects it now reports project APIs, sign-in, the dashboard, the AI assistant, app
  downloads and updates, the website and the docs, each checked from the outside every fifteen
  minutes, with 90 days of history per part. Scheduled maintenance and incident updates are posted
  there, and you can follow it with the [Atom feed](https://status.snoutdata.com/feed.xml).
- **Realtime runs on our own server**, [snout-realtime](https://github.com/snoutdata/snout-realtime),
  open source. Nothing to change on your side. Table changes now arrive as they are committed
  rather than by polling, the first subscription on a quiet project is no longer dropped, and a
  policy that raises an error for one subscriber no longer stops changes for everyone else. See
  [Realtime](/stack/realtime).
- **Push has its own section in the docs.** [Push notifications](/stack/push) is now a
  page per job: switching it on, then browsers, iPhone and Android step by step (what you need,
  each step, how to tell it worked), devices, sending, the delivery log, and troubleshooting with
  every error each platform gives.
- **Realtime: table changes with a filter.** A subscription with a `filter` (`done=eq.false`,
  say) was refused with "invalid column for filter" on any table you made. It now subscribes and
  receives the rows the filter matches.
- **Realtime: signals over HTTP.** Sending on a channel you have not joined (the client sends
  it over HTTP then) failed with a 404. It now reaches everyone on the channel.

## 2026-09-27

- **`@snoutdata/client` 0.3.0.** `db.push`: register a device, subscribe a browser, join a topic,
  send, and report a notification received or opened. See [Push notifications](/stack/push).
- **CLI 0.6.0.** `snoutdata products enable push`, and `snoutdata push credentials` to set and
  check a project's Apple and Firebase keys from a terminal.
- **Resizable dashboard sidebar.** Drag its right edge to adjust the width, just like the chat
  panel. Your width is remembered; double-click the edge to reset it.
- **Dashboard account menu.** Click your name in the sidebar to open Settings, visit
  snoutdata.com or Docs, choose Light, Dark or System appearance, or log out.
- **Your display name.** The dashboard shows your name instead of your email address. It starts
  as the name your sign-in provider gave, or a guess from your email address, and you can change
  it under Settings, Your profile.
- **Push notifications.** A project can send notifications to iPhone, Android and the web, from
  SQL (`push.send`) and from `/push/v1`. Switch it on from the dashboard's Push tab, on every plan.
  The devices, the queue, the delivery log and your Apple and Firebase keys are tables in your own
  database, and your row-level security decides who may send. See [Push notifications](/stack/push).
- **CLI 0.5.1.** The npm package carries its licence, the Apache License 2.0, with a NOTICE file.

## 2026-09-26

- **Dashboard.** The Storage tab can make and delete spaces, make a space public or private,
  and upload, download and delete files. Upload takes several files at once, into an optional
  folder, or a drop onto the Files card. Each change goes through your project's storage API, the
  same one your app uses.
- **`@snoutdata/client` 0.2.2.** A sign-in that leaves the page and comes back (SSO, GitHub, a
  magic link) completes when the session is kept in `cookieStorage`. In 0.2.0 and 0.2.1 it did not.
- **`@snoutdata/client` 0.2.1.** Without a `Database` type, rows and function results are `any`,
  so untyped code reads them without a cast. `insert(...).select()` (and
  `update`, `upsert`, `delete`) returns the table's rows. With a `Database` type from
  `snoutdata gen types typescript`, rows stay exact.
- **`@snoutdata/client` 0.2.0.** A session can live in a cookie on your parent domain, so your
  subdomains share one sign-in ([`cookieStorage`](/stack/auth#one-sign-in-across-your-subdomains)). Adds
  `identity.signInWithIdToken` (Google One Tap and similar), `identity.ssoSignIn`,
  `identity.startAutoRefresh`, and a `debug` option that says why a session ended. Two tabs or two
  processes sharing one session no longer sign each other out when one refreshes it.
- **Dashboard.** A project's API tab starts its code with `@snoutdata/client`.
- **Time series.** SnoutTime 0.1.6. Automatic sealing failed with "permission denied for schema
  snouttime_internal" once a series had a sealed partition, and the dashboard's Time series tab
  showed the seal job as failed. Partitions due for sealing were still sealed; what failed was
  the check for a sealed partition that has changed enough to seal again. It runs now.
- **Time series.** SnoutTime 0.1.5. With SnoutTime switched on, `DROP TABLE` failed for every
  table in the database with "permission denied for schema snouttime_internal". Dropping a table,
  a series table and its partitions included, works again.
- **Time series.** SnoutTime 0.1.4. A `LATERAL` join for "the latest reading at or before each
  event", over a table with many series, no longer slows down as the number of series grows.
- **Time series.** SnoutTime 0.1.3. A query over a few hosts or a short stretch of time reads
  only the part of a sealed partition it needs, and a `WHERE host IN (...)` on the sort key seeks
  to each value instead of scanning. A filter written as `ts >= '2026-09-26 12:00+00'::timestamptz
  - interval '1 hour'` now narrows to the partitions it reaches while the query is planned
  (`snouttime.plan_time_bounds`, on by default). Projects move onto it on their own; see
  [Versions and upgrades](/stack/snouttime/limits#versions-and-upgrades).

## 2026-09-25

- **GitHub.** [snoutdata/snoutdata](https://github.com/snoutdata/snoutdata) is the place to start:
  these docs, and runnable examples for [`@snoutdata/client`](https://github.com/snoutdata/snout-client)
  (a Node script, and a web page with sign-in and row-level security). "Edit this page" on any
  docs page opens its file there.
- **CLI.** The source is on GitHub at [snoutdata/snout-cli](https://github.com/snoutdata/snout-cli),
  open source under the Apache License 2.0.
- **Client.** `@snoutdata/client` is on GitHub at
  [snoutdata/snout-client](https://github.com/snoutdata/snout-client), under the Apache License 2.0
  (version 0.1.0 was published under MIT and stays MIT).

## 2026-09-24

- **Dashboard.** A project's sections now sit in the side rail. The SQL editor and the table
  browser are one **Database** section, and the table browser no longer lists the platform's own
  schemas beside yours.
- **Dashboard.** A **Realtime** tab, and Snout Function calls charted from the project's own
  usage.
- **Auth.** Write your own subject and HTML for any of the five auth emails, with a preview, from
  the Auth tab or with `snoutdata auth template`. See [Auth](/stack/auth).
- **Auth.** Setting up **Sign in with Google** is now a step-by-step guide in the dashboard.
- **CLI 0.5.0.** Knows about SnoutTime partition states.

## 2026-09-23

- **`@snoutdata/client` 0.1.0** is on npm: our JavaScript client for a Cloud project (data API,
  auth, storage, realtime, functions).
- **Time series.** **SnoutTime** is in every project: partitioned series tables, sealed columnar
  partitions, rollups, gap filling, as-of joins and tiering to S3. Switch it on from the
  dashboard's Time series tab or the desktop's table designer. See
  [Time series](/stack/snouttime/overview).
- **Products from the dashboard.** Auth, Storage and the data API each have an on/off switch on
  their tab, so none of them needs the CLI any more. A new project has its API keys and Realtime
  from the moment it is created.
- **Sign in with Google** for your project's own users, from the dashboard or the CLI.
- **Production.** Mark a project production, or stop, from Settings at any time (it used to be
  set only at create). On a production project, a statement that changes things now asks you to
  confirm instead of being refused, and the confirmation is on the audit log.
- **Auth emails** use a clean house template by default, on new projects and ones that already
  had auth on.
- **Realtime** now covers schemas you create after the project was made.
- **CLI 0.4.1.**

## 2026-09-22

- **pg_cron works.** Scheduled jobs run, and a **Cron** tab in the dashboard lists them and can
  switch pg_cron off. See [Extensions](/stack/extensions).
- **pg_net** is available. Each project now gets short-lived storage credentials scoped to its own
  data, and its network cannot reach our infrastructure, which is what makes outbound HTTP safe
  to offer.
- **Request limit.** The HTTP API counts requests per minute per project: 600 on Free, 3,000 on
  Plus, 6,000 on Pro. See [Limits](limits).
- **CLI 0.4.0.** `products`, `domains`, `projects show` and point-in-time restore, the same
  operations `snoutdata mcp` gives an agent. No tool takes a secret as an argument.
- **Agent Skill.** The CLI is published as an Agent Skill any coding agent can install:
  `npx skills add https://snoutdata.com`. See [the SnoutData skill](/developers/agent-skill).

## 2026-09-20

- **Dashboard.** The navigation is grouped, opens on a phone, and the Ask AI dock can be resized.

## 2026-09-19

- **Dashboard Ask AI** knows your project's tables, runs read queries in place, and asks before
  anything destructive.
- **Dashboard.** Plan and team pages redesigned; you can change plan in the billing portal.
- **CLI 0.3.0** on npm, and as a native binary that does not need Node. See
  [install the CLI](/developers/install-cli).

## 2026-09-17

- **Sign-in** moved to `accounts.snoutdata.com`. Nothing to change on your side. Signing out of a
  browser now signs out only that browser.

## 2026-09-14

- **Dashboard Ask AI.** A model picker, a context size, and a copy button on answers.

## 2026-09-13

- **Usage.** Snout Function calls are counted and shown with the rest of a project's usage.

## 2026-09-12

- **One dashboard.** Your account, plan, billing and team moved from snoutdata.com into
  dashboard.snoutdata.com, which now opens on the account, with your projects under it.
- **Edge Functions are now Snout Functions.** Same thing, same API.
- **New projects** start with an empty `public` schema.

## 2026-09-11

- **Plans.** Fewer projects per plan at the same prices: Free 1, Plus 2, Pro 5. Existing projects
  are untouched; an account over its new cap keeps everything and cannot create another.
- **Connections.** Every project runs with the same Postgres `max_connections`, and your plan's
  connection limit is enforced at the front door. Plus now gets its full 100.
- **Backups** are also copied to a second AWS region. See [Durability](durability).
- **`snoutdata start`** runs a project on your own machine, Windows included, from a plain
  install. See [local development](/stack/local).
- **The data API** can be switched on by anyone on a paid plan, you can write your own storage
  policies, and Realtime table `changes` are delivered.

## 2026-09-10

- **The full stack is live**: Auth, Storage, Realtime, the REST and GraphQL data API and Snout
  Functions, at `<ref>.api.snoutdata.com`. See [the API](/stack/api).
- **Snout Functions.** Deploy your own TypeScript, with its own secrets. See
  [Snout Functions](/stack/functions).
- **Extensions.** An allowlist of extensions you can create yourself.
- **CLI 0.2.0.** `start`, `stop`, `status`, `gen types typescript` and `keys`.

## 2026-09-07

- **CLI on npm**, 0.1.0 to 0.1.2. `npx snoutdata init` turns an empty folder into a working
  `DATABASE_URL`.
- **Dashboard.** Lists page and search on the server.

## 2026-09-06

- **Pause emails.** You are told when a Free project pauses. Production is a paid feature.
- **Cold projects** are kept for six months after they go cold, not erased.
- **CLI.** Migrations, and `snoutdata mcp` for agents.
- **Sign a terminal in** by typing a code into the dashboard.
- **Security.** Your database password is the only way in as your user.

## 2026-09-05

- **Dashboard live** at dashboard.snoutdata.com: projects, the audit log, access tokens, the plan,
  a SQL editor, a table browser, Ask AI, light mode, and usage charts.
- **Backups** on a schedule, kept by plan, and restored and checked every night.
- **Point-in-time restore** into a new project beside the original, which is left untouched.
- **Export** a copy of a database and download it.
- **Share a project** with your team.
- **Storage quota** is enforced; a full project goes read-only and the dashboard says so first.
- **Access tokens** (`sdt_…`) for CI and scripts, which do not expire.

## 2026-09-04

- **SnoutData Cloud opens.** Hosted Postgres you create through the API, reachable from anywhere
  at `<ref>.db.snoutdata.com` over TLS. Connecting to a paused project wakes it while you wait.
