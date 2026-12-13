---
name: product-docs
description: Maintain product and system documentation, authority, traceability, and delivery governance across discovery, definition, delivery, real-use recovery, closure, and operations. Use when defining or revising requirements, PRDs, acceptance criteria, design specifications, architecture, development process, status, test traceability, ownership, or human/Agent responsibilities. Preserve user intent, isolate external advice, map the existing authority chain, research real routes when relevant, keep multi-axis progress and evidence honest, propagate only real consequences, and use risk-based validation.
metadata:
  version: "1.0.8"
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

### Decisions

Unless the user specifies another model, the user owns requirements, priorities,
success criteria, product-scope completion, final acceptance, value tradeoffs,
and irreversible choices with material product, security, legal, financial, or
data-authority consequences.

### Mode

Before assessing, reporting, or editing:

- **Discover:** Read local instructions and find the repository's authority
  index or equivalent. Do not assume filenames or one file per role.
- **Locate:** Find current-work and evidence entry points when recovery is
  needed. Add navigation only when documentation setup requires it.
- **Identify:** Select the lifecycle mode: discovery, definition, delivery,
  real-use/recovery, closure, or operations.
- **Classify:** Name the highest affected role: intent/requirements, product
  behavior, plan/progress, acceptance/evidence, architecture, design, or
  verification.
- **Assign:** Distinguish user decisions from routine Agent work.
- **Read:** Start with the highest affected authority before its
  downstream interpretations.
- **Minimize:** Use the smallest source set that can answer the request; expand
  only when a real semantic dependency appears.

Use this routing guide:

| Task | Start with | Expand only when needed |
| --- | --- | --- |
| Change intent or requirements | Latest direct wording and current requirements | Product behavior and acceptance |
| Update plan or progress | Primary live status and relevant acceptance | Verification or real-use evidence |
| Judge completion | Acceptance criteria and completion evidence | Requirements and verification cases |
| Research an external route | Decision question and affected requirement | Evidence anchor |
| Change architecture direction | Requirements, acceptance, and current architecture | Evidence anchor or implementation when relevant |
| Repair local wording | Target section and its direct authority | Downstream roles only if meaning changed |
| Create or reorganize documents | Authority index and neighboring roles | Full chain only when boundaries change |

Lifecycle mode changes delivery emphasis, not product truth. A mature product in
closure or recovery should not be pushed back into broad architecture discovery
because a local implementation choice is imperfect.

When sources conflict, use this order unless the repository defines a stricter
one:

```text
latest direct user instruction
-> current product authority
-> explicitly adopted decision
-> external reference
-> implementation convenience
```

For an empty or newly initialized repository, read
`references/greenfield-init.md` and choose the smallest authority chain before
generating documents. Keep this route conditional; an established repository
keeps its existing chain.

### Intent

Keep these categories visibly distinct:

```text
direct user wording and value judgment
current interpreted requirements
external research, advisor, or AI suggestion
implementation candidate
explicitly adopted decision
```

- Treat the latest direct user instruction as higher authority than older
  requirements. Preserve genuinely open choices as open.
- Keep requirements readable and current. Do not turn them into a transcript,
  sprint plan, architecture inventory, or technology argument.
- Preserve concrete priorities, examples, corrections, and unresolved tension
  when removing them would narrow what the user wants.
- If raw wording is retained, select exact attributable excerpts that preserve
  decisions, values, examples, or corrections. Raw evidence detects drift; it
  is not a second current requirements authority.
- Do not silently rewrite, translate, or attribute an Agent or AI summary to
  the user. Keep enough date and source context to distinguish direct wording,
  external material, and later interpretation.
- Keep external material labeled until the user or an authorized decision
  process adopts it. An external language, framework, model, or workflow
  recommendation is not a product decision by proximity.

Read `references/intent-preservation.md` before accepting a new or substantially
rewritten requirements authority.

### Chain

Map existing files to roles rather than forcing a numbered template. A common
direction is:

```text
requirements / intent
  -> product behavior or PRD
  -> observable acceptance
  -> interface design when applicable
  -> architecture and ownership
  -> delivery process and live status
  -> verification cases and evidence
  -> implementation
```

For each authority, make its purpose, exclusions, upstream basis, downstream
consumers, and update trigger discoverable through an index, opening, headings,
or links.

- Give each fact one primary authority. Reference or interpret it elsewhere;
  do not maintain competing editable copies.
- Keep one primary source for live plan and progress.
- Keep reusable operating behavior in product authority and concrete execution
  facts in live status or evidence. A preview/dry-run, pilot mode,
  template/profile, or complete processing of an authorized scope can be
  repeatable product behavior; a particular run, denominator, batch, accepted
  instance, or completion claim is not.
- Local instructions and working notes provide operational context unless the
  repository explicitly makes them product authority.
- Put current truth and the reader's next decision before history and detailed
  evidence. Move useful history to a supplement when it obscures the decision
  path.
- Split when authority, primary reader, update cadence, reusable contract, or
  historical evidence creates a durable independent boundary.
- Keep material together when it shares authority, reader, and cadence and must
  be read continuously. Do not split merely because a file is long.
- Keep candidate plans and adopted decisions visibly different. A candidate
  supplement cannot silently become current architecture or requirements.
- Do not let a specialized pilot narrow the general product or Skill authority
  to one dataset, source, customer, course, or other trial instance.
- Do not create a document, layer, identifier, trace matrix, service, or formal
  handoff that cannot prevent meaningful drift or support a real decision.
- Create a design specification only when a user-visible or interactive
  interface exists; do not invent UI scope to fill a template.

Read `references/document-chain.md` before creating, renaming, renumbering,
moving, splitting, combining, or substantially reorganizing authority
documents, and before repairing their navigation.

## Orchestration

### Specialists

Keep product goals, observable acceptance, authority, and evidence traceability
here. When the affected scope needs specialist work, check for an available,
applicable Skill before routing:

- [architecture](../architecture/SKILL.md): architecture, technical choices, interfaces,
  non-functional targets, test strategy, and architecture review.
- [code-quality](../code-quality/SKILL.md): function and data contracts, naming, context lifecycles,
  error/resource handling, unit tests, static checks, and code review.
- [design-standards](../design-standards/SKILL.md) (设计规范): moodboards, adopted design principles,
  standards libraries, templates, visual self-checks, and refinement.

Locate and read the selected specialist's actual `SKILL.md` before using it;
the links above resolve this installation. In another environment, discover by
name instead of assuming these paths. Skill availability alone does not prove
its gates passed. Report missing specialists or material verification gaps and
use available methods within scope; do not invent invocation or passage.

Pass only relevant goals, acceptance, existing constraints, and change scope.
Each participating layer owns a delivery loop: issue its constraints and
acceptance criteria, receive downstream results, verify its own claims, and
return conclusions, evidence, and gaps upstream. Architecture closes functional
unit and integration acceptance; design, when applicable, closes visual
acceptance on actual outputs; code closes implementation, review, testing, and
repair against received contracts. Product receives these results and verifies
the whole user outcome, preserving the user's final acceptance authority.
Routing alone or a downstream pass does not close the upstream loop. Return
gaps to the responsible layer for repair and verification; do not equate code
tests, functional acceptance, visual acceptance, and whole-product delivery.
Specialists may be invoked directly with necessary upstream context.
Do not force every task through every specialist or duplicate their detailed
rules here. Read [the specialization plan](references/quality-specialization-plan.md)
only when planning or implementing these extensions; it is not an execution
contract or permission to start unrelated work. The installed specialist Skills
own their professional procedures; this entry owns product routing and return.

### Responsibilities

Agents should own the routine delivery burden:

- measure, maintain, and report evidence-backed live status and observed
  progress without promoting them to product completion or acceptance;
- compare implementation options using evidence from the Evidence section;
- make reversible technical choices within established boundaries;
- implement, review, test, and gather evidence;
- report progress and gaps in the user's outcome language.

Once the user has given a clear authorized scope, let the Agent navigate,
collect, retry, and converge without asking for routine per-item confirmation.
Pause and escalate for permission or semantic judgment, an ambiguous
requirement, an irreversible boundary, a material security/data-authority risk,
or a blocked acceptance decision. Routine architecture review is not a permanent
human gate.

### Rounds

Use an execution round when repeated or multi-stage delivery would otherwise be
fragmented by per-item checks. Keep narrow, reversible work proportional; do not
add round machinery when one edit and one relevant check already reach the real
terminal.

Before a round, freeze:

- the authorized scope or denominator and input identity;
- the intended terminal, stage sequence, and acceptance matrix;
- the implementation and configuration identity used by the round;
- the small set of risks that invalidate the round immediately.

During the round, treat checkpoints as observations, not automatic repair gates.
Record non-invalidating defects and continue all independent work to explicit
terminal states. Fail fast only when continuing risks data loss or irrecoverable
change, crosses authority or authorization, creates a material security issue,
detects frozen-input drift, or makes downstream evidence untrustworthy. A
fail-closed item, package, or branch does not stop unrelated work unless the
failure is shared and invalidating.

At the declared terminal:

- **Evaluate:** Check the whole acceptance matrix once; record each stage and
  item as succeeded, failed, skipped, blocked, or another explicit terminal.
- **Record:** Preserve the actual terminal, evidence, and gaps in one defect
  ledger; do not promote the round to completion.
- **Cluster:** Group defects by root cause, owner, and blast radius into a
  bounded repair set.
- **Repair:** Use targeted checks for fast feedback; they prove the repair,
  not the batch, phase, release, or user outcome.
- **Restart:** After implementation, configuration, input, or acceptance
  changes, start a fresh round to the same terminal. Resume only if frozen state
  is unchanged.
- **Gate:** Run broader checks before merge, release, closure, or acceptance,
  at a cadence suited to blast radius and feedback cost.

Keep checkpoint, repair-test, terminal-gate, and user-acceptance evidence
distinct. Do not hard-code a universal check count. Increase observation
frequency when data corruption, security, authority, or shared-contract risk
rises; decrease it for repetitive, reversible work protected by cheap checks.
A status claim must cite the terminal evidence threshold that permits it; update
the claim and supporting evidence together or link them explicitly. Do not
promote status merely because code, files, interfaces, fixtures, or targeted
tests exist.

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
