# Project Relationships and Boundaries

**Status:** Hypothesis register; no unverified integration is treated as fact  
**Last reviewed:** 2026-12-12

## Purpose

This document records potential relationships between projects so they can be investigated during ingestion. Similar terminology or overlapping capabilities do not prove shared ownership, dependency, or intended integration.

## Relationship hypotheses to investigate

| Projects / repositories | Potential relationship to investigate | Evidence required before deciding |
|---|---|---|
| CICS, RAGS, Engineering RAG Corpus, PEIS, KGI | Conversation continuity, reusable retrieval, engineering knowledge, project intelligence, and knowledge governance may have defined interfaces and separate authority | Historical decisions, ownership documents, current APIs/contracts, source and test inspection |
| Chat Archive Extractor, CICS, ACMP | Conversation acquisition, preservation, normalization, migration, and continuity may form related stages | End-to-end historical workflow, file formats, provenance contracts, current implementations |
| GACP, TrueTrace, Project Cleanup | Artifact preservation, artifact intelligence, repository reconciliation, and cleanup may intersect while retaining different responsibilities | Historical boundary decisions, manifests, artifact schemas, execution controls |
| TrueTrace, Movie Library | Movie-library workflows may be a domain-specific use case or predecessor for generalized artifact intelligence | Code lineage, contracts, test evidence, historical ownership decisions |
| DAIOP, PEIS, PSMS, AzerothCore tooling | Governed diagnostics, engineering execution, server operations, and platform adapters may share selected operational capabilities | Authority boundaries, command execution models, adapters, audit records |
| ALIP, GAAL, blAIne orchestration | Private/local research infrastructure, public cloud proof artifacts, and model orchestration may be complementary infrastructure layers | Historical scope decisions, actual hardware/cloud deployments, cost and data-boundary policies |
| CompAInion Game Substrate, VTCOP, AzerothCore companion projects | Persistent actors, memory, event interpretation, game adapters, and simulation may offer reusable concepts or interfaces | Domain models, game-specific constraints, historical architecture decisions, actual code |
| blaine-azerothcore, mod-compainion, blaine-compainion-control, mod_ultimate, PSMS | Server platform, modules, client addon, unified gameplay module, and server control plane may be related but are not assumed to be one project | Dependency declarations, build/deployment workflows, code ownership, chat decisions |
| BAVS, Gameplay Media Production, KAPPS, MARRS, ClearVoice, Movie Library | Audio/video processing, media analysis, creative production, speech, and artifact management may share infrastructure selectively | Shared libraries, pipelines, format contracts, privacy and rights constraints |
| Human Capability Project, AGAS, Mozilla Fellowship, Career Knowledge Framework, Professional Services Framework | Human agency, public accountability, research, career evidence, and service development may be connected at mission or evidence level | Historical mission statements, governance documents, approved relationships, data ownership |
| blAIne, blaineai.me, profile repository, LinkedIn Articles | Ecosystem coordination, public presentation, professional identity, and published writing may need controlled synchronization | Approved public messaging, publication provenance, privacy/visibility rules |

## Relationship vocabulary

Use explicit labels rather than vague arrows:

- **Owns:** One project is the accountable owner of a component or capability.
- **Implements:** A repository contains an implementation owned by a project.
- **Consumes:** A project uses a capability through a defined interface.
- **Provides:** A project exposes a capability to another project.
- **Depends on:** A project cannot meet a defined requirement without another.
- **Shares evidence with:** A project may reference another project's evidence without transferring authority.
- **Coordinates:** A project manages cross-project work without owning the participants.
- **Related:** A meaningful relationship exists but no stronger relationship is established.
- **Candidate:** A relationship has been proposed for investigation only.
- **Supersedes:** A later artifact or project formally replaces an earlier one.
- **Historical lineage:** One project evolved from or was informed by another, without implying current dependency.

## Rules

1. Every confirmed relationship must cite the decision, contract, code, or other evidence supporting it.
2. Record the direction of a relationship; "related to" is not sufficient for an integration claim.
3. Record whether the relationship is implemented, tested, proposed, historical, or unresolved.
4. Preserve project-specific authority, data boundaries, and acceptance criteria.
5. Do not merge projects because their READMEs use similar words or describe overlapping capabilities.
6. When evidence conflicts, retain the conflict and identify what would resolve it.
7. Update this register as each project is ingested; do not wait until all repositories have been reviewed.

## Initial state

All relationships in the table above are candidates for investigation. None is promoted to a confirmed dependency or implemented integration by this document.
