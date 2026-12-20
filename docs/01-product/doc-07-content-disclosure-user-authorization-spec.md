---
document_id: DOC-07
title: Content, Disclosure & User Authorization Specification
version: 6.2.0
status: Founder Working Baseline
owner: Product / Founder
reviewers:
  - Product Lead
  - Design Lead
  - Engineering Lead
  - Compliance Lead
  - Legal Lead
  - Risk Lead
approvers:
  - Project Owner
  - Product Lead
last_updated: 2026-12-21
classification: Internal
related_documents:
  - DOC-00 Documentation Governance
  - DOC-01 Product Overview & Positioning
  - DOC-03 Regulatory, PSP & Acquirer Assessment
  - DOC-04 Compliance Certification Roadmap & Control Framework
  - DOC-05 Master PRD & Feature Requirement Index
  - DOC-06 User Journey, UX Flow & Service Blueprint
  - DOC-08 Notification, Receipt & Communication Rules
  - DOC-09 Payment Domain Architecture
  - DOC-10 Payout & Reconciliation
  - DOC-11 Refund, Cancellation & Chargeback
  - DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification
  - DOC-13 Promotion Engine, Coupon, Voucher, Referral & Membership Specification
  - DOC-14 AML, Anti-Cashout, Fraud & Risk Controls
  - DOC-15 Privacy, Data Protection & Record Retention
  - DOC-17 API & Third-party Integration Specification
  - DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification
  - DOC-19 Security, Tokenization & Authentication
  - DOC-22 Admin Management Dashboard Operations Workflow
---

# DOC-07 - Content, Disclosure & User Authorization Specification

| Document Control | Details |
| --- | --- |
| **Document ID** | `DOC-07` |
| **Title** | Content, Disclosure & User Authorization Specification |
| **Version** | `6.2.0` |
| **Status** | Founder Working Baseline |
| **Owner** | Product / Founder |
| **Reviewers** | Product Lead<br>Design Lead<br>Engineering Lead<br>Compliance Lead<br>Legal Lead<br>Risk Lead |
| **Approvers** | Project Owner<br>Product Lead |
| **Last Updated** | `2026-12-21` |
| **Classification** | Internal |
| **Related Documents** | DOC-00 Documentation Governance<br>DOC-01 Product Overview & Positioning<br>DOC-03 Regulatory, PSP & Acquirer Assessment<br>DOC-04 Compliance Certification Roadmap & Control Framework<br>DOC-05 Master PRD & Feature Requirement Index<br>DOC-06 User Journey, UX Flow & Service Blueprint<br>DOC-08 Notification, Receipt & Communication Rules<br>DOC-09 Payment Domain Architecture<br>DOC-10 Payout & Reconciliation<br>DOC-11 Refund, Cancellation & Chargeback<br>DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification<br>DOC-13 Promotion Engine, Coupon, Voucher, Referral & Membership Specification<br>DOC-14 AML, Anti-Cashout, Fraud & Risk Controls<br>DOC-15 Privacy, Data Protection & Record Retention<br>DOC-17 API & Third-party Integration Specification<br>DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification<br>DOC-19 Security, Tokenization & Authentication<br>DOC-22 Admin Management Dashboard Operations Workflow |

---

## 1. Purpose

This document defines the governed user-facing communication, disclosure, consent, and authorization requirements for the CardMore MVP.

CardMore must explain controlled Bill/Rent payment meaning clearly enough that Payers understand:

- what authoritative source context is being considered;
- who the economic Payee is where disclosure is permitted;
- what attached Evidence is present or required under the applicable Bill tier or mandatory-Evidence Rent rule, noting that Tier 1 Bills may proceed without attached Evidence;
- how much will be charged;
- what fees apply;
- when payment and payout may occur;
- what actions the user is authorizing;
- what happens if an owner-governed payment, adjustment or support outcome requires attention.

This document is a product and content specification. It is not a final legal opinion, privacy policy, terms of service, payment processing specification, or operations manual.

---

## 2. Scope

### 2.1 In Scope

This document covers material user-facing communication that affects authorization, financial or processing meaning, user consequences or permitted action, mandatory disclosure, risk or privacy, recovery, or an unavailable resolution.

It covers:

- product terminology;
- allowed and prohibited user-facing language;
- Payer payment-review content;
- OCR/autofill, evidence correction, duplicate warning, and evidence verification disclosure touchpoints;
- payment authorization content;
- fee, promotion, and total charge disclosures;
- multi-card payment disclosures;
- payout and settlement timing disclosures;
- refund, cancellation, dispute, chargeback, and reversal disclosure touchpoints;
- privacy and data collection notices at product touchpoints;
- content audit records required for authorization evidence.

Ordinary navigation labels, general helper text, marketing expression, and presentation-only copy do not become DOC-07-owned merely because they contain text. They remain with their existing owners unless they express or alter a governed Semantic, Disclosure, CTA, or approved Copy contract.

### 2.2 Out of Scope

This document does not define:

- final legal terms;
- final privacy policy;
- final card scheme, PSP, acquirer, or MCC rules;
- payment state machine;
- payout execution rules;
- refund and chargeback operations manual;
- notification templates;
- notification identity, trigger, recipient, channel eligibility, delivery, retry, delivery evidence, or read/archive behavior;
- route, screen, component, placement, or return-behavior definitions;
- business-condition evaluation, payment calculations, eligibility, authorization rules, resolver logic, risk decisions, or security decisions;
- database schema;
- API contracts;
- runtime registry or version-key implementation;
- exact Admin roles, permissions, approval screens, technical publication or activation mechanisms, or rollback implementation; the bounded eligible-Copy publication requirements in Section 17.1 do not select those details.

Those details belong in downstream or adjacent documents.

---

## 3. Current Decision Baseline

DOC-07 consumes the Payer-only product baseline: a Consumer User is a Payer; an economic Payee may be an individual or institution/company and need not be a User. User-facing content must distinguish Bills governed by the Tier 1/2/3 model from the separate mandatory-Evidence Rent journey, while preserving Category-bound acquisition, owner-controlled Payment/Payout gates, and the prohibition on open transfer, Payee-account, Request, Linking, To Receive, Receiving Info, reciprocal-visibility or legacy runtime concepts.

Exact Message IDs, final Copy, CTA labels, localization and presentation remain DOC-07-owned and are only drafted when their source owner has supplied the required meaning. This Founder Working Baseline alignment removes obsolete two-sided content; it does not approve replacement Copy, outcomes, CTAs, routes, identifiers or notification delivery.

| Area | Baseline |
| --- | --- |
| Launch jurisdiction | Hong Kong. |
| Product model | Controlled Category-bound Bills use the approved Tier 1/2/3 model; Rent remains a separate tenancy journey permitting Save before proof and requiring accepted applicable proof before Rent Payment. Neither creates open P2P, remittance, cashout or marketplace scope. |
| Bill and Rent acquisition | Payer selects Directory discovery or provides a Payee within a supported Bill Category, or begins separate Rent. Bill acquisition may use optional or mandatory attached Evidence according to its tier; Rent acquisition may be saved for later supplementation. Rent Payment requires accepted applicable attached tenancy proof. Acquisition itself creates neither a Request, Payee account nor Payment. |
| Economic Payee | An individual or institution/company recipient, subject to owner-governed source, Evidence, destination, risk, Payout and privacy outcomes. |
| Multi-card payment | MVP scope, up to 6 credit cards per payment/profile. |
| Payout rails | The adopted current MVP uses multiple enabled Processing Banks/company accounts (distinct from Receiving Bank) with manual electronic/FPS file and online-bank work plus cheques under DOC-10; exact bank setup, format and execution evidence remain unverified. EPS is not enabled by an illustrative earlier rail mention; automatic bank feed/payout/report APIs remain deferred. |
| Settlement timing | Gateway settlement and same-day-after-settlement payout are working assumptions subject to PSP/acquirer, bank, risk, legal, partner and reconciliation confirmation. |
| Fee model | Online payment processing service fee as a percentage of transaction amount; exact rates, allocation, configuration mechanism, and operational authority remain to be confirmed by their formal owners. Applicable fees and total charge must still be disclosed before authorization. |
| Bill verification | OCR/document AI may extract and autofill evidence fields; users must be able to review and correct material fields before submission. |
| KYC/KYB | Individual eKYC and business KYB are working assumptions; provider and detailed checks remain subject to formal owner confirmation. |
| Notifications | Eligibility, recipient, channel, template, delivery and preferences are DOC-08-owned. DOC-07 may supply owner-approved content only. |
| Retention | Indefinite retention remains the accepted product/governance direction, subject to DOC-15 and Legal/Privacy confirmation of lawful scope, required exceptions, restricted data classes and prohibited sensitive-data boundaries. No user-facing Copy, finite replacement duration or implementation mechanism is defined here. |
| Communication architecture | Governed material communication uses central authoritative contracts, bounded Domain Slices, layered composition, reference-only integration, and layer-level governance. Centrality is logical and does not require one matrix, file, physical registry, database, runtime service, enterprise registry, or new persistent object. |
| Eligible App-copy publication | Section 17.1 permits versioned publication of eligible already owner-approved Copy and meaning-preserving Locale Variants for compatible installed-App capabilities. It is not arbitrary Semantic, Disclosure, CTA-intent, workflow, permission or policy editing, and grants no new Admin role or permission. |
| Checkout authorization | Every applicable Provider Submission requires current payer authorization. Earlier review, authorization, profile or card selection, Resume, notification content, or provider return does not authorize a later Provider Submission. |
| Retired Instruction notification caller | Dedicated deliberate pay-later Instruction notifications and their resolver CTA are retired. Existing general Notification Detail/current-state, authenticated-Payer, permission, target and action-availability checks remain DOC-08-owned; no replacement alert or caller is introduced. |

Unconfirmed items above remain owner-assigned assumptions, affected-path dependencies or open questions until finalized; they do not alter the accepted product meaning.

---

## 4. Content Principles

| Principle | Requirement |
| --- | --- |
| Plain language | User-facing content should be short, direct, and understandable without legal or payment-industry knowledge. |
| No false certainty | Do not imply payment, payout, refund, or settlement is complete before the relevant system of record confirms it. |
| Explicit authorization | Payment requires clear payer action and recorded authorization. |
| Role clarity | Content must distinguish the Payer from the economic Payee without implying a Payee account, participant relationship, recipient action or reciprocal runtime. |
| Source clarity | Content must distinguish temporary capture, authoritative source, Declaration, attached Evidence where present or required, Payable Basis, Payment Obligation, Checkout, confirmed Payment and projection without changing owner rules. |
| Evidence clarity | Content must explain whether attached Evidence is absent, optional, present, required, pending or accepted under the applicable Bill tier or mandatory-Evidence Rent rule, without overexposing sensitive data. |
| Evidence display control | User-facing screens should show task-relevant evidence fields; sensitive extracted fields may be stored for approved purposes without broad display. |
| Fee clarity | Payer-facing fees and total charge must be shown before authorization. |
| Controlled change | Mutability is governed by communication layer. A configurable expression must not alter source-owned meaning, eligibility, authorization, route, payment, risk, privacy, security, or resolver logic. |
| Auditability | Key content versions and authorization decisions must be logged. |

### 4.1 Governed Communication Architecture

DOC-07 uses this logical architecture for material communication:

```text
Central Authoritative Contracts
    + Bounded Domain Slices
    + Layered Composition
    + Reference-Only Integration
    + Layer-Level Governance
```

`Central` means that each governed communicated meaning has one authoritative contract location and accountable owner. Central contracts may remain domain-specific. Cross-domain reuse is permitted only where meaning, owner, disclosure, prohibited implications, and CTA constraints genuinely align. This architecture does not require one large matrix, one physical registry, one database, one runtime service, one enterprise registry, or one new persistent object.

#### 4.1.1 Communication Layers

| Layer | Governs | Must not govern |
| --- | --- | --- |
| Semantic Contract | User-relevant meaning, required understanding, must-communicate facts, must-not-imply facts, audience, and authoritative source references. | Source-condition evaluation, payment logic, route choice, security/risk decisions, or runtime schema. |
| Outcome and Resolution Relationship | The communicated relationship to a source-owned Outcome and owner-permitted Resolution Strategy. | Redefining an Outcome, inventing a Resolution Strategy, creating a persistent status, or making an unavailable capability available. |
| Composition Rule | Permitted structure and relationships among already-supplied Semantic, Disclosure, CTA, and expression elements. | Determining whether a condition is true; executable if/else branching; eligibility evaluation; payment calculation; route selection; authorization; or resolver, risk, privacy, or security decisions. |
| Disclosure Contract | Mandatory communicated meaning, prohibited omission, disclosure boundary, and reference to the owner of the underlying obligation. | Inventing legal, payment, privacy, risk, or compliance requirements. |
| CTA Contract | User-facing action intent, referenced capability, route, or resolver, revalidation requirement, prohibited implication, and unavailable-action treatment. | Current eligibility, authorization, executable action logic, route decisions, or security decisions. |
| Copy | Approved user-facing expression of the applicable Semantic, Disclosure, and CTA Contracts. | Changing facts, consequences, eligibility, disclosure, or action meaning. |
| Locale Variant | Meaning-preserving localized expression of approved Copy. | Locale-specific business logic, weaker disclosure, or broader action authority. |
| Presentation Mapping | Mapping of approved expression to an owner-defined route, component, surface, slot, or channel. | Inventing routes, screens, components, notification triggers, or domain statuses. |

Semantic is authoritative. Composition defines communication structure. Disclosure defines mandatory communicated meaning. Copy and Locale express accepted meaning. Presentation Mapping determines where and how that expression appears. A later layer must not contradict or silently broaden an earlier authoritative layer.

#### 4.1.2 Core Invariants

1. Every governed communication definition or mapping must reference authoritative business contracts instead of embedding executable business semantics.
2. Referencing a contract does not transfer ownership of that contract.
3. Reference validity proves traceability only; it does not prove current eligibility.
4. Current eligibility and permitted action must be revalidated by the authoritative source owner.
5. Composition does not execute business branching.
6. Disclosure does not invent the underlying obligation.
7. A CTA Contract references action intent, capability, route, or resolver without embedding eligibility.
8. Copy and Locale must preserve accepted required and prohibited meaning.
9. Presentation Mapping must use owner-defined product structure.
10. AI may propose an expression but must not redefine intent, approve its own output, or gain activation authority.
11. The CardMore Documentation Development Workflow remains the sole canonical Documentation Workflow.
12. No new persistent object may be introduced unless an authorized technical decision demonstrates that it removes more complexity than it adds.
13. Checkout is a representative Semantic Validation subject, not the centre of the architecture.

#### 4.1.3 Reference Contract

A Reference Contract is a logical governance requirement. It must identify:

| Property | Requirement |
| --- | --- |
| Authoritative target | Identify the referenced formal rule, condition, Outcome, Resolution Strategy, disclosure constraint, capability, route, resolver, notification authority, audit owner, or acceptance owner. |
| Target owner and authority | Identify who owns the target and the authority under which it applies. |
| Reference purpose | Explain why the communication depends on the target. |
| Dependency or supersession identification | Make the applicable dependency and any replacement or supersession discoverable without prescribing technical keys. |
| Authority retention | State that the source owner retains authority. |
| Referential validity | Permit missing, replaced, or superseded references to be identified during review and alignment. |
| Revalidation | Identify the source owner responsible for current condition or action-availability revalidation. |
| Permitted projection | State what DOC-07 may communicate or summarize. |
| Prohibited embedded content | Exclude eligibility expressions, calculations, authorization logic, route decisions, resolver implementation, risk/security decisions, and executable amount, threshold, funding, or configuration rules. |

Reference validity does not establish current authorization, route availability, payment or evidence state, risk/security permission, resolver result, or validity of stored Copy, Locale, Presentation, or Notification data. Technical reference syntax, JSON, schema, runtime keys, database structures, error codes, and fallback algorithms remain outside DOC-07.

#### 4.1.4 Registry Contract

`Registry Contract` is an authority declaration and discoverability rule, not a physical registry or application.

| Property | DOC-07 requirement |
| --- | --- |
| Owner | Identify the accountable owner of the governed communicated meaning or mapping. |
| Authority | State the material communication authority being declared. |
| Reference Purpose | Connect the communication to source-owned conditions, capabilities, presentation, notification, runtime, and acceptance owners. |
| May Reference | List the permitted authoritative target types. |
| May Be Referenced By | Identify permitted consuming documents or later authorized implementation material. |
| Must Not Define | Exclude source business logic, routes, notification triggers/delivery, technical schemas, Admin roles, and lifecycle status. |
| Authority Retention | Preserve every referenced source owner's authority. |
| Version Policy | Require governed replacement or supersession when meaning changes; final version syntax remains deferred. |
| Change Policy | Require the canonical Workflow, owner review, impact analysis, and later authorized alignment. |

#### 4.1.5 Bounded Domain Slices

A Bounded Domain Slice is a navigation, composition, coverage, transition, or validation view over authoritative contracts. It may assemble references and show domain coverage, but it must not duplicate, redefine, or independently own referenced Semantic, Disclosure, CTA, or source rules.

A genuinely domain-specific Semantic may remain domain-specific, but it must have one authoritative contract owner before the Slice references it. Checkout may be used as a representative validation subject without producing a complete Checkout message inventory or expanding unrelated Refund, Settlement, Payout, Admin Approval, or Account Linking inventories.

#### 4.1.6 Prototype Boundary

Semantic, mandatory Disclosure, prohibited meaning, CTA intent/type, Reference/Registry governance, Domain Slice boundaries, and logical traceability are prototype-independent and may be governed before final UI evidence exists.

Exact Copy, final CTA labels and hierarchy, surface, component, slot, responsive treatment, visual prominence, final focus/announcement behavior, and final Presentation Mapping remain prototype-dependent where current evidence is insufficient. `Defer for Prototype` must not conceal an unresolved Semantic, Disclosure, prohibited meaning, or CTA intent.

---

## 5. Product Language Rules

### 5.1 Allowed Language

CardMore may use language such as:

- bill payment;
- card-funded payment;
- pay eligible bills by card;
- pay eligible invoices and fees within an accepted controlled Bill Category, or pay through the separate Rent journey, by card;
- pay a Payment Obligation arising from an accepted controlled Bill Category or the separate Rent journey;
- pay rent by card where supported;
- payment to approved payee;
- authoritative Bill source with the Declaration and attached Evidence required by its tier, or an authoritative Rent source (which may be saved before proof) with accepted applicable attached proof when used for Rent Payment;
- payer authorization;
- payment processing;
- payout or settlement to payee;
- receipt or confirmation record.

### 5.2 Prohibited Language

CardMore must not use language that positions the product as:

- wallet;
- stored value;
- cash advance;
- cash withdrawal;
- cashout;
- convert card limit to cash;
- send money freely;
- peer-to-peer transfer;
- remittance;
- bank account top-up;
- pay yourself;
- open marketplace for any invoice;
- automatic tenant charge;
- guaranteed instant payout.

### 5.3 Legal Review Required

Public website copy, app-store copy, onboarding terms, checkout disclosures, privacy notices, and payment authorization language must be reviewed before launch.

### 5.4 Copy and Localization Quality

Apply these shared quality rules to App interface copy without transferring ordinary-copy ownership under Section 2.1 or changing a source-owned rule, action or disclosure.

| Concern | Requirement |
| --- | --- |
| Concise, complete English | Use short, clear English that preserves the original required meaning, conditions, disclosures, actions and truthful known or unknown result. Shortening must not remove necessary meaning. |
| Existing button layout | Prefer short English that fits on one line within the existing button bounds and preserves the overall layout. If the shortest clear wording still does not fit, retain necessary meaning and record the exact screen/button for review; do not silently accept the exception or redesign the layout. |
| Readable localization keys | Use short, plain-English descriptions of the user-visible function, screen or step, and text purpose. Avoid internal component/route names, excessive technical jargon and meaningless numbers. A reader of the copy map should identify the function and text purpose from the key alone. |

These rules do not select key syntax, a library, language options, default/selection precedence or fallback policy. They do not approve a translation or change the publication authority in Section 17.

### 5.5 Copy and Localization Acceptance Checks

| Concern | Check and pass condition |
| --- | --- |
| Concise, complete English | Compare the English in scope with its original owner-approved meaning. It is concise and clear, with no lost condition, disclosure, action or required fact and no false certainty about an unknown result. |
| Existing button layout | On a narrow supported phone, check the previously single-line buttons in scope using their existing bounds. They remain single-line and preserve the overall layout and necessary meaning. Record any unresolved fit/meaning exception by screen/button; it is not a pass. |
| Readable localization keys | Blind-review sampled keys in the copy map without opening screens. The reviewer can identify the user-visible function, screen or step, and text purpose; internal naming or meaningless numbering does not have to be decoded first. |

These are requirements for later implementation evidence, not evidence that translation, key extraction or device checks have been performed.

### 5.6 Fixed Interface Text and Configurable Business Content

Use the source appropriate to the text, without transferring its existing approval authority:

| Text kind | Authoritative expression source |
| --- | --- |
| Fixed interface text, such as the Bill Category field label | App locales supplied with the App. Do not maintain an editable business value as a per-value translation in those resources. |
| Admin-maintained configurable content displayed to users, such as a Category display name | The owning business version, maintained in Traditional Chinese, Simplified Chinese and English through the authorized Admin capability. The App's effective language selects the corresponding variant from that same version. |
| User-entered data or a legal/original name | Its existing data and original-name rules. A language selection does not authorize translation or alteration of the recorded value. |

For the first business example, DOC-05 §3.1.1 owns the Category display names and bound Bill history; DOC-22 §17.1 owns authorized three-language preparation and one Confirm Publish for new or edited display-name content, including preservation of staff-edited Simplified Chinese. An otherwise authorized retirement-only action does not force translation or backfill of unchanged legacy names. Adding or renaming a Category must not require a new App-maintained Category translation table. The approved example is `會計費用 / 会计费用 / Accounting fees`; this does not approve translations of the other initial Categories.

An old Bill uses only a confirmed translation belonging to its bound Category version and retains its original recorded name. A historical single-language version with no confirmed translation remains `Open` with Product / category owner and Content unless specifically evidenced original handling applies. Do not invent a global fallback, silently translate/backfill history or substitute a later version's name. Category acceptance is recorded under DOC-05 §19(2) and the existing S08/S11/S27 Handoff cases; the quality checks in §5.5 continue to apply.

This source split does not broaden ordinary-copy ownership, formal notification/channel authority, Admin permissions or the eligible already-approved App-copy publication capability in §17.1. It selects no new language/default/fallback policy, route, library, schema or publication mechanism.

---

## 6. Retired Request-Origin Labels

Request-origin labels, payee-created request content and recipient-side review language are retired from active MVP. They do not define an outcome, message, CTA, route, notification, reader, adapter or fallback. Append-only revision history remains provenance only.

---

## 7. Payer Review Disclosure

Before payment authorization, the payer must be shown a clear payment summary.

Required fields:

| Field | Requirement |
| --- | --- |
| Payee | Show approved payee name or display name. |
| Source context | Show owner-approved source and economic-Payee facts without implying a participant relationship or Payee action. |
| Category | Show the selected accepted controlled Bill Category or separate Rent context; no additional Category is implied. |
| Amount | Show owner-supplied obligation-funded Checkout Target/current Funding Leg value, distinct from payer charge; do not derive fee, capacity or metric policy from a fixture. |
| Service fee | Show payer fee where applicable. |
| Total charge | Show final amount charged to the payer. |
| Payment method | Show selected card or selected split-card payment profile with masked funding summary. |
| Multi-card split | If applicable, show split amounts, masked card summaries, and any action-required profile issue before authorization. |
| Evidence | Where attached Evidence is present or required, show the owner-approved summary or accessible view subject to privacy rules; Tier 1 Bills must not imply that attached Evidence exists. |
| Verification status | Show role-appropriate evidence status where action is needed, such as pending correction, pending review, duplicate warning, or rejected evidence. |
| Timing | Show expected processing, settlement, and payout timing where relevant. |
| Refund/cancellation note | Show applicable high-level limitations or policy link. |
| CardMore role | Explain that CardMore facilitates payment of an eligible Bill/Rent Payment Obligation to an approved economic Payee. |

The payer must be able to cancel or go back before authorization. Supporting profile/card/source selection returns to its actual caller/draft and is not authorization or submission. Continue names the exact unfinished Checkout/mode/remaining legs, not an Instruction or new attempt; terminal work is not continuable.

---

## 8. Payer Authorization

### 8.1 Authorization Action

Every applicable Provider Submission requires current payer authorization after the payer has reviewed the applicable current facts and consequences. Authorization applies only to that Provider Submission.

A prior Checkout review, Payment Profile selection, card selection, earlier Funding Leg authorization, provider return, Resume action, notification, or saved instruction must not silently authorize a later Provider Submission. Revalidation or a material change may require renewed review and authorization before execution continues.

The authorization action must be explicit. Adaptive Checkout presentation may combine, separate, or omit presentation steps according to the current valid task; it must not be converted into one mandatory fixed final screen.

The authorization action should not be preselected, hidden, implied by source or Evidence viewing, or bundled with unrelated consent.

Payment passcode entry is a separate payer confirmation condition before payment authorization proceeds; it is not payer authorization itself. DOC-09 owns payment admission and payer authorization, DOC-14 risk triggers/actions, DOC-15 privacy conditions, DOC-17 provider/cardholder challenge contracts, and DOC-19 security enforcement including only its expressly selected controls.

Under DOC-09 Section 23, the payer explicitly selects the current applicable policy checkbox; opening details or scrolling through them is not mandatory. Closing the details retains the unchanged choice. Single-card holistic review may also be that card's review, without a duplicate review popup. Present Payment Passcode, any applicable extra verification and deliberate payer authorization as distinct conditions; they may share a page, but the last passcode digit cannot silently mean consent. Each new Split submission retains its own fresh Payment Passcode and explicit authorization. A material content change requires applicable renewed review; this does not settle the still-Open repetition of an unchanged policy checkbox or threshold comparison basis.

Deliberate deferred Payment Instruction creation and its dedicated `Pay Now` caller are retired. Retained incomplete Checkout continuation does not imply a new pay-later arrangement or carry forward payer authorization.

If payment quote, promotion quote, card eligibility, fee, timing, or other material terms are revalidated when the payer returns, the updated terms must be shown before submission.

If a saved split-card profile is incomplete because one card is removed, expired, suspended, invalid, or otherwise unavailable, wording must explain that payment cannot proceed until the affected card is replaced, removed, or updated.

### 8.2 Authorization Statement

The authorization Semantic and Disclosure Contracts must communicate, for the applicable next Provider Submission:

- the payer's deliberate authorization intent;
- the applicable authoritative source context, without implying that source establishment or Evidence itself authorizes payment;
- the current Funding Leg obligation-funded amount and the applicable payer charge supplied by their owners;
- the selected masked funding method or methods;
- material fee, benefit, destination, timing, evidence, and changed-term consequences supplied by their owners;
- that authorization is distinct from submission, provider evidence, confirmed Payment, full Checkout funding, Settlement, and Payout;
- that another Provider Submission requires its own applicable authorization; and
- that an unavailable or disabled authorization action must use an owner-approved explanation or resolution without exposing protected internal reasons.

No active deferred-Instruction Save/confirmation statement is required. Existing Checkout/funding selection, review and continuation remain distinct from current payer authorization and Provider Submission.

The exact authorization statement, CTA label, surface, hierarchy, and presentation remain `TBD` pending prototype evidence and Legal / Compliance / Payments / Product review. This deferral does not postpone or weaken the presentation-independent authorization semantics above.

### 8.3 Authorization Record

CardMore must preserve evidence of what the payer was shown and accepted for each applicable authorization. The evidence must remain logically traceable to:

- the Payer and applicable authoritative source context;
- the applicable Checkout, Funding Leg, and Provider Submission references supplied by DOC-09;
- the Semantic, Disclosure, and CTA Contracts;
- the approved Copy and Locale Variant;
- the Presentation Mapping used;
- applicable amount, fee, benefit, masked funding, destination, timing, evidence, quote, policy, and material-change references supplied by their owners;
- the authorization occurrence, timestamp, and result; and
- any applicable Notification template or channel variant without treating notification state as authorization evidence.

DOC-07 defines this user-facing evidence intent. DOC-09 retains payment and authorization-rule ownership. DOC-18 owns the reviewed business occurrence, historical-basis, lineage, audit-meaning and explainability handoff; final fields, schema, machine events, correlation design, storage, and implementation remain separately gated.

For the clarified current-policy choice, preserve the then-presented policy/content basis and explicit selection separately from passcode proof, applicable challenge and payer authorization. Verify that ordinary detail Close does not clear the unchanged selection, no forced open/scroll is introduced, and material change is not accepted on stale presentation. Positive and negative evidence must distinguish actual user prompts/inputs from route entry and backend reauthorization. No new Outcome, Message or Notification ID, exact Copy, fixed final page, recovery right or technical recording schema is selected by this clarification; existing communication mappings and owner-defined unknown/cancel handling remain.

---

## 9. Payer-Authorization Content Boundary

DOC-07 may describe current Checkout, retained continuation, payer authorization, confirmed result and owner-supplied safe next handling. Deliberate pay-later Instruction communication/actions are retired. It must not create an economic-Payee action, acceptance, reminder, Request delivery, recipient library or reciprocal communication. DOC-09 owns payer authorization; DOC-07 supplies only the communication mapping.

DOC-07 may communicate owner-approved source capture, Declaration, tier-dependent attached Evidence, verification, Checkout, Payer authorization, Payment Result, optional post-Payment Save, Activity/Receipt and source Archive meaning. Tier 1 content must not imply mandatory attached Evidence; Tier 2/3 content must distinguish Evidence presence from acceptance; Rent content must preserve mandatory attached Evidence and acceptance-before-Payment. DOC-07 must not create Category-specific rules, a Payee action, recipient library, link, delivery, acceptance, reminder or reciprocal communication. Exact expression remains deferred to the applicable DOC-07 slice and source-owner input.

Within these source-approved flows, ordinary Bill/Rent review/save communicates Save rather than Continue Payment. Confirmed creation offers View/Home independently of Pay eligibility. Retain the ordinary Bill exact-source `立即付款` result action; for Rent, executable Pay is offered only on the independently eligible current saved tenancy. If missing proof or awaiting owner review, offer only the permitted supplement or waiting explanation instead of executable Pay. Edit success does not gain this action. Immediate-pay has no forced prior Save. Add/Save has no C1/G1/G2 admission evaluation or reservation; the former C1-specific no-Save/current-payment fallback no longer applies. Independent Save failure, cancellation and unknown results retain truthful source-owned handling and do not create a generic alternative-Pay fallback. Every Pay action still revalidates current source, Declaration, Evidence/tier, destination, ownership, risk and fresh authorization; the CTA is not a readiness claim.

Optional post-Payment Save uses DOC-05 §10.1: confirmed successful Save is authoritative, known decline and unknown remain distinct, Retry first reconciles the original effect, and Skip/exit must not say cancelled, failed, unsaved or history-only merely because the user left. A permitted confirmed-result receipt/public-proof artifact may precede optional Save only under independently supplied current access/identity/eligibility and returns to Result; no general history/list or Save-from-Activity right is communicated. This is not the notification-preference expired-operation contract.

For Bills, the communication contract keeps Declaration separate from Evidence, Save, Payer authorization, Payment and Payout. Add Bill communicates reviewed declared facts and deliberate confirmation before the distinct Save-admission outcome. An owner-confirmed non-material edit may communicate ordinary Save; a material edit communicates only the owner-defined proportionate reconfirmation. A Pay action with unchanged declared facts communicates current Payment terms and the separate applicable authorization, not a repeated full Declaration. The recording handoff distinguishes four occurrence contexts: Add Bill; a Pay progression that establishes a new Bill/Rent source; an applicable owner-defined Bill/Rent source setup; and a material change to a Saved Bill/Rent source. Exact wording, legal sufficiency and reconfirmation treatment remain with their owners. DOC-19 may enforce the relevant security boundary but does not change these product meanings or select Copy.

---

## 10. Rent and Tenancy Content

Rent and tenancy payments are MVP scope but require enhanced content controls.

Rent-related screens should explain:

- a new tenancy may be saved while proof is missing or pending, but Pay requires accepted applicable tenancy proof and the other current gates;
- extracted tenancy data may include sensitive fields that are not all displayed in the UI;
- landlord, property manager, or payee verification may be required;
- payer-landlord or payer-property relationship checks may apply;
- limits, manual review, duplicate detection, and risk review may apply;
- duplicate or reused tenancy evidence may trigger warning, hold, or review;
- payout may be delayed or blocked if checks fail;
- each applicable Payment requires the owner-governed current authorization; this document does not define a recurring authorization model.

For the authenticated Payer in `BILLS-ADD`, `BILLS-DETAIL-RENT` or its existing evidence caller, use the following bounded communication contract. DOC-05 §7.8, DOC-06C §§5.7.1/5.9 and DOC-12 §5.2.2 decide the result; Copy communicates but does not decide it.

| Source result | Required meaning and owner-permitted action | Must not imply |
|---|---|---|
| Initial or missing tenancy proof | Offer upload for prefill; when still missing near completion explain Save now and supplement later. Confirm only the actual Save; return to the same tenancy to supply proof. | OCR, Save, upload, or pending review is acceptance or permission to pay. |
| Monthly rent needs proof, or comparable basis unknown | At the amount edit explain that the changed monthly amount needs supporting proof or clarification; on Save lead to that action. If the proposed monthly amount is below the DOC-05 threshold against the latest document-supported verified monthly amount on the same basis, even an increase can reuse the verified tenancy if otherwise qualified. Unknown basis is not below threshold. | Card-charge comparisons, a guessed verified amount or a previous unverified edit as the new baseline. |
| Eligible term-only renewal | Ask for continued-residence and new-term confirmation; distinguish the new term from the original proof's period/end. Where conditions fail explain the actual safe next action instead. | The old document proves the new term; rejected/withdrawn proof has been reinstated. |
| Proposed change of receiving name, bank or account | Explain on edit that a material saved change goes to human review on this Rent; do not ask the Payer to attest that the economic Payee changed. Distinguish 提供資料, waiting (處理中) and a specific 補交資料 request; after reply, return to waiting on the original case. Mention dated attributable instruction evidence only where the Payee is unchanged. After approval show the effective arrangement, with no extra completed-case CTA or request to replace a still-applicable lease. | Formatting alone opens review; an upload, intake or referral approves the submitted facts, tenancy or new recipient; waiting promises a review time or SLA; a proposal proves a different Payee; a screenshot proves bank validity, tenancy or eligibility; “可付款” follows from approval alone. |
| Field cannot change on original tenancy | Explain that the property, tenant or payer–tenant relationship needs applicable new setup; keep original details/history intact. | A cheque delivery address changes the property, or setup retroactively replaces a recipient. |
| Day saved, other facts pending | State the newly effective payment day after confirmed Save and ask the Payer to use it. Identify separately what still needs proof or human handling. | Delayed next-period-only effect, automatic payment, alteration of prior authorized results or acceptance of every change in a combined Save. |

Where cancelled, interrupted, stale or unknown, report only what is known; return/reconcile the same source or operation before asserting Save, review or eligibility. If only owner/human review is pending, explain waiting: do not prompt duplicate upload or imply approval. Offer a contextual supplement/correction only if the owner actually requires and permits it. Original expiry alone is not such a requirement for a qualifying renewal. If account, assurance or source revalidation fails, retain only a safe caller reference where permitted; conceal protected content and withhold the action. Routine messages use necessary masked particulars. Preserve existing DOC-15 purpose-authorized inputs, reviews and protected document views under DOC-19 controls; create no right to new access, full reveal, download, retention or staff action. Do not expose unrelated third-party data, internal risk reasoning or a generic screenshot-sharing right. DOC-18 retains the original basis; DOC-21/22 support only already permitted handling. No new DOC-08 notification. Outcome/Message IDs, exact locale wording and final presentation remain owner/prototype TBC, not a new status. DOC-06D §8 and DOC-20 RENT-01–11 check these meanings.

Final rent wording must be reviewed before launch.

---

## 11. Fee, Promotion, and Total Charge Disclosure

Before payer authorization, CardMore must show:

- payment amount;
- service fee;
- discount, coupon, promotion code, or subsidy where applicable;
- reward, voucher, miles, or membership benefit impact where applicable;
- total charge;
- who pays the fee where relevant;
- whether a fee is refundable, non-refundable, reversed, or adjusted under applicable policy.

Exact fee rates and allocation remain `To be confirmed` by Product / Commercial and the applicable payment owners. Promotion calculation and entitlement rules belong in DOC-13; current payment, quote, and action eligibility belongs in DOC-09; refund and reversal rules belong in DOC-11. DOC-07 retains the required user-facing disclosure of applicable fees, benefits, total charge, allocation meaning, refundability, and user consequences, but it must reference rather than define those source rules or their configuration mechanisms.

For an issued reward, `REWARD-DETAIL` must disclose the full benefit, eligibility, restrictions, usage method, limits, issue and usage dates, expiry, status explanation, and complete terms and conditions. Checkout-applied rewards must be shown as available candidates only after current eligibility is evaluated in DOC-09 checkout; viewing details must not imply selection, reservation, use, or guaranteed application.

CardMore must not hide payer-facing fees inside vague or misleading wording.

### 11.1 Coupon/Voucher Bounded Communication Slice

This slice implements DOC-13 Sections 4.5 to 4.7, 5.5, 6, 8.7, 10 and 11; DOC-09 Section 17.3; DOC-11 Section 11.1; and DOC-06B Sections 5.16/5.20. It does not select a route, status, notification or technical representation. The accepted source is the G-C10/GR-29 handoff, SHA-256 `029eb33673310a8d9912b91e32a419b72b03dfbe4a57cb49d55cac55644fa067`. Source `GC10-01` to `GC10-28` and DOC-20 Section 4.1 provide acceptance anchors. Final machine Outcome codes, Message IDs, unapproved exact Copy/Locale, presentation slots and accessibility details remain owner-assigned `TBD`; source-required meaning and permitted next handling below are not optional.

| Source/context and outcome meaning | Semantic/disclosure contract | Owner-permitted CTA, revalidation and return | Notification / history / acceptance |
| --- | --- | --- | --- |
| Offer/Referral claim succeeds or already succeeded | Explain earned versus formally issued. Show the same coupon, actual issue/expiry and preserved terms; route 3 is direct code, not an issued reward. Authenticated owner context only (`D2`). | Claim only while currently permitted; repeated/unknown result queries the original operation. View Reward/Done uses DOC-06B's actual original caller and existing shared detail/list. No second claim from an already issued item. | DOC-08 `NOTIF-PROM-001` and applicable existing Referral relationship, without duplicate issuance; DOC-18 Section 4.9; GC10-02/05/08/09. |
| Issuance capacity exhausted | Explain the known full-capacity outcome (source expression "已滿額") without claiming entitlement was never earned or promising a reserved place. Do not expose private budget or unrelated users. | No new issue. Use existing safe detail/list return; any later claim requires a fresh permitted capacity check, not guessed release or repeated unknown submission. | No new notification selected; original claim/quota basis under DOC-18; GC10-08. |
| External route-1 coupon before confirmed activation | Disclose selected original-code/QR method, original expiry, display duration and that successful opening consumes the one opening opportunity; even unredeemed merchant use will not reopen the ended window. Detail alone does not activate. Credential is concealed. | Deliberate confirmation activates only after current owner/availability/method checks; Cancel before activation returns to the same detail without consuming the opportunity. A submitted unknown first queries its original result. | No new activation notification selected; access/activation history under DOC-18 and DOC-15/19; GC10-10/11/13. |
| External activation known; display active or ended | Communicate known "已啟用" / "顯示已結束" facts and original deadline separately from merchant redemption. Do not say Used merely from activation, display end, reveal/copy or external return. Merchant expiry enforcement is not promised. Credential disclosure needs current `D2` owner context and DOC-15/19 controls. | Reopen/retry reads the same activation and countdown; no new window. Display only the selected method while permitted. Ended/expired/foreign context offers safe existing return, no credential or reset action. | Existing `NOTIF-PROM-009` can express only owner-confirmed eligible facts, never fabricated redemption; no new trigger selected; GC10-11/12/13/25. |
| Checkout coupon/code quote | Identify the one designated card/Leg, its minimum, auto Card Offer, fee-only versus payment-amount discount, capped actual proposed benefit and final charge. Remaining face value is not cash/change or another card's credit. | Select one issued coupon or enter one direct code in the same slot. Re-evaluate material card/amount/split/terms/capacity changes and obtain current quote review. Detail Close retains selection and the real Checkout caller. | Quotation alone is not `NOTIF-PROM-003` or consumption; original quote history; GC10-14 to GC10-18/22. |
| CardMore-own discount, HK$0 or split known/unknown result | Approved source annotation: 「CardMore提供的折扣券，扣減的額由CardMore承擔」. Explain actual applied benefit, not unused face value; keep original principal/fee/card charge/company responsibility separate. Valid own support and DOC-09 accepted positive-card or explicit zero confirmation can confirm the same Leg/one Payment, not provider capture of the subsidy or another Payment. Actual bank funds/Settlement/Payout are separate. Other sponsors are determined by accepted Offer, not code origin. | Recheck current quote/gates and recover original operation. Effective zero confirmation commits Target/allocations/snapshot; no editing/replay or unsafe Pay again. Existing caller only, no new route/factor. | Existing eligible source-result notification/receipt only; no fictitious Provider Submission/bank result. DOC-18 company-support history; GC10-18/19/20/21/27. |
| Effective G-C10 refund/correction | Show verified selected-transaction partial/full principal and applicable fee/remaining facts under DOC-11. Partial does not restore coupon/code use; qualifying full restores original once/expiry/source, not another card or external opening. HK$0 is not bank refund. | Existing permitted action/caller only, no new refund screen or authority. Refresh actual restoration; unknown queries original. | Existing DOC-08 communication unchanged; DOC-18 original/correction and GC10-23/24/25/27. |
| Unauthorized/foreign/stale/unavailable protected action | Safe neutral unavailability; never reveal credential, another person's coupon, internal reason, merchant payload or raw backend error. Staff content is purpose-limited (`DI`/permitted role context), not public copy. | Stop the protected action and use the existing safe owner return or already-permitted Support handoff; no override or substitute coupon is invented. Revalidate any later allowed action. | No new notification/Support capability selected; existing DOC-21/22 owner-permitted handling, safe denial/access history; GC10-13/28. |

The exact Chinese CardMore-own cost annotation above is Founder-supplied approved expression within its stated scope; other translations/IDs still require their existing owner treatment. It does not reassign merchant/partner liability or approve a new notification. Permitted variables use verified customer-visible name, actual benefit/currency, applicable minimum, original issue/expiry/display deadline, masked selected card and safe status explanation. Usable original codes/QR appear only through the protected authorized in-detail method, never ordinary cards, notifications, reports or general copy variables. Missing material facts must not be replaced with guessed values or success. DOC-08 owns eligible channel/template expression; selecting a template does not approve unapproved text or change recipient/channel/preference policy. Retain the exact selected approved template/version and actual-at-send facts. Notification failure changes neither issuance nor use.

DOC-06B supplies the surface and actual-caller focus/return; preserve understandable warning-before-confirmation, accessible countdown meaning and known/unknown distinction without requiring a new screen. Exact locale, focus/announcement mapping and IDs remain DOC-07/Design-owned `TBD`, with DOC-20 evidence required before acceptance. DOC-15 supplies masking/purpose, DOC-19 enforcement, DOC-18 business history, and DOC-22 only expressly permitted staff execution. Neither this slice nor its `TBD` items grant new permissions, financial consequences or provider capability.

---

## 12. Multi-Card Disclosure

Multi-card payment is MVP scope.

The payer must be shown:

- maximum number of cards allowed for the payment;
- amount charged to each card;
- masked card summary for each card;
- total charge across all cards;
- fee treatment for split payments;
- what happens if one card authorization fails;
- what happens if only part of the split-card payment is funded;
- that an incomplete Checkout may already contain one or more confirmed Payments while its Checkout Target remains partly unfunded;
- that Checkout completion, Payment confirmation, Payment Obligation Effective Coverage, and downstream Payout are separate concepts owned by DOC-09 and DOC-10 as applicable;
- whether the payer must re-authorize after changing card split amounts.

The confirmed MVP maximum is 6 cards per payment/profile. `OQ-07-004` remains `Answered: 6` and must not return to `Open` or `TBD`.

Any narrower partner-, risk-, or category-specific restriction, its configuration mechanism, operational authority, and technical enforcement remain `To be confirmed` by Payments / Risk / Product / Operations and their formal owners. DOC-07 owns user-facing disclosure of the applicable maximum and any current narrower restriction; it does not own eligibility, restriction logic, configuration, Admin authority, or enforcement.

---

### 12.1 Reminder and Retained Checkout Disclosure

CardMore must distinguish the retained user-facing concepts:

| Concept | User-Facing Meaning | Action Destination |
| --- | --- | --- |
| Bill source-bound reminder | Current Bill period/date/Three-or-Once preferences under DOC-06C, with no payment execution or new obligation. | Same Bill detail inline settings; applicable results share those settings. |
| Retained Rent reminder | Existing separate Rent due/manual policy and permitted management consumers, not the Bill interval policy. | Applicable Rent detail/retained reminder caller under DOC-06C. |
| Deliberate Payment Instruction action alert | Retired feature meaning, not a current message/CTA or notification requirement. | No active dedicated caller; existing IDs remain reserved under DOC-08. |
| Incomplete Checkout continuation alert | Immediate payment execution started but the Checkout Target remains partly unfunded. This is not a Payment Instruction. | The preserved Checkout context. |

Bill/rent reminder cycles, custom reminder dates, reminder toggles, and reminder deactivation must be described as reminder tools only. They must not imply automatic recurring payment, stored authorization, card authorization, gateway submission, payout readiness, or payment completion.

Bill wording distinguishes required B/D and upfront unselected seven intervals, current deadline versus original-D+I, selected-period custom date, Three/Once/no backfill and explicit forward-purpose from automatic payment. Off disables modes/hides pending dates without forbidding date selection; On restores choices. Whole-period paid, partial and pending meanings consume their authoritative owners, not UI sums. The existing valid-D/missing-B path is reminder preferences only, not source Edit/Save, payment-limit evaluation/reservation or a new projection. Rent wording keeps its separate policy.

If a reminder is linked to a recurring bill/rent frequency, the user-facing wording should distinguish recurring reminder scheduling from recurring payment authorization. Reminder route behavior belongs in DOC-06. Notification channel and template wording belongs in DOC-08.

Dedicated Instruction date/amount/setup, cancellation and `Pay Now` wording is non-active. Retained Checkout communications use only current owner-permitted actions and the existing Detail-first notification checks; no replacement alert or exact Copy is selected.

Incomplete Checkout wording must explain:

- the immutable Checkout Target;
- confirmed Payments and the remaining target amount;
- expiry of the continuation capability;
- that closing or expiry does not cancel or rewrite confirmed Payments or Payment Applications;
- that downstream Settlement and Payout treatment belongs to DOC-10 and does not determine whether the original Checkout is complete.

---

For Add/Save and Pay explanation, consume DOC-05 Sections 7.2/7.7 without duplicating the values table: Add/Save retains Declaration and independent source/Save requirements but has no C1/G1/G2 admission evaluation or payment-value/count reservation. At Pay, C1 uses selected principal/allowed prepayment aggregate, excluding fees, total card charge and individual Funding Legs; G2 adds only proposed principal not already counted in confirmed monthly usage. Zero disables only Category C1, not other gates. Preserve then-effective historical rejections and genuine independent Save failures/unknown results without a generic Pay fallback. Exact wording remains owner-governed.

Payout wording must separate normal readiness/release, actual Evidence acceptance, any separately authorized DOC-10 Evidence-hold exception, other holds, submission, bank outcome and arrival. An exception must never say Evidence accepted or money received; normal eligible Payout does not imply a generic manual/dual approval step. AI preliminary assessment is not Tier 3 per-transaction human approval. CS/fee-responsibility records do not promise a fee charge, Refund, bank result or automatic internal completion deadline; actual external deadlines retain their owner meaning. No new message ID, fee policy or execution result is invented here. Four 4B facts remain explicit: formally confirmed Payment, actual applicable company receipt, issued/已出賬 at effective bank-file generation or formal cheque issue, and arrived/已到賬 only with DOC-10 bank/Processing Report or cheque clearance/debit evidence. Issued is not actual debit/arrival; original historical labels keep their original basis. No new App state, message ID, channel or completion switch follows.

## 13. Authorization, Payment, Settlement, and Payout Meaning

CardMore must distinguish the following source-owned semantic conditions. They are not final user-facing labels, persistent-status definitions, or implementation enums.

| Semantic condition | Required communicated meaning |
| --- | --- |
| Payer authorization supplied | The payer authorized only the applicable Provider Submission. Authorization is not submission, provider evidence, confirmed Payment, full funding, Settlement, or Payout. |
| Provider Submission initiated | A provider-bound attempt was initiated. Its result is not established merely because the user left or returned from a provider surface. |
| Provider evidence unresolved | No definitive success or failure may be communicated until authoritative evidence is evaluated. Unsafe retry or alternate submission must not be implied. |
| Funding Leg successfully confirmed | The applicable confirmed Funding Leg produces one immutable Payment under DOC-09. Other legs and Remaining Checkout Target remain separate. |
| Checkout partially funded | Confirmed value is above zero and below Checkout Target. Confirmed Payments remain authoritative; unconfirmed value and Remaining Checkout Target remain distinct. |
| Checkout fully funded | Confirmed obligation-funded value equals Checkout Target. This does not imply Settlement or Payout completion. |
| Settlement pending or completed | Use only the current Settlement meaning supplied by DOC-10; do not infer it from authorization, provider return, Payment, or Checkout funding. |
| Payout pending or completed | Use only the current Payout meaning supplied by DOC-10 and the applicable payout owner. |

For a Tier 2 Bill, a confirmed Payment, the current Evidence condition, and a Payout hold or release remain distinct communicated truths. Receipt or proof communicates confirmed Payment and must not communicate Payout completion unless the Payout owner has confirmed it. Bill detail may explain a current Payout hold using owner-supplied safe context; ordinary Evidence lifecycle is not recast as payment-lifecycle Activity. `Transfer pending` is not a default expression for an Evidence-acceptance Payout hold because it could imply that Payout execution has begun. Exact safe wording, including any Payer action or no-action presentation, remains subject to DOC-07, DOC-08, DOC-10, privacy, risk and applicable owner input; this section creates no notification or new user-facing status.

Private Single/Combined receipt wording preserves actual eligible confirmed Payment membership and individual access, including a Single for an eligible partial split leg; it does not claim whole-Bill paid status. The separate seven-field public PNG follows DOC-08 §12.2 full current same-account linked-Bill coverage, source/transaction/reference binding and DOC-15 masking. Smaller target completion, one partial leg, pending/foreign/stale/tampered context supplies no public-proof entitlement. Missing arrival/reference facts cannot be guessed or imply Payout complete.

Receipt/Statement views render the actual permitted PDF and Download uses that file. Statistics is not a Statement and owner-supplied metric definitions remain Open. Result Save Image has no App thumbnail/new preview route: observed write completion alone permits Saved; a started download says initiated, while cancel/failure does not report saved. User-requested WhatsApp carries the same PNG and requires user-confirmed transmission; a source phone may select the recipient chat but is not public payload. Link/clipboard preparation is not attachment/send. Unsupported capabilities use truthful fallback, not fictitious completion. Exact unadopted copy, locale, Message/Outcome IDs and presentation mappings remain owner-assigned TBD.

Reward expressions distinguish earning source, category and current status; Restricted/Soon are conditions, not product categories. Unassigned qualification offers browsing active choices, while a named issued instrument uses its configured Use action rather than Claim again. Explain separate qualification, claim and issued usage rules/actual expiry using owner facts; no 30-day demo replaces the existing configurable seven-day Soon default. Viewing or ordinary permitted credential access/copy does not establish merchant use; route-1 deliberate confirmed activation consumes its one opening opportunity under Section 11.1, not redemption. External return does not prove use.

CardMore may disclose working settlement and payout assumptions only when the applicable PSP/acquirer, bank, payout, risk, legal, partner and reconciliation owners have confirmed them.

Do not promise guaranteed same-day payout unless the underlying payment, bank, risk, and operational conditions support it.

---

### 13.1 December 6 Bounded Semantic and Disclosure Alignment

| Actor / context | Required semantic or disclosure | Resolution and ownership boundary |
| --- | --- | --- |
| Payer cheque review | Distinguish actual cheque payee, chosen postal recipient, that recipient's address and applicable remark/reference; explain the immutable authorization snapshot before confirmation. | DOC-09/DOC-10 own financial consequences. Issued, mailed, cleared/debited and recipient arrival are not synonyms. An unknown result offers only the current safe owner resolution, not false completion/resend. |
| Payer selected benefit | Explain the actual selected trigger/method/publication/eligibility and capped result, separate original principal, fee, actual card charge and actual company benefit. Preserve S_in and A_in composition and pending/unusable explanations. | DOC-13 owns mathematics and pending composition; no UI-generated quote or production default. Existing own-zero same-Leg/one-Payment and refund semantics remain. |
| Recipient G-C12 communication | Marketing/optional purpose is not disguised as a mandatory account message. Historical sent content and frozen audience do not establish current target eligibility. | DOC-08 owns audience/channel/template/consent/delivery; existing Detail validates current permission/target/action and preserves caller. Unsupported/unknown content does not become success, Read or a new Inbox. |
| Staff permitted identity query | Distinguish purpose-authorized full CS contacts/ID-copy access from masked structured ID-number eye reveal, consumer-account masks and Marketing three-column export. | DOC-15/19/22 own access and audit. Do not add a new factor, universal approval or bulk-ID permission in copy. Other approved Ops/Risk scopes remain. |
| Staff financial result | 付款已確認 is the saved owner-confirmed Payment; 已收款 needs applicable actual company-bank evidence; 已出賬 means effective formal bank file or formally issued cheque, NOT actual bank debit/arrival; 已到賬 needs DOC-10 qualified actual evidence. Normal full arrival ends transfer without another 交易已完結 switch. | Four independent facts, not one new enum. Original historical labels retain then-meaning. Document 已核對/identity/receipt delivery never supplies funds evidence; no new App state/channel is chosen. |
| Staff Analytics | State metric/grain/period/currency, denominator, provisional/estimated scope, freshness and missing-source limitation. | Staff Analytics is distinct from Payer Statistics. Missing/partial/stale is not zero and zero denominator is N/A; accounting or attribution policy is not invented by display. |

Each material action links source rule → outcome → available safe resolution → message/disclosure → current CTA → independent notification/history/evidence where applicable. Preserve existing no-action/return/cancel/retry restrictions. Exact new Message/Outcome IDs, approved final locale Copy and presentation remain owner-assigned TBD; the accepted semantic contract does not select language fallback, provider behavior, new route, new notification ID or technical status.

## 14. Refund, Cancellation, Dispute, Chargeback, and Reversal Disclosure

The product must support status options and case handling for:

- payer rejection before authorization;
- payer query or clarification before authorization;
- payer dispute before authorization;
- cancellation;
- refund;
- reversal;
- chargeback;
- payout exception;
- operational hold.

Detailed policy and handling steps belong in DOC-11, DOC-21, and DOC-22.

DOC-07 owns the user-facing disclosure points:

| Condition | Disclosure Requirement |
| --- | --- |
| Before authorization | Show high-level refund, cancellation, and dispute limitations where material. |
| Provider evidence unresolved | Explain the known pending facts without claiming success or definitive failure, and do not imply a safe retry or alternate submission unless the owner currently permits it. |
| Authoritatively unsuccessful attempt | Explain the affected attempt or Funding Leg, that it produced no Payment, any confirmed value from other legs, any separate unconfirmed value, Remaining Checkout Target, and only an owner-permitted recovery after revalidation. |
| Partial funding | Preserve confirmed Payment facts and distinguish confirmed value, unconfirmed value, Remaining Checkout Target, continuation availability, and closing consequences. |
| After cancellation | Explain whether payment was not processed, reversed, or pending operational review. |
| Refund requested | Explain request status and expected review path. |
| Dispute opened | Explain that the case is under review and may require evidence. |
| Chargeback received | Show role-appropriate status and support path where applicable. |

Do not expose internal risk reasons or sensitive admin notes to users unless approved.

---

## 15. Privacy and Data Collection Notices

CardMore collects approved personal, Payment, Payee, business, identity, attached-Evidence where present or required, and transaction data to support onboarding, payment processing, fraud prevention, compliance, support, reporting, tax, audit, and record retention. Raw PAN, CVV/CVC, track data and prohibited sensitive-authentication values remain outside CardMore collection and retention.

Product touchpoints should include privacy notices where users:

- register;
- submit eKYC/KYB information;
- upload identity documents;
- upload bill, invoice, rent, tenancy, or other evidence;
- use OCR/autofill or correct extracted evidence fields;
- receive duplicate/reused evidence warnings;
- enter payer or payee contact details;
- authorize payment;
- open a dispute or support case;
- opt into notification channels.

Privacy notice content must be reviewed against Hong Kong privacy requirements, including collection purpose, use, transfer, retention, access, correction, direct marketing where applicable, and consent requirements.

Account, authentication, and material-change screens should explain the required action without exposing sensitive security detail. This includes phone SMS OTP verification, new-device 2FA, dormant-login reauthentication, password reset by email deeplink, payment passcode setup/change, and confirmation for material account, credential, payment profile, payout destination, or contact changes.

Where evidence, tenancy, KYC/KYB, payment profile, payout, or risk data is stored but not displayed, user-facing content should describe the purpose at a practical level and avoid implying that hidden fields are unused.

### 15.1 Account, Security, and Privacy Route Content

DOC-06B owns screen behavior.

Current applicability is source-owned: Google/Apple entry/Link/Unlink contracts are deferred for current work and enablement, not deleted; customer Update Identity and routine user-selectable Two-Step entry are cancelled. Conditional provider/recovery contracts below do not create current enabled actions or choose hide/disable presentation. Static Splash requires usable entry, not animated playback or a timer. Historical identity facts and mandatory assurance/staff reset conditions retain their owners.

User-facing content must:

- express current Phone/Email OTP Full Login without a password requirement and retain eligible existing Login PIN separately. Do not communicate Start/chooser as necessary for qualifying automatic cold entry or routine PIN solely for an owner-permitted under-three-minute live-process return; preserve independent assurance and public Start. Keep nickname/display name distinct from login identifiers; deferred provider entry must not be communicated as currently enabled;
- reflect DOC-06B Section 5.0.2: ordinary trusted-device Phone/Email login uses one selected-channel OTP unless current additional assurance applies; the ordinary tabs retain independent code/input/recipient/resend context and switching the view alone invalidates neither code. New/no-longer-trusted-device login requires a freshly requested separate code for the locked account's other registered contact, not a code earlier issued on the other ordinary tab. Give a safe explanation and post-login existing Trusted Devices pointer without automatic unlinking or compulsory removal; final Copy and unselected security mechanisms remain with their existing owners;
- explain unique verified identifiers, stable provider identity and explicitly enabled methods without email-based merging; registration verifies phone and required email before mandatory matching Login PIN, Terms/Privacy and confirmed creation;
- retain optional Set/Change Password and recovery wording only for their applicable capability, not password-first OTP login/registration; distinguish registration Login PIN, remembered PIN and the shared Payment Passcode;
- explain that matching email addresses do not automatically link, merge, or transfer accounts and that provider linking or unlinking requires an authenticated Account Security action;
- warn before unlinking a login method and prevent removal of the account's final usable login method;
- keep phone replacement's separate factors; email change communicates double NEW email, payment passcode/approved reauthentication, NEW-email OTP then confirmed profile update, with no old-email/registered-phone step or premature update success;
- present only `Not Verified`, `Processing`, `Verified`, `Failed`, or `Update Required` identity-verification labels with the context-aware actions defined in DOC-06B and the status-display matrix;
- distinguish incomplete capture from submitted provider processing, show no voluntary re-verification action after `Verified`, and prevent wording that encourages duplicate submission;
- explain that the cancelled routine Two-Step option does not cancel mandatory new-device, risk, contact-change, closure or other owner-required assurance; the separate Biometric Unlock control does not replace those gates;
- explain account-closure blockers, cancellation before finalization, login termination after completion, and the accepted indefinite-retention direction without implying deletion, while preserving DOC-15 and Legal/Privacy lawful-scope, required-exception and restricted-data qualifications;
- distinguish directly editable account fields, governed privacy/access/correction requests, and account closure without implying destruction of an underlying CardMore record;
- distinguish optional direct-marketing, personalization, and approved partner-data-use choices from required service, payment, security, risk, compliance, tax, audit, dispute, and retention processing;
- explain that data export uses protected in-app access and that privacy-request service timelines and legal outcomes remain subject to the approved privacy process.
- explain only source-owner-approved economic-Payee and destination disclosures; DOC-07 must not create a destination library, readiness label, source-version, request or change-warning contract.

### 15.2 Authentication Bounded Domain Slice

CardMore must maintain an Authentication Bounded Domain Slice for `ENTRANCE-ROOT`, `AUTH-LOGIN-FAST`, `AUTH-LOGIN-FULL`, `AUTH-RECOVERY`, `AUTH-REGISTRATION`, `ACCOUNT-ACTIVATION`, and their approved child flows.

The Slice is a reference-only navigation, coverage, transition, and validation view over authoritative contracts. It must not become a second Semantic owner, redefine route behavior, copy source-owned business/security logic, or require one wide record that couples Semantic, exact Copy, Surface, CTA, technical mapping, audit, and acceptance maturity.

The capability-aware Outcome and Resolution relationship remains confirmed. The Slice must keep these concepts distinct:

- an owner-defined **Outcome**, representing the operation or evaluation result;
- an owner-permitted **Resolution Strategy**, representing the current continue, restart, redirect, wait, Support, or stop handling;
- a DOC-07 **Semantic Contract**, **Disclosure Contract**, and **CTA Contract** governing communicated meaning;
- **Copy**, **Locale Variant**, and **Presentation Mapping** expressing accepted meaning when approved;
- a DOC-08 Notification relationship or `None` with reason;
- a DOC-18 business-occurrence, historical-basis, lineage and audit-meaning handoff, with technical correlation separately gated; and
- a DOC-20 acceptance handoff.

Multiple internal Outcomes may map to one neutral user-facing Semantic and Copy expression where separate wording would expose whether an account, identifier, credential, provider link, or security restriction exists.

The Slice must provide or reference the following layered coverage. Separate tables or views may be used when they remain linked to one authority; not every presentation-dependent or technical field must be final before the Semantic is governed.

| Layered coverage | Requirement | Current owner or handoff |
| --- | --- | --- |
| Source and context | Source requirement, owning route/domain, Outcome, actor/assurance context, and originating action. | Applicable route/domain owner. |
| Outcome and Resolution | Outcome classification, owner-permitted Resolution Strategy, eligible alternatives, and no-safe-path treatment. | Applicable route/domain/security owner. |
| Semantic and Disclosure | Required meaning, prohibited implication/reveal, disclosure level, and masking constraints. | DOC-07 with DOC-15/DOC-19 constraints. |
| CTA Contract | Action intent, owner-defined destination/capability, revalidation, safe return, and unavailable-action treatment. | DOC-07 mapping; capability/route owner retains availability and behavior. |
| Copy and Locale | Approved expression or explicit `TBD`; meaning-preservation and variable constraints. | DOC-07; final Copy/Locale review remains open. |
| Presentation Mapping | Owner-defined surface/component/slot reference, hierarchy, accessibility, and responsive evidence or explicit `TBD`. | DOC-06B surface owner with DOC-07 mapping. |
| Notification | DOC-08 relationship or `None`; an in-flow message is not automatically a Notification. | DOC-08. |
| Runtime and audit | Business occurrence, historical action basis, lineage and audit-meaning handoff, plus separately gated technical representation or explicit `TBD`. | DOC-18 for the reviewed business contract; future Engineering/Data authority for technical representation; DOC-19 only for applicable security-control constraints. |
| Support and operations | Controlled Support/Admin visibility and handoff without granting an override. | DOC-21/DOC-22. |
| Acceptance | Semantic, negative-path, accessibility, localization, revalidation, and implementation evidence or explicit `TBD`. | DOC-20 and applicable acceptance owners. |

The Slice must cover, at minimum:

- registration attempt interruption, expiry, identifier conflict, and atomic account-creation failure;
- provider-login unavailable, unlinked, conflict, cancellation, and authentication failure;
- Phone/Email Full Login independent ordinary-tab code/input/recipient/resend context, view-only tab switching, authorized resend versus early refusal, recipient-revision invalidation, wrong/superseded/expired proof and unknown results; one-account ordinary-proof locking versus final login after required assurance; fresh other-registered-contact new-device proof and existing Trusted Devices pointer; mandatory PIN/repeat mismatch and unconfirmed creation, remembered PIN entry and distinct optional password-recovery outcomes;
- direct Done/Home identity callers, Later confirmation/dismissal, identity-only prompt disappearance and retained financial-action gates;
- phone format, occupied-number, OTP delivery, resend, expiry, incorrect-code, attempt-limit, and replacement failure;
- identity capture interruption, processing, provider failure and CardMore-policy failure including duplicate identity; retained historical `Update Required` must not imply a current customer update-capture action;
- payment-passcode Set mismatch/failure, Change authentication/failure, Reset reauthentication/phone-OTP/recovery failure, and unknown save result;
- email-change double-entry mismatch, purpose-bound new-email OTP and cancelled/failed/unknown profile-update outcomes without changing phone/passcode-reset assurance;
- protected-return invalid, expired, consumed, unauthorized, or unavailable outcomes.

Full Login expression must distinguish resend eligibility from verification eligibility: a countdown must not imply that a valid original code cannot verify, that switching tabs sent/replaced a code, or that an early resend refusal invalidated it. A recipient edit affects only that tab's code/revision while retaining its original resend time. Ordinary proof success may lock an account without completing mandatory new-device assurance; do not display final login success or imply an authenticated session prematurely. Explain the fresh other-registered-contact check only within the permitted, disclosure-safe locked-account context, without identifying another account or presenting the two codes as certified different factor classes. Explicit unfinished-login exit, already completed login and unknown-operation reconciliation must remain distinct. Existing valid-session Login PIN entry must not be described as needing fresh Full Login or OTP merely because these tab rules changed. DOC-06B and DOC-15 retain behavior and privacy ownership; this paragraph selects no final Copy, identifier, timer number, new notification or recovery capability.

Exact Outcome Type IDs, Message IDs, Action IDs, approved Copy, Locale Variants, CTA labels/hierarchy, Presentation Mappings, notification mappings, and technical mappings remain open. They must not be invented during implementation. Route or domain documents must not create competing message identifiers or copy.

DOC-06B and applicable route/domain owners retain Outcome meaning, permitted Resolution Strategies, route placement, destination, and return behavior. DOC-07 owns the governed user-facing Semantic, Disclosure, CTA, approved Copy, Locale constraints, and Presentation references. DOC-08 owns Notification identity, trigger, recipient, channel eligibility, templates, delivery, retry, evidence and reading semantics; no Archive/Restore UI is exposed in the adopted MVP. DOC-18 owns the business occurrence, historical basis, lineage, audit-meaning and explainability handoff; exact correlation records and machine event mapping remain separately gated. DOC-17 owns provider contracts; DOC-19 owns mechanism-neutral authentication, protected-value, retry/replay, session/device and access-enforcement controls while exact mechanisms remain open. DOC-20 owns detailed acceptance, DOC-21 owns Support procedure, and DOC-22 may execute only expressly owner-permitted future Admin operations.

#### 15.2.1 Authentication Slice Order

DOC-07 should be authored by coherent slice after the owning route behavior is stable:

1. `AUTH-RECOVERY`;
2. `AUTH-LOGIN-FAST` and `AUTH-LOGIN-FULL`;
3. `AUTH-REGISTRATION`;
4. `ACCOUNT-ACTIVATION`;
5. `PHONE-VERIFICATION`, `IDENTITY-VERIFICATION`, and `PAYMENT-PASSCODE-SETTINGS`;
6. authenticated Set Password and Primary Email Change after their detailed route-local flows are defined.

This order does not change route ownership or implementation priority. It limits duplication and allows the anonymous Recovery disclosure model to be reviewed before reuse across the AUTH family.

#### 15.2.2 `AUTH-RECOVERY` Preliminary Outcome and Resolution Inventory

The following inventory preserves the approved DOC-06B product behavior without assigning final IDs or copy:

| Situation / Outcome Class | Owner-Approved Resolution | Presentation Intent | Notification Handoff |
| --- | --- | --- | --- |
| Recovery request accepted for neutral processing | Continue | Check Your Email presentation that does not confirm account, password, provider-link, restriction, or delivery eligibility. | Reset-link delivery treatment TBC in DOC-08. |
| Reset link valid and password reset permitted | Continue | Silent validation followed by New Password. | None by default. |
| Link invalid, expired, consumed, or reused | Restart | Safe resolution treatment permitting Request New Link or Return to Login. | None by default. |
| Provider-only account has no CardMore password | Redirect | Return to provider login or controlled Support without anonymous first-password creation. | None by default. |
| Email unavailable and another linked method is safely usable | Redirect | Offer Try Another Login Method without disclosing unverified linkage details. | None by default. |
| No approved self-service method remains | Support | Begin controlled Support recovery. | Case acknowledgement/action-required treatment TBC in DOC-08. |
| Support cannot establish required ownership assurance | Stop | Safe Recovery Not Permitted treatment without promising account recovery. | TBC only if DOC-08 defines a material security communication. |
| Temporary restriction, provider unavailability, or reset result unconfirmed | Wait / Redirect | Safe wait, retry, alternative-method, return, or Support treatment according to current capability. | None unless DOC-08 approves a separate event. |
| Password reset completed | Redirect | Recovery Complete followed by Return to `AUTH-LOGIN-FULL`; do not auto-login. | Mandatory credential-change security communication; exact DOC-08 mapping TBC. |

Multiple internal Outcomes may map to the same public-neutral message. The exact copy, masking, CTA hierarchy, Outcome/Message/Action IDs, and notification mappings require the [`DOC-07 Design Specification Specialist Guide`](../documentation-system/payplus-doc-07-design-specification-specialist-guide.md) and applicable security, privacy, notification, data, testing, Support, and admin reviews.

---

### 15.3 Account and privacy operation communication

| Context | Required meaning and prohibited implication |
| --- | --- |
| Full Login, registration and contact field error | Identify the safely correctable field/action and preserve other valid non-secret input/proof. In Full Login, associate Get Code/send or recipient-specific errors with the corresponding contact field and input/Verify/code errors with that tab's OTP field; preserve independent tabs and resend times. Neutral service-wide or unknown-operation feedback may remain page-level, not forced into a field or mislabelled bad code. Do not expose another account, revive withdrawn proof or claim an unknown operation failed. |
| Original account/privacy operation | Distinguish pending, unknown, confirmed, superseded and authoritatively non-applicable results. Checking the original result is not a new submission; Retry may write only when the owner currently permits it. Closing a page does not undo a completed operation. |
| Privacy supplement/result | Communicate the current permitted prompt and same-request resubmission or safe result. Historical assignment records and internal notes remain private unless their owner permits disclosure. Partial is not full completion; a recorded correction does not itself change identity or financial truth or promise erasure/legal deadlines. |
| Privacy FILE Copy | Explain local-folder choice, fresh phone/email export-purpose verification, protected access and actual save result. This is not App Copy/Locale publication, ordinary-login proof, an in-App viewer requirement or a new privacy request. Initiated download, response success, cancelled/failed or unknown write must not say the file was saved. |
| Offline, Back and PIN interruption | Use the current owner-permitted network-check/Retry/Cancel meaning and actual original-request return. Cancel does not cancel the persistent request. Existing lock/PIN handling may resume the same eligible account/session/caller child but cannot silently submit proof/download or reuse foreign, expired or replacement-session context. Do not imply every picker background requires a new PIN. |

DOC-06A/DOC-06B and DOC-15/DOC-22 own these journeys, actions and controls; DOC-18 supplies existing business history/explainability, not new technical fields. Exact Copy, Locale, Message/Outcome IDs, final visual mapping and native/runtime evidence remain owned and open. No provider, numeric timer, file format/path or new notification identity is selected here.

## 16. Notification and Communication Content Boundary

DOC-07 owns governed Semantic, Disclosure, CTA, and approved Copy requirements within its accepted scope. Subject to TA-21, the exact canonical/base-Copy relationship with DOC-08-owned channel-template expression remains `Open`. DOC-08 owns Notification:

- identity and event definition;
- trigger and eligibility;
- recipient;
- channel eligibility and preference treatment;
- channel-template expression;
- delivery and retry;
- delivery evidence;
- successful-content reading semantics, with no Archive/Restore UI in the adopted MVP and no retention change;
- receipt and statement communication rules; and
- existing general `NOTIFICATION-DETAIL`-first entry and current-action controls, without retired Instruction-specific notification/caller requirements.

Dedicated deliberate Instruction notifications and their `Pay Now` resolver caller are retired. Existing separately owner-permitted notification actions retain `NOTIFICATION-DETAIL` entry and current-state, authenticated-Payer, permission, target and action-availability revalidation under DOC-08. Only an already owner-permitted current action may be exposed; this creates no replacement alert, ID, trigger, channel, CTA or Checkout entry. Retained Checkout communications remain distinct from deliberate pay-later setup. Notification content, delivery, reading/historical record metadata and stored snapshots do not establish current Checkout eligibility, payer authorization, Provider Confirmation, Payment, or payment result.

Inbox cards communicate category/read/domain/action signals independently. Individual Read follows successful necessary Detail content, not card tap or failed load. Optional notification settings communicate immediate independent effects without page Save; failed change restores the prior value, and an expired/superseded operation cannot later apply. Required communications stay locked; device permission, delivery preference and Privacy-owned consent remain separate. Do not invent expiry duration, query count or reconciliation protocol.

Any future mapping between DOC-07-owned requirements and DOC-08-owned channel-template expression remains subject to TA-21 and must not transfer Notification ownership to DOC-07.

**Open decision — canonical/base Copy and channel-template relationship:** The boundary among DOC-07 canonical Semantic and base-Copy authority, DOC-08 channel-template expression, Locale and platform variants, version relationships, and approval relationships remains `Open`. Owners: Product / Content / DOC-08 Owner / Design / Legal / Compliance as applicable. This open item does not reopen DOC-08 ownership listed above or the mandatory Detail-first entry contract.

### 16.1 HOME-ROOT Content and Disclosure Contract

DOC-07 owns the Traditional Chinese, Simplified Chinese, and English presentation of the following HOME-ROOT semantics. This section defines content meaning and disclosure boundaries; DOC-06B owns placement, interaction, navigation, and route-level state.

#### Greeting

- The presentation must express `Morning` for local time `05:00–11:59`, `Afternoon` for `12:00–17:59`, and `Evening` for `18:00–04:59`.
- Server time may be used only with an applicable timezone. When no applicable timezone is available, the presentation must use an approved neutral greeting and must not infer a local-time band.
- The displayed-name precedence is user-defined Nickname; `Mr.` or `Miss` plus eKYC surname where applicable title data exists; surname alone where the surname exists without an applicable title; and no displayed name otherwise.
- The visual presentation is normally one line. Assistive technology receives the complete rendered greeting even where visual adaptation is required.
- The greeting must not imply a navigation action.
- Exact approved Traditional Chinese, Simplified Chinese, and English expressions remain governed Copy and Locale Variants under this document; technical time, timezone, and account-data mechanics remain with their formal owners.

#### Upcoming scope and new-user identity expression

Use the DOC-06B applied seven-day default, label-three-week, selected-day or date/label-intersection heading without implying calendar browsing changed source facts. All means no label filter, not stored metadata. The adopted no-match text is `沒有符合條件的帳單`. Preserve max-three/Show All and independent disclosures. The new-user Home completion prompt concerns identity only and disappears on confirmed completion; missing Payment Passcode alone does not restore the generic checklist. Done/Home identity actions name their actual caller return without promising financial readiness. Other exact locale strings remain governed/TBD rather than an invented translation set.

#### Important Notice and Recent Activity expression

- Important Notice content must preserve the owning source's current severity, category, required action, and safe-disclosure meaning. A Home dismissal must not be worded or presented as `Read`, `Resolved`, `Expired`, `Withdrawn`, or as a change to the owning business state.
- The notice body opens canonical `NOTIFICATION-DETAIL`; an Action Button names and opens only the current source-provided destination. DOC-08 retains notification identity, lifecycle, Inbox-record, and delivery ownership.
- Promotions, Rewards, marketing, and ordinary feature announcements are not Important Notice content by default.
- Recent Activity presentation maps only the owner-published completed outcome. Refund and Reversal may share one Home presentation treatment but must not be described as the same source outcome.
- Amount presentation preserves the canonical funds-flow direction published by DOC-09, DOC-10 or DOC-11. Copy or visual treatment must not infer or reverse the sign from Payer/economic-Payee context.
- Exact message, CTA, status-label, masking, and Locale Variant work remains bounded by the applicable source owner, DOC-07 approval, and DOC-15 safe-disclosure rules; HOME-ROOT does not create new source outcomes or notification meanings.

---

## 17. Communication Control and Change Authority

The Authority Gradient permits greater expression flexibility in later layers but never permits a later layer to contradict an earlier authoritative layer. `Propose`, `Approve`, and `Activate` are separate authorities:

- **Propose** means generating or suggesting an expression or mapping.
- **Approve** means confirming that it preserves the authoritative contracts and applicable review requirements.
- **Activate** means making an already-approved variant effective through an authorized operation; Section 17.1 bounds the adopted eligible-App-copy publication capability while exact technical mechanisms and operational actors remain open.

AI may propose bounded expression but must not redefine intent, approve its own output, or activate content.

| Layer | Owner | Authority | Mutability | Risk | Generatability |
| --- | --- | --- | --- | --- | --- |
| Source condition, Outcome, or Resolution | Applicable route/domain owner | Product/domain truth and permitted handling | Low | Critical | AI may summarize only. |
| Semantic Contract | DOC-07, constrained by source owners | User-relevant communicated meaning | Low | Critical | AI may propose expression, not meaning. |
| Composition Rule | DOC-07 | Non-executable assembly structure | Controlled | High | AI may propose within approved contracts. |
| Disclosure Contract | DOC-07, constrained by the obligation owner | Mandatory communicated meaning | Low | Critical | AI may propose expression only. |
| CTA Contract | DOC-07, constrained by the capability/route owner | User-facing action intent and reference | Low | Critical | AI may propose label or mapping only. |
| Copy | DOC-07 within its accepted scope; notification-channel expression remains subject to TA-21 | Approved expression | Controlled | Variable | Human or AI may propose. |
| Locale Variant | DOC-07 within its accepted scope, with applicable locale/privacy review; notification-channel expression remains subject to TA-21 | Meaning-preserving localized expression | Controlled | Variable; high for material content | Qualified human or AI may propose. |
| Presentation Mapping | DOC-07 mapping; surface owner defines the surface | Placement of approved expression | Higher | Medium to high | Design, Content, or AI may propose. |

This matrix defines logical responsibility boundaries. Formal documentation ownership, review, approval, and release remain governed by DOC-00 and the canonical CardMore Documentation Development Workflow. Section 17.1 supplies the bounded accepted publication requirements for eligible already owner-approved App Copy/Locale, not a new operational role or permission. Exact operational actors, approval screens, mechanisms, permissions and technical enforcement remain `TBD` under DOC-22 and applicable owners; the existence of a publication capability does not authorize an otherwise unpermitted editor or content change.

| Layer | Propose | Approve | Activate | Approval class | Audit unit | Rollback unit |
| --- | --- | --- | --- | --- | --- | --- |
| Source condition, Outcome, or Resolution | Source owner or bounded analysis | Source owner and Founder where material | Effective only through the owning source under DOC-00 and the canonical Workflow. | Material source decision | Source requirement or decision | Accepted prior source version |
| Semantic Contract | DOC-07 owner or bounded analysis | DOC-07 owner, source owner, required reviewers, and Founder where material | Effective only through DOC-00 and the canonical Workflow. | Material communication meaning | Contract provision | Superseded prior contract |
| Composition Rule | Content/Design or bounded AI | DOC-07 owner and affected reviewers | Effective only through DOC-00 and the canonical Workflow. | Governance/content rule | Rule provision | Prior approved rule |
| Disclosure Contract | DOC-07 and applicable specialist inputs | Applicable owners/reviewers and Founder where material | Effective only through DOC-00 and the canonical Workflow. | Financial/legal/privacy/risk-sensitive | Disclosure provision | Prior approved disclosure |
| CTA Contract | DOC-07, Content, or Design | DOC-07 plus capability/route/domain owner | Effective only through DOC-00 and the canonical Workflow; current action still requires source-owner revalidation. | Protected-action mapping | CTA provision | Prior approved mapping |
| Copy | Human or AI | DOC-07 owner and risk-proportionate reviewers | Eligible already owner-approved expression may be published under Section 17.1 through specifically authorized DOC-22 execution; exact role, permission and mechanism remain TBD. | Copy/content approval | Copy variant | Permitted prior expression published as a new version |
| Locale Variant | Qualified human or AI | DOC-07 and applicable locale/risk reviewers | Eligible already owner-approved expression may be published under Section 17.1 through specifically authorized DOC-22 execution; exact role, permission and mechanism remain TBD. | Localization/content approval | Locale variant | Permitted prior Locale expression published as a new version |
| Presentation Mapping | Route/Design/Content owner or AI | Surface owner plus DOC-07 where meaning may change | No operational activation authority granted; future mechanism and role TBD. | UX/content approval | Mapping provision | Prior approved mapping |

Service-fee rates and allocation, promotion/entitlement calculations, the confirmed six-card maximum, narrower card restrictions, eligibility, and policy rules are source facts, not editable communication semantics. Communication changes may express only current owner-supplied values and constraints.

The publication requirements in Section 17.1 are accepted; exact Admin roles, permissions, technical enforcement, publication/approval screens and procedures, activation mechanism, technical representation, and implemented rollback remain `TBD` under the applicable owner, Security, Operations and separately authorized Engineering/Data work. DOC-22 may execute only a specifically owner-permitted operation; DOC-18 supplies business-recording inputs only. This section grants no new Admin permission or implementation authority.

### 17.1 Eligible versioned App-copy publication

Apply the source split in §5.6 first. Fixed interface text uses App locales, and Admin-configurable business values use their owning business versions. This section retains only its separately eligible already owner-approved App-Copy publication scope; it is not a competing editor for either source or permission to publish every fixed interface string remotely.

Versioned backend-managed App-copy publication is bounded to eligible keys and languages whose Copy or meaning-preserving Locale Variant is already approved by its existing owner and permitted for this publication use. Eligibility is not a universal grant over all App text. Ordinary navigation, helper, marketing or presentation-only text retains its existing owner under Section 2.1; notification-channel expression remains subject to the separate DOC-08/TA-21 boundary. An unresolved or `TBD` expression is not made approved by publication.

| Concern | Required communication contract |
| --- | --- |
| Meaning and edit boundary | Publish approved expression only. Do not remotely change Semantic, mandatory Disclosure, CTA intent/destination/availability, composition logic, source-owned Outcomes or Resolution Strategies, workflow, permission, policy, identity approval or financial effects. Any meaning change returns to its owner through the canonical Workflow. |
| Compatibility and variables | Published immutable versions identify their applicable supported content/locale and App-compatibility basis without selecting runtime keys or schema. Variables and supported formats preserve approved required/prohibited meaning and disclosure. An installed App can receive only content for screens, variants and capabilities it already supports; new pages, actions or native capabilities require a compatible App release. |
| Single expression source | Publication is the single editable source for the same eligible key and effective scope. App readers, snapshots and caches are not additional editors. A read-only initial bundle must come from that same publication source; no independently editable local override may compete with it. |
| Read, refresh and unavailable handling | State compatible-version selection, refresh/cache and effective-version behavior. Last compatible published content or the same-source initial bundle may support offline reading only where the governing contract permits it. Unknown, malformed, missing or incompatible data uses the supported contract's safe handling without inventing a plausible expression, Outcome, permission or next action. |
| Current material content | If the action requires current material content and no lawful compatible version is available, do not silently continue using stale text or omit required disclosure. Use the existing owner-permitted unavailable/return treatment; content availability cannot authorize a protected action. |
| Publication and rollback | DOC-22 executes only the specifically authorized operation, with applicable permission checks, validation, publication, readback, actual App-consumer effect and audit evidence. Rollback publishes permitted prior expression as a new version rather than overwriting history; it cannot reactivate revoked authority or content no longer lawful or approved. Exact roles, permissions, procedures and mechanisms remain separately owned. |
| Historical basis | Preserve the then-effective versions or snapshots for terms, consent notices, confirmed quotes, issued notifications, evidence and user authorization/acceptance under Section 18 and DOC-18's existing business-recording contract. Current Copy does not rewrite prior meaning or acceptance. |

The [DOC-16 architecture contract](../06-engineering/doc-16-technical-architecture-spec.md#46-eligible-versioned-app-copy-architecture) separates the App reader, publication responsibility and authoritative backend operations. Backend business logic still returns stable typed Outcomes and governed context rather than hard-coded user-facing Copy; a presentation publication service does not replace that truth. Current source-owner action, assurance and disclosure checks continue to apply. DOC-20 owns later compatibility, offline, negative-path, actual-consumer and rollback evidence; this contract is not evidence that publication or any App behavior is implemented.

---

## 18. Audit and Evidence Requirements

CardMore must be able to prove what the user saw and accepted at key moments.

The logical architecture must preserve traceability across:

```text
Authoritative Source Contract
    -> Semantic Contract
    -> Disclosure Contract
    -> CTA Contract
    -> approved Copy
    -> Locale Variant
    -> Presentation Mapping
    -> applicable Notification template or channel variant
    -> user-facing authorization or acceptance evidence
```

The traceability requirement is logical and applies even where final Copy, Locale, Presentation, runtime, or acceptance evidence remains pending. Eligible publication and new-version rollback under Section 17.1 must preserve the expression/basis actually used rather than replace historical acceptance with the latest text. DOC-18 supplies the reviewed business-recording and explainability contract. Physical schema, runtime/database representation, storage mechanics, technical version keys and audit-event implementation require separate future Engineering/Data authority; operational rollback remains an owner-permitted DOC-22 handoff.

Required audit evidence includes:

| Event | Evidence |
| --- | --- |
| Account registration | Terms/privacy version where applicable. |
| Authentication outcome | Outcome Type ID, selected Resolution Strategy, Message ID, originating route/action, occurrence/correlation ID, disclosure level, CTA/destination, timestamp, and permitted technical reason category without secrets. |
| eKYC/KYB submission | Consent, provider handoff, submission event, and status. |
| Source capture | Authoritative-source reference, Bill Category or separate Rent context, Declaration/confirmation reference, and attached-Evidence notice only where Evidence is present or required. |
| Evidence verification | Where attached Evidence is present or required, OCR/autofill notice, extracted-field review, user correction, duplicate warning, verification outcome and owner-supplied handling condition; Tier 1 Bills do not require an Evidence-verification record. |
| Payer review | Current source/payment disclosure version shown to Payer. |
| Payment authorization | Applicable Provider Submission; Semantic, Disclosure, and CTA Contract references; approved Copy/Locale/Presentation references; current amount, fee, benefit, masked funding, destination, timing, evidence and material-change references; timestamp; and result. |
| Promotion authorization | Promotion quote, applied discount, service-fee benefit, coupon/voucher selection, reward entitlement, and related wording shown before authorization where applicable. |
| Multi-card authorization | Card split, total charge, per-card amount, and reauthorization event where applicable. |
| Economic-Payee and destination | Owner-supplied disclosure reference, masking boundary and authorization evidence where applicable; no library, recipient notification or source-version contract is created. |
| Refund/dispute/chargeback case | User-facing status, case messages, evidence submitted, and admin actions. |

DOC-18 owns the business-recording, historical-basis, lineage, audit-meaning and explainability obligations for this evidence. Detailed event schema, physical version keys, storage, runtime linkage and audit-event implementation remain future separately authorized Engineering/Data work. Operational activation, rollback, and administrative audit workflow belong in DOC-22 only where a source owner specifically permits them. These handoffs do not transfer user-facing Semantic authority.

---

## 19. External Review References

Legal, Compliance, Privacy, and Payments should validate final content against current official sources and partner rules.

Current reference points include:

- Hong Kong Monetary Authority guidance on Stored Value Facilities and Retail Payment Systems.
- Hong Kong Monetary Authority guidance on Faster Payment System.
- Office of the Privacy Commissioner for Personal Data guidance on the Personal Data (Privacy) Ordinance.
- PSP/acquirer, card network, bank, KYC/KYB provider, and notification-provider contractual requirements.

This document does not interpret those sources as final legal advice.

---

## 20. Open Questions

| ID | Question | Owner | Status |
| --- | --- | --- | --- |
| OQ-07-001 | What final legal wording is required for payer authorization? | Legal / Product | Open |
| OQ-07-002 | What final privacy notice wording is required at registration, evidence upload, eKYC/KYB, payment authorization, and support touchpoints? | Legal / Privacy | Open |
| OQ-07-003 | What exact fee, promotion, coupon, discount, refund, and reversal wording is required, and what separately authorized operational configuration should later be supported? | Product / Commercial | Open |
| OQ-07-004 | What maximum number of credit cards per payment/profile should be shown at launch? | Product / Payments | Answered: 6 |
| OQ-07-005 | What wording should explain owner-confirmed upstream settlement and payout timing without overpromising? | Payments / Legal / Product | Open |
| OQ-07-006 | What category-specific disclosure is required for rent and tenancy payments? | Legal / Risk / Product | Open |
| OQ-07-007 | What refund, cancellation, dispute, chargeback, and reversal policy links or short summaries must be shown before authorization? | Operations / Legal / Product | Open |
| OQ-07-008 | What content approval workflow is required for legal, payment, privacy, commercial, or risk-sensitive copy changes? | Project Owner / Compliance | Open |
| OQ-07-009 | What wording should explain OCR/autofill, user correction responsibility, duplicate/reused evidence warning, and sensitive extracted-field handling? | Product / Legal / Privacy | Open |
| OQ-07-010 | What wording should explain promotion quotes, coupon/voucher eligibility, miles rewards, membership benefits, expiry, and entitlement limits before authorization? | Product / Commercial / Legal | Open |
| OQ-07-011 | What wording should explain SMS OTP, new-device 2FA, dormant-login reauthentication, payment passcode, material-change confirmation, and security notifications? | Product / Security / Legal | Open |
| OQ-07-012 | Deliberate pay-later Instruction wording is retired. What exact wording remains for pending Funding Legs, partial funding/Payout, remaining amounts and retained Checkout completion/continuation boundaries? | Product / Legal / Payments | Partially superseded; retained meaning Open |
| OQ-07-013 | Instruction-specific quote/reservation wording is retired. What exact wording remains for current Checkout quote expiry, recalculation and changed terms without implying reserved benefits or stale authorization? | Product / Legal / Growth | Partially superseded; retained meaning Open |
| OQ-07-014 | What exact Outcome Type IDs, Resolution Strategy codes/mappings, Message IDs, approved messages, disclosure levels, CTA labels, destinations, notification treatment, and technical/event mappings should populate the Authentication Bounded Domain Slice and its linked contracts? | Product / Content / Design / Security / Privacy / Support | Open; layered mechanism and coverage confirmed |

### 20.1 Communication Architecture Open Items

| Open item | Owner | Status |
| --- | --- | --- |
| TA-21 boundary among DOC-07 canonical Semantic/base Copy, DOC-08 channel-template expression, Locale/platform variants, version relationships, and approval relationships. This does not reopen any DOC-08-owned notification behavior. | Product / Content / DOC-08 Owner / Design / Legal / Compliance | Open |
| Final authorization statement, CTA label, hierarchy, surface, and presentation. | Legal / Compliance / Payments / Product / Design | TBD pending prototype evidence |
| Exact approved Copy and Locale Variants for governed contracts. | Product / Content / Design / Legal / Privacy as applicable | Open |
| Final Presentation Mappings, responsive treatment, focus, announcement, and visual prominence. | DOC-06B Owner / Design / Content / Accessibility | TBD pending prototype evidence |
| Exact fee and allocation authority where not established by current sources. | Product / Commercial / Payments | Open |
| Narrower partner-, risk-, or category-specific card restrictions and their configuration mechanism. | Payments / Risk / Product / Operations | Open |
| Exact Admin roles, permissions, approval/publication procedures and screens, activation mechanisms, technical enforcement and implemented rollback for the bounded eligible-Copy capability in Section 17.1. | DOC-22 Owner / Operations / Security / Compliance | Open detail; eligible publication, one-source compatibility and new-version rollback requirements are settled, not generic editing authority |
| Physical Registry/Reference representation, schema, runtime keys, version linkage, storage, audit events, and implemented rollback. | Future separately authorized Engineering / Data work using DOC-18's reviewed business contract; applicable owner plus DOC-22 for specifically permitted rollback execution | Open; DOC-18 does not currently approve the mechanism |
| Detailed acceptance, UAT, accessibility, localization, implementation, and release evidence. | DOC-20 Owner / QA / Product / Design | Open |
| Exact later impacts, if any, to the DOC-07 Specialist Guide and Outcome/Message/Notification Framework after change-impact and duplicate-definition analysis. | Documentation Lead / Product / Founder | Open; separate authorization required |

---

## 21. Acceptance Criteria

DOC-07 is acceptable when:

- user-facing product language is aligned with CardMore positioning;
- prohibited wallet, cashout, P2P, remittance, and stored-value language is excluded;
- payer authorization requirements are explicit;
- every applicable Provider Submission requires current payer authorization without relying on a fixed final screen or prior authorization;
- payer review disclosure fields are defined;
- retired Request/Payee-user/Receiving Info runtime has no active communication requirement;
- rent and tenancy disclosure requirements are defined;
- OCR/autofill, evidence correction, duplicate warning, and evidence verification disclosure touchpoints are defined;
- fee, promotion, total charge, and multi-card disclosure requirements are defined;
- deliberate Instruction-specific messages/CTA are retired while ordinary reminder destinations, retained Checkout, partial funding/Payout and remaining-amount disclosure stay distinct and source-owned;
- retained Checkout quote revalidation and changed-term disclosure follow DOC-09/DOC-13; dedicated deferred-Instruction quote/disclosure requirements are retired;
- coupon, voucher, reward, miles, membership, entitlement, and expiry disclosure boundaries are defined where applicable;
- payment, settlement, and payout timing wording is cautious and accurate;
- refund, cancellation, dispute, chargeback, and reversal disclosure touchpoints are defined;
- privacy and data collection notice touchpoints are identified;
- governed material communication, ordinary-copy exclusions, and the central-contract / Domain-Slice / composition / reference / governance architecture are defined;
- Semantic, Outcome/Resolution, Composition, Disclosure, CTA, Copy, Locale, Presentation, Reference, Registry, and Authority Gradient boundaries are defined without executable business logic;
- eligible already owner-approved App Copy/Locale publication preserves immutable compatible versions, one expression source, supported variables/installed capabilities, truthful offline/malformed/incompatible handling, current-material-content safe failure, actual-consumer evidence and new-version rollback without arbitrary Semantic/Disclosure/CTA, workflow, permission or policy editing;
- the Authentication Bounded Domain Slice mechanism, layered coverage, ownership, and open exact-copy/ID boundary are defined;
- DOC-08 ownership and existing general `NOTIFICATION-DETAIL`-first/current-action checks remain explicit without dedicated Instruction notifications or their resolver CTA;
- the confirmed six-card MVP maximum remains `Answered: 6` while narrower restrictions and configuration remain open;
- HOME-ROOT Greeting, Important Notice, and Recent Activity expression boundaries preserve complete locale output, source meaning, notification separation, and canonical funds-flow direction without transferring route or business ownership to DOC-07;
- logical traceability from source authority through user-facing authorization or acceptance evidence is defined, with physical implementation deferred;
- content audit evidence is defined;
- OTP/mandatory Login PIN/remembered PIN/Payment Passcode purposes, direct identity callers and bounded email-change sequence reflect DOC-06B/DOC-15 without inventing factors or final Copy;
- ordinary trusted-device one-OTP, independent tab/resend/recipient context, view-only switching, one-account proof locking and fresh other-registered-contact new-device assurance reflect DOC-06B without premature session success, new factor-class claims or a fixed timer; retain valid-session PIN, existing Trusted Devices pointer and mandatory controls without automatic old-device unlinking/removal;
- Save unknown/Retry/Skip, permitted result artifacts, public/private eligibility, actual-file feedback, reminder-only legacy exception, Statistics scope and reward qualification/use distinctions preserve their owners;
- Inbox reading and immediate preference late-operation effects remain distinct from source Save, consent, device permission and retention;
- ordinary CTA groups scroll with content while genuine overlays retain their own placement, and shared returns preserve the actual caller without side effects;
- open questions remain owned and visible without being represented as accepted Copy, service availability or runtime evidence.
- current cancellations/provider deferral and original-operation/privacy-case/local-file Copy expression follow their owners without reviving cancelled actions, weakening mandatory assurance, fabricating file success or changing prior App Copy publication contracts.

---

## 22. Version History
| Version | Date | Summary |
| --- | --- | --- |
| 6.2.0 | 2026-12-21 | CF-0054: aligned current-policy review/choice and distinct passcode/challenge/payer-consent presentation/evidence to DOC-09, with no forced detail scrolling, new Copy/IDs or extra confirmation page. |
| 6.1.0 | 2026-12-16 | 4C candidate: independent issued/arrival and selected partial/full refund expression, multi-bank owner reference, no new copy IDs/channel. |
| 6.0.0 | 2026-12-11 | Recorded the Founder-confirmed fixed-App-locales versus business-owned three-language content split, Category example and bound-history translation boundary; retained ordinary Copy, notification and eligible-publication authority. |
| 5.4.0 | 2026-12-11 | Added concise meaning-preserving English, existing single-line button fit and readable localization-key requirements with three acceptance checks; language policy, layout, architecture and publication authority are unchanged. |
| 5.3.0 | 2026-12-09 | Mapped the same-Rent receiving-change prompts, waiting, supplement and approved presentation without new message or action identifiers. |
| 5.2.0 | 2026-12-07 | Specified Rent setup and edit disclosure/CTA meanings without inventing approved literals, new notifications or staff authority. |
| 5.1.0 | 2026-12-06 | Aligned December 6 cheque, promotion, notification and staff-purpose semantic/disclosure requirements without inventing Copy IDs, statuses or locale policy. |
| 5.0.0 | 2026-12-03 | Added Coupon/Voucher semantic/disclosure/CTA coverage, distinct opening versus redemption and latest Founder-approved own-cost annotation with same-Leg positive/zero Payment and actual funds separation; no new route, factor, provider or bank claim. |
| 4.0.1 | 2026-11-27 | Clarify privacy historical-assignment and internal-note disclosure protection. |
| 4.0.0 | 2026-11-24 | Aligned source-owned Add/Save versus Pay explanation and superseded the C1 no-Save fallback; retained truthful independent failures/unknowns and qualified automatic cold PIN versus safe warm return without new copy IDs. |
| 3.0.0 | 2026-11-23 | Aligned current account cancellations/provider deferral and bounded registration, original-operation, privacy case/local-file Copy meanings and safe returns, preserving disclosure and future contracts without new Copy IDs, mechanisms or runtime claims. |
| 2.2.0 | 2026-11-20 | Aligned Full Login communication and acceptance to independent ordinary-tab codes, resend-only countdowns, one-account proof locking and freshly requested other-registered-contact new-device proof, preserving disclosure, PIN, unknown-result and other-flow boundaries without final Copy or timer claims. |
| 2.1.0 | 2026-11-20 | Bounded eligible already owner-approved App Copy/Locale publication, compatibility/offline/current-material-content handling, one source and versioned rollback; qualified prior publication TBDs and aligned confirmed login explanations without new semantic editing, Admin permissions, factors or final Copy. |
| 2.0.0 | 2026-11-16 | Retired Instruction-specific disclosure/CTA requirements and preserved current Checkout, C1, Evidence exception, approval and record-only communication distinctions without selecting exact Copy. |
| 1.3.0 | 2026-11-16 | Aligned current product branding and applicable current document-title references without changing product or control meaning. |
| 1.2.0 | 2026-11-12 | Canonical Writer: Aligned bounded PP-MVP-20261112-R1 account, source/reminder, financial/document, notification, Home and reward expressions/acceptance to source owners while retaining open exact Copy/Locale/IDs/legal review and implementation handoffs. |
| 1.1.1 | 2026-08-27 | Aligned the four Declaration occurrence handoffs and narrowed DOC-18 to its reviewed business-recording/explainability contract without approving Copy, technical representation, mechanisms, or implementation. |
| 1.1.0 | 2026-08-22 | Drafted bounded Tier 2 Payment/Evidence/Payout communication separation and proportionate Declaration expression while preserving DOC-08 notification ownership, DOC-10 Payout truth, DOC-19 mechanism-neutral enforcement, and open Copy. |
| 1.0.1 | 2026-08-21 | Aligned payer-authorization, provider, runtime/audit and security-control handoffs with DOC-09, DOC-17, DOC-18 and the reviewed mechanism-neutral DOC-19 contract without approving Copy or mechanisms. |
| 1.0.0 | 2026-08-19 | Stage 11 Alignment: synchronized accepted Bills-tier, Rent, owner-handoff, projection, retention and non-invention meaning without adding implementation detail. |
| 0.11.1 | 2026-08-12 | Consolidated fixed-inventory, Payment Obligation, provider/rail/timing/retention and DOC-22 execution-boundary corrections without approving new Copy or CTA. |
| 0.11.2 | 2026-08-12 | Applied the Founder-settled indefinite-retention rule to disclosure meaning and account-closure/privacy-request wording without inventing Copy or a disposition mechanism. |
| 0.11.0 | 2026-08-12 | Retired active Request/Payee-user/Receiving Info communication requirements and aligned the content boundary with Payer-only, economic-Payee and owner-governed notification meaning without approving new Copy or CTA. |
| 0.10.1 | 2026-08-05 | Added the approved HOME-ROOT Greeting, Important Notice, and Recent Activity content/disclosure contract, including locale ownership, neutral greeting fallback, displayed-name precedence, notification-state separation, and canonical funds-flow-direction presentation. |
| 0.10.0 | 2026-08-04 | Drafted the accepted communication semantic architecture in DOC-07, including logical central contracts, bounded Domain Slices, layered composition, Reference/Registry governance, layer-level control, per-Provider-Submission authorization semantics, Detail-first notification entry, logical traceability, preserved six-card baseline, and explicit prototype/technical/Admin/acceptance deferrals. |
| 0.9.13 | 2026-07-31 | Aligned Request, Payment Instruction, incomplete Checkout, confirmed Payment, obligation coverage, and downstream Payout disclosure boundaries with DOC-09. |
| 0.9.12 | 2026-07-29 | Added owner-approved Resolution Strategy between Outcome and user presentation, established capability-aware AUTH slice sequencing, and added the preliminary `AUTH-RECOVERY` outcome/resolution inventory while leaving exact IDs, copy, CTA hierarchy, and notification mappings open. |
| 0.9.11 | 2026-07-28 | Aligned identity wording with the five approved labels and context-aware actions, prohibited voluntary re-verification after Verified, and defined the mandatory authentication outcome categories while keeping exact IDs and copy open. |
| 0.9.10 | 2026-07-28 | Defined the mandatory Authentication Outcome and Message Matrix fields, ownership, disclosure and many-to-one mapping rules while leaving exact IDs and approved messages open; removed login-name content requirements. |
| 0.9.9 | 2026-07-27 | Added user-facing content boundaries for one unique primary email, explicit email/Google/Apple login methods, Set versus Change Password, no automatic email-based account linking, and final-login-method protection. |
| 0.9.8 | 2026-07-27 | Distinguished direct payer-created obligations/payments from payer-created linking requests and payee-created payment requests, and aligned user-facing origin labels without changing authorization rules. |
| 0.9.7 | 2026-07-26 | Separated request lifecycle outcomes from linked dispute cases and linked payment refund, reversal, and chargeback outcomes. |
| 0.9.6 | 2026-07-26 | Replaced the stale card-count TBC wording with the confirmed MVP maximum of 6 cards per payment/profile while preserving narrower configurable restrictions. |
| 0.9.5 | 2026-07-23 | Added Receiving Info library, readiness, proof, privacy, selected-destination, profile-version, linked-payee notification, changed-destination warning, and authorization-evidence content requirements. |
| 0.9.4 | 2026-07-22 | Added account, identity-verification, security-toggle, contact-change, account-closure, privacy-choice, correction/deletion, and protected-export content boundaries for the defined Me child routes. |
| 0.5.0 | 2026-06-02 | Clarified bill and fee MVP disclosure baseline and aligned risk/disclosure assumptions with DOC-14. |
| 0.6.0 | 2026-06-02 | Aligned disclosure requirements with DOC-15 by adding payment passcode, account/authentication content, material-change confirmation wording, and stored-but-not-displayed data notice boundaries. |
| 0.7.0 | 2026-06-02 | Aligned disclosure requirements with DOC-09 user payment instruction by adding deferred payment, reminder destination, partial funding, partial payout, and remaining unpaid amount wording boundaries. |
| 0.8.0 | 2026-06-02 | Added deferred payment instruction quote revalidation disclosure for payment quote, promotion quote, card eligibility, fee, timing, and changed checkout terms. |
| 0.9.0 | 2026-06-17 | Aligned reminder disclosure boundaries with DOC-06 reminder list/detail routes by distinguishing recurring reminders from automatic recurring payment or stored authorization. |
| 0.9.1 | 2026-07-06 | Aligned disclosure requirements with DOC-06B Payment Profile route and DOC-09 split-card profile rules, including masked card/profile summaries, 6-card cap, and incomplete-profile warnings before authorization. |
| 0.9.3 | 2026-07-21 | Added issued-reward detail disclosure requirements for full benefit, eligibility, restrictions, usage, limits, dates, status, and complete terms, while separating detail viewing from checkout selection and consumption. |
| 0.9.2 | 2026-07-14 | Clarified that authorization records require a request ID only where the payment originated from a request. |
| 0.4.0 | 2026-06-01 | Aligned disclosure requirements with DOC-13 by adding promotion quote, coupon/voucher, reward, miles, membership, entitlement, expiry, and authorization-audit wording boundaries. |
| 0.3.0 | 2026-05-30 | Aligned disclosure requirements with DOC-12 OCR/autofill, evidence correction, duplicate/reused evidence warning, verification status, and sensitive extracted-field display controls. |
| 0.2.0 | 2026-05-30 | Aligned disclosure scope with updated DOC-01 positioning for invoices, fees, rent, domestic service obligations, approved obligations, and payer-authorized push payment language. |
| 0.1.0 | 2026-05-29 | Initial founder working baseline for content, disclosure, and payer authorization requirements. |
