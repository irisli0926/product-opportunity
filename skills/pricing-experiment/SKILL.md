---
name: pricing-experiment
description: Choose a first price or package, change a paywall or subscription, or evaluate a pricing test. Draft a concrete offer, compare buying behavior and estimate what the change earns after refunds, switching and delivery costs.
license: MIT
---

# Pricing review

Start with the decision the builder faces. A first quote needs a buyer and credible terms. A rollout needs evidence about what changes across the whole business. Use only the parts that affect the decision.

## Find the purchase that could change

Take one recent job. What capability and volume did it need, how often does it recur, and who can authorize payment? Check actual alternatives including existing entitlements, free workarounds and doing nothing. A one-off job can require advanced features. A frequent user may already have access through work.

Identify what the buyer could already do, including canceling renewal or buying again. Trace value received, limits hit, offer seen, intent, purchase and use separately. Match people across records before claiming blocked users would pay. Check whether retries consumed the allowance before the user got a usable result.

## If the builder needs a price

Give buyer-facing terms they could show today. State the result or allowance, billing unit, amount and currency, term, renewal or expiry, and what happens at the limit. Explain who should stick with the existing option. For a migration, specify which customers and commitments would be affected.

- Compare the bill for a realistic light and heavy job, including bursts, overages or unused credits. Find where the preferred plan flips. Check that the buyer can predict the bill and that serving a demanding job is viable.
- Use actual alternatives, past purchases or the value of avoided work to anchor a test price. Show what remains from one sale after costs. Verify relevant plan terms when possible. Estimate variable cost including retries, payment fees and support. With a fractional fee f and other variable cost c per sale, a zero-contribution price is c / (1 − f). State assumptions. A floor or competitor price cannot establish willingness to pay.
- When evidence is thin, label the amount a trial quote and give its rationale. If even the unit or currency is unresolved, give a conditional quote or ask for the decisive input. For low traffic, prepare a transparent paid pilot. Record eligible offers, acceptances, payments, delivery cost and reasons for declining. A few sales can answer feasibility questions without identifying an optimal price.

## If the builder is changing an offer

Match the comparison to the question. To **add** a pass, keep today's choices in both arms and add the pass in one. To **replace** a plan, compare old and new menus. To isolate renewal terms, hold price, allowances, placement and other terms constant. A menu test alone cannot explain buyer motives.

Define eligibility, stable assignment unit, exposure, observation window, primary metric and decision rule before interpreting results. If the change affects who reaches or loads the offer, compare all eligible assigned units in each arm. Use all unique viewers when assignment happens at a common paywall trigger. Include nonbuyers. Check allocation, exposure logging, follow-up maturity and uncertainty before recommending a rollout.

Over the same window in each arm, compute what the data allow.

- Net receipts = collections across all plans and renewals less refunds and applicable adjustments.
- Contribution per unit = (net receipts − associated variable costs) / eligible units. Show receipts per unit separately. Count each fee once.
- Rollout impact ≈ difference in contribution per unit × comparable future units − incremental fixed cost. Show a break-even condition if renewal or service cost could reverse the result.

Compare new purchases with displaced short stays and lost renewals. Arm totals already reflect switching within the window. Avoid subtracting it twice or assigning individual buyers a hypothetical alternative. Flag any later effects still unobserved.

Recommend what to quote, test, keep or stop. State what would change the decision, including a customer guardrail such as surprise bills or refund requests. Keep draft offers and test designs separate from authorized outreach, live changes and charges.
