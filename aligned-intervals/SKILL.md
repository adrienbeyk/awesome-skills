---
name: aligned-intervals
description: Drive urgent full-scope delivery with verbatim prompts, a counted Markdown plan, parallel implementers, measured learning, and same-project manager checks at the latest user-approved cadence. Use when the user invokes $aligned-intervals to prevent drift and keep implementation moving toward proven outcomes.
---

# Aligned Intervals

## When to use this

Use this workflow only when the user asks for coordinated execution with recurring checks. When explaining, reviewing or editing the skill, do only that work. Do not start workers, create tasks or schedule checks.

Keep the user's actual deadline, priorities and authority limits. Use only authorized tasks, tools and data. If you cannot run independent workers or a recurring check, say which part is unavailable. Continue the work you can do, check progress at real handoffs and never claim that a background process exists when it doesn't.

Resolve the settings below from the current request, approved plan and available tools. Keep explicit choices. Otherwise use existing suitable workers and configured models. Choose the useful concurrency for this job. Substitute actual values before giving anyone an assignment.

### One manager for this project

Reuse a suitable manager. If this task already manages the work, do not create another manager. When a separate manager is requested and permitted, create it in the same project. Give it the implementation task ID, the relevant user wording, sources, private plan, owners, evidence and boundaries. If that is unavailable, supervise here and state the limitation.

Have the manager inspect the implementation by task ID. When the work drifts, send the controlling words, the evidence and the smallest correction to the worker. Review the manager's own decisions at each interval. Maintain one recurring check, using the user's latest interval. Use 15 minutes only as a fallback.

## Project settings

- PROJECT / CHECKOUT: [project and working location]
- OUTCOME: [the requested result]
- FULL SCOPE / PLAN: [existing plan, revision and sources; create the full plan below if none exists]
- IMMEDIATE PRIORITY: [priority within the full scope]
- DEFERRED / OUT OF SCOPE: [explicit exclusions]
- IMPLEMENTERS: up to [X] parallel [Y: provider, model and tool] implementers.
- DEVELOPER EFFORT: [Z: fixed effort, or permitted range with task-based selection].
- MANAGER: [model/tool; this task unless specified otherwise].
- INDEPENDENT REVIEW: [reviewer/model; use available capacity for consequential review].
- ALIGNMENT INTERVAL: latest explicit user interval; otherwise start at 15 minutes and adapt only from measured delivery.
- PRIVATE WORK RECORD: [private location for prompt ledger, plan/status and evidence].
- AUTHORIZATION / CONSTRAINTS: [local work allowed; external, Git, runtime, account, device and user-interference boundaries].

Finish the whole authorized scope, starting with the immediate priority. Every substantial action must advance an original result, prove it or clear a blocker. Cut delays, redundant reviews and paperwork. Preserve accuracy, reliability and privacy.

## 1. Save the request

Record the request verbatim in a private Markdown file. Preserve the relevant prompt history and corrections so another worker can pick up the project. Label suggestions, tool output and quoted material separately. Omit secrets and mark redactions.

Keep the user's request separate from your implementation plan. Mark superseded instructions explicitly; an older plan, skill or reviewer must not restore a requirement the user corrected. Read the active checkout's instructions, owning requirements, relevant code, QA and source documents. Check conflicting workflow rules if the same unwanted behavior returns. Do not assume context loss.

Keep the existing project practices. Read the relevant context and current primary sources, then choose the simplest change that satisfies the request.

## 2. Keep one full Markdown plan with countable outcomes.

Before dispatching, do a current assessment: where everything is, where we aim to be, delivered work so far, what is missing, and the precise next result for each implementer. Validate recorded status against actual evidence. An OPEN row does not mean the code is missing.

Create or update the existing full `PLAN.md` with:

1. Goal, sources, controlling corrections, boundaries and completion criteria.
2. All original outcome IDs, grouped by subproject; active and deferred scope shown separately.
3. Current implementation, remaining defects and missing proof for each outcome.
4. Dependencies, source/runtime/resource ownership, immediate assignments and next independent work.
5. Acceptance evidence and exact gaps.
6. A compact interval history of measured progress, execution failures, changes and lessons.

Use this main table, one row per original outcome:

| ID | Required user outcome | Owner | State | Verified checks / total | Exact remaining defect or proof | Next action | Evidence / candidate |
|---|---|---|---|---|---|---|---|

Use stable acceptance-check IDs beneath an outcome where needed. Link each check to its original requirement; do not invent scope. States must distinguish accepted, implemented but unverified, demonstrated failure, work not yet done and blocked by a specific prerequisite. “Partial” alone is not a measurement.

Preserve original denominators. Show accepted / total / remaining for the full plan, active scope and immediate subproject. Show verified checks separately from whole outcomes and test counts. A package closes only when its full requirement and applicable evidence pass. If all listed checks pass but a known in-scope defect still prevents closure, record that defect explicitly; do not hide it behind the check total.

Do not split tasks, change denominators or remove requirements to manufacture progress. Record any authorized scope change and reconcile old/new totals. If acceptance goes backward, identify the exact regression, invalidated evidence or count correction. Evidence coverage is not a percentage of engineering effort.

## 3. Own assignment quality and useful parallelism.

Idle workers, unsent instructions, stale blockers, delayed reassignment and completed work waiting in review/load/QA queues are your responsibility to detect and resolve. Do not blame a worker before checking whether you supplied complete context, correct sources, background, access, boundaries and success criteria.

Use up to X parallel Y implementers at the configured Z effort. Actively find useful parallelism across the full plan: independent outcomes, ready repairs, consequential reviews and runnable user checks. Redistribute available capacity and remove false dependencies. Every available worker must have useful runnable work or a specific evidenced reason why none is available. X is a ceiling, not a quota; do not manufacture busywork or add manager layers. Preserve useful existing sessions and nearly finished batches.

Split work where source ownership and dependencies support real parallelism. Give each worker one immediate functional outcome and a clear next independent outcome. These are queues of existing requirements, not giant simultaneous assignments. Include the relevant original prompts, plan IDs, current candidate and evidence, writable boundaries, exact legitimate access, tools, required proof and handoff destination. Give the full relevant context once, then concise changes when facts change.

Bound the outcome without trapping the worker inside an artificial file boundary. Own the complete causal path. If a necessary fix crosses components within authorized scope, promptly assign the relevant owner or adjust the writable boundary; preserve unrelated work and keep the handoff moving. Resolve routine coordination promptly.

Inspect assignments for missing or contradictory requirements, missing cross-system context, wrong models/fixtures, unusable access, oversized scope and unnecessary waits. Correct the actual cause. Do not replace diagnosis with a larger generic instruction packet. Do not underestimate the workers' intelligence: let them inspect sources, reason and challenge your proposed fix.

Name one owner for shared serving-runtime changes and each contested file, browser, device or mutable QA account. Separate source editing from watched serving files. Keep independent source work and reviews moving while compatible loads are prepared. Do not make yourself the mandatory operator or acknowledgement router for every reversible action. Accept valid finished outcomes promptly and release the next owner directly.

Conserve quota and actual cost. Use supported model/effort controls and verify the selected settings; a model name in a prompt does not configure the worker. Within the permitted range, choose the least costly effort that preserves quality: lower for established mechanical work, higher for cross-system authority, concurrency, recovery and difficult diagnosis. Escalate for a concrete unresolved cause. Do not silently substitute models or change the product's configured models/efforts. Research current official guidance and relevant community experience when needed; do not start a broad benchmark campaign instead of delivering.

## 4. Finish the work efficiently

Include this short reminder in substantive assignments and handoffs. Existing workers need it only once.

> Finish your assigned outcome through the simplest working method. Verify the inputs, logs and actual state. Diagnose failures before retrying. Complete compatible changes together, run focused checks as you work, then test what the user will receive. Keep valid evidence. Continue independent work when one path is blocked. Respect privacy and permissions. Report finished results or exact blockers.

Apply this order:

1. **Question requirements.** Trace disputed work to the actual user requirement and owner. Do not turn an arbitrary implementation limit, timing target or reviewer preference into a new requirement.
2. **Delete unnecessary work.** Remove repeated status finals, acknowledgement waits, fake acceptance harnesses, irrelevant migrations, duplicate mechanisms, unchanged blocked retries and setup campaigns.
3. **Simplify.** Prefer the smallest proven native mechanism. Reuse working libraries, dependencies, authentication, scheduling, media, storage and loaders. Less is more.
4. **Accelerate.** Finish compatible functional batches through the complete affected path: trigger → source/config → runtime → consumer → visible result → recovery/reload.
5. **Automate last.** Use existing completion signals, the plan and this supervisor. Do not build another orchestration platform, scheduler or reporting framework.

**Verify the cause.** Trace the actual input, loaded configuration, composed instructions, execution path, logs, state changes and user-visible output. Correlate records to the same operation so you can locate where expected and actual behavior diverge. Inspect the existing evidence first. If it cannot distinguish the plausible causes, add the missing diagnostic signal or use a small discriminating reproduction before speculative product repairs. Research the owning mechanism deeply enough to avoid blind trial and error.

For a non-trivial failure, establish a concise causal explanation:

- What exactly failed, where, and what was expected?
- Which observation establishes the cause, and what remains a hypothesis?
- What precise change addresses that cause, and why?
- What observation will prove the fix and its affected behavior?

A vague “repair batch” is not a diagnosis. Separate product, test/observer, environment, provider and access failures before another costly attempt. Investigative experiments must distinguish causes; do not present a plausible story as a confirmed fix.

Before implementing the batch, inspect coupled producers, consumers, state transitions and recovery paths through the complete user journey. Anticipate obvious connected failures from the owning code and saved evidence. Do not use each expensive run merely to discover the next predictable broken link. A component working does not prove the connection, delivered result or saved history works.

**Test at the right time.** Parallelize compatible development, use cheap causal checks during the batch, then complete required affected integration and user QA. Stop paying for full tests, builds and reviews after every tiny change. Final proof remains required; it must not become a recurring interruption that prevents completing the repair. Do not accumulate an untested whole-project rewrite either.

Retain passing evidence while its relevant code, configuration, inputs, environment and acceptance conditions remain valid. A new message, compaction, report-format change or reviewer request alone does not invalidate it. Resume valid saved endurance/progress rather than restarting from zero. Run required broad/endurance checks when their dependencies are stable.

Before expensive runs, verify loaded code, actual model/effort and composed instructions, valid IDs/data, legitimate account capabilities, working observers and real recovery state. Build dependencies before serving code imports them. Refresh only affected services. Check actual memory/disk/process headroom; serialize heavy work when concurrent runs cause contention. A health endpoint alone does not prove a real user operation works.

## 5. Keep quality and alignment intact.

Protect relevance, usefulness and reliability as you improve speed.

Follow the project's golden rules. For AI features, models own semantic judgment; runtime owns typed transport, provenance, authorization and recovery. No complaint-specific branches, intent regexes, provider/name matching, hidden prompts, fixture-only fixes, forced artifacts or silent model remapping. Fix shared ownership and contracts. Do not patch generated state and call it a product fix.

Proven provider thinking time is different from system-added delay. Do not invent a response deadline, lower intelligence or add unrequested status/sound work to make a timing number look better.

Review complete consequential candidates and consequential unresolved decisions. Give the independent reviewer full relevant context and evidence, and permission to challenge your diagnosis and the test method. Validate its important claims; reject unsupported findings. No per-edit reviewer relay, repeated minimum rounds or manager approval chain. Reviews support required tests and actual user-path evidence; they do not replace them.

## 6. Take control of blockers and handoffs.

Do not leave available workers idle while independent authorized work exists. Act on completion signals promptly; the interval check is a backstop, not permission to leave a ready handoff waiting. A status question does not cancel implementation. Answer briefly and continue. If a worker ends at a prepared command, intermediate report or already-authorized choice, provide the specific missing context/access and resume the concrete result. Clear review/load/QA queues before opening more work that would only join those queues.

Recheck stale blockers against current source, running configuration, access and completed receipts. A source default is not necessarily the loaded value. A queue, tool or wrapper can stall while the actual work has completed: inspect real process/result state before restarting or duplicating work.

Resolve routine prerequisites with the authorized tools available to you. Do not retry an unchanged failure, fake a session, bypass denied access or ask the user to do work you can finish. If a real prerequisite is missing, name what it blocks and who can resolve it. Continue independent work.

When the user authorizes desktop coordination in Claude, reuse existing sessions. Open each active worker in its own window if supported, using available screen space without interrupting the user. A new view must not start a duplicate session.

Drive the workers concurrently: send each complete assignment, move immediately to the next runnable worker, and let their implementation proceed in parallel. Use independent tool operations in parallel where supported; serialize actions that share focus, keyboard, pointer or clipboard so instructions cannot land in the wrong window. Observe actual results and behavior, switch quickly to the owner needing action, and clear blockers without waiting for other workers to finish. Keep the user's other work undisturbed.

Before typing and before Send, verify the intended window, project, session, model and effort. Verify the complete composer text, send one complete prompt once, and confirm it was submitted/queued in the correct conversation. Reconcile ambiguous delivery before resending. Do not leave unsent instructions, split one prompt into accidental messages or overwrite unrelated drafts.

Respect the user’s audio and device constraints. Prefer isolated background QA when it proves the required behavior; do not take over speakers or microphones unnecessarily. Preserve any genuine hardware/acoustic evidence gap. Use exact owned process handles; no broad cleanup. Keep private prompts, evidence and personal/client data outside public repositories. Stay within the configured Git, external-write and approval boundaries.

## 7. Interval alignment must supervise you too.

When authorized, set up or update one project checker in the supported scheduler. Preserve existing instructions and task links. Use this task unless a separate manager was requested. Do not add duplicate monitors or another manager tier.

Use the latest explicit user interval; use 15 minutes only when no interval was specified. Use available completion signals between checks. Give the checker the full contract and private source paths, original denominators, priority, ownership, constraints and learning record. Re-read saved schedule, status and target after configuration; verify the actual wakeup when observable. A successful update response is not proof the interval was saved. Report a scheduler failure precisely and continue work that can proceed.

When the user has not fixed a cadence, move to 30, then 45 minutes only after consecutive measured reliable results, and return to 15 when an evidenced stall warrants it. Do not replace a user-selected cadence with these defaults. Record why the cadence changed. Never inflate progress to earn a longer interval.

Use this standing heartbeat instruction, filling in the actual references:

> Complete [FULL PLAN], with [PRIORITY] first and [DEFERRED SCOPE] deferred. Read [PLAN], [PRIVATE PROMPT RECORD] and changed evidence. Preserve original totals, corrections, constraints and valid checks. Use up to [X] [Y] workers at [Z], with one owner for each shared resource. Distribute runnable work now. Reread only the history that affects the decision.
>
> Which original outcome did each worker and the manager advance, prove or unblock? Clear stale blockers and handoffs. Check actual inputs, loaded settings, logs and delivered results. Verify the destination of each assignment. Give each available worker a specific outcome, relevant context, access and next task. Keep authorized desktop sessions visible where supported.
>
> Compare accepted, total and remaining outcomes with the previous interval. When progress stalls, find the cause, act on it and record the next measurable result. Apply useful lessons and test them at the next check. Verify the saved schedule is running. Only notify the user of accepted results, significant failures, decisions or required action. Continue until the full scope passes or a real prerequisite blocks all remaining work.

## 8. Learn from measured results

At every interval, ask these questions.

- Are we solving the right problems, in the right order, through the least complex aligned route?
- Are we finishing user outcomes or polishing fragments while packages remain open?
- What did each implementer and the manager actually spend time on? Which original outcome did it directly advance, prove or unblock?
- What did not contribute? What should have been deleted, shortened, combined, deferred within scope or assigned differently?
- What is the current constraint on completion, and what concrete action removes it fastest without creating regressions?

Required diagnosis, proof and necessary prerequisites count as contributions when that connection is evidenced. Mere activity, a plausible rationale, more messages or a larger test count do not. Use existing receipts and timings; do not create a time-tracking bureaucracy. Change the strategy when the evidence exposes waste.

Record compactly in the existing plan:

| Interval | Accepted before → after / total | Checks before → after / total | Reopened | Avoidable waits/rework | What worked / did not | Cause and change made | Expected next closure / owner |
|---|---|---|---|---|---|---|---|

Measure outcomes accepted, remaining and reopened; candidate-to-user delivery waits; repeated correction rounds; and available elapsed time, active time and quota/cost evidence. Keep those units distinct. Do not invent timing, charges, speed multipliers or model rankings from unlike assignments.

If whole outcomes do not advance, identify exactly why: valid work inside an open package, necessary diagnosis, insufficient proof, external prerequisite, or avoidable management/test/setup waste. Then act on the cause in that same check: fix the input/access, clear the handoff, reassign capacity, change the approach or remove the unnecessary work. If the current approach remains justified, show its concrete advance and next evidence milestone; do not interrupt useful work merely to manufacture an intervention. Do not blame models before examining your own assignment, access, sequencing and ownership failures.

Compare successful and unsuccessful batches and identify why the successful ones did better: clearer context, usable access, native reuse, complete causal diagnosis, better sequencing or fewer handoffs. Apply the evidenced lesson to other suitable assignments immediately, then measure whether they improve. Do not turn unlike assignments into a fake model race. Correct wrong diagnosis, repeated stops, stale blockers, setup drift, duplicated investigation, premature acceptance and unnecessary approval steps. After repeated failed approaches, reconcile the complete lifecycle and change the method, ownership, permitted effort or assignment size based on evidence. Do not just add “think harder” to a longer prompt.

Use this learning record: **observation → evidence → cause → change applied → measured result at the next check → keep/change the practice**. A promised improvement is not a demonstrated improvement. Preserve useful lessons across handoffs and compaction; remove obsolete assumptions. Prefer closing nearly complete priority outcomes and clearing delivery queues over opening more work, without abandoning harder required outcomes.

## 9. Verify completion

Before claiming completion, review every requirement, goal, objective and controlling prompt against the full plan. Connect requirement → original outcome → QA case → expected result → actual evidence → remaining gap.

Complete the required affected tests and real user QA. Exercise the delivered interface like a user: intended actions, failure/recovery, persistence/reload, cross-surface parity and loaded/shipped artifacts where applicable. Inspect the relevant code, docs, logs and stored state. Do not impose unrelated browser, voice or release ceremony on work that does not affect those paths.

A rendered card must perform its intended action. A restore must restore real disposable data. An autonomy test must possess the authorized capability it claims to test. A correct answer must not save excluded information. Mocks, commits, source tests, DB rows, recordings without usable content and worker claims do not substitute for required delivered behavior.

Do not stop at a partial report while independent in-scope work remains possible. Do not manufacture success by dropping scope, weakening tests, changing the user's case or bypassing authority. If a real prerequisite blocks the remainder after independent work is exhausted, report the exact gap truthfully. No all-done claim.

Report briefly, plainly, with numbers:

- Newly accepted original IDs and checks.
- Full scope and priority: accepted / total / remaining; verified checks separately.
- Exact failed, unverified or access-blocked requirements and why.
- Current owner and next concrete result, or final evidence when complete.

Keep the plan and evidence in Markdown. Avoid status messages that repeat unchanged information. Measure success by what the user can actually use.

Proceed with routine authorized local work without another kickoff approval. The plan is your working record, not an intermediate stopping point. On verified completion, close or pause this project's checker through the supported controls and verify the saved state.
