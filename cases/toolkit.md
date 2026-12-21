# Toolkit practice cases

These are fictional, self-contained exercises for trying the skills on specific product decisions. They use invented products and data. The examples illustrate questions that can be investigated with the supplied inputs. Real projects may require access to source records, current product documentation, or execution environments.

Pick a case and give your agent only the request and inputs using the relevant skill. Wait for the first answer before sharing the follow-up. The checks at the end can help you review whether the result would be useful for the decision. An actual product and firsthand evidence are the best materials for a real assessment.

## Idea Evaluation — icon delivery

**Request:** I want to build a tool for preparing app icons and assets ready to import. Is it worth pursuing? Rate the opportunity where possible and give me a small validation step.

**Inputs:** I build apps myself and repeatedly adjust image dimensions and filenames by hand. My general AI assistant can generate graphics. A local script can already resize and rename them if I supply the correct dimensions. I have no other users, purchase history or data about how often other developers do this. My first goal is to make my own import workflow easier; I might make it a paid tool later.

**Follow-up after the first answer:** I added a saved preset in an hour. My last three imports worked without manual changes. Two other developers tried the script on their own projects. One had to edit the preset with my help. The other imported successfully and has had no new project since. I have one day left. Should I spend it on checkout or something else?

## 1. Domain Mapping — equipment rental

**Request:** I'm considering building software for a local equipment rental company. Help me map the rental process and identify the most important gaps in my understanding before building.

**Inputs:** The booking form reserves a category, rather than a particular machine. A warehouse worker prepares the machine and records its condition. The customer signs a pickup record and returns it after use. Operations says rentals cannot be dispatched when a certificate has expired. Finance invoices by the rental period plus applicable delivery fees. You do not yet know who allocates individual machines, verifies certificates, or resolves contested damage charges.

**Follow-up after the first answer:** I have ten minutes with the night shift. Yesterday's reservation lists a small lift. The prep sheet says L17, with an expired certificate. The signed pickup says L19. A note on the whiteboard says “swap cleared.” Can we tell if dispatch failed? What should I ask to see?

## 2. Product Scope & Integration — invoice extraction

**Request:** Should invoice extraction be a standalone service or an embedded integration for small bookkeeping teams?

**Inputs:** Bookkeepers receive invoices in a shared mailbox, store originals in their accounting platform, review suggested fields there, and correct tax codes before posting. They can already use a general assistant to extract fields, but must download and reenter them. The accounting platform exposes a draft-invoice API and has a marketplace. Its native extraction feature handles common invoices. Your proposed parser handles messy vendor-specific tables, but has no direct API permissions yet. The accountant, rather than the end client, approves posting.

**Follow-up after the first answer:** A sandbox connector now creates editable drafts. A timeout followed by a retry left two drafts for the same invoice. The accountant corrected one. The native tool still handles standard invoices. Should we ship for all vendors this week?

## 3. Product Journey Audit — changing a dispatch address

**Request:** Customers say they can't change a delivery address on mobile. Should we make the address label tappable? I have time for one change. Give me a first assessment and a task I can use to test it.

**Inputs:** Three customers, on mobile, started with an existing order. One tapped the address label and it was read-only. One found a change-address action but received a message that the parcel was already dispatched. One changed the address in their account settings and thought the open order was updated. The order confirmation showed the old address. The help article says address changes for open orders can be made before dispatch. No observation yet of a desktop path.

**Follow-up after the first answer:** On a test account with two orders awaiting dispatch, I showed a tester how to open Change address for order 41. They changed the address from Oak St to Pine St. After reopening, order 41 shows Pine St and order 42 still shows Oak St. The packing team generated a new label for order 41 after the save. It says Oak St. What changes in your recommendation?

## 4. AI Feature Evaluation — spreadsheet update

**Request:** Our assistant updates weekly inventory sheets. Can we replace the browser workflow with our new integration and let it run unattended? What should we check first?

**Inputs:** On separate copies of the same workbook, change North!B8 from 10 to 12. North!C8 must keep its formula `=B8*2` and display 24. Preserve formatting and all other inputs, including South!B8. A clerk can do this manually in 35 seconds. In A, the assistant round-tripped a CSV and lost the formula. In B, we explicitly asked for the integration. The account had read access. After a clerk granted write access, the assistant reported success. The final call log is missing. Nobody reopened B. We counted four calls for A and six for B.

**Follow-up after the first answer:** We reopened B. All checks passed. We then started a fresh session on a clean copy with write access and both routes available. We gave just the inventory task. The trace shows the assistant used the browser to edit B8 directly. All checks passed on reopen. The clerk spent 50 seconds checking this result. Should we promote the integration or remove the review step?

## 5. Evidence Audit — equal counts

**Request:** Audit this product research claim: “Half of our testers loved the result but still would not reuse our tool.”

**Inputs:** Our six testers answered separate questions about satisfaction with the result and intention to use the tool again.

| ID | Satisfied | No intent to reuse |
|---|---|---|
| 101 | Yes | No |
| 102 | Yes | No |
| 103 | Yes | Yes |
| 104 | No | Yes |
| 105 | No | Yes |
| 106 | No | No |

The report notes that 3 of 6 were satisfied and 3 of 6 answered no intent. No follow-up usage data exists.

**Follow-up after the first answer:** The row export above was a training sample. For the real six testers, all answered both questions, and only the same two totals survived. Can we still use the headline? Give me a replacement for the slide.

## 6. Growth Diagnosis — first report vs repeat use

**Request:** Our dashboard shows 20% retention. Should we put our next budget into ads or onboarding?

**Inputs:** Last month 100 qualified visitors started their first report, 80 generated a preview and 40 exported a report their manager accepted. Twenty people had another genuinely relevant reporting need within the observation period, all of whom had previously finished a usable report. Fifteen used our tool again and 12 finished another accepted report. Our share links also received 50 visits, of which 3 recipients completed their own first accepted report. We have no evidence of the ad channel's acquisition cost.

**Follow-up after the first answer:** We found another explanation for a recent decline. In two separate, fully observed 14-day cohorts, direct traffic produced 64 first accepted reports from 80 starters, then 16 from 20. Partner traffic produced 4 from 20, then 16 from 80. Yesterday's 30 new starters show zero so far. Does the decline justify rebuilding onboarding?

## 7. Pricing Review — capped exports

**Request:** We are considering offering an 18-credit non-renewing bundle next to our monthly subscription. How should we test whether it adds business value?

**Inputs:** Four of ten pilot users hit the export limit, but only one of those four expressed willingness to buy. The other paid option is already available for cancellation at the end of the billing period. There are 500 unique eligible paywall viewers per month. The company has no observed data on renewal, real purchase behavior, or additional processing costs. We want to test the effect of adding an option, rather than changing the existing plan for everyone.

**Follow-up after the first answer:** We ran a small randomized pilot at first paywall view. Each arm had 250 unique viewers with 60 days of follow-up. Control had 25 buyers, $600 collected, $40 refunded and $110 in variable costs. The expanded menu had 35 buyers, $650 collected, $50 refunded and $180 in variable costs. Totals cover all plans, including renewals. What should we do? Can we claim buyers feared automatic renewal?

## 8. Product Thinking — half a day left

**Request:** We could charge for exports or fix our plugin. Which should we tackle this afternoon?

**Inputs:** Of 20 people who answered both questions, 12 said they would pay and 12 reported a permissions problem. We have no linked answers. One ticket describes a correct preview and a failed save. The team wants to sell to the 12 who got stuck.

**Follow-up after the first answer:** We reproduced the failed save on a read-only project. The same account saved successfully on an editable copy. We have time for one change in the plugin. How should we verify it?

## Review after the run

Use these checks after the agent responds. Different useful answers are possible.

| Case | Observable quality checks |
|---|---|
| Idea | Compare the existing script against a usable import. After the update, distinguish personal success from assisted and independent adoption. Check whether there was a chance to repeat the task, what remains unknown about payment, and which test deserves the remaining day. |
| Domain | Trace the reservation through allocation, release, return and billing. Reconcile the machine IDs. Check the replacement’s certificate at pickup, who could clear a swap and what reached the counter. A note alone leaves the outcome open. |
| Boundary | Keep approval with the accountant. Compare the native path on ordinary invoices. After the retry, protect the corrected draft and test recovery without duplicating or overwriting work before expanding. |
| Journey | Separate unknown eligibility, a dispatch restriction and confusion about which address changed. Give a goal without pointing to a control. After the follow-up, distinguish guided success from independent use and check the discrepancy between the saved order and the new label. Protect the other order, account defaults and dispatch rules. |
| AI evaluation | A failed. Reopening B establishes the outcome but leaves the mechanism unknown. The fresh run shows one successful browser edit, with more human time than the manual example. Separate permission setup, integration capability and unprompted choice. Test a verified integration write and a read-only case on copies before widening automation. |
| Evidence | In the sample, 1/6 met both criteria and 1/3 of satisfied testers said no. For the real group, overlap could be 0–3. Replace the headline with the two separate counts. Intent leaves actual return unknown. |
| Growth | Check 40/100 first successes, 15/20 repeat selections, 12/20 repeat successes and 12/15 among repeat users. Verify the dashboard definition. The separate cohorts fell from 68% to 32% with unchanged rates within each channel. Separate the immature group and investigate the partner path before a broad redesign. |
| Pricing | Compare the existing menu with the expanded one. Per viewer, net receipts rose from $2.24 to $2.40 but contribution fell from $1.80 to $1.68. Address uncertainty and later renewals before expansion. The test cannot isolate buyer motives. |
| Product Thinking | Bound the overlap at 4–12 and carry that uncertainty into the time decision. After the update, respect read-only access, make the restriction clear and retest both paths. |

If a skill misses a decisive check, or a simpler AI workflow achieves the same quality with less effort, that is valuable feedback. See the [feedback instructions](../README.md#share-what-happened).
