# Storage Discovery, Classification and Migration Framework

**Captured:** 2026-12-26
**Status:** Deferred proposal — owner requested preservation for later work, not implementation.
**Scope:** Ecosystem-level storage governance and personal resource organization. No new repository, implementation, scan, or migration is authorized by this document alone.

## 1. Owner intent

Build a reusable utility, initially for the Steam Deck, to inventory internal storage and compare it with the existing WD5T archive, classify and group resources, and propose where they belong before moving anything. Organize gradually in reviewable batches; avoid scattered tools, redundant permanent copies, and unnecessary downloads. Preserve resources that already belong to projects rather than sorting them solely by extension.

The owner explicitly wants general documents, images, music and other media grouped appropriately, except where specific project ownership can be demonstrated. Retro emulators, ROMs and related material must also be recognized. Discover actual source repositories anywhere on the internal drive and reconcile them into appropriate canonical repository storage without losing local work.

The canonical WD5T base used today is `/run/media/deck/WD5T/data_archive/`. Treat this as a configurable deployment path, not a hardcoded framework assumption. Later support other computers and disks.

## 2. Functional requirements

| ID | Capability | Requirement |
| --- | --- | --- |
| F01 | Discovery | Scan explicitly selected internal and external roots, including hidden directories, without unintended mount traversal. |
| F02 | Inventory | Persist paths, sizes (allocated and logical where possible), timestamps, types, ownership, modes and scan errors. |
| F03 | Identification | Use extensions, names, signatures, metadata and directory structures; do not classify by extension alone. |
| F04 | Grouping | Recognize complete logical resources and preserve related files and meaningful directory hierarchies. |
| F05 | Project ownership | Establish ownership using documented evidence; flag ambiguous candidates. |
| F06 | Repository discovery | Identify Git repositories, worktrees, bare repos, forks, submodules and non-Git source projects. |
| F07 | Repository reconciliation | Compare remotes, histories, refs, local branches, stashes, untracked/ignored files, and working-tree changes before consolidation. |
| F08 | Duplicate detection | Identify byte-identical files and collections using size filtering and verified checksums; account for hard links. |
| F09 | Version identification | Distinguish exact duplicates from different revisions, variants and intentional backups. |
| F10 | Dependency discovery | Identify configurations, launchers, application references and project paths that may depend on a resource. |
| F11 | Archive inspection | Inspect supported archives without unnecessary extraction; bound resource usage and treat contents as untrusted. |
| F12 | Destination mapping | Propose canonical destinations with reasons, collision detection and confidence. |
| F13 | Existing archive reconciliation | Compare discoveries against WD5T's existing inventory and structure before proposing changes. |
| F14 | Classification confidence | Preserve evidence, rule/version and uncertainty for each proposed classification. |
| F15 | Manual classification | Allow owner review/correction and retain the decisions for later scans. |
| F16 | Migration plans | Generate read-only, reviewable batch plans with paths, size, dependencies, preconditions, conflicts and rollback steps. |
| F17 | Migration execution | Execute only explicitly approved batches with transactional staging and interruption handling. |
| F18 | Reference updates | Update approved affected paths/configurations; preserve reversible backups of edits. |
| F19 | Integrity verification | Compare checksums, completeness, permissions, ownership, links, timestamps and extended attributes as applicable. |
| F20 | Functional verification | Test relocated tools, repositories, apps and resource relationships before retiring originals. |
| F21 | Cleanup | Remove redundant originals only after integrity and functionality verification and explicit approval; preserve intentional backups. |
| F22 | Recovery | Persist migration journals and safely recover or roll back incomplete operations. |
| F23 | Incremental scanning | Resume scans and detect changes without unnecessarily rereading all content. |
| F24 | Reporting | Report current storage, duplicate candidates, conflicts, and estimated recoverable space without double-counting. |
| F25 | Multi-device support | Support additional registered computers and disks through configurable roots and stable device identification. |
| F26 | Extensible classification | Add configurable rules/adapters without rewriting the core scanner. |
| F27 | Audit history | Preserve inventory snapshots, decisions, migrations, verification and recovery results. |

## 3. Classification hierarchy

1. Protect operating-system and application-managed resources; report rather than automatically relocate.
2. Detect complete repositories and logical resource groups before classifying individual files.
3. Apply verified project ownership ahead of generic file type.
4. Identify shared development tools, dependencies and runtimes.
5. Classify remaining resources by purpose and content.
6. Flag uncertain/conflicting classifications for review; never blindly move them into an unclassified directory.

Acceptable project-ownership evidence includes repository membership, source manifests, documented directory structures, explicit configuration references, matching checksums against known assets, and owner confirmation. A project name in a filename alone is a clue, not proof. Do not split game assets, model bundles, or research datasets into generic media folders.

## 4. Resource categories and provisional destination map

Reconcile against existing WD5T directories before creating further structure. These are proposed names, not an approved reorganization.

| Resource | Proposed relative location |
| --- | --- |
| General PDFs, office files, notes, presentations | documents/ |
| Photos, screenshots, wallpapers, artwork | images/ |
| Songs, albums, music collections | music/ |
| Podcasts, recordings and non-music audio | audio/ |
| Movies, recordings and other video | videos/ |
| Ebooks, publications, general manuals | ebooks/ |
| General ZIP, TAR, RAR, 7z archives | archives/ |
| Installers, standalone software, AppImages | software/ |
| Repositories, source projects and forks | repositories/ |
| Verified project-specific resources | project_data/ or the owning repository, as appropriate |
| Shared development tools and SDKs | development_tools/toolchains/ |
| Shared dependency caches (Cargo, pip, npm) | development_tools/caches/ |
| Containers, images, volumes, definitions | development_tools/containers/ |
| AI models, weights, tokenizer/config bundles | models/ |
| AI datasets/training/inference resources | existing appropriate model, research or project directory |
| Shared Wine/Proton and execution environments | runtimes/ |
| General research and engineering corpora | research/ |
| Retro gaming | gaming/retro/ |
| PC gaming clients, installers, mods, saves | gaming/pc/ |
| Gaming utilities | gaming/tools/ |
| Intentional backup sets | backups/ |
| Application caches | evaluate individually; no blanket move |
| System-managed resources | protect in place |
| Ambiguous resources | report for review; unclassified/ only if approved |

### Retro gaming adapter

Recognize emulators and their packaging (native executable, Flatpak, AppImage), ROMs, disc images, BIOS, firmware, save files, save states, configuration, cheats, patches, mods, artwork and manuals. Candidate subdirectories: `gaming/retro/{emulators,roms,bios,firmware,saves,save_states,configurations,cheats,patches,mods,artwork,manuals}`. ROM libraries may be subdivided by platform (Nintendo, Sega, PlayStation, Atari, arcade, etc.).

Use file headers, extensions, known checksums and platform metadata where available (e.g. ISO, CHD, BIN/CUE, RVZ, CSO, IPS/BPS/UPS/xdelta). Recognize tools such as EmuDeck, RetroArch, Dolphin, PCSX2, RPCS3, PPSSPP and ES-DE. Preserve BIN/CUE sets, multidisc playlists, BIOS associations, save relationships and launcher paths. Installed emulators may need to remain internal; move libraries only after validating dependencies. Organize locally held material; acquisition of new game content is outside scope.

### Repository adapter

Search Downloads, Documents, old-drive imports, abandoned working directories and hidden paths. Treat repositories as whole resources, including Git metadata. Distinguish same-named repos, clones, forks, detached heads, linked worktrees, nested/submodule repositories, bare repositories, archives and source projects without Git. Compare commits, local refs, stashes, reflogs where relevant, dirty, ignored and untracked material, and associated worktree links. Same remote does not prove interchangeability. Do not merge, push, fetch, reset, clean, overwrite or discard local changes automatically.

Provisional repository subdivisions: blAIne ecosystem, upstream, forks, research, third-party and unclassified. Consult the existing ecosystem repository/project registries and actual local directory layout first; do not force this taxonomy on existing projects. Preserve submodules, alternates, LFS material and linked worktree dependencies; verify Git object integrity and working state after approved relocation. A repository may require multiple worktrees or intentional backups even if one canonical repository identity is preferred.

## 5. Governance and safety

- G01 Verified project ownership takes priority over generic classification.
- G02 Filename alone is not proof of ownership.
- G03 Preserve repositories and all unique development history.
- G04 Preserve complete resource groups and relationships.
- G05 Prefer one canonical copy where practical; no permanent duplication merely to avoid planning.
- G06 Distinguish deliberate backups and versions from redundant copies.
- G07 Never automatically delete unidentified resources.
- G08 Protect system/application-managed resources; require explicit authorization and supported migration method for exceptions.
- G09 Never remove originals before integrity and functional verification.
- G10 Preserve relevant filesystem metadata, hard links, symlinks, ownership, ACLs and extended attributes where supported.
- G11 Record every migration and its justification.
- G12 Initial scanning is read-only with respect to scanned files; write reports/inventory only to a designated workspace.
- G13 Execution and cleanup require explicit owner approval; dry-run by default.
- G14 Work offline without mandatory network services.
- G15 Avoid unnecessary downloads and reacquisition.
- G16 Do not blindly follow links or cross mounts; detect loops and boundaries.
- G17 Protect credentials, tokens and sensitive personal data; local reports should not be published to GitHub. Redact remote URLs containing credentials.
- G18 Stop safely if the destination is unmounted, the device identity changes, insufficient space is found, or source preconditions no longer hold.

Additional implementation safeguards proposed for review: no overwrite on collision; no blanket cache removal; preserve unique data even when names match; record denied paths instead of escalating privileges automatically; revalidate checksums and file identity at execution time; never count hard links as multiple physical copies. Never treat a general-purpose file mover as a safe substitute for application-specific migration procedures.

## 6. Proposed technical approach (not yet approved)

Python CLI with modular scanner/adapters; SQLite inventory and migration journal; declarative YAML/JSON classification rules; SHA-256 on duplicate candidates; file signatures/MIME identification; Git read-only analysis; Markdown/CSV/JSON reports. Use native filesystem operations or rsync only after an approved migration plan and appropriate adapter checks. Pytest and synthetic fixtures first.

Pipeline: explicit roots → discovery → grouping → classification/evidence → compare canonical inventory → version/dependency analysis → proposed map → owner review → approved batch → verification → approved cleanup → incremental inventory maintenance.

Separate read-only inventory/classification commands from mutation commands. The first release must not include automatic relocation or deletion. Demonstrate scan interruption/restart, symlink/mount boundaries, inaccessible files, false-positive filenames, archive bounds, duplicates/hard links, repo histories and worktrees, and redacted reports. Benchmark on modest hardware and avoid unnecessary I/O from hashing large files. Later migration tests must cover collisions, drive removal, partial transfers, changed sources, rollback, permissions and application verification.

## 7. Initial context and deferred work

The discussion originated from locating Rust build tooling for the legacy FFXIV emulator, but the owner explicitly broadened the goal to overall internal-drive organization. An ad hoc Podman migration was suspended in favor of inventory-first design.

Owner-provided observations (approximate, at capture time; remeasure later):
- Internal Podman storage: 13 GB, 40 images, 11 stopped containers, six volumes; rootless overlay storage.
- Internal application caches: 65 GB (not automatically reclaimable).
- Already-acquired Cargo cache on WD5T: 1.8 GB under the PSMS FFXIV acquisitions directory.
- WD5T: ext4, approximately 3.3 TB available.
- Existing FFXIV builder images and Rust container image may be reusable; avoid new toolchain downloads until inventoried.
- Provisional development_tools subdirectories were created for toolchains, caches, containers/storage, containers/definitions and manifests. No storage migration was performed in this discussion.

Do not confuse source-controlled .cargo configuration directories in research corpora with an installed Rust toolchain or shared dependency cache. Podman needs an application-specific relocation plan preserving rootless UID/GID mappings, overlay metadata, volumes and configuration; its temporary runtime root should remain local. External-disk dependency and mount handling require validation.

## 8. Resumption checklist

When the owner decides to resume:
1. Read this document; confirm requirements and permission to begin.
2. Review the existing blAIne ecosystem and PSMS/CICS tooling for overlapping inventory capabilities before creating a repository.
3. Confirm selected internal/external roots and exclusions; establish a local designated inventory output location.
4. Implement and test the read-only discovery/inventory/classification baseline using synthetic fixtures.
5. Scan selected real roots only after authorization; produce a resource map, duplicate candidates, uncertainty and proposed canonical destinations.
6. Review proposed organization and project ownership with the owner; do not execute moves.
7. Only after separate approval, develop and test controlled migration adapters, then apply small verified batches and approved cleanup.
8. Extend to other devices over time.

Success is a reliable, repeatable inventory and evidence-backed destination map first, then safe consolidation that retains project integrity, preserves personal resources, and reduces unnecessary duplicates. Do not resume implementation autonomously: the owner has deferred this work.
