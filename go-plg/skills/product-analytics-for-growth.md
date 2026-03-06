---
id: product-analytics-for-growth
name: Product Analytics for Growth
domain: go-plg
version: 1.0.0
---
# Product Analytics for Growth
**Purpose:** Instrument your product to answer the growth questions that matter — without building a data infrastructure that requires a data team to maintain.
Product analytics for growth is different from product analytics for product decisions. The growth questions are: where are users dropping off before activation? Which behaviors predict retention? Which features are used by retained users but not churned users? What actions predict conversion to paid?
## The Instrumentation Priorities
**Event tracking on all activation-critical paths.** Every step between signup and the activation moment should be a tracked event. This is the minimum viable analytics for PLG.
**Feature usage by cohort.** Which features are used in the first week by users who retain vs users who churn? This reveals the features worth highlighting in onboarding.
**Conversion funnel by segment.** Free-to-paid conversion broken down by acquisition channel, user type, and onboarding path. Different segments convert at different rates for different reasons.
## The Tool Choices
Mixpanel or Amplitude for behavioral analytics. Segment as a data router between your product and analytics tools. PostHog if you want self-hosted control. The tool matters less than the instrumentation discipline — an under-instrumented product in a good tool produces less insight than a well-instrumented product in a simpler one.
## When to use
When building the analytics foundation for a new product. When growth experiments are producing inconsistent or unclear results.
