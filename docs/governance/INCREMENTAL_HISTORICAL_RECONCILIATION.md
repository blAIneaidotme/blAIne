# Incremental Historical Reconciliation

Version 1.3 — 2026-12-23. Working process standard for the blAIne ecosystem; not an architecture approval.

## Purpose
Reconstruct project evolution from conversations and artifacts exceeding a single session's reading capacity, without losing unresolved ideas or mistaking historical proposals for current decisions. Git synchronization is a prerequisite, not conceptual reconciliation.

## Repository layout
Each participating project maintains reconciliation/PROTOCOL.md, SOURCE_REGISTER.md, PROGRESS.md, TIMELINE.md, batches/BATCH-NNN.md and synthesis/{IDEA_REGISTER,DECISION_EVOLUTION,ARTIFACT_RECONCILIATION,CURRENT_STATE}.md. Create synthesis files when needed. Keep work on a focused documentation branch until reviewed.

## Process
1. Pin the source revision. Inventory all conversation exports across accounts, artifacts and implementation evidence. Assign stable source IDs and record paths, hashes, sizes, dates and coverage. Markdown and raw JSON are representations of the same conversation, not separate sources.
2. Establish approximate chronology using actual message timestamps and metadata, distinguishing export dates and referenced event dates. Preserve overlapping threads and uncertain ordering.
3. Group chronologically adjacent or related sources into adaptive batches. Begin with two to five ordinary transcripts where capacity permits; split oversized transcripts at message boundaries into contiguous tracked ranges. Size by text volume and density, not file count. Read all turns in scope, not merely keyword matches. Use raw JSON for chronology, completeness and discrepancies; examine raw-only material when relevant.
4. Write a permanent batch record before proceeding. Record source IDs, exact ranges, dates and confidence, timeline placement, user intentions, explicit decisions, proposals, implementation claims, verification evidence, contradictions, unresolved ideas, dependencies and follow-up sources. Give significant findings stable IDs and source pointers. Separate user statements from assistant interpretations.
5. Commit the batch record, updated coverage register, timeline and progress cursor together. A new session resumes from these records and relevant earlier findings. Reopen original evidence when necessary; do not reread the entire corpus routinely. Never mark truncated or unread ranges complete.
6. After full conversation coverage, consolidate the timeline, idea register and decision evolution. Preserve original, revised, superseded and unresolved ideas with rationale. Identify contradictions and owner decisions needed. Audit coverage against the pinned inventory.
7. Reconcile artifacts and implementation against historical findings. Classify proposed, approved, implemented, offline-verified, live-verified, superseded and unknown separately. A chat assertion alone is not implementation evidence. Check actual code, tests, contracts and evidence records as applicable.
8. Produce a current-state synthesis, then draft canonical README and PROJECT_STATUS updates. README explains purpose, architecture and boundaries; PROJECT_STATUS records actual progress, verification, blockers and authorized next work. Review with owner before canonical integration.

## Batch template
- Batch ID and pinned revision
- Source IDs, paths, exact ranges and coverage status
- Date range, confidence and timeline placement
- Chronological findings (stable IDs and source pointers)
- User intentions, decisions, proposals and implementation claims
- Evidence and verification limits
- Contradictions, supersession candidates and unresolved ideas
- Cross-batch dependencies and next cursor

## Completion gates
Every inventoried conversation has complete recorded coverage or an explicitly disclosed blocker; all significant findings trace to sources; timeline and decision evolution are consolidated; artifacts and implementation are reconciled; canonical documentation is reviewed. Newly discovered sources are registered without silently changing the baseline. No reconciliation activity authorizes new gameplay, governance or implementation scope.

## Pilot
CompAInion Game Substrate: [project-specific protocol](https://github.com/blAIneaidotme/compAInion-game_substrate/blob/2f15d7526386d971cc8e3fb8d6a65bfcb5ebd561/reconciliation/PROTOCOL.md). Initial inventory: 39 conversations at source revision b4a1e59b248c129e2c641921c3db92007fe360c9. The method is initialized; its full pilot execution has not yet been validated.

## Continuous execution and resumption
Once the owner authorizes reconciliation, execute successive batches in the same session without intermediate permission. After each committed checkpoint, provide a concise progress update and immediately continue with the next batch while execution capacity remains. Maximize reliable reading coverage per batch; do not impose an arbitrary small line limit. Stop only on completion, actual execution limits, or a blocker requiring owner intervention. On a new turn, a simple 'continue' resumes from PROGRESS.md without reauthorization. Report exact coverage and any limitations; never imply background execution after the session ends. Final canonical integration remains subject to owner review.

## Contextual episode and evolution-thread indexing
Reading batches are capacity/checkpoint units, not semantic units. Within every transcript identify meaningful context shifts (subject, goal, architectural question or decision), and record contiguous contextual episodes with stable IDs, source ranges, timestamps/confidence, subject, findings and transition rationale. Do not split merely because a batch ends: mark the episode open and resume it. Allow nested or overlapping topic tags when needed. When a topic returns, create a new chronological episode and link it to its prior evolution thread; distinguish explicit references from inferred relationships. Maintain reconciliation/synthesis/EVOLUTION_THREADS.md as a cross-source index of episode IDs, idea changes, decisions, contradictions and unresolved questions. TIMELINE.md preserves chronological episode order, while the thread index preserves conceptual evolution across accounts and conversations. Record uncertain boundaries provisionally and refine them without losing source coverage or stable IDs. Do not invent dates or force a single linear ordering for overlapping conversations. Backfill episode indexing for already reviewed ranges before claiming full reconciliation.


## GitHub connectivity and autonomous retry (mandatory)

GitHub connectivity is an execution dependency. A transient connector failure must not be treated as a reconciliation blocker after one attempt, and the owner must not be asked to issue repeated "continue" messages merely to trigger retries.

### Required execution pattern

1. At the start of every reconciliation continuation, verify that the GitHub tools are exposed in the current execution environment.
2. Run a harmless, read-only preflight against the exact repository and reconciliation branch required for the next operation. A generic tool-presence check alone is not a successful preflight.
3. If the preflight fails because of a transient connector, transport, timeout, rate-limit, or service-availability error, catch the failure inside the same orchestration execution, wait five seconds, and independently invoke the read-only preflight again.
4. Repeat the five-second wait and preflight cycle until access succeeds or the current execution environment reaches a genuine hard limit. There is no arbitrary retry-count limit for transient connection failures.
5. Once the preflight succeeds, proceed directly with the authorized reconciliation operation in that same continuation. Do not return to the user merely to request another retry.
6. If a subsequent GitHub operation encounters a transient connection failure, apply the same in-execution retry pattern to that operation. Before retrying any write, inspect repository state to determine whether the write may already have succeeded; never duplicate a commit or overwrite newer work.
7. After a write, read the affected artifact and branch head back from GitHub and verify the resulting content and checkpoint before reporting success.
8. Record retry count, timestamps where available, operation, failure class, recovery result, and any unresolved limitation in the execution/checkpoint record. Do not count a retry as successful until GitHub returns a usable result and the relevant state is verified.

### Retry controller and session behavior

Retries must be orchestrated inside one active execution sequence (for example, a tool-orchestration call that catches tool errors, waits five seconds, and invokes the tool again). They must not be implemented as separate assistant messages or as instructions that depend on the owner prompting again. A failed attempt is not, by itself, a reason to stop the task.

Use a fixed five-second interval between transient-failure attempts. Do not add exponential backoff or an arbitrary small retry cap unless a provider-enforced rate limit or execution limit requires it. When a rate-limit response supplies a required retry interval, respect that interval and record the exception.

### Failure classification

- **Transient connector/transport failure, timeout, temporary service error, or retryable rate limit:** wait and retry automatically.
- **Tool invocation returns an ambiguous result:** read repository state before deciding whether to retry, especially for writes.
- **Permission denied, revoked authorization, missing repository, invalid branch/path, invalid arguments, or other deterministic request error:** do not loop pointlessly on an unchanged request. Record the exact error and identify the specific owner action or correction required.
- **GitHub tools are not exposed in the current session:** an in-session retry is technically impossible because there is no callable GitHub operation. State this exact limitation; do not claim retries occurred. On the next continuation, re-check tool exposure and immediately start the preflight/retry procedure.
- **Execution hard limit or termination:** stop only when the active execution genuinely cannot continue. Preserve the last verified checkpoint and retry from it on the next continuation. Never claim background retries after the execution has ended.

### User-interaction rule

The owner issues one continuation request. The assistant owns all reasonable reconnection attempts within that execution. It must not ask the owner to repeat the request, say "try again," or keep the conversation open to supervise retries. User intervention is required only for a genuine authorization, permission, source ambiguity, or other owner-controlled blocker.

### Operational acceptance test

A retry implementation is not considered demonstrated merely because a GitHub call succeeds once. Validate the orchestration mechanism by confirming that it can catch a failed call, wait five seconds, invoke a fresh call, and continue after recovery. Record actual observed attempts and outcomes. Do not fabricate a failure or claim recovery testing when no failure occurred.