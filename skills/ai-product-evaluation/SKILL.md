---
name: ai-product-evaluation
description: Evaluate whether an AI feature, assistant, agent or integration is valuable and reliable on its intended user task. Use to review a proposed AI capability, specify launch acceptance criteria, compare AI routes, or test tool selection, task execution, correction and final artifacts.
license: MIT
---

# AI feature evaluation

Assess the user value and readiness of an AI-enabled capability. Ground the assessment in the results users need, the available alternative and the actual conditions of execution.

## Define the value and acceptance criteria

Identify the user, task, expected benefit of using AI, and what the current alternative achieves. Define a representative task, starting material, hard constraints and acceptance checks; include meaningful revisions, state preservation and downstream use where applicable. Identify how the user understands the feature's limits, invokes it, reviews or corrects the result and recovers when it fails.

For a proposed feature or inaccessible system, draft concrete acceptance tests and give a provisional assessment based on the available evidence. When a working product is accessible, run appropriate reversible checks using copies or test environments as needed. Include representative successful tasks and consequential failure or ambiguity cases proportional to the feature's risk.

## Test the capability and execution

Compare the same goal and constraints across relevant routes, including the incumbent workflow. When tool selection matters, distinguish a capability test (explicitly specify the required action) from a choice test (give the goal with relevant tools available and allow natural selection). Record the model, available actions, account permissions, state, source artifacts and environment when these matter.

Inspect actual call logs, UI actions, returned data and saved artifacts where available. For consequential steps, record the initiator, available action, selection, execution, result, failure and recovery. Distinguish advertised capability, exposed action, permission, orchestration, actual business operation and resulting artifact. Missing calls can reflect unavailable actions, discoverability, selection of an alternative or failure. A deployment or protocol label alone leaves action coverage and outcome unknown.

## Verify the user's outcome

Use testable criteria relevant to the promise:

- **Task quality:** inspect actual output against factual, functional and format requirements; check that the destination can use it.
- **Control and continuity:** verify targeted edits, required preserved content, saved/reopened state and user review or correction when relevant.
- **Failure handling:** check material edge cases, ambiguous intent, access failures and recovery; evaluate whether the user can complete the task safely and with acceptable effort.
- **Cost and effort:** record human interventions and repair separately from calls, retries, latency and resource costs. Include unsuccessful attempts in comparable effort or cost measures.

Mark each test passed, failed, blocked or untested, with evidence. Define any requested ratings relative to these acceptance criteria. Critical failures such as losing required content or inability to complete the promised task must be visible regardless of other strengths. Single trials reveal concrete paths and do not establish general reliability or preference.

## Decide readiness and next action

Give an assessment of value relative to the alternative and performance on the tested scope, priority failure or unknown, and a recommendation to ship within stated conditions, narrow, fix or validate. For key issues connect the trace or observation to a concrete intervention and retest criterion. If direct execution was unavailable, provide reproducible test instructions. Explain what would justify wider rollout or adoption and what remains unverified.
