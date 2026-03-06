---
id: usage-based-pricing
name: Usage-Based Pricing
domain: go-plg
version: 1.0.0
---
# Usage-Based Pricing
**Purpose:** Design usage-based pricing that aligns your revenue with customer value — creating natural expansion revenue as customers succeed.
Usage-based pricing (UBP) is the pricing model most aligned with PLG. Revenue grows as customers use the product more, which happens when they're succeeding. Customers who get more value pay more. Customers who get less value pay less. The alignment between price and value reduces churn and creates natural expansion.
## The UBP Design Dimensions
**What to meter:** The metric you charge by should correlate directly with value delivered. Data stored (Snowflake). API calls made (Twilio, Stripe). Active users (many SaaS tools). Messages sent (Intercom). The wrong metric creates perverse incentives — customers minimize usage to control costs, which means they're getting less value.
**The floor:** Most UBP models have a floor (minimum monthly commitment) that provides revenue predictability. Pure pay-as-you-go creates volatile revenue that's hard to operate against.
**The ceiling:** Committed contracts with usage overages are common in enterprise UBP. The customer commits to a baseline, pays for overages. Predictability for both parties.
## The UBP Economics
Model revenue scenarios carefully before launching UBP. Customers who use your product less than expected generate less revenue. High-usage customers may generate more than expected. The distribution of usage across your customer base determines whether UBP economics are better or worse than seat-based pricing.
## When to use
When designing pricing for a new product. When seat-based pricing is misaligned with customer value (e.g., customers pay for seats they don't use).
