# satya-pareto-finder

An agent skill for one question: how much intelligence is this task worth?

It turns Satya Nadella's essay ["The Two Frontiers of Intelligence"](https://x.com/satyanadella/status/2129601701812592963) into a working method for designing, reviewing and cost-cutting AI systems. The essay's target is the *cost-to-outcome frontier*. This skill treats that as a Pareto frontier over two axes, total cost and verified outcome, and asks three questions in order:

1. Is the current setup dominated? (Something else gives the same outcome for less, or more for the same cost.)
2. Which point on the frontier is worth paying for? (Stigler: stop where extra cost exceeds extra return.)
3. What would move the frontier outward? (Context, tools, routing, new models.)

This is an independent project. It is not affiliated with or endorsed by Satya Nadella or Microsoft. The skill paraphrases the essay and does not bundle it.

## What is the essay's and what is ours

| From the essay | Added by this skill |
| :-- | :-- |
| The five-step loop: outcome, evals, right-sized intelligence, route by difficulty, keep looping | The Pareto framing: dominance, and the three questions |
| Stigler's rule and the Jevons effect | Hard requirements (such as a latency limit) as filters, not axes |
| The sovereignty test and the economic test | Ignoring differences smaller than the eval's noise |
| The spectrum from decision models to frontier models to tuned models | The break-even rule for a step up |
| | "No evidence, no model pick" and "no invented numbers" |
| | The output template and the habits list |

## Install

```bash
npx skills add ainergiz/satya-pareto-finder
```

This uses the open [skills CLI](https://skills.sh), which installs into most coding agents. Add `-g` to install it for all your projects.

## Licence

MIT. See `LICENSE`.
