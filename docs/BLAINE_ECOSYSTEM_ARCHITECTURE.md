# blAIne Ecosystem Architecture

**Status:** Foundational proposal  
**Version:** 0.1  
**Date:** 2026-12-12  
**Owner:** blAIne ecosystem

## 1. Purpose

blAIne is a human-led ecosystem of independently developed projects that share selected ideas, infrastructure, and capabilities. This document defines an initial architectural direction for coordinating those projects without collapsing them into a single application or transferring their authority to a central AI service.

The first major shared initiative is multi-model orchestration across a heterogeneous set of computing devices. That initiative is one part of the ecosystem architecture, not the definition of the entire ecosystem.

This document is a starting specification. It distinguishes architectural proposals from verified implementation. Project boundaries and interfaces must be reconciled against the canonical documentation and code in each owning repository before they become binding contracts.

## 2. Vision and architectural intent

The ecosystem should allow specialized applications, knowledge systems, governance frameworks, and compute resources to cooperate when doing so creates value.

A project should be able to request a capability—such as code analysis, document classification, retrieval, synthesis, or independent review—without needing to know which specific model or device will perform it.

The ecosystem should provide shared coordination while preserving:

- Independent project ownership and lifecycle.
- Explicit authority and authorization.
- Project-specific data boundaries.
- Transparent execution and provenance.
- Replaceable models, runtimes, and hardware.
- Reproducible validation and human review.
- Graceful operation when a device, model, or network connection is unavailable.

The goal is not to make every model equally capable or to distribute every task across every device. The goal is to assign each task to an appropriate capability and execution environment, then make the result traceable and reviewable.

## 3. Scope

### In scope

- Ecosystem-level project and repository registry.
- Shared architectural principles and integration boundaries.
- Model and capability registry.
- Device/node inventory and registration.
- Task contracts and orchestration lifecycle.
- Hardware-aware model and node selection.
- Context access and project-scoped authorization.
- Execution provenance, validation, and observability.
- Incremental multi-device experimentation.

### Out of scope for this initial specification

- Replacing the internal architecture of existing projects.
- Centralizing all project data in one database.
- Giving the orchestrator authority to approve project decisions.
- Assuming every device can run every model.
- Requiring every project to use the orchestrator.
- Treating model consensus as proof of correctness.
- Defining detailed project-specific interfaces before reviewing their canonical repositories.

## 4. Ecosystem structure

The ecosystem is a federation. Projects own their domain logic and records; shared services provide narrowly defined capabilities.

An initial conceptual grouping is:

| Concern | Projects / initiatives | Architectural interpretation |
|---|---|---|
| Ecosystem coordination | blAIne | Cross-project architecture, shared standards, and coordination. |
| Conversation and continuity | CICS | Conversation-derived continuity and intelligence; exact service boundaries require validation. |
| Engineering and project intelligence | PEIS | Engineering/project-specific workflows and knowledge; currently being imported and reconciled. |
| Knowledge governance | KGI | Knowledge authority and stewardship; its canonical rules must govern any integration. |
| Governance frameworks | BGF | Governance-related capabilities; detailed interfaces remain to be verified. |
| Artifact continuity | GACP | Artifact preservation and continuity concerns; should remain distinct from knowledge migration and project execution. |
| Domain applications | AGAS, BAVS, AGO | Specialized application and research workloads. |
| Infrastructure | ALIP | Infrastructure/laboratory concerns; relationship to the device fleet requires confirmation. |
| Migration and related work | ACMP | Potential shared knowledge/migration concerns; confirm canonical scope before assigning responsibilities. |
| Public interface | blaineai.me | Public presentation of approved ecosystem information, not an authority over private project state. |

This grouping is descriptive and provisional. It does not imply that the listed projects already expose APIs, share a runtime, or depend on one another.

### 4.1 Federation rule

A project owns its internal data, decisions, workflows, and acceptance criteria. Shared services may coordinate or process work only through explicit interfaces and permissions.

A shared service must not silently become the source of truth for a domain owned by another project.

### 4.2 System-of-record rule

For every shared fact or artifact, identify its authoritative owner. Copies, indexes, caches, summaries, and model-generated interpretations must retain a reference to that owner and must not be mistaken for the authoritative record.

## 5. Architectural principles

1. **Human agency:** AI systems assist; humans and explicitly authorized project processes retain decision authority.
2. **Transparency:** Important actions and outputs must be explainable through recorded inputs, execution details, and evidence.
3. **Honesty about uncertainty:** Systems must distinguish verified facts, model inferences, assumptions, and unknowns.
4. **Project autonomy:** Shared infrastructure does not erase project boundaries.
5. **Capability-first orchestration:** Select capabilities based on task requirements, not model popularity or a fixed device assignment.
6. **Model and hardware replaceability:** Projects should depend on stable contracts rather than vendor- or model-specific behavior.
7. **Least privilege:** Context, tools, and actions are limited to the requesting project's authorization.
8. **Evidence before status:** Implementation and readiness claims require repository artifacts or repeatable test evidence.
9. **Failure containment:** A failed node or model should not corrupt project state or create false completion.
10. **Incremental complexity:** Add distributed coordination only when measured benefits justify its operational cost.

## 6. Logical architecture

The proposed architecture has six cooperating planes. These are logical responsibilities; they do not require six separate deployed services.

### 6.1 Project and governance plane

Each consuming project defines:

- Its identity and owner.
- Its domain purpose and authoritative records.
- The capabilities it may request.
- Data classifications and context permissions.
- Which outputs require review.
- Which actions require explicit human authorization.
- Its acceptance and validation rules.

The orchestrator enforces the applicable policy but does not invent or override the consuming project's authority model.

### 6.2 Request and contract plane

Projects submit structured tasks using a versioned, model-neutral contract.

A request should identify the requesting project, task type, desired capability, constraints, authorized context references, output format, priority, deadline, and approval requirements.

The request should not require the project to select a specific model. A project may express constraints or preferences, but final placement belongs to the scheduler within policy.

### 6.3 Orchestration control plane

The controller is responsible for:

- Validating requests and caller identity.
- Resolving project policy and permitted context.
- Decomposing work when a task requires multiple stages.
- Selecting capabilities and candidate execution nodes.
- Dispatching and tracking work.
- Managing deadlines, cancellation, retries, and partial failures.
- Collecting results and provenance.
- Returning results for project-level validation and acceptance.

The controller coordinates work; it does not automatically accept its own outputs as correct.

### 6.4 Capability and model plane

A capability registry describes what available models and services can do. A model registry describes concrete model artifacts and runtime configurations.

Keep these concepts separate:

- **Capability:** A task-oriented description, such as code generation, long-context analysis, classification, transcription, image understanding, or independent critique.
- **Model:** A specific model identity and version.
- **Runtime profile:** The serving engine, quantization, context configuration, and execution settings.
- **Node placement:** The device and environment on which the runtime is available.

One model may provide several capabilities; one capability may be provided by several models with different quality, latency, resource, and modality characteristics.

Capability claims should be based on documented model properties and local evaluations. Avoid treating benchmark scores as universal guarantees.

### 6.5 Execution and node plane

A node is a registered execution environment with reported hardware, software, available runtimes, resource capacity, health, and current load.

The initial candidate fleet is:

| Device | Proposed role | Current confidence |
|---|---|---|
| Steam Deck | Primary inference/orchestration host | Proposed; must be benchmarked for target workloads. |
| XPS laptop | Additional execution node | Candidate; hardware and runtime inventory required. |
| Pixel phone | Mobile execution node | Candidate; mobile runtime and background-execution constraints require testing. |
| Samsung S21+ | Mobile execution node | Candidate; mobile runtime and thermal/memory constraints require testing. |

The “junkyard supercomputer” setup has produced tokens from Qwen3 32B. This is a useful initial proof point, but the exact model artifact, quantization, runtime, host topology, settings, and measured performance should be captured in an experiment record before it is used as a baseline.

A node may host multiple models if resources permit. A model may be available on more than one node. Placement is dynamic and must account for memory, compute, thermal state, power, connectivity, availability, and workload requirements.

### 6.6 Knowledge and context plane

The orchestrator should not indiscriminately ingest all project data.

Projects should expose authorized context through explicit references or project-controlled adapters. The context plane may eventually integrate with knowledge and continuity systems, but each source retains its authority and access rules.

Context handling should record:

- Source project and authoritative record reference.
- Access decision and applicable policy.
- Retrieval time and relevant version or snapshot.
- Transformations, truncation, or summarization applied.
- Any known omissions or limitations.

A model-generated summary is a derived artifact, not a replacement for its source.

## 7. Multi-model orchestration design

### 7.1 Task lifecycle

A proposed task lifecycle is:

1. **Submitted:** A project or authorized user submits a request.
2. **Authenticated:** The caller and project identity are checked.
3. **Authorized:** Policy determines permitted context, capabilities, and actions.
4. **Planned:** The controller determines whether the task is single-stage or requires decomposition.
5. **Routed:** Candidate model/runtime/node combinations are evaluated.
6. **Dispatched:** The task is sent to an execution node.
7. **Running:** The controller tracks progress, resource use, and deadline.
8. **Collected:** Output and execution metadata are returned.
9. **Validated:** Structural checks, tests, independent review, or project-specific validation are applied.
10. **Awaiting acceptance:** The consuming project or authorized human decides whether the result is accepted.
11. **Completed / rejected / failed / cancelled:** The terminal state and reason are recorded.

Not every task requires every stage to be elaborate. The lifecycle should remain explicit even when several stages are implemented in one process.

### 7.2 Capability selection

Routing should consider at least:

- Required task capability and modality.
- Context length and input size.
- Expected output format.
- Quality requirements and evaluation history.
- Model/runtime compatibility.
- Device memory and compute availability.
- Current load and thermal/power state.
- Network latency and node reachability.
- Deadline and retry budget.
- Data sensitivity and policy constraints.
- Whether independent verification is required.

The scheduler should be able to explain why a candidate was selected and why alternatives were excluded.

### 7.3 Multi-model patterns

The architecture should support several patterns without requiring all of them in the first prototype:

- **Single-model execution:** One model performs a bounded task.
- **Specialist routing:** Different task classes go to models evaluated for those capabilities.
- **Pipeline:** One model's output becomes a constrained input to another stage.
- **Parallel analysis:** Independent models examine the same authorized material and return separate results.
- **Critique and verification:** A second model or deterministic tool checks a proposed result.
- **Human review:** A result is presented for approval before a consequential action.
- **Fallback:** A compatible alternate model or node is selected after a defined failure.

Parallel agreement is not proof of correctness. Models may share training data, failure modes, or assumptions. Verification should use independent evidence, deterministic tests, source inspection, or human judgment where appropriate.

### 7.4 Avoid premature agent autonomy

The first system should be a controlled task orchestrator, not an unrestricted autonomous agent framework.

Begin with explicit tasks, bounded context, known tools, observable execution, and defined completion conditions. More autonomous planning can be considered after reliability, authorization, and audit behavior have been demonstrated.

## 8. Proposed task contract

The following is illustrative. It is not yet a versioned API schema.

### Request

```json
{
  "contract_version": "0.1",
  "task_id": "generated-unique-id",
  "project_id": "PEIS",
  "task_type": "architecture_review",
  "required_capabilities": ["technical_reasoning", "long_context_analysis"],
  "context_refs": ["project-authorized-reference"],
  "constraints": {
    "output_format": "structured_review",
    "deadline_seconds": 900,
    "verification": "independent_review",
    "human_acceptance_required": true
  },
  "authorization": {
    "permitted_actions": ["read_context", "produce_analysis"],
    "execution_approval": false
  }
}
```

### Response

```json
{
  "contract_version": "0.1",
  "task_id": "generated-unique-id",
  "status": "awaiting_acceptance",
  "result_ref": "result-reference",
  "execution": {
    "model_id": "model-and-version",
    "runtime_id": "runtime-profile",
    "node_id": "execution-node",
    "started_at": "timestamp",
    "completed_at": "timestamp"
  },
  "provenance_ref": "execution-record",
  "validation": {
    "status": "not_yet_accepted",
    "checks": []
  },
  "limitations": []
}
```

Production contracts must define identifiers, timestamps, error codes, schemas, authentication, authorization, version compatibility, and payload limits. The example's placeholder values are explanatory only.

## 9. Security, trust, and authority

### 9.1 Separate four kinds of status

Do not conflate:

- **Generated:** A model produced an output.
- **Validated:** Defined checks were performed and passed.
- **Accepted:** The consuming project or authorized reviewer accepted the result.
- **Authorized:** A person or policy granted permission for a consequential action.

A generated or validated output does not automatically imply acceptance or authorization.

### 9.2 Project isolation

- Authenticate each project and node.
- Authorize every context reference and tool invocation.
- Apply least privilege to credentials and execution permissions.
- Keep project secrets out of model prompts and logs unless explicitly required and authorized.
- Define retention and deletion rules for prompts, outputs, and execution records.
- Prevent one project's context from being exposed to another through shared caches, logs, or model sessions.

### 9.3 Untrusted model output

Treat model output as untrusted input. Validate schemas, escape rendered content, constrain tool arguments, and require authorization checks outside the model before executing actions.

### 9.4 Node trust

Node registration should establish device identity, software/runtime versions, permitted workloads, and health. A node's reported capabilities are claims to be checked, not an unlimited grant of trust.

## 10. Reliability and observability

Each task should produce a traceable execution record containing, as appropriate:

- Task and project identifiers.
- Contract and policy versions.
- Authorized context references and retrieval metadata.
- Selected capability and routing rationale.
- Model, model revision, quantization, runtime, and configuration.
- Node identity and relevant resource observations.
- Start/end times, latency, throughput, and token counts where available.
- Retry, timeout, cancellation, and failure events.
- Output reference and integrity hash where practical.
- Validation results, reviewer identity, acceptance, and authorization events.

Operational metrics should include:

- Request success and failure rates.
- Queue time and end-to-end latency.
- Tokens per second and time to first token.
- Model load time and memory use.
- CPU/GPU/NPU utilization where measurable.
- Thermal throttling and power behavior.
- Network availability and transfer time.
- Retry and fallback frequency.
- Validation pass rate and human rejection rate.

Do not log sensitive prompt contents by default. Observability must respect project data policies.

## 11. Initial deployment strategy

### Phase 0 — Reconcile the ecosystem

- Catalogue repositories and projects.
- Confirm canonical project purpose and ownership.
- Identify existing services and interfaces.
- Mark proposed dependencies separately from implemented ones.
- Identify shared needs that justify ecosystem-level services.

### Phase 1 — Inventory hardware and models

- Record exact device specifications and software.
- Record available model artifacts, quantizations, and runtimes.
- Reproduce and document the Qwen3 32B token-generation experiment.
- Benchmark representative tasks on each feasible device.
- Establish resource and reliability limits.

### Phase 2 — Single-host orchestration prototype

- Run the controller and one inference endpoint on the proposed primary host.
- Implement a minimal task contract and model registry.
- Add structured execution records.
- Demonstrate routing between at least two models or runtime profiles on one host if resources allow.
- Validate cancellation, timeout, and failure handling.

### Phase 3 — Add one remote node

- Register one additional device.
- Establish authenticated communication and health reporting.
- Dispatch a bounded task remotely.
- Measure network overhead, latency, throughput, and failure recovery.
- Compare remote execution with local execution.

### Phase 4 — Multi-node scheduling

- Add remaining devices only after their suitability is measured.
- Introduce hardware-aware scheduling and fallback.
- Evaluate parallel and pipeline execution patterns.
- Test network loss, node restart, thermal throttling, and partial completion.

### Phase 5 — Project integration

- Select one project with a clear, low-risk use case.
- Integrate through an explicit adapter and task contract.
- Keep project-specific validation and acceptance in the owning project.
- Expand to other projects only after the integration is stable and its benefits are demonstrated.

## 12. Initial experiment and acceptance criteria

The first experiment should be deliberately narrow:

**Demonstrate that a project-scoped task can be submitted to the Steam Deck-hosted controller, routed to an available model, executed, and returned with sufficient provenance for independent inspection.**

The next increment can dispatch a bounded task to one additional device.

Suggested acceptance criteria:

1. The request is authenticated and associated with the correct project.
2. Only authorized context is made available.
3. The selected model and node satisfy declared constraints.
4. The task completes or fails with an explicit terminal state.
5. The result includes model, runtime, node, and timing metadata.
6. Timeouts and node disconnection do not produce false success.
7. The result is not treated as accepted until the consuming project or authorized human accepts it.
8. The experiment records measured latency, throughput, memory use, and relevant thermal behavior.
9. The same test can be repeated with a documented configuration.

Numeric performance targets should be set only after the device and workload baseline is measured.

## 13. Decisions still required

The following are open design decisions, not settled facts:

- Whether the Steam Deck should host both the controller and primary inference runtime, or whether those roles should be separated.
- Which transport and node communication protocol best fit the device fleet.
- Which inference runtimes and model-serving interfaces should be standardized.
- Whether model weights remain local to each node or can be staged on demand.
- How model and capability evaluations are stored and updated.
- How project identity, user identity, and node identity are authenticated.
- How KGI and other knowledge systems expose authorized context.
- Which project should be the first integration pilot.
- What level of offline operation is required for mobile nodes.
- How execution records are retained and where authoritative records live.

These decisions should be made from measured requirements and repository review, not convenience alone.

## 14. Relationship to project repositories

The blAIne repository owns ecosystem-level architecture, shared standards, and cross-project coordination.

Individual repositories continue to own:

- Domain-specific requirements and implementation.
- Project-specific data and records.
- Local validation and acceptance rules.
- Project-specific operational documentation.
- Their own release and status decisions.

When a shared contract changes, document the ecosystem-level change here and update affected project repositories with their implementation-specific integration notes. Avoid duplicating entire project specifications.

## 15. Immediate next actions

1. Reconcile the complete GitHub repository inventory with the project inventory.
2. Review the canonical README and status documentation for PEIS, CICS, KGI, AGAS, BGF, GACP, BAVS, ALIP, ACMP, AGO, and related repositories.
3. Produce a project capability and boundary matrix.
4. Create verified device and model inventory records.
5. Capture the Qwen3 32B experiment as a reproducible baseline.
6. Define the first versioned task contract and node registration contract.
7. Choose one additional node and one bounded workload for the first distributed test.

## 16. Change control

This document is a living proposal. Changes that affect project authority, data boundaries, shared interfaces, or execution permissions should be explicitly reviewed and recorded.

Do not silently convert an architectural proposal into an implementation claim. Update the project status only when supported by repository evidence or reproducible experiment results.
