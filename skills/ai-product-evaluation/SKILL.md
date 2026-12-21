---
name: ai-product-evaluation
description: Evaluate a user-facing AI assistant, agent, automation, or tool integration through actual task execution, routing traces, artifact acceptance, and human effort. Use for comparing AI product paths, debugging tool adoption, assessing API or MCP product impact, or specifying AI capability acceptance tests.
license: MIT
---

# AI product evaluation

Evaluate whether an AI-enabled path reliably produces the user's required outcome, and identify the mechanism that could improve it.

## Define the task before comparing systems

Choose a real task with a common intent, starting material, hard constraints, and an acceptance check. Include a meaningful follow-up change when the result is expected to remain editable. Define required format, preserved content, and the destination where work must be usable. Use copies or test environments for reversible execution when needed.

Distinguish two useful comparisons:

- **Capability test** — explicitly specify the required tool or action. Can the agent use it correctly under the stated access conditions?
- **Choice test** — give the agent the goal with the relevant tools available, without naming the preferred tool. Does it select it, and what usable result follows?

Compare like conditions where feasible. Record model, available tools/actions, account permissions, environment, source artifacts and task constraints where they affect interpretation. Explore uncontrolled path differences as diagnostic observations.

## Reconstruct execution

Inspect actual call logs, UI actions, returned data, and saved artifacts using the tools and access available. For consequential steps, record the initiator (user or agent), selection, available action or interface, execution mechanism, result, failure and recovery. Keep the following facts separate:

- Entry surface, advertised capability and actions actually exposed to the assistant.
- Protocol or orchestration, execution method (such as API, browser interaction, or object-level editing), and the business operation or model actually used.
- Identity, permissions, target project, persistent state, cost and failure conditions.
- Actual output, including whether it preserves structure, can be reopened and modified, and satisfies the original goal.

A missing call could result from unavailable actions, lack of discoverability, selection of an alternative, or execution failure; use trace evidence to separate those explanations. Local versus remote deployment alone leaves action coverage, authorization and output quality undetermined.

## Verify the final outcome

Open, inspect or run the delivered artifact where feasible. Compare before and after against the acceptance conditions. For precise edit tasks verify the target and required non-target content, real save state, reopening and downstream use. Track user interventions and repair effort separately from agent calls, retries, latency and resource consumption. Compare equivalent units and include failed runs when computing cost or success.

When direct execution is impossible, identify the missing environment or permission and provide reproducible test instructions with unverified claims marked. Respect the user's explicit tool and source constraints throughout execution.

## Translate results into product decisions

For each meaningful friction, name the actual mechanism, the proposed change, what it is expected to affect, relevant measurement and remaining dependencies. A routing issue may be addressable through tool declarations or discovery, while permission, execution and artifact quality require their own changes.

Report an outcome-based comparison, trace-backed findings, limitations and the most informative follow-up test or implementation. An individual trial can reveal a concrete failure path. Claims of general performance or preference require suitable repeated comparable trials.
