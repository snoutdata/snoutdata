---
id: routines
title: Routines
sidebar_label: Routines
description: Ask for something regularly and get it by email. A routine is a prompt an AI model carries out, or a saved query, on a schedule inside your project. It reads your database, calls the Functions and reads the websites you allow, and emails you. Asking Liby for one, writing one yourself, setting up email with your own Resend key, limits per plan, history, and what happens when a run fails.
---

# Routines

A routine does something on a schedule and emails you the result. "Every day at 6 pm, send me how many
people signed up" is one routine.

There are two kinds:

- **A prompt.** You say what you want done. On every run an AI model does it, in up to 8 steps: a read-only
  query on your database, a call to one of your [Functions](../stack/functions), or a web page to read. Then it
  writes the email. It needs no database query at all if the work is somewhere else.
- **A SQL query.** The same query every time, and its rows by email. No AI is needed.

Everything is in your project: the routines, their schedule and their history are in its database, in the
schema `snout_routines`, the model is one of your project's own, and the emails go through your own mail
account. Routines come with the paid plans.

## Ask Liby

In the dashboard, tell Liby what you want and when:

> Can you create a routine to send me, every day at 6 pm, the number of new users that day?

She looks at your tables, writes the prompt with the details it needs, and shows the routine on a card. Change
the prompt, the time, what it may use or who gets the email, then choose **Create routine**. Nothing is saved before that. Later,
ask her to change it, and the card shows it again.

When an answer of hers came from one query, **Make routine** under it keeps that query as a routine instead.

## Set it up

Open the project and choose **Routines**, in the menu below AI. You need a [Resend](https://resend.com) account
with a verified domain. Give its API key and the address the emails come from, pick a model, and choose
**Set up**.

Prompts need a model, and the project's [AI](../stack/psyche) switched on. The list has two groups:

- **SnoutData AI** uses your balance. Choosing one adds SnoutData AI to the project on your plan when you save.
- **Your project's own models** use the keys you added on the AI page, billed by their provider.

This adds three things to your project:

- the schema `snout_routines`, with the extensions `pg_cron` and `pg_net`;
- a job called `snout-routines`, which runs every minute and looks for routines that are due;
- a [Function](../stack/functions) called `routines`, which asks the model and sends the emails. It counts
  towards the Functions your plan includes, and its calls like any other's: one for a query, and one for each step
  of a prompt.

The key is kept as the secret `ROUTINES_MAIL_KEY` and is never shown again. **Email settings** changes the
key, the address and the model.

## Make one yourself

Choose **New routine** on the page.

| Field | What it does |
| --- | --- |
| What it runs | A prompt for the AI, or a SQL query |
| Prompt | What to find out and what to tell you. Name the tables when their names do not say it. "Since the last run" works: each run knows when the last one was |
| Functions it may call | For a prompt: the project's Functions, ticked one by one. None is called unless it is ticked |
| Websites it may read | For a prompt: names such as `example.com`, with their subdomains. No other address is opened |
| Query | One `SELECT`. **Try it** runs it now and shows the first rows |
| Email only when there is something to report | For a prompt, the model decides; for a query, when it finds at least one row |
| How often | Every hour, every day, Monday to Friday, every week, every month, or a cron schedule |
| Time zone | The schedule follows it, through daylight saving changes too, and the page shows its runs at that zone's time. In a prompt, "today" is the day there |
| Email to | Up to 20 addresses. A prompt that calls a Function may have none |
| Add a summary written by AI | For a query: a few sentences above the rows |

**Run now** sends one at once, to see what it writes.

## Call a Function, read a website

To make a routine act, such as posting to a chat, calling another service or changing a row, deploy a
[Function](../stack/functions) that does it, tick it on the routine, and say in the prompt when to call it and what
to send:

> Count yesterday's orders. If there were fewer than 50, call `post-to-slack` with `{"text": "..."}`, saying how
> many there were and how that compares with the day before.

- The call is a `POST` with a JSON body, made with the project's server key, so the Function can change whatever its
  code changes. It has 25 seconds to answer, and the model reads the first 30,000 characters.
- A call is sent once and never repeated by itself. If no answer comes back, the history says it may or may not have
  run. Each call carries its own `Idempotency-Key` header.
- A website is read over `https` as text, without running its scripts or signing in. A redirect is followed only to a
  website on the list.

What a query or a page returns can hold text written by somebody else. The model is told to treat it as data, and the
two lists are the limit on where a routine can send anything, so tick only what it needs.

## What it can reach

Every query runs read-only: only a Function you tick can change your data. A query reads as the project's owner,
so row-level security does not apply, and the email goes only to the addresses on the routine.

What the model reads goes to the model you chose: your table and column names, the rows its queries return
(the first 200 of each), and the answers and pages it gets. An AI can be wrong, so each run's history shows the
steps behind its answer. A SQL routine without a summary sends nothing to a model.

Only the project's owner can set Routines up and make, change or run a routine.

## Limits

| | Plus | Pro | Business |
| --- | --- | --- | --- |
| Routines that are on | 5 | 20 | 100 |
| Runs of one routine | every 15 minutes at most | every 5 minutes at most | every 5 minutes at most |

A paused routine does not count. If you move to a smaller plan, the routines that are on keep running, and you
can add more once you are under the new number.

Each query may take 30 seconds. A SQL routine takes up to 1,000 rows and 4 MB; the email shows the first 50 rows
and says how many there are. A prompt's model calls use your project's AI like any other call, with its budgets.

## History, and when something goes wrong

**History** lists a routine's runs: when, how it went, and the error in words. A prompt's run also keeps the
email's text and every step: the query, the page's address, or the Function with what it was sent. Runs are kept for 30
days, without the rows, pages and answers they read.

- **A SQL routine's query fails**, for example because a column was renamed: the run fails and is not tried
  again. The next one runs on schedule.
- **A prompt's query fails:** the model reads the error and tries another.
- **A Function or a page fails:** the model reads the error and goes on, so the email can say so.
- **The model does not answer:** it is asked again for 15 minutes, then the run fails.
- **The email cannot be sent:** it is tried again for 15 minutes. If your mail provider refuses the message
  itself, such as an address it does not accept, the run fails at once.
- **The database was not available at the scheduled time:** the routine runs once when it is back, late.

Each run has its own key with the mail provider, so trying again does not send the same email twice.

## Remove it

Delete the routines on the page. To remove everything, delete the `routines` Function and run:

```sql
select cron.unschedule('snout-routines');
drop schema snout_routines cascade;
```
