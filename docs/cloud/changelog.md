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

A **Notice** changes what your plan includes or how your data is kept. A **Security fix** says what
was affected and that it is fixed; there is nothing to do unless it says so.

## 2027-01-01

- In ChatGPT, Claude and other chat apps, your project list now says which SnoutData account you are signed in to.
  [How to use another account](./chat-apps.md#use-another-account).
- When you ask to switch accounts in ChatGPT, the steps connect the new account before the old one is disconnected,
  so SnoutData stays available in your chats.
- When you connect an app, the page shows the account it will use first, with a button to use another one.
- An app that tells SnoutData it was disconnected loses its access at once.

## 2026-12-31

- On your own servers, a table you add to a running copy is copied beside the others, which go on.
  [How to add one](./from-another-database.md#add-a-table-later).
- On your own servers, `snout-pheme` goes on at once after a restart.

## 2026-12-30

- Setting up a change stream from MySQL is easier: the dashboard asks for its tables, Amazon RDS and Aurora work
  without a certificate, and text in latin1 is copied too.
- A change stream from Amazon Aurora goes on by itself after a failover.
- Change streams go on by themselves after your project's database restarts, and a destination that stands still
  now says so.
- On your own servers, `snout-pheme check` lists everything that would stop a copy before it starts, and
  `skip_columns` leaves columns out of it.
- The dashboard shows how a copy you run yourself is doing: its state, how far the first copy is, and its last sign of
  life. [Where to find it](./from-another-database.md#5-see-how-far-it-is).

## 2026-12-29

- **Notice:** adding servers to a project and sharding its tables are paused for now. A new version is on its way.
  Everything you have keeps running.
- **Continue with ChatGPT.** Sign in to the dashboard with your ChatGPT account, beside Google, GitHub and your
  work email. If you already have an account with the same email address, you land in that account.
- The dashboard has a new sign-in page. It marks the way you signed in last time on this browser, and links the
  terms and the privacy policy.
- When a project with its own failover can't take writes, its page now says so within about two minutes.
- Fixed: when you connect an app such as ChatGPT or Claude and sign in with GitHub, ChatGPT or SSO on the way, you
  come back to the page where you allow it.
- Fixed: when a part of a project, such as sign-in, can't be started, the database keeps taking new connections.
- Fixed: a project you resume right after pausing it is ready again within seconds.

## 2026-12-28

- **Security fix:** on projects with dedicated servers, very long SQL statements are limited, so one client can't slow
  down the others.
- **Security fix:** on projects with dedicated servers, roles and settings made with `SET` behave as on Postgres, also
  when they are sent together with other statements.
- **Security fix:** on projects with dedicated servers, the router's own connections to your database now use a
  fixed `search_path`.
- When you sign in with an emailed code and it doesn't arrive, the sign-in window now says what to try, and
  lets you change the email address.

## 2026-12-27

- **Security fix:** on projects with dedicated servers, settings a client gives in its login options, such as
  `options=-c search_path=...`, stay with that client. In transaction mode, another client of the same database
  user could get them. If your policies or schemas depend on such a setting, that client could see or change
  rows that were not meant for it. Settings made with `SET` were not affected.
- Notice: a project's page now also says when its database is running but doesn't answer, and that we have been
  told.
- Fixed: on projects with dedicated servers, a transaction whose first statement is refused because the database
  can't be reached stays failed until its end, as on Postgres itself.
- Fixed: a project with a very large number of clients stayed partly unreachable after a pause, a move or a size
  change.

## 2026-12-26

- Notice: when a project's database, or another part of the project, can't be started, the project's page now
  says so, and that we have been told.
- Fixed: on projects with dedicated servers, nested transactions work as they do on Postgres itself, also in
  Django and Rails: a savepoint right after `BEGIN`, `COMMIT AND CHAIN` and `COMMIT PREPARED`.

## 2026-12-25

- Fixed: a project on its own server can be restored to an earlier moment. A project spread over more than
  one server cannot be restored this way yet.
- Fixed: on projects with dedicated servers, when the database switches to its replica, open connections
  end right away with an error that drivers recognize, so your app can reconnect.
- Fixed: asyncpg, psycopg's pipeline mode and pgx work as they do on Postgres itself on projects with
  dedicated servers, also after an error in a transaction.
- Fixed: when a project is read-only because its server is low on disk, the dashboard says so. On shared
  servers there is nothing for you to do; on your own servers it says
  [how to make room](./limits.md#when-the-servers-disk-is-nearly-full).
- **Bring another database into your project**, step by step: copy the tables you name, then follow every change, so
  you can move without stopping your app, or keep both. We run it, or you run it inside your own private network. It
  reads MySQL today, Amazon Aurora included. See
  [From another database into your project](from-another-database.md).

## 2026-12-24

- Change streams now email you before a destination loses changes. If one is too slow, away or paused, you
  hear about two days before the changes it has not received are deleted, and its row shows the time left.

## 2026-12-23

- The CLI can manage change streams: turn them on, add, pause and resume a destination, and print the
  trust policy an Amazon SQS role needs. Change streams are in early access.

## 2026-12-21

- **SnoutData Cloud is listed on the CSA STAR Registry** at Level 1. Our self-assessment on the Cloud
  Security Alliance's CAIQ v4.1 is public there to download: [the listing](https://cloudsecurityalliance.org/star/registry/snoutdata-inc/services/snoutdata-cloud). [Security](./security.md).

## 2026-12-20

- **Routines can act.** A prompt can now call your project's Functions, for example to post to a chat, and
  read websites. You choose which ones for each routine. Routines are now in the menu below AI. If yours were
  set up before, choose **Update** on the page. [How it works](./routines.md).
- The AI model for Routines is chosen from the same list as in Ask: SnoutData AI's models, which use your
  balance, and your project's own.

## 2026-12-19

- **Routines.** Tell Liby what you want to know and when, such as "every day at 6 pm, send me how many
  people signed up". She writes the routine, you change what you like and confirm, and it arrives by
  email. It runs inside your project, reads only, and keeps a history of every run. A saved SQL query
  works too. On Plus, Pro and Business. [How it works](./routines.md).

## 2026-12-18

- Fixed: a new connection made while a project's database switches to its replica now waits for the
  new primary instead of being refused.

## 2026-12-16

- SnoutData works in GitHub Copilot CLI: add it with
  `copilot mcp add --transport http snoutdata https://mcp.snoutdata.com/mcp` and sign in with your
  SnoutData account. [How to connect](./chat-apps.md).

## 2026-12-15

- SnoutData works in GitHub Copilot Chat in VS Code: add `https://mcp.snoutdata.com/mcp` as an MCP
  server and sign in with your SnoutData account.

## 2026-12-13

- **Tables and SQL** is one page in the dashboard: your tables on the left, and tabs for tables and
  queries. The editor completes table and column names, runs the statement under the cursor, shows
  a plan with Explain, keeps a history, and downloads results as CSV or JSON.
- Adding a model ends on what your app needs: the base URL, the model's name and a key for just that
  model, shown once. Bedrock embedding models added by the guide now serve `/embeddings`.
  `snoutdata ai keys create` takes `--env` and `--copy`.
- **SnoutData is in Claude's connector directory.** Open
  [SnoutData in Claude](https://claude.ai/directory/connectors/snoutdata), choose Connect and sign in.
  Other MCP apps use `https://mcp.snoutdata.com/mcp`. [How to connect](./chat-apps.md).

## 2026-12-12

- **Automatic embeddings.** On the AI page's Embeddings tab, or with `psyche.embed_column` in SQL, name
  a text column, a vector column and a model, and the vectors stay filled as rows change.

## 2026-12-11

- **Autoscaling** on the Scaling page, for Pro, Business and your own servers. On by default: an
  instance is added after 10 minutes at 70 % CPU and removed after 6 hours under 25 %, within the
  plan's limits.

## 2026-12-09

- While a database restarts or scales, a new connection is refused with SQLSTATE `57P03`
  (`LEPIS-HOME-UNREACHABLE`), which drivers and pools retry.

## 2026-12-08

- The assistant in Slack runs read queries in a direct message, each shown on a card and run when you
  allow it.

## 2026-12-07

- **SnoutData in Slack.** Ask the assistant about your projects in a channel or a direct message;
  `/snoutdata alerts <ref>` sends a project's alerts to a channel. [Liby in Slack](./slack.md).
- The assistant can create a project for you, in the dashboard or in Slack, once you allow it.
- Access tokens work for accounts that sign in with single sign-on.
- Set how many clients may connect at once, 20 to 5,000 on a paid plan (500 on Free), on the
  Connection pooling card or with `snoutdata db pool clients`.

## 2026-12-05

- Turning on the data API lists any `public` table the app key could read and change with row-level
  security off, and asks before going on.
- `snoutdata db logins` makes a database login with only the grants a service needs.
- **Realtime for your own app's users.** Register your backend's public signing key with
  `snoutdata keys signing set`; Realtime, the data API and storage accept the tokens it signs, with
  your claims in `snout_identity.claims()`.
- Before a planned restart, open connections get error `57P01` so clients reconnect at once.

## 2026-12-02

- Container logs keep a repeated line once with a count, and a container's last five minutes when it
  stops.
- A container's memory over the last 24 hours or 7 days, with each time it ran out.
- On your own server, cap the memory of the database, each service and each container in Resources.
- Team owners can remove their team from Team billing.

## 2026-12-01

- Containers are on the stack map, in Services and in Resources, with their memory cap. On your own
  server, Resources shows what each part uses now and what is free.

## 2026-11-30

- **SnoutData is in ChatGPT's plugin directory.** Open
  [SnoutData in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af8b83560c08191b429e364eae3c294),
  choose Try in chat and sign in. [How to connect](./chat-apps.md).

## 2026-11-27

- **Realtime has a switch, and starts off.** Turn it on from the project's Realtime tab, Studio or
  `snoutdata products enable realtime`. What each plan includes is the same.
- On dedicated servers, only the services your projects use run, and their memory goes to your
  projects.

## 2026-11-26

- A Resources card on the project overview: what the database and each service reserve and use.

## 2026-11-22

- **Notice: every project runs Postgres 19.** Projects made before 2026-11-21 were upgraded in place,
  with their data, statistics and backups, using the upgrade path we tested on beta 3 and beta 4.
- Project alert emails use the same layout as the rest of our mail.
- Self-hosted: the stack's metadata store runs Postgres 19 on the `metadata-data-19` volume; the
  `metadata-data-18` volume is left for you to remove.

## 2026-11-21

- **New projects run Postgres 19.0**, after four weeks of testing on Postgres 19 beta 3 and beta 4.
  Data checksums are on. New: `REPACK`, `INSERT ... ON CONFLICT DO SELECT`, `IGNORE NULLS`,
  `COPY ... (FORMAT json)`.
- Self-hosted: the database image is `ghcr.io/snoutdata/snoutpod-postgres:19`, amd64 and arm64.

## 2026-11-19

- **The Security page is corrected** on where your data is held, and lists every provider that
  handles it. [Security](security#where-it-runs).

## 2026-11-18

- **Notice: new plan prices.** Plus $15 a month, Pro $30, Business $100 with 5 seats and $20 for each
  seat after. What each plan includes is the same. [Pricing](https://snoutdata.com/pricing).
- **Notice: clusters are on Pro (five slots) and Business.** A Free or Plus project is one database.
- **Resume** starts a paused Free project, from the dashboard or `snoutdata projects resume`; a
  connection to a paused project is refused and names that command. [Pausing](limits#pausing-and-waking).

## 2026-11-16

- **Sites:** publish a front end at `<name>.snoutpages.dev` from the Sites page,
  `snoutdata sites deploy`, or the assistant, with rollback. 1 site on Free, 2 on Plus, 5 on Pro, 50
  on Business. For development and demos. [Sites](/stack/sites).
- A policy or grant written to `anon`, `authenticated` or `service_role` is written to `snout_app`,
  `snout_member` or `snout_server`, so tutorial policies work with your keys.
- The assistant checks its work: it reads a table with the app key, or a published page, before it
  says it works.
- A dedicated project's Scaling page shows each of its servers: zone, size, memory, CPU and room left.
- Search opens on your last three pages; your projects come first in the side menu.

## 2026-11-15

- The assistant's first suggestions follow your project: open alerts, tables without row-level
  security, a first table or function, sign-in.

## 2026-11-14

- **Build your backend from ChatGPT or Claude** over MCP at `https://mcp.snoutdata.com/mcp`: projects,
  tables with row-level security, functions and auth. Connected apps are listed, and disconnected, on
  the Access tokens page. [How to connect](./chat-apps.md).
- A welcome and a tour, once per account, and again from the account menu.
- The dashboard signs in with an email and password, for accounts that have one.
- Project names are letters, numbers, hyphens and underscores, everywhere.
- The assistant sees each table's row-level security and policies.

## 2026-11-13

- Test a deployed function from Functions, Code, with the method, path, headers and body you write.
- Your language is kept on your account, on every device.
- The dashboard's dropdowns open its own menu, and typing jumps to an option.

## 2026-11-12

- **The dashboard's assistant builds with you:** your database, functions and auth, asking before
  every change.
- A function editor under Functions, Code.
- A function stopped at its memory or wall-clock limit writes an error line to its log.
- Docs: [host your front end](../stack/host-your-front-end) on Cloudflare Pages, Vercel or Netlify.

## 2026-11-11

- **Security fix:** functions' DNS resolution carries the fixes for RUSTSEC-2026-0487, 0489, 0490 and
  0491.

## 2026-11-10

- **SnoutData AI inside a project:** add your plan's models to a project's AI gateway, paid from your
  plan.
- Per model, choose whether it reaches nothing, its provider, or its provider and the web.
- A Routes tab, and every model setting, on the dashboard; grant a model to chosen users and groups.
- **Security fix:** functions run SQLite 3.54.1 (CVE-2026-119375).

## 2026-11-09

- **The dashboard's assistant keeps conversations for 30 days to improve the service.** Studio keeps
  nothing. [Privacy Policy](https://snoutdata.com/privacy).
- A failed renewal keeps your plan while the card is retried, then returns to Free.
- Delete account is available once your projects are deleted.
- The Team screen says when members exceed paid seats.

## 2026-11-08

- **The dashboard is in English, French, Spanish and Portuguese**, and so is the assistant.

## 2026-11-07

- **Notice:** Backups and recovery, the Plan page and the Terms of Service (section 13) say when
  writes can be lost: only if the provider loses a server's disk or a whole availability zone.

## 2026-11-06

- **Notice: connection pools grow with the plan.** Free 20 connections for 500 clients, Plus 40 for
  1,000, Pro 80 for 2,000. [Connection pooling](./connection-pooling).
- Adding a node to a cluster with spread tables finishes on its own, each row checked.
- Rate the assistant's answers.
- Planned restarts of the database front door show in your project's alerts.
- Docs: [a map of a cluster](../stack/lepis/overview).

## 2026-11-05

- **Every project has a connection pool**, in transaction mode by default; session mode with
  `snoutdata db pool session`.
- **Password reset with a grace period:** the old password keeps working for up to 24 hours
  (`--grace`, default 60 minutes; 0 ends it at once).
- Containers reach your database inside their own machine at `198.18.54.32:5432`; your IP allow-list
  does not apply to that address. [How](../stack/containers#the-database).
- A new front-door version leaves open connections alone for up to 6 hours.
- A dedicated project also moves up a size when its data outgrows memory.
- Settings, Permissions picks a team from tiles.
- Fixed: the Permissions page was blank from 2026-11-04.

## 2026-11-04

- **Dedicated servers** for Business and Enterprise: two servers in two zones, with automatic
  failover and resizing inside the maintenance window. Ask us to turn them on.
- **IP allow-list** for the database, up to 50 entries. [Security](security#choose-which-addresses-may-connect).
- **Permissions for team projects:** a team default and per-person access, area by area.
- **Sign in to the database as yourself** with `snout_token` and a database token.
- **Metrics** for every server, a minute at a time, kept 8 days; `snoutdata metrics`. [Metrics](metrics).
- **Alerts to Slack or a webhook**, signed with HMAC-SHA256.
- Storage warnings by email at 70 %, 85 % and 95 %, and at read-only.
- Durability warnings by email when the second-zone copy falls behind for 30 seconds or more.
- An email to the owner when the database password is reset.
- `snoutdata db query`, `db run` (one transaction), `db slow`, `usage --tables`; a storage card with
  growth and the day it fills.
- CLI profiles (`--profile`), and a sign-in page for `snoutdata login` with every way in.
- Search and paging on every log; partitions fold under their table.
- `snout_ext` and `lepis` are reserved schemas. [Extensions](../stack/extensions#reserved-schemas).
- A dedicated project's storage limit comes from its disks.
- Docs: [designing a high-write table](../stack/lepis/high-write-tables).

## 2026-11-02

- **Design check** on the Cluster tab and in Studio: what to change so related rows stay on one node,
  with the SQL. `snoutdata cluster check` in CLI 0.20.0. [Distribution keys](../stack/lepis/keys).

## 2026-10-31

- **Maintenance windows:** the hours when a database may be moved while it runs, 2 to 6 AM in the
  owner's timezone by default. [Maintenance window](./infrastructure#maintenance-window).
- A running project whose server is not answering says so, everywhere its state is shown.

## 2026-10-30

- A project scaled to more than one instance keeps that many running through every move.
  [Servers and instances](../stack/metis).

## 2026-10-28

- **A shorter project menu:** Data, Stack and Settings, with Scaling first under Stack and Logs last;
  long pages split into tabs. Old links still open the page they meant.
- *Never lose a write* is renamed **two-zone writes**, and *Stay available* **one zone**.
- **Cluster autopilot can run moves on its own** (Auto), off until you choose it.
  [Operating a cluster](../stack/lepis/operations#the-autopilot).
- **Give it more room** and **Take load off** add a node when no other can take it, if your plan has a
  slot.

## 2026-10-27

- **Scale your app's API:** up to 2 instances on Pro and 3 on Business, or
  `snoutdata projects scale`. [Scale](./infrastructure#scale).
- **A cluster chooses its own keys** (Choose keys for me), and says why for each table.
- Cluster autopilot in advise mode; step in from the cluster map; the map shows data and moves.
- Tables linked by foreign keys move together.

## 2026-10-26

- **Notice: two-zone writes keep one copy in another availability zone**, since 2026-10-22. A commit
  waits up to 20 seconds for it, then is confirmed on the server's disk and in object storage within a
  minute until the copy is back. The backups page and the Durability setting say so.
  [Backups and recovery](durability).
- A map of the whole project on its Overview, and of the cluster on its tab.
- Making a project a cluster keeps its database running.

## 2026-10-25

- The dashboard's assistant lists your project's own models, each saying who pays.
- Adding a model picks from the provider's list.

## 2026-10-22

- **Notice: storage per project is 5 GB on Plus and 10 GB on Pro and Business**, from 8 GB and 20 GB.
  Free stays at 500 MB. [Limits](/cloud/limits).
- **Gentler maintenance restarts:** new connections wait, queries get 10 seconds, idle connections
  close cleanly. Retry on `57P01`.
- A plan change applies to a running database within a minute, with no restart.
- A container sees its own memory, and warns at 80 % and 90 %.
- Fixed: AI gateway provider errors are a 503 with the gateway's `code`, not the edge's error page.

## 2026-10-21

- **Notice: on Free and Plus,** every write is on the server's disk at once and in object storage
  within a minute; the second-zone copy is part of two-zone writes on Pro and Business.
- **`@snoutdata/client` 0.5.0:** `db.ai` calls your project's AI gateway.
- The AI gateway steps around a failing model, and `"model": "auto"` picks one that fits.
- Images built from a Dockerfile upload straight to your project's storage.
- Self-hosted: the metadata store runs Postgres 18 on its own volume.

## 2026-10-20

- **AI in your project:** every project can run its own AI gateway, on every plan, with your own
  keys. [In SnoutData Cloud](/stack/psyche#in-snoutdata-cloud).
- Routes and fallbacks, monthly budgets, and `snoutdata ai` (CLI 0.18.1).
- An out-of-credit provider is a 502 `provider_billing`, not a rate limit.
- Fixed: a provider key is checked at the address that serves it; Anthropic models added from the
  guide use `https://api.anthropic.com/v1` (re-add any added before).
- Self-hosted: `snout-stack` 0.1.12 includes the AI gateway.

## 2026-10-19

- AI gateway: when each key was last used; credits, model access and billing-period budgets.

## 2026-10-18

- **Psyche, our AI gateway, is open source.** [snoutdata/snout-psyche](https://github.com/snoutdata/snout-psyche).
  Prices, keys, budgets, rate limits, stored credentials and calls from signed-in users.
- **Every write is copied to a second zone before it is confirmed.** About a millisecond per commit.
  [Backups and recovery](durability).
- **Never lose a write** on Pro and Business: writes wait if the second-zone copy cannot keep up.

## 2026-10-17

- `snoutdata db push` refuses a migration that ends its own transaction (CLI 0.17.5).
- A function stopped for its CPU limit says so in its log.

## 2026-10-16

- **Containers can be held to an allowlist** of destinations. `snoutdata containers egress`.
- **A cluster node that fails keeps acknowledged writes:** its last writes reach the replica first,
  or failover holds and alerts.
- Alerts for a cluster's home node down and a node not answering.
- `snoutdata db push` runs without `psql` (CLI 0.17.4).
- After removing a team member, the team page offers to reset passwords and rotate keys.
- Projects are the same whichever way you sign in.
- **Security fix:** a function's log lines are filed only in its own project's log.
- **Security fix:** team members change only through invites, removals and role changes.
- Fixed: simultaneous requests for the data API's OpenAPI document share one answer.
- Fixed: concurrent creates cannot exceed your plan's project count.
- Fixed: the first request to a paused project's data API is answered.

## 2026-10-15

- **New project keys carry `snout_app` and `snout_server`.** Earlier keys keep working.
  [Your two keys](/stack/api#your-two-keys).
- A function's address is `/v1/fn/<name>`; `/functions/v1/<name>` still answers.
- **Security fix:** only a verified custom domain is exclusive to a project; an unverified one is
  released after 7 days.
- `snoutdata domains verify` exits 4 until the domain verifies (CLI 0.17.1).

## 2026-10-14

- Deploy a container from a Dockerfile with no registry of yours. [From a Dockerfile](/stack/containers#from-a-dockerfile-with-no-registry).
- Redeploy a container from the dashboard.
- A monthly allowance for what containers send: 5 GB on Plus, 60 GB on Pro.
- Self-hosted: image resizing works. [Run the stack yourself](/stack/self-hosting).

## 2026-10-13

- **Snout Containers:** a Docker image of yours runs beside your project under gVisor. Plus runs one,
  Pro three. [Containers](/stack/containers).
- **snout-containers is open source**, Apache-2.0.
- **Realtime handlers:** a SQL function runs on a client's event, under your row-level security.
- **Socket.IO** clients connect unmodified. [Socket.IO](/stack/socketio).
- Fixed: `snout_live.signal()` run as the owner is delivered.

## 2026-10-12

- **Function logs**, kept seven days. [Logs](/stack/functions#logs).
- **Custom domains** on paid plans.
- Size meters count only the projects you have now.

## 2026-10-11

- The dashboard's assistant has the same face as in Studio.
- A cluster node with damaged pages fails over to its replica on its own.

## 2026-10-08

- A Usage page on the dashboard.
- A CLI older than 0.10.2 is refused, with the command that fixes it.
- Fixed: `install.sh` installs the newest CLI.
- Realtime: clearer channel closes, and the roster on join.

## 2026-10-05

- **Security fixes** from a review of the whole platform. All are live; snout-stack 0.1.4 carries them
  for self-hosting.
  - Auth (snout-auth 0.1.8): emailed links are keyed with the project's secret (links mailed earlier
    stopped working); `redirect_to` follows the allow list; an unconfirmed address cannot be
    claimed by signing up again; Google, GitHub and SAML join an account only on a verified address,
    and SAML only from the provider's registered domains.
  - Storage (snout-storage 0.2.3): form fields are limited; HTML, SVG and XML cannot run script on
    your API address; a signed URL does only what it was made for.
  - Functions run within their CPU limit for the whole call and are confined to their own sandbox;
    extensions with elevated rights resolve names from the system catalog only.
  - Realtime closes clients that stop reading; a private channel's roster follows your policies.
  - Your API address never receives the dashboard's cookie; email templates are never served as pages;
    failed sign-ins count per address, not per project.
  - CLI 0.10.5 verifies the database certificate; `@snoutdata/client` 0.3.3 hardens the PKCE flow and
    redirects.
- Fixed: for part of the day, teams were missing from the dashboard and point-in-time restore failed.
  Nothing was lost.
- A full region says so, and the CLI exits 12 (`no-capacity`).
- The dashboard and CLI show which Postgres a project runs.

## 2026-10-04

- **Sign in to the database with your SnoutData account** from psql 18, at `full` or `read`.
  [Sign in to the database as yourself](/cloud/database-sign-in).
- **The data API is on every plan**, Free included.
- **Guest sign-in.** [Guest sign-in](/stack/auth#guest-sign-in).
- `snoutdata realtime inspect` and `realtime logs`; the wire protocol is documented.
- `@snoutdata/client` from a CDN, with no build step.
- `snoutdata upgrade`; `projects create` prints the ref, not the password.
- status.snoutdata.com also checks from outside our systems.
- **Security fix:** SnoutTime 0.1.7 runs background jobs and triggers with the table owner's rights.
  Projects were restarted onto it, a few seconds each.

## 2026-10-03

- **New projects run Postgres 18.** Existing databases keep their version.
  [Postgres 18](/stack/postgres).
- The front door accepts protocol 3.2.
- SnoutTime is in the self-hosted stack and the local database.
- The CLI and MCP server work with local projects.
- Fixed: socket signals count against your plan's messages a second.

## 2026-10-02

- Data API statement timeouts: 3 seconds for the app key, 8 for a signed-in user.
- Resetting a password, rotating keys or changing an auth setting keeps the database running.
- `snoutdata db restore` moves an export into another project.
- A function that requires a key checks the token it is called with.
- Your files count toward the plan's files allowance.
- Fixed: a two-factor code works once.
- Fixed: a burst of requests is limited to its own project, with `429`.

## 2026-10-01

- Choose what the assistant may see: nothing, or the schema (never rows).
- Tables anyone can reach are flagged, with a switch to turn on row-level security.
- **Run the whole stack yourself** with Docker Compose. [Run the stack yourself](/stack/self-hosting).
- The desktop app is SnoutData Studio.
- The project menu is regrouped, and its first tab is Overview.

## 2026-09-30

- **Snout Functions run on our own runtime**, open source as
  [snout-functions](https://github.com/snoutdata/snout-functions), each project's in a process of its
  own.
- Every function gets `SNOUTDATA_URL`, `SNOUTDATA_APP_KEY` and `SNOUTDATA_SERVER_KEY`.
- More GraphQL, each feature switched on by a comment. [GraphQL](/stack/graphql#more-when-you-switch-it-on).
- GraphQL checks every request against the specification.
- **Security fix:** an emailed sign-in code stops working after five wrong tries.

## 2026-09-29

- **Authentication runs on [snout-auth](https://github.com/snoutdata/snout-auth)**, open source. Same
  endpoints, tokens and users.
- pg_net sends each request on its own.
- Each function has its own memory and concurrency. [Memory and concurrency](/stack/functions#memory-and-concurrency).
- An access token can be limited to one project.
- Fixed: an expiry set through MCP `create_token` is kept; revoke tokens made that way before.

## 2026-09-28

- **Realtime runs on [snout-realtime](https://github.com/snoutdata/snout-realtime)**, open source.
- status.snoutdata.com covers every part of the service.
- Push docs, a page per job. [Push notifications](/stack/push).

## 2026-09-27

- **Push notifications** to iPhone, Android and the web, on every plan. [Push notifications](/stack/push).
- `@snoutdata/client` 0.3.0 (`db.push`), CLI 0.6.0.
- Your display name, a resizable sidebar and an account menu.

## 2026-09-26

- The Storage tab manages spaces and files.
- `@snoutdata/client` 0.2.x: shared sign-in across subdomains, `signInWithIdToken`, `ssoSignIn`.
- SnoutTime 0.1.3 to 0.1.6: faster reads of sealed partitions, and fixes to sealing and `DROP TABLE`.

## 2026-09-25

- [snoutdata/snoutdata](https://github.com/snoutdata/snoutdata), the CLI and `@snoutdata/client` are
  on GitHub under Apache-2.0.

## 2026-09-24

- Sections in the side rail; a Realtime tab.
- Custom auth emails, and a guide for Sign in with Google.

## 2026-09-23

- **`@snoutdata/client` 0.1.0** on npm.
- **SnoutTime** in every project. [Time series](/stack/snouttime/overview).
- Auth, Storage and the data API switch on from the dashboard.
- Sign in with Google for your project's users.
- Production projects confirm a change instead of refusing it.

## 2026-09-22

- pg_cron and pg_net.
- **Notice:** requests per minute per project: 600 on Free, 3,000 on Plus, 6,000 on Pro. [Limits](limits).
- CLI 0.4.0, and the CLI as an Agent Skill. [The SnoutData skill](/developers/agent-skill).

## 2026-09-20

- The dashboard's navigation is grouped and works on a phone.

## 2026-09-19

- The dashboard's assistant knows your tables and runs read queries.
- CLI 0.3.0, also as a native binary. [Install the CLI](/developers/install-cli).

## 2026-09-17

- Sign-in moved to `accounts.snoutdata.com`.

## 2026-09-14

- The dashboard's assistant: a model picker and a copy button.

## 2026-09-13

- Function calls are counted with the rest of a project's usage.

## 2026-09-12

- One dashboard at dashboard.snoutdata.com for account, plan, billing, team and projects.
- Edge Functions are now Snout Functions.

## 2026-09-11

- **Notice:** projects per plan: Free 1, Plus 2, Pro 5. Existing projects are untouched.
- Backups are also copied to a second region. [Durability](durability).
- `snoutdata start` runs a project on your machine. [Local development](/stack/local).

## 2026-09-10

- **The full stack is live:** Auth, Storage, Realtime, REST and GraphQL, and Snout Functions.
  [The API](/stack/api).

## 2026-09-07

- The CLI on npm: `npx snoutdata init`.

## 2026-09-06

- Pause emails; cold projects are kept for six months.
- Migrations, and `snoutdata mcp` for agents.

## 2026-09-05

- **The dashboard is live:** projects, a SQL editor, a table browser, the assistant and usage.
- Scheduled backups, restored and checked every night; point-in-time restore; export.

## 2026-09-04

- **SnoutData Cloud opens.** Hosted Postgres at `<ref>.db.snoutdata.com` over TLS.
