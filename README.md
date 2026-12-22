# ![Product Thinking Skills](assets/order-41.png)

**The app says Pine St. The shipping label says Oak St.**<br>
You have one afternoon. Would you still redesign the address button?

Product Thinking Skills is a set of **nine open-source skills for AI agents**. If you build products solo or on a small team, use them to decide what to build, fix, or charge for. One messy support ticket is enough to start.

[Install](#install) · [Try order #41](#try-order-41) · [Choose a skill](#choose-a-skill) · [中文](#中文)

## Start with your question

With the skills installed, open the project and ask **“Is this ready to ship?”** Include what the user needs to take away. For a proposed feature, try **“Is this worth a week?”** If your agent needs an explicit starting point, use [Product Thinking](skills/product-thinking/SKILL.md).

Using this repository by link? Ask your agent to read [Product Journey Audit](skills/workflow-diagnosis/SKILL.md) for a release check, or [Product Thinking](skills/product-thinking/SKILL.md) when priorities compete. The repository name also happens to be the ID of [Idea Evaluation](skills/product-opportunity/SKILL.md). Each skill works on its own.

## Install

Install all nine skills with the [Skills CLI](https://www.skills.sh/docs).

```sh
npx skills add irisli0926/product-opportunity --skill '*'
```

<details>
<summary>Install one skill or copy the files manually</summary>

For the example below, install Product Journey Audit on its own.

```sh
npx skills add irisli0926/product-opportunity --skill workflow-diagnosis
```

For any other skill, replace `workflow-diagnosis` with its name from the [table](#choose-a-skill), leaving off the `$`.

To install manually, copy the folders you want from [skills/](skills/) into your agent’s skills directory (e.g. `~/.codex/skills/`). Restart the agent if needed.

</details>

## Try order #41

Paste this fictional case into Codex. In another compatible agent, ask for Product Journey Audit by name.

```text
$workflow-diagnosis
Three customers on mobile tried to
change a delivery address.

One tapped a read-only label.
One tried after the parcel shipped.
One changed their profile and thought
that would update the order.

We allow edits before dispatch.
I can ship one fix this afternoon.
Should I make the address tappable?
Give me a task to test first.
```

Once you get an answer, add what the packing team found.

```text
Two orders are awaiting dispatch.
I showed a tester how to change
order #41 from Oak St to Pine St.

We reopened both orders.
#41 shows Pine St. #42 shows Oak St.
The new label for #41 says Oak St.

What would you do first now?
```

<details>
<summary><strong>What I’d look for in the answer</strong></summary>

The tester had help finding the button. We still don’t know whether someone could find it on their own. We do know that even a successful edit can send a parcel to the wrong house.

**I’d trace order #41 from the saved address to the label printer first.** Check which address the label service received. That tells us which side of the handoff to investigate.

For the retest, change only #41 on a test account. Reopen both orders and print fresh labels. The order and label should agree on Pine St for #41 and Oak St for #42. The account default should stay put, and dispatched orders should still block edits.

[Read the full case](cases/toolkit.md#3-product-journey-audit--changing-a-dispatch-address)

</details>

## Choose a skill

If two problems are competing for the same afternoon, start with [**Product Thinking**](skills/product-thinking/SKILL.md). It picks a starting point and works through the decision with you.

```text
$product-thinking
Fix permissions or add a paid plan?
Of 20 testers, 12 said they’d pay.
12 hit a permissions problem.
We only have the totals. How much
overlap can we count on?
```

Have a specific question? Use the command under each skill’s name in Codex. The links go to the instructions.

| Skill | What’s on your mind? |
| --- | --- |
| [Idea Evaluation](skills/product-opportunity/SKILL.md)<br>`$product-opportunity` | **My script works for me. Should I spend Saturday building checkout?**<br>Test whether someone else can use it without your help. |
| [Product Journey Audit](skills/workflow-diagnosis/SKILL.md)<br>`$workflow-diagnosis` | **The app says “saved.” Did the change stick?**<br>Find the first mismatch and write a test for the fix. |
| [AI Feature Evaluation](skills/ai-product-evaluation/SKILL.md)<br>`$ai-product-evaluation` | **The AI did it in seconds. Why am I still checking every cell?**<br>Count review time, compare with manual work, and decide what to automate. |
| [Growth Diagnosis](skills/product-growth-diagnosis/SKILL.md)<br>`$product-growth-diagnosis` | **Retention is 20%. Should we redo onboarding?**<br>Check who needed the product again before picking a fix. |
| [Pricing Review](skills/pricing-experiment/SKILL.md)<br>`$pricing-experiment` | **A studio needs 20 exports, once. What do I quote?**<br>Draft a one-off quote and see when a subscription wins. |

### When you need to dig deeper

| Skill | What’s on your mind? |
| --- | --- |
| [Product Scope & Integration](skills/product-boundary/SKILL.md)<br>`$product-boundary` | **Should our invoice parser live inside the accounting app?**<br>Decide who approves the invoice and test what happens on a retry. |
| [Domain Mapping](skills/domain-mapping/SKILL.md)<br>`$domain-mapping` | **The warehouse swapped machines overnight. Who cleared it?**<br>Trace the paperwork and plan ten minutes with the night shift. |
| [Evidence Audit](skills/product-evidence-audit/SKILL.md)<br>`$product-evidence-audit` | **Half loved it. Half won’t return. Same half?**<br>Check the overlap and write a headline you can defend. |

### More cases to try

Pick one of the [nine practice cases](cases/toolkit.md). Give your agent the request and inputs, save the follow-up for round two, then [check its reasoning](cases/toolkit.md#review-after-the-run).

- [The spreadsheet looks right.](cases/toolkit.md#4-ai-feature-evaluation--spreadsheet-update) Did the AI preserve the formula?
- [The first-report success rate fell from 68% to 32%.](cases/toolkit.md#6-growth-diagnosis--first-report-vs-repeat-use) How did both channels hold steady?
- [Ten more people bought the product.](cases/toolkit.md#7-pricing-review--capped-exports) Where did the money go?

## Share what happened

This started with my product research capstone and [a plan for a whole app](cases/workbench.md). Then I tried the idea on itself. How much of that app could someone get from the AI agent they already use?

So here’s my first experiment. A folder of Markdown files.

[Open a real-use issue](https://github.com/irisli0926/product-opportunity/issues/new?template=real-use.yml) and tell me what you were about to do, what you did instead, and whether you’d use the skill again. “My usual prompt got me there faster” is useful feedback too. Issues are public, so leave out private details.

## 中文

**订单地址改成了松树街，刚打出来的面单上却还是橡树街。** 如果今天只能改一处，你还会先把「修改地址」的按钮做得更显眼吗？

Product Thinking Skills 是给独立开发者和小团队用的九个开源 Agent Skills。你可以带着一张工单、一段录屏，或者几行问卷数据，和 AI 一起判断先做什么、依据是什么、怎么验证。

[安装后](#install)，在项目里直接问「这个版本可以上线了吗？」就可以开始。也可以把仓库链接和问题一起交给能读取仓库的 Agent。几个方向难以取舍时，在 Codex 里试试这句。

```text
$product-thinking
我写了个脚本，自己用着挺顺手。
两个朋友试过。一个得我帮忙改配置，
另一个只用过一次，最近也没新项目。

周末只剩一天，先接支付，
还是再找个人从头试一遍？
```

也可以直接[按问题选技能](#choose-a-skill)，或拿[第 41 号订单](#try-order-41)试两轮，看看新线索会不会让 AI 改主意。

## License

[MIT](LICENSE)
