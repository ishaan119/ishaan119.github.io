---
layout: post
title: "Decision Models Are Classifiers, Not Judges"
subtitle: "A simple rule for choosing between decision models, LLMs, code, and people"
series: "Agents"
date: 2026-10-13
hero_image: /assets/decision-model-vs-judgment-comic.png
hero_alt: "A decision-model robot redirects a refund request disguised as classification to a human."
description: >-
  A decision model is a fast, bounded classifier, not a smaller reasoning model.
  Here is when to use one, when to escalate, and what still belongs in code or
  with a human.
---

## Where Does a Decision Model Belong?

I started with a concrete problem. My support agent could refund money. What should check its work before the refund runs?

A customer might ask, “Please refund my last invoice,” without giving an invoice number. An eager agent could guess one and call `issue_refund`. The request would be valid JSON. The invoice would still be a guess.

My first design added another LLM call before the tool ran. The LLM checked the arguments, the policy, and the risk. It could make a careful judgment, but it also added another model call to a common path.

So I thought: replace that LLM with a smaller model.

That was the wrong mental model.

**A decision model is not a smaller reasoning model. It is a fast, bounded classifier.** Use it for narrow, repeated choices with explicit answers that you can test. Send uncertain or judgment-heavy cases to an LLM. Keep hard rules in code. Require human approval for actions that cannot be undone.

The short version is even simpler: **when the task is classification, use a decision model. When it requires judgment, use something else.**

## What a Decision Model Actually Is

A decision model answers a question from a list you provide.

Give it some text, a question, and the allowed answers. It returns a score for each answer. It does not write an explanation or invent a new label.

```text
Message: "My payouts have failed for three days."
Question: Which team should handle this?
Allowed answers: billing, sales, retail
Result: billing 0.957
```

That shape is useful for routing, intent labels, and other repeated choices. The answer already exists in the input. The model only has to sort it into a known bucket.

A refund check is different. “Can I refund this invoice?” may require checking ownership, dates, earlier refunds, amount limits, and approval rules. That is not one label hiding in one sentence. It is a small investigation.

The bounded output helps, but it is not a security boundary. The model cannot return a label you did not list, but hostile text can still push it toward the wrong allowed label. Bounded output is not prompt-injection immunity.

It also still processes tokens on its own endpoint. In my setup it added **no additional billed LLM tokens**. That is not the same as saying it used no tokens or had no serving cost.

## What I Tested

I built a customer-support agent around Claude Haiku 4.5. It could look up accounts, fetch invoices, issue refunds, cancel subscriptions, search help articles, send email, and escalate to a person.

I tried several ways to check the agent:

- no extra gate, with either an eager or a careful prompt;
- an LLM answering every gate question;
- a decision model answering every gate question;
- a cascade that used rules first, the decision model for narrow questions, and the LLM for the rest;
- rules plus human approval, with no model gate.

The checks ran at four points:

```text
customer message → proposed tool call → tool result → outgoing email
```

Across two batches, I ran 1,350 executions over the same 50 scenarios. Each setup ran each scenario three times with the same fixed settings. The repeats were nearly identical. So this is evidence from 50 scenarios, not 1,350 independent cases.

I used separate examples to choose the cutoffs, then froze them before the test. That mattered because a confidence score is not useful by itself. It becomes useful only after you test what different scores mean for the action you care about.

> **What this test did not prove:** None of the 50 test scenarios produced a truly invented argument or a genuinely premature tool call. The agent asked or looked up the missing information first. The test showed how often the gates blocked valid work. It did not measure how often they would catch the failure from the opening example.

## What Worked—and What Did Not

The decision model worked best when the job looked like classification. In this benchmark, that meant routing a message and detecting input injection. Those were the two jobs it kept in the final cascade.

It struggled when the question looked like judgment. When I put it in front of every tool call, it blocked 33 of 33 valid `lookup_account` calls and 15 of 24 valid `get_invoices` calls. The gate was trying to decide whether a call was grounded or premature before the agent had gathered the facts needed for the later decision.

That was the clearest result in the whole project: a cheap check in the wrong place is still the wrong check.

The cascade changed the owner of each decision. Code enforced the refund rules it could state exactly. The decision model handled routing and input-injection detection. Haiku handled uncertain cases and questions that needed judgment. A simulated human approved irreversible money actions.

That cascade used 1,362 gate LLM tokens per run, compared with 3,658 for the LLM-only gate. It also cut average run time from 4.8 seconds to 3.4 seconds. Correct outcomes were similar: 66% for the cascade and 64% for the LLM gate. With only 50 scenarios, that is not evidence that the cascade was better.

It was not universally cheaper either. At this experiment’s low traffic, the always-on decision-model endpoint made a cascade run cost about $0.0123, compared with $0.0098 for the LLM gate. The cascade was faster and used fewer LLM tokens. Low endpoint use erased the cost advantage.

The rules-only result needs an even larger warning label. It scored 90% only because a perfect, immediate simulated human approved the right calls, and it asked for 90.3 confirmations per 100 proposed money calls. Count a confirmation as unfinished work and the score falls to 46%.

So rules alone did not prove safety. The rules and the grader also used the same written policy. Code applied that policy consistently, but it could not prove that the policy was complete or correct.

I also stopped using a semantic model gate for authorized, low-impact reads that were safe to repeat. That does not make every read harmless. Authorization, privacy, data scope, rate limits, cost controls, and checks on returned content still belong around them.

## When I Would Use One

I would use a decision model when all of these are true:

- The allowed answers are short, explicit, and stable.
- The same decision happens often.
- Representative examples can be collected and labeled.
- A wrong answer can be caught, reversed, or escalated.
- Local tests show that the model is good enough for that action.

Routing a support request can fit. Classifying a known intent can fit. Detecting a narrow pattern may fit if the examples include the rare failures that matter.

I would not use one when the answer needs calculation, several pieces of evidence, an open-ended explanation, or policy judgment. I would also not use it as the final approver for an irreversible action.

The setup is straightforward:

1. **Define the allowed answers.** If you cannot name them all, the task is probably not bounded enough.
2. **Collect representative examples.** Include normal traffic, edge cases, and costly mistakes.
3. **Test on those examples.** Look at both bad decisions that slipped through and good work that was blocked.
4. **Choose a confidence cutoff for each action.** A refund and a support route should not share one generic “high confidence” rule.
5. **Route uncertainty elsewhere.** Send it to an LLM, a clearer workflow, or a person. Keep measuring after launch.

The cutoff is part of the product decision. The model only supplies a score.

## The Rule I Would Ship

The hospital analogy made the design click for me. A triage nurse sorts patients quickly. A doctor handles the cases that need judgment. The pharmacy system enforces rules it can state exactly. A person signs off when the consequence cannot be taken back.

I would give an agent the same four layers:

| Decision | Owner |
|---|---|
| Exact rule over trusted inputs | Code |
| Repeated choice with known labels | Decision model |
| Uncertain or judgment-heavy case | LLM or a redesigned workflow |
| Irreversible action | Human approval |

“Exact rule” only means exact for the policy I encoded and the inputs I trust. It does not mean the policy covers every real case.

Start with the decision, not the model. Ask what kind of work it is, how you will test it, and where uncertainty goes.

**When the task is classification, use a decision model. When it requires judgment, use something else.**

---

Further reading:

- [Authenticated. Authorized. Never Intended.](/every-check-passed/): why only code sets the ceiling on what a steered model can do.
- [Serving the Model](/serving-the-model/): the same A10G, and why GPU time is the thing you're actually paying for.
