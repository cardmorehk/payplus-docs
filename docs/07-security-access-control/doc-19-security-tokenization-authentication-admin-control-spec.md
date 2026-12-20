---
document_id: DOC-19
title: Security, Tokenization, Authentication & Admin Control Specification
version: 0.6.0
status: Draft
owner: Security Architecture Owner
reviewers:
  - Security Architecture
  - Risk/Privacy
  - Operations/Acceptance
approvers:
  - Founder
last_updated: 2026-12-21
classification: Internal
related_documents:
  - DOC-00 Documentation Governance
  - DOC-05 Master PRD & Feature Requirement Index
  - DOC-06B Navigation, IA & Route Taxonomy
  - DOC-06C Bills, Rent & Tenancy UX Module
  - DOC-07 Content, Disclosure & User Authorization Specification
  - DOC-08 Notification, Receipt & Communication Specification
  - DOC-09 Payment Domain Architecture
  - DOC-10 Payout & Reconciliation
  - DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification
  - DOC-14 AML, Anti-Cashout, Fraud & Dynamic Auth Risk Control Specification
  - DOC-15 Privacy, Data Protection & Record Retention Specification
  - DOC-16 Technical Architecture Specification
  - DOC-17 API & Third-party Integration Specification
  - DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification
  - DOC-20 Testing, UAT & Go-Live Checklist
  - DOC-21 Monitoring, Incident Response & Operational SOPs
  - DOC-22 Admin Management Dashboard & Operations Workflow
  - DOC-99 ISMS Policy Library
---

# DOC-19 - Security, Tokenization, Authentication & Admin Control Specification

| Document Control | Details |
| --- | --- |
| **Document ID** | DOC-19 |
| **Title** | Security, Tokenization, Authentication & Admin Control Specification |
| **Version** | `0.6.0` |
| **Status** | Draft |
| **Owner** | Security Architecture Owner |
| **Reviewers** | Security Architecture<br>Risk/Privacy<br>Operations/Acceptance |
| **Approvers** | Founder |
| **Last Updated** | `2026-12-21` |
| **Classification** | Internal |
| **Related Documents** | DOC-00 Documentation Governance<br>DOC-05 Master PRD & Feature Requirement Index<br>DOC-06B Navigation, IA & Route Taxonomy<br>DOC-06C Bills, Rent & Tenancy UX Module<br>DOC-07 Content, Disclosure & User Authorization Specification<br>DOC-08 Notification, Receipt & Communication Specification<br>DOC-09 Payment Domain Architecture<br>DOC-10 Payout & Reconciliation<br>DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification<br>DOC-14 AML, Anti-Cashout, Fraud & Dynamic Auth Risk Control Specification<br>DOC-15 Privacy, Data Protection & Record Retention Specification<br>DOC-16 Technical Architecture Specification<br>DOC-17 API & Third-party Integration Specification<br>DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification<br>DOC-20 Testing, UAT & Go-Live Checklist<br>DOC-21 Monitoring, Incident Response & Operational SOPs<br>DOC-22 Admin Management Dashboard & Operations Workflow<br>DOC-99 ISMS Policy Library |

> This Draft is not an Approved source of truth and does not establish implementation, operating effectiveness, ISO/IEC 27001 certification, PCI DSS compliance or scope, provider approval, regulatory approval, production readiness, or launch readiness.

## 1. Purpose, scope, and ownership

DOC-19 is CardMore's cross-domain technical security-control contract. It translates accepted owner rules and the DOC-16 trust-boundary posture into security invariants, technical enforcement requirements, prohibited exposure, and verification handoffs.

It owns security-control requirements for identity and authentication, sessions/devices, recovery, credentials/secrets, token and cryptographic-material treatment, access enforcement, privileged operations, provider/card-data treatment, secure boundary handling, logging/redaction, technical anti-automation, security telemetry, and verification handoffs.

The control-card baseline remains mechanism-neutral except for the explicitly Founder-adopted, bounded security selections in Section 5.1. Those selections are requirements within their stated conditions, not permission to infer another provider, API, schema, event, protocol, algorithm, key, numeric session value, factor, timeout, rate limit, status, route, product behaviour, deployment product or implementation mechanism. Unselected detail remains with its proper owner. Selection, publication and a successful security-related observation do not establish implementation, operating effectiveness or assurance.

| DOC-19 owns | Primary owner elsewhere |
| --- | --- |
| Security invariants, enforcement requirements, prohibited exposure, and security evidence obligations | Product/account/route behaviour: DOC-05 and DOC-06B |
| Security enforcement around a controlled Bill/Rent/Evidence/Payment/Payout context | Bills/Rent source and route meaning: DOC-06C; Evidence/verification meaning: DOC-12; Payment/payer authorization: DOC-09; Settlement/Payout/reconciliation: DOC-10 |
| Technical enforcement of an owner-required security assurance condition | Payer authorization, Payment, and admission: DOC-09; risk trigger, threshold, action, and outcome: DOC-14 |
| Security treatment of provider-controlled card capture and handoffs | Architecture/trust posture: DOC-16; provider/API/callback/credential contract: DOC-17; business-recording and explainability handoff: DOC-18; exact technical representation remains separately gated |
| Least privilege, reauthentication, audit, and segregation support for permitted privileged action | Action meaning, maker/checker policy, exceptions, queues, configurations, and Admin workflow: affected owner and DOC-22 |
| Security-control verification handoffs | Acceptance: DOC-20; operations: DOC-21; privacy and retention: DOC-15; ISMS policy/certification: DOC-99 |

For current or historical information, the applicable domain owner defines the purpose and relevant history; DOC-15 owns approved-purpose access, masking, visibility and retention. DOC-19 only enforces access that those owners have already permitted. It creates no access, presentation or retrieval authority. DOC-22 may execute only a specifically owner-permitted presentation or retrieval operation, and DOC-21 may consume already permitted operational evidence only.

## 2. Accepted security-control inputs and non-reopening rule

The following inputs are consumed without redefinition: risk-isolated modular architecture; provider-controlled capture/tokenization with no CardMore raw PAN or card-verification values; local atomic authority; durable/idempotent/auditable handoffs; the established Bills/Evidence/Payment/Payout baseline; existing owner separation; and Security & Compliance by Design.

Applicable ISO/IEC 27001 and PCI DSS requirements are design and evidence direction for the affected security controls. Their applicability, scope, shared responsibility, assessment path, and compliance outcome require appropriate professional confirmation. This Draft does not claim implementation, operating effectiveness, certification, compliance, provider approval, production readiness, or launch.

DOC-19 does not reopen accepted payment, risk, privacy, architecture, or ownership meaning. Cross-document effects require governing change control and relevant owner authorization.

The CF-0054 Founder instruction adopts the current security and user-operation decisions, including `03-key-attestation.md` (2026-12-21), `05-webauthn-passkey.md` (2026-12-20), `06-token-rotation-sender-constrained-token.md` (2026-12-21), `08-envelope-encryption.md` (2026-12-21), and `09-ci-oidc.md` (2026-12-21), with the protected-key/device and AI-tool boundaries recorded in Section 5.1. CF-0051 clarifies existing user-operation requirements; it does not authorize recovery or payment-policy expansion. The latest Common daily-protection and R01–R06 allocation supersedes the earlier routine-appendix-reading suggestion. These bounded decisions partially answer the former blanket mechanism deferral; they do not select all remaining implementation details or adopt an unpublished Canonical candidate.

## 3. Required terminology and separation

| Term | DOC-19 meaning | Must remain distinct from |
| --- | --- | --- |
| Authentication/session assurance | Technical establishment, continuation, revocation, or renewal of an authenticated context. | Payer authorization, provider/cardholder authentication, Provider Confirmation, Payment, and Payout release. |
| Security assurance condition | Technical enforcement of assurance required by an owner. | DOC-14 risk decision/threshold/action and DOC-09 payment admission. |
| Payment passcode | A payer-confirmation control used where owners require it. | An account credential, payer authorization itself, provider result, or confirmed Payment. |
| Provider token/reference | A permitted integration reference or masked metadata. | Raw PAN, card-verification value, session token, credential, secret, or PCI-scope conclusion. |
| Credential, secret, OTP, passcode, cryptographic material | Protected value families with different purposes. | Each other; no token/reference is automatically a secret. |
| Security fact/audit occurrence | A permitted record of a security-relevant attempt, decision, result, revocation, or recovery. | Domain status, Outcome, Notification, Payment fact, or control-effectiveness proof. |
| Privileged action | A domain-owner-permitted operation with security enforcement. | A generic Admin disposition, role catalogue, queue, override, or policy. |
| Operational expiry/revocation | A capability becomes unusable. | Deletion of a permitted record or audit fact. |

## 4. Control-card model and control consequences

Every material control has a stable Control Card: source owner/rule; invariant; prohibited behaviour; product/business risk; reasonable non-sensitive verification evidence; applicable DOC-18, DOC-20, DOC-21, DOC-15, DOC-17, and DOC-22 handoffs; and a reason for each N/A.

Each card lists one or more applicable consequence classifications below. A classification with no matching prohibited behaviour is omitted, or shown as N/A with its reason. The vocabulary does not create a mechanical five-class matrix, a new control path, or a business/risk outcome.

| Classification | Meaning |
| --- | --- |
| **Absolute prohibition** | The operation or exposure must not occur. |
| **Revalidation required before proceeding** | Current authority, assurance, owner facts, or state must be checked again. |
| **Permitted only under owner-defined conditions** | Enforcement may occur only where the named owner supplies the condition. |
| **Monitor/record only and must not automatically block** | Preserve a permitted fact or signal without making a business/risk block. |
| **Escalate to the designated owner** | Preserve safe facts and route the concern; do not decide the domain outcome. |

## 5. Material Control Cards

### CTRL-19-001 - Identity, authentication, recovery, session, and device assurance

| Field | Requirement |
| --- | --- |
| **Source owner/rule** | DOC-06B owns AUTH-family route behaviour, Recovery, protected returns, and device/login context; DOC-07 owns disclosure and message/CTA; DOC-15 owns disclosure-safe authentication-data treatment; DOC-18 owns business-recording and explainability obligations, while exact technical representation remains separately gated. Matching email addresses do not automatically link, merge, or transfer accounts. |
| **Security invariant** | Authentication and recovery establish only the approved account/login-method context. Session, remembered-device, redirect, notification, callback, or other continuation may be used only while current authority and required assurance remain valid. |
| **Prohibited behaviour and consequence** | Automatic account merge or provider link by email - **Absolute prohibition**. Public recovery disclosure of account, credential, provider link, phone, identity, device, or restriction existence - **Absolute prohibition**. Treat phone, identity, device, or provider email as a recovery method without an applicable owner-defined recovery rule and required DOC-19 security enforcement - **Permitted only under owner-defined conditions**. Reuse stale, revoked, expired, consumed, or unauthorized continuation - **Revalidation required before proceeding**. No safe recovery or contradictory context - **Escalate to the designated owner**. |
| **Product/business risk** | Account takeover, enumeration, identity confusion, unsafe recovery, stale access, and unintended protected continuation. |
| **Reasonable non-sensitive verification evidence** | Protected tests for valid, invalid, expired, repeated, conflicted, revoked, and protected-return cases; neutral-response evidence; correlation/audit evidence that excludes credentials, OTPs, passcodes, and recovery secrets. |
| **Handoffs** | DOC-18: opaque attempt/outcome/resolution business history and explainability; technical correlation representation remains separately gated. DOC-20: positive, neutral-equivalence, negative, expiry, replay, interruption, and revalidation evidence. DOC-21: consume-only security/support escalation evidence. DOC-15: classification, masking, purpose, and retention constraints. DOC-17: provider identity/recovery detail where a provider contract applies. DOC-22: N/A for ordinary self-service flows; it may execute only expressly owner-permitted Support/Admin action. |

### CTRL-19-002 - Security-assurance enforcement around payment and risk gates

| Field | Requirement |
| --- | --- |
| **Source owner/rule** | DOC-09 owns payer authorization and Payment admission. DOC-14 owns risk triggers, thresholds, actions, and outcomes. DOC-16 requires re-evaluation at material trust boundaries. |
| **Security invariant** | Where an owner requires an assurance condition, DOC-19 enforces the required security control and permitted evidence without defining the trigger, factor, threshold, Payment semantics, or business consequence. |
| **Prohibited behaviour and consequence** | Treat authentication, passcode entry, provider/cardholder challenge, provider observation, or security fact as payer authorization, Provider Confirmation, Payment, Payment Application, or Payout release - **Absolute prohibition**. Submit/resume with stale authorization or without owner-required checks - **Revalidation required before proceeding**. Enforce assurance only where DOC-09, DOC-14, provider, or another owner has supplied the condition - **Permitted only under owner-defined conditions**. Unenforceable or conflicting assurance requirement - **Escalate to the designated owner**. |
| **Product/business risk** | Unauthorized Provider Submission, risk bypass, false Payment certainty, fraud, chargeback, and payout loss. |
| **Reasonable non-sensitive verification evidence** | Traceable scenarios separating risk trigger, assurance enforcement, payer authorization, provider evidence, Payment result, and Payout; negative evidence that no automatic submission or Payment claim occurs. |
| **Handoffs** | DOC-18: permitted assurance-reference business history and audit meaning; technical representation remains separately gated. DOC-20: separation and negative-path acceptance evidence. DOC-21: consume-only exception/escalation evidence. DOC-15: approved-purpose privacy treatment. DOC-17: provider/cardholder challenge detail where relevant. DOC-10: Payout/reconciliation meaning; security does not determine release. DOC-22: N/A unless an owner permits an operation; no action matrix is created. |

### CTRL-19-003 - Protected values, secrets, tokens, and cryptographic material

| Field | Requirement |
| --- | --- |
| **Source owner/rule** | DOC-15 owns classification, approved purpose, masking, retention, and lawful-scope assessment. DOC-16 requires minimisation and prohibits raw PAN/card-verification values in logs, analytics, handoffs, test data, and support tools. |
| **Security invariant** | Credentials, secrets, one-time values, passcodes, OTPs, security tokens, and cryptographic material are minimised, purpose-separated, protected, and never confused with provider token/reference values or raw card data. Any later non-human or integration credential is purpose-separated and least privileged under an owner-approved DOC-17 contract; it cannot confer generic domain, Payment, or privileged-action authority. |
| **Prohibited behaviour and consequence** | Store, process, transmit, retain, reconstruct, display, infer, log, or hand off raw PAN or card-verification values in CardMore systems under the accepted boundary - **Absolute prohibition**. Expose raw/plaintext passwords, passcodes, OTPs, recovery secrets, or cryptographic private material, if later used, in logs, traces, analytics, support exports, screenshots, test fixtures, examples, or handoffs - **Absolute prohibition**. Reuse expired, revoked, consumed, or purpose-mismatched protected value - **Revalidation required before proceeding**. Use or retain permitted hashes, references, security-lifecycle facts, or necessary protected material only under later security-owner technical treatment, owner-defined purpose, and DOC-15 classification/lawful handling - **Permitted only under owner-defined conditions**. Suspected protected-value exposure - **Escalate to the designated owner**. |
| **Product/business risk** | Credential theft, payment-data exposure, account takeover, PCI exposure, privacy harm, fraud, and incident impact. |
| **Reasonable non-sensitive verification evidence** | Redaction/minimisation inspection; protected negative tests; non-sensitive inventory/configuration evidence separating value families; suspected-exposure escalation evidence. |
| **Handoffs** | DOC-18: only permitted references/classifications/audit facts. DOC-20: prohibited-value and expiry/revocation evidence. DOC-21: incident/support evidence. DOC-15: classification, purpose, masking, retention, and lawful-scope constraints. DOC-17: provider token/reference and credential detail where applicable. DOC-22: N/A unless an owner permits an operational action. |

### CTRL-19-004 - Access enforcement and privileged-operation protection

Apply the 4B current approved purpose/object/field/action scope in DOC-15 §9.4 and DOC-22 §§19/21–22, including named operational read versus Analytics/deidentified/CS/Marketing/bank exports, read-only360, ID-not-searchable/last4-combined and operation-audit restricted to authorized IT/existing administrator, not all Management. Direct URLs/API/candidates/counts/downloads and revoked/stale contexts cannot bypass it. DOC-16 owns operation-level program/actual DB authority and stale-dispatch enforcement evidence. Section 5.1 supplies only its expressly selected security controls; other exact mechanisms remain open. Notification-content and G-C12 permissions stay unchanged.

| Field | Requirement |
| --- | --- |
| **Source owner/rule** | Affected domain owners decide whether action exists and its truth. DOC-15 owns approved-purpose access/masking. DOC-16 requires least privilege, segregation, current-state revalidation, and audit. DOC-22 is owner-permitted execution only. |
| **Security invariant** | Privileged action requires current-authority revalidation, proportionate reauthentication, least-privilege enforcement, auditability, segregation support, and support for owner-defined maker/checker controls where applicable. |
| **Prohibited behaviour and consequence** | Perform, approve, expose, or override without current authority, approved purpose, required assurance, or auditability - **Absolute prohibition**. Continue after relevant authority/state/assurance changes - **Revalidation required before proceeding**. Apply maker/checker only where owner defines it - **Permitted only under owner-defined conditions**. Unsafe, conflicting, or unavailable privileged treatment - **Escalate to the designated owner**. |
| **Product/business risk** | Unauthorized data access, Payment/Payout/risk override, operational abuse, privacy breach, and audit failure. |
| **Reasonable non-sensitive verification evidence** | Current-authority and reauthentication scenarios; permitted audit evidence; proof that no generic Admin queue, role catalogue, override policy, or action matrix was created. |
| **Handoffs** | DOC-18: business history, action-basis, lineage and audit-meaning obligations only. DOC-20: privileged-access and negative-path evidence. DOC-21: consume-only security/operations escalation evidence, with no access/presentation/retrieval authority. DOC-15: purpose, masking, visibility and retention constraints. DOC-17: N/A unless later provider privileged access applies. DOC-10: Payout/reconciliation meaning where a privileged action affects that domain; security does not decide it. DOC-22: only a specifically owner-permitted action; no generic access or policy authority. |

#### Owner-Defined Staff-Control Application

For the OPS-32–35 owner-permitted workflows, enforce current named actor, effective permissions, work purpose, object, field and exact action at the backend. A staff member may hold several groups using their own identity. Grant/revocation requires current authorized Management capability and records the actor, affected scope and outcome. Revalidate changes in authority, including revocation, before processing pending work or any direct request. For an owner-defined two-person action, require two different named people and verify both authorities for the permitted step. Changing roles cannot substitute for a second person. Apply the distinct rules for DOC-10 F-C01 manual financial/company-receipt SYSTEM-status exceptions, designated funds exceptions and the existing specific identity-reset action. F-C02 ordinary Finance work retains its single-actor scope and existing readiness/evidence rules.

Enforce DOC-15's current-purpose contact/identity display, identity-number reveal, image access and scoped export rules. Under CTRL-19-006, record allowed attributable evidence with protected references. Keep full identity numbers, images and other protected values out of ordinary audit and diagnostic output. Existing Coupon/Voucher controls apply to their original owner-permitted operations.

Management grant/revocation is one authorized named person's operation within delegated scope, not generic highest-capability/full-policy discretion. Multi-role cannot combine field purposes or satisfy dual control through two roles/accounts of the same human. Enforce Marketing download's exact three fields despite additional CS/Finance rights. The OPS-32 ID-number eye/re-mask and copy view enforce current object/purpose/audit; no new per-value OTP, factor or second manual approval is invented. Consumer masking/ordinary protected values and specific identity-reset/funds exceptions remain unchanged.

### CTRL-19-005 - Provider-controlled card-data and secure external boundaries

| Field | Requirement |
| --- | --- |
| **Source owner/rule** | DOC-16 owns provider-controlled capture/tokenization and no raw PAN/card-verification values. DOC-09 owns payment meaning. DOC-17 owns provider/API/callback/credential/environment detail. DOC-18 owns business-recording and explainability obligations; technical representation remains separately gated. |
| **Security invariant** | CardMore controls preserve the provider-card boundary across normal, failure, retry, support, reconciliation, audit, and test paths. Public input, callback, redirect, notification context, handoff, projection, and operational signal must not become authority for another owner's fact. |
| **Prohibited behaviour and consequence** | Receive, process, transmit, retain, reconstruct, display, infer, log, or hand off raw PAN/card-verification values under the accepted boundary - **Absolute prohibition**. Treat provider return/callback/redirect/token/reference as payer authorization, Payment, or Payout truth - **Absolute prohibition**. Continue a provider or boundary operation without current validity/security/state checks - **Revalidation required before proceeding**. Process external/handoff data only under owner-defined contract, classification, and purpose - **Permitted only under owner-defined conditions**. Preserve duplicate, late, missing, unknown, or contradictory observation without rewriting owner truth - **Monitor/record only and must not automatically block**. Suspected exposure, contract contradiction, or unsafe boundary - **Escalate to the designated owner**. |
| **Product/business risk** | Card-data exposure, replay/tampering, duplicate financial effects, incorrect Payment confirmation, PCI/shared-responsibility risk, and loss of authoritative truth. |
| **Reasonable non-sensitive verification evidence** | Boundary and prohibited-value checks; duplicate/late/replay/stale scenario evidence; non-sensitive separation of provider observation from Payment creation; provider responsibility evidence when later available. |
| **Handoffs** | DOC-18: permitted token/reference business history, lineage and audit meaning; technical correlation/audit representation remains separately gated. DOC-20: boundary and prohibited-value evidence. DOC-21: consume-only incident, recovery, reconciliation, and escalation evidence. DOC-15: masking, purpose, retention, lawful-scope constraints. DOC-17: required for provider-specific contract detail. DOC-10: Payout/reconciliation meaning; provider/security observation cannot establish release. DOC-22: N/A unless an owner permits an operational response; it cannot configure card-data policy. |

### CTRL-19-006 - Logging, technical anti-automation, and safe telemetry

| Field | Requirement |
| --- | --- |
| **Source owner/rule** | DOC-16 owns architecture-level observability/evidence obligations. DOC-15 owns privacy controls. DOC-14 owns fraud/risk meaning and financial outcomes. DOC-18 owns business-recording and explainability obligations; exact representation remains separately gated; DOC-20 owns acceptance; DOC-21 owns operations without access/retrieval authority. |
| **Security invariant** | Security facts needed for assurance, recovery, privileged action, boundary handling, anti-automation, and suspected exposure are safely observable without copying prohibited/unnecessary sensitive values. Authentication, recovery, session, protected-access, and privileged-operation surfaces require proportionate technical anti-automation protection where security analysis indicates it. |
| **Prohibited behaviour and consequence** | Include raw PAN/card-verification values, credentials, secrets, OTPs, passcodes, recovery material, unnecessary provider payloads, or unnecessary restricted identity/evidence values in logs, traces, analytics, support exports, screenshots, test fixtures, or handoffs - **Absolute prohibition**. Treat telemetry/anti-automation signal as Payment, Payout, fraud, or risk decision - **Absolute prohibition**. Continue a protected attempt where control state requires current verification - **Revalidation required before proceeding**. Expose/use telemetry or apply protection only under owner-defined access/purpose/policy conditions - **Permitted only under owner-defined conditions**. Record permitted control signal without automatic business block - **Monitor/record only and must not automatically block**. Suspected leakage, tampering, repeated unsafe condition, or material evidence gap - **Escalate to the designated owner**. |
| **Product/business risk** | Sensitive-data exposure, credential stuffing/enumeration, false assurance, improper operational action, and inability to investigate safely. |
| **Reasonable non-sensitive verification evidence** | Redaction/minimisation inspection; repeated/expired/replayed attempt tests; evidence that financial/risk meaning stays with DOC-14; control-to-source traceability and safe operational routing. |
| **Handoffs** | DOC-18: business occurrence, audit meaning, history and lineage obligations; machine event/audit representation remains separately gated. DOC-20: redaction, negative, regression, and verification evidence. DOC-21: consume-only monitoring, incident, support, escalation, and closure evidence. DOC-15: classification, masking, purpose, retention, lawful-scope controls. DOC-17: N/A except later provider logging/throttling contract. DOC-10: Payout/reconciliation meaning where telemetry concerns that domain; telemetry cannot decide release. DOC-22: may execute only owner-permitted operational action. |

### CTRL-19-007 - Security verification, change exposure, and supplier-security handoff

| Field | Requirement |
| --- | --- |
| **Source owner/rule** | DOC-00 governs documentation control; DOC-16 requires security review for changed trust/payment-data/authentication/authorization/secret/privileged boundaries; DOC-19 defines security-verification handoffs; DOC-20 owns acceptance/UAT/release evidence; DOC-21 owns monitoring, incident, support, escalation, and closure evidence; DOC-99 owns ISMS policy content. |
| **Security invariant** | Each material security control has traceable design, implementation-verification, and operational-evidence handoffs. A changed DOC-19 boundary is assessed against source owner, invariant, exposure restriction, verification handoff, and enablement dependency before the affected scope is represented as enabled or ready. |
| **Prohibited behaviour and consequence** | Claim implementation, operating effectiveness, certification, compliance, provider approval, PCI scope, production readiness, or launch from this Draft, a supplier assertion, or a security fact alone - **Absolute prohibition**. Treat changed trust/authentication/privileged/secret/payment-data boundary as unchanged - **Revalidation required before proceeding**. Use supplier/security evidence only under owner-defined provider, privacy, risk, and operational conditions - **Permitted only under owner-defined conditions**. Material boundary exception, unresolved shared responsibility, evidence failure, or unresolvable conflict - **Escalate to the designated owner**. |
| **Product/business risk** | False assurance, undetected boundary expansion, supplier exposure, weak shared responsibility, unreviewed regression, and unsafe enablement. |
| **Reasonable non-sensitive verification evidence** | Control-to-source mapping; impact/review records; non-sensitive design, test, and operational evidence distinguished from operating-effectiveness proof; explicit unresolved enablement gates. |
| **Handoffs** | DOC-18: N/A unless later representation changes are accepted; this card creates no data model. DOC-20: acceptance evidence for an accepted scope. DOC-21: operational/incident evidence. DOC-15: privacy/vendor treatment where data is involved. DOC-17: provider/supplier contract. DOC-22: N/A unless an owner permits execution; it never certifies control operation. |

### Coupon/Voucher Application of Existing Controls

DOC-13 owns the three G-C10 routes, current coupon/code/stock/quota, one external activation and permitted original-operation effects; DOC-09 Section 17.3 owns zero-charge confirmation; DOC-11 owns refund/correction. DOC-15 Section 9.3 permits only purpose-bound import/handover/reveal/export with masking and current actor/account context. Apply `CTRL-19-003`, `CTRL-19-004` and `CTRL-19-006` to those owner-permitted actions; this creates no role, privilege, assurance factor or mechanism.

Protect actual merchant originals and CardMore direct-code credentials without substituting generated merchant values. Before import, publication, allocation, merchant handover, protected reveal/export or correction, enforce current authority, purpose and applicable scope/availability. A user obtains only their issued coupon's selected method under the original permitted display window. Foreign account/session, expired/stale operation, consumed opening opportunity or unavailable target cannot obtain another credential or restart a window. Repeated/late/unknown requests reconcile the original result; security evidence or a callback cannot itself confirm redemption, discount, Payment or Payout.

Usable codes/QR must not leak through ordinary cards, notifications, logs, telemetry, analytics, support or routine reports/exports. An expressly owner-permitted protected merchant handover/reveal/export is separate and purpose-limited under DOC-15, not a generic secret-export right. Preserve safe references and non-sensitive actor/purpose/time/result evidence under DOC-18 Section 4.9. Expiry/invalidation of display access is not erasure of lawful history and does not assert merchant-side revocation. HK$0 retains all applicable current owner gates; it requires no fictional Gateway submission and grants no financial/security bypass.

`SEC19-AC-005` to `SEC19-AC-010` remain applicable; DOC-20 `GC10-06/07/10/11/12/13/21/27/28` maps bounded evidence. Exact storage, credential generation/normalization, token/QR format, locking, transport, session/reauthentication values and technical tests remain Open with existing owners. No implementation, operating-effectiveness, PCI or readiness assurance follows.

### 5.1 Explicitly adopted security selections and conditions

The technical item numbers below retain their source identity. They are not Roadmap stages, new domain objects or another set of product Acceptance Criteria. The existing control cards still own their invariants and handoffs; this section supplies only the selected means and conditions. Existing account, payment, privacy, role, notification and recovery owners remain authoritative.

| Source item | Current treatment | Existing control / owner handoff |
| --- | --- | --- |
| 01 — biometric and cryptographic binding | Actual use of the protected key for the intended operation is bound to that native biometric validation; an unrelated success flag is insufficient. | CTRL-19-001/002/003; DOC-06B, DOC-09, DOC-16, DOC-20 |
| 02 — device-bound key | Mobile credentials use proof of the registered device key, not a copied device identifier. | CTRL-19-001/003; Access and client Platform responsibility under DOC-16 |
| 03 — key attestation | Required when a security decision relies on a claimed hardware or per-use protection property; accept only the attributes actually established. | CTRL-19-001/003/007; Section 5.1.1 |
| 04 — platform integrity | Later/conditional assessment, not blanket MVP App Attest or Play Integrity enablement. It does not replace item 03's required evidence when a property is relied on. | CTRL-19-001/006/007; actual platform evidence remains necessary |
| 05 — staff login | MVP password plus Authenticator TOTP for every staff member's new interactive login. Passkey is post-MVP, subject to an actual external anti-phishing prerequisite before affected access is opened. | CTRL-19-001/004; DOC-22 and Section 5.1.2 |
| 06 — mobile credential and renewal | Short-lived access credentials plus device-key possession binding; if Refresh Tokens are used, rotate on each successful renewal. | CTRL-19-001/003; Section 5.1.1 |
| 07 — PostgreSQL row-level security | Later/conditional additional protection, not a substitute for the existing program/operation/actual-role authority and data-owner checks. | CTRL-19-004; DOC-16, DOC-20 |
| 08 — envelope encryption | Adopted for applicable sensitive data, through a replaceable backend key-management interface, preserving authorized query capabilities and zero encryption-added user/staff actions. | CTRL-19-003/004; DOC-15, DOC-16 and Section 5.1.3 |
| 09 — short-lived cloud-deployment identity | OIDC or equivalent protection must be established and verified before the first cloud deployment, including a cloud test deployment. | CTRL-19-003/004/007; DOC-16 and Section 5.1.4 |
| 10 — AI-tool authority isolation | Actual tool, data, network, signing, payment and deployment capabilities remain limited to the authorized task; code or report acceptance grants none of them implicitly. | CTRL-19-003/004/007; Section 5.1.5 |

#### 5.1.1 Mobile protected-key use, device proof and renewal

For an eligible user-enabled biometric Fast Login, the protected operation must obtain the current native authentication-bound key use for that operation. A detached biometric-success callback, an old session or an ordinary signature alone cannot establish the required current human verification. Key possession, verified hardware attributes, App integrity, current human verification and payer consent are distinct facts. One cannot stand in for another. The normal first-success biometric path prompts once and does not then request Login PIN, OTP or a second biometric signature. Eligible Login PIN is an alternative, not a cumulative condition. Cancellation, failure or unavailability does not log in or automatically reprompt; use only an existing eligible alternative. This does not convert App Lock or a financial operation into biometric Fast Login.

The native Platform creates and protects the device key. Backend Access binds an enrollment or replacement to the current account, purpose, device, public key, challenge and valid version, and records only the properties supported by its evidence. Key replacement cannot be approved from the App's success flag or an old login alone. Removing trust or replacing/invalidation of a key prevents its obsolete binding from continuing. Ordinary device proof is not payment consent.

When relying on hardware protection or a per-use human-verification restriction, verify that particular property before granting the corresponding qualification. On supported Android devices, check the current enrollment challenge/public key, certificate chain, revocation and hardware-enforced usage restrictions. On iPhone, use only the properties Apple actually establishes: App Attest's relationship between its own key and an App instance does not prove that another login key requires Face ID on each use. Unsupported hardware, temporary service failure and rejected evidence are different outcomes. Do not grant the unsupported qualification; retain eligible PIN, Full Login or another already permitted path, or pause only the operation with no safe permitted alternative. Normal attestation is background work with zero extra user actions. Actual platform evidence remains unverified until obtained.

MVP mobile access credentials are short-lived and purpose-limited. Bind the applicable access and renewal credentials to the registered device key and verify current possession for the request. Copying the credential or device identifier to another phone cannot confer its authority. Session coordinates renewal for the same device and logical login through a restricted Module capability; Access owns issuance, binding, rotation and revocation. Different devices, accounts or replacement login generations cannot share renewal results. Ordinary authority checks and eligible renewal are silent: no fingerprint, face, Login PIN or OTP prompt is caused merely by renewal. Silent device-possession proof and current human-authentication-bound key use have different assurance purposes: satisfying one neither fakes the other nor permits moving a biometric prompt into renewal. No exact key topology or count is selected here.

If Refresh Tokens are used, each successful renewal produces only one valid successor and invalidates the old renewal credential, with explainable lineage and reuse detection. Legitimate parallel requests and a lost renewal reply are not automatically abnormal replay or device distrust. Coalesce only the matching current login; query the original result after an unknown reply and never issue a second successor from a consumed credential. If safe recovery is unavailable, apply the existing login/trust eligibility rather than inventing a bypass. This process must not replay an uncertain payment or other business command.

Before issuance becomes effective, Access rechecks account, device, login, version, purpose and revocation. Test both revocation/issuance orders: prior revocation prevents issuance, and later revocation removes continued authority. Confirmed abnormal renewal reuse revokes the affected renewal family/risky login; reassess device trust separately and revoke that trust when key compromise is established. Logout, device removal, successful owner-defined recovery, account replacement and delayed replies retain their existing invalidation scope. A recovery request alone does not lock the account.

Access reads named controlled settings for validity/effectivity; the discussed ten-minute and thirty-day values are examples, not product lifetimes or Admin-edit permission. Access-token expiry is distinct from complete login expiry, Fast Login eligibility and device trust. Renewal does not renew the one-month Fast Login eligibility or replace a new interactive login. Network/IP changes or a single temporary disconnection alone do not establish distrust. Existing still-running under-three-minute return, at/over-three-minute lock, cold restart, trusted-device one-OTP and new/untrusted-device other-contact rules remain with DOC-06B.

#### 5.1.2 All-staff interactive login and privileged actions

Every Admin staff member, including Finance, Management and IT, must complete password plus Authenticator TOTP before a new interactive staff login is established. Normal first-success login uses one password and one TOTP, creates one staff login and does not require enrollment QR scanning, SMS or Passkey again. A password alone, wrong/expired code or invalid login attempt issues no formal staff credential and permits no protected API data. Password reset cannot waive the second factor. A valid code submitted concurrently may be successfully used only once; limit repeated failures without publicly disclosing account status.

Use controlled staff-identity verification for enrollment, lost-authenticator handling and rebinding. Confirm a valid code before a binding becomes usable; an old password or open page alone cannot approve rebinding. Revoke the old binding and affected logins before the authorized replacement becomes effective, and reject old generated codes. Keep authenticator secrets individually protected and record safe enrollment/login/rebinding/revocation evidence, never passwords, setup QR contents, secrets or codes. This supplies no new self-service recovery entitlement or Admin route.

Access owns authentication/binding/session invalidation; Staff owns grants, revocations, scopes and history; each business owner enforces the current action/object/field purpose at use. Disabled staff accounts cannot operate or renew. Revoking publication authority prevents publication from an old tab but does not revoke an independently retained read right. Interactive-login factors do not impose TOTP on every query or ordinary one-person operation. Existing specified reauthentication and different-human dual controls remain; two accounts/roles of one person are not two people.

Passkey/WebAuthn is not the MVP default and TOTP is not proof of phishing-resistant authentication. If an actual applicable acquirer, partner or security requirement requires phishing resistance for an access class, satisfy it before opening that class; this decision does not certify compliance. Post-MVP Passkey scope, roles, timing, retained TOTP and recovery guarantees remain for their proper later decision. Do not silently substitute Passkey, a USB key or desktop biometrics for the adopted MVP flow.

#### 5.1.3 Envelope encryption, authorized queries and zero extra actions

For applicable identity evidence, bank details, bills, leases and other classified sensitive data, encrypt content with a data-encryption key (DEK) and protect that DEK using a key-encryption key (KEK) managed by the key-management service. Retain the protected DEK, key identity/version and purpose needed for legitimate use and recovery; do not retain plaintext keys beside the data. Passwords, PINs and OTPs retain their distinct protection purposes; provider-controlled raw card data must not enter CardMore. This requirement does not specify a physical table, column, cipher, search algorithm or supplier.

Production prefers a cloud KMS through one CardMore-managed backend key-management interface. Protecting, unwrapping and changing DEK protection use that interface; supplier-specific code stays behind it. Business modules do not directly depend on a KMS brand, and frontends have no generic decryption capability. MVP connects the selected service, not two simultaneously required KMS implementations. A later alternative/self-managed service remains subject to its actual equivalent evidence.

Current identity, purpose, object and field authorization precedes decryption and projection. Send only the authorized data; do not transmit an unrevealed raw value to a frontend for masking. Encryption adds **zero** App-user or staff actions: no decryption password, file-by-file decrypt, extra confirmation, OTP, login or new folder selection. Existing sensitive-value reveal verification and the privacy Copy's fresh phone/email export proofs remain; encryption neither repeats nor waives them. Ordinary permitted attachment viewing and batch generation retain their original work and snapshots.

Before implementation, inventory all existing authorized search fields and matching modes, filters, sorting, pagination, counts, historical versions, reports, reconciliation and exports. Preserve those capabilities and correct results under the same permissions, data and query; existing partial/fuzzy matching cannot be reduced to exact-only matching. Use the minimum necessary protected indexes without an unprotected duplicate of sensitive original text. Denied access must not leak values, files, indexes or unauthorized counts; a failed query or unavailable KMS is not a legitimate zero-result query. Apply the privacy boundary to caches, thumbnails, OCR, backups, logs and analysis copies as applicable.

Verify old-version reads/new writes, key rotation, interrupted migration/recovery or rollback, files, indexes, backups and history through the same interface before retiring an old key under the retention rules. A replacement-test implementation is not evidence of an actual future vendor switch. On KMS unavailability, pause only affected work safely and retain recoverable progress: no plaintext fallback, weakened authority, fabricated empty result or demand to re-enter data. On restoration query the original operation before any permitted continuation, without a duplicate effect. Query/batch performance must satisfy existing service requirements, not a newly invented timing value.

#### 5.1.4 Short-lived deployment identity before first cloud use

Before the first cloud deployment, including a test-cloud deployment, establish and verify GitHub Actions OIDC or equivalent short-lived identity protection. Local-only development or tests needing no cloud access do not require purchasing a service or prematurely issuing deployment credentials. Verify production permissions separately when production is later introduced; a test-environment result is not production evidence.

Only the designated deployment job may request its current identity proof. The cloud and protected deployment configuration enforce the trusted issuer, intended audience, CardMore repository, allowed branch/workflow and target environment. Ordinary tests, unmerged PRs and development agents obtain no production deployment authority. Grant only the short-lived permissions required by that job; expiry ends their use. Do not keep long-lived cloud deployment keys in source or GitHub Secrets as a normal or fallback deployment channel. Other separately authorized signing/service credentials have different purposes and do not become cloud-deployment authority.

Deployment identity does not grant customer-data access, bank-value decryption, payment execution, trust administration or release permission. Trace commit, workflow run, target environment, cloud role, issuance and actual deployment outcome without raw tokens/secrets in logs. Verify wrong repository/branch/workflow/audience/environment, expired credentials, denied financial/data operations and refusal of a long-lived fallback. These are evidence obligations, not a selected cloud vendor, existing trust configuration or executed deployment.

#### 5.1.5 AI-tool authority and retained protection purposes

Limit actual AI tool/file/data/network, issuance, signing, payment and deployment capabilities to the authorized task. Source access, a valid report, a passing check or a product privilege cannot grant another capability implicitly. Candidate application or installation code must not execute with the independent review/signing authority; private signing material remains outside the author and candidate. Authority comes from the proper trusted owner, not an AI-provided success flag, key, allowlist or changed expectation. This selects no container, sandbox product or physical permission implementation.

The other nine established security topics retain their original owners and conditions; the nineteen-topic coverage inventory is not RISK-AC01–19, the security ACs, the203 scenarios or an additive product-AC count:

| Existing source topic | Retained owner/control purpose |
| --- | --- |
|11 — staff/customer identity separation| CTRL-19-001/004; reject cross-use at the first applicable boundary, including data/counts/direct and indirect effects. |
|12 — OTP| DOC-06B/15 and CTRL-19-001/003/006; issuing purpose, recipient/attempt/revision, resend and concurrent-use restrictions remain, without extra automatic sends. |
|13 — session/logout/revocation| CTRL-19-001/004; current authority, both competing orders, old tabs and late results; no stale resurrection. |
|14 — Payment Passcode| DOC-06B/09; Set/Change/Reset, proof and actual payer consent remain distinct and purpose-bound. |
|15 — payment integrity| DOC-09/10/11; original-result recovery, independent new authorization and actual external observations remain, not security-signal financial truth. |
|16 — different-human controls| DOC-10/15/22 and CTRL-19-004; only specified exceptions require distinct people, ordinary authorized work remains single-person. |
|17 — card/PCI boundary| CTRL-19-003/005; provider-controlled card capture and all-carrier non-exposure, with professional PCI scope still unconfirmed. |
|18 — audit/log| DOC-16/18/21 and CTRL-19-006; necessary history coexists with its effect, diagnostic output is not success evidence and exposes no prohibited values. |
|19 — backup/recovery| DOC-16/21; restoration cannot duplicate payment, revive revoked access or lose unresolved work; actual recovery evidence remains required. |

## 6. Operational expiry, retention, and non-erasure

Expiry, revocation, closure, invalidation, or restart may make a session, credential, OTP, passcode, token, one-time value, or temporary capability unusable. It does not itself delete, purge, destroy, anonymise, de-identify, or erase a permitted record or audit fact.

The accepted indefinite-retention direction for applicable records does not require indefinite retention of ephemeral secrets, credentials, one-time values, prohibited card data, or unnecessary sensitive material. DOC-15 owns lawful scope, exceptions, restricted classes, purpose, masking, visibility, retention, legal hold, and professional confirmation. DOC-19 enforces minimisation/non-exposure without selecting a duration or disposition mechanism.

## 7. Open Dependencies / Enablement Gates

These do not block documentation expression. They block the affected scope from being enabled, accepted, launched, or represented as assured until resolved.

Read each dependency against the expressly selected scope in Section 5.1. A selected control is no longer an unanswered choice; its actual platform/provider/environment implementation and required evidence can still be unverified. Conversely, a documented selection does not resolve an unselected recovery policy, protocol, provider, parameter, physical representation or professional assurance question.

| ID | Dependency / enablement gate | Owner | Affected scope |
| --- | --- | --- | --- |
| DEP-19-001 | PCI DSS applicability, scope, shared responsibility, assessment path, and acquirer/QSA expectations. | Security / Payments / Compliance / professional assessment | Provider/card-data and payment-related enablement. |
| DEP-19-002 | Provider/API/callback/credential/environment contract and supplier-security evidence. | DOC-17 / provider owners | Provider-dependent control implementation and assurance. |
| DEP-19-003 | Lawful scope, exceptions, restricted data, retention, masking, and approved-purpose treatment. | DOC-15 / Legal / Privacy | Data-bearing controls and operational access. |
| DEP-19-004 | Final security data/event/audit/correlation representation that preserves DOC-18's reviewed business meaning. | Future separately authorized Engineering / Data work; DOC-18 supplies business inputs | Implementation and traceability representation. |
| DEP-19-005 | Detailed security acceptance/UAT/release evidence. | DOC-20 | Acceptance/readiness claims. |
| DEP-19-006 | Monitoring, incident, support, escalation, and runbook detail. | DOC-21 | Operational enablement/evidence. |
| DEP-19-007 | Owner-permitted Admin action, maker/checker rule, queue, exception, and configuration detail. | Affected owner / DOC-22 | Privileged operational action. |
| DEP-19-008 | ISMS policy and supplier-security evidence. | DOC-99 / Security / Compliance | Policy/assurance treatment. |

## 8. Acceptance criteria and verification handoff

| ID | Acceptance criterion |
| --- | --- |
| SEC19-AC-001 | DOC-19 has one security-control owner and explicit non-ownership of payment, risk, privacy, provider/API, data/event, operations, acceptance, Admin-domain truth, and DOC-99 policy/certification. |
| SEC19-AC-002 | Every material control has an ID, source owner/rule, invariant, prohibited behaviour, business risk, non-sensitive verification evidence, applicable handoffs, and justified N/A. |
| SEC19-AC-003 | Every Control Card uses one or more applicable consequence classifications, omits or gives a reasoned N/A for inapplicable classifications, and avoids blanket blocking, unsafe permissiveness, or manufactured control paths. |
| SEC19-AC-004 | Bills/Rent source and Evidence meaning, authentication/session, payer authorization, risk decision, provider challenge/observation, Provider Confirmation, Payment, Payment Application, Settlement/Payout/reconciliation, and Payout release remain separate and with their named owners. |
| SEC19-AC-005 | Privileged controls enforce current owner/Privacy authority, purpose/object/field/action, proportionate existing assurance and audit. Test revoked/stale permissions, single authorized Management grant/revoke, two distinct named humans for explicit dual controls, same-person multi-role denial and ordinary one-Finance work, authorized IT/administrator audit versus ordinary Management denial, read-only360 and revoked URL/API/download without a new blanket approval or factor. |
| SEC19-AC-006 | Provider-controlled capture/tokenization and no raw PAN/card-verification values are preserved across normal, failure, retry, support, reconciliation, audit, telemetry, analytics, test, and handoff paths. |
| SEC19-AC-007 | Protected values are minimised/redacted while permitted safe evidence remains. Test DOC-15's scoped CS full contact/ID-copy and masked-number eye access without ordinary log/analytics disclosure; Marketing target-list three fields cannot expand from combined roles. Verify ID search denial, last4 with additional filter (not identity), named operational read versus deidentified Analytics CSV and no named cohort export. Consumer and credential protections remain. |
| SEC19-AC-008 | Operational expiry/revocation remains distinct from record retention and DOC-15 ownership. |
| SEC19-AC-009 | PCI, provider, privacy, data, acceptance, operations, Admin, and ISMS dependencies remain enablement gates without assurance claims. |
| SEC19-AC-010 | Security selections expressly adopted in Section 5.1 apply only within their recorded scope and conditions. Provider mechanics, schemas/events, parameters, thresholds, protocols, algorithms/keys, session values, factors, timeouts and rate limits not expressly selected there remain deferred to the proper owner. Selection is not implementation, enablement or assurance evidence. |

Supplement the existing criteria with the positive and single-condition-negative evidence for Section 5.1: actual native prompt/key-use proof, supported versus unsupported attested attributes, legitimate versus abnormal renewal/reuse, revocation in both orders, staff factor and per-action authority separation, authorized query parity with zero encryption-added actions, first-cloud identity restrictions and actual AI capabilities. DOC-20 owns the detailed acceptance handoff. Distinguish **Security Verification** (the protected operation and user work are correct) from **Protection Verification** (the checks detect a deliberately incorrect implementation in an isolated, reversible environment). Neither verdict supplies the other. No executed device/backend/cloud, protection rebuild or certification result follows from a document review.

## 9. Open questions

| ID | Question | Owner | Status |
| --- | --- | --- | --- |
| OQ-19-001 | Which remaining protocols/providers, numeric session/device values, recovery proofs, retry/lockout controls, rate limits and implementation details realize the requirements not already selected in Section 5.1? | Security / Engineering and the applicable product/recovery owner | Partially answered by the scoped Founder selections in Section 5.1; unselected choices and actual platform/operating evidence remain Open, not a re-vote on those selections. |
| OQ-19-002 | Which provider security, callback, credential, payment-page, and shared-responsibility contract applies to each enabled path? | DOC-17 / Security / Payments | Open; provider enablement gate. |
| OQ-19-003 | Which fields, events, correlations, and audit representations implement the control cards while preserving DOC-18's reviewed business meaning? | Engineering / Data / Security under separate future authority | Open; DOC-18 does not currently approve the mechanism. |
| OQ-19-004 | Which detailed tests, UAT evidence, release gates, monitoring signals, and runbooks demonstrate enabled controls? | DOC-20 / DOC-21 / Security | Open. |
| OQ-19-005 | Which exact implementation/permission identifiers and remaining owner-permitted operations realize the accepted DOC-22 role matrix, Management grants, DOC-15 CS/export scope and DOC-10 F-C01/02/03 plus existing distinct controls? | Affected owner / DOC-22 / Security | Open implementation/details, not a re-vote on adopted role/control boundaries; DOC-19 creates no action policy |
| OQ-19-006 | Which lawful-scope, exception, restricted-data, purpose, masking, retention, and supplier-security treatments apply? | DOC-15 / Legal / Privacy / Compliance | Open. |
| OQ-19-007 | What PCI scope, assessment path, shared responsibility, acquirer/QSA expectations, and evidence apply before launch? | Security / Payments / Compliance | Open; professional confirmation required. |

## Version History

| Version | Date | Owner | Change Summary |
| --- | --- | --- | --- |
| 0.6.0 | 2026-12-21 | Security / Engineering | CF-0054: recorded scoped Founder-adopted protected-key/device/attestation, staff TOTP, renewal, envelope/KMS, deployment-identity and AI-authority requirements; bounded selected-versus-unselected deferral, same-ID acceptance and evidence separation without implementation or assurance claims. |
| 0.5.0 | 2026-12-16 | Security / Engineering | 4C candidate: enforce current adopted purpose/object/action/field and audit scopes including direct API/revocation, no new mechanism. |
| 0.4.0 | 2026-12-06 | Canonical Writer | Added enforcement handoffs for accepted named multi-role staff/current purpose-field authority, distinct-human versus ordinary single-Finance controls and scoped identity/export privacy without selecting mechanisms, factors or permission identifiers. |
| 0.3.0 | 2026-12-03 | Canonical Writer | Applied existing protected-value, privileged-access and safe-telemetry controls to owner-permitted Coupon/Voucher handling and original one-window operations, preserving mechanism neutrality, non-financial authority and enablement gates. |
| 0.2.0 | 2026-11-16 | Product Documentation Team | Aligned current product branding and applicable current document-title references without changing product or control meaning. |
| 0.1.2 | 2026-08-27 | Security Architecture Owner | Made the history-access handoff explicitly enforcement-only after owner and DOC-15 permission, with no access, presentation, retrieval, or technical-representation authority. |
| 0.1.1 | 2026-08-21 | Security Architecture Owner | Refined the source-document boundary and corrected dependency-table structure without changing security-control meaning. |
| 0.1.0 | 2026-08-21 | Security Architecture Owner | Initial Draft: mechanism-neutral cross-domain security controls, Control Cards, owner handoffs, verification treatment, and enablement gates without selected mechanisms or assurance claims. |
