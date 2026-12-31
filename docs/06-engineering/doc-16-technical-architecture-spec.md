---
document_id: DOC-16
title: Technical Architecture Specification
version: 0.12.0
status: Draft
owner: Engineering / Architecture
reviewers:
  - Engineering Lead
  - Architecture Lead
  - Payments Lead
  - Security Lead
  - Privacy Lead
  - Data Lead
  - Operations Lead
  - Compliance Lead
approvers:
  - Project Owner
  - Engineering Lead
  - Security Lead
  - Compliance Lead
last_updated: 2027-01-01
classification: Internal
related_documents:
  - DOC-00 Documentation Governance
  - DOC-01 Product Overview & Positioning
  - DOC-04 Compliance Control Framework
  - DOC-05 Master PRD & Feature Requirement Index
  - DOC-06 User Journey, UX Flow & Service Blueprint
  - DOC-07 Content, Disclosure & User Authorization Specification
  - DOC-08 Notification, Receipt & Communication Specification
  - DOC-09 Payment Domain Architecture
  - DOC-10 Payout & Reconciliation
  - DOC-11 Refund, Cancellation & Chargeback
  - DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification
  - DOC-13 Promotion Engine, Coupon, Voucher, Referral & Membership Specification
  - DOC-14 AML, Anti-Cashout, Fraud, Dynamic Auth & Risk Control Specification
  - DOC-15 Privacy, Data Protection & Record Retention Specification
  - DOC-17 API & Third-party Integration Specification
  - DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification
  - DOC-19 Security, Tokenization, Authentication & Admin Control Specification
  - DOC-20 Testing, UAT & Go-Live Checklist
  - DOC-21 Monitoring, Incident Response & Operational SOPs
  - DOC-22 Admin Management Dashboard & Operations Workflow
  - DOC-99 ISMS Policy Library
---

# DOC-16 - Technical Architecture Specification

| Document Control | Details |
| --- | --- |
| **Document ID** | `DOC-16` |
| **Title** | Technical Architecture Specification |
| **Version** | `0.12.0` |
| **Status** | Draft |
| **Owner** | Engineering / Architecture |
| **Reviewers** | Engineering Lead<br>Architecture Lead<br>Payments Lead<br>Security Lead<br>Privacy Lead<br>Data Lead<br>Operations Lead<br>Compliance Lead |
| **Approvers** | Project Owner<br>Engineering Lead<br>Security Lead<br>Compliance Lead |
| **Last Updated** | `2027-01-01` |
| **Classification** | Internal |
| **Related Documents** | DOC-00 Documentation Governance<br>DOC-01 Product Overview & Positioning<br>DOC-04 Compliance Control Framework<br>DOC-05 Master PRD & Feature Requirement Index<br>DOC-06 User Journey, UX Flow & Service Blueprint<br>DOC-07 Content, Disclosure & User Authorization Specification<br>DOC-08 Notification, Receipt & Communication Specification<br>DOC-09 Payment Domain Architecture<br>DOC-10 Payout & Reconciliation<br>DOC-11 Refund, Cancellation & Chargeback<br>DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification<br>DOC-13 Promotion Engine, Coupon, Voucher, Referral & Membership Specification<br>DOC-14 AML, Anti-Cashout, Fraud, Dynamic Auth & Risk Control Specification<br>DOC-15 Privacy, Data Protection & Record Retention Specification<br>DOC-17 API & Third-party Integration Specification<br>DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification<br>DOC-19 Security, Tokenization, Authentication & Admin Control Specification<br>DOC-20 Testing, UAT & Go-Live Checklist<br>DOC-21 Monitoring, Incident Response & Operational SOPs<br>DOC-22 Admin Management Dashboard & Operations Workflow<br>DOC-99 ISMS Policy Library |

> **Founder-adopted bounded Library Step 4A amendment — 2026-12-29.** This version carries the adopted amendment and remains Draft, not Approved. Actual publication and commit identities are recorded through the governed documentation records. Adoption does not establish implementation, final Design, provider/security effectiveness, production readiness or permission to start phase02.

> This document remains a Draft. Its earlier architecture baseline passed Stage 9; later revisions require their own review under the canonical Documentation Development Workflow. It is not Approved and does not establish production readiness, provider approval, regulatory approval, ISO/IEC 27001 certification, PCI DSS compliance, or PCI DSS scope elimination.

## 1. Purpose, scope, and ownership

DOC-16 translates accepted CardMore product, payment, risk, privacy, compliance, and operational requirements into technical architecture posture, the bounded adopted stack in Section 11, and owner contracts. The stack selection does not select an external provider or deployment service.

It owns system context, trust boundaries, modular architecture, client/application responsibility boundaries, evidence-based isolation, local transaction and cross-boundary handoff principles, controlled configuration and published-content architecture, reliability, recovery, reconciliation, observability, technical evidence obligations, and technical owner routing.

It does not define provider APIs, schemas, event names, persistence mechanisms beyond the adopted PostgreSQL choice, authentication protocols, cryptographic constants, deployment products, implementation code, product routes, user-facing copy, or detailed domain rules.

| DOC-16 owns | Primary owner elsewhere |
| --- | --- |
| Architecture posture, context, trust boundaries, module/deployment principles, handoffs, reliability, recovery, observability, and technical evidence obligations | Product scope and user behavior: DOC-01, DOC-05, DOC-06, DOC-07, DOC-08 |
| Architecture-level payment-data boundary | Payment semantics and monetary invariants: DOC-09 |
| Architecture-level provider, recording, representation, and security handoffs | Provider mechanics: DOC-17; reviewed business-recording/explainability contract: DOC-18; exact technical data/event representation: future separately authorized Engineering/Data work; security-control contract and only expressly adopted scoped selections: DOC-19 |
| Architecture-level privacy, access, retention, and evidence constraints | Privacy policy: DOC-15; acceptance: DOC-20; operations: DOC-21; Admin execution: DOC-22 |

Engineering / Architecture is the primary owner. A handoff is complete only when the receiving owner can define its detail without DOC-16 silently supplying it.

## 2. Accepted inputs and non-reopening rule

### 2.1 Founder decisions implemented

| Decision | Accepted direction | DOC-16 representation |
| --- | --- | --- |
| `DOC16-FD-01` | Risk-isolated modular architecture; cohesive modular core by default; isolate only where evidence justifies it; no full-microservices commitment | Sections 3 and 4 |
| `DOC16-FD-02` | Provider-controlled card-data capture and tokenization; CardMore systems do not receive, process, transmit, or retain raw PAN or card-verification values under the current provider-controlled boundary | Section 5 |
| `DOC16-FD-03` | Owner decision/write boundaries, local atomicity and durable independent handoffs; the original categorical cross-owner-local-transaction ban is superseded by the accepted 4B/Backend C4 single-local-coordinator refinement, not external/distributed atomicity | Sections 6 and 7; original meaning retained in version history |
| `DOC16-FD-04` | Engineering / Architecture owns DOC-16; the original Draft authorized only DOC-16 as writable and protected DOC-17, DOC-18, DOC-19, and all other files | Sections 1, 2, and 10; historical task scope, not a later task's writable authority |

### 2.2 Stage 8 Draft authorization provenance

`DOC16-FD-05` is the original Stage 8 Draft authorization provenance, not a technical architecture decision or requirement. It authorized only DOC-16 as writable for that Draft; DOC-17, DOC-18, DOC-19, and every other repository file remained protected. It did not authorize Stage 9 Review, Stage 10 or later work, records, Git action, implementation, or external-state change. Later task scope and lifecycle authority must come from the applicable current Founder instruction under the canonical Workflow, not this historical authorization.

### 2.3 Accepted Founder Technical Governance Principle

Founder decides business requirements, product outcomes, acceptable or unacceptable business, financial, compliance, security, and operational risk, material scope/budget/schedule trade-offs, genuine product-versus-technical conflicts, residual-risk acceptance, and lifecycle progression.

Engineering, Architecture, Security, Payments, Data, QA, and Operations translate accepted requirements into implementable technical requirements, recommend a professionally sound solution, evaluate alternatives and failure modes, and accept professional responsibility for technical completeness within their delegated ownership.

Technical work must consider applicable ISO/IEC 27001, PCI DSS, privacy, payment, and regulatory requirements from design outset; minimize sensitive-data and PCI scope where practicable; preserve least privilege, segregation of duties, auditability, data protection, reliability, idempotency, recovery, reconciliation, observability, testability, and operational support.

Technical recommendations must distinguish accepted requirements, assumptions, recommendations, delegated decisions, and unresolved questions. The Founder must not be asked to choose an unanalyzed technical mechanism.

### 2.4 Accepted product and domain constraints

- CardMore is a controlled bill, fee, rent, and approved-payee payment application, not a wallet, stored-value account, unrestricted peer-to-peer transfer product, cashout/remittance product, lending product, or open money-request marketplace.
- Bill/Rent remains the authoritative source business object. Evidence supports verification and is not itself payable.
- DOC-09 owns Payment Domain semantics from Bill/Rent Payable Basis through Payment Obligation, Checkout Workspace, funding execution, Payment, and Payment Application.
- Checkout executes against Payment Obligations and not directly against Evidence, Bill/Rent, Projection, or Bill/Rent Payable Basis.
- A late provider confirmation does not reopen a closed or expired Checkout and does not automatically create a Payment Application.
- Payment, Payment Application, Settlement, Payout, and adjustment facts remain distinct.
- DOC-16 creates no replacement for retired Request, Linking, Receive, or Receiving Info runtime concepts and creates no new route, status, object, permission, or product behavior.
- Source Archive and projections do not erase or replace canonical source, evidence, payment, or audit facts.

### 2.5 Bounded accepted architecture additions

The Founder-authorized 2026-11-20 update adopts the stack in Section 11 and the UI-first responsibility, Flow coordination, single-session-authority, single-editable-configuration-source and eligible versioned App-copy contracts in Section 4. These additions preserve the existing modular core, trust boundaries, domain owners and protected controls. They do not authorize a new route, domain state, permission, authentication factor, external provider, exact API or schema, implementation, deployment, or readiness claim. The accepted 2026-12-14 four-guide rebuild now supersedes its UI-first/competing module transition details with §§4.3–4.7; earlier design versions remain historical.

The separately Founder-authorized R7 closeout, reaffirmed on 2026-11-28, also records the bounded Admin and Backend role-guide and operational-evidence handoff in Section 4.7. It requires durable normal/error logging independently of the business database and safe recovery of the original error report basis during database unavailability. These are architecture responsibilities and evidence obligations, not selection of the log carrier, format, schema, deployment, provider or implementation, or permission for generic staff access.

The Founder-authorized 2026-12-10 notification integration makes the existing source-result, common-notification, App-feedback and Flow responsibilities explicit in Section 4.8. DOC-08 remains the communication-policy owner and DOC-22 the source of the bounded system-content and scoped-history operations. This adds no service/deployment, physical table, event taxonomy, outbox, provider or new session/Flow authority.

The Founder-authorized CF-0054 integration of 2026-12-21 additionally carries the bounded security/protection evidence and architecture responsibilities in Sections 8.2, 10.1 and 11, consuming the expressly selected controls and conditions in DOC-19 Section 5.1. Those selections are within this amendment's accepted scope; the preceding limitations describe their respective earlier additions and do not reopen or exclude the CF-0054 owner selections. DOC-16 assigns the corresponding responsibilities and evidence without selecting another security policy, provider, physical representation or implementation mechanism. Unselected detail and actual operating evidence remain with their proper owners.

Following substantive independent review, the Founder adopted the bounded 2026-12-21 two-owner amendment integrating the previously pending local Schema/Renderer, pure-description reuse and recognizable-control principles with the confirmed Mobile UI architecture direction. Section 4.3 owns the architecture principles and DOC-20 Section 4.9 the observable acceptance; concrete placement, names, coding examples and UI counterexample definitions remain in Engineering. The earlier architecture-decision text's no-Canonical position is superseded only for this bounded DOC-16/DOC-20 amendment. This adoption does not automatically adopt unrelated earlier candidate content, change a source lock, authorize migration or start implementation.

The Founder-adopted CF-0066 Instance Binding amendment records the bounded per-use/cross-time responsibility clarification in Section 4.3 and DOC-20 Section 4.9 evidence. Adoption and publication concern these documentation contracts only; they do not bind an implementation, add a product decision or authorize phase02.

The implementation repository maintains its actual folder tree, entry points, API contracts, concrete settings, generation inputs, technical locks and timers, patterns and tests. DOC-16 defines the responsibility and integrity contracts, not a second canonical code tree or framework API.

## 3. Architecture posture and trust boundaries

### 3.1 Risk-isolated modular architecture

CardMore uses a cohesive modular core by default. A separate process, deployment, or security boundary is introduced only when evidence shows a material benefit for sensitivity, payment-data exposure, trust, least privilege, failure isolation, scaling, reliability, compliance evidence, or independent change.

This is not a predefined service catalogue and does not commit CardMore to full microservices. The absence of evidence for separation is a reason to retain a cohesive module, not a reason to invent a service topology.

For each proposed boundary, Engineering / Architecture should record the problem, owner, evidence, alternatives rejected, business and operational impact, cost and complexity, failure and recovery effect, and later rollback or exit treatment.

### 3.2 Architecture zones

| Zone | Purpose | Boundary rule |
| --- | --- | --- |
| Public and client entry | Receive untrusted input and present approved interaction | Cannot authorize Payment, identity, status, or privileged access. |
| Authenticated application capabilities | Coordinate approved user actions | Must revalidate current owner facts, authorization, eligibility, risk, and privacy controls. |
| Authoritative domain modules | Own accepted product and domain facts and invariants | One primary owner; downstream views cannot silently rewrite truth. |
| Provider-controlled card-data boundary | Keep protected card values outside CardMore by default | CardMore handles only provider token/reference values and approved masked metadata where permitted. |
| Privileged operations | Support owner-permitted review, support, incident, and reconciliation work | Least privilege, segregation of duties, revalidation, and audit are required. |
| Data, audit, reporting, and analytics | Preserve lineage and approved-purpose downstream representations | Must not become a competing source of financial or product truth. |

### 3.3 Context view

```mermaid
flowchart LR
    U["Payer or approved user"] --> E["Public and untrusted entry"]
    E --> A["Authenticated application capabilities"]
    A --> D["Authoritative product and domain modules"]
    A --> P["Provider-controlled card-data capture and tokenization"]
    P --> X["External providers or partners"]
    D --> H["Durable cross-boundary handoffs"]
    X --> H
    H --> R["Data, audit, reporting, analytics"]
    H --> O["Operations and owner-permitted administration"]
```

This view names relationships only. It does not imply that every arrow is asynchronous, that every zone is a separate deployment, or that a handoff is authoritative. Detailed transport and provider mechanisms remain with DOC-17. DOC-18 supplies the reviewed business-recording, explainability, history, lineage, audit-meaning and owner-handoff contract; exact technical representation remains separately authorized future work. Security invariants, enforcement requirements, prohibited exposure, and verification handoffs remain with DOC-19, while exact security mechanisms remain open technical decisions.

### 3.4 Trust-boundary requirements

- Re-evaluate identity, authorization, data sensitivity, approved purpose, and current state at every material boundary.
- A client, notification, redirect, callback, or projection cannot establish an authoritative financial fact by itself.
- A provider observation is evidence to be evaluated under CardMore policy, not proof of successful Payment by itself.
- Privileged operations require owner permission, current-state revalidation, reason capture where applicable, and audit evidence.
- Boundary failure must preserve committed authoritative facts, stop unsafe transitions, and route recovery or reconciliation to the responsible owner.

## 4. Module interaction and selective isolation

### 4.1 Interaction principles

- Modules interact through owner-approved contracts and controlled handoffs, not shared implicit authority.
- A downstream module may request or represent an owner-controlled action but may not claim success without the owning result.
- A projection or read model may be rebuilt from authoritative inputs where its owner permits; rebuilding must not mutate the source fact.
- Shared infrastructure must not bypass owner boundaries, least privilege, audit, or data classification.
- Technical convenience must not omit payment, evidence, risk, privacy, security, or reconciliation controls from an MVP path.
- Modules and their public contracts must be identifiable and inspectable in the implementation, with allowed dependency directions explicit. Dependencies must not form cycles or bypass another module's private boundary or an authoritative owner's contract.
- Equivalent responsibilities should use discoverable default conventions and genuine reusable, testable behavior. A real exception must have an explicit reason and be tested; convention alone must not erase a necessary owner boundary.
- Maintain versioned, persistent code-repository guidance for Coding Standard, Pattern Library and Agent Rules. These are guidance responsibilities, not a requirement for three separate files or a new canonical product document; they consume, and cannot override, the formal owners' accepted requirements.

### 4.2 Isolation evidence

Selective isolation must be supported by evidence for one or more of:

- sensitive or payment-data trust-boundary protection;
- least privilege or segregation-of-duties improvement;
- failure blast-radius reduction or recovery improvement;
- material independent scaling or availability need;
- independent change or deployment need;
- compliance, audit, or evidence separation;
- clearer operational ownership and supportability.

Isolation is not automatically microservices. A later owner may recommend a different boundary when evidence changes, but a material change must return through the applicable lifecycle gate.

### 4.3 Declarative clients, shared execution and local UI Schema

The accepted 2026-12-14 rebuild direction replaces the earlier UI-first/module-owned transition arrangement. Mobile and Admin each declare their own state machines and bundled Screen/Page descriptions. They share ONE pure TypeScript Flow Runtime, not UI, business drafts, identity, per-run progress or platform implementation. The Mobile UI refinement below records the Founder-adopted amendment to the architecture baseline; neither this text nor earlier guide snapshots establish installation, implementation or a change to the current source lock.

| Responsibility | Contract and prohibited authority |
| --- | --- |
| Flow Definition | Pure declarative data defines approved starts, version, states, event provenance, mutually exclusive or explicitly prioritized guards, named operations and every success/error/unknown result, child, Back, cancellation and exits. Use typed facts, not I/O, arbitrary callbacks, generated hidden branches, React or endpoint logic. One can derive every legal path from the definition. |
| Shared Flow Runtime | Sole writer of each run's position, actual visits/history, waits/invocations, child/caller relations, invalidation and once-only return. Public execution/contract entry points expose bounded events and immutable views; registry/run-state remain private. No external setter, mutable history reference, special-case business name, React/browser/native/Session/HTTP/storage dependency or parallel executor. Definitions are injected from each end's single index. |
| Screen/Page Definition | Bundled pure data describes ordered blocks, approved variants, visible data slots, semantic text keys and user intents under that end's local UI Schema. No JSX/Hook, arbitrary HTML/function/script/URL, next-page, role authorization or retry policy. Simple tables/forms can be local; genuinely shared same-business field descriptions stay with that business. |
| UI Schema, Renderer and components | Each end has one governed Schema/Renderer contract. Schema limits vocabulary, required data, container/slot structure, supported attributes, states and variants; supported descriptions, validation and rendering agree. Renderer binds validated descriptions, minimum authorized visible values and bounded intents without screen-specific presentation or business branches. Mobile has one generic native presentation-capability library; business content is composed as pure descriptions, not a parallel business-specific React layer, even for one use. Admin retains its own Tabler, Page/table/form and private presentation-component responsibilities. Components may implement local interaction, input, focus and accessibility, but cannot query/submit business operations, choose routes, acquire Session/business Store/API, read stored credentials or hold a second draft/run. Lawful transient secret input uses only its private restricted channel. Theme/assets and the existing screen shell retain their presentation-only responsibility. |
| Composition and host | Composition binds definitions, public operations, authorized fact readers, Schema/descriptions/components and platform dependencies once; binding/boot/render cannot produce a business effect. Host observes read-only position and data and mounts the matching description; no conditional next-page policy, private draft or recreated run on rerender. |
| Navigation / Admin Workspace | Navigation translates platform/browser entry and Back and displays already determined exits, never authorizes from a URL or fabricates history. Workspace owns applied filters/order/page/scroll/focus/selection and named browse/query/work entry capabilities, not result truth, approval progress or a second cached editable list. |
| Client Module / private API | One discoverable public named capability owns Query, Editing Draft, business validity, original-operation recovery and typed result interpretation; it supplies facts, not destinations. Endpoint/encoding/decoding is private to that capability; a lone simple read may stay private in its entry, writes/independent communication use its private HTTP responsibility. Shared transport/platform handles technical I/O only, never generic business retry. |
| Session / Admin Permissions | One per-end authority consumes the login Module's trustworthy matching handover, owns identity/lock/generation/expiry/revocation and lawful renewal. Session has no second login endpoint/decoder. Permissions consumes current purpose/object/field/action capabilities, not role-string policy. Server independently authorizes every read/action/original-result query. |

Use a consistent searchable capability base name across definitions, descriptions, Module and tests, with language-appropriate Rust spelling. Discoverability does not require renaming published IDs/API/copy keys. Split files only for independent change, access restriction, testing or real reuse; no empty layers, per-field Flow/table, global unrelated hooks/models/utils/API buckets, or forwarding-only layers. Mobile/Admin never import each other's private product code. Shared contracts contain genuinely shared public semantics/formats/conformance samples, not UI Schema, permissions, private DB models or run progress. Aliases, re-exports, generated files, dynamic loads, closure injection and Hooks obey the same capability boundaries.

Each end retains one UI Schema entry and one Renderer entry. Design main components, variants and screen instances are versioned source evidence, not a program-component count or proof of interchangeable capability. Reuse depends on purpose, data protection, units/version, inputs/outputs, focus, accessibility, state and allowed/prohibited effects. Change content first, then use an already permitted variant or attribute, then compose; extend a capability only for an evidenced gap. A design name, similar appearance, import, isolated preview or future intention is not evidence of a formal reachable user.

A Mobile Screen may directly compose components, constrained groups and an optional reusable pure-description Block. Group owns only independent arrangement relationships; alignment cannot silently change spacing or add content, commands or another layout system. Only components with expressly limited content slots can contain children, with allowed kinds/counts, data access and event boundaries. A whole-row command contains read-only content, not a second nested command. Repeated records retain stable object identity and verified data/action bindings.

A Block is a fixed display definition: its purpose, data-field meaning, arrangement, permitted presentation and content positions are defined, while display values are supplied externally. Component and Group may each be used or omitted; neither is a mandatory shell. It remains one named, nonempty, statically inspectable pure description under the same governed Schema, Composition and Renderer, not JSX or a second presentation system. Expansion must be equivalent to direct composition: no invented spacing, parent action, missing required amount/disclosure/control or hidden whole-page abstraction. Direct/indirect nested Blocks, functions, Hooks, JSX, executable expressions, private state, API calls, business calculations, eligibility/permission/navigation decisions, progression and presentation-proof authority are prohibited in descriptors, not in legitimate generic component/shell implementation or Module functions. Validate every descendant and actual container, not just its outer name.

Retain the existing qualification paths: actual same-purpose/protection/unit/version/operation reuse by reachable formal screens, or evidenced independent maintenance responsibility with a formal user. In addition, an independently traceable explicit Founder designation may name a shared-standard display definition for formal Library construction before a business Screen exists. The designation must identify its bounded identity and purpose, applicable version/source, data slots and units, protection and allowed action meaning, actual permitted containers and required implementation evidence. A design name, author-created registration, future intention or general waiver is not that designation. A non-designated definition cannot use the early path, but may qualify through either existing formal-user path; reject only when no valid qualification path is satisfied. Aliases, renaming, copied composition or Group wrapping cannot evade existing-reuse and qualification checks. Once formally integrated, disconnecting the real business consumer cannot downgrade the definition to early-Library status.

Library acceptance and business-wiring acceptance are separate. The early path requires actual protected production-source capability, isolated invocation through the same governed composition/rendering path, build, lawful positive, specified one-rule rejection, restoration and same-version non-author evidence; import, HTML/preview output or a fabricated Screen alone cannot establish completion. Later business acceptance requires the genuine reachable caller, current data/version, original object and permitted action/effects. Pure display must also be verifiable inside its actual restricted parent: a voucher ticket face does not acquire or conflate the separately owned View, Claim or Redeem actions or their objects. No business or security prerequisite is waived by Library qualification; DOC-20 §4.9 owns the observable evidence.

Style responsibility has four levels: base values, semantic purposes, component defaults with named variant differences, and a permitted named per-instance override. Same numeric value does not merge independent purposes. Resolve each property independently through a lawful instance choice, variant difference, component default and applicable common default; inherit only when omitted. Unknown/incompatible values fail, not silent defaulting. Schema owns permitted names and their validation without reading Theme/components; Theme may consume type-only contracts for complete mappings but cannot grant extra Screen permissions. Renderer only binds validated choices. Free styles/values, weakening accessibility/focus/required content/busy/disabled limits, or overrides leaking into adjacent instances are not permitted. Repeated same-purpose overrides require reconsidering the proper variant responsibility, not duplicating an ordinary command component.

Preview and formal App use the same Schema/Renderer and governed capabilities. Preview may consume production capabilities; no formal entry may directly or indirectly depend on test/preview/generated presentation output. There is no parallel whole-page preset shortcut or renderer policy. Concrete end-specific positions, names, syntax and sample numbers remain in Engineering, not a canonical code tree, parameter or fixed visual standard. Flow Definition, Shared Flow Runtime, Module, Session and Server retain their original decision, progression, identity and write authority.

Build validation checks duplicate IDs/versions, targets, event provenance, guard resolution, required result coverage and bidirectional Screen/Page/component/data/text/action bindings. A necessary branch with no reachable control and a control with no lawful receiver both fail. Distinguish a known temporarily unavailable action from a missing binding. Unknown schema fields and fabricated operation/identity results from ordinary UI fail; hiding a button is not enforcement. A successful HTTP response is not a formal business result. The actual control recognizable by visible text, accessible name/role and its owning row/object must retain its source-defined intent and allowed/prohibited effects when presentation, equivalent language or lawful ordering changes. Missing controls, unjustified disablement, swapped labels/intents or a wrong target cannot pass merely because event names or final pages match. DOC-20 §4.9 owns the independent verification evidence; this assigns no new product action or permission.

Read the real repository map in both directions: user capability/API/error → definitions/descriptions → named operation → direct/indirect data or external effects → tests, and back from each effect to every caller. Code layout, declared boundaries, actual build/test discovery and maintained patterns must agree. The finalized guide examples illustrate these constraints; they do not adopt example routes, endpoints, state enums, tables or new business permission.

<a id="instance-binding-contract"></a>

#### Per-use identity and cross-time activation

A reusable presentation definition does not own the business record or create a new work. Each use binds only its authorized data and operations through the existing Schema, Composition, host and Renderer. Record identity and presentation-instance identity are distinct: the same record may appear at different lawful positions with independent local focus, expansion and contact state. Stable record identity and parent lineage survive harmless redraw, equivalent language and lawful reordering; ambiguous duplicate identity within one collection, cross-parent substitution and filling a missing child field from another scope are rejected. Group still arranges children; pure display needs no invented action, work or wrapper. Concrete descriptor syntax and supported positions belong to Engineering and its actual governed contract.

An interaction retains its original permitted intent, target and valid identity/visit/work scope when it begins, but beginning contact does not execute the operation. Only a valid activation can reach one current receiver. Cancellation, removal, invalid scope or replaced login generation cannot transfer that contact, return or response to another record or a new visit; the same person logging in again is a new generation. The operation outlet rechecks the original binding. Harmless presentation changes do not themselves remount state, create a command or reset a deadline. Interactions and asynchronous queries retain their own relevant lifetimes rather than borrowing whichever work happens to be current. Existing Section 4.4 execution/recovery, Section 4.4.1 Query and Server authority boundaries remain unchanged.

For a still-authorized read in the same valid browse visit, retain the original target and allow its latest permitted readable state. This does not replace immutable confirmed history, move a choice/consent to another draft or content version, or silently apply changed confirmation/authorization facts. Existing domain contracts determine material-change revalidation and permitted continuation. A failed read is not missing data, a zero amount or an expired record; an already-sent uncertain effect remains original-operation recovery. No extra confirmation or blanket suspension of background updates is introduced. DOC-20 Section 4.9 owns independent cross-time evidence; actual visibility, explicit consent and formal approval remain separate facts.

### 4.4 Flow execution, scope and recovery

A work has an independent start, input, result, lifetime and return responsibility; methods/variants remain in one coherent definition. Pure focus/expansion and ordinary read-only browsing do not require a run. If business facts choose the work's first step, create the controlled run before its initial named query; Navigation/Composition must not query and choose the start independently. State identity, presented screen identity, each visit, run, invocation and persistent original operation are distinct. Same screen on a later visit does not validate an older callback.

1. Establish approved entry, actual caller, minimum input and current scope; validate definition/version/bindings. One active receiver consumes UI/platform Back in each interaction scope; a frontmost valid child consumes once while parent is suspended.
2. Serialize events per run. Before awaiting I/O, atomically record the legal transition's wait and invocation; only then invoke the injected named capability. Waiting still handles permitted Back/cancellation/invalidation/lock events. Rerender, animation, language change, foregrounding or unlock cannot create another command.
3. Bind action/result to original run, visit, invocation, identity generation, object/version and original-operation scope. Validate before send and after response. Never reconstruct old correlation using whoever is logged in when a response arrives. An outdated reply must reach the guard in tests yet cause zero current-state/draft/cache/prompt/follow-up effect.
4. Module owns one draft and separates current query, editing baseline, frozen command, original receipt and pending reference. Required reference read/decode/persist failure means ZERO new commands, not an empty first visit. Persist necessary recovery basis before send and revalidate the same invocation/scope at the irreversible send point after asynchronous storage/picker/preview.
5. Unknown, malformed or insufficient not-found response queries the original operation. Clearing local data, changing credentials or closing a run cannot retire it. An owner-permitted replay retains the SAME original reference, scope, content and basis and requires a fresh valid permission for that send; one send permission cannot be reused. A genuinely new or different command first requires owner-approved safe disposition proving the original cannot still take effect, or the owner's specifically authorized safe continuation; then use the applicable NEW operation identity/content/authorization. Neither absence nor a generic not-found response grants replay or a new command, and there is no global retry-on-404. Query count, outbound-command count and unique effect count are separate. Already-successful write plus failed refresh retries only the read; an old receipt never downgrades current data.
6. Definition decides the outcome; Runtime commits position/history and delivers child completion/cancel/pending to its valid original caller once. Ordinary browse callers receive only declared restoration/result/read-only refresh through host/Workspace, not a fabricated parent run or business-decision callback. Missing/invalid caller uses only an approved safe exit. Back uses actual traversed permissible visits, not file order or an assumed linear route. Leaving after send does not cancel the formal effect.

Where the owner requires actual content presentation before action, a dedicated trusted Renderer→host observer reports the content/version/presentation instance; ordinary UI events, server replies and boolean props cannot forge it. Runtime alone records the visit-bound prerequisite. Host revokes bindings on replacement/unmount; changed content, authority or preview invalidates it before another send. Recheck when accepting the action and after preparation at send. Presentation, explicit consent and formal approval are distinct. Preserve the same valid presentation instance across an allowed confirmation handover without re-granting an old proof. Do not add a presentation/confirmation step where the owner requires none.

Login success has one bounded exception to normal old-generation rejection: the login Module validates the original live attempt/invocation; Session consumes that trustworthy unused handover, establishes the new identity generation and returns the matching transition association once. Cancellation, replacement, same-account new login and duplicate handover cannot replace current identity. Runtime completes only that original valid login. PIN resume uses current authority and never resends business work.

Each browser tab/end/run keeps independent progress, query and draft. Cross-tab signaling carries only minimal 'recheck' hints, not tokens/case/drafts; same-pending-reference persistence is atomic against racing tabs. Current revocation applies to visible and hidden-mounted pages, caches/previews/temp files and late results; revoking action alone need not revoke still-lawful read. Remote-device screen-clearing timing needs its own evidence; no polling/WebSocket/timeout is inferred. Runtime checkpoints are optional, scope/version/time-bounded and contain only permitted safe data; restored UI never grants authority or replays writes. Exact proof/session/security mechanisms remain with DOC-19.

Permitted work switching must satisfy outgoing and incoming definitions. The same source object is not necessarily the same edit; Module supplies pending/version facts, Flow follows approved continuation rules, and absent permission a new entry cannot seize/clear/submit the old work. Backend handles cross-device concurrency. Verify real caller/Back from two lawful entries and truthful unavailable exits, without inventing a product destination.

#### 4.4.1 Ordinary Query and private input channels

A run-free Query captures effective identity and generation, approved purpose, target, applied query conditions and request ordering/latest request at dispatch. A late response to Query A cannot overwrite newer Query B, its current view/prompt, or an editing draft's independently retained baseline, even when both concern the same account or screen. Only the currently matching authorized result updates its Query view. A fresh read cannot silently rebase an edit or replace the original operation's receipt. Query does not acquire command authority or require a fabricated run.

Lawful transient OTP, PIN and temporary-credential capture passes from its input component directly through the owning private restricted input/authorization channel for the applicable attempt and lifetime. Ordinary UI/Flow events carry only intent or a permitted opaque reference, not the raw secret. Raw values cannot enter common events, business/general drafts, Runtime/run history, URLs, logs or persisted checkpoints/snapshots. Presentation components cannot read stored credentials; narrowly permitted transient capture does not grant Renderer, host or Runtime secret access. Session consumes the Module's trusted authorization result, not raw secret values. Exact protection/storage protocols remain DOC-19-owned.

### 4.5 Controlled configuration and one editable source

Classify each setting by purpose and governing owner before choosing its location or editor. A variable system operating parameter normally uses named controlled configuration; being variable or stored in a database does not make it Admin-editable. Operational/business values and owner-permitted policy inputs retain their source owners. Suitable fixed protocol, algorithm or Flow mechanisms may remain named source constants. No configuration, default or convenient value may weaken a fixed gate, range, permission or business rule.

For each setting and effective scope, use one editable source: either controlled configuration or the authoritative backend operation used by an expressly authorized Admin capability. Frontend display values, published snapshots and caches are readers, not second editors. Distinct input/default scopes are not competing writers to the same setting.

| Concern | Required treatment |
| --- | --- |
| Discoverability and consumers | Record purpose, responsible owner, permitted readers/editors, actual location, override precedence and application method in implementation guidance. Backend checks remain authoritative; client-visible hints, limits and countdowns derive from the same supported contract or actual server result, not competing hard-coded copies. Never expose private configuration or secrets to achieve sharing. |
| Effective basis | State actual publication, distribution/read, reload/restart and effective-time behavior. Do not assume every setting hot-reloads or avoids an App release. Preserve the applicable basis of issued OTPs, proofs, sessions and confirmed financial facts; configuration alone cannot extend an issued capability or rewrite history. Current revocation and revalidation still apply. |
| Editing-source migration | Compare the candidate read-only first; disable the former editing path before enabling its replacement. Consumers select one effective source. Preserve versions, audit and issued facts. |
| Rollback | Publish permitted prior content or values as a new version rather than overwriting history. Rollback does not revive an expired/revoked capability or grant new authority. |
| Explicit Admin-editable requirement | DOC-22 executes only the existing owner-authorized capability, with applicable validation, permission enforcement, publication, readback, actual consumer effect, audit and owner-permitted rollback evidence. A row, form, Save result or version string alone is insufficient. No new role, permission, generic configuration engine or approval gate is created. |

### 4.6 Eligible versioned App-copy architecture

The adopted capability publishes only eligible, already owner-approved Copy and meaning-preserving Locale Variants under DOC-07 Section 17. It does not authorize arbitrary editing of Semantic, Disclosure, CTA intent, workflow, permission, policy, identity approval or financial effects. DOC-22 executes only the specifically authorized publication operation; exact actors, permissions and implementation remain separately owned.

The App copy reader loads, validates, selects and caches compatible immutable published versions for supported keys, variables and languages. It is not another editor or remote workflow executor. An offline reader may use a last compatible published version or a read-only initial bundle produced from the same publication source, subject to DOC-07's current-material-content requirement. It must not maintain an independently editable local override for the same key and scope. Refresh, cache, effective-version, compatibility and new-version rollback behavior must be explicit and tested.

An installed App receives only content/data formats, screens and variants it already supports; new pages, actions or native capabilities require a compatible App release. Unknown, malformed or incompatible responses use the safe outcome defined by the supported contract, without inventing a new domain result. Backend business operations still return stable typed Outcomes and governed context, not hard-coded user-facing Copy; published content is a presentation responsibility, not replacement domain authority. Current action and disclosure checks still apply.

Terms, consent notices, confirmed quotes, issued notifications and evidence retain their then-effective versions or snapshots under DOC-18's existing business-recording contract. If an action requires current material content and no lawful compatible version is available, it must not continue with a plausible stale substitute. DOC-07 owns communicated meaning, DOC-08 retains notification policy, DOC-15/DOC-19 constrain disclosure and access, and technical representation remains separately gated.

### 4.7 Admin and Backend engineering responsibilities

The four finalized 2026-12-14 guides carry the common, Mobile, Admin and Backend contracts into this Canonical architecture candidate. They are distinct from the preserved older R14 guide members. They replace active R7/UI-first/Astryx architecture direction, not historical evidence or independently valid product requirements. Functional detail/acceptance stays with its domain owner and DOC-20; guides contain architecture, coding responsibilities, wiring, patterns and bounded examples rather than a second role matrix or product specification.

**Admin presentation.** React/TypeScript/Vite uses Tabler as the ONLY rebuilt Admin visual standard. Retire Astryx runtime dependencies, shell/theme/reset/fonts/CLI/templates/test substitutes and compatibility wrappers from the new build, not archives/history. Select an appropriate complete Tabler reference before individual components; record actual chosen version/reference/license and verify width/density/hierarchy/forms/table/toolbars/long text and states. Version/package/plugin choices need implementation evidence, not a floating production dependency. One style/theme entry, one interaction controller: React-controlled widgets must not also auto-initialize another controller; any necessary JS initialization is bounded, once and disposed before unmount. Keyboard, visible focus, label/error association, touch/narrow/resized views, drawers/preview cleanup, reduced motion and immediate masking on lost authority are required. Animation completion cannot send commands. Standard bundled Page descriptions use common list/detail/form/review/dashboard patterns; registered business blocks precede exceptional presentation, and neither creates another router/authority/UI framework.

**Server boundaries.** Retain a cohesive Rust/Axum modular core and PostgreSQL. App/admin/public/callback/authorized-worker/tool entries establish trusted source/context and validated envelopes. Named public domain operations own current action/purpose/object/field authority, rules, safe order, original-result recovery and coordination; pure calculations take explicit money/time/version inputs without hidden I/O. Private repositories perform only their owner's allowed reads/locks/writes using the caller's transaction, never independent commit or approval. Integration maps external protocol, references and verification material, not formal success. Startup/config/observability/shared DB helpers have no hidden business-policy or cross-owner write authority. A Query has no implicit mark-read/publish/create permission; expressly required sensitive-read audit is a separate declared bounded effect.

| Authority | Required distinction |
| --- | --- |
| Business decision | One owner decides legitimate fact/changes; another operation cannot copy/override that policy. |
| Local transaction coordinator | One named operation controls begin, participating public capabilities and final commit/rollback; it receives no private cross-owner SQL. |
| Authorized writer | Specific operation/method/object/verb/field/condition, not every file sharing the owner's directory. Query and publication within the same Module remain separable. |
| Actual DB authority | Effective roles/inheritance/grants, function execution identity and indirect effects must match the authorized responsibility, not a filename convention. |

Access owns credentials, login and Session lifecycle; Staff owns staff grants, revocation, scope and their history. Neither implies the other. Test provisioning and controlled repair use the authorized Staff capability to grant access, not an Access-side direct SQL shortcut. Even an owning domain cannot write arbitrarily: where the contract permits only a controlled function, ordinary runtime-role direct SQL remains denied. Verify the allowed function, actual effective DB identity and forbidden direct/foreign/Query paths separately; a directory-owner label or green SQL scanner is not authority evidence.

Consistent reads require an explicit coherent observation/version contract. Replacing a JOIN with two public reads must not silently combine different times; choose owner-provided consistent reads or justified controlled projection/snapshot. Revalidate changeable evidence/authority/capacity at commit under constraints/conditional updates/locks/isolation appropriate to the invariant. Declare lock subjects/order/release/conflict/safe retry. Same-ID duplicate, different-ID same-version competition and different-ID cross-row capacity are separate tests; all applicable entry/worker/recovery/correction paths participate. No default whole-database locking or fixed isolation level is selected.

**Data design and actual-write proof.** Prefer the simplest sufficient existing owner/structure. Same-identity, at-most-one, same lifecycle/access attributes default together. A page/filter/label/status/API is not a new table. Independently multiple facts, meaningful relationships, independent lifecycle/immutability/access or demonstrable constraints may justify a split; compare two legal instances and prohibited states against the simpler alternative. Preserve direct necessary ownership and same-scope identity/version integrity, not redundant ancestor links or an all-business parent. Cross-owner references target qualified stable identity/immutable version where retention/lifecycle permits; do not depend on private current fields, arbitrary polymorphic text, hidden cascade or unreviewed cycles. Necessary co-existence with distinct protections requires concrete create/update/failure/migration counterexamples, not an AI assertion of independence.

Maintain ONE human/machine-readable responsibility definition linking actual object/row meaning and source, owner, authorized named operations/methods/verbs/fields, public readers, mutability/version/history, relationships/constraints, coordinator/atomicity/competition, all import/backfill/test/tool/callback/worker paths and positive/negative tests. Its carrier is not selected here; the repository map links/generates from it, never a second manually editable CI allowlist. Compare that intended map to actual isolated DB structures, PK/FK/unique/check/index/view/function/trigger definitions, effective roles/grants and observed effects. Generated actual-state inventories cannot authorize themselves. New/relaxed authority needs source-backed differences and independent review of formerly rejected and still-rejected cases.

Rust owns policy; ordinary DB constraints precede custom SQL functions/triggers. Controlled functions require a named caller, purpose/input/output/touched-object/identity/grant/test contract. Triggers are only justified integrity or owner-approved audit that simpler constraints cannot equivalently guarantee, not hidden cross-business decisions, external calls or business cascades. Trace SELECT functions, nested/dynamic SQL, definer privileges/schema resolution/public EXECUTE, triggers and cascades to actual writes/locks/history/readers. Unresolved dynamic paths are visible evidence gaps. A shared DB role cannot distinguish Rust filenames: program capability checks and real restricted-role DB tests are both required. Test/repair/maintenance tools do not get blanket write authority.

**Attribution and actual modification.** Retain the original creation fact and verified creator; a later authorized editor changes neither ownership nor creator. Mutable current records update last-change attribution only on an actual permitted modification. Immutable historical versions retain their own formation actor/time and are not stamped again. Read, ordinary Log and receipt lookup cannot change the source record's creator, last editor or modification time. An unknown actor remains explicitly unknown under the applicable contract, not invented as system; a logging/backfill writer does not replace the original operator. These are data-meaning/write responsibilities, not a universal field set or actor registry.

**Evolution.** Before a change, identify every rule, direct/reverse relation, SQL/function/trigger, report, old consumer, outstanding operation and external reference. Use additive migrations, source-backed backfill with originals/unknowns/count/content/mismatch/replay/interruption checks, read-only comparison and a controlled single-writer switch. Do not rewrite applied migrations, reset data to pass, invent old translations/approvals/actors, or leave old callbacks/workers/triggers able to write. Verify upgrade-from-supported-base and clean installation; rollback/retirement preserves formal effects, pending references and lawful old reads.

**Operational evidence.** Durable Server Log covers normal/rejected/unknown/error activity independently of business DB availability; every actual classified error has its own Error Report with the SAME original error reference/capture time/known actor on retransmission/backfill. Transport request, business intention and error occurrence differ; normal unknown is not automatically an error. Preserve source owner versus actor versus actual writer, current data versus immutable version versus original receipt versus pending work. Safe allowlisted content excludes secrets/raw card values/full protected documents and unfiltered payloads, including nested errors/fallback outputs. Sanitise strings and trusted proxy origin. Required business audit/receipt/handoff co-commits with its effect; rejected-access evidence cannot rely solely on a rolled-back transaction. Logging failures expose health/capacity/rotation/backlog/gaps and safe recovery without replaying business commands or falsely reversing success. Error Report has no generic assignment/incident lifecycle, and no universal zero-loss claim is made. DOC-18 owns business meaning, DOC-15 access/retention, DOC-19 enforcement and DOC-21 permitted operational response.

### 4.8 Notification and App-feedback responsibilities

The responsible backend domain operation confirms the original business result and owns its authoritative effect. The common notification capability consumes the qualified occurrence and DOC-08 policy to establish the appropriate formal recipient communication and channel work; it cannot decide the upstream result or write another domain's truth. Where that source effect carries a required later communication obligation, preserve the necessary reliable handoff with the source effect under Section 6, and apply receiving-owner deduplication/recovery. App departure or a lost response must not lose that obligation. This does not select an outbox, broker, worker, cross-owner transaction or physical representation.

The existing logged-in App presentation host consumes only currently permitted authoritative results and presents the DOC-08 Section 7.3 feedback. It uses the single session authority and original operation/particular-result correlation; it does not become an Inbox, domain decision owner or new Flow. Flow Definition defines the permitted transitions; Shared Flow Runtime coordinates progression, resume and actual-caller return only under [Section 4.3](#43-declarative-clients-shared-execution-and-local-ui-schema) and [Section 4.4](#44-flow-execution-scope-and-recovery). Original-page/modal feedback, eligible shared feedback and formal notification delivery remain distinct; rendering cannot mark Read or create an effect. Late/background/foreign/replacement-login handling follows the existing current-context boundaries, not a second client authority.

Formal type/trigger, original operation/result, approved language/template/version, recipient message and channel attempts remain distinct business concepts under DOC-08 and DOC-18; not every formal message is Inbox-backed. Preserve original-operation recovery, original-message/channel retry and unknown external evidence, then-effective issued expression, compatible old-App reading and per-request direct API authority. DOC-22 owns who may execute the permitted content/history operation. DOC-07 owns Semantic, Disclosure, CTA and approved expression within its accepted scope; DOC-08 owns notification channel-template policy and expression. Their canonical/base-Copy, Locale, version and approval relationship remains Open under DOC-07 Section 16 and TA-21. DOC-15 owns approved-purpose data; DOC-19 owns security enforcement. Exact schemas/IDs, storage, language fallback and provider mechanisms remain separately owned inputs. The role guides reference the central domain Handoff contract rather than duplicate its catalogue, role matrix or functional acceptance.

## 5. Canonical payment-data boundary

### 5.1 Canonical expression

> Provider-controlled card-data capture and tokenization; CardMore systems do not receive, process, transmit, or retain raw PAN or card-verification values unless a future separately authorized Proposal explicitly changes that boundary.

Provider token/reference values and approved masked metadata are distinct from raw PAN or card-verification values. A token/reference is an integration reference and does not authorize reconstruction, display, or inference of the protected values.

### 5.2 Architecture requirements

- Prefer provider-controlled capture and tokenization for supported payment-card flows.
- Keep the capture boundary explicit in context, trust-boundary analysis, integration ownership, and later implementation evidence.
- Do not place raw PAN or card-verification values in CardMore state, logs, traces, analytics, support tools, test fixtures, screenshots, documentation examples, or durable handoffs.
- Pass only the minimum provider-approved information required for an owner-authorized operation.
- Apply the same boundary to normal, failure, retry, support, reconciliation, and audit paths.
- Treat a future request to receive, process, transmit, or retain raw PAN or card-verification values as a new material architecture/security Proposal.

### 5.3 Assurance boundary

Provider-controlled capture is an intended scope-minimization posture. It does not eliminate CardMore responsibilities and does not establish PCI DSS scope, compliance, certification, or regulatory approval. Final applicability, shared responsibility, provider evidence, payment-page security, controls, tests, and assessment remain later owner work.

## 6. Authoritative transactions and durable handoffs

### 6.1 Local atomic authority

Each business fact retains one authoritative owner. When a named command's necessary effects cannot legally exist separately and share a controllable LOCAL transactional boundary, one coordinator may use the participating owners' PUBLIC bounded capabilities in the same transaction. Each participant decides and writes only its own facts using the supplied transaction; only the coordinator commits/rolls back. Required result, history, original receipt, audit and necessary handoff co-exist atomically. No participant reconnects and commits a second transaction. This accepted 4B/Backend C4 refinement supersedes the former categorical 'no cross-owner single transaction' reading of DOC16-FD-03; it does not grant shared private SQL.

Independent business boundaries use durable handoff. External provider/bank calls remain outside a local transaction and cannot be rolled back by it. Preserve before-send original operation/basis, qualified observations and accepted confirmation exactly once; missing/contradictory evidence can remain separately recorded before a lawful decision. Same original number with changed scope/content is rejected; existing successful original result and newer current data are not confused with a stale new-command conflict. Shared IDs do not prove financial success or authorize another outbound call.

### 6.2 Durable cross-boundary handoff

Cross-boundary propagation must use handoffs that are:

- durable across process, network, and consumer failure;
- retryable without causing an unsafe duplicate effect;
- idempotent at the receiving operation or owner-defined boundary;
- correlated to the source operation and owner context;
- auditable for attempt, result, and failure handling;
- recoverable through retry, escalation, compensation, or reconciliation;
- privacy- and security-classified before transfer;
- explicit about whether the content is a command, evidence, notification context, projection input, or operational signal.

The exact API and provider transport remain later DOC-17 work. Schema, persistence, idempotency-key model and machine event taxonomy remain future separately authorized Engineering/Data work using DOC-18's reviewed business inputs. Security treatment remains with DOC-19. DOC-16 invents none of them.

### 6.3 Handoff truth rule

Work claim and actual dispatch permission are different. A named effect operation atomically validates the original work, current claimant and specific attempt when acquiring unique permission to send. Expired claim alone cannot authorize a second send. If an authorized attempt remains in flight/unknown, a successor queries that original and cannot acquire another permission merely because the old worker disappeared. Before safe replay, exclude the old worker's ability to send and prove the old attempt cannot take effect late, or use the exact independently verified protocol guarantee for same-reference replay within its original scope/content/lifetime. Close the gap between last check and actual dispatch: either a stale worker is fenced at the send point, or its in-flight permission remains exclusively reserved and cannot transfer. No long DB transaction waits for external I/O; no presumed provider deduplication. Test pauses before acquisition, after acquisition/before send, after actual send/before reply, and after last check/before dispatch, then transfer work and resume the old worker. Measure ACTUAL outbound calls at a non-deduplicating controlled receiver as well as internal unique effects; an unauthorized additional call is failure even if downstream deduplicates it.

Persist only necessary safe handoff facts with source effect. Source intent/result/version, technical delivery attempt/claim/unknown and recipient's business effect remain distinct. Deduplicate by qualified source result/recipient capability/purpose/beneficiary/version as required, not operation ID alone (which can swallow legal work) or delivery-attempt ID (which can duplicate effects). Recover only unfinished recipients; receipt loss returns the original effect. A worker cannot choose business award amounts, approve payout or change source truth. Existing durable owner records may suffice; no universal parent table/queue/outbox/carrier is mandated.

An asynchronous handoff, event, read model, report, notification, analytics record, or operational projection never replaces the authoritative domain fact and must not silently rewrite upstream truth.

If a handoff is late, duplicated, missing, contradictory, or unavailable:

1. preserve the already committed authoritative fact;
2. evaluate new information under the owner policy;
3. record the receiving result or failure;
4. retry, reconcile, escalate, or compensate only through an owner-permitted path;
5. never infer success merely because a signal was emitted, delivered, returned, or displayed.

### 6.4 Payment application

- Provider Submission is a provider-neutral DOC-09 boundary; provider mechanics remain DOC-17 work.
- Provider return, callback, webhook, query result, or other external observation is evaluated evidence, not success proof by itself.
- Accepted Provider Confirmation must create or idempotently return the DOC-09 Payment result according to its rules.
- A late accepted confirmation may create or return Payment while leaving closed or expired Checkout closed or expired.
- Automatic Payment Application is not inferred from late confirmation; controlled application and capacity treatment remain with DOC-09, DOC-10, and DOC-11.

## 7. Reliability, failure recovery, and reconciliation

### 7.1 Required scenarios

Architecture must cover normal processing, temporary unavailability, timeout and unknown result, duplicate submission, duplicate handoff, late provider evidence, partial completion, stale client or notification action, owner-permitted administration, recovery, reconciliation, support, and incident escalation.

A degraded path may defer a result or reduce availability, but must not bypass authorization, evidence, risk, privacy, payment, or security controls.

### 7.2 Failure handling

| Condition | Required response | Prohibited response |
| --- | --- | --- |
| Local operation fails before commit | Preserve local invariants and permit only owner-approved retry | Emit downstream success or create a partial authoritative fact |
| Handoff is delayed or unavailable | Retain sufficient intent/evidence for retry, monitoring, escalation, or reconciliation | Treat delivery absence as source failure or rewrite source truth |
| Duplicate handoff or provider result | Apply receiving-owner idempotent handling | Create duplicate Payment, financial effect, or privileged action |
| Provider result is unknown | Preserve known CardMore state and reconcile before unsafe resubmission | Treat timeout or browser return as success |
| Late accepted confirmation | Apply DOC-09 late-confirmation rules | Reopen Checkout or automatically create Application |
| Projection is stale | Revalidate against current authoritative state | Use stale projection to authorize Payment, payout, risk release, or privileged access |
| Reconciliation finds contradiction | Preserve source facts, record discrepancy, and route to owner | Silently overwrite authoritative or immutable facts |
| Admin action is requested | Check permission, actor, current state, reason, and audit requirements | Grant generic Admin disposition authority |

### 7.3 Reconciliation principle

Reconciliation compares independently held facts or representations and routes differences for owner resolution. It is not permission to mutate an authoritative fact without the upstream owner's accepted rule. Discrepancies and resolutions remain traceable.

## 8. Observability, auditability, and evidence

Material paths must provide later evidence of the responsible owner and boundary, authoritative result, handoff or projection status, applied security or access control, and recovery, reconciliation, or escalation treatment.

Correlation and causation relationships should connect authoritative operations, provider evidence, handoffs, projections, and operational resolution. DOC-18 defines the business-recording, historical-basis, lineage and explainability obligations. Exact identifiers, fields, machine event taxonomy, logging design and reporting structures remain separately authorized technical work with DOC-17, DOC-19 and DOC-21 handoffs as applicable.

Auditability must preserve that an action, decision, handoff, failure, recovery, reconciliation, or access occurred without copying prohibited or unnecessary sensitive values into logs or analytics. Raw PAN or card-verification values must not appear in logs, traces, audit payloads, analytics, test data, support exports, or handoff content.

Material effects and errors must be explicit and safely diagnosable at the relevant owner boundary. Diagnostic evidence must respect DOC-18's business-recording and explainability obligations and DOC-19's security controls; it does not authorize new fields, representations or mechanisms.

| Architecture requirement | Later evidence expected | Primary owners |
| --- | --- | --- |
| Trust and ownership boundary | Architecture review, access/control configuration, boundary tests, audit evidence | DOC-16, DOC-19, DOC-20, DOC-21 |
| Provider-controlled card-data boundary | Provider responsibility, integration, prohibited-value tests, security review, PCI assessment inputs | DOC-17, DOC-19, DOC-20, Compliance |
| Local authoritative transaction | Owner transaction tests, duplicate/late/failure scenarios, immutable fact and historical-basis evidence | DOC-09, DOC-18 business contract, DOC-20, DOC-21 |
| Durable handoff | Retry, idempotency, correlation, failure, recovery, monitoring, reconciliation, and business-explainability evidence | DOC-17, DOC-18 business contract, DOC-20, DOC-21; technical representation remains separately gated |
| Section 4.7 Admin/Backend and operational-evidence handoff | Role-guide responsibility and App-contract compatibility checks; normal and classified-error log coverage independent of the business database; database-unavailable capture and report recovery preserving the original reference, capture time and known actor; safe content and current purpose/access/masking checks without a log/report substituting for business history or authoritative truth | DOC-16 architecture; DOC-18 business-recording meaning; DOC-15 content/access/retention; DOC-19 enforcement; DOC-20 future acceptance; DOC-21 already-permitted operational handling; DOC-22 only owner-permitted staff execution |
| Least privilege and segregation of duties | Access matrix, authorization tests, privileged-action audit evidence | DOC-19, DOC-20, DOC-21, DOC-22 |
| Expiry and indefinite retention separation | Classification and access/masking controls; expiry tests; monitoring, incident, support, and operational evidence that expiry preserves the record/audit fact | DOC-15 owns privacy/access/retention; DOC-18 owns business history/explainability; DOC-19 enforcement only; DOC-20 acceptance evidence; DOC-21 consumes permitted operational evidence only |

### 8.1 Engineering verification and handover contract

For every material change, independently establish expected behavior from accepted clauses, qualified designs/contracts and external-to-the-implementation calculations BEFORE inspecting/generated observations. Record caller/purpose/scope/versions, inputs/output units/time/errors, owner/coordinator/writers/effects, original-result/recovery, current/old consumers, reuse and forbidden outcomes in the existing task/interface record, proportionate to the change. Guide examples and generated paths assist coverage but are not the only oracle or permission to invent a business rule.

| Evidence dimension | Required observable distinction |
| --- | --- |
| Real scope and dependencies | Actual build targets, platform variants, feature flags, macros/generated code, aliases/re-exports/dynamic paths, packages and discovered/skipped tests. No silent unparsed path or missing new-root scan. |
| Positive and intentional negative | Same legal entry succeeds; isolated one-rule violation is intercepted at the specified rule/location. Syntax failure, missing service/fixture, undiscovered tests or blocking everything are not successful rejection. Remove the mutation and rerun the positive. |
| Decision and writer | From normal entry to event provenance/definition/Runtime/operation/real writes and reverse to every caller; changing only a lawful test-definition destination must change the path, even if a hidden competing controller reaches the same final page. Inspect symbols where static tools cannot decide semantics. |
| Formal effects | Restricted-role real DB, direct and indirect functions/triggers/grants, atomic failure at each required write/commit boundary, original result/history/audit/handoff and authorized final readback. Same-ID dedup, different-ID version conflict and aggregate capacity need separate genuinely concurrent tests in both winner orders. |
| Recovery and actual send | Read/decode/save failure has zero commands; unknown retains K; lawful replay preserves exact original scope/content/basis with valid once-only send permission; success-plus-read-failure only rereads. Test stale actual dispatch under §6.3, not database uniqueness alone. |
| Presentation and authority | Necessary binding/disclosure omissions, fake result events, old visits/child results/session/account/target/version and hidden-mounted content must be rejected, while matching legal results still work. Keyboard/Back/cancel/reentry/native picker/storage and ordinary browser/tab paths are separate evidence. |
| Producer/consumer compatibility | Actual Rust output decoded by each supported App/Admin consumer, stable IDs/errors/null/omission/units/versions/languages and old pending history; changing display text cannot change formal decoding. API 200, type agreement or DB row does not prove real consumer effect/device storage/external success. |
| Maintainer and checker | Non-author finds decision/writer/tests by capability name, API or failure symptom and reverse from data. Independently compare changed checker/allowlist to original rule/negative cases; implementation-generated permits and author exemptions cannot validate themselves. |

Common source ENTRY-AC03–06 and ENG-AC01–10 retain their original identities and full requirements; Backend I1's 32 positions remain individually traceable in the 4C evidence coverage. DOC-20 consumes this technical contract without weakening any functional AC or substituting six roadmap examples for the whole universe. Architecture failure, functional failure and unverified evidence are reported separately; known bypass cannot be averaged away. Reproduce with exact source/diff/build/environment/commands/test names/counts, safe observations and limitations. Documentation, static/mock, integrated isolated DB, native device and real external evidence are not interchangeable. Only independently authorized work proceeds; ordinary within-boundary technical choices need no new Founder question. Repair the first unauthorized owner/capability, reconnect all callers, remove duplicate decisions and rerun original positive/negative cases—not rename/exclude/relax the check. No implementation or CI-effectiveness claim follows from this architecture document.

### 8.2 Security effects, protection verification and daily responsibility

For the accepted CF-0054 controls, distinguish **Security Verification** of the correct protected operation and required human work from **Protection Verification** that the checker/test detects a deliberately incorrect implementation. Keep independently sourced expectations, the legal positive, one-condition violation at the first required rejecting boundary and restoration evidence. A downstream rejection cannot excuse the first wrong permission; a successful signature, final page, API response or unchanged final business count cannot alone establish the required human proof or absence of an extra outbound call.

The Common Engineering guide uniquely holds the complete daily seven-protection execution requirements and R01–R06: scope, actual directory/dependency coverage, capabilities/writes, definitions/Schema, negative/actual-execution evidence, non-author review, and authorized CI/mainline delivery. Per-end guides carry differences; one protection appendix carries creation/rebuild/maintenance mechanisms. Ordinary development and ordinary independent review must be executable from Common and the applicable owner/end contracts without routine appendix reading. A protection-mechanism change/investigation uses affected appendix sections; a full rebuild owner reads four mains plus appendix. This allocates engineering responsibilities, not another documentation lifecycle, user action or manual.

Preserve both isolated and real-wiring R01–R06 evidence, each legitimate→specified violation→restored legitimate, with actual source/target/first rejection and independently observed effects. The six minimum examples do not replace the complete original functional/engineering/security/compatibility universe. Distinguish expected, discovered, actually executed, passed, failed, skipped and unverified named cases, with absent observations never recorded as zero. Record native prompt/input counts, current proof, credential issuance, permitted query, actual dispatch, external receipt and unique business effect separately under each owner's counts. A document-reading experiment, a mock verifier or a static guard does not prove device/backend/cloud or empty-repository protection effectiveness.

For implementation repositories, approved release evidence must bind the actual repository/PR/base/head/report and independent signer/source under their accepted protection contract. The candidate cannot replace its trusted checker or signing authority; reviewers cannot approve their own implementation. The existing documentation repository continues to use its own Documentation Development Workflow/publication CI: product v3 check names are not automatically transplanted here. DOC-20 owns acceptance evidence; the Domain owns product behavior and original AC, Common owns daily methods and the appendix explains rebuilding them.

## 9. Data, retention, and access

### 9.1 Data minimization

Architecture must minimize data crossing each boundary and preserve DOC-15 classification, approved purpose, displayability, masking, retention, owner, lineage, partner-sharing, and model-use constraints. DOC-16 does not decide whether a field is personal, payment, evidence, risk, KYC/KYB, operational, derived, or restricted data.

### 9.2 Operational expiry versus indefinite record retention

| Concern | DOC-16 rule |
| --- | --- |
| Operational usability | Tokens, sessions, attempts, authorizations, idempotency windows, Checkout workspaces, temporary capabilities, and other operational mechanisms may expire, close, invalidate, become unusable, or require restart under owner policy. |
| Record and audit fact | Expiry, closure, invalidation, or restart must not mean deletion, purge, destruction, anonymisation, de-identification, or loss of the related record or audit fact. |
| Founder retention rule | Indefinite retention remains the accepted product/governance direction, subject to DOC-15 and Legal/Privacy confirmation of lawful scope, required exceptions, restricted data classes and prohibited sensitive-data boundaries. |
| Secret minimization | Indefinite record retention does not require indefinite retention of ephemeral secrets, credentials, one-time values, or prohibited/unnecessary raw sensitive values. Retain the permitted record or audit fact separately from secret material that is not required. |
| Access and representation | Indefinite retention does not grant indefinite visibility. Approved access, masking, least privilege, legal hold, correction, security, privacy, and representation controls continue to apply. |

### 9.3 Privileged access

- Identify the actor, capability, approved purpose, and minimum data required at each boundary.
- Revalidate privileged actions against current authority and record audit evidence.
- Support, risk, compliance, and Admin views must preserve owner masking and must not expose raw PAN or card-verification values.
- DOC-22 executes only owner-permitted actions and does not define product, payment, privacy, security, risk, notification, or retention policy.

## 10. Security & Compliance by Design

Every DOC-16 architecture decision must consider applicable ISO/IEC 27001-aligned information-security controls, PCI DSS requirements where applicable, privacy and approved-purpose access, payment authorization, evidence, payee verification, risk, anti-cashout, reconciliation, audit, supplier/shared responsibility, secure development, change control, incident response, recovery, observability, and testability.

Security principles:

- minimize sensitive-data and payment-data exposure by design;
- re-evaluate identity, authorization, classification, and purpose at trust boundaries;
- enforce least privilege and segregation of duties;
- do not copy credentials, secrets, one-time values, raw PAN, or card-verification values into logs, analytics, handoffs, examples, or test data;
- fail closed for authorization and sensitive access while preserving safe recovery;
- preserve auditability without exposing restricted values;
- treat provider and partner responsibilities as shared-responsibility boundaries;
- require security review for changes affecting trust, payment-data exposure, authentication, authorization, secrets, privileged operations, or potential PCI scope.

DOC-16 must not claim ISO/IEC 27001 certification, PCI DSS compliance, PCI DSS scope elimination, regulatory approval, provider approval, production readiness, implementation completion, or successful control operation from documentation design alone.

### 10.1 Responsibilities for explicitly selected security controls

Consume DOC-19 Section 5.1's adopted requirements without choosing further providers, constants, protocols or product rights. A protected-key/device or renewal credential is not payer authorization, a staff login is not an action grant, and decryption is not a privacy permission.

| Responsibility | Required architecture boundary |
| --- | --- |
| Native key use and current proof | Client Platform owns native key protection and the actual authentication-bound operation. The proper Module privately handles request/result contracts; Session alone adopts the matching current login/generation result. Access verifies enrollment, possession, the actually established attestation properties and current proof. Renderer, Runtime or a success flag cannot manufacture any of those facts. |
| Eligible renewal and revocation | Session coordinates only the same logical device/login's authorized renewal; Access owns one-successor issuance/conditional Refresh Token rotation, reuse classification and current revocation. Separate legitimate concurrency/lost reply from abnormal reuse, preserve original-result recovery and both revocation orders. Ordinary renewal causes zero human prompts and cannot replay a business command or extend Fast Login eligibility. |
| Staff authentication and action authority | Access handles all-staff password/TOTP, binding, login and invalidation; Staff owns grants/revocations/scopes/history; each business operation checks the current action/object/field purpose. Client Permissions only consumes the result. No role, stale tab, credential or independent-review claim grants another capability. |
| Envelope/key-management interface | Backend privacy/authority checks precede the smallest authorized decrypt/projection. Keep KMS-specific implementation behind the replaceable CardMore-managed key-management interface; business modules and frontends do not receive a generic vendor client or decryption capability. This requires no new directory, empty wrapper or extra KMS provider. |
| Query, history and recovery | Preserve the owner-authorized query/matching/filter/sort/page/count/report/reconciliation/export contract under encryption and zero encryption-added human actions. No raw plaintext duplicate, exact-only downgrade, query-error-as-zero, key-loss bypass or blind replay. Protect derived copies and old-version reads through rotation/migration/backup recovery before lawful old-key retirement. |
| Automation and privileged environments | AI tools receive only authorized task capabilities. Isolate candidate/application execution from independent signing and cloud-deployment authority; limit identity, network, data and external effects by purpose. No passing report or mutable allowlist creates permission. |

Actual platform/provider/DB-role, key-management, user-visible and recovery evidence is still required. DOC-19 controls exact accepted security scope; DOC-15 controls access/retention; DOC-18 controls business-recording meaning without selecting representation; DOC-20 controls the evidence contract. These architecture requirements adopt no physical schema, API, cipher, token lifetime, recovery entitlement or deployment supplier.

## 11. Deployment and environment principles

The bounded adopted stack for the fresh implementation is:

| Responsibility | Adopted direction |
| --- | --- |
| Mobile App for iOS and Android | React Native / Expo with TypeScript |
| Staff Admin interface | React / TypeScript / Vite, Tabler as the sole rebuilt Admin visual standard |
| Modular backend | Rust / Axum, preserving the cohesive modular-core and evidence-based isolation posture |
| Database | PostgreSQL, without selecting physical schema, version, hosting or persistence mechanisms |

These selections do not choose a cloud vendor, deployment/runtime hosting service, dependency or database version, navigation library, message broker, container/orchestration platform, PSP/acquirer, exact service count, or numerical SLO/RTO/RPO value. Remaining choices follow delegated technical ownership unless their material cost, schedule, scope, or residual-risk effect requires Founder acceptance. The selected frameworks and database do not prove implementation, provider connectivity or production readiness.

Later selections must preserve environment separation, controlled promotion, least privilege, secret minimization, traceable configuration, safe recovery or rollback, observability, audit evidence, provider responsibility evidence, classification, masking, retention, and testability.

Before the first cloud deployment, including a cloud test deployment, implement and verify DOC-19 Section 5.1.4's OIDC/equivalent short-lived deployment identity. Local-only work needs no premature cloud credentials. Bind the allowed issuer/audience/repository/branch/workflow/environment and give only the designated job's short-lived permissions; ordinary tests, unmerged PRs and development agents receive no production deployment capability. No long-lived cloud deployment key in source/Secrets is a normal or fallback channel. Deployment authority does not include customer-data decryption, financial execution or trust administration, and a credential is not release permission. Test and production evidence are distinct; no cloud supplier or current deployment is selected or claimed here.

Migration, evolution, backfill, compatibility and recovery must preserve the minimum record, history, query and permitted Admin capabilities required by their owners and preserve financial effects and their explainable history. Evidence must cover applicable change and recovery paths; this does not select a storage, migration, deployment or implementation mechanism.

A code, configuration, provider, infrastructure, or deployment change that affects an accepted DOC-16 boundary must map to the relevant owner, security, privacy, compliance, test, operational, and evidence requirements. This Draft authorizes no implementation, infrastructure creation, provider onboarding, or release.

## 12. Cross-document owner contracts

| Owner | DOC-16 handoff | DOC-16 must not define |
| --- | --- | --- |
| DOC-01 / DOC-05 | Product identity, MVP boundaries, actors, business requirements, and prohibited-product rules | New product scope, commercial rules, or outcomes |
| DOC-06 family | Routes, journeys, user actions, display, failure, and handoffs | New routes, screens, user-facing statuses, or UX behavior |
| DOC-07 / DOC-08 | Outcome, Message, CTA, authorization, notification, delivery, and preference contracts | Copy, disclosure, notification policy, or delivery mechanics |
| DOC-09 | Payment Domain ownership, semantic conditions, invariants, Provider Submission/Confirmation meaning, Payment, Application, Checkout, and instruction boundaries | Provider mechanics, schemas, machine states, payout timing, or new payment semantics |
| DOC-10 / DOC-11 | Settlement, payout, reconciliation, refund, cancellation, dispute, chargeback, reversal, and adjustment handoffs | Downstream financial lifecycle or adjustment policy |
| DOC-12 / DOC-14 | Evidence, verification, risk, AML, fraud, and control boundaries | Evidence rules, risk thresholds, or compliance decisions |
| DOC-15 | Classification, masking, approved-purpose access, retention, deletion/legal hold, and privacy boundaries | Privacy policy or replacement retention duration |
| DOC-17 | Provider-specific APIs, capture, authorization, callbacks, queries, credentials, data transfer, and environments | Provider names, capabilities, API contracts, or integration schemas |
| DOC-18 | Reviewed business recording, explainability, history, lineage, audit meaning, reporting obligations, and owner handoffs | Schemas, machine states/events, fields, identifiers, persistence mechanisms, database-product selection beyond the already adopted PostgreSQL direction in Section 11, idempotency representation, or reporting implementation. The PostgreSQL choice approves none of those details; schema, representation, mechanisms and implementation remain future separately authorized work |
| DOC-19 | Authentication, protected-value, token/reference, session/device, access-enforcement, privileged-operation, secure-boundary, telemetry and verification-handoff controls, including only its expressly adopted scoped selections | Any additional unselected security constant, protocol, credential/provider mechanism, schema/event, implementation choice or final PCI scope determination |
| DOC-20 / DOC-21 | Test, UAT, monitoring, incident, support, escalation, and operational evidence | Test cases, release approval, runbooks, or incident policy |
| DOC-22 | Owner-permitted administrative execution, queues, review, overrides, and access logging | Admin policy, generic disposition authority, or domain truth |
| DOC-99 | ISMS policy, secure development, supplier, access, cryptography, logging, and incident-policy references | ISMS policy content or certification conclusion |

## 13. Technical delegation and Founder escalation

### 13.1 Delegated technical decisions

Technical owners may analyze and recommend cloud/hosting and environment realization within the adopted stack, physical isolation, provider mechanics, PCI assessment method, data and event representation, security mechanisms, availability/recovery targets, deployment/release mechanisms, and evidence formats within their ownership. The selected stack in Section 11 is not an open choice. They must state the recommendation, rationale, alternatives rejected, business impact, risk if rejected, standards considered, evidence required later, and delegated choices.

### 13.2 Founder escalation triggers

Escalate through the applicable Proposal or approval gate only when a matter changes accepted business/product requirements, materially changes scope/budget/schedule/commercial trade-offs, requires material residual-risk acceptance, exposes an unresolved conflict that professional owners cannot resolve, requires an exception to the accepted payment-data or trust boundary, creates a new owner or governance decision, or has a material cost/schedule/scope/residual-risk effect that belongs to the Founder.

Do not escalate ordinary technical choices merely because they are important. Do not hide a material Founder decision as an implementation detail.

### 13.3 Future technical decision format

If a genuine unresolved technical decision later needs Founder input, record: Business requirement; Professional recommendation; Why recommended; Alternatives rejected; Business impact; Risk if rejected; Standards considered; Evidence required later; Founder decision required; Technical decisions delegated. This format is applied within the owning document or handoff and does not create a new governance layer.

## 14. Assumptions and open questions

| ID | Assumption or question | Owner and later route |
| --- | --- | --- |
| `ASM16-001` | Accepted product and payment requirements remain the authoritative inputs in Section 2.4. | Product and domain owners; material change returns through the lifecycle. |
| `ASM16-002` | Provider-controlled card-data capture and tokenization remains the default. | DOC-09, DOC-17, DOC-19, Payments, and Security; exception requires a new Proposal. |
| `ASM16-003` | DOC-17 defines later provider mechanisms, DOC-18 supplies the reviewed business-recording contract, future separately authorized Engineering/Data work defines exact representation, and DOC-19 supplies its security-control contract plus only expressly adopted scoped selections; unselected security detail remains Open. DOC-16 consumes rather than invents these owner requirements. | Respective owners. |
| `ASM16-004` | Indefinite retention remains the accepted product/governance direction subject to DOC-15 and Legal/Privacy lawful-scope, exception, restricted-class and prohibited-sensitive-data controls, while secret minimization still applies. | DOC-15, DOC-18, and DOC-19. |
| `OQ-16-001` | What cloud, hosting, deployment/runtime environment strategy implements the adopted stack while satisfying the architecture and evidence requirements? | Engineering / Architecture; DOC-16 and DOC-21; Section 11 settles the stack, not these remaining choices. |
| `OQ-16-002` | What evidence threshold justifies a separate process, deployment, or security boundary? | Engineering / Architecture / Security / Operations; DOC-16. |
| `OQ-16-003` | Which provider and integration mechanics implement the accepted payment-data boundary? | Payments / Engineering / Security; DOC-17 and DOC-19. |
| `OQ-16-004` | What final payment-card data environment scope and PCI assessment method apply? | Security / Compliance / Payments; DOC-17/DOC-19 and assessment. |
| `OQ-16-005` | What data, persistence mechanism, machine-state, event, correlation, and reporting representation implements these contracts using the adopted PostgreSQL direction while preserving DOC-18's reviewed business meaning? | Engineering / Data under separate future authority; DOC-18 supplies business inputs only; the database choice does not settle schema or representation. |
| `OQ-16-006` | What availability, recovery, monitoring, incident, support, and reconciliation evidence is required for each later release? | Engineering / Operations / QA; DOC-20/DOC-21. |
| `OQ-16-007` | What authentication, access, secret, session, encryption, and privileged-operation mechanisms implement the boundaries? | Security / Engineering; DOC-19. |
| `OQ-16-008` | Does a later technical selection create a material Founder cost, schedule, scope, or residual-risk decision? | Engineering / Architecture / Project Owner; return to Proposal or approval if triggered. |

These items are owner-backed deferred detail, not permission to invent answers in DOC-16.

## 15. Decision coverage and acceptance criteria

| Decision or input | Prose and tables | Diagram or handoff | Acceptance IDs |
| --- | --- | --- | --- |
| `DOC16-FD-01` | Sections 3 and 4 | Sections 3.3, 4.2, and 12 | `ARC16-AC-001`, `ARC16-AC-002` |
| `DOC16-FD-02` | Section 5 and owner contracts | Sections 3.3, 5.3, and 12 | `ARC16-AC-003`, `ARC16-AC-008` |
| `DOC16-FD-03` | Sections 6 through 8 | Sections 6.3, 6.4, 7, and 12 | `ARC16-AC-004`, `ARC16-AC-005`, `ARC16-AC-006` |
| `DOC16-FD-04` | Sections 1, 2, and 12 | Sections 3.3 and 12 | `ARC16-AC-007` |
| `DOC16-FD-05` Stage 8 Draft authorization provenance, not an architecture requirement | Section 2.2 and Section 16 | DOC-16-only writable boundary; DOC-17 through DOC-19 and all other files protected | `ARC16-AC-007`, `ARC16-AC-009` |
| Founder Technical Governance Principle | Sections 2.3 and 13 | Sections 12 and 13 | `ARC16-AC-007`, `ARC16-AC-008` |
| Expiry and retention clarification | Section 9.2 | Sections 8 and 9 | `ARC16-AC-006` |
| Non-invention boundary | Sections 1, 5.2, 6.2, 10, 11, and 12 | DOC-17 provider/API handoff; DOC-18 business-recording handoff plus separately authorized future schema/event/persistence work; DOC-19 scoped security-control source with unselected details Open | `ARC16-AC-009` |
| Accepted stack and4C declarative/Schema responsibility replacement | Sections 2.5, 4.3, 11, 13 and 14 | Implementation-repository map and owner contracts, not a second canonical code tree | `ARC16-AC-010` |
| Flow coordination and single session authority | Sections 4.3 and 4.4 | DOC-06B route/caller rules, DOC-15/DOC-19 controls and DOC-20 evidence | `ARC16-AC-011` |
| One editable configuration source and effective basis | Section 4.5 | DOC-18 historical basis, DOC-22 permitted execution and DOC-20 evidence | `ARC16-AC-012` |
| Eligible versioned App copy | Section 4.6 | DOC-07 Section 17, DOC-22 permitted execution and DOC-20 evidence | `ARC16-AC-013` |
| Four finalized 2026-12-14 guides and preserved independent operational evidence | Sections 2.5 and 4.7 | Sections 8 and 12; DOC-15/DOC-18/DOC-19/DOC-20/DOC-21/DOC-22 retain their distinct owner handoffs | `ARC16-AC-006`, `ARC16-AC-007`, `ARC16-AC-008`, `ARC16-AC-009`, `ARC16-AC-010`, `ARC16-AC-011` |
| Bounded notification/result/feedback responsibilities | Sections 2.5 and 4.8 | Sections 6 and 12; DOC-08 policy, DOC-22 permitted staff operations, DOC-18 history and DOC-15/DOC-19 controls | `ARC16-AC-005`, `ARC16-AC-009`, `ARC16-AC-011`, `ARC16-AC-013` |
| Mobile UI principle / prior pending Schema and recognizable-control integration | Sections 2.5 and 4.3 | DOC-20 Section 4.9; Engineering owns concrete arrangement, naming and supplemental UI counterexamples; source publication and actual implementation evidence remain distinct | Existing `ARC16-AC-010`, `ARC16-AC-011`; no new product AC |

| ID | Acceptance criterion |
| --- | --- |
| `ARC16-AC-001` | DOC-16 states a cohesive modular core by default and evidence-driven isolation without committing to full microservices; inspectable module contracts and dependency direction prevent private-boundary bypass and cycles, with discoverable reusable conventions and reasoned, tested exceptions. |
| `ARC16-AC-002` | Context and trust boundaries cover public/client, authenticated, authoritative domain, provider-controlled card-data, privileged operations, and data/audit/analytics concerns without inventing deployments. |
| `ARC16-AC-003` | The canonical provider-controlled card-data capture and tokenization boundary is consistent, distinguishes provider token/reference values and approved masked metadata, and prohibits raw PAN or card-verification values in CardMore systems by default. |
| `ARC16-AC-004` | A necessary shared-local command has one coordinator using participants' public capabilities/same transaction, each retaining own decision/write authority and no private cross-owner SQL or nested commit. Required effects/history/receipt/audit/handoff co-commit or roll back. Independently completing domains use durable handoff; no external/provider distributed atomicity is assumed. |
| `ARC16-AC-005` | Cross-boundary handoffs are durable, retryable, idempotent, correlated, auditable, recoverable, and reconcilable, and never replace or silently rewrite authoritative truth. Section 4.8 keeps any required later communication obligation reliable with its source effect, with receiving-owner duplicate/recovery treatment and no selected mechanism. Work claim is not dispatch permission: §6.3 requires stale-worker handoff tests at actual send points and zero unauthorized extra outbound calls, separately from internal effect uniqueness; no presumed external deduplication. |
| `ARC16-AC-006` | Normal, duplicate, timeout, late-confirmation, failure, recovery, reconciliation, stale-projection, administrative, operational-expiry, and indefinite-retention paths are addressed; applicable migration, evolution, backfill and compatibility preserve owner-required record, history, query, permitted Admin capabilities and financial effects. Section 4.7 evidence independently verifies normal and classified-error log coverage outside business-database availability, database-unavailable capture and recovery of the same report with its original reference, capture time and known actor, and owner-controlled safe content, current access and operational use. Logs and reports do not replace authoritative facts or business history; no carrier, schema or operating-effectiveness claim is inferred. |
| `ARC16-AC-007` | Owner contracts, protected scope, technical delegation, Founder escalation triggers, assumptions, open questions, later routing and versioned code-repository Coding Standard, Pattern Library and Agent Rules responsibilities are explicit without creating a new canonical product document. |
| `ARC16-AC-008` | Security & Compliance by Design covers least privilege, segregation of duties, minimization, ISO/IEC 27001 and PCI DSS consideration, shared responsibility, and no certification/compliance claims from design alone. |
| `ARC16-AC-009` | Apart from the explicitly adopted stack and PostgreSQL direction, DOC-16 invents no provider mechanics, API contracts, schemas, event names, persistence mechanisms, security constants, routes, statuses, permissions, or implementation completion. |
| `ARC16-AC-010` | Sections 4.3/4.7/8.1/11 carry all four finalized-guide responsibilities: separate declarative App/Admin definitions and local UI Schema; one shared pure TypeScript Runtime; restricted composition/host/UI/Module/Session/Workspace; Tabler-only Admin; named Rust/private repositories/operation-level and actual DB authority, coherent reads, simplest justified data relations, one-writer evolution and complete direct/indirect trace. Expected map, real code/DB and consumers/tests agree; old R14/history are not new implementation evidence. |
| `ARC16-AC-011` | Sections 4.3–4.4/8.1 are testable from real entry and reverse writes: only Runtime advances/returns once under pure Flow definitions; Screen/Page/Renderer/Composition/Navigation have no competing branch; current matching scope and restricted event provenance govern every callback/send. Verify ordinary browse without fake parent, initial controlled reads, trusted presentation/consent/approval separation, lawful login generation handover, two callers/Back/child/pending/reentry, necessary storage failure zero-send, old reply arrival with zero effect, refresh-only after success, hidden-page cleanup and actual send/effect counts, with legitimate positive controls. |
| `ARC16-AC-012` | Each setting and effective scope has one editable source and one effective consumer basis; readers/caches are not editors. Source migration disables the former writer before enabling replacement, rollback publishes a new version, and issued deadlines, revocation and historical facts remain protected. Explicitly authorized Admin editing requires later permission/validation/publication/readback/real-consumer/audit/rollback evidence without new authority or weakened fixed gates. |
| `ARC16-AC-013` | Eligible already owner-approved Copy/Locale publication, compatible immutable versions, one-source offline reading, safe malformed/incompatible handling, current-material-content failure, old-App compatibility and new-version rollback are explicit. Typed business Outcomes remain separate from published presentation; no remote workflow, policy, permission or financial authority is introduced, and original material-content/history bases remain preserved. |

## 16. Draft boundary and handoff

This Draft hands off through the canonical Documentation Development Workflow using the applicable current Founder authorization and required independent review evidence. Stage 9 must independently confirm or refute substantive completeness against the accepted decisions, current task-context Draft Control Record and authoritative owner documents. Historical review or authorization does not automatically cover a later revision.

Drafting implements only the accepted additions in Section 2.5, including the 4C carry of all four finalized2026-12-14 guides in §§4.3–4.7, refined local-coordinator/dispatch contracts in§6, and CF-0054's bounded responsibilities/evidence in Sections 8.2, 10.1 and 11 consuming DOC-19 Section 5.1's expressly selected controls and conditions. Original R7 handoff remains historical; no further Founder decision is introduced. Provider selection and mechanics, PCI assessment, data/event representation, unselected security details, infrastructure, numerical availability/recovery targets and actual operational evidence remain delegated or open with the owners in Section 14. Documentation does not authorize implementation or establish actual App, backend, Admin, native-platform or operational results.

The bounded Section 4.8 notification interface is also within the later accepted additions identified in Section 2.5; it does not broaden those delegated/open technical choices or turn the derived contract into operating evidence.

The Founder adopted the bounded two-owner Mobile UI amendment in Section 2.5 after its substantive independent review. It integrates the applicable previously pending principles, not automatic adoption of the old candidate as a whole. Observable acceptance remains with DOC-20 Section 4.9 and actual implementation evidence with its authorized owner. The confirmed direction does not fix final Design values, responsive support limits, code/checker mechanics, project migration, new business behavior or phase02 permission.

`DOC16-FD-05` remains original Stage 8 Draft authorization provenance only. It did not authorize Stage 9 Review, Stage 10 or later work, DOC-17 through DOC-19 edits, records, Git action, implementation, or production use; current task authority is separate as stated in Section 2.2.

## 16A. Bills-tier architecture handoffs

DOC-16 consumes the accepted Bills Tier 1/2/3, C1/G1/G2 and highest-tier precedence semantics without defining their product policy. DOC-09 remains the owner of Payment admission and Checkout execution; DOC-12 owns Evidence qualification; DOC-14 owns risk outcomes; DOC-10 owns destination and Payout; DOC-18 owns the reviewed business-recording and explainability handoff; and later technical representation requires separate Engineering/Data authority. A Tier 3 Checkout Workspace may be prepared as non-executable context before owner-approved Evidence and approval; no executable authorization, Provider Submission or confirmed Payment may occur before that admission boundary. C1/G1/G2 evaluation and correction handoffs must preserve local authority, durable asynchronous handoff, idempotency, auditability and reconciliation without this document selecting concurrency, normalization, queue, event, schema or algorithm mechanisms.

## Version History

Version-history wording records authoring-time status and scope, not the current adoption/publication state. The bounded 0.10.0 Mobile UI, 0.11.0 Library Step 4A and 0.12.0 Instance Binding amendments have their respective independent-review and Founder-adoption evidence. Their original candidate/review-pending rows and source dates below remain capture-time history. The formal document remains Draft; actual commit/publication identities and the current publication date are recorded through the governed records.

| Version | Date | Owner | Change |
| --- | --- | --- | --- |
| 0.12.0 | 2026-12-31 | Engineering / Architecture | Unpublished CF-0066 Step 6 candidate: per-use record/instance binding, original-target activation and cross-time read/confirmation/history responsibilities under the existing client architecture. Status and existing owners remain unchanged; no released implementation, product-policy or phase02 claim. |
| 0.11.0 | 2026-12-29 | Engineering / Architecture | Unpublished Library Step 4A candidate: fixed-display Block definition and separately evidenced Founder-designated shared-standard qualification before business Screens; preserves existing formal-user paths, purity/container boundaries and distinct Library/business evidence. No implementation, Design pin, adoption or phase02 authority. |
| 0.10.0 | 2026-12-21 | Engineering / Architecture | Unpublished review candidate over published0.9 and preserved local pending work: integrates one Schema/Renderer, pure-description reuse, recognizable-control integrity and confirmed Mobile capability/composition/theme/preview principles; keeps Admin and all business/security authorities, no paths, parameters, implementation or Design adoption. Prior0.8 provenance retained; this candidate needs its own review. |
| 0.9.0 | 2026-12-21 | Engineering / Architecture | CF-0054 HEAD-based candidate from published0.7: scoped security/renewal/KMS/deployment/AI responsibilities and separate security/protection evidence. Prior unpublished0.8 Schema/control candidate remains separately preserved, not adopted or included by this amendment. |
| 0.8.0 | 2026-12-17 | Engineering / Architecture | Unadopted scoped candidate: clarified one local Schema/Renderer entry, optional pure-data reuse and recognizable-control intent/effect integrity; no directory, product, implementation or Design adoption. |
| 0.7.0 | 2026-12-16 | Engineering / Architecture | 4C candidate: complete four finalized engineering-guide responsibility contracts, declarative clients/shared Runtime/local Schema, Tabler, local coordination, real DB authority/evolution and stale-dispatch verification. |
| 0.6.0 | 2026-12-10 | Engineering / Architecture | Made the existing domain-result/common-notification/App-feedback/Flow responsibilities and required durable communication handoff explicit, with owner, history, compatibility and role-guide boundaries; selected no new service, schema, provider or mechanism. |
| 0.5.0 | 2026-11-28 | Engineering / Architecture | Recorded the new Section 4.7 R7 role-guide, Admin, Backend and operational-evidence handoff, accepted-input provenance and explicit owner/acceptance coverage; applied the DOC-00 Minor-version rule while preserving Draft status and deferred technical choices. |
| 0.4.0 | 2026-11-20 | Engineering / Architecture | Recorded the bounded adopted stack, UI-first responsibility/Flow/session contracts, single editable configuration source and eligible versioned App-copy architecture, with owner handoffs, acceptance and remaining implementation/evidence boundaries. |
| 0.3.0 | 2026-11-16 | Product Documentation Team | Added bounded module contracts, shared engineering guidance, diagnostic and evolution principles; aligned the current name and DOC-01 title reference. |
| 0.2.2 | 2026-08-27 | Engineering / Architecture | Distinguished DOC-18's reviewed business-recording and explainability handoff from separately authorized future technical representation without selecting schemas, events, persistence, or implementation. |
| 0.2.1 | 2026-08-21 | Engineering / Architecture | Aligned DOC-19 handoffs with the reviewed mechanism-neutral security-control contract while preserving open provider, representation, security-mechanism, and professional PCI decisions. |
| 0.2.0 | 2026-08-19 | Stage 11 Alignment: synchronized accepted Bills-tier, Rent, owner-handoff, projection, retention and non-invention meaning without adding implementation detail. | Stage 11 alignment evidence |
| `0.1.1` | `2026-08-14` | Engineering / Architecture | Stage 8 bounded traceability correction: recorded `DOC16-FD-05` only as DOC-16-only Draft authorization provenance, with no Stage 9, Stage 10 or later, DOC-17 through DOC-19, records, Git, or implementation authority; mapped `ARC16-AC-009` to existing non-invention requirements and DOC-17/DOC-18/DOC-19 handoffs; added DOC-21 monitoring, incident, support, and operational evidence handoff without transferring DOC-15 retention ownership. |
| `0.1.0` | `2026-08-14` | Engineering / Architecture | Stage 8 Draft implementing accepted `DOC16-FD-01` through `DOC16-FD-04` and the Founder Technical Governance Principle; established architecture, trust-boundary, payment-data, transaction/handoff, reliability, evidence, security/compliance, retention, owner-contract, delegation, and acceptance requirements. |
