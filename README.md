# Product Opportunity

An experimental, open-source Agent Skill for indie developers and product builders deciding whether a need is worth turning into a product.

You have an idea. You may already have a competitor list or an AI-generated strategy. Use Product Opportunity to investigate the actual user task, compare against their best existing option, and make the next investment decision based on evidence. It supports software, integrations, small tools, services, and open-source projects.

The goal is to help you do useful research and take the next action with less unnecessary work. The incremental value of the Skill over a good general-purpose AI is a hypothesis we want to test through real use.

## Install

In any agent environment supported by the [Skills CLI](https://www.skills.sh/docs):

```sh
npx skills add irisli0926/product-opportunity --skill product-opportunity
```

Alternatively, copy the [`skills/product-opportunity`](skills/product-opportunity) folder into your agent's skills directory (for example `~/.codex/skills/`). Restart your agent if it needs to refresh its available skills.

## Try it on your actual idea

Ask your agent to use `product-opportunity`. In Codex, you can invoke it with `$product-opportunity`.

```text
$product-opportunity I'm considering building a tool that batch-prepares app assets.
I currently use a general AI assistant and scripts. Help me investigate where
users still struggle, the strongest alternatives, and the smallest action that
would tell me whether to invest further.
```

Or bring an existing project and a concrete decision you have been avoiding. Share any relevant research, actual workflow, or competing tools. The agent can use its available research and execution tools to investigate; it will need appropriate access to perform a real task test.

## Try a comparison

You can use the [public Workbench case](cases/workbench.md) or, preferably, your own real product decision. Run two fresh conversations using the **same current model, information, tools and comparable effort**:

- A: Use your best ordinary AI workflow, with the Skill unavailable or disabled. Ask it to investigate the opportunity and help you decide what to do next.
- B: Use the same request and inputs with Product Opportunity enabled.

Compare what you can actually verify: meaningful new evidence, important errors or omissions, usefulness of the next action, time and effort, and which result you would choose to act on. If you later carry out an experiment, note what happened. A single comparison is useful feedback, but cannot establish general superiority.

The Skill is worth keeping even if it produces similar quality with less effort. If plain AI matches it or does better, please tell us that too.

## Share what happened

[Report a real use or comparison](https://github.com/irisli0926/product-opportunity/issues/new?template=real-use.yml) in two or three sentences. We especially want to know:

- What were you trying to decide?
- What did the Skill help you do, or where did it fall short?
- Would you use it again? Why?

Please share only material you have permission to disclose. A public issue is optional, and a thoughtful failure report is just as valuable as a success story.

## 中文

一个面向独立开发者、产品实践者的产品机会研究 Skill。带着自己的真实产品想法来使用它，检查用户现有的解决方式、产品能够提供的增量价值，以及下一步最值得验证的事情。欢迎反馈通用 AI 已经做得很好的地方、实际使用中的问题，或你因为研究结果而作出的真实决定。这个项目仍处于早期探索阶段。

## License

[MIT](LICENSE)
