Quickstart:

```bash
npx skills add mattpocock/skills --skill=ambition
```

```bash
npx skills update ambition
```

[Source](https://github.com/mattpocock/skills/tree/main/skills/productivity/ambition)

## What it does

`ambition` takes the task you were about to hand an agent and asks whether it's the right task. It looks for the objective behind the request, tags each constraint as real or assumed, and runs four passes (speed, altitude, depth, range) to find what a field-leading expert would do instead. You get three options (**Baseline**, **Elevated**, **Ambitious**) with their costs and risks, a recommendation, and an execution-ready spec for the recommended one.

It never executes the task. It reads what it needs, writes nothing to disk, and stops at the spec, so the decision about what to build stays with you before any work starts. It's inspired by Felix Rieseberg's [How to be more ambitious](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/).

## When to reach for it

Type `/ambition`, or ask the agent to run it — it can start the skill itself when you name it.

Reach for it when a task feels like you're updating the numbers in a template: a report, an analysis, a fix, a deliverable you suspect could be worth far more. If you already know what to build and want the plan's soft spots found, use [grill-me](https://aihero.dev/skills-grill-me) instead.

## Deeper, not bigger

The skill's defining idea is a **deeper** version of the task, not a bigger one. Depth means the expert's raw material and real instruments, not their vocabulary. Range means doing what another discipline does, not role-playing how it talks. Each option has to carry measurable success criteria and an **outside judge**, an independent check that doesn't let the model grade its own work. Anything that only adds surface area gets cut as scope creep, and Baseline is a legitimate recommendation when the evidence says the original task was already right.

## Where it fits

`ambition` is a standalone you can reach for anytime, and it belongs right before execution. Its spec drops straight into an issue for [implement](https://aihero.dev/skills-implement) or another executor. To pressure-test the chosen option further, run [grill-me](https://aihero.dev/skills-grill-me) on it. [ask-matt](https://aihero.dev/skills-ask-matt) routes the whole set.
