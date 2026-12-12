# Shared Capabilities Register

**Status:** Discovery hypotheses; capability ownership not yet assigned  
**Last reviewed:** 2026-12-12

## Purpose

This register identifies capability areas that may recur across the portfolio. It is intended to guide ingestion and identify opportunities for reuse without prematurely creating a central platform or moving capabilities away from their current owners.

A capability is not shared merely because multiple projects could theoretically use it. Reuse requires evidence of a common requirement, a clear owner, a stable contract, appropriate security boundaries, and a demonstrated benefit.

## Candidate capability domains

| Capability domain | Candidate projects / areas to examine | Questions to resolve |
|---|---|---|
| Conversation acquisition and preservation | Chat Archive Extractor, CICS, ACMP | Which formats, source identities, and preservation guarantees are authoritative? |
| Retrieval and knowledge access | RAGS, CICS, Engineering RAG Corpus, PEIS, KGI | Which functions are generic, which are domain-specific, and who owns corpus policy? |
| Evidence, provenance, and artifact lifecycle | GACP, TrueTrace, KGI, CICS, AGAS | Which records are authoritative and how are review, approval, promotion, and audit separated? |
| Governed task execution | DAIOP, PEIS, GFOS, PSMS, blAIne orchestration | Which execution contracts are reusable and which authority rules remain domain-owned? |
| Model inference and orchestration | blAIne, ALIP, GAAL, CICS and domain consumers | What capabilities, model metadata, device constraints, and execution provenance are required? |
| Hardware and environment diagnostics | DAIOP, Adaptive Game Optimizer, ALIP, PEIS | Which telemetry and diagnostic contracts are common without conflating domain-specific validation? |
| Identity, access, and policy | KGI, BGF, DAIOP, GFOS, AGAS, PEIS | What identity scopes, permissions, policy authorities, and audit requirements differ? |
| Audio, speech, and language processing | ClearVoice, KAPPS, MARRS, BAVS, gameplay media | Which processing components can be reused while respecting consent, privacy, and source quality? |
| Media and artifact analysis | TrueTrace, Movie Library, BAVS, gameplay media, Pocket Titan | Which artifact abstractions are genuinely generic and which require domain-specific analyzers? |
| Simulation, event, and actor models | CompAInion, VTCOP, AzerothCore companion work, Townstar Console, Gods and Men | Are event/entity concepts shared, or do similar terms conceal incompatible domain semantics? |
| Public information and evidence presentation | AGAS, blaineai.me, Human Capability Project, Mozilla Fellowship | What can be public, what requires review, and what must remain private? |
| Professional and career evidence | Career Knowledge Framework, Professional Services Framework, LinkedIn Articles | What evidence and approval rules govern claims about experience, services, and publication? |

## Capability ownership record

Before a capability is declared shared, record:

1. Capability name and precise responsibility.
2. Owning project and repository.
3. Consumers and use cases, with evidence.
4. Stable input/output contract and version.
5. Data classification and access policy.
6. Authority and approval boundaries.
7. Validation and acceptance criteria.
8. Operational dependencies and failure behavior.
9. Current implementation and test evidence.
10. Migration cost and reason reuse is preferable to local implementation.

## Reuse decision rule

Prefer a shared capability only when the projects have materially compatible requirements and the shared contract reduces duplication without weakening domain governance. Otherwise, retain separate implementations and document the conceptual similarity.

No shared service, library, database, or platform is declared implemented by this register.
