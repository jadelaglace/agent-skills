---
name: product-docs
description: Maintain product and system documentation, authority, traceability, and delivery governance across discovery, definition, delivery, real-use recovery, closure, and operations. Use when defining or revising requirements, PRDs, acceptance criteria, design specifications, architecture, development process, status, test traceability, ownership, or human/Agent responsibilities. Preserve user intent, isolate external advice, map the existing authority chain, research real routes when relevant, keep multi-axis progress and evidence honest, propagate only real consequences, and use risk-based validation.
metadata:
  version: "1.0.11"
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

Remain responsible for integrating the returned work into the parent outcome.
Check the result against the relevant acceptance criteria and evidence before
reporting completion. A completed subtask, passing local check, or specialist
return does not by itself prove the whole user outcome. Return a concrete gap to
the responsible route when repair is needed; use `Closure` for status claims
and `Editing` for the scope and strength of the verification.

## Closure

Separate these claims:

```text
intent documented
option or route researched
engineering scaffold present
mechanism tested with fixtures
engineering boundary or gate passed
real authorized path proven
user-visible outcome achieved
accepted and operationally closed
```

Do not collapse independent dimensions such as authorization, input
completeness, registration/readiness, processing, availability, and acceptance
into one `complete` flag. Report the dimensions that matter for the user's
decision.

For repeated or per-item work, preserve explicit `success`, `partial`,
`skipped`, `blocked`, `retryable failed`, `non-retryable failed`, `changed`,
`unchanged`, `inaccessible`, and `removed` outcomes when applicable. Retry only
the affected object, preserve successful work, and make unchanged recollection
idempotent: it must not create a false revision, asset, or fact.

Compilation, file counts, interfaces, or fixture tests cannot by themselves
prove a product workflow or phase complete. Report first what the user can now
do, what evidence supports that claim, what remains, and whether the user has
accepted the result.

At terminal, preserve durable results and unresolved obligations, then mark the
work complete or remove a successful temporary anchor that has no remaining
evidence value. Do not delete unique user wording or completion/recovery evidence.
See [the lifecycle reference](references/intent-plan-lifecycle.md) for capture,
recovery, and cleanup details.

## Editing

Before shared edits, reread current content and ownership. Keep changes minimal;
stop on overlap or unclear execution identity, including forked IDs.

- **Classify:** Identify whether the request changes intent, behavior,
  acceptance, design, architecture, status, or verification.
- **Update:** Change the highest affected authority first.
- **Preserve:** Keep direct wording only where it governs the result.
- **Inspect:** Review downstream roles and update only changed meaning,
  contracts, status, or evidence.
- **Record:** Note important roles reviewed but left unchanged.
- **Validate:** Match checks to authority, blast radius, reversibility, and
  evidence risk. Verify live claims against the real system; run broader gates
  before merge, release, or acceptance.

Report in this order:

```text
user goal and whether it changed
-> current actual progress
-> evidence, status dimensions, and remaining acceptance gap
-> stable architecture direction and boundary impact
-> changed authorities and important reviewed-but-unchanged roles
-> unresolved decisions and next action
```

Keep the work proportional. A delivery update does not automatically rewrite
requirements or architecture, and a local implementation change does not
automatically change product acceptance.
