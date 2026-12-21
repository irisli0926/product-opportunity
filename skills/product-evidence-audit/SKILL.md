---
name: product-evidence-audit
description: Check whether a product claim or recommendation survives inspection of the original survey, interviews, event data, chart or market estimate. Recompute decisive figures, resolve conflicting versions and supply corrected wording for the decision.
license: MIT
---

# Evidence audit

Start with the claim that could change an action. Quote it or identify the exact chart, cell or passage. Split it into independently checkable parts. “Happy testers still churned because of price” needs evidence of overlap, subsequent behavior and a reason. Each can have a different verdict.

## Reconstruct the evidence

Find the closest available record and its version. Map the author's terms to the actual question, event or measured outcome. Establish the unit, eligible population, period and comparator. If the source is missing, check what can still be established from the summary and name the smallest missing record.

Recompute the pivotal number independently from the inputs before comparing with the report. Use available calculation tools for joins and arithmetic. Show a reproducible trail such as source location → filters and matching rule → counts or formula → result. Use privacy-safe references.

## Choose checks that could change the verdict

- **People and responses.** Verify stable keys, duplicate submissions, unmatched records, scale limits, missing answers and multi-select wording. Check row counts and distinct units before and after a join. Pair pre/post changes within people. If more than one cleaning rule is plausible, show whether the choice matters. Keep missing distinct from “no.”
- **Overlap.** With linked records, count both, each alone and neither among valid pairs. State which denominator answers the claim. With counts A and B from the same complete set of N people, the joint count lies between max(0, A + B − N) and min(A, B). Report the range if it matters. Different samples or unknown eligibility require reconciliation first.
- **Feedback.** Trace classifications to actual excerpts. Separate praise for the draft from criticism of editing, and count excerpts, authors and tasks separately where possible. Look for a counterexample. Selected complaints can expose failure modes while leaving prevalence unknown.
- **Market and metrics.** Check units, time windows, unique reach, overlapping channels and the base of each percentage. Multiply rates only along justified conditional steps. Rebuild a disputed ratio from its components. For a choice between channels, calculate when they would tie on the intended outcome and test whether plausible inputs change the ranking.
- **Causes and predictions.** Compare the proposed mechanism with actual timing, alternatives and assignment. Inspect what changed together and who was measured. Distinguish stated intent, observed action and a future effect. Check whether an intervention was proposed, delivered or tested.

## Repair the claim and its consequences

Lead with what is supported, needs qualification, is contradicted or remains unverifiable. Distinguish a demonstrated error from a missing source. Give a paste-ready replacement in the user's language and the decisive calculation or source. Say what decision survives, changes or must wait, and what evidence would settle a remaining dispute.

Trace the correction into the chart title, denominator, appendix and recommendation where relevant. Edit authorized materials when requested. On new evidence, revise only the affected conclusions. A matching number can still describe the wrong event.
