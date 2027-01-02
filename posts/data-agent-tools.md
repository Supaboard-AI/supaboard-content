---
status: published
category: product
tags:
  - AI
  - Business Intelligence
publishedAt: '2027-01-02'
author:
  name: Subhrajyoti Modak
  title: Co-Founder & CTO
  avatar: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/authors/0b5807dfc3694948.jpeg
cover:
  url: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/data-agent-tools/f191cb7a5ff7290c.png
  alt: >-
    "Data Agent Tools in 2027: Where They Run, What They Cost" — Supaboard blog
    cover
  width: 1600
  height: 900
ogImage: >-
  https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/og/421bc7746b15131f.png
featured:
  choice: null
  trending: null
slug: data-agent-tools
title: 'Data Agent Tools in 2027: Where They Run, What They Cost'
description: >-
  Fifteen data agent tools compared by where your data has to be, what they cost
  and what they cannot do. Prices from each vendor's page, 2 January 2027.
pillar: choosing-ai-bi
cluster: bi-tools
targetQuery: data agent tools
intent: informational
audience: both
funnel: mofu
related:
  - what-is-a-data-agent
  - best-ai-bi-tools
  - how-to-evaluate-ai-bi-tools
internalLinks:
  - what-is-a-data-agent
  - best-ai-bi-tools
  - how-to-evaluate-ai-bi-tools
tldr:
  - >-
    Start with where your data is, because most data agents only work well
    inside one platform.
  - >-
    Data agents are priced per person, per credit or per token, so compare them
    on your own month.
  - 'Every price here comes from the vendor''s own page, read on 2 January 2027.'
  - Trial two tools for a week on ten questions whose answers you already know.
citations:
  - claim: >-
      Genie includes 150 DBUs of free LLM usage per named user per month, then
      consumption billing, with compute billed separately
    source: Databricks
    url: 'https://www.databricks.com/product/pricing/genie'
  - claim: >-
      The Fabric data agent needs a paid F2 or higher capacity, reads up to five
      sources and returns at most 25 rows and 25 columns
    source: Microsoft Learn
    url: 'https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent'
  - claim: >-
      Conversational Analytics is at no charge until further notice; data
      insights cost $3 and $20 per million data tokens
    source: Google Cloud
    url: 'https://cloud.google.com/products/data-agents/pricing'
  - claim: >-
      Looker overage is $3 per million input and $20 per million output data
      tokens, billed from 1 February 2027
    source: Google Cloud
    url: 'https://cloud.google.com/looker/pricing'
  - claim: >-
      ThoughtSpot Essentials is $25 and Pro is $50 per user per month, billed
      annually
    source: ThoughtSpot
    url: 'https://www.thoughtspot.com/pricing'
  - claim: Dot Pro is $180 and Team is $720 per month with unlimited users
    source: Dot
    url: 'https://www.getdot.ai/pricing'
  - claim: >-
      Supaboard is free, then $19, $99 or $249 per editor per month, and viewers
      are free
    source: Supaboard
    url: 'https://supaboard.ai/pricing'
updatedAt: '2027-01-02'
faq:
  - q: What is the best data agent tool?
    a: >-
      There is no best one for everybody, because most data agents work inside
      one platform. Genie is the natural first try on Databricks, and CoWork on
      Snowflake. Teams with an ordinary database and no data platform should
      look at tools that connect directly, such as Dot, Wren AI, Basedash or
      Supaboard, and test two of them.
  - q: Is there a free data agent?
    a: >-
      Yes. Wren AI is open source and free if you host it yourself. Supaboard
      has a free plan with no end date. Dot gives you 300 credits once.
      Databricks includes 150 DBUs a month for each user, if you already have
      Databricks. Google does not charge for the BigQuery agent at the moment,
      only for the queries.
  - q: Which data agent works without a data warehouse?
    a: >-
      Supaboard connects straight to databases such as PostgreSQL, MySQL, SQL
      Server and MongoDB, so you do not need a warehouse first. Hex, Julius and
      ChatGPT also connect to some databases. Genie, CoWork, the Fabric data
      agent and BigQuery need your data inside their own platform, which usually
      means loading it there first.
  - q: Can I use ChatGPT as a data agent for company data?
    a: >-
      Yes, in two ways. OpenAI's data agent connects to warehouses such as
      Snowflake and BigQuery and builds dashboards, where your plan includes it.
      You can also connect ChatGPT to a data tool through MCP, so that the
      questions run with that tool's definitions and access rules. Supaboard
      works that way with ChatGPT and Claude.
  - q: How are data agents priced?
    a: >-
      There are five models: per builder, per user, per credit, per token and
      per rented capacity. Hex and Supaboard charge per editor. ThoughtSpot
      charges per user or per credit. Dot and Wren AI use credits. Looker,
      Databricks and Snowflake charge for usage. Microsoft Fabric needs a
      capacity that you rent by the month.
  - q: Are data agents safe to connect to a production database?
    a: >-
      They can be, with three precautions. Use a login that can only read. Point
      it at a copy of the database if heavy queries could slow your product
      down. Set a time limit for each query. Then check what the vendor stores,
      and whether your data is used to train models.
sections:
  - id: content-1
    heading: Which data agent tool fits you?
  - id: content-2
    heading: Which data agents run inside a data platform?
  - id: content-3
    heading: Which data agents sit inside a BI tool?
  - id: content-4
    heading: Which data agents work from a chat or a notebook?
  - id: content-5
    heading: Which data agents connect to your own database?
  - id: content-6
    heading: How do you compare prices that use different units?
  - id: content-7
    heading: What can data agents not do yet?
  - id: content-8
    heading: How do you try two of them in one week?
  - id: content-9
    heading: Frequently asked questions
readMinutes: 9
readLabel: 9 Min Read
statsCount: 11
---

<!-- section:content-1 -->

## Which data agent tool fits you?

**Pick by where your data is. On Databricks, Snowflake, Microsoft Fabric or BigQuery, try the agent built into that platform first. If your metrics already live in a BI tool, try the agent in that tool. If you have an ordinary database and a small data team, or none, choose an agent that connects to it directly.**

This is a list, not a ranking. We make one of the tools, Supaboard, so a ranking from us would not be worth much. Every price was read on the vendor's own page on 2 January 2027. If you want the idea explained first, start with [what a data agent is](/blog/what-is-a-data-agent).

| Tool | Where the data has to be | Published price |
| --- | --- | --- |
| [Databricks Genie](#content-2) | Databricks | [150 DBUs a month free per user](https://www.databricks.com/product/pricing/genie), then usage |
| [Snowflake CoWork](#content-2) | Snowflake | [Usage, no rate on the page](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-intelligence) |
| [Microsoft Fabric data agent](#content-2) | Fabric OneLake | [A paid capacity, F2 or higher](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent) |
| [BigQuery conversational analytics](#content-2) | BigQuery | [Free for now](https://cloud.google.com/products/data-agents/pricing), queries billed as usual |
| [Looker conversational analytics](#content-3) | Modeled in LookML | [Quote, plus data tokens](https://cloud.google.com/looker/pricing) |
| [ThoughtSpot Spotter](#content-3) | A modeled warehouse | [$25 or $50 per user a month](https://www.thoughtspot.com/pricing), billed yearly |
| [Hex](#content-4) | Warehouse or database | [$36 or $75 per editor a month](https://hex.tech/pricing) |
| [ChatGPT data agent](#content-4) | Connected warehouses and files | [None on the page](https://openai.com/index/put-data-to-work/) |
| [Claude Data](#content-4) | Connected cloud warehouses and apps | [Included in paid plans](https://support.claude.com/en/articles/17454700-get-started-with-claude-dashboards) |
| [Julius](#content-4) | Files and databases | [$20, $45 or $450 a month](https://julius.ai/pricing) |
| [Dot](#content-5) | Your database or warehouse | [$180 or $720 a month](https://www.getdot.ai/pricing), unlimited users |
| [Wren AI](#content-5) | Your database or warehouse | [Free open source, or $179 or $559 a month](https://www.getwren.ai/pricing), billed yearly |
| [Basedash](#content-5) | Your database or warehouse | [$1,000 a month plus AI usage](https://www.basedash.com/pricing) |
| [TextQL](#content-5) | Enterprise data systems | [Quote](https://www.textql.com/pricing) |
| [Supaboard](#content-5) | Your database or warehouse | [Free, then $19, $99 or $249 per editor a month](/pricing); viewers are free |

<!-- section:content-2 -->

## Which data agents run inside a data platform?

Four of them do. They are the obvious first try if you already pay for the platform, because the data and the access rules are there.

**Databricks Genie** answers questions on data in Databricks. Each named user gets [150 DBUs of model usage free every month](https://www.databricks.com/product/pricing/genie). After that you pay for use, with no seat fee. The compute that runs the queries is billed separately, so a busy month costs more than the page suggests. We list [other options if you are not on Databricks](/blog/databricks-genie-alternatives).

**Snowflake CoWork** is the new name of Snowflake Intelligence. It answers over tables and documents, builds charts and dashboards, and can [re-run a saved question and email the result](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-intelligence). It can also run actions you write yourself. Pricing follows Snowflake's usage model, and the page names no rate. See also [Snowflake Cortex alternatives](/blog/snowflake-cortex-alternatives).

**The Microsoft Fabric data agent** is read-only. It takes up to five sources, and [an answer holds at most 25 rows and 25 columns](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent). It supports English only. You need a paid Fabric capacity. The smallest, F2, is [$262.80 a month pay-as-you-go](https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/) in the default region on Microsoft's page.

**BigQuery conversational analytics** lets you build an agent from [up to 100 tables, views and other sources](https://docs.cloud.google.com/bigquery/docs/conversational-analytics). It cannot change data. Google charges [nothing for the agent until further notice](https://cloud.google.com/products/data-agents/pricing), but the queries it runs are billed like any other. Google also says the price will change, so do not build a budget on free.

<!-- section:content-3 -->

## Which data agents sit inside a BI tool?

**Looker conversational analytics** reads your LookML model. That makes its numbers consistent, and it means somebody has to maintain LookML. Each platform includes an allowance of data tokens. Above it, Google charges [$3 per million tokens in and $20 per million out](https://cloud.google.com/looker/pricing), and billing starts on 1 February 2027.

**ThoughtSpot Spotter** works on data modeled in ThoughtSpot. Essentials is [$25 per user a month for 10 to 50 users](https://www.thoughtspot.com/pricing), billed yearly. Pro is $50, or from $0.10 per credit. Unlimited model tokens come with Pro and Enterprise, and not with Essentials.

**Tableau Agent and Power BI Copilot** belong here too. Both depend on which edition you own. Power BI's Copilot needs [a paid Fabric or Premium capacity](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction), and a Pro license alone is not enough. Our comparison of [AI BI tools](/blog/best-ai-bi-tools) goes through these platforms one by one.

<!-- section:content-4 -->

## Which data agents work from a chat or a notebook?

**ChatGPT's data agent** launched on 10 September 2026. It connects to [Snowflake, BigQuery, Databricks, Redshift, MongoDB, ClickHouse and others](https://openai.com/index/put-data-to-work/), plus files in Google Drive and SharePoint, and it builds dashboards. OpenAI gave no separate price at launch and described a program for some customers first. Check whether your plan has it.

**Claude Data** is the same idea from Anthropic. It connects to [Redshift, BigQuery, ClickHouse, Databricks or Snowflake](https://support.claude.com/en/articles/17454700-get-started-with-claude-dashboards) and builds a dashboard from your question, with the query behind each chart. The dashboard refreshes when someone opens it, not on a schedule.

**Hex** is a notebook with an agent in it. Analysts ask for a step, get SQL or Python, and publish the result as an app. Professional is [$36 and Team is $75 per editor a month](https://hex.tech/pricing). It fits people who can read the code.

**Julius** is for one person with files. You upload a spreadsheet and it writes and runs Python. Plans are [$20 and $45 a month, and $450 for Business](https://julius.ai/pricing). The page is not clear about which plan includes live database connections, so ask.

<!-- section:content-5 -->

## Which data agents connect to your own database?

These suit a company whose data is in a normal database, with few or no data people.

**Dot** charges per workspace, not per person. Pro is [$180 a month with 150 credits, and Team is $720 with 800](https://www.getdot.ai/pricing). A free plan includes 300 credits, once. Count how many questions your team asks in a week before you choose.

**Wren AI** is open source, so you can run it yourself for free. The hosted plans are [$179 and $559 a month, billed yearly](https://www.getwren.ai/pricing). You describe your data in a model first.

**Basedash** costs [$1,000 a month plus AI usage, for up to 25 users](https://www.basedash.com/pricing). In our 12-job test it stood out for alerts that explain what changed.

**TextQL** sells to large companies. Its page lists [an enterprise plan and your own cloud, without figures](https://www.textql.com/pricing).

**Supaboard** is ours. Its AI data agents query [12 databases and warehouses](/product/data-connections) live and read-only, and read other tools through MCP. They answer with the SQL shown, build [dashboards](/product/dashboards) and [internal tools](/product/data-apps), and run [reports and alerts on a schedule](/product/automations). Prices are [per editor, from free to $249 a month](/pricing), and viewers are free. Each paid seat includes a weekly AI allowance. Two weaknesses: it is newer than the platforms above, and its definitions live in the agent, not in Git. If you want metric changes reviewed like code, look at Looker or Omni.

> "Supaboard can bring data from Excel and our ERP together in one report, which saves time, reduces manual work, and makes reporting and data analysis easier." — Chandrakant P., Sterling Tools

<!-- section:content-6 -->

## How do you compare prices that use different units?

Turn each one into your own month. Take one real week and count three things: who asks, how many questions, and how many reports run by themselves. Multiply by four.

| The tool charges for | Your bill grows with | Ask the vendor |
| --- | --- | --- |
| People who build (Hex, Supaboard) | Headcount of builders | What does a reader cost? What happens when the AI allowance is used up? |
| Every user (ThoughtSpot) | Everyone who looks | Is there a minimum number of users? |
| Credits (Dot, Wren AI) | Questions asked | How many credits does a "why" question use? |
| Tokens or DBUs (Looker, Genie, Snowflake) | Length and number of questions, plus compute | Can I set a hard limit per user? |
| Capacity (Fabric) | The size you rent, used or not | Does the agent slow down our reports? |

Usage pricing is cheap in the trial and hard to forecast later. A seat price is easy to forecast and can be wasteful if many people ask once a month.

<!-- section:content-7 -->

## What can data agents not do yet?

The limits are in the documentation, and they are similar across tools.

- **They cannot know a rule nobody wrote down.** If refunds are not in revenue, tell them.
- **They answer from the data they reach.** An agent inside one platform will not see a system that was never loaded there.
- **They shorten results.** Fabric stops at 25 rows, and the others have limits of their own. Ask for the full table when you need it.
- **They can be wrong in a way that looks right.** A double-counted join gives a clean chart.
- **They rarely act on their own.** Most only read. That is a good default.

<!-- section:content-8 -->

## How do you try two of them in one week?

1. **Monday: pick ten questions.** Use ones you have answered before, with the right numbers written down. Include two "why" questions.
2. **Tuesday: connect both tools** to the same database, with a login that can only read.
3. **Wednesday: ask all ten, without help.** Write down right, wrong or unclear for each.
4. **Thursday: fix the definitions, then ask again.** The second score matters more. It shows whether the tool learns.
5. **Friday: give it to someone outside the data team.** Watch where they stop.

Keep the one that was easier to correct. Our [12 questions for a demo](/blog/how-to-evaluate-ai-bi-tools) help with the sales call.

<!-- section:content-9 -->

## Frequently asked questions

### What is the best data agent tool?

There is no best one for everybody, because most data agents work inside one platform. Genie is the natural first try on Databricks, and CoWork on Snowflake. Teams with an ordinary database and no data platform should look at tools that connect directly, such as Dot, Wren AI, Basedash or Supaboard, and test two of them.

### Is there a free data agent?

Yes. Wren AI is open source and free if you host it yourself. Supaboard has a free plan with no end date. Dot gives you 300 credits once. Databricks includes 150 DBUs a month for each user, if you already have Databricks. Google does not charge for the BigQuery agent at the moment, only for the queries.

### Which data agent works without a data warehouse?

Supaboard connects straight to databases such as PostgreSQL, MySQL, SQL Server and MongoDB, so you do not need a warehouse first. Hex, Julius and ChatGPT also connect to some databases. Genie, CoWork, the Fabric data agent and BigQuery need your data inside their own platform, which usually means loading it there first.

### Can I use ChatGPT as a data agent for company data?

Yes, in two ways. OpenAI's data agent connects to warehouses such as Snowflake and BigQuery and builds dashboards, where your plan includes it. You can also connect ChatGPT to a data tool through MCP, so that the questions run with that tool's definitions and access rules. Supaboard works that way with ChatGPT and Claude.

### How are data agents priced?

There are five models: per builder, per user, per credit, per token and per rented capacity. Hex and Supaboard charge per editor. ThoughtSpot charges per user or per credit. Dot and Wren AI use credits. Looker, Databricks and Snowflake charge for usage. Microsoft Fabric needs a capacity that you rent by the month.

### Are data agents safe to connect to a production database?

They can be, with three precautions. Use a login that can only read. Point it at a copy of the database if heavy queries could slow your product down. Set a time limit for each query. Then check what the vendor stores, and whether your data is used to train models.
