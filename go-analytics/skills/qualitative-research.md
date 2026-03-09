---
id: qualitative-research
name: Qualitative Research for Growth
domain: go-analytics
version: 1.0.0
---
# Qualitative Research for Growth
**Purpose:** Using user interviews and qualitative research to explain what quantitative data can only describe.
## The Core Framework
Growth analytics is about answering actionable questions, not producing comprehensive reports. The question before every analysis: what decision will this inform? If there's no clear decision, there's no clear analysis.
## The Analytical Hierarchy
**Leading indicators** (predict future growth): activation rate, engagement depth, referral rate.
**Lagging indicators** (confirm past growth): revenue, NRR, paid conversion rate.
**Health indicators** (signal problems early): churn rate, support ticket volume, NPS.
Track all three. Act primarily on leading indicators — they're the most actionable.
## The Rigor Standard
Growth analytics needs enough rigor to be trustworthy, not enough rigor to be academic. An analysis that's 80% accurate and available tomorrow is better than one that's 95% accurate and available in three weeks.


## The Growth Analytics Operating System

### The Metric Hierarchy Framework
Every growth team drowns in metrics. The hierarchy prevents that:

**Level 1 — North Star Metric (1 metric).** The single metric that best captures the value your product delivers to customers. For Slack: daily active teams sending 2,000+ messages. For Airbnb: nights booked. For Spotify: time spent listening. The North Star is not revenue — it's the upstream behavior that drives revenue. Choose wrong and you optimize for the wrong thing for months.

**How to identify your North Star:** It must reflect customer value (not just business value). It must be leadable (your team can influence it). It must be measurable (weekly cadence minimum). It must predict revenue (correlation to long-term revenue >0.7). Test candidates by asking: "If this metric doubled, would the business obviously be healthier?" If the answer is ambiguous, it's not the North Star.

**Level 2 — Input Metrics (3-5 metrics).** The levers that drive the North Star. If the North Star is "weekly active projects" then inputs might be: new signups, activation rate (% who create first project within 7 days), D7 retention, and reactivation rate. These are what teams actually optimize day-to-day. Every experiment should move at least one input metric.

**Level 3 — Health Metrics (4-6 metrics).** Guardrails that ensure you're not gaming the inputs. Revenue per customer (are you attracting valuable users or just any users?). NPS or CSAT (are users actually satisfied?). Support ticket volume (are you creating problems?). Load time / error rate (is the product stable?). Health metrics don't get optimized directly — they get monitored for degradation.

**Level 4 — Diagnostic Metrics (10-20 metrics).** Deep-dive metrics used to investigate problems. Funnel step conversion rates, feature usage breakdown, segment-level retention, channel-specific CAC. These live in dashboards, not in weekly reviews. Pull them when something at Level 2 or 3 changes unexpectedly.

### The Experimentation Rigor Ladder
Not every experiment needs the same rigor. Match rigor to the risk:

**Tier 1 — Ship and observe (1-2 days).** For low-risk, easily reversible changes. Example: copy change on a tooltip, icon swap, minor layout adjustment. Ship it, watch for regression in health metrics, move on. No formal hypothesis needed. No statistical significance required. Just don't break anything.

**Tier 2 — Quick A/B test (1-2 weeks).** For medium-risk changes to high-traffic surfaces. Example: headline on pricing page, CTA color and copy, onboarding step order. Run a 50/50 split for 1-2 weeks. Minimum sample: 1,000 conversions per variant (not visitors — conversions). Calculate significance at 95% confidence. If results are ambiguous after 2 weeks, the effect size is too small to matter — ship whichever you prefer and move on.

**Tier 3 — Full experiment (2-4 weeks).** For high-risk changes to critical flows. Example: new checkout flow, pricing change, major onboarding redesign. Full hypothesis document: "We believe [change] will increase [metric] by [amount] because [reasoning]." Pre-registered success criteria. 95% confidence, 80% power. Segment analysis post-experiment (did it help all segments or just one?). Document learnings regardless of outcome.

**Tier 4 — Holdout test (1-3 months).** For measuring the cumulative impact of multiple changes. Hold back 5-10% of users from receiving new features for a quarter. Compare the holdout group to the main population. This measures whether your collective experiments are actually moving the needle or just creating churn between variants.

### Case Study: How Spotify Built Their Experimentation Culture
Spotify runs 500+ experiments simultaneously across 600M+ users. Their system works because: (1) Every experiment has a single owner who writes the hypothesis, monitors results, and makes the ship/kill decision. No committee reviews. (2) Experiments auto-close after a pre-defined period — no zombie tests running for 6 months. (3) All experiment results (including failures) are published internally in a searchable database. New team members read past experiments before designing new ones. (4) The "Experimentation Platform" team builds shared infrastructure so product teams focus on hypotheses, not statistics. The lesson: experimentation at scale requires infrastructure investment, cultural commitment, and institutional memory.

### The Attribution Reality Check
Attribution models are useful fictions. No model perfectly captures how customers make decisions. The practical approach:

**Last-touch attribution** is simple and actionable but overvalues bottom-of-funnel channels (paid search, retargeting) and undervalues top-of-funnel (content, brand, community).

**First-touch attribution** is the opposite bias — overvalues awareness channels and undervalues conversion channels.

**Multi-touch attribution (MTA)** distributes credit across touchpoints but requires significant data infrastructure and still involves arbitrary weighting decisions.

**The practical solution:** Use last-touch for tactical decisions (which ad to scale this week) and incrementality testing for strategic decisions (should we invest in content or paid?). Incrementality testing: turn off a channel completely for a segment and measure the actual impact on conversions. If you turn off branded search and 80% of those conversions still happen organically, branded search isn't as valuable as last-touch attribution suggests.




### The Growth Accounting Framework
Decompose growth into its component parts to understand what's actually happening:

**New users** (first-time active users this period) + **Resurrected users** (previously churned users who returned) - **Churned users** (active last period, inactive this period) = **Net growth in active users.**

This equation reveals the truth that top-line growth often hides. A product adding 10,000 new users per month looks healthy. But if it's also losing 9,500 and resurrecting 1,000, net growth is only 1,500 — and the churn problem is severe. Growth accounting forces you to see all three flows simultaneously.

**How to use it:** Run growth accounting monthly. If churn exceeds new + resurrected, you're shrinking regardless of what acquisition metrics show. If resurrection is growing, your win-back efforts are working. If new is growing but net isn't keeping pace, your retention problem is growing faster than your acquisition.

### The Cohort Analysis Masterclass
Cohort analysis is the single most important analytical technique in growth. Here's how to do it properly:

**Step 1 — Define the cohort.** Usually by signup week or signup month. But behavioral cohorts are often more revealing: users who activated in week 1 vs week 2, users who came from paid vs organic, users on the free plan vs trial.

**Step 2 — Choose the metric.** Retention rate (% still active), engagement depth (actions per active user), or revenue (ARPU per cohort). Track the same metric across all cohorts for comparison.

**Step 3 — Read the chart.**
- **Are newer cohorts better or worse than older cohorts?** Better = product improvements are working. Worse = you're attracting lower-quality users (common when scaling paid acquisition).
- **Where does each cohort flatten?** The flattening point is your "core retained" segment. If it's flattening at 40% at D30, your product retains 40% of users long-term.
- **Are there inflection points?** A sudden drop at day 3 suggests an onboarding failure. A drop at day 30 suggests the product doesn't deliver enough recurring value.

**Step 4 — Act on the findings.** The cohort chart tells you WHERE the problem is (which day, which cohort, which segment). It doesn't tell you WHY. Combine with qualitative research: interview users who churned at the inflection point. The quantitative tells you where to look. The qualitative tells you what to fix.

### The Dashboard Design for Growth Teams
Most growth dashboards are useless — they show everything and highlight nothing. The effective dashboard:

**Row 1 (the answer row):** North Star metric, this week vs last week vs same week last year. One number. One trend. Green if up. Red if down. The executive should understand company health in 3 seconds from this row alone.

**Row 2 (the why row):** Input metrics that explain changes in the North Star. If the North Star dropped, which input metric drove the decline? New signups down? Activation rate down? Retention down? This row answers "why did the number change?"

**Row 3 (the how row):** Experiment results and channel performance. What experiments are running? What channels are working? This row answers "what are we doing about it?"

**Row 4 (the health row):** Guardrail metrics. Revenue, NPS, support tickets, error rates. This row answers "are we breaking anything while growing?"

Everything else goes in secondary dashboards accessible by click-through. The primary dashboard is 4 rows. If it requires scrolling, it has too much information.

### The Incrementality Testing Method
The gold standard for measuring whether a growth tactic actually works:

**Step 1 — Identify the channel or tactic to test.** Example: "Do our Facebook retargeting ads actually drive incremental conversions, or are those users going to convert anyway?"

**Step 2 — Create a holdout group.** Randomly assign 10-20% of eligible users to a holdout that does NOT see the ads. The remaining 80-90% gets the normal experience.

**Step 3 — Measure the difference.** Conversion rate of the exposed group vs the holdout group. The difference is the incremental impact. If the exposed group converts at 5% and the holdout at 4.2%, the true incremental impact of the ads is 0.8 percentage points — not 5%.

**Step 4 — Calculate true ROI.** ROI based on incremental conversions, not total conversions attributed to the channel. Many channels look profitable under attribution but unprofitable under incrementality because most of those conversions would have happened anyway.

This method frequently reveals that branded search, retargeting, and email are less incremental than attribution models suggest, while content, community, and brand are more incremental. The insights reshape budget allocation.




### The Metric Anti-Patterns
Mistakes that waste months of analytical effort:

**Vanity metrics obsession.** Pageviews, total signups, social followers — these feel good but don't inform decisions. Always ask: "If this metric changes, what do we DO differently?" If the answer isn't clear, the metric is vanity.

**Metric overload.** Tracking 50 metrics means nobody watches any of them. The growth team should have 5-7 metrics they check weekly and 3 they check daily. Everything else is diagnostic — checked only when investigating a change.

**Metric manipulation.** When a metric becomes a target, it ceases to be a good metric (Goodhart's Law). If you reward activation rate, people will game the activation definition. Define metrics that resist gaming: prefer outcomes (retention, revenue) over intermediate steps (signups, clicks).

**False precision.** Reporting "conversion rate improved from 3.247% to 3.312%" when the confidence interval is ±0.5%. Growth analytics needs enough precision to make decisions, not enough to write academic papers. Report with appropriate significant figures and always include confidence.

**Confusing correlation with causation.** Users who complete onboarding retain better. But forcing users through onboarding doesn't improve retention — it just selects for motivated users. Always test causally (A/B test the intervention) rather than relying on correlational analysis.

### Case Study: How Amplitude Built an Analytics Product by Using Analytics
Amplitude (analytics platform) used their own product to identify their activation metric: users who created 3+ charts in the first 7 days retained at 80%+. They restructured their entire onboarding to get users to 3 charts faster: pre-built templates, sample data, guided chart creation. The result: activation rate improved 25% in one quarter, which translated to a 15% improvement in D90 retention and ~$20M in additional ARR from improved cohort retention over 2 years. The meta-lesson: the analytics product used analytics to optimize its own growth, proving the value proposition in the most direct way possible.





### The Data Quality Checklist
Before trusting any analysis, verify:

1. **Is the tracking implemented correctly?** Check that events fire on the right actions, with the right properties, at the right time. A/B test results are meaningless if the tracking is broken on one variant. Run a smoke test on every new tracking event: manually trigger the event and verify it appears in the analytics tool within 5 minutes.

2. **Is the data complete?** Check for missing data: are there days with zero events (tracking outage)? Are there user segments with no data (tracking not implemented on mobile)? Missing data creates misleading denominators that bias every metric calculated from that dataset.

3. **Is the data deduplicated?** Double-counted events inflate metrics. Common causes: retry logic sending duplicate events, client-side tracking firing twice on page reload, server-side and client-side tracking overlapping. Verify event counts against source-of-truth systems (payment processor for revenue, authentication system for signups).

4. **Are the definitions consistent?** "Active user" means different things to different teams. Define every metric in a shared glossary. An "active user" is a user who [specific action] within [specific timeframe]. No ambiguity. No interpretation. One definition used by everyone.

5. **Is the sample representative?** If your A/B test only ran on desktop users, the results don't apply to mobile users. If your cohort analysis only includes users from the US, the findings don't generalize globally. Always state the population the analysis applies to and the populations it doesn't.


## The Growth Practitioner's Operating System

### Mental Models for Growth Thinking

**The Leaky Bucket Model.** Acquisition fills the bucket. Churn is the hole. Most startups focus on pouring more water (acquisition) instead of plugging the hole (retention). The math: if you have 5% monthly churn, you lose 46% of your customers per year. Even if you double acquisition, you're running to stand still. Fix retention first. Always.

**The Compounding Machine Model.** Growth investments fall into two categories: linear (each dollar of input produces a fixed output — paid ads, outbound) and compounding (each dollar of input produces increasing output over time — SEO, community, product improvements, brand). The compounding investments feel slow initially but dominate long-term. A content library that generates 100K organic visits per month is worth more than $1M/year in paid spend — and it's growing while paid spend just maintains.

**The Constraint Model (Theory of Constraints).** At any given time, growth is limited by one bottleneck. The bottleneck changes as you grow: first it's product-market fit, then activation, then acquisition, then retention, then expansion. Identify the current constraint. Invest all marginal effort there. Ignore everything else until the constraint is resolved. Spreading effort across all areas simultaneously means none improves meaningfully.

**The Sequencing Model.** Growth tactics have a natural sequence. Retention before acquisition (don't pour users into a leaky product). Activation before retention (users must experience value before they can be retained). Product-market fit before activation (if the product doesn't solve a real problem, no onboarding flow saves it). Companies that skip steps waste 6-18 months working on the wrong problem.

**The Feedback Loop Model.** Every growth system is a feedback loop: input → action → outcome → learning → improved input. Fast loops beat slow loops. A team that runs 10 experiments per month learns 10x faster than a team that runs 1. Speed of learning IS the competitive advantage. Invest in infrastructure that accelerates the loop: faster deployment, automated measurement, streamlined experiment design.

### The Growth Team Operating Cadence

**Daily (15 min):** Check the dashboard. North Star metric, input metrics, active experiment status. Any anomalies flagged for investigation. No meeting needed — async check-in on Slack.

**Weekly (60 min):** Growth team meeting. Review: experiment results from last week, experiments launching this week, any metric changes requiring investigation. Format: each experiment owner presents in 5 minutes — hypothesis, result, decision (ship/kill/iterate), learning. The meeting should produce 2-3 concrete decisions per week.

**Monthly (90 min):** Growth review with leadership. Metrics: North Star trend, input metric trends, experiment velocity (how many experiments run), experiment win rate (% that produced positive results), impact attribution (how much of this month's growth came from experiments vs organic). Strategy check: are we working on the right constraint?

**Quarterly (half day):** Growth strategy review. Are the growth inputs still the right ones? Has the constraint shifted? What experiments produced the biggest learnings? What should we stop doing? What new channels or tactics should we test? Update the growth model with actual data.

### The Growth Experiment Document Template
Every experiment gets this one-page document:

**Hypothesis:** "We believe [change] will improve [metric] by [amount] because [reasoning]."

**Metric:** The specific metric being measured, with current baseline and target improvement.

**Design:** What changes. Control vs variant description. Sample size required (use a power calculator). Expected duration.

**Results:** Metric outcome. Statistical confidence. Segment breakdowns. Unexpected observations.

**Decision:** Ship / Kill / Iterate. Reasoning for the decision.

**Learning:** What did we learn that applies beyond this specific experiment? Add to the team's knowledge base.

The document serves three purposes: it forces clear thinking before the experiment, it creates an institutional record, and it makes experiment review meetings efficient (read the doc before the meeting, discuss decisions during the meeting).

### The 10 Rules of Growth

1. **Retention is the foundation.** No growth tactic compensates for a product people don't stick with.
2. **Measure what matters.** Track 5-7 metrics. Check them weekly. Act on changes within 48 hours.
3. **Experiment velocity wins.** The team that runs more experiments learns faster and grows faster.
4. **One channel at a time.** Master one channel before adding a second. Two mediocre channels underperform one excellent channel.
5. **Compounding beats linear.** Invest in assets that grow in value over time: content, community, product quality, brand.
6. **Fix the constraint.** Identify the single biggest bottleneck and focus all marginal effort there.
7. **Sequence matters.** PMF → Activation → Retention → Acquisition → Expansion → Optimization.
8. **The product IS the growth.** The best growth lever is a product that users love and tell others about.
9. **Simple models beat complex models.** A spreadsheet that predicts growth within 20% is more useful than an ML model that predicts within 5% but nobody understands.
10. **Speed beats perfection.** Ship the experiment. Learn from the result. Iterate. An imperfect experiment running today beats a perfect experiment planned for next quarter.


## When to use
When making significant growth investment decisions. When growth rate has changed and the cause is unclear.
