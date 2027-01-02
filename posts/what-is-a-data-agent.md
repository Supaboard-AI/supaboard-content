---
status: published
category: data
tags:
  - AI
  - Analytics
publishedAt: '2027-01-02'
author:
  name: Subhrajyoti Modak
  title: Co-Founder & CTO
  avatar: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/authors/0b5807dfc3694948.jpeg
cover:
  url: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/what-is-a-data-agent/d0dbb625e6d9f2b1.png
  alt: '"What Is a Data Agent? Types, Levels and Examples" — Supaboard blog cover'
  width: 1600
  height: 900
ogImage: >-
  https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/og/05d20b2f9ed94af4.png
featured:
  choice: null
  trending: null
slug: what-is-a-data-agent
title: 'What Is a Data Agent? Types, Levels and Examples'
description: >-
  A data agent plans, queries and checks your data to answer a question. How it
  works, the six levels from L0 to L5, real examples, and when you need one.
pillar: choosing-ai-bi
cluster: ai-bi
targetQuery: what is a data agent
intent: informational
audience: both
funnel: tofu
related:
  - data-agent-tools
  - agentic-analytics
  - ai-data-analytics-benchmark
internalLinks:
  - data-agent-tools
  - agentic-analytics
  - is-ai-bi-just-text-to-sql
  - chat-with-your-database
  - ai-data-analytics-benchmark
tldr:
  - >-
    A data agent takes a question, finds the tables, runs the queries, checks
    the result and reports back.
  - >-
    Researchers sort data agents into six levels, and most systems today are at
    level one or two.
  - >-
    Your written definitions matter more to the answer than the choice of
    language model.
  - 'Before you trust one, test it on questions whose answers you already know.'
citations:
  - claim: >-
      A Survey of Data Agents defines six levels, L0 to L5, and places most
      current systems at L1 or L2
    source: 'Zhu et al., arXiv'
    url: 'https://arxiv.org/abs/2510.23587'
  - claim: >-
      The Fabric data agent reads up to five sources, is read-only and returns
      at most 25 rows and 25 columns
    source: Microsoft Learn
    url: 'https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent'
  - claim: >-
      A BigQuery data agent holds up to 100 knowledge sources plus instructions
      and cannot run DML
    source: Google Cloud
    url: 'https://docs.cloud.google.com/bigquery/docs/conversational-analytics'
  - claim: The best BIRD entry scores 83.62% and people score 92.96%
    source: BIRD-bench
    url: 'https://bird-bench.github.io/'
  - claim: Hex Professional is $36 per editor per month
    source: Hex
    url: 'https://hex.tech/pricing'
  - claim: Dot Pro is $180 per month
    source: Dot
    url: 'https://www.getdot.ai/pricing'
  - claim: >-
      Supaboard is free, then $19, $99 or $249 per editor per month, and viewers
      are free
    source: Supaboard
    url: 'https://supaboard.ai/pricing'
updatedAt: '2027-01-02'
faq:
  - q: What is a data agent in simple terms?
    a: >-
      A data agent is software that answers questions about your data by doing
      the work itself. You ask in ordinary words. It finds the tables, writes
      and runs the queries, checks whether the result makes sense and tells you
      what it found. A good one also shows the queries, so that somebody can
      check them.
  - q: What is the difference between an AI agent and a data agent?
    a: >-
      An AI agent is any AI system that plans steps and uses tools to reach a
      goal, such as booking travel or fixing code. A data agent is an AI agent
      for data work. Its tools are databases, queries and charts, and its
      instructions are the definitions your company uses for its metrics.
  - q: What are examples of data agents?
    a: >-
      Databricks Genie, Snowflake CoWork, the Microsoft Fabric data agent and
      BigQuery conversational analytics run inside those data platforms.
      ThoughtSpot Spotter and Tableau Agent run inside BI tools. ChatGPT and
      Claude both have one for company data. Supaboard, Dot and TextQL connect
      to a database you already have and work on their own.
  - q: Can a data agent change or delete my data?
    a: >-
      It depends on the access you give it. The Microsoft Fabric data agent and
      BigQuery conversational analytics only read. Snowflake's agents can run
      actions that you define. Give any agent a login that can only read, and
      the database itself will refuse a change, whatever the model writes. That
      is safer than an instruction in a prompt.
  - q: Do I need a semantic layer to use a data agent?
    a: >-
      You need written definitions, and a semantic layer is one way to keep
      them. Large data teams often keep them in code, with review. Smaller teams
      can write the same rules in plain language inside the agent. What does not
      work is leaving the definitions in people's heads, because the agent will
      then guess.
  - q: How much does a data agent cost?
    a: >-
      There are three ways to pay. Some tools charge per person, such as Hex
      from $36 per editor a month and Supaboard from $19. Some charge for usage,
      such as Databricks Genie and Snowflake. Others charge a flat amount with
      credits, such as Dot from $180 a month. Ask what happens when the credits
      run out.
  - q: Will a data agent replace data analysts?
    a: >-
      It takes over the small, repeated requests. It does not decide which
      question matters, notice that the tracking broke, or argue for a change in
      a meeting. Teams that use one well give their analysts the harder
      problems, and make one of them responsible for the agent's definitions and
      its test questions.
sections:
  - id: content-1
    heading: What is a data agent?
  - id: content-2
    heading: How does a data agent answer a question?
  - id: content-3
    heading: What are the levels of a data agent?
  - id: content-4
    heading: What kinds of data agents are there?
  - id: content-5
    heading: 'How is a data agent different from a chatbot, a copilot or a dashboard?'
  - id: content-6
    heading: Can you trust a data agent's answers?
  - id: content-7
    heading: What do you need before you start?
  - id: content-8
    heading: Do you need a data agent?
  - id: content-9
    heading: Frequently asked questions
readMinutes: 9
readLabel: 9 Min Read
statsCount: 4
---

<!-- section:content-1 -->

## What is a data agent?

**A data agent is software that takes a question or a goal about your data and does the work to answer it. It finds the right tables, writes and runs the queries, checks the result and reports back. A language model plans the steps. Your definitions tell it what the words mean.**

Ask "Why did margin fall in November?" and a dashboard shows you the margin. A data agent looks at price, cost, discounts and product mix, one after the other. Then it tells you which of them moved.

The large vendors describe the same idea with different edges:

| Who | What they call a data agent |
| --- | --- |
| [Databricks](https://answers.databricks.com/data-agent) | A conversation with governed company data that returns results, charts and an explanation, without SQL |
| [Google BigQuery](https://docs.cloud.google.com/bigquery/docs/conversational-analytics) | A set of tables and views, plus instructions, checked queries and a glossary, that you can talk to |
| [Snowflake](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-intelligence) | An agent that answers over tables and documents, builds charts and dashboards, and can run actions you give it |
| [Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent) | A question-and-answer system you build over your own OneLake data, with your instructions |
| [Academic survey](https://arxiv.org/abs/2510.23587) | An AI system that runs data tasks on its own, from preparing the data to analyzing it |

One warning about the name. Some older products use "data agent" for a small program that moves files from your network to a cloud service. That is a different thing, and it does not answer questions.

<!-- section:content-2 -->

## How does a data agent answer a question?

It works through the same steps a careful analyst would. What matters is that you can see each one.

| Step | What the agent does | What goes wrong without it |
| --- | --- | --- |
| 1. Read the rules | Looks up what "margin" or "active customer" means at your company | It picks a column that sounds right |
| 2. Find the data | Chooses tables and the keys that join them | Rows get counted twice |
| 3. Write the query | Turns the step into SQL | The query runs and answers a different question |
| 4. Run it, read-only | Gets the numbers from the live database | A mistake could change your data |
| 5. Check and follow up | Compares totals, then asks the next question itself | You get "margin fell" and no reason |
| 6. Report | Gives the answer, the chart and the SQL | Nobody can check it |

Step 5 is what makes it an agent. Text-to-SQL stops at step 4. We wrote about that gap in [is AI BI just text-to-SQL?](/blog/is-ai-bi-just-text-to-sql).

Step 1 decides whether the answer is right. Suppose your finance team leaves refunds out of revenue. If that rule is only in someone's head, the agent cannot know it. The answer will look fine and be wrong.

<!-- section:content-3 -->

## What are the levels of a data agent?

[A survey of data agents](https://arxiv.org/abs/2510.23587), last revised in November 2026, sorts them into six levels. It borrows the idea from self-driving cars.

| Level | Name | What the agent does | What people still do |
| --- | --- | --- | --- |
| L0 | No autonomy | Nothing | Everything |
| L1 | Assistance | Suggests code or a query when asked | Run it, join it up, check it |
| L2 | Partial autonomy | Uses your database and tools, remembers, reacts to results | Design the process and keep control |
| L3 | Conditional autonomy | Plans the whole process for many kinds of tasks | Review the plan and the outcome |
| L4 | High autonomy | Watches the data and starts work by itself | Delegate and look on |
| L5 | Full autonomy | Invents new methods | Nothing |

The authors place most systems they studied at L1 or L2. They found none that fully reaches L3.

Use this in a sales call. Ask the vendor which level they claim, and what a person still has to set up. Supaboard, which we make, is an L2 system by this scale. An agent plans the steps of an answer by itself. People still connect the data, write the rules and decide what runs on a schedule.

<!-- section:content-4 -->

## What kinds of data agents are there?

They differ mostly in where they run. That decides which of your data they can reach.

| Kind | Examples | Fits when | Watch for |
| --- | --- | --- | --- |
| Inside a data platform | Databricks Genie, Snowflake CoWork, Fabric data agent, BigQuery conversational analytics | Your data is already in that platform | It answers from that platform first |
| Inside a BI tool | ThoughtSpot Spotter, Tableau Agent, Power BI Copilot | Your metrics are already modeled there | It needs the model to be good |
| In a general assistant | ChatGPT's data agent, Claude Data | You want one chat for all work | Shared definitions and reports need extra setup |
| In a notebook | Hex | Your analysts write SQL and Python | Other teams mostly read the results |
| On its own, over your database | Supaboard, Dot, TextQL | You have a database and a small data team, or none | Younger companies with shorter records |

Each has real limits that the product pages rarely put first. The Fabric data agent reads [up to five sources and returns at most 25 rows](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent). It also needs a paid Fabric capacity. Our list of [data agent tools with their prices](/blog/data-agent-tools) covers this tool by tool.

<!-- section:content-5 -->

## How is a data agent different from a chatbot, a copilot or a dashboard?

| | Sees your data | Plans several steps | Works when nobody asks | Good for |
| --- | --- | --- | --- | --- |
| Chatbot | No, unless you paste it in | No | No | General questions |
| Text-to-SQL | Yes | No, one query | No | People who can read SQL |
| Copilot | Yes, in the app it lives in | Sometimes | No | Speeding up someone who knows the tool |
| Dashboard | Yes | No | It refreshes | The same few numbers every day |
| Data agent | Yes | Yes | Yes, on a schedule or when a number crosses a line | "Why" questions and repeated reports |

You will probably keep your dashboards. A number you look at every morning belongs in one place, in the same spot. The agent is for the questions that come after it. We compare the two approaches in [agentic analytics and traditional BI](/blog/agentic-analytics).

<!-- section:content-6 -->

## Can you trust a data agent's answers?

Trust it as much as you have tested it. Public benchmarks help less than they seem to.

On BIRD, a well-known test for writing SQL, [the best entry scores 83.62% and people score 92.96%](https://bird-bench.github.io/). On the Snowflake track of Spider 2.0, [the leader is at 96.70%](https://spider2-sql.github.io/). Both were read on 2 January 2027. These tests give the system a clear question and a known schema. They do not ask whether "revenue" at your company includes tax.

So look for four things in the product:

1. **The SQL behind every answer.** If you cannot see it, you cannot catch a wrong join.
2. **Written definitions.** One place for what each metric means, that the agent reads every time.
3. **A test on your own questions.** Give it questions you know the answers to, and score it again after each change.
4. **Read-only access.** The agent should not be able to change a row.

We ran our own test of [nine agents on one messy database](/blog/ai-data-analytics-benchmark). We make one of the nine, so read the method before the ranking.

<!-- section:content-7 -->

## What do you need before you start?

Less than most vendors say, but not nothing.

- **A read-only login to one database.** Our guide to [chatting with your database safely](/blog/chat-with-your-database) has the SQL to create it.
- **Ten definitions.** Write down revenue, active customer, churn and the other words people argue about.
- **Ten questions with known answers.** Take them from reports you already trust.
- **One owner.** Somebody has to read the wrong answers and fix the rule behind each one.

Supaboard gives a team AI data agents for this. They query [12 databases and warehouses](/product/data-connections) live and read-only, and read other tools through MCP. They [answer with the SQL shown](/product/insights), build the dashboard, and send the report every Monday. You teach them [your rules and score them from 0 to 100](/product/agents) on questions you know. It is newer than the large platforms and has a shorter track record. There is [a free plan](/pricing), and people who only read pay nothing.

> "With Supaboard, we're able to make complex data more accessible through interactive dashboards, natural language queries, and automated reporting." — Jerad S., James River Petroleum

<!-- section:content-8 -->

## Do you need a data agent?

You probably do if people wait days for answers that are already in your database. You also do if one analyst spends most of the week on small requests, or if the same report is rebuilt by hand every Monday.

You probably do not if five fixed dashboards answer almost every question. The same is true if your teams disagree on what the numbers mean. Settle that first. An agent will repeat the disagreement faster.

<!-- section:content-9 -->

## Frequently asked questions

### What is a data agent in simple terms?

A data agent is software that answers questions about your data by doing the work itself. You ask in ordinary words. It finds the tables, writes and runs the queries, checks whether the result makes sense and tells you what it found. A good one also shows the queries, so that somebody can check them.

### What is the difference between an AI agent and a data agent?

An AI agent is any AI system that plans steps and uses tools to reach a goal, such as booking travel or fixing code. A data agent is an AI agent for data work. Its tools are databases, queries and charts, and its instructions are the definitions your company uses for its metrics.

### What are examples of data agents?

Databricks Genie, Snowflake CoWork, the Microsoft Fabric data agent and BigQuery conversational analytics run inside those data platforms. ThoughtSpot Spotter and Tableau Agent run inside BI tools. ChatGPT and Claude both have one for company data. Supaboard, Dot and TextQL connect to a database you already have and work on their own.

### Can a data agent change or delete my data?

It depends on the access you give it. The Microsoft Fabric data agent and BigQuery conversational analytics only read. Snowflake's agents can run actions that you define. Give any agent a login that can only read, and the database itself will refuse a change, whatever the model writes. That is safer than an instruction in a prompt.

### Do I need a semantic layer to use a data agent?

You need written definitions, and a semantic layer is one way to keep them. Large data teams often keep them in code, with review. Smaller teams can write the same rules in plain language inside the agent. What does not work is leaving the definitions in people's heads, because the agent will then guess.

### How much does a data agent cost?

There are three ways to pay. Some tools charge per person, such as Hex from $36 per editor a month and Supaboard from $19. Some charge for usage, such as Databricks Genie and Snowflake. Others charge a flat amount with credits, such as Dot from $180 a month. Ask what happens when the credits run out.

### Will a data agent replace data analysts?

It takes over the small, repeated requests. It does not decide which question matters, notice that the tracking broke, or argue for a change in a meeting. Teams that use one well give their analysts the harder problems, and make one of them responsible for the agent's definitions and its test questions.
