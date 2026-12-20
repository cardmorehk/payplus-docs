---
document_id: DOC-22
title: Admin Management Dashboard & Operations Workflow
version: 7.1.0
status: Founder Working Baseline
owner: Operations / Product
reviewers:
  - Product Lead
  - Operations Lead
  - Payments Lead
  - Risk Lead
  - Compliance Lead
  - Privacy Lead
  - Security Lead
  - Engineering Lead
  - Data Lead
approvers:
  - Project Owner
  - Product Lead
  - Operations Lead
  - Compliance Lead
last_updated: 2026-12-21
classification: Internal
related_documents:
  - DOC-00 Documentation Governance
  - DOC-05 Master PRD & Feature Requirement Index
  - DOC-06 User Journey, UX Flow & Service Blueprint
  - DOC-06B Navigation, IA & Route Taxonomy
  - DOC-06C Bills, Rent & Tenancy UX Module
  - DOC-07 Content, Disclosure & User Authorization Specification
  - DOC-08 Notification, Receipt & Communication Specification
  - DOC-09 Payment Domain Architecture
  - DOC-10 Payout & Reconciliation
  - DOC-11 Refund, Cancellation & Chargeback
  - DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification
  - DOC-13 Promotion Engine, Coupon, Voucher, Referral & Membership Specification
  - DOC-14 AML, Anti-Cashout, Fraud, Dynamic Auth & Risk Control Specification
  - DOC-15 Privacy, Data Protection & Record Retention Specification
  - DOC-16 Technical Architecture Specification
  - DOC-17 API & Third-party Integration Specification
  - DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification
  - DOC-19 Security, Tokenization, Authentication & Admin Control Specification
  - DOC-20 Testing, UAT & Go-Live Checklist
  - DOC-21 Monitoring, Incident Response & Operational SOPs
---

# DOC-22 — Admin Management Dashboard & Operations Workflow

| Document Control | Details |
| --- | --- |
| **Document ID** | `DOC-22` |
| **Title** | Admin Management Dashboard & Operations Workflow |
| **Version** | `7.1.0` |
| **Status** | Founder Working Baseline |
| **Owner** | Operations / Product |
| **Reviewers** | Product Lead<br>Operations Lead<br>Payments Lead<br>Risk Lead<br>Compliance Lead<br>Privacy Lead<br>Security Lead<br>Engineering Lead<br>Data Lead |
| **Approvers** | Project Owner<br>Product Lead<br>Operations Lead<br>Compliance Lead |
| **Last Updated** | `2026-12-21` |
| **Classification** | Internal |
| **Related Documents** | DOC-00 Documentation Governance<br>DOC-05 Master PRD & Feature Requirement Index<br>DOC-06 User Journey, UX Flow & Service Blueprint<br>DOC-06B Navigation, IA & Route Taxonomy<br>DOC-06C Bills, Rent & Tenancy UX Module<br>DOC-07 Content, Disclosure & User Authorization Specification<br>DOC-08 Notification, Receipt & Communication Specification<br>DOC-09 Payment Domain Architecture<br>DOC-10 Payout & Reconciliation<br>DOC-11 Refund, Cancellation & Chargeback<br>DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification<br>DOC-13 Promotion Engine, Coupon, Voucher, Referral & Membership Specification<br>DOC-14 AML, Anti-Cashout, Fraud, Dynamic Auth & Risk Control Specification<br>DOC-15 Privacy, Data Protection & Record Retention Specification<br>DOC-16 Technical Architecture Specification<br>DOC-17 API & Third-party Integration Specification<br>DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification<br>DOC-19 Security, Tokenization, Authentication & Admin Control Specification<br>DOC-20 Testing, UAT & Go-Live Checklist<br>DOC-21 Monitoring, Incident Response & Operational SOPs |

## 1. Purpose

## 2. Scope

DOC-22 describes only operational execution that a formal owner has specifically permitted. It does not create a generic configuration, queue, workflow, presentation or retrieval authority. It does not own or decide product policy, source/Evidence truth, payment or Payout truth, risk outcome, privacy/retention, external-interaction contract, architecture or security proof, route access, notification eligibility/delivery, or financial correction/reissue outcome. Those matters remain with DOC-05 through DOC-21 and the applicable specialist owner.

Operational execution must preserve DOC-16 trust boundaries, local authoritative ownership, durable cross-boundary handoff meaning, provider-controlled card-data restrictions, least privilege, segregation of duties, auditability, and non-authoritative projection rules. DOC-22 does not choose a deployment, API, event, schema, provider, security mechanism, retry model, or reconciliation design.

The active product is Payer-only. An economic Payee need not be a User. Request, Linking, To Receive, Receiving Info, Payee-user, production legacy data, readers, adapters, fallbacks and deep links are retired. DOC-22 must not restore them through configuration, queues, workflows or permissions.

## 3. Out of Scope

## 4. Admin User Roles

Use six basic staff groups with named staff identities. A staff member may hold multiple groups. Marketing/Business has Junior and Senior levels.

| Group | Owner-permitted execution and access |
| --- | --- |
| Customer Service | Look up the specified user and relevant case, viewing authorized full contact values and controlled identity reads under DOC-15. Follow applicable support work for Bill/Rent, payment/Payout progress and receipts. Track cases, start recovery, handle closure requests and download/resend relevant receipts only under the existing approved case, identity, recipient and action rules. |
| Operations | Handle approved identity reviews, purpose-bound privacy requests and preparation of data copies. Continue authorized Bill attachments, recipient review and institution directory work. In the permitted Gateway workflow, import reports, follow anomalies and propose matching/correction. |
| Finance | Read permitted Gateway settlements, actual bank receipt, payment, fees, refunds, discrepancies, Payout batches and bank results. Confirm evidenced receipts and authorized corrections. Perform ordinary bank and cheque work under F-C02. Manual company-receipt status changes and specified funds exceptions follow their distinct DOC-10 controls. |
| Marketing/Business Junior | Inspect permitted campaign work, create/edit drafts, preview and test. Upload and download authorized push target lists. |
| Marketing/Business Senior | Junior capabilities plus owner-permitted formal Offer publication, live push and bulk coupon issuance. |
| Management | Read authorized cross-department business summaries and records (operation-audit read requires separate expressly authorized IT/existing administrator capability) under approved purpose/field rules. One currently authorized named Management staff member may grant or revoke allowed staff access and record the decision. The separately granted eligible system-content operations are bounded by Section 18.9, not a general recipient-history right. |
| IT | Inspect masked errors, protected technical diagnostics and approved connection/update/import results for authorized environments. Maintain approved connections and recover approved sources and periods. Management executes staff grants and revocations. The separately granted eligible system-content operations follow Section 18.9 and grant no general production recipient-data access. |

These are six basic role families; Marketing's two levels are one family, not another policy hierarchy. Role grants do not create broader Product/Risk/Compliance policy authority. Multiple roles belong to the same named person and never substitute for a second human in an explicit dual control.

### 4.1 Staff interactive-login execution boundary

Apply DOC-19 Section 5.1.2 to **every** staff family, including Finance, Management and IT: a new interactive Admin login requires password plus Authenticator TOTP before formal staff credentials or protected data are issued. A normal first-success login enters one password and one TOTP and establishes one staff login; it does not rescan enrollment QR, receive routine SMS or perform Passkey authentication. Passkey/WebAuthn is post-MVP, except that an actual applicable external anti-phishing prerequisite must be satisfied before the affected access is opened. This selects no provider, Authenticator brand, fixed lifetime, desktop biometric or new role.

Enrollment, lost-authenticator handling and rebinding use the existing controlled staff-identity process and DOC-19 protections; a password/open page alone cannot authorize rebinding or bypass the second factor. Access owns authentication/binding/login invalidation; Staff owns effective grants/revocations/scopes/history. Each business operation still checks the current named actor, purpose, object, field and action. Disabled accounts cannot operate or renew. Revoking publication authority blocks old-tab publication while independently retained read authority still works; withdrawing read authority stops further protected data and unauthorized counts.

Interactive-login factors do not add TOTP to every read/action or turn ordinary one-person Finance work into dual control. Existing specified reauthentication and different-human exceptions remain. Internal staff authorization and encryption are not extra customer prompts. Preserve safe enrollment/login/rebinding/revocation history without passwords, setup QR contents, authenticator secrets or codes; actual browser prompts, backend issuance and protected operation outcomes need separate evidence under DOC-20. No general customer credential reset, permission, audit-read or recovery entitlement is created.

## 5. Admin Permission Model Summary

The backend checks current actor, effective permission, approved purpose, object, permitted fields and action on every request. Read authority carries only the approved projection. Reveal, download, send, publish, issue, change and approve require applicable action authority. Each owner-defined two-person action uses two different named people even if either holds multiple roles. Customer Service identity reveal/access follows DOC-15 §7 and authorized push target-list downloads by either Marketing/Business level follow DOC-15 §9. Existing G-C10 controlled merchant handover, reveal/export and credential rules remain in §18.7. Existing privacy-request and Local Copy boundaries remain in §24.

One authorized Management operator may grant/revoke ONLY within the delegated scope, with actor/subject/old-new/time/result audit. No generic highest-capability/full-policy discretion is restored. Separate CS lookup/reveal/copy, Marketing list download and Finance fields by the current operation's purpose; CS + Marketing Senior does not permit ID image/number/bank/credential export. Existing identity-reset and specified funds exceptions retain two different humans. No new per-field OTP or unapproved approval page is implied.

## 6. Admin Dashboard Overview

Provide the accepted department/Management work overview and separately scoped Analytics views, not a consumer S24 Statistics replacement. The Management overview exposes TPV, confirmed Payment ROW count, source-defined service-fee revenue and evidenced advertising spend; trend views show TPV/count/fee. Overview/Usage and Issuance Detail/three user-usage views/Management daily-monthly trends/Marketing source pages/Sales-stage views consume DOC-02's exact metric dictionary, domain truth and DOC-18 coverage/history. Summary/chart/table/drilldown share grain, date, currency, numerator/denominator and filters; Back restores the prior view. Show true zero, denominator-zero N/A, incomplete/unknown/stale/partial/permission-denied separately.

CardMore transaction sources come first; approved Sheet/Meta/GA4/App Store/Google Play sources are read-only and separately scoped/versioned/freshness-qualified under DOC-17/21. Each supplied source has its independent daily update basis, no invented fixed time, and last-success/coverage retained visibly after failure. Missing attribution or matched history shows source counts/limitation, not a guessed conversion. CAC/CRM remain pending. Analytics CSV is limited to authorized aggregates/approved deidentified detail under §22, not named cohort export. Product-card mapping needs trusted safe metadata; otherwise show unclassified/coverage. No prototype bank/card/price or historical Figma image establishes a current capability.

## 7. Operations Queues

### 7.1 Account Review
### 7.2 Intended-Payee/Destination Review

For a material receiving-name, bank or account change saved on an existing Rent, an authorized staff member opens the exact case from its permitted Rent detail or review-list entry. From intake, while initial supporting information may still be outstanding, contact the Payer to confirm the reason and new arrangement; review the already submitted receiving facts and purpose-appropriate support under DOC-12 §5.2.2. Staff may record receipt, contact and review separately while the Payer sees the same pending review. If material is missing, specify what is needed and record each request and response on this case. Return to the actual entry; access to another case, attachment or KYC purpose does not follow.

Only a staff member with current authority for this action may approve the submitted version and its supporting basis. Do not ask staff to type the bank or account number again or substitute another destination. Record the named actor, time, source/case version, basis and original result. The prior arrangement remains effective pending approval; only confirmed approval activates the submitted details. Reconcile an uncertain result against that original action. This changes neither the original lease-proof decision nor an earlier payment destination or independent payment gate.

### 7.3 Evidence Review

Where a formal owner specifically permits an operational workflow, presentation or retrieval, DOC-22 may execute only that bounded operation and record permitted operational evidence. The applicable domain owner defines the purpose and relevant history; DOC-15 owns approved-purpose access, masking, visibility and retention; DOC-19 enforces already permitted access; and DOC-21 may only consume permitted operational evidence. DOC-22 creates no generic history access, search, raw access, export, queue, maker-checker or workflow mechanics. It does not assign or override Evidence, readiness, risk, Payment, Payout, privacy, retention or Archive truth, and does not define queue contents, statuses, permissions, dispositions, Archive/Restore or version presentation.

DOC-18 owns the reviewed business-recording and explainability handoff; detailed technical representation remains separately gated. User routes remain in DOC-06, Evidence verification in DOC-12, and risk escalation in DOC-14.

### 7.4 Retired Request Identifier

No active Request Review Queue exists. The retired stable identifiers are documentation provenance only and create no runtime queue, action, permission, disposition, notification or delivery requirement.

No active Request lifecycle, state, delivery, reminder, sharing, linking, Archive or permission configuration exists. DOC-22 must not convert any owner outcome into a retired Request state.

### 7.5 Risk Workflow Handoff
### 7.6 Duplicate-Detection Workflow Handoff
### 7.7 Dispute Workflow Handoff

DOC-11 owns adjustment/case meaning. DOC-22 may execute a specifically permitted workflow and must not redefine case lifecycle, approvals, holds or outcomes.
### 7.8 Clarification Workflow Handoff
### 7.9 Failed-Payment Workflow Handoff
### 7.10 Payout-Exception Workflow Handoff

DOC-10 and specialist owners determine destination/Payout exception meaning. DOC-22 does not create a Receiving Info profile, user-facing status or exception policy.
### 7.11 Refund/Reversal Workflow Handoff
### 7.12 Compliance-Escalation Workflow Handoff
### 7.13 Campaign and Promotion Workflow Handoff
### 7.14 Reward-Entitlement Workflow Handoff
### 7.15 Authentication and Account Activation Review

For customer-account AUTH, Recovery and activation case work, DOC-06B and the applicable account/route owners determine behavior and permitted capabilities; this is distinct from staff interactive-login execution under Section 4.1 and DOC-19 Section 5.1.2. DOC-15 owns approved-purpose access/masking; DOC-18 owns business history/audit meaning/explainability while technical representation remains separately gated; DOC-19 enforces security controls including only its expressly selected scope; DOC-21 consumes permitted support/operations evidence only. DOC-22 may execute only an expressly owner-permitted workflow and must not expose secrets, change owner truth or define a recovery, outcome, message, queue, role, approval, permission, technical or notification policy. Staff TOTP creates no customer-recovery or staff seed-reset entitlement.

## 8. Admin Review Workflows

## 9. User Management Workflows

Use the current 用戶／帳戶編號 and 帳戶關閉紀錄 labels and named case work. CS full contact/controlled identity-copy and masked-number eye access follows DOC-15, without broad bulk-ID export. Identity uses 身份驗證(KYC)狀態 with the SAME five labels and existing reset/OTP/recovery controls; no direct Verified setter or secret exposure. Operations performs approved identity/privacy/document/directory work; privacy stays a shared-purpose list, not assignment/transfer. Receipt download/reissue retains original subject/recipient gates; active-account CSV needs a named permitted CS purpose/fields, closed-account CSV remains deferred.

## 10. Evidence and Bill Verification Workflows

Use adopted rent/bill/document/date wording from DOC-06C/DOC-07. Document 已核對 is a document-owner fact, not Payment/Settlement/Payout readiness or accepted Evidence inferred from a label. Keep original source/version, permitted attachment/review history and linked rent/bill payments. DOC-12 alone owns Evidence qualification/review outcomes; unresolved rental subtypes are not new payment Categories.

## 11. Payment Operations Workflows

Staff lists identify the original Checkout application and expand each created transaction (including eligible internal zero) and its actual submission/confirmation/result under DOC-09, preserving split/Continue/late/unknown identity. An application summary is not one card charge or proof the whole Bill is paid. Lookup/display retains 交費申請編號 / 交租申請編號 for the Checkout application and 交易編號 for the concrete transaction, separately from sent 商戶參考, returned merchant echo and provider-native 平台參考編號; eligible own-zero references remain distinct; staff cannot manufacture provider identities. Cheque preparation uses the Payer-authorized payee/mailing/address/remark snapshot; bank-file formatting correction never substitutes a receiving account.

DOC-09 owns Checkout and retained continuation; deliberate pay-later Instruction setup/actions and dedicated notifications are retired. DOC-22 may execute only a specifically owner-permitted operation using current approved facts, without defining partial funding, quotes, alerts, holds, Close/Expiry, policy or a replacement feature. Locked Target/Allocations, Funding Allocation Versions, confirmed Payment/Application history, current revalidation and fresh authorization remain protected.

## 12. Payout and Reconciliation Workflows

DOC-10 owns normal readiness/release and reconciliation; normal eligible Payout has no generic manual/dual approval. Actual Evidence acceptance plus other gates removes an Evidence-only blocker without another Payout approval. DOC-22 may execute a separately authorized specified Evidence-hold exception only with owner-required reason, supporting Evidence, authority, actor/approver identities, time, scope and history. It does not mark Evidence accepted, release another hold, bypass Rent/Tier 3 before-Payment gates, or establish submission, success or arrival.

For designated funds exceptions, two different natural persons with Operations and Accounting capabilities are required. Qualified Admin participation is permitted only within actual authorization; one person switching roles cannot provide both approvals or self-approve. Product/Risk/Compliance/Security/Payments retain applicable policy authority. The accepted groups and action boundaries in Sections 4–5 apply; exact permission identifiers and technical implementation remain separate inputs.

MVP manual bank portal/file/upload evidence remains a permitted route without mandatory automatic bank feed. Execute only the owner-permitted operation with actual item outcomes and reconciliation evidence. Manual action cannot fabricate bank success; missing/unknown results are not failure or success and do not authorize blind resend. DOC-17 retains provider-specific contracts, and no bank, format, API or matching mechanism is selected.

Execute DOC-10's evidence-backed receipt confirmation and ordinary one-actor Finance path under F-C02. When a manual financial/company-receipt SYSTEM-status exception is proposed, show all affected items and allowed options, obtain distinct authorized Maker and Checker confirmation under F-C01 and retain both decisions and independent bank evidence. Under F-C03 requery each item's original APPLICABLE real-card receipt or CardMore-supported actual-funds/readiness basis and show blocking items/reasons if that required basis or another gate fails; do not invent an incoming card receipt for own-zero. Display the original batch, effective file and independent submission/item results. Show separate FPS and cheque worklists. Authorized Finance may inspect and export the applicable daily cheque preparation list, confirm the original payer-authorized snapshot, record the actual cheque number, issue and dispatch, and reconcile the original item to verified bank debit/clearance. Support views use only their approved fields and actual progress. Reconcile unknown work through the original operation before any new effect. Apply the existing owner-permitted Payout correction or replacement path to evidenced failures, returns or replacement requests.

Finance import work selects purpose/source/file/sheet/header, maps required columns with real samples, presses Next for preview and explicitly confirms that SAME immutable file/mapping. Successful mapping is personal to staff+upload location+source+format. Show original rows/zeroes/leading references, parse errors, unmatched/ambiguous/partial/duplicate results and corrected-version lineage; do not hide missing data as zero. Rule changes preview affected unconfirmed expected dates/net/groups and preserve original bank values/confirmed evidence.

Create electronic batches under DOC-10 §10.1.1 and DOC-22 §21.3: date/bank/account/channel and selected qualified items → preview → first Generate, safely named whole replacement or new-items-only. New Batch ID, no Batch Version; format/rule/source history stays. F-C03 rechecks original applicable funds at effective-file issue and actual last CardMore-controlled action, not an external portal. Ordinary single-Finance/manual portal work has no added upload confirmation/attestation/status/totals. Actual acquired bank evidence remains independent; original unknown work is queried before any new effect.

### 12.1 Adopted FIN Workbench Coverage

DOC-10 owns eligibility and financial results; DOC-17 owns actual external evidence. These are source-bound workbench/list projections, not new finance statuses.

| FIN source | Required Admin execution / visible result |
| --- | --- |
| FIN-13 | Bank-receipt workbench starts from uploaded statement and selected actual receipt line: company account, actual date, currency, amount, narrative/reference. Gateway channel detail never splits or replaces the original bank amount. |
| FIN-14 | Match Gateway rows to actual CardMore created transaction/confirmed Payment under the same successful number, then bank line to supported settlement batches; show receipt/net/difference/candidate and per-item detail, with reciprocal original-record access. |
| FIN-15 | Finance confirms actual receipt only from sufficient original evidence; submission rechecks qualification and previous matching/allocation. Retain confirmation date/original bank row/batch; refund-follow-up is separate. |
| FIN-16 | Exception list exposes missing report/transaction, discrepancy, same-amount ambiguity, duplicate and partial receipt reasons; bank total once, each channel/batch/item its supported part. |
| FIN-17 | Manage approved per-Gateway cutoff/T+/timezone/business days/holidays/effective date and original transaction time/version. Expected settlement and actual receipt dates are separate. |
| FIN-18 | Prefer evidenced report net; calculations use approved source components/signs. Merge channels only with actual bank/Gateway proof and no twice-counted channel/matched amount. |
| FIN-19 | Preview affected unconfirmed batches' expected date/net/group/candidate/difference before rule change; effective recalculation preserves original bank values/source/confirmed history. |
| FIN-21 | Distinguish original/current payout day, expected recipient arrival, actual bank submission/confirmation; cheque issue/mail/debit dates separate. Allowed pre-execution reschedule keeps old/new/reason/actor; submitted/unknown queries original. |
| FIN-22 | Detail shows original transaction/amount/authorized destination/bank result, independent Batch ID and original effective file/replacement history; bank-format/rule/source versions remain legitimate, not Batch Version. Purpose-permitted cheque payee/mail/address/remark/actual number/issue/mail/clearance remain. CS progress is support-purpose bounded. |
| FIN-23 | Batch creation entry; date/method/status filters; batch-number search; count/total/bank/effective version/progress/bank reference/last update. Separate FPS and cheque worklist entry/views. |
| FIN-24 | Electronic date/method → eligible/pending-receipt/excluded preview → eligible-item/effective-version confirmation; validate count/amount/destination and reserve once. Balance only from permitted trustworthy source, missing distinct from insufficient. Cheque daily list retains the same item duplicate guard. |
| FIN-25 | Detail separates original transaction, independent Batch IDs, bank-format/rule/source versions, effective file/replacement links, actual known submission and per-item result/history. No mutable Batch Version or required upload confirmation. Cheque work facts do not prove arrival. |
| FIN-28 | Current effective qualified bank file and original download/redownload audit; actual portal upload remains external/manual with no new attestation/status/totals. Preserve any independently obtained bank proof. Internal invalidation cannot intercept external old copies; cheque export prepares actual physical work only. |
| FIN-29 | Same mapping/preview/confirm for per-row bank results and cheque debits. Electronic original batch/item/reference; cheque account+actual number, then amount/currency/item. Preserve raw status/date/reason/reference/row; reimport original once. |
| FIN-30 | Reprocess only evidenced failed/returned and still-eligible originals, linked to prior attempt/reason. Unknown queries original bank record; cheque replacement first proves original void/cannot clear. |
| FIN-31 | Batch progress and individual result are independent. Arranged/issued/mailed/awaiting bank remain cheque work facts; only actual clearance AND debit permits Payout Completed. |
| FIN-32 | Today/overdue/currently-ineligible due worklist shows original/current date, expected arrival, actual receipt/Settlement basis, bank/amount/reason. FPS preview/batch and cheque daily list/export; approved cutoff/calendar/T origin, not global T+3 SLA. |

F-C03 applies at each effective-file issue AND the later final CardMore-controlled bank handoff/execution, using each item's SAME original APPLICABLE real-card receipt confirmation or CardMore-supported actual-funds/readiness basis and current item eligibility. Valid own-zero requires no fictional Gateway receipt; missing required actual company funds still blocks, and benefit/cost responsibility is not cash. An early download does not replace that final check. Finance-purpose bank exports do not grant Marketing bank access or acquire Marketing's unrelated three-column target-list scope.

## 13. Refund, Cancellation, and Chargeback Operations

A reversible 需退款跟進 mark is accountable follow-up, not Hold or actual Refund. Authorized Finance executes DOC-11 §§10–12 selected-transaction partial/full refunds, choosing principal only or principal plus service fee with its proportional default and bounded adjustment. Show original/previous/pending/remaining principal, actual refundable charge and fee. Routine refund requires no separate reason input; exceptional supporting evidence/audit remains. Partial refunds do not restore coupon/code use; qualifying full refund follows original same-transaction/expiry/once/source conditions. Unknown queries the original; approval or bank return is not user refund. No company discount becomes cash. Other G-C10/CF-0035/MGM/reward/notification policy is unchanged; private receipt/public proof retain original recipient gates.

## 14. Risk, Fraud, AML, and Anti-Cashout Operations

## 15. Dispute and Clarification Management

## 16. Internal Notes and Case Management

Within specifically owner-permitted case handling, record who acted, when, why, responsible owner and follow-up under DOC-11/DOC-21. No automatic internal case-resolution or Refund-completion deadline is introduced; actual partner/network/legal/chargeback deadlines and DOC-14 risk-review SLA remain separate. Preserve selected fee applicability, amount/currency and CardMore/user responsibility with actor/time/reason as business records only, not actual charge, Refund or bank-result evidence. This permission creates no generic history retrieval/access, fee/refundability/allocation/liquidity policy or closure outcome, and does not close `OQ-10-015`.

## 17. Admin Actions and Status Changes

Only source-owned permitted financial handling exists. F-C01 manual SYSTEM-status exceptions show ALL affected items/evidence/current version/options and require two different named authorized people under DOC-10. F-C02 normal one-Finance and F-C03 original item recheck are not a general status dropdown. Preserve manual decision versus actual bank observation, including either arrival order; a follow-up close/tag cannot create financial or Evidence truth.

For C1 configuration, DOC-05 Section 7.2 owns C1 policy and its sole initial value table under designated product/risk authority. DOC-22 executes only authorized backend configuration; 0 disables only that Category's C1. Preserve actor/time, old/new values, version and then-effective evaluation basis without rewriting old evaluations. This does not choose an Admin grade, UI, schema, range/precision/FX rule or change mechanism, nor delegate policy authority to Ops/Admin.

Existing Category settings permit an authorized Admin to set the applicable current per-Category C1 value within the designated owner's authority. Merely offering a Category does not assign or change its threshold, imply zero, or qualify a payment; no new default or extra publication step is specified.

### 17.1 Execution boundary for an owner-authorized setting

Apply DOC-16 Section 4.5 to a setting only within the capability and effective scope its source owner has already authorized. Configuration location, a database row or a variable value does not create Admin edit permission. A system operating parameter defaults to controlled configuration unless an explicit requirement permits Admin editing; fixed gates, ranges, rules and permissions remain binding.

- Use one editable source per setting and effective scope: controlled configuration or the authoritative backend operation used by the authorized Admin capability. Frontend displays, published snapshots and caches are readers, not second editors.
- For editing-source migration, compare the candidate read-only first and disable the former editing path before enabling its replacement. The real consumer must use one effective source; parallel editable fallbacks must not remain active.
- Where Admin editing is expressly required, later execution must demonstrate applicable validation and permission checks, publication, readback, actual consumer effect, audit and owner-permitted rollback. A form, Save response, stored row or version string alone does not establish completion.
- State actual application/effective-time and reload/restart behavior under the technical owner's contract; do not promise universal hot reload. Preserve the basis and history of already-issued OTPs, proofs, sessions and confirmed financial facts. A value change alone cannot extend an issued capability, defeat revocation or rewrite history.
- Rollback publishes a permitted prior value as a new version instead of overwriting history, and remains subject to current owner policy and authority.

This is execution of an existing owner-permitted capability, not a new role, permission, generic configuration catalogue, override, queue or approval gate. DOC-18 retains historical-basis/explainability meaning; DOC-15 and DOC-19 retain approved-purpose access and security enforcement. Exact settings, code paths, APIs, schema, technical locks, timers and operating procedures remain with their existing owners and implementation guidance.

**Bill Category catalogue.** Under DOC-05 §3.1.1 and DOC-07 §5.6, an authorized Admin adds, edits or retires a Category through the existing capability:

1. For an addition or edit of Category display-name content, prepare Traditional Chinese, Simplified Chinese and English in the same business version. Generate editable Simplified Chinese from Traditional Chinese; staff sets English. Use `會計費用 / 会计费用 / Accounting fees` as the approved example, not translations of every initial Category.
2. Publish that new or edited display-name content in all three complete language variants together with one Confirm Publish. A missing variant prevents that content publication. Publish the staff-edited Simplified Chinese value as edited; later automatic conversion must not silently overwrite it. An otherwise authorized retirement-only action may retain unchanged legacy single-language names without new translation or historical backfill. There is no separate Save Draft step, publication-reason field or extra approval in this routine editor. Unconfirmed edits are not effective.
3. Apply one complete version with its original receipt: readers see the prior or new effective version, never a partial update. Replaying that same operation returns its original result, not another publication. Denied, invalid or stale actions do not publish; if the result is unknown, establish the original outcome before retrying.
4. Record the actual operator, time, prior and published versions, operation result and version history; preserve reasons and drafts genuinely recorded by earlier workflows. Enforce current existing authorization throughout; three-language content grants no new role or permission.
5. The App reads the effective offering in its effective language from that same business version; no per-Category App translation table needs editing for an addition or rename. An old Bill retains its Category ID, bound version and original recorded name. Confirmed translations may come only from that bound version, not a later rename or retirement. Missing historical translations retain the owner-backed Open or specifically evidenced original handling in DOC-05; do not silently rewrite history.

For new or edited display-name content, verify missing-language refusal, manual Simplified preservation, one complete publication and App readback. Separately verify authorized retirement-only of a legacy single-language Category without translation/backfill, and cross-language old-Bill display after rename/retirement, alongside the existing replay, denied/stale/failure/unknown checks. This exception does not remove an approval basis or reason elsewhere, including Rent review, or grant authority to alter C1 policy. Notification and eligible App-Copy publication permissions remain separate.

## 18. Campaign, Promotion, Coupon, Voucher, Reward, and Referral Operations

DOC-13 owns promotion, offer, referral, qualification, entitlement and Reward truth. DOC-22 may execute an expressly owner-permitted operational workflow and record approved evidence only; it does not define campaign, eligibility, placement, entitlement, Reward, approval or presentation policy.

### 18.1 Home Placement Configuration (shortcut management retired)

The Home eight-shortcut catalogue/default/order/visibility/preferences, final More entry and More management are retired by 4B. Historical records stay, not current execution/configuration authority. DOC-06B's independent Home placement/carousel, Hot Offer/Important Notice and bottom CardMore actions remain governed by their existing owners. Do not infer a replacement layout or remove services merely because an old shortcut entered them.

#### 18.1.0 Public Entrance Content Configuration

DOC-13 and other formal owners determine any public-content truth. DOC-22 may execute an expressly owner-permitted operational workflow without creating publication, placement, targeting, accessibility, timing, approval, status, route, CTA, Copy or retention requirements.

<a id="1811-pay-action-availability-configuration"></a>
#### 18.1.1 CardMore Action Availability Configuration

DOC-06B owns CardMore actions, availability and presentation. DOC-22 may not create, configure, rename, order or redirect an action; retired Request Payment remains unavailable.

### 18.2 Reminder Default Configuration

DOC-06C owns reminder behaviour and DOC-08 notification behaviour. DOC-22 may execute only an expressly owner-permitted workflow and does not define reminder timing, eligibility, channel or preference policy.

### 18.3 Retired Request Configuration

No active Request creation or delivery configuration exists. DOC-22 must not create a replacement action, delivery path, recipient model, queue or historical-runtime reader.

### 18.4 Payment Profile and Tokenized Card Configuration

DOC-06B owns route presentation, DOC-09 payment behaviour, DOC-16 the provider-controlled card-data architecture boundary and DOC-19 security controls. DOC-22 may execute an owner-permitted workflow using approved facts only; it does not define card limit, confirmation, step-up, status, lifecycle, access, audit or tokenization policy and must not expose raw PAN or card-verification values.

### 18.5 Offers Collection, Placement, and Application Configuration

DOC-13 owns Offers, eligibility, entitlement, placement truth and all promotion decisions; DOC-09 owns payment behaviour; DOC-06B owns route presentation. DOC-22 may execute only an expressly owner-permitted operational workflow using approved facts. It does not define eligibility, collection, placement, priority, targeting, application, benefit, audit, data or event requirements.

DOC-13 Sections 4.5 to 4.7, 5.5 and 6 now expressly permit the G-C10/GR-29 preparation/publication capabilities below. Implement their execution under applicable current staff authority, not as a new role or independent policy source.

| Permitted operation | Required execution and truthful preview |
| --- | --- |
| Campaign and published Offer lookup | Maintain authorized partner, Campaign/claim periods, common terms and applicable capacity. Query related Offer publications while each historical result resolves to its exact published terms. |
| Same Offer editor | Start blank, copy settings from a source batch, or load named saved settings. Save/find named settings independently of customer Offer title and approved message template. Load/copy opens a draft, not reused old codes/coupons/results. |
| Choose batch distribution BEFORE creation | Require targeted distribution OR public promotional code as its own choice, separate from route and non-coupon trigger. Retain the selected basis and trustworthy deduplicated actual recipient roster where known; public or missing-roster data cannot create an issued-account denominator. |
| Select one route | Show the relevant merchant-original/issued Checkout/direct-code inputs. Route 1 selects original-code or QR method; route 3 direct-use deadline. Validate required minimum (0 none), configured code count (0 unlimited count only), usage period, actual stock/capacity and qualifications against DOC-13. |
| Preview calculation and messages | Distinguish fee-only versus payment-amount discount and designated-card minimum with source arithmetic. Select an approved event/channel/language template under DOC-08 and preview permitted synthetic coupon amount/expiry. Preserve exact selected version at publication; no arbitrary copy or policy edit. |
| Publish or batch again | Show partner, route, separately chosen targeted/public distribution basis, changes, new terms/period, current applicable capacity and messages before confirmation. Unchanged valid terms may add a batch; changed terms/period require new publication. Preserve source batch and old results; copying does not renew expired Campaigns or reset cumulative limits. |

Publication/retry/result reconciliation must retain the original operation and actor/time/basis. Accepted Marketing Junior/Senior capabilities in Sections 4–5 apply to these operations. Exact technical permission names/representation and separately unresolved publication policy remain with their owners; no extra audience review/approval is introduced and no accepted capability is reopened.

### 18.6 Referral Program, Campaign, and Qualification Configuration

DOC-13 owns Referral, qualification, entitlement and Reward truth; DOC-06B owns route presentation; DOC-15 owns privacy; and DOC-18 owns business-recording and explainability obligations, with technical representation separately gated. DOC-22 may execute an expressly owner-permitted operational workflow only. It does not define campaign, qualification, entitlement, reward, timing, status, access, notification, audit, data or event policy.

For G-C10, staff views must show earned entitlement separately from actual claim/issue and current issuance quota. Earning, including Referral, reserves no issuance place; formal claim/issue consumes once. A full-capacity/unknown result does not justify manual duplicate issue, erased qualification or changed earned terms. Preserve claim deadline/post-issue usage rule separately from actual coupon issue/expiry. This replaces prior active entitlement-time issuance-quota assumptions, not historical records or independent owner-approved budget treatment.

### 18.7 Reward Instrument and Fulfilment Operations

DOC-13 owns Reward truth and any lifecycle outcome. DOC-22 may execute only an expressly owner-permitted operational workflow; it does not define actions, expiry, status, credential access, user notices or fulfilment policy. DOC-06B owns presentation, DOC-15 privacy, DOC-19 security and DOC-18 business-recording/explainability obligations; technical representation remains separately gated.

For DOC-13's G-C10/GR-29 scope the permitted capability is:

| Operation | Execution boundary and evidence |
| --- | --- |
| Import merchant originals | Preview requested versus valid independent codes, duplicate/rejection reasons and intended merchant/purpose. Accept only actual valid originals with merchant-required format/value; actual stock bounds issuance. New merchant-code import is normal capability, not v0.7 historical migration. |
| Generate CardMore codes and hand over | Use the published Offer and original operation; unknown/retry retrieves the same batch. For route 3 preserve actual merchant recipient, which codes were handed over and when. Protect any authorized credential delivery/export under DOC-15/19. |
| Inspect batch and coupon lineage | Show source publication/batch or earned basis, prepared/handed-over/actually issued/actually used/unconfirmed counts with their separate meanings. Inspect original operation, actual expiry and selected method without ordinary-list raw codes/QR. |
| Inspect activation or merchant use | Present original activation/deadline/display-ended facts independently of verified merchant redemption. No assumed merchant success from reveal, external return, timeout or staff assertion; no replacement opening window. |
| Inspect actual discount/refund/correction | Follow original coupon/code, quote, designated Checkout/Leg/Payment or verified zero-charge result, actual used amount and effective correction. Payment/Refund and Promotion each confirm their own results. DOC-11 Sections 10–11 govern selected-transaction partial/full principal/fee refunds. Partial restores no coupon/code use; qualifying full refund follows original scoped conditions/expiry/once. No forced across-card pro-rata or other Promotion-policy change. |
| Capacity/report query | Explain full-capacity result against original rule/unit/usage. Separate handover, issue, activation, evidenced redemption and actual discount; user-use rate needs complete deduplicated issuance roster and approved formula. Otherwise show known counts/amounts with missing-denominator limitation. Merchant cost sharing stays separate with Commercial. |

All reads and publication/import/handover/reveal/export/correction requests enforce current purpose and corresponding action scope; read authority alone grants no write/reveal right. Protect credentials and safe business history under DOC-15 Section 9.3, DOC-19 and DOC-18 Section 4.9. No staff action manufactures eligibility, merchant redemption, Payment, funded principal, Settlement or Payout. CardMore bears actual applied amount of its own accepted benefit. Show original principal/fee, actual company support/discount, card charge and same-Leg/one-Payment basis separately; accepted sponsor/terms, not code-generation origin, identify own benefits. Staff cannot manufacture provider/bank/company funds evidence or set funded truth; read actual source-qualified available-funds/Settlement/Payout and approved original support corrections under DOC-09/10/11/18. No second subsidy Payment, suppressed genuine Payment or new accounting/rail mechanism is authorized. v0.7 historical migration remains outside MVP. DOC-20 `GC10-01` to `GC10-28` and DOC-06D map evidence; technical table/field candidates, mechanisms, actual partner capability and operational readiness remain separately gated.

### 18.8 Me Route, Account-Control, and Receiving Info Configuration

`ME-ROOT` route behaviour belongs in DOC-06B. Consumer Receiving Info is retired. Account, privacy, security, notification, destination, Evidence, risk, Payout, Archive and representation requirements remain with DOC-08, DOC-10, DOC-12, DOC-14, DOC-15, DOC-18, DOC-19 and the applicable formal owner. DOC-22 may execute only a specifically owner-permitted operational workflow and cannot establish a route, status, Archive/Restore rule, profile, access rule, notification or override policy.

### 18.9 Notification Configuration and Operations

#### System Content and Actual-Sent History

Only a currently and explicitly authorized **Management** staff member or **IT** staff member may edit the owner-approved system-push content permitted by DOC-08 Section 9.2. Management is the existing staff family corresponding to the Founder's 管理員, not every Admin account and not a new super-role. Membership alone does not grant every template or action. This accepted split replaces the earlier suggestion that Operations could publish system copy; it does not rewrite the separate G-C12 Marketing capabilities below or decide the still-open general App-Copy roles in Section 18.10.

| Operation | Permitted scope and required control | Not conferred |
| --- | --- | --- |
| Draft eligible system content | Explicitly granted Management/IT action for the approved template, expression fields, language and purpose; validate current actor/object/field/action authority and preserve the draft's version/basis. | New policy, trigger, recipient, required-channel, consent, CTA intent, sensitive disclosure or arbitrary-template editing. |
| Preview | Independently recheck the preview action and use permitted synthetic variables/approved expression; deny after revocation or loss of applicable scope even if the draft remains open. | Real delivery, publication, raw customer-data preview or authority inherited solely from opening the editor. |
| Publish | Independently recheck the current publication action and approved content/compatibility; create the permitted immutable published version and retain actor, time, prior/new version and actual result. Reconcile an unknown result through the original operation before a new effect. | A second-human gate, new factor, universal approval screen, policy change or permission to overwrite issued history. |
| Read actual issued/sent history | Customer Service or Operations may inspect relevant history through an already authorized specified user/case and its permitted necessary fields, including then-used content/version and known delivery results. Other staff use only their separately approved history purpose and fields. | Global recipient lists, system template-management lists, bulk export, template edit or publication. Case read is not arbitrary send/retry authority. |

Content-edit permission does not grant all-recipient or unrestricted audit/history access. Conversely, Customer Service/Operations case-history access grants no system-content editing or global list access, whether requested from a visible menu, direct URL or API. Combined roles retain each request's distinct purpose and projection; they do not combine fields into a broader payload/export. Existing authorized identity/privacy/financial cases and Marketing's exact target-list capability retain their own owners and are not removed by this notification-specific restriction.

Draft, preview, publish and history lookup each enforce the current named actor, effective capability, purpose, object and permitted fields on the backend. Preserve then-effective expression and actual sent language/template version after later editing/rollback; current action availability and Read remain separate. Apply Section 19's safe actor/time/authority/version/result audit and DOC-15/DOC-19 restrictions without choosing permission enum IDs, tables, a provider or an additional authentication factor. This is a bounded authorized capability; the per-template/field production allowlist and exact content/locale approvals remain source-owner inputs, not permission to enable all system templates.

#### G-C12 Staff Messaging — Existing Independent Capability

Execute DOC-08's G-C12 contract in the existing notification workspace: choose approved template/channel and condition or uploaded source; maintain six menus/22 conditions and their fixed first-version mode/data limits. Current option/read/query completeness and W11/17/20/21/22 gates are not assumed enabled.

For conditional immediate send, Apply completes the formal audience; count/detail/download/send use THAT exact result. Changed definition/purpose/target/authority invalidates the current send binding and requires new Apply; late old results cannot overwrite a new draft or reopen a closed work. No second human audience-confirmation/reapproval step is added. For criteria schedules, Apply is preview only: evaluate once at due time over the full lawful scope, finish/persist formal result before dispatch, then resume the same audience. Upload uses only the valid deduplicated supplied accounts, no filter expansion/new accounts. Dispatch safety checks current authority/consent/preference/channel/dedupe, NOT the original audience predicates.

Provide rule create/edit/disable/enable/delete/history, schedule list/detail/current permitted reschedule/cancel/stop and durable per-person/channel results. Back/Drawer/tab close does not cancel submitted work; unknown response queries original operation. Stop distinguishes not-dispatched versus in-flight/not-recallable. Re-enable/revision/retry cannot reset a stable reminder episode/cycle. Incomplete query is not zero/ready and must not partially dispatch.

Template preview uses permitted variables/languages and source-approved fallback only; test-send stays in specified test scope. NotConnected channels are not success. Current system-default notifications/settings stay independent and only explicitly owner-editable settings are exposed. New Promotion/locale/typed target must preserve existing Inbox/Detail/Read/preferences and installed-App/DB/decoder compatibility; no second Inbox, fabricated account-message type or push directly executing reward/payment.

DOC-08 owns notification identity, eligibility, recipients, channels, templates, preferences and delivery. DOC-06B owns routes; domain owners own status; DOC-15 owns approved-purpose retention/access; DOC-18 owns business-recording and explainability obligations, while technical representation remains separately gated. DOC-22 may execute an expressly owner-permitted workflow and record operational evidence without defining an event, category, route, status, channel, template, schedule, provider, retention or notification mechanism.

### 18.10 Eligible App-copy publication execution

DOC-07 Section 17.1 owns the bounded publication contract for eligible already owner-approved Copy and meaning-preserving Locale Variants; DOC-16 Section 4.6 owns the reader/publication/backend architecture boundary. DOC-22 executes only that specifically authorized publication capability using applicable existing authority. This is not a universal CMS or permission to edit every App string, Semantic, Disclosure, CTA intent, workflow, permission, policy, identity approval or financial fact. Unapproved or `TBD` expression cannot be published as approved content; notification-channel expression retains DOC-08 and the open TA-21 boundary.

The permitted execution must validate publication eligibility, approved expression, supported variables/languages and App compatibility; enforce applicable permissions; publish an immutable version; and evidence readback and the actual compatible App-consumer effect. The App reader, offline cache, published snapshot and same-source read-only initial bundle are not additional editors. Unsupported or malformed content and current material content unavailable for a protected action retain DOC-07's safe handling rather than a guessed expression or silent continuation.

An owner-permitted rollback republishes permitted prior expression as a new version without overwriting history, prior terms/consent, confirmed quotes, issued notifications, evidence or authorization/acceptance bases. It must not restore content no longer lawful/approved or revive expired/revoked authority. Existing domain truth and current action/assurance checks remain authoritative; publication is not a business operation result.

Exact operational actors, roles, permissions, approval screens/procedures, activation and rollback mechanisms, API/schema, technical representation and implementation remain open under their existing owners. DOC-18 supplies business-recording and explainability obligations, not a new technical representation; DOC-20 requires later publication, negative-permission, compatible/old-App, offline/malformed, consumer-effect and versioned-rollback evidence. This section does not claim that publication, staff execution or App behavior is implemented or ready.

### 18.11 Accepted Non-Coupon Draft Workspace

The accepted promotion workspace has 優惠總覽／建立優惠／已儲存草稿 entries within existing Admin navigation, not new consumer routes. Establish two tabs editing ONE draft: 優惠設定 owns whole-draft save/publication and same-page calculation; 圖片及內容 edits the three language views and two list/detail images per language with read-only App card/detail preview. Tab/language return preserves draft/input/assets.

Draft accepts incomplete input; authorized publication validates active trigger/calculation/minimum/parameters and current allowed terms/content/version. Switching a calculation never consumes hidden stale parameters. Apply the explicit minimum/tier transitions below; hidden/removed tiers never calculate or become required active inputs. Pending image/read callbacks belong to the same draft/version/selection and cannot overwrite later replacement/removal or omitted snapshot. Preview never creates customer use, quota, Payment or publishing rights.

**Applied minimum and safe tier transitions (merged DESIGN Section 5.4).** The minimum being edited and the last APPLIED minimum are distinct draft facts, not prescribed stored fields.

| Transition | Required visible and effective outcome |
| --- | --- |
| Substantive unapplied or invalid minimum | Until a real changed minimum is applied, block dependent tier-count changes, effective calculation and publication; invalid input keeps the previous applied tier configuration. Numerically equivalent 5000 → 5000.00 is not a change and preserves all tiers. |
| Apply a changed minimum to filled tiers | Obtain confirmation; cancel preserves the prior configuration. Confirm retains selected tier count but CLEARS old rates and old boundaries, rebuilding only the first interval controlled by the new minimum; keep ordinary rate R0. M0/N0 → M5000 becomes one tier [0,5000) with required rate blank. M returning to0 makes the first upper bound editable. |
| Decrease or increase tier count | Removing a populated tier, including a stored0, requires confirmation; cancel preserves the old selection/configuration. Confirm retains surviving tiers and clears removed data; re-added tiers start with blank upper/rate. Increasing preserves existing tiers and adds blank upper/rates without destructive reset. |
| Edit one upper boundary | Change only the next lower boundary; do not automatically change another upper boundary/rate. Invalid successor width is shown and blocks publication. Any changed calculation basis invalidates the prior calculation result. |
| Switch calculation / return to old tiered draft | Keep re-editable drafts but validate/use only the active method's fields. If a minimum changed in another method, returning to the saved tiered method reconciles to the new applied minimum through the required confirmation/rebuild/cleared rates. Cancel stays in the preceding calculation; never leave a locked inconsistent new minimum/old first upper bound. Hidden tier errors cannot block a non-tiered method. |

These are functional editor outcomes, not adoption of demo JSON export/restore, local version mechanics, prototype maxima or production ordinary-rounding/content policy.

Use DOC-13's exact four-calculation and source-qualified terms/limit rules, actual ordinary pricing source and selected version. Display contribution/eligibility/unverified/unsupported-composition without inventing defaults. Senior publication/issue/send is owner-permitted, Junior remains draft/preview/test/list work. Three-language/six-image authoring is adopted structure, not prototype mandatory-three-title/fallback/media-size/code-format/1970/Monday production policy. Formal allowed language/content/media/external-link rules and template propagation scope remain owned pending choices; old coupons/quotes/results never silently acquire new terms.

## 19. Audit Logging Requirements

Preserve OPS-35 audit under DOC-18, with target reference, named actor, effective authority/purpose, time, action, prior/resulting value or version when applicable, result, applicable disclosable reason and original approval/evidence reference. Record both named people in a dual-control operation. Cover identity number reveals and identity copy access, recovery, closure, identity/privacy reviews, receipt downloads/resends, bank file download/submission, result imports, formal offer/coupon/push publication, target-list imports/downloads and staff grants/revocations. Receipt confirmation/correction includes original bank line, Gateway batches, original Payment/business reference, expected/actual amounts, discrepancy and applied rule version when applicable. Operation-audit search/read is limited to expressly authorized IT and the existing administrator capability, not all Management or a department. General staff retain only currently permitted business-case history. Named operational/Analytics-person/customer360/protected-transaction/sensitive-reveal reads and exports retain required audit; export records include filters, fields and count. Ordinary statistical charts require normal Server Log only, no extra business audit or per-view reason. IT diagnostics are environment-scoped, not customer-data authority. Use protected safe references and masking. Link permitted operational evidence through the existing Log/Error Report scope under DOC-21 without adding access authority.

Before/after and audit detail use safe source-approved representations, not full ID/credential/raw list leakage. Operation-audit access remains expressly authorized IT/existing administrator only, including direct URL/API/count/download. Management business summaries are not audit authority. Business history and existing durable Server Log/Error Report remain different evidence, neither substitutes owner truth.

OPS-35 specifically records ID-number reveal/remask and ID-copy view; recovery/closure; identity/privacy review; receipt download/reissue; bank-file download/submission/result import; Offer/coupon/push publication; list import/download; and staff grant/revoke. Retain object, actual named actor, then-authority/purpose, time/action, before-after or version, result, safe reason and original approval/evidence. General staff read permitted business histories only; operation audit and IT protected environment diagnostics have separately authorized scopes. Safe references grant no diagnostic or protected-value access.

## 20. Notifications and Escalations

## 21. Dashboard Screen Inventory

This inventory carries all 32 original staff-PRD groups after 4B supersession. IDs are source trace, not mandated page numbers, URLs, sidebar layout, demo roles, fixed counts or production parameters. Original nonconflicting requirements remain. Each workplace checks current actor/purpose/object/fields/action, distinguishes Query from Command, shows original facts and empty/error/unknown/conflict, preserves actual caller and follows DOC-20 §4.8. Transaction360 is read-only; actual actions use the authorized workplace.

### 21.1 Shared work and navigation

| Source group | Effective requirement |
| --- | --- |
| CM-FLOW-01 | Mark user→CardMore versus CardMore→economic-Payee funds. Independently show Payment confirmed, applicable bank receipt, formally issued instruction/cheque and evidenced arrival under DOC-09/10. Filters never edit state. Preserve unknown/partial/exception and historical meanings, no extra completion switch. |
| CM-NAV-01 | Save actual caller object/tab, applied search/filter/order/page, vertical/horizontal scroll, original row and available focus. A→B→C returns C→B→A; page and browser Back/forward consume one history entry. Same-page preview closes to the original row without a new history item. Concrete accessible return label names destination. Direct/bookmarked/expired/revoked source uses its permitted owning list, not fabricated history. Read/back/reload never repeats a command. |
| CM-NAV-02 | One discoverable authorized entry per work, reciprocal source/account/finance/analysis/transaction/audit links and safe legacy redirects. No resurrection of retired functions or mandated demo URL. Invalid source reference is plain text, not a guessed link. |
| CM-STATE-01 | Cross-group: recheck trusted current actor/purpose/object/field/action/version on read/query/count/reveal/submit/import/download and safe return. Demo role-switch is neither real permission proof nor two humans. Document decision, follow-up, bank receipt, Payment, Hold and payout remain separate owner facts. |
| CM-GRID-01 | Applicable source/Evidence/transaction/payout/batch lists support single-column and multi-column stable-ID sort using Shift OR an available sort control, cycling ascending → descending → cancel (including narrow-screen control), with visible priority, numeric/date ordering, null-last and stable ties. Column OR values, cross-column AND follow upper source/query; value search/count spans all scoped rows. Hide/show nonmandatory columns preserves filters; ID/selection and applicable freeze remain. Esc returns focus. Save permitted list display/sort settings; transient column filters stay transient. Table reset restores display/freeze/sort/filter but retains upper query/source. Narrow cards/scroll/keyboard remain usable. |

### 21.2 Source, document and transaction work

| Source group | Effective requirement / protected branch |
| --- | --- |
| CM-BILL-01 | Category list filter/sort stays; remove Tier column/filter/sort and acquisition-source/Tier display in overview, not underlying source/decision lineage. One overview contains ID/name/Category/amount/due, authorized recipient/destination, document/result/actual missing work and related application/payment/payout facts. Links require existing authorized objects. |
| CM-BILL-02 | C1/G1/G2 evaluate at Pay only. Add/Save neither tiers admission nor reserves payment amount/count; DOC-05/12 thresholds, Declaration, Evidence and per-transaction approval/Payout gates remain exact. Keep all evaluation reasons/input/version internally. Old PRD Save-C1 example is superseded. |
| CM-BILL-03 | Overview/list/detail share original application/transaction/Leg and sum deduplicated confirmed principal. Known no-confirmation principal may be zero; unknown actual charge/fee is not zero. Multiple parts, failed attempts and unconfirmed remainder stay distinct from bank and payout facts. |
| CM-RENT-01 | Same overview contains agreement/period/context/amount/due, authorized recipient/destination, document/review/actual missing work. Open evidence detail or same-page attachment preview and restore original row. Accepted applicable Rent proof, renewal/monthly verified baseline/material-receiving-case rules stay; no Bill Tier substitution. |
| CM-RENT-02 | Source and transaction searches resolve the same qualified relationship, with independent confirmation/bank/issued/arrival facts. Return to exact Rent overview or actual list caller. Existing accepted proof, original validity/monthly basis and prior payment authorization remain. |
| CM-TXN-01 | Source overview offers single transaction detail and an exactly source-filtered related-application list, visibly bound to complete Bill/Rent ID. Empty result retains source and Back. Source sort does not change general transaction query. Nested detail returns to that source list then overview/focus; direct source URL has authorized general-list safe Back. |
| CM-EVD-01 | Follow-up labels/notes/uploads/OCR never accept evidence or clear financial gates. Qualified owner results retain prior/source version/actor/time/basis and re-evaluate projections, not prior money. Demo simulation, role names and reason lengths do not become production policy. Restrictions after preview/file issue stop still-controlled use, not erase external results. Acceptance clears only its blocker, no extra ordinary payout approval. |
| CM-TXN-02 | Transaction360 is read-only: application, each Leg/attempt/transaction/observation/quote/allocation, source/document, settlement, bank allocation, payout/file/result and permitted receipt-delivery history. Expand business-ordered nodes with actual timestamps/actors/references; historical records show only recorded nodes. No change/refund/Hold/cheque/receipt-confirmation panel. Link to the real authorized workplace. Receipt accepted/sent is not delivery or bank/payment proof. |
| CM-TXN-03 | One Checkout application per row with expanded transaction/Leg results, authorized operational and read-only historical scopes. Combine inclusive/one-sided HK confirmation dates, full account/source/application/transaction/provider/bank/batch/case IDs, historical card product/network versus provider/wallet, Bill/Rent/Category and independent funds/follow-up filters. Query options include all credit cards, all electronic wallets, a specified wallet and no confirmed debit, using source-qualified recorded methods only; these filters do not enable a new funding method. Last4 only with another narrowing condition, never identity. Inverted dates retain prior valid result; undated items appear only without date bounds. Stable confirmation-newest/reference order; pagination/count covers whole query and query changes reset page. General/source lists remain isolated. Historical lookup creates no new work or inferred bank facts. |
| CM-TXN-04 | Actual transaction workplace may change only authorized internal reference/handler/follow-up/date/notes, not original financial or recipient facts through a setter. Separate accountable Flag, still-controllable Hold, authorized destination/cheque change and selected-transaction refund under DOC-10/11. Preserve original result/contact/approval/evidence; unknown queries original. Initial failure, post-success return, actual user refund and authorized retry differ. Historical/360 view cannot write. Ordinary refund has no reason input; exceptional bases remain. |

### 21.3 Finance, payout, cheque and reconciliation

| Source group | Effective requirement / failed or unknown path |
| --- | --- |
| CM-REC-01 | Permitted discrepancy follow-up labels are Pending review (待覆核), In progress (跟進中) and Review recorded (已記錄覆核). Each change retains the actual actor/time/previous and resulting label; the latest handler is shown. Labels describe follow-up history, not bank review/receipt confirmation, a new machine enum or privacy assignment. Retain original statement reference/platform/date/channel scope, expected/declared actual/difference/rules, candidates and exception basis when follow-up is established. Recalculate/retry uses the same original case/evidence; a new preview never overwrites first facts or closes a case. Missing/ambiguous/duplicate/no-candidate evidence is investigable without fabricated transaction or whole-difference assignment to a guessed candidate. |
| CM-REC-02 | Ordinary Finance confirms only evidenced actual receipt after current allocation/prior-match checks. Every consumer references that original fact, independently from settlement; replay returns original. Remove extra bank-reviewed checkbox/revocation. F-C01 formal-status exception, F-C02 ordinary one-Finance work and F-C03 automatic original-basis requery remain distinct. |
| CM-REC-03 | Transaction workplace hosts individual discrepancy/bank-difference follow-up; settlement/report/matching views supply evidence. Material customer-charge discrepancy preserves original values/submission, distinct authorized review/supplement/reject and new-evidence history, no self-review or direct overwrite/release. One-Finance qualified platform-fee difference is separate. Original submitter supplies requested information, no generic assignment/transfer. Flag withdrawal keeps history and receipt. |
| CM-POUT-01 | Import qualified original bank result file against effective batch/item/Processing Bank/account/source-qualified reference/amount/currency, not a manual Submitted checkbox. Preview raw sheet/line/reference/result/reason/date and matched/unmatched/duplicate/conflicting/unknown outcomes. Each reliable electronic row applies independently with current permission/prior-result checks; missing rows stay unknown. A whole unmatched file can retain follow-up. Identical reimport returns original, contradictions preserve both. Report alone is not arrival without required bank evidence. Source-backed missing-date supplementation never discharges twice. |
| CM-POUT-02 | The batch list defaults to newest creation first and searches Batch/application/transaction/Bill/Rent references and progress, showing original bank/account/channel/date/count/total/time. Own list query stays independent from worklist. After generation locate exact new Batch ID; trace original items, replacement and per-item/whole progress. No Batch Version. Earliest date/format/cutoff/calendar uses qualified source, no demo bank/date/default. |
| CM-POUT-03 | Authorized Finance downloads effective qualified bank file with exact items/count/amount/currency/references and download/redownload audit. Repeated retrieval returns same original. Formal effective generation means issued, not uploaded/debited/arrived. Manual portal has no new upload confirmation/attestation/status/totals. Superseded files are not current downloads; historic originals stay qualified history. Bank-side old-copy blocking remains unverified. |
| CM-CHQ-01 | Execute DOC-10 §7.2 authorized cheque arrangements: actual text number/leading zeroes/bank/date/payee/principal, actual sign/dispatch, pause/resume, controlled original void and clearance/debit evidence. Search progress/history/references/dates/reasons; traverse source/transaction. Route change only in transaction workplace with user consent, not Add Cheque/360. Same principal cannot be bank and cheque under concurrency. Qualified partial principal may proceed; unconfirmed remainder alone is not blanket refusal. Sent/unknown/limited original never auto-reissues/refunds. |
| CM-CHQ-02 | Statement reconciliation confirms actual prior cheque debit, not a new instruction. Show original bank/number/reference/date/currency/amount and candidates/unmatched/no-debit/duplicates/already reconciled. Use qualified book/account/number, not amount/name/date-only match. Header selects visible eligible rows; change source/search/classification clears selection. Confirm selected unchanged group atomically, manual/import same fact once; any stale member rejects group. Equal total never proves individual match; unsupported aggregate stays unknown. |
| CM-FIN-01 | Daily actual bank inflow/outflow uses respective evidenced bank dates/deduplicated allocation, separate from instructions. Selected day/list/page does not alter all-period receivable/payable. Expected unreceived net differs from actual allocation. Payable includes blocked/occupied/pending confirmed principal until real discharge/allowed adjustment; generation/issue does not reduce it. Today/overdue/ineligible lists show reasons. Finance query/list/platform/source/search change clears selection; preview then actual Generate Batch under DOC-10, not local draft or upload proof. |
| CM-FIN-02 | Independently filter inclusive/one-sided actual receipt period/Gateway; pending date is marked expected, saved exception uses declared bank date. Invalid date retains query; empty retains controls. Receipt detail shows complete original bank receipt/ALL allocations even if a lower list is filtered. Qualified platform/date/reference grouping never guesses near amounts. Differences-only narrows receipt list/subtotal, not unrelated totals. Incomplete allocations show known aggregate/candidates and unknown per-item amounts, no forced spreading. |
| CM-FIN-03 | Trace confirmed principal, actual final quote/fee/benefit, actual charge, expected/actual MDR, settlement net, bank allocation, instruction/outflow/arrival and net retention. Expected charge is final quote, not universal principal+fee. Charge difference=actual minus qualified expected; receipt difference=actual allocation minus original expected net. No fee-rate-derived MDR or double deduction. Confirm same-item net retention only with adequate evidence; preserve negative/unknown/distinct dates/later corrections. No same-day inflow-minus-all-outflow shortcut or demo rate. |

### 21.4 Overview, analytics and operation audit

| Source group | Effective requirement / purpose |
| --- | --- |
| CM-DASH-01 | Management overview retains DOC-02 four source-qualified KPIs/trends and inspectable funds/progress. Separate issued/bank debit/arrival/outstanding and overlapping groups, no false additive total. Open constituent authorized lists and restore period/metric/point on Back. Recent operation-audit widgets/details only with §19 independent authority, not all Management. |
| CM-SALES-01 | Transaction Volume/TPV counts applicable confirmed principal at each confirmation time even partial/later discrepancy. Count/payer dedup/fee and three separate averages/cohorts follow DOC-02; full-application analysis is separate. Show comparable period dates/coverage and zero-denominator reason. Chart/day/group/detail/CSV same grain/filter/currency; pagination never changes total. Read-only analytics cannot release restrictions. |
| CM-CUST-01 | Authorized named operational customer list/detail traces registration/eKYC/account state, original/latest use, cross-month churn/return, source/period/historical card or wallet and follow-up. Contact/ID/document/bank/fee/retention blocks each need purpose authority. Marketing Senior gets no new named list/customer360. ID is not searchable; last4 combines another filter, never identity. Overlapping groups explicit, zero-use/closed/incomplete history not fabricated or dropped. |
| CM-CUST-02 | Shared account/source/application/transaction and then-effective instrument facts agree across authorized consumers. Same-day separate confirmations may be two Payments/one active day/one payer. Trusted historical safe metadata only; no guessed current card or wallet funding. Historic nodes read-only; missing bank data never becomes receipt/arrival/net or operational work. Return to original source/customer row/filter. |
| CM-USE-01 | Month/group counts open same authorized operational cohort→customer360→transaction360, retaining month/group/search/not-returned filter/page/scroll/focus, original month-end versus latest facts. DOC-02's three rates and registration-instant-based 30-day interval stay. Churn uses previous-month payers absent current complete month; unfinished month provisional, no final churn list. Later return preserves old cohort. Distinct applications mean repeat consumption; cross-month Legs alone do not. Named cohort export stays deferred despite permitted named operational read. |
| CM-AUD-01 | §19 explicitly authorized IT/existing administrator only searches operation audit and read-only old/new/result/source detail. Ordinary staff retain lawful business history, not the full audit interface. Read/back/reload never replays. Revoked direct URL/API/count/download fails. History keeps then-actor/authority independent of current role. |

### 21.5 Retained operational defaults and validation

These original PRD operational defaults/required validations are effective requirements where not superseded by 4B, not demo transaction-count or bank-parameter fixtures. They add no new role, route, payment policy or physical schema.

| Work | Required operation and validation |
| --- | --- |
| Transaction list | Default 50 rows/page, options 25/50/100, explicit page navigation and current range/total. Upper query reset clears its search/filter/order, returns all authorized scope at 50 per page, page 1; table reset retains the upper/source query. Apply combined conditions on Search, trim surrounding reference whitespace and compare authorized full identifiers under the qualified identity contract, never merge similar suffixes. Sort newest confirmation then stable reference; undated last, open interval/include both dates and invalid-range preservation apply. |
| Internal transaction edit | Permitted internal reference, follow-up person/date and transaction remark only. Remark is REQUIRED, maximum 180 characters; searchable internal reference/person/remark remains within purpose. This is NOT the ordinary-refund reason field (exempt under DOC-11 Section 10). It cannot change original payee, amount, provider return or bank result. |
| Formal discrepancy submission | Actual non-fee-exception discrepancy requires reason and evidence reference; reason required, maximum 500 characters. A different authorized reviewer confirms-source-correction/request-more/reject; original submitter supplements, prior case/values/results stay. D5's permitted one-Finance platform-fee difference is the distinct exception, not removal of formal discrepancy controls. |
| Recent operations / audit | Show recent five operations only to independently audit-authorized staff, newest first with action/reference/actual actor/time and permitted old/new values; links open that event/source. Full audit defaults ten events/page, inclusive Hong Kong start/end, actor/action/related-record, event/staff/reference/reason/change search, reset/page and invalid-range preservation. Business-history-only users get no full event widget/list. |
| Customer operational list | Six calendar months including current for frequency/churn/return history, preserving data coverage. List 16 people/page; name/full-account/source/transaction search and card-last4 only with an additional narrowing condition; order by account/latest-use/confirmed principal/next due. All/repeat/returned/churn-not-returned/prepaid groups can overlap. Entire filtered group/sort/statistics spans pages. Month/purpose/card/wallet/follow-up retap or All clears that detail filter; zero transaction remains a real account without invented transaction link. |
| Monthly cohort list | Twelve people/page, name or account search (partial string versus exact complete account match), original month/group count and filtered count separately. Churn prioritizes not-yet-returned with the explicit only-not-returned filter; unfinished month has no final churn-list entry. Original cohort end/as-of and latest use/return remain distinct; registration/first-eKYC and absent values are visible only within purpose. |
| Overview trend | Preserve All dates/last 14 days/last 7 days and principal/count controls; include both endpoint calendar days, genuine no-confirmation days zero only with complete coverage. Hover/focus previews; keyboard/click point opens that exact date's constituent authorized results; keep metric/date/point on Back. Period changes do not alter independent operating-funds totals. Six operating progress groups (Ready, blocked/awaiting verification, arranged batch, bank work, outstanding cheque, arrived) derive from current facts without duplicate principal; exceptions/partial applications must stay explicit rather than forcing contradictory facts into a false aggregate. |
| Sales comparisons | Default month-to-date versus same day numbers last month; today versus yesterday, last 7 days versus preceding 7 days, last month versus preceding complete month. All dates runs from first known qualified confirmation to source-as-of. Custom same-month compares previous same dates where they exist, otherwise preceding equal-length range. Show actual two ranges; inversion retains original valid result. Change=(current−comparison)/comparison only with valid comparable coverage/nonzero denominator. Whole months align day numbers, extra dates appear only in the month having them; single day uses clear comparison. Four supported KPI series, selected day, Bill/Rent/card/wallet distribution and entire scoped count drilldown preserve original metric/group/point/scroll. Calculation explanation includes partial/difference facts under NEW confirmation-grain D2, not old excluded-confirmation policy. |
| Grid and selections | Same-browser-tab refresh retains per-list sort/hidden/frozen display settings; transient column-value filters reset. Source-specific settings stay source-qualified. Payout visible-header select/deselect affects visible eligible rows only; hidden selected rows retain count/principal with visible out-of-scope notice and clear-all. Finance query/list/platform/purpose/search changes clear selection. Cheque source/search/result-class change clears selection; selected stale cheque group fails atomically, electronic bank rows remain independently processed. |
| Cheque work | Progress cards show current counts/principal and toggle their filter on repeated selection. Search original/current cheque number, source/application/account/payee/bank/reference/pause reason; inclusive collection/cheque/sign/dispatch/clearance dates, invalid range and no-results/reset, oldest eligible date default order. Actual cheque NUMBER and DATE are required; leading zeroes retained. Signature before dispatch, no artificial pause after dispatch/arrival, resume only own pause/current gates. Physical work and bank dates versus operation timestamps remain separate. Any real format/alias/number-book uniqueness/date/sign/size limits still require qualified evidence, not demo assumptions. |

Gateway/bank upload must recognize cheque clearance together with the approved reconciliation work: preserve qualified XLS/CSV AND already-qualified XLSX support, actual original bank row and same per-cheque manual/import result. This does not select a new format or relax actual-file qualification. An authorized refund-to-user may use its applicable permitted batch/manual handling and uploaded reconciliation; preserve original references, actual results and all owner gates, not just a generic success flag.

## 22. Reporting and Export Requirements

DOC-15 owns purpose/access; the following is adopted 4B execution, not a new role. Permitted still requires current object/field/action authority. Pending is disabled. Named operational read and Analytics deidentified export are distinct.

| CSV purpose | Customer Service | Operations | Finance | Marketing | Management |
| --- | --- | --- | --- | --- | --- |
| Active user list | Original authorized purpose/fields | Not granted | Not granted | Not granted | Pending |
| Bill/Rent transactions | Per existing action | Per existing action | Permitted | Not granted | Permitted |
| Transaction overview | Not granted | Per existing action | Permitted | Not granted | Permitted |
| Actual receipt/reconciliation | Not granted | Per existing action | Permitted | Not granted | Per existing action |
| Receivable/payable | Not granted | Not granted | Permitted | Not granted | Per existing action |
| Cheque worklist | Not granted | Not granted | Permitted | Not granted | Per existing action |
| Statistical/Transaction Volume report | Not granted | Per existing action | Per existing action | Per existing action | Permitted |
| Named churn/return cohort | Not granted | Deferred | Not granted | Deferred | Deferred |

Analytics CSV contains only authorized aggregates/approved deidentified detail, no named contact/bank/full transaction identifiers. Finance operational CSV uses permitted application/transaction/provider/account/source/payee references, principal/fee/actual-charge/MDR/net/receipt/instruction/outflow/outstanding/difference/date/bank reference/Batch ID/issued/arrival/refund and recorded exception basis, excluding full card/bank account/ID/credentials. Export ALL authorized rows in applied filter and sort across pages, not page/selection only; empty result cannot export. At download recheck authority and record actor/purpose/time/filters/fields/count/result. Another held role cannot expand the current-purpose field set. Original CS CSV, exact three-field Marketing target list and bank instruction files retain separate authority; CAC/CRM/new attribution/global recipient export is not adopted.

Authorized Operations and Management may read named operational month cohorts/customer360 within approved object/field purpose. CS is specified-user, Finance relevant-transaction scope; IT technical access is not customer-data access. These reads grant no named Analytics cohort export, full protected-value export, operation-audit read, account mutation or G-C12 audience expansion.

## 23. Security and Access Control Requirements

DOC-16 owns architecture and trust-boundary requirements, DOC-15 owns approved-purpose access, masking, privacy, and retention policy, affected owners decide whether an action exists and its conditions, and DOC-19 enforces applicable security controls. DOC-22 may execute an expressly owner-permitted operational workflow only; it cannot define access, masking, reveal, credential, evidence, payment, Payout, risk, promotion, support, audit, or security policy.

## 24. Privacy and Data Handling Requirements

DOC-15 owns data classification, approved-purpose access, masking, visibility and retention requirements; DOC-18 owns business-recording, history and explainability obligations, not technical representation. DOC-22 may execute only a specifically owner-permitted workflow, presentation or retrieval using approved facts and must not establish fields, visibility, queue, reveal, export, audit, evidence, deletion or permission requirements.

For the DOC-15-owned privacy-request purpose and DOC-06A service journey, retire privacy-request assignment and transfer. Staff with current purpose-bound read permission use the shared list for that purpose and may open the exact request within their permitted request-kind and field scope. Require the corresponding action permission for review, a lawful supplement prompt, or recording a permitted correction/result and basis. Retain prior assignments as historical records under their existing access and retention rules. Customer supplement/resubmission continues that same request and current permitted prompt. Enforce current actor, purpose, authority, masking and request context at each operation; stale, competing or foreign work cannot silently apply. Protect the history under its existing access purpose and preserve actor, time and reason. Preserve original/corrected references and permitted actor/time/reason/owner/follow-up history under DOC-18 without selecting fields, machine enums or audit storage.

Staff handling does not directly set Identity Verified, reopen the cancelled customer Update Identity feature, alter financial/Evidence truth or erase prior decisions. Existing separately owner-permitted identity reset and required dual control remain; a historical `Update Required` record is not a customer capture action. Unavailable registered-channel Support may handle only its expressly permitted case and assurance, not bypass proof or read/choose a user's secret. Unknown staff/account/privacy operations retain their original reference and require authoritative reconciliation before a new effect.

Preparing or completing a privacy case is distinct from the customer's local Copy child. Current export availability, export-purpose phone/email verification, protected authenticated access and same-account/session/request/caller checks remain DOC-15/DOC-06B requirements. Staff cannot waive them or infer a saved file from a release/response. Local Copy cancellation/Back/network recovery does not cancel the persistent request. Detailed acceptance is in DOC-06D/DOC-20; native/platform and operating evidence is still required, not claimed by this execution contract.

## 25. Monitoring and Incident Response Linkage

DOC-21 owns monitoring, incident, support, escalation and closure evidence. DOC-22 may perform only an expressly owner-permitted operational action and record its approved result. It must preserve the local authoritative fact, must not treat a handoff or projection as domain truth, and must route retry, recovery, reconciliation or security concerns to the applicable DOC-16/DOC-17/DOC-18/DOC-19 and domain owners.

## 26. MVP Acceptance Criteria

Detailed acceptance and UAT evidence belong to DOC-20. This document supplies only the owner-permitted execution boundary, including Sections 17.1 and 18.10: an Admin workflow may execute an approved owner outcome or bounded publication requirement, but cannot independently create source truth, acceptance criteria, route, presentation, publication policy, notification, data, permission, audit or security requirements. Later evidence must show real readback/consumer effects and owner-permitted new-version rollback, not just a stored row or successful Save.

## 27. Open Questions

The adopted six staff families/Marketing levels, named multi-role identity, scoped Management grant/revoke, CS field access, exact Marketing download fields and F-C01/02/03 split in this document are settled. Remaining exact technical permission IDs, implementation/evidence, source readiness and explicitly pending domain policies retain their owners. They do not authorize generic access/mechanics or reopen accepted role/capability decisions, nor alter product/privacy/security/financial truth.

The bounded privacy-request execution meaning above is accepted; remaining exact roles, procedures, UI, technical representation and operating evidence are not new unresolved product votes or permission grants.

Section 18.9 settles the bounded Management/IT eligible system-content versus Customer Service/Operations specified-user/case-history split. Exact permission identifiers, per-template/field eligibility, approved expression/locales, provider/installed-App evidence and technical representation remain with their existing owners. It does not settle general App-Copy actors under Section 18.10, add global recipient access or adopt pending notification channel/timing proposals.

## 28. Revision History
| Version | Date | Summary |
| --- | --- | --- |
| 7.1.0 | 2026-12-21 | CF-0054: added all-staff interactive password+Authenticator TOTP execution reference, keeping Access/Staff/business authority, existing role scopes and per-action/dual-control exceptions separate; no new route or recovery right. |
| 7.0.0 | 2026-12-16 | 4C candidate: all 32 staff work requirements and export matrix, read-only360, current Finance/Batch/refund and restricted operation-audit execution; notifications/Promotion unchanged. |
| 6.0.0 | 2026-12-11 | Extended the existing authorized Category editor to one complete three-language business publication, preserved manual Simplified edits and original-result protection, and required version-bound App/history readback without new permissions or approval steps. |
| 5.1.0 | 2026-12-10 | Added the accepted Management/IT eligible system-content and independently checked draft/preview/publication scope, separated Customer Service/Operations purpose-bound actual-sent-history access from global lists/editing, and preserved G-C12 Marketing authority and open generic App-Copy roles. |
| 5.0.0 | 2026-12-09 | Specified direct authorized Bill Category publication and scoped staff review of the submitted Rent receiving arrangement without re-entry. |
| 4.0.0 | 2026-12-06 | Recorded Founder-adopted staff/field/action split, original-evidence Finance and cheque workflows, controlled promotion and frozen-audience notification operations plus qualified Analytics; preserved other owner gates, history and unselected implementation details. |
| 3.1.0 | 2026-12-03 | Added owner-permitted G-C10/GR-29 editor/settings/publication, code import/generation/handover and history/capacity operations, aligned Referral issue-time quota and protected activation/discount/refund reporting without new roles, policy or financial authority. |
| 3.0.0 | 2026-11-27 | Replace active privacy assignment/transfer with same-purpose shared list and current per-action enforcement. |
| 2.2.0 | 2026-11-23 | Added only owner-permitted privacy request assignment/supplement/result execution and account/support/Copy handoffs, preserving purpose, current authority, original-operation history, staff reset controls and open mechanisms without new roles, permissions or truth overrides. |
| 2.1.0 | 2026-11-20 | Added execution-only handoffs for a single editable configuration source and eligible owner-approved App Copy/Locale publication, real-consumer/readback evidence and new-version rollback while preserving open roles/permissions, owner policy and historical bases. |
| 2.0.0 | 2026-11-16 | Bounded authorized C1, specified Payout exception, distinct-person approval, CS/fee-record and manual-bank-evidence execution while retiring Instruction operations and preserving owner policy/access boundaries. |
| 1.1.0 | 2026-11-16 | Aligned current product branding and applicable current document-title references without changing product or control meaning. |
| 1.0.3 | 2026-08-27 | Limited history presentation/retrieval to specifically owner-permitted execution, with no generic Admin access or mechanics, and aligned DOC-18's business-only recording boundary. |
| 1.0.2 | 2026-08-25 | Added the reviewed DOC-17 provider-neutral External Interaction Contract to the reference and non-ownership boundary without creating Admin policy, provider capability, API, mechanism, queue, permission, status, schema, event, or implementation detail. |
| 1.0.1 | 2026-08-21 | Aligned authentication, recovery, access, status/audit, and security handoffs while preserving DOC-22 as owner-permitted execution only and creating no roles, queues, permissions, or Admin policy. |
| 1.0.0 | 2026-08-19 | Stage 11 Alignment: synchronized accepted Bills-tier, Rent, owner-handoff, projection, retention and non-invention meaning without adding implementation detail. |
| 0.25.0 | 2026-08-14 | Aligned owner-permitted Admin execution with the Stage 9-passed DOC-16 architecture, provider-controlled card-data, authoritative-owner, durable-handoff, monitoring and evidence boundaries without adding Admin policy, mechanisms, queues, statuses, permissions, schemas or providers. |
| 0.24.0 | 2026-08-12 | Reframed DOC-22 as owner-permitted operational execution only; retired Request configuration/queue meaning; and aligned Admin scope with the Payer-only baseline. |
| 0.23.0 | 2026-08-06 | Defined independent Feature Management and central Entrance Carousel Management for Promotion/Feature-only public content, including minimum Feature fields, source-reference ownership, `Use Promotion Period` and manual placement dates, one-priority-plus-manual ordering, five-item capacity, preview/publication/removal, optional-action boundaries, non-personalization, and source-change suspension/republication without inventing technical schema, events, permissions, or scheduler mechanics. |
| 0.22.0 | 2026-08-05 | Added approved Admin selection, ordering, rotation, publication-quality, and audit controls for source-owned Important Notice signals and Admin-selected Hot Offers; preserved canonical Offer truth and restriction boundaries; and established bounded DOC-06B handoffs for Home capacity, zero-state presentation, and navigation. |
| 0.21.0 | 2026-07-29 | Aligned future authentication administration with capability-aware Recovery, the Outcome/Resolution/Message/CTA separation, controlled Support recovery cases, dual approval, and explicit administrator prohibitions while leaving security and operational details TBC. |
| 0.20.0 | 2026-07-28 | Added future admin controls for the five-state identity model, prohibited direct verification/passcode bypass, required dual approval for Verified-to-Not-Verified reset, recorded reset audit fields, preserved support-assisted passcode-recovery TBCs, and added the configurable HK$3,000 step-up baseline. |
| 0.19.0 | 2026-07-28 | Added future operational controls for temporary registration attempts, authentication outcome/message/correlation lookup, account-activation conflicts, Fast Login/session handling, and approved public Entrance content while preserving DOC-07 ownership of exact IDs and messages. |
| 0.18.0 | 2026-07-27 | Added future admin and support markers for unique-primary-email conflicts, explicit provider login-method links, first-password state, final-login-method protection, and restricted-account financial-activation gates. |
| 0.17.0 | 2026-07-27 | Added future admin requirements for notification event/message/batch/source traceability, category and signal separation, lookup, templates, channels, preferences, delivery attempts, current-state actions, retention, and audit. |
| 0.16.0 | 2026-07-27 | Aligned future admin controls with defined `MORE-ROOT` catalog/default management, 8-slot maximum, protected More access, eligibility precedence, account-level preferences, current-default restore, configuration versioning, and destination-boundary protection. |
| 0.15.0 | 2026-07-27 | Added future Pay+ action availability configuration, hidden-versus-disabled rules, fixed semantic boundaries, destination-gate protection, and audit requirements. |
| 0.14.0 | 2026-07-26 | Added future per-user archive-projection, archived-obligation blocker/eligibility, current-evidence cascade, canonical-record protection, and operational audit requirements; admin restore-on-behalf remains to be defined in the full DOC-22. |
| 0.13.0 | 2026-07-26 | Added future archive-family controls, separate archive/history descriptors, sole-current-evidence protection, parent archive/restore, non-restorable expiry/history, access, retention, and audit requirements. |
| 0.12.0 | 2026-07-26 | Added future admin requirements separating canonical request lifecycle, role projections, events, evidence, readiness, linked cases, payment/payout status, and archive visibility, plus the canonical linked-case lifecycle. |
| 0.11.0 | 2026-07-23 | Added future Receiving Info method configuration, profile/proof review, readiness, version/archive, snapshot separation, payout-failure classification, linked notification, save invitation, and audit requirements. |
| 0.10.0 | 2026-07-22 | Added future operations markers for identity-provider exceptions, support-assisted recovery, cross-channel contact changes, privacy-request queues, protected exports, account-closure blockers/finality, trusted-device revocation, and optional-versus-mandatory privacy controls. |
| 0.9.0 | 2026-07-22 | Added future admin and operations markers for permanent `ME-ROOT`, protected core controls, optional-row enablement, account action-required handling, Receiving Details, archived-evidence access, reveal/privacy auditability, and the separate More shortcut-management boundary. |
| 0.8.0 | 2026-07-21 | Added future Reward operations markers for launch-supported partner/miles readiness, separate data dimensions, lifecycle and exception queues, authoritative/idempotent fulfilment, expiry configuration, hold-versus-expiry follow-up, and credential access controls. |
| 0.7.0 | 2026-07-21 | Added future Referral admin markers for entitlement-time quota reservation and terms snapshot, separate campaign/claim/use dates, idempotent claim oversight, and authorized hold/release handling for exceptional `Under Review` presentation. |
| 0.6.0 | 2026-07-21 | Added future Referral Program, campaign, role-sensitive offer, qualification, finality, quota, validity, privacy-safe review, entitlement hold/release/reversal, attribution-correction, and audit configuration markers. |
| 0.5.0 | 2026-07-20 | Added future admin markers for multi-collection Offers, primary root placement, duplicate suppression and override, per-collection priority, payment-method-sensitive application mode, highest-user-value comparison, and audit controls. |
| 0.1.0 | 2026-06-17 | Added DOC-06 reminder default configuration hooks for bill/rent reminder timing, category gating, channel linkage, and audit logging. |
| 0.2.0 | 2026-06-18 | Added future DOC-22 update markers for admin handling of DOC-06 Bills evidence detail/upload routes, evidence statuses, readiness impact, archive-not-delete behavior, prior evidence access, notifications, and audit logging. |
| 0.3.0 | 2026-07-02 | Added future DOC-22 configuration markers for DOC-06B request creation, evidence-gated request delivery, resend/reminder limits, sharing channels, and audit logging. |
| 0.4.0 | 2026-07-06 | Added future admin configuration and operations markers for DOC-06B Payment Profile route, tokenized card status, payment profile action-required handling, max 6-card payment/profile limit, default confirmation behavior, optional user-enabled payment-passcode confirmation, and audit logging. |
