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
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/ai-for-data-analysis/a010aa11da9b2880.png
  alt: '"How to Use AI for Data Analysis: A Worked Example" — Supaboard blog cover'
  width: 1600
  height: 900
ogImage: >-
  https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/og/deaf1830b4ecf5c0.png
featured:
  choice: null
  trending: null
slug: ai-for-data-analysis
title: 'How to Use AI for Data Analysis: A Worked Example'
description: >-
  Ten orders, one question and a first answer that is wrong. See how to use AI
  for data analysis step by step, what to ask for, and how to check the result.
pillar: no-data-team
cluster: ai-bi
targetQuery: ai for data analysis
intent: informational
audience: ops-business
funnel: tofu
related:
  - what-is-a-data-agent
  - will-ai-replace-data-analysts
  - chat-with-your-database
internalLinks:
  - what-is-a-data-agent
  - will-ai-replace-data-analysts
  - chat-with-your-database
  - ai-data-analytics-benchmark
  - types-of-analytics
tldr:
  - 'Tell the AI what one row is and how you count, before you ask the question.'
  - >-
    In our example the first answer said up 15%, and the right answer was down
    6%.
  - >-
    Ask for the working every time, and compare one total with a number you
    trust.
  - >-
    Use files for a one-off question and a live database connection for a
    repeated one.
citations:
  - claim: The best BIRD entry scores 83.62% and people score 92.96%
    source: BIRD-bench
    url: 'https://bird-bench.github.io/'
  - claim: >-
      In the worked example, November revenue is $350 and December revenue is
      $330, down 6%; with refunds included they are $550 and $630, up 15%
    source: Worked example on this page
    url: 'https://supaboard.ai/blog/ai-for-data-analysis'
  - claim: OpenAI does not train on business data by default
    source: OpenAI
    url: 'https://openai.com/enterprise-privacy/'
  - claim: ChatGPT's data agent connects to warehouses and builds dashboards
    source: OpenAI
    url: 'https://openai.com/index/put-data-to-work/'
updatedAt: '2027-01-02'
faq:
  - q: Can AI analyze data in Excel or CSV files?
    a: >-
      Yes. Upload the file to an assistant such as ChatGPT, Claude or Copilot,
      or to an analysis tool, and ask. It can clean dates, remove duplicates,
      add up columns and draw charts. Tell it what one row stands for and how
      you count. Ask it to list anything odd in the file before it starts the
      analysis.
  - q: What is the best AI for data analysis?
    a: >-
      It depends on where your data is. For one spreadsheet, a general assistant
      is enough. For a notebook with Python, analysts like Hex. For a question
      your team asks every week about a live database, use a tool that connects
      to it, keeps your definitions and shows its queries. Try two of them on
      ten known answers.
  - q: Is AI accurate enough for data analysis?
    a: >-
      For counting and comparing, yes, if it knows your definitions and you can
      see the working. It is less reliable for statistics and forecasts. On a
      public test of database questions, the best systems still make more
      mistakes than people do. Check one total every time, and have a person
      review numbers that decide money.
  - q: Can I use AI for data analysis without coding?
    a: >-
      Yes. You ask in ordinary words and the AI writes the code or the query.
      What you need is not programming. You need to know your business well
      enough to define the words, notice a number that cannot be right, and ask
      the next question. Those skills matter more with AI, because it answers so
      quickly.
  - q: Is it safe to upload company data to an AI tool?
    a: >-
      Check your plan first. Business plans usually promise not to train on your
      data, and free consumer plans may not. Remove names, emails and anything
      else you do not need. For company databases, use a login that can only
      read. In health care and finance, ask your compliance team before you
      upload anything.
  - q: Will AI replace data analysts?
    a: >-
      Not the good ones. AI takes over the small requests, such as a number by
      region or a chart for a slide. Somebody still has to decide what to
      measure, notice that the tracking broke, and say what to do about it.
      Teams that use AI well usually ask more questions, so the analysts stay
      busy.
sections:
  - id: content-1
    heading: How do you use AI for data analysis?
  - id: content-2
    heading: What can AI do with data today?
  - id: content-3
    heading: 'A worked example: did revenue go up in December?'
  - id: content-4
    heading: What should you write in the prompt?
  - id: content-5
    heading: Should you upload a file or connect the database?
  - id: content-6
    heading: Where does AI get data analysis wrong?
  - id: content-7
    heading: How do you check the answer in two minutes?
  - id: content-8
    heading: How do you stop repeating yourself?
  - id: content-9
    heading: Frequently asked questions
readMinutes: 8
readLabel: 8 Min Read
statsCount: 6
---

<!-- section:content-1 -->

## How do you use AI for data analysis?

**Give the AI your data, tell it what the columns mean, ask one clear question, and ask to see the working. Then check one number against something you trust. Files are fine for a one-off question. For a question you ask every week, connect the AI to your database, so that it always reads today's data.**

Most guides stop there. The hard part is the check, so this one works through a small example where the first answer is wrong.

<!-- section:content-2 -->

## What can AI do with data today?

| Job | How well it does it | What you still do |
| --- | --- | --- |
| Clean a messy file | Well: dates, spaces, duplicates | Say which duplicate to keep |
| Count, sum and compare | Well, if it knows your rules | Write the rules |
| Make a chart | Well | Choose the one that makes your point |
| Explain why a number moved | Well on a live database, less so on one file | Judge whether the reason makes sense |
| Forecast | Mixed: it always gives you a line | Ask how far it was off last time |
| Decide what to do | Poorly | All of it |

Why, what and what-next are different kinds of question. We explain them in [the four types of analytics](/blog/types-of-analytics).

<!-- section:content-3 -->

## A worked example: did revenue go up in December?

Here are ten orders from a made-up shop. You can copy them and try this yourself.

| order_id | date | channel | amount | status |
| --- | --- | --- | --- | --- |
| 1001 | 2026-11-02 | Ads | 120 | paid |
| 1002 | 2026-11-05 | Email | 80 | paid |
| 1003 | 2026-11-09 | Ads | 200 | refunded |
| 1004 | 2026-11-12 | Email | 90 | paid |
| 1005 | 2026-11-20 | Ads | 60 | paid |
| 1006 | 2026-12-01 | Ads | 150 | paid |
| 1007 | 2026-12-04 | Email | 70 | paid |
| 1008 | 2026-12-10 | Ads | 240 | refunded |
| 1009 | 2026-12-15 | Email | 110 | paid |
| 1010 | 2026-12-22 | Ads | 60 | refunded |

### The first try

You ask: "How did revenue change from November to December?"

A perfectly reasonable answer comes back. Revenue rose from $550 to $630, which is up 15%. The sums are correct. The answer is wrong, because it counts three orders that were refunded. Nobody told the AI to leave them out.

### The second try

You add one sentence: "Revenue means paid orders only. Refunded orders do not count."

Now November is $350 and December is $330. Revenue fell by 6%. One sentence turned good news into bad news.

### The question that matters

Next you ask: "Why did it fall? Look at each channel, and at refunds."

| Channel | November | December | Refunded orders, Nov | Refunded orders, Dec |
| --- | --- | --- | --- | --- |
| Ads | $180 | $150 | 1 of 3 | 2 of 3 |
| Email | $170 | $180 | 0 of 2 | 0 of 2 |

Email grew a little. Ads sold as many orders as before, and two of the three were sent back. So the question for Monday is what the December ad promised.

Be careful with a story this neat. Ten orders prove nothing. A good analyst would now ask for six months of data, and so should you.

<!-- section:content-4 -->

## What should you write in the prompt?

Five things, in this order. Copy this and fill it in:

```text
Each row is one order.
"amount" is in US dollars, without tax.
Revenue means paid orders only. Refunded orders do not count.
Question: how did revenue change from November to December, and which channel caused it?
Show the working: the filter you used, the total for each month, and anything in the data that looks wrong.
```

The last line does the most. It makes a mistake visible. Here is the same idea for other jobs:

| Instead of | Ask |
| --- | --- |
| "Analyze this file" | "List what each column holds, how many rows are empty, and what looks odd. Do not analyze yet." |
| "Show me trends" | "Show revenue by week since October. Mark any week that is far from the average, and say by how much." |
| "Who are our best customers?" | "List the 10 customers with the highest paid total this year, with their number of orders." |
| "Forecast next quarter" | "Forecast next quarter. Then hide the last quarter, forecast it, and tell me how far off you were." |
| "Is this significant?" | "How many orders is this based on? Would one large order change the answer?" |

<!-- section:content-5 -->

## Should you upload a file or connect the database?

| | Upload a file | Connect the database |
| --- | --- | --- |
| Start | Minutes | An hour, with someone who has access |
| The data is | As old as the export | Live |
| The rules | You repeat them in every chat | Written once, used every time |
| Several sources | You join them by hand | One question can cover them |
| Good for | One question, one time | The same question every week |

General assistants such as ChatGPT, Claude and Copilot read files well. ChatGPT also has [a data agent that connects to warehouses](https://openai.com/index/put-data-to-work/). For a database that a team uses every day, look at a tool made for it. We explain what those do in [what is a data agent](/blog/what-is-a-data-agent), and how to connect one with a read-only login in [chat with your database](/blog/chat-with-your-database).

Before you upload a customer list, check two things. Does your plan use files for training? OpenAI says it does [not do that by default for business plans](https://openai.com/enterprise-privacy/). And do you need the names at all? Most questions work without that column.

<!-- section:content-6 -->

## Where does AI get data analysis wrong?

Watch for these five:

1. **It uses the wrong definition.** That is the example above.
2. **It counts rows twice.** Joining orders to order lines multiplies the revenue of every order with more than one line.
3. **It averages averages.** One in ten orders returned in one shop and one in two in another is not three in ten. It is two in twelve.
4. **It compares unequal periods.** January 1 to 15 against all of December will always look like a fall.
5. **It explains noise.** Ask why a number moved by 1%, and it will find a reason.

Public tests put a number on this. On BIRD, a well-known test for database questions, [the best AI gets 83.62% right and people get 92.96%](https://bird-bench.github.io/). We also gave [nine agents the same messy database](/blog/ai-data-analytics-benchmark) to see where they fail.

<!-- section:content-7 -->

## How do you check the answer in two minutes?

- **Compare one total** with a report you already trust.
- **Add up the parts.** The channels must add up to the month.
- **Ask how many rows** it used, and whether that sounds right.
- **Read the filter.** Is the date range right? Is the status right?
- **Ask again in a new chat.** If you get a different number, a definition is missing.

If a number will decide money or people, ask somebody else to check it too. AI takes over much of the routine work, and [the analyst's job moves to judgment](/blog/will-ai-replace-data-analysts).

<!-- section:content-8 -->

## How do you stop repeating yourself?

The prompt above works, and you will be tired of it by the third week. At that point the rules should live in one place.

That is what Supaboard is for. Its AI data agents read your definitions with every question, and [query your database live](/product/data-connections) with the SQL shown. You can [correct an answer once](/product/agent-memory) and the agent keeps it. The same agent turns the answer into [a dashboard](/product/dashboards) or [a report every Monday](/product/automations). You can also [upload a CSV or Excel file](/product/file-uploads) and start there. The [free plan](/pricing) has no end date.

It is newer than the large BI tools, and it will not fix data that is wrong at the source. Nothing will, except the people who enter it.

> "Supaboard can bring data from Excel and our ERP together in one report, which saves time, reduces manual work, and makes reporting and data analysis easier." — Chandrakant P., Sterling Tools

<!-- section:content-9 -->

## Frequently asked questions

### Can AI analyze data in Excel or CSV files?

Yes. Upload the file to an assistant such as ChatGPT, Claude or Copilot, or to an analysis tool, and ask. It can clean dates, remove duplicates, add up columns and draw charts. Tell it what one row stands for and how you count. Ask it to list anything odd in the file before it starts the analysis.

### What is the best AI for data analysis?

It depends on where your data is. For one spreadsheet, a general assistant is enough. For a notebook with Python, analysts like Hex. For a question your team asks every week about a live database, use a tool that connects to it, keeps your definitions and shows its queries. Try two of them on ten known answers.

### Is AI accurate enough for data analysis?

For counting and comparing, yes, if it knows your definitions and you can see the working. It is less reliable for statistics and forecasts. On a public test of database questions, the best systems still make more mistakes than people do. Check one total every time, and have a person review numbers that decide money.

### Can I use AI for data analysis without coding?

Yes. You ask in ordinary words and the AI writes the code or the query. What you need is not programming. You need to know your business well enough to define the words, notice a number that cannot be right, and ask the next question. Those skills matter more with AI, because it answers so quickly.

### Is it safe to upload company data to an AI tool?

Check your plan first. Business plans usually promise not to train on your data, and free consumer plans may not. Remove names, emails and anything else you do not need. For company databases, use a login that can only read. In health care and finance, ask your compliance team before you upload anything.

### Will AI replace data analysts?

Not the good ones. AI takes over the small requests, such as a number by region or a chart for a slide. Somebody still has to decide what to measure, notice that the tracking broke, and say what to do about it. Teams that use AI well usually ask more questions, so the analysts stay busy.
