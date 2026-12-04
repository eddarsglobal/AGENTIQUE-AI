# ENVIRONMENT.md — Development Environment, Resource & Storage Lifecycle Intelligence

<!-- AGENTIQUE AI | Specific Living Development Environment Template | v1.1.0 -->
<!-- Adopt in the target project. Resolve applicable placeholders through actual authorized inspection and developer instructions. Unresolved fields are unknown, not permissions, paths to execute, or evidence. -->

## 1. Environment identity and authority

| Field | Actual value / reference |
| --- | --- |
| Project | `{{PROJECT_NAME}}` |
| Environment registry revision | `{{ENVIRONMENT_REVISION}}` |
| Machine / workspace scope | `{{MACHINE_AND_WORKSPACE_SCOPE}}` |
| Operating system and architecture | `{{OS_AND_ARCHITECTURE}}` |
| Authorized development locations | `{{DEVELOPMENT_LOCATIONS}}` |
| Protected repository roots | `{{PROTECTED_REPOSITORY_REFERENCES}}` |
| Applicable storage and cleanup authorization | `{{CLEANUP_AUTHORITY_AND_SCOPE}}` |
| Last relevant observation / limitations | `{{OBSERVATION_REFERENCE}}` |

ENVIRONMENT.md describes the actual technical resources available for authorized development and governs the placement, lifecycle and safe cleanup of development artifacts. It must help agents avoid unnecessary downloads and installations, maintain sufficient working storage, and prevent avoidable saturation of the operating-system volume.

Apply AI_SPEC.md, AI_CODING.md, AI_REASONING.md, AI_OPTIMIZATION.md and AI_RESEARCH.md as adopted through AGENTS.md. Respect higher-priority instructions, actual permissions, developer decisions, confidentiality, security and mandatory protections.

PROJECT.md defines approved product constraints and repository synchronization; ARCHITECTURE.md defines technical structure; CAPABILITIES.md describes product and agent abilities; CONTEXT.md preserves operational continuity; DECISIONS.md records significant authorized decisions; ROADMAP.md or the established RoadMap defines development order. Reference existing state and test records where adopted. Guardian and Bureau retain their actual established authority.

This file is an environment and artifact-management practice, not a system daemon, executable cleaner, permission grant or background scheduler. Periodic maintenance is performed during actual authorized work or by a separately authorized mechanism. Do not create another documentation file, global inventory service or cleanup infrastructure solely to implement this template.

## 2. Supreme environment principles

1. Discover actual resources and versions before proposing new tools, dependencies, downloads or installations.
2. Prefer compatible resources already available within the authorized environment.
3. Respect the developer's explicitly requested artifact destination; otherwise use appropriate standard user folders.
4. Make development artifacts identifiable and maintain their useful lifecycle.
5. Anticipate storage demand and prevent avoidable operating-system volume saturation.
6. Perform proportionate periodic cleanup of verified obsolete development artifacts, including eligible artifacts manually downloaded by the developer.
7. Never modify or delete any local Git repository or GitHub remote content as part of cleanup.
8. Preserve current work, required prior versions, rollback artifacts, unique evidence, user data and resources still in use.
9. Verify provenance, exact paths, dependencies, preservation and actual authorization before deletion.
10. Keep ambiguous, unverified, protected or necessary items; do not sacrifice integrity to free space.
11. Report actual storage observations and actual cleanup results, not estimates presented as measurements.
12. Keep the environment registry concise, portable and aligned with authorized project records.

Do not assume access to a developer's computer from a separate execution sandbox or a remote repository connector. Do not treat a Markdown instruction as an expansion of tool permissions.

## 3. Operating system intelligence

Discover the relevant host, guest, container, remote machine, target and build environment separately.

| Environment | OS / version / architecture | Role | Actual access / verification |
| --- | --- | --- | --- |
| `{{ENVIRONMENT_ID}}` | `{{OS_VERSION_AND_ARCHITECTURE}}` | `{{HOST_BUILD_OR_TARGET_ROLE}}` | `{{ACCESS_AND_EVIDENCE}}` |

Use the actual approved platform matrix from PROJECT.md. Distinguish macOS Intel and Apple Silicon, Windows, Linux and other applicable targets. Do not infer native target execution from cross-compilation or claim host access from a remote sandbox.

Resolve the actual user home and standard directory locations through appropriate supported OS mechanisms. Localized, redirected, synchronized or relocated directories may differ from literal conventional path names. Verify ownership, mount identity and access before use. Do not assume that similarly named directories on different machines refer to the same filesystem.

Prefer read-only environment inspection. Do not alter system settings, disable security controls, change network configuration or escalate privileges merely to discover resources.

## 4. Hardware and resource intelligence

| Resource | Detected identity / capacity | Current availability | Compatibility / evidence |
| --- | --- | --- | --- |
| `{{RESOURCE_ID}}` | `{{IDENTITY_AND_CAPACITY}}` | `{{OBSERVED_AVAILABILITY}}` | `{{COMPATIBILITY_REFERENCE}}` |

Discover relevant CPU, GPU, RAM, VRAM, accelerators, storage volumes and device capabilities using available authorized mechanisms. Distinguish total capacity, currently available resources, allocation limits and actual consumption. Account for virtualization, quotas, shared storage and concurrent work where material.

Use AI_OPTIMIZATION.md to match workload to required resources. Reuse appropriate native hardware and existing capacity before proposing new infrastructure. Do not assume theoretical performance, linear scaling or unrestricted device access from hardware specifications.

Do not rent resources, incur charges or activate protected devices without actual authorization. Financial capacity and technical availability do not imply permission.

## 5. Development tools and compilers

| Tool / compiler | Actual executable or supported entry point | Version / target | Availability / verification |
| --- | --- | --- | --- |
| `{{TOOL_ID}}` | `{{TOOL_REFERENCE}}` | `{{VERSION_AND_TARGET}}` | `{{VERIFICATION}}` |

Identify relevant compilers, SDKs, interpreters, package managers, Git tools, build systems, test runners, signing mechanisms and editors. Discover the tools already available before recommending installation.

Verify exact version and compatibility where consequential. A command name or installed package does not prove it resolves to the expected executable or supports the intended target. Distinguish host tools from target toolchains and build dependencies from runtime dependencies.

Use the project's actual verified commands and environment conventions. Reference AGENTS.md and existing manifests instead of duplicating command catalogs. Do not globally upgrade tools, install dependencies, modify PATH or change signing configuration without applicable authority.

## 6. Runtime and dependency discovery

Maintain a minimal reference to significant runtime and dependency conditions. Use authoritative manifests, lockfiles, existing configuration owners and actual inspection.

| Runtime / dependency | Required contract | Detected version / source | Compatibility / limitations |
| --- | --- | --- | --- |
| `{{DEPENDENCY_ID}}` | `{{REQUIRED_CONTRACT}}` | `{{ACTUAL_VERSION_AND_PROVENANCE}}` | `{{COMPATIBILITY_AND_LIMITS}}` |

Distinguish installed, available, compatible, authorized, loaded and operational. Reuse compatible installed runtimes, libraries and cached artifacts when safe. Verify provenance, integrity, license and version constraints.

Do not download a second copy of a valid resource merely because a new chat begins. Do not silently replace an approved dependency, engine, provider or protocol. If a required component is missing, identify the smallest justified acquisition or installation and its storage, security and authority implications.

Do not clean active runtime dependencies, package caches, build caches or shared tool resources simply because they consume space. Such items are eligible only when they are specifically in the authorized cleanup scope and their redundancy, lack of use and recoverability have been established. Never purge a system-wide cache as a default project-cleanup operation.

## 7. AI engines and models

For applicable AI projects, discover existing authorized inference engines, models, tokenizers, voice assets, runtime libraries and accelerators.

| Engine / model | Identity / version / integrity | Supported task and target | Actual readiness / reference |
| --- | --- | --- | --- |
| `{{AI_RESOURCE_ID}}` | `{{MODEL_OR_ENGINE_IDENTITY}}` | `{{TASK_AND_TARGET}}` | `{{READINESS_AND_EVIDENCE}}` |

Respect PROJECT.md local, offline, open-source, provider and model constraints. Verify model provenance, licensing, compatibility, quantization or format where relevant. Distinguish model file presence, verified identity, successful load, actual inference and task-quality qualification.

Reuse compatible models already available rather than duplicate large downloads. Preserve models, weights, checkpoints, datasets, tokenizers and voice resources needed by the current project, other authorized projects, reproduction or recovery. Never classify them as obsolete solely by age, size or infrequent access.

Do not activate remote inference, switch providers, download a new model or rent GPU capacity merely to populate this registry. Use actual authority and approved product requirements.

## 8. Native devices and network environment

Record relevant native devices, supported OS APIs, connectivity, service transports and actual access conditions.

| Resource / service | Actual environment and identity reference | Access / permission / readiness |
| --- | --- | --- |
| `{{DEVICE_OR_SERVICE}}` | `{{SAFE_RESOURCE_REFERENCE}}` | `{{ACCESS_AND_READINESS}}` |

Distinguish device presence, permission, API availability, native access and demonstrated operation. For API and MCP services, distinguish endpoint reachability, authenticated session, tool discovery, authorized scope and actual functional execution. CAPABILITIES.md records the operations agents can perform; this section records the environment supporting them.

Do not expose private credentials, sensitive endpoints or personal information in shared documentation. Do not probe unauthorized systems, bypass permissions, stop unrelated processes or alter system networking to inspect the environment.

Honor offline and connectivity restrictions. A previously established session or connection does not prove present availability.

For material agent execution, reference actual task-owned resource reservations, applicable quotas, binding limits and available accounting or cancellation mechanisms in the existing environment records. Distinguish tool capability from enforced credential/target scope, and requested limit from technically enforced limit. Use existing scoped credentials and supported expiration/revocation where appropriate; do not revoke shared credentials, stop unrelated services, invent access or claim a Markdown limit is enforced. Keep only non-sensitive references and reconcile actual resource state after interruption.

## 9. Intelligent storage management

The agent must control and understand where development files are written, generated, downloaded, extracted and retained. Use the smallest suitable storage arrangement consistent with developer instructions and project requirements.

In the absence of an explicit destination, choose the appropriate existing standard user directory:

| Standard location | Typical appropriate use |
| --- | --- |
| Documents | Organized project work and retained development artifacts outside protected repository roots |
| Downloads | Downloaded deliveries, candidate versions, installers and temporary delivery archives |
| Desktop | Developer-facing deliveries or work explicitly suited to the desktop |

These are permitted location classes only within actual workspace permissions. Resolve their real OS-specific locations. Prefer an existing suitable project-specific directory and clear naming rather than scattering copies across several folders. Do not interpret this table as authority to scan or modify all contents of these directories.

Keep short-lived intermediate files in an appropriate authorized task-owned temporary workspace when compatible with the developer's destination requirements and tool behavior. Store retained deliverables in the requested or selected user-facing destination, not an inaccessible transient sandbox.

Where practical, identify project, version or revision, artifact type and relevant target in the filename or existing containing directory. Avoid ambiguous filenames, unintended overwrites and unnecessary copies. Preserve tool-required names and package structures.

Before creating or extracting large artifacts, verify actual destination, available storage, permissions and the effect on the operating-system volume and any other affected volume. Avoid accidental duplicate extraction, repeated download and redundant build output.

Never relocate a repository, application, model store or developer-owned file solely to improve storage organization.

### Local AGENTIQUE AI instruction resources

Keep adopted universal specifications as verified independent project-local resources inside the authorized canonical repository (default `.agentique-ai/`, or an existing suitable location). Record exact source revision, content identities and paths in AGENTS.md and existing applicable records. Retrieve once per authorized adoption when needed, then reuse local copies. Do not require a permanently connected MASTER, shared mutable checkout, nested Git clone or repeated download. These active instruction copies and their provenance are protected project resources, not obsolete caches; never delete them through cleanup.

The official MASTER https://github.com/eddarsglobal/AGENTIQUE-AI (ID 1475905692, formerly AI-SPEC) is read-only from consuming projects. Modification and push are strictly prohibited, including indirect mutation and writes through other tools or agents. Do not install a writable MASTER remote into the consuming project. Use actual read-only credentials where available and verify destinations; do not claim enforced access isolation from this document alone. Authorized adoption updates must preserve local project-specific records and the approved version until successful verification; no automatic upstream or reverse synchronization.

## 10. Developer location priority

An explicit developer-requested location takes priority over standard Documents, Downloads and Desktop choices, subject to actual authorization, platform constraints and safety.

| Artifact type / workstream | Authorized destination | Origin of instruction / restrictions |
| --- | --- | --- |
| `{{ARTIFACT_TYPE}}` | `{{DESTINATION_REFERENCE}}` | `{{DEVELOPER_INSTRUCTION_REFERENCE}}` |

Honor the exact applicable destination when feasible. If it is unavailable, inaccessible, incompatible or unsafe, report the specific limitation rather than silently choosing an unrelated location. Do not claim a file is on the developer's machine when it exists only in a separate sandbox.

A destination instruction is not permission to delete existing files, overwrite a retained deliverable, expose confidential data or move unrelated work. Custom destinations must remain within the actual authorized scope.

Treat explicitly designated retained versions, reference artifacts, backup locations and protected folders as protected. A custom output directory may participate in cleanup only when the applicable authorization covers the specific development artifacts within it; placement permission alone is insufficient.

## 11. Development artifact lifecycle

Manage meaningful development artifacts throughout their useful life, whether created by an agent, generated by a tool, or downloaded manually by the developer.

| Artifact category | Typical items |
| --- | --- |
| Versions and deliveries | Candidate releases, historical packages and downloaded versions |
| Archives | Delivery ZIP/TAR archives, disk images and redundant extracted copies |
| Build and compilation outputs | Binaries, object files, intermediate build products and packages |
| Testing artifacts | Fixtures, generated results, temporary test workspaces and reports |
| Experiment outputs | Intermediate generated samples, datasets or results explicitly classified as disposable |
| Logs and diagnostics | Build, runtime, test and qualification outputs |
| Temporary artifacts | Task-owned scratch files and reproducible intermediate outputs |

Maintain only useful artifact references in existing project records or a compact table where needed:

| Artifact / project | Location / identity / version | Current role | Preservation / cleanup status |
| --- | --- | --- | --- |
| `{{ARTIFACT_ID}}` | `{{ARTIFACT_REFERENCE}}` | `{{CURRENT_USE}}` | `{{PRESERVATION_STATUS}}` |

Track active, retained, required-for-rollback, unique-evidence, candidate-for-cleanup, protected, unknown and removed states as applicable. Do not treat these labels as automatic authorization.

Reuse a compatible artifact rather than download or build another copy. Preserve actual release identities and valid evidence. A source revision may reproduce code but not necessarily the exact signed binary, experiment result, model checkpoint or independent qualification receipt.

When an artifact has served its purpose, evaluate its continued use, retention, dependencies, reproducibility and evidence value before declaring it obsolete. Do not delete a file merely because a newer version exists.

## 12. Disk space monitoring

Observe actual storage conditions at appropriate checkpoints during authorized development: project or session entry when material, before and after substantial downloads, extraction, compilation, testing, packaging or generation, and periodically during long or artifact-producing work when the agent is active.

| Volume / filesystem | Observed capacity / available space | Relevant workload demand | Observation / limitation |
| --- | --- | --- | --- |
| `{{VOLUME_REFERENCE}}` | `{{ACTUAL_STORAGE_OBSERVATION}}` | `{{RELEVANT_WORKLOAD_DEMAND}}` | `{{OBSERVATION_TIME_AND_SCOPE}}` |

Identify the operating-system volume and affected artifact volumes using actual filesystem information. Distinguish apparent file sizes, allocated blocks, reclaimable storage, quotas and actual available space. Shared storage, snapshots, hard links, copy-on-write clones, compression and cloud-managed files can affect the result.

No fixed universal free-space threshold, minimum capacity figure or percentage is imposed by this template. Determine storage readiness from current measured availability, actual workload requirements, concurrent activity, temporary expansion, operating-system needs and applicable explicitly authorized project or environment constraints.

Do not assume space on one volume is available on another. Do not report a separate sandbox's storage as the developer's disk state.

Monitoring means proportionate checks during actual work. It does not require installing a monitor, running an unattended process, continuously polling storage or creating a status commit for every observation.

## 13. Predictive storage requirements and saturation prevention

Before a substantial storage-consuming operation, estimate the peak additional storage required on each affected volume. Consider the actual operation rather than only its final output size.

Relevant components may include downloads, compressed and extracted copies, temporary files, compiler intermediates, test fixtures, generated outputs, packaging, migration and recovery requirements, retained working artifacts, concurrent operations and necessary operating-system working space.

Use measured sizes, manifests and trustworthy estimates when available. Identify uncertainty and avoid invented precision. Account for overlapping stages; do not automatically assume every stage's maximum occurs simultaneously.

If available storage is insufficient or the operation risks saturation:

- Reuse compatible local resources and already available artifacts.
- Avoid redundant downloads, duplicate copies and unnecessary builds.
- Use streaming, staged execution or smaller batches where consistent with required functionality and integrity.
- Evaluate eligible obsolete artifacts under Sections 14–17.
- Use an alternative authorized destination or volume only when consistent with developer instructions and actual access.
- Defer only the affected operation if no safe feasible option exists; state the actual missing condition and continue independent authorized work.

Do not fill the disk to failure, remove protected resources or relax verification to satisfy a storage estimate. Do not guarantee that an estimate prevents every operating-system storage issue.

## 14. Intelligent periodic disk cleaning

The agent must periodically assess and, when authorized, remove obsolete project-development artifacts to prevent avoidable storage accumulation. This includes eligible old versions, tests, builds, compilations and other deliveries manually downloaded by the developer.

Use proportionate maintenance checkpoints during active development, particularly after completed artifact-producing increments, when substantial obsolete copies accumulate, and when upcoming operations require additional space. Do not wait for disk exhaustion before evaluating eligible cleanup.

The default candidate locations are the actual authorized Documents, Downloads and Desktop directories and explicitly authorized custom locations. Scope discovery to identifiable project artifacts. Do not perform unrestricted deletion or inspect unrelated private contents. A shared directory or another project's artifact is not automatically in scope.

Apply this lifecycle:

1. Observe actual available space and current project workload.
2. Discover identifiable development artifact candidates within authorized locations.
3. Exclude protected repositories, protected paths, active and retained items before considering deletion.
4. Determine exact provenance, current use, dependencies, recovery needs and preservation.
5. Apply the eligibility conditions in Sections 15–17 and actual deletion authorization.
6. Remove only individually validated eligible artifacts using an appropriate authorized mechanism.
7. Verify actual removal and observed storage change, and record a concise result.

Do not request repeated approval for an action already covered by valid applicable standing authorization. If standing cleanup authorization is absent, ambiguous, expired or does not cover a particular destructive action, obtain the required consent before deletion or deliver a candidate report without deleting anything.

A general cleanup objective does not grant access beyond actual tools, machine ownership or workspace permissions. Do not install a scheduler or promise unattended cleanup merely because this policy calls for periodic maintenance.

## 15. Obsolete version and artifact detection

Age, size, version number, filename or location alone must never establish that an artifact is obsolete. Determine whether it is needed by current development, another authorized project, a user workflow, a rollback, a pending qualification, a historical evidence chain or a required release.

An artifact is eligible only if every applicable condition is established:

| Eligibility condition | Required determination |
| --- | --- |
| Identity | Clearly identified development artifact and actual owning project |
| Scope | Exact location and operation covered by actual authorization |
| Use | Not active, open for current work, required by a pending process or otherwise referenced |
| Retention | Not a protected, pinned, retained, backup or required rollback version |
| Source preservation | Corresponding source and required history verified in local Git and GitHub remote where applicable |
| Artifact preservation | Exact required artifact retained elsewhere or sufficiently reproducible for its actual purpose |
| Evidence preservation | Unique necessary logs, measurements, signatures and qualification receipts preserved and retrievable |
| Dependency preservation | No required runtime, model, cache, build or test dependency removed |
| Repository exclusion | Outside every protected repository, including indirect path relationships |
| Final authority | Actual authorized deletion scope established and target identity rechecked |

For a historical delivery associated with source code, verify the actual corresponding revision and necessary preservation in Git LOCAL and GitHub WEB before removal where applicable. A similarly named branch, newer commit or unverified claim of synchronization is insufficient. Uncommitted changes, local-only commits and inaccessible remote records require preservation of affected artifacts until the condition is resolved.

For exact signed releases, non-reproducible experiments, unique logs, generated data or historical binaries, source preservation alone is insufficient. Retain a verified necessary reference artifact or evidence record with its required identity and integrity.

A duplicate must be established by appropriate identity and content verification, not filename alone. Preserve the authoritative retained copy and required metadata. Do not delete a needed hard link or shared resource simply because another name exists.

If any condition is unknown, conflicting or unmet, retain the item. Do not infer that another project, tool or developer no longer needs it.

## 16. Absolute Git LOCAL and GitHub WEB protection during cleanup

All local Git repositories and GitHub remote content are excluded from storage cleanup. This prohibition applies to the complete local repository tree, not only tracked files or the .git directory.

Protected local content includes working trees, tracked and untracked files, ignored files, nested repositories, worktrees, submodules, bare repositories, Git object databases, indexes, refs, stashes, hooks, configuration, LFS resources, repository-local caches and build outputs. Never remove an item inside a protected repository as part of cleanup, even if ignored, generated, obsolete-looking or large.

Protect actual repository roots and associated Git storage locations, including custom locations, linked worktrees and external Git directories. Use authorized read-only discovery. A folder named Github is not the only possible repository location; do not rely on naming conventions alone.

Exclude any candidate that is a repository, inside a repository, an ancestor containing a repository, or a directory whose recursive removal could reach protected content. Do not follow symbolic links, junctions, reparse points, mount transitions or aliases into protected locations. Verify canonical paths, parent relationships and actual filesystem identity. If repository or path protection cannot be established, do not delete.

Remote protection includes repository contents, branches, commits, tags, history, releases, release assets, Git LFS data, pull requests, issues and other remote project records. Never perform a remote deletion, force-push, history rewrite, release pruning or repository mutation as a cleanup measure.

Do not use Git clean, reset, destructive checkout, garbage collection, prune or repository maintenance operations to reclaim space under this policy. Do not move, rename, archive or relocate repository data to evade the prohibition.

Read-only source and remote verification for artifact eligibility remains permitted within actual authority. Normal development commits, review and synchronization remain governed by PROJECT.md and AGENTS.md; they are separate from cleanup and do not weaken this protection.

When a development output resides inside a protected repository, retain it during this cleanup workflow. Report any storage constraint without modifying the repository.

## 17. Safe deletion, preservation and actual reclaim verification

Use the narrowest authorized deletion mechanism suitable for validated candidates. Prefer recoverable removal when consistent with the actual storage objective and developer policy. Permanent deletion requires applicable explicit or standing authority covering that operation. Moving files to Trash does not necessarily release usable disk space; report the distinction and never empty unrelated Trash contents.

Before each deletion:

- Confirm the exact item, owning project, artifact type, version and actual path.
- Verify authorized root containment and exclusion from every protected path and ancestor relationship.
- Verify current non-use, retention, required local/remote source preservation and artifact/evidence preservation.
- Recheck actual item identity and relevant path relationships immediately before removal; if concurrent changes or unsafe filesystem semantics prevent reliable verification, retain the item.
- Ensure the operation cannot reach unrelated files, other volumes or protected repositories.

Use individually validated paths, not broad wildcard deletion, unrestricted recursive removal, privileged system cleanup or age-based sweeps. Never delete a containing directory unless its entire affected content has been established as eligible and protected-path exclusion is reliable. Do not treat symbolic-link targets as deletion candidates. Avoid following links during traversal or removal.

Exclude personal documents, photos, unrelated downloads, installed applications, system files, user databases, credentials, OS recovery data, backups and necessary developer files. Do not uninstall software or delete active dependency/model stores as artifact cleanup. Protect cloud-synchronized locations from unintended remote deletion or propagation; if synchronization effects cannot be bounded and authorized, retain the item.

Preserve evidence before deletion using existing authorized records. Verify corresponding retained copies or reproducing inputs as needed, without creating unnecessary additional large copies. Do not publish private logs or secrets to GitHub merely to make an artifact eligible. A preservation requirement is not authority to upload confidential content or mutate a repository during cleanup.

After an authorized removal, verify that only selected items were removed. Observe actual available storage on the relevant volume and compare with the prior observation under comparable conditions. Distinguish selected artifact size, estimated reclaimable space, actual removed files and measured change in available space. Concurrent activity, Trash, filesystem allocation and shared blocks can make these values differ.

| Cleanup checkpoint | Actual result / reference |
| --- | --- |
| Authorized scope and locations | `{{CLEANUP_SCOPE}}` |
| Selected and retained candidates | `{{CANDIDATES_AND_RETENTION}}` |
| Preservation / repository exclusion checks | `{{PRESERVATION_CHECKS}}` |
| Deletion or recovery mechanism | `{{ACTUAL_OPERATION}}` |
| Actual removed items / failures | `{{REMOVAL_RESULT}}` |
| Observed available space before / after | `{{MEASURED_STORAGE_CHANGE}}` |
| Remaining limits and protected items | `{{REMAINING_LIMITATIONS}}` |

Do not fabricate storage savings or claim that cleanup occurred when only candidates were identified. If actual disk access is unavailable, report that limitation and do not substitute measurements from another environment.

## 18. Living environment registry and completion contract

Maintain ENVIRONMENT.md as a concise project-specific map of relevant resources, approved destinations and artifact lifecycle rules. Populate it from actual inspection, not assumptions. Keep machine-specific sensitive details out of public repositories; use safe authorized references.

During authorized development:

1. Recover applicable environment facts, developer destination instructions and protected locations.
2. Verify the resources and storage needed for the current task.
3. Reuse compatible tools, dependencies and artifacts where appropriate.
4. Place new outputs in the requested or appropriate authorized location, preserving existing data.
5. Perform proportionate periodic assessment and authorized cleanup of verified obsolete artifacts.
6. Update only materially affected environment and artifact references.
7. Report actual results, missing access, retained items and remaining storage constraints.

Use CONTEXT.md for essential continuity and references; use CAPABILITIES.md for actual agent operations; use existing state or test records for detailed results. Do not duplicate their contents or create a new file for each inventory. Preserve other agents' and developers' work.

Normal eligible development changes may be synchronized under PROJECT.md and AGENTS.md. Cleanup itself must never mutate Git LOCAL or GitHub WEB. Keep cleanup reporting separate from repository mutation; any documentation update or development synchronization must have its own authorized purpose and must not alter repository data as a storage-reclamation operation.

A successful storage-management result preserves needed development resources, keeps artifacts discoverable, reclaims space only from authorized obsolete items, and leaves protected repositories untouched. If insufficient eligible storage can be recovered, report the actual limitation rather than weakening preservation rules.

This template imposes no universal storage target. It does not execute maintenance, automatically detect every artifact, grant deletion authority, provide filesystem access or guarantee real-time monitoring. Its effectiveness depends on actual authorized agents, correct environment inspection, reliable evidence and safe scoped execution.
