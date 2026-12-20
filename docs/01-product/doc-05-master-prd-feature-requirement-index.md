---
document_id: DOC-05
title: Master PRD & Feature Requirement Index
version: 10.0.1
status: Founder Working Baseline
owner: Product / Founder
reviewers:
  - Product Lead
  - Engineering Lead
  - Compliance Lead
  - Risk Lead
  - Operations Lead
approvers:
  - Project Owner
  - Product Lead
last_updated: 2026-12-21
classification: Internal
related_documents:
  - DOC-00 Documentation Governance
  - DOC-01 Product Overview & Positioning
  - DOC-02 Business Model & Unit Economics
  - DOC-03 Regulatory, PSP & Acquirer Assessment
  - DOC-04 Compliance Certification Roadmap & Control Framework
  - DOC-06 User Journey, UX Flow & Service Blueprint
  - DOC-06A Core User Journeys & Service Blueprint
  - DOC-06B Navigation, IA & Route Taxonomy
  - DOC-06C Bills, Rent & Tenancy UX Module
  - DOC-06D UX Requirements, Acceptance Criteria & Test Matrix
  - DOC-07 Content, Disclosure & User Authorization Specification
  - DOC-08 Notification, Receipt & Communication Rules
  - DOC-09 Payment Domain Architecture
  - DOC-10 Payout & Reconciliation
  - DOC-11 Refund, Cancellation & Chargeback
  - DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification
  - DOC-13 Promotion Engine, Coupon, Voucher, Referral & Membership Specification
  - DOC-14 AML, Anti-Cashout, Fraud & Risk Controls
  - DOC-15 Privacy, Data Protection & Record Retention
  - DOC-16 Technical Architecture Specification
  - DOC-17 API & Third-party Integration
  - DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification
  - DOC-19 Security, Tokenization & Authentication
  - DOC-20 Testing, UAT & Release Readiness
  - DOC-21 Monitoring, Incident Response & Operations Runbook
  - DOC-22 Admin Management Dashboard Operations Workflow
---

<a id="doc-05---payplus-master-product-requirements-document"></a>
# DOC-05 - CardMore Master Product Requirements Document

| Document Control | Details |
| --- | --- |
| **Document ID** | `DOC-05` |
| **Title** | Master PRD & Feature Requirement Index |
| **Version** | `10.0.1` |
| **Status** | Founder Working Baseline |
| **Owner** | Product / Founder |
| **Reviewers** | Product Lead<br>Engineering Lead<br>Compliance Lead<br>Risk Lead<br>Operations Lead |
| **Approvers** | Project Owner<br>Product Lead |
| **Last Updated** | `2026-12-21` |
| **Classification** | Internal |
| **Related Documents** | DOC-00 Documentation Governance<br>DOC-01 Product Overview & Positioning<br>DOC-02 Business Model & Unit Economics<br>DOC-03 Regulatory, PSP & Acquirer Assessment<br>DOC-04 Compliance Certification Roadmap & Control Framework<br>DOC-06 User Journey, UX Flow & Service Blueprint<br>DOC-06A Core User Journeys & Service Blueprint<br>DOC-06B Navigation, IA & Route Taxonomy<br>DOC-06C Bills, Rent & Tenancy UX Module<br>DOC-06D UX Requirements, Acceptance Criteria & Test Matrix<br>DOC-07 Content, Disclosure & User Authorization Specification<br>DOC-08 Notification, Receipt & Communication Rules<br>DOC-09 Payment Domain Architecture<br>DOC-10 Payout & Reconciliation<br>DOC-11 Refund, Cancellation & Chargeback<br>DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification<br>DOC-13 Promotion Engine, Coupon, Voucher, Referral & Membership Specification<br>DOC-14 AML, Anti-Cashout, Fraud & Risk Controls<br>DOC-15 Privacy, Data Protection & Record Retention<br>DOC-16 Technical Architecture Specification<br>DOC-17 API & Third-party Integration<br>DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification<br>DOC-19 Security, Tokenization & Authentication<br>DOC-20 Testing, UAT & Release Readiness<br>DOC-21 Monitoring, Incident Response & Operations Runbook<br>DOC-22 Admin Management Dashboard Operations Workflow |

---

## 1. Purpose

This document defines the master product requirements for CardMore, a controlled Bill and Rent Payment App in which Consumer Users act as Payers. Bills use the approved tiered Evidence, Declaration, Payment and Payout policy; Rent retains its existing mandatory attached-Evidence and Evidence-acceptance-before-Payment model.

DOC-05 is the primary human product-policy owner for the bounded Institutional Payee Programme, Category-scoped Payee Directory, Bill Payee-acquisition model, Bill/Rent Save meaning, individual-notification capability boundary, and target retirement of active Request and BILLS-LINKING behavior. It establishes product meaning, limits, ownership and Acceptance Criteria without taking over specialist rules.

DOC-01 retains high-level product identity and positioning. Evidence truth belongs to DOC-12; Payment Domain invariants to DOC-09; payout and destination execution to DOC-10; risk to DOC-14; privacy to DOC-15; notification delivery to DOC-08; reviewed business recording, explainability, history and owner handoffs to DOC-18; and Admin execution to DOC-22. Exact technical representation remains separately gated. Detailed journeys, routes and UI remain with the DOC-06 family.

---

## 2. Product Summary

CardMore enables a Payer to pay an eligible real-world Bill or Rent obligation by card when every applicable Category, Declaration, Evidence, Payee, destination, payment, payout, risk, privacy, compliance and authorization gate passes. Attached Evidence treatment is tiered for Bills only; Rent always requires attached Evidence and its owner-governed acceptance before Payment.

| Concept | MVP meaning |
|---|---|
| Consumer User | A CardMore User acting as Payer. The MVP does not require a Payee-user role. |
| Payee | The economic recipient. A Payee may be an individual or an institution/company and does not need to be a CardMore User. |
| Bill scope | Only specified supported controlled Bill Categories. Each Bill journey remains governed by its selected Category. |
| Rent scope | A separate tenancy/relationship journey governed by Rent-specific Evidence and controls. Rent does not use the controlled-Bill Directory in MVP. |
| Payment model | Payer-created and explicitly Payer-authorized. A Bill may proceed under Tier 1 without attached Evidence only when the approved Bill-tier rules and every other applicable gate pass. Tier 2/3 Bills and all Rent Payments require attached Evidence as defined by their owners. A Payment is not created or authorized by a Request, Directory selection, notification, Save action, Declaration or Admin determination. |

The model must not become unrestricted P2P transfer, an open Payee marketplace, remittance, cashout, arbitrary company payment or an open money-request product.

CardMore is not a wallet, stored-value account, cashout product, open-loop money transfer product, or arbitrary peer-to-peer payment service.

CardMore is also intended to be data-engine ready by design. MVP features should create structured, classified, auditable, and purpose-linked data that can support service operation, risk control, product analytics, commercial reporting, consented personalization, and future approved AI/model improvement. This does not make AI marketing automation, offsite advertising activation, user-level partner data sharing, credit scoring, or insurance underwriting part of MVP scope.

---

## 3. MVP Scope

### 3.1 In Scope

The MVP includes:

- Payer account registration and login;
- Payer-created controlled Bill sources and separate Rent sources; a tenancy can be saved before proof is supplied, while Rent Payment requires accepted applicable tenancy proof;
- specified supported controlled Bill Categories and the separate Rent journey;
- Category-scoped Payee Directory and `Provide Payee myself` as the two Bill Payee-acquisition methods;
- institutional and individual economic Payees who need not be CardMore Users;
- optional attached-Evidence capture for an initial Bill flow, mandatory owner-approved official Bill Evidence for Tier 2/3, and accepted applicable attached tenancy proof before Rent Payment (§7.8), not as a requirement to save a new tenancy; potential document examples are Evidence only where DOC-12 approves the applicable Category or Rent rule;
- AI/OCR-assisted evidence capture, autofill, user correction, verification, and review routing where enabled;
- preservation of user-selected Company/Individual type, AI-apparent type, Payer response and scoped Admin determination;
- one authoritative Bill/Rent source record with Saved/current, Saved/Archived, history-only and established-but-unprojected treatment as applicable;
- optional Save, no-Save, post-payment Save on the same Bill/Rent ID, and ordinary Archive after Save;
- bounded historical Directory acquisition provenance where applicable;
- Payer review and explicit authorization before each applicable Provider Submission;
- Admin review and operational controls owned by the applicable specialist sources;
- Payment status and Activity/Receipt history;
- audit history;
- receipt or confirmation records;
- basic Payer notifications and an optional Payer-initiated one-way notification to a governed individual Payee where separately permitted;
- sandbox or production-ready payment integration design;
- clear prohibition of wallet, stored balance, cashout, and unsupported P2P use cases.

#### 3.1.1 Accepted Launch Bill Category Inventory

The twelve names below form the initial MVP controlled Bill Category catalogue, not a limit on its size. An authorized Admin may add, edit or retire an offering under DOC-22 §17.1. A new Bill takes its choices from the effective published catalogue: an added offering is selectable, a rename changes the current choice, and a retired offering is not selectable for new Bills. This authorized publication includes the Category display-name variants specified below; it does not approve payment eligibility, institutions in the Directory, per-Category Evidence or Declaration details, other user labels or formal Copy outside that scope.

| Order | Initial controlled Bill Category name |
|---|---|
| 1 | 會計費用 |
| 2 | 法律費用 |
| 3 | 醫療費用 |
| 4 | 電訊、流動電話及寬頻費 |
| 5 | 物業管理費 |
| 6 | 學費 |
| 7 | 安老院、殘疾人士院舍及受規管照顧服務 |
| 8 | 其他專業費用 |
| 9 | 車輛維修費 |
| 10 | 小型工程及樓宇維修費 |
| 11 | 註冊幼兒中心及育嬰園費用 |
| 12 | 寵物醫療及寄養費 |

Rent is not a Bill Category in this inventory. It remains the separate tenancy/relationship journey.

Category display names are configurable business content under DOC-07 §5.6, not fixed App interface text:

- When adding or editing Category display-name content, prepare Traditional Chinese, Simplified Chinese and English in the same business version. Traditional Chinese seeds an editable Simplified Chinese value; staff supplies English. The approved example is `會計費用 / 会计费用 / Accounting fees`, not approval of translations for the other eleven names.
- For that new or edited display-name content, three complete variants publish together through the existing one Confirm Publish. Publish the staff's final Simplified Chinese edit; automatic conversion must not silently replace it. The App shows the corresponding variant for its effective language from that same published version, without an App-maintained per-Category translation table. An otherwise authorized retirement-only action on a legacy single-language Category does not require translation or historical backfill when its display-name content is unchanged.
- A saved Bill keeps its Category ID, bound Category version and original recorded name, as well as the same Bill identity. After rename or retirement, cross-language display may use only a confirmed variant belonging to that bound version, never the latest catalogue name. Do not rewrite the original recorded name or historical version.
- For a historical single-language version without a confirmed translation, Product / category owner and Content retain an explicit `Open` handling decision unless specifically evidenced original handling applies. No silent translation, backfill or global fallback is authorized.

A catalogue edit, language change or retirement is not a Payer amendment and does not of itself trigger a fresh Declaration. A deliberate material change by the Payer remains subject to §7.6 and retains the prior facts. C1/G1/G2, Evidence, risk and all other current Payment gates remain unchanged; a display name is not eligibility.

### 3.1.2 MVP Gating and Configuration

Confirmed MVP scope does not mean every function must be enabled for every user, category, payee type, or launch phase.

The MVP must support independent enablement or disablement of major modules, including:

| Module or Capability | Gating Requirement |
|---|---|
| Controlled Bill Categories | Enable only after Category, Evidence, Payee, destination, payment, payout, risk, privacy, compliance and operational owners confirm applicable readiness. |
| Institutional Payee Programme and Directory | Enrolment, Category association and Directory publication are independently controlled and must not replace transaction-specific checks. |
| Rent and tenancy payments | Enable only when rent evidence, landlord/payee verification, limits, monitoring, and manual review rules are ready. |
| Payment methods | Enable only when approved by PSP/acquirer and compliance review. |
| Payout methods | Enable only when payout provider, rail, timing, exception handling, and reconciliation are ready. |
| Fees and promotions | Enable only when DOC-13 promotion quote, entitlement, discount, coupon, voucher, reward, disclosure, accounting, tax, commercial, and reporting treatment is confirmed. |
| OCR or document AI | Enable by category, payee type, risk tier, document type, and provider readiness; manual or assisted review may be used until automation is approved. |
| Multi-card funding | MVP scope; support up to 6 credit cards per payment/profile, with related controls configurable where applicable. |
| Tokenized cards and saved payment profiles | MVP scope; DOC-06B defines the user route shell, DOC-09 defines checkout use, DOC-16 defines the provider-controlled card-data boundary, DOC-17 owns provider/tokenization mechanics, and DOC-19 defines security controls including only its expressly adopted scoped selections. |
| Incomplete Checkout continuation | MVP scope under DOC-09. The existing DOC-06B `INSTRUCTIONS-ROOT` and `INSTRUCTIONS-DETAIL` routes retain incomplete Checkout management only. Deliberate user-created pay-later Payment Instructions, including creation, update, cancellation and their dedicated `Pay Now` caller, are retired; no replacement object or route is introduced. DOC-10 retains Payout ownership. |
| CardMore and Bills entry | The accepted Wave 2 route/action baseline is implemented by DOC-06B: CardMore retains `Pay a Bill`, `Pay Rent`, `Add Bill / Rent`, and `Continue Payment` in that order and material meaning. `Request Payment` is retired, no replacement action is introduced, and no active Request or BILLS-LINKING capability is part of the target MVP. Exact visual, responsive, accessibility, Copy and implementation evidence remains with its applicable owners. |
| Data and AI readiness | Require business-recording, classification, lineage, auditability, consent/preference, approved-purpose and model-use eligibility obligations where relevant; structured events, fields, persistence, advanced model automation and external activation remain future-gated. |

Current launch assumptions:

- initial launch jurisdiction is Hong Kong;
- acquirer is undecided;
- card payments are expected to be treated as bill payment or ordinary online card purchase, subject to acquirer confirmation;
- CardMore expects to seek an appropriate or special MCC from the selected acquirer;
- payouts are expected to be made from the CardMore operating bank account after upstream settlement;
- Hong Kong payout rails include FPS, cheque, and EPS, with final operating-bank setup to be confirmed;
- payment gateway settlement is expected to be T+1 to T+3, with payout on the same day after upstream settlement;
- individual eKYC is expected through an identity-verification provider selected and approved by the applicable formal owners, with identity attributes, provider outcome, and approved ID-document handling; primary-phone possession is verified separately through `PHONE-VERIFICATION`;
- business KYB is expected to require a Business Registration document and owner ID;
- candidate Payer notification channels are app notifications, push notifications, email, SMS, and WhatsApp;
- exact Copy remains with DOC-07; channel and delivery with DOC-08; risk/abuse with DOC-14; privacy, lawful purpose and retention with DOC-15 and applicable professional review; security with DOC-19; support with DOC-21; and permitted Admin execution with DOC-22;
- indefinite retention remains the Founder-approved product and governance direction, subject to DOC-15 and Legal/Privacy confirmation of lawful scope, required exceptions, restricted data classes and prohibited sensitive-data boundaries; that assessment must not silently erase or rewrite immutable financial truth, auditability, Save/Archive history or case lineage;
- exact fee rates, fee allocation, promotion, coupon, voucher, reward, entitlement, refund, and reversal treatment remain to be confirmed by their formal owners and may be made Admin-configurable only after owner approval; multi-card card-count cap is 6 for MVP.

### 3.1.3 Requirement ID Approach

This founder working baseline may describe requirements in concise natural language.

Before AI build-execution conversion or implementation planning, core product requirements, business rules, controls, and testable acceptance criteria should receive stable IDs aligned with DOC-00.

---

### 3.2 Out of Scope for MVP

The MVP does not include:

- user wallet balances;
- stored-value accounts;
- cash withdrawal;
- cashout to self;
- unsupported peer-to-peer transfers;
- crypto payments;
- lending or credit issuance;
- automatic recurring payments unless separately approved;
- deliberate user-created pay-later Payment Instructions and their dedicated setup, actions and notifications;
- marketplace escrow;
- investment, savings, or deposit accounts;
- open-loop funds transfer unrelated to an eligible controlled Bill or Rent obligation;
- fully automated compliance approval without admin or risk controls.
- Consumer Payee accounts or active Payee-user navigation as a requirement of receiving payment;
- active Request creation, delivery, reminder, acceptance or reciprocal visibility;
- active BILLS-LINKING or participant-link permission/consent behavior;
- Payee-user notifications or account invitations arising from payment;
- dormant end-to-end Request/Linking queues, APIs, jobs, feature flags or product tests;
- an unrestricted or cross-Category `Provide Payee myself` path;
- a live Directory dependency for Saved Bill/Rent identity or future eligibility.

---

## 4. Product Principles

| Principle | Requirement |
|---|---|
| Controlled Bill/Rent payments | Every Payment must remain linked to a Bill within a specified supported controlled Bill Category or to the separate Rent journey. Bill Tier 1 may omit attached Evidence only under the approved tier policy; Tier 2/3 Bills require owner-approved official Bill Evidence, and Rent always requires owner-approved attached Evidence accepted before Payment. Evidence examples never establish automatic eligibility. |
| Payer-only Consumer User | Consumer product behavior is designed for the Payer. A Payee is the economic recipient and need not be a CardMore User. |
| Controlled acquisition | The selected supported Bill Category governs Directory selection and self-provided acquisition continuously. Neither method bypasses specialist gates. |
| Authorization required | A payer must authorize payment before funds are charged or moved. |
| No wallet behavior | CardMore must not create stored balances or user-controlled cash accounts. |
| No arbitrary P2P | CardMore permits payment only for an eligible Rent journey or specified supported controlled Bill Category under the applicable Declaration, Evidence and specialist gates. Declaration or Evidence alone never creates eligibility outside that boundary; unrestricted person-to-person payment remains prohibited. |
| Authoritative source | A Payment is never source-less. Each Checkout targets one Bill/Rent Payable Basis and executes through DOC-09 Obligation Allocations against one or more applicable Payment Obligations. Each Payment remains traceable to those applicable obligations, that Payable Basis, one authoritative Bill/Rent source, Payer, Payee, destination, status/event history and Evidence lineage where Evidence exists or is required; normally this includes one or more Payment Applications. Under DOC-09's controlled late-confirmation exception, a confirmed Payment may temporarily have zero Payment Applications without becoming invalid or source-less. |
| Projection separation | Save, no-Save and Archive affect Payer reuse and visibility projections without creating, cloning or erasing the authoritative Bill/Rent or immutable financial history. |
| Compliance first | Product behavior must remain within approved regulatory and partner constraints. |
| Data-engine readiness | Material product actions should create structured events and classified data suitable for governed analytics, reporting, and future approved AI/model improvement. |
| Trust-preserving intelligence | Analytics, personalization, partner reporting, and AI use must preserve CardMore product boundaries, privacy controls, consent rules, role-based visibility, and auditability. |

---

## 5. User Roles

| Actor | Description | MVP login? |
|---|---|---|
| Payer | Consumer User who creates or selects the controlled Bill or Evidence-backed Rent context, makes any required Declaration, chooses whether to Save, and separately authorizes payment. | Yes |
| Payee | Economic recipient, either an individual or institution/company. A Payee may be represented without a CardMore User account. | Not required |
| Admin / Operations | Internal user executing only owner-required and owner-permitted review or handling for Evidence, type disagreements, risk, Payee/destination facts and exceptions. Admin execution does not create global Payee truth, specialist outcomes or product policy. | Yes |
| System | Automated services supporting Evidence processing, preservation of provenance, payment/payout processing, controlled notifications and audit events. | No |

---

## 6. Core MVP Payer Flow

The core MVP flow allows a Payer to establish or pay a controlled Bill, or pay an Evidence-backed Rent obligation, to an economic Payee under the applicable owner gates.

### Deliberate Setup Bill/Rent

1. Payer logs in and deliberately enters Setup Bill or Setup Rent for reuse.
2. For a Bill, Payer selects a supported controlled Bill Category, then uses the Category-scoped Directory or `Provide Payee myself`; Rent remains a separate tenancy/relationship journey.
3. In the self-provided Bill journey, Payer selects Paying a company or Paying an individual before optional attached-Evidence input. Detailed receiving and payment facts remain owner-governed and must preserve provenance.
4. Payer provides required source facts and may provide attached Evidence for AI/OCR assistance. Tier 2/3 later require qualifying attached Evidence; Tier 1 does not. AI/OCR may derive an apparent Company/Individual type only after Evidence recognition, and a mismatch prompt preserves the Payer response and prior provenance.
5. ID establishment consumes an owner-governed source-preservation eligibility outcome, using Evidence inputs only where applicable. Product and journey documents do not independently define the technical persistence threshold, exact minimum fields, physical identifier generation, Evidence-acceptance criteria, indefinite-retention controls or non-destructive handling mechanics.
6. Add a Bill retains applicable Declaration and independent source/Save requirements, but C1/G1/G2 are not evaluated as Add/Save admission and reserve no payment value or progression count. They are evaluated only at Pay. For a new tenancy, offer early proof for prefill and prompt again near completion if absent. Allow deliberate Save and later supplementation under the other source requirements; accepted proof is mandatory before Rent Payment, not before Save.
7. One authoritative Bill/Rent ID is established where the owner-governed preservation outcome permits it. Deliberate Save gives the same ID a current Saved projection without Payment.
8. Saved/current means Payer persistence, visibility and reuse intent only. It does not mean Evidence accepted, Payee verified, destination ready, Payment eligible, standing authorization or future payment approval.
9. Any later Bill Payment re-evaluates C1/G1/G2 and every applicable specialist gate. Any later Rent Payment retains mandatory attached Evidence and Evidence acceptance before Payment.

### Immediate Pay-Now Bill/Rent

1. Payer enters a controlled Bill journey or the separate Rent journey.
2. The journey consumes the applicable owner-governed source-preservation outcome. One authoritative Bill/Rent ID exists before Save/reuse materialization, Payable Basis or Payment Obligation materialization, or downstream payment-facing actions require stable source identity.
3. For Bills, current C1/G1/G2 determines Tier 1, 2 or 3 and the applicable Declaration/Evidence/admission gates in Section 7. For Rent, mandatory attached Evidence and owner-governed acceptance remain Payment gates. Intended-Payee, destination, Payout, sanctions, fraud, anti-cashout, risk, readiness, Checkout and authorization gates remain with their owners.
4. DOC-09 confirms Payment with a separate Payment identity linked to the authoritative Bill/Rent source.
5. Payment Result is shown. If the source was already Saved/current before this Payment, its existing projection remains intact and no duplicate Save is created.
6. For an otherwise unsaved source, optional Save operates on the same Bill/Rent ID. Confirmed successful Save gives Saved/current; a known declined Save may receive the owner-defined history-only treatment. Unknown Save Retry first reconciles the original effect. Skip, dismissal or exit does not prove cancellation, failure, unsaved state or history-only and must not negate a successful Save discovered later.
7. At a confirmed Payment Result, an actual permitted receipt/public-proof artifact may open before optional source Save completes only when current ownership, identity and artifact eligibility are independently supplied. Return restores the original result. This narrow exception grants no general Activity/history/list access or Save-from-Activity right. Other handoffs consume the actual source/projection facts; an unknown operation must not fabricate a result merely to permit departure.

### Established but abandoned pre-Payment source

Where an authoritative Bill/Rent ID is established but an immediate-pay journey ends or fails before confirmed Payment, ID establishment alone does not make it Saved/current, Saved/Archived or history-only, expose a Bills/Rent route or list entry, or create a user-facing status. The same unprojected boundary applies where deliberate setup ends before Save/current projection is completed. After confirmed Payment, the actual Save outcome governs projection treatment. Closing or leaving an unknown Save operation does not turn the source into history-only or negate a successful Save; preserve known facts and reconcile the original operation as Section 10.1 requires. DOC-09 owns applicable payment-lifecycle continuation/recovery, DOC-15 owns retention governance and requirements, and DOC-18 requires the source facts, projection distinction, historical action basis and owner handoffs to remain explainable. Exact technical lifecycle representation remains separately authorized future work.

DOC-09 derives payment-facing facts and evaluates Payment Obligation and Checkout eligibility. No Request, Payee acceptance, Directory state, Save action, notification or type label authorizes payment. Payment and Payout proceed through DOC-09 and DOC-10 controls. A Payment remains visible through Activity/Payment History/Receipt after either post-Payment Save branch.

---

## 7. Bill-only Tiered Evidence, Declaration, Payment and Payout Policy

This section owns the high-level product policy approved for Bills. Bill tiers remain Bills-only; §7.8 separately owns the Rent setup, amendment and reuse policy. It does not redefine DOC-09 Payment Domain objects, DOC-10 Payout, DOC-11 Refund/case treatment, DOC-12 Evidence truth, DOC-14 risk outcomes, DOC-18 business-recording and explainability obligations, or DOC-22 execution.

### 7.1 Terms and scope

| Term | Product meaning |
|---|---|
| Evidence | Attached Evidence. |
| Declaration | The Payer's factual and intent declaration concerning Category, purpose, amount and Payee/receiving details under the owner-approved Declaration policy. |
| Payment | The Payer pays on CardMore; DOC-09 owns the immutable confirmed financial meaning. |
| Payout | CardMore pays the designated economic Payee; DOC-10 owns release and reconciliation. |

Evidence, Declaration, Checkout, Payment, Payment Application, Payout, Refund, case, adjustment and reconciliation remain distinct.

The tiered policy applies only to Bills. Rent remains under its existing mandatory attached-Evidence model: attached Rent Evidence and the required Evidence acceptance remain Payment gates. A Rent-specific Declaration, if defined by its owner, cannot replace, waive, reduce or defer those Evidence requirements. Bill C1/G1/G2, Tier 1/2/3 and official Bill Evidence rules do not apply to Rent.

### 7.2 Bill limits

| Limit | Product invariant | Ownership boundary |
|---|---|---|
| C1 - Category single-Payment threshold | At Pay, use the current owner-authorized configuration for the applicable Category. The table below records the sole initial values, not a substitute for current configuration. An enabled C1 triggers only when the applicable amount exceeds its value; equality remains within it. A configured value of 0 disables that Category's C1 check, not the Category or payment capability. | DOC-05 owns the C1 policy table under designated product/risk authority. DOC-12 binds the Category, DOC-09 consumes the current value, and DOC-22 only executes approved configuration. Backend configuration must not hard-code the initial values. |
| G1 - receiving-destination frequency | Maximum five independent user-initiated Bill payment progressions to the same receiving account/authoritative payout destination per Hong Kong calendar month. One progression/Checkout counts once despite split-card Funding Legs, Payment Attempts, confirmed Payments, retries, recovery or continuation. A genuinely new independent progression counts again. | G1 is product-semantic and is not bound here to authorization, Provider Submission, Payment confirmation, a status, an event or a schema. DOC-18 requires the accepted fact, action basis and history to remain explainable; exact technical representation requires separate Engineering/Data authority. The receiving account/authoritative payout destination is the counting key, not economic-Payee identity. |
| G2 - monthly confirmed Bill value | Maximum HKD1,000,000 per verified Payer account per Hong Kong calendar month. At Pay, pre-check confirmed monthly Bill principal plus proposed obligation-funded principal not already counted in that confirmed usage; only a strict exceedance triggers G2. Final usage records actual successfully confirmed obligation-funded value. | DOC-09 consumes the Payment facts; DOC-14 supplies risk/control treatment; DOC-18 requires the accepted rule and historical basis to remain explainable. Exact technical representation remains separately gated. Payer fees are excluded; confirmed principal must not be counted again through the proposed amount on continuation or Retry. |

The following is the sole canonical initial C1 table for the twelve Categories in §3.1.1. These configurable HKD5,000 values are also the current test baseline; this table does not assign a default to later additions. Offering a Category and authorizing its Pay-time policy are separate decisions. Rent is separate.

| Accepted Bill Category | Initial C1 (HKD) |
|---|---:|
| 會計費用 | 5,000 |
| 法律費用 | 5,000 |
| 醫療費用 | 5,000 |
| 電訊、流動電話及寬頻費 | 5,000 |
| 物業管理費 | 5,000 |
| 學費 | 5,000 |
| 安老院、殘疾人士院舍及受規管照顧服務 | 5,000 |
| 其他專業費用 | 5,000 |
| 車輛維修費 | 5,000 |
| 小型工程及樓宇維修費 | 5,000 |
| 註冊幼兒中心及育嬰園費用 | 5,000 |
| 寵物醫療及寄養費 | 5,000 |

C1 is backend-configurable per Category. Zero means C1 disabled, not a zero maximum. Disabling C1 does not disable G1, G2, Evidence, AML, identity, destination, authorization or any other applicable gate. Configuration history preserves actor, time, previous and new values, version and then-effective evaluation basis without rewriting earlier evaluations. Permitted configuration ranges, precision/FX treatment, technical representation and operating change mechanics remain separately owner-defined; no dynamic formula or Admin grade is selected here.

G2 permanent-capacity treatment:

- failed, declined, cancelled-before-confirmation and proven duplicate attempts do not permanently consume capacity;
- confirmed Payments remain in the original Hong Kong month after Refund or reversal;
- only a confirmed duplicate/error correction restores capacity; and
- a projected Tier 3 decision is not retroactively downgraded when actual confirmed value later remains below HKD1,000,000.

### 7.3 Highest-tier precedence

When multiple limits trigger, retain every trigger reason but execute only the highest Tier workflow:

```text
G2 triggered
-> Tier 3

No G2, but C1 or G1 triggered
-> Tier 2

No C1/G1/G2 trigger
-> Tier 1
```

G1 exceedance does not prohibit Payment; it elevates the Bill progression to Tier 2. Exact equality to an approved maximum remains within that maximum.

### 7.4 Tier gates

| Gate | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Declaration | Required | Required | Required |
| Attached Evidence | Not required | Owner-approved official current/historical Bill Evidence required | Owner-approved official current/historical Bill Evidence required |
| Evidence presence | No Evidence-specific Payment gate | Payment gate | Payment and Payout gate |
| Evidence acceptance | Not a Tier 1 attached-Evidence gate | Normal Payout gate; DOC-10 separately owns any authorized specified Evidence-hold exception; Payment may confirm during review | Required with authorized approval before Payment and Payout progression |
| Human review | Only where another owner gate requires it | Exception-only owner-approved review for unresolved cases | Mandatory authorized approval |
| Checkout | Executable only when all other applicable gates pass | Executable after Evidence presence and other applicable Payment gates pass | A prepared Checkout Workspace may exist, but it remains non-executable before approval |
| Provider Submission and confirmed Payment | Ordinary DOC-09 rules | Ordinary DOC-09 rules after Evidence presence | Prohibited before approval |
| Payout | All applicable non-Evidence release gates | Normally held until Evidence acceptance and every other release gate passes; a separately authorized DOC-10 Evidence-hold exception remains distinct from acceptance | Held until accepted Evidence, per-transaction authorized human approval and every other release gate pass |

Tier 3 approval is an admission gate before the First Provider Submission. Accepted Evidence and authorized human approval are required for each transaction; an AI preliminary assessment is neither Evidence acceptance nor human approval, and approval is not a permanent whitelist. Before approval there is no executable Payment authorization, Provider Submission or confirmed Payment. Material changes to the approved Category, purpose, amount, Payee or receiving details require Tier and approval re-evaluation. No separate Tier 3 recovery object is created.

Normal eligible Payout has no generic manual or dual-approval gate. If Evidence acceptance was the only blocker, actual owner acceptance plus every other applicable gate permits ordinary DOC-10 readiness/release without another Payout approval. DOC-10 separately owns any authorized exception while Evidence remains not acceptable; such an exception does not mark Evidence accepted or bypass Rent or Tier 3 before-Payment gates.

An owner-recorded Tier 3 approval outcome keeps the Payer in, or returns the Payer to, the current Bill context. It is not navigation authority, Payer authorization, Provider Submission, or a direction to open an executable Checkout. A deliberate current `Pay` action invokes the DOC-09 Checkout Resolver. The resolver may Resume a prepared Workspace only when current revalidation confirms it remains active, eligible and continuable; every later Provider Submission still requires fresh Payer authorization. Otherwise the resolver returns the applicable source-owner or historical resolution. This policy creates no Tier-specific route, notification or automatic continuation.

### 7.5 Owner-approved official Bill Evidence

Tier 2/3 mandatory Evidence means owner-approved official current/historical Bill Evidence. Potential formal document examples include an official bill, invoice, fee notice, payment statement, school payment notice or formal receipt used as historical Evidence. These examples are not automatically accepted types.

DOC-12 defines the acceptance framework, issuer attribution, provenance, integrity, Category fit, relationship to declared facts, temporal relevance, duplicate/reuse treatment and acceptance. Category-by-Category operating lists remain later owner inputs and block affected-path enablement and acceptance until supplied. WhatsApp or other communication-originated material cannot satisfy, substitute for or contribute to the mandatory Tier 2/3 requirement. Any future supplementary investigation use remains outside the core Bill Payment eligibility model.

Evidence presence, extraction, automated result, owner acceptance, Tier 3 approval, Payment and Payout remain separate.

### 7.6 Declaration policy

- Unchanged declared facts require no new Declaration.
- C1/G1/G2 re-evaluation by itself is not a Declaration trigger.
- User changes to Category, purpose, amount or Payee/receiving details are subject to owner-defined materiality and proportionate reconfirmation.
- The Declaration owner may require field-specific confirmation, a refreshed summary or a full Declaration according to the accepted policy; every amount edit does not automatically require a full Declaration.
- Declaration, Save/persistence intent and Payment authorization remain separate and auditable.
- Declaration does not replace Evidence where required, payer authorization, account security, sanctions, prohibited-purpose, intended-Payee, destination, risk, provider or Payout gates.

DOC-05 owns the product-policy framework. DOC-07 owns final user-facing expression; DOC-09 consumes current facts and preserves separate Provider Submission authorization; DOC-15 owns privacy and retention controls. Exact operating materiality tests and reconfirmation presentation remain later owner-defined product/content/acceptance inputs unless a future answer contradicts the approved proportionate rule.

At Add a Bill, the Payer reviews the declared material facts and deliberately confirms them before the separate Save-admission decision. An unchanged or owner-confirmed non-material edit uses ordinary Save. A material change receives the owner-defined proportionate reconfirmation before the changed facts are relied upon. Paying a Bill with unchanged declared facts does not repeat Declaration solely because C1/G1/G2 is re-evaluated; every applicable Provider Submission remains separately authorized.

The DOC-18 business-recording handoff preserves four distinct Declaration occurrence contexts without deciding wording, legal sufficiency, UI, or reconfirmation mechanics: Add Bill; a Pay progression that establishes a new Bill/Rent source; an applicable owner-defined Bill/Rent source setup; and a material change to a Saved Bill/Rent source.

For owner-summary consistency, the settled material Bill facts are Category, Bill Date, declared purpose, economic Payee, Bill Amount, Payee bank name, bank code, and bank account number. The settled material Rent facts are address, period, Rent Amount, Due Day, landlord/economic Payee, Payee bank name, bank code, bank account number, stated payout method, Payer-to-tenant relationship, tenant name, and tenant mobile where applicable. Bill remark remains normally non-material; optional landlord contact remains optional with no inferred materiality. Rent Amount and each Payment Amount remain distinct, and a difference does not by itself imply an anomaly. Category is an amendable material Bill fact on the same Bill identity: the current Category changes, every prior Category remains material history, and no reason is inferred. These are business-recording and explainability facts, not a schema or field catalogue. Materiality is a recording and proportionate-reconfirmation concept. It does not make a Rent fact editable in place, require a document for every edit or change the field-specific effective time in §7.8.

### 7.7 Add, Pay and prepayment boundaries

| Path | Required treatment |
|---|---|
| Add a Bill | Apply the applicable Declaration and independent source/Save requirements. Do not evaluate C1/G1/G2 as Add/Save admission, deny Save because of those limits, or reserve payment value or progression count. Save does not mean verified, ready or approved. |
| Pay a Bill | Re-evaluate current C1/G1/G2 using current facts and approved configuration. C1 compares the selected obligation-funded principal, including an allowed selected-period prepayment aggregate, not fees, total card charge or a per-card/Funding-Leg amount. A prior Save neither reserves capacity nor guarantees the Payment-time Tier. |
| Prepayment | Preserve existing Category eligibility. At Pay, C1 uses the selected-period obligation-funded principal aggregate; G2 adds only the proposed principal not already counted in confirmed monthly usage. One independent user-initiated progression counts once under G1 despite multiple periods, cards or Funding Legs. Prepayment does not override any gate. |

Prepayment is Category-controlled and must not be represented as automated current/specified-period/continuing Evidence coverage.

### 7.8 Evidence reuse and later-payment boundary

| Context | Product-policy boundary |
|---|---|
| Bill | Bill date and amount are not reusable. Other owner-permitted stable context may be prefilled only and remains subject to current Declaration, Tier, destination, risk and authorization rules. |
| Rent | Use the tenancy-specific rules below. Accepted tenancy proof is necessary before Rent Payment. Save, a proposed change, owner acceptance and the current eligibility of a particular Payment are separate. |
| Every later Payment | Destination, risk, sanctions, readiness, period-specific obligation facts and Payer authorization remain current-owner decisions. |
| Save and duplicate controls | Repeated Save of the same authoritative identity is idempotent. Duplicate Payment, duplicate Evidence and risk controls remain separate. |

#### Rent setup and changes to an existing tenancy

At setup, a lease or other acceptable tenancy proof may be uploaded at the start for assisted prefill. Review the proposed facts. If no proof has been supplied, prompt again near completion; the Payer may save and supply it later. Saving does not establish that the document, recipient or Payment is eligible. DOC-12 owns verification; DOC-06C owns the user path.

| What the Payer changes | What happens to the existing tenancy |
|---|---|
| Monthly rent | Compare the new monthly rent with the **last document-supported verified monthly rent for this tenancy on the same basis**. If new rent ≥ 1.5 × that amount, explain the requirement when editing and enter supplementation on Save. Below the threshold the verified tenancy may be reused if its other conditions still hold. An unverified intermediate amount does not reset the comparator. Neither term confirmation nor verification limited to bank instructions verifies a new monthly rent. If the basis is missing or incomparable, do not guess that reuse is allowed; obtain clarification or proof under DOC-12. Use monthly rent, not actual payment, prepayment, fees or a split-card amount. |
| Term only | If the verified property, tenant and payer–tenant relationship, landlord/economic Payee and receiving arrangement remain the same, the Payer may confirm continued occupation and the new term without a new document. Preserve the original proof and original end date and the separate confirmation; do not represent the old document as covering the new term. No monthly resubmission. Without the qualifying confirmation, or where proof is rejected, withdrawn or independently ineligible, apply the ordinary owner controls. |
| Receiving name, bank or account | On Save, a material difference in any of the three starts a human receiving-change case on this tenancy; equivalent formatting alone does not open a case. If Save was interrupted or repeated, recover the exact original proposal and case; a different proposal cannot overwrite that case or use its approval. The Payer does not have to declare that the economic Payee has changed. Keep the submitted proposal separate from the existing effective arrangement while staff review it. |
| Decision on proposed receiving details | Under DOC-12, distinguish a new instruction from the same economic Payee from an actual different Payee; never infer identity from the edit. Only authorized human approval of the submitted facts can activate those facts. Approval alone neither invalidates an otherwise applicable accepted lease nor changes its original expiry or verified monthly-rent basis. Past authorized/confirmed destinations stay as recorded. |
| Property address, tenant or payer–tenant relationship | None can be changed on the original tenancy. Use the applicable new setup; keep the original history. A cheque mailing address is a payment/payout detail, not a tenancy address. |
| Rent payment day | No supplementary proof is required for this change. On successful Save, the new day takes effect immediately: update applicable arrangements and tell the Payer to use the new date. It is not a next-period-only change, new authorization, or a retrospective alteration of locked or confirmed facts. |

Evaluate simultaneous edits individually. Retain a proposed item pending its supplement or manual handling; do not use its unaccepted new facts for Payment. A separately valid saved day is not held until another item is approved. At Pay or Resume, use only the currently qualified version and current period, destination, risk and authorization gates. A pending change proves neither that old facts remain eligible nor that every previous period must be blocked.

---

## 8. Institutional Payee Programme and Bill Payee Acquisition

### 8.1 Ownership and Scope

DOC-05 owns the bounded human product policy for the Institutional Payee Programme and Category-scoped Payee Directory. DOC-22 executes permitted Admin work and configuration but does not own programme, Category or Directory policy.

| Bill acquisition method | Product meaning |
|---|---|
| Category-scoped Payee Directory | Payer-facing selection convenience and bounded higher pre-trust for enrolled, Category-associated and published institutional Payees. It is not Evidence truth, Payee or destination verification, transaction eligibility, risk clearance, Payment Obligation readiness or Payer authorization. |
| `Provide Payee myself` | Category-governed alternative for a non-enrolled institution, an institution not displayed in the Directory, an individual Payee, or a Payer who does not use the Directory. It is never free-form or an escape from Category policy. |

### 8.2 Institutional Lifecycle and Separate Dimensions

Institutional programme enrolment uses only these concise concepts:

- `Not enrolled`;
- `Enrolment in progress`, only after a real enrolment process begins;
- `Enrolled`;
- `Not applicable for individuals`.

| Dimension | Required separation |
|---|---|
| Programme enrolment | Institutional participation in the bounded programme. It does not establish payment eligibility. |
| Category association | Categories for which the institution may be considered for Directory publication or other programme treatment. |
| Directory publication | Whether the institution is displayed for new Category-scoped discovery. |
| Acquisition source | Whether a Payer acquired the Payee through Directory selection or self-provision. |
| Evidence/Payee match | Transaction-specific Evidence assessment owned by DOC-12. |
| Destination readiness and Payout | Context-specific destination and Payout controls owned by DOC-10 and related specialist owners. |
| Risk disposition | Sanctions, fraud, anti-cashout and related treatment owned by DOC-14 and applicable control owners. |
| Payment Obligation readiness and authorization | Payment meaning and Payer authorization owned by DOC-09. |

No composite `Approved Payee` status may collapse these dimensions.

### 8.3 Directory Change and Provenance

Directory unpublication stops only new Directory display and discovery. By itself it does not delete, hide, rename, disable or invalidate a saved Bill/Rent, correct Payee/payment facts, or an in-progress or future payment.

Unpublication remains separate from Category disassociation, commercial offboarding, programme or risk suspension, invalid destination, fraud, sanctions, legal prohibition and security compromise. Those owner-controlled restrictions remain effective and must be evaluated independently of Directory publication; they cannot be bypassed through `Provide Payee myself`.

Where applicable, retain only this bounded historical acquisition provenance:

- `Directory-selected` or `Self-provided`;
- acquisition-time stable institution/Directory reference, if one already exists;
- acquisition Category, timestamp and relevant lineage reference.

The provenance supports audit and troubleshooting only. It does not govern Saved Bill/Rent identity, visibility, usability or future eligibility and must not require a live Directory lookup.

### 8.4 Future Dedicated-Owner Threshold

A future dedicated Institutional Programme owner requires handling under the canonical CardMore Documentation Development Workflow and is warranted only when the programme becomes an independently governed domain, such as through multiple programmes, markets or publication channels; material contractual/commercial onboarding and offboarding; reusable cross-product institutional entitlements; complex Category-association or termination policy; independent SLAs, disputes, reporting or integrations; or policy volume that DOC-05 can no longer express compactly.

---

## 9. Payee Type, Notification Boundary, and Request/Linking Retirement

### 9.1 Company/Individual Provenance

| Fact | Requirement |
|---|---|
| User-selected type | Preserve the Payer's pre-Evidence choice of Paying a company or Paying an individual. |
| AI-apparent type | Preserve each material post-recognition Company/Individual assessment and its provenance. It does not overwrite the Payer selection. |
| Payer response | Preserve whether the Payer accepted or declined a mismatch prompt. A decline does not make the Payer selection system truth. |
| Admin determination | Preserve the scoped reviewed determination without overwriting earlier facts. It does not create global Payee truth, programme enrolment, permanent eligibility or destination approval. |
| Review and resolution | `Reviewed` and `Resolved` remain separate dimensions. |

A declined type mismatch creates an Admin review obligation. If the disagreement is exclusively the Company/Individual label and the intended Payee, Evidence, beneficiary/agent relationship, Category, destination, sanctions, fraud, anti-cashout, payout readiness and Payer authorization independently pass, payment may proceed. This review may be asynchronous and need not create a user-facing payment-review status. Concrete defects remain capable of blocking their applicable owner-controlled product, Payment, Payout, risk or readiness outcome.

### 9.2 Individual-Payee Notification Boundary

An institution/company Payee is not notified in MVP. A governed Individual determination is required before an individual Payee may receive an optional Payer-initiated one-way notification through a separately permitted CardMore method. The Payer's pre-Evidence selection, AI-apparent type or Payer response alone is insufficient.

The notification must not create or require a Request ID, account lookup, CardMore account invitation, participant link, acceptance/decline state, consent proof, reciprocal visibility, Payee authorization or payment/Payout gate. Delivery failure or suppression does not change payment outcome, and Payer-entered contact does not establish recipient identity or Individual truth.

When Company/Individual type remains unresolved, payment may proceed if otherwise eligible but the individual-only notification remains unavailable. Payer responsibility for contact input does not remove CardMore lawful-purpose, minimization, wrong-recipient, abuse/rate-limit, suppression/opt-out, security, delivery-record, retention and support obligations.

DOC-05 owns only the eligibility and product-meaning boundary. DOC-07 owns Copy/disclosure/CTA; DOC-08 owns notification identity, channel, template, preference and delivery; DOC-14 owns abuse/risk controls; DOC-15 owns privacy and retention requirements; DOC-18 owns business-recording, audit-meaning and lineage obligations; DOC-19 owns security; DOC-21 owns support/operations; and DOC-22 executes only permitted Admin handling. Exact technical representation and mechanics remain separately gated.

### 9.3 Request and BILLS-LINKING Retirement

The Payer-only target formally retires active Request and BILLS-LINKING behavior rather than retaining a disabled dormant product.

| Preserve narrowly | Retire from active product |
|---|---|
| Retired stable IDs, actor/role-at-time meanings and prior invitation/acceptance/decline/consent concepts in append-only documentation history. | Payee-user navigation and reciprocal visibility. |
| Governance-required append-only documentation history; there is no production Request/Payee-role data to expose. | Request creation, delivery, reminder and acceptance. |
| Obligation, Payee, destination, Payment, Payout and notification lineage. | Participant-link permissions and consent state machines. |
| Append-only documentation history and retired stable IDs as non-active documentation evidence. | Payee-user notifications or runtime historical-reader UI. |
| No production legacy Request records or deep-link behavior exist; no adapter or fallback is required. | Dormant end-to-end queues, APIs, jobs, feature flags, product tests, deep-link adapters or fallback routes. |
| Neutral future-compatible Party, Payee and Obligation seams. | Prebuilt future participant Linking or institutional landlord/property-manager discovery. |

Prior Request meanings remain only in append-only documentation history and retired stable IDs. CardMore has no production Request/Payee-role runtime or legacy Request deep-link data to expose through a reader, adapter or fallback. Future participant Linking requires a separately governed domain and approval.

---

## 10. Bill/Rent Identity, Save, and Payment Rules

### 10.1 Authoritative Source and Projections

Use one authoritative Bill/Rent source record with multiple user-facing projections. ID establishment consumes an owner-governed source-preservation eligibility outcome, which may include Evidence inputs where applicable but does not impose attached Evidence on Tier 1. DOC-05 defines the product-policy boundary and does not independently define the technical persistence threshold, exact minimum fields, physical identifier generation, Evidence-acceptance criteria, indefinite-retention controls or non-destructive handling mechanics. The authoritative ID exists before Save/reuse materialization, Payable Basis or Payment Obligation materialization, or a payment-facing handoff requires stable source identity.

| Projection | Meaning |
|---|---|
| Authoritative source identity | A stable source reference established only after the applicable owner-governed preservation-eligibility outcome. It is distinct from Evidence acceptance, Payee verification, Payment readiness, Payment identity and every user-facing projection. |
| Saved/current | The Payer deliberately chose Save during setup or selected post-Payment Save, so the same authoritative identity is persisted and visible in the current/active Bill or Rent presentation for reuse. It may have an Under Review, Action Required or Ready handling/readiness condition without changing the projection. It does not establish Evidence acceptance, Payee verification, destination readiness, Payment eligibility or standing authorization. |
| History-only | A confirmed Payment for an otherwise unsaved source followed by a known declined Save may receive this owner-defined treatment. The same authoritative source remains linked to financial history, is neither Saved/current nor Saved/Archived, and has no Bills/Rent UI entry. Skip, dismissal, exit or an unknown Save result alone does not establish this projection. |
| Established but unprojected | An authoritative ID exists after an immediate-pay journey ends or fails before confirmed Payment, or after deliberate setup ends before Saved/current projection is completed. No Saved/current, Saved/Archived or history-only treatment, user-facing status, Bills/Rent route or list entry is implied. After confirmed Payment, an unknown Save is not classified as established-but-unprojected or forced into either projection by navigation; preserve known source facts and reconcile the same operation without creating another user-facing lifecycle state. DOC-09 owns applicable payment-lifecycle continuation/recovery, DOC-15 owns retention governance and requirements, and DOC-18 requires the business facts, distinction, history and action basis to remain explainable. Exact data/status/event and technical lifecycle representation remains separately gated. |
| Saved/Archived | A previously Saved/current Bill/Rent is moved from the current presentation to the governed Archived presentation. Archived sources do not appear in the active/current list. Archive is not a readiness or financial status and does not erase the authoritative source, Evidence, Payment, destination, Payout, reconciliation or audit history. Exact Restore, prior-version and Evidence-version behavior remains deferred. |

One Bill/Rent may support multiple Payment Obligations, Checkouts and Payments. Payment Result and Bill/Rent are not parent/child. A Payment has a separate DOC-09-owned Payment identity linked to the source. Save does not first create or clone the source, create Payment, copy Payment history, establish a new identity or merge similar records. A source already Saved/current before Payment retains that projection without duplicate Save. For an otherwise unsaved source, confirmed Save enables Saved/current on the same ID and a known declined Save may follow history-only treatment. Unknown Retry reconciles that original operation before another Save; Skip or departure does not cancel it, assert failure/history-only, or overwrite a successful Save. Preserve known facts without fabricating a projection or new user-facing lifecycle state.

At a confirmed Payment Result only, an actual permitted receipt/public-proof artifact may open before optional Save completes when current ownership, identity and artifact eligibility are independently supplied; returning restores that result. Missing access or an unconfirmed Payment does not inherit the exception. It creates no general Activity/history/list entitlement, Save-from-Activity route, or new source-preservation/retention rule. Other handoffs remain subject to their owning eligibility and actual source/projection facts.

No later Save-from-Activity route or behavior is accepted. No separate Unsave action is required; once saved, ordinary Archive applies.

### 10.2 Payment Rules

| Rule | Requirement |
|---|---|
| Payment purpose | Payment must remain tied to an eligible controlled obligation. Bill Tier 1 may omit attached Evidence only under Section 7; Tier 2/3 Bills and all Rent use their required Evidence gates. |
| Payer consent | Payer must explicitly authorize payment. |
| Payee payout | Payee may receive payment only through approved payout channels. |
| No self-cashout | Payer cannot use CardMore to cash out to themselves. |
| No unsupported transfer | Payment must remain tied to a Bill within its specified supported controlled Bill Category or to the separate Rent journey. Evidence form alone does not create another payment scope. |
| No stored balance | CardMore must not hold user wallet balances. |
| Failed payment handling | Failed payments must be visible and traceable. |
| Payment continuation revalidation | An incomplete Checkout Workspace must revalidate applicable amount, fee, benefit, funding-method, destination, eligibility, and risk facts before Provider Submission where required by DOC-09 and DOC-13. |
| Refunds/reversals | DOC-11 owns refund, cancellation, reversal, dispute and chargeback meaning. DOC-22 may execute only the Admin treatment permitted by DOC-11 and the applicable payment, data, privacy and operations owners; DOC-05 grants no generic status or disposition authority. |
| Source lineage | Every Payment remains linked to the applicable Payment Obligations, their Payable Basis and the authoritative Bill/Rent source; normally this lineage includes one or more Payment Applications. DOC-09's controlled late-confirmation exception may temporarily have zero Payment Applications, without making Payment ID alone sufficient source context or deciding Payout, reconciliation, or adjustment treatment. |
| Save separation | Save, no-Save, post-payment Save and Archive do not authorize payment or mutate immutable Payment/Application facts. |

---

## 11. Admin and Specialist-Owner Handoffs

DOC-05 defines when product policy requires a bounded Admin or operations handoff; it does not grant generic access, queue, action, disposition or override authority. DOC-22 executes only the specifically owner-permitted operation and does not independently own workflow, permission, queue or configuration policy. DOC-15 governs approved-purpose access and masking, and DOC-18 owns business audit-meaning, history and lineage obligations.

| Concern | Product-policy boundary | Primary owner and Admin handoff |
|---|---|---|
| Institutional Payee Programme | Permitted enrolment, Category association and Directory publication work implements DOC-05 policy without creating transaction eligibility or global Payee truth. | DOC-05 policy; DOC-22 execution; DOC-02/DOC-03/DOC-04 and other specialists where their concerns apply. |
| Company/Individual disagreement | Preserve Payer selection, AI-apparent assessment, Payer response and the scoped reviewed determination. `Reviewed` and `Resolved` remain separate, and label-only review may be asynchronous and nonblocking. | DOC-05 product meaning; DOC-12/DOC-14/DOC-15 outcomes where applicable; DOC-22 execution. |
| Evidence and Evidence-to-Payee | Admin receives only the context and fields permitted for an owner-required review. DOC-05 does not decide Evidence acceptance, duplicate treatment or a review disposition. | DOC-12 policy/outcome; DOC-14 risk where applicable; DOC-15 access; DOC-22 execution. |
| Payment and payer authorization | Admin handling cannot create a Payment Obligation, make Checkout ready, authorize Payment or rewrite immutable Payment facts. | DOC-09 policy/outcome; DOC-15 access; DOC-18 business history/explainability; DOC-21 consume-only operations; DOC-22 specifically permitted execution. |
| Destination, Payout and reconciliation | Admin handling cannot approve a destination globally or replace destination-readiness, Payout or reconciliation outcomes. | DOC-10 policy/outcome; DOC-14 risk where applicable; DOC-15 access; DOC-22 execution. |
| Refund, cancellation, reversal, dispute and chargeback | Admin handling consumes the applicable owner-controlled case and outcome; DOC-05 defines no generic approve, reject, hold, cancel or resolve action. | DOC-11 policy/outcome; DOC-15 access; DOC-18 business history/explainability; DOC-21 consume-only operations; DOC-22 specifically permitted execution. |
| Risk, sanctions, fraud and anti-cashout | Admin execution cannot waive, reinterpret or replace the applicable risk outcome. | DOC-14 policy/outcome; DOC-15 access; DOC-18 business history/explainability; DOC-21 consume-only operations; DOC-22 specifically permitted execution. |
| Privacy, support and audit | Access is approved-purpose, masked and auditable. Support and operational handling cannot create product, Evidence, Payment, payout, refund or risk truth. | DOC-15 privacy/access/retention; DOC-18 business audit meaning/history; DOC-21 consume-only support/operations; DOC-22 specifically permitted execution. |

Every permitted Admin action must be permissioned and auditable under its formal owners. A scoped Admin determination or action does not create global Payee truth, programme enrolment, permanent eligibility, destination approval, Evidence acceptance, Payment readiness, payer authorization or a new cross-domain override.

---

### 11.1 December 6 Scoped Product and Staff Baseline

The Founder-authorized M0–M8 change register dated December 5, applied December 6, adopts only its settled items and the named FIN/OPS/G-C12/non-coupon decisions. It does not adopt the whole RentSmart v0.7 PRD, reorder M0–M8, approve production code, or turn a pending choice or unverified bank/provider/App behavior into fact.

| Adopted concern | Product requirement and controlling owner |
| --- | --- |
| Ordinary Finance work and exceptional system correction | Ordinary eligible bank/Payout work may be performed by one authorized Finance person. Only the specified manual money/real-receipt SYSTEM-status exception requires two different named people; multiple roles/accounts do not create a second person. Every item rechecks its ORIGINAL applicable receipt/funds basis and current gates at effective file issue AND final CardMore-controlled handoff/execution: actual card-funded receipt confirmation where applicable; original evidenced company funds/readiness for the CardMore-supported component. An own-zero Leg needs no fictional incoming card receipt; required actual funds/gates must still pass. DOC-10 owns these boundaries; existing separately specified funds/identity-reset dual controls remain. |
| Current bank and cheque MVP | Multiple enabled CardMore Processing Banks (distinct from recipient Receiving Banks) use actual files/online banking and cheques, with multiple Gateway settlement files. Mapping, immutable preview/confirmation, originals/corrections and item outcomes retain evidence lineage. A cheque's actual payee differs from its mailing recipient; the authorized snapshot and actual clearing/debit govern completion. DOC-09/DOC-10 own the facts; DOC-17 owns external evidence. Bank feeds/automatic bank-report or payout APIs are deferred, not claims of availability. |
| Staff and purpose-scoped visibility | Six staff families with Junior/Senior Marketing levels, named multi-role staff and bounded single-authorized-Management grant/revoke follow DOC-22. DOC-15 owns full permitted CS contacts/ID-copy viewing, masked structured ID-number eye reveal/audit and other approved-purpose access; consumer masks and protected data remain. Marketing list exports contain only user ID/email/phone. A second role is not a cross-purpose field grant. |
| Promotion and communication | Preserve published G-C10 routes/claim-time quota/own-company actual discount/one Leg–one Payment. DOC-13 additionally owns the three non-coupon trigger dimensions and four calculation methods; DOC-08 owns all 22 G-C12 conditions, three audience modes and complete frozen-audience dispatch safety. DOC-22 executes the three existing Promotion entries/two shared draft tabs and scoped staff operations. |
| Staff Analytics | DOC-02 Sections 17.1–17.2 own staff metric definitions, adopted rates, grain/period/currency/coverage/denominator and source limitations. DOC-22 owns permitted views. Authorized aggregate/approved deidentified Analytics CSV is permitted under DOC-15/22; named cohort export, CAC and CRM remain deferred. This does not redefine Payer Statistics or create missing source facts. |
| Proof and pending work | DOC-20 preserves original acceptance and maps every new source condition, example and numeric oracle. Exact bank formats/T+ origin, provider reference echo, G-C12 W11/W17/W20/W21/W22/App compatibility and external Analytics data require actual evidence. CF-0035 Section 8 unresolved production choices remain pending. |

The four Engineering guides own reusable architecture, repository placement, coding contracts, collaboration and short pattern examples—not a second functional rulebook. Canonical owners and the domain Handoff carry full functional requirements and acceptance.

## 12. Compliance and Risk Controls

### 12.1 Required MVP Controls

| Control | Requirement |
|---|---|
| Identity/account controls | Payer accounts must have appropriate onboarding and access controls. Institutional programme/KYB and economic-Payee controls remain separate from Consumer User login. |
| Evidence requirement | Bill Tier 1 does not require attached Evidence; Tier 2/3 Bills require owner-approved official Bill Evidence; Rent always requires attached Evidence accepted before Payment. |
| Evidence verification | OCR/autofill, user correction, duplicate/reuse detection, mismatch checks, verification outcomes, official Bill Evidence acceptance and Rent acceptance follow DOC-12. Tier 2 presence and acceptance remain separate gates. |
| Payer authorization | Payer approval is required before payment. |
| Payee verification | Payee details must be verified according to approved operational policy. |
| Risk review | Payments, Evidence, Payees, beneficiaries/agents and destinations may be subject to owner-controlled review or blocking treatment. Label-only disagreement is not a substitute for those checks. |
| Duplicate detection | System should help identify duplicate Bills, Evidence or Payments without treating idempotent Save as a duplicate-record problem. |
| Transaction limits | Apply approved C1/G1/G2 Bill limits and highest-tier precedence under Section 7. DOC-05 owns the initial C1 table and zero-disable meaning; operating configuration detail remains owner-gated and DOC-22 executes only approved configuration. |
| Audit logging | Key actions must be logged. |
| Dispute handling | Payer and payee disputes must be traceable. |
| Restricted use prevention | Wallet, cashout, and unsupported P2P behavior must be blocked. |

---

## 13. Notifications

The MVP should support these basic Payer-facing notifications:

- account registration;
- Evidence received or requiring Payer action;
- payment authorized;
- payment processing;
- payment completed;
- payment failed;
- payout completed, if applicable.
- as the only Payee-facing exception, an optional Payer-initiated one-way notification after a governed Individual determination, where DOC-08 and all applicable owners permit it.

No notification channel is selected by DOC-05. DOC-05 owns only the eligibility boundary; DOC-07 owns approved Copy/disclosure/CTA, DOC-08 owns notification identity/channel/template/preference/delivery, DOC-14 owns risk and abuse controls, DOC-15 owns privacy and retention requirements, DOC-18 owns business-recording and audit-meaning requirements, DOC-19 owns security requirements, DOC-21 owns support/operations, and DOC-22 performs only permitted Admin execution. Contact provenance and lawful-basis or consent treatment remain with their applicable formal owners. DOC-12 supplies any Evidence-derived classification input but does not own notification delivery.

The MVP Notifications route family separates Inbox category, recipient reading state, owning-domain status and owning-domain `Action Required`. The adopted Inbox has no Archive/Restore action or Archived filter; any retained historical archive metadata is non-UI and records/retention remain unchanged. Current Payer route behavior remains with DOC-06B/DOC-08; reading does not change the underlying payment, payout, Evidence, reward, support, privacy or other domain state. The separate Bill/Rent source Archive family is unaffected. Active Request/Linking notification and route behavior is retired from MVP. Retired IDs and prior meanings remain append-only documentation history only; no runtime reader exists or may be inferred.

---

## 14. Data Requirements

The MVP must preserve product-level identity, lineage and provenance for the following record families. DOC-18 owns that business-recording and explainability obligation. Detailed fields, physical IDs, relationships, schemas, machine events, indexes, data-model representation and ledger behavior remain separately authorized future Engineering/Data work; DOC-15 owns privacy classification, masking, approved-purpose access, retention governance and retention requirements.

- Payer account, identity, authentication, security and KYC context;
- authoritative Bill/Rent source identity, Save intent, current or Archived projection, history-only treatment and separate readiness/handling condition;
- Evidence/document lineage, extraction, permitted Payer correction, verification and review outcome;
- institutional programme enrolment, Category association and Directory publication as separate dimensions;
- Bill Payee acquisition method, acquisition Category, acquisition timestamp, relevant lineage reference and acquisition-time stable institution/Directory reference where one already exists;
- Payer-selected Company/Individual type, each material AI-apparent assessment, Payer response and scoped Admin determination without overwriting prior provenance;
- Payable Basis, Payment Obligation, Checkout, Funding Leg, Payment, Payment Application, payout, settlement and reconciliation lineage under their specialist owners;
- destination snapshots and other owner-governed transaction facts;
- optional individual-notification eligibility and delivery lineage without a Request or participant link;
- retired Request/Linking IDs and prior actor/role-at-time, invitation, acceptance, decline and consent meanings in append-only documentation history only; Founder confirmation establishes that no production Request/Payee-role records or runtime lineage exist;
- tokenized card and payment-profile records;
- Bill/Rent reminders where enabled;
- campaign, offer, promotion, entitlement, reward and fulfilment records where enabled;
- current approved dashboard placement and non-retired Payer preference records; former Home shortcut configuration/order/visibility/default/restore records are retained as history only;
- dispute, clarification, support, notification, audit and Admin-review records.

Each material object remains subject to DOC-15 classification, masking, approved-purpose access and retention governance. Material user, system and Admin actions require auditable source lineage. Acquisition provenance and projection state must not become substitute payment eligibility, destination truth, risk clearance or authorization.

DOC-18 currently owns business-recording, explainability, history and lineage obligations for current product objects. Detailed data model, event taxonomy, warehouse, analytics, feature/model metadata, aggregation and technical representation remain separately authorized future work, without transferring DOC-18's assigned future responsibilities. No Request/Payee-role runtime reader or production lineage is implied.

---

## 15. UX Requirements

The MVP should include the following UX surfaces. Detailed route flows, service blueprint steps, and non-payment interaction rules belong in the DOC-06 family. DOC-06B owns `PAYMENT-CHECKOUT` route-level UI/UX, adaptive Workspace presentation, entry, return, and handoff behavior. DOC-09 owns Payment Domain architecture, objects, invariants, and authoritative payment meaning. DOC-05 remains the product requirement and feature index and does not duplicate detailed Checkout UI.

DOC-06 is the parent UX family map. DOC-06A owns core service journeys, DOC-06B owns navigation, route taxonomy, and human-readable route-level UX for global non-Bills routes, DOC-06C owns Bills/rent/tenancy UX, and DOC-06D owns UX requirement/test mapping. Product requirements in DOC-05 should reference stable product destination IDs where useful, use specific child destinations where defined, and avoid duplicating screen-level routing rules.

For split UX topics, use one primary owner. DOC-06A owns core Payer journeys, DOC-06B owns global navigation, Activity/Payment History/Receipt separation and active Request/Linking route retirement, DOC-06C owns Bills/Rent acquisition, visibility, Save and Archive presentation, and DOC-06D owns testability mapping. The current Wave 2 DOC-06 baseline addresses the accepted route retirement and Save/Archive meaning; related owner work remains with the applicable formal owners, and no downstream document may override the product policy in this document.

Stable global destination IDs are mandatory for traceability even where detailed UI remains incomplete. `ENTRANCE-ROOT` is the unauthenticated app root; `AUTH-LOGIN` resolves to `AUTH-LOGIN-FAST` or `AUTH-LOGIN-FULL`; `AUTH-RECOVERY` owns password recovery; and `AUTH-REGISTRATION` owns restricted-account creation. `ACCOUNT-ACTIVATION` completes phone, identity, and payment-passcode requirements through their reusable child flows. Normal successful login proceeds to `HOME-ROOT`, subject to approved contextual deeplink return. PAYPLUS-ACTION-SHEET identifies CardMore; MORE-ROOT is a retired historical identifier only. `NOTIFICATION-ROOT` groups Inbox, Detail, and Settings, with `NOTIFICATION-INBOX` as its default child. `PAYMENT-CHECKOUT` identifies the existing payment checkout flow/screen group; DOC-06B owns its route-level UI/UX, adaptive Workspace presentation, entry, return, and handoff behavior, while DOC-09 owns its Payment Domain architecture and authoritative payment meaning.

Material AUTH handling must separate the operation Outcome from its permitted Resolution Strategy, user-facing Message/CTA, Notification, and persistent status. Capability-aware resolution may continue, restart, redirect, wait, invoke controlled Support, or stop according to the current permitted authentication and recovery context. It must not reveal unproven login methods, create a security bypass, silently authorize a protected action, or imply that every account can be recovered. DOC-06B owns route-level Outcomes and Resolution Strategies; DOC-07 owns presentation; DOC-08 owns notifications; and DOC-18 to DOC-22 own their respective technical, security, testing, operational, and admin details.

CardMore uses one account with unique verified identifiers. Current Full Login uses Phone/Email OTP; a valid eligible session retains its original Login PIN, and known-device versus new-device assurance follows DOC-06B. Google/Apple entry, provider registration and Link/Unlink work/enablement are deferred, not globally retired. Future stable-provider/no-email-merge contracts and the applicable unchanged provider-confirmed email exception remain. Current phone registration retains required data, matching Login PIN, Terms/Privacy and confirmed restricted creation; ordinary contact edits withdraw incompatible proof and uncertain creation checks the original attempt. Optional password/recovery remains separately owned, not password-first OTP entry. Identity, Payment Passcode and all financial gates still apply; DOC-06B owns detailed sequence/callers and DOC-06A the service journey.

The current Wave 2 DOC-06 baseline retires active Request and Payee-user actions in the `PAYPLUS-ACTION-SHEET` and Bills-route surfaces. `PAYPLUS-ACTION-SHEET` retains, in the accepted order and material meaning, `Pay a Bill`, `Pay Rent`, `Add Bill / Rent`, and `Continue Payment`; Request Payment is retired and no replacement action or route is created. That composition, order, material labels and destinations are not open. Exact visual treatment, responsive and accessibility behavior, Copy detail, technical implementation and acceptance evidence remain with their applicable formal owners.

MORE-ROOT remains a retired stable identifier: Home eight-shortcut/More management, reorder/visibility/default/restore and preference requirements no longer apply. Independent destination features and bottom CardMore actions remain; no replacement entry/layout or new Me row is inferred.

For growth UX, `OFFERS-ROOT` owns promotion discovery; its child screens `OFFERS-CARD-LIST`, `OFFERS-PAYPLUS-LIST`, and `OFFERS-PARTNER-LIST` own the respective View More collections; `REWARDS-ROOT` owns issued-reward management through Active and History views; and the `REFERRAL-ROOT`, `REFERRAL-REWARDS-LIST`, `REFERRAL-ENTITLEMENT-DETAIL`, and `REFERRAL-REWARD-CLAIM` route family owns referral sharing, attributed-referee qualification progress, and role-sensitive referrer/referee reward claiming. `REWARD-DETAIL` owns full reward information and terms but is not a second checkout route; checkout reward selection remains in DOC-09 after card/profile selection. The Referral Rewards list uses `Available to Claim` and `History` route-local tabs; claimed reward use remains in canonical Rewards. One offer may belong to multiple discovery collections, while unintended repeated display of the same Offer ID is suppressed on `OFFERS-ROOT`. Direct checkout discounts are not issued rewards. Referral campaigns may appear in Offers, but referral actions remain in the Referral route; an issued referral reward uses the canonical `REWARD-DETAIL`. Detailed commercial, qualification, entitlement, lifecycle, fulfilment, and calculation logic remains owned by DOC-13.

Active Request and BILLS-LINKING routes, creation, delivery, reminders, acceptance, reciprocal visibility and Payee-user behavior are retired from MVP by the current DOC-06 Founder Working Baseline. Only append-only documentation history and retired stable IDs remain as non-active evidence. No runtime historical reader, adapter, fallback or replacement route is required because no production legacy Request/Payee-role runtime existed.

For Bills/Rent UX, the current Wave 2 DOC-06 baseline preserves the Category-before-acquisition sequence for Bills, the separate Rent journey, the same authoritative identity across Save/no-Save/post-payment Save, the absence of a Bills/Rent UI entry for history-only sources, ordinary Archive after Save, and the prohibition on a later Save-from-Activity route. Exact screens, route IDs, Copy and interaction mechanics remain with the applicable DOC-06, DOC-07 and other formal owners.

For account-control UX, `ME-ROOT` is a permanent MVP bottom-navigation route for Payers. It provides masked Account Information, account/security/privacy child-route entry and owner-governed feature handoffs. Existing Payee-user and Receiving Info product treatment is retired in the current DOC-06 Founder Working Baseline; destination and payout data remain specialist-owned and do not create a Consumer Payee role.

DOC-06B retains `ACCOUNT-PROFILE`, shared `PHONE-VERIFICATION` / `IDENTITY-VERIFICATION`, `ACCOUNT-SECURITY`, `PAYMENT-PASSCODE-SETTINGS` and `PRIVACY-DATA-CONTROLS`. Current controls retain nickname/User ID, separately governed phone replacement and double-new-email/reauthentication/new-email-OTP/confirmed update, password and Payment Passcode purposes, biometrics/trusted devices, privacy choices/requests and account closure. Customer Update Identity and user-selectable routine Two-Step entry are cancelled; historical identity labels/decisions, owner-permitted staff reset/dual control and mandatory assurance remain, with no direct Verified assignment or voluntary re-verification. First-time verification needs no nonexistent passcode. Current Splash is static, not an animation gate. Account original-operation recovery and privacy Payer/staff supplement/correction/local-Copy journeys follow DOC-06A/DOC-06B with DOC-15/DOC-22 purpose/execution and DOC-06D acceptance; this summary does not duplicate their rules or claim implementation/native readiness.

Sensitive information remains masked by default. Prominent reveal of approved masked sensitive values, and material changes to existing identity, contact, security or credential data, require payment passcode or approved reauthentication under DOC-15 and the reviewed DOC-19 security controls. This material-change rule does not create a passcode prerequisite for first-time identity verification during Account Activation. Ordinary permitted evidence, invoice, receipt, statement, and payment-proof viewing/downloading does not require an extra prompt solely for opening or downloading the document. `ACTIVITY-ROOT` remains the Payer's account-level financial activity route. Bills/Rent source projections and Payment Activity/History/Receipt remain distinct. The current DOC-06 Founder Working Baseline retires Consumer Receiving Info and mixed-role Archive treatment; `ARCHIVED-ROOT` and Bills/Rent Archive presentation remain owned by the DOC-06 family.

Save records Payer persistence, visibility and reuse intent for one authoritative Bill/Rent source. A Saved/current source may remain in the current list while Under Review, Action Required or Ready; those are handling/readiness conditions, not projections. Archive moves a previously Saved/current source into the governed Archived projection, and Archived sources do not appear in the active/current list. Save and Archive must not erase or rewrite the source, Evidence, completed financial history, destination/payment snapshots, payout, reconciliation or audit lineage. No separate Unsave action or later Save-from-Activity route is introduced. Exact labels, Restore, replaced-Evidence/prior-version presentation, eligibility, revalidation, route and UI behavior remain downstream DOC-06 family and DOC-18 work.

### Payer

- enter through `ENTRANCE-ROOT` and use the `AUTH-LOGIN` family or `AUTH-REGISTRATION`;
- create a restricted account only after required phone/email verification, matching Login PIN and accepted Terms/Privacy; complete identity and Payment Passcode requirements before financially restricted actions through the applicable shared callers;
- complete new-device 2FA and dormant-login reauthentication where required;
- confirm core account, payment profile, or credential changes using password, payment passcode, 2FA, or approved confirmation method;
- dashboard through `HOME-ROOT`;
- logged-in `HOME-ROOT` baseline with `Home`, `Bills`, `CardMore`, `Offers`, and `Me` navigation where enabled by DOC-06B;
- CardMore center action entry point opening `PAYPLUS-ACTION-SHEET` where enabled by DOC-06B;
- Home eight-shortcut grid/More management retired by 4B without replacement; independent bottom/service/notification/Offer behavior remains;
- existing Payment Profile access through Me, Checkout and other already permitted contexts, without the retired Home Cards shortcut;
- no active Home shortcut order/visibility/default/restore or More-management requirement; preserve historical preferences and independent services;
- permanent `ME-ROOT` access with fixed account-control sections, masked Account Information, security/privacy entry, established-route handoffs, preferences, support, About/Terms, and a bottom Log Out button;
- Greeting, Important Notice, Home Hot Offer, Upcoming Bills / Rent, Recent Activity, section-level resilience, accessibility, and presentation-governance dashboard baselines where enabled by DOC-06B; source-owned notification, obligation, outcome, Offer, privacy, and Admin meanings remain with their applicable formal owners;
- source-bound Bill reminder preferences through the shared inline detail/result controls in DOC-06C; separate Rent reminders retain their permitted `BILLS-REMINDER-LIST` / `BILLS-REMINDER-DETAIL` consumers, defaults, custom overrides and non-destructive disable/deactivation, with notification ownership unchanged;
- create payment;
- review evidence;
- review and correct autofilled evidence fields where applicable;
- authorize payment;
- enter payment passcode before proceeding with payment authorization;
- continue an eligible incomplete Checkout through the retained DOC-06B `INSTRUCTIONS-ROOT` / `INSTRUCTIONS-DETAIL` contexts under DOC-09; these routes do not create or manage deliberate pay-later arrangements;
- review updated amount, promotion, fee, card eligibility, destination, or timing changes when returning to an incomplete Checkout Workspace;
- view confirmed funded value and the remaining Checkout Target or obligation Outstanding Amount where applicable, without treating them as the same value;
- review the automatically selected highest-user-value payment-method-sensitive Card Offer and separately select an eligible checkout coupon/voucher/discount; the applicable payment, promotion, fee, benefit, quote, and review facts must be presented within the Checkout Workspace and reviewed before the applicable authorization. Their presentation may be adaptively combined or separated and is not required to use one fixed screen or step;
- discover approved promotions through DOC-06B `OFFERS-ROOT` and review conditions through `OFFER-DETAIL`;
- manage issued coupons, vouchers, external-partner instruments, miles entitlements, or other supported rewards through `REWARDS-ROOT` and `REWARD-DETAIL`; external vouchers and miles are launch-supported reward types, while each actual provider method remains subject to operational and integration readiness;
- share a reusable referral link/code, view attributed-referee qualification progress, and claim the user's corresponding referrer or referee rewards through the Referral route family where enabled; referral sharing alone does not identify a recipient or create an invitation status;
- manage tokenized cards, set a default card for single-card checkout, and manage saved split-card payment profiles where enabled;
- view payment status;
- view receipts/history.

### Economic Payee

The Payee is the economic recipient and has no MVP Consumer login, dashboard, route, Request, linking, receipt-history or reciprocal-visibility entitlement. An institution may participate in the bounded Institutional Payee Programme without becoming a Consumer User. Payout destination, masking, verification, notification and support behavior remains with its specialist owner.

### Admin / Operations Handoff

The UX may expose only owner-permitted Admin execution surfaces. DOC-22 may execute only specifically owner-permitted operations and controlled overrides; it does not independently create route, queue, permission or configuration mechanics. Each applicable specialist owner supplies the governing policy, outcome and permitted actions. DOC-15 governs approved-purpose access and masking, DOC-18 owns business audit-meaning/lineage obligations, and DOC-21 owns support and operational escalation without retrieval authority. This section does not grant generic account, Evidence, Payment, payout, refund, dispute, risk, source, data or audit access and does not define an Admin disposition.

Institutional programme execution, scoped Company/Individual review, Home/feature configuration, Evidence/payment/payout/risk/refund/support handoffs and promotion operations may appear only where their formal owners have authorized the capability and context. Detailed Admin UI, exact actions, queues, permissions and implementation remain outside DOC-05.

---

## 16. MVP Business Requirements

The MVP should support:

- configurable service fee model;
- configurable promotion engine rules where enabled;
- fee display before payer authorization;
- promotion quote, discount, coupon, voucher, reward, and final total display before payer authorization where applicable;
- dashboard placements and carousel display rules where enabled, with DOC-22 limited to permitted configuration execution;
- DOC-06C/DOC-08 and applicable owner-approved bill/rent reminder defaults, reminder eligibility and feature gating where enabled, with DOC-22 limited to permitted configuration execution;
- retained historic Home shortcut preferences only, without active management;
- transaction-level revenue tracking;
- payment status reporting;
- governed product, risk, evidence, payment, promotion, support, and operations analytics where enabled;
- retained incomplete Checkout continuation, Close/Expiry and confirmed funding history reporting under DOC-09;
- incomplete Checkout Workspace, Funding Leg, confirmed Payment, Payment Application, Effective Coverage, Outstanding Amount, and downstream payout reporting without collapsing them into one status family;
- user-level activity history, with Bill/Rent-specific activity governed by DOC-06C, data/event/audit representation governed by DOC-18, and DOC-22 limited to permitted Admin execution and access;
- operational review workflows;
- support and dispute handling;
- partner/payment processor compatibility.

Final pricing, fee model, and partner economics should be governed by DOC-02 and later commercial decisions.

---

## 17. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Security | Protect user, payment, and evidence data. |
| Privacy | Apply DOC-15 data classification, role-based display controls, masking, retention, and approved-purpose access. |
| Data governance | Material data should support classification, lineage, auditability, consent/preference state, approved purpose, partner-sharing status, and future model-use eligibility metadata where applicable. |
| Reliability | Payment, source-projection and owner-governed readiness facts must remain consistent without collapsing them into one status. |
| Auditability | Key user, admin, payment, and evidence actions must be logged. |
| Scalability | Architecture should support future automation and additional payment categories. |
| AI readiness | Architecture should support future approved AI/model improvement through governed data capture, model input controls, explainability, monitoring, and human-review boundaries. |
| Availability | MVP should be available enough for controlled beta operations. |
| Maintainability | Product should use clear object models and status transitions. |
| Compliance readiness | System should support review, evidence, audit, and reporting needs. |

---

## 18. Prohibited Product Behavior

CardMore must not:

- operate as a wallet;
- provide user stored balances;
- allow cash withdrawal;
- allow payer self-cashout;
- allow unsupported arbitrary P2P transfers;
- allow arbitrary company payment or an open Payee marketplace;
- allow `Provide Payee myself` to bypass the selected supported controlled Bill Category;
- treat Directory enrolment, association, publication or selection as Evidence truth, destination authorization, eligibility, risk clearance, readiness or Payer authorization;
- collapse institutional enrolment, Category association, Directory publication, acquisition source or transaction controls into an `Approved Payee` state;
- process payments without payer authorization;
- process a Tier 2/3 Bill without required owner-approved official Bill Evidence, or execute Rent Payment without required accepted applicable attached tenancy proof (this is not a ban on setup, Save or later supplement);
- treat a Company/Individual label, Payer response or scoped Admin determination as global Payee truth;
- turn individual notification into Request, Linking, acceptance, invitation, consent proof or authorization;
- treat Directory unpublication alone as saved-record invalidation or substantive suspension;
- make Save create or clone a source, copy Payment history, establish readiness or standing authorization;
- expose a history-only Bill/Rent through Bills/Rent UI or create a later Save-from-Activity route;
- erase financial, Evidence, Payout, reconciliation or audit history through Save, no-Save or Archive;
- preserve active Request/BILLS-LINKING as a disabled dormant runtime product;
- hide material payment information from payer before authorization;
- create untraceable payment records;
- bypass applicable owner-controlled review, sanctions, fraud, anti-cashout or other risk controls;
- represent funds as deposits or bank account balances.

---

## 19. MVP Acceptance Criteria

The Wave 1 product-policy baseline is acceptable when:

1. Consumer Users are Payers only, while a Payee is an individual or institution/company economic recipient that need not be a CardMore User.
2. The MVP starts with the twelve Categories in §3.1.1 and maintains the effective offered catalogue separately from Rent. For new or edited display-name content, test complete three-language publication, refusal when a language is missing, preservation of staff-edited Simplified Chinese, and effective-language display without a per-Category App translation table. Separately verify an authorized retirement-only action on a legacy single-language Category without forcing translation or backfill of unchanged names. After rename or retirement, an old Bill retains its Category ID, bound version and original name; cross-language display uses only confirmed variants of that bound version. A missing historical translation stays owner-backed Open or follows specifically evidenced original handling, not the latest name, invented translation or global fallback. Adding an offering and publishing its authorized display names do not settle Category-specific eligibility, formal Directory contents, Evidence/Declaration details, other user labels or formal Copy outside that scope. Declaration, C1 and other Payment controls remain unchanged.
3. Category-scoped Directory and `Provide Payee myself` are the only Bill Payee-acquisition methods and both remain governed by the already selected supported Category.
4. Rent remains a separate tenancy/relationship journey and does not use the controlled-Bill Directory.
5. DOC-05 owns bounded Institutional Payee Programme and Directory policy; DOC-12 owns Category, Evidence, OCR/extraction, Evidence verification and Evidence-to-Payee matching; DOC-09 owns Payment Obligation, Checkout, payer authorization and Payment invariants; DOC-10 owns destination readiness, Payout and reconciliation; DOC-14 owns applicable sanctions, fraud and anti-cashout controls; DOC-15 owns privacy and retention governance; and DOC-22 owns only the permitted Admin execution under those owners.
6. Institutional enrolment, Category association, Directory publication, acquisition source, Evidence/Payee match, destination readiness, risk disposition, Payment Obligation readiness and authorization remain separate.
7. Directory meaning is limited to Category-scoped discovery and bounded higher pre-trust; no composite `Approved Payee` truth exists.
8. Self-provided Company/Individual choice precedes Evidence; AI-apparent type, Payer response and scoped Admin determination remain non-overwriting provenance; Reviewed and Resolved remain separate, and the scoped determination does not create global Payee truth, enrolment, permanent eligibility or destination approval.
9. Label-only disagreement is separated from concrete Evidence, intended-Payee, destination, beneficiary/agent, Category, sanctions, fraud, anti-cashout, payout, readiness and authorization defects; label-only review may be asynchronous and need not create a user-facing payment-review status, and payment may proceed only when every applicable concrete owner-controlled gate passes.
10. Company/institutional Payees receive no MVP notification; only a governed Individual determination enables the optional Payer-initiated one-way individual notification, and Payer selection or AI-apparent type alone is insufficient. Lawful-purpose, data-minimization, wrong-recipient, abuse/rate-limit, suppression/opt-out, security, delivery-record, retention and support obligations remain with their formal owners.
11. Directory unpublication changes only new discovery, while substantive owner-controlled restrictions remain independently effective across both acquisition methods.
12. ID establishment consumes an owner-governed source-preservation eligibility outcome, using Evidence inputs only where applicable; one authoritative Bill/Rent source identity exists before Save/reuse materialization, Payable Basis or Payment Obligation materialization, or a Payment-facing handoff requires stable identity, without defining technical thresholds or minimum fields here.
13. Deliberate confirmed Save gives the same ID Saved/current persistence, visibility and reuse intent without Payment. Immediate pay-now confirms a separate DOC-09 Payment identity and shows Payment Result; an existing Saved/current projection is retained without duplicate Save. Unknown Save Retry reconciles the same effect, and Skip/exit never asserts cancellation or a projection result.
14. A known declined Save after confirmed Payment may receive same-ID history-only treatment without a Bills/Rent UI entry. Unknown, skipped or dismissed Save is not automatically history-only and cannot negate confirmed Save. Permitted confirmed-result artifact access may precede optional Save only under independent current access/identity/eligibility; it grants no general list access or Save-from-Activity right. Pre-Payment/incomplete-Setup abandonment remains distinct.
15. One Bill/Rent may support multiple obligations, Checkouts and Payments, and no Payment is source-less or supported by Payment ID alone.
16. Directory acquisition provenance remains bounded historical lineage for audit/troubleshooting only; it is not used as live eligibility, pricing, promotion, profitability, margin allocation, general commercial reporting or commercial-ledger authority and is never a live dependency for source identity, visibility, usability or future eligibility.
17. Bill date and amount are not reusable. Test the separate Rent setup, renewal, monthly comparison, immutable fields, receiving instruction, due day and combined-change treatments in §7.8; retain fresh checks and Payer authorization for each Payment.
18. Active Request and BILLS-LINKING behavior is retired without a dormant runtime. Append-only documentation history and retired stable IDs remain non-active evidence; no production historical Request/Payee-role data, runtime reader, adapter or fallback exists or is required.
19. No exact route, UI, Copy, schema, API, event, permission, SLA, legal conclusion, commercial term, prototype or implementation mechanism is defined by Wave 1; indefinite retention remains the Founder-approved product and governance direction, subject to DOC-15 and Legal/Privacy confirmation of lawful scope, required exceptions, restricted data classes and prohibited sensitive-data boundaries. That qualification does not authorize erasure or rewriting of immutable Payment, Payment Application, Payout, Refund, case, reconciliation, audit, Save or Archive lineage.
20. Wallet, open marketplace, arbitrary recipient payment, P2P, remittance and cashout behavior remain prohibited.
21. DOC-05 grants no generic Admin access, queue, action, disposition or override authority. Every Admin handoff consumes applicable specialist-owner policy and outcomes; DOC-22 owns only permitted execution, with approved-purpose access, masking, audit and support retained by DOC-15, DOC-18 and DOC-21 as applicable.
22. Bill C1/G1/G2, highest-tier precedence and Tier 1/2/3 gates conform to Section 7 without redefining DOC-09 Payment records or tying G1 to a technical event.
23. G1 uses the same receiving account/authoritative payout destination as its deliberate policy key and does not redefine economic-Payee identity.
24. G2 uses the verified Payer's Hong Kong calendar-month confirmed obligation-funded Bill value, excludes payer fees, preserves original-month usage after Refund/reversal and permits only confirmed duplicate/error correction to restore capacity.
25. Tier 2 requires qualifying official Bill Evidence presence before Payment and normally acceptance before Payout; only DOC-10's separately authorized Evidence-hold exception may release that specified hold without changing acceptance. Tier 3 requires accepted Evidence and per-transaction authorized human approval before executable Payment progression; AI preliminary assessment and permanent whitelisting do not satisfy it.
26. Potential official Bill Evidence examples are not automatically accepted, and communication-originated material cannot satisfy, substitute for or contribute to Tier 2/3 mandatory Evidence.
27. Add/Save applies Declaration and independent source/Save requirements without C1/G1/G2 evaluation, limit-based denial or payment-value/count reservation, including below/equal/above C1, C1=0 and would-be G1/G2 excess. At Pay, enabled C1 strictly compares selected principal/allowed prepayment aggregate, not fees, card charge or individual Funding Legs; G2 adds only proposed principal not already counted in confirmed monthly usage. Initial C1 remains HKD5,000 for each of the initial twelve Categories, equality does not trigger, and zero disables only C1. Current Pay re-evaluates all limits, retains all reasons, uses only the highest Tier and counts one G1 progression for prepayment. Historical Save rejections retain their then-effective basis; independent Save failure/unknown handling is not erased or converted into an arbitrary Pay fallback.
28. Unchanged declared facts require no new Declaration; limit re-evaluation alone is not a trigger; user changes use owner-defined materiality and proportionate reconfirmation.
29. Saved/current and Saved/Archived are distinct projections; Under Review, Action Required and Ready are handling/readiness conditions; Archived sources are excluded from the current list.
30. Rent remains outside C1/G1/G2 and the Bill tiers, always requires attached Evidence accepted before Payment, and cannot use a Declaration to replace or defer that requirement.

---

## 20. Open Questions

| ID | Question | Owner | Status |
|---|---|---|---|
| OQ-05-001 | What specific payment processor or PSP will be used? | Product / Payments | Open |
| OQ-05-002 | What final KYC/KYB provider, check depth, sanctions screening, exception process, and risk-tier rules apply to the baseline onboarding model? | Compliance / Legal | Open |
| OQ-05-003 | Which Category-by-Category official current/historical Bill Evidence types and operating criteria instantiate the approved DOC-12 acceptance framework, and which separate attached-Evidence criteria govern Rent? Communication-originated material remains excluded from mandatory Tier 2/3 Bill Evidence. The Rent-only new receiving-instruction purpose in DOC-12 §5.2.2 is separate. | DOC-12 / Product / Compliance / Risk | Open later owner/configuration input; blocks affected-path enablement/acceptance until supplied |
| OQ-05-004 | Which rent and tenancy controls are required before initial launch enablement? | Product / Risk | Open |
| OQ-05-005 | Initial C1 values, per-Category backend configurability and 0-disable meaning are settled in Section 7.2. Which remaining permitted adjustments, configuration representation and operating change details implement that policy under designated product/risk authority? DOC-12 binds C1, DOC-09 consumes it and DOC-22 executes only approved configuration. | Product / Risk / Compliance | Partially decided; remaining inputs block only affected configuration, acceptance and enablement |
| OQ-05-006 | Which authorized operating role, approval workflow and segregation controls implement mandatory Tier 3 approval, and what bounded DOC-22 execution is permitted? | Product / Risk / Compliance / Security / Payments / Operations | Open later operating/security input; the normative approval gate remains unchanged, and Tier 3 enablement/implementation is blocked until supplied |
| OQ-05-007 | What exact percentage service fee, payer/payee fee allocation, subsidy, coupon, promotion, discount, refund, and reversal treatment will be used? | Business / Product | Open |
| OQ-05-008 | Which operating bank setup will be used for FPS, cheque, and EPS payouts? | Payments / Operations | Open |
| OQ-05-009 | Which lawful-scope assessment, required exceptions, restricted data classes, prohibited sensitive-data boundaries, approved-purpose access, masking, legal-hold and correction/request controls apply while indefinite retention remains the Founder-approved product and governance direction? | Legal / Privacy / Compliance | Open |
| OQ-05-010 | What dispute process applies after payment completion? | Operations / Legal | Open |
| OQ-05-011 | What appropriate or special MCC and transaction classification will the selected acquirer confirm for CardMore? | Payments / Legal | Open |
| OQ-05-012 | What maximum number of credit cards per payment/profile should be allowed at launch? | Product / Payments | Answered: 6 |
| OQ-05-013 | Which OCR/document AI provider, confidence thresholds and Category-specific OCR capabilities should apply to the accepted launch inventory and separate Rent journey? | DOC-12 / Engineering / Risk | Open; the initial twelve-category inventory is settled |
| OQ-05-014 | Which extracted fields are displayable, masked, or restricted by role and evidence category? | Product / Privacy / Security | Open |
| OQ-05-015 | Prior More styling/Undo/management scope retired by 4B. Stable ID/history retained; no replacement layout decided. | Product / Design / Operations | Retired |
| OQ-05-016 | Retired under the Payer-only target: the former five-action visual/composition question no longer governs. Residual exact visual, responsive and accessibility treatment for the confirmed four-action baseline is tracked by DOC-06B without reopening composition, order, material meaning or destinations. | Product / Design / Payments | Retired/superseded; any replacement-composition question requires handling under the canonical CardMore Documentation Development Workflow and a DOC-06-owned ID |
| OQ-05-017 | What remaining implementation detail and evidence are required for the decided Admin controls supporting Home Hot Offer publication and other approved Home configuration? DOC-06B owns Home presentation; source owners retain canonical business truth; DOC-22 owns Admin publication and configuration controls; technical mechanics and later detailed evidence remain with their formal owners. | Product / Growth / Operations | Partially open; presentation-governance and ownership boundaries decided |
| OQ-05-018 | Which MVP events and data objects must be captured for product analytics, risk analytics, commercial reporting, and future approved AI/model improvement? | Product / Data / Engineering | Open |
| OQ-05-019 | What user consent and preference categories are required for personalization, partner offers, marketing communication, and model improvement? | Product / Privacy / Legal | Open |
| OQ-05-020 | Which data classes, fields, and derived features are prohibited from marketing models, partner reports, or external activation? | Product / Privacy / Risk | Open |
| OQ-05-021 | What final Payment Profile card metadata display and tokenization return UX should apply at launch? Route label is `Payment Profile`; payment/profile card-count cap is 6. | Product / Payments / Security | Partially open |
| OQ-05-022 | What owner-approved operating tests and presentation implement the accepted Declaration materiality and proportionate reconfirmation framework when a user changes Category, purpose, amount or Payee/receiving details? Limit re-evaluation alone is not a trigger. | Product / Legal / Compliance / Privacy / Payments | Open later product/content/acceptance input; any future answer must preserve or be reconciled through the approved framework |

Legal, Compliance, PSP/acquirer, card-network, Finance, Privacy, Security and Operations confirmations remain explicit affected-path dependencies. They must be resolved before the affected path's enablement, implementation, acceptance, production readiness or launch. A professional conflict that changes product meaning or makes the model impossible must be handled under the canonical CardMore Documentation Development Workflow.

The accepted launch Category inventory is not an Open Question. Category-specific eligibility, Evidence criteria, Directory contents, detailed labels and Copy remain assigned to DOC-05, DOC-12, DOC-06C and DOC-07 respectively.

---

## 21. Dependencies

| Dependency | Purpose |
|---|---|
| DOC-00 | Documentation governance and source-of-truth rules |
| DOC-01 | Product overview and positioning |
| DOC-02 | Business model and monetization |
| DOC-03 | Regulatory assessment |
| DOC-04 | Compliance control framework |
| DOC-06 | Parent user journey, UX flow, and service blueprint family map |
| DOC-06A | Core user journeys and service blueprint |
| DOC-06B | Navigation, IA, route taxonomy, dashboard, CardMore, global non-Bills route-level UX, and route completion status |
| DOC-06C | Bills, Rent, tenancy, controlled acquisition, source visibility, Save, Archive, reminder and Evidence-entry UX |
| DOC-06D | UX requirements, acceptance criteria, and test-readiness mapping |
| DOC-07 | User-facing disclosure, authorization, evidence, privacy, and policy wording |
| DOC-08 | Notifications, receipts, communication triggers, and delivery logging |
| DOC-09 | Payment Domain architecture, including payable basis, projection, obligations, checkout and its retained continuation, funding execution, payer authorization boundaries, confirmed Payments and Payment Applications |
| DOC-10 | Payout, payout readiness, payout destination, batching, and reconciliation |
| DOC-11 | Refund, cancellation, reversal, dispute, and chargeback handling |
| DOC-12 | Bill category, document AI/OCR, evidence verification, duplicate detection, and Evidence-to-Payee matching |
| DOC-14 | AML, anti-cashout, fake evidence, duplicate evidence, collusion, and risk controls |
| DOC-15 | Privacy, data protection, masking, retention, lawful data use, consent, personalization, model-improvement, and partner-sharing boundaries |
| DOC-17 | Third-party APIs including OCR/document AI, PSP, bank, provider, analytics, campaign, and partner-reporting integrations where approved |
| DOC-18 | Reviewed business recording, explainability, material-fact history, historical action basis, lineage, audit meaning, reporting obligations, and owner handoffs; exact data model, fields, machine states, events, ledger representation, persistence, marts, and implementation remain future separately authorized work |
| DOC-19 | Authentication, protected-value, access-enforcement, secure-boundary, telemetry and verification-handoff controls, including only the expressly adopted selections and conditions in DOC-19 Section 5.1; unselected mechanisms remain open. Payer authorization remains with DOC-09, privacy/pseudonymization with DOC-15, provider mechanics with DOC-17, DOC-18 supplies business-recording inputs, and exact technical representation remains separately gated |
| DOC-20 | Mandatory Wave 5 detailed testing, UAT and release-readiness evidence; this document defines human Acceptance Criteria only |
| DOC-21 | Monitoring, incidents, support escalation, and operations runbooks |
| DOC-22 | Permitted Admin dashboard execution, queues, permissions, controlled overrides and configuration under the applicable product and specialist owners |

### 21.1 Owner-backed Deferrals and Mandatory Later-Wave Handoffs

| Deferred matter | Primary owner | Affected handoffs | Owner dependency | Effect when missing |
|---|---|---|---|---|
| C1 permitted adjustments and operating configuration detail | Designated product/risk owner, with DOC-12/DOC-09/DOC-22 handoffs | DOC-05/12/14/09/06C | Initial values and zero-disable meaning are settled in Section 7.2; remaining technical/operating inputs remain open | Blocks only affected configuration, acceptance and enablement until supplied |
| Official Bill Evidence Category lists and operating criteria | DOC-12, within DOC-05 product boundary | DOC-06C UX; DOC-07 Copy; DOC-09/10 gates | Owner-defined configuration and enablement | Exact lists block affected-path enablement and acceptance until supplied |
| Tier 3 operating role, workflow and segregation controls | Designated Product/Risk/Compliance/Security owners | DOC-14/09/10/22 | Owner-defined operating/security detail | The normative approval gate remains unchanged; blocks Tier 3 enablement and implementation until supplied |
| Category-specific eligibility, other Evidence criteria and Directory contents | DOC-12, within DOC-05 Programme boundary | DOC-06C UX after owner rules; DOC-07 Copy | Category owner definition | Explicit material owner gaps block the affected handoff |
| Exact visual, Copy, motion, accessibility and responsive treatment | DOC-06B/DOC-06C presentation | DOC-07 approved Copy; DOC-20 acceptance evidence | Presentation and acceptance owner detail | Blocks the affected presentation and acceptance work until supplied |
| ID persistence threshold, schema, events and technical lifecycle | DOC-12 source/Evidence outcome; DOC-09 payment lifecycle; DOC-15 retention governance; future separately authorized Engineering/Data representation using DOC-18's reviewed business inputs | DOC-06 consumes outcomes only | Technical-owner detail under a separate authority | Blocks affected technical representation and implementation until supplied |
| Notification channel, provider, legal/contact, suppression, delivery and support mechanics | DOC-08 delivery, with DOC-05 eligibility boundary | DOC-07/14/15/18/19/21/22 | Notification and professional owner detail | Blocks affected notification delivery and support operation until supplied |
| Exact Archive eligibility, Restore, prior-version, Evidence-version and replacement-source presentation | DOC-06B/DOC-06C presentation under DOC-05 same-source policy | DOC-10/11/12/15/18 owner blockers and representation | Presentation and owner-rule detail | Blocks the affected presentation or owner-controlled operation until supplied |
| Route Register, status-display matrix, requirements traceability, open-question register and governed diagrams | Each artifact owner | All affected formal owners | Artifact-owner maintenance | Requires later authorized artifact-owner work |
| Detailed testing, UAT, operations and support evidence | DOC-20 and DOC-21 | Owning human and specialist requirements | Testing and operational owner detail | Blocks affected acceptance, operational readiness and support evidence until supplied |

---

## 22. Decision Summary

| Decision | Status |
|---|---|
| CardMore MVP is a controlled Bill and Evidence-backed Rent Payment App; Consumer Users are Payers only. Bills use the approved tier policy, while Rent retains mandatory accepted attached Evidence before Payment. | Founder-approved |
| A Payee is an individual or institution/company economic recipient and need not be a CardMore User. | Founder-approved |
| MVP starts with the twelve controlled Bill Categories in §3.1.1; authorized changes to the effective catalogue and the separate Rent journey retain their independent qualification gates. | Founder-confirmed initial inventory and product boundary |
| Category-scoped Directory and `Provide Payee myself` are the two Bill acquisition methods; both remain governed by the already selected Category. | Founder-approved |
| Rent remains a separate tenancy/relationship journey and does not use the controlled-Bill Directory. | Founder-approved |
| DOC-05 is the bounded primary human product-policy owner for the Institutional Payee Programme, Directory and related Payer-only meanings, with specialist handoffs and the stated future-owner threshold. | Founder-approved |
| Programme enrolment, Category association, Directory publication, acquisition source and transaction-control dimensions remain separate; no composite `Approved Payee` state exists. | Founder-approved |
| Company/Individual selection, AI-apparent assessment, Payer response and scoped Admin determination preserve non-overwriting provenance; `Reviewed` and `Resolved` remain separate; label-only review may be asynchronous, non-user-facing and nonblocking when every concrete owner-controlled gate passes. | Founder-approved |
| DOC-05 defines bounded product-policy handoffs but no generic Admin access, queue, action, disposition or override; specialist owners retain policy/outcome authority and DOC-22 owns permitted execution only. | Founder-approved ownership boundary |
| Company/institutional Payees receive no MVP notification; a governed individual may receive an optional Payer-initiated one-way notification without Request/Linking semantics. | Founder-approved |
| Directory unpublication changes discovery only and remains separate from substantive owner-controlled restrictions. | Founder-approved |
| One authoritative Bill/Rent source preserves actual Save intent and distinct Saved/current, Saved/Archived, known history-only and established-but-unprojected treatment; unknown Save/Skip does not fabricate projection truth and permitted confirmed-result artifacts have the Section 10.1 narrow exception. Under Review, Action Required and Ready are conditions within current presentation; Archived sources are excluded from the current list. | Founder-approved |
| No later Save-from-Activity route or separate Unsave action is accepted; ordinary Archive applies after Save. | Founder-approved |
| Directory acquisition provenance is bounded historical lineage and is not a live identity or eligibility dependency. | Founder-approved |
| Bill date and amount are not reusable. Rent-specific setup and reuse, including confirmed same-tenancy renewal and the verified-monthly-rent comparison, follow §7.8; prior blanket expiry/material-change treatment is superseded only to that extent. Each Payment retains fresh checks and authorization. | Founder-approved |
| Active Request and BILLS-LINKING behavior is retired; only append-only documentation history and retired stable IDs remain non-active evidence because no production legacy runtime or deep-link data exists. | Founder-approved clarification |
| Every Payment remains tied to an eligible controlled Bill or Rent context. Bill Tier 1 may omit attached Evidence only under the approved tier policy; Tier 2/3 Bills and all Rent retain their required Evidence gates. | Founder-approved |
| Bill C1/G1/G2, highest-tier precedence, Tier gates, Declaration, Add/Pay, prepayment and immutable financial boundaries follow Section 7. | Founder-approved |
| G1 is a product-semantic receiving-account/authoritative-payout-destination progression limit and is not economic-Payee identity or a selected technical event. | Founder-approved |
| The Founder-updated Tier 2/3 Evidence direction permits owner-approved formal bills, fee notices, school payment notices, statements, invoices and formal historical receipts within the DOC-12 framework; examples do not create acceptance, communication material is excluded, and Rent remains separate. | Founder-approved correction input / DOC-12 owner framework |
| C1 initial values and zero-disable meaning are settled in Section 7.2; remaining operating details, official Bill Evidence Category lists, Tier 3 operating controls and Declaration implementation detail remain visible owner dependencies and cannot be delegated to DOC-22. | Founder-approved correction / Open later inputs |
| OCR/document AI-assisted evidence capture, autofill, user correction, duplicate detection, and verification routing are required capabilities where enabled. | Confirmed |
| Payer must authorize payment before funds movement. | Confirmed |
| Every Payment is source-linked and freshly Payer-authorized under DOC-09; payout and destination remain under DOC-10. | Confirmed / specialist-owned |
| Wallet, cashout, and unsupported P2P are prohibited. | Confirmed |
| Major functions and modules must be independently disableable. | Confirmed |
| Future docs should use concise product-spec structure. | Confirmed |
| Promotion engine capabilities are framework scope but launch-gated by DOC-13 rules and admin configuration. | Confirmed |
| AUTH routes use capability-aware Outcome-to-Resolution handling; the R1 OTP/registration/Login PIN and direct identity-return amendments replace only their named prior meanings, preserving recovery, uniqueness, assurance and financial gates. | Founder-approved R1 UX / retained control boundaries |
| `ENTRANCE-ROOT`, the `AUTH-LOGIN` family, `AUTH-RECOVERY`, `AUTH-REGISTRATION`, and `ACCOUNT-ACTIVATION` are required product destinations. Normal successful authentication enters `HOME-ROOT`; approved contextual deeplinks may resume their intended destination. | Working Baseline / Behavior Defined |
| One account retains unique verified identifiers and explicitly enabled methods with no email-based merging. Full Phone/Email OTP and provider login, verified-phone/provider registration, mandatory Login PIN before Terms/confirmed creation, direct Done/Home identity callers and separately gated financial actions follow DOC-06B; optional password/recovery controls are not mandatory password-first entry. | Founder-approved R1 UX / owner-integrated |
| The current DOC-06 baseline implements the Founder-approved `PAYPLUS-ACTION-SHEET` composition: the retained four actions remain in their accepted order and material meaning, Request Payment is retired, and related owner work remains with the applicable formal owners. | Founder-approved composition |
| DOC-06B defines the reviewed `HOME-ROOT` route-level baseline for Greeting, Important Notice, Home Hot Offer, Upcoming Bills / Rent, Recent Activity, section-level resilience, accessibility, and presentation governance. `HOME-ROOT` remains Partially defined while final visual design, exact DOC-07 Copy and identifiers, technical mechanics, and later DOC-20 evidence remain pending with their formal owners. | Working Baseline / Route Behavior Defined |
| Home eight-shortcut/More management/preferences/default/restore are retired by 4B; preserve histories, valid bottom CardMore actions, independent services/notices/Offers/placements. | Current scoped retirement |
| Request, mixed-role Bills, Payee-user and related route behavior is retired from the current Payer-only product baseline. Retired stable IDs and prior meanings remain append-only non-active documentation evidence only; they create no active route, runtime, reader, adapter, or fallback. Related owner work remains with the applicable formal owners. | Founder-approved target |
| DOC-06B `PAYMENT-PROFILE-ROOT` is accepted as the current route shell for tokenized card and saved split-card profile management; checkout authorization and funding remain governed by DOC-09. | Working Baseline / Not Final |
| Existing unaffected authentication, payment profile, retained Instructions-route Checkout continuation, promotion, reward, referral, data-governance and Home baselines remain in force subject to their formal owners; Payee-user Receiving Info and mixed-role Archive treatment are re-scoped by the current DOC-06 baseline, with related owner work retained by the applicable formal owners. | Retained |
| The canonical product destination inventory is maintained in `docs/traceability/route-register.md`; route owners and the DOC-06 parent must remain synchronized with it. | Confirmed |
| CardMore MVP should be data-engine ready by design, with structured events, field classification, source lineage, auditability, consent/preference state, approved-purpose metadata, and future model-use eligibility metadata where relevant. | Confirmed |
| Advanced AI decisioning, external partner activation, offsite advertising, user-level data sharing, credit scoring, and insurance underwriting are not MVP scope unless separately assessed, approved, and documented. | Confirmed |

---

## 23. Revision History

| Version | Date | Summary |
|---|---|---|
| 10.0.1 | 2026-12-21 | CF-0054: qualified existing DOC-19 source/index references for its expressly adopted scoped security controls; no additional PRD, payment or commercial rule. |
| 10.0.0 | 2026-12-16 | 4C candidate: retire Home eight-shortcut/More management, retain independent services; multi-bank and purpose-qualified Analytics owner references. |
| 9.0.0 | 2026-12-11 | Added the Founder-confirmed business-versioned three-language Category names, one complete publication and bound historical display requirements; preserved other labels/Copy, qualification and Payment controls and explicit legacy-translation deferral. |
| 8.0.0 | 2026-12-09 | Established the initial versus effective Bill catalogue and same-tenancy human review of saved receiving details, preserving C1 and historical sources. |
| 7.0.0 | 2026-12-07 | Replaced blanket Rent expiry/material-change reuse with scoped tenancy setup, edit, renewal and current-payment requirements; ordinary Bill policy unchanged. |
| 6.0.0 | 2026-12-06 | Adopted the December 6 scoped Finance, staff, promotion, notification and staff-Analytics requirements; retained existing MVP order, domain ownership and unverified implementation boundaries. |
| 5.0.0 | 2026-11-24 | Superseded C1 Add/Save admission with Pay-only C1/G1/G2 evaluation and non-double-counted G2 proposed principal, preserving Declaration, independent Save requirements, Tier/Rent gates and historical evaluations. |
| 4.0.0 | 2026-11-23 | Qualified current account cancellations and provider deferral and indexed original-operation/privacy case/local-Copy owner contracts, preserving future provider rules, historical identity/staff controls and all financial gates without a title, route or readiness change. |
| 3.0.0 | 2026-11-16 | Drafted accepted Instruction retirement, sole twelve-Category C1 initial table and zero-disable/Save-versus-Pay policy; preserved other gates, Rent, normal Payout and distinct Evidence exception handoffs. |
| 2.1.0 | 2026-11-16 | Aligned the current name and the bounded DOC-18 business-recording versus future representation handoff. |
| v2.0.0 | 2026-11-13 | Canonical Writer: Drafted Founder-authorized PP-MVP-20261112-R1 unknown-Save/result-artifact and account-summary replacements; retained source, financial, risk and implementation boundaries without approval or Git release. Clarified the bounded Bill-inline/Rent-reminder and no-Inbox-Archive summary joins through the consolidated Specialist correction batch. |
| v1.1.1 | 2026-08-27 | Aligned complete Bill/Rent material-fact, same-Bill Category-amendment, prior-history, four-context Declaration, and current-versus-future DOC-18 ownership handoffs without adding schema, UI, implementation, or enablement detail. |
| v1.1.0 | 2026-08-22 | Drafted the approved Bills Tiered Payer Presentation and Return Contract: deliberate Tier 3 Pay/resolver re-entry, proportionate Declaration, and distinct Save-admission versus current Payment progression, without selecting configuration, routes, notifications, security mechanisms, or enablement. |
| v1.0.1 | 2026-08-21 | Aligned product handoffs with the reviewed DOC-19 security-control contract while preserving payer authorization, privacy, provider, representation and open-mechanism ownership. |
| v1.0.0 | 2026-08-18 | Implemented the material Bills-only tier model and fixed-seat compliance supplement; preserved C1 layering and Founder-updated Evidence traceability, retained owner-level dependencies, neutralized the complete active lifecycle-language family, and qualified indefinite retention by lawful scope, required exceptions and restricted data classes. |
| v0.19.5 | 2026-08-13 | Replaced the named identity-verification provider example with provider-neutral, owner-qualified wording without selecting a provider or changing verification requirements. |
| v0.19.3 | 2026-08-12 | Removed the unsupported archived Payment Instruction reporting condition; retained the accepted deliberate Instruction pending, cancellation and expiry boundary and the separate incomplete Checkout Close/Expiry and source-Archive meanings. |
| v0.19.4 | 2026-08-12 | Applied the Founder-settled indefinite-retention rule to the product baseline and Acceptance Criteria/Open Question wording without changing Payment, Save, Archive or implementation ownership. |
| v0.19.2 | 2026-08-12 | Corrected Payment/Application lineage for DOC-09's controlled late-confirmation exception and made the Payer-only active baseline independent of retired documentation lineage. |
| v0.19.1 | 2026-08-12 | Added the Founder-confirmed twelve-category launch inventory; removed nonexistent Request-runtime/deep-link obligations; made later owner and Wave handoffs explicit; and preserved the settled Pay+, source identity, Admin, notification and Archive boundaries for Wave 2 Draft. |
| v0.19.0 | 2026-08-11 | Stage 8 accepted-scope correction following Primary Review: preserved the source/projection, post-Payment Save and four-action Pay+ decisions; confirmed that alternative Evidence remains Evidence; and replaced generic cross-domain Admin authority with bounded specialist-owner handoffs and DOC-22 execution. |
| v0.18.36 | 2026-08-06 | Aligned the Master PRD with the reviewed `HOME-ROOT` route-level baseline, replaced the superseded combined Home placement terminology with Home Hot Offer, and narrowed OQ-05-017 to residual Admin implementation and evidence dependencies without duplicating DOC-06B or source-owner contracts. |
| v0.18.35 | 2026-08-04 | Aligned notification-backed Payment Instruction actions with mandatory `NOTIFICATION-DETAIL` entry, current DOC-08 revalidation, and an owner-approved CTA to the DOC-09 Checkout Resolver without creating a direct notification-to-Instructions or Checkout path. |
| v0.18.34 | 2026-08-03 | Aligned the PAYMENT-CHECKOUT owner split to DOC-06B route-level UI/UX and DOC-09 authoritative Payment Domain meaning, and replaced fixed-screen review wording with the accepted adaptive Workspace composition. |
| v0.18.33 | 2026-07-31 | Aligned product requirements with DOC-09 Payment Domain Architecture, separated deliberate Payment Instructions from incomplete Checkout Workspaces, and clarified Request, Payment Obligation, Checkout, Payment, Payment Application, coverage, and downstream Payout boundaries. |
| v0.18.32 | 2026-07-29 | Added the platform-wide Outcome-to-Resolution product requirement and aligned the AUTH baseline with capability-aware recovery without changing existing account, login, activation, or security decisions. |
| v0.18.31 | 2026-07-28 | Aligned the PRD with the defined Phone Verification, five-state Identity Verification, no voluntary re-verification after Verified, and six-digit Payment Passcode Set/Change/Reset behavior. |
| v0.18.30 | 2026-07-28 | Aligned the PRD with separate Phone and Identity Verification routes, the first-time identity-verification passcode exception, and the pending detailed Payment Passcode Settings definition. |
| v0.18.29 | 2026-07-28 | Aligned the PRD with `ENTRANCE-ROOT`, Fast/Full Login, Recovery, non-reserving registration attempts, Account Activation, six-digit passcode requirement, uniqueness conflicts, display-name boundary, and authentication outcome/message ownership. |
| v0.18.28 | 2026-07-27 | Added the accepted unique-primary-email, explicit multiple-login-method, social-account password-setup, restricted-account, and deferred-financial-activation product baseline. |
| v0.18.27 | 2026-07-27 | Aligned the PRD with the defined `NOTIFICATION-ROOT` family, Home/Me entries, Inbox/Detail/Settings separation, domain-status and Action Required boundaries, and current-state contextual routing. |
| v0.18.26 | 2026-07-27 | Aligned the PRD with defined `MORE-ROOT` Normal/Manage behavior, 8-slot maximum, protected More entry, account-level shortcut preferences, current-default restore, availability precedence, and secondary-service boundary. |
| v0.18.25 | 2026-07-27 | Distinguished direct payer-created obligations/payments from optional payer-created linking requests, defined Pay+ Request Payment as payee-to-payer, and aligned the confirmed five-action Pay+ behavior while leaving exact visual design open. |
| v0.18.24 | 2026-07-26 | Defined the archived-obligation product baseline, mixed-role filters, read-only detail reuse, eligibility/blocker and restore rules, personal archive projection, and obligation/evidence separation. |
| v0.18.23 | 2026-07-26 | Added the `ARCHIVED-ROOT` family and confirmed evidence replacement, parent archive, restoration, expiry, non-restorable history, and Archived Documents behavior. |
| v0.18.22 | 2026-07-26 | Added stable authentication, Home, Pay+, More, Notification Inbox, and Payment Checkout destination IDs and the pre-login Login/Register handoff baseline. |
| v0.18.21 | 2026-07-26 | Adopted the canonical request lifecycle, role-facing labels, event/evidence/readiness/case/archive separation, and removed mixed request-status definitions. |
| v0.18.20 | 2026-07-26 | Clarified evidence-to-obligation linkage and optional request involvement, aligned prominent sensitive reveal and material-change authentication, retained ordinary permitted document viewing/download without extra prompt, and referenced the canonical route register. |
| v0.18.19 | 2026-07-23 | Replaced singular Receiving Details with multiple private reusable Receiving Info profiles and aligned request selection, destination snapshots, masking/edit behavior, archive/versioning, and authorization-freeze requirements. |
| v0.18.18 | 2026-07-22 | Aligned the PRD with defined Account Information, Identity Verification, Login & Security, Payment Passcode Settings, Privacy & Data, contact-change, verification-status, account-closure, trusted-device, privacy-request, and protected-export behavior. |
| v0.18.17 | 2026-07-22 | Aligned the PRD with permanent `ME-ROOT`, masked account display and passcode-gated reveal, account/security/privacy handoffs, Receiving Details, archived-evidence access, established feature-route entry, preferences, support, About/Terms, logout, and the separate More boundary. |
| v0.18.16 | 2026-07-21 | Aligned the PRD with defined My Rewards Active/History management, complete reward detail/T&C, checkout-owned reward selection, launch-supported external vouchers and miles, and separate reward instrument/source/role/program/campaign/entitlement/fulfilment data dimensions. |
| v0.18.15 | 2026-07-21 | Aligned the PRD with role-sensitive Referral Rewards child screens, two list tabs, detail-first claiming, canonical issued-reward usage, and the restricted masked-phone display boundary. |
| v0.18.14 | 2026-07-21 | Aligned the PRD with the defined Referral route family, reusable sharing, registration attribution, qualification progress, referrer entitlement claiming, and canonical issued-reward handoff. |
| v0.18.13 | 2026-07-20 | Aligned the PRD with multi-collection Offers, root duplicate suppression, stable child-list ordering, automatic highest-user-value Card Offer selection per payment card/funding leg, separate coupon/voucher/discount selection, and same-screen checkout review. |
| v0.1 | Initial Draft | Initial master PRD structure. |
| v0.2 | 2026-05-27 | Updated MVP to include both payer-created and payee-created payment requests; added two-sided user visibility, evidence-backed linking, linked payer/payee records, and simplified structure. |
| v0.3 | 2026-05-29 | Confirmed payee-created requests and tenancy/rent as MVP scope, added MVP gating and configuration rules, clarified that detailed data and UX design belong in downstream docs, and updated open questions. |
| v0.4 | 2026-05-30 | Aligned product requirements with updated DOC-01 scope for invoices, fees, rent, domestic service obligations, request delivery methods, and evidence-backed positioning. |
| v0.5 | 2026-05-30 | Aligned master PRD with DOC-12 by adding OCR/autofill, user correction, evidence verification outcomes, duplicate/reused evidence routing, sensitive field display controls, and explicit downstream document references. |
| v0.6 | 2026-06-01 | Aligned master PRD with DOC-13 by adding promotion quote, entitlement, coupon/voucher library, reward instrument, campaign data, and admin promotion-control references. |
| v0.7 | 2026-06-02 | Aligned master PRD with DOC-15 by adding privacy data classes, field-level classification metadata, authentication UX requirements, material-change confirmation, payment passcode, and admin sensitive-data access controls. |
| v0.8 | 2026-06-02 | Added DOC-09 user payment instruction as MVP scope for deferred single-card and split-card payment, payment-instruction reminders, partial funding, and partial payout visibility. |
| v0.9 | 2026-06-02 | Aligned PRD with DOC-09 and DOC-13 deferred payment instruction quote revalidation, promotion reservation, and return-to-checkout update review. |
| v0.10 | 2026-06-02 | Standardized coupon/voucher library wording to avoid stored-value confusion. |
| v0.11 | 2026-06-04 | Aligned PRD with DOC-06 Home Dashboard baseline by adding Pay+ navigation, shortcut grid, user shortcut preferences, dashboard placements, Featured carousel, and related admin configuration expectations. |
| v0.12 | 2026-06-08 | Added data-engine and AI-readiness requirements for structured events, field metadata, consent/preference state, approved-purpose data use, future model eligibility, analytics readiness, and prohibited MVP AI/partner activation boundaries. |
| v0.13 | 2026-06-12 | Aligned PRD with DOC-06 Bills tab baseline by clarifying payer-created payment without default payee acceptance, user-accepted participant linking, payee/payout validation, and no automatic user-to-user matching. |
| v0.14 | 2026-06-15 | Clarified that DOC-06 owns user-facing route IDs, route types, and button-to-route ownership for Bills tab and related UI surfaces. |
| v0.15 | 2026-06-17 | Aligned PRD with DOC-06 Bills reminder route split, linked reminder records, reminder defaults, custom override, and admin reminder configuration boundaries. |
| v0.16 | 2026-06-17 | Added PRD alignment note that DOC-06 owns route ID naming standards and specific sub-route IDs where available. |
| v0.17 | 2026-06-25 | Aligned PRD with DOC-06 role-aware `BILLS-PAY` / `BILLS-RECEIVE` route split, payee-side request/remind-payer behavior, checkout ownership boundary with DOC-09, and activity-history ownership boundaries. |
| v0.18 | 2026-06-25 | Aligned PRD references with the DOC-06 family split by pointing navigation/dashboard content to DOC-06B, Bills/rent/tenancy UX to DOC-06C, core journeys to DOC-06A, and UX acceptance/test mapping to DOC-06D. |
| v0.18.1 | 2026-06-25 | Confirmed DOC-06 family publication cleanup and parent scope, role, and UX-surface summaries without changing master product requirements. |
| v0.18.2 | 2026-06-25 | Added single-primary-owner drafting rule for DOC-06 family topics and clarified route shell versus lifecycle versus Bills/rent implementation ownership. |
| v0.18.3 | 2026-06-25 | Clarified request-not-payment boundary and request acceptance as party-linking to an accepted obligation context. |
| v0.18.4 | 2026-06-25 | Reflected DOC-06B Requests route shell baseline and preserved lifecycle, Bills/rent implementation, notification, and data ownership boundaries. |
| v0.18.5 | 2026-06-29 | Added PRD alignment that `REQUESTS-DETAIL` is the request-management screen and links to, but is not replaced by, DOC-06C bill/rent detail. |
| v0.18.6 | 2026-07-02 | Clarified dashboard shortcuts as entry points into owning routes or management areas, aligned with DOC-06B route-entry map. |
| v0.18.7 | 2026-07-02 | Aligned PRD with DOC-06B `REQUESTS-NEW`, evidence-before-send request delivery gate, and request-not-payment route boundary. |
| v0.18.8 | 2026-07-02 | Removed stale request-route clarification/dispute actions and aligned exception/support wording with DOC-06B `REQUESTS-NEW` and `REQUESTS-DETAIL`. |
| v0.18.9 | 2026-07-03 | Aligned PRD wording with DOC-06B Instructions route and DOC-09 payment instruction boundary: pending/incomplete instructions remain separate from ordinary reminders and completed pay-now payments. |
| v0.18.10 | 2026-07-06 | Aligned PRD with DOC-06B Payment Profile route shell for tokenized cards and saved split-card profiles, including final `Payment Profile` label, max 6-card cap, checkout/instruction handoff, default confirmation behavior, and non-wallet boundary. |
| v0.18.11 | 2026-07-14 | Clarified DOC-06B ownership of human-readable route-level UX for global non-Bills routes while preserving domain-logic ownership boundaries. |
| v0.18.12 | 2026-07-17 | Aligned the PRD with stable product destination naming, separate Offers child-list screens, issued-reward management, and partial referral routes while preserving DOC-13 business-logic and DOC-09 checkout ownership. |
