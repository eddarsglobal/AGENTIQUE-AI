# CAPABILITIES.md — Project Capabilities & Functional Intelligence

<!-- AGENTIQUE AI | Specific Living Capability Registry Template | v1.1.0 -->
<!-- Adopt in the target project. Replace applicable placeholders with actual authorized project facts and evidence. Remove irrelevant examples. This unconfigured template establishes no capability, permission or verification. -->

## 1. Capability identity and authority

| Field | Project-specific value |
| --- | --- |
| Project | `{{PROJECT_NAME}}` |
| Capability registry revision | `{{CAPABILITY_REGISTRY_REVISION}}` |
| Source / artifact baseline | `{{BASELINE_REFERENCE}}` |
| Supported target scope | `{{TARGET_SCOPE}}` |
| Latest relevant verification | `{{VERIFICATION_REFERENCE}}` |

CAPABILITIES.md is the living inventory of what the project can accomplish and what authorized agents can actually do to develop it. It supports functional discovery, reuse, composition, limitation awareness and capability-gap analysis.

Keep two distinct families: product capabilities (what the developed system does) and agent execution capabilities (what an agent can do in its current authorized development environment). Neither implies the other. A product may implement an operation that the current agent cannot exercise; an agent may possess tools that the product does not provide.

Respect higher-priority instructions, actual permissions, mandatory safety, security, privacy and legal requirements, and established project governance. A capability declaration does not grant authorization to execute it.

Apply AI_SPEC.md, AI_CODING.md, AI_REASONING.md, AI_OPTIMIZATION.md and AI_RESEARCH.md as adopted through AGENTS.md.

| Related document | Responsibility |
| --- | --- |
| AGENTS.md | Project entry, adopted instructions and execution conventions |
| PROJECT.md | Approved mission, requirements and constraints |
| ARCHITECTURE.md | Components, connections, contracts and ownership |
| CONTEXT.md | Operational memory, current handoff and historical references |
| DECISIONS.md | Actual decision authority and significant choices |
| ENVIRONMENT.md, when adopted | Tools, runtimes, hardware and resources in relevant environments |
| ROADMAP.md / existing RoadMap | Authorized development sequence and milestones |
| Existing state and testing records | Detailed current verification results and applicable methods |

If STATE.md or TESTING.md already exists and is adopted, reference its relevant records. Neither is a mandatory prerequisite. RoadMapGuardian and Bureau retain actual established controls where present. Do not create additional files, governance roles, databases or runtime registries merely to populate this template.

## 2. Supreme capability principles

1. Identify existing capabilities before creating new ones.
2. Distinguish a requirement, planned capability, source implementation, integration and demonstrated operation.
3. Bind claims to their exact subject, environment, conditions and evidence.
4. Prefer safe reuse or composition over rebuilding an equivalent implementation.
5. Preserve approved mission, security, sovereignty, permissions, data ownership and functional contracts.
6. Describe limitations and unsupported conditions as precisely as positive capabilities.
7. Verify composition separately; verified individual capabilities do not prove a combined workflow.
8. Distinguish product functionality from agent tool access, current authority and actual execution.
9. Use market research to improve relevant capabilities without inventing competitor facts or changing scope.
10. Maintain a concise capability map, referring to authoritative source and evidence rather than duplicating them.

Apply these principles proportionately. A small project may need only a short capability table. A complex product may require environment-specific entries. Do not assign a formal record to every helper function, variable or minor UI action.

## 3. Project capability registry

Maintain a compact inventory of significant independently meaningful abilities. Group closely related variants when their contracts, support and evidence are sufficiently similar. Separate variants when their actual limitations or authorization requirements differ.

| ID | Capability / category | Functional contract | Implementing components | Scope / status | Evidence / limitations |
| --- | --- | --- | --- | --- | --- |
| CAP-001 | `{{CAPABILITY_NAME_AND_CATEGORY}}` | `{{FUNCTIONAL_CONTRACT}}` | `{{ARCHITECTURE_COMPONENT_REFERENCES}}` | `{{SUPPORTED_SCOPE_AND_STATUS}}` | `{{EVIDENCE_AND_LIMITS}}` |

Use stable identifiers where they improve discovery. Preserve actual existing identifiers and links instead of creating parallel naming systems. A capability may use several components, and a component may provide several capabilities.

For consequential capabilities, record or reference the following concise contract:

| Field | Actual value |
| --- | --- |
| Purpose / expected outcome | `{{CAPABILITY_PURPOSE}}` |
| Inputs and preconditions | `{{INPUTS_AND_PRECONDITIONS}}` |
| Outputs and observable effects | `{{OUTPUTS_AND_EFFECTS}}` |
| Entry points / source references | `{{ENTRY_POINTS_AND_SOURCE}}` |
| Required permissions and resources | `{{AUTHORITY_AND_RESOURCES}}` |
| Supported targets and limits | `{{TARGETS_AND_LIMITS}}` |
| Verification and qualification | `{{VERIFICATION_AND_QUALIFICATION}}` |

Reference existing schemas, architecture contracts, requirements and test receipts instead of repeating their full content. Do not treat an identifier or a capability description as an executable command.

## 4. Functional capabilities

Describe the product's approved user-facing or consumer-facing abilities in terms of actual outcomes. For each important workflow, identify its entry point, meaningful inputs, expected result, applicable side effects and supported conditions.

Examples of capability classes include communication, file operations, search, content creation, data analysis, configuration, management, visualization and automation. These examples impose no feature requirements.

Distinguish basic operations from complete workflows. For example, connecting to a remote service is not the same capability as retrieving a file with verified integrity; displaying a settings panel is not the same as saving and applying a setting.

Where multiple interfaces expose the same underlying ability, reference one capability with its supported surfaces and material differences. Do not count every GUI button, CLI command or API route as a separate independent capability when they expose the same contract.

Use actual PROJECT.md requirements and observed behavior. Identify optional, unavailable, partial and unsupported functionality rather than implying that all proposed features work.

## 5. Technical capabilities

Identify reusable internal abilities that materially support product behavior or development: parsing, validation, encoding, persistence, cryptographic integrity, scheduling, rendering, resource allocation, interoperability, recovery or other project-specific operations.

Reference implementing components in ARCHITECTURE.md and relevant source. Describe functional contracts, not the full architecture or implementation.

Distinguish an isolated algorithm, a reusable library, an integrated engine and an operational service. Verify whether each capability is actually exposed to its intended consumer, and record significant error behavior, compatibility and ownership constraints.

Do not invent engines to match the registry or create duplicate public interfaces merely to expose an internal helper. Prefer existing secure contracts and minimum necessary integration.

## 6. Native and physical capabilities

For capabilities dependent on OS APIs, devices, drivers, radios, sensors, audio, accelerators or other physical resources, record the exact supported target and required evidence.

| Capability | Target / native contract | Verified scope | Physical or native outcome / limitation |
| --- | --- | --- | --- |
| `{{NATIVE_CAPABILITY_ID}}` | `{{NATIVE_TARGET_AND_CONTRACT}}` | `{{NATIVE_VERIFIED_SCOPE}}` | `{{NATIVE_OUTCOME_OR_LIMIT}}` |

Distinguish documented availability, hardware presence, permission, API access, native execution and demonstrated physical behavior. A detected microphone, available chip, generated audio buffer, successful codec or host simulation does not prove the corresponding physical capability.

Apply PROJECT.md feasibility requirements. Use actual authorized target evidence when needed; identify unavailable devices, restricted APIs and unsupported operating modes. Do not silently replace an approved transport or operating mode with a different one.

The registry does not authorize activation of equipment or access to sensitive sensors. Respect actual permissions, physical safety limits and applicable regulatory constraints.

## 7. Scientific and computational capabilities

For scientific, mathematical, AI or experimental products, describe precisely what computational or experimental ability has been established.

| Capability | Task / domain | Method / result scope | Evidence / uncertainty / known limits |
| --- | --- | --- | --- |
| `{{COMPUTATIONAL_CAPABILITY_ID}}` | `{{TASK_AND_DOMAIN}}` | `{{METHOD_AND_SCOPE}}` | `{{COMPUTATIONAL_EVIDENCE}}` |

Distinguish a theoretical possibility, proof under stated assumptions, implemented algorithm, synthetic benchmark, observed experiment, independent replication and operational application. Record relevant input conditions, datasets, model or algorithm versions, metrics, uncertainty and negative results through actual evidence references.

For AI systems, distinguish model availability, compatibility, loading, inference, task competence, learning and independently evaluated generalization. A favorable sample or benchmark does not demonstrate unrestricted intelligence, reasoning or autonomous learning.

Do not infer scientific novelty, general applicability, therapeutic efficacy or regulatory approval from a limited experiment or software test. Apply AI_RESEARCH.md and the actual project acceptance conditions.

## 8. Agent execution capabilities

Maintain a separate, minimal inventory of the meaningful operations actually available to agents. Record the current provider/session or environment scope where it matters. Do not assume all agents or chats have equivalent tools, credentials or permissions.

| ID | Agent operation | Actual mechanism / environment | Permission and scope | Availability / evidence |
| --- | --- | --- | --- | --- |
| AGC-001 | `{{AGENT_OPERATION}}` | `{{AVAILABLE_MECHANISM_REFERENCE}}` | `{{ACTUAL_PERMISSION_SCOPE}}` | `{{AVAILABILITY_AND_EVIDENCE}}` |

Examples of agent operation families are source reading, source modification, research, local command execution, compilation, testing, Git operations, artifact delivery, native-device inspection and authorized service interaction.

Distinguish a declared tool, reachable service, authenticated session, authorized operation and observed successful operation. A discovered MCP endpoint does not prove tool execution, a read-only grant does not authorize writing, and remote GitHub access does not establish local machine access.

Verify relevant tool availability, supported action, workspace scope, consent, session identity and authority before consequential execution. Prefer actual available authorized automation over avoidable manual user work, but do not bypass controls or invent a tool.

Keep installed runtimes, hardware details, paths and resource inventories in ENVIRONMENT.md or existing authoritative records. Store only the capability and the minimal reference needed to use it safely. Do not record secrets, reusable credentials or private session tokens. Historical grants must not be treated as current grants.

For each consequential agent operation, extend the existing Section 8 entry when material with actual target and operation granularity, read versus mutation, relevant consent requirements, permitted data destinations, observable result/receipt and supported cancellation, idempotency or revocation semantics. Use UNKNOWN for unverified properties. Refresh volatile facts after material session, provider, permission or tool changes; do not call a mutating operation merely to discover its availability.

## 9. Capability discovery

Before implementing a new requirement or attempting an operation:

1. Establish the actual requested outcome and applicable PROJECT.md constraints.
2. Search the relevant capability registry for equivalent or adaptable abilities, including semantic equivalents and alternate names.
3. Confirm relevant source, contracts, entry points, evidence, dependencies and actual availability. Apply AI_CODING.md source discovery; the registry alone is not proof.
4. Consult current agent execution capabilities and relevant environment records to determine what can actually be performed.
5. Identify the smallest missing capability or integration step, if any.
6. Reuse, compose or adapt existing compatible capabilities; develop only the justified missing portion.

A stale or incomplete registry is a reason for targeted source discovery, not evidence that a capability does not exist. If access is missing, report the exact uncertainty. Do not create a competing function, engine or configuration merely because its current documentation is incomplete.

## 10. Capability composition intelligence

Use AI_REASONING.md to identify whether existing capabilities can cooperate to accomplish a new authorized outcome. A composition may be sequential, parallel, conditional or iterative where supported by actual contracts.

For example, an authenticated connection capability, authorized listing capability and file-transfer capability may contribute to a remote file-management workflow. This is a conceptual example, not evidence of an existing implementation.

| Composition / outcome | Input capabilities | Contract compatibility / orchestration | Missing conditions | Combined verification |
| --- | --- | --- | --- | --- |
| `{{COMPOSITION_ID_AND_OUTCOME}}` | `{{CAPABILITY_IDS}}` | `{{COMPATIBILITY_REFERENCE}}` | `{{GAPS_OR_CONDITIONS}}` | `{{COMPOSITION_EVIDENCE}}` |

Before composing, verify input/output compatibility, units, formats, versions, identity, authority, state ownership, error propagation, ordering, cancellation, resources and applicable platform constraints. Evaluate only relevant dimensions.

Do not allow composition to amplify permissions, bypass isolation, disclose data, activate prohibited hardware or incur unauthorized costs. A permitted read and a permitted write are not blanket permission to transfer arbitrary information between their scopes.

Use AI_CODING.md for minimal implementation or orchestration and AI_OPTIMIZATION.md to avoid duplicate operations, unnecessary conversions, new processes or excessive resources. Prefer direct reuse over a general-purpose orchestration framework when sufficient.

Verify the complete new workflow, including material failure and recovery behavior. Record it as operational only within the demonstrated scope. Individual PASS results cannot establish the complete composition.

## 11. Capability reuse and portfolio intelligence

Reuse compatible capabilities within the current project first. Where a meaningful gap remains, inspect relevant authorized EddarsGlobal projects, approved reusable components and open-source implementations under PROJECT.md inter-project intelligence.

Compare actual contracts, source revision, dependencies, licenses, trust boundaries, target environments, data ownership, behavior, maintenance and resource cost. Distinguish reusable knowledge, reusable source, reusable binary artifacts and existing callable services.

Preserve project independence. Do not create mandatory cross-project runtime coupling, shared credentials, common storage or additional services merely to reuse an ability. Do not access unrelated private repositories or automatically propagate changes to other projects.

Adapt only the necessary portion and verify the target integration. Existing evidence can support a reuse decision, but it cannot prove behavior under incompatible conditions. Retain useful origin and evidence references.

If an existing capability is unsuitable, record the material reason where it will prevent repeated investigation. Avoid a separate formal report for routine reuse.

## 12. Capability dependencies, prerequisites and operating envelope

For significant abilities, make their meaningful prerequisites and limits discoverable. Reference ARCHITECTURE.md for dependency structure, ENVIRONMENT.md for resources, DECISIONS.md for authority, and PROJECT.md for approved constraints.

| Capability ID | Required capability / resource | Condition / permission | Consequence if unmet |
| --- | --- | --- | --- |
| `{{CAPABILITY_ID}}` | `{{DEPENDENCY_REFERENCE}}` | `{{REQUIRED_CONDITION}}` | `{{UNAVAILABLE_OR_DEGRADED_BEHAVIOR}}` |

Identify applicable input limits, supported versions, platforms, modes, required dependencies, operating conditions, connectivity, permissions and resource needs. Record measured or approved limits rather than invented maxima.

Distinguish optional improvements from required prerequisites. Distinguish local/offline operation from network-dependent features and from initial resource acquisition. Do not invent a remote fallback, provider switch, accessory requirement or cost-bearing dependency against the approved project policy.

For each operation, verify the relevant prerequisite before use. Do not treat a discovered dependency, configured service or historical permission as current functional readiness. Report precise missing conditions and preserve safe independent abilities.

## 13. Capability verification and limitations

Use scoped capability labels as an index, not a replacement for primary test or qualification evidence.

| Label | Meaning |
| --- | --- |
| PLANNED | Identified intended capability; implementation not established |
| IMPLEMENTED | Actual source implements the scoped capability |
| INTEGRATED | Relevant component connections are established with appropriate evidence |
| PARTIALLY_VERIFIED | Some required behavior is supported; specified conditions remain unverified |
| OPERATIONAL | Actual required workflow demonstrated in the identified environment |
| QUALIFIED | Applicable qualification obtained from the actual authorized process |
| BLOCKED | A specific unmet condition prevents the operation or verification |
| UNAVAILABLE | Capability not available in the specified scope, with supporting evidence |
| DEPRECATED | Existing capability designated for authorized transition |

Use UNKNOWN when evidence is insufficient. Use historical or stale qualifiers when prior verification no longer establishes current operation. Record multiple independent facts if useful; these labels are not an automatic linear progression. A capability can be implemented, blocked on one platform and operational on another.

Bind claims to actual source revision, artifact or model, environment, method, result, date and evidence as applicable. Distinguish observed execution from user-reported results, source inspection, simulation, generated commands and prepared artifacts.

Use existing test and evidence records, including STATE.md or TESTING.md where adopted. Apply the project acceptance and actual Guardian/Bureau controls where established. No qualification, certification, production authority or independent review may be fabricated.

Revalidate affected behavior when dependencies, contracts, target conditions or requirements change. Reuse unaffected valid evidence. Do not duplicate detailed test inventories or trigger unrelated builds merely to update this registry.

## 14. Competitive capability intelligence

Under PROJECT.md strategic competitive intelligence, provide AI_RESEARCH.md with the relevant project capability baseline, mission, approved research scope, known limitations and the question to resolve. Use only the minimum authorized information.

Identify the strongest relevant direct competitors or, when exact alternatives are absent within the documented search scope, adjacent and analogous solutions. Evaluate capabilities using current accessible reliable evidence, not brand popularity alone.

Compare actual user outcomes, supported modes, limits, platforms, relevant performance, interoperability and other authorized dimensions. Distinguish observed features, documented claims, supported inference and unknown proprietary internals. Do not claim worldwide novelty or market superiority without adequate evidence.

Return actionable findings to the PROJECT.md decision and integration process. Respect licenses, confidentiality, security, sovereignty and the project's original identity. Do not automatically import all competitor features or introduce unapproved providers and dependencies.

Reuse relevant research evidence. Refresh only when material changes or an authorized task justify it. Do not create continuous market monitoring merely because this section exists.

## 15. Capability gap analysis

Compare the actual capability baseline with approved requirements and relevant competitive evidence.

| Gap / opportunity | Required or observed capability | Existing project coverage | Missing element / evidence | Proposed action / authority |
| --- | --- | --- | --- | --- |
| `{{GAP_ID}}` | `{{REQUIREMENT_OR_MARKET_REFERENCE}}` | `{{CURRENT_COVERAGE}}` | `{{MISSING_ELEMENT}}` | `{{PROPOSED_ACTION}}` |

Classify gaps as missing implementation, missing integration, missing prerequisite, unsupported target, insufficient evidence, known defect, performance limitation, incompatible candidate or out-of-scope opportunity.

Do not classify an unverified capability as absent merely because evidence is missing. Do not treat every competitor feature as a requirement. Record genuine distinctive capabilities only with appropriately bounded comparison evidence.

Prefer fixing, completing, adapting or composing existing abilities before creating a new engine. Use AI_REASONING.md to select feasible approaches, AI_OPTIMIZATION.md to assess effort and resource cost, and AI_CODING.md to implement authorized changes.

Send proposed improvements to PROJECT.md for requirements and scope, DECISIONS.md for significant actual decisions, and the established RoadMap for sequencing. Do not modify approved priorities, mark milestones completed or grant execution authority from a gap analysis alone.

## 16. Living capability registry and completion contract

At adoption, discover the existing approved requirements, source, current architecture and valid evidence. Establish product and agent capability baselines honestly; identify planned or inaccessible conditions without guessing.

Whenever an authorized increment materially creates, integrates, improves, combines, changes, deprecates, removes or qualifies a capability:

1. Identify affected capability records and actual changed contracts.
2. Verify relevant source, supported conditions, dependencies and appropriate functional evidence.
3. Update the affected capability description, scope, status, evidence and limitations.
4. Preserve unaffected valid capabilities and historical evidence. Remove obsolete active references only after verifying their actual status; retain history through established records.
5. Reconcile applicable ARCHITECTURE.md, CONTEXT.md and authorized governance references without duplicating their contents.
6. Synchronize eligible changes according to PROJECT.md and AGENTS.md; report actual local and remote status separately.

Maintain a concise useful index. Avoid duplicating full architecture diagrams, environment inventories, test reports, research reports, decision rationale and task history. Do not require an update for an ordinary implementation edit that changes no capability or material evidence.

Before reporting a capability as operational, establish the actual subject, supported scope, applicable authority, relevant prerequisites, observed functional outcome and remaining limitations. Where a material condition is missing, state precisely what is unverified or blocked.

Protect secrets, confidential project details and user data. Publish only authorized information. Preserve concurrent user and agent work. No capability record is an executable instruction or grant of permission.

The intended outcome is that an authorized successor can discover what the project can do, determine whether it is usable in the current conditions, safely reuse or combine existing abilities, and identify the smallest genuine gap without rebuilding the project's knowledge.

This template is a capability inventory and methodology, not an executable discovery or composition engine, autonomous agent, model-training mechanism, runtime monitor or certification authority. Actual agents must read, maintain and verify the relevant records. Publication alone does not establish product or agent capability.
