---
slug: types-of-analytics
status: published
title: '4 Types of Analytics: Descriptive to Prescriptive'
description: >-
  Descriptive, diagnostic, predictive and prescriptive analytics explained with
  examples, a comparison table, and the order to build them in so forecasts hold
  up.
category: data
tags:
  - Analytics
publishedAt: '2026-01-11'
updatedAt: '2026-08-28'
readMinutes: 9
readLabel: 9 Min Read
author:
  name: Deepak Singh
  title: SEO & Content Writer
  avatar: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/authors/6fde3ac6a2ce17a3.jpg
cover:
  url: >-
    https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/types-of-analytics/542b70f8593f674d.png
  alt: >-
    "The Four Types of Analytics, and Which to Build First" — Supaboard blog
    cover
  width: 1600
  height: 900
ogImage: >-
  https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/og/fec672d555ed816f.png
sections:
  - id: content-1
    heading: 'Introduction: Why Analytics Fails More Often Than It Succeeds'
  - id: content-2
    heading: 'The Four Types of Analytics: A Practical Framework'
  - id: content-3
    heading: 'Descriptive Analytics: Telling the Story of the Past'
  - id: content-4
    heading: 'Diagnostic Analytics: Finding the Root Cause'
  - id: content-5
    heading: 'Predictive Analytics: Seeing the Future Before It Happens'
  - id: content-6
    heading: 'Prescriptive Analytics: Telling You What to Do'
  - id: content-11
    heading: 'Descriptive or predictive: which should you build first?'
  - id: content-13
    heading: Common Mistakes When Using Analytics
  - id: content-8
    heading: What is the Analytics as a Service (AaaS) business model?
  - id: content-12
    heading: Frequently Asked Questions
  - id: content-14
    heading: Conclusion
featured:
  choice: null
  trending: null
related:
  - ai-data-analyst
  - from-4-hours-to-2-minutes-rcm-analytics
faq:
  - q: What are the four types of analytics?
    a: >-
      Descriptive analytics establishes what happened. Diagnostic analytics
      explains why it happened. Predictive analytics estimates what happens
      next. Prescriptive analytics recommends an action. They form a sequence
      rather than a menu, because each stage depends on the one before it being
      unambiguous.
  - q: Which type should a company build first?
    a: >-
      Descriptive, almost always. It establishes agreed definitions of what
      happened, and every later stage inherits those definitions. A predictive
      model trained on an ambiguous revenue figure produces a forecast that
      hides the ambiguity behind a confidence interval, which is worse than
      having no forecast at all.
  - q: What is diagnostic analytics and why is it skipped?
    a: >-
      Diagnostic analytics isolates why something moved, through segmentation
      and comparison. It is routinely skipped because it lacks the novelty of
      prediction, yet it holds most of the practical value. Revenue fell eight
      percent is descriptive; revenue fell because one channel's close rate
      halved is what somebody can act on.
  - q: When is predictive analytics worth building?
    a: >-
      Once your descriptive layer is unambiguous and your diagnostic work has
      identified which drivers matter. Prediction is comparatively cheap to add
      at that point and expensive to retrofit onto contested definitions. Buying
      forecasting capability while three teams still disagree about what a
      customer is produces precise, unreliable output.
  - q: What does prescriptive analytics require?
    a: >-
      All three previous stages, plus a model of which levers actually exist. A
      recommendation is only useful if the organisation can act on it, so
      prescriptive systems need to know constraints such as budget, capacity and
      lead time. Without those, the recommendation is a suggestion nobody can
      implement.
  - q: Do smaller companies need all four types?
    a: >-
      Most do not, and pursuing all four early is a common way to waste a year.
      A small company with a trustworthy descriptive layer and the ability to
      ask diagnostic questions is ahead of a larger one with a forecasting tool
      built on numbers its own teams dispute.
source:
  url: 'https://supaboard.ai/blog/types-of-analytics'
  migratedAt: '2026-07-29'
absorbed:
  - 'https://supaboard.ai/blog/descriptive-analytics-guide'
  - >-
    https://supaboard.ai/blog/predictive-analytics-vs-descriptive-analytics-what-you-need-to-know
internalLinks:
  - ai-data-analyst
  - data-science-vs-data-analytics
  - from-4-hours-to-2-minutes-rcm-analytics
citations:
  - claim: Reference on power bi from Microsoft
    source: Microsoft
    url: 'https://www.microsoft.com/en-us/power-platform/products/power-bi'
  - claim: Predictive analytics estimates what happens next from historical data
    source: IBM
    url: 'https://www.ibm.com/think/topics/predictive-analytics'
  - claim: Descriptive reporting is the foundation of the wider BI discipline
    source: IBM
    url: 'https://www.ibm.com/think/topics/business-intelligence'
pillar: metrics-sql
cluster: analytics-fundamentals
targetQuery: types of analytics
intent: informational
audience: both
funnel: tofu
tldr:
  - >-
    Descriptive, diagnostic, predictive and prescriptive answer four different
    questions.
  - >-
    Build descriptive first: a forecast inherits whatever ambiguity its inputs
    carry.
  - >-
    The diagnostic layer holds most of the business value and is routinely
    skipped.
statsCount: 0
---

<!-- section:content-1 -->

## Introduction: Why Analytics Fails More Often Than It Succeeds

**The four types of business analytics are descriptive (what happened), diagnostic (why it happened), predictive (what is likely to happen next) and prescriptive (what to do about it). Descriptive and predictive analytics differ in direction: one summarises past data, the other uses it to estimate the future. Prescriptive analytics turns that estimate into a recommended action.**

We have seen it countless times: companies spend thousands on dashboards, BI tools, and analytics software, yet still make intuition-based decisions. Teams stare at numbers all day, but the insights rarely translate into action. Why? Because **they’re using the wrong type of analytics for the question at hand**.

Data alone doesn’t make you smarter. Using the right kind of analytics in the right situation does. Some analytics tell you what happened, some explain why, some predict the future, and a few tell you exactly what action to take. Understanding the difference can save millions in wasted effort, lost opportunities, and avoidable mistakes.

<!-- section:content-2 -->

## The Four Types of Analytics: A Practical Framework

Here’s the framework I follow when advising businesses:

1.  **Descriptive Analytics** – _What happened?_  
    See the story your data is already telling.
    
2.  **Diagnostic Analytics** – _Why did it happen?_  
    Dig deeper to find the real cause behind results.
    
3.  **Predictive Analytics** – _What is likely to happen next?_  
    Use past patterns to anticipate the future.
    
4.  **Prescriptive Analytics** – _What should we do about it?_  
    Decide on actions that maximize impact while minimizing risk.
    

![Visual pyramid illustrating the four types of analytics—descriptive, diagnostic, predictive, and prescriptive—with business data insights.](https://supaboard-landing-content.fra1.digitaloceanspaces.com/blog/types-of-analytics/3f27d78e8106e9d1.png?w=768&h=512)

Each builds on the previous, and skipping steps is where most teams fail.

### When to Use Each Type Which Analytics?

**Descriptive Analytics:** When you need clarity on the past.  
_Scenario:_ “I just got the monthly report. Sales are down 10%, but which products or channels caused it?” Descriptive analytics answers that.

**Diagnostic Analytics:** When you need to understand the _why_.  
_Scenario:_ “Conversions dropped after our last email campaign. Why?” This type tells you it wasn’t the campaign, but a broken checkout page.

**Predictive Analytics:** When the future matters.  
_Scenario:_ “I need to stock products for the holiday season. Which will sell and which won’t?” Predictive analytics helps forecast demand so you don’t overstock, or run out.

**Prescriptive Analytics:** When decisions are complex or high-stakes.  
_Scenario:_ “We have 10,000 delivery routes and 50 drivers, what’s the most efficient plan?” Prescriptive analytics gives an optimized answer, factoring constraints like time, traffic, and cost.

<!-- section:content-3 -->

## Descriptive Analytics: Telling the Story of the Past

### **What is Descriptive Analytics?**

Descriptive analytics summarizes historical data and presents it in easy-to-understand formats like reports, charts, and dashboards. Its main goal is to show past performance, highlight trends, and track key metrics so decision-makers can quickly understand what is happening in the business, without technical complexity.

**In simple words:** Descriptive analytics helps enterprise businesses clearly see what has already happened in their operations.

### **How Descriptive Analytics Works?**

1.  Collect data from sales, marketing, or operations.
    
2.  Clean and organize it.
    
3.  Calculate key metrics.
    
4.  Visualize trends with dashboards and reports.
    

**Real Example:**  
A retail chain noticed weekend sales were higher than weekdays. Using this insight, they adjusted staff schedules and ran targeted weekend promotions—improving efficiency and revenue.

**Why Descriptive analytics Matters?**  
Descriptive analytics gives your team a shared understanding. Everyone—from C-suite to operations, sees the same numbers, reducing confusion and aligning efforts.

**Tools & Tips:**

-   **Tools:** Supaboard's [AI dashboard generator](/product/dashboards), [Power BI,](https://www.microsoft.com/en-us/power-platform/products/power-bi) Tableau, Looker
    
-   **Tip:** Focus on meaningful KPIs and avoid dashboard clutter. Automate reports but regularly check data quality.

<!-- section:content-4 -->

## Diagnostic Analytics: Finding the Root Cause

### **What is Diagnostic Analytics?**

Diagnostic analytics looks deeper into data to understand _why_ something happened. It goes beyond surface-level reports and examines relationships, patterns, and behaviors to uncover the real reasons behind performance changes.

In simple words: Diagnostic analytics helps enterprise businesses understand the real cause behind a problem or result.

### **How Diagnostic Analytics Works?**

-   Compare different time periods
    
-   Break data into segments (users, regions, products)
    
-   Analyze patterns and correlations
    
-   Drill down into details to find the root cause
    

**Real Example:**  
A SaaS company saw a spike in churn. Diagnostic analysis revealed it was tied to a pricing change for a small but vocal segment, not overall product dissatisfaction. Fixing this targeted segment prevented larger losses.

**Why diagnostic analytics Matters?**  
Without diagnostic analytics, teams guess, misallocate resources, or fix the wrong problem. It ensures you’re addressing the real cause, not a symptom.

**Tools & Tips:**

-   **Tools:** SQL, **Supaboard's [AI SQL editor](/product/query-builder)** across [12 databases and warehouses](/product/data-connections), Power BI, Excel
    
-   **Tip:** Ask focused questions, validate correlations, and combine insights with domain knowledge.

<!-- section:content-5 -->

## Predictive Analytics: Seeing the Future Before It Happens

### **What is Predictive Analytics?**

Predictive analytics uses past data to estimate what is likely to happen in the future. It identifies patterns and trends, then uses them to forecast possible outcomes. These predictions are not guarantees, but they help businesses prepare better.

In simple words: Predictive analytics helps enterprise businesses prepare for the future before it arrives.

### **How Predictive Analytics Works:**

-   Collect large amounts of historical data
    
-   Identify patterns and trends
    
-   Apply statistical or machine learning models
    
-   Generate future forecasts and probabilities
    

**Real Example:**

An e-commerce company predicted high demand for certain products before the festive season. They stocked early, avoided shortages, and increased sales.

**Why Predictive Analytics Matters?**

Predictive analytics allows businesses to act early instead of reacting late. It reduces uncertainty and supports better planning.**Tools & Tips:**

-   **Tools:** Python, R, AutoML platforms
    
-   **Tip:** Ensure data quality, monitor model accuracy, retrain regularly, and combine AI insights with human judgment.

<!-- section:content-6 -->

## Prescriptive Analytics: Telling You What to Do

### **What is Prescriptive Analytics?**

Prescriptive analytics tells you what action to take after analyzing data and future predictions. Instead of just showing what might happen, it suggests the best option based on your goals, limits, and risks. This helps teams make faster, smarter, and more confident decisions.

In simple words: Prescriptive analytics tells enterprise businesses what they _should do next_.

### **How Prescriptive Analytics Works?**

Prescriptive systems simulate multiple scenarios and evaluate each option using optimization techniques, business rules, and AI-based models. They account for limitations such as budget, time, workforce, and regulations before making recommendations.

**Prescriptive analytics Example:**

A logistics company uses prescriptive analytics to determine the most cost-effective delivery routes. The system evaluates distance, fuel cost, traffic, and deadlines to suggest the best routes

**Why Prescriptive analytics Matters?**

Prescriptive analytics helps organizations make faster, smarter, and more consistent decisions. It reduces human bias, improves efficiency, and enables large-scale decision-making.

### Tools & Tips:

**Tools:** Optimization engines, AI platforms, decision intelligence tools

These systems can evaluate thousands of options in seconds.

**Best Practices:** Start small, test recommendations, keep humans in the loop, and monitor ethical impact.

<!-- section:content-11 -->

## Descriptive or predictive: which should you build first?

Descriptive, almost always — and the companies that skip it are the ones whose predictions nobody trusts.

**Descriptive analytics** establishes what happened. Revenue by segment last quarter, conversion by channel, which SKUs moved. It sounds unambitious next to forecasting, and it is the foundation everything else stands on, for a mechanical reason: a predictive model is trained on historical data, and if your historical revenue figure is ambiguous then your forecast inherits that ambiguity and hides it behind a confidence interval.

The sequence that works:

**1. Descriptive — agree what happened.** The output is not a dashboard, it is a set of definitions that finance, marketing and product all accept. Most of the difficulty here is organisational, not technical.

**2. Diagnostic — understand why.** Segment, compare, isolate. This is where most business value actually sits, and it is routinely skipped in the rush from reporting to prediction. "Revenue fell 8%" is descriptive; "revenue fell because one channel's close rate halved after a pricing change" is what someone can act on.

**3. Predictive — estimate what happens next.** Now worth doing, because the inputs mean something.

**4. Prescriptive — recommend an action.** Requires the previous three plus an understanding of what levers exist.

The common failure is a company buying a forecasting capability while three teams still disagree about what a customer is. The forecast will be precise, delivered on schedule, and built on a definition nobody validated — which is worse than no forecast, because it carries authority the underlying data has not earned.

If you can only do one thing this quarter, make the descriptive layer unambiguous. Prediction is cheap to add later and expensive to retrofit onto contested definitions.

<!-- section:content-13 -->

## Common Mistakes When Using Analytics

### **1\. Using Past Data to Predict the Future**

Many teams think that if something worked before, it will work again. But customer behavior, markets, and trends change. Old data alone cannot tell you what will happen next.

### **2\. Confusing Correlation with Causation**

Just because two things happen together doesn’t mean one caused the other. This mistake leads to wrong conclusions and wrong decisions.

### **3\. Trusting Data Without Understanding Context**

Numbers don’t tell the full story. If you don’t understand the business context behind the data, you can easily misinterpret what it actually means.

### **4\. Collecting Too Much Data, Using Too Little**

Many companies track hundreds of metrics but don’t act on any of them. More data doesn’t mean better decisions clear data does.

### Want to Avoid These Mistakes?

Tools alone don’t fix analytics problems, _clarity_ does. Supaboard is the one AI agent that does the whole analyst job on your own database. It starts where this guide says to start: what happened, and what moved and why.

It answers on live data with the SQL shown, runs the [scheduled reports and alerts](/product/automations) on its own, and learns your definitions from corrections. A thumbs-down becomes a rule. Approved SQL becomes a verified example.

See how [Supaboard's AI Analyst](/product/ask-analysts) shows its working, then [Start Free](https://auth.supaboard.ai/onboard/register) or [Book a 30-minute demo](https://calendly.com/aritra-ewq/supaboard-demo).

### Quick Comparison

| Type | Key Question | Purpose | Real-Life Example |
| --- | --- | --- | --- |
| Descriptive | What happened? | Summarize past performance | Weekend sales trends |
| Diagnostic | Why did it happen? | Identify root cause | Churn spike after pricing change |
| Predictive | What might happen? | Forecast future outcomes | Holiday product demand forecast |
| Prescriptive | What should we do? | Recommend actions | Optimize 10,000 delivery routes |

<!-- section:content-8 -->

### What is the Analytics as a Service (AaaS) business model?

The **Analytics as a Service (AaaS)** business model is a cloud-based solution where businesses access data analytics tools, infrastructure, and expertise through a subscription. It eliminates the need for in-house systems, enabling companies to generate insights, run analytics, and scale operations cost-effectively using third-party platforms.

<!-- section:content-12 -->

## Frequently Asked Questions

### What are the four types of analytics?

Descriptive analytics establishes what happened. Diagnostic analytics explains why it happened. Predictive analytics estimates what happens next. Prescriptive analytics recommends an action. They form a sequence rather than a menu, because each stage depends on the one before it being unambiguous.

### Which type should a company build first?

Descriptive, almost always. It establishes agreed definitions of what happened, and every later stage inherits those definitions. A predictive model trained on an ambiguous revenue figure produces a forecast that hides the ambiguity behind a confidence interval, which is worse than having no forecast at all.

### What is diagnostic analytics and why is it skipped?

Diagnostic analytics isolates why something moved, through segmentation and comparison. It is routinely skipped because it lacks the novelty of prediction, yet it holds most of the practical value. Revenue fell eight percent is descriptive; revenue fell because one channel's close rate halved is what somebody can act on.

### When is predictive analytics worth building?

Once your descriptive layer is unambiguous and your diagnostic work has identified which drivers matter. Prediction is comparatively cheap to add at that point and expensive to retrofit onto contested definitions. Buying forecasting capability while three teams still disagree about what a customer is produces precise, unreliable output.

### What does prescriptive analytics require?

All three previous stages, plus a model of which levers actually exist. A recommendation is only useful if the organisation can act on it, so prescriptive systems need to know constraints such as budget, capacity and lead time. Without those, the recommendation is a suggestion nobody can implement.

### Do smaller companies need all four types?

Most do not, and pursuing all four early is a common way to waste a year. A small company with a trustworthy descriptive layer and the ability to ask diagnostic questions is ahead of a larger one with a forecasting tool built on numbers its own teams dispute.

<!-- section:content-14 -->

## Conclusion

Analytics is more than dashboards or AI tools. Used correctly, it’s a **decision-making engine**.

-   Descriptive shows the past.
    
-   Diagnostic explains the why.
    
-   Predictive anticipates the future.
    
-   Prescriptive tells you the best action.
    

Teams that understand which type to use, and when move faster, avoid costly mistakes, and gain a sustainable competitive edge.
