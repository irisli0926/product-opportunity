# Product Thinking Skills

An open-source toolkit for independent builders, product managers, researchers, designers, and engineers making product decisions with AI agents.

The skills distill lessons from a product research capstone: understanding unfamiliar systems, finding value in a real workflow, testing AI integrations, auditing evidence, and making growth and pricing choices. Each skill is designed for a specific decision and can be used independently with your own project materials.

The toolkit is experimental. Its proposed benefit is better decisions, fewer avoidable mistakes, and less research and rework. Incremental value over a strong general-purpose AI workflow remains a hypothesis to test through actual use.

## Choose a skill

| Skill | When to use it | What you get |
|---|---|---|
| [Product Thinking](skills/product-thinking/SKILL.md) | You have an intertwined or unclear product problem | A focused investigation with the relevant specialist guidance |
| [Product Opportunity](skills/product-opportunity/SKILL.md) | You're deciding whether to invest in an idea | A comparison of existing alternatives, investment judgment, and next test |
| [Domain Mapping](skills/domain-mapping/SKILL.md) | You're entering an unfamiliar industry or role | An outcome-oriented map, dependencies, and research gaps |
| [Product Boundary](skills/product-boundary/SKILL.md) | You're choosing between an app, integration, or embedded feature | A recommendation on product scope, ownership, and distribution |
| [Workflow Diagnosis](skills/workflow-diagnosis/SKILL.md) | Users hit a problem in a task or handoff | A diagnosis of the failure and a targeted intervention or test |
| [AI Product Evaluation](skills/ai-product-evaluation/SKILL.md) | You're evaluating assistants, AI features, tool integrations, or automations | Execution traces, artifact acceptance checks, and comparable task evaluation |
| [Product Evidence Audit](skills/product-evidence-audit/SKILL.md) | A claim, chart, metric, or recommendation needs verification | Recomputed evidence, defensible conclusions, and decision implications |
| [Product Growth Diagnosis](skills/product-growth-diagnosis/SKILL.md) | You're unsure whether to invest in acquisition, activation, retention, or referrals | An evidence-based bottleneck and the next growth investment or test |
| [Pricing Experiment](skills/pricing-experiment/SKILL.md) | You're considering a new paywall, plan, pass or pricing model | A buying hypothesis, experiment comparison and incremental economics |

Use the entry skill when the problem spans multiple areas, or call a specialist directly when you know the decision you need to make. For example, an evidence audit can establish whether user research supports a workflow problem, followed by workflow diagnosis to determine an intervention. Each skill can also be used alone.

## Install

In an agent environment supported by the [Skills CLI](https://www.skills.sh/docs), install the toolkit:

```sh
npx skills add irisli0926/product-opportunity --skill '*'
```

Or install an individual skill:

```sh
npx skills add irisli0926/product-opportunity --skill product-opportunity
```

Alternatively, copy any skill folder under [skills/](skills/) into your agent's skills directory (for example, `~/.codex/skills/`). Restart your agent if it needs to refresh its available skills.

## Try it on your actual product

In Codex, invoke a skill with its `$skill-name`. In other agents, ask to use the corresponding skill.

```text
$product-thinking Our prototype has a few enthusiastic testers, but I am
unsure where to invest next. Here are our test notes and task records.
Help me decide what evidence and action matter most.
```

```text
$ai-product-evaluation Compare two routes for updating an existing project.
Here are the starting file and requirements. Inspect the actual results,
what each assistant called, what survived the edit, and repair effort.
```

You can also try the [original Workbench opportunity case](cases/workbench.md) and the [toolkit practice cases](cases/toolkit.md) with sample inputs for each new specialist. Bring real artifacts and project constraints whenever possible. Your agent can use its available research and execution tools to investigate actual tasks, subject to appropriate access.

## Try a comparison

Run two fresh conversations using the same current model, information, tools and comparable effort.

- A. Use your best ordinary AI workflow, with the skill unavailable or disabled.
- B. Use the same request and inputs with the relevant skill enabled.

Compare what you can verify, such as consequential errors, meaningful new evidence, completed work, usefulness of the next action, time and rework. If you carry out an experiment, record what happened. You can use a practice case to check mechanics or your own live product decision to test practical value.

The skill is worth keeping if it achieves comparable quality with less effort or improves a meaningful outcome. Findings from one comparison have limited scope. If plain AI performs equally well or better, we want to hear that too.

## Share what happened

[Report a real use or comparison](https://github.com/irisli0926/product-opportunity/issues/new?template=real-use.yml) in two or three sentences. We especially want to know:

- Which skill did you use and what were you trying to achieve?
- What happened, and how did it affect your actual decision or work?
- Would you use it again? Why?

Public issues are optional. Share material you have permission to disclose.

## 中文

Product Thinking Skills 是一组面向独立开发者、产品经理及产品实践者的开源 Agent Skills。从真实任务出发，帮助你研究陌生领域、寻找产品机会、判断产品边界、诊断工作流、实测 AI 能力、复核研究证据，以及决定增长和定价的下一步。

如果不知道该调用哪个 Skill，可以先用 `$product-thinking` 描述你的真实困境。也欢迎直接调用单项能力，带上项目中的实际材料和待决策问题。我们希望通过真实试用检验这些方法能否为通用 AI 带来额外价值。

## License

[MIT](LICENSE)
