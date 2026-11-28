---
name: ambition
description: Challenge and elevate a task before it runs — across speed, altitude, depth, and range — and hand back an execution-ready spec.
disable-model-invocation: true
---

# Ambition

The user hands you a task. Before anyone executes it, find out whether it is the right task, and what a field-leading expert would do instead. The aim is a **deeper** version of the task, not a bigger one.

This skill is **read-only**. You investigate — read files, data, docs, history — but you never execute the task and never modify project files. Your deliverable is a spec in the conversation.

Ground every claim in **evidence**: something you read, ran read-only, or can cite. Mark anything you could not check as an **assumption**. An idea with no evidence behind it and no way to test it is brainstorming — drop it.

## 1. Find the objective

State the task as given, then the **objective** behind it: what should be true in the world once it's done — the goal behind the goal. The proposed solution is one hypothesis for reaching the objective, not the objective itself.

Read whatever context is at hand to pin it down. If the objective is still genuinely ambiguous after reading, ask the user **one** question with your recommended answer, and wait.

Done when: the objective fits in one sentence and names an outcome, not an activity.

## 2. Challenge the constraints

List every constraint the task carries, stated or implied (tool, format, scope, deadline, data source, method). Tag each:

- **Real** — you can point to its source (the user said so, a contract, the code, a law).
- **Assumed** — inherited habit or guesswork. Say what dropping it would unlock.

Done when: every constraint is tagged, and each assumed one has its unlock stated.

## 3. Run the four passes

One short pass per dimension. Each yields concrete moves, or "nothing here" — an empty pass is a valid result.

- **Speed** — the same work in less time. Note only what's obvious (automation, reuse, parallelism); this dimension needs little creativity.
- **Altitude** — move up from the task to the outcome. Ask "what should happen next?" Could the work become a durable loop that keeps the outcome true, rather than a one-off? (Fix a crash → keep the app crash-free.) Name what the loop would need access to. Altitude fits outcome-driven work; it fits creative work poorly.
- **Depth** — work the way the best practitioner in the field would. Answer, specifically:
  1. What would a top professional do here that the task doesn't ask for?
  2. What is the **rawest material** they'd start from (primary data, source records, logs, original texts) rather than a summary of it?
  3. Which named **methods and instruments** would they use? The real instruments of the field, not the vocabulary of the field.
  4. Which assumption baked into the task should be reproduced from raw material before you build on it?
  5. Could the work produce **new knowledge** — something an expert would learn from?
- **Range** — replace the task's nouns with verbs: what is this work actually *doing*? (A quarterly review deck → "getting busy people to believe a cause-and-effect story and decide under uncertainty, in 30 minutes.") Which other disciplines are good at that verb? Bring in what each one *does*, never a role-play of how it talks — "do what a short seller does to research a position", not "write like a short seller". Include a **red team**: who would try hardest to prove the result wrong, and how.

Done when: all four passes are written, and every move in them cites evidence or is marked as an assumption.

## 4. Define success and the outside judge

For the objective, write **measurable success criteria** — numbers, thresholds, observable states. Then name the **outside judge**: an independent check that does not rely on the executor grading its own work (a test suite, held-out data, a benchmark, a reproduction on a clean machine, a domain expert, a real user metric). Never let the model judge itself.

Done when: every criterion is checkable by the named judge, without the executor's say-so.

## 5. Build three options

| Option | What it is |
| --- | --- |
| **Baseline** | The task as given, tightened by what steps 1–4 found. |
| **Elevated** | A substantially better approach to the same objective — the strongest depth/altitude moves. |
| **Ambitious** | A fundamentally different approach with potentially outsized payoff. Different in kind, not Elevated with more items. |

For each, give: the approach in two or three sentences, success criteria, outside judge, feasibility, implementation complexity, cost (time, money, access), expected impact, and the main risk. Keep every option to moves that serve the objective; anything that only adds surface area is **scope creep** — cut it. Pick unreasonable-but-checkable targets where the evidence says they're reachable; never inflate scope to look ambitious.

Done when: the three options are genuinely distinct, and each one's cost and risk are stated as concretely as its upside.

## 6. Recommend and write the spec

Lay out the trade-offs in a few sentences — what each step up buys and what it costs. Recommend one option and say why, including when you'd pick another instead. A recommendation of Baseline is a valid outcome when the evidence says the task was already right.

Then write the **execution-ready spec** for the recommended option, in this exact shape, ready to paste into an issue or hand to an executor agent:

```markdown
## Goal
<the objective, one or two sentences>

## Scope (in/out)
- In: <...>
- Out: <... — including the moves from the other options that were deliberately left out>

## Approach
<the chosen option: raw material, methods, instruments, steps at the level an executor needs>

## Acceptance criteria
- [ ] <measurable, checkable>

## Validation
<the outside judge and exactly how to run it>

## Blockers
<None | missing access, data, decision, approval — concrete only>

## Dependencies
<None | concrete prerequisites>

## Risk
<main risks and their mitigation>

## Execution mode
<Agentic | Manual — and why>

## Assumptions to verify first
<every unchecked assumption the spec rests on, each with how to check it>
```

Offer to rewrite the spec for a different option if the user prefers one. Then stop: execution belongs to whoever runs the spec next.

Done when: the spec has every section filled (or an explicit `None`), every acceptance criterion maps to the Validation judge, and nothing has been executed or written to disk.
