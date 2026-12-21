---
name: pricing-experiment
description: Evaluate a product's pricing, packaging, paywall, subscription, usage allowance, or one-time offer and design a measurable test of actual buying behavior and incremental business value. Use when deciding whether to launch, add, replace, or change a paid option.
license: MIT
---

# Pricing experiment

Help the builder decide which paid offer to test and how to assess its value using real choices and economics.

## Find the unmet buying condition

Compare the proposed offer with the current offer, existing entitlements, and the user's credible free or paid alternatives. Use observed tasks to distinguish necessary capability and complexity from frequency and duration of demand. Consider budget, payer, access, and willingness to pay separately. One person may move between demand patterns over time.

Trace a real purchase occasion through experiencing value, reaching a price or usage constraint, seeing the offer, accepting or leaving, and consuming the purchased service. Inspect the actual offer conditions when available. A complaint or blocked task establishes a possible need; stated willingness provides a hypothesis; completed purchases establish behavior under an offer. With participant-level records, cross-check whether those encountering the constraint are also the ones expressing purchase intent.

## Align the comparison with the decision

Name the smallest meaningful difference from the existing options. For an additional offer (e.g., a time-limited pass alongside a subscription), compare today's choices with today's choices plus the new offer. This estimates the incremental effect of the choice set. For a mechanism question (e.g., whether renewal terms influence purchase), compare matched offers differing in the intended condition. Identify any bundled differences and avoid attributing the effect to one feature when several conditions changed.

For an early product with little traffic, a transparent real offer or bounded paid pilot may be more informative than an elaborate A/B design. Seek appropriate authorization before sending offers, changing live plans or taking payments.

## Measure business and user outcomes

Consider incremental buyers, customers switching from an existing option, lost renewals or purchases, refunds, usage, and fulfillment/support costs. Specify the relevant eligible or exposed population, equivalent observation window, and assignment unit ahead of time. Include non-buyers in the revenue denominator.

For matched groups over a common window:

- Net revenue per exposed user = (collected revenue less refunds and defined revenue adjustments) / exposed users.
- Contribution per exposed user = (net revenue less associated variable service and acquisition costs) / exposed users.
- Incremental contribution per exposure = treatment contribution per exposed user minus control contribution per exposed user. To estimate the total decision impact, multiply by the relevant incremental deployment population and subtract additional fixed implementation costs, accounting for differing segments and reach.

Choose a window that captures the renewals and costs material to the decision. Make accounting conventions explicit. Compare experience and guardrail outcomes, such as unexpected renewal, refund, successful use, and support load. Use a sensitivity or break-even calculation where inputs can be bounded; identify unknown conversion, cost or renewal parameters instead of filling gaps with unsupported forecasts.

For controlled experiments, specify eligibility, assignment, exposure measurement, sample or decision threshold justified by the available traffic, and stopping or extension conditions. Small-sample observations can inform further tests, especially when the economics are uncertain.

## Deliver the decision and offer

Present the chosen buyer and buying occasion, difference from current choices, evidence and missing inputs, exact comparison and primary success measure. State how the result would change the offer or launch decision. If the strongest current offer already meets the need, consider retaining it and testing the unresolved condition first.
