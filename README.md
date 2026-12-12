# blAIne

**A human-led ecosystem for governed intelligence, knowledge continuity, engineering, research, and creative technology.**

blAIne is the umbrella ecosystem connecting a growing set of independently developed projects, shared capabilities, computing resources, and research efforts. Its purpose is not to turn every project into one application. It is to make specialized systems able to cooperate where doing so is useful, while preserving clear ownership, authority, and boundaries.

The ecosystem is guided by **human agency, transparency, honesty, accountability, durable knowledge, and evidence-backed work**.

## Why this repository exists

The projects in the blAIne ecosystem have increasingly interconnected requirements. Work undertaken in one repository can expose architectural needs that cross its original project boundary: shared knowledge services, artifact continuity, governance, compute infrastructure, model capabilities, and coordination between systems.

This repository is the home for that cross-project work.

It establishes the ecosystem-level architecture and coordinates shared initiatives that should not be owned exclusively by an individual application. The first major initiative is **multi-model orchestration**: coordinating specialized AI models across a distributed set of computing devices, selected according to task requirements and the needs of the consuming project.

## Ecosystem approach

blAIne is best understood as a federation of specialized projects rather than a monolith.

- **Independent project ownership:** Each project retains its own purpose, repository, implementation, data boundaries, and acceptance criteria.
- **Shared capabilities where justified:** Common services and protocols should be built once when multiple projects genuinely need them.
- **Human authority:** Model output is assistance or evidence, not automatic authorization. A consuming project remains responsible for accepting results and authorizing consequential actions.
- **Traceability:** Work should retain provenance: the task, context references, model and runtime used, outputs, validation, and decisions.
- **Incremental integration:** Architectural relationships are proposals until verified against the relevant repositories and implementations.

## Ecosystem portfolio

The portfolio is larger than the initial project list previously represented here. The connected GitHub inventory currently exposes 44 repositories. That count is a discovery baseline, not a claim that there are 44 independent projects.

The repository register records the discovered repositories and visibility. The project register contains provisional groupings for ingestion; neither register should be treated as final project truth. Existing READMEs are known to be incomplete or inaccurate and will be evaluated and corrected after historical conversation ingestion and repository-level verification.

- [Repository Registry](docs/ecosystem/REPOSITORY_REGISTRY.md) — discovered repository inventory.
- [Project Registry](docs/ecosystem/PROJECT_REGISTRY.md) — provisional project and program map.
- [Project Relationships](docs/ecosystem/PROJECT_RELATIONSHIPS.md) — candidate relationships awaiting evidence.
- [Shared Capabilities](docs/ecosystem/SHARED_CAPABILITIES.md) — candidate cross-project capability areas.
- [Ecosystem Ingestion Roadmap](docs/ecosystem/ECOSYSTEM_ROADMAP.md) — historical ingestion, repository reconciliation, README correction, and completion gates.

The categories and relationships are deliberately provisional. A repository is not automatically a standalone project, a component, or a shared service because of its name or README. Historical decisions, current files, code, tests, and explicit user corrections must be reconciled before those classifications become authoritative.

## Multi-model orchestration

The initial orchestration experiment is based on a distributed compute concept:

- **Steam Deck:** Proposed primary inference and orchestration host, subject to model and performance evaluation.
- **XPS laptop:** Candidate execution node.
- **Pixel phone:** Candidate execution node.
- **Samsung S21+:** Candidate execution node.

The intent is to select models based on measured capabilities, hardware constraints, task type, and the architecture and purpose of the project requesting work—not to assign one arbitrary model to each device permanently.

A successful Qwen3 32B token-generation test through the existing “junkyard supercomputer” setup provides an initial proof point for local inference. It does not, by itself, establish the performance, reliability, or readiness of the proposed multi-node architecture.

The orchestration design will therefore separate:

1. **Task intent and contracts** — what a project is asking to be done.
2. **Capability selection** — what skills and quality characteristics the task requires.
3. **Model and node selection** — which available model/runtime/device is appropriate.
4. **Execution and coordination** — how work is dispatched, monitored, retried, and combined.
5. **Validation and acceptance** — how outputs are checked and how the consuming project or human accepts them.
6. **Provenance and governance** — what context was used, what ran, what happened, and who authorized consequential actions.

Projects should request capabilities through stable contracts rather than hard-code dependencies on a particular model wherever practical.

## Architectural principles

1. **Federation, not forced centralization.** Shared infrastructure must not erase project boundaries.
2. **Capability-first, model-agnostic design.** Route work according to task requirements and measured model capabilities.
3. **Hardware-aware scheduling.** Consider memory, compute, power, thermal limits, connectivity, availability, and execution cost.
4. **Explicit authority.** Distinguish model suggestions, validated results, human decisions, and authorized actions.
5. **Least-privilege context.** A task receives only the project data and permissions it is allowed to use.
6. **Verifiable provenance.** Preserve model identity, runtime, node, task inputs or their references, timestamps, outputs, and validation results.
7. **Graceful degradation.** Node loss or network interruption should not silently corrupt work or create ambiguous completion.
8. **Reproducibility.** Record enough execution detail to investigate and, where possible, repeat important work.
9. **Incremental delivery.** Prefer small, testable interfaces and measured experiments over premature platform-wide integration.

## Repository contents

- [README.md](README.md) — ecosystem purpose, scope, and orientation.
- [PROJECT_STATUS.md](PROJECT_STATUS.md) — current state, evidence, open questions, and next work.
- [docs/BL AINE_ECOSYSTEM_ARCHITECTURE.md](docs/BLAINE_ECOSYSTEM_ARCHITECTURE.md) — foundational ecosystem architecture and proposed multi-model orchestration direction.

## Current maturity

This repository establishes the initial documentation baseline. It does **not** claim that a complete ecosystem platform, shared service layer, or multi-model orchestrator has been implemented.

The architecture is intentionally a living specification. Proposed relationships must be checked against the source repositories, and implementation status must be supported by repository artifacts or reproducible tests.

## Working rule

When work crosses project boundaries, bring the architectural discussion here. Update the owning project repository for project-specific implementation; update this repository when the change affects shared contracts, ecosystem structure, cross-project dependencies, or orchestration.

