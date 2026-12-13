---
name: product-docs
description: Maintain product and system documentation, authority, traceability, and delivery governance across discovery, definition, delivery, real-use recovery, closure, and operations. Use when defining or revising requirements, PRDs, acceptance criteria, design specifications, architecture, development process, status, test traceability, ownership, or human/Agent responsibilities. Preserve user intent, isolate external advice, map the existing authority chain, research real routes when relevant, keep multi-axis progress and evidence honest, propagate only real consequences, and use risk-based validation.
metadata:
  version: "1.0.12"
---

# Product Docs

Keep user intent, product behavior, acceptance, design, implementation
boundaries, delivery status, and evidence distinct. Start from the outcome the
user values, then maintain the smallest coherent document chain that can govern
delivery. Use this priority when deciding what to read and what to report:

```text
direct user intent and current requirements
-> plan and actual progress
-> acceptance criteria and completion evidence
-> stable architecture direction
-> local design and implementation detail
```

Do not let downstream technical detail displace the user's purpose, current
position, or definition of success.

## Capture

When new user input changes, corrects, questions, or governs ongoing work,
persist it before searching backward, analyzing, editing implementation, or
continuing an older plan. Classify it first so `docs-first` does not pollute the
wrong authority:

- Put product-specific intent, value judgments, corrections, and genuinely open
  product questions append-first and verbatim in the repository's recovery
  evidence when that role exists. Do not clean, summarize, or promote them first.
- Put an interpreted current product decision in requirements only after it is
  actually decided; do not promote a question or an Agent recommendation.
- Put cross-project working agreements, process corrections, and general
  follow-up obligations in the primary plan or progress control, not in product
  requirements or product wording evidence. If the input changes the running
  route, update the current item; otherwise insert it at the top of a bounded
  next-start queue without silently displacing the running task. Propagate it to
  an applicable shared Skill or process authority when the user requests reuse.
- Put run facts and concrete completion state only in live status or evidence.

Keep current work and its next authorized action in the existing progress record;
capture new user input there before acting on it. On context loss or resume,
follow the [single recovery rule](references/intent-plan-lifecycle.md#resume-work).

## Evidence

When a product or architecture decision depends on current external facts or
existing routes, use the current research capability—Babata Research when
available—to answer a specific decision question before designing. Product Docs
owns the question, its relevance, and the resulting decision; the research
capability owns search, source reading, and evidence with limitations. If it is
unavailable, use the host's native research tools and report the gap. Do not
duplicate search procedures here.

Read `references/governance-rules.md` when a decision affects data ownership or
writers, route availability, provenance or recovery, security, system
boundaries, or the route's evidence maturity. It owns those durable constraints.

Prefer this implementation order:

```text
proven existing capability
-> thin invocation or normalization
-> narrow implementation for a demonstrated gap
-> manual fallback when normal routes are unavailable
```

Verify the selected route when access permits. Search results, repository names,
fixtures, and fallback success do not prove the normal route works; preserve the
actual evidence level and limitations.

## Authority

### Source

Use the repository's existing authority map and read only sources needed for
this decision. Keep direct user intent, current interpretation, adopted choices,
and external advice distinct. The latest explicit user direction overrides an
older conflicting decision. Keep one current authority per fact. For a new or
empty repository, use `references/greenfield-init.md`.

### Ask

The user owns goals, priorities, success criteria, final acceptance, value
tradeoffs, and materially irreversible decisions. Ask early when ambiguity is
substantial enough to change the outcome, scope, or decision owner. First infer
from the user's request, relevant context, and current project state. Make
reasonable choices for routine, reversible details without interrupting. If a
material ambiguity remains, ask before dependent work begins; do not guess
through it or wait until substantial work is done. Continue safe, independent
work while awaiting the answer.

### Propagate

Update the authority whose meaning changed and only downstream records affected
by that change. Keep current truth, reusable behavior, live progress, and
historical evidence in their existing roles. Read `intent-preservation.md` when
substantially changing requirements; read `document-chain.md` when creating,
moving, splitting, combining, or renaming authorities.

## Orchestration

### Route

Default to completing the task directly. Delegate only when a specialist Skill
or genuinely independent parallel work is likely to improve the result. Do not
route merely because a Skill exists, and do not force every task through a
multi-agent workflow.

When delegation is useful, discover and read the selected specialist's actual
`SKILL.md` in the current environment. Pass only the relevant goal, constraints,
acceptance criteria, existing context, and change scope. The specialist owns
its professional procedure; this section owns only the routing decision.

### Verify

Confirm the returned work addresses its delegated scope and integrate it into
the parent task. Return concrete gaps to the responsible route when useful.
Whole-outcome status belongs to `Closure`; verification depth belongs to
`Editing`.

## Closure

Report the highest state actually reached, the evidence for it, and the remaining
gap. Distinguish research, implementation, verification, a proven real path,
user-visible outcome, and user acceptance when those distinctions affect the
claim. A file, interface, or passing test alone does not prove the user outcome.

Keep engineering verification separate from user acceptance; the user owns
final acceptance. For multi-item work, summarize partial and failed outcomes
when they affect the user's decision.

Keep durable outcomes and unresolved obligations in their proper authorities.
Use [the lifecycle reference](references/intent-plan-lifecycle.md) for recovery
and temporary-anchor cleanup.

## Editing

Update the highest relevant authority first, then propagate only consequences
that change downstream meaning. Preserve unrelated ownership, wording, and
history. Before shared edits, check current content and ownership; reconcile
overlap instead of overwriting another writer's work.

Validate the changed artifact and any live claim at a level proportionate to
risk and impact. Report what changed, what was checked, and any material gap;
do not rewrite requirements or architecture for a delivery-only update.
