# SnoutData for GitHub Copilot

Lets Copilot work on a [SnoutData Cloud](https://docs.snoutdata.com/cloud/getting-started) backend:
a Postgres database with auth, storage and TypeScript functions. Published by SnoutData.

The plugin adds one remote MCP server, `https://mcp.snoutdata.com/mcp`. It installs no local code.

## Requirements

- A SnoutData account.
- A Copilot surface that loads plugins with MCP servers and can open a browser to sign in.

## Sign in

The first time Copilot uses the server, a SnoutData page opens in your browser. Choose whether Copilot
reaches all your projects or only one, then choose **Allow**.

## Things to ask

- "What tables are in my project, and which have row-level security?"
- "Add a `comments` table where each person reads and writes only their own rows."
- "Deploy a function that returns the ten newest posts, then call it."

## What to know

- Copilot acts with your own access to the projects you allowed. Changes are on the project's activity log.
- The server does not give Copilot your database password or the values of your secrets.
- The server marks which tools only read and which make changes. Copilot's own settings decide when it asks you first.
- It cannot delete a project.
- To disconnect, revoke the app on the Access tokens page of the SnoutData dashboard.

Documentation: https://docs.snoutdata.com/cloud/chat-apps
