---
id: reverse-trials
name: Reverse Trials
domain: go-plg
version: 1.0.0
---
# Reverse Trials
**Purpose:** Use reverse trials to increase conversion from freemium — by giving free users temporary access to paid features, creating loss aversion at the moment it ends.
A reverse trial is a freemium innovation: new users get the full paid product experience for a defined period (typically 14-30 days), then default to a limited free tier when it ends. Unlike a traditional trial (paid → free if you don't convert), the reverse trial uses loss aversion to increase conversion.
## Why It Works
Loss aversion is a more powerful motivator than potential gain. Users who've experienced the full paid product and then lose features they've come to rely on feel the loss acutely. Traditional trials motivate with hope ("this could be useful"). Reverse trials motivate with loss aversion ("I don't want to lose this").
## The Implementation
**The transition moment:** When the reverse trial ends, the downgrade should be visible and specific. Not a vague "your trial has ended" — "you've lost access to X, Y, and Z that you used during your trial." Name the specific value being lost.
**The upgrade prompt:** The upgrade prompt during or at the end of the reverse trial should be triggered by actual usage. Users who used X heavily during the trial get a prompt focused on X.
**The free tier design:** The free tier in a reverse trial model needs to be genuinely useful — enough that users who don't convert remain active and potentially convert later, rather than churning entirely.
## When to use
When freemium conversion rates are below 2%. When traditional trial conversion is being tested against freemium.
