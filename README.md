# Product Thinking Skills

Nine open-source skills for product reviews in Codex and other AI agents. Ask **“Is this ready to ship?”** and your agent can try a real user task, reproduce a failure and show you what to fix first.

[Install](#install) · [Try it](#try-a-product-review) · [All 9 skills](#choose-a-skill) · [中文](#中文)

## My drawing app reported 19/19. It missed the end of the line.

I asked Codex to review my app using these skills. It drew a test line with a faint tip, imported it and compared the result with the original.

![In this redrawn example, the original line continues in light gray. The traced result stops early but reports 19/19.](assets/19-of-19.svg)

The app traced all 19 segments it detected. It never detected the faint tip. **Even “View original” cropped it out** because the app used the trace to decide how much of the drawing to show.

I changed the app to show the full original and flag strokes it might have missed. Artists can preview those strokes and choose what to keep. That little drawing became a regression test.

<details>
<summary>How Codex found it and what the fix changed</summary>

I used [Product Journey Audit](skills/workflow-diagnosis/SKILL.md) and [Evidence Audit](skills/product-evidence-audit/SKILL.md) together. Codex compared the trace with the input it had created, then measured how much of the original the app actually showed.

| On the same test drawing | Before | After |
| --- | --- | --- |
| Did the default trace include the faint end? | No | No |
| Could the artist see the whole original? | No | Yes |
| Did the app point out the omission? | No | Yes, with a preview to recover it |

The diagram above illustrates a real review. In three later runs on the same build, none of the agents rediscovered the missing tip, including the one with these skills available.

</details>

## Try a product review

After [installing](#install), open your project in Codex. Tell it what the user needs to do.

```text
Is this ready to ship? A customer needs
to export a project today so a teammate
can edit it tomorrow.
```

With a working copy, the agent can export the file, reopen it and try to change one thing. Can the teammate still edit the text? Did the layout survive? With only a screenshot or support ticket, the agent can suggest a test and tell you what remains unverified.

To request the same two skills explicitly, use `$workflow-diagnosis` and `$product-evidence-audit`. If you're sharing this repository by link, tell your agent which product to review and ask it to use the [Product Journey Audit](skills/workflow-diagnosis/SKILL.md) instructions.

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

No project handy? Try a fictional support ticket. See if your agent changes its recommendation when the warehouse sends new evidence.

<details>
<summary>Try the two-step address change exercise</summary>

![Order 41 exercise. A parcel labeled Oak St heads toward the wrong address.](assets/order-41.png)

Paste this into Codex.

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
</details>

## Choose a skill

If you're weighing two priorities, start with [**Product Thinking**](skills/product-thinking/SKILL.md). It picks a starting point and works through the decision with you.

```text
$product-thinking
Fix permissions or add a paid plan?
Of 20 testers, 12 said they’d pay.
12 hit a permissions problem.
We only have the totals. How much
overlap can we count on?
```

You can also use these skills to evaluate a feature idea, investigate a drop in retention or test a pricing change. Click a name to read the instructions, or use the command below it in Codex.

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

I put the review methods in Markdown files so other builders could try them in their own projects.

[Open a real-use issue](https://github.com/irisli0926/product-opportunity/issues/new?template=real-use.yml) and tell me what you were about to do, what you did instead, and whether you’d use the skill again. “My usual prompt got me there faster” is useful feedback too. Issues are public, so leave out private details.

## 中文

Product Thinking Skills 是九个开源的 AI Agent 技能。独立开发者和小团队可以用它们让 Codex 实测用户能否完成任务，判断上线前先修什么，或评估新功能值不值得做。

### 明明显示 19/19，为什么还少了一截线？

我请 Codex 用这套技能检查一个绘图工具是否完整。它自己画了一条尾端很浅的线，导入后发现，工具识别出的 19 段线全描完了，浅色尾笔却压根没被算进去。更麻烦的是，点「查看原图」时，工具按识别结果裁图，用户连漏掉了什么都看不到。

我据此改了核对界面。现在用户能看到完整原稿，预览可能漏掉的笔画，自己决定是否保留。这张测试图也进了回归测试。默认描线仍会漏掉那一截。上方是根据这次真实审查重绘的示意图。

### 怎么用在自己的产品上？

[安装后](#install)，打开项目，直接说出你要交付的结果。

```text
现在可以上线了吗？用户今天导出的项目，
同事明天还要接着改。
```

想指定案例里的两项技能，可以在问题前加上 `$workflow-diagnosis` 和 `$product-evidence-audit`。也可以[按问题选技能](#choose-a-skill)，或用[订单改址练习](#try-order-41)试一遍。

## License

[MIT](LICENSE)
