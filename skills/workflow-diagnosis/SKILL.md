---
name: workflow-diagnosis
description: Diagnose where a real user task breaks down and turn observations into a specific product intervention or task-based test. Use for UX friction, journey analysis, failed onboarding or editing, user testing, handoffs, or discrepancies between perceived ease and usable outcomes.
license: MIT
---

# Workflow diagnosis

Locate the earliest consequential failure in a real task, understand competing explanations, and propose a measured improvement.

## Reconstruct the task

Start at the user's intention and end at the artifact or outcome they can actually use. Use recordings, events, interviews, screenshots, logs, submitted work, or your own authorized reproduction. Keep assigned paths, actual paths, and proposed ideal paths distinct. Trace who chose or performed each important step, what state they were in, and the result.

Distinguish starting successfully, obtaining an initial result, revising it accurately, and completing a usable result. Use the milestones that matter for this task. A report of ease or satisfaction provides evidence about the person's experience; inspect the actual outcome where available.

## Investigate the blocking condition

When a user misses or fails an action, verify the existing product surface and relevant account, version, context, and permissions. Consider:

- The capability is unavailable, restricted, or present on a different surface.
- The user cannot find it or misunderstands which object or state is active.
- The user attempts the correct action but execution, state preservation, or quality fails.
- The available result works but creates repair, transfer, or downstream acceptance costs.

These explanations require different interventions. Use a direct task test, relevant documentation, or comparable evidence to distinguish them. Label remaining hypotheses, including assumptions about design intent. A single user's observed difficulty can identify a reproducible failure and suggest a test; its prevalence requires evidence about the relevant population.

## Design the intervention and test

Target the actual point of failure and preserve legitimate adjacent workflows. For example, if a later instruction might mean revising an existing artifact or starting a new one, test both intentions before adopting an automatic default. If users are blocked by permission, an interface hint may improve understanding while a permission change addresses access.

Give task tests a common brief, a meaningful acceptance criterion, and a realistic revision or follow-on action when relevant. Let participants choose their natural path if the question is preference; assign equivalent conditions if the question is execution. Preserve initial and final artifacts, actual paths, failed attempts, user effort, and relevant access conditions. Keep participant instructions focused on the goal when investigating discoverability.

## Deliver the diagnosis

State the observed friction, supporting evidence, best current explanation, remaining alternatives, and the specific change or discriminating test. Measure a meaningful outcome such as successful target edit with required details preserved, ready-to-use completion, or repair time. Name what would support continuing, revising, or abandoning the proposed intervention. Where evidence supports only a problem observation, carry the solution forward as a testable candidate.
