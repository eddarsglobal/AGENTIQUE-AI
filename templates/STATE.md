# STATE.md — Verified Project State & Operational Status Intelligence

<!-- AGENTIQUE AI | Specific Living Project State Template | v1.1.0 -->
<!-- Adopt in the target project. Populate from actual authorized observations and authoritative records. Unresolved placeholders are unknown, not successful checks, instructions or permissions. -->

## 1. State identity and scope

| Field | Observed value / reference |
| --- | --- |
| Project | `{{PROJECT_NAME}}` |
| Canonical repository / workstream | `{{REPOSITORY_AND_WORKSTREAM}}` |
| State format revision | `{{STATE_REVISION}}` |
| Snapshot time (UTC or explicit offset) | `{{SNAPSHOT_TIMESTAMP}}` |
| Source baseline and relevant working-tree changes | `{{SOURCE_BASELINE}}` |
| Environments covered | `{{ENVIRONMENT_SCOPE}}` |
| Authoritative evidence references | `{{EVIDENCE_REFERENCES}}` |
| Known limits of observation | `{{OBSERVATION_LIMITS}}` |

STATE.md is the project's compact, evidence-grounded inventory of what actually exists, what has been verified, what works in each relevant environment, what remains unverified and what is blocked. It provides an as-of snapshot, not a guarantee of continuous real-time monitoring. STATE.md is an optional extension to AGENTIQUE AI V1.0.0. Use it only when a dedicated consolidated read model adds value beyond CONTEXT.md and existing primary records. TESTING.md is independently optional; neither extension is a prerequisite for the other or for the principal governance model.

The purpose is accurate development continuation, operational diagnosis, qualification and informed decisions. Do not replace actual evidence with optimistic status labels, invented progress or a previous assistant's assertions.

Use only material applicable sections. A simple library does not need a runtime-service, device or deployment inventory if those concepts are irrelevant. A complex distributed, scientific or hardware-dependent project may need multiple scoped rows. Do not create infrastructure simply to populate the template.

## 2. Document ownership and single source of truth

| Document / source | Responsibility |
| --- | --- |
| AGENTS.md | Project entry, execution conventions and adopted instructions |
| PROJECT.md | Approved objectives, requirements and constraints |
| ARCHITECTURE.md | Components, interfaces, ownership and actual/planned topology |
| CONTEXT.md | Operational memory, historical evidence, handoff and next action |
| DECISIONS.md | Authority, rationale and validity of significant decisions |
| RoadMap | Approved milestones, ordering and acceptance requirements |
| RoadMapGuardian / Bureau | Actual established controls, review, admission and qualification |
| Source, manifests, runtime and test records | Primary evidence of implementation and observed behavior |
| STATE.md | Current scoped status and evidence index across these dimensions |

Apply AI_SPEC.md, AI_CODING.md, AI_REASONING.md, AI_OPTIMIZATION.md and AI_RESEARCH.md as adopted through AGENTS.md. Respect higher-priority requirements, actual permissions and the latest authorized decisions.

STATE.md is a consolidated read model of project state, not a second authority over source, runtime, requirements or qualification. Reuse existing authoritative state reports or machine-readable records when available. Store the smallest useful summary and stable references, rather than duplicating full test suites, logs, inventories, RoadMap or architecture descriptions.

When adopting this file, CONTEXT.md may reference its current status rows rather than repeating them. Maintain a brief handoff in CONTEXT.md and detailed state distinctions here or in their established primary records. Do not independently rewrite another document's governance or status semantics.

## 3. Supreme state integrity principles

1. Never declare a positive state without evidence sufficient for the exact claim.
2. Keep planned, implemented, built, tested, packaged, installed, operational, qualified, certified and published states distinct.
3. Bind material state to the actual project, revision, artifact, environment, target and time.
4. Separate directly observed facts, reported results, supported inferences and unknowns.
5. Preserve negative results, blockers, partial coverage and failed checks rather than hiding them behind a global success label.
6. Do not transfer evidence between incompatible revisions, targets, environments or capabilities.
7. Reuse valid evidence and refresh only affected or materially stale facts.
8. Respect actual access, consent, isolation, financial and physical safety boundaries during state discovery.
9. Keep state consistent across authorized interfaces and repositories without overriding authoritative owners.
10. Update the affected status and evidence references when material changes occur; avoid unnecessary administrative work.

Apply these principles proportionately. State reporting is not permission to execute a new test, activate hardware, install software, spend funds or create a background monitoring service.

## 4. Current project dashboard — read first

| Dimension | Latest observed state | Subject / scope | Evidence / as of |
| --- | --- | --- | --- |
| Approved milestone | `{{MILESTONE_STATUS}}` | `{{MILESTONE_ID}}` | `{{ROADMAP_REFERENCE}}` |
| Source | `{{SOURCE_STATUS}}` | `{{SOURCE_REVISION}}` | `{{SOURCE_EVIDENCE}}` |
| Build | `{{BUILD_STATUS}}` | `{{BUILD_TARGET}}` | `{{BUILD_EVIDENCE}}` |
| Test | `{{TEST_STATUS}}` | `{{TEST_SCOPE}}` | `{{TEST_EVIDENCE}}` |
| Installation | `{{INSTALLATION_STATUS}}` | `{{INSTALLED_SUBJECT}}` | `{{INSTALLATION_EVIDENCE}}` |
| Runtime / real functionality | `{{RUNTIME_STATUS}}` | `{{RUNTIME_SCOPE}}` | `{{RUNTIME_EVIDENCE}}` |
| Qualification / admission | `{{QUALIFICATION_STATUS}}` | `{{QUALIFICATION_SCOPE}}` | `{{AUTHORITY_AND_EVIDENCE}}` |
| Git local / remote | `{{SYNC_STATUS}}` | `{{BRANCH_AND_REVISIONS}}` | `{{SYNC_EVIDENCE}}` |
| Release / production | `{{RELEASE_STATUS}}` | `{{RELEASE_SUBJECT}}` | `{{RELEASE_EVIDENCE}}` |
| Blocking conditions | `{{MATERIAL_BLOCKERS}}` | `{{AFFECTED_SCOPE}}` | `{{BLOCKER_REFERENCE}}` |

Remove irrelevant rows or label them NOT_APPLICABLE with a reason if the distinction matters. Use UNKNOWN or NOT_EXECUTED when evidence is absent. Do not assign a project-wide PASS based on the dashboard's appearance. Preserve the separate dimensions even when they happen to refer to the same version.

Link to the actual current RoadMap and CONTEXT.md for task sequence and next action. A status dashboard does not select a new objective or create permission to continue an operation.

## 5. State vocabulary and independent dimensions

Use clear, scoped statuses. Do not compress distinct states into an ambiguous universal DONE.

| Evidence / execution status | Meaning |
| --- | --- |
| NOT_APPLICABLE | The check or dimension does not apply to the approved scope; reason recorded where needed |
| UNKNOWN | Available information does not establish the state |
| NOT_EXECUTED | The identified operation or check was not performed |
| PREPARED | A concrete plan, script, fixture or candidate is ready, but the intended action is not established as executed |
| IN_PROGRESS | Actual work is underway or an incomplete work increment exists; distinguish live activity from a saved work item |
| PASS | The specified check passed under the identified conditions |
| FAIL | The specified check failed |
| BLOCKED | A specific unmet condition prevents the intended operation or verification |
| INCONCLUSIVE | Execution or evidence does not establish a decisive outcome |
| PARTIALLY_VERIFIED | Some identified verification conditions are supported; others remain unresolved |
| VERIFIED | Sufficient evidence supports the precise stated claim |
| STALE | Previously recorded information is insufficiently current for the present claim |
| CONTRADICTED | Material evidence conflicts with the claim |
| SUPERSEDED | A newer applicable record replaces this current-state claim |

Use separate domain-specific facts such as IMPLEMENTED, BUILT, PACKAGED, INSTALLED, OPERATIONAL, QUALIFIED, CERTIFIED, PUBLISHED, SYNCED and PRODUCTION_AUTHORIZED only when independently supported. These are not mandatory sequential steps or interchangeable grades.

For a runtime component, distinguish configured, starting, running, reachable, authenticated, functionally verified, degraded and stopped where relevant. For authorization distinguish granted, denied, not granted, expired, revoked and unknown, as actually observed. NOT_GRANTED and UNKNOWN must not be converted into permission.

Record the fact's origin separately when material: OBSERVED, REPORTED, DEDUCED, INFERRED, ESTIMATED, HYPOTHETICAL or UNKNOWN, consistent with AI_REASONING.md. A reported PASS is not automatically an independently observed PASS.

## 6. Source, branch and Git synchronization state

| Repository / branch | Local revision / worktree | Remote revision | Relationship / review status | Observation / evidence |
| --- | --- | --- | --- | --- |
| `{{REPOSITORY_BRANCH}}` | `{{LOCAL_REVISION_AND_DIRTY_STATE}}` | `{{REMOTE_REVISION}}` | `{{SYNC_RELATIONSHIP}}` | `{{GIT_EVIDENCE}}` |

Verify correct repository identity, branch and relevant worktree before relying on a source-state claim. Record candidate branches, pull requests, review status and integration state when relevant. Distinguish an uncommitted source change from a committed candidate and a merged integration revision.

Use SYNCED only when the intended local and remote revisions have been actually compared and the relevant scoped changes are present. Report LOCAL_ONLY, REMOTE_ONLY, DIVERGED, BLOCKED or UNKNOWN as appropriate. Matching commit hashes do not imply a clean working tree or an installed application.

Apply PROJECT.md synchronization and AGENTS.md repository integrity rules. Preserve unrelated work and never reset, force-push or overwrite divergence solely to report a synchronized state.

A state snapshot may record its pre-publication source baseline and relevant working-tree changes. Do not require the file to include the hash of the commit containing itself. Obtain the actual publication revision through Git or an existing receipt, not an endless succession of status-only commits.

## 7. Component and functional capability state

Use actual component identifiers and source references from ARCHITECTURE.md and requirement identifiers from PROJECT.md. Record significant functional coverage, not every helper or variable.

| Component / capability ID | Required behavior / target | Implementation | Integration | Actual functional result | Evidence / limits |
| --- | --- | --- | --- | --- | --- | --- |
| `{{COMPONENT_OR_REQUIREMENT_ID}}` | `{{BEHAVIOR_AND_TARGET}}` | `{{IMPLEMENTATION_STATE}}` | `{{INTEGRATION_STATE}}` | `{{FUNCTIONAL_STATE}}` | `{{CAPABILITY_EVIDENCE}}` |

Distinguish planned component, source implementation, stub, mock, isolated engine, integrated capability, actual operational workflow and blocked feature. A declared MCP tool, registered endpoint, visible button or successful transport envelope does not prove the intended functionality.

Where a capability has multiple required entry points, targets, permission levels or modes, record material differences rather than treating one successful route as complete coverage.

For UI projects, verify relevant user journeys, controls, backend effects, theme and localization behavior, not only screen presence. For libraries, CLI, API and MCP products, verify appropriate contract and end-to-end behavior. For research or scientific systems, distinguish computational results, experimental evidence and external validation.

Do not introduce a new component inventory that conflicts with ARCHITECTURE.md. Use references and update the actual owner of changed architecture facts.

## 8. Build, package and artifact state

| Artifact / target | Source and build configuration | Build / packaging result | Version / integrity | Signature or required distribution checks | Evidence |
| --- | --- | --- | --- | --- | --- |
| `{{ARTIFACT_AND_TARGET}}` | `{{BUILD_INPUTS}}` | `{{BUILD_RESULT}}` | `{{ARTIFACT_VERSION_AND_HASH}}` | `{{SIGNING_STATUS}}` | `{{BUILD_RECEIPT}}` |

Record actual build execution, toolchain, architecture, version, relevant dependencies, exit result and artifact identity for material claims. Distinguish prepared build instructions, successful compilation, linked executable, complete package and verified signature.

A source commit, planned archive, checksum manifest or build command alone is not evidence that a new artifact was produced. A valid archive checksum establishes byte integrity against the referenced value, not functionality, authorship or production approval.

Use existing artifact references and receipts. Do not include credentials or private signing information. Reuse a compatible valid artifact when authorized and adequate; do not rebuild solely to update state.

If the current task did not compile, package or sign anything, report NOT_EXECUTED for that task where relevant without erasing independently valid historical artifact evidence.

## 9. Test coverage and verification state

| Check / suite | Subject revision / artifact | Environment and scope | Executed / passed / failed / skipped | Result / limitations | Evidence |
| --- | --- | --- | --- | --- | --- |
| `{{CHECK_ID}}` | `{{TEST_SUBJECT}}` | `{{TEST_ENVIRONMENT}}` | `{{ACTUAL_COUNTS}}` | `{{TEST_RESULT}}` | `{{TEST_RECEIPT}}` |

Distinguish unit, static, integration, regression, end-to-end, native, security, performance and independent verification when relevant. Preserve the exact executed scope, date, exit status and available counts. Do not invent counts, infer unexecuted tests passed or combine overlapping suites into inflated totals.

Count tests and assertions separately. Identify skipped, expected-failure, flaky, inconclusive and unexecuted checks rather than silently absorbing them into PASS. An all-passed executed subset does not establish all required tests ran.

Reference acceptance requirements and identify unverified conditions. If a change invalidates prior evidence, mark the affected claims stale or requiring re-verification. Reuse applicable prior results; do not repeat every historical test for a documentation change or unrelated correction.

## 10. Installation, migration and installed-version state

| Target / installation | Candidate artifact | Actually installed identity | Update / migration / data preservation | Launch / functional verification | Evidence |
| --- | --- | --- | --- | --- | --- |
| `{{INSTALLATION_TARGET}}` | `{{CANDIDATE_IDENTITY}}` | `{{OBSERVED_INSTALLED_IDENTITY}}` | `{{MIGRATION_AND_PRESERVATION}}` | `{{POST_INSTALL_RESULT}}` | `{{INSTALLATION_RECEIPT}}` |

Apply PROJECT.md data-preserving installation, migration and rollback requirements. Distinguish candidate package, attempted installation, completed installation, actual installed version, signature continuity and verified launch.

Verify actual artifact or bundle identity and relevant version information rather than infer installation from the filename, modification date or a successful build alone. Where applicable, verify preservation of settings, identities, contacts, history, connections, models and other required data after update.

A successful installation does not establish functional operation or preservation of user data. Do not claim a rollback is safe without considering data compatibility. If the target machine or device cannot be inspected, report the last supported historical result and current unknowns.

## 11. Runtime, service and end-to-end operational state

| Component / environment | Runtime identity / version | Process / transport state | Authentication / readiness | Functional operation | As of / evidence |
| --- | --- | --- | --- | --- | --- |
| `{{RUNTIME_COMPONENT}}` | `{{RUNTIME_IDENTITY}}` | `{{PROCESS_AND_TRANSPORT}}` | `{{AUTH_AND_READINESS}}` | `{{OBSERVED_FUNCTION}}` | `{{LIVE_EVIDENCE}}` |

Use appropriate authorized checks to establish actual process identity, runtime configuration, dependencies, session or endpoint identity, health and operation. A running process, listening port or active tunnel does not prove the intended service is connected, authenticated or functionally usable.

For applicable MCP or API products, distinguish transport reachability, session establishment, tool discovery, authorization and successful authorized execution of the underlying operation. Do not infer write or execution permission from successful read access. Record provider and workspace scope only as necessary and safe.

For managed services, record dependency readiness, ownership, degraded state, interruption, recovery and actual stopped state where relevant. Do not stop or restart an external process merely to inspect it.

A saved setting is not proof that the running service applied it. A UI status label is not independently authoritative unless supported by the runtime's actual state owner. Record stale caches or conflicting observations as such.

Do not imply continuous observation between checks. Identify the last observed time, relevant session and environment.

## 12. Platform, device and native capability state

| Target / architecture / device class | Source compatibility | Build / signing | Installation | Native / physical functional check | Limits / evidence |
| --- | --- | --- | --- | --- | --- |
| `{{PLATFORM_TARGET}}` | `{{COMPATIBILITY_STATUS}}` | `{{TARGET_BUILD_STATUS}}` | `{{TARGET_INSTALLATION}}` | `{{NATIVE_FUNCTION_STATUS}}` | `{{TARGET_EVIDENCE}}` |

Use the approved PROJECT.md target matrix. For desktop products without explicit targets, include macOS Intel and Apple Silicon, Windows and Linux as applicable. Do not infer mobile or hardware targets not approved for the project.

Distinguish documented platform capability, SDK support, actual API access, device detection, permission, native execution and physical outcome. A detected microphone, radio chip, connected device, accelerator or available driver is not proof of authorized or successful use.

For hardware and scientific projects, associate evidence with actual tested configuration, safe operating conditions, measurement method and scope. Host-only tests, simulated samples, cross-compilation or protocol encoding do not establish real-world transmission, emission, sensing, interoperability or therapeutic efficacy.

Do not activate equipment or sensitive device capabilities without applicable authorization. A blocked physical capability remains explicitly unverified even when independent software tests pass.

## 13. Dependencies, configuration and resource readiness

| Resource / dependency | Required contract | Detected identity / version | Compatibility / authority | Operational readiness | Evidence |
| --- | --- | --- | --- | --- | --- |
| `{{REQUIRED_RESOURCE}}` | `{{REQUIRED_CONTRACT}}` | `{{DETECTED_IDENTITY}}` | `{{COMPATIBILITY_AND_AUTHORITY}}` | `{{READINESS}}` | `{{DEPENDENCY_EVIDENCE}}` |

Record actual relevant runtime, model, library, toolchain, provider, hardware and configuration conditions. Prefer existing authoritative manifests, runtime records and configuration owners.

Distinguish available, installed, compatible, authorized and usable. Do not infer a dependency is missing solely because a particular discovery method did not find it. Do not silently accept an unsupported version or substitute a different provider, model or protocol against requirements.

For AI projects, distinguish model file presence, verified identity and license, engine compatibility, model load, actual inference and quality qualification. A downloaded model is not evidence of usable inference.

Where resource or financial readiness matters, distinguish discovered capacity, estimated cost, authorized budget, actual allocation and actual consumption. A provider account or available GPU listing does not grant rental authority. Record observed charges and remaining billable resources only when supported.

Apply PROJECT.md lightweight engineering, sovereignty and financial controls. State inspection does not authorize installation, downloads, financial commitments or configuration changes.

## 14. User interface, localization and interaction state

For projects with a UI, report materially relevant readiness against PROJECT.md approved visual, interaction, language, theme and accessibility requirements.

| UI dimension / journey | Target / locale / theme | Implemented behavior | Actual check / result | Evidence / gaps |
| --- | --- | --- | --- | --- |
| `{{UI_REQUIREMENT}}` | `{{UI_TARGET_AND_MODE}}` | `{{IMPLEMENTED_UI}}` | `{{UI_VERIFICATION}}` | `{{UI_EVIDENCE}}` |

Distinguish screen rendered, interaction executed, underlying operation completed, persisted state verified and visual or usability review. A screenshot alone does not demonstrate a working workflow, data preservation or accessible behavior.

Record actual coverage of the required language set, Arabic RTL where applicable, Light/System/Dark, applicable accessibility, logo/icon, web favicon and EddarsGlobal attribution. A translation resource or theme selector does not prove complete application-wide support.

Where visual quality is reviewed, identify the actual screen, target, relevant criteria and limitations. Do not convert aesthetic preference or competitor research into objective superiority without appropriate evidence.

Use actual targeted UI checks when available and necessary; do not claim full coverage from a single screenshot or mockup.

## 15. Security, authority and data integrity state

| Control / operation | Required boundary | Actual scope / subject | Observed state | Evidence / validity |
| --- | --- | --- | --- | --- |
| `{{SECURITY_CONTROL}}` | `{{REQUIRED_BOUNDARY}}` | `{{AUTHORITY_SCOPE}}` | `{{CONTROL_STATUS}}` | `{{SECURITY_EVIDENCE}}` |

Report actual applicable protection, trust-boundary enforcement, credential ownership, session authorization, revocation, privacy and data integrity checks. Reference existing authoritative security controls and decision records. Do not store secret values, private keys, credentials or sensitive operational topology.

Distinguish a policy declared in documentation, implemented enforcement, tested denial, permitted operation and independently verified protection. Do not claim absolute security from a passing test suite or a locked-down default.

Revalidate consequential permissions and scope when needed. Historical authorization may be expired, revoked, session-specific or provider-specific. Record NOT_GRANTED, DENIED, EXPIRED, REVOKED or UNKNOWN accurately. A remembered permission is not a new grant.

Where data preservation is required, distinguish backup or migration preparation from verified preservation and recovery. Never use status collection to bypass access controls, expose private data or destructively inspect user records.

## 16. Performance, efficiency and comparative state

| Metric / workload | Subject and conditions | Approved target / baseline | Actual measured result | Evidence / comparability |
| --- | --- | --- | --- | --- |
| `{{METRIC_AND_WORKLOAD}}` | `{{MEASUREMENT_CONDITIONS}}` | `{{APPROVED_TARGET_OR_BASELINE}}` | `{{OBSERVED_MEASUREMENT}}` | `{{BENCHMARK_EVIDENCE}}` |

Apply AI_OPTIMIZATION.md and PROJECT.md lightweight requirements. Record relevant latency, throughput, memory, package size, startup, CPU/GPU utilization, energy, financial cost or other approved metrics only when useful.

Distinguish estimated and observed values. Record units, measurement scope, baseline, sample conditions and important limitations. Do not assume linear scaling or comparable performance across different hardware, model quality, workloads or environments.

For scientific or experimental projects, preserve meaningful controls, dataset or input identity and uncertainty references. Do not promote a narrow lab result into a generalized scientific claim.

For competitive comparisons, reference AI_RESEARCH.md findings and actual comparable evidence. Distinguish an identified improvement opportunity, integrated practice, measured improvement against the previous baseline and demonstrated advantage over a named comparable solution.

Do not invent percentages, universal rankings or a composite project-quality score. Calculate a defined aggregate only when the underlying population, units and method are known and applicable.

## 17. RoadMap, Guardian, Bureau and qualification state

| Milestone / control | Actual required condition | Observed result | Applicable authority / decision | Remaining condition / evidence |
| --- | --- | --- | --- | --- |
| `{{MILESTONE_OR_CONTROL_ID}}` | `{{ACCEPTANCE_CONDITION}}` | `{{OBSERVED_RESULT}}` | `{{ACTUAL_DECISION_REFERENCE}}` | `{{REMAINING_EVIDENCE}}` |

Where established, reference RoadMap, RoadMapGuardian and Bureau as the owners of actual milestone and qualification decisions. Do not substitute STATE.md for their controls. Do not create fictitious governance when it does not exist.

Distinguish implementation completion, execution of required controls, technical acceptance, admission, independent review, formal certification and authorization for production. A successful implementing-agent test is not an independent review. A lab qualification does not automatically establish real target qualification.

Record actual reviewer or automated control identity, subject revision, scope, result and unresolved conditions when necessary. Never invent reviewers, votes, signatures, certification or authorization.

For progress counts, identify the actual RoadMap revision and defined milestone population. Keep completed, active, blocked, planned and other established states distinct. If the milestone set is unknown or evolving, report the available facts without an invented percentage. A count of completed milestones does not measure the fraction of remaining development effort.

A blocked required control remains blocked until the actual applicable resolution and re-evaluation. Unrelated successes do not override it.

## 18. Publication, release and production authorization

| Release / revision | Candidate or approved channel | Actual publication / deployment | Operational verification | Production authority | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| `{{RELEASE_SUBJECT}}` | `{{DISTRIBUTION_CHANNEL}}` | `{{PUBLICATION_STATE}}` | `{{DEPLOYMENT_CHECK}}` | `{{RELEASE_AUTHORITY}}` | `{{RELEASE_RECEIPT}}` |

Separate GitHub source publication from artifact release, website deployment, app-store distribution, installation and actual production operation. A repository commit does not prove any of the other states.

Record actual channel, target, version, artifact identity, release status and applicable signing or deployment evidence. Do not infer a published candidate is production-approved. Do not claim that a release is accessible externally from local package creation.

Respect established branch, review, distribution, deployment and authorization policies. A status update does not authorize creating a release or performing deployment. When production authority is absent, unknown or explicitly denied, preserve that distinction.

## 19. Evidence binding, freshness and selective invalidation

For each material status claim, record or reference enough information to establish:

| Evidence dimension | Required information where applicable |
| --- | --- |
| Claim | Precise subject, property and scope |
| Identity | Project, source revision, artifact hash, version or runtime identity |
| Environment | Target OS, architecture, hardware, dependencies, configuration or provider |
| Method | Actual check, command, test or observation reference |
| Result | Observed outcome, exit status, counts and material limitations |
| Time | Observation date and relevant session or validity condition |
| Provenance | Actual origin and stable authorized evidence locator |
| Authority | Applicable decision or permission where needed |

Use existing records and integrity identifiers. Do not create a duplicate evidence repository. Keep raw sensitive evidence in its established authorized location; reference a safe summary or access-controlled record instead of publishing secrets. A hash establishes identity or integrity against the referenced bytes, not truth of every associated claim.

Freshness depends on the type of fact. Source facts may remain valid while the relevant source is unchanged. Runtime, session, provider availability and permission facts can become stale rapidly. Do not assign a universal refresh interval or assume a fixed timestamp proves current operation.

When source, dependency, configuration, target, artifact, authority, test conditions or requirements change, identify affected claims and their dependency relationships. Mark only affected evidence stale, contradicted or superseded; retain unaffected valid results. Preserve historical results as historical facts, even if they no longer establish the present state.

Revalidate only what is needed for the current authorized task or mandatory acceptance. A missing current observation is UNKNOWN or STALE, not a new failure or pass. Do not repeat the entire test suite or trigger a build merely to refresh an unrelated status.

For material autonomous operations, index the existing CONTEXT pending-operation record and actual receipts rather than duplicating task state. Distinguish planned, running, cancellation requested, confirmed stopped, completed, failed and outcome unknown; report observed consumption versus estimate and authority/limit status where applicable. A stop request or missing response is not proof of cessation. On unknown consequential effects apply SPEC-262 before retrying; retain the evidence reference and do not claim a live monitor or automatic cancellation.

## 20. Blockers, discrepancies and reconciliation

| Blocker / discrepancy ID | Affected state and scope | Conflicting facts / missing condition | Required resolution / owner | Last evidence |
| --- | --- | --- | --- | --- |
| `{{ISSUE_ID}}` | `{{AFFECTED_STATE}}` | `{{CONFLICT_OR_MISSING_CONDITION}}` | `{{RESOLUTION_REFERENCE}}` | `{{ISSUE_EVIDENCE}}` |

Reconcile material contradictions between STATE.md, source, actual runtime, evidence, CONTEXT.md, DECISIONS.md, RoadMap and applicable Guardian/Bureau records. Identify the exact claims, scopes, versions, authority and observation times. Do not choose the most optimistic or merely newest record.

For factual state, prefer the appropriate relevant direct evidence; for requirements or permissions, use the actual competent authority. An observed implementation cannot silently override an approved requirement. A planned RoadMap state cannot override observed failure.

Distinguish a technical defect, unavailable capability, missing evidence, denied access, expired grant, incompatible dependency and actual governance block. Reference the corresponding issue or context record rather than duplicate a complete task log.

If unresolved, mark the exact affected state and disclose the limitation. Continue independent authorized work where appropriate. Do not retry unchanged denied or impossible operations, weaken protections or invent a successful reconciliation.

## 21. Living state update and synchronization protocol

At project initialization, identify relevant state dimensions and establish an honest baseline. For existing projects, inspect actual authorized source, current state records and available evidence before populating the snapshot. Do not invent historical verification.

During authorized work, update the affected state when a significant implementation, build, test, installation, runtime observation, qualification, publication, permission change or blocker changes the relevant facts.

1. Recover the current scoped status and authoritative references.
2. Identify the exact task, subject, source baseline, artifact and environment.
3. Collect sufficient actual evidence using existing authorized mechanisms.
4. Separate new observations, historical valid results, unexecuted actions and uncertainties.
5. Reconcile conflicts, invalidate affected stale claims and preserve unaffected valid evidence.
6. Update the affected state rows and relevant CONTEXT.md, ARCHITECTURE.md or governance references only where necessary and authorized.
7. Review privacy and publication scope. Preserve concurrent user or agent changes.
8. Synchronize eligible completed, tested and appropriately qualified changes under PROJECT.md and AGENTS.md; report actual local and remote states.

Do not update the file continuously for transient process metrics or create a commit for every observation. Use the actual project's existing runtime status mechanisms for volatile live facts. Persist meaningful checkpoints and reference live data where available.

If no project write access exists, provide the useful scoped state report and clearly identify that the file was not changed. If remote-only access exists, do not claim local synchronization. Do not make background-work promises without an actual authorized execution mechanism.

## 22. Completion contract and adoption limits

Before a consequential development report, apply only the relevant checks:

| Control | Expected result |
| --- | --- |
| Subject identity | Correct project, revision, artifact, target and environment |
| State separation | Source, build, test, installation, operation and qualification remain distinct |
| Evidence integrity | Material claims have appropriate traceable evidence |
| Coverage integrity | Required, executed, skipped, failed and unverified checks are distinguished |
| Freshness | Volatile state and applicable changed conditions are identified |
| Authorization | Actual authority is established; absence is not permission |
| Governance consistency | Actual RoadMap and qualification authorities remain authoritative |
| Reconciliation | Material contradictions and blockers are visible |
| Publication truth | Local, remote, deployed and production states are separately verified |
| Privacy | No unauthorized confidential information or secret values are disclosed |
| Continuity | Successor can locate the current facts and necessary verification without repeating valid work |

These are proportional reporting checks, not an additional mandatory certification stage. The actual project's approved acceptance process remains authoritative.

A final report must state what was actually achieved, what was not executed, which claims remain limited and the exact next condition where applicable. Do not imply all dimensions are verified merely because one task succeeds.

Maintain a compact project-specific snapshot and index. Do not store full conversations, hidden reasoning, duplicated logs, unnecessary machine details or unbounded historical measurements. Respect project isolation, actual permissions, confidentiality and existing authoritative records.

STATE.md is a Markdown template and evidence-grounded reporting practice, not an executable monitor, autonomous status engine, system of permission enforcement or guarantee of real-time accuracy. It does not run tests, synchronize repositories, activate services or independently certify products. Its value depends on actual authorized inspection, accurate evidence, scoped maintenance and the agent's use of it.
