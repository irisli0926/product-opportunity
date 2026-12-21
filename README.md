# Product Thinking Skills

An open-source toolkit for independent builders and small product teams making real product decisions with AI agents. Evaluate an idea before investing, inspect how users complete a task, review an AI feature, diagnose growth, or decide what to charge.

The skills distill lessons from a product research capstone into task-specific methods. Bring your idea, product, user records or proposal to get a grounded assessment, a prioritized next action, and a way to verify it. The toolkit is experimental and improves through real product use and feedback.

## Choose what you need to decide

| What are you working on? | Skill | What you get |
|---|---|---|
| Is this idea worth my next week? | [Idea Evaluation](skills/product-opportunity/SKILL.md) | What existing options already solve, where value remains, and what to build, test or set aside |
| Where do users get stuck or leave with the wrong result? | [Product Journey Audit](skills/workflow-diagnosis/SKILL.md) | What worked, where the task broke down, what to fix or test first and how to verify it |
| What can users safely hand over to AI? | [AI Feature Evaluation](skills/ai-product-evaluation/SKILL.md) | What AI improves over today's workflow, what needs review and how to test the release decision |
| Why are users failing to adopt or return? | [Growth Diagnosis](skills/product-growth-diagnosis/SKILL.md) | Growth bottleneck or key evidence gap, and the next investment or experiment |
| What should I charge, or should I change the offer? | [Pricing Review](skills/pricing-experiment/SKILL.md) | Buying occasion, pricing and packaging rationale, and a practical purchase or rollout test |

Additional specialist skills can be used directly when you have a more specific question.

| What are you working on? | Skill | What you get |
|---|---|---|
| Should this be an app, plugin, embedded feature, or API? | [Product Scope & Integration](skills/product-boundary/SKILL.md) | Scope, product surface, ownership, and integration dependencies |
| How does work happen in an unfamiliar domain? | [Domain Mapping](skills/domain-mapping/SKILL.md) | Outcome-oriented workflow, roles, dependencies, and research gaps |
| Does this data really support the claim? | [Evidence Audit](skills/product-evidence-audit/SKILL.md) | Recomputed evidence, corrected conclusions, and implications for the decision |

Unsure which question to start with? Invoke [Product Thinking](skills/product-thinking/SKILL.md) and describe your situation. Each skill can be used independently with your own context, materials and available tools.

## Install

In an agent environment supported by the [Skills CLI](https://www.skills.sh/docs), install the released toolkit:

```sh
npx skills add irisli0926/product-opportunity --skill '*'
```

Or install just the skill you need. For Idea Evaluation, run

```sh
npx skills add irisli0926/product-opportunity --skill product-opportunity
```

For Product Journey Audit, run

```sh
npx skills add irisli0926/product-opportunity --skill workflow-diagnosis
```

For AI Feature Evaluation, run

```sh
npx skills add irisli0926/product-opportunity --skill ai-product-evaluation
```

To use the skills from your local checkout, copy the desired folders under [skills/](skills/) into your agent's skills directory (for example, `~/.codex/skills/`). Restart your agent if needed to refresh the available skills.

## Try it on your actual product

In Codex, invoke a skill with its `$skill-name`. In other agents, ask to use the corresponding skill.

```text
$product-opportunity I have one weekend. My script already resizes icons.
Should I improve it for myself or turn it into a paid asset tool?
Here are the project requirements and the latest export. Check what's missing.
```

```text
$workflow-diagnosis Here's my prototype and a sample project. A designer
needs to replace one icon and hand the updated set to a developer.
Try it on a copy. What should I fix first and how can I tell it's fixed?
```

Only have a recording, screenshots or a support ticket? Ask for a preliminary
audit and a task you can give a user. Try the [address change case](cases/toolkit.md#3-product-journey-audit--changing-a-dispatch-address).

```text
$ai-product-evaluation Our assistant drafts action items from meeting notes.
Here are the notes, drafts and edits people made before sharing.
Does it save work over our template? Can we let it post automatically?
```

Have a tool trace or a saved file? Try the [spreadsheet update case](cases/toolkit.md#4-ai-feature-evaluation--spreadsheet-update)
to see how new evidence changes a release decision.

```text
$product-growth-diagnosis Here are our signup, first successful task and
return-use records. Where should I invest my next week of development?
```

```text
$pricing-experiment We are deciding between charging by the project and
monthly access. Help me recommend a suitable initial offer and design a test
of whether the relevant buyers actually accept it.
```

A short description is enough for a preliminary assessment. Bring actual product access, task records, evidence, and constraints when possible; the agent can inspect them and carry out relevant reversible checks within your authorized scope. If you ask for scores, the skills distinguish the available evidence from unknown conditions and tie ratings to the decision.

You can also try the [original Workbench opportunity case](cases/workbench.md) or [practice cases](cases/toolkit.md) to get familiar with the skills.

## Share what happened

[Report a real use or comparison](https://github.com/irisli0926/product-opportunity/issues/new?template=real-use.yml) in two or three sentences. We especially want to know:

- Which product decision were you making?
- What did the skill help you discover, change, or do next?
- Would you use it again when you face a similar task? What could be improved?

Public issues are optional. Share material you have permission to disclose. If you compare with your usual AI workflow, tell us what differed in quality, effort or the actual decision. Comparable results can also help us improve the skills.

## 中文

Product Thinking Skills 是面向独立开发者和小型产品团队的开源 Agent Skills。你可以在有 idea 时评价立项机会，已有产品时检查用户旅程、分析 AI 能力是否值得交付、诊断增长问题，或研究怎么收费。领域研究、产品范围与集成、数据证据审查是可独立使用的专业能力。每次从你的真实任务与材料出发，形成有依据、可执行、可验证的下一步。

如果不确定调用哪项，可以先用 `$product-thinking` 描述你现在的产品困境。欢迎在真实产品决策后分享体验与建议。

## License

[MIT](LICENSE)
