<a id="payplus-controlled-glossary"></a>
# CardMore Controlled Glossary

Status: Working alignment reference

Owner: Product / Documentation Owner

Last updated: 2026-12-06
Classification: Internal

This glossary defines approved CardMore terminology. It does not replace the owning documents. When a definition changes, update the primary owner first and then this glossary.

DOC-18 remains a Draft. Earlier Stage 9 review of its business-recording, explainability, history, lineage, audit-meaning and owner-handoff boundary is preserved as provenance; this glossary reference does not confer that review result on later amendments. References to DOC-18 below do not approve schemas, fields, identifiers, machine states/events, persistence, security mechanisms, implementation, acceptance, enablement or readiness; exact technical representation remains separately gated.

## Product and Actor Terms

| Term | Canonical Definition | Primary Owner |
| --- | --- | --- |
| CardMore | A controlled application for eligible bills in the controlled catalogue (initially twelve Categories) using the tiered Evidence model plus separate Rent with mandatory attached Evidence. It is not a wallet, stored-value account, cashout, remittance, lending, or unrestricted P2P product. | DOC-01 / DOC-05 |
| Payer | The user who reviews the payment context and gives the final payment authorization. | DOC-05 / DOC-06A |
| Payee | The economic person or business intended to receive a payout. A Payee may or may not be a CardMore User; receiving destination/account is a separate matching concept. | DOC-05 / DOC-10 |
| Economic Payee Context | Factual source or transaction context identifying the economic recipient. It does not make the Payee a CardMore User or create a participant, linking, entitlement, or notification role. | DOC-05 / DOC-09 / DOC-13 |
| Non-Member Payee | A payee without a CardMore account. A payer may still create and pay a valid controlled Bill/Rent obligation to the designated destination where the applicable Evidence treatment and all other gates pass. | DOC-05 / DOC-10 |

## Obligation and Evidence Terms

| Term | Canonical Definition | Primary Owner |
| --- | --- | --- |
| Obligation | A real-world payment obligation arising from an applicable controlled Bill Category under DOC-05 or the separate Rent journey that a payer intends or is required to pay. | DOC-05 / DOC-06C |
| Bill / Fee Record | A user-facing obligation record for an accepted controlled Bill Category. | DOC-06C |
| Rent / Tenancy Record | A user-facing obligation record for rent supported by tenancy, rental, or other approved relationship evidence. | DOC-06C |
| Category Amendment | A material change to the current Category of the same Bill identity. The current Category updates, every prior Category remains material history, and CardMore does not infer the reason for the change. | DOC-05 / DOC-18 |
| Evidence | Attached Evidence: a document or approved source proving or supporting an obligation where the applicable Bill tier or mandatory-Evidence Rent rule requires or permits it. Evidence is not itself an obligation, request, or financial activity. | DOC-12 / DOC-06C |
| Evidence Set | The current supporting evidence linked to one obligation, with retained prior versions where accepted updates occur. | DOC-06C / DOC-12 |
| Evidence Status | The lifecycle or review condition of evidence, separate from bill/rent payment readiness. | DOC-12 / DOC-06C |
| Previous Evidence Version | A retained, read-only evidence version superseded by an accepted newer version. It cannot be restored or promoted over the newer version. | DOC-06C / DOC-12 |
| Payment Readiness | The user-facing condition showing whether an obligation is ready to pay, needs action, or remains under review. Evidence status may affect readiness but is not the same status. | DOC-06C |

## Payment, Funding, and Payout Terms

| Term | Canonical Definition | Primary Owner |
| --- | --- | --- |
| Bill/Rent Payable Basis | The Payment Domain's payment-facing representation of an authoritative Bill/Rent. It contains only the facts needed for Projection and Payment Obligation materialization and does not replace the Bill/Rent record. | DOC-09 |
| Projection | A recalculable, non-authoritative schedule and eligibility read model derived from the Payable Basis and confirmed payment history. | DOC-09 |
| Materialization | Demand-driven creation of a formal Payment Obligation from an eligible projected period or another approved business trigger. | DOC-09 |
| Payment Obligation | The authoritative materialized payable aggregate that owns Due Amount, Effective Coverage, Outstanding Amount, payable capacity, and active reservations. | DOC-09 |
| Checkout Workspace | The execution workspace for one payment intent scoped to exactly one Bill/Rent Payable Basis and its effective payee relationship. | DOC-09 |
| Checkout Application Reference | CardMore's stable reference to the original Checkout Workspace, shown as 交租申請編號 for Rent or 交費申請編號 for Bill, with existing aliases 交租申請號 and 交費申請號. Split funding, continuation, retry and late results retain that Checkout reference. | DOC-09 Section 17.1 |
| Checkout Target | The total obligation-applicable amount selected for one Checkout Workspace. It becomes immutable when the first Provider Submission is initiated or the first eligible original CardMore-supported zero confirmation becomes effective; the same existing Target/allocations and destination basis are committed. | DOC-09 |
| Obligation Allocation | The Checkout-owned allocation of Checkout Target value across one or more Payment Obligations from the same Payable Basis. | DOC-09 |
| Payable-Capacity Reservation | The Payment Obligation-owned reservation representing the unconfirmed portion of an associated Obligation Allocation. Funding Legs do not own duplicate reservations. | DOC-09 |
| Funding Allocation Version | One payer-reviewed version of the Checkout's funding-method allocation. A permitted change after execution begins creates a new version and does not change the locked Checkout Target or Obligation Allocations. | DOC-09 |
| Payment | The immutable confirmed financial result produced by exactly one successfully confirmed Funding Leg. It is distinct from Declaration, Evidence, Checkout, Payment Application and Payout; it is not the Checkout Workspace or its completion state. | DOC-09 |
| Payment Application | One immutable application of confirmed obligation-funded value from one Payment to one Payment Obligation. Adjustments do not rewrite it. | DOC-09 |
| Payment Instruction | Retired deliberate user-created pay-later feature, not an active object, setup/action or dedicated notification requirement. Existing Instructions route IDs retain incomplete Checkout continuation; Checkout is not renamed or converted into an Instruction. Retirement does not establish whether prior production records exist or authorize migration/readers. | DOC-09 / DOC-06B |
| Incomplete Checkout Workspace | A Checkout Workspace that has started execution but has not fully funded its immutable Checkout Target. It may be continuable, closed, or expired without rewriting confirmed Payments or Payment Applications. | DOC-09 / DOC-06B |
| Reminder | A user- or system-configured alert linked to a bill/rent/tenancy obligation. It does not itself create or authorize a payment. | DOC-06C / DOC-08 |
| Tokenized Card | A card represented by a provider-permitted token/reference and approved masked metadata. Under the canonical architecture boundary, provider-controlled capture and tokenization keep raw PAN and card-verification values outside CardMore systems unless a separately authorized Proposal changes that boundary. | DOC-09 / DOC-16 / DOC-19 |
| Payment Profile | A payer-owned reusable split-card allocation profile. It stores card ratios, not wallet value, and supports up to 6 cards for MVP. | DOC-06B / DOC-09 |
| Funding Leg | One separately authorized funding component within a Checkout Workspace. Each successfully confirmed Funding Leg produces exactly one Payment. | DOC-09 |
| Payment Attempt | One execution attempt for a Funding Leg. A Funding Leg may have multiple attempts, but failed or unconfirmed attempts produce no Payment. | DOC-09 |
| Provider Submission | The provider-neutral boundary at which a Payment Attempt is initiated toward a provider and the Checkout Target and Obligation Allocations become locked. Eligible own-zero confirmation separately locks them without a fictional provider submission. | DOC-09 |
| Provider Submission Transaction Reference | The created CardMore transaction's stable number used as merchant reference on actual positive submission; sent 商戶參考, returned merchant echo and provider-native 平台參考編號 remain separate from CardMore 交易編號. Eligible own-zero has the internal transaction number but no external submission/reference. Confirmed Payment uses the successful number without a second Payment ID; history maps old identities. | DOC-09 §§17.1–17.3 / DOC-17 |
| Provider Confirmation Event | Provider evidence evaluated under CardMore confirmation policy. Acceptance confirms the Funding Leg and produces one Payment; provider-specific mechanics remain with DOC-17. | DOC-09 / DOC-17 |
| Split-Card Payment | One obligation payment funded through sequential authorization of multiple card funding legs, subject to an MVP maximum of 6 cards. | DOC-09 |
| Payment Quote | Current payer-reviewed calculation for the same Leg and applicable version, with original principal, ordinary fee, actual benefit and resulting card charge separate. Ordinary pricing, best eligible automatic benefit and at most one permitted selected benefit run in that order. Each later stage consumes both remaining fee and remaining payer charge. | DOC-09 Section 17.4 / DOC-13 Sections 5.6, 6.4 |
| Effective Financial Adjustment | A separate downstream financial fact whose effective obligation-attributed amount reduces previously applied obligation coverage without modifying the original Payment or Payment Application. | DOC-11 / DOC-09 |
| Effective Coverage | The derived portion of a Payment Obligation's Due Amount that remains covered by confirmed Payment Applications after effective coverage-reducing adjustments. | DOC-09 |
| Outstanding Amount | The Payment Obligation's derived unpaid amount: Due Amount minus Effective Coverage. | DOC-09 |
| Settlement Ready | A DOC-10-owned internal condition indicating a confirmed Payment satisfies applicable Settlement and Payout preparation rules. It is not a generic user-facing payment label. | DOC-10 |
| Destination Snapshot | An immutable context-specific copy of approved destination information selected or entered for an obligation, Checkout, Payment, or Payout. Later source changes must not mutate it. | DOC-09 / DOC-10 / DOC-15 / DOC-18 |
| Effective Payout Destination Snapshot | The authorization-time destination snapshot frozen for a Checkout and referenced by each resulting Payment. Later Bill/Rent, payee-profile, or payout-configuration changes must not silently mutate it. | DOC-09 / DOC-10 / DOC-18 |
| Payout | CardMore's transfer of settlement-ready funds to the designated economic Payee's receiving destination. It remains distinct from Payment, Refund, case and reconciliation truth. | DOC-10 |
| Processing Bank / Receiving Bank | CardMore's enabled company disbursement bank/account versus recipient's bank; selecting processing source does not change authorized destination. | DOC-10 §7 |
| Issued / Arrived payout facts | Formal effective bank file or formally issued cheque means issued/已出賬, not debit/arrival. Company-bank records AND the item's Processing Report support electronic arrived/已到賬; actual clearance AND debit support cheque arrival. Outstanding does not reduce on issue; historical labels retain then-meaning. | DOC-10 §§10–11 |
| Shared Flow Runtime | One pure TypeScript execution core shared by App/Admin, sole writer of each independent run's progress/visits/child/return. Each end separately owns declarative definitions and local UI Schema, business drafts, Session and platform; no remote executable workflow. | DOC-16 §§4.3–4.4 |
| Payout Rail | The operational method used for Payout. FPS, cheque and EPS remain recognized Hong Kong rails subject to availability and enablement. MVP uses files and portal work with multiple enabled Processing Banks/company accounts with independently qualified formats, distinct from Receiving Banks and multiple supported Gateways, including authorized physical cheques where available. | DOC-10 Sections 7, 7.1, 10.2 / DOC-17 Section 6.3 |
| Cheque Authorization Snapshot | Authorized actual cheque payee, separately chosen postal recipient and their address, and applicable payment remark/reference. Issue and mailing are recorded separately from actual bank clearance/debit and authoritative recipient arrival. | DOC-09 Section 13 / DOC-10 Section 7.1 |
| Reconciliation | Matching payment, settlement, payout, bank, batch/API, return, and exception records to confirm financial completeness and identify differences. | DOC-10 |

## Technical Architecture Terms

| Term | Canonical Definition | Primary Owner |
| --- | --- | --- |
| Risk-Isolated Modular Architecture | A cohesive modular core by default, with a separate process, deployment, or security boundary introduced only when evidence justifies the added isolation for sensitivity, trust, failure, scaling, compliance, or operational reasons. It does not pre-commit CardMore to full microservices. | DOC-16 |
| Provider-Controlled Card-Data Boundary | The architecture boundary under which provider-controlled capture and tokenization keep raw PAN and card-verification values outside CardMore systems by default; CardMore handles only permitted token/reference values and approved masked metadata. | DOC-16 |
| Local Atomic Authority | The boundary within which one authoritative domain owner atomically commits its own state and invariants. It does not imply a single transaction across independently owned domains, providers, services, or external systems. | DOC-16 |
| Durable Cross-Boundary Handoff | An owner-approved propagation between boundaries that is durable, retryable, idempotent at the receiving boundary, correlated, auditable, recoverable, and reconcilable. It does not replace or silently rewrite the authoritative domain fact. | DOC-16 / DOC-17 / DOC-18 |
| Provider-Neutral External Interaction Contract | The reviewed DOC-17 contract for interaction evidence, separation of authority, Functional-Surface Coverage, and owner handoffs. It does not select a provider or define an API, schema, event, status, credential, security mechanism, backend, adapter, or implementation. | DOC-17 |
| External Interaction | A provider-neutral exchange, delivery, inbound observation, outbound consumer relationship, or operational interaction that may require contract evidence. It does not imply a selected provider or implemented interface. | DOC-17 |
| External Observation | A received or attempted external signal such as a return, callback, query result, file, report, delivery record, redirect, or manual upload. It is not authoritative CardMore truth by itself. | DOC-17 |
| Interaction Reference | A provider-neutral reference used for correlation or later investigation. It is not an authorization, financial result, or protected value. | DOC-17 |
| Integrity / Provenance Evidence | Evidence concerning source, completeness, correlation, timing, delivery, or limitation. It does not decide domain acceptance. | DOC-17 |
| Representation / Lineage | The business record of an observation, its source, provenance, relationship, receiving-owner assessment, history, and consequence. DOC-18 owns this reviewed business meaning; exact technical representation and correlation design remain separately gated. | DOC-18 / DOC-17 |
| Owner Evaluation | The applicable formal owner's evaluation of whether an observation is sufficient under its approved rule. DOC-17 cannot perform or pre-decide it. | Applicable formal owner / DOC-17 |
| Domain Acceptance | An owner-defined decision affecting a domain fact, separate from transport, provenance, and financial or case consequence. | Applicable domain owner |
| Financial / Case Consequence | A Payment, Payout, refund, reversal, dispute, chargeback, reconciliation, adjustment, hold, or case effect owned by the applicable domain owner. | DOC-09 / DOC-10 / DOC-11 as applicable |
| Uncertainty | A known absence, ambiguity, conflict, duplication, replay, delay, staleness, malformation, unknown origin, or unavailable observation that must remain visible rather than becoming an assumed result. | DOC-17 / applicable owner |
| Replacement / Exit Evidence | Evidence needed to retain owner accountability and recoverability when a provider or interaction pattern changes or ends. It does not guarantee portability, support, or a migration mechanism. | DOC-17 / applicable owner |
| Functional-Surface Coverage | DOC-17's provider-neutral classification of currently identified CardMore functional families as `No external interaction`, `Conditional`, `Future Decision`, or `Required Coverage`. A row does not approve a capability, provider, integration, permission, route, status, schema, or implementation. | DOC-17 |

## Business Recording and Explainability Terms

| Term | Canonical Definition | Primary Owner |
| --- | --- | --- |
| Business Recording | The obligation to preserve and explain accepted business facts, provenance, assessments, changes, historical action basis, lineage, audit meaning, and owner handoffs without prescribing a technical schema or implementation. | DOC-18 |
| Source Fact | Information supplied or observed at a source boundary before processing, assessment, or owner acceptance changes its meaning. | Applicable source/domain owner / DOC-18 |
| Processing / Extraction Result | A derived or extracted result that remains distinguishable from its source fact and from an owner's assessment or effective fact. | DOC-12 or applicable processing owner / DOC-18 |
| Owner Assessment | The applicable owner's evaluation under its accepted rule. It is separate from source/processing evidence and from any downstream consequence. | Applicable formal owner / DOC-18 |
| Effective Business Fact | The current owner-governed fact that may be relied upon for an approved business purpose, while prior material facts and the basis of change remain preserved. | Applicable formal owner / DOC-18 |
| Downstream Consequence | A separately owned Payment, Payout, Evidence, risk, case, notification, access, retention, operational, or other effect that must not be collapsed into the upstream fact or assessment. | Applicable consequence owner / DOC-18 |
| Material Fact | A business fact whose change can alter meaning, required treatment, historical action basis, or an owner handoff and therefore requires retained prior history and explainability. | Applicable domain owner / DOC-18 |
| Historical Action Basis | The facts, assessments, rules, time context, and owner decisions that explain why a material historical action was taken without rewriting that action from later knowledge. | Applicable domain owner / DOC-18 |
| Owner-Permitted History Presentation / Retrieval | A bounded business outcome in which the domain owner defines purpose and relevant history, DOC-15 permits and constrains access, DOC-19 enforces already-permitted access, DOC-22 executes only the specifically permitted operation, and DOC-21 may consume permitted operational evidence only. It does not define UI, search, roles, permissions, raw access, export, queue, workflow, or maker-checker mechanics. | Applicable domain owner / DOC-15 / DOC-18 |

## Records and Status Terms

| Term | Canonical Definition | Primary Owner |
| --- | --- | --- |
| Activity | A user-facing event or transaction lifecycle view. Global Activity is account-level; Bills Activity is limited to payment-related events for one obligation. | DOC-06B / DOC-06C |
| Bills Activity | Payment, payout/transfer, failure, return, refund, and reversal activity linked to one bill/rent/tenancy obligation. It excludes evidence lifecycle history. | DOC-06C |
| Receipt | A transaction confirmation record for a completed transaction. | DOC-08 / DOC-06B |
| Statement | A periodic or on-demand Payer account/payment summary, where defined by its formal owners; transaction recipient context may be included, but the economic Payee is not a statement-holder user role. It is not a standalone activity event. | DOC-08 / DOC-06B |
| System Status | The canonical domain state owned by the applicable domain specification. DOC-18 currently records business distinctions and history but does not supply a canonical machine-state taxonomy. | Applicable domain owner |
| User-Facing Label | Approved wording projected from a system/domain state for a specific role and surface. It must follow the status-display reference matrix. | Status display reference matrix |
| Action Required | A user-facing readiness or resolution label indicating that the user must take a permitted action. It is not one universal backend status. | Relevant domain owner |
| Under Review | A user-facing label indicating pending approved review without exposing internal risk, provider, fraud, or operational reasons. | Relevant domain owner |
| Linked Case | A support, query, dispute, or exception case associated with an obligation, payment, payout, or evidence context. Its lifecycle is `Open`, `Pending Information`, `Under Review`, `Resolved`, or `Closed` and does not replace the linked object's lifecycle state. | DOC-11 |
| Archived | A Saved/Archived visibility/history descriptor that places a saved source in Archived presentation rather than the active/current list; it does not decide readiness, hard deletion, retention expiry, or legal hold. | Relevant domain owner / DOC-15 |
| Archived Records | `ARCHIVED-ROOT`, the active Payer-only Archive parent in Me, with `ARCHIVED-BILLS-LIST` for previously Saved/current Bill/Rent sources in the Saved/Archived projection. `ARCHIVED-DOCS-LIST` is a provisional identity with no active entry or interaction contract. | DOC-06B / DOC-06C |
| Archive Projection | Payer-only Saved/Archived visibility for the same previously Saved/current authoritative Bill/Rent source, excluded from the active/current list without erasing or rewriting source, Evidence or financial history. | DOC-06B / DOC-06C / DOC-18 |
| Archived Bills & Rent | `ARCHIVED-BILLS-LIST`, the active Payer-visible list of previously Saved/current Bill/Rent sources in the Saved/Archived projection. Evidence is not a duplicate obligation. | DOC-06C |
| Archived Documents | `ARCHIVED-DOCS-LIST` is a provisional identity with no active entry or interaction contract; exact contents and presentation remain deferred. | DOC-06B / DOC-06C / DOC-12 |
| Restore Eligibility | Detailed Restore eligibility, revalidation and presentation remain deferred to their owners; DOC-10/DOC-11 blockers remain effective. No Restore policy is defined by this glossary. | DOC-06B / DOC-06C / DOC-10 / DOC-11 |

## Notification and Communication Terms

| Term | Canonical Definition | Primary Owner |
| --- | --- | --- |
| Notification Event | A stable configurable communication trigger linked to a system or domain event. It does not replace the source event or domain status. | DOC-08 |
| Notification Message | One recipient-specific communication/Inbox record created from a notification event. | DOC-08 / DOC-18 |
| Notification Batch | Optional grouping for campaign, scheduled, manual, support, or other approved multi-message activity. | DOC-08 / DOC-18 / DOC-22 |
| G-C12 Formal Audience | Complete membership frozen from immediate Apply, due-time criteria evaluation or a valid supplied list. Dispatch consumes that membership and independently checks current authorization, consent and channel safety. A complete zero audience and incomplete or unreliable evaluation carry different facts. | DOC-08 Section 11.11 |
| Notification Category | Inbox presentation grouping: `System`, `Service`, `Transaction`, or `Promotion`. It is not a lifecycle status. | DOC-08 |
| Inbox Presentation State | Recipient-specific `Unread`, `Read`, or `Archived` state. It does not change the owning domain object or resolve Action Required. | DOC-06B / DOC-08 |
| Notification Inbox | `NOTIFICATION-INBOX`, the default child screen under `NOTIFICATION-ROOT` for searching, filtering and reading permitted notification records. The adopted MVP has no Inbox Archive/Restore affordance or Archived filter; retained historical metadata is not deleted by this UI boundary. | DOC-06B / DOC-08 |
| Notification Detail | `NOTIFICATION-DETAIL`, the child screen for one permitted message, mapped domain context, and current valid action. | DOC-06B / DOC-08 |
| Notification Settings | `NOTIFICATION-SETTINGS`, the child screen for permitted channel and communication preferences. Privacy & Data remains the source for underlying consent/data-use choices. | DOC-06B / DOC-08 / DOC-15 |

## Promotion, Reward, and Referral Terms

| Term | Canonical Definition | Primary Owner |
| --- | --- | --- |
| Campaign | A governed commercial or program container that may contain multiple offers, qualification rules, budgets, dates, and audiences. | DOC-13 |
| Offer | A defined benefit proposition under a Campaign. Exact published terms remain identifiable for historical entitlements/coupons/codes/quotes/results; named reusable draft settings are not that authority. One Offer may appear in multiple discovery collections without becoming duplicate Offers. | DOC-13 |
| Offer Card | A UI component summarizing an offer. It is not a credit card, tokenized card, payment card, or route. | DOC-06B |
| Card Offer | A payment-method-sensitive offer whose eligibility depends on the selected payment card or funding leg. | DOC-13 / DOC-09 |
| Entitlement | Beneficiary-specific earned qualification and preserved terms for an approved reward. In the G-C10 routes, earning reserves no issuance place; formal claim/issue rechecks and consumes issuance quota. | DOC-13 |
| Reward Instrument | The issued coupon, voucher, partner benefit, miles item, code, or other supported reward created from an entitlement or approved issuance rule. It is not stored money. Route-3 direct codes skip entitlement/issue and are not My Rewards instruments. | DOC-13 |
| Named Offer Settings | Reusable named draft inputs selected in the same Offer editor; distinct from actual code stock, issued coupons, exact published Offer terms and a selected Message Template. No physical template table is implied. | DOC-13 |
| Message Template | Approved event/channel/language expression with permitted variables. Offer selection preserves its exact approved template/version; selection is not approval of new content or delivery policy. | DOC-08 / DOC-07 |
| Coupon / Voucher | A benefit formally issued to its account under the exact applicable Offer; its code or display method is not a transferable stored balance. | DOC-13 |
| Direct Discount Code | Route-3 CardMore-generated credential handed to a merchant for distribution and entered directly in Checkout; actual use/discount follows its original operation without coupon issuance. | DOC-13 |
| Code-use Count | Configured finite uses or 0/unlimited code uses, still constrained by current period, eligibility, stock and other capacity; not a monetary partial-use balance. | DOC-13 |
| External Coupon Activation | Route-1 deliberate confirmed consumption of one opening opportunity under its original display deadline. Activation/display-end facts do not prove merchant redemption or create another expiry policy. | DOC-13 / DOC-06B |
| Actual Benefit Application | Owner-confirmed actual promotion effect linked to exact published terms, quote and original operation/Leg/result. CardMore bears its own actual applied discount, not unused face value; valid own benefit plus genuine positive-card result or eligible explicit original own-zero confirmation supplies DOC-09's same-Leg one-Payment basis. It is not a Payment Application or bank-funds proof. | DOC-13 / DOC-02 / DOC-09 |
| Non-Coupon Benefit Trigger | Verified conditions for the selected card, trusted successful account creation using a designated business Invitation code, or a verified Discount code entered in the current Checkout. Each selects eligibility independently of the four calculation methods and existing Coupon/Voucher routes. | DOC-13 Section 4.8 |
| Promotion Batch Distribution | Targeted distribution or public promotional code, chosen before creating a permitted batch. A use rate requires a trustworthy deduplicated actual issued-recipient roster and observation scope. A public or unproven roster can support known counts and amounts with a missing-denominator explanation. | DOC-13 Section 4.8 / DOC-22 Section 18.5 |
| Principal-covering Benefit | A permitted payment-amount discount that offsets original principal without reducing that obligation principal. CardMore bears the actual amount of its own accepted benefit; original principal/fee/discount/actual card charge remain distinct. DOC-09 recognises one same-Leg Payment and principal-only Applications from the valid then-effective benefit and accepted positive-card or original own-zero result. Actual available funds/Settlement/Payout remain separately evidenced under DOC-10, not an unresolved own-benefit cost-bearer question; no rail/accounting or unprovided merchant liability is implied. | DOC-13 / DOC-02 / DOC-09 / DOC-10 |
| My Rewards | `REWARDS-ROOT`, the route managing issued reward instruments through Active and History views. | DOC-06B |
| Referral Program | CardMore's existing-user-to-new-user invitation program. Every eligible user may share a reusable user-linked code/link; campaign conditions govern qualification and reward. | DOC-13 / DOC-06B |
| Referral Attribution | The immutable normal-user relationship created when a new user completes valid registration using a referral code/link. Sharing alone creates no known recipient or invitation status. | DOC-13 / DOC-18 |
| Referral Qualification | Campaign-specific progress determining whether a referrer or referee earns the corresponding entitlement. | DOC-13 |

## Privacy, Security, and UX Terms

| Term | Canonical Definition | Primary Owner |
| --- | --- | --- |
| Primary Account Email | The unique verified email assigned to one CardMore account for account communication and supported authentication. The same primary email cannot belong to another CardMore account. | DOC-15 |
| Entrance Root | `ENTRANCE-ROOT`, the sole public unauthenticated app root with adopted Splash and immediately usable Start. Public/ineligible Start opens the temporary Login/Create sheet; a qualifying cold restart with still-valid session, current eligible account/device and configured PIN automatically opens existing Login PIN after bootstrap/authority checks without Start/chooser. Same-session live-process return follows DOC-06B's under-three-minute versus existing at/over-three-minute lock rules, not blanket every-launch PIN. These are actions/presentation, not new routes or authentication proof; no current Splash promotion-detail caller is selected. | DOC-06B |
| Login Route Family | `AUTH-LOGIN`, the existing authentication evaluation/entry family used by qualifying automatic cold entry, public Log In and other permitted callers under DOC-06B. It retains qualifying Fast Login, Full Login, secure approved-session handling and current controls; the evaluation is not a new interstitial screen or authentication authority. | DOC-06B |
| Fast Login | `AUTH-LOGIN-FAST`, the eligible remembered-account login experience using its distinct Login PIN or previously enabled OS biometric authentication. Eligibility rolls for one month from each successful login and may end earlier for approved risk, device, credential, account, or security reasons. Separately applicable optional password/recovery remains owner-governed. | DOC-06B / DOC-15 |
| Login Method | An owner-permitted account authentication method. Current Full Login uses Phone/Email OTP; eligible remembered Login PIN and optional password capabilities retain separate contexts. Google/Apple work/enablement is deferred, not global retirement of future contracts. No method creates a separate account or email-based merge. | DOC-06B / DOC-15 |
| External Login Provider Identity | The stable provider-specific Google or Apple identity linked to one CardMore account after explicit provider authentication. Matching email alone never creates or transfers this link. | DOC-15 / DOC-18 |
| Registration Attempt | A temporary pre-account record used to complete registration checks. It creates no CardMore account, does not reserve proposed identifiers, grants no login or financial rights, and creates no referral attribution. | DOC-06B / DOC-15 / DOC-18 |
| Restricted Account | A CardMore account created after successful atomic registration checks, with a unique verified primary email, at least one usable login method, and accepted Terms/Privacy, but with one or more Account Activation gates still incomplete. | DOC-05 / DOC-15 |
| Account Activation | The reusable flow for completing required phone verification, identity verification, and six-digit payment-passcode setup before payment or another financially restricted action may proceed. | DOC-06B / DOC-15 |
| Phone Verification | The reusable `ACCOUNT-PROFILE` child flow that verifies or replaces control of the account's primary phone number by SMS OTP. Hong Kong `+852` numbers are the only launch-supported numbers; Account Activation may invoke initial verification contextually. | DOC-06B / DOC-15 |
| Identity Verification | The shared `ACCOUNT-PROFILE` child for first-time/resume/processing/permitted failed retry and status. Customer Update Identity capture is cancelled; the five historical/display labels remain, including `Update Required`, without current update CTA. No voluntary re-verification; separately owner-permitted staff reset/dual control is retained. | DOC-06B / DOC-15 |
| Payment Passcode | The six-digit CardMore payer-confirmation secret used where DOC-09 or another owner requires it before payment authorization or another specifically approved sensitive control proceeds. It is not payer authorization itself, is not the login password, and is never displayed after setup. | DOC-09 / DOC-15 / DOC-19 |
| Payment Passcode Settings | The reusable `ACCOUNT-SECURITY` child flow for six-digit Set, Change, or Reset and the permitted card/payment-profile confirmation preference. Account Activation may invoke Set contextually; Reset requires fresh login reauthentication and OTP to the registered verified phone. | DOC-06B / DOC-19 |
| Authentication Outcome Type | A stable internal classification of what resulted from an authentication, registration, activation, or recovery evaluation. It is separate from persistent account status, Resolution Strategy, user-facing Message/CTA, notification, and one occurrence of the result. | DOC-06B / DOC-07 / DOC-18 |
| Resolution Strategy | The permitted next-handling decision selected after an Outcome, such as Continue, Restart, Redirect, Wait, Support, or Stop. It is not a route, status, message, CTA, or software service. | DOC-06B / DOC-07 |
| Recovery Resolution | A capability-aware Resolution Strategy for account recovery that uses only currently permitted authentication or controlled Support capabilities without exposing protected account information. | DOC-06B / DOC-15 / DOC-19 |
| Authentication Message ID | The stable identifier for approved user-facing authentication copy, disclosure level, actions, and destination behavior. Multiple internal outcomes may map to the same Message ID. | DOC-07 |
| Authentication Occurrence / Correlation ID | The unique event and flow references used to trace one authentication occurrence and related operations without exposing credentials or sensitive values. | DOC-18 |
| Nickname / Display Name | Optional editable account-profile text used for user-facing recognition. It is not a login identifier and does not change an authentication method. | DOC-06B / DOC-15 |
| Masked Display | A permitted projection that conceals sensitive values while retaining enough context for recognition. | DOC-15 |
| Sensitive Reveal | Temporary display of an approved masked value under the applicable owner control. Consumer paths use applicable payment passcode or approved reauthentication. In an approved Customer Service identity lookup, the structured ID number starts masked and the permitted eye action is named, scoped and audited, with remasking. Prohibited fields remain unavailable. | DOC-15 Section 7.1 / DOC-19 / DOC-22 Sections 4–6 |
| Material Sensitive Change | A change to existing identity, contact, security, credential, or approved destination data requiring payment passcode or approved reauthentication before route-specific controls. First-time identity verification during Account Activation is not treated as a change to an existing identity record. | DOC-15 / DOC-19 |
| Ordinary Document Access | Permitted evidence, invoice, receipt, statement, or payment-proof view/download within an authenticated approved-purpose context. It does not require an extra prompt solely because the file is opened or downloaded. | DOC-15 |
| Route | A navigable product destination or deep-link target. | DOC-06B |
| Screen | A full-page UI view rendered inside a route. | DOC-06B |
| View / Filter | A role-, state-, or criteria-based presentation inside a screen; not a separate route unless a materially different destination is required. | DOC-06B |
| Sheet / Modal | A temporary focused interaction over or within a route. | DOC-06B |
| Shortcut | A fast entry point to an owning route. It is not a feature owner. | DOC-06B |
| Route Register | The canonical destination inventory at `docs/traceability/route-register.md`. | DOC-06B / DOC-00 |
