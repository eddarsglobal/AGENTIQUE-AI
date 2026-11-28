# PROJECT.md — Project Identity, Objectives, Requirements & Development Standards

<!-- AGENTIQUE AI | Specific Project Definition Template | v1.1.0 -->
<!-- Adopt this template in the target project root. Populate applicable project facts from authorized decisions and verified sources. This unconfigured template is not evidence of any real project's implementation or qualification. -->

## 1. Project identity

| Field | Project-specific value |
| --- | --- |
| Project name | `{{PROJECT_NAME}}` |
| Product category and type | `{{PROJECT_TYPE}}` |
| Product vision | `{{PROJECT_VISION}}` |
| Mission / problem to solve | `{{PROJECT_MISSION}}` |
| Target audience and usage context | `{{TARGET_AUDIENCE}}` |
| Owner and authorized decision role | `{{PROJECT_OWNER_ROLE}}` |
| Project specification revision | `{{PROJECT_SPEC_REVISION}}` |
| Repository and integration branch | `{{REPOSITORY_AND_BRANCH}}` |
| License / distribution policy | `{{LICENSE_AND_DISTRIBUTION}}` |

PROJECT.md is the authoritative project-specific definition of approved identity, objectives, requirements, constraints and acceptance conditions within the established project governance. AGENTS.md defines agent entry and execution instructions. RoadMap defines approved sequencing; RoadMapGuardian and Bureau perform their actual established conformity, assistance and qualification roles where present. Reference their authoritative records rather than duplicate evolving state.

Apply AI_SPEC.md for behavior, scope and authority; AI_CODING.md for implementation and security; AI_REASONING.md for decisions and verification; AI_OPTIMIZATION.md for resource efficiency; AI_RESEARCH.md for research and discovery. Recover the adopted versions through AGENTS.md. Higher-priority requirements, actual permissions and explicit authorized user decisions prevail. Unknown fields are not permission to invent facts or requirements. Do not silently change approved project identity or scope.

## 2. Objectives, scope and exclusions

| ID | Approved objective | Required outcome / acceptance reference | Priority |
| --- | --- | --- | --- |
| OBJ-001 | `{{PRIMARY_OBJECTIVE}}` | `{{PRIMARY_SUCCESS_CONDITION}}` | `{{PRIORITY}}` |
| OBJ-002 | `{{ADDITIONAL_OBJECTIVE_IF_APPLICABLE}}` | `{{ACCEPTANCE_REFERENCE}}` | `{{PRIORITY}}` |

- In scope: `{{AUTHORIZED_SCOPE}}`.
- Explicit exclusions and non-goals: `{{EXCLUSIONS}}`.
- Intended usage scenarios: `{{USAGE_SCENARIOS}}`.
- Product differentiation and design philosophy: `{{PRODUCT_PHILOSOPHY}}`.
- Existing contractual, technical, scientific or business constraints: `{{FIXED_CONSTRAINTS}}`.

Describe outcomes, not arbitrary implementation steps. Preserve the approved mission and non-goals. Do not introduce features, infrastructure, additional providers or dependencies merely because they appear in this template. Where a default below applies, implement it unless an explicit authorized project decision or applicable higher-priority constraint specifies otherwise. Record genuine exceptions and their impact; do not reinterpret implementation difficulty as an authorized exception.

## 3. Repository initialization — EddarsGlobal standard

At the very beginning of each new project, establish both its remote GitHub repository and its local Git repository as part of project initialization, before substantive implementation. This standing project standard applies within actual permissions and the authorized project scope; it does not grant unavailable access or authorize disclosure of private content.

| Setting | Default |
| --- | --- |
| GitHub owner/account | `eddarsglobal` |
| GitHub repository name | Approved project name or its valid GitHub slug |
| Canonical remote | `https://github.com/eddarsglobal/<PROJECT_NAME_OR_SLUG>.git` |
| Local project repository | `$HOME/Documents/App_py/<PROJECT_NAME>/Github` |
| Remote alias | `origin`, unless the existing authorized convention differs |
| Visibility | Existing or explicitly approved visibility; for new repositories with no approved visibility, private by default |
| Integration branch | Existing or approved project default; main for a new repository if not otherwise specified |

An explicitly authorized account update replaces the default GitHub owner for future applicable projects. Do not transfer existing repositories, rename projects, change visibility or alter remote ownership silently. Use the correct authorized account and verify repository identity before mutation.

Initialization requirements:

1. Inspect the approved project name, actual workspace, existing local repository and remote repository before creating anything. Reuse an existing correct repository; never create a duplicate or initialize over another project's files.
2. Validate the local project directory name and remote repository slug. Preserve the approved display name, use a safe single path component, and prevent traversal or accidental writes outside the authorized workspace. On the owner's normal macOS environment, use the exact local layout above. On another development environment, use an explicitly approved equivalent when necessary; do not claim the owner's Mac was modified from a remote workspace.
3. Create the missing GitHub repository under the authorized owner through the available authenticated tools. Respect private/public visibility and organization policies. Never publish proprietary files, credentials or user data to a public repository without authorization.
4. Create or reuse the local directory and Git repository. Prefer cloning a correct existing remote when the target is new or empty. If existing local work must be preserved, inspect its history and integrate safely rather than overwriting or creating conflicting histories.
5. Establish and verify the remote, branch relationship and initial revision using actual Git evidence. Preserve existing files and history, including untracked source. Configure only the task-relevant repository; do not modify global Git configuration or credentials without authorization.
6. Establish the initial approved project definition and agent entry documents, plus applicable project governance references and minimum repository hygiene. Use appropriate ignore rules and keep secrets, machine-local configuration and large generated artifacts out of Git where required. Do not invent mandatory infrastructure or governance files.
7. Commit and publish the authorized initial baseline and confirm the local and remote revisions where both are accessible. If the remote is empty and no baseline exists, report that state rather than inventing a commit.
8. If repository creation, local access, authentication or synchronization is unavailable, state the exact blocker and complete safe feasible preparation. Do not claim remote or local creation from a proposed command, sandbox directory, unauthenticated result or remote-only inspection.

Never expose tokens, passwords, signing keys or private configuration. Use authorized credential mechanisms. Do not delete repositories, force-push, reset, overwrite divergent histories or remove unrelated files merely to satisfy initialization.

## 4. Language and localization standards

### 4.1 General project language

English (EN) is the default single project language when the developer or authorized user has not specified another language. Apply it to technical documentation, source identifiers, comments, developer-facing diagnostics and project-facing content where applicable. Preserve established interfaces, externally defined identifiers and language requirements. Do not perform unrelated translations or renaming in existing projects.

The language of conversation with the user is independent of the project language. The single-language default for technical or non-UI projects does not cancel the specific multilingual UI standard below.

### 4.2 Projects with a user interface

Unless an explicit authorized project requirement overrides the default, every application or website with a UI must support the following ten interface languages:

| Code | Language | Requirement |
| --- | --- | --- |
| EN | English | Default and fallback |
| AR | Arabic | Right-to-left layout and appropriate bidirectional text handling |
| HR | Croatian | Complete localization |
| FR | French | Complete localization |
| DE | German | Complete localization |
| ES | Spanish | Complete localization |
| PT | Portuguese | Complete localization |
| IT | Italian | Complete localization |
| KO | Korean | Complete localization |
| ZH | Chinese | Complete localization; use the approved script or locale, or an appropriate documented default if unspecified |

Use a coherent localization architecture and a single source of truth for translatable strings. Avoid hardcoded visible text, duplicated translations and unnecessary language frameworks. Provide a discoverable language selector and English as the initial default unless the project has a different approved language policy. Persist the selection using the project's already approved settings mechanism only when applicable; do not introduce a new storage subsystem solely for localization.

Translate navigation, controls, labels, settings, dialogs, validation messages, errors, empty states, accessible labels and other user-facing text. Handle locale-sensitive dates, numbers, plurals, line breaks, glyph coverage and text expansion. Preserve product names, technical identifiers and other non-translatable terms where appropriate. Verify Arabic RTL and mixed-direction content, and render Korean and Chinese text without broken glyphs.

Check actual locale coverage, selection, fallback and relevant visual layouts before claiming multilingual support. A language selector or translation file alone does not prove complete localization.

## 5. Platform and architecture requirements

If the developer has not specified desktop operating-system targets, a new desktop application must target all of the following:

| Operating system | Architecture |
| --- | --- |
| macOS | Intel x86_64 |
| macOS | Apple Silicon arm64 |
| Windows | x86_64 baseline |
| Linux | x86_64 baseline |

Additional architectures, distribution formats, minimum OS versions and Linux distributions must follow actual project requirements and verified toolchain support. Windows and Linux x86_64 are initial baseline choices, not a prohibition on ARM or other approved architectures. Do not assume a particular distribution, packaging system, framework or minimum OS version without justification.

Choose portable architecture, dependencies, build configuration and platform abstraction from the beginning. Reuse native capabilities where appropriate without introducing avoidable platform lock-in. Avoid assuming that macOS Intel behavior establishes Apple Silicon, Windows or Linux behavior. Use platform-specific adapters only where needed and preserve common functionality, security and UI consistency.

For web, mobile, CLI, server, library and embedded projects, use the targets appropriate to their approved type. Desktop targets are not a requirement to create a desktop application for a non-desktop project. Do not invent mobile platforms or hardware requirements.

Document the actual target matrix:

| Target | Architecture / minimum version | Required behavior | Verification evidence |
| --- | --- | --- | --- |
| `{{TARGET}}` | `{{ARCH_AND_VERSION}}` | `{{REQUIRED_BEHAVIOR}}` | `{{TARGET_EVIDENCE}}` |

Distinguish planned support, source compatibility, successful compilation, installation and verified functional operation on each target. Report unavailable hardware, signing, toolchain or execution evidence accurately. Do not claim support solely from a cross-compilation result, mock or simulation.

## 6. Functional requirements

| ID | Required behavior | Applicable users / platforms | Acceptance condition | Source / decision |
| --- | --- | --- | --- | --- |
| FR-001 | `{{FUNCTIONAL_REQUIREMENT}}` | `{{APPLICABILITY}}` | `{{VERIFIABLE_ACCEPTANCE}}` | `{{APPROVED_REQUIREMENT_SOURCE}}` |

Describe inputs, outputs, state transitions, interfaces, error behavior, boundaries and observable results as relevant. Distinguish required features from optional ideas, candidate proposals and explicitly excluded functionality. Add identifiers only as necessary for reliable traceability, not as a separate bureaucracy.

Implement actual functionality; a UI control, scaffold, stub, placeholder or mock is not completed functionality unless the approved outcome is explicitly a prototype. Preserve existing working behavior. Apply AI_CODING.md for source discovery and safe reuse before creating equivalent symbols or components.

## 7. Non-functional requirements and lightweight engineering

The project must be as lightweight as practicable while satisfying required functionality, safety, security, correctness, maintainability, usability and portability. Apply AI_OPTIMIZATION.md to measured resource use and complete task performance.

| ID | Requirement dimension | Approved target or reference |
| --- | --- | --- |
| NFR-001 | Startup, responsiveness and latency | `{{PERFORMANCE_TARGETS}}` |
| NFR-002 | CPU, GPU, RAM and VRAM consumption where relevant | `{{COMPUTE_MEMORY_BUDGETS}}` |
| NFR-003 | Package size and disk footprint | `{{SIZE_BUDGETS}}` |
| NFR-004 | Reliability, recovery and error handling | `{{RELIABILITY_REQUIREMENTS}}` |
| NFR-005 | Security, privacy and integrity | `{{SECURITY_REQUIREMENTS}}` |
| NFR-006 | Accessibility and localization where applicable | `{{ACCESSIBILITY_REQUIREMENTS}}` |
| NFR-007 | Compatibility and maintainability | `{{COMPATIBILITY_REQUIREMENTS}}` |
| NFR-008 | Network, energy and financial constraints where applicable | `{{RESOURCE_CONSTRAINTS}}` |

Do not invent numerical budgets where none are approved. Prefer minimum necessary code, dependencies, assets, background processes and infrastructure. Use existing compatible native capabilities and safe reusable components before adding frameworks. Avoid duplicated runtimes, oversized assets, unnecessary polling, unbounded memory use and heavy dependencies for simple functions.

Optimize images, fonts and distribution assets without compromising visual quality or accessibility. Lazy-load or defer optional work where appropriate. Use measured representative baselines for material performance claims; do not weaken protections, portability or correctness to reduce size or latency. Do not introduce a storage, cloud, GPU or external-service requirement unless the project actually needs and authorizes it.

## 8. User experience, design and themes

### 8.1 Design philosophy and current design research

For every project with a UI, design must be contemporary, highly professional, lightweight, coherent, usable and adapted to the actual product mission, type, category, intended users, age range where relevant, context of use and accessibility needs.

Use AI_RESEARCH.md for proportionate design research during initial design and significant redesign. Consult relevant current examples, official design-system documentation, public design resources and authorized references. Candidate reference ecosystems include Figma, Lunacy, Sketch, Framer, UXPin, Miro, Marvel, Penpot, ProtoPie, MockFlow, Adobe XD and other relevant design tools, communities and design systems. Their listing is not a requirement to install, subscribe to, log into or use every tool. Some may be unavailable or no longer appropriate; verify currency and access before relying on them.

Research design patterns, typography, spacing, responsive behavior, accessibility, interaction conventions, color systems, visual hierarchy and platform expectations. Compare designs suited to this project's actual audience, rather than copying fashionable visuals indiscriminately. Use lawful accessible material and original design; respect copyright, licensing and confidentiality. Do not upload private project information or screenshots to external services without applicable authorization.

Use a coherent design system with consistent typography, layout, semantic colors, component states and interactions. Reuse the project's existing components and visual identity. Avoid gratuitous animation, unnecessary gradients, generic decorative effects, excessive nesting, modal barriers and heavy visual libraries. Where appropriate, design responsive web interfaces mobile-first and desktop applications according to their actual desktop interaction needs. Preserve keyboard navigation, focus indication, readable contrast and appropriate reduced-motion behavior.

### 8.2 Mandatory theme support

Every project with UI must provide all three modes unless explicitly overridden by an authorized project decision:

- Light
- System — follows the operating system or browser preference, including changes while active where supported
- Dark

Use one coherent theme system with shared semantic design tokens, not separate duplicated applications or per-screen theme logic. Make theme selection accessible and discoverable. Verify all applicable screens, dialogs, menus, hover/focus states, disabled controls, errors, logos and icons in each theme. Avoid invisible text, inaccessible contrast, incorrect status colors and theme flashes where reasonably preventable. Reuse approved project settings for selection persistence; do not create an unnecessary storage architecture.

### 8.3 Visual identity, logo and application icons

Inspect the project's existing approved brand assets before generating new ones. Preserve an existing approved logo or icon unless replacement is authorized. If the developer has not supplied a logo or application icon, the agent must take responsibility for creating the missing visual identity during initial development.

Use available authorized image-generation or design tools for original, ultra-professional assets adapted to the project's mission, category, user audience, colors, themes and design language. Use the appropriate tool for the deliverable; a generated raster image is not an editable vector asset unless actually converted and validated. Where generation tools are unavailable, use a suitable authorized original design workflow if feasible, or disclose the missing capability; never falsely report creation.

Produce suitable production assets, scalable variants where practical, transparent or opaque backgrounds as appropriate, and platform-required icon sizes and formats. Validate recognition at small sizes, light and dark backgrounds, contrast, legibility, export quality, file size, licensing and actual integration. Do not merely describe a logo or icon and mark it delivered. Do not copy third-party trademarks or existing visual identities without authorization.

All web projects with a user-facing site must have a working favicon derived from the approved project identity. Provide appropriate formats and sizes for supported browsers and platform contexts; reference them correctly in the document metadata and verify that the favicon resolves. Do not treat an unused asset in the source tree as a working favicon.

### 8.4 EddarsGlobal attribution

Every EddarsGlobal project with a visible footer must display the exact text **EddarsGlobal** as an accessible clickable link to:

`https://github.com/eddarsglobal`

Place it in the project's footer or the equivalent appropriate persistent attribution area in desktop applications. Do not create a distracting footer or duplicate attribution on every component. Preserve visual coherence in all themes and languages; the brand text is not translated. Use a safe external-link mechanism appropriate to the platform. No automatic network request or browser launch is required until user interaction.

For a project without a graphical interface or footer, include equivalent attribution in its README or other appropriate project-facing documentation rather than inventing a graphical interface. Do not add network dependencies to an offline project solely to display the link.

If the authorized owner later explicitly updates the attribution destination or brand, apply that decision. A GitHub account change alone does not silently authorize a brand change. Verify the displayed text and configured destination.

## 9. Technical architecture and project constraints

| Area | Approved requirement or authoritative reference |
| --- | --- |
| Architecture and module boundaries | `{{ARCHITECTURE_REFERENCE}}` |
| Supported toolchain / runtime | `{{TOOLCHAIN_REFERENCE}}` |
| Interfaces and compatibility contracts | `{{INTERFACE_CONTRACTS}}` |
| Allowed dependencies and licenses | `{{DEPENDENCY_POLICY}}` |
| Security / trust boundaries | `{{SECURITY_MODEL}}` |
| Local, offline and network policy | `{{NETWORK_POLICY}}` |
| Data handling and persistence, if applicable | `{{DATA_POLICY_OR_NOT_APPLICABLE}}` |
| AI models, hardware or providers, if applicable | `{{AI_HARDWARE_PROVIDER_POLICY_OR_NOT_APPLICABLE}}` |
| Protected assets and existing capabilities | `{{PROTECTED_ASSETS}}` |

Select technologies according to actual requirements, verified feasibility, security, resource efficiency and maintainability. Respect project-specific prohibitions and explicit decisions. Do not manufacture requirements for databases, storage, GPU, cloud, networking, user accounts, remote models or services. Record important approved architecture decisions and reference existing documentation rather than duplicating detailed implementation maps here.

## 10. Security, privacy and integrity

Security is supreme. Apply AI_SPEC.md and AI_CODING.md throughout design, implementation, testing, distribution and synchronization. Preserve authorization boundaries, least privilege, data integrity and existing protections. Verify foreseeable relevant abuse paths and applicable security contracts. Never claim absence of all possible vulnerabilities.

Define project-specific security objectives, sensitive assets, threat boundaries, required protections, dependencies, secret handling, data retention and restricted operations where applicable. Do not include secret values, private machine paths or sensitive user data in public documentation or repositories. Protect the supply chain and verify the provenance and licensing of dependencies and visual assets. Do not weaken authentication, sandboxing, transport security, validation, consent or other mandatory safeguards for convenience or speed.

## 11. Regular local and remote GitHub synchronization

Every completed, tested and appropriately certified or qualified development increment must be synchronized directly with both the local Git repository and the authorized GitHub remote, regularly throughout development and before the corresponding final completion report whenever actual permissions and connectivity permit.

The standing synchronization standard applies to completed scoped technical work with changes, not ordinary informational chat replies or empty commits. Do not invent certification: where Guardian, Bureau or independent certification is required, obtain or verify the actual applicable evidence and authority. Where no certification is defined, use the approved project acceptance process. A candidate or partially verified increment must never be presented as certified, merged or production-authorized. An authorized candidate branch may be synchronized with its true qualification status if the project permits it; do not use that to bypass integration or release gates.

For each eligible increment:

1. Identify the correct local repository, authorized GitHub owner, canonical remote, target branch, starting revision and existing uncommitted changes. Check that the work belongs to the approved project and scope.
2. Complete the requested implementation and relevant required tests, reviews and qualification. Preserve valid historical evidence and repeat only necessary checks. Reference actual test results and certification status where applicable.
3. Update affected project documents and governance state when authorized and supported by evidence. Do not mark unrelated milestones completed.
4. Inspect the scoped diff, relevant files, ignored files, sensitive-data exposure and repository policy. Stage only the intended authorized changes, not unrelated user or other-agent work. Never add credentials, private data or unintended generated artifacts.
5. Create a meaningful commit for the completed increment, or reuse an existing correct commit if already recorded. Do not create redundant commits solely to report a synchronization event.
6. Check remote state using permitted authenticated Git operations. Integrate only through the established safe branch/review policy. Prefer non-destructive fast-forward synchronization where applicable; use authorized review or merge procedures when required. Do not reset, force-push, overwrite uncommitted work, silently rebase shared history or resolve unrelated conflicts destructively.
7. Publish the approved revision to the intended remote branch and verify the resulting remote commit. If work originated remotely, safely synchronize the correct local branch with the authorized remote revision when accessible. Protect divergent local work.
8. Confirm the local and remote commit identifiers on the same intended branch. Report synchronized only when the intended revisions match and the scoped changes are present; report uncommitted local changes, divergence or pending reviews separately. A successful remote commit alone is not local synchronization.
9. If local access, network, authentication, branch protection, qualification or permissions prevent full synchronization, preserve the valid work and report the exact blocker and actual local/remote state. Do not wait for or claim unavailable background synchronization, or weaken protections to finish.

Use existing approved automation where actually available, authorized and appropriate. No recurring background process, external service or additional infrastructure is required solely by this document. Regular synchronization means completing the eligible synchronization at each qualified development increment rather than postponing accumulated changes until the end of the entire project.

Minimum synchronization evidence for a completed development report, when relevant:

| Field | Actual result |
| --- | --- |
| Repository / target branch | `{{ACTUAL_REPOSITORY_AND_BRANCH}}` |
| Local commit SHA | `{{OBSERVED_LOCAL_SHA_OR_UNAVAILABLE}}` |
| Remote commit SHA | `{{OBSERVED_REMOTE_SHA_OR_UNAVAILABLE}}` |
| Tests / qualification / certification | `{{ACTUAL_EVIDENCE_AND_STATUS}}` |
| Local working tree status | `{{OBSERVED_WORKTREE_STATUS}}` |
| Synchronization | SYNCED / LOCAL_ONLY / REMOTE_ONLY / DIVERGED / BLOCKED / NOT_APPLICABLE |

A status label is a description of observed facts, not a replacement for evidence. SYNCED does not imply deployment, installation, release approval or production authorization.

## 12. Acceptance criteria and verification

Every material approved requirement must be verifiable through a suitable test, inspection, measurement, demonstration or other appropriate evidence. Use the smallest sufficient verification set while preserving all required gates.

| Requirement | Verification method / actual environment | Expected outcome | Evidence reference |
| --- | --- | --- | --- |
| `{{REQUIREMENT_ID}}` | `{{VERIFICATION_METHOD}}` | `{{EXPECTED_RESULT}}` | `{{EVIDENCE_REFERENCE}}` |

For UI projects, include applicable platform behavior, complete localization, RTL behavior, light/system/dark modes, functional controls, accessibility, actual logo and icon integration, web favicon and EddarsGlobal attribution. Verify performance and resource limits against approved targets where relevant. For desktop projects, distinguish actual evidence for each required architecture and OS. For initialization and completed increments, verify local and remote repository state under Sections 3 and 11.

Do not replace required live or native checks with static review, synthetic evidence or simulation. Distinguish PREPARED, IMPLEMENTED, TESTED, VERIFIED, QUALIFIED, CERTIFIED, PUBLISHED, SYNCED, INSTALLED and PRODUCTION_AUTHORIZED as separate claims. Use actual RoadMap, Guardian and Bureau processes where established; no fabricated reviews or additional automatic approval gates.

## 13. Requirements traceability and maintenance

Keep PROJECT.md factual, current and scoped. Store durable approved objectives and requirements here, referencing the authoritative architecture, RoadMap, tests and evidence where appropriate. Do not use PROJECT.md as a daily log or copy the complete AGENTS.md and universal specifications.

- Adopt the template by resolving material placeholders, recording explicit project overrides of defaults and removing irrelevant optional entries.
- Preserve the approved objective and constraints through changes of agents, sessions, platforms or implementation methods.
- When an authorized decision changes a requirement, record the affected requirement, new scope, authoritative decision reference and relevant acceptance implications. Preserve history through Git and existing governance mechanisms.
- Do not change requirements, reduce supported languages or platforms, remove themes, alter the logo or attribution, change repository ownership or weaken qualification criteria solely because a development attempt is difficult.
- Align AGENTS.md project entry references and RoadMap acceptance conditions with this document when authorized. Keep project status and certification in their established authoritative records rather than creating conflicting sources of truth.
- Use AI_RESEARCH.md for relevant evidence and current design research, AI_REASONING.md for resolving conflicts, AI_CODING.md for implementation and AI_OPTIMIZATION.md for lightweight engineering.
- Do not claim a project has adopted, implemented or passed this standard merely because the template is published.

## 14. Strategic competitive intelligence and market excellence — core project requirement

### 14.1 Mandatory project-to-research collaboration

PROJECT.md must use the actual current project report, supplied by the relevant AGENTIQUE AI roles, instructions and available tools, as the starting point for competitive intelligence. This is a central product-quality requirement, not merely optional visual inspiration. The goal is to combine the best relevant, evidenced practices of leading market solutions with the project's own identity and innovations, and to pursue demonstrable improvements without changing the approved mission.

At initialization, before establishing or substantially redesigning a UI or UX, and at material product milestones where market changes or identified gaps warrant reassessment, PROJECT.md must invoke the applicable AI_RESEARCH.md methodology. For an explicit user request, perform the requested competitive analysis of functionality, UI, UX, backend, architecture, technology, performance or other scoped dimensions. For projects with a UI, competitive design research and evidence-based integration of suitable leading practices are default requirements even without a separate request. For projects without a UI, apply competitive research to their relevant product or technical dimensions. Do not create an unrelated interface or expand a narrow correction into a complete market audit.

Obtain the most recent relevant project state from actual authorized sources. AGENTS.md establishes the workspace and instruction scope; RoadMap identifies the approved stage; RoadMapGuardian and Bureau provide actual established controls, findings and qualification evidence where present. AI_CODING.md contributes implementation and interface evidence; AI_REASONING.md supports analysis and selection; AI_OPTIMIZATION.md contributes measured resource and performance evidence. Existing architecture, source, tests, captures, reports and user decisions provide the product baseline. Reuse current valid findings rather than requesting or generating redundant reports.

These documents are instructions, not autonomous processes by themselves. Coordinate real available agents or tools if supported and authorized; otherwise the current agent performs their applicable roles directly. Do not claim a separate agent was dispatched, a report was received, a research tool executed, or a competitor inspected unless supported by actual evidence.

The project-to-research brief must identify the project name, product type, mission, intended audience, applicable market or geography, current capabilities and revision, relevant visual or technical baseline, authorized research dimensions, known weaknesses, differentiators, constraints, and the decision the findings must support. Use only the minimum necessary authorized project information; do not disclose confidential project material to external search, design or analysis services. Public search queries can describe the relevant product category without exposing proprietary plans.

### 14.2 Discovery of the strongest competitors and analogous products

AI_RESEARCH.md must identify multiple leading, relevant alternatives using current accessible market and technical evidence, rather than selecting arbitrary search results, merely popular products, or only products named in a prior report.

- For an established market, identify the strongest direct competitors serving comparable users and objectives. Assess documented adoption, product capability, quality, maturity, relevant independent evaluations, demonstrable innovation, reliability or other appropriate evidence. Market leadership and best design or technology are distinct attributes.
- For a new, emerging or apparently unprecedented concept, first investigate direct alternatives and prior art. If no direct competitor is found within the documented search scope, identify adjacent, derivative, analogous and component-level solutions that share relevant mechanisms, user journeys, product functions or technical constraints. Never conclude worldwide novelty merely because no exact match was retrieved.
- For multidisciplinary products, identify the strongest specialists for each relevant dimension, even where no single competitor covers the complete product.
- Select a diverse, sufficiently informative set of competitors, normally at least three when credible accessible alternatives exist. Do not manufacture a minimum number by including irrelevant products; disclose scarcity and search limitations. Extend coverage when additional evidence is likely to improve the decision.
- Define what makes each competitor relevant and strong for this project. Distinguish documented leadership from a provisional assessment. Do not invent market share, rankings, private revenue, adoption, user counts, performance or proprietary capabilities.
- Use reliable primary documentation, public product interfaces and demos, official release notes, public design materials, legitimate open-source repositories, independent benchmarks and relevant user evidence where available. Record versions, access dates, region, pricing tier and platform when they affect the comparison.

### 14.3 Research dimensions and detailed competitive deliverables

AI_RESEARCH.md must return an actionable, source-grounded competitive report to PROJECT.md, not merely links, brand names, screenshots or generic inspiration. The report must be detailed enough to guide authorized design or engineering decisions and must distinguish observed facts, supported inference, unknown internals and recommendations.

Design, UI and UX analysis for applicable UI projects must examine relevant competitor details:

| Dimension | Evidence and analysis expected |
| --- | --- |
| Visual identity | Branding approach, visual language, color relationships, icons and illustration patterns |
| Design system | Semantic colors, typography, spacing, layout grid, component hierarchy and consistency |
| Layout and navigation | Screen structure, information architecture, menus, discovery and route transitions |
| Component design | Controls, cards, tables, dialogs, forms, states, feedback and errors |
| Themes and localization | Light/dark/system behavior where available, multilingual layout, RTL and text expansion |
| Responsive and native behavior | Breakpoints, mobile and desktop adaptations, platform interaction conventions |
| UX and user journeys | Onboarding, primary workflows, task completion, friction, recovery and clarity |
| Accessibility | Observable contrast, focus, keyboard access, readable typography and relevant interaction alternatives |
| Visual performance | Observed responsiveness, loading patterns and animation behavior, with measurement conditions where available |
| Strengths and weaknesses | What works, for whom, why it is relevant, and what should not be adopted |

Use authorized public visual references or captures when tools allow and the analysis benefits. Identify the actual screen, source, observed state and date. Do not claim access to inaccessible interfaces or invent precise component dimensions, design tokens or internal design files. Where exact values cannot be determined, describe observable properties or clearly identify estimates. Use the design research ecosystems in Section 8.1 alongside product-specific competitive research.

When the user or authorized project scope requires other dimensions, analyze them with the same evidence discipline:

| Dimension | Evidence and analysis expected |
| --- | --- |
| Functional capabilities | Features, workflows, inputs, outputs, edge cases, integrations, limitations and meaningful differentiators |
| Backend and architecture | Publicly documented components, APIs, protocols, data flows, deployment models and architectural trade-offs |
| Implementation technologies | Verified open-source or publicly disclosed stacks, libraries, interfaces, compatibility and licenses |
| Performance and resource efficiency | Comparable measured benchmarks, latency, throughput, footprint, energy and cost where evidence exists |
| Security and privacy | Publicly documented security capabilities, trust boundaries, data handling and independently supported claims |
| Product and market | Relevant positioning, audience fit, adoption evidence, pricing models, distribution and gaps |

A public frontend does not prove the competitor's private backend implementation. Do not infer a proprietary database, infrastructure, algorithm, internal API, security architecture or source code from appearance alone. Label unknowns and inferences explicitly; prefer documented or legitimately inspectable evidence. Do not circumvent authentication, access controls, contractual restrictions or protections to obtain competitor material. No unauthorized probing, credential use, scraping of restricted data, reverse engineering contrary to applicable requirements, or acquisition of trade secrets.

### 14.4 Research handoff contract

Reuse existing authorized reports and evidence systems; no new storage service or administrative role is required. For material competitive investigations, return the following information in a concise but sufficiently detailed form:

1. Project baseline, source revision, objectives, constraints and exact research dimensions.
2. Research scope, date, sources consulted, direct and analogous competitors, and reasons for their selection.
3. A competitor-by-dimension matrix distinguishing observed capabilities, documented claims, supported inference and unknowns.
4. Detailed feature, design or technical findings, including concrete examples, applicable context and source references.
5. Best relevant practices by dimension, weaknesses to avoid, gaps in the current project, and opportunities for original differentiation.
6. Evidence quality, comparison limitations, unresolved contradictions, access restrictions, and licensing or implementation constraints.
7. Actionable candidate improvements with expected user or engineering benefit, implementation dependencies, risks, resource implications and suggested acceptance checks.

For each significant candidate, identify the source product, specific observed practice, evidence link or reference, why it is suitable for this project, required adaptation, affected current capability and a way to verify the improvement. Compare actual behavior where possible; do not substitute unsourced marketing adjectives for evidence.

### 14.5 Best-of-market synthesis and integration

PROJECT.md must analyze the returned research and actively apply the strongest suitable practices from multiple competitors within the approved project scope. The outcome must be a coherent original product, not a collage of competitor interfaces or an indiscriminate collection of features.

- Compare the project baseline against each relevant leading practice. Classify the gap as already satisfied, candidate improvement, incompatible, out of scope or insufficient evidence.
- Use AI_REASONING.md to determine what is genuinely better for the project's actual objectives, users and constraints. A feature being popular or present in a leading product is not sufficient justification. Resolve conflicts between competing patterns; select a coherent design or architectural direction.
- Preserve the project's approved identity, originality, design philosophy, audience, functional contracts, localization, themes, security, privacy, portability and lightweight requirements.
- Apply the best compatible design, UI and UX patterns to the project's own original implementation. Improve existing components rather than duplicating them. Use AI_CODING.md for source discovery, implementation and verification, and AI_OPTIMIZATION.md to prevent unnecessary complexity, dependencies and resource use.
- Reuse third-party implementation only when access, license, attribution, compatibility and authorization permit it. Do not copy protected visual assets, proprietary source, confidential backend details, trademarks or a competitor's distinctive identity. Extract and adapt legitimate design principles and functional ideas, and create original assets and code as required.
- Integrate suitable improvements directly when they are already within the authorized development scope and applicable RoadMap, Guardian and Bureau constraints. Do not stop at a list of recommendations when feasible implementation is authorized. If a candidate introduces a new objective, material feature, paid service, architectural change or other scope expansion requiring approval, record it as a proposal for the authorized decision process instead of silently adopting it.
- Reject unsuitable practices even if they are used by market leaders, and preserve a justified project-specific advantage when it already performs better on a relevant criterion.
- Pursue original improvements beyond the observed alternatives where justified by identified needs, evidence and feasibility. Do not claim superiority over the market without appropriate comparative evidence.

Example: if one competitor has a clearer navigation pattern, another offers a more usable theme selector, and a third provides stronger error feedback, PROJECT.md must evaluate and adapt the compatible strengths into one original, consistent interface. It must not copy the competitors' visual identities or add three separate competing navigation systems. Verify the integrated result against project usability, accessibility, localization, theme, performance and functional requirements.

### 14.6 Verification, evolution and synchronization

After authorized integration, verify affected functionality, design quality, accessibility, relevant UX flows, security, resource usage and regression conditions using proportionate actual evidence. Compare against the previous project baseline and relevant competitor evidence where comparable. Do not call the project the best, fastest or most advanced unless the specific claim is supported by sufficiently comparable evidence and appropriately bounded.

Update PROJECT.md only for approved durable requirement changes. Record the adopted improvements, rationale and actual verification in existing project records; synchronize eligible completed, tested and appropriately qualified changes locally and remotely according to Section 11. Reuse research while it remains current and applicable; refresh affected findings at meaningful development milestones, after material market changes become relevant, or upon authorized request. Do not repeat the full market study for every minor task or create an unrequested background monitoring service.

If actual project reports, competitive sources, inspection tools, authorized integration capabilities or qualification evidence are unavailable, report the precise limitation and complete the feasible portion. Research completed does not imply implementation completed; implementation completed does not imply competitive advantage demonstrated. This requirement is satisfied by useful, lawful, evidence-grounded research and actual integration of relevant authorized improvements, not by merely producing a market report.

This template is intended to be copied and adapted to each authorized project. The repository initialization and synchronization requirements are instructions for agents with actual local and remote capabilities, not executable Git automation. Missing tool access, required consent or unavailable evidence must be reported rather than simulated.
