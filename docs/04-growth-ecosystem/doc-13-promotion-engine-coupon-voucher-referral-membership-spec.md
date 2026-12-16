---
document_id: DOC-13
title: Promotion Engine, Coupon, Voucher, Referral & Membership Specification
version: 4.1.0
status: Founder Working Baseline
owner: Growth / Product
reviewers:
  - Product Lead
  - Commercial Lead
  - Finance Lead
  - Payments Lead
  - Risk Lead
  - Compliance Lead
  - Engineering Lead
  - Data Lead
  - Operations Lead
approvers:
  - Project Owner
  - Product Lead
  - Commercial Lead
  - Finance Lead
last_updated: 2026-12-16
classification: Internal
related_documents:
  - DOC-00 Documentation Governance
  - DOC-01 Product Overview & Positioning
  - DOC-02 Business Model & Unit Economics
  - DOC-03 Regulatory, PSP & Acquirer Assessment
  - DOC-04 Compliance Control Framework
  - DOC-05 Master PRD & Feature Requirement Index
  - DOC-06 User Journey, UX Flow & Service Blueprint
  - DOC-07 Content, Disclosure & User Authorization Specification
  - DOC-08 Notification, Receipt & Communication Rules
  - DOC-09 Payment Domain Architecture
  - DOC-10 Payout & Reconciliation
  - DOC-11 Refund, Cancellation & Chargeback
  - DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification
  - DOC-14 AML, Anti-Cashout, Fraud & Risk Controls
  - DOC-15 Privacy, Data Protection & Record Retention
  - DOC-16 Technical Architecture Specification
  - DOC-17 API & Third-party Integration
  - DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification
  - DOC-19 Security, Tokenization & Authentication
  - DOC-20 Testing, UAT & Go-Live Checklist
  - DOC-21 Monitoring, Incident Response & Operations Runbook
  - DOC-22 Admin Management Dashboard Operations Workflow
---

# DOC-13 - Promotion Engine, Coupon, Voucher, Referral & Membership Specification

| Document Control | Details |
| --- | --- |
| **Document ID** | `DOC-13` |
| **Title** | Promotion Engine, Coupon, Voucher, Referral & Membership Specification |
| **Version** | `4.1.0` |
| **Status** | Founder Working Baseline |
| **Owner** | Growth / Product |
| **Reviewers** | Product Lead<br>Commercial Lead<br>Finance Lead<br>Payments Lead<br>Risk Lead<br>Compliance Lead<br>Engineering Lead<br>Data Lead<br>Operations Lead |
| **Approvers** | Project Owner<br>Product Lead<br>Commercial Lead<br>Finance Lead |
| **Last Updated** | `2026-12-16` |
| **Classification** | Internal |
| **Related Documents** | DOC-00 Documentation Governance<br>DOC-01 Product Overview & Positioning<br>DOC-02 Business Model & Unit Economics<br>DOC-03 Regulatory, PSP & Acquirer Assessment<br>DOC-04 Compliance Control Framework<br>DOC-05 Master PRD & Feature Requirement Index<br>DOC-06 User Journey, UX Flow & Service Blueprint<br>DOC-07 Content, Disclosure & User Authorization Specification<br>DOC-08 Notification, Receipt & Communication Rules<br>DOC-09 Payment Domain Architecture<br>DOC-10 Payout & Reconciliation<br>DOC-11 Refund, Cancellation & Chargeback<br>DOC-12 Bill Category, Document AI/OCR & Payee Verification Specification<br>DOC-14 AML, Anti-Cashout, Fraud & Risk Controls<br>DOC-15 Privacy, Data Protection & Record Retention<br>DOC-16 Technical Architecture Specification<br>DOC-17 API & Third-party Integration<br>DOC-18 Data Model, Transaction State, Audit Event & Reporting Specification<br>DOC-19 Security, Tokenization & Authentication<br>DOC-20 Testing, UAT & Go-Live Checklist<br>DOC-21 Monitoring, Incident Response & Operations Runbook<br>DOC-22 Admin Management Dashboard Operations Workflow |

---

## 1. Purpose

This document defines CardMore promotion, coupon, voucher, discount code, card-linked offer, miles reward, referral, member-get-member, membership, and partner-offer rules.

DOC-13 exists to protect checkout, payment quotes, promotion business records, partner reconciliation, and user communication from promotion bugs, miscalculation, duplicate reward issuance, unclear eligibility, and uncontrolled campaign cost.

It defines the promotion-engine structure and core promotion business-rule and business-recording requirements. It does not approve any campaign for launch.

---

## 2. Scope and Ownership

DOC-13 owns:

- campaign, offer, rule, quote, entitlement, instrument, redemption, and fulfilment logic;
- discount, service-fee, card-linked, miles, referral, membership, and external voucher rules;
- eligibility, qualification, entitlement, usage, quota, stacking, funding, and reversal rules;
- promotion quote logic before payer authorization;
- promotion data and audit requirements at business-rule level.

DOC-13 does not own:

| Topic | Owning Document |
| --- | --- |
| MVP feature priority and PRD index | DOC-05 |
| Screen-level UX | DOC-06B, DOC-06D; checkout handoff with DOC-09 |
| User-facing wording and legal disclosure | DOC-07 |
| Notification IDs, channels, and preferences | DOC-08 |
| Payment quote and payer authorization boundary | DOC-09 |
| Payout and reconciliation | DOC-10 |
| Refund, chargeback, reversal, and clawback operations | DOC-11 |
| Fraud, AML, anti-cashout, and abuse risk-control framework | DOC-14 |
| Privacy, consent, retention, and marketing permissions | DOC-15 |
| Provider-neutral external interaction, evidence, and handoff boundary; exact provider/API/file/webhook detail remains Open under separate authority | DOC-17 |
| Business-recording, explainability, history, lineage, audit-meaning, reporting-obligation, and owner-handoff boundary; exact technical representation remains separately authorized | DOC-18 |
| Provider-controlled card-data architecture and applicable security-control boundary | DOC-16 / DOC-17; DOC-19 owns applicable security controls and PCI applicability/scope remains professionally assessed |
| Testing and go-live acceptance | DOC-20 |
| Monitoring and incident operations | DOC-21 |
| Admin dashboard workflows | DOC-22 |

---

## 3. Current Decision Baseline

| Area | Baseline |
| --- | --- |
| Promotion engine | Required as a unified rule engine; individual campaign launch remains gated. |
| Checkout impact | Promotion impact must be calculated before payer authorization and included in the payment quote. |
| Checkout continuation | Current promotion eligibility, quote, quota, budget and instrument facts must be revalidated before applicable funding submission under DOC-09. Deliberate pay-later Instruction and its feature-specific reservation behavior are retired. |
| Card-linked offers | Selected tokenized payment-card reference or gateway-returned card metadata is preferred; BIN check is supplementary. |
| Service-fee benefits | Use the approved stage-aware sequence: ordinary quote → best eligible automatic Card Offer per Leg → one selected benefit, carrying BOTH remaining fee and remaining charge. Fee-before-price shorthand applies only within an expressly approved stage; it never moves a later selected fee coupon ahead of an already applied automatic price discount. Sections 5.6/6.4 own composition and pending combinations. |
| Spending rewards | Accumulated spend rewards track entitlement, not raw card usage. |
| Issued rewards management | Reward instruments from different sources may appear together in DOC-06B `REWARDS-ROOT` under the confirmed label `My Rewards`, with independent source, instrument, role, program, campaign/offer/entitlement, and fulfilment dimensions preserved. This must not create a wallet, stored balance, transferable value, or cashout right. |
| MGM and membership | Referral/MGM and membership/tier are separate qualification modules. |
| Asia Miles | Launch-supported reward type; final provider method, account validation, API/portal/file/manual fulfilment, and reconciliation remain to be confirmed. |
| External vouchers | Launch-supported reward type; each partner method must be configured and operationally ready before activation. QR, deeplink, code, API, file, webhook, or manual fulfilment may be supported. |
| Stacking | Configurable by offer and campaign, with conservative defaults. |
| Dashboard placement | Hot Offer is a DOC-06B HOME-ROOT carousel placement. DOC-13 owns canonical Offer content and truth, including campaign, Offer, eligibility, entitlement, budget, and reversal logic; DOC-22 owns Admin Home-presentation and publication-quality controls. |
| Retained public-promotion placement | The independent `ENTRANCE-CAROUSEL` / `ENTRANCE-PROMOTION-DETAIL` contract is not globally retired, but has no adopted current Splash caller and is not a current Splash/handoff build requirement. Only approved public, non-personalized Promotion or Feature content is permitted within that retained contract; Announcement and pre-authentication personalized eligibility/user-specific claims remain excluded. DOC-13 or the applicable Promotion/Offer owner retains source truth, each formal Feature owner retains Feature truth, DOC-06B owns presentation/callers, and DOC-22 executes only expressly owner-permitted configuration. No replacement entry or relocation is selected. |
| Promotion intelligence | Promotion analytics, offer ranking, campaign measurement, and partner reporting must follow DOC-15 data-use tiers and the applicable DOC-18 business-recording, explainability, lineage, reporting-obligation, and owner-handoff boundary. |
| Coupon, voucher and direct-code decisions | Sections 4.5 to 4.7, 5.5, 6.1 to 6.3, 8.7 to 8.8, 10 and 11 implement the Founder-authorized G-C10/GR-29 handoff. The three routes, issue-time issuance quota, one external activation, selected-Leg benefit and specified refund rules replace contrary earlier active wording. Other reward types and their gates remain. |

---

## 4. Promotion-Engine Structure

CardMore should use one unified promotion engine.

```mermaid
flowchart TD
    ENGINE["Unified Growth and Promotion Engine"]

    GENERAL["General Promotion"]
    REFERRAL["Referral Program"]
    MEMBERSHIP["Membership / Loyalty Program"]

    CAMPAIGNS["Each context contains Campaigns"]
    OFFERS["Each campaign contains Offers"]
    RULES["Rule Sets<br/>Eligibility, qualification, entitlement and limits"]
    DECISION{"Benefit Decision"}

    CHECKOUT["Apply at Checkout<br/>Discount, fee waiver or special rate"]
    REWARD["Issue Reward<br/>Coupon, voucher or miles"]
    PARTNER["Partner Fulfilment<br/>QR, code, deeplink or API"]

    ENGINE --> GENERAL
    ENGINE --> REFERRAL
    ENGINE --> MEMBERSHIP

    GENERAL --> CAMPAIGNS
    REFERRAL --> CAMPAIGNS
    MEMBERSHIP --> CAMPAIGNS

    CAMPAIGNS --> OFFERS
    OFFERS --> RULES
    RULES --> DECISION

    DECISION --> CHECKOUT
    DECISION --> REWARD
    DECISION --> PARTNER
```

Each general-promotion, referral, or membership context may contain multiple campaigns. Each campaign may contain multiple offers. An offer may combine multiple rule groups and conditions; the detailed rule families remain defined in Section 5.

The diagram is a business-structure reference, not an app route map. DOC-06B separately governs how users discover offers, manage issued rewards, and enter referral functions.

### 4.1 Campaign

A campaign is the commercial container.

It defines:

- campaign purpose;
- sponsor or funding party;
- display period;
- campaign period;
- claim period, if applicable;
- usage period, if applicable;
- campaign budget;
- campaign quota;
- campaign owner;
- approval status.

Campaign type options include:

- checkout discount campaign;
- service-fee campaign;
- card partner campaign;
- coupon campaign;
- voucher campaign;
- external partner campaign;
- referral / MGM campaign;
- membership / tier campaign;
- miles / points campaign;
- partner-funded campaign;
- CardMore-funded campaign;
- mixed-funded campaign.

Campaign dates should support:

- always valid;
- fixed start/end;
- recurring period;
- manually paused or resumed;
- separate claim period;
- separate usage period;
- usage expiry based on issue date or claim date.

Campaign expiry should not automatically expire issued rewards unless configured.

### 4.2 Offer

An offer is the rule package under a campaign. A campaign may contain one or more offers.

If one campaign gives different benefits with different mechanics, timing, or fulfilment, each benefit should be a separate offer.

Example:

```text
SIM Credit Card Rent Campaign
  -> Offer A: service fee waiver
  -> Offer B: HK$150 CardMore coupon after accumulated eligible spend
```

### 4.3 Offer Type

Offer type describes the commercial nature of the offer.

Offer type options include:

- direct checkout discount;
- service fee discount;
- service fee waiver;
- special service fee rate;
- coupon issuance;
- voucher issuance;
- discount code;
- card-linked offer;
- miles / points reward;
- external partner offer;
- referral reward;
- membership / tier benefit;
- spending reward;
- consecutive usage reward;
- first-use reward.

Offer type may combine with eligibility method.

Example:

```text
Card-linked offer + service fee waiver
Referral reward + coupon issuance
Membership tier benefit + special service fee rate
Spending reward + miles reward
```

### 4.4 Application Path

Application path defines how the benefit is delivered.

| Application Path | Meaning | Example |
| --- | --- | --- |
| Direct Checkout Application | Benefit affects checkout immediately through the promotion quote. | Service fee waiver. |
| Instrument Issuance | Coupon, voucher, code, or entitlement is issued for later use. | HK$150 CardMore coupon. |
| External Partner Fulfilment | Benefit is used outside CardMore. | Restaurant QR voucher. |
| Miles / Points Fulfilment | Miles or points are recorded and credited later. | Asia Miles reward. |
| Membership Auto-Benefit | Tier benefit applies automatically or unlocks offers. | Gold tier special service fee rate. |

Card-linked fee waivers usually use Direct Checkout Application. Referral rewards and spending rewards usually use Instrument Issuance. Asia Miles rewards usually use Miles / Points Fulfilment.

### 4.5 Three Coupon, Voucher and Discount-Code Routes

Each Coupon/Voucher Offer must select exactly one of these routes before publication. A Campaign may contain Offers for different routes. These are business delivery routes, not App destinations or a replacement for the other application paths above.

| Route | Source and delivery | User operation and authoritative result |
| --- | --- | --- |
| 1. Merchant-supplied code, CardMore-issued external coupon | Validate and import the merchant's actual original codes, allocate an available code and formally issue a coupon to an eligible account. | The owner may confirm one activation using the Offer's selected original-code or QR method. Activation/display expiry is recorded separately; merchant redemption requires authorized, verifiable merchant evidence. |
| 2. CardMore-generated and issued coupon for CardMore Checkout | Prepare CardMore codes and issue a coupon under the published Offer, using an earned entitlement where applicable. | The owner claims/receives the coupon, then selects it in Checkout. Actual benefit application requires the configured verified Payment or Section 6.3 zero-charge result. Earned qualification and entitlement remain traceable. |
| 3. CardMore-generated code distributed by a merchant for direct Checkout use | Generate an actual batch, preserve which codes were handed to the specified merchant, and apply the published code rules. | The payer enters a Promotion Code / Discount Code in Checkout. This route skips entitlement and coupon issuance; retain the original code, operation, applicable Leg and actual discount. It does not create a My Rewards instrument. |

A coupon belongs to its issued account. A code is a credential for its permitted purpose; a coupon or batch reference is a retrieval reference, not automatically a usable credential. The Offer determines the route; the configured usage method determines how that coupon is used. Existing Miles, membership and other owner-approved reward paths are not converted into these three routes.

### 4.6 Published Terms, Reusable Settings and Batches

One Campaign may contain multiple Offers. Related publications of the same Offer may be grouped for lookup, but every published set of terms must be independently identifiable. Entitlements, coupons, code batches, quotes and actual benefits must resolve to the exact then-applicable publication, including relevant Campaign terms. Changing a threshold or period creates a new published setting; changing the benefit calculation or delivery route creates another Offer. This is a business-history requirement, not an identifier, field or schema selection.

The same Offer editor supports blank creation, copying settings from an earlier batch, and loading named saved settings. Copy/load creates a draft with source, reusable terms and selected message-template references; it does not copy actual old codes, users' coupons, payment results or issuance details into new results. Named settings have a distinct reusable name; the published Offer owns the customer title and effective terms. Preview the actual Offer data with an approved template and retain the selected exact template/version at publication.

Reissue first requires preview and current checks. If terms remain valid and only quantity is added, create a new batch under that publication. Changed terms or expiry require a new draft/publication before batching; an expired Campaign requires an authorized Campaign arrangement. Preserve the source-batch relationship and recheck applicable cumulative quota and budget. Copying is not renewal, approval or a capacity reset.

### 4.7 Code Stock, Counts and Periods

Merchant codes are actual inventory: validate each original code, preserve merchant-specific format/value, reject duplicates or invalid entries with reasons, and retain import, handover and allocation history. A submission of 100 with 98 valid independent codes supplies at most 98 allocatable codes. Protect original credentials under DOC-15/DOC-19; authorized retrieval does not put them in ordinary lists or notifications.

Code-use count is configurable: 0 means unlimited code uses, not unlimited stock, validity, eligibility, Campaign capacity or budget. CardMore-generated input normalization may follow an established input rule; merchant originals retain their required value/format. Independent codes must be unique within their usable scope and traceable. A code's use-count rule is not a monetary remaining balance or an extension of an issued coupon's atomic use.

Campaign participation period and claim deadline are separate from the Offer's post-issue usage duration. Formal claim/issuance preserves actual issuance time and actual expiry under the then-applicable terms. For example, two earned Offers may each issue a coupon with three months' use from its own successful claim date; an earned duration is not an already-running instrument expiry. Route 3 follows its published direct-code expiry. Two hours is an illustrative external display duration, not a fixed platform value.

---

### 4.8 Non-Coupon Trigger, Calculation and Terms Dimensions

The accepted non-coupon scope has three independent trigger meanings: (1) a Promotion whose selected card and other published conditions are verified; (2) a designated business Invitation code used in successful account creation, supported by the Registration owner's trusted original success basis; (3) a Discount code entered and verified in the current Checkout. Trigger is distinct from the four benefit calculations in Section 6.4, the three Coupon/Voucher delivery routes, and the existing General Promotion/Referral/Membership engine contexts. No coupon, entitlement, My Rewards item or merchant relationship is manufactured merely because a non-coupon quote exists.

Sharing, opening a link, entering an unverified string, completing OTP or an incomplete registration does not establish business-invitation qualification. Missing trusted registration/card facts yields unverified, not eligible. Business Invitation versus MGM coexistence, two-code entry, retroactive recognition, slot/automatic position and stacking remain with Product/Registration/Referral/Promotion under the Open questions below; the prototype's temporary automatic-candidate placement is not adopted.

Each Offer chooses one active calculation, its required units/parameters, minimum spend, eligible Bill/Rent/card scope, published version and effective period. Evaluate the selected Leg's original principal, never the whole Checkout or another card/history to satisfy its threshold. The twelve DOC-05 Bill Categories and independent DOC-06C Rent remain; unmapped prototype rental/merchant categories do not become payment categories. An actual selected card/Leg is always required. Where the Offer restricts card attributes, use trusted token/provider classification for those required attributes; BIN/display bank name is only a prefilter. All-card scope adds no classification restriction, so missing optional issuer/product metadata alone does not disqualify an otherwise verified selected card. No selected card is not eligible.

Offer publication and reusable settings preserve exact effective terms and historical relationships under Section 4.6. A template may supply or update applicable terms only through a versioned, explicitly bounded owner-permitted change; propagation to existing publications/rights remains Open, not a live edit of old coupons/quotes/results. BEFORE creating a permitted code/distribution batch, choose targeted distribution OR public promotional code as a separate business dimension from the three G-C10 routes and the three non-coupon triggers. Preserve the selected distribution basis; where targeted recipients are actually known, preserve the trustworthy deduplicated actual recipient roster. A user-use rate requires that established issued-recipient denominator and observation scope. Public codes or an unproven roster show known counts/amounts plus the missing-denominator reason, never an invented issued-account list or 0%. This choice creates no route-3 issued instrument or new formula. DOC-22 owns the accepted three-entry/two-tab shared-draft workspace; DOC-07 owns expression and DOC-08 message templates, not eligibility or calculation.

## 5. Rule Families

Rules should be grouped by purpose instead of placing every condition under generic "eligibility".

### 5.1 Eligibility Rules

Eligibility rules answer: **Can this payer, authoritative Bill/Rent source context, payment method, or transaction enter the offer?**

Common eligibility dimensions:

- payer/account status where applicable;
- KYC/KYB status;
- risk status;
- new or existing payer;
- authoritative Bill/Rent source context;
- accepted Bill Category or separate Rent context;
- economic-Payee/source-context facts where an owner-approved offer rule expressly uses them (not CardMore User or entitlement-participant status);
- evidence verification status;
- payment method;
- selected payment card or applicable split-payment funding leg;
- card scheme;
- card issuer;
- card type;
- BIN range;
- saved card status;
- membership tier;
- referral attribution or qualification status;
- campaign period;
- campaign budget or quota availability.

Card-linked eligibility should prefer the selected tokenized payment-card reference or gateway-returned card metadata. For split payment, evaluation should link to the applicable funding leg. BIN check may support pre-screening and display, but should not be the final proof for checkout discount.

### 5.2 Qualification Rules

Qualification rules answer: **What must be achieved before the user qualifies?**

Examples:

- minimum spend;
- accumulated spend;
- first eligible transaction;
- first eligible category use;
- first eligible card use;
- consecutive month usage;
- accumulated payment amount over a period;
- accumulated transaction count over a period.

Accumulated spend may consist of multiple transactions.

### 5.3 Entitlement Rules

Entitlement rules answer: **When does the user earn or become entitled to the benefit?**

Examples:

- once per calendar month;
- maximum 3 entitlements in 6 months;
- first 1,000 entitled users;
- entitlement only after payment completion;
- entitlement only after settlement;
- entitlement only after refund/chargeback risk window;
- entitlement only if accumulated spend reaches threshold.

Important rule:

```text
For spending-threshold rewards, CardMore should track whether the user has become
entitled to the benefit in the period, not whether the user has used the card in the period.
```

Example:

```text
Eligible rent payments with the same tokenized SIM credit card accumulate toward
a HK$15,000 monthly spend target. The user may use the card many times.
The user becomes entitled to the reward once the target is reached, but cannot
become entitled to that reward more than once in the same calendar month.
```

### 5.4 Benefit Rules

Benefit rules answer: **What value is given and how is it calculated?**

Benefit targets:

- checkout amount;
- bill or obligation amount;
- CardMore service fee;
- partner voucher;
- miles / points;
- membership tier benefit.

Benefit methods:

- absolute amount discount;
- percentage discount;
- special service fee rate;
- service fee percentage-point reduction;
- service fee waiver;
- fixed coupon value;
- voucher value;
- miles / points formula;
- tier upgrade or tier benefit.

Service-fee logic:

```text
Payment amount
-> normal service fee rate
-> normal service fee
-> eligible amount cap
-> special rate / rate reduction / waiver
-> final service fee
```

Within an applicable approved stage, checkout-amount discounts follow that stage's service-fee calculation unless its terms define another approved order. This shorthand cannot reorder the cross-stage ordinary quote → best automatic Card Offer → one selected benefit sequence in Section 6.4; each stage consumes BOTH actual remaining fee and remaining charge.

### 5.5 Usage / Quota Rules

Usage rules answer: **How often may an already earned or applicable benefit be used?**

Quota rules answer: **How many users, transactions, instruments, or total value may the campaign support?**

Options include:

- total campaign budget;
- total campaign quota;
- first X users;
- first X transactions;
- per-user usage limit;
- per-card usage limit;
- per-offer usage limit;
- per-instrument usage limit;
- per-day usage limit;
- per-calendar-month usage limit;
- rolling-period usage limit;
- campaign-period usage limit;
- once per user;
- once per card;
- maximum N times in X months.

For the three Coupon/Voucher routes, earning an entitlement does not consume issuance quota. Successful claim or formal issuance to the account consumes that issuance quota once, including Referral. Recheck available quota at claim; when none remains, return the full-capacity outcome ("已滿額") without issuing another coupon. Concurrent claims for the last place permit only one successful issuance. Retain earned qualification and terms even when current issuance capacity is exhausted; an entitlement is not a guaranteed reserved place.

Route 3 consumes configured direct-code uses and applicable direct-use quota when the actual discount takes effect, not at generation, merchant handover or quotation. Keep each quota's scope, period, unit and approved basis distinguishable. Where an already-authorized operation/reservation applies, its conversion to issued/used occurs once. An unconfirmed submitted operation protects the same code/coupon under its applicable rules until reconciled. This does not select a replacement no/soft/hard reservation model or revive retired Instruction reservations.

### 5.6 Stacking / Priority Rules

Stacking rules answer: **Can this benefit combine with another benefit?**

Priority rules answer: **Which benefit applies first or wins when there is a conflict?**

For clarity:

- an **offer card** is only the user-interface component used to summarize an offer;
- a **payment card** is a tokenized or newly entered credit/debit card used for funding;
- a **Card Offer** is an offer whose eligibility depends on permitted payment-card attributes;
- a **payment profile** is a saved split-card allocation template, not an individual payment card.

Options include:

- not stackable;
- stackable with selected offer types;
- stackable only within same campaign;
- stackable only across different campaigns;
- stackable with card-linked offer;
- stackable with coupon;
- stackable with membership benefit;
- stackable with referral reward;
- stackable with external voucher;
- auto-apply highest user value;
- auto-apply lowest CardMore cost;
- user selects one;
- admin-defined priority.

Recommended default:

- within an approved benefit stage, apply its fee/price rules in the defined order; across stages first select/apply the best eligible automatic Card Offer, then apply the one self-selected benefit to BOTH the preceding remaining fee and remaining payer charge. Do not move a selected fee coupon ahead of an already applied automatic price discount or rebuild remaining charge as principal plus remaining fee; Section 6.4 defines the non-coupon composition;
- only one payment-method-sensitive Card Offer may apply to each selected payment card or split-payment funding leg;
- if more than one Card Offer is eligible for the same payment card or funding leg, CardMore must automatically apply the offer with the highest user value and display the applied offer and benefit;
- highest user value means the highest approved quantified benefit for the current payment context; equal or non-directly-comparable values use a deterministic admin-configured priority until the final valuation method is specified;
- a Card Offer may auto-apply only after eligibility is confirmed against the selected payment card or applicable funding leg;
- the payer does not manually choose between competing payment-method-sensitive Card Offers;
- the applied Card Offer does not consume the separate coupon/voucher selection slot; one eligible user-selected checkout coupon, voucher, or discount code may also apply unless additional same-family stacking is explicitly approved;
- external vouchers do not reduce CardMore checkout amount unless configured as checkout-funded.

For the three routes in Section 4.5, route 1 is external use, not a Checkout discount. Routes 2 and 3 compete for the same single self-selected Checkout slot; they cannot both occupy it. The selected coupon/code applies to one designated Funding Leg, while automatically selected Card Offers retain their separate per-Leg rules.

For split-card payment, the one-best-Card-Offer rule applies independently to each funding leg. A card-sensitive benefit normally applies only to the amount funded by the eligible payment card unless the approved offer rules explicitly use the whole payment. Transaction-level caps, quotas, usage limits, and exclusions still apply across all legs.

### 5.7 Funding, Reversal, and Fulfilment Rules

Funding source options:

- CardMore-funded;
- card partner-funded;
- merchant or partner-funded;
- joint-funded;
- campaign budget-funded;
- reimbursement arrangement;
- to be confirmed.

Reversal / clawback options:

- no reversal;
- reverse on full refund;
- pro-rata reverse on partial refund;
- reverse on chargeback;
- hold reward until risk window ends;
- void unused instrument;
- restore instrument after failed checkout;
- manual review required.

Fulfilment options:

- immediate checkout application;
- issued reward management through DOC-06B `REWARDS-ROOT`;
- QR code generation;
- static partner code;
- unique partner code;
- deeplink;
- API submission;
- batch file;
- webhook confirmation;
- manual upload;
- manual partner portal.

---

## 6. Checkout Calculation and Promotion Quote

DOC-13 owns promotion calculation. DOC-09 owns final payment quote and payer authorization.

Checkout calculation sequence:

1. Start with payment amount.
2. Identify normal CardMore service fee rate.
3. Calculate normal service fee.
4. Filter eligible offers.
5. Apply qualification and entitlement rules.
6. Determine eligible amount and caps.
7. For each selected payment card or split-payment funding leg, select and auto-apply the single eligible payment-method-sensitive Card Offer with the highest user value.
8. Apply the selected Card Offer's special service fee rate, rate reduction, waiver, or other approved benefit.
9. Calculate final service fee.
10. Apply one eligible user-selected checkout coupon, voucher, or discount code where provided.
11. Apply remaining approved stacking, priority, budget, quota, and usage rules.
12. Produce promotion quote.
13. Pass promotion quote to payment quote.
14. Retain applied promotion terms, selection basis, and user-value result as business information for authorization and audit.
15. Revalidate or recalculate current promotion terms before applicable funding submission, including retained DOC-09 Checkout continuation.

After the payer selects a payment card or Payment Profile where applicable, DOC-13 owns promotion eligibility, selection, quote, and recalculation rules; DOC-09 owns payment-domain and authorization meaning; and DOC-06B owns presentation within the Checkout Workspace. The Workspace must identify the automatically applied Card Offer, allow a separate eligible coupon/voucher/discount selection, and present the recalculated fee, discount, benefit, and final total before authorization. These facts may be adaptively combined or separated within the Checkout Workspace and are not required to use one fixed screen or step. Changing the payment card, profile, funding allocation, amount, or other material eligibility input invalidates the prior promotion quote and triggers re-evaluation.

Material changes require recalculation. Material changes include payment amount, category, economic-Payee/source-context facts where an owner-approved offer rule uses them (not User or participant status), evidence status, selected card, card split, service fee, discount, campaign status, usage entitlement, or budget availability.

Retained Checkout continuation preserves historical quote meaning for audit but must not assume campaign quota, budget, coupon/voucher availability, card-linked eligibility, membership status or reward entitlement remains current. Revalidate applicable facts and present changed terms before submission under the existing owner rules.

Deliberate Payment Instruction-specific no/soft/hard reservation, configured reservation expiry and cancellation/expiry release are retired. This does not introduce a replacement reservation model or alter unrelated campaign, entitlement, issued-instrument or confirmed benefit-application truth.

Promotion quote must make the following business information distinguishable where applicable:

- promotion-quote context;
- payer and source/transaction context;
- payment-quote context;
- campaign;
- offer;
- instrument, if applicable;
- eligibility and qualification result;
- entitlement result;
- benefit target and method;
- payment amount;
- eligible amount;
- normal fee rate;
- normal service fee;
- adjusted fee rate, if applicable;
- waived or reduced fee amount;
- checkout discount amount;
- final service fee;
- total promotion impact;
- funding source and cost bearer;
- reservation and expiry meaning where applicable;
- rejection reason if not eligible.

### 6.1 Selected-Leg Coupon and Code Calculation

The payer selects one issued route-2 coupon or enters one route-3 code after selecting cards/allocation. The Offer's minimum-spend setting is required; 0 means no minimum. Evaluate it against the designated card/Leg's eligible amount, not the whole Checkout. A HK$500 minimum is not met by a designated HK$200 Leg merely because Checkout principal is HK$1,000. Re-evaluate when the card, amount, split, terms or capacity materially changes, retain the old quote, and obtain applicable review/reconfirmation of the new final quote.

Apply the eligible automatic Card Offer first, then calculate remaining service fee, then the selected coupon/code. Actual discount cannot exceed the selected Leg's eligible offset amount; unused face value is not change, transferable value or an amount for another Leg. One Checkout's self-selected benefit takes effect once.

| Benefit type | Permitted offset and example |
| --- | --- |
| Fixed service-fee discount | Offset only the eligible remaining fee and remaining payer charge: actual use is min(coupon amount, remaining fee, remaining charge). With principal HK$200 and post-Card-Offer fee HK$12/charge HK$212, a HK$50 fee coupon applies HK$12; charge remains HK$200. A prior price discount may leave charge below remaining fee; do not reconstruct it. |
| Payment-amount discount | Offset the current amount permitted by the Offer, which may include principal. With the same HK$212 pre-coupon charge, HK$50 applies HK$50 and leaves HK$162. HK$250 applies at most HK$212 and leaves HK$0; HK$38 is not change. |

Retain actual used amount/currency, original quote, applicable Checkout/Leg or Payment result, original operation and effective time. For CardMore's own coupons/direct codes this actual-used-amount scope is required. Merchant cost sharing is handled separately by Commercial; this does not select an accounting split, funding rail, tax treatment or partner reimbursement commitment.

For CardMore's own coupon/discount benefit, the Founder-set responsibility is: **「CardMore提供的折扣券，扣減的額由CardMore承擔」**. CardMore bears the actual applied discount, not unused face value. Identify this own benefit from the accepted Offer source/sponsor and published terms, not technical code-generation or distribution origin alone. Merchant-provided external benefits and unrelated partner-funded/card/direct-code campaigns retain their accepted terms; their costs are not silently reassigned.

Original obligation principal, remaining fee, actual discount and actual payer charge remain separate. With principal HK$200, fee HK$12 and own payment-amount discount HK$50, the card charge is HK$162 and CardMore bears the HK$50 benefit; the original principal is not reduced to HK$162. For fee-only coupon HK$50 against fee HK$12, actual company-borne discount is HK$12 and charge HK$200. A HK$250 own payment-amount coupon against HK$212 uses HK$212, charge HK$0, with no extra HK$38 balance or cost. Fees/non-obligation value within the benefit are never added to principal coverage. These are business values, not an accounting allocation or bank-transfer model.

DOC-09 consumes the valid, then-effective CardMore-borne benefit and actual payer-charge result as the same original Leg's confirmation basis, producing its one Payment and applicable original-principal Applications under existing conservation rules. There is no separate company Funding Leg or second subsidy Payment. Positive payer charge still requires genuine accepted provider evidence for that charge; the CardMore-covered HK$0 path uses the explicit original owner confirmation without fictitious Provider Submission/Confirmation. DOC-02 owns commercial cost meaning, DOC-18 its separate traceability, and DOC-10 actual source-qualified funds/readiness. Actual Settlement/available funds, bank execution, mechanisms and accounting/tax evidence remain necessary controls, not an unresolved question about who bears this own discount. The former R-01 commercial responsibility ambiguity is closed.

### 6.2 Actual Effect, Unknown Results and Local Authority

A quote is a calculation, not actual use. Payment confirms only its own authorized charge/result; Promotion verifies the applicable source result before recording its coupon/code use, actual discount and quota/count effect. A successful designated Leg with actual discount consumes once even when another Leg is unconfirmed. An unconfirmed designated Leg reconciles its original operation; another Leg's success does not consume its benefit.

Repeated taps, retries, notifications and late/duplicate Gateway or merchant observations must resolve to the same original issuance, activation, use or correction result. The authoritative Promotion operation checks affected coupon/code and capacity before its local result; applicable usage and coupon/source results remain consistent under local atomic authority. Cross-owner handoffs preserve original evidence, safe retry and reconciliation under DOC-16. No physical transaction, lock, event or schema mechanism is selected here.

### 6.3 Zero-Card-Charge Confirmation

When a selected Leg's final payer charge is HK$0, the payer still explicitly confirms the final quote and Payment rechecks applicable conditions. Preserve a verified original Checkout/Leg zero-charge confirmation without pretending a card charge or Gateway submission occurred. Promotion may use that verified confirmation to apply the actual benefit once. Other positive or unconfirmed Legs retain their own original execution/results.

When the whole Checkout charge is HK$0, preserve the same explicit final confirmation and original zero-charge result; do not create a Gateway submission for a part that was not submitted. Original principal, actual discount, payer charge and actual incoming/outgoing financial facts remain distinct. Unknown confirmation is recovered by querying the original operation, not issuing another coupon or increasing Gateway submissions.

Zero price or an unchecked quote alone is not confirmation. Once DOC-09 accepts the explicit original confirmation with the valid CardMore-borne benefit covering the required amount and all current gates, that same Leg is successfully confirmed and produces/returns its one Payment for its original obligation-funded principal; applicable Applications follow the existing rules. This is not Provider Confirmation, card charge, bank receipt, Settlement or Payout completion. Lock the committed Target/allocations and preserve the same destination/quote/support basis under DOC-09 even though no Provider Submission exists. Retry/reopen/late delivery returns the same result without another Payment, coupon use or company-benefit effect. Existing Bill/Rent, risk, Evidence, authorization and G1/G2 meaning remain; actual cash readiness/execution stays with DOC-10, and exact mechanisms/accounting/tax with their existing owners.

---

### 6.4 Non-Coupon Four-Calculation Contract

This accepted contract consumes the merged CF-0035 DESIGN Sections 1–4 numeric requirements, not its historical HTML/JS output or prototype settings. DOC-20 preserves the complete Set A–J, Case 01–20, D01–D07, six rate-boundary cases, six amount-threshold cases and X01–X09 reference corpus. Examples are HKD arithmetic acceptance inputs, not approved ordinary prices, enabled production rules or runtime test passes.

For the SAME Leg and allocation/terms version retain original principal P, approved ordinary-fee amount/version, current remaining fee S_in and current remaining payer charge A_in. Each stage returns S_out, A_out and its separate actual fee-reduction/price-reduction contribution, qualification/reason and terms basis. The next stage consumes BOTH outputs. A price discount can reduce A while leaving S unchanged; P + S is not a safe reconstruction of A.

| Calculation | Accepted input/qualification and result |
| --- | --- |
| Fixed actual service fee | With P at least the required minimum M, take K_fee. ONLY in an approved standalone or automatic stage, with no previous price discount AND A_in = P + S_in, may it replace the fee: S_out = K_fee; A_out = A_in − S_in + K_fee. Record the fee change; savings includes only a positive reduction. Otherwise keep the prior result and expose the unsupported combination, not a guessed clamp. A selected direct code overwriting an already applied automatic card fee remains Pending even when the money happens to match or there was no prior price discount; retain BOTH original outputs and no new effect. Higher fixed-fee publication/valuation remains Open. |
| Fixed service-fee reduction | At P at least M, D_fee = min(K_cut, S_in, A_in); S_out = S_in − D_fee; A_out = A_in − D_fee. Excess is not change or transferable value. Below M keep the preceding result and the unmet reason. |
| Specified tiered service-fee rate | Use the exact 0–4-tier contract below. Fee replacement is ONLY for an approved standalone/automatic stage and also requires no preceding price discount and A_in = P + S_in. Those numeric equalities do not authorize selected direct-code re-pricing after an applied automatic benefit: retain BOTH original outputs/Pending and do not replace its rate. |
| Incremental payment-amount reduction | At P at least M, independently include each same-Offer increment I_j whose threshold H_j is reached (P at least H_j); thresholds strictly increase. D_nominal is the sum of hit increments; D_price = min(D_nominal, A_in); S_out = S_in; A_out = A_in − D_price. Below M and reaching M but no first threshold are different zero-discount reasons. No cross-card/history aggregation or unused balance follows. |

Admin monetary/rate/threshold inputs are non-negative decimal values with at most two decimal places; invalid excess precision identifies the field rather than silently rounding/truncating. Enabled parameters are required; zero is not missing. P retains the Payment source's allowed precision and every intermediate value remains exact. Hidden/inactive calculation fields cannot affect validation or money. DOC-22 Section 18.11 owns the accepted applied-minimum/tier-editor transitions and DOC-20 Section 4.5 carries their independent acceptance; a generic confirmation cannot preserve stale rates/boundaries after an accepted reset. Formal maximum values, ordinary pricing and general currency/split rounding require their respective owners; prototype capacities are not adopted.

Non-coupon limit input structure is accepted: global/per-person caps are non-negative integers, with 0 meaning no aggregate count cap; an optional every-N day/week/month/year cap uses positive integer N and non-negative integer K. Enabled limits require their needed values and trustworthy usage; missing/unknown is not zero or usable capacity. This fixes input meanings, not a production maximum, count period or recovery policy. The precise new non-coupon period/anchor/timezone, frequency K = 0 meaning, cross-version counting, protection and restoration remain Open; prototype 1970/Monday/Hong Kong-period choices are not adopted. Settled route-3 code-use 0/unlimited and its correction are unchanged.

**Specified-rate calculation.** N is an integer from 0 to 4; M > 0 requires at least one tier. The first lower boundary is 0; with M > 0 its upper boundary is M, otherwise editable. Each interval [L_i,U_i) has width at least HK$0.01 and the next lower boundary inherits the prior upper boundary. Required R0 and enabled R_i are percentages (1.5 means 1.5%); the accepted mathematical corpus permits zero/equal/increasing/decreasing rates, rates above R0 and above 100%, without inventing a production limit or publish policy.

- If P < M or N = 0, numeric mode T0 computes the whole-principal fee P × R0 / 100; tier/tail contributions are zero. M = 0/N = 0 is a valid whole-principal mode. P < M remains INELIGIBLE: a diagnostic T0 numeric output or floor difference cannot beat another eligible Card Offer or replace its actual quote.
- Otherwise mode T1–T4 equals N. Each tier principal p_i = max(0,min(P,U_i) − L_i), tier fee f_i = p_i × R_i / 100; tail principal = max(0,P − U_last), tail fee uses R0. Whole-principal fee is zero in this mode, and all tier principals plus tail conserve P. At an upper boundary the preceding tier is full and the next added principal is zero.
- Sum the exact whole/tier/tail fees to S_raw, then floor ONCE to whole HKD for this specified-rate calculator. Do not floor each segment, truncate intermediate decimals or use a four-decimal intermediate cutoff. Case 20 is 50 + 0 + 24.99995 + 30 = 104.99995 → 104. This floor is NOT ordinary-fee, full-Checkout, split-remainder or universal-currency rounding policy.

**Stage-aware composition.** Start with the approved ordinary quote, select one best verified automatic Card Offer per Leg using the existing approved value/priority policy, then the single designated-Leg selected coupon OR direct code. An Invitation's unresolved placement is not a second self-selected slot. X04 preserves P = 100, ordinary fee 10, automatic price reduction 109: S_card = 10 but A = 1. A selected fee coupon of 10 applies only 1, giving S_out = 9/A_out = 0. X01 ordinary fee 196 → automatic fee reduction 30 → selected fee reduction 100 gives fee 66/charge 10,066. Never globally reorder the selected fee coupon to precede the automatic price stage.

Quote/re-quote retains every stage, exact version and original operation; changed card/allocation/terms invalidates the old authorizable result. A quote, preview, failed/unverified input or another Leg's success does not consume actual usage. Actual positive/own-zero confirmation, CardMore actual own-benefit responsibility, one original Leg/Payment, committed scope and actual funds/Payout separation remain Sections 6.1–6.3/DOC-09–11. Non-coupon limit periods/counters/protection/refund restoration are separately pending; do not copy settled route-3 code restoration or the prototype's period K = 0, Hong Kong/1970/Monday or other defaults into production policy.

## 7. Examples

### 7.1 Cathay Mastercard Management Fee Service Fee Waiver

Promotion:

```text
Use Cathay Mastercard to pay management fee for the first time in CardMore.
Enjoy service fee waiver on eligible amount up to HK$20,000.
```

Case:

```text
User pays HK$25,000 management fee using eligible tokenized Cathay Mastercard.
Normal CardMore service fee rate is 1.5%.
```

Structure:

```text
Campaign: Cathay Mastercard Management Fee Campaign
Offer: First-use service fee waiver
Offer Type: Card-linked offer + service fee waiver
Application Path: Direct Checkout Application
Eligibility: management fee category, first eligible CardMore use, tokenized Cathay Mastercard
Benefit: service fee waiver on eligible amount cap HK$20,000
```

Calculation:

```text
Payment amount: HK$25,000
Normal service fee: HK$25,000 x 1.5% = HK$375
Eligible capped amount: HK$20,000
Waived service fee: HK$20,000 x 1.5% = HK$300
Final service fee: HK$5,000 x 1.5% = HK$75
Final checkout total: HK$25,075
```

No coupon is issued.

### 7.2 SIM Credit Card Rent Campaign With Fee Waiver and Coupon Reward

Promotion:

```text
Use SIM credit card on CardMore to pay rent.
Enjoy service fee waiver with minimum spend HK$5,000 and eligible amount cap HK$20,000.
Receive extra HK$150 CardMore coupon if eligible spending using the same SIM credit card reaches HK$15,000.
Each user may become entitled to the campaign benefit maximum 3 times in 6 months,
and maximum once per calendar month. No consecutive spending requirement applies.
```

Structure:

```text
Campaign: SIM Credit Card Rent Campaign

Offer A: Service Fee Waiver
Offer Type: Card-linked offer + service fee waiver
Application Path: Direct Checkout Application
Eligibility: separate Rent payment context, tokenized SIM credit card
Qualification: payment amount >= HK$5,000
Benefit: service fee waiver on eligible amount cap HK$20,000

Offer B: HK$150 CardMore Coupon
Offer Type: spending reward + coupon issuance
Application Path: Instrument Issuance
Eligibility: separate Rent payment context, same tokenized SIM credit card
Qualification: accumulated eligible spend reaches HK$15,000 in entitlement period
Entitlement: not already entitled to this coupon in the same calendar month
Benefit: HK$150 CardMore coupon
```

The card may be used multiple times. The monthly coupon rule checks benefit entitlement, not card usage.

```text
Wrong: user did not use this card this month.
Correct: user has not already become entitled to this benefit this month.
```

---

## 8. Business Information and Recording Requirements

DOC-13 defines promotion business-information and recording requirements. Exact technical representation remains separately authorized.

Promotion, referral, membership, miles, external voucher, partner, card-linked eligibility, and campaign-behavior information must be classified under DOC-15. The applicable business-recording handoff must preserve data-class, sensitivity, displayability, masking, retention, owner, approved-purpose, access, audit, source, partner-sharing, consent/preference, lineage, and model-use obligations where applicable. This does not prescribe fields, schema, or storage.

DOC-13 requires the applicable business meanings to remain distinguishable: campaign, offer, rule, qualification progress, entitlement, promotion quote and reservation, benefit application, campaign usage, reward instrument, redemption or fulfilment, referral relationship, membership, partner fulfilment, budget and quota, reversal or clawback, placement exposure, and approved campaign measurement or partner reporting. This does not define an object, ledger, event, schema, or reporting representation.

### 8.1 Campaign Business Meaning

A Campaign is the commercial container. DOC-13 requires the applicable campaign meaning to distinguish its name and type, sponsor, funding source, display, campaign, claim, and usage periods, budget, quota, current campaign and approval meaning, and owner. It does not prescribe identifiers, fields, storage, or technical status representation.

### 8.2 Offer Business Meaning

An Offer is the benefit package. DOC-13 requires the applicable offer meaning to distinguish its campaign context, name and type, application path, discovery collections, approved placement and content, action and destination, benefit target and method, display priority, payment-method sensitivity, application mode, approved user value, stacking, funding source, cost bearer, and current availability meaning. It does not prescribe identifiers, fields, storage, relational design, or technical status representation.

Each offer displayed in a filterable CardMore or Partner collection must carry at least one approved category/label reference. Label values and display wording remain to be confirmed. The applicable business-recording handoff remains separate, and DOC-22 owns admin creation, localization, ordering, enablement, and audit controls.

Discovery collection rules:

- one Offer may belong to multiple discovery collections where it genuinely satisfies each collection's purpose;
- Featured / Hot is a placement flag, not a mutually exclusive offer type;
- different Offers remain distinct even when the same payment card qualifies for each;
- the same Offer should appear once on a normal `OFFERS-ROOT` rendering, using its configured primary root placement, while remaining available in every relevant complete child collection;
- an approved, audited admin override may intentionally repeat an Offer on `OFFERS-ROOT`;
- display priority is configured by collection and must remain separate from stacking or benefit-selection priority.

### 8.3 Offer Rule

Offer rules must keep the applicable rule families distinct and remain configurable.

Rule types:

- eligibility;
- qualification;
- entitlement;
- benefit;
- usage;
- quota;
- stacking;
- funding;
- reversal;
- fulfilment.

The applicable rule conditions may distinguish operator, value, amount cap, count limit, period, and current rule meaning without prescribing a field, key, or technical status representation.

### 8.4 Qualification Progress

DOC-13 requires qualification progress toward a target to remain distinguishable for accumulated spend, transaction-count, or consecutive-usage rewards. Where applicable, the business meaning identifies the relevant campaign and offer, eligible Payer/User and payment-card or Funding Leg context, category, period, qualifying amount or count, and current qualification outcome. It does not prescribe an accumulator, identifier, field, or technical status representation.

### 8.5 Benefit Entitlement

Benefit entitlement means that an eligible user has earned a benefit. DOC-13 requires the applicable entitlement meaning to distinguish campaign and offer, beneficiary, entitlement period, qualifying basis, earned outcome, issued reward where applicable, and reversal outcome. It does not prescribe identifiers, fields, timestamps, records, or technical status representation.

### 8.6 Promotion Quote and Benefit Application

Promotion quote is the pre-authorization calculation result.

The former promotion-quote reservation for a deferred Payment Instruction is retired; no active Instruction reservation, expiry or release requirement follows from it.

Benefit application is the actual confirmed use of a benefit after its configured authoritative trigger, including the bounded verified zero-charge confirmation in Section 6.3. Quotation and payer action alone do not establish it.

Current promotion quote and benefit-application meaning remain related to the applicable campaign, offer, Payer/source transaction context, Funding Leg, Payment, funding source, applied amount and reversal outcome. DOC-09 owns Payment, Funding Leg and Payment Application meaning; DOC-13 does not redefine that topology or restore a retired Instruction object.

### 8.7 Reward Instrument and Redemption / Fulfilment

Reward instrument exists only when an approved offer issues it to an eligible CardMore Payer/User under DOC-13 policy. Economic Payee status alone never creates promotion eligibility, entitlement, reward-instrument ownership, referral participation, membership status, or recipient capability.

Instrument types:

- coupon;
- voucher;
- discount code;
- external voucher;
- miles entitlement.

Redemption or fulfilment covers later use or delivery, such as checkout redemption, QR redemption, externally confirmed partner fulfilment where available, manual fulfilment, or Asia Miles crediting.

Reward meaning must not overload one category with unrelated meanings. The business requirements must preserve these independent dimensions:

| Dimension | Required Meaning | Examples |
| --- | --- | --- |
| Instrument type | What was issued and how it may be used or fulfilled. | Cash coupon, discount code, voucher, external benefit, miles entitlement. |
| Earning source | Why the user earned or received it. | Referral, spending, membership, partner campaign, approved administration. |
| Participant role | Which eligible promotion role earned the entitlement where role-sensitive. | Referrer, referee, eligible Payer/User, or not applicable; economic Payee alone is not an entitlement participant. |
| Program context | Which business program produced the entitlement. | Referral Program, membership program, partner promotion. |
| Campaign and offer source | Which approved campaign, offer, and entitlement created the instrument. | The applicable campaign, offer, and entitlement. |
| Fulfilment method | How authoritative use or delivery is confirmed. | Checkout, QR, code, partner link, externally confirmed partner fulfilment where available, manual fulfilment, miles credit. |

A referral cash coupon is therefore a cash-coupon instrument earned from referral, related to its campaign and entitlement, and marked with `referrer` or `referee` beneficiary role. These dimensions are business requirements in DOC-13; the applicable DOC-18 business-recording, explainability, history, lineage, audit-meaning, reporting-obligation, and owner-handoff boundary applies without selecting technical representation.

Issued instruments use the status-display reference matrix. Non-terminal instruments appear in DOC-06B `REWARDS-ROOT` Active view as `Available`, `Action Required`, `In Progress`, or `Under Review`; terminal instruments appear in History as `Used`, `Credited`, `Expired`, or `Reversed`. `Active` and `History` are views, not statuses. Referral claim `Issued` describes entitlement-to-instrument conversion; the issued instrument then uses the canonical reward lifecycle.

MVP instruments are single-use by default and must not create a monetary partial-use balance. A future instrument may permit a fixed count of atomic uses only where the offer rules define the count, authoritative confirmation, remaining-use presentation, reversal, and reconciliation behavior. An instrument remains non-terminal until its permitted uses are exhausted.

Viewing details, ordinary credential access/copy, or opening a partner destination does not by itself confirm merchant redemption. For route 1, the separate deliberate confirmed activation consumes the one opening opportunity under the rules below, not merchant redemption. One authoritative redemption or fulfilment outcome must determine `Used`, `Credited`, `Action Required`, or another approved lifecycle state. Duplicate taps, retries, external responses, and uncertain outcomes must not create duplicate activation or use; an unknown result must block unsafe repeated use until reconciled.

For a route-1 external coupon, publication selects one method: original-code display or time-limited QR based on a merchant-readable original/authorized credential. Detail first shows terms, original expiry and method without activation. Before confirmation, explain that successful opening consumes its single opening opportunity and will not reopen after the display window even if the merchant has not redeemed it. First successful confirmation fixes activation time and display deadline at the earlier of activation plus configured display duration and original coupon expiry. Retry, concurrent taps, disconnection or App reopen returns that same activation and deadline; none starts a new window.

CardMore may report the known facts "已啟用" (activated) or "顯示已結束" (display ended) independently of the reward lifecycle and merchant redemption. Display ending is not proof of merchant use or a new coupon-expiry policy. CardMore enforces its display window; merchant-side expiry validation requires actual supported verification capability. Authoritative merchant redemption needs authorized, verifiable evidence. Route-1 activation does not restore on CardMore Payment refund. Credential visibility still requires current ownership, authority, original operation and expiry checks under DOC-15/DOC-19; no universal screenshot prevention or partner revocation is promised.

For checkout instruments, DOC-09 owns selection after payment-card/profile choice. DOC-13 revalidates eligibility, availability, stacking, limits, and status before authorization and records consumption only at the configured authoritative result. `REWARD-DETAIL` is primarily informational and does not create a second checkout path.

A referral code/link is an attribution credential, not a reward instrument. It must be governed through the referral relationship and campaign-attribution business meaning below.

### 8.8 Referral Relationship and Qualification

Referral information must preserve separate, related business meanings for:

- referrer account;
- reusable user-linked referral code or link;
- referral campaign and separate referrer/referee offers;
- referee account after valid registration attribution;
- attribution timestamp and source context;
- qualification progress and outcome;
- referrer and referee benefit entitlements;
- beneficiary role for each entitlement;
- applicable Campaign/Offer/benefit and earned-terms snapshot, claim deadline, post-issue usage rule, actual issued expiry when issued, and issuance-quota result under Section 5.5 (not an entitlement-time reserved place);
- issued reward-instrument meaning;
- idempotent entitlement-to-instrument issuance result;
- hold, reversal, and clawback outcomes.

Sharing, copying, or displaying a referral link/QR is an action only. It does not identify a recipient or create a referral relationship. The relationship starts when an eligible new user completes registration with a valid referral code/link. The applicable DOC-18 business-recording, explainability, history, lineage, audit-meaning, reporting-obligation, and owner-handoff boundary applies without selecting technical representation.

---

## 9. Card-Linked Promotion Rules

Card-linked offer eligibility should be confirmed against the actual selected payment card and, for split payment, the applicable funding leg before payer authorization.

Preferred method:

```text
Selected tokenized payment-card reference or gateway-returned card metadata.
```

Supplementary method:

```text
BIN check for pre-screening, display, fallback, or admin configuration.
```

Card-linked rules should support:

- card scheme;
- issuer;
- card type;
- BIN range;
- selected payment-card token/reference and applicable funding-leg reference;
- payment channel;
- per-user limits;
- per-card limits;
- accumulated spend;
- entitlement period;
- eligible amount cap;
- campaign budget and quota.

For multi-card payments, the card-linked benefit should apply only to the eligible card-funded portion unless the campaign explicitly states otherwise.

---

## 10. Coupon, Voucher, Miles, Referral, and Membership Rules

DOC-06B `REWARDS-ROOT` may show issued instruments from different earning sources, including referral reward, spending reward, membership reward, or partner campaign. Source metadata and instrument type must remain preserved.

The route may combine those instruments in one list only because instrument type, earning source, participant role where applicable, program context, campaign/offer source, and fulfilment method remain separately identifiable. Referral role is not an instrument type, and a cash coupon is not inherently a referral reward.

The UI does not need to show every underlying business distinction separately. It may show a human-readable summary, key conditions, expiry, status, and expandable terms. DOC-06B owns route/screen placement; DOC-07 owns wording.

Asia Miles reward meaning should distinguish:

- mileage account number;
- account validation status where available;
- miles formula;
- eligible amount;
- pending, submitted, credited, failed, and reversed business outcomes, mapped to the approved user-facing reward labels in the status-display reference matrix;
- authoritative fulfilment that may be manual or externally evidenced where applicable.

`Failed` is a domain outcome, not a separate user-facing reward label. While the outcome is unresolved or automatically retrying, display `In Progress`; where the user can correct it, display `Action Required`; where the instrument is terminally withdrawn, display `Reversed`. The applicable DOC-18 business-recording handoff must preserve sufficient business basis for an owner-defined failure outcome and reason without exposing internal-only detail.

If auto-credit is available, DOC-08 must support app communication and notification.

Referral/MGM is separate from membership/tier:

- CardMore has one Referral Program, with one MVP campaign and support for multiple future campaigns;
- every existing CardMore user may act as a referrer without separate program enrolment;
- each campaign may define separate, role-sensitive referrer and referee offers using the same rule, entitlement, and reward-instrument structures;
- a reusable user-linked referral code does not expire by default, while campaign availability, qualification period, quotas, limits, and optional future code-validity controls remain configurable;
- a referral deeplink or QR carries an opaque referral reference and campaign context into registration; the code is displayed, prefilled, and not editable;
- ordinary registration provides optional manual referral-code entry; an invalid code may be re-entered or cleared, but successful attribution is not editable through the normal user UI after registration completes;
- the MVP has one campaign; when multiple campaigns are later enabled, manual code entry requires campaign selection before code entry;
- external sharing does not create a known invitation, recipient, or invitation status;
- referral attribution begins only when an eligible new user's restricted CardMore account is successfully created using a valid code/link; a temporary registration attempt creates no attribution and no promotion entitlement;
- referral qualification tracks the configured campaign conditions after attribution;
- referrer and referee entitlements remain separate and preserve beneficiary role;
- corresponding referrer and referee rewards may be claimed through DOC-06B Referral entitlement screens; beneficiary role remains preserved, while issued instruments use the same canonical reward records and statuses as `REWARDS-ROOT` and `REWARD-DETAIL`;
- membership tracks usage-oriented tier, payment volume, transaction count, consecutive usage, tier status, and benefits.

Both modules may issue normal reward instruments into `REWARDS-ROOT`.

Referral campaign conditions must be configurable. DOC-13 owns condition and entitlement meaning; the applicable DOC-18 business-recording handoff and DOC-22 owner-permitted Admin-execution boundary apply without allocating a technical signal/event contract or execution mechanism. Exact MVP condition values and payment/risk finality remain to be configured.

Referral qualification user-facing outcomes may be summarized as `In Progress`, `Qualified`, `Not Qualified`, and `Under Review`. Referral reward entitlement and issued-instrument states must reuse the canonical promotion/reward status model rather than define a second referral-only status family. DOC-06B owns the child-screen projections `Available to Claim`, `Issued`, `Expired`, and `Reversed`; internal processing is not a persistent user-facing status.

For each role-sensitive entitlement:

- earning records the entitlement, not an issuance-quota reservation; successful claim/formal issue rechecks and consumes issuance quota once under Section 5.5, including the full-capacity outcome when no place remains;
- preserve the applicable Campaign, published Offer, benefit, claim deadline, usage-duration rule and user-facing earned terms so later edits do not silently alter them; actual coupon issue time and expiry are established at successful issue under that preserved rule;
- campaign participation end, claim deadline, and issued-reward usage expiry are separate lifecycle dates;
- campaign end stops new participation or attribution as configured but does not remove a valid earned entitlement;
- claim must revalidate current ownership, claimability, applicable hold/finality gates, deadline, and prior issuance without rerunning ordinary historical qualification;
- one entitlement may create at most one canonical reward instrument, and duplicate, concurrent, retried, or uncertain submissions must not create duplicate issuance and must preserve the existing outcome;
- after successful claim, issued-reward usage and fulfilment remain governed through `REWARDS-ROOT` and `REWARD-DETAIL`, not Referral claim history.

`Under Review` is not a normal Referral Rewards tab or claim-processing label. If an authorized administrator holds an already-claimed entitlement or issued reward, DOC-06B may show the affected History item as inactive with `Under Review` until resolution. The hold, release, reversal, permissions, reasons, and audit trail remain subject to DOC-22 and the applicable DOC-18 business-recording handoff; internal reasons must not be exposed to the user.

Membership conversion ratios and tier formulas remain to be confirmed.

---

## 11. Refund, Reversal, Chargeback, and Clawback

Promotion treatment must be traceable. The following G-C10 Coupon/Voucher rules are settled and supersede generic configurable/proportional treatment for this scope; they do not select chargeback, Miles, membership or earning-payment clawback policy.

| Case | Required promotion consequence |
| --- | --- |
| Refund one confirmed card Payment | Under DOC-11 §§10–11, select the transaction for partial or full refund with its principal/fee choice. Partial refund does not restore coupon/code use. Qualifying full refund of the original benefit-using transaction retains the original restoration conditions below; unselected cards keep their result. |
| Fully refund the designated coupon-using card | After DOC-11/Payment verifies the effective refund, correct the original actual discount and restore the original route-2 coupon once with its original expiry. If already expired, preserve restoration history but present current expiry truth. |
| Refund only another card | Correct that card's applicable facts; do not restore the coupon used by the unrefunded card. |
| Fully refund the route-3 code-using charge | Correct the original actual discount and restore one finite code use once against the original operation, retaining original expiry. Count-0/unlimited codes retain correction history without inventing finite capacity or an issued coupon. |
| Cancel/correct a HK$0 part | Use the approved original cancellation/correction result and actual benefit history. Record a bank refund only if one actually occurred. Zero charge is not bank money returned. |
| Route-1 external coupon | Preserve activation, display and evidenced merchant use; CardMore Payment refunds do not restore its opening opportunity or external coupon use. |
| Refund the earlier qualifying payment that earned a coupon | This is a separate earning relationship. Apply the published Offer and existing DOC-13/DOC-11 effective qualification/entitlement correction rules; do not confuse it with refund of the later coupon-using card. |

Expiry controls new issuance/claim/direct use/display under the applicable original periods; it does not erase handover, issuance, use or correction history. Outside the settled scope above, remaining policy must define whether to:

- release reserved rewards after failed checkout;
- restore coupon after cancellation before payment;
- reverse discount after full refund;
- pro-rate discount after partial refund;
- claw back referral reward after chargeback;
- hold miles or referral reward until settlement or risk window ends;
- cancel external voucher after issuance, if partner supports it;
- adjust partner reimbursement after reversal.

Operational handling belongs in DOC-11 and DOC-22.

G-C10 acceptance is mapped through `GC10-01` to `GC10-28` in DOC-20 and affected UX coverage in DOC-06D. This baseline records accepted requirements, not runtime passes. The Founder-authorized source is `CardMore-G-C10-Coupon-Voucher-Handoff.md`, SHA-256 `029eb33673310a8d9912b91e32a419b72b03dfbe4a57cb49d55cac55644fa067`; its technical tables are candidates only and RentSmart v0.7 is reference only. Existing historical records retain their then-effective basis.

---

## 12. Risk, Compliance, Privacy, and Security Boundaries

Promotion features must not create wallet, stored-value, cashout, arbitrary transfer, or unrestricted reward balance behavior unless separately assessed and approved. `REWARDS-ROOT` is only a display and management surface for issued reward instruments.

Controls should address:

- coupon brute force;
- duplicate claims;
- referral self-invite;
- referral farming;
- fake accounts;
- card offer abuse;
- multi-card promotion gaming;
- refund or chargeback abuse;
- external voucher resale;
- negative-margin campaign exposure;
- misleading disclosure;
- partner data leakage;
- miles account personal data.

DOC-14 owns risk-control framework, risk routing, and abuse handling boundaries. Privacy, consent, and partner sharing remain with DOC-15; the provider-neutral external-interaction boundary with DOC-17; the business-recording, explainability, history, lineage, audit-meaning, reporting-obligation, and owner-handoff boundary with DOC-18; mechanism-neutral security enforcement with DOC-19; monitoring with DOC-21; and owner-permitted Admin execution with DOC-22. Final thresholds remain with their applicable owner.

Promotion data must not be used as a back door for unrestricted profiling, raw user-level partner data sharing, offsite advertising activation, credit scoring, insurance underwriting, or sensitive evidence-based targeting. Offer ranking, placement targeting, campaign lift measurement, and partner reporting should use the minimum necessary data, respect consent and preference rules, preserve lineage, and prefer aggregated or de-identified outputs where partner visibility is needed.

---

## 12.1 Dashboard and Placement Boundaries

DOC-06B owns current Home presentation. Its eight-shortcut grid/More management is retired; the former grid-relative Hot Offer position is obsolete, not a new placement/order/targeting/eligibility rule. Independent Offer and Home controls remain unchanged; no replacement layout is selected.

For promotion-related dashboard placement:

- DOC-13 defines campaign, offer, rule, eligibility, entitlement, budget, quota, fulfilment, reversal, and partner-funding behavior;
- DOC-06B defines user-facing dashboard placement and route relationship;
- DOC-08 defines communication, notification, inbox, and message-channel boundaries;
- DOC-15 defines consent, personalization, targeting, data classification, and partner-sharing boundaries;
- DOC-22 defines `AdminHomePresentationEnabled`, fixed/random Home ordering, rotation interval, publication-quality control, and audit workflow without owning or changing canonical Offer truth.

The canonical Home visibility contract is:

> Home may present an Offer when `AdminHomePresentationEnabled` is true, except where an explicit canonical legal, privacy, permission, masking, or prohibited-content restriction forbids presentation. Offer status, validity, and redemption eligibility do not themselves block Home display.

DOC-13 publishes canonical Offer identity, content, status, validity, redemption eligibility, and available-action truth. An Admin-selected Home placement may contain an Offer in any canonical status, including not-started, active, expired, used-up, paused, or non-redeemable. HOME-ROOT does not filter the selection by status, validity, redemption eligibility, or an inferred display-eligibility value. `SourceHomeDisplayEligible` and a separate multi-gate Home formula do not exist.

Admin placement does not alter, suppress, reinterpret, or falsify canonical Offer truth. DOC-13 supplies the current canonical status and available-action truth presented through `OFFER-DETAIL`. The fact that an Offer is selected for Home presentation does not establish eligibility, validity, reservation, entitlement, redemption availability, budget availability, or checkout application.

DOC-13 owns canonical Offer content and truth and supplies the applicable content for presentation. DOC-22 owns publication and Admin quality controls. Retrieval and other source-domain failures retain their owning-domain classification.

DOC-06B is the sole normative owner of HOME-ROOT card and CTA routing, maximum cap, zero state, fixed/random ordering presentation, fresh-entry reshuffle, rotation interval, stop/resume interaction, reduced-motion treatment, focus, and accessible carousel behavior. DOC-22 owns the corresponding Admin configuration controls without owning or changing canonical Offer truth.

The legal, privacy, permission, masking, and prohibited-content exceptions above remain canonical restrictions. Offer eligibility, status, validity, and redemption eligibility must not be repurposed as additional Home visibility gates.

If future AI or model-assisted ranking is used outside the approved Admin-selected Home ordering, DOC-13 should define business eligibility and benefit rules, while DOC-15 defines permitted data use. Where applicable, business-recording, explainability, lineage, reporting-obligation, and owner-handoff treatment remains subject to DOC-18 without selecting model, feature, event, or technical representation. It must not silently replace the approved Home contract. Human review or approval should remain available for sensitive campaign categories, partner-funded targeting, and exception handling.

### 12.1.1 Public Entrance Source and Placement Timing Boundary

DOC-06B's current `ENTRANCE-ROOT` is the adopted Splash with Start/public choices or eligible remembered-session PIN verification, not an advertisement Carousel or public-detail entry. The retained public-promotion component/detail capability and the controls below do not require the current coding handoff to build that former pre-login flow or its placement-management surface. There is no adopted current Splash caller and this correction selects no replacement entry, relocation or global feature retirement. Existing source records, configuration facts and placement histories remain preserved under their owners.

Within the retained independent contract, public placement remains separate from Promotion and Offer business truth. DOC-13 or the applicable Promotion/Offer owner supplies the current canonical Promotion or Offer identity, period, validity, eligibility, entitlement, available-action, content and other business meaning; each Feature retains its formal business-truth owner. DOC-06B owns the applicable component/detail presentation and any permitted caller. DOC-22 may execute only the expressly owner-permitted Feature Management/placement workflow without becoming a business-truth, route, presentation or policy owner. Mere existence of these retained controls creates no current Splash publication or implementation obligation.

For a Promotion source, central Entrance Carousel Management provides a `Use Promotion Period` checkbox:

- when checked, the Entrance placement follows the current canonical Promotion period and manual `Display From` / `Display To` values are read-only;
- when unchecked, the administrator enters separate `Display From` and `Display To` values for Entrance placement.

For a Feature source, `Display From` and `Display To` are manually managed and `Use Promotion Period` does not apply. These controls govern Entrance placement only. They do not create or redefine Promotion validity, eligibility, entitlement, available-action truth, campaign, Offer, Feature meaning, or any user-specific right. Activity or feature dates shown to the user remain source content and are not silently replaced by Entrance placement dates.

Entrance placement may reference zero or one action already approved by the applicable source and route owners. Placement must not invent, broaden, or reinterpret an action or destination.

A referenced Promotion or Offer source that is withdrawn, no longer authorized for public display, prohibited by an applicable legal, privacy, permission, masking, or content restriction, or materially changed after the placement's last approved preview/publication requires the associated Entrance placement to be suspended. Suspension removes the item from active Entrance presentation without deleting the canonical source record or historical placement evidence. Return requires updated preview and republication through the authorized DOC-22 workflow.

Exact technical realisation remains deferred under separate authority. This document selects no date/time, storage, synchronization, validation, scheduling, audit representation, or implementation treatment.

---

## 13. Affected and Related Documents

| Document | Required Cross-Check |
| --- | --- |
| DOC-02 | Promotion cost, funding source, commercial gates, margin, tax, and accounting treatment. |
| DOC-05 | Feature index, MVP gating, admin configuration, and promotion requirements. |
| DOC-06B | Coupon/voucher library route placement, MGM/referral placement, membership/reward status UX surfaces, and Hot Offer HOME-ROOT carousel placement. |
| DOC-07 | Promotion, fee, discount, miles, voucher, eligibility, expiry, and T&C disclosure. |
| DOC-08 | Reward, referral, coupon, voucher, miles, campaign, entitlement, and fulfilment notification requirements. |
| DOC-09 | Promotion quote, final payment quote, retained Checkout continuation revalidation, card-linked eligibility, recalculation and fresh authorization. |
| DOC-10 | Partner reimbursement and promotion settlement/reconciliation where applicable. |
| DOC-11 | Refund, reversal, chargeback, coupon restoration, miles reversal, and clawback. |
| DOC-12 | Keep promotion, referral, membership, and payment behavior data separate from evidence-derived data. |
| DOC-14 | Promotion abuse, referral abuse, fake accounts, coupon farming, card offer gaming, and proportionate reward-hold versus payment-blocking decisions. |
| DOC-15 | Promotion/referral/membership data classification, marketing consent, retention, partner sharing, model-use boundaries, and miles account data. |
| DOC-17 | Provider-neutral partner-interaction evidence and handoffs; provider-specific capability remains Open. |
| DOC-18 | Business-recording, explainability, history, lineage, audit-meaning, reporting obligations, and owner handoffs. |
| DOC-19 | Mechanism-neutral protected-value, access-enforcement, and secure-boundary control contract; applicable architecture, provider, business-recording, privacy, and PCI-assessment boundaries remain with their owners. |
| DOC-20 | Promotion calculation, entitlement, redemption, and reversal test cases. |
| DOC-21 | Campaign monitoring, abuse alerts, partner failures, and incidents. |
| DOC-22 | Admin setup, approval, override, void, reissue, reconciliation upload, and support workflow. |

---

## 14. Open Questions

| Question ID | Question | Owner | Status |
| --- | --- | --- | --- |
| OQ-13-001 | Three Coupon/Voucher routes and the non-coupon trigger/calculation requirements in Sections 4.8/6.4 are accepted. Which other promotion types and actual integrations are enabled at launch? | Product / Commercial | Partially open; accepted scoped requirements are not reopened |
| OQ-13-002 | Which approved exceptions, equal-value tie-breaks, or non-monetary valuation methods may vary from the confirmed one-best-Card-Offer plus one checkout coupon/voucher/discount default? | Product / Finance / Risk | Open |
| OQ-13-003 | Which card metadata fields will PSP/acquirer/gateway return for tokenized card eligibility? | Payments / Engineering / Security | Open |
| OQ-13-004 | What approved ordinary pricing/source, general currency/split rounding and production values apply? Section 6.4's four mathematical branches and specified-rate final floor are accepted, not an ordinary-price selection or permission to overwrite an already applied card fee. | Commercial / Finance / Payment | Open for those remaining inputs, not the accepted calculation contract |
| OQ-13-005 | What campaign budget and approval workflow is required? | Commercial / Finance / Project Owner | Open |
| OQ-13-006 | Which external voucher partners and fulfilment methods are operationally ready for launch activation? External vouchers are a launch-supported reward type. | Product / Commercial / Operations / Engineering | Open; launch capability confirmed |
| OQ-13-007 | Is Asia Miles auto-credit through API available, or will fulfilment start with manual/batch reconciliation? | Product / Partnerships / Engineering | Open |
| OQ-13-008 | What Asia Miles account validation, consent, and retention rules are required? | Legal / Privacy / Partnerships | Open |
| OQ-13-009 | Which admin-configured referral qualification conditions and source events are enabled for the MVP campaign? | Product / Growth / Risk / Operations | Open; configurable requirement confirmed |
| OQ-13-010 | What payment, settlement, refund, chargeback, and risk finality values are configured before referral or miles rewards become final? | Risk / Finance / Operations | Open; configurable requirement confirmed |
| OQ-13-011 | What membership tier formula, conversion ratio, downgrade rule, and grace period apply? | Product / Growth / Commercial | Open |
| OQ-13-012 | What partner reimbursement, tax, and accounting treatment applies to partner-funded offers? | Finance / Legal / Commercial | Open |
| OQ-13-013 | Retired: hard reservation, expiry, budget release and user notices dedicated to DOC-09 deliberate pay-later Instructions. No replacement reservation model is selected. | Product / Growth / Finance | Superseded; no active Instruction feature |
| OQ-13-014 | What technical synchronization, date/time handling, owner-permitted approval implementation and operational evidence would apply to a separately applicable retained public Promotion/Feature placement contract? No current Splash caller, replacement entry or placement-management build obligation is selected. | Product / Growth / Privacy / Operations / Engineering | Partially open for the retained independent capability, not a current Splash dependency; source truth, Promotion/Feature-only scope, timing, optional-action and source-change suspension/history boundaries remain defined |
| OQ-13-015 | What data may be used for offer ranking, placement personalization, campaign lift measurement, and partner-funded offer reporting? | Product / Growth / Privacy | Open |
| OQ-13-016 | What aggregation, de-identification, report approval, and partner-contract controls are required before campaign performance data is shared externally? | Growth / Privacy / Legal | Open |
| OQ-13-017 | When a reward is held, does expiry continue, pause, extend, or lead to reversal, and what user notice and admin authority apply? | Product / Growth / Risk / Operations | Open |
| OQ-13-018 | Resolved for CardMore's own accepted coupon/discount: CardMore bears actual applied discount; valid company-supported benefit and actual payer-charge/own-zero confirmation support the same original Leg's one Payment under DOC-09. Trace company responsibility separately from principal, fee and card charge; no unused-face-value balance or second Payment. Other sponsored benefits retain their accepted terms. | DOC-13 / DOC-02 for benefit/cost; DOC-09 for confirmation; DOC-10 for funds/readiness | Decided by current Founder instruction; actual available-funds/Settlement/bank evidence and exact mechanisms/accounting-tax remain existing execution controls, not a who-pays Open |
| OQ-13-019 | Business Invitation/MGM coexistence, trustworthy registration input, code entry/retroactive recognition and benefit placement/stacking. | Product / Registration / Referral / Promotion | Open; designated-code successful-registration qualification itself is accepted |
| OQ-13-020 | Higher fixed-fee publication/valuation and direct-code replacement of existing automatic card fee/rate. | Product / Commercial / Finance / Payment | Open; do not enable unsupported composition |
| OQ-13-021 | New non-coupon counting/effect timing, period/epoch/timezone, frequency-K-zero meaning, cross-version continuity, pre-protection and refund/restoration; accepted global/per-person non-negative caps/0-unlimited and optional N-positive/K-non-negative input shapes are not reopened. | Product / Promotion / Payment | Open for those remaining semantics; trustworthy usage required under enabled limits; settled Coupon route-3 use/restoration unchanged |
| OQ-13-022 | Formal language requirements/fallback, media/external-link policy, genuine input maxima and the undefined legacy inline setting. | Content / Privacy / Admin / original field owner | Open; prototype three-title/2 MiB/code-format defaults are not adopted |
| OQ-13-023 | Exact versioned propagation scope for template changes and remaining merchant/activity management beyond accepted capabilities; final G-T03d wording. | Product / Promotion / Content / Admin | Open; preserve prior effective terms and separate source meanings |

---

## 15. Acceptance Criteria

DOC-13 is acceptable when:

- promotion-engine structure is separate from data-layer requirements;
- campaign, offer, offer type, application path, and rule families are clear;
- eligibility, qualification, entitlement, usage, quota, benefit, stacking, funding, reversal, and fulfilment are separated;
- direct checkout benefit and instrument issuance paths are defined;
- accumulated spend rewards track entitlement, not raw card usage;
- checkout calculation sequence is clear;
- deliberate Instruction-specific reservation/expiry behavior is retired while current Checkout quote revalidation, historical terms and fresh authorization remain intact;
- card-linked eligibility prefers the selected tokenized payment-card reference or gateway-returned card metadata, links split-card evaluation to the applicable funding leg, and treats BIN check as supplementary;
- `REWARDS-ROOT` can show issued rewards from different sources while preserving source and instrument type;
- reward instruments preserve separate instrument-type, earning-source, participant-role, program, campaign/offer, entitlement, and fulfilment dimensions;
- canonical issued-reward status, single-use default, authoritative fulfilment, idempotency, unknown-result, and checkout-selection boundaries are defined;
- MGM/referral and membership/tier are separate qualification modules;
- referral sharing is separated from registration attribution, qualification, entitlement, issuance, and reward use;
- reusable referral code/link, single-campaign MVP, future campaign selection, role-sensitive referrer/referee offers, and canonical reward-instrument handoff are defined;
- Asia Miles reward and external partner fulfilment are covered;
- campaign measurement, partner reporting, consent-aware offer ranking, and model-assisted placement boundaries are traceable to DOC-15 and DOC-18;
- affected documents are clearly marked for follow-up alignment.
- dashboard placement boundaries are clear for the DOC-06B Hot Offer HOME-ROOT carousel without turning DOC-13 into a UI specification.
- HOME-ROOT may present any Admin-selected canonical Offer status without treating eligibility, validity, or redemption availability as a visibility gate, while canonical truth and explicit legal, privacy, permission, masking, and prohibited-content restrictions remain authoritative.
- the independently retained public-promotion contract permits only Promotion and Feature content, preserves source-owned Promotion/Offer/Feature truth, distinguishes source and placement periods through the existing `Use Promotion Period` boundary, and requires preview/republication for suspended changed or unauthorized placements; none of this creates a current Splash caller, replacement entry or current handoff placement-management requirement.

This document should remain a compact promotion engine specification. It should not become a final campaign plan, pricing sheet, tax memo, partner contract, UI copy deck, API specification, or database schema.

---

## 16. Version History

| Version | Date | Summary |
| --- | --- | --- |
| 4.1.0 | 2026-12-16 | 4C candidate: D4 partial/full consequences only; remove obsolete Home grid-relative positioning reference without changing Promotion policy. |
| 4.0.0 | 2026-12-06 | Added accepted non-coupon trigger/calculation and exact stage-aware monetary contracts, source-qualified publication/history and explicit remaining choices; retained published G-C10 own-cost, issue/activation, zero-one-Payment and refund boundaries without adopting prototype defaults or technical candidates. |
| 3.0.0 | 2026-12-03 | Implemented the Founder-authorized three routes, formal-issue quota, original external opening, designated-Leg actual discounts and specified refunds; latest Founder instruction fixes CardMore-own actual-discount responsibility and same-Leg supported Payment basis while retaining actual funds/provider/bank and mechanism/accounting controls. |
| 2.1.0 | 2026-11-17 | Qualified the independently retained public-promotion/detail and placement-control contract as having no adopted current Splash caller or coding-handoff obligation; preserved source truth, existing controls and histories without global retirement, relocation or a replacement entry. |
| 2.0.0 | 2026-11-16 | Retired Instruction-specific quote reservation/expiry and related dependency while preserving current Checkout quote revalidation, benefit truth and fresh authorization. |
| 1.3.0 | 2026-11-16 | Aligned current product branding and applicable current document-title references without changing product or control meaning. |
| 1.2.9 | 2026-09-01 | Removed or qualified only the approved legacy technical-form allocations in TAR-13-02, 03, and 05–19; preserved promotion/commercial meaning and established owner boundaries without selecting technical representation, provider, mechanism, implementation, or readiness. |
| 1.2.8 | 2026-08-21 | Aligned promotion handoffs with DOC-16/DOC-17 provider boundaries, DOC-18 representation and the reviewed DOC-19 security-control contract without selecting mechanisms, thresholds or PCI scope. |
| 1.2.7 | 2026-08-13 | Qualified economic-Payee facts as owner-approved source context only and restricted reward instruments and participant roles to eligible Payer/User or promotion roles, without adding Payee-user eligibility or runtime behavior. |
| 1.2.6 | 2026-08-13 | Removed active Request/request-origin and Rent-as-Category assumptions, aligned promotion lineage to payer and authoritative source/transaction context, and preserved DOC-09 owner handoffs without adding runtime or schema behavior. |
| 1.2.5 | 2026-08-06 | Defined the public Entrance source boundary: Promotion and Feature only, Promotion/Offer and Feature truth retained by their formal owners, `Use Promotion Period` versus manual placement timing, source-owned optional actions, and mandatory suspension/republication after material or authorization-affecting source changes without introducing technical schema or implementation mechanics. |
| 1.2.4 | 2026-08-05 | Defined the bounded HOME-ROOT Hot Offer source contract: `AdminHomePresentationEnabled`, canonical restriction exceptions, any-status selection, no derived display-eligibility object or multi-gate formula, and canonical Offer content, status, validity, redemption, and available-action truth, with Home carousel mechanics retained in DOC-06B and Admin controls in DOC-22. |
| 1.2.3 | 2026-08-03 | Aligned Checkout promotion presentation with DOC-13 promotion-rule ownership, DOC-09 payment-domain meaning, and DOC-06B adaptive Workspace presentation without changing promotion eligibility, priority, stacking, reservation, budget, quote, or recalculation logic. |
| 1.2.2 | 2026-07-31 | Updated the related-document title to DOC-09 Payment Domain Architecture without changing promotion-engine decisions. |
| 1.2.1 | 2026-07-28 | Defined the public non-personalized Entrance placement boundary and clarified that referral attribution begins at successful restricted-account creation, not during a temporary registration attempt. |
| 1.2.0 | 2026-07-21 | Defined canonical issued-reward lifecycle and display projections, single-use default, authoritative/idempotent fulfilment, checkout-selection boundary, launch support for external vouchers and miles, and separate instrument, source, role, program, campaign/offer, entitlement, and fulfilment data dimensions; retained hold-versus-expiry as open. |
| 1.1.1 | 2026-07-21 | Defined role-sensitive Referral reward claiming for referrers and referees, entitlement-time quota reservation and terms snapshot, separate campaign/claim/usage dates, idempotent one-entitlement-to-one-instrument issuance, and exceptional admin-held reward presentation. |
| 1.1.0 | 2026-07-21 | Defined the PayPlus Referral Program, reusable code/link and registration-attribution rules, single-campaign MVP and future campaign selection, event-driven qualification, role-sensitive referrer/referee entitlements, referrer claim flow, and canonical issued-reward handoff; removed invitation code from reward-instrument types. |
| 1.0.0 | 2026-07-20 | Confirmed multi-collection offer membership, root duplicate suppression boundary, one automatically selected highest-user-value payment-method-sensitive Card Offer per payment card/funding leg, separate eligible coupon/voucher/discount selection, and same-screen DOC-09 checkout recalculation handoff. |
| 0.1.0 | 2026-06-01 | Initial founder working baseline for promotion engine, coupon, voucher, discount code, card-linked offer, Asia Miles reward, referral, membership, external partner voucher, checkout calculation, stacking, usage, data, reversal, and cross-document alignment requirements. |
| 0.2.0 | 2026-06-01 | Rewritten to separate promotion-engine structure from data-layer requirements, add rule families, clarify entitlement versus usage logic for accumulated spend rewards, and preserve tokenized card, service-fee, coupon library, Asia Miles, MGM, membership, and cross-document alignment decisions. |
| 0.3.0 | 2026-06-02 | Aligned promotion abuse wording with DOC-14 by treating DOC-14 as the risk-control framework and clarifying reward-hold versus payment-blocking boundaries. |
| 0.4.0 | 2026-06-02 | Aligned promotion data requirements with DOC-15 by adding data classification, sensitivity, displayability, retention, approved-purpose, and partner-sharing metadata requirements for DOC-18. |
| 0.5.0 | 2026-06-02 | Aligned promotion quote handling with DOC-09 user payment instruction by adding deferred quote revalidation, configurable reservation, expiry release, and payment-instruction linkage. |
| 0.6.0 | 2026-06-02 | Standardized coupon/voucher library wording to avoid stored-value confusion while preserving reward instrument source metadata. |
| 0.7.0 | 2026-06-04 | Aligned promotion placement boundaries with DOC-06 by defining Featured / What's New / Hot Offer carousel ownership split across DOC-06, DOC-08, DOC-13, DOC-15, and DOC-22. |
| 0.8.0 | 2026-06-08 | Added promotion intelligence boundaries for consent-aware offer ranking, campaign measurement, partner reporting, model-use metadata, and privacy-safe aggregation alignment with DOC-15 and DOC-18. |
| 0.9.0 | 2026-07-17 | Added a simplified promotion-engine hierarchy covering general promotions, referral and membership programs, multiple campaigns and offers, rule evaluation, and benefit delivery; added offer discovery-group, category/label, key-visual, and action-destination metadata requirements for DOC-06B offer routes; clarified that the hierarchy is not app route ownership. |
