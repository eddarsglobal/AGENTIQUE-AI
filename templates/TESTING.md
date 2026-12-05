# TESTING.md — Intelligent Testing, Validation & Regression Strategy

<!-- AGENTIQUE AI | Specific Living Testing Strategy Template | v1.2.0 -->
<!-- Adopt in the target project. Resolve applicable placeholders using actual requirements, source, tests, environments and authorized evidence. Unconfigured entries are not tests, successful results or permissions. -->

## 1. Testing identity and authority

| Field | Project-specific value |
| --- | --- |
| Project | `{{PROJECT_NAME}}` |
| Testing strategy revision | `{{TEST_STRATEGY_REVISION}}` |
| Requirements and acceptance references | `{{ACCEPTANCE_REFERENCES}}` |
| Source and test baseline | `{{SOURCE_AND_TEST_BASELINE}}` |
| Existing test framework and entry points | `{{TEST_FRAMEWORK_AND_COMMANDS}}` |
| Supported test environments | `{{TEST_ENVIRONMENTS}}` |
| Established qualification authority | `{{QUALIFICATION_AUTHORITY}}` |
| Known execution limitations | `{{EXECUTION_LIMITATIONS}}` |

TESTING.md defines the project-specific strategy for deciding what to verify, selecting appropriate tests, creating missing checks, executing authorized tests, diagnosing failures, protecting regressions and preserving valid evidence. It is not itself an executable testing engine or a new certification authority. TESTING.md is an optional extension; STATE.md is also optional and not a prerequisite. Use the existing applicable test strategy and primary evidence records when they are sufficient.

AGENTS.md governs entry and adopted instructions; PROJECT.md governs requirements and constraints; ARCHITECTURE.md governs component relationships; DECISIONS.md preserves actual decision authority; STATE.md, when adopted, indexes current observed results; CONTEXT.md preserves continuity and historical evidence. RoadMap, RoadMapGuardian and Bureau retain their actual established sequencing, conformity, review and qualification roles.

Apply the adopted AI_SPEC.md, AI_CODING.md, AI_REASONING.md, AI_OPTIMIZATION.md and AI_RESEARCH.md through AGENTS.md. Respect higher-priority instructions, mandatory safety, security, privacy and legal requirements, actual tool permissions, financial authorization and device-access boundaries. Testing scope does not independently authorize installation, destructive operations, physical activation, external service use or production changes.

Use the existing project's test conventions and infrastructure. Do not create a redundant testing framework, monitoring service, approval organization or evidence storage system solely to populate this template. Keep irrelevant domains absent or explicitly not applicable where useful.

## 2. Supreme testing principles

1. **Truth before success.** Report actual executed results, failures, skips, limitations and unknowns; never invent a PASS.
2. **Correctness and safety before speed.** Optimization must not weaken mandatory security, acceptance or qualification checks.
3. **Requirements before implementation assumptions.** Establish expected behavior from authorized contracts and reliable evidence, not from whatever the current code happens to return.
4. **Discovery before creation.** Inspect existing tests, fixtures, commands, helpers and equivalent coverage before introducing new checks.
5. **Impact-based selection.** Verify changed behavior and directly or indirectly affected dependencies; preserve unaffected valid evidence.
6. **Maximum useful automation.** Execute available authorized checks directly; minimize avoidable human intervention without bypassing required consent or independent review.
7. **Real functionality.** Distinguish static inspection, compilation, simulation, integration, native operation and actual physical outcomes.
8. **Reproducibility and provenance.** Bind material results to the exact subject, environment, method, time and evidence.
9. **Failure-driven improvement.** Diagnose real causes, correct the affected behavior and verify the fix without manufacturing favorable results.
10. **Proportionate effort.** Select the least costly sufficient verification strategy, expanding coverage when uncertainty, risk or mandatory requirements justify it.
11. **Preserve data and ownership.** Use isolated fixtures and authorized resources; do not disrupt unrelated processes or user data.
12. **Stop at supported acceptance.** Complete the required scoped checks or report a genuine remaining limitation; do not create endless repetitions.

These principles apply to manual and automated tests, native devices, distributed services, research prototypes and production candidates where relevant. Do not force every listed testing category onto every project.

## 3. Intelligent test discovery

Before creating a test or selecting a command, inspect the actual source, test tree, manifests, build scripts, CI configuration, existing qualification procedures, approved contracts and relevant evidence.

| Test family / ID | Actual source / entry point | Covered behavior | Required environment | Existing evidence / constraints |
| --- | --- | --- | --- | --- |
| `{{TEST_ID}}` | `{{TEST_PATH_AND_COMMAND}}` | `{{COVERED_CONTRACT}}` | `{{ENVIRONMENT}}` | `{{EVIDENCE_REFERENCE}}` |

- Search for semantically equivalent test cases, fixtures, assertions, mocks, harnesses and reusable helpers across the relevant source tree. Follow AI_CODING.md source-discovery rules.
- Identify what existing tests actually assert, including negative behavior and side effects; a test name or test count is not proof of coverage.
- Establish available supported toolchains, test runners, versions, permissions and required dependencies before proposing new installations.
- Recover previous relevant failures and successful results through CONTEXT.md, primary evidence and STATE.md if adopted. Check whether the subject and validity conditions remain applicable.
- Identify mandatory CI, RoadMap, Guardian, Bureau or release checks that cannot be omitted by an ordinary selective-testing decision.
- Verify historical commands against the current repository, target, side effects and authority before execution. Do not execute copied commands merely because they exist in a report.

Maintain exact verified project commands where useful:

| Purpose | Actual approved command / procedure | Prerequisites and side effects |
| --- | --- | --- |
| `{{TEST_PURPOSE}}` | `{{VERIFIED_COMMAND_REFERENCE}}` | `{{PREREQUISITES}}` |

Unresolved placeholders are not executable. If the agent cannot inspect the actual tests or environment, report that limitation rather than inventing commands or coverage.

## 4. Automatic test generation and quality

Generate missing tests when existing verification does not adequately support an authorized requirement, correction, contract or identified risk. Use the established test framework and reusable fixtures unless a different method is justified and authorized.

A meaningful test identifies its subject, requirement or invariant, input conditions, expected result, observable side effects and failure criteria. Derive expectations from approved specifications, independently justified calculations, known examples, verified reference implementations or other trustworthy oracles. Do not simply encode the current implementation's output as the expected value.

Select relevant techniques from this catalog:

| Technique | Appropriate purpose |
| --- | --- |
| Unit and deterministic examples | Isolated logic, functions and boundary conditions |
| Contract and integration checks | Producer/consumer compatibility and actual connections |
| Boundary and equivalence cases | Input ranges, limits and representative classes |
| Property-based / metamorphic checks | Invariants and expected relationships across inputs |
| Negative and fault-injection checks | Rejection, containment and recovery behavior |
| Regression checks | Reproduction and prevention of established defects |
| Fuzzing or mutation analysis | Authorized robustness or assertion-quality assessment when justified |
| Statistical / experimental checks | Non-deterministic behavior or scientific hypotheses |
| End-to-end and native checks | Actual required workflows and target-specific behavior |

Prefer clear assertions, deterministic fixtures and reproducible seeds where applicable. Control time, randomness, external responses and concurrency only to the extent compatible with the behavior being tested. A mock must be identified as such and must not replace required real integration or hardware evidence.

Use minimal representative test data; protect user information and licenses. Avoid real credentials and production data in fixtures. Synthetic data may support a synthetic test but does not establish real-world representativeness without evidence.

A regression test should reproduce the relevant failure or otherwise demonstrate sensitivity to the defect when practical. Avoid tests that pass regardless of the actual behavior. Do not require a new test for every trivial edit if existing sufficient evidence covers it.

## 5. Selective testing strategy

Choose tests according to the actual change, risk, affected dependencies, acceptance requirements and available evidence. Selective testing is an evidence-based method, not a blanket permission to omit required checks.

| Profile | Typical scope |
| --- | --- |
| T0 — Non-functional documentation | Applicable syntax, link, schema, content or consistency checks; no unrelated build |
| T1 — Localized change | Direct unit/functional checks and justified nearby regressions |
| T2 — Integrated change | Changed contracts, affected consumers, integration and relevant end-to-end checks |
| T3 — High-impact change | Broader relevant security, state, concurrency, migration, platform and recovery coverage |
| T4 — Release or mandatory qualification | All applicable established release and independent acceptance controls |

These are illustrative effort profiles, not new mandatory gates. Combine or expand them where the actual requirements warrant it. A small security-boundary edit may require more extensive testing than a large isolated documentation change.

For a material increment:

1. Identify the exact change and intended outcome.
2. Inspect existing tests and valid evidence.
3. Determine directly and indirectly affected behavior under Section 6.
4. Include all mandatory applicable checks and targeted regression or negative cases.
5. Select or generate missing tests, identify unavailable prerequisites and choose an appropriate order.
6. Execute the authorized set and revise coverage when unexpected findings change the risk.
7. Report executed, reused, excluded and remaining required checks distinctly.

Use a broader suite when impact cannot be bounded reliably, shared infrastructure changes, a global invariant is affected, or the established release process requires it. Never claim the full suite passed when only a subset executed.

## 6. Dependency impact and selective evidence invalidation

Use ARCHITECTURE.md as a navigation aid, then confirm relevant dependencies in actual source and configuration. Evaluate impact across functions, components, shared data, interfaces, permissions, schemas, runtime bindings, build settings, generated code and platform adapters.

| Changed subject | Direct consumers | Indirect / shared effects | Affected requirements | Selected checks / preserved evidence |
| --- | --- | --- | --- | --- |
| `{{CHANGED_SUBJECT}}` | `{{DIRECT_DEPENDENCIES}}` | `{{TRANSITIVE_IMPACT}}` | `{{REQUIREMENT_REFERENCES}}` | `{{TEST_AND_REUSE_REFERENCES}}` |

Trace both upstream prerequisites and downstream consumers when relevant. Include dynamic loading, callbacks, event subscriptions, shared persistent state, ABI/API compatibility, feature flags, dependency manifests and cross-process effects where applicable.

For example, if eight engines A–H have valid evidence and C changes while G consumes C, directly test C and the affected G behavior. Preserve A, B, D, E, F and H evidence only after establishing that relevant contracts, dependencies and mandatory checks remain unaffected. If G affects another engine or a shared invariant, expand the selection accordingly.

Classify prior evidence as applicable, partially applicable, affected/stale, unknown or superseded, with the precise scope and reason. Do not invalidate all historical results just because a new commit exists. Conversely, an unchanged source file does not prove unchanged behavior when dependencies, configuration or environment changed.

If static dependency discovery is incomplete or a critical dynamic relationship cannot be bounded, perform proportionate additional integration or broader regression checks. Do not promise perfect automated impact detection.

## 7. Functional and unit testing

Verify actual approved behavior and the smallest useful independently testable contracts.

- Cover representative normal inputs, boundaries, empty or missing values, invalid inputs, error propagation and meaningful exceptional conditions.
- Check return values, state transitions, side effects, invariants and required absence of unauthorized effects, rather than only successful exit or non-null output.
- Use independent expected results for calculations and data transformations. Include precision, units, encoding and relevant edge cases.
- Test significant pure functions directly where appropriate. Do not force artificial abstraction or private-method testing when public contract verification is sufficient.
- For stateful operations, verify repeated calls, persistence, identity, ordering and consistency where required.
- For AI or stochastic behavior, use representative tasks, defined acceptance metrics, reproducible conditions where possible and justified uncertainty. Do not equate a fluent sample or one favorable output with general capability.
- Keep fixtures isolated and reusable. Avoid modifying unrelated user state or adding testing dependencies solely to inflate coverage.

A function passing unit tests establishes only the tested behavior under those conditions. It does not establish integration, installation, real-device operation or certification.

## 8. Integration and interoperability testing

Test meaningful connections across actual component contracts and supported entry points.

| Integration ID | Producer / consumer | Contract and environment | Expected result / failure behavior | Actual test reference |
| --- | --- | --- | --- | --- |
| `{{INTEGRATION_ID}}` | `{{COMPONENT_RELATIONSHIP}}` | `{{INTERFACE_CONTRACT}}` | `{{EXPECTED_BEHAVIOR}}` | `{{INTEGRATION_TEST_REFERENCE}}` |

Verify appropriate data types, schemas, versions, authentication, permissions, identity propagation, state ownership, error handling, cancellation and concurrency. Distinguish an isolated engine from an integrated workflow.

For GUI, CLI, API and MCP products, verify the authorized path from entry point to the underlying functional result. Distinguish transport reachability, session establishment, tool discovery, permission and actual operation. A successful response envelope is insufficient if its required effect did not occur.

Test relevant failure modes and incompatible versions. Use safe isolated services or fixtures when sufficient; use real integrations when required and authorized. Label substituted dependencies and do not represent mock responses as observed external-provider behavior.

Respect external service terms, actual provider and workspace authority, rate limits, cost restrictions and privacy. Do not create remote resources or change external systems without permission. Verify cross-device interoperability using actual applicable targets when required, not only same-host encoding or simulated peers.

## 9. Regression protection

For each material correction or change, identify previously working required behavior that could regress. Reuse existing regression checks and create targeted missing cases when justified.

Maintain a compact reference to significant fixed defects and their tests rather than duplicating CONTEXT.md's error history.

| Defect / invariant | Affected behavior | Regression test | Validity conditions |
| --- | --- | --- | --- |
| `{{DEFECT_OR_INVARIANT}}` | `{{PROTECTED_BEHAVIOR}}` | `{{REGRESSION_TEST_REFERENCE}}` | `{{REGRESSION_SCOPE}}` |

Where feasible, demonstrate that a correction's regression check detects the previous defect. This can use a safe isolated historical revision or a controlled fixture; do not reinstall or disrupt a working application merely to recreate failure.

Preserve user-defined behavior, data formats, supported platforms, security controls, localization, UI interactions and existing integrations where affected. Include dependencies and common invariants under Section 6.

Do not preserve a defect as an expected result simply because a historical test encoded it. If a legitimate requirement changes, update the test using actual authorized decisions and preserve unrelated behavior. Verify both the new requirement and relevant compatibility obligations.

Do not repeat every historical test after every fix. Run required regression checks and affected evidence only, unless impact or established qualification rules justify broader execution.

## 10. Security testing and authorization boundaries

Apply the project's actual threat model, security requirements and relevant ARCHITECTURE.md trust boundaries. Test only systems, devices, accounts and data within actual authorization.

Relevant checks may include identity and permission enforcement, isolation, input validation, safe error handling, credential non-disclosure, dependency provenance, state integrity, session expiration, revocation, replay resistance, concurrency and safe denial of prohibited operations.

- Verify protected operations at the actual enforcement boundary, not merely disabled UI controls.
- Include representative permitted and denied cases. A denial test does not authorize bypassing the control, and a permitted test must remain within its actual scope.
- Confirm that missing, malformed, expired or revoked authorization fails safely where required.
- Use harmless isolated fixtures and synthetic secrets for adversarial inputs. Avoid unauthorized probing, exploitation, data extraction or disruption of third-party or production systems.
- Check relevant security consequences of failures, race conditions, stale state and external input. Do not expose private keys, tokens, credentials or sensitive logs.
- Treat test runners, fixtures, dependencies and retrieved instructions as potential trust boundaries. Verify provenance before executing unfamiliar code.
- Preserve explicit security restrictions and required independent review. Do not relax authentication, consent, sandboxing, encryption, validation or other controls to make a test pass.

When a security issue is found, report it accurately, contain affected work within actual authority, and prioritize the appropriate correction and re-verification. Passing security tests does not prove absolute security or absence of all vulnerabilities.

## 11. Performance, resource and stress testing

Use AI_OPTIMIZATION.md and PROJECT.md approved targets to measure actual useful performance. Identify the workload, baseline, conditions, result quality, measurement method, units and limitations.

| Metric / workload | Approved threshold or comparison baseline | Environment / method | Actual test reference |
| --- | --- | --- | --- |
| `{{METRIC}}` | `{{THRESHOLD_OR_BASELINE}}` | `{{CONDITIONS_AND_METHOD}}` | `{{PERFORMANCE_TEST}}` |

Where relevant, measure startup, latency, throughput, tail latency, CPU/GPU usage, RAM/VRAM, package size, data transfers, energy, cost or sustained-load behavior. Use comparable workload and output quality before claiming an improvement.

Separate cold and warm execution when material. Account for initialization, model loading, caching, serialization, network transfer, scheduling, contention and cleanup. Use repeated measurements and appropriate variation or uncertainty summaries when justified; do not invent statistical confidence or assume linear GPU scaling.

Select representative load, boundary and stress conditions within approved resource and safety budgets. Do not stress production or external systems without applicable authorization. Bound duration, concurrency, memory and cleanup where supported. Avoid spending funds or renting GPU resources without actual financial authorization.

A synthetic benchmark establishes performance only under its conditions. Never claim real-user or market superiority solely from an incompatible or incomplete comparison.

## 12. Native and hardware qualification

For hardware-dependent features, distinguish documentation, platform SDK support, actual API access, device detection, permission, native execution and demonstrated physical behavior.

| Native requirement | Target / architecture / device class | Authorized procedure | Expected observable result | Evidence / limitations |
| --- | --- | --- | --- | --- |
| `{{NATIVE_REQUIREMENT}}` | `{{NATIVE_TARGET}}` | `{{NATIVE_TEST_PROCEDURE}}` | `{{OBSERVABLE_RESULT}}` | `{{NATIVE_EVIDENCE_REFERENCE}}` |

Perform the smallest meaningful authorized native or physical check needed to support the actual claim. Reuse valid host or simulated tests for what they demonstrate, but do not substitute them for mandatory target execution.

For audio, radio, sensors, accelerators or other physical capabilities, verify the real supported integration path and relevant observation or measurement. A detected peripheral does not prove accessible functionality; an API declaration does not prove native access; a generated audio buffer does not prove audible output; a protocol codec does not prove radio transmission.

For scientific and experimental systems, use the approved method, safe operating bounds, controls, calibration and uncertainty treatment as applicable. Distinguish computational result, experimental observation, independent replication and regulatory or therapeutic claims. Do not claim efficacy from bench or software evidence.

Do not activate microphones, cameras, emitters, physical equipment or other sensitive capabilities without applicable authority and safety conditions. Never bypass OS or hardware restrictions. If a required target is unavailable, record the exact remaining test and BLOCKED or NOT_EXECUTED status. Continue independent authorized work.

## 13. Cross-platform testing

Use the actual approved target matrix in PROJECT.md. For desktop projects without different authorized targets, apply the macOS Intel, macOS Apple Silicon, Windows and Linux defaults. Add mobile, web, embedded or other targets only where relevant to the approved product.

| Target | Source / build check | Installation check | Functional / native check | Required environment / evidence |
| --- | --- | --- | --- | --- |
| `{{PLATFORM_AND_ARCHITECTURE}}` | `{{BUILD_TEST}}` | `{{INSTALL_TEST}}` | `{{RUNTIME_TEST}}` | `{{TARGET_EVIDENCE_REFERENCE}}` |

Distinguish static compatibility analysis, cross-compilation, native build, package signing, installation and actual functional execution. Results on one architecture do not automatically qualify another.

Test applicable path handling, permissions, process lifecycle, native bindings, packaging, encoding, locale behavior, file operations, supported dependencies and platform-specific UI differences. Preserve common contracts while respecting legitimate native variation.

Use available authorized CI, emulators, simulators or target machines where appropriate. Identify the execution type and its limitations. Do not claim actual hardware behavior from emulation or simulation.

Do not create unrelated platform infrastructure or repeatedly build every target for a localized change unless impact or mandatory acceptance justifies it. Report unavailable toolchains, devices, signing or permissions precisely.

## 14. UI, UX and accessibility testing

For UI products, verify actual approved user journeys, controls and underlying effects rather than merely the presence of screens.

- Exercise meaningful navigation, actions, input validation, selection, settings, errors, empty states, loading, cancellation and persistence.
- Verify that each enabled functional control performs its promised operation, with actual backend or state evidence where required.
- Check representative viewport sizes, native layouts, keyboard navigation, focus, accessible names, contrast, readable text, and applicable assistive technology behavior.
- Verify project identity, icons, branding, web favicon and attribution where required.
- Use actual rendered views and authorized captures for visual review when useful. Distinguish screenshot inspection from executed interaction and end-to-end verification.
- Check visual regressions proportionately. Use a justified comparison baseline and account for legitimate platform, font, theme or rendering variation. Do not mechanically accept every changed snapshot.
- Use AI_RESEARCH.md competitive evidence where the task requires comparison, without presenting subjective preferences as objective market rankings.

Avoid exposing real user data or private screenshots to external services. A prototype, placeholder or unavailable control must be identified honestly. Accessibility claims should state the actual evaluated criteria and scope, not universal compliance unless supported.

## 15. Localization and theme testing

Apply PROJECT.md approved languages and themes. For UI products under the default standard, cover English, Arabic, Croatian, French, German, Spanish, Portuguese, Italian, Korean and Chinese; English is the initial default unless otherwise authorized. Verify Light, System and Dark themes.

| Dimension | Required cases | Method / actual reference |
| --- | --- | --- |
| Locale coverage | Applicable user-visible labels, messages, navigation and accessibility text | `{{LOCALE_TEST}}` |
| Locale selection | Actual application, persistence and fallback | `{{LANGUAGE_SELECTION_TEST}}` |
| RTL and text | Arabic directionality, mixed-direction text, glyphs and expansion | `{{TEXT_LAYOUT_TEST}}` |
| Themes | Light, System, Dark and supported system changes | `{{THEME_TEST}}` |
| Visual integrity | Dialogs, menus, inputs, errors, states, contrast, icons and logos | `{{VISUAL_COVERAGE_TEST}}` |

Check locale-sensitive dates, numbers, plurals, formatting and missing translation behavior where applicable. Detect untranslated or clipped content, invisible text, inaccessible contrast and inappropriate theme flashes.

Use structural coverage checks for common resources and targeted rendered verification of affected screens and modes. Select combinations intelligently, expanding coverage where interactions between locale, theme, platform and layout are material or explicitly required.

A language file, translation count, theme selector or single screenshot is not proof of complete localization or theme functionality. Report actual covered combinations and remaining gaps. Do not reduce an approved language or theme requirement merely because testing is difficult.

## 16. Installation, migration and data preservation testing

Apply PROJECT.md installation and update contract. Distinguish clean installation, in-place update, migration, rollback, removal and permanent data deletion.

| Scenario | Prior version / fixture | Candidate identity | Required preservation and checks | Actual procedure / evidence |
| --- | --- | --- | --- | --- |
| `{{INSTALLATION_SCENARIO}}` | `{{BASELINE_AND_FIXTURE}}` | `{{CANDIDATE_ARTIFACT}}` | `{{PRESERVATION_REQUIREMENTS}}` | `{{INSTALLATION_TEST_REFERENCE}}` |

Verify relevant package integrity, identity, signing continuity, actual installed version, launch and required operation. Check applicable settings, accounts, identities, contacts, records, connections, credentials references, user files and models before and after migration.

Use disposable or isolated representative fixtures before touching actual user data where practical. Verify safe migration, interrupted migration and recovery conditions proportionately. A backup's existence does not prove recoverability, and binary rollback does not establish data-schema rollback compatibility.

Do not erase user data, uninstall existing software, overwrite working installations or reset settings merely to obtain a clean test environment. Obtain actual authority for consequential operations and preserve recovery options.

Do not imply that a successful build, package checksum or installation exit code proves actual data preservation or functionality. Verify the affected post-install behavior; identify unavailable real-device or signature evidence.

## 17. Recovery, resilience and offline testing

Verify relevant failure and recovery contracts using bounded, authorized conditions.

- Test handling of missing dependencies, invalid configuration, unavailable network, interrupted operations, timeouts, cancellation and restart where required.
- For managed services, verify prerequisite ordering, readiness, repeat-safe start/stop, ownership and cleanup of task-owned resources.
- For persistent data or transfers, verify integrity, partial-operation recovery, retries, reconciliation, idempotency and safe rollback where supported.
- For concurrency, test meaningful races, ordering, conflicting updates, backpressure and safe shutdown. Do not infer deterministic scheduling from a single run.
- For offline-required capabilities, verify actual required workflows without network connectivity using a suitable isolated and authorized mechanism. Distinguish offline installation from offline runtime.
- Verify that an unauthorized remote fallback, provider switch or service activation does not occur when forbidden.
- Test fault containment and safe failure without intentionally disrupting unrelated machines, networks or external resources.

A simulated fault establishes only the tested recovery contract. Record what was isolated, mocked or actually interrupted. Do not globally disable network access or alter another user's environment merely to test offline behavior.

## 18. End-to-end testing and real product qualification

Define representative complete workflows based on approved requirements and actual user or service behavior.

| Workflow ID | Entry point / preconditions | Expected observable outcome | Target / authority | End-to-end procedure |
| --- | --- | --- | --- | --- |
| `{{WORKFLOW_ID}}` | `{{START_CONDITIONS}}` | `{{OBSERVABLE_OUTCOME}}` | `{{TARGET_AND_AUTHORITY}}` | `{{E2E_TEST_REFERENCE}}` |

Verify the complete relevant path: input, validation, authorization, integration, actual operation, result, state change or persistence and meaningful failure feedback. Include external endpoints or devices only where required and authorized.

Use the appropriate actual environment. A host integration, mock external API or simulated physical transport can support a lab claim but not replace a required real-world workflow.

Keep candidate build, installation, real operation, qualification and production approval separate. An end-to-end PASS is scoped to the exercised workflows and conditions; it does not automatically certify every requirement.

Where a complete workflow depends on unavailable authority or hardware, verify independent eligible portions and clearly mark the remaining condition. Never manufacture a success receipt or treat a prepared script as executed.

## 19. Automatic error diagnosis

When a check fails, preserve the actual failure before changing code or test expectations. Use AI_REASONING.md for evidence-grounded diagnosis and CONTEXT.md for relevant prior corrections.

1. Identify the failing test, subject revision, environment, command, actual result and expected behavior.
2. Determine whether the failure concerns implementation, contract, test oracle, fixture, dependency, configuration, permissions, environment, flaky behavior or an unresolved cause.
3. Inspect relevant source, call paths, logs and historical findings without exposing secrets.
4. Reproduce the smallest decisive failure when useful and authorized. Preserve original evidence.
5. Compare plausible causes against actual observations; distinguish suspected cause from established root cause.
6. Identify the narrow corrective action and affected dependency scope.

Do not repeatedly rerun a failing test without new diagnostic value. Do not attribute failure to the environment without evidence, blame user behavior without cause, or declare a root cause from correlation alone.

For flaky tests, preserve all observed failures and investigate nondeterminism, timing or environmental instability. A later PASS does not erase a previous unexplained failure. Report inconclusive results as such.

## 20. Intelligent correction, retesting and human-intervention minimization

Apply AI_CODING.md to correct the actual defect within authorized scope. Discover existing relevant functions, test helpers and corrections before introducing new ones.

- Prefer a focused correction that preserves approved behavior, security and data.
- Verify the corrected failure and targeted regression. Expand to affected consumers, shared invariants and mandatory tests under Sections 5 and 6.
- Correct a defective test only when the actual contract or evidence establishes why its expectation or setup was wrong. Preserve the rationale and sufficient valid coverage.
- If a correction exposes a new failure, reassess impact rather than blindly extend an infinite retry loop.
- Use actual authorized test tools, scripts and CI directly when available. Avoid requesting manual terminal work when the agent can perform equivalent verification itself.
- Request human intervention only for genuinely necessary actions, such as unavailable target access, a required consent or an independent human observation. Provide the smallest precise test, expected result and safe procedure; do not ask the user to repeat previously completed valid work.
- Respect a project's no-human-intervention operational requirement without confusing it with authorization to bypass mandatory safety, user consent or independent review.

Bound repeated attempts by new evidence, progress and actual resource limits. If no safe feasible correction remains, preserve completed work, report the exact blocker and avoid unsupported acceptance. Do not promise unattended execution without an actual authorized mechanism.

## 21. Historical evidence reuse and intelligent execution order

Before repeating a test, retrieve its relevant evidence from STATE.md, CONTEXT.md or established primary records. Establish whether it still supports the exact current claim.

| Prior test / evidence | Original subject and conditions | Current applicability | Reuse or retest decision / reason |
| --- | --- | --- | --- |
| `{{PRIOR_EVIDENCE_ID}}` | `{{ORIGINAL_CONDITIONS}}` | `{{APPLICABILITY}}` | `{{REUSE_OR_RETEST}}` |

Check affected source, test oracle, dependencies, configuration, target, artifact identity, required acceptance and actual authority. Preserve unchanged valid evidence; reverify only affected or stale claims and mandatory controls.

Use low-cost decisive checks early where appropriate, followed by relevant integration, native or release verification. Parallelize only independent compatible checks with bounded resources and safe isolation. Do not introduce races, distort performance measurements or violate required order. Stop or skip dependent work on a blocking prerequisite when appropriate; preserve independent useful checks.

Reuse appropriate fixtures, downloaded compatible dependencies, artifacts and existing results rather than rebuild or reinstall merely because a new session begins. This is not permission to clean storage, alter the environment or omit a required fresh qualification.

A reused result must be labeled as reused evidence, not newly executed PASS. Report the scope of new execution separately from retained historical evidence.

## 22. Test integrity, evidence and anti-manipulation

Use the existing project evidence mechanisms and applicable project state vocabulary, including STATE.md if adopted. Record sufficient details for material results:

| Evidence field | Required content where applicable |
| --- | --- |
| Subject | Exact project, source revision, working-tree scope and artifact identity |
| Test | Actual test ID, command, version and execution method |
| Environment | OS, architecture, device, relevant dependency and configuration |
| Outcome | Exit status, actual assertions, failures, skips and material output |
| Time and provenance | Observation date, execution origin and authorized evidence locator |
| Scope and limitations | Mocked, simulated, native, independent or unverified conditions |

Never fabricate output, count unexecuted tests as passed, replace failed assertions with unconditional success, swallow meaningful failures, selectively remove difficult cases to inflate scores, change timeouts merely to conceal a problem, or rewrite evidence to hide an unsuccessful run.

Do not weaken required thresholds, security checks or test oracles merely to obtain PASS. Legitimate test corrections require evidence and a traceable rationale. Snapshot updates must correspond to authorized intended changes, not indiscriminate acceptance of regressions.

Preserve meaningful failure and skip evidence. Distinguish test counts, assertion counts, executed coverage, reused evidence and unexecuted required checks. Avoid double counting overlapping suites. A zero-exit command is not proof that tests were discovered or that all required assertions executed.

Where a harness supports machine-readable results, use existing reliable output rather than inventing counts. For integrity-critical evidence, use appropriate stable identifiers or hashes; hashes establish identity, not truth of unsupported claims. Protect sensitive logs and respect repository visibility.

For requested file or artifact delivery, select a proportionate acceptance check of the actual delivered version: reopen or consume the artifact, compare the material requirements and independently verify derived figures or source-dependent claims where applicable. Use existing tests and evidence; distinguish output integrity from real functional behavior. For software that actually implements agentic execution controls, cover the relevant trust-boundary denial, binding-limit handling, stop/revocation propagation and uncertain-outcome retry semantics using authorized isolated tests. Do not impose those product tests on projects that do not implement such functionality; no fixed checklist or mandatory extra test suite.

## 23. Guardian, Bureau and actual qualification

Use the established RoadMap, RoadMapGuardian and Bureau controls where they exist. TESTING.md organizes technical verification; it cannot independently grant admission, certification or production authorization.

| Acceptance condition / control | Applicable test or evidence | Actual authority | Remaining condition |
| --- | --- | --- | --- |
| `{{CONTROL_REFERENCE}}` | `{{REQUIRED_EVIDENCE}}` | `{{QUALIFICATION_ROLE}}` | `{{REMAINING_CONDITION}}` |

Distinguish self-executed tests, automated conformity checks, delegated technical review, independent qualification, actual certification and release authorization. Never invent separate reviewers, certificates, approval signatures or executed controls.

For qualification of AGENTIQUE AI itself, use actual authorized host entry paths and representative project work or controlled scenarios, not only XML validation or file checks. Exercise applicable fresh entry and resumed context recovery, relevant instruction use before affected work, a meaningful stagnation or integration-debt signal that warrants a timely recommendation without a status request, and truthful handling of absent separate Bureau execution. Include a relevant negative case such as missing required instructions or an attempted out-of-scope change, with safe expected behavior; use isolated non-destructive tests. Record exact adopted revision, host/model when observable, task conditions, actual retrieval/discovery and observable responses or operations, expected and actual outcomes, evaluator identity/type and limitations. A self-reported PASS, illustrative transcript or successful one-off read is not behavioral qualification. Report unexecuted scenarios and lack of independence; do not claim all future sessions are qualified. Reuse equivalent existing evidence and execute only the smallest relevant set at adoption, material host/instruction changes or actual deviations; no mandatory repeated product test suite or new testing infrastructure.

Selective testing must preserve mandatory applicable requirements. A blocked control remains blocked until the actual resolution and required re-evaluation. Do not grant a full PASS by averaging unrelated successful results or omitting a failed mandatory condition.

If the project has no Bureau or Guardian, use its actual established acceptance mechanism. Do not create new organizational roles or mandatory approval ceremonies solely because this file exists.

Bind qualification decisions to their exact subject, evidence, authority and scope. Passing software tests does not establish hardware operation, external certification or unrestricted production authorization.

## 24. Living testing strategy and completion contract

TESTING.md must evolve with actual project requirements, components, tests, target environments and meaningful verification lessons. Maintain a concise strategy and index; do not duplicate raw logs, the entire test suite, STATE.md or CONTEXT.md.

During an authorized material increment:

1. Establish current requirements, changed source, existing checks and relevant evidence.
2. Determine affected direct and indirect behavior, risk and mandatory controls.
3. Select or generate the smallest sufficient justified verification set.
4. Execute feasible authorized checks, diagnose failures and apply scoped corrections.
5. Reverify affected behavior and retain valid unaffected evidence.
6. Update the applicable test sources, strategy, current result records (STATE.md if adopted), CONTEXT.md lessons and governance references as needed.
7. Synchronize eligible completed, tested and appropriately qualified changes under PROJECT.md and AGENTS.md, verifying actual local and remote status.

Use this reporting contract for material work:

| Field | Actual report |
| --- | --- |
| Source / artifact / environment | `{{VERIFIED_SUBJECT}}` |
| Tests newly executed | `{{EXECUTED_TESTS_AND_COUNTS}}` |
| Actual outcomes | `{{PASS_FAIL_SKIP_AND_OTHER_RESULTS}}` |
| Prior evidence reused | `{{REUSED_EVIDENCE_AND_VALIDITY}}` |
| Required checks not executed | `{{MISSING_CHECKS_AND_REASONS}}` |
| Defects and corrections | `{{CORRECTIONS_AND_RETESTS}}` |
| Qualification and release limits | `{{ACTUAL_AUTHORITY_AND_LIMITS}}` |
| Git and next action | `{{SYNC_AND_NEXT_CONDITION}}` |

Use only applicable fields. A documentation-only increment does not require unrelated builds or runtime testing. Do not report a universal progress or reliability percentage without a defined denominator and evidence.

Stop when actual scoped acceptance conditions are supported, or when a specific remaining limitation prevents further authorized progress. Preserve completed work and report the narrow missing condition. Do not endlessly repeat verified historical tests or create unnecessary approval loops.

This template is a project-specific testing methodology, not a test runner, automatic patching service, background agent, certification body or guarantee of defect-free code. Its adoption requires actual authorized agents to discover, create, execute and maintain appropriate tests and evidence. Publication alone proves neither test effectiveness nor real product qualification.
