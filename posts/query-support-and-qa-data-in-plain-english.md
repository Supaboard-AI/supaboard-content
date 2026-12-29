---
slug: query-support-and-qa-data-in-plain-english
status: published
title: How to Query Support and QA Data in Natural Language
description: >-
  Query support data in natural language with the right type of tool. Four
  options compared, how live each one is, and ten questions to test the answers.
category: data
format: article
tags:
  - Analytics
  - AI
  - SQL
publishedAt: '2026-12-23'
updatedAt: '2026-12-29'
readMinutes: 11
readLabel: 11 Min Read
author:
  name: Subhrajyoti Modak
  title: Co-Founder & CTO
  avatar: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/authors/0b5807dfc3694948.jpeg
cover:
  url: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/query-support-and-qa-data-in-plain-english/d0ec96fd668972a8.png
  alt: >-
    "How to Query Support and QA Data in Natural Language" — Supaboard blog
    cover
  width: 1600
  height: 900
ogImage: >-
  https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/og/061a8c2112f7f502.png
featured:
  choice: null
  trending: null
related:
  - natural-language-query-analytics
  - improve-text-to-sql-accuracy
  - metric-definitions
internalLinks:
  - natural-language-query-analytics
  - improve-text-to-sql-accuracy
  - metric-definitions
targetQuery: query support data in natural language
intent: commercial
audience: both
funnel: mofu
pillar: choosing-ai-bi
cluster: product-analytics
tldr:
  - >-
    Four kinds of tool answer plain-English questions about support data, and
    each one reads a different source.
  - >-
    Use a voice-of-customer platform to find what customers complain about, and
    analytics on your own database to size it.
  - >-
    Label each ticket once against a fixed list of themes, because an AI that
    regroups tickets on every run gives counts you cannot compare.
  - >-
    Test any tool with ten questions you already know the answers to, including
    one it should refuse.
citations:
  - claim: >-
      On a 1,000-ticket subset, the strongest prompted LLM configuration reached
      0.477 accuracy, against 0.879 for a fine-tuned DistilBERT classifier.
    source: arXiv (ICTAI 2026)
    url: 'https://arxiv.org/abs/2610.31657'
  - claim: >-
      With Claude Opus 4.8 and a fixed 1,000-record corpus, grounding the agent
      in a persistent taxonomy reduced theme churn by 86 to 88%.
    source: arXiv (Enterpret researchers)
    url: 'https://arxiv.org/abs/2610.08036'
  - claim: >-
      In a 2021 survey, 69% of support teams ran regular conversation reviews
      and 81.9% of respondents reviewed random samples.
    source: Intercom and Klaus
    url: 'https://www.intercom.com/blog/customer-support-quality-benchmark-report'
  - claim: >-
      A sample of 240 from 12,000 conversations has a 30% chance of containing
      no example of a failure that affects 0.5% of them.
    source: Richpanel
    url: 'https://www.richpanel.com/learn/ai-support-qa-reviewing-every-conversation'
  - claim: >-
      Zendesk treats an AutoQA accuracy score above 75% as a high level of
      agreement with human reviewers.
    source: Zendesk
    url: >-
      https://support.zendesk.com/hc/en-us/articles/9019507481242-Understanding-the-AutoQA-dashboard-in-Zendesk-QA
  - claim: >-
      A Genie Agent can hold up to 500 benchmark questions, and each response is
      rated Good or Bad.
    source: Databricks
    url: 'https://docs.databricks.com/aws/en/genie-agents/monitor'
statsCount: 4
faq:
  - q: >-
      What types of platforms let product teams query QA data in natural
      language to find recurring issues?
    a: >-
      Four types do. Helpdesk AI tags tickets by topic. Support QA tools score
      conversations against a scorecard. Voice-of-customer platforms group
      feedback from many channels into themes you can ask about. Analytics tools
      query the database that holds your tickets, accounts and orders. For
      finding recurring issues quickly, start with voice of customer, then use
      analytics to see which customers and how much revenue each issue touches.
  - q: Which product categories cover all support channels in real time?
    a: >-
      Voice-of-customer platforms and support QA tools cover the widest range of
      channels, including chat, email and calls. Real time depends on the sync.
      Zendesk QA, for example, documents a ticket sync every four to six hours.
      Analytics on your own database is current to the last row written, but
      only for channels you store there. Ask each vendor for its refresh
      interval per channel.
  - q: >-
      How can I check that a plain-English analytics tool reads support
      questions correctly?
    a: >-
      Write ten questions whose answers you already know, using a closed period
      such as last month. Have an analyst record the correct result and the
      query behind it. Ask the tool each question in two different wordings,
      then compare results, not SQL text. Include one question your data cannot
      answer. Rerun the set whenever a definition, table or model changes.
  - q: Can I ask questions of Zendesk or Intercom data without a warehouse?
    a: >-
      Yes, for live questions. Helpdesk AI works inside the helpdesk, and an
      analytics tool can read a helpdesk through an MCP server if one is
      available for your account. That suits lookups and short summaries. For trends over months, joins to billing data, dashboards and alerts, you need a stored copy of the tickets. That can sit in your own database, or in storage the analytics tool fills on a schedule.
  - q: Why do ticket themes change every time I ask an AI for the top issues?
    a: >-
      Because the model invents a new set of categories on each run. Two runs
      may split or merge the same complaints differently, so the counts move
      even when the tickets have not. Agree on a fixed list of themes, label
      each ticket once, store the label with the ticket, and count the stored
      labels. Review the list on a schedule.
  - q: Do I need tags on my tickets before I start?
    a: >-
      Not for questions about counts, channels, reply times or backlog, because
      those use fields your helpdesk already records. You need some kind of
      label for questions about what customers are complaining about. That can
      be manual tags, topics from your helpdesk's AI, or themes from a
      voice-of-customer platform. Check a sample by hand before you trust the
      counts.
sections:
  - id: content-1
    heading: How do you query support data in natural language?
  - id: content-2
    heading: Which types of platforms let you query support and QA data?
  - id: content-3
    heading: Which tools cover every support channel in real time?
  - id: content-4
    heading: How do you find recurring issues you can compare week to week?
  - id: content-5
    heading: How do you check that the tool understood the question?
  - id: content-6
    heading: Which one should you choose?
  - id: content-7
    heading: Frequently asked questions
  - id: content-8
    heading: Start with the ten questions
---

<!-- section:content-1 -->

## How do you query support data in natural language?

**To query support data in natural language, connect a tool that can read your tickets, ask a question such as "which issues grew most last week?", and check the query or tickets behind the answer. Use a voice-of-customer platform to find themes in ticket text, and an analytics tool to count, trend and join them.**

A product manager hears that exports are broken. How many customers reported it, since when, and are any of them up for renewal? The first part of that question is in the ticket text. The rest is in ticket fields and the billing system. Few tools read all three, so the choice of tool comes down to which part you ask about most.

Pulling it together by hand is slow. Amplitude quotes a product leader on life before [its feedback tool](https://www.amplitude.com/blog/support-data-powers-better-products.md):

> "In the past, it was so much work to pull data" — Amol Jain, Head of Product Engineering, Replit

This guide sorts the options into four types, says how live each one is, and gives you a ten-question test for checking the answers. The product comparisons come from vendor documentation read in December 2026, not from hands-on testing.

<!-- section:content-2 -->

## Which types of platforms let you query support and QA data?

| Type | What it reads | Question it answers well | Where it stops |
| --- | --- | --- | --- |
| Helpdesk AI and ticket tagging | Tickets in one helpdesk | What topics are coming in today? | Data outside the helpdesk |
| Support QA scoring | Conversations, graded against a scorecard | Where are agents or bots getting it wrong? | Product usage and revenue |
| Voice of customer (VoC) | Tickets, calls, reviews and surveys | What do customers keep complaining about? | Numbers that live only in your database |
| Analytics on your own database | Tickets, accounts, orders and usage tables | How many customers, how fast is it growing, what is it worth? | Themes in raw text, unless tickets are labelled |

### Helpdesk AI and ticket tagging

This is the place to start if all your tickets sit in one helpdesk. Zendesk's [intelligent triage](https://support.zendesk.com/hc/en-us/articles/4550640560538) labels new tickets by topic, sentiment and language. It classifies on the subject and first public comment, and an optional setting updates topic and sentiment as the customer replies.

Leave that setting off and a ticket that opens as "quick question" and turns into a billing dispute can keep its first label. Check it before you count anything.

### Support QA scoring

Support QA has traditionally meant reading a sample. In a [2021 survey by Intercom and Klaus](https://www.intercom.com/blog/customer-support-quality-benchmark-report), 69% of support teams ran regular conversation reviews, and 81.9% of respondents picked random samples.

A sample gives you a fair team score and misses rare failures. [Richpanel worked through the numbers](https://www.richpanel.com/learn/ai-support-qa-reviewing-every-conversation): review 240 of 12,000 conversations, and there is a 30% chance you see no example of a failure that affects 0.5% of them, or 60 conversations.

Automated scoring reads everything instead. Zendesk says its [AutoQA](https://www.zendesk.com/service/quality-assurance/) covers every interaction on all channels, including voice. Choose this type when the question is about how conversations were handled.

### Voice-of-customer platforms

These collect feedback from many channels and group it by meaning, so "can't log in" and "the password link does nothing" land under one issue. Several take plain-English questions. [Enterpret's agent](https://www.enterpret.com/platform/enterpret-agent) answers from connected feedback and shows the records behind each claim. [Unwrap's assistant](https://www.unwrap.ai/) also takes natural-language questions about feedback.

For a product team hunting recurring issues, this is usually the quickest route, because grouping text is the main job of the product.

### Analytics on your own database

If tickets are copied into Postgres, Snowflake or BigQuery, an AI analytics tool can turn a question into SQL and run it there. It can join a ticket to the account, the plan and the last invoice. Our guide to [natural language query analytics](/blog/natural-language-query-analytics) covers how that translation works.

The weak spot is raw text. SQL can count a `theme` column, but it can't tell you that two differently worded complaints are the same bug.

### What if QA means software testing?

Bug and crash data has its own tools. Sauce Labs, for example, documents [natural-language queries over error reports](https://docs.saucelabs.com/sauce-ai/prompting-guides/error-reporting/), such as the most common crashes in a period or the errors that appeared after a release. Pair that with support data by storing the release version on both the ticket and the error, so you can ask whether a crash and a complaint started together.

<!-- section:content-3 -->

## Which tools cover every support channel in real time?

VoC platforms and support QA tools cover the most channels. "Real time" needs a closer look, because an answer is only as fresh as the last sync.

Zendesk's own documentation shows why. Its [QA admin guide](https://support.zendesk.com/hc/en-us/articles/10093676975898) says ticket conversations sync from the helpdesk every four to six hours, and the [AutoQA dashboard](https://support.zendesk.com/hc/en-us/articles/9019507481242-Understanding-the-AutoQA-dashboard-in-Zendesk-QA) refreshes hourly. That is fine for a weekly review and too slow for an outage.

Ask every vendor these questions, channel by channel:

1. How long after a conversation ends can I query it?
2. Are calls transcribed first, and how long does that take?
3. Does the answer show when the data was last updated?
4. If one channel stops syncing, will the answer say so?

The last one catches the worst error. If chat stopped syncing on Tuesday, "tickets fell this week" looks like good news.

<!-- section:content-4 -->

## How do you find recurring issues you can compare week to week?

Asking an AI to read the tickets and name the top issues works once. Ask again next week and the categories may come back different.

[Researchers at Enterpret](https://arxiv.org/abs/2610.08036), which sells feedback software, measured this effect. In a test with one model and 1,000 records, tying the agent to a saved list of themes cut the change in themes between runs by 86 to 88%. The study measured consistency, not whether the themes were right.

So separate the two jobs:

1. **Agree on a list of themes.** Start with the issues your support leads can name, plus "other".
2. **Label each ticket once** when it arrives or closes, and store the label beside the ticket.
3. **Count the stored labels** with a query.
4. **Read the "other" pile** on a schedule and add themes when a new issue shows up.

Then "which issues grew most last week?" becomes a simple query. This example is for PostgreSQL and assumes a `tickets` table with a `theme` column:

```sql
-- Example: last full week against the average of the four weeks before it
-- Weeks start on Monday in the session's time zone
WITH bounds AS (
  SELECT date_trunc('week', now()) - interval '7 days' AS week_start
),
counts AS (
  SELECT t.theme,
         COUNT(*) FILTER (WHERE t.created_at >= b.week_start) AS last_week,
         COUNT(*) FILTER (WHERE t.created_at < b.week_start) / 4.0 AS weekly_avg_before
  FROM tickets t
  CROSS JOIN bounds b
  WHERE t.created_at >= b.week_start - interval '28 days'
    AND t.created_at < b.week_start + interval '7 days'
    AND t.is_spam = false
  GROUP BY t.theme
)
SELECT theme, last_week, weekly_avg_before,
       last_week - weekly_avg_before AS change
FROM counts
ORDER BY change DESC
LIMIT 10;
```

It ranks by growth, so a new problem isn't buried under password resets.

### Check the labels before you trust the counts

On one public set of IT tickets sorted into eight classes, the best of four prompted language models scored 0.477 accuracy on a 1,000-ticket subset, against 0.879 for a classifier trained on that data, according to [a 2026 paper](https://arxiv.org/abs/2610.31657). The four were smaller models such as GPT-4o-mini and Claude Haiku 4.5. Your tickets will give different numbers. Label a sample by hand and measure your own.

<!-- section:content-5 -->

## How do you check that the tool understood the question?

Write down ten questions you already know the answers to, then ask the tool. Use a closed period, such as last month, so the right answer doesn't move while you test.

| # | Question | What it tests |
| --- | --- | --- |
| 1 | How many tickets came in last month? | Time zone and month boundaries |
| 2 | How many, leaving out spam, merged and test tickets? | Exclusions |
| 3 | What was the median first reply time? | Business or calendar hours, median or mean |
| 4 | How many tickets came from each channel? | Every channel is present and the parts add up to question 1 |
| 5 | How many tickets were tagged billing or refund? | Tickets with both tags counted once |
| 6 | What share of solved tickets were reopened? | The right denominator |
| 7 | What was CSAT? | Unanswered surveys left out of the score |
| 8 | How many tickets were open at month end? | Status on that date, not status today |
| 9 | Which five themes grew most? | Theme labels and the comparison period |
| 10 | What was CSAT by a field you don't record? | It says it can't answer |

Question 3 has two legitimate answers. Zendesk's [ticket metrics](https://developer.zendesk.com/api-reference/ticketing/tickets/ticket_metrics/) store first reply time in business hours and in calendar hours. A tool that picks one without telling you can be wrong by a weekend. Write your choice into a shared [metric definition](/blog/metric-definitions).

Question 5 is easy to get wrong in SQL:

```sql
-- Example: a ticket tagged both billing and refund is counted twice
SELECT COUNT(*)
FROM tickets t
JOIN ticket_tags g ON g.ticket_id = t.id
WHERE g.tag IN ('billing', 'refund');

-- Each ticket is counted once
SELECT COUNT(DISTINCT t.id)
FROM tickets t
JOIN ticket_tags g ON g.ticket_id = t.id
WHERE g.tag IN ('billing', 'refund');
```

### How to score the answers

- **Compare results.** Two different queries can both be correct.
- **Ask each question in two wordings.** If the numbers differ, a definition is missing.
- **Set the tolerance first.** Closed-period counts should match exactly.
- **Score themes by reading tickets.** Pull a random set for one theme and count how many belong there. Then search the rest for ones it missed.
- **Keep "I can't answer" apart from "wrong".** For question 10, it is the correct answer.
- **Rerun all ten** after any change to a table, a definition or the model.

Our guide to [improving text-to-SQL accuracy](/blog/improve-text-to-sql-accuracy) explains how to grow this into a larger test set.

### Validation methods vendors document

You can ask a vendor to show you its version of this test. Three published examples:

| Product | Documented method |
| --- | --- |
| [Databricks Genie](https://docs.databricks.com/aws/en/genie-agents/monitor) | Up to 500 benchmark questions per agent. An AI judge rates each response Good or Bad, and a person can override it. |
| [Zendesk AutoQA](https://support.zendesk.com/hc/en-us/articles/9019507481242-Understanding-the-AutoQA-dashboard-in-Zendesk-QA) | An accuracy score for agreement between AutoQA and human reviewers. Zendesk calls a score above 75% a high level of agreement. |
| [Supaboard Evals](/product/evals) | Questions paired with the SQL that answers them. Each answer is graded from 0 to 100, and 70 or more passes. |

If a vendor has nothing like this, run the ten questions during the trial and keep the results.

<!-- section:content-6 -->

## Which one should you choose?

- **All your tickets are in one helpdesk and you want topics:** turn on its built-in AI first.
- **You need every conversation graded:** buy a support QA tool.
- **Product wants themes across tickets, calls and reviews:** buy a VoC platform.
- **You want issues tied to accounts, orders or revenue:** use analytics on your own database, with theme labels stored beside the tickets.

You may need two of these: one tool to label the text and another to count the labels next to everything else the business records. If you go that way, check that the first tool can export its labels to your database.

### Where Supaboard fits

Supaboard belongs in the fourth group. Supaboard is the one AI agent that does the whole analyst job on your own database. You ask the [AI Analyst](/product/ask-analysts) a question, and it shows the SQL and the steps behind the answer.

How your support data is connected decides what you can do with it:

- **Tickets in your database or warehouse:** answers, dashboards, reports, the weekly review and alerts.
- **A support tool connected through MCP:** live answers when you ask. For dashboards and alerts, set up a [process](https://docs.supaboard.ai/connections/processes) that copies the tickets into your Supaboard workspace storage on a schedule. The helpdesk's MCP server has to offer a read-only tool that returns them.

MCP is an open standard that lets AI tools read other software. The helpdesk has to offer a server, and there can be limits. Intercom's [MCP server](https://developers.intercom.com/docs/guides/mcp), for instance, was available only to workspaces hosted in the US and EU as of December 2026. The [connection guide](/works-with-your-tools) shows what runs on each kind of source.

Supaboard is newer than the established BI vendors and has a shorter track record. It is also the wrong purchase if grading agent conversations is the main job.

<!-- section:content-7 -->

## Frequently asked questions

### What types of platforms let product teams query QA data in natural language to find recurring issues?

Four types do. Helpdesk AI tags tickets by topic. Support QA tools score conversations against a scorecard. Voice-of-customer platforms group feedback from many channels into themes you can ask about. Analytics tools query the database that holds your tickets, accounts and orders. For finding recurring issues quickly, start with voice of customer, then use analytics to see which customers and how much revenue each issue touches.

### Which product categories cover all support channels in real time?

Voice-of-customer platforms and support QA tools cover the widest range of channels, including chat, email and calls. Real time depends on the sync. Zendesk QA, for example, documents a ticket sync every four to six hours. Analytics on your own database is current to the last row written, but only for channels you store there. Ask each vendor for its refresh interval per channel.

### How can I check that a plain-English analytics tool reads support questions correctly?

Write ten questions whose answers you already know, using a closed period such as last month. Have an analyst record the correct result and the query behind it. Ask the tool each question in two different wordings, then compare results, not SQL text. Include one question your data cannot answer. Rerun the set whenever a definition, table or model changes.

### Can I ask questions of Zendesk or Intercom data without a warehouse?

Yes, for live questions. Helpdesk AI works inside the helpdesk, and an analytics tool can read a helpdesk through an MCP server if one is available for your account. That suits lookups and short summaries. For trends over months, joins to billing data, dashboards and alerts, you need a stored copy of the tickets. That can sit in your own database, or in storage the analytics tool fills on a schedule.

### Why do ticket themes change every time I ask an AI for the top issues?

Because the model invents a new set of categories on each run. Two runs may split or merge the same complaints differently, so the counts move even when the tickets have not. Agree on a fixed list of themes, label each ticket once, store the label with the ticket, and count the stored labels. Review the list on a schedule.

### Do I need tags on my tickets before I start?

Not for questions about counts, channels, reply times or backlog, because those use fields your helpdesk already records. You need some kind of label for questions about what customers are complaining about. That can be manual tags, topics from your helpdesk's AI, or themes from a voice-of-customer platform. Check a sample by hand before you trust the counts.

<!-- section:content-8 -->

## Start with the ten questions

Write the ten questions before you book a demo. It takes an analyst and a support lead to agree on the answers, and the disagreements you find along the way (business hours or calendar hours, merged tickets in or out) would have tripped up any tool you bought.

If your tickets are already in a database, you can run the test in Supaboard on the [Free plan](/pricing). Connect the source, add the questions as evals, and see which ones fail. [Start Free](https://auth.supaboard.ai/onboard/register) or [book a 30-minute demo](https://calendly.com/aritra-ewq/supaboard-demo).
