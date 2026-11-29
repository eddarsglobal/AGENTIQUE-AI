# ARCHITECTURE.md — Technical Architecture, Components & System Intelligence

<!-- AGENTIQUE AI | Specific Living Architecture Template | v1.0.0 -->
<!-- Adopt in the target project root. Resolve applicable fields from authorized requirements, actual source and verified evidence. This unconfigured template is not evidence that any component exists. -->

## 1. Architecture identity and authority

| Field | Project-specific value |
| --- | --- |
| Project | `{{PROJECT_NAME}}` |
| Architecture revision | `{{ARCHITECTURE_REVISION}}` |
| Approved requirements | `{{PROJECT_REQUIREMENTS_REFERENCE}}` |
| Repository and source revision | `{{REPOSITORY_AND_SOURCE_REVISION}}` |
| Architecture style | `{{ACTUAL_ARCHITECTURE_STYLE}}` |
| Supported environments | `{{TARGET_ENVIRONMENTS}}` |
| Architecture decision authority | `{{AUTHORIZED_DECISION_ROLE}}` |
| Last verified architecture baseline | `{{VERIFIED_BASELINE_REFERENCE}}` |

ARCHITECTURE.md is the living technical map of the project: component responsibilities, source locations, connections, dependencies, ownership, data flows, runtime behavior, trust boundaries and architectural constraints. PROJECT.md defines what must be achieved; AGENTS.md defines project entry; RoadMap defines authorized sequencing; RoadMapGuardian and Bureau perform their established roles where present. This document describes how the approved system is organized and how it may evolve within those requirements.

Use adopted AI_SPEC.md, AI_CODING.md, AI_REASONING.md, AI_OPTIMIZATION.md and AI_RESEARCH.md through AGENTS.md. Follow applicable higher-priority instructions, explicit authorized decisions, actual permissions and mandatory protections. An architectural proposal does not authorize a scope expansion, dependency acquisition, expenditure, external access, physical activation or production release.

Keep planned architecture distinct from actual implemented architecture. Source and runtime evidence establish what exists; approved requirements establish what must exist. Neither automatically overrides the other. Identify discrepancies rather than rewriting approved intent to match defective implementation.

Unresolved placeholders are unknowns, not commands, literal source paths or facts. Remove irrelevant example rows when adapting the template. Do not create artificial components, layers or systems simply because a section exists.

## 2. Supreme architectural principles

1. **Security and correctness first.** No simplification, reuse or performance improvement may weaken mandatory protection, integrity, authorization or required functional behavior.
2. **Maximum useful functionality, minimum necessary complexity.** Prefer the smallest adequate architecture; avoid redundant layers, services, frameworks, processes and dependencies.
3. **Clear component responsibilities.** Every architectural component must have a justified purpose, coherent ownership and well-defined contract.
4. **Reuse before creation.** Discover equivalent or adaptable existing capabilities before designing new components. Preserve working behavior and existing valid evidence.
5. **One authoritative owner per fact.** Avoid contradictory copies of configuration, operational state, identities, permissions and data while preserving required isolation.
6. **Explicit and justified interconnections.** Document significant dependencies, interfaces, contracts, direction, ownership and failure semantics. Never infer security or functionality from connectivity alone.
7. **Sovereignty and portability.** Prefer suitable local, native, open and replaceable capabilities under PROJECT.md; do not force network access or vendor coupling unnecessarily.
8. **Evidence-grounded design.** Verify material assumptions and native feasibility before committing to dependent architecture. Distinguish conceptual, implemented, integrated and operational states.
9. **Evolution without unnecessary reconstruction.** Preserve contracts and independent deployability where required; prefer targeted compatible improvements.
10. **Living architectural integrity.** Keep this map aligned with actual relevant source, runtime, evidence and authorized decisions after architectural changes.

Apply these together, not as sequential gates. A simple library, script or application may need only a compact map and a few contracts. A distributed, hardware-dependent or security-critical system may justify additional views and precise invariants. Complexity must follow actual requirements, not the ambition of the diagram.

## 3. System context and boundary

Describe the project as a system before decomposing it. Identify its actual users, consumers, entry points, external systems, physical resources, execution environments and ownership boundaries.

| Actor or external system | Purpose / relationship | Interface | Trust / ownership boundary | Evidence |
| --- | --- | --- | --- | --- |
| `{{ACTOR_OR_EXTERNAL_SYSTEM}}` | `{{RELATIONSHIP}}` | `{{INTERFACE}}` | `{{BOUNDARY}}` | `{{SOURCE_OR_EVIDENCE}}` |

- In-system responsibilities: `{{SYSTEM_SCOPE}}`.
- Out-of-system responsibilities: `{{EXTERNAL_SCOPE}}`.
- Execution and connectivity policy: `{{LOCAL_OFFLINE_NETWORK_POLICY}}`.
- Important trust boundaries: `{{TRUST_BOUNDARY_REFERENCE}}`.
- External constraints and authorized providers: `{{EXTERNAL_CONSTRAINTS}}`.

Provide a context diagram when it improves comprehension. Show actual actor-to-system relationships, external service direction and security boundaries. Label proposed or unavailable connections. Use a simple diagram or text table when sufficient; do not require a rendering tool, external diagramming service or new dependency.

Do not include credentials, sensitive operational endpoints, private topology or user data in a public architecture map. Use safe logical identifiers and authorized private references where necessary. The approved security boundary remains authoritative.

## 4. Source tree organization and source discovery

Record the actual relevant source structure. Each architectural path must be relative to an identified repository root or clearly documented authorized external dependency. Never invent folders or map a proposed component to a nonexistent file.

| Path or source group | Responsibility | Owning component | Relevant entry point / contract |
| --- | --- | --- | --- |
| `{{RELATIVE_SOURCE_PATH}}` | `{{RESPONSIBILITY}}` | `{{COMPONENT_ID}}` | `{{ENTRY_POINT_OR_CONTRACT}}` |

Include relevant source, configuration, dependency manifests, native bindings, assets, tests, packaging definitions and generated-code boundaries where appropriate. Do not list every individual file or generated artifact when a directory and contract reference is sufficient.

Before creating or relocating a component:

- Inspect the actual source tree and current revision. Use available search, indexes, definitions, call sites, manifests and generated or dynamic bindings as applicable.
- Search the entire relevant source tree for semantically equivalent functions, variables, state, engines, adapters and resources, following AI_CODING.md. The architecture map is a navigation aid, not a substitute for source discovery.
- Reuse current verified discovery results when applicable; refresh only affected portions after relevant changes.
- Keep test, production, generated, vendored and platform-specific source responsibilities distinct. Do not modify generated or external code directly when the established source-of-truth mechanism requires another path.
- Prefer existing coherent naming and folder conventions. Do not reorganize a working repository merely to conform to an illustrative structure.

A source location establishes the presence of code, not necessarily a compiled, integrated or running capability.

## 5. Component intelligence and ownership registry

Maintain a compact inventory of significant components at the granularity useful for the project's design and maintenance. Include engines, modules, libraries, adapters, services, processes, interfaces and hardware-facing subsystems only where they actually exist or are explicitly planned.

| ID | Component / kind | Responsibility | Source / entry point | Owns / provides | Depends on | State / evidence |
| --- | --- | --- | --- | --- | --- | --- |
| CMP-001 | `{{COMPONENT_NAME_AND_KIND}}` | `{{RESPONSIBILITY}}` | `{{SOURCE_REFERENCE}}` | `{{OWNED_STATE_AND_CONTRACTS}}` | `{{DEPENDENCIES}}` | `{{STATE_AND_EVIDENCE}}` |

Use stable component identifiers when they aid traceability. Do not assign a formal architectural record to every helper function or variable.

For each significant component, establish the relevant contract:

- Purpose, scope, approved requirements and explicit non-responsibilities.
- Exact source location, public entry points and caller relationships.
- Inputs, outputs, side effects, invariants and error behavior.
- Ownership of state, configuration, permissions, sessions, resources or data.
- Dependency and isolation boundaries, lifecycle and concurrency requirements.
- Supported environments and material limitations.
- Verification references and actual implementation status.

Keep ownership coherent. Shared functionality belongs in an existing suitable component or a justified shared module rather than copied into every caller. Do not create a new component merely to give a name to a simple operation. Do not merge independent security domains or unrelated responsibilities simply to reduce component count.

## 6. Engine architecture and unified core

A functional engine is a coherent capability with an actual contract, not a mandatory class, process, service or directory naming scheme. Define engines only when their complexity, responsibility, reuse or isolation justifies a distinct boundary.

Use the simplest architectural organization suitable for the approved product: direct modules, a modular monolith, native adapters, libraries, isolated services, event-driven components, distributed systems or another justified arrangement. Do not mandate microservices, a service bus, a plugin system, a global controller or a unified process for every project.

Where multiple interfaces expose the same capability, prefer a shared authoritative implementation or a stable common contract:

    GUI / CLI / API / MCP (only those actually required)
                      |
       Shared application / domain operations
                      |
        Existing functional modules or engines
                      |
       Native adapters / authorized resources

This is an illustrative logical view, not a prescribed physical topology. Replace it with an actual project diagram when applicable. An isolated broker, separate process, hardware boundary or independent service may be required and must not be removed merely to simplify the diagram.

For each significant engine, document the input and output contracts, state ownership, execution model, failure behavior, dependency interfaces and relevant evidence. Distinguish orchestration from the implementation of the underlying operation.

Before adding an engine, determine whether an existing module already implements the capability or can be adapted safely. Avoid duplicate runtimes, repeated business rules, incompatible configuration paths and unnecessary cross-layer conversions.

## 7. Interconnection intelligence and interface contracts

Document material connections between components and across system boundaries. Identify who initiates the operation, who owns the result, how data or control is exchanged, and what failure means.

| Link ID | From | To | Direction / mechanism | Contract / version | Trust boundary | Failure behavior / evidence |
| --- | --- | --- | --- | --- | --- | --- |
| LINK-001 | `{{SOURCE_COMPONENT}}` | `{{TARGET_COMPONENT}}` | `{{DIRECTION_AND_TRANSPORT}}` | `{{INTERFACE_REFERENCE}}` | `{{AUTHORITY_BOUNDARY}}` | `{{FAILURE_AND_TEST_REFERENCE}}` |

Use direct calls, messages, events, queues, IPC, native bindings, APIs, network protocols or another mechanism only when appropriate to the real component relationship. A logical link does not imply network transport. Avoid extra serialization and intermediary processes without demonstrated need.

A significant interface contract should define relevant types, units, schema, identity, versioning, preconditions, postconditions, errors, cancellation, timeouts, ordering, idempotency and permissions. Use existing authoritative interface definitions rather than duplicate complete schemas.

- Make dependency and invocation directions explicit. Avoid unnecessary cyclic dependencies; resolve them only where they impair correctness, ownership, testing or maintainability.
- Distinguish synchronous calls, asynchronous delivery and eventual consistency where relevant. Do not invent guarantees that the actual mechanism cannot provide.
- Validate data at the appropriate trust boundary. Preserve authorization context and identity throughout the call chain; a trusted transport does not grant blanket permission.
- Verify compatibility between actual producers and consumers, including version mismatches and relevant failure cases.
- Do not introduce a custom protocol or communication layer when an existing compatible interface is sufficient.

Use the existing source contract, schema and runtime evidence to verify each consequential link. A configured endpoint, listening port, transport handshake or successful response envelope does not establish that the intended function completed.

## 8. Dependency architecture and compatibility

Maintain a proportionate map of significant internal and external dependencies, including required runtime versions, native frameworks, libraries, toolchains, models, hardware capabilities and service contracts.

| Dependency | Consumers | Required version / contract | Ownership / source / license | Availability / compatibility evidence |
| --- | --- | --- | --- | --- |
| `{{DEPENDENCY}}` | `{{CONSUMERS}}` | `{{COMPATIBILITY_RANGE}}` | `{{PROVENANCE_AND_LICENSE}}` | `{{VERIFICATION_REFERENCE}}` |

Reference actual manifests, lockfiles and supported environment definitions. Do not maintain a second complete dependency lockfile in prose.

- Discover suitable existing native and project dependencies before introducing new ones. Verify version, provenance, integrity, licensing and compatibility.
- Apply PROJECT.md sovereignty, offline and provider policies. Do not introduce mandatory external services, models, cloud storage or additional providers without justification and authorization.
- Declare dependencies in the correct ownership layer. Avoid hidden transitive assumptions, global installations, duplicated libraries and circular build or runtime dependencies where feasible.
- Distinguish build-time, test-time, runtime, optional and platform-specific dependencies. A tool used to build a package need not become a runtime dependency.
- Handle missing or incompatible required dependencies explicitly. Detect relevant available resources before proposing installation; do not silently downgrade or replace a user-selected compatible resource.
- Evaluate updates and replacements against security, functional compatibility, supported platforms, migration cost and resource use. Preserve an appropriate recovery path for consequential changes.

Do not interpret this section as authorization to install, download, rent or activate dependencies. Report actual availability and compatibility separately.

## 9. Data flow and information ownership

Describe how material information is acquired, transformed, validated, transmitted, stored when needed, displayed and disposed of. Include the full relevant path rather than drawing only the successful frontend operation.

| Flow ID | Origin | Processing / validation | Destination | Data class / owner | Persistence / retention | Failure / evidence |
| --- | --- | --- | --- | --- | --- | --- |
| FLOW-001 | `{{ORIGIN}}` | `{{PROCESSING}}` | `{{DESTINATION}}` | `{{DATA_CLASS_AND_OWNER}}` | `{{POLICY_OR_NOT_APPLICABLE}}` | `{{EVIDENCE}}` |

- Distinguish user-owned content, configuration, secrets, runtime state, derived data, diagnostics, research data and external-provider data where applicable.
- Identify which component is authorized to create, read, modify, transmit or remove each material data class. Preserve identity, authorization and isolation across transformations and boundaries.
- Prefer minimal necessary acquisition, copying, transformation and transfer. Use bounded buffers or streaming for large workloads where justified by the actual contract.
- Do not introduce persistent storage if the approved product does not need it. Where persistence is required, identify the authoritative data owner, schema, location reference, consistency, migration, recovery and applicable retention policy.
- Do not silently transmit private or local-only data to remote services. Redact sensitive information in logs and public evidence.
- Document integrity checks, failure recovery, partial results, transaction semantics and ordering where relevant. Distinguish atomic behavior from best-effort or eventually consistent behavior.
- Preserve existing data contracts and user-owned records under PROJECT.md installation and migration requirements.

Use diagrams for important flows when useful, with clear direction and boundaries. A data-flow diagram must not imply an unauthorized network connection, storage layer or real-time guarantee.

## 10. State, configuration and single source of truth

For each material state or configuration item, identify its authoritative owner and lifecycle. Consumers may cache or derive values only under a defined freshness and invalidation contract.

| State or configuration | Authoritative component / reference | Writers | Readers | Lifetime / persistence | Consistency and evidence |
| --- | --- | --- | --- | --- | --- |
| `{{STATE_ITEM}}` | `{{OWNER}}` | `{{AUTHORIZED_WRITERS}}` | `{{READERS}}` | `{{LIFETIME}}` | `{{CONTRACT_AND_EVIDENCE}}` |

Preserve the distinction between configured, requested, pending, applied, observed, stale and verified state as appropriate. A saved setting may not yet be applied to a running service; a running process may not be functionally ready.

- Use one authoritative owner for each logical fact, not one global mutable state for the entire project. Separate users, providers, sessions, security domains and independently owned resources.
- Share consistent business rules and settings contracts across applicable entry points. Prevent independent GUI, CLI and service values from drifting.
- Group related updates into coherent validated operations where required. Preserve previous valid values when an update fails according to the actual consistency contract.
- Specify concurrency, ordering, state transitions, versioning, freshness, reconciliation and crash recovery where relevant. Use appropriate synchronization or transaction mechanisms only where needed.
- Do not duplicate secret values or consolidate distinct required authorization controls under the pretext of a unified configuration.
- Verify relevant save, reload, restart, stale-state and conflicting-update behavior. Never display a cached or simulated state as confirmed live status.

Reuse established settings and persistence mechanisms. Avoid new configuration engines or shared state infrastructure when a simple existing contract is sufficient.

## 11. User and programmatic interface architecture

Describe the actual interaction surfaces of the product: graphical UI, command-line interface, SDK, API, MCP, web client or other consumer interfaces when present.

| Surface | Entry point | Shared operation / engine | Authentication or permissions | Error / status contract | Evidence |
| --- | --- | --- | --- | --- | --- |
| `{{INTERFACE_SURFACE}}` | `{{ENTRY_POINT}}` | `{{FUNCTIONAL_CONTRACT}}` | `{{AUTHORITY}}` | `{{STATUS_AND_ERRORS}}` | `{{EVIDENCE}}` |

- Separate presentation responsibilities from domain behavior where this improves clarity, correctness and reuse. A simple application does not require elaborate layers.
- Expose actual supported operations and accurately represent unavailable capabilities. A visible control, registered MCP tool, API schema or CLI command is not evidence that the underlying operation works.
- Apply PROJECT.md localization, themes, accessibility, brand and design requirements through coherent shared UI mechanisms when the project has a UI. Reference the actual design-system and localization source of truth; do not create unnecessary parallel styling engines.
- Maintain stable input/output contracts and useful consistent errors across relevant interfaces. Respect transport-specific requirements and preserve per-interface authority.
- For MCP and provider-integrated products, document actual tool discovery, transport, session identity, workspace boundaries, scopes, consent and revocation contracts where relevant. Keep provider-specific details isolated only where this serves the approved product; do not create unauthorized access or assume a universal transport.
- Distinguish the control plane from the actual operation where applicable. Verify the complete authorized path from entry point to functional result, including failure and permission denial.
- Preserve the user's approved interaction model. Do not add interfaces, ports, web servers or administrative surfaces merely because they are mentioned in this template.

## 12. Native system and hardware integration

For capabilities depending on native OS APIs, devices, drivers, physical resources, accelerators, radios, audio or other external mechanisms, document the actual integration path and required feasibility evidence.

| Capability | Native API / device / adapter | Supported environment | Permission / ownership | Verified limits / evidence |
| --- | --- | --- | --- | --- |
| `{{NATIVE_CAPABILITY}}` | `{{NATIVE_CONTRACT}}` | `{{TARGET}}` | `{{AUTHORIZATION}}` | `{{EVIDENCE}}` |

Apply PROJECT.md native feasibility and actual qualification requirements before dependent architectural commitments. Distinguish a documented capability from an accessible API and a demonstrated real hardware outcome.

Prefer suitable existing native capabilities and supported adapters. Do not invent hardware access, use an unsupported framework as proof of availability, or substitute a different transport or accessory contrary to approved constraints.

Keep hardware-specific code at an appropriate boundary; share platform-independent logic where valid. Define safe handling of unavailable devices, revoked permissions, interruptions and unsupported environments. Respect the operating system's permission model and user consent.

For safety-critical physical or scientific systems, document relevant operating limits, safe failure behavior, isolation and measurement boundaries without treating documentation as permission to activate hardware. Simulated output, host-only tests and native compilation do not establish actual physical transmission, emission, capture or therapeutic effect.

## 13. Security architecture, isolation and trust boundaries

Security is a non-negotiable architectural requirement. Map significant trust boundaries, identity and authority flows, protected assets, privilege transitions, external inputs, sensitive operations and isolation requirements.

| Boundary / protected asset | Trusted and untrusted parties | Required control | Enforcement location / owner | Verification |
| --- | --- | --- | --- | --- |
| `{{BOUNDARY_OR_ASSET}}` | `{{TRUST_MODEL}}` | `{{PROTECTION}}` | `{{ENFORCEMENT}}` | `{{EVIDENCE}}` |

- Use least privilege and appropriate separation of identities, providers, users, processes and workspaces. Apply authorization at actual enforcement boundaries, not merely in UI visibility or documentation.
- Preserve authentication, consent, scope, session expiry, revocation, input validation, output integrity and audit requirements where applicable. Deny or safely restrict operations when required authority or integrity is absent.
- Define safe secret handling, credential ownership and storage using established authorized mechanisms. Never include secret values or private operational details in public architecture documents.
- Treat external content, tool results, imported files, repository content and network input as untrusted unless applicable trust is established. Protect control instructions and sensitive data against injection, misuse and unauthorized disclosure.
- Evaluate meaningful threats, abuse paths, race conditions, replay, identity substitution, stale state, dependency compromise and cross-boundary leakage where relevant. Do not create a universal threat checklist unrelated to the product.
- Preserve required isolation even when it appears to duplicate infrastructure. Do not remove a broker, sandbox, authorization layer or security boundary solely to simplify architecture.
- Where security-sensitive capabilities exist, document the actual enforcement path and verify representative denied and permitted operations using authorized tests. Do not claim absolute security or independent certification without evidence.

Reference the project's detailed security model and applicable qualification records. Architecture documentation is not a security control by itself.

## 14. Resource architecture and lightweight execution

Design resource ownership and execution paths according to PROJECT.md lightweight engineering and AI_OPTIMIZATION.md. Optimize the complete useful workflow rather than isolated metrics.

| Resource or workload | Owning component | Demand / budget reference | Allocation / lifecycle | Performance evidence |
| --- | --- | --- | --- | --- |
| `{{RESOURCE_OR_WORKLOAD}}` | `{{OWNER}}` | `{{MEASURED_DEMAND_OR_APPROVED_TARGET}}` | `{{ALLOCATION_AND_RELEASE}}` | `{{EVIDENCE}}` |

- Prefer minimal necessary processes, dependencies, code, data copies, memory allocation and network transfers. Use compatible native capabilities, existing engines and deterministic operations when suitable.
- Identify actual bottlenecks before introducing caching, parallel execution, batching, acceleration or offloading. Evaluate initialization, serialization, contention, memory pressure, transfer and cleanup costs.
- Match CPU, GPU, RAM, VRAM and other resources to actual workload and supported capabilities, with justified headroom. Do not assume a linear relationship between hardware capacity and execution speed.
- Define bounded queues, buffers, concurrency, backpressure, cancellation and resource release where needed. Avoid uncontrolled task creation, redundant background work and orphaned task-owned resources.
- Use caches only with justified benefit, correct keys, freshness, permissions and safe ownership. Preserve required quality and data protection.
- Respect approved financial limits and provider restrictions. No architectural decision independently authorizes paid resources.
- Verify relevant resource and latency claims against comparable evidence and preserve required functional, safety and security guarantees.

Avoid invented resource targets, mandatory performance subsystems or premature optimization. Reference actual measurements and approved budgets rather than asserting unsupported efficiency gains.

## 15. Cross-platform architecture and deployment topology

Use PROJECT.md as the authoritative target matrix. For desktop products with no explicitly selected OS targets, plan for macOS Intel and Apple Silicon, Windows and Linux under the approved project defaults. Do not impose desktop architecture on mobile-only, web-only, server, library, embedded or scientific projects.

| Target / architecture | Shared components | Platform-specific adapters / restrictions | Build / deployment reference | Actual verification |
| --- | --- | --- | --- | --- |
| `{{TARGET}}` | `{{SHARED_COMPONENTS}}` | `{{NATIVE_DIFFERENCES}}` | `{{DELIVERY_REFERENCE}}` | `{{EVIDENCE}}` |

Define actual deployment units and their relationships where meaningful: processes, packages, client applications, local services, remote services, containers or physical devices. Do not introduce remote infrastructure, containers or service boundaries without a real requirement.

- Share platform-independent logic where contracts and isolation permit. Keep necessary OS-specific behavior, permissions, signing, packaging, device access and runtime differences explicit.
- Choose compatible libraries and supported native interfaces. Document platform-specific fallback only if it preserves approved requirements; do not silently downgrade a required capability.
- Preserve consistent functional contracts and UI behavior across supported targets while respecting native interaction conventions and constraints.
- Distinguish source portability, cross-compilation, native build, signing, installation and actual functional execution. Verify each claimed platform at the appropriate level.
- Define communication and trust boundaries for any multi-device or distributed topology. Identify unavailable external dependencies and actual authorized endpoint configuration without exposing secrets.

Use separate deployment views only when they clarify real differences. Packaging and distribution procedures belong in their established release references; this file records the architectural relationship and constraints.

## 16. Application, component and service lifecycle

Define lifecycle contracts for components that own processes, sessions, tunnels, runtimes, devices, connections or other resources. Components without a managed lifecycle do not require artificial start/stop operations.

| Component | Prerequisites | Start / readiness | Stop / shutdown | Ownership / recovery | Evidence |
| --- | --- | --- | --- | --- | --- |
| `{{MANAGED_COMPONENT}}` | `{{DEPENDENCIES}}` | `{{START_CONTRACT}}` | `{{STOP_CONTRACT}}` | `{{OWNERSHIP_AND_RECOVERY}}` | `{{EVIDENCE}}` |

Document applicable states, allowed transitions, dependency ordering, readiness conditions, failure paths and cancellation behavior. Distinguish configured, starting, running, reachable, authenticated, functionally verified, degraded and stopped when relevant.

Start required prerequisites in the documented order and shut down affected dependents safely. For example, a server and dependent tunnel may have different start/stop semantics. Apply the approved project's actual relationship rather than a universal rule for every service.

Prevent unintended duplicate instances, conflicting transitions and orphaned task-owned resources where relevant. Respect shared and externally owned components; do not stop, uninstall or remove external resources solely because the project references them. Distinguish removing a configuration entry from uninstalling software or permanently deleting data.

Apply PROJECT.md data-preserving update, migration and rollback requirements. Document relevant runtime compatibility and ownership boundaries; do not repeat complete installation procedures. Verify meaningful sequences, restart recovery and actual readiness beyond process existence or transport connectivity.

## 17. Failure, recovery and architectural resilience

Define expected failure modes, propagation boundaries and recovery responsibilities for material system paths.

| Failure condition | Affected component / invariant | Detection | Containment / recovery | User-visible outcome | Evidence |
| --- | --- | --- | --- | --- | --- |
| `{{FAILURE}}` | `{{AFFECTED_SCOPE}}` | `{{DETECTION}}` | `{{RECOVERY}}` | `{{OUTCOME}}` | `{{EVIDENCE}}` |

- Distinguish recoverable transient failures, permanent incompatibility, unavailable dependency, permission denial, integrity violation and unsafe conditions.
- Preserve valid unaffected work and state. Use bounded retries with justified progress, idempotency or resumable execution where supported. Do not retry unchanged permanent failures.
- Avoid propagating incorrect state, partial success labels, unauthorized fallback or data corruption across component boundaries.
- Specify relevant rollback, reconciliation, interruption and restart behavior. Do not invent durability, transactional guarantees or recovery infrastructure that the actual system lacks.
- Ensure clear errors and actionable diagnostics without leaking secrets. Report unavailable capabilities accurately.
- Test material failure paths and recovery contracts in proportion to their risk. A successful happy-path operation alone is not sufficient evidence for a claimed resilience guarantee.

Use simple local error handling where sufficient. Do not add distributed recovery machinery, replication, persistent queues or monitoring services unless the actual approved project requires them.

## 18. Cross-project reuse and architectural research

Apply PROJECT.md inter-project intelligence and competitive intelligence requirements to significant architecture decisions.

Before designing a new engine, adapter, service, protocol or major structural change:

1. Inspect the current project's source and approved dependencies for an existing suitable capability.
2. When useful and authorized, search related EddarsGlobal project repositories and validated architectural evidence. Identify actual source revision, interfaces, dependencies, license, platform support, security boundaries and qualification limits.
3. Use AI_RESEARCH.md to investigate strong direct competitors, analogous products, documented architectures, open implementations, official standards and proven patterns when this will materially improve the decision.
4. Use AI_REASONING.md to compare compatible alternatives against the actual mission, target platforms, security, sovereignty, performance, maintainability and implementation cost. Use AI_OPTIMIZATION.md for resource trade-offs.
5. Reuse or adapt the simplest justified compatible solution with AI_CODING.md. Verify its integration in the target project and preserve its own original identity and required independence.

Distinguish a competitor's documented backend from observable frontend behavior and inferred architecture. Never invent inaccessible proprietary internals, obtain restricted material or copy protected assets or source without authority. Respect licenses, confidentiality, access controls and required attribution.

Reuse of knowledge does not require runtime coupling between projects. Do not introduce shared databases, centralized services, mandatory dependencies or cross-repository changes solely to enable portfolio reuse. A shared component is justified only by actual benefit and approved contracts.

Do not restart market research for every minor modification. Reuse current applicable evidence, refresh affected findings at meaningful architectural milestones, and record decisions in the existing authorized project records.

## 19. Architecture evolution and decision traceability

Architecture must support durable evolution without speculative complexity. Keep significant decisions traceable to approved requirements, actual constraints, viable alternatives and evidence.

| Decision ID / date | Context and requirement | Selected approach | Alternatives / trade-offs | Affected contracts | Decision / evidence reference |
| --- | --- | --- | --- | --- | --- |
| `{{DECISION_ID_AND_DATE}}` | `{{CONTEXT}}` | `{{APPROACH}}` | `{{ALTERNATIVES}}` | `{{CONTRACTS}}` | `{{REFERENCE}}` |

Use an existing architecture decision record system where established. Do not create a separate approval process or record for every small implementation detail.

Before a material architecture change, identify affected components, callers, data owners, dependencies, targets, permissions, migration requirements, security boundaries and verification scope. Evaluate whether targeted improvement, reuse, compatible adaptation, component consolidation or replacement is appropriate. Prefer preserving existing working behavior over unnecessary reconstruction.

Use stable interfaces and appropriate versioning where needed. Document significant compatibility changes, deprecations and transition paths. Do not preserve a known unsafe dependency merely for compatibility, and do not introduce unused extension points or abstractions solely for hypothetical future requirements.

An approved architecture is not immutable. Revise it when verified evidence or authorized project requirements justify a change. Architectural decisions must remain consistent with PROJECT.md and the established RoadMap, Guardian and Bureau roles. Do not silently change the product mission or remove necessary protection to make a design easier.

Distinguish a proposal, approved decision, implemented change and verified operational outcome. A proposed future topology must not appear as the current implemented architecture.

## 20. Living architecture and integrity verification

ARCHITECTURE.md must remain a useful, source-grounded technical map, not a static document written at initialization and forgotten.

Whenever an authorized development increment materially creates, modifies, moves, merges, replaces, removes or reconnects a component, or changes a significant interface, dependency, data owner, trust boundary, lifecycle, deployment relationship or architectural decision:

1. Recover the relevant current architecture map, approved requirements, actual source revision and available valid evidence.
2. Discover the real affected components and their relationships. Compare the proposed change with existing responsibilities and contracts; reuse before creation.
3. Implement only authorized changes. Verify affected behavior and architectural invariants with suitable source inspection, tests and actual runtime evidence where required.
4. Update the affected inventory, paths, connections, diagrams, ownership, dependencies, contracts, decisions and evidence references. Remove obsolete references only after checking the actual source and relevant callers; preserve historical decisions through existing version control or records.
5. Distinguish implemented and verified architecture from planned, blocked, partially qualified or deprecated components. Correct stale documentation without fabricating completion, and identify discrepancies requiring further work.
6. Keep the architecture update aligned with the scoped code and governance changes. Apply PROJECT.md synchronization requirements to eligible completed, tested and appropriately qualified increments. Verify the actual publication and local/remote state when available.

Update only affected architectural information. Do not rewrite the entire file after every small code change or require a duplicate architecture update for changes that do not affect documented contracts, responsibilities or relationships. Do not create a background architecture scanner, new documentation service or separate storage system solely because the architecture is living.

### 20.1 Architecture consistency controls

Apply relevant checks proportionately before treating an architecture change as verified:

| Control | Expected evidence |
| --- | --- |
| Source correspondence | Actual source locations and entry points support documented components |
| Contract integrity | Producers and consumers satisfy the affected interface and version contracts |
| Dependency integrity | Required dependencies, directions and supported environments are consistent |
| State ownership | Authoritative data, identity and configuration boundaries are preserved |
| Security integrity | Actual trust boundaries, enforcement and isolation remain valid |
| Runtime correspondence | Claimed operational links and lifecycle behavior are demonstrated where required |
| Data and migration integrity | Existing required user-owned data and contracts remain preserved |
| Performance and portability | Relevant approved resource and platform requirements remain supported |
| Requirement traceability | Architecture decisions support the approved PROJECT.md scope |
| Documentation freshness | Changed architectural facts and evidence references match the relevant source state |

These are relevant verification dimensions, not a mandatory full test suite for every edit. Reuse valid evidence where its conditions remain applicable. Distinguish static review, compilation, isolated tests, integration, native execution, independent qualification and production authorization. No status may be promoted without the corresponding evidence and authority.

### 20.2 Architecture status vocabulary

Use accurate states where they materially improve the map:

| State | Meaning |
| --- | --- |
| PLANNED | Proposed or approved design, not yet implemented |
| IMPLEMENTED | Actual source implements the specified scoped capability |
| INTEGRATED | Relevant component connections are established and supported by appropriate evidence |
| VERIFIED | Specified checks support the claim in the documented scope |
| OPERATIONAL | Actual required workflow has been observed in the relevant environment |
| PARTIALLY_VERIFIED | Some required evidence exists; specified conditions remain unverified |
| BLOCKED | A specific missing dependency, permission or condition prevents progress |
| DEPRECATED | The component remains present but is designated for authorized transition |
| REMOVED | The relevant component has been removed from the identified source or runtime scope |
| UNKNOWN | Available evidence is insufficient to establish the stated condition |

These states describe distinct facts, not automatic sequential promotions. Associate material claims with the actual source revision, component, artifact, environment, scope and evidence. Certification and production admission remain governed by the actual applicable project authority.

### 20.3 Maintaining a concise, useful map

Keep ARCHITECTURE.md navigable and relevant to new and continuing agents. Preserve component names, stable identifiers, exact relevant paths, contracts and unresolved architectural limitations. Reference detailed existing schemas, source definitions, design files, logs, diagrams, test evidence and decision records instead of duplicating them.

During project entry, recover the portions needed for the actual task. Treat stale or conflicting documentation as a reason for targeted source inspection, not as proof of a defect or permission to redesign. Do not claim complete architecture discovery without access to the relevant source and runtime evidence.

At initialization, populate the architecture from the approved mission and clearly mark planned components; validate real native feasibility and update the map as implementation proceeds. For an existing project, reconstruct the baseline from actual source and verified reports before proposing new structure. Missing access is a limitation, not permission to invent details.

The result must enable an authorized agent to locate a component, understand its role and dependencies, identify the owner of a fact or resource, assess the consequences of changing it, reuse existing implementations safely, and verify the affected system without reconstructing the entire project's history.

This template defines a project-specific architecture practice. It does not install an architecture engine, dispatch independent agents, automatically inspect a repository or provide runtime enforcement. Use actual authorized capabilities, preserve the project's independence, and report what has and has not been verified.
