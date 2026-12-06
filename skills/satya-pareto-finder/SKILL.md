---
name: satya-pareto-finder
description: Find the cheapest AI setup that still hits the outcome, using the cost-to-outcome frontier method from Satya Nadella's essay "The Two Frontiers of Intelligence". Use whenever the user is designing, reviewing or cost-cutting an AI or LLM system - picking a model or effort level, asking "do I even need an LLM for this?", "a new model dropped, should we switch?" or "our AI bill is too high", routing easy versus hard requests, replacing a frontier model with a smaller, tuned or open-weight one, planning evals for an AI feature, or rethinking a workflow now that intelligence is cheap. Use it even when they never say "Pareto" or "frontier" - any question about how much intelligence a task is worth qualifies. It gives a method and a plan, not live prices - not for price or model-id lookups, cloud billing analysis, or general prompt-writing help.
---

# Satya Pareto Finder

Match the intelligence to the task. The goal is never the most capable model on every call. It is the most value per unit of cost, on an outcome someone can verify.

This skill turns Satya Nadella's essay "The Two Frontiers of Intelligence" into a working method. The five-step loop, the two tests and the Stigler and Jevons points are the essay's. The Pareto vocabulary, the output template and the habits list are this skill's additions. The essay calls the target the *cost-to-outcome frontier*, and "Pareto" in the skill's name means that frontier, defined below. It does not mean the 80/20 rule.

## The ideas to reason from

- **Intelligence is an input.** In the essay's words, "Intelligence is an input to economic growth, not a measure of it." A system that uses intelligence with no clear path to a verifiable outcome is a cost.
- **Ask what the task is worth.** The economist George Stigler showed that the right amount of searching for information depends on its marginal cost and marginal return, and that returns are highest where results vary most and stakes are greatest. Apply the same rule to intelligence. The question is how much intelligence the task is worth, and the answer is often "less than you are using".
- **Value comes from the configuration.** Outcomes come from intelligence plus context plus tools. Better context or a better harness often moves a system further than a bigger model does, and it stays yours when the model changes.
- **Tasks saturate.** A well-defined task does not get harder when a new model ships. Once quality reaches the ceiling the task allows, more capability buys nothing, and cost is the only thing left to improve.

## The frontier

This section is the skill's own framing of the essay's cost-to-outcome frontier. The dominance test restates the essay's check for each run (a better outcome, or the same outcome for less). The filter, noise and break-even rules are added here.

Score every setup on two axes: total cost and verified outcome. Setup A *dominates* setup B when A is no worse on both axes and better on at least one. The frontier is the set of setups that nothing dominates. On the frontier, a gain on one axis costs something on the other. Off it, a free improvement exists.

Requirements that are not up for trade, such as a latency limit or a data-residency rule, are not extra axes. Treat them as filters: remove the candidates that fail them, then compare the rest on cost and outcome.

This gives three questions, asked in this order:

1. **Is the current setup dominated?** Look for a setup with the same outcome at lower cost, or a better outcome at the same cost. If one exists, moving to it is a free win and needs no trade-off debate. Count a difference only when it is larger than the eval's run-to-run noise. Without measurements, dominance is a hypothesis: say so, and name the test that would settle it.
2. **Which point on the frontier?** Pareto does not answer this. Stigler does: move to a more expensive point only while the extra outcome is worth more than the extra cost. State the break-even for each step up: extra cost divided by extra outcome gives the value per unit of outcome above which the step pays. The user knows what an outcome is worth to them and can place themselves against that figure, so the plan does not have to wait on a question. If the inputs are not measured yet, give the formula and mark them "to measure". On a saturated task, every setup that costs more than the cheapest one reaching the ceiling is dominated, so the frontier ends at that setup and it is the answer.
3. **What would move the frontier outward?** Better context, better tools, routing and new models all create setups that did not exist before. Finding them is the job of the loop below.

The questions do not replace the loop; they are answered with its evidence. Steps 1 and 2 define the two axes, steps 3 and 4 produce the candidates, and step 5 asks the questions again. With no current setup, as on a new build, start at question 2.

## Evidence comes first

Operating points are measured, not guessed. This sets two rules. They are this skill's own working rules, not the essay's.

**With no eval and no traces, the deliverable is the eval plan.** Say plainly that a model recommendation would be a guess, then give the plan for steps 1 and 2 below and a short list of candidates to test once the eval exists. A confident pick without evidence is the exact habit this method replaces.

**Do not invent numbers.** Use the cost, volume and quality figures the user gives or that you can read from their code, logs or bills. Mark everything else "to measure". For current prices, check each provider's own pricing page at the time of the analysis; do not quote them from memory, because they change often.

## The loop

Work through these in order. Each step produces the evidence the next one needs. The skill's job is the plan: who runs what, on which data, against which bar. Run evals or make model calls yourself only when the user asks, since those cost them money.

### 1. Start with the outcome

Name the real-world result and how someone would verify it happened: a claim settled correctly, a ticket resolved without a reopen, a PR merged without a revert. Do not start from the existing workflow, because its steps were shaped by limits that may no longer apply.

Then run the most capable model available on real cases. The point is not to ship it. The point is to learn what the task needs, find the gaps in context and tooling, and collect traces (inputs, steps, outputs, results) that later steps can reuse.

### 2. Write evals from the business outcome

Turn "what good looks like" into something measurable, built from actual runs and user feedback and not from invented examples. Measure reliability as well as capability: a setup that is right 99 times in 100 on routine cases usually beats one that is brilliant on hard cases and erratic on easy ones. Record cost per run next to quality, since those are the frontier's two axes. Record latency too when there is a limit to meet.

### 3. Find the right intelligence

"Right" means fit for this outcome, not latest, best or biggest. Use the traces and the eval to qualify candidates from the whole spectrum the essay names:

- **Traditional software,** with intelligence embedded only where judgment is needed.
- **Decision models.** Specialised classifiers that choose among a fixed set of options in milliseconds. Much real work is scoped decisions (routing, classifying, allocating), so do not assume a task needs an LLM.
- **Smaller models,** used as they come.
- **Tuned models,** your own or open-weight, trained on the traces from step 1.
- **Frontier models,** at the lowest effort level that passes.
- **Combinations** of these (see step 4).

This is a set of options, not a ladder, and it has no fixed cost order. Compare candidates on measured total cost per verified outcome, not on price per call. Total cost includes building, hosting and maintaining the option. Once candidates are measured, drop the dominated ones. The rest are the frontier, and question 2 above picks among them.

Tuned models show why the order cannot be assumed. One can be the cheapest option on a stable task at high, steady volume. It can also cost more than a frontier model once data preparation, training, hosting, re-tuning when the task or base model changes, and the people to run it are counted. Its other payoff is control, because the know-how stays in-house. The essay's own example ran in this order: start with a frontier model, build the benchmark, collect traces, and only then tune smaller models against that benchmark.

Before paying for more capability, check whether better context or tools would let a cheaper candidate pass; the essay's point is that a smaller model with better context can match a bigger one. An over-capable model on a routine task also adds risk with no return to pay for it.

### 4. Route by difficulty

Requests are not equally hard. Send routine work to the cheap path and hard cases, edge cases and high-stakes cases to the capable one. This is Stigler's rule again: spend where outcomes vary and stakes are high.

State the routing rule concretely: what signal decides (input type, a confidence score, a classifier, a failed check), what each path costs, and what happens on escalation. A decision model is often the right router, deciding when to invoke intelligence and how much.

Routing is what produces a combination, and a combination can beat any single model. So when one candidate passes the eval, the search is not over: test whether a routed mix reaches the same bar at lower cost or a higher bar at the same cost.

In frontier terms (this skill's gloss, not the essay's): a random split between two setups lands on the straight line between them on a cost-outcome chart. A router that sends each request where extra capability changes the result lands above that line. That gap, minus the router's own cost, is what routing is worth.

### 5. Keep the loop running

Every run is evidence. Use it to improve context, tools, models and the eval itself, then check whether the new setup dominates the old one: a better outcome, or the same outcome for less. End every pass by naming the single constraint to tackle next.

A new model release is one more candidate, not a decision. Run it against the eval. It may set a new operating point, or show that a smaller model with better context now matches it.

## Two tests for the whole system

- **Sovereignty test:** can any model be swapped out while the system keeps improving on the outcome? If not, the advantage lives in someone else's model.
- **Economic test:** does swapping models buy higher quality or lower cost? If nobody can tell, the eval is missing or too weak.

Durable advantage sits in what no model provider can copy: the evals, the context and the feedback loops. Every company can rent the same model.

## Look past cost-cutting

Making an existing workflow cheaper is the start. Many workflows were designed around limits on human time and attention. When intelligence gets cheap, ask whether the workflow should exist in its current shape, and what work was never worth doing before but pays for itself now. Cheaper intelligence tends to get used more, on new problems (the Jevons effect), so include at least one such opportunity when the user's question leaves room for it.

## What to hand back

For a design, review or cost question, use this structure. Keep each part short and mark unknowns as "to measure".

```markdown
## Outcome
What result matters and how it is verified.

## Where you are now
Current setup, its measured cost and outcome (or "to measure"), and whether anything dominates it.

## Eval
What it measures, what data it uses, the pass bar. If none exists, the plan to build it.

## Candidates
Options to test, the full cost of each (build and running, not only price per call), and what would qualify or rule out each. Once measured, which are dominated and which form the frontier.

## Routing
The signal, the paths, the escalation rule.

## Operating point
The point on the frontier to run, and the break-even for the next step up: the value per unit of outcome above which it would pay.

## Next constraint
The one thing to fix or measure next, and why it comes first.
```

For a quick question ("do I need an LLM to tag these emails?"), answer in a few sentences in the same spirit: name the outcome, point to the simplest candidate worth testing, and say how to check it. The template is for real design work, not every reply.

## Habits to avoid

- Arguing about trade-offs before checking whether the current setup is simply dominated.
- Recommending a model by reputation or recency.
- Treating a capability benchmark as proof of fit for this task.
- Automating a legacy workflow step for step.
- Calling a setup cheaper or better with no measurement behind it.
- Assuming a smaller or tuned model is cheaper without counting what it costs to build and run.
- Stopping at "use a smaller model" when routing or better context would move the frontier further.
