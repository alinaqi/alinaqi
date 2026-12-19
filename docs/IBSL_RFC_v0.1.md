# Intent-Based System Language (IBSL)
## RFC-0001: Core primitives and three-stage compilation
Version 0.1.0 | Discussion draft | 19 December 2026

**Status:** Proposed design, not an implemented language or a validated formal calculus. Terminology and syntax are provisional. MUST, SHOULD and MAY express intended normative requirements.

## 1. Purpose

IBSL is a proposed sixth-generation programming language for domain experts. Its unit of programming is a complete system, not a program. Humans author persistent natural-language intent; machines elaborate it into typed, analyzable models, executable blueprints and operational systems. Intent is the source of authority throughout the lifecycle.

Three stages:
- A: intent programming and semantic elaboration.
- B: blueprint compilation, executable reference semantics, formal analysis and prototyping.
- C: production system compilation, implementation assurance and deployment.

AI powers authoring, research, interpretation, design, synthesis, verification assistance, operations and the deployed system's interactions and bounded agentic capabilities. Deterministic or formally verified mechanisms enforce hard guarantees. Neither the LLM nor its confidence is the final trust root.

Non-goals: invent a conventional imperative syntax; guarantee that every arbitrary natural-language statement is decidable; guarantee all possible correctness properties; require one implementation stack; treat a production mockup as proof; generate hidden intent or permit production code to become a competing source of authority.

## 2. Source semantics

An intent repository MUST preserve authored natural language, stable declaration IDs, versioned imports, approved interpretations, unresolved questions, provenance, normative force, assurance requirements and explicit changes. Source text MAY use optional headings or annotations for ergonomics; fixed prose templates are not required. A reproducible semantic lock MUST bind the accepted typed model to source revisions, imported definitions, interpretation decisions and applicable tool/model versions. Re-interpretation of accepted source MUST be an explicit semantic change, not an invisible rebuild.

A declaration's common envelope contains:
- stable ID, kind, name, namespace, version, source span and scope;
- authored text, approved semantic representation, authority and provenance;
- referenced declarations and dependencies;
- normative force: mandatory, preferred, permitted, prohibited, descriptive, assumed, or unresolved;
- applicability (actors, contexts, environments, effective times);
- assurances and associated evidence obligations, if any;
- lifecycle status: draft, accepted, superseded or retired.

Acceptance of an interpretation does not establish the truth of its assumptions. Research artifacts are evidence, not automatically instructions. Only authorized decisions establish or revise mandatory intent.

## 3. Primitive catalog (normative proposal)

The following 16 declarations form the initial author-facing semantic vocabulary. They are candidate core primitives, not an assertion of mathematically minimal orthogonality. Their semantics are defined in terms of typed entities, predicates, transition relations, constraints and composition. Examples are illustrations, not a mandatory grammar. A primitive is a declaration kind; a single paragraph may elaborate into several declarations.

| ID | Primitive | Required semantic content | Verification / static checks | Example |
|---|---|---|---|---|
| P01 | Domain | namespace, vocabulary imports, scope, domain assumptions | term identity, consistent units, bounded contexts, resolved imports | Retail banking |
| P02 | Concept | typed meaning, attributes or value space, constraints; identity semantics if entity | type consistency, dimensional/unit consistency, identity and cardinality | Money is an amount and currency |
| P03 | Relationship | typed endpoints, direction, cardinality, optional temporal scope | endpoint existence, cardinality and relation compatibility | Customer owns Account |
| P04 | Actor | identity or role, capabilities, trust boundary | permission closure, actor binding and separation of duties | Reviewer is a different person from requester |
| P05 | Outcome | stakeholder, observable desired condition, priority, success criteria | measurable predicate or approved evaluation procedure; feasibility | Claims receive a review decision within two working days |
| P06 | Capability | contract, inputs/outputs, authorized actors, effects, failure modes, dependencies | input/output types, permissions, effect scope, contract refinement | Submit claim |
| P07 | State | state variables or lifecycle conditions, initial conditions, allowed values | valid initial state, mutually exclusive states when specified, reachable-state analysis | Claim is submitted, reviewed or closed |
| P08 | Transition | trigger, guard, source and target state, effects, atomicity/failure/retry semantics | guard types, conflicting transitions, illegal state changes, invariants | Submitted claim becomes approved after authorized review |
| P09 | Event | typed payload, source, occurrence identity, ordering/delivery assumptions | schema validity, event producers and consumers, idempotency where needed | ClaimApproved |
| P10 | Constraint | scoped predicate, applicability, normative force | logical consistency, satisfiability where decidable, no unauthorized weakening | Requested amount cannot be negative |
| P11 | Contract | assumptions, preconditions, postconditions, invariants, allowed effects, failures | compatibility, refinement, proof or counterexample obligations | Approving a claim records reviewer, reason and decision |
| P12 | Assurance | target property, required assurance method, acceptance criterion, scope and evidence validity | independently evaluable claim, adequate evidence, no false proof status | Authorization enforced for all approval entry points |
| P13 | Composition | included capabilities, bindings, interfaces, shared state and policy scope | interface compatibility, dependency cycles, emergent invariants, resource budgets | Claims system includes submission and review |
| P14 | Experience | actor, goals, observable journey and interaction rules, accessibility and evaluation criteria | interaction coverage, permitted actions, outcome evaluation; UX acceptance | Reviewer can compare supporting evidence before deciding |
| P15 | Environment | operational boundary, resources, dependencies, trust, workload and constraints | deployment feasibility, resource compatibility, assumption coverage | EU-hosted, defined peak workload |
| P16 | Evolution | old/new semantic revision, state mapping, compatibility, authorization, rollback/forward recovery | preservation of invariants, data migration, invalidated assurances, policy changes | Introduce second review for high-value claims |

### 3.1 Derived abstractions

A System is a root Composition with boundary, actors, outcomes, environment and assurance policy. Entity and value object are Concept variants. A Process is a composition of capabilities and transitions with control dependencies. A Decision is a capability returning a typed result under a decision policy. A Case is a stateful capability composition with permitted discretionary transitions. A Rule or Policy is a reusable, scoped collection of constraints and obligations. An Integration is a capability boundary with external assumptions. A Scenario is an initial state, stimulus sequence and expected observation; it is an assurance fixture. An AI capability is a capability with a model contract (section 9).

Research, evidence, assumptions, decisions and unresolved questions are typed source records, not necessarily executable primitives. A research claim MAY be promoted to a Domain assumption or Constraint only by an authorized acceptance decision.

### 3.2 Types and effects

The semantic model MUST represent Boolean predicates, bounded and unbounded numeric domains, proper units/currencies, enumerations, strings, time, identifiers, records, collections, optional values and references. Unknown is distinct from false, absent and null. A capability MUST declare observable effects (reads, writes, external actions, disclosures, events, resource consumption). Permissions attach to actors and effects, not merely UI controls. Temporal obligations distinguish safety (never), liveness (eventually under assumptions) and bounded deadlines. Concurrency and failure semantics MUST be stated where material.

### 3.3 Composition and extension

- Import brings versioned declarations into a scope; local names never rewrite imported identity.
- Parameterize binds typed parameters and constraints.
- Compose links capabilities through compatible contracts and effects, with whole-system obligations.
- Refine strengthens guarantees or restricts allowed behavior consistent with the original contract; substitutable capabilities cannot impose stronger preconditions on existing callers without explicit compatibility analysis.
- Extend adds behavior and rechecks inherited contracts, cross-cutting policies and system-wide invariants.
- Override replaces named semantics only by explicit authorized revision. No silent weakening, even when an LLM proposes a convenient fix.
- Substitute permits different implementation or blueprint realization only within the accepted compatibility relation.
- Evolve declares state migration and effects across revisions.
- Conflict resolution is explicit. Preferences can participate in optimization; mandatory constraints do not silently yield to preferences.

## 4. Stage A: intent compilation

A domain expert writes and researches intent conversationally or in source files. The compiler proposes declarations and typed interpretations. It MUST flag material ambiguity, missing critical decisions, unresolved references, contradiction, unsatisfiable requirements, unsafe or unauditable effects and unverifiable mandatory guarantees. It MUST distinguish mechanically demonstrated errors from heuristic warnings, incomplete solver results and human decisions.

Proposed analysis: namespace/type/unit checks; effect and permission checks; constraint consistency; capability dependency analysis; lifecycle and reachability analysis; intent complexity indicators (decision paths, dependency depth, policy density, change amplification). Complexity thresholds are configurable guides and not proofs. Formal checks may return SAT, UNSAT or UNKNOWN; UNKNOWN cannot be treated as acceptance of a mandatory proof obligation.

Output A: an accepted, versioned typed intent model, provenance graph, declared assumptions, pending questions, and verification plan. Drafts MAY advance into an exploratory sandbox, clearly labeled; an accepted production baseline requires resolution of blocking questions.

## 5. Stage B: blueprint compiler and prototyping sandbox

A blueprint is a portable executable reference model of the system's intended observable behavior, not production application code. It MUST define entities, capability contracts, guards, state, events, policies, interaction models, target environment constraints, assurance obligations, and explicit permitted variation. It MUST retain a trace from every normative intent to the model element and evidence obligations realizing it.

The executable semantic core MUST support simulation of state transitions, decisions, policy enforcement, interactions, concurrency and modeled failures. It MAY interpret abstract operations, use mocks for externals or render provisional UI. Model behavior is not evidence about a real third-party dependency or production infrastructure unless separately validated.

Sandbox functions:
1. Human exploration: invoke capabilities as roles, navigate prototype interactions, inspect state and events, change scenarios, inspect why decisions occurred, confirm/refute outcomes.
2. Autonomous validation: generate scenarios and adversarial counterexamples, test boundaries and authorization, explore transition interleavings, mutation-test requirements and review absent cases.
3. Formal analysis: use bounded model checking, SMT or theorem proving where appropriate; show exact scope, finite bounds, assumptions and counterexamples; never conflate model checking with proof of generated implementation.
4. Experience validation: provisional rendered interfaces, task journeys and stakeholder feedback; compare competing realizations of the same intent.
5. Feedback: propose source-intent edits with semantic diffs; require authorized approval before changing baseline semantics.
6. Reproducibility: snapshot blueprint hash, scenario seeds, tool versions, mocked services and replayable event traces.

Exit gate B: accepted interpretation, covered mandatory capabilities, no known unresolved blocking violations, required model-level assurance met at declared scope, user acceptance where required, and explicitly carried production-only obligations. Human approval does not discharge a required mathematical proof. Draft preview is not production-ready certification.

Blueprint package: manifest, source references, typed semantic graph, executable reference model, scenarios, experience models, constraints, dependency lock, model-level evidence and open production obligations. Portable format is independent of Palgu; SAAB could provide a compatible blueprint exchange implementation.

## 6. Stage C: system compiler

The compiler consumes an approved blueprint and realization profiles; selects or respects architecture decisions; synthesizes executable services, AI capabilities, UI, persistence, APIs, infrastructure, deployment and operations. It MUST prove or validate declared conformance to the blueprint at required assurance levels, not just compile source code. Security, performance, accessibility, reliability, scalability and cost are explicit production obligations. Unknown estimates are not guarantees.

C1 plan: choose implementation topology and dependencies under constraints; output decision records and alternatives.
C2 realize: generate or reuse components, schemas, APIs, UI, infrastructure, model integrations and monitoring.
C3 assure: independent code and architecture analysis, formal refinement/proof when required, functional tests against reference semantics, security controls and testing, failure injection, load and accessibility validation.
C4 package: reproducible build manifest, SBOM, pinned versions, evidence bundle, deployment plan, migration and recovery plan.
C5 operate: deploy only to authorized targets, enforce runtime policy, monitor conformance, identify drift, propose changes to intent before recompiling.

A concrete deployment MUST NOT claim properties beyond evidence or outside assumptions. A mandatory property not verified blocks release under the relevant profile. Third-party dependencies and trusted computing base are declared explicitly.

## 7. Realization profiles: how experts influence Stage C

Users can specify the desired realization in natural language. Profiles are versioned typed intent source, not disposable prompts. They may set constraints, defaults or preferences. Implementation details not specified are delegated; decisions with material risk/tradeoffs can be surfaced for approval.

| Profile | Example controls |
|---|---|
| Architecture | monolith vs distributed, boundaries, portability, interfaces, storage, integration constraints |
| Experience | journeys, interaction modalities, interaction contracts, personalization, accessibility |
| Visual design | design system, brand tokens, reference assets, visual hierarchy, layout constraints |
| Operational | workload, availability, latency, recovery, observability, regions |
| Security/privacy | data classifications, authorization boundaries, retention, key management, audit rules |
| AI | model capability/cost, tool permissions, grounding, evaluation, consent, fallback |
| Integration | external provider contracts, failure modes, credentials references, portability |
| Economics | cost ceiling, optimization preferences, acceptable tradeoffs |

Core semantic requirements apply across realizations. Profiles may introduce stronger realization-specific requirements but cannot silently alter an approved business rule. Conflicts return to Stage A/B for resolution. The same blueprint MAY have multiple valid realization profiles (mobile-first, voice-first, on-premises, cloud); each must independently meet applicable contracts.

## 8. Experience as a contract

Experience is modeled in Stage A/B when it defines user-facing behavior and stakeholder outcomes. Stage C realizes it through UI, voice, chat and visual design. Layout choices that materially impact requirements become profile declarations. Generated prototypes are linked to their experience intent and may be refined; visual acceptance does not substitute for functional or accessibility evidence.

An expert may say: "Reviewers must see the original evidence next to each extracted claim and be able to correct an error before approval. Prefer a split screen on desktop; on mobile use a sequential view." The first sentence is an interaction contract; the second is a realization preference. Both persist. The compiler cannot omit evidence access merely because a different layout is selected.

## 9. AI-native runtime

Every resulting IBSL system is intended to be AI-native: domain-aware language interaction, explanation and assistance, with domain capabilities callable through typed interfaces. LLMs may perform semantic extraction, recommendations, planning, personalization, synthesis and adaptive interactions where specified. The system should remain operable in ways permitted by its failure policy when a model is unavailable. No decorative chatbot required merely to claim AI-native status.

An AI capability contract MUST contain task, allowed context, inputs/outputs, authorized tools/effects, prohibited actions, data boundary, grounding/provenance, evaluation criteria, confidence/abstention behavior, model policy, time/cost budget, escalation and fallback. Untrusted model outputs and retrieved text are data until validated. Deterministic policy gates enforce permissions and invariants before external side effects; irreversible or consequential actions require confirmation where the contract specifies it. Model routing/replacement is allowed only if the capability's acceptance criteria are re-established. LLM judging alone cannot certify a formal truth or authorization decision.

## 10. Assurance semantics

Each Assurance contains the exact property, target layer, context and assumptions, required methods and evidence. Methods include proof, bounded exploration, structural analysis, empirical tests, semantic/human evaluation and runtime enforcement/monitoring. These are distinct rather than an ordinal scale. Evidence status: pending, demonstrated (with method/scope), failed, inconclusive, stale, or externally assumed. A proof may establish a model property, but implementation and deployment correspondence remain separate obligations.

A release's assurance bundle maps intent -> blueprint property -> implementation/deployment -> evidence, including dependencies and validity conditions. Evidence is invalidated on relevant changes in source, implementation, models or environment. A system is "verified" only with a stated scope and method, never as an unconditional label.

## 11. Worked example: claims review (illustrative, non-regulatory)

Domain: Claims. Actor: Applicant and Reviewer. Concept: Claim has ID, requested amount, status and evidence references. Outcome: applicant receives an attributable decision. Capability: submit a claim; review a submitted claim. State: Draft, Submitted, Approved, Rejected. Transition: Reviewer approves Submitted only; record actor, reason, time and resulting event in a single atomic operation. Constraint: No applicant may approve their own claim. Contract: every accepted decision produces one audit record; rejected/duplicate actions leave state unchanged. Assurance: exercise role and concurrent decision scenarios, verify the abstract transition invariant and independently validate implementation authorization and atomicity.

Experience: Reviewer can inspect evidence alongside each proposed summary; applicant can request an explanation. AI capability: Summarize claim evidence with source references; only recommend, never approve; abstain on unsupported facts. Environment: specified test and production workloads. Composition: claims submission + review + audit + AI explanation.

Stage A asks whether rejected claims may be resubmitted, how reviewer assignment works and whether correction after approval is allowed. Experts accept those rules in source.

Stage B generates state machine, scenario fixtures, a prototype UI and counterexamples. A scenario with simultaneous decisions must preserve single final decision. The prototype uses synthetic records; real integrations remain obligations for C.

Stage C applies a responsive visual profile, chosen database and runtime model, creates services, enforces permissions, checks transactions and tenant isolation where applicable, validates performance and accessibility, and publishes scoped evidence.

Evolution: add a second reviewer above a configured threshold. Source diff identifies impacted transitions, permissions, experiences, migration of pending claims and invalidated verification evidence. No hidden migration; expert approves handling of existing state.

## 12. Conformance roadmap and open decisions

First implement the smallest vertical slice with 1 domain, a handful of capabilities, state transitions, role constraints, one AI capability and 2 alternative experience profiles. Test negative cases: conflicting intent, undeclared role, unsatisfiable constraint, ambiguity, permission violation, concurrent decision, stale proof, model abstention, unsafe override, data migration. Compare reference model observations against two implementations using the same contracts. Measure source ambiguity resolution and evidence coverage against a human-reviewed oracle, not raw test counts.

Before 1.0: choose the semantic calculus and decidable fragment; define IR schemas, formal refinement relation, effect model and conflict rules; specify exact runtime semantics and composition limits; define blueprint conformance format and applicability bounds; validate complexity metrics; specify solver interfaces and proof import trust; develop conformance tests and independent verification; decide source syntax and artifact format; establish authoring ergonomics through real domain expert studies.

Design references (inspiration, not adopted specifications): SysML v2/KerML (https://www.omg.org/sysml/), SBVR (https://www.omg.org/spec/SBVR/), OPM (https://tracod.technion.ac.il/modeling/opm-iso-19450/), BPMN/DMN/CMMN (https://www.omg.org/bpmn/), ACE (https://arxiv.org/abs/cmp-lg/9603004), SHACL (https://www.w3.org/TR/shacl/), TOSCA (https://www.oasis-open.org/tc-tosca/), and intent fulfillment/assurance (https://www.rfc-editor.org/rfc/rfc9315.html).
