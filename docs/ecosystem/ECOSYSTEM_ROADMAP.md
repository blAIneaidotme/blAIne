# blAIne Ecosystem Ingestion and Reconciliation Roadmap

**Status:** Active planning baseline  
**Last reviewed:** 2026-12-12

## Objective

Ingest the full portfolio before treating the existing READMEs or ecosystem architecture as authoritative. Recover the intended purpose and evolution of each project from historical conversations, then reconcile that history against the actual repository contents and implementation. Update each README only after this evidence review.

The goal is continuity and accuracy, not rewriting projects to fit a premature ecosystem model.

## Governing method

For each project:

1. Identify all repositories that may belong to the project, including private, public, component, archive, and historical repositories.
2. Locate and read the exported historical conversations and source documents relevant to that project.
3. Recover the original purpose, requirements, user-approved decisions, corrections, rejected proposals, scope changes, and unresolved questions.
4. Inspect the repository tree and read current README, status documents, architecture, specifications, decision records, and relevant source/tests.
5. Compare historical intent with the current repository state.
6. Distinguish implemented and tested capabilities from proposals, experiments, abandoned work, and unverified claims.
7. Identify missing artifacts and documents discussed but never created or committed.
8. Identify repository ownership, component relationships, dependencies, and shared-capability candidates.
9. Draft an accurate README and update status/architecture records as appropriate.
10. Present the reconciliation for review; do not silently change project scope or promote an AI suggestion into a user-approved decision.

## Evidence hierarchy

No single source is sufficient in every case. Reconcile evidence with chronology and authority:

- Explicit user-approved decisions and corrections establish intended direction, subject to later revisions.
- Historical conversation exports preserve the decision and design chronology, but a conversation statement alone does not prove implementation.
- Current source code, configuration, tests, and reproducible runs establish implementation evidence.
- Repository documents describe intent and status but may be stale or inaccurate.
- Git history helps establish when and how artifacts changed.
- Repository descriptions, names, and inferred relationships are discovery clues only.

Preserve contradictions and unresolved claims rather than manufacturing certainty. A later explicit correction supersedes an earlier proposal; an implementation does not automatically establish that the user approved its design.

## Ingestion batches

Use manageable batches, but keep project-level boundaries intact. Do not stop after reading a README. A batch may contain one project or several closely related repositories when their ownership is already supported by evidence.

### Batch 0 — Ecosystem control baseline

- [x] Discover repositories visible through the connected GitHub installation.
- [x] Create initial repository register from repository metadata.
- [x] Establish provisional project groupings for navigation.
- [x] Record candidate relationships and shared capability areas as hypotheses.
- [ ] Reconcile repository count and pagination against all accessible repositories, including any not returned by the current installation search.
- [ ] Inspect blAIne repository's own historical conversations and existing project artifacts.

### Batch 1 — Foundational knowledge and continuity systems

- [ ] PEIS
- [ ] CICS
- [ ] KGI
- [ ] RAGS
- [ ] Engineering RAG Corpus
- [ ] ACMP
- [ ] GACP
- [ ] TrueTrace
- [ ] Chat Archive Extractor
- [ ] Project Cleanup

### Batch 2 — Governance, operations, and accountability

- [ ] BGF
- [ ] Umbrella Governance Stack
- [ ] DAIOP
- [ ] GFOS
- [ ] AGAS
- [ ] Human Capability Project
- [ ] Professional Services Framework
- [ ] Career Knowledge Framework

### Batch 3 — Research and infrastructure

- [ ] ALIP
- [ ] GAAL
- [ ] blAIne orchestration and device/model inventory
- [ ] Private Server Management System

### Batch 4 — Gaming and simulation

- [ ] CompAInion Game Substrate
- [ ] VTCOP / NarrAIator
- [ ] Adaptive Game Optimizer / GRI
- [ ] Gods and Men
- [ ] Pocket Titan
- [ ] AzerothCore repositories and modules
- [ ] Townstar Console

### Batch 5 — Creative technology and communication

- [ ] BAVS
- [ ] Gameplay Media Production and Control System
- [ ] KAPPS
- [ ] MARRS
- [ ] ClearVoice
- [ ] Movie Library
- [ ] Phone Display Streaming Work
- [ ] Fire TV Custom OS

### Batch 6 — Public identity, research applications, and archives

- [ ] blaineai.me
- [ ] Profile repository
- [ ] LinkedIn Articles
- [ ] Mozilla Fellowship 2027–2028
- [ ] Any additional projects or repositories discovered during ingestion

Batch membership is provisional. Historical evidence may split a group, reveal additional repositories, or establish that an item belongs elsewhere.

## Required outputs for each project

- Historical intent and decision summary with source references.
- Repository and component map.
- Current implementation and test evidence.
- Accurate README.
- Updated PROJECT_STATUS or equivalent.
- Missing-artifact recovery list.
- Confirmed dependencies and candidate relationships.
- Unresolved questions and next milestone.

## Ecosystem-level completion gates

The portfolio is not ready for final architecture consolidation until:

1. All accessible repositories have been inventoried.
2. Each project has a defensible identity and repository mapping.
3. Historical conversation coverage has been recorded.
4. README claims have been checked against historical intent and current implementation.
5. Important cross-project relationships have evidence and explicit direction.
6. Shared capabilities have owners and consumers, or remain explicitly hypothetical.
7. Private/public boundaries have been reviewed before publishing any ecosystem-wide inventory.
8. The revised ecosystem architecture reflects verified responsibilities rather than old README descriptions.

## Status discipline

Use **Not started**, **In progress**, **Awaiting review**, **Blocked**, and **Complete** for ingestion progress. A project is not complete merely because its README was read or rewritten.

The current portfolio inventory is a discovery baseline, not a completed ingestion.
