---
id: activation-design
name: Activation Design
domain: go-plg
version: 1.0.0
---
# Activation Design
**Purpose:** Design the path from signup to the moment a user genuinely understands why your product matters — the moment that determines whether they stay.
Activation is not completing an onboarding checklist. It's the moment a user experiences the core value of your product for the first time. Everything before that moment is overhead. Everything after it has a fundamentally different probability of resulting in retention.
## Finding the Activation Moment
The activation moment is specific. Not "they used the product" — the exact action or outcome that correlates most strongly with long-term retention. For Slack it's sending a certain number of messages. For Dropbox it's putting a file in the folder. For Notion it's creating a second page. Find yours by looking at which early actions predict 90-day retention. That's your activation moment.
## The Activation Path Design
Once you know the activation moment, work backwards. What needs to happen for a new user to reach it? What's the minimum number of steps? What's blocking them at each step? The job is to remove everything that doesn't directly lead to activation.
**The friction audit:** Every step in the onboarding path that doesn't move the user toward the activation moment is a candidate for elimination. Forms, verifications, tours, empty states, mandatory setup — each one leaks users.
**The value before friction principle:** Show the product's core value before asking for anything. Users who see what they're signing up for convert better than users who sign up and then find out.
## The Empty State Problem
The worst first experience is a blank product. The user arrives, doesn't know what to do, and leaves. The empty state is a product design problem with growth consequences. Fill it with sample data, templates, or a directed first action that immediately demonstrates value.


## The Product-Led Growth Operating System

### The PLG Funnel (Detailed)
The PLG funnel is not a marketing funnel — it's a product experience:

**Awareness → Signup:** The visitor becomes a user. Friction to minimize: number of form fields (email + password only), social login options, no credit card required. Benchmark: 20-40% of landing page visitors should reach signup page. 50-70% of signup page visitors should complete signup. If below these, the landing page isn't compelling or the signup has too much friction.

**Signup → Activation:** The new user experiences core value. This is the most important transition in PLG — and the one most companies botch. Activation is NOT "completed onboarding." Activation is "experienced the product's core value for the first time."

For Slack: sent a message and got a reply. For Dropbox: uploaded a file and accessed it from another device. For Figma: created a design and shared it with a collaborator. For Canva: created a design and downloaded or shared it.

**How to find your activation metric:** Pull cohort data. Segment users by retained (still active at D30) vs churned (gone by D30). Compare their first-week behavior. What actions did retained users take that churned users didn't? That action — or combination of actions — is your activation event. Common pattern: there's one action that, when completed within the first 3-7 days, predicts 60%+ D30 retention. That's your activation metric.

**Activation → Engagement:** The activated user develops a habit. The product must deliver recurring value — not just one-time value. Daily/weekly engagement depends on the product's natural frequency. A project management tool is daily. A tax preparation tool is annual. Design your engagement loop around the natural frequency, not an artificial one.

**Engagement → Monetization:** The engaged user hits a limit that makes paying worthwhile. The free-to-paid trigger should feel natural, not punitive. Good: "You've used 5GB of your 5GB free storage — upgrade for unlimited." Bad: "Your trial has expired. Pay now or lose everything." The trigger should arrive AFTER the user has experienced enough value to justify the price.

**Monetization → Expansion:** The paying user's usage grows, triggering upsells. Seat-based expansion (team grows), usage-based expansion (consumption increases), or feature-based expansion (needs advanced capabilities). The best expansion revenue feels like the product is growing WITH the customer, not extracting more FROM them.

### The Activation Acceleration Playbook
Getting users to activation faster is the single highest-ROI investment in PLG:

**Tactic 1 — Pre-populate the product.** Don't show an empty state. Pre-load sample data, templates, or example projects that demonstrate the product's value. Notion does this with starter templates. Figma does this with example files. Canva does this with design templates. The user sees value before they create anything.

**Tactic 2 — Reduce time-to-first-action.** Count the clicks/steps between signup and first meaningful action. Then cut it in half. If creating a project requires: name the project → invite team → set permissions → add first task → assign it, ask whether the user needs to do ALL of that before getting value. Maybe they just need: create project → add first task. Everything else can come later.

**Tactic 3 — Contextual onboarding, not sequential.** Don't tour every feature. Teach features at the moment the user needs them. When the user clicks "Share" for the first time, show how sharing works. When they create their 10th item, show organization features. Contextual education converts 3-5x better than sequential tours because the user has the problem in mind when the solution is offered.

**Tactic 4 — Activation email sequence.** Day 0: Welcome + single CTA to complete one specific action. Day 1: Did they complete it? If yes: "Nice work, here's what to try next." If no: "Here's why [action] matters and how to do it." Day 3: Social proof — "Here's how [similar company] uses [product] to [outcome]." Day 7: Activation checkpoint — "You've done X but haven't tried Y. Here's why Y matters."

### Case Study: How Figma's PLG Destroyed Adobe's Moat
Figma grew from $0 to $700M ARR (at acquisition) entirely through PLG. The mechanics: (1) Browser-based = zero installation friction. (2) Free tier generous enough for real work (3 projects, unlimited viewers). (3) Collaboration was the activation event AND the viral mechanism — every shared file is a Figma ad to non-Figma users. (4) The multiplayer cursor was the feature that created word-of-mouth — it was visually remarkable and screenshot-worthy. (5) No sales team until $30M ARR — the product did the selling. The lesson: PLG works best when the product's core mechanic IS the distribution mechanic. Figma's collaboration feature simultaneously delivered user value AND spread the product to new users.




### The Free-to-Paid Conversion Architecture
The most critical transition in PLG:

**The value gap design:** The free tier should be generous enough for real use (users must experience genuine value) but constrained enough that growing users naturally hit limits. The limit should feel like a natural boundary, not an artificial wall.

**Good limits (feel natural):** Storage (you've used all your space), seats (your team has outgrown the plan), usage (you've processed your monthly allotment), features tied to scale (advanced analytics for larger accounts).

**Bad limits (feel punitive):** Time trials (value disappears after 14 days regardless of usage), feature crippling (the free version is annoyingly limited), nagware (constant upgrade prompts that degrade the experience).

**The conversion trigger:** The moment a user hits a limit, the upgrade path must be: immediately visible, clearly priced, instantly activatable, and explicitly tied to the value they've already experienced. "You've created 3 projects and collaborated with 5 team members. Upgrade to Pro for unlimited projects and team members — $12/month."

### The Product Qualified Lead (PQL) System
In PLG, PQLs replace MQLs:

**Defining a PQL:** A PQL is a user who has: (1) reached the activation milestone, (2) demonstrated behavior that predicts conversion (usage frequency, feature breadth, team invitation), and (3) fits the ICP profile (company size, industry, role).

**The scoring model:** Assign points for behaviors: signed up (5), activated (20), invited a teammate (15), used 3+ features (10), logged in 5+ days in first 2 weeks (15), company has 50+ employees (10), user is decision-maker role (10). Threshold for PQL: 50+ points. Above threshold → automatically routed to sales for outreach.

**The handoff:** When a PQL enters the sales queue, the rep receives: the user's name, company, role, every product action they've taken, how long they've been active, and what plan they're on. The sales conversation starts with "I noticed your team has been using [product] for [use case] — I'd love to help you get even more value" — not a cold pitch.

### The Self-Serve to Sales-Assist Bridge
PLG companies eventually need sales. The bridge:

**$0-$5M ARR:** Pure self-serve. No sales team. All conversion happens inside the product. Investment: product, onboarding, activation.

**$5M-$20M ARR:** Add sales-assist. 2-5 reps who work inbound PQLs. They don't cold call — they respond to product signals. They help users who are already engaged to upgrade and expand.

**$20M-$50M ARR:** Structured sales team. SDRs qualifying PQLs. AEs running demos and negotiations. CS managing onboarding and expansion. But the foundation is still PLG — the product does the heavy lifting for <$10K deals, sales handles >$10K deals.

**$50M+ ARR:** Full GTM motion. PLG for self-serve + SMB. Sales-led for mid-market + enterprise. The two motions coexist — the product generates the demand, sales captures the larger opportunities.

### The Onboarding Measurement System
Track these 5 metrics to measure onboarding effectiveness:

1. **Time to first value (TTFV):** Minutes from signup to activation event. Lower is better. Best-in-class: <10 minutes. Target: cut current TTFV by 50% every quarter.

2. **Onboarding completion rate:** % of new users who complete the full onboarding sequence. Benchmark: 40-60% is typical. >70% is excellent. Drop-off by step reveals where the experience breaks.

3. **D1 retention:** % of new users who return on Day 1 after signup. This measures whether the first experience was compelling enough to bring them back. Benchmark: 40-60% for SaaS.

4. **D7 activation rate:** % of new users who reach the activation event within 7 days. This is the leading indicator for long-term retention. Benchmark: 20-40% for SaaS.

5. **Time to second value:** How long until the user experiences value a second time. The first value creates interest. The second value creates habit. If users activate but don't return, the product delivers one-time value but not recurring value.




### The PLG Metrics Stack
The essential metrics for every PLG company:

**Acquisition:** Unique visitors → Signups → Signup conversion rate. Track by source (organic, paid, referral, direct). If signup rate is <20% on the main landing page, the page needs work. If it's >40%, you're doing well.

**Activation:** Signups → Activated users → Activation rate. Define activation precisely (the behavior that predicts D30 retention). Track time-to-activation. If median time-to-activation exceeds 7 days, the onboarding needs simplification.

**Engagement:** DAU/WAU/MAU ratios. DAU/MAU > 50% = daily habit product (messaging, project management). DAU/MAU 20-50% = regular use product (analytics, design). DAU/MAU < 20% = periodic use product (tax prep, hiring).

**Monetization:** Free → Paid conversion rate, ARPU, expansion rate. Free-to-paid conversion: 2-5% is typical for freemium, 15-25% for free trial. If below these benchmarks, the free tier is too generous or the paid tier isn't compelling enough.

**Virality:** Invitations per user, viral coefficient (K), organic signup share. If >40% of new signups come from organic/referral sources, the product has genuine word-of-mouth.

### Case Study: How Calendly Grew to $100M ARR Through Pure PLG
Calendly is the purest PLG example: every time a user schedules a meeting, the recipient sees Calendly in action. The viral loop: User sends a Calendly link → Recipient sees how easy scheduling is → Recipient signs up → Recipient sends their own Calendly links → Loop repeats. The K-factor was estimated at 0.6-0.8 (each user brought 0.6-0.8 new users). No sales team until well past $50M ARR. No paid marketing. The product's core functionality IS the distribution mechanism. The lesson: the ideal PLG product is one where using the product automatically exposes it to non-users in a context that demonstrates its value.





### The Feature Gating Strategy
How to decide what's free and what's paid:

**The principle:** Free features should: (1) deliver core value (so users experience the product's worth), (2) create engagement habits (so users return regularly), and (3) generate viral exposure (so usage naturally involves non-users). Paid features should: (1) deliver premium value that scales with usage, (2) serve power users and teams rather than individuals, and (3) align with the buyer's willingness to pay.

**The common models:**
- **Feature-based:** Core features free, advanced features paid. Works for: products with clear feature tiers (e.g., Figma: design free, design system paid).
- **Usage-based:** Core usage free, high usage paid. Works for: products where usage scales with value (e.g., Zapier: 5 zaps free, unlimited paid).
- **Seat-based:** Individual free, team/collaboration paid. Works for: products where teams derive more value than individuals (e.g., Slack: free for small teams, paid for larger teams with admin features).
- **Hybrid:** Combination of feature + usage + seat gates. Most mature PLG companies end up here.

**The testing approach:** Start generous. It's easier to add limits later than to remove them. Launch with a free tier that's genuinely useful for 80% of individual users. Observe which users organically upgrade (they're hitting real limits) vs which users never upgrade (the free tier satisfies their needs entirely). Adjust the gates based on actual behavior, not theory.




### The PLG Pricing Page Conversion Playbook
The pricing page is the highest-leverage page in PLG:

**Structure that converts:** Lead with the value proposition, not the price. Show 2-3 tiers (more creates decision paralysis). Highlight the recommended tier visually. Include a feature comparison table below the tiers. Add social proof near the CTA (customer count, logos, testimonial). Address the #1 objection inline ("Cancel anytime," "No credit card required," "Free forever for individuals").

**The free tier placement:** Show the free tier alongside paid tiers, not on a separate page. Seeing free and paid side-by-side helps users self-select and see what they'd gain by upgrading. If the free tier is hidden, users who'd upgrade never see the comparison.

**Annual vs monthly:** Default to annual (higher LTV) but show monthly prominently (reduces perceived commitment). The discount for annual should be 15-20% — enough to motivate but not so much that it devalues the monthly price.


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
When activation rate is below 30%. When analyzing cohort retention and finding early dropoff. When designing onboarding for a new product.
