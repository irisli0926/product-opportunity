---
name: ai-product-evaluation
description: Evaluate whether an AI feature adds enough value to use and how much users can delegate. Use for proposed features, generated outputs, agent or integration traces, AI release criteria, failure investigations and retests. Compare alternatives on real tasks and verify what was delivered.
license: MIT
---

# AI feature evaluation

Help a builder decide what the AI can take over, what still needs a person, and whether the change is worth shipping.

## Identify the promise

Who needs which result, from what input, and how do they get it today? Identify the gain AI promises over the best practical alternative, including a rule, template or manual edit. Use available evidence. State a working assumption or ask if the answer would change the decision.

Define what counts as success **before grading**. Separate non-negotiable constraints from preferences and delegated choices. A concept image can be useful on its own. If the next person must edit the headline, try changing it in the delivered file. Distinguish a suggestion, a reviewed change and an unattended action. An acceptable draft can still be unsafe to apply automatically.

## Make the smallest useful test

Start with the user's example, ticket or ordinary task. Add a nearby case that could reverse the decision. If silence should yield no transcript, also try quiet speech. If an action can partly succeed, inspect state before retrying and check for duplicate effects.

Give a reusable test with **starting state and input → request → expected result and protected state → how to check**. For a proposal, name the cheapest comparison that would justify building it. For partial records, inspect what is available now and identify the missing check. With authorized access, run reversible tests on copies or in a sandbox. Stop before unapproved live changes, sends or charges.

Use equivalent inputs, permissions, task constraints and review budgets across routes. Record consequential version or environment differences. Reset state between independent trials. Preserve context within a revision. Keep retries inside the original task.

## Check the evidence that decides the case

- **Content or recommendations.** Compare claims, omissions and uncertainty with the source. Trace a disputed detail to the input, retrieved evidence and output where available. For subjective quality, offer comparable outputs without route labels and ask which the intended user would use and why. Distinguish your assessment from user acceptance.
- **Actions and integrations.** Verify the actual target, side effects and persisted result, including after correction or handoff. Compare the available actions and permissions with the trace. An entry point, success message or protocol name alone cannot establish what ran. A correct result via a fallback can satisfy the user while leaving the integration unverified. A required source or route still binds.
- **Tool choice, when relevant.** From equivalent starts, specify the action to test capability and separately give only the goal to observe selection among available options. A missing call could reflect absent access, another route or incomplete logs. Avoid inferring preference. Check the outcome in both trials.

Prefer direct checks for objective requirements. Verify expected answers against trusted material. Check an automated judge against human-reviewed passes and failures. If release depends on human review, test whether a typical reviewer can catch and correct a plausible error before it takes effect. A confirmation click alone leaves that unknown.

## Decide what to release

Lead with **the incremental benefit or unknown and the scope to ship, limit, fix or test**. Give the shortest decisive evidence. Mark material checks passed, failed, blocked or untested. Keep a correct refusal separate from task completion. A reviewer lacking access leaves a gap. A target user encountering that restriction is evidence about their experience.

- Distinguish first result, agent recovery, required review and human rescue. Compare total human work through acceptance, including checking and repair. Account separately for latency, retries and spend across failures too. Fewer calls alone cannot establish savings.
- For repeated cases, show counts and denominators by meaningful condition. Separate eventual success within budget from first attempts. Repeat variable cases when feasible. Selected complaints cannot establish prevalence. Anchor requested scores to observable criteria. Keep critical failures visible and unknowns unscored.
- If a check fails, locate the first supported mismatch. Give one targeted change or a check that separates plausible causes. Say what would change the decision. For rollout, use the team's requirements and evidence across representative tasks. Name a fallback or stop condition when mistakes would be costly. On retest, replay the failure and a nearby valid case. Update only the claims the new evidence resolves.
