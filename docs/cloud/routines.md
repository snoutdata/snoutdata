---
id: routines
title: Routines
sidebar_label: Routines
description: Ask for something regularly and get it by email. A routine is a prompt an AI model answers from your database, or a saved query, on a schedule inside your project. Asking Liby for one, writing one yourself, setting up email with your own Resend key, limits per plan, history, and what happens when a run fails.
---

# Routines

A routine does something on a schedule and emails you the result. "Every day at 6 pm, send me how many
people signed up" is one routine.

There are two kinds:

- **A prompt.** You say what you want to know. On every run an AI model looks it up in your database with
  read-only queries, as many as it needs up to 8, and writes the email.
- **A SQL query.** The same query every time, and its rows by email. No AI is needed.

Everything is in your project: the routines, their schedule and their history are in its database, in the
schema `snout_routines`, the model is one of your project's own, and the emails go through your own mail
account. Routines come with the paid plans.

## Ask Liby

In the dashboard, tell Liby what you want and when:

> Can you create a routine to send me, every day at 6 pm, the number of new users that day?

She looks at your tables, writes the prompt with the details it needs, and shows the routine on a card. Change
the prompt, the time or who gets the email, then choose **Create routine**. Nothing is saved before that. Later,
ask her to change it, and the card shows it again.

When an answer of hers came from one query, **Make routine** under it keeps that query as a routine instead.

## Set it up

Open the project and choose **Routines**, under Database. You need a [Resend](https://resend.com) account
with a verified domain. Give its API key and the address the emails come from, pick a model, and choose
**Set up**. Prompts need a model: add one on the project's [AI page](../stack/psyche) first.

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
| Query | One `SELECT`. **Try it** runs it now and shows the first rows |
| Email only when there is something to report | For a prompt, the model decides; for a query, when it finds at least one row |
| How often | Every hour, every day, Monday to Friday, every week, every month, or a cron schedule |
| Time zone | The schedule follows it, through daylight saving changes too, and the page shows its runs at that zone's time. In a prompt, "today" is the day there |
| Email to | Up to 20 addresses |
| Add a summary written by AI | For a query: a few sentences above the rows |

**Run now** sends one at once, to see what it writes.

Every query runs read-only: a routine cannot change your data. It reads as the project's owner, so row-level
security does not apply, and the email goes only to the addresses on the routine.

What the model reads goes to the model you chose: your table and column names, and the rows its queries return
(the first 200 of each). An AI can be wrong, so each run's history shows the queries behind its answer. A query
without a summary sends nothing to a model.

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
email's text and every query it ran. Runs are kept for 30 days, without the rows they read.

- **A SQL routine's query fails**, for example because a column was renamed: the run fails and is not tried
  again. The next one runs on schedule.
- **A prompt's query fails:** the model reads the error and tries another.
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
