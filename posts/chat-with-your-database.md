---
status: published
category: engineering
tags:
  - AI
  - SQL
publishedAt: '2027-01-02'
author:
  name: Subhrajyoti Modak
  title: Co-Founder & CTO
  avatar: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/authors/0b5807dfc3694948.jpeg
cover:
  url: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/chat-with-your-database/5a328e8140a503c1.png
  alt: '"Chat With Your Database: A Safe Setup in Five Steps" — Supaboard blog cover'
  width: 1600
  height: 900
ogImage: >-
  https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/og/837b4f05fdb54caf.png
featured:
  choice: null
  trending: null
slug: chat-with-your-database
title: 'Chat With Your Database: A Safe Setup in Five Steps'
description: >-
  Let people ask your database questions without risking it. Three ways to do
  it, the SQL for a read-only login, and how to spot an answer that looks right.
pillar: trustworthy-ai
cluster: ai-bi
targetQuery: chat with your database
intent: informational
audience: both
funnel: mofu
related:
  - improve-text-to-sql-accuracy
  - what-is-a-data-agent
  - what-is-an-ad-hoc-query
internalLinks:
  - improve-text-to-sql-accuracy
  - what-is-a-data-agent
  - natural-language-query-analytics
  - ai-data-analytics-benchmark
  - data-agent-tools
tldr:
  - >-
    Create a login that can only read, so the database refuses a change whatever
    the AI writes.
  - 'Point the AI at a copy or at a few views, not at every table in production.'
  - >-
    The common wrong answer is a join that counts rows twice and still looks
    clean.
  - >-
    Check the tool on ten questions whose answers you already know before anyone
    else uses it.
citations:
  - claim: >-
      The role pg_read_all_data can read every table, view and sequence, and
      does not bypass row-level security
    source: PostgreSQL documentation
    url: 'https://www.postgresql.org/docs/current/predefined-roles.html'
  - claim: The best BIRD entry scores 83.62% and people score 92.96%
    source: BIRD-bench
    url: 'https://bird-bench.github.io/'
  - claim: OpenAI does not train on business data by default
    source: OpenAI
    url: 'https://openai.com/enterprise-privacy/'
  - claim: >-
      ChatGPT's data agent connects to Snowflake, BigQuery, Databricks, Redshift
      and MongoDB
    source: OpenAI
    url: 'https://openai.com/index/put-data-to-work/'
  - claim: >-
      In the worked example, orders of $100, $80 and $120 add up to $300, and a
      join to six order lines returns $640
    source: Worked example on this page
    url: 'https://supaboard.ai/blog/chat-with-your-database'
updatedAt: '2027-01-02'
faq:
  - q: Can ChatGPT connect to my database?
    a: >-
      Yes. OpenAI has a data agent that connects to warehouses and databases
      such as Snowflake, BigQuery, Redshift and MongoDB, if your plan includes
      it. ChatGPT can also reach a database through a tool that supports MCP. In
      both cases, use a login that can only read, and check which data your plan
      keeps.
  - q: Is it safe to let AI query a production database?
    a: >-
      It is safe for your data if the login can only read, because the database
      itself refuses changes. It can still slow your product down. Point the AI
      at a read replica, set a time limit for each query, and give it a few
      views in place of every table. With those three in place, the worst case
      is one slow query that stops by itself.
  - q: Can AI write SQL for a database it has never seen?
    a: >-
      Yes, it reads the names of the tables and columns and works from those.
      Clear names help a lot. It will guess when a name is unclear, when two
      tables look alike, or when a rule exists only in someone's head. Short
      written definitions remove most of that guessing, so write those before
      you try harder models.
  - q: Do I need to know SQL to chat with my database?
    a: >-
      Not to ask. It helps when you check. You can compare totals with a report
      you trust and read the filters in the query without writing any. For a
      number that goes to your board or your bank, ask somebody who knows SQL to
      read the query first. That usually takes them two minutes.
  - q: What is the difference between text-to-SQL and a data agent?
    a: >-
      Text-to-SQL turns one question into one query. A data agent plans several
      steps. It reads your definitions, runs a query, looks at the result, and
      decides what to ask next. That is why an agent can answer "why did revenue
      fall", and a plain text-to-SQL tool usually gives you two numbers to
      compare.
  - q: Which databases can I chat with?
    a: >-
      Almost any SQL database works, including PostgreSQL, MySQL, SQL Server and
      Oracle, and warehouses such as Snowflake and BigQuery. Support for MongoDB
      is less common, because it does not use SQL. Check the tool's own list.
      Supaboard supports twelve, MongoDB among them, and reads other tools
      through MCP.
sections:
  - id: content-1
    heading: Can you chat with your database safely?
  - id: content-2
    heading: Which way of doing it fits you?
  - id: content-3
    heading: 'Step 1: Create a login that can only read'
  - id: content-4
    heading: 'Step 2: Choose what it may see'
  - id: content-5
    heading: 'Step 3: Write down what your words mean'
  - id: content-6
    heading: 'Step 4: Learn to spot a wrong answer'
  - id: content-7
    heading: 'Step 5: Ask ten questions you know the answers to'
  - id: content-8
    heading: What does the AI company see?
  - id: content-9
    heading: How does Supaboard do this?
  - id: content-10
    heading: Frequently asked questions
readMinutes: 8
readLabel: 8 Min Read
statsCount: 4
---

<!-- section:content-1 -->

## Can you chat with your database safely?

**Yes, if the login you give the AI can only read. You ask a question in ordinary words, the AI writes a query, the database runs it, and you get a number or a chart. Keep it safe with a read-only login, a short list of tables, and the SQL shown with every answer.**

The risk is smaller than most people fear in one way and larger in another. A read-only login makes damage almost impossible. A wrong answer that looks right is the real danger, and a login does not stop that. This guide covers both.

<!-- section:content-2 -->

## Which way of doing it fits you?

| Way | Good for | What you give up |
| --- | --- | --- |
| A chat inside your SQL editor, such as DataGrip or DBeaver | Developers who read SQL | Everyone else still has to ask a developer |
| ChatGPT or Claude, connected to the database | One person who wants quick answers | Shared definitions, and reports that run by themselves |
| A data agent, such as Supaboard, Dot or Wren AI | A team that asks every day | You set up one more tool |

ChatGPT now has its own data agent. It connects to [Snowflake, BigQuery, Databricks, Redshift, MongoDB and others](https://openai.com/index/put-data-to-work/). Claude has [Claude Data](https://support.claude.com/en/articles/17454700-get-started-with-claude-dashboards), which covers the large cloud warehouses. Both ChatGPT and Claude can also connect through MCP, which is a standard way for an assistant to use another tool.

We compare the third group in [data agent tools and what they cost](/blog/data-agent-tools).

<!-- section:content-3 -->

## Step 1: Create a login that can only read

Do this in the database, not in the tool's settings. A setting can be changed or skipped. The database refuses a change whatever the AI writes.

**PostgreSQL**

```sql
create role ai_reader login password 'use-a-long-random-one';
grant connect on database shop to ai_reader;
grant usage on schema reporting to ai_reader;
grant select on all tables in schema reporting to ai_reader;
alter role ai_reader set statement_timeout = '30s';
```

This lets the login read one schema and stops any query after 30 seconds. To let it read everything, grant [`pg_read_all_data`](https://www.postgresql.org/docs/current/predefined-roles.html) in place of the two schema lines. Row-level security still applies to that role.

**MySQL**

```sql
create user 'ai_reader'@'%' identified by 'use-a-long-random-one';
grant select on shop.* to 'ai_reader'@'%';
```

**SQL Server**

```sql
create login ai_reader with password = 'Use-a-long-random-1';
use shop;
create user ai_reader for login ai_reader;
alter role db_datareader add member ai_reader;
```

Then test it. Log in as `ai_reader` and try to change one row. You should get a permission error. If you do not, stop here and fix the login.

<!-- section:content-4 -->

## Step 2: Choose what it may see

An AI that sees 400 tables has 400 ways to be wrong. Start with the ten tables that answer most questions.

- **Leave out personal data.** Names, emails and addresses are rarely needed to count things. A view without those columns is enough.
- **Leave out backup and test tables.** `orders_old` looks as good as `orders` to a language model.
- **Use a copy if the database serves your product.** A heavy question at noon should not slow down your customers. A read replica solves that.

On PostgreSQL, one schema of views does all three:

```sql
create schema reporting;
create view reporting.orders as
  select id, created_at, country, channel, total, status
  from public.orders
  where is_test = false;
```

<!-- section:content-5 -->

## Step 3: Write down what your words mean

The database knows that a column is called `total`. It does not know whether you count tax, refunds or unpaid orders. Write it down once, where the AI reads it every time:

> Revenue is the sum of `total` for orders with status "paid", without tax. Refunded orders do not count. A month is a calendar month in New York time.

Ten sentences like this fix more wrong answers than a better model does. Start with the words people argue about in meetings. More on this in [how to improve text-to-SQL accuracy](/blog/improve-text-to-sql-accuracy).

<!-- section:content-6 -->

## Step 4: Learn to spot a wrong answer

Here is the mistake to know by heart. A shop has three orders, for $100, $80 and $120. Revenue is $300. Each order has one or more lines in `order_items`: two, one and three.

Somebody asks for revenue and the number of items sold. The AI writes this:

```sql
select sum(o.total) as revenue, count(i.id) as items
from orders o
join order_items i on i.order_id = o.id;
```

The item count is right: six. Revenue comes back as $640. The first order is counted twice and the third one three times. Nothing failed. The chart will look perfect.

The fix is to add up each table on its own:

```sql
select
  (select sum(total) from orders) as revenue,
  (select count(*) from order_items) as items;
```

You do not have to write SQL to catch this. Check three things:

1. **Compare one total** with a report you trust. If it is two or three times too high, look for a join.
2. **Ask for the same number in another way**, such as by month. The months must add up to the total.
3. **Read the filters in the SQL.** They are close to plain English. Is there a date? Is the status right?

Tests show how far to trust the model alone. On BIRD, a public text-to-SQL test, [the best entry gets 83.62% right and people get 92.96%](https://bird-bench.github.io/). Those questions are clear and the tables are tidy. Yours may be neither.

<!-- section:content-7 -->

## Step 5: Ask ten questions you know the answers to

Do this before you invite anyone. Take ten numbers from last quarter's reports and ask for each. Write down right or wrong, and correct the definition behind each wrong one. Then ask all ten again.

Good first questions, in the order we would try them:

- How many orders did we have last month?
- What was revenue by channel last month?
- Which ten customers bought the most this year?
- Which customers bought last year and not this year?
- Why was revenue lower in November than in October?

The last one is the real test. It needs several queries and a comparison. A tool that only turns text into SQL will give you two numbers and stop.

<!-- section:content-8 -->

## What does the AI company see?

Three things can leave your database: the names of tables and columns, your question, and some of the rows that come back. Ask the vendor about each one.

- **Is it used for training?** OpenAI says it does [not train on business data by default](https://openai.com/enterprise-privacy/). Consumer plans have different rules, so read yours.
- **Is it stored, and for how long?** Query results are often kept so that you can open an old chat.
- **Can you use your own model account, or host it yourself?** Large companies often need that.

If you handle health data in the United States, sign a business associate agreement before you connect anything.

<!-- section:content-9 -->

## How does Supaboard do this?

Supaboard gives a team AI data agents that [query 12 databases and warehouses](/product/data-connections), live and read-only. That includes PostgreSQL, MySQL, SQL Server, Oracle and MongoDB. You write your definitions in the agent, and every answer comes [with the SQL it ran](/product/insights). You can [score the agent from 0 to 100](/product/evals) on questions you know, and see why one failed.

People ask in Supaboard, in Slack, or from [Claude and ChatGPT through MCP](/mcp). The same agents build the dashboard and send the weekly report. The [free plan](/pricing) has no end date. If you only want help inside your SQL editor, you do not need us. DataGrip or DBeaver will do.

> "It has made me a bit lazy over creating metrics, all I do is ask the platform to create the exact set of data that I'm looking for and it serves it beautifully." — Piyush S., Anka Health

<!-- section:content-10 -->

## Frequently asked questions

### Can ChatGPT connect to my database?

Yes. OpenAI has a data agent that connects to warehouses and databases such as Snowflake, BigQuery, Redshift and MongoDB, if your plan includes it. ChatGPT can also reach a database through a tool that supports MCP. In both cases, use a login that can only read, and check which data your plan keeps.

### Is it safe to let AI query a production database?

It is safe for your data if the login can only read, because the database itself refuses changes. It can still slow your product down. Point the AI at a read replica, set a time limit for each query, and give it a few views in place of every table. With those three in place, the worst case is one slow query that stops by itself.

### Can AI write SQL for a database it has never seen?

Yes, it reads the names of the tables and columns and works from those. Clear names help a lot. It will guess when a name is unclear, when two tables look alike, or when a rule exists only in someone's head. Short written definitions remove most of that guessing, so write those before you try harder models.

### Do I need to know SQL to chat with my database?

Not to ask. It helps when you check. You can compare totals with a report you trust and read the filters in the query without writing any. For a number that goes to your board or your bank, ask somebody who knows SQL to read the query first. That usually takes them two minutes.

### What is the difference between text-to-SQL and a data agent?

Text-to-SQL turns one question into one query. A data agent plans several steps. It reads your definitions, runs a query, looks at the result, and decides what to ask next. That is why an agent can answer "why did revenue fall", and a plain text-to-SQL tool usually gives you two numbers to compare.

### Which databases can I chat with?

Almost any SQL database works, including PostgreSQL, MySQL, SQL Server and Oracle, and warehouses such as Snowflake and BigQuery. Support for MongoDB is less common, because it does not use SQL. Check the tool's own list. Supaboard supports twelve, MongoDB among them, and reads other tools through MCP.
