---
document_id: DOC-16
title: Technical Architecture Specification
version: 0.6.0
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
last_updated: 2026-12-10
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
| **Version** | `0.6.0` |
| **Status** | Draft |
| **Owner** | Engineering / Architecture |
| **Reviewers** | Engineering Lead<br>Architecture Lead<br>Payments Lead<br>Security Lead<br>Privacy Lead<br>Data Lead<br>Operations Lead<br>Compliance Lead |
| **Approvers** | Project Owner<br>Engineering Lead<br>Security Lead<br>Compliance Lead |
| **Last Updated** | `2026-12-10` |
| **Classification** | Internal |
| **Related Documents** | DOC-00 Documentation Governance<br>DOC-01 Product Overview & Positioning<br>DOC-04 Compliance Control Framework<br>DOC-05 Master PRD & Feature Requirement Index<br>DOC-06 User Journey, UX Flow & Service Blueprint<br>DOC-07 Content, Disclosure & User Authorization Specification<br>DOC-08 Notification, Receipt & Communication Specification<br>DOC-09 Payment Domain Architecture<br>DOC-10 Payout & Reconciliation<br>DOC-11 Refund, Cancellation & Chargeback<br>DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification<br>DOC-13 Promotion Engine, Coupon, Voucher, Referral & Membership Specification<br>DOC-14 AML, Anti-Cashout, Fraud, Dynamic Auth & Risk Control Specification<br>DOC-15 Privacy, Data Protection & Record Retention Specification<br>DOC-17 API & Third-party Integration Specification<br>DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification<br>DOC-19 Security, Tokenization, Authentication & Admin Control Specification<br>DOC-20 Testing, UAT & Go-Live Checklist<br>DOC-21 Monitoring, Incident Response & Operational SOPs<br>DOC-22 Admin Management Dashboard & Operations Workflow<br>DOC-99 ISMS Policy Library |

> This document remains a Draft. Its earlier architecture baseline passed Stage 9; later revisions require their own review under the canonical Documentation Development Workflow. It is not Approved and does not establish production readiness, provider approval, regulatory approval, ISO/IEC 27001 certification, PCI DSS compliance, or PCI DSS scope elimination.

## 1. Purpose, scope, and ownership

DOC-16 translates accepted CardMore product, payment, risk, privacy, compliance, and operational requirements into technical architecture posture, the bounded adopted stack in Section 11, and owner contracts. The stack selection does not select an external provider or deployment service.

It owns system context, trust boundaries, modular architecture, client/application responsibility boundaries, evidence-based isolation, local transaction and cross-boundary handoff principles, controlled configuration and published-content architecture, reliability, recovery, reconciliation, observability, technical evidence obligations, and technical owner routing.

It does not define provider APIs, schemas, event names, persistence mechanisms beyond the adopted PostgreSQL choice, authentication protocols, cryptographic constants, deployment products, implementation code, product routes, user-facing copy, or detailed domain rules.

| DOC-16 owns | Primary owner elsewhere |
| --- | --- |
| Architecture posture, context, trust boundaries, module/deployment principles, handoffs, reliability, recovery, observability, and technical evidence obligations | Product scope and user behavior: DOC-01, DOC-05, DOC-06, DOC-07, DOC-08 |
| Architecture-level payment-data boundary | Payment semantics and monetary invariants: DOC-09 |
| Architecture-level provider, recording, representation, and security handoffs | Provider mechanics: DOC-17; reviewed business-recording/explainability contract: DOC-18; exact technical data/event representation: future separately authorized Engineering/Data work; mechanism-neutral security-control contract: DOC-19 |
| Architecture-level privacy, access, retention, and evidence constraints | Privacy policy: DOC-15; acceptance: DOC-20; operations: DOC-21; Admin execution: DOC-22 |

Engineering / Architecture is the primary owner. A handoff is complete only when the receiving owner can define its detail without DOC-16 silently supplying it.

## 2. Accepted inputs and non-reopening rule

### 2.1 Founder decisions implemented

| Decision | Accepted direction | DOC-16 representation |
| --- | --- | --- |
| `DOC16-FD-01` | Risk-isolated modular architecture; cohesive modular core by default; isolate only where evidence justifies it; no full-microservices commitment | Sections 3 and 4 |
| `DOC16-FD-02` | Provider-controlled card-data capture and tokenization; CardMore systems do not receive, process, transmit, or retain raw PAN or card-verification values under the current provider-controlled boundary | Section 5 |
| `DOC16-FD-03` | Each authoritative owner commits local state and invariants atomically within its own boundary; no cross-owner single transaction; durable retryable idempotent handoffs with correlation, auditability, recovery, and reconciliation | Sections 6 and 7 |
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

The Founder-authorized 2026-11-20 update adopts the stack in Section 11 and the UI-first responsibility, Flow coordination, single-session-authority, single-editable-configuration-source and eligible versioned App-copy contracts in Section 4. These additions preserve the existing modular core, trust boundaries, domain owners and protected controls. They do not authorize a new route, domain state, permission, authentication factor, external provider, exact API or schema, implementation, deployment, or readiness claim.

The separately Founder-authorized R7 closeout, reaffirmed on 2026-11-28, also records the bounded Admin and Backend role-guide and operational-evidence handoff in Section 4.7. It requires durable normal/error logging independently of the business database and safe recovery of the original error report basis during database unavailability. These are architecture responsibilities and evidence obligations, not selection of the log carrier, format, schema, deployment, provider or implementation, or permission for generic staff access.

The Founder-authorized 2026-12-10 notification integration makes the existing source-result, common-notification, App-feedback and Flow responsibilities explicit in Section 4.8. DOC-08 remains the communication-policy owner and DOC-22 the source of the bounded system-content and scoped-history operations. This adds no service/deployment, physical table, event taxonomy, outbox, provider or new session/Flow authority.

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

### 4.3 UI-first client and application responsibilities

The Mobile organization is UI-first: a maintainer can locate a complete page through its presentation home and trace its actions to capability-owned behavior, authoritative backend processing, data or external effects, and tests. These are responsibilities, not mandatory classes, a file per role, or a second product-domain ownership model.

| Responsibility | Required boundary |
| --- | --- |
| Pages and shared presentation | Pages own presentation, input and explicit data/action interfaces; page-private blocks remain nearby. Shared layouts own applicable safe-area, scroll, keyboard and footer policy; shared components own genuinely reusable interaction and accessibility. A page may collect short-lived secret input for its owning operation, but does not own stored session/device secrets, endpoint construction or authoritative business decisions. |
| Navigation and external entry | One effective mapping connects a legitimate step or intent to an already owner-defined page and handles platform Back or external entry. Pages and navigation must not maintain competing next-step decisions. |
| Reusable Flow coordination | Shared coordination owns task-run position, actual-path history, bounded parent/child calls and recovery mechanics. Each capability owns its Flow definition, decisions and effect coordination. Definitions and shared coordination do not import page implementations or decide backend results. |
| Session authority | One application owner coordinates shared session authority, account switching, invalidation of old authority, operation locking and pending completion/revocation. Other responsibilities consume narrow interfaces rather than duplicating that authority. Exact generations, locks, timers and security mechanisms remain implementation detail under the applicable owners. |
| Capability behavior | Keep capability-specific definitions, hooks, clients, runtime shape validation, models, operations and private storage together where needed. Backend authorization, eligibility, invariants and authoritative writes remain mandatory. |
| Common mechanisms | Share HTTP transport, explicit transport errors and genuinely shared platform adapters; the session owner wires authentication. Endpoint-specific clients stay with the capability. Shared foundations must not import private feature behavior or become a catch-all for unrelated rules. |
| Staff, backend and contracts | React staff presentation calls purpose- and permission-checked backend operations. Rust/Axum handlers translate and validate the request envelope; the responsible domain operation owns rules, calculations, permissions and authoritative effects. Client-facing contracts distinguish public and staff use and preserve consumer compatibility; format validation is not business authorization. |

The implementation repository's discoverable map and standards must match actual code and test discovery, including Page -> navigation/Flow -> capability client/operation -> backend owner -> data/effects -> tests. A source move must not hide an untested responsibility or leave a competing implementation behind an old path.

### 4.4 Flow boundaries, asynchronous results and safe return

Choose a Flow boundary by considering substantive functional volume, genuine reuse and total integration cost together. Functional volume includes validation, effects and recovery, not just pages; integration cost includes input/result contracts, caller return, ownership, lifetime, migration and tests. A coherent task may justify a Flow with one entry. A shared field or similar page may need only a component or page variant; do not create a Flow per input, summary, success, empty or error state.

Registration remains one coherent task including its PIN, consent and Done variants; identity verification may be composed from its existing lawful callers. Single/Split payment variants remain within the applicable payment task unless the domain requires another boundary. These placement examples do not change product sequence, proof purpose, route identity or payment semantics.

- Flow events produce a legitimate position or navigation intent, with one effective next-step decision. Back follows the actual traversed branch rather than a presumed linear sequence.
- Child completion, cancellation or a pending backend result returns only the permitted parent/caller context; it does not establish eligibility or turn unknown work into failure or success.
- After asynchronous work, recheck the current run, account, step and authority before affecting presentation. A late reply cannot restore invalidated account/session context or verify changed data.
- Back or UI exit does not undo submitted work. Entering, resuming or animating a page must not silently start or replay an effect. Preserve original-operation references outside ordinary UI cleanup so an unknown result can be reconciled under its owner.
- Keep credentials and other secrets out of general Flow state. Recovery validates scope, applicable versions, time and current authoritative facts before selecting a safe position; preserved navigation is not preserved authorization.
- Where a navigation implementation keeps hidden pages mounted, verify required remasking, temporary-file cleanup and resumed reads explicitly rather than relying on unmount.

DOC-06B and the applicable route/domain owner retain permitted entry, return and resolution behavior; DOC-15/DOC-19 retain privacy and security constraints. No Flow API, machine-state enum, storage schema or new route is selected here.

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

### 4.7 Admin and Backend implementation handoff

The CardMore R7 implementation handoff expresses these architecture responsibilities in four role guides. The common guide gives source, change and verification rules. The App guide describes the UI-first structure and Flow Engine. The Admin guide applies the same single-owner and recovery principles to named staff work, using Astryx for presentation and a single staff-session owner. The Backend guide defines public, App, and staff API boundaries, the responsible Rust operations, private database writes, and cross-layer acceptance. The implementation repository locks the handoff and maintains the actual folder map, standards, examples and tests.

| Responsibility | Architecture requirement |
| --- | --- |
| Staff work and authorization | Navigation connects a permitted location to its page. One named work owner coordinates steps, original results, Back and recovery. A staff operation rechecks the current actor, purpose, capability, object and allowed fields on the Server. DOC-22 governs the work and DOC-15 and DOC-19 govern protected reading and action. |
| Backend and data | API adapters translate the request and response. The responsible Rust operation applies the domain rules and coordinates its own persistence. PostgreSQL enforces the invariants and retains the original history and receipts. Existing App interfaces and results remain compatible as responsibilities move. |
| Operational evidence | A durable Server Log covers normal activity and errors independently of the business database. Each classified error has a human-readable report reference linked to the original safe log record. The report can be recovered with its original reference, capture time and known actor if the database is unavailable. DOC-15 governs protected content, approved purpose, access, masking and retention; DOC-19 enforces already permitted access. DOC-21 governs operational handling of already permitted evidence and grants no access, presentation or retrieval authority. |

The handoff retains unresolved technical choices with the responsible owners. Deployment topology, the durable log carrier and format, full database representation and exact provider mechanisms still require technical evidence and their applicable decisions. The local integration of the R7 handoff does not establish runtime or launch acceptance.

### 4.8 Notification and App-feedback responsibilities

The responsible backend domain operation confirms the original business result and owns its authoritative effect. The common notification capability consumes the qualified occurrence and DOC-08 policy to establish the appropriate formal recipient communication and channel work; it cannot decide the upstream result or write another domain's truth. Where that source effect carries a required later communication obligation, preserve the necessary reliable handoff with the source effect under Section 6, and apply receiving-owner deduplication/recovery. App departure or a lost response must not lose that obligation. This does not select an outbox, broker, worker, cross-owner transaction or physical representation.

The existing logged-in App presentation host consumes only currently permitted authoritative results and presents the DOC-08 Section 7.3 feedback. It uses the single session authority and original operation/particular-result correlation; it does not become an Inbox, domain decision owner or new Flow. The Flow Engine coordinates progression, resume and actual-caller return only. Original-page/modal feedback, eligible shared feedback and formal notification delivery remain distinct; rendering cannot mark Read or create an effect. Late/background/foreign/replacement-login handling follows the existing current-context boundaries, not a second client authority.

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

Each authoritative domain owner commits its own local state and invariants atomically within its owned transactional boundary. This is the boundary within which that owner can guarantee the required transition and invariants.

No single database transaction is assumed across independently owned domains, providers, services, or external systems. DOC-16 does not imply a distributed transaction, shared database authority, or atomic provider-plus-CardMore commit.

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

## 11. Deployment and environment principles

The bounded adopted stack for the fresh implementation is:

| Responsibility | Adopted direction |
| --- | --- |
| Mobile App for iOS and Android | React Native / Expo with TypeScript |
| Staff Admin interface | React with TypeScript |
| Modular backend | Rust / Axum, preserving the cohesive modular-core and evidence-based isolation posture |
| Database | PostgreSQL, without selecting physical schema, version, hosting or persistence mechanisms |

These selections do not choose a cloud vendor, deployment/runtime hosting service, dependency or database version, navigation library, message broker, container/orchestration platform, PSP/acquirer, exact service count, or numerical SLO/RTO/RPO value. Remaining choices follow delegated technical ownership unless their material cost, schedule, scope, or residual-risk effect requires Founder acceptance. The selected frameworks and database do not prove implementation, provider connectivity or production readiness.

Later selections must preserve environment separation, controlled promotion, least privilege, secret minimization, traceable configuration, safe recovery or rollback, observability, audit evidence, provider responsibility evidence, classification, masking, retention, and testability.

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
| DOC-19 | Mechanism-neutral authentication, protected-value, token/reference, session/device, access-enforcement, privileged-operation, secure-boundary, telemetry, and verification-handoff controls | Security constants, protocols, credentials, provider mechanics, schemas/events, implementation choices, or final PCI scope determination |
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
| `ASM16-003` | DOC-17 defines later provider mechanisms, DOC-18 supplies the reviewed business-recording contract, future separately authorized Engineering/Data work defines exact representation, and DOC-19 defines the mechanism-neutral security-control contract while leaving exact security mechanisms open; DOC-16 invents none of them. | Respective owners. |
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
| Non-invention boundary | Sections 1, 5.2, 6.2, 10, 11, and 12 | DOC-17 provider/API handoff; DOC-18 business-recording handoff plus separately authorized future schema/event/persistence work; DOC-19 mechanism-neutral security-control handoff | `ARC16-AC-009` |
| Bounded 2026-11-20 stack and UI-first responsibility additions | Sections 2.5, 4.3, 11, 13 and 14 | Implementation-repository map and owner contracts, not a second canonical code tree | `ARC16-AC-010` |
| Flow coordination and single session authority | Sections 4.3 and 4.4 | DOC-06B route/caller rules, DOC-15/DOC-19 controls and DOC-20 evidence | `ARC16-AC-011` |
| One editable configuration source and effective basis | Section 4.5 | DOC-18 historical basis, DOC-22 permitted execution and DOC-20 evidence | `ARC16-AC-012` |
| Eligible versioned App copy | Section 4.6 | DOC-07 Section 17, DOC-22 permitted execution and DOC-20 evidence | `ARC16-AC-013` |
| Bounded R7 Admin/Backend role guides and DB-independent operational evidence | Sections 2.5 and 4.7 | Sections 8 and 12; DOC-15/DOC-18/DOC-19/DOC-20/DOC-21/DOC-22 retain their distinct owner handoffs | `ARC16-AC-006`, `ARC16-AC-007`, `ARC16-AC-008`, `ARC16-AC-009`, `ARC16-AC-010`, `ARC16-AC-011` |
| Bounded notification/result/feedback responsibilities | Sections 2.5 and 4.8 | Sections 6 and 12; DOC-08 policy, DOC-22 permitted staff operations, DOC-18 history and DOC-15/DOC-19 controls | `ARC16-AC-005`, `ARC16-AC-009`, `ARC16-AC-011`, `ARC16-AC-013` |

| ID | Acceptance criterion |
| --- | --- |
| `ARC16-AC-001` | DOC-16 states a cohesive modular core by default and evidence-driven isolation without committing to full microservices; inspectable module contracts and dependency direction prevent private-boundary bypass and cycles, with discoverable reusable conventions and reasoned, tested exceptions. |
| `ARC16-AC-002` | Context and trust boundaries cover public/client, authenticated, authoritative domain, provider-controlled card-data, privileged operations, and data/audit/analytics concerns without inventing deployments. |
| `ARC16-AC-003` | The canonical provider-controlled card-data capture and tokenization boundary is consistent, distinguishes provider token/reference values and approved masked metadata, and prohibits raw PAN or card-verification values in CardMore systems by default. |
| `ARC16-AC-004` | Each authoritative owner is assigned local atomicity and invariant responsibility, with no assumed cross-domain, provider, service, or external single transaction. |
| `ARC16-AC-005` | Cross-boundary handoffs are durable, retryable, idempotent, correlated, auditable, recoverable, and reconcilable, and never replace or silently rewrite authoritative truth. Section 4.8 keeps any required later communication obligation reliable with its source effect, with receiving-owner duplicate/recovery treatment and no selected mechanism. |
| `ARC16-AC-006` | Normal, duplicate, timeout, late-confirmation, failure, recovery, reconciliation, stale-projection, administrative, operational-expiry, and indefinite-retention paths are addressed; applicable migration, evolution, backfill and compatibility preserve owner-required record, history, query, permitted Admin capabilities and financial effects. Section 4.7 evidence independently verifies normal and classified-error log coverage outside business-database availability, database-unavailable capture and recovery of the same report with its original reference, capture time and known actor, and owner-controlled safe content, current access and operational use. Logs and reports do not replace authoritative facts or business history; no carrier, schema or operating-effectiveness claim is inferred. |
| `ARC16-AC-007` | Owner contracts, protected scope, technical delegation, Founder escalation triggers, assumptions, open questions, later routing and versioned code-repository Coding Standard, Pattern Library and Agent Rules responsibilities are explicit without creating a new canonical product document. |
| `ARC16-AC-008` | Security & Compliance by Design covers least privilege, segregation of duties, minimization, ISO/IEC 27001 and PCI DSS consideration, shared responsibility, and no certification/compliance claims from design alone. |
| `ARC16-AC-009` | Apart from the explicitly adopted stack and PostgreSQL direction, DOC-16 invents no provider mechanics, API contracts, schemas, event names, persistence mechanisms, security constants, routes, statuses, permissions, or implementation completion. |
| `ARC16-AC-010` | Section 11 states the exact adopted Mobile, staff Admin, modular backend and database direction while preserving open cloud/version/provider/schema/security/readiness decisions. UI-first responsibilities and typed public/staff contract compatibility are traceable to actual implementation-repository guidance and tests, without private-boundary bypass, dependency cycles or a second canonical code tree. |
| `ARC16-AC-011` | Flow boundaries use functional volume, genuine reuse and total integration cost; one effective navigation decision and session authority preserve actual-path Back, permitted child completion/cancellation/pending return, async run/account/step revalidation, original unknown-operation recovery and secret separation. Later evidence independently covers branch Back, late replies, account/session invalidation, no enter/resume/animation replay, no Back-undo and applicable hidden-mounted-page cleanup/remasking/resumed reads. |
| `ARC16-AC-012` | Each setting and effective scope has one editable source and one effective consumer basis; readers/caches are not editors. Source migration disables the former writer before enabling replacement, rollback publishes a new version, and issued deadlines, revocation and historical facts remain protected. Explicitly authorized Admin editing requires later permission/validation/publication/readback/real-consumer/audit/rollback evidence without new authority or weakened fixed gates. |
| `ARC16-AC-013` | Eligible already owner-approved Copy/Locale publication, compatible immutable versions, one-source offline reading, safe malformed/incompatible handling, current-material-content failure, old-App compatibility and new-version rollback are explicit. Typed business Outcomes remain separate from published presentation; no remote workflow, policy, permission or financial authority is introduced, and original material-content/history bases remain preserved. |

## 16. Draft boundary and handoff

This Draft hands off through the canonical Documentation Development Workflow using the applicable current Founder authorization and required independent review evidence. Stage 9 must independently confirm or refute substantive completeness against the accepted decisions, current task-context Draft Control Record and authoritative owner documents. Historical review or authorization does not automatically cover a later revision.

Drafting implements only the accepted additions in Section 2.5, including the separately authorized bounded R7 handoff in Section 4.7; it introduces no further Founder decision. Provider selection and mechanics, PCI assessment, data/event representation, security mechanisms, infrastructure, numerical availability/recovery targets, and actual operational evidence remain delegated or open with the owners in Section 14. Documentation does not authorize implementation or establish actual App, backend, Admin, native-platform or operational results.

The bounded Section 4.8 notification interface is also within the later accepted additions identified in Section 2.5; it does not broaden those delegated/open technical choices or turn the derived contract into operating evidence.

`DOC16-FD-05` remains original Stage 8 Draft authorization provenance only. It did not authorize Stage 9 Review, Stage 10 or later work, DOC-17 through DOC-19 edits, records, Git action, implementation, or production use; current task authority is separate as stated in Section 2.2.

## 16A. Bills-tier architecture handoffs

DOC-16 consumes the accepted Bills Tier 1/2/3, C1/G1/G2 and highest-tier precedence semantics without defining their product policy. DOC-09 remains the owner of Payment admission and Checkout execution; DOC-12 owns Evidence qualification; DOC-14 owns risk outcomes; DOC-10 owns destination and Payout; DOC-18 owns the reviewed business-recording and explainability handoff; and later technical representation requires separate Engineering/Data authority. A Tier 3 Checkout Workspace may be prepared as non-executable context before owner-approved Evidence and approval; no executable authorization, Provider Submission or confirmed Payment may occur before that admission boundary. C1/G1/G2 evaluation and correction handoffs must preserve local authority, durable asynchronous handoff, idempotency, auditability and reconciliation without this document selecting concurrency, normalization, queue, event, schema or algorithm mechanisms.

## Version History
| Version | Date | Owner | Change |
| --- | --- | --- | --- |
| 0.6.0 | 2026-12-10 | Engineering / Architecture | Made the existing domain-result/common-notification/App-feedback/Flow responsibilities and required durable communication handoff explicit, with owner, history, compatibility and role-guide boundaries; selected no new service, schema, provider or mechanism. |
| 0.5.0 | 2026-11-28 | Engineering / Architecture | Recorded the new Section 4.7 R7 role-guide, Admin, Backend and operational-evidence handoff, accepted-input provenance and explicit owner/acceptance coverage; applied the DOC-00 Minor-version rule while preserving Draft status and deferred technical choices. |
| 0.4.0 | 2026-11-20 | Engineering / Architecture | Recorded the bounded adopted stack, UI-first responsibility/Flow/session contracts, single editable configuration source and eligible versioned App-copy architecture, with owner handoffs, acceptance and remaining implementation/evidence boundaries. |
| 0.3.0 | 2026-11-16 | Product Documentation Team | Added bounded module contracts, shared engineering guidance, diagnostic and evolution principles; aligned the current name and DOC-01 title reference. |
| 0.2.2 | 2026-08-27 | Engineering / Architecture | Distinguished DOC-18's reviewed business-recording and explainability handoff from separately authorized future technical representation without selecting schemas, events, persistence, or implementation. |
| 0.2.1 | 2026-08-21 | Engineering / Architecture | Aligned DOC-19 handoffs with the reviewed mechanism-neutral security-control contract while preserving open provider, representation, security-mechanism, and professional PCI decisions. |
| 0.2.0 | 2026-08-19 | Stage 11 Alignment: synchronized accepted Bills-tier, Rent, owner-handoff, projection, retention and non-invention meaning without adding implementation detail. | Stage 11 alignment evidence |
| `0.1.1` | `2026-08-14` | Engineering / Architecture | Stage 8 bounded traceability correction: recorded `DOC16-FD-05` only as DOC-16-only Draft authorization provenance, with no Stage 9, Stage 10 or later, DOC-17 through DOC-19, records, Git, or implementation authority; mapped `ARC16-AC-009` to existing non-invention requirements and DOC-17/DOC-18/DOC-19 handoffs; added DOC-21 monitoring, incident, support, and operational evidence handoff without transferring DOC-15 retention ownership. |
| `0.1.0` | `2026-08-14` | Engineering / Architecture | Stage 8 Draft implementing accepted `DOC16-FD-01` through `DOC16-FD-04` and the Founder Technical Governance Principle; established architecture, trust-boundary, payment-data, transaction/handoff, reliability, evidence, security/compliance, retention, owner-contract, delegation, and acceptance requirements. |
