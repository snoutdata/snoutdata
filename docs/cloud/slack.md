---
id: slack
title: Liby in Slack
sidebar_label: In Slack
description: Add the SnoutData app to Slack and ask Liby, SnoutData's assistant, about your projects from a channel or a direct message, get a project's alerts in a channel and ask about an alert in its thread. How to install and connect step by step, what she can do in a channel and in a direct message, how changes are confirmed, the /snoutdata command and how to disconnect.
---

# Liby in Slack

Add the SnoutData app to your Slack workspace and ask Liby, SnoutData's assistant, about your
projects without leaving Slack. Write to her in a direct message, or mention her in a channel. A
project's alerts can come to a channel too, and a reply in an alert's thread is answered with that
alert in mind.

Everything runs as you, through your own SnoutData account, with your own access. What she does
comes out of your plan's AI allowance, as in the dashboard.

## Add it to Slack

### 1. Install the app

Open **[slack.snoutdata.com/slack/install](https://slack.snoutdata.com/slack/install)**. Slack asks
which workspace to add SnoutData to and shows what the app can see and do there. Pick the workspace
and choose **Allow**.

![Slack asking where to add SnoutData, with the Allow button](/img/slack/1-install.png)

Anyone in a workspace that lets members add apps can install it. If your workspace needs an
admin's approval for new apps, Slack sends them the request.

### 2. Say hello

Liby writes to you in a direct message, under **Apps** in Slack's side bar, saying what she does
there.

![The welcome message from Liby in Slack](/img/slack/2-welcome.png)

### 3. Connect your SnoutData account

The first time you write to her, she asks you to connect, in a message only you can see. Choose
**Connect SnoutData**. You can also ask for it any time with `/snoutdata connect`.

![The Connect SnoutData button, visible only to you](/img/slack/3-connect.png)

The link opens the dashboard. Sign in if you are asked to, then check the page:

- **App** is Slack;
- **Address** is your Slack name and workspace;
- **Account** is the SnoutData account you want her to use (**Use another account** switches);
- **What it reaches** is all of your projects, or the ones you pick.

Then choose **Allow**. Slack opens again, and you are connected.

![The dashboard asking you to allow Slack to use your account](/img/slack/4-allow.png)

Each person in a workspace connects their own SnoutData account. Someone who has not connected is
asked to, privately, the first time they mention her.

### 4. Ask

In your direct message with her, just write. She answers in the thread of your message.

![Liby answering about a project in a Slack thread](/img/slack/5-ask.png)

## In a channel and in a direct message

Others read what is said in a channel, so she shows less there.

| Where | What she can do |
| --- | --- |
| A channel, private channel or group message | Your projects' status, your recent alerts and your usage |
| Your direct message with her | Everything she does in the dashboard: tables and schema, read-only queries, SQL, Snout Functions and their logs, auth and storage settings, containers, domains |

In a channel, mention her (`@Liby`) to ask. Ask for more than status there, and she says to ask in
your direct message. Answers always go in the thread of the message that asked, so a channel stays
readable.

## Changes ask first

Reading never asks. Before anything that changes a project, she posts a card in your direct message
saying exactly what she is about to do, with buttons: **Allow once**, **Allow in this thread**,
**Always allow** and **No**. Only you can press them.

![A card asking to run SQL, with Allow once, Allow in this thread, Always allow and No](/img/slack/6-card.png)

On a **production** project, for SQL that changes or removes data, for a change that cannot be
undone, and for a new project, the card offers **Allow once** and **No** only. **Always allow** is
the same setting as in [the dashboard](./assistant.md).

Secrets are never typed into Slack: she sends you to the dashboard page where you type the value.

## Alerts in a channel

In the channel where a project's alerts should go:

```text
/snoutdata alerts <project ref>
```

The ref is in the dashboard, beside the project's name. A test alert is posted. From then on,
reply in an alert's thread and mention her to ask about it ("why?", "what changed?"). To stop them:

```text
/snoutdata alerts off <project ref>
```

The channel is listed on the project's alert settings in the dashboard, where it can be removed too.

## The /snoutdata command

| Command | What it does |
| --- | --- |
| `/snoutdata alerts <project ref>` | Send that project's alerts to this channel |
| `/snoutdata alerts off <project ref>` | Stop them here |
| `/snoutdata connect` | Connect your SnoutData account |
| `/snoutdata disconnect` | Disconnect it |
| `/snoutdata` | List these |

## What is kept

Your conversations with her are kept 30 days, like your conversations in the dashboard, and then
deleted. The messages themselves stay in your Slack workspace, under its own retention.

## Disconnect

Run `/snoutdata disconnect`, or open the dashboard's **Access tokens** page, where Slack is listed
under **Connected apps**, and choose **Disconnect**. Either ends her access at once. Removing the
app from the workspace disconnects everyone in it and stops its alerts there.

## See also

- [Liby in the dashboard](./assistant.md): what she can do, and how cards work.
- [ChatGPT and Claude](./chat-apps.md): the same projects, from a chat app.
- [Security](./security.md): how SnoutData Cloud protects your projects.
