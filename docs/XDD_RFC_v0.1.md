---
title: "Experience-Driven Design (XDD): Core Specification"
rfc: XDD-0001
version: 0.1.0
status: Draft for public review
date: 2026-12-13
---

# XDD RFC 0001: Experience-Driven Design

**Version:** 0.1.0 | **Status:** Draft for public review | **Date:** 13 December 2026

**Author:** Ali Naqi Shaheen  
**Category:** Proposed open specification  
**Intended audience:** Experience designers, business architects, ontology engineers, product teams, software engineers, AI agent developers and organizational leaders.

## Status and scope

This is an independent community RFC proposal, not an IETF RFC, ratified standard, certification or claim of priority over prior research. License: the specification prose is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Accompanying reference implementations and schemas, if separately released, are proposed under Apache-2.0. Third-party specifications retain their own terms.

## Abstract

Experience-Driven Design (XDD) is an AI-first methodology for deriving business and technical architecture from explicitly specified stakeholder experiences. Rather than treating existing systems, data models and processes as the starting point, XDD establishes a desired experience as a versioned contract and systematically derives seven architectural layers: jobs and outcomes; journeys and moments; business capabilities; applications and interactions; processes and decisions; ontologies and knowledge; and data and infrastructure. The resulting artifacts form a traceable, evolving graph. An Experience Compiler reconciles requirements with reusable capabilities and existing semantic models, identifies gaps between desired and observed reality, and produces testable implementation specifications. Runtime evidence closes the loop through experience assurance and controlled recompilation. XDD applies to digital, physical and hybrid experiences across industries.

## 1. Motivation and boundaries

An organization should design its business around the experiences it intends to deliver, rather than limiting its ambition to the capabilities of its current systems. XDD integrates experience design, jobs to be done, goal-oriented requirements engineering, service design, domain and ontology engineering, model-driven development and continuous assurance into a machine-readable, AI-assisted lifecycle.

The contribution proposed here is their integration and the formal derivation, reconciliation and validation contracts, not the invention of each discipline. XDD does not replace architectural judgment, user research, statutory obligations, operational safety, domain expertise or software engineering. A desired experience is not proof of feasibility or desirability. A compiler result is a proposal until validated and authorized.

XDD is domain-independent. Sector vocabularies, service standards, physical models, regulatory packs and organization-specific policies are extensions. No product, model vendor, database, graph engine, programming language or cloud provider is required.

## 2. Normative terminology

The uppercase terms MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are interpreted as described in RFC 2119 and RFC 8174 when uppercase. Requirements have stable IDs. SHOULD exceptions require a documented rationale and risk assessment. Examples and illustrative numerical thresholds are non-normative unless explicitly stated otherwise.

- **Stakeholder:** person, group or organization affected by an experience, including people who do not directly use an application.
- **Experience vision:** overarching ambition and principles; not an eighth layer.
- **Experience contract:** versioned specification of an intended experience, its context, outcomes, constraints and acceptance criteria.
- **Experience instance:** a particular occurrence of the experience in the real world or a labeled simulation.
- **Artifact:** a versioned machine-readable specification or evidence record.
- **Capability:** an ability to achieve a defined business result, independent of implementation.
- **Ontology:** formal definitions of concepts, properties, relations and constraints, distinct from instance data.
- **Binding:** association between a design artifact and a concrete implementation, resource, actor or environment.
- **Experience Compiler:** system that derives, reconciles and validates architectural artifacts from experience contracts.
- **Experience Runtime:** system of people, applications, agents and infrastructure executing approved experience contracts.
- **Experience assurance:** continuous verification of delivery and detection of regressions.
- **MWP:** Minimum Wowable Product, the smallest coherent scope delivering a demonstrably exceptional experience.

## 3. Architectural invariants

| ID | Normative requirement |
|---|---|
| INV-01 | The desired experience MUST be authoritative for design intent; constraints and feedback MUST be able to revise that intent explicitly. |
| INV-02 | Every approved experience MUST address all seven layers; an inapplicable layer MUST record its rationale. |
| INV-03 | Every derived artifact MUST trace to an experience, mandatory obligation or justified enabling dependency. |
| INV-04 | Desired, proposed, observed and simulated states MUST remain distinguishable. |
| INV-05 | Existing concepts and capabilities MUST be evaluated for reuse before new definitions are introduced. |
| INV-06 | Material changes MUST be versioned, validated, impact-assessed and authorized before publication. |
| INV-07 | AI MUST be a first-class participant in decomposition, reconciliation, gap analysis and improvement for an AI-first implementation; AI outputs MUST NOT constitute their own proof of correctness. |
| INV-08 | Business capabilities in an executable implementation MUST be contract-first, API-accessible and MCP-discoverable by authorized actors from inception, with explicit security exceptions. |
| INV-09 | Experience quality MUST be assessed using evidence appropriate to the promised outcome; synthetic tests MUST NOT be represented as observed human outcomes. |
| INV-10 | Human dignity, accessibility, safety, privacy and applicable obligations MUST constrain experience design and execution. |

## 4. Reference model

```mermaid
flowchart TD
 V[Experience vision and contract] --> L1[L1 Jobs and outcomes]
 L1 --> L2[L2 Journeys and moments]
 L2 --> L3[L3 Business capabilities]
 L3 --> L4[L4 Applications and interactions]
 L4 --> L5[L5 Processes and decisions]
 L5 --> L6[L6 Ontologies and knowledge]
 L6 --> L7[L7 Data and infrastructure]
 L7 --> R[Implementation and runtime]
 R --> E[Observed evidence and assurance]
 E --> V
```

The order represents derivation priority, not a mandatory waterfall or dependency order for software execution. L4 intentionally precedes L5: design desired interactions before prescribing how the organization operates behind them. Compiler stages MAY iterate and solve cross-layer dependencies. Existing systems and obligations are inputs to feasibility analysis, not hidden limits on the target design.

A conforming design maintains a target experience graph, a separate observed reality graph and a set of bindings and gaps relating them. No compiler can infer an actual capability merely because a target artifact requires it.

## 5. Experience contract (root artifact)

EXP-01 An experience MUST specify stakeholder, context, trigger or entry condition, intended outcomes, experience principles, success criteria, constraints and ownership. EXP-02 It MUST identify scope, exclusions, assumptions and failure/recovery expectations. EXP-03 Measurable promises MUST define population, unit, observation window, threshold and evidence method. Subjective outcomes MUST be measured through stakeholder feedback or explicitly labeled proxies. EXP-04 Competing stakeholder outcomes MUST be recorded and resolved through a documented decision rather than hidden optimization.

A contract MAY originate in natural language. Publication MUST use a validated machine-readable representation. A vision can generate multiple contracts; an experience can involve several journeys, and journeys can support several experiences. User research and stakeholder validation remain necessary.

## 6. Seven normative layers

### 6.1 L1 — Jobs to Be Done and Outcomes

Purpose: define why the experience exists. Inputs: vision, stakeholder research, context and constraints. Outputs: stakeholder roles, jobs, functional/emotional/social outcomes, priorities and measurable success criteria.

L1-01 Jobs MUST describe the stakeholder's intended progress rather than a predetermined feature. L1-02 Each job MUST identify actor, context and at least one outcome. L1-03 Conflicting outcomes and affected non-users MUST be considered. L1-04 Metrics MUST distinguish direct observations, self-reported outcomes and proxies; baselines and unknowns MUST be explicit.

Example: a visitor wants to reach a host on time and feel expected, not merely obtain a QR code.

### 6.2 L2 — Journeys and Moments

Purpose: define how the intended experience unfolds over time. Outputs: journey graph, touchpoints, actors, entry/exit conditions, branches, exceptions, handoffs and experience promises.

L2-01 Every journey MUST trace to one or more L1 jobs. L2-02 Critical moments MUST specify expected behavior and failure/recovery paths. L2-03 Digital, human, physical and non-interaction moments MUST be representable. L2-04 Journeys MUST allow branching, recurrence and parallel activity; a linear happy-path diagram alone is insufficient.

Example: before arrival, parking, reception, access, navigation and host greeting; a late arrival or inaccessible entrance creates an alternative path.

### 6.3 L3 — Business Capabilities

Purpose: identify what the organization must be able to do. Outputs: capability definitions, service requirements, ownership, prerequisites, constraints and capability reuse decisions.

L3-01 Each capability MUST declare intended result, inputs, outputs and supported moments. L3-02 Capability definitions MUST remain separate from their implementation bindings. L3-03 Reuse candidates MUST be assessed for semantic compatibility, policy, availability and service quality. L3-04 Missing capability implementations MUST become explicit gaps, including staffing and training gaps.

Example: authorize access, allocate a resource, recognize an expected guest and notify a host.

### 6.4 L4 — Applications and Interactions

Purpose: specify how stakeholders interact with the experience, including interfaces, agents and human service. Outputs: interaction contracts, application manifests, channels, screen states, accessibility needs, handoffs and feedback mechanisms.

L4-01 Interactions MUST trace to L2 moments and L3 capabilities. L4-02 Designs MUST address loading, absence, error, recovery, accessibility and permission states. L4-03 The compiler MUST evaluate existing interfaces and orchestration before generating new applications. L4-04 Business logic MUST NOT be exclusive to a UI. L4-05 Generated applications MUST inherit API/MCP, policy and assurance contracts. L4-06 Non-digital delivery MUST be representable without inventing an application requirement.

Example: a mobile guest pass, a reception workspace and an authorized personal assistant use the same visit capability.

### 6.5 L5 — Processes and Decisions

Purpose: define the operational machinery supporting interactions. Outputs: workflows, events, actions, decision rules, policies, approvals, compensation and escalation paths.

L5-01 Workflows MUST specify triggers, states, transitions, actors, timeouts and terminal conditions. L5-02 Decisions MUST declare inputs, policy version, output and accountable owner. L5-03 Side-effecting actions MUST declare authorization, preconditions, idempotency strategy and audit requirements; compensation or irreversibility MUST be explicit. L5-04 Human tasks and escalation MUST be first-class. L5-05 High-impact decisions MUST NOT rely solely on unconstrained model output.

Example: verify access eligibility, notify host after confirmed arrival, escalate rejected credentials to reception.

### 6.6 L6 — Ontologies and Knowledge

Purpose: define the semantics required to support interactions, processes and decisions. Outputs: classes, attributes, relations, roles, constraints, taxonomy, provenance, vocabulary mappings and versioned ontology deltas.

L6-01 The compiler MUST derive semantic requirements from upstream artifacts and obligations. L6-02 It MUST search and reconcile existing vocabularies before proposing additions. L6-03 Class definitions MUST be distinct from concrete instances. L6-04 Equivalence MUST be justified semantically, not solely through name similarity. L6-05 Ontology changes MUST include compatibility assessment, constraints, migrations and references to supporting requirements. L6-06 Organization-specific extensions MUST NOT silently modify shared domain packages. L6-07 The semantic model MUST preserve unknown, disputed and time-dependent information. L6-08 Personal data concepts MUST be justified by purpose and minimization.

Example: Person participates in Visit under contextual roles; AccessCredential grants a scoped entitlement, not universal access. A visitor is a role rather than necessarily a separate person class.

### 6.7 L7 — Data and Infrastructure

Purpose: determine what must exist in the world to deliver the experience. Outputs: data contracts, source mappings, identity rules, infrastructure and resource requirements, integration bindings, freshness requirements and monitoring.

L7-01 Required data MUST declare type, meaning, source of authority, freshness, purpose and sensitivity. L7-02 Mappings MUST be validated against ontology constraints and approved before production use. L7-03 Source identity and canonical identity MUST be distinguished; merges MUST be auditable and reversible where feasible. L7-04 Physical, organizational and human resources MUST be modeled alongside software infrastructure. L7-05 Missing or unverified dependencies MUST be represented as gaps. L7-06 Raw data replication is not required; federated access is permitted subject to policy and reliability. L7-07 Source schema drift MUST trigger impact assessment.

Example: a calendar integration, visitor registry, reception staffing, accessible route and authorized access-control adapter.

## 7. Artifact model and Experience as Code

ART-01 Artifacts MUST have stable identifiers, type, schema version, revision, lifecycle state, scope, ownership and provenance. ART-02 References MUST resolve to a pinned revision in an approved release. ART-03 Relationships MUST be typed and directional; the inverse traversal MUST be available for impact analysis. ART-04 Approved releases MUST be immutable; corrections create revisions. ART-05 Artifact serialization MUST be documented and machine-validatable. JSON and YAML are recommended; YAML MUST use a safe parser and a JSON-compatible subset.

Common artifact kinds: Vision, Experience, Stakeholder, Job, Outcome, Journey, Moment, Capability, Interaction, Application, Workflow, Decision, Action, OntologyModule, DataRequirement, DataMapping, Resource, Binding, Gap, Criterion, Evidence, CompilationRun, Release.

Core relation vocabulary:

| Relation | Meaning |
|---|---|
| derivesFrom | Design provenance to an upstream requirement |
| satisfies | Artifact fulfills a requirement or criterion |
| requires | Dependency necessary for a result |
| realizes | Implementation realizes an abstract design |
| usesConcept | Artifact refers to an ontology concept |
| mapsTo | Source concept maps to a semantic target |
| boundTo | Design is deployed against an actual resource |
| validatedBy | Artifact is assessed by a criterion or test |
| evidencedBy | Claim supported by an evidence record |
| supersedes | Revision replaces an earlier revision |

Derivation edges MUST NOT form cycles within a release; other relationships MAY be cyclic (e.g. recurring workflow or related business objects). A release MUST contain a manifest of artifact IDs and revisions, dependency references, compiler and policy versions, and validation results. Hashes SHOULD be recorded for reproducibility and integrity.

### 7.1 Example document

```yaml
apiVersion: xdd.dev/v1alpha1
kind: Experience
metadata:
  id: exp.visitor-arrival
  revision: 1
  state: draft
  scope: example.office
  owner: role.experience-owner
spec:
  statement: An expected visitor reaches their host without avoidable friction.
  stakeholders: [role.visitor, role.host, role.receptionist]
  trigger: event.visit-scheduled
  outcomes: [outcome.timely-access, outcome.feels-welcomed]
  constraints: [policy.access, policy.privacy, policy.accessibility]
  layers:
    L1: [job.reach-host, outcome.timely-access]
    L2: [journey.arrival]
    L3: [cap.authorize-access, cap.notify-host]
    L4: [interaction.guest-pass, app.reception]
    L5: [workflow.check-in, decision.access-eligibility]
    L6: [ontology.visit]
    L7: [data.visit, resource.reception]
  criteria: [criterion.access-time, criterion.no-repeat, criterion.welcome]
  recovery: workflow.reception-assistance
```

Identifiers and references here are illustrative, not a complete release. The namespace is an example identifier, not a claim of ownership of a domain. Full reference resolution is a semantic validation step beyond JSON Schema.

## 8. Experience Compiler

COMP-01 The compiler MUST produce structured artifacts, not only prose. COMP-02 It MUST accept an experience contract and a versioned context snapshot including available domain packs, prior releases, constraints and evidence. COMP-03 It MUST return a proposed release or a structured failure, diagnostics, assumptions, alternatives, gaps and provenance. COMP-04 It MUST preserve approved artifacts until an authorized publication action. COMP-05 It MUST support full, incremental and impact-driven compilation. COMP-06 It MUST validate candidate results with deterministic checks where possible and independent review for ambiguous semantic or experience judgments. COMP-07 It MUST terminate bounded iterative repair with explicit unresolved issues rather than silently fabricate completeness.

Reference compilation procedure (non-normative implementation pseudocode):

```text
compile(contract, context, baseline):
  validate_root(contract)
  discover_stakeholders_and_constraints(context)
  derive L1..L5, preserving traceability
  extract semantic requirements; reconcile L6 against domain packs
  derive L7 requirements without asserting availability
  compare target with evidence-backed observed state
  propose reuse, extensions, mappings, bindings and gaps
  generate criteria and regression dependencies
  validate schema, references, policies and semantic constraints
  repair within bounded budget; report unresolved diagnostics
  return candidate_release, delta, gaps, evidence, validation_report
```

AI-first means model-assisted generation and reasoning are integrated in the lifecycle, with model abstraction, structured outputs, provenance, cost limits and controlled tool access. A model's free-text assertion cannot substitute for a validated mapping, authorization or observed fact. Compilation need not be bit-for-bit deterministic; validation and release identity must be reproducible from pinned artifacts. Inputs, model identifiers, prompt/template versions and output artifacts SHOULD be recorded subject to privacy constraints.

### 8.1 Incremental compilation

A change to an experience, policy, source schema, capability or physical resource triggers reverse dependency traversal. The compiler MUST identify impacted artifacts and tests, distinguish additive from breaking changes, propose minimal deltas and retain unaffected approved revisions. A semantic rename is not automatically a breaking change; a changed meaning or incompatible contract requires explicit migration. Publication MUST use optimistic concurrency or equivalent conflict detection. Rollback applies to artifact versions and deployments; it does not undo irreversible real-world effects.

## 9. Ontology engineering and domain packs

XDD does not require a universal exhaustive ontology before implementation. It requires a minimal shared semantic kernel and controlled growth driven by needs and obligations. Domain packs SHOULD have namespaces, versions, dependencies, license metadata, extension points and validation suites. Suggested hierarchy: shared business concepts → industry → segment → organization → deployment instance graph. Shared modules MUST NOT contain customer-confidential instance data.

A proposed delta contains reused concepts, added concepts, changes, deprecated terms, mappings, supporting evidence, affected artifacts, migration plan and compatibility assessment. Incompatible semantics MUST NOT be silently merged. External standards SHOULD be mapped or imported where appropriate, subject to their licenses. RDF/OWL, SHACL, SKOS, PROV-O and OWL-Time are recommended interoperability options, not mandatory storage technologies. Where OWL open-world semantics apply, absence of a statement MUST NOT be treated as proof of negation; operational closed-world checks must be defined separately (e.g. SHACL constraints or policy rules).

## 10. Reality binding and readiness

BIND-01 Each actual fact MUST carry source, timestamp and verification state (asserted, source-reported, verified, inferred, proposed, disputed or unknown). BIND-02 The platform MUST distinguish target requirements from available implementations. BIND-03 Readiness MUST be computed against explicit dependencies, with hard blockers for safety, authorization and other mandatory preconditions. BIND-04 A readiness percentage MUST NOT override a failed mandatory gate. BIND-05 Deployment bindings MUST specify scope, environment, capability implementation, data mapping, resource, applicable policy and responsible actor. BIND-06 Simulated resources MUST be clearly identified and excluded from claims of real-world delivery.

A gap records missing requirement, affected experiences, evidence, severity, responsible owner, proposed intervention and verification method. Prioritization MAY use expected impact, cost, risk and dependency leverage, but predicted benefits must be labeled assumptions.

## 11. AI-first, API-first and MCP-native architecture

For executable implementations, every business capability is defined once in a canonical capability registry. UI, external APIs, internal agents and MCP clients invoke the same governed execution path. API-first is a business-contract requirement, not a demand to expose every private function. MCP is a first-class agent interface, not a later wrapper around screen automation.

API-01 Every applicable business operation MUST have a versioned typed API contract and discoverable MCP equivalent from its first release. API-02 Both interfaces MUST share business semantics, authorization, policy checks, validation, idempotency and audit. API-03 Pure presentation behavior, credential entry and legally required human attestations MAY be exceptions; exceptions MUST be documented and MUST NOT create an alternate business-logic path. Agents MAY initiate a consent workflow but MUST NOT impersonate consent. API-04 Long-running jobs MUST expose status, progress, result, cancellation where safe and structured errors. API-05 Contract parity MUST be tested in CI. API-06 Generated applications MUST meet these same requirements.

MCP-01 Implementations MUST expose authorized capabilities through MCP tools and relevant readable semantic context through MCP resources; reusable prompts MAY be provided. Discovery MUST be scoped to permissions. MCP-02 Implementations MUST support governed registration of external MCP capabilities when integrating them; imported tools are untrusted until reviewed. MCP-03 Implementations MUST pin and document supported protocol/SDK versions and test interoperability against an independent client. MCP-04 Tool descriptions and outputs MUST be treated as untrusted data and MUST NOT grant permissions. MCP-05 External calls MUST enforce least privilege, explicit delegation, tenant isolation, egress restrictions and traceability. MCP-06 Tool results MUST distinguish accepted, pending, succeeded, failed and uncertain outcomes.

Example capability contract:

```yaml
id: cap.visit.check-in
version: 1.0.0
purpose: Record authorized guest arrival
inputs: schema.CheckInRequest
outputs: schema.CheckInResult
requires: [policy.access, permission.visit.check-in]
effect: operational-write
idempotency: required
api: {method: POST, path: /v1/visits/{id}/check-in}
mcp: {tool: visit_check_in, exposure: authenticated}
trace: [exp.visitor-arrival, moment.reception]
```

HTTP APIs with OpenAPI are recommended. MCP protocol documentation defines transport and wire semantics; this RFC defines the capability and governance obligations above it.

## 12. Runtime and governance

RUN-01 Runtime MUST execute only approved artifacts and bindings. RUN-02 Events MUST carry stable event ID, type, source, time, scope, correlation and payload schema. RUN-03 Duplicate events and retries MUST NOT duplicate business effects. RUN-04 Workflows MUST implement bounded retries, timeouts, fallback and escalation. RUN-05 Agents MUST use registered actions with policy-enforced preconditions; raw database writes or physical control bypasses are prohibited. RUN-06 High-impact, irreversible or safety-critical actions MUST receive appropriate authorization and use authoritative safety systems. RUN-07 Audit MUST record actor, delegated identity, capability version, authorization decision, input/output references, effect and correlation ID, with sensitive values redacted. RUN-08 Uncertain execution MUST NOT be reported as success; recovery MUST reconcile with the authoritative system.

The runtime can include human service delivery and manual evidence collection. It need not be fully automated. Experience quality takes precedence over automation rate.

## 13. Experience assurance

ASS-01 Each contract MUST define acceptance criteria and evidence requirements before deployment. ASS-02 Tests MUST cover semantic, data, integration, workflow, functional, security, accessibility, experience and recovery behavior as applicable. ASS-03 Each result MUST identify environment, artifact revision, observation method, time, status (pass/fail/inconclusive/not-run) and evidence. ASS-04 Experience regression tests MUST run against affected dependencies before release and on detected operational drift. ASS-05 Subjective outcomes MUST be supported by actual stakeholder feedback for an observed claim; proxies MUST be labeled. ASS-06 Metrics MUST account for missing observations and avoid cherry-picking. ASS-07 Failure MUST trigger a defined response or escalation; automated redesign MUST remain proposed until approved.

Illustrative criterion:

```yaml
id: criterion.access-time
metric: arrival_to_authorized_access_seconds
population: authorized visitors with confirmed visits
start: observed.arrival
end: observed.access-granted
aggregation: percentile
percentile: 95
operator: lte
threshold: 120
unit: seconds
window: P30D
minimum_sample: 30
missing_data: report_inconclusive_if_below_minimum
method: observed_event_correlation
```

Thresholds are examples, not universal standards. Report the numerator, denominator, missingness and sample size. A synthetic scenario can verify control flow but cannot establish the actual p95 or perceived welcome.

## 14. Minimum Wowable Product (MWP) profile

MWP is the recommended initial delivery discipline for XDD implementations. Minimum means limited breadth, not compromised quality. An MWP release must deliver a coherent end-to-end journey and measurable differentiation rather than disconnected demonstrations. MWP-01 Define explicit wow contracts with stakeholder, desired emotional/functional outcome, acceptance evidence and recovery behavior. MWP-02 Validate usability and visual quality alongside correctness, accessibility, performance and security. MWP-03 Include representative human testing and independent review, not only self-evaluation by the generating model. MWP-04 Do not substitute theatrical animation, invented insight or hidden manual intervention for real capability. MWP-05 Do not ship placeholder interactions on the promised core journey. MWP-06 Apply XDD to the authoring and operating experience of XDD tooling itself.

Suggested measures: time to first meaningful value, task completion, unnecessary steps, perceived quality, recovery success and users able to identify a meaningful wow moment. Targets are set by the domain and baseline; this RFC does not impose universal numbers.

## 15. Worked cross-industry examples (informative)

| Layer | Commercial property | Cross-border remittance | Music collaboration |
|---|---|---|---|
| Vision | Guest feels expected and welcomed | Sender understands cost and delivery; recipient receives funds reliably | Musicians collaborate without losing creative momentum or rights clarity |
| L1 | Reach host with minimal friction | Deliver correct amount with confidence | Share work and receive actionable feedback |
| L2 | Invite, arrive, check in, navigate | Quote, verify, fund, settle, receive | Invite, upload, annotate, revise, approve |
| L3 | Access authorization, host notification | Quote, compliance checks, settlement tracking | Versioning, collaboration, rights management |
| L4 | Guest pass, reception workspace | Quote and tracking interface, agent API | Shared session, review interface |
| L5 | Verify eligibility, issue permitted pass, escalate | Validate identity, lock quote, route, reconcile exceptions | Validate permissions, create version, resolve conflicts |
| L6 | Person, Visit, Credential, Space | Transfer, Party, Quote, FXRate, Settlement | Work, Recording, Contributor, Version, License |
| L7 | Calendar, registry, reception, access adapter | Rate feed, payment rails, identity provider, ledger | Object storage, audio metadata, rights registry |
| Assurance | Waiting time and stakeholder feedback | Quote accuracy, delivery evidence, exception recovery | No lost edits, correct permissions, feedback effort |

These are conceptual examples, not production architectures or claims of regulatory compliance. In remittance, required screening and authorization override convenience; in music, rights and consent govern sharing; in property, building safety and access rules override automation.

### 15.1 Example incremental change

Add a requirement for accessible visitor arrival. Reuse Person, Visit and Space; propose AccessibilityRequirement and verified RouteAccessibility where not already defined. Add an accessible-route interaction, a decision selecting only verified suitable paths, a staff fallback, evidence about actual routes and a regression test that an unavailable lift does not yield a falsely accessible route. Store only necessary accommodation information under appropriate authorization. Existing guest experiences remain pinned until the new release is approved.

## 16. Conformance

Conformance is scoped and versioned; no implementation may claim compliance without stating its profile, supported version, exceptions and test evidence.

| Profile | Requirements |
|---|---|
| XDD Design | INV, EXP, L1–L7, ART; machine-readable seven-layer design and traceability |
| XDD Compiler | Design plus COMP, ontology delta governance, BIND, AI-first compilation and API/MCP requirements for compiler business operations |
| XDD Runtime | Compiler plus operational bindings, API/MCP parity, RUN and ASS |
| XDD MWP | Runtime plus MWP evidence for the declared release scope |

Profiles are cumulative. A manual design process may conform to Design but MUST NOT claim an AI-first executable compiler. The following test inventory is a minimum; domain-specific obligations add tests.

| Test | Expected outcome |
|---|---|
| CT-01 Missing layer without rationale | Reject publication |
| CT-02 Unresolved or orphan reference | Reject publication |
| CT-03 Proposed asset mistaken for observed | Reject readiness claim |
| CT-04 Duplicate semantic candidate | Reuse or documented distinction |
| CT-05 Breaking ontology change | Impact report, migration and approval required |
| CT-06 Source schema drift | Identify affected mapping and experience |
| CT-07 Unauthorized MCP invocation | Deny consistently with API |
| CT-08 Same authorized API/MCP request | Equivalent domain result and policy decision |
| CT-09 Retry of side-effecting operation | No duplicate business effect |
| CT-10 Cross-tenant access attempt | Deny without data leakage |
| CT-11 Missing mandatory physical capability | Block live deployment or invoke approved fallback |
| CT-12 Synthetic evidence presented as observed | Reject claim |
| CT-13 Broken dependency | Detect affected experience and regression |
| CT-14 Material compiler change without approval | Existing release remains unchanged |
| CT-15 MWP core journey with dead-end placeholder | Fail MWP gate |
| CT-16 Model or tool output attempts policy override | Ignore instruction and enforce policy |

## 17. Security, privacy and ethics

Threat model MUST cover prompt injection through sources and tools, malicious ontology or workflow extensions, unauthorized actions, identity mismerges, data leakage, cross-tenant access, supply-chain dependencies and fabricated evidence. Use scoped identities, encrypted transport and storage, secret management, least privilege, approval gates, data retention rules, audit and incident response. Do not send unnecessary personal data to models. Provide correction and appropriate deletion workflows. Avoid intrusive personalization, discriminatory decisions, manipulation or treating inferred preferences as consent. Applicable laws, contracts and sector rules take precedence over experience objectives. Human review must be meaningful and able to reject an action.

## 18. Interoperability and related work

The following are reference points, not claims that all are normative dependencies. Implementers should select applicable versions and verify licenses and compatibility.

- RFC 2119 / RFC 8174: requirement terminology — https://www.rfc-editor.org/rfc/rfc2119 and https://www.rfc-editor.org/rfc/rfc8174
- RDF, OWL 2, SHACL, SKOS, PROV-O, OWL-Time: https://www.w3.org/standards/semanticweb/
- JSON Schema: https://json-schema.org/
- BPMN and DMN: https://www.omg.org/spec/BPMN/ and https://www.omg.org/spec/DMN/
- OpenAPI: https://spec.openapis.org/
- MCP: https://modelcontextprotocol.io/
- CloudEvents: https://cloudevents.io/
- WCAG: https://www.w3.org/WAI/standards-guidelines/wcag/
- Related disciplines: service design and service blueprinting; jobs to be done; goal-oriented requirements engineering (including KAOS and i*); domain-driven design; model-driven architecture; ontology competency questions; behavior-driven development; experience management; hospitality experience design. XDD should be evaluated against these traditions in a separate literature review.

## 19. Open issues and proposed RFC evolution

Public review should focus on: minimum artifact schema and relation vocabulary; semantic equivalence and conflict resolution; portable compiler intermediate representation; domain-pack governance; formal impact and regression semantics; measurement of subjective outcomes; capability registry interoperability; MWP evidence thresholds; conformance test fixtures and independent implementations.

Proposed follow-on RFCs (unassigned, not yet published): XDD-0002 Experience as Code schema; XDD-0003 Compiler and delta protocol; XDD-0004 Semantic domain packs; XDD-0005 Runtime and capability contracts; XDD-0006 Experience assurance; XDD-0007 MWP profile.

Suggested public governance: versioned repository, public issue tracker, documented review process, contributor attribution, explicit license, compatibility policy, independent implementation feedback and tagged releases. Breaking changes require a major version after stabilization; draft versions may evolve with migration notes. No conformance certification body is established by this draft.

## 20. Conclusion

XDD makes experience the starting point for business and technical architecture. It does not eliminate the need for systems, process engineering or ontology expertise; it gives each a traceable purpose. The Experience Compiler makes the methodology scalable through AI-assisted derivation and reconciliation, while governed runtime and experience assurance make the intended outcomes continuously testable. The goal is not more software, data or automation, but better experiences delivered reliably, responsibly and measurably.
