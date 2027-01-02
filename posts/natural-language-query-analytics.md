---
slug: natural-language-query-analytics
status: published
title: 'Natural Language Query (NLQ): How It Works, With 12 Examples'
description: >-
  Ask your data a question in ordinary words and get a number or chart. How
  natural language query works, 12 examples, how accurate it is, and six tests.
category: data
tags:
  - SaaS
publishedAt: '2026-04-05'
updatedAt: '2027-01-02'
readMinutes: 10
readLabel: 10 Min Read
author:
  name: Deepak Singh
  title: SEO & Content Writer
  avatar: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/authors/6fde3ac6a2ce17a3.jpg
cover:
  url: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/natural-language-query-analytics/49d4aa303af6c4b2.png
  alt: >-
    "Natural Language Query (NLQ): How It Works, With 12 Examples" — Supaboard
    blog cover
  width: 1600
  height: 900
ogImage: >-
  https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/og/913db25ed0aa8cef.png
sections:
  - id: content-1
    heading: What is natural language query in analytics?
  - id: content-2
    heading: How does a natural language query become an answer?
  - id: content-14
    heading: 12 examples of natural language queries
  - id: content-3
    heading: How accurate is natural language query?
  - id: content-4
    heading: 'Is NLQ the same as text-to-SQL, a chatbot or a data agent?'
  - id: content-5
    heading: When is a dashboard better?
  - id: content-9
    heading: Can you ask questions across several databases at once?
  - id: content-6
    heading: Which BI tools have natural language query?
  - id: content-12
    heading: How do you test an NLQ tool before you buy it?
  - id: content-11
    heading: What can natural language query not do?
  - id: content-8
    heading: Frequently asked questions
featured:
  choice: null
  trending: null
related:
  - what-is-a-data-agent
  - improve-text-to-sql-accuracy
faq:
  - q: What is a natural language query?
    a: >-
      A natural language query is a question you ask about data in ordinary
      words, such as "What did we sell in March, by region?" The software turns
      it into a database query, runs it and shows a number, a table or a chart.
      You do not need to know SQL or where the data is stored.
  - q: How does natural language query work?
    a: >-
      A language model reads your question and works out what you want to
      measure, for which period and split by what. It matches your words to
      tables and definitions, writes the SQL and runs it. Good tools then show
      the result together with the query, so that you can see which filters and
      tables were used.
  - q: What are examples of natural language queries?
    a: >-
      "What was revenue last quarter compared to the one before, by product
      line?" "Which customers spent less this quarter?" "Which deals slipped out
      of this quarter, and at what stage?" "Is our first response time getting
      worse, and for which customers?" Each of these needs a query across one or
      more tables, and each leads to a follow-up.
  - q: Which BI tools support natural language query?
    a: >-
      Power BI has Copilot, Tableau has Tableau Agent, ThoughtSpot has Spotter
      and Looker has Conversational Analytics. Databricks and Snowflake have
      their own agents for data in their platforms. Supaboard connects to a
      database you already have. They differ in price, and in how much modeling
      they need before you can ask a first question.
  - q: Is natural language query better than a dashboard?
    a: >-
      It is better for questions nobody planned. A dashboard is better for
      numbers you watch every day, because they stay in the same place and mean
      the same thing. Most teams keep a few dashboards and use natural language
      for what comes after them, such as which region caused the drop they just
      saw.
  - q: Can people without technical skills use it?
    a: >-
      Yes, to ask. Somebody with access to the database has to connect it once,
      and somebody who knows the business has to write the definitions. After
      that, people in sales, finance or operations can ask by themselves. Teach
      them one habit: compare the first answer with a report they already trust.
source:
  url: 'https://supaboard.ai/blog/natural-language-query-analytics'
  migratedAt: '2026-07-29'
absorbed:
  - 'https://supaboard.ai/blog/gpt-snowflake-conversational-analytics'
  - >-
    https://supaboard.ai/blog/how-ai-query-assistants-are-redefining-data-analytics-in-2025
  - >-
    https://supaboard.ai/blog/how-can-ai-chatbots-help-you-analyze-company-data-faster
  - >-
    https://supaboard.ai/blog/revolutionizing-communication-the-rise-of-conversational-ai-and-nlp-interfaces
  - >-
    https://supaboard.ai/blog/unlocking-cross-database-analysis-without-sql-a-complete-guide
internalLinks:
  - what-is-a-data-agent
  - improve-text-to-sql-accuracy
  - best-ai-bi-tools
  - natural-language-analytics-rollout
  - what-is-a-semantic-layer
citations:
  - claim: The best BIRD entry scores 83.62% and people score 92.96%
    source: BIRD-bench
    url: 'https://bird-bench.github.io/'
  - claim: The leading Spider 2.0-Snow entry scores 96.70%
    source: Spider 2.0
    url: 'https://spider2-sql.github.io/'
  - claim: ThoughtSpot Essentials starts at $25 per user per month
    source: ThoughtSpot
    url: 'https://www.thoughtspot.com/pricing'
  - claim: Genie includes 150 DBUs of free LLM usage per named user per month
    source: Databricks
    url: 'https://www.databricks.com/product/pricing/genie'
  - claim: Copilot in Power BI needs a paid Fabric capacity or Premium capacity
    source: Microsoft Learn
    url: >-
      https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction
pillar: no-data-team
cluster: self-service
targetQuery: natural language query analytics
intent: informational
audience: both
funnel: tofu
tldr:
  - >-
    Natural language query turns an ordinary question into a database query and
    shows the result.
  - >-
    Written definitions decide whether two people get the same number for the
    same question.
  - >-
    Public tests put the best systems between 84% and 97%, on questions clearer
    than yours.
  - >-
    Test a tool on ten questions from your own data whose answers you already
    know.
statsCount: 4
---

<!-- section:content-1 -->

## What is natural language query in analytics?

**Natural language query (NLQ) lets you ask a question about your data in ordinary words and get back a number, a table or a chart. The software turns your question into a database query, runs it and shows the result. You do not write SQL, and you do not wait for somebody who does.**

A head of sales asks why the win rate in Europe dropped last quarter. The data is there. In many companies the answer still takes two days, because an analyst has to write the query and find time for a meeting. The analysis is not hard. The queue is long.

NLQ has been around for more than a decade, and the early versions disappointed. They matched your words against a list of synonyms that somebody had to write. If you said "income" and the list said "revenue", you got nothing. Language models removed that limit. They understand a new phrasing, keep the context of the last question, and can ask what you meant.

The new problem is different. The old tools failed with an error. The new ones can fail with a clean chart and a wrong number.

<!-- section:content-2 -->

## How does a natural language query become an answer?

| Step | What happens | What can go wrong |
| --- | --- | --- |
| 1. Understand | The model works out what you measure, for whom and for which period | "Last month" can be 30 days or a calendar month |
| 2. Map | It connects your words to tables, columns and definitions | Three columns look like "revenue" |
| 3. Query | It writes SQL for your database | A join counts some rows twice |
| 4. Run | The database returns the rows, with a login that can only read | The data is old, if it comes from a nightly copy |
| 5. Show | You get a chart, a sentence and, in a good tool, the SQL | Without the SQL, nobody can check steps 1 to 3 |

Step 2 decides most of the result. A tool that knows your definitions gives everybody the same number. Big data teams keep those definitions in a [semantic layer](/blog/what-is-a-semantic-layer). Small teams can write them as plain sentences that the tool reads each time.

![How a natural language query moves from a question to a query and a result in a BI platform](https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/natural-language-query-analytics/3654984f2d10db99.png?w=768&h=512)

<!-- section:content-14 -->

## 12 examples of natural language queries

Here are twelve questions teams ask, grouped by who asks them, with what a good system returns.

### Revenue and finance

| The question | What a working NLQ system returns |
| --- | --- |
| "What was revenue last quarter versus the one before, by product line?" | A grouped comparison, using your definition of revenue rather than a guessed column |
| "Which customers spent less this quarter than last?" | A ranked list with the delta, not just two separate totals to subtract yourself |
| "Show me monthly recurring revenue split by new, expansion and churn" | The three components separately, because "MRR" alone hides which one moved |

### Sales and pipeline

| The question | What a working NLQ system returns |
| --- | --- |
| "Which deals slipped out of this quarter, and what stage were they in?" | A list with stage-change history, which needs a join across two tables |
| "What is the average time from demo to close, by rep?" | A duration metric computed across events, not a stored field |
| "Are we winning more or less against Competitor X than six months ago?" | A win-rate trend filtered on a field usually buried in CRM notes |

### Marketing

| The question | What a working NLQ system returns |
| --- | --- |
| "Which channel has the highest spend but the worst return?" | A two-metric comparison across ad platforms and the billing system |
| "Did the customers from last month's campaign stick around?" | Retention for a group defined by where it came from, which joins two systems |
| "What is our cost per acquisition by channel, excluding brand search?" | CPA with an exclusion applied, which is where most saved reports fall down |

### Operations and support

| The question | What a working NLQ system returns |
| --- | --- |
| "Which accounts opened high-severity tickets and renewed anyway?" | A join between support and billing that no dashboard was built for |
| "Is first-response time getting worse, and for which segment?" | A trend plus the breakdown that explains it, not just the headline number |
| "What is stuck in the pipeline longer than 30 days, and whose is it?" | A filtered list with ownership, ready to act on |

Two things are true of almost all of them. They need tables that nobody joined in advance. And they lead to a second question, such as "now split that by region". A dashboard may answer the first one. It rarely answers the second.

<!-- section:content-3 -->

## How accurate is natural language query?

Good enough to use, and not good enough to trust blindly. On BIRD, a public test that turns questions into SQL, [the best system gets 83.62% right and people get 92.96%](https://bird-bench.github.io/). On the Snowflake part of Spider 2.0, [the leader gets 96.70%](https://spider2-sql.github.io/). We read both on 2 January 2027.

Those scores come from clear questions about documented tables. Yours will be vaguer, and your tables will have a column called `status2`. So measure it on your own data. Ask ten questions whose answers you know. Fix the definition behind each wrong answer, and ask again. We explain the fixes in [how to improve text-to-SQL accuracy](/blog/improve-text-to-sql-accuracy).

<!-- section:content-4 -->

## Is NLQ the same as text-to-SQL, a chatbot or a data agent?

They overlap, and vendors mix the words. This is how we use them:

- **Text-to-SQL** is the part that writes one query.
- **NLQ** is the whole path, from your question to a chart.
- **A chatbot** talks, and has no access to your data unless you give it some.
- **A data agent** runs several queries in a row, checks the results and follows up. It can answer "why".

If most of your questions start with "how many", NLQ is enough. If they start with "why", look at [data agents](/blog/what-is-a-data-agent).

<!-- section:content-5 -->

## When is a dashboard better?

| | Dashboard | Natural language query |
| --- | --- | --- |
| Best for | The same few numbers every day | Questions nobody planned for |
| You need to know | Where the dashboard is | What you want to ask |
| A follow-up | Somebody has to build it | You ask it |
| The same answer each time | Yes | Only if the definitions are written down |
| Good for an audit | Yes | Only if each query is saved |

Use both. Keep the [dashboard](/blog/bi-dashboards) for what you watch, and ask the rest.

<!-- section:content-9 -->

## Can you ask questions across several databases at once?

Yes, if the tool reaches all of them and knows how they fit together. "How many signups last week" needs one table. "Which ad channel brings customers who stay" needs the ad data, the product database and billing.

Two things have to be true first. The same customer needs an ID that can be matched in each system. And you need one definition of a customer. If you skip that, five connected systems give you five answers in a confident tone.

Supaboard queries [12 databases and warehouses](/product/data-connections) live, and reads other tools through MCP, such as HubSpot and Stripe. An agent can use several of them for one answer. Objection.ai works this way across eleven systems, with no data analyst on staff.

A warehouse such as Snowflake does not solve the meaning by itself. It stores everything in one place. Somebody still has to say that refunds do not count.

<!-- section:content-6 -->

## Which BI tools have natural language query?

Nearly all of them do now. They differ in what has to be ready before the first question.

| Tool | Its feature | What it needs first |
| --- | --- | --- |
| ThoughtSpot | Spotter | Data modeled in ThoughtSpot; [from $25 per user a month](https://www.thoughtspot.com/pricing) |
| Power BI | Copilot | [A paid Fabric or Premium capacity](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction), and a clean model |
| Looker | Conversational Analytics | [A LookML model](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview) |
| Tableau | Tableau Agent | The Tableau+ edition |
| Databricks | Genie | Your data in Databricks; [150 DBUs a month free per user](https://www.databricks.com/product/pricing/genie) |
| Supaboard | AI data agents | A read-only login to your database; [free to start](/pricing) |

Supaboard is ours. It suits a company with a database and a small data team, or none. Each answer shows its SQL. A correction becomes a rule, and [evals score the agent](/product/evals) on questions you know. The same agent builds the [dashboard](/product/dashboards) and sends the [weekly report](/product/automations). It is newer than the others in this table. If your metrics already live in LookML, start with Looker.

Prices and scores for more tools are in [the best AI BI tools](/blog/best-ai-bi-tools).

> "With Supaboard, we're able to make complex data more accessible through interactive dashboards, natural language queries, and automated reporting." — Jerad S., James River Petroleum

<!-- section:content-12 -->

## How do you test an NLQ tool before you buy it?

1. **Use your own database.** Every tool does well on the vendor's sample data.
2. **Ask the same question in three ways.** "Sales in March", "March revenue" and "how much did we sell in March" must give one number.
3. **Ask something unclear on purpose.** "Who are our best customers?" A good tool asks whether you mean revenue or orders, or tells you what it assumed.
4. **Ask a follow-up.** "Now only Germany." It should keep the rest of the question.
5. **Ask for the SQL,** and have somebody read it.
6. **Log in as a person with fewer rights.** They must not see more through the chat than through the database.

If you are past the choice and need to get people to use it, we wrote [a rollout plan for business teams](/blog/natural-language-analytics-rollout).

<!-- section:content-11 -->

## What can natural language query not do?

- **It cannot know an unwritten rule.** It will guess, and not always say so.
- **It does not repair data.** Duplicates in the table are duplicates in the answer.
- **It is weak at statistics.** Treat a forecast as a first draft.
- **It does not know which question matters.** That is still your job, and a good [analyst's](/blog/will-ai-replace-data-analysts).

<!-- section:content-8 -->

## Frequently asked questions

### What is a natural language query?

A natural language query is a question you ask about data in ordinary words, such as "What did we sell in March, by region?" The software turns it into a database query, runs it and shows a number, a table or a chart. You do not need to know SQL or where the data is stored.

### How does natural language query work?

A language model reads your question and works out what you want to measure, for which period and split by what. It matches your words to tables and definitions, writes the SQL and runs it. Good tools then show the result together with the query, so that you can see which filters and tables were used.

### What are examples of natural language queries?

"What was revenue last quarter compared to the one before, by product line?" "Which customers spent less this quarter?" "Which deals slipped out of this quarter, and at what stage?" "Is our first response time getting worse, and for which customers?" Each of these needs a query across one or more tables, and each leads to a follow-up.

### Which BI tools support natural language query?

Power BI has Copilot, Tableau has Tableau Agent, ThoughtSpot has Spotter and Looker has Conversational Analytics. Databricks and Snowflake have their own agents for data in their platforms. Supaboard connects to a database you already have. They differ in price, and in how much modeling they need before you can ask a first question.

### Is natural language query better than a dashboard?

It is better for questions nobody planned. A dashboard is better for numbers you watch every day, because they stay in the same place and mean the same thing. Most teams keep a few dashboards and use natural language for what comes after them, such as which region caused the drop they just saw.

### Can people without technical skills use it?

Yes, to ask. Somebody with access to the database has to connect it once, and somebody who knows the business has to write the definitions. After that, people in sales, finance or operations can ask by themselves. Teach them one habit: compare the first answer with a report they already trust.
