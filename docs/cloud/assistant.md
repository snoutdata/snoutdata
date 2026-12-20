---
id: assistant
title: Liby in the dashboard
sidebar_label: In the dashboard
description: Liby, SnoutData's assistant, in the Cloud dashboard. Ask about a project's status, usage, tables, functions and logs, and let her make changes after you allow each one on a card. Which answers a card offers, when she always asks, what it costs and what is kept.
---

# Liby in the dashboard

Liby is SnoutData's assistant. In the dashboard she sits beside every page: choose **Ask Liby** in
the side bar, or press Ctrl+Shift+H (Cmd+Shift+H on a Mac). On a project's pages she is about that
project; anywhere else she knows all of your projects.

She works as you, with your own access. She sees the projects you can see, and nothing else.

## What she can do

Reading never asks. Ask about:

- a project's status, region, usage and backups;
- its tables and schema, and read-only queries over them;
- Snout Functions, their code and their logs;
- auth settings, secrets by name (never their values), containers, sites and domains;
- your alerts.

She can also open the page you need, the SQL editor or a table.

Changes go through a card first:

- run SQL;
- deploy, call, resize or remove a function;
- publish a site;
- turn on a product, change sign-in addresses, set a secret;
- run or restart a container;
- add or check a domain;
- make or change a [routine](./routines.md): something looked up or done on a schedule, and emailed to you;
- create a project.

## Changes ask first

Before a change, she shows a card that says exactly what will run, SQL included, and waits.

| Answer | What it allows |
| --- | --- |
| **Allow once** | This change, this time |
| **Allow for this chat** | Changes like this one, for the rest of the conversation |
| **Always allow** | Changes like this one, on this project, from now on |
| **No** | Nothing; nothing changes |

Some changes ask every time and offer only **Allow once** and **No**:

- any change on a project marked **production**;
- SQL that changes or removes data;
- a change that cannot be undone, such as removing a function;
- creating a project, since it counts against your plan's projects.

A secret's value is never typed to her: the card sends you to the field where you type it, and
she never sees it. She is never given a database password either.

## What it costs and what is kept

What she does comes out of your plan's AI allowance. Your conversations with her are kept 30
days, then deleted.

## Elsewhere

- [Liby in Slack](./slack.md): the same assistant, in a channel or a direct message.
- [Liby in Studio](../ai-assistant/overview.md): on your own machine, next to your SQL.
- [ChatGPT and Claude](./chat-apps.md): build on your projects from the chat app you already use.
