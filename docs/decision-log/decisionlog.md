# PayPlus Decision Log

## 1. Purpose

This append-only register records accepted PayPlus product, documentation, governance, ownership, workflow, technical, operational, risk, privacy, and implementation-boundary decisions after the substantive commit implementing them exists.

Formal source documents remain authoritative. This log records why and where a decision was implemented; it does not replace the owning document.

## 2. Recording Standard

- Use one stable ID per material decision: `DEC-YYYY-NNN`.
- Record only founder-approved decisions or an explicit `Not applicable` result for commits without a substantive decision.
- Identify the primary owning document and all materially affected documents.
- Include the substantive commit identifier, not the records-only follow-up commit identifier.
- Keep confirmed decisions separate from assumptions and remaining `TBC` items.
- Record meaningful alternatives and reasons for rejection where they affected the decision.
- Preserve history. Use `Superseded` or a dated correction rather than deleting an earlier decision.
- Apply the PayPlus Product Drafting Method, source-ownership rules, writing standards, and PayPlus boundary checks from `AGENTS.md`.

## 3. Decision Index

| Decision ID | Date | Title | Status | Primary Owner | Substantive Commit |
| --- | --- | --- | --- | --- | --- |
| `DEC-2026-001` | `2026-07-20` | Post-Commit Documentation Records | Accepted | `DOC-00` | `36458da` |
| `DEC-2026-002` | `2026-07-20` | Offers Child-List Collection And Display Rules | Accepted | `DOC-13` | `36458da` |
| `DEC-2026-003` | `2026-07-20` | Card Offer Selection And Checkout Combination | Accepted | `DOC-13` | `36458da` |
| `DEC-2026-004` | `2026-07-21` | Referral Attribution, Qualification, And Reward Claiming | Accepted | `DOC-06B` / `DOC-13` | `898d994` |
| `DEC-2026-005` | `2026-07-21` | Referral Child-Screen And Entitlement Lifecycle | Accepted | `DOC-06B` / `DOC-13` | `9306498` |
| `DEC-2026-006` | `2026-07-21` | My Rewards Route And Canonical Reward Instrument Lifecycle | Accepted | `DOC-06B` / `DOC-13` | `298ab49` |
| `DEC-2026-007` | `2026-07-22` | Me Account-Control Route And Child-Destination Boundaries | Accepted | `DOC-06B` | `0586a37` |
| `DEC-2026-008` | `2026-07-22` | Canonical YAML With Human-Readable Document Control Mirror | Accepted | `DOC-00` | `53bfc19` |
| `DEC-2026-009` | `2026-07-22` | Me Account Information, Security, And Privacy Child Routes | Accepted | `DOC-06B` | `b5879e1` |
| `DEC-2026-010` | `2026-07-26` | Multiple Private Receiving Info Profiles And Destination Snapshots | Accepted | `DOC-06B` / `DOC-10` | `88c7c33` |
| `DEC-2026-011` | `2026-07-26` | Canonical Request Lifecycle And State-Domain Separation | Accepted | `DOC-06A` | `88c7c33` |
| `DEC-2026-012` | `2026-07-26` | Sensitive Reveal And Material-Change Authentication Boundary | Accepted | `DOC-15` | `88c7c33` |
| `DEC-2026-013` | `2026-07-26` | Change Impact And Prototype Lifecycle Governance | Accepted | `DOC-00` | `88c7c33` |
| `DEC-2026-014` | `2026-07-26` | Personal Archive Projection And Controlled Obligation Restore | Accepted | `DOC-06B` / `DOC-06C` | `9dc8015` |
| `DEC-2026-015` | `2026-07-26` | Hierarchical Route-Diagram Governance | Accepted | `DOC-00` | `9dc8015` |
| `DEC-2026-016` | `2026-07-27` | Pay+ Action Sheet And Request-Direction Boundary | Accepted | `DOC-06B` | `cd75183` |
| `DEC-2026-017` | `2026-07-27` | More Shortcut Management And Route Boundary | Accepted | `DOC-06B` | `4aa7d02` |
| `DEC-2026-018` | `2026-07-27` | Notification Route Family And Signal Separation | Accepted | `DOC-06B` / `DOC-08` | `846c13d` |
| `DEC-2026-019` | `2026-07-27` | Authentication And Account-Access Model | Accepted | `DOC-15` / `DOC-06B` | `3d8d9ec` |
| `DEC-2026-020` | `2026-07-28` | Entrance, Authentication, Registration, And Account Activation | Accepted | `DOC-06B` / `DOC-07` | `6f2bd4b` |
| `DEC-2026-021` | `2026-07-28` | Authentication And Account-Control Route Hierarchy | Accepted | `DOC-06B` | `27583d7` |
| `DEC-2026-022` | `2026-07-28` | Identity Verification Passcode Boundary And Child-Route Readiness | Accepted | `DOC-06B` / `DOC-15` | `4f781c7` |
| `DEC-2026-023` | `2026-07-28` | Verification, Passcode, And Additional Step-Up Baseline | Accepted | `DOC-06B` | `b120c6e` |
| `DEC-2026-024` | `2026-07-28` | Optional Decision-Complete Behavior Pattern | Accepted | Parallel-agent drafting workflow | `d2a9bfd` |
| `DEC-2026-025` | `2026-07-29` | Capability-Aware Outcome And Resolution Framework | Accepted | Platform design principles / `DOC-07` workflow | `4255f63` |
| `DEC-2026-026` | `2026-07-29` | Authentication Recovery And Safe Return Model | Accepted | `DOC-06B` | `4255f63` |
| `DEC-2026-031` | `2026-08-01` | DOC-09 Payment Domain Architecture Baseline | Accepted | `DOC-09` | `0586c84d1038ba597470355d72414b70fbeff458` |
| `DEC-2026-032` | `2026-07-28` | Outcome Framework And DOC-07 Specialist Authoring Method | Accepted | Outcome Framework / `DOC-07` | `b3241adfd5b54a28039a365b354fe4715f36820b` |
| `DEC-2026-033` | `2026-08-02` | Immediate Workflow Stabilisation Controls | Accepted | Documentation Development Workflow | `a8b0c1963f71abb53cf4a7d6453f86b58555456c` |
| `DEC-2026-034` | `2026-08-02` | PayPlus Documentation Management Roadmap | Accepted | `DOC-00` | `b0f072c1d3fd60d84c51dbdc747537fe9341a1b1` |
| `DEC-2026-035` | `2026-08-03` | Adaptive Payment Checkout Workspace UI/UX | Accepted | `DOC-06B` | `afb4bb02b8de6e7ed63e973127a23b09435c2871` |
| `DEC-2026-036` | `2026-08-04` | Instruction Pay Now Resolver And Notification Detail Entry | Accepted | `DOC-09` / `DOC-08` / `DOC-06B` | `d0d35da995da1347844d11366387fbbf95774bd4` |
| `DEC-2026-037` | `2026-08-05` | DOC-07 Logical Communication Contracts And Bounded Domain Slices | Accepted | `DOC-07` | `eec4295bdde299d18d17bcaa6bab20a60786aa1f` |
| `DEC-2026-038` | `2026-08-05` | PAYMENT-CHECKOUT Defined Baseline | Accepted | `DOC-06B` | `d1e9f550e0f49e861132a96a5e48d8cdcc0882ed` |
| `DEC-2026-039` | `2026-08-06` | HOME-ROOT Logged-In Dashboard Presentation And Navigation Contracts | Accepted | `DOC-06B` | `c14fafe5ef70feedf64ee46c6451ed6e19fd402e` |
| `DEC-2026-040` | `2026-08-06` | Entrance Promotion Detail, Carousel, And Placement Management | Accepted | `DOC-06B` / `DOC-13` / `DOC-22` | `cebe5fce140e41cddfae131193d51d059e3fd424` |
| `DEC-2026-041` | `2026-08-11` | Workflow Draft Review Handoff And Review Convergence | Accepted | Documentation Development Workflow | `9072e00fffe3f3329dbf522c8965500e78d56b21` |
| `DEC-2026-042` | `2026-08-13` | Payer-Only Bill And Rent Architecture Alignment | Accepted | Multiple formal owners | `43e35bcd86f2fd5464606d6e9213aabda1a4b794` |
| `DEC-2026-043` | `2026-08-14` | DOC-16 Risk-Isolated Technical Architecture Baseline | Accepted | `DOC-16` | `77144f12d6675f6305c9a96e00bc75af97702f6e` |
| `DEC-2026-044` | `2026-08-18` | Material Workflow Fixed-Seat Review Controls | Accepted | Documentation Development Workflow | `651e739bd1d33e3068fc9e295879d5ddff4f1e79` |
| `DEC-2026-045` | `2026-08-20` | Material Proposal/Draft Convergence Workflow Correction | Accepted | Documentation Development Workflow / Parallel-Agent Documentation Procedure | `84656924860368e8055731175b9296fdf0912159` |
| `DEC-2026-046` | `2026-08-21` | DOC-19 Mechanism-Neutral Security Control Alignment | Accepted | `DOC-19` | `860fd78cbb7cc5a080e10334291b60ff8902a77d` |
| `DEC-2026-047` | `2026-08-20` | Bills Tiered Evidence, Declaration, Payment And Payout Model | Accepted | `DOC-05` / `DOC-06C` / `DOC-09` / `DOC-10` / `DOC-12` / `DOC-14` | `e84ce35dd0fa4687d2f98dd08191645fcffa69af` |
| `DEC-2026-048` | `2026-08-06` | ENTRANCE-PROMOTION-DETAIL Defined Baseline | Accepted | `DOC-06B` / `DOC-13` / `DOC-22` | `ec9b97bb4cf9b2e5b03992f4a23c546146de97e6` |
| `DEC-2026-049` | `2026-08-25` | DOC-17 Provider-Neutral External Interaction Contract | Accepted | `DOC-17` | `339bd8c8dfccf60ab102aa706f04135c9aab9e36` |
| `Not applicable` | `2026-08-23` | BTPR R2 Documentation Integration Record | Not applicable | Existing `FD-BTPR-01` owners | `7664d339e45c6e183cb8d6a2b0b107a405200749` |
| `Not applicable` | `2026-09-01` | Historical source-owner correction provenance only — superseded task wording: former `DOC-10, DOC-12, And DOC-14 Technical Allocation Reconciliation` | Not applicable | `DOC-10` / `DOC-12` / `DOC-14` | `f33e3cf88e57bb22c3269d50a9fdc34258b12049` |
| `Not applicable` | `2026-09-01` | Historical source-owner correction provenance only — superseded task wording: former `DOC-09 Technical Allocation Reconciliation` | Not applicable | `DOC-09` | `c11fa2e3a4807b1c601fc20d1052ff84bcf48263` |
| `Not applicable` | `2026-09-01` | Historical source-owner correction provenance only — superseded task wording: former `DOC-13 Technical Allocation Reconciliation` | Not applicable | `DOC-13` | `c8b6a8d55039e6bfe9a8773e7253db073753cf13` |
| `DEC-2026-050` | `2026-11-13` | PP-MVP-20261112-R1 Canonical UX Incorporation And Bounded Consumer Alignment | Accepted | `DOC-05` / `DOC-06B` / `DOC-06C` / `DOC-08` / `DOC-15` | `49782861fa0fd8a7e4b6efee5c17c497439b95ca` |
| `DEC-2026-051` | `2026-11-16` | Current CardMore Product Naming And Compatibility | Accepted | `DOC-01` | `91bbabe5372120524b5a95cd9fb6ae7435ccc7f8` |
| `DEC-2026-052` | `2026-11-16` | Bounded Engineering Principles And Verification Evidence | Accepted | `DOC-16` / `DOC-20` | `91bbabe5372120524b5a95cd9fb6ae7435ccc7f8` |
| `DEC-2026-053` | `2026-11-16` | Deliberate Payment Instruction Retirement And Retained Checkout | Accepted | `DOC-09` | `d092fc3b773076bd3ef103469bc8965f6723f4e6` |
| `DEC-2026-054` | `2026-11-16` | Category C1 Values, Zero Disablement And Save/Pay Comparison | Accepted | `DOC-05` | `d092fc3b773076bd3ef103469bc8965f6723f4e6` |
| `DEC-2026-055` | `2026-11-16` | Payout Evidence Release And Transaction Approval Boundaries | Accepted | `DOC-10` / `DOC-14` by concern | `d092fc3b773076bd3ef103469bc8965f6723f4e6` |
| `DEC-2026-056` | `2026-11-16` | Case Accountability And Fee Responsibility Records | Accepted | `DOC-11` / `DOC-21` by concern | `d092fc3b773076bd3ef103469bc8965f6723f4e6` |
| `DEC-2026-057` | `2026-11-16` | MVP Bank Evidence Without Mandatory Automatic Feed | Accepted | `DOC-10` | `d092fc3b773076bd3ef103469bc8965f6723f4e6` |
| `DEC-2026-058` | `2026-11-18` | Adopted Entrance Splash And Start Restoration | Accepted | `DOC-06B` | `7d602f62def440ed158cd0549a193b8d4391abbd` |
| `DEC-2026-059` | `2026-11-25` | Adopted Implementation Direction And UI-First Responsibilities | Accepted | `DOC-16` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-060` | `2026-11-25` | Flow Coordination, Session Authority And Actual-Caller Return | Accepted | `DOC-16` / `DOC-06B` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-061` | `2026-11-25` | One Editable Configuration Source And Effective History | Accepted | `DOC-16` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-062` | `2026-11-25` | Eligible Versioned App-Copy Publication | Accepted | `DOC-07` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-063` | `2026-11-25` | Phone And Email Login Proofs And Mandatory Assurance | Accepted | `DOC-06B` / `DOC-15` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-064` | `2026-11-25` | Static Splash Applicability | Accepted | `DOC-06B` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-065` | `2026-11-25` | Customer Update Identity Entry Cancellation | Accepted | `DOC-06B` / `DOC-15` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-066` | `2026-11-25` | Routine User Two-Step Choice Withdrawal | Accepted | `DOC-06B` / `DOC-15` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-067` | `2026-11-25` | Current Google And Apple Work Deferral | Accepted | `DOC-06B` / `DOC-15` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-068` | `2026-11-25` | Account Proof Revision And Original-Result Recovery | Accepted | `DOC-06B` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-069` | `2026-11-25` | Request-Centred Privacy Case Work | Accepted | `DOC-15` / `DOC-22` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-070` | `2026-11-25` | Phone-Local Privacy Copy And Protected Continuation | Accepted | `DOC-15` / `DOC-06B` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-071` | `2026-11-25` | Bill Add/Save And Pay-Time Limit Evaluation | Accepted | `DOC-05` / `DOC-06C` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-072` | `2026-11-25` | Cold Restart And Warm Foreground Return | Accepted | `DOC-06B` | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| `DEC-2026-073` | `2026-11-28` | Privacy Shared-Purpose Staff Access And Assignment Retirement | Accepted | `DOC-15` / `DOC-22` | `a23cec62fc2196d4ea9212e2366d8888be81913c` |
| `DEC-2026-074` | `2026-11-28` | Bounded R7 Admin/Backend And Operational Evidence Handoffs | Accepted | `DOC-16` | `a23cec62fc2196d4ea9212e2366d8888be81913c` |
| `DEC-2026-075` | `2026-12-03` | Coupon And Voucher Lifecycle And Actual-Charge Refunds | Accepted | `DOC-13` / `DOC-11` by concern | `83321a21c31a186fa4169824b15ad6968ebc40d0` |
| `DEC-2026-076` | `2026-12-03` | CardMore Own Actual Discount And Same-Leg Confirmation | Accepted | `DOC-02` / `DOC-13` / `DOC-09` by concern | `83321a21c31a186fa4169824b15ad6968ebc40d0` |
| `DEC-2026-077` | `2026-12-06` | Staff Roles, Purpose-Based Access And Account Support | Accepted | `DOC-19` / `DOC-22` | `e3a20ae15fc055fca5f97fd96b64e3d2edb17877` |
| `DEC-2026-078` | `2026-12-06` | Reconciliation, Payout And Transaction References | Accepted | `DOC-09` / `DOC-10` | `e3a20ae15fc055fca5f97fd96b64e3d2edb17877` |
| `DEC-2026-079` | `2026-12-06` | Staff Notification Lists, Scheduling And Recovery | Accepted | `DOC-08` / `DOC-22` | `e3a20ae15fc055fca5f97fd96b64e3d2edb17877` |
| `DEC-2026-080` | `2026-12-06` | Non-Coupon Promotion And Staged Quoting | Accepted | `DOC-13` / `DOC-09` | `e3a20ae15fc055fca5f97fd96b64e3d2edb17877` |
| `DEC-2026-081` | `2026-12-06` | Staff Analytics Measures And Read-Only Sources | Accepted | `DOC-02` / `DOC-22` | `e3a20ae15fc055fca5f97fd96b64e3d2edb17877` |
| `DEC-2026-082` | `2026-12-07` | Rent setup and changes to an existing tenancy | Accepted | `DOC-05` / `DOC-12` by concern | `4bc871d9e719b1fdceaa88f6bde4e2d4e5f4f957` |
| `DEC-2026-083` | `2026-12-09` | Bill Category publication and Rent receiving-data review | Accepted | `DOC-05` / `DOC-12` / `DOC-06C` / `DOC-22` | `8f3ea0420ef2aaa6a8c974cff5f873743e6a804a` |
| `DEC-2026-084` | `2026-12-10` | System Notification Feedback And Existing Architecture | Accepted | `DOC-08` / `DOC-16` | `d21fa9299bd3ba71b05a46f4ae7daacc97e485bb` |
| `DEC-2026-085` | `2026-12-10` | Scoped System-Content Actions And Sent History | Accepted | `DOC-22` / `DOC-08` | `d21fa9299bd3ba71b05a46f4ae7daacc97e485bb` |
| `DEC-2026-086` | `2026-12-10` | R12 Adoption And Verification-Only Coding Intake | Accepted | `DOC-08` / `DOC-16` / `DOC-22` source handoff | `d21fa9299bd3ba71b05a46f4ae7daacc97e485bb` |
| `DEC-2026-087` | `2026-12-11` | Concise English And Readable Localization Keys | Accepted | `DOC-07` | `08d51c201c3a11940f093a60cade9a672c051a49` |
| `DEC-2026-088` | `2026-12-11` | Confirmed i18n Documentary Alignment And R13 Derivative | Accepted | `DOC-07` source handoff / Founder documentary authority | `08d51c201c3a11940f093a60cade9a672c051a49` |
| `DEC-2026-089` | `2026-12-11` | Fixed UI Locales And Business-Versioned Category Names | Accepted | `DOC-07` / `DOC-05` / `DOC-22` | `c5837376e83a0853fd79a7013d89f663a01d45c0` |
| `DEC-2026-090` | `2026-12-16` | Created Transaction Identity And Independent Confirmation | Accepted | `DOC-09 §§17.1–17.3` | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| `DEC-2026-091` | `2026-12-16` | Confirmed Principal Volume And Cohort Analysis | Accepted | `DOC-02 §§17.1–17.2` | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| `DEC-2026-092` | `2026-12-16` | Authorized Payout Arrangement And Cheque Handling | Accepted | `DOC-10 §§6–7.2` | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| `DEC-2026-093` | `2026-12-16` | Selected Transaction Refunds And Linked Payout Retry | Accepted | `DOC-11 §§10–12` | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| `DEC-2026-094` | `2026-12-16` | Original Funds Controls And No Advance | Accepted | `DOC-10 §§5/10.1/13/16.1` | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| `DEC-2026-095` | `2026-12-16` | Multiple Processing Banks And Independent Payout Facts | Accepted | `DOC-10 §§7/10–13` | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| `DEC-2026-096` | `2026-12-16` | Independent Batch IDs And Safe Regeneration | Accepted | `DOC-10 §10.1.1` | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| `DEC-2026-097` | `2026-12-16` | Purpose-Bound Staff Work Exports And Operation Audit | Accepted | `DOC-22 §§4–6/19/21–22` | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| `DEC-2026-098` | `2026-12-16` | Declarative Clients And Reusable Engineering Contracts | Accepted | `DOC-16 §§4.3–4.8/6–9/15` | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| `DEC-2026-099` | `2026-12-16` | Retired Home Shortcuts And More Management | Accepted | `DOC-06B` | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| `DEC-2026-100` | `2026-12-18` | CardMore Documentation Development Workflow | Accepted | CardMore Documentation Development Workflow | `bbaee6386362f97b22253311e91e3294641068ac` |
| `DEC-2026-101` | `2026-12-21` | DOC-19 - Security, Tokenization, Authentication & Admin Control Specification | Accepted | `DOC-19` | `91e474bb1c2dbe73e821b6169c5069bae743e647` |
| `DEC-2026-102` | `2026-12-21` | DOC-16 - Technical Architecture Specification | Accepted | `DOC-16`; affected acceptance owner `DOC-20` | `86bfc3ea7eaa3c9eb6916ba53e05ccde902f8267` |
| `DEC-2026-103` | `2026-12-29` | DOC-16 - Technical Architecture Specification | Accepted | `DOC-16`; affected acceptance owner `DOC-20` | `d461e7ebcf11467dae0e761933b6c5bdc43993ca` |
| `DEC-2026-104` | `2026-12-29` | DOC-06B - Navigation, IA & Route Taxonomy | Accepted | `DOC-06B` | `d461e7ebcf11467dae0e761933b6c5bdc43993ca` |
| `DEC-2027-001` | `2027-01-01` | Instance Binding Architecture And Cross-Time Acceptance | Accepted | `DOC-16` / `DOC-20` / `DOC-06B` | `095fed9d96e5fe8f5e754b71b5ef17046cbb643b` |

For new records `DEC-2026-059`–`DEC-2026-072`, the index and record Date is the `2026-11-25` source-commit/record date, not a claim that all material decisions were made then. Verified authority chronology is engineering/OTP on `2026-11-20`, the canonical-first received dispatch on `2026-11-23` for F–L, and D1/D2 on `2026-11-24`; individual underlying human/annotation dates are not invented. The dated DEC-2026-054 partial-supersession note is a record/publication annotation, not a backdated material decision.

## 4. Decision Record Template

### `DEC-YYYY-NNN` - Decision Title

| Field | Record |
| --- | --- |
| Date | `YYYY-MM-DD` |
| Status | Accepted / Superseded / Not applicable |
| Primary owner | `DOC-XX`, section |
| Affected documents | List only materially affected files or document IDs |
| Substantive commit | Commit identifier |
| Founder approval | Approval source or date |

**Decision**

State the accepted rule compactly and decisively.

**Rationale**

Explain why the decision was selected.

**Alternatives Considered**

List only meaningful alternatives and why they were not selected.

**Consequences And Handoffs**

Record material UX, payment, promotion, risk, privacy, data, admin, acceptance, operational, or implementation consequences and their owners.

**Supersedes / Superseded By**

Reference earlier or later decision IDs where applicable. Otherwise state `None`.

**Remaining Open Items**

List any surviving `TBC`, open question, or professional-assessment item. Otherwise state `None`.

## 5. Accepted Decisions

### `DEC-2026-001` - Post-Commit Documentation Records

| Field | Record |
| --- | --- |
| Date | `2026-07-20` |
| Status | Accepted |
| Primary owner | `DOC-00`, documentation governance |
| Affected documents | `AGENTS.md`, `DOC-00`, Documentation Change Integration and Commit Workflow, `docs/README.md`, changelog, decision log |
| Substantive commit | `36458da` |
| Founder approval | Approved in the founder review task on `2026-07-20` |

**Decision**

Every substantive documentation commit must be recorded in the changelog and decision log using its actual commit identifier. The registry changes are then committed in one immediate records-only follow-up commit before push or completion is reported.

**Rationale**

The substantive commit identifier does not exist before commit creation. A follow-up records-only commit preserves accurate traceability without leaving permanent uncommitted registry changes.

**Alternatives Considered**

- Recording a planned identifier before commit was rejected because it could be inaccurate.
- Requiring each records-only commit to record itself was rejected because it would create an infinite commit-recording loop.

**Consequences And Handoffs**

Agents must prepare record content before commit, create the substantive commit, add the actual commit identifier to both registries, validate the registry diff, and create the records-only follow-up commit. Records-only commits are exempt from self-recording unless they introduce another substantive decision.

**Supersedes / Superseded By**

None.

**Remaining Open Items**

None.

### `DEC-2026-002` - Offers Child-List Collection And Display Rules

| Field | Record |
| --- | --- |
| Date | `2026-07-20` |
| Status | Accepted |
| Primary owner | `DOC-13`, promotion engine |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06B`, `DOC-06D`, `DOC-13`, `DOC-18`, `DOC-22`, promotion-engine diagram, traceability matrix |
| Substantive commit | `36458da` |
| Founder approval | OCL-01 to OCL-09 accepted or clarified in the founder review task on `2026-07-20` |

**Decision**

Card Offers, PayPlus Offers, and Partner Offers use a shared child-list behavior contract with route-specific titles, content criteria, and filters. One offer may belong to multiple collections. The Offers root suppresses duplicate Offer IDs through one admin-selected primary placement with an audited override, while child lists use stable configured ordering rather than randomization or user sorting for MVP.

**Rationale**

The shared contract keeps route behavior predictable and compact while collection membership supports overlapping commercial classifications without duplicating the underlying offer.

**Alternatives Considered**

- Creating separate offer records for every collection placement was rejected because it would duplicate terms and campaign state.
- Random or user-controlled child-list ordering was rejected for MVP because it would weaken campaign control and testability.

**Consequences And Handoffs**

`DOC-06B` owns route-level rendering and navigation. `DOC-13` owns offer identity, collection membership, eligibility, and promotion rules. `DOC-18` must later define canonical data structures and events, and `DOC-22` must define admin placement, ordering, and override controls.

**Supersedes / Superseded By**

None.

**Remaining Open Items**

- Equal-priority ordering fallback.
- PayPlus Offer and Partner Offer label taxonomy.
- Future personalization inclusion and ordering rules.

### `DEC-2026-003` - Card Offer Selection And Checkout Combination

| Field | Record |
| --- | --- |
| Date | `2026-07-20` |
| Status | Accepted |
| Primary owner | `DOC-13`, promotion engine |
| Affected documents | `DOC-05`, `DOC-06B`, `DOC-06D`, `DOC-09`, `DOC-13`, `DOC-18`, `DOC-22`, promotion-engine diagram, traceability matrix |
| Substantive commit | `36458da` |
| Founder approval | Approved in the founder review task on `2026-07-20` |

**Decision**

For each selected payment card or split-payment funding leg, PayPlus automatically applies only the eligible payment-method-sensitive Card Offer with the highest user value and displays the result. The user does not choose among competing Card Offers. A separate eligible checkout coupon, voucher, or discount may also be selected and applied before the payer confirms the final quote.

**Rationale**

Automatic best-value selection reduces checkout complexity and prevents conflicting card-sensitive benefits, while keeping coupons and vouchers separate preserves independently earned or issued value.

**Alternatives Considered**

- Allowing users to select among competing Card Offers was rejected because eligibility is payment-method-sensitive and the system can select the best quantified value consistently.
- Blocking all other promotions when a Card Offer applies was rejected because separate coupons, vouchers, and discounts may have independent entitlement and stacking rules.

**Consequences And Handoffs**

Checkout must evaluate the selected card or payment profile, display the applied Card Offer, allow any separately eligible coupon, voucher, or discount, recalculate the quote, and obtain payer confirmation before authorization. Split payments evaluate the rule per funding leg. `DOC-18` owns future selection and audit data; `DOC-22` owns deterministic priority and override controls.

**Supersedes / Superseded By**

None.

**Remaining Open Items**

- Final valuation method for non-monetary, equal-value, or non-directly-comparable offers.
- Exact split-card checkout presentation.

### `DEC-2026-004` - Referral Attribution, Qualification, And Reward Claiming

| Field | Record |
| --- | --- |
| Date | `2026-07-21` |
| Status | Accepted |
| Primary owner | `DOC-06B` Referral routes and `DOC-13` referral/entitlement logic |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06A`, `DOC-06B`, `DOC-06D`, `DOC-08`, `DOC-13`, `DOC-15`, `DOC-18`, `DOC-22`, app route map, status matrix, open-questions register, traceability matrix |
| Substantive commit | `898d994` |
| Founder approval | REF-01 to REF-12 and subsequent registration-attribution decisions approved in the founder review task on `2026-07-21` |

**Decision**

PayPlus has one Referral Program. Every existing user may share a reusable user-linked referral code, link, or QR. Sharing does not identify a recipient or create invitation statuses. Referral attribution begins only when an eligible new user completes registration with a valid code. The MVP uses one campaign; future campaigns remain campaign selections inside the Referral route rather than separate route families.

The Referral route family comprises `REFERRAL-ROOT`, `REFERRAL-REWARDS-LIST`, `REFERRAL-ENTITLEMENT-DETAIL`, and `REFERRAL-REWARD-CLAIM`. Campaigns may create separate role-sensitive referrer and referee entitlements. Claim converts an eligible referrer entitlement into one canonical issued reward instrument, which is then managed through `REWARDS-ROOT` and `REWARD-DETAIL`.

**Rationale**

Separating anonymous sharing, registration attribution, qualification, entitlement, claim, and reward use avoids false invitation records and duplicate reward models. It keeps referral progress understandable while preserving one promotion/reward engine and clear privacy, payment, Request, and payer/payee-linking boundaries.

**Alternatives Considered**

- Invitation statuses such as awaiting, accepted, declined, or expired were rejected because PayPlus usually does not know the recipient when a link is externally shared.
- A separate referral reward schema and status family was rejected because referral benefits use the same entitlement and reward-instrument engine as other rewards.
- Separate route families for each campaign were rejected because campaign selection is a view within the one PayPlus Referral Program.

**Consequences And Handoffs**

DOC-06B owns route presentation and registration handoffs. DOC-13 owns campaigns, qualification, entitlements, claims, and reward logic. DOC-08 owns notifications; DOC-15 owns masking and privacy; DOC-18 must define final objects, events, linkage, and auditability; DOC-22 must define admin campaign, qualification, review, and correction controls. Referral attribution does not create a Request, authorize payment, link payer/payee financial records, or grant shared financial visibility.

**Supersedes / Superseded By**

Supersedes earlier partial Referral route wording and any implied referral invitation lifecycle before registration attribution.

**Remaining Open Items**

- Exact MVP campaign rewards, qualification conditions, source events, payment/risk finality, quotas, and limits.
- Final deeplink/QR token contract, attribution idempotency and correction controls, notification copy, and admin implementation.
- Final multi-campaign visual design and technical data/status/event schemas.

### `DEC-2026-005` - Referral Child-Screen And Entitlement Lifecycle

| Field | Record |
| --- | --- |
| Date | `2026-07-21` |
| Status | Accepted |
| Primary owner | `DOC-06B` Referral child screens and `DOC-13` referral entitlement logic |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06B`, `DOC-06D`, `DOC-08`, `DOC-13`, `DOC-15`, `DOC-18`, `DOC-22`, app route map, status matrix, open-questions register, traceability matrix |
| Substantive commit | `9306498` |
| Founder approval | RCS-01 to RCS-13 and the exceptional administrator-held behavior approved on `2026-07-21` |

**Decision**

`REFERRAL-REWARDS-LIST` presents the current user's corresponding referrer and referee entitlements through route-local `Available to Claim` and `History` tabs. `REFERRAL-REWARD-CARD` is a list component and entry point to `REFERRAL-ENTITLEMENT-DETAIL`, not a route. Reward cards and child screens do not display referrer/referee identity; masked referee phone remains restricted to attributed-referee progress in `REFERRAL-ROOT`.

Manual claim remains detail-first through `REFERRAL-REWARD-CLAIM`. A successful claim offers `View Reward` to canonical `REWARD-DETAIL` or `Done` to the Referral Rewards History view. One entitlement creates at most one canonical reward instrument. Quota/value is reserved and applicable campaign, benefit, dates, and terms are snapshotted when the entitlement is created. Campaign end, claim deadline, and reward usage expiry remain separate.

Normal Referral reward presentation is `Available to Claim`, `Issued`, `Expired`, or `Reversed`. `Processing` remains transient/internal. `Under Review` appears only as an exceptional inactive History presentation where an authorized administrator holds an already-claimed entitlement or issued reward.

**Rationale**

The two-tab child-screen model separates immediately actionable rewards from claim history without creating extra routes. Role-sensitive beneficiary visibility supports both sides of a referral campaign while one canonical reward instrument prevents duplicate records. Entitlement-time reservation, snapshots, and idempotent issuance protect earned rewards from later campaign edits, quota races, or repeated submissions.

**Alternatives Considered**

- A referrer-only Referral Rewards list was rejected because referee offers may create corresponding entitlements for the referee.
- Separate tabs or routes for `Under Review` and `Processing` were rejected because they are exceptional or transient states, not primary user tasks.
- Claim directly from the list card was rejected because the user should review the full benefit and conditions before the material action.
- Tracking actual reward use in Referral History was rejected because issued-reward use belongs to `REWARDS-ROOT` and `REWARD-DETAIL`.

**Consequences And Handoffs**

DOC-06B owns list, card, detail, claim, and return behavior. DOC-13 owns entitlement creation, reservation, snapshot, claimability, issuance, expiry, reversal, and campaign lifecycle meaning. DOC-08 owns notifications; DOC-15 owns masking; DOC-18 must define canonical objects, states, events, idempotency, recovery, and audit linkage; DOC-22 must define authorized hold/release/reversal controls and operational reconciliation.

**Supersedes / Superseded By**

Supersedes only the referrer-only child-screen and claim wording in `DEC-2026-004`; the Referral Program, sharing, registration attribution, qualification, campaign, privacy, and canonical reward-engine decisions in that record remain effective.

**Remaining Open Items**

- Exact campaign rewards, qualification conditions, source events, payment/risk finality, values, quotas, and limits.
- Final deeplink/QR contract, attribution correction controls, notification copy, future multi-campaign visual behavior, and admin implementation.
- Final DOC-18 objects, canonical statuses/events, recovery contracts, and audit schema.

### `DEC-2026-006` - My Rewards Route And Canonical Reward Instrument Lifecycle

| Field | Record |
| --- | --- |
| Date | `2026-07-21` |
| Status | Accepted |
| Primary owner | `DOC-06B` Rewards routes and `DOC-13` reward-instrument logic |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06B`, `DOC-06D`, `DOC-07`, `DOC-08`, `DOC-09`, `DOC-11`, `DOC-13`, `DOC-15`, `DOC-18`, `DOC-22`, app route map, status matrix, open-questions register, traceability matrix |
| Substantive commit | `298ab49` |
| Founder approval | RWD-01 to RWD-16 approved on `2026-07-21`; hold-versus-expiry treatment deferred |

**Decision**

`REWARDS-ROOT`, labelled `My Rewards`, manages canonical issued reward instruments through route-local Active and History views. Active contains non-terminal `Available`, `Action Required`, `In Progress`, and `Under Review` instruments. History contains terminal `Used`, `Credited`, `Expired`, and `Reversed` instruments. Search, instrument filters, ordering, cards, route states, and origin-preserving return behavior are defined without creating extra routes.

`REWARD-DETAIL` is the full reward-information and terms surface. Checkout rewards normally show availability and conditions without a direct-use action because DOC-09 checkout is the canonical selection point after payment-card/profile choice. External instruments may use configured QR, code, copy, or partner actions; miles show fulfilment progress. Viewing, revealing, copying, or opening a partner destination does not confirm use. One authoritative, idempotent redemption or fulfilment result governs lifecycle status and uncertain outcomes block unsafe repeated use.

MVP reward instruments are single-use by default and do not create a monetary partial-use balance. External vouchers and miles are launch-supported reward types, subject to partner-specific integration and operational readiness. Reward records separately preserve instrument type, earning source, participant role where applicable, program context, campaign/offer/entitlement source, and fulfilment method. Referral role is not an instrument type; issued referral rewards use the same canonical instrument and status model as other rewards.

**Rationale**

One canonical issued-reward route and lifecycle prevents duplicate schemas, conflicting statuses, checkout miscalculation, false redemption, and wallet-like presentation. Separating instrument, source, role, program, campaign, entitlement, and fulfilment dimensions preserves referral and partner context without overloading a generic reward type. Keeping checkout selection in DOC-09 maintains payer review and authorization as the payment control point.

**Alternatives Considered**

- Separate Active, Used, and Expired root views were replaced by Active and History because terminal outcomes belong together and status filters remain available.
- A default direct-use action from Reward Detail was rejected because checkout reward selection should follow obligation and payment-method selection.
- A separate referral reward schema/status family was rejected because referral describes earning source and participant role, not a different issued-instrument model.
- Monetary partial use was rejected for MVP because it would introduce balance-like behavior and substantially more accounting, reconciliation, and expiry complexity.
- Treating external vouchers and miles as future-only was rejected; capability is launch-supported while each partner method remains activation-gated.

**Consequences And Handoffs**

DOC-06B owns route presentation and navigation. DOC-09 owns checkout selection, recalculation, and authorization review. DOC-13 owns eligibility, lifecycle, dimensions, use, fulfilment, reversal, and restoration meaning. DOC-07/08 own disclosure and communication; DOC-11 owns refund/chargeback handoff; DOC-15 owns privacy and credential boundaries; DOC-18 must define final schema/events; DOC-22 must define operational controls. The status-display matrix is the user-facing alignment reference.

**Supersedes / Superseded By**

Supersedes the earlier three-view Rewards baseline, working-label wording, unresolved external-reward launch-scope wording, and any implication that viewing/revealing a reward confirms use or that Reward Detail independently owns checkout.

**Remaining Open Items**

- Whether a reward hold pauses, extends, permits, or reverses expiry.
- Final external-voucher and miles partners, credential contracts, fulfilment methods, reconciliation, and activation readiness.
- Final DOC-18 schema, idempotency keys, canonical event/reason model, credential references, and unknown-result recovery.
- Final My Rewards visual styling/icon and any future fixed-count usage extension.

### `DEC-2026-007` - Me Account-Control Route And Child-Destination Boundaries

| Field | Record |
| --- | --- |
| Date | `2026-07-22` |
| Status | Accepted |
| Primary owner | `DOC-06B`, Me route |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06B`, `DOC-06C`, `DOC-06D`, `DOC-08`, `DOC-10`, `DOC-12`, `DOC-15`, `DOC-18`, `DOC-22`, app route map, open-questions register, traceability matrix |
| Substantive commit | `0586a37` |
| Founder approval | Approved on `2026-07-22` |

**Decision**

`ME-ROOT` is the permanent mixed-role account and user-control destination opened by the bottom-navigation Me button. It uses a fixed, vertically grouped list and does not use payer/payee tabs, a role switch, a duplicate dashboard shortcut grid, or user-reorderable sections. Its confirmed order covers Header, compact Action Required, Account Information, Security & Privacy, Bills & Tenancies, Payments & Records, Rewards & Programs, Referral Program, Preferences & Settings, Help & Support, About PayPlus, and bottom Log Out.

Account information is masked by default. Revealing sensitive information through a Me child route requires the existing PayPlus payment passcode for MVP, with additional step-up where required. `ACCOUNT-PROFILE`, `ACCOUNT-SECURITY`, and `PRIVACY-DATA-CONTROLS` remain separate destinations with distinct purposes.

`ACTIVITY-ROOT` remains the single account-level payer/payee financial activity route. `RECEIVING-DETAILS` manages the approved payout destination used when the user acts as payee and is not another activity route. `ARCHIVED-EVIDENCE-LIST`, labelled Archived Documents, contains archived or previous evidence only and is not a general archive. More remains separate and governs dashboard shortcut management, reorder, restore-default, overflow, and secondary services.

**Rationale**

A permanent mixed-role account route preserves discoverability for users who may act as payer, payee, or both without forcing a role switch. Reusing established feature routes avoids duplicate functionality and ownership. Separating Activity from receiving configuration, and archived evidence from general records, keeps each route understandable and implementable. Keeping More separate prevents shortcut customization from being confused with account controls.

**Alternatives Considered**

- Payer/payee tabs or a role switch in Me were rejected because one account may perform both roles and the account controls are shared.
- Hiding Me or core controls through ordinary admin placement was rejected because account, security, privacy, support, legal, and logout access must remain discoverable.
- A separate receiving-activity route was rejected because `ACTIVITY-ROOT` already covers payer and payee financial activity.
- A general Archived Records route was rejected because archived bills, requests, instructions, and activities remain with their owning routes.
- Combining More with Me was rejected because shortcut arrangement and overflow are distinct from account information, records, settings, and preferences.

**Consequences And Handoffs**

DOC-06B owns route presentation, destination relationships, entry and return behavior. DOC-06C/DOC-12 own evidence behavior; DOC-08 owns notification settings and delivery; DOC-10 owns payout-destination rules; DOC-15/DOC-19 own masking, passcode, step-up, and privacy/security controls; DOC-18 must define final objects and events; DOC-22 must define admin and operations controls. Established Bills, Payment Profile, Activity, Receipts, Rewards, and Referral destinations retain their existing owners.

**Supersedes / Superseded By**

Supersedes the prior undefined Me route baseline and shorthand Me/account entry labels. It does not supersede the established destination behavior owned by other documents.

**Remaining Open Items**

- Exact child-screen fields, layouts, and visual design.
- Final identity-verification display labels and technical status mapping.
- Final receiving-destination workflow and Archived Documents list/detail behavior.
- Final language/theme options, Support/About/Terms content, Membership destination, and More shortcut-management UI.

### `DEC-2026-008` - Canonical YAML With Human-Readable Document Control Mirror

| Field | Record |
| --- | --- |
| Date | `2026-07-22` |
| Status | Accepted |
| Primary owner | `DOC-00` documentation governance |
| Affected documents | `AGENTS.md`, documentation change-integration workflow, all 23 active YAML-backed documents, DOC-22 title, and DOC-00 repository tree |
| Substantive commit | `53bfc19` |
| Founder approval | Approved on `2026-07-22` |

**Decision**

YAML front matter remains the canonical metadata source for AI agents, validation, indexing, and later specification generation. Every active document that uses YAML must also present the same values in a human-readable `Document Control` table immediately below its H1 title. The YAML and table must be updated and verified together whenever metadata changes.

Empty placeholders are exempt until substantive drafting begins. Backup files are excluded from mechanical presentation updates. A document without established YAML metadata must not receive invented metadata solely to create a table.

**Rationale**

Canonical YAML preserves structured machine readability while the synchronized table gives founders, advisers, and reviewers a clean rendered presentation. Keeping one canonical source and one verified display mirror avoids choosing between AI usability and human readability. Placeholder and backup exclusions prevent speculative metadata and unnecessary historical-file churn.

**Alternatives Considered**

- Replacing YAML with tables was rejected because it would weaken structured metadata processing and later AI-execution generation.
- Keeping YAML only was rejected because raw metadata is visually poor in ordinary document review.
- Adding speculative metadata to every placeholder or partial document was rejected because unknown ownership, version, status, approval, and relationship values must not be invented.

**Consequences And Handoffs**

DOC-00, `AGENTS.md`, and the documentation change-integration workflow now require synchronized metadata presentation. Future edits must treat YAML as canonical and check the corresponding table for drift. Newly drafted formal documents and previously empty placeholders must adopt both representations when their metadata becomes known.

The physical repository structure was confirmed intact. DOC-00 now contains a repaired current ASCII structure illustration, and its lifecycle arrows and the DOC-22 title separator no longer contain corrupted presentation characters.

**Supersedes / Superseded By**

Supersedes the YAML-only presentation convention. It does not change document authority, product requirements, route ownership, or domain behavior.

**Remaining Open Items**

- Define DOC-22 metadata before adding its synchronized control table.
- Apply the standard to each currently empty formal or supporting placeholder when substantive drafting begins.

### `DEC-2026-009` - Me Account Information, Security, And Privacy Child Routes

| Field | Record |
| --- | --- |
| Date | `2026-07-22` |
| Status | Accepted |
| Primary owner | `DOC-06B`, Me account child routes |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06B`, `DOC-06D`, `DOC-07`, `DOC-08`, `DOC-15`, `DOC-18`, `DOC-22`, route map, status matrix, open questions, traceability matrix |
| Substantive commit | `b5879e1` |
| Founder approval | Approved on `2026-07-22` |

**Decision**

`ACCOUNT-PROFILE`, labelled Account Information, displays permitted profile/contact information, the four user-facing identity-verification labels, controlled contact changes, and account closure. Login name is immutable after first setup; PayPlus User ID is copyable. `Pending`, `Failed`, and `Update Required` show `Verify Now`; `Verified` shows no action. `IDENTITY-VERIFICATION` is a reusable controlled flow that returns to its origin and must not create duplicate provider submissions.

`ACCOUNT-SECURITY`, labelled Login & Security, owns login password, Payment Passcode entry, permitted Two-Step Verification and Biometric Unlock toggles, Trusted Devices, and recovery/support entry. `PAYMENT-PASSCODE-SETTINGS` owns passcode change/reset and the optional user preference requiring passcode confirmation for card or payment-profile changes. Optional toggles cannot disable mandatory new-device, risk, contact-change, closure, or provider-required authentication.

`PRIVACY-DATA-CONTROLS`, labelled Privacy & Data, separates optional direct-marketing, personalization, and approved partner-data-use choices from mandatory processing. It owns data access/export, governed correction, retention/deletion requests, and request history using `Submitted`, `In Progress`, `Action Required`, `Completed`, and `Unable to Complete`. Completed exports use protected, time-limited in-app access. Account closure remains an Account Information flow and is not immediate deletion.

**Rationale**

Three distinct routes match user expectations while preserving clean ownership between account information, authentication/security, and privacy rights. Reusable verification and passcode screens avoid duplicate flows. Shared status mappings and protected handoffs keep provider, security, privacy, and operational complexity out of the root UI without losing implementation requirements.

**Alternatives Considered**

- Combining security and privacy into one detail route was rejected because authentication controls and privacy requests have materially different purposes and data handling.
- Placing verification updates only under Privacy & Data was rejected because users expect verification status and immediate action in Account Information.
- Creating separate root routes for identity verification or payment-passcode settings was rejected because both are controlled child flows.
- Showing legal name, ID reference, provider payloads, or internal reasons in Account Information was rejected in favor of status-only presentation.
- Treating account closure as deletion was rejected because operational blockers, cancellation, finalization, and retention duties remain distinct.

**Consequences And Handoffs**

DOC-06B owns route behavior and return context. DOC-08 owns notifiable events and destinations; DOC-15 owns privacy, masking, retention, and protected-change boundaries; the status matrix owns user-facing alignment. DOC-18 must define final objects/events and provider-state projections, DOC-19 must define security implementation, and DOC-22 must define operations and admin controls. No wallet, open P2P, cashout, or payment-authorization behavior is introduced.

**Supersedes / Superseded By**

Supersedes the prior Me baseline in which the three child routes were named but their detailed behavior, identity labels, contact changes, security controls, privacy requests, and closure flow remained pending. It does not supersede established KYC/KYB, payment, payout, evidence, risk, notification, or retention ownership.

**Remaining Open Items**

- Final external-provider/backend mapping into the four identity-verification labels.
- Final DOC-19 recovery factors, retry/lockout rules, session duration, and step-up implementation.
- Detailed account-closure screen design and final operational sequencing.
- Privacy-request service timelines, export format, and final legal/provider wording.
- Remaining Me child routes and final visual design.

### `DEC-2026-010` - Multiple Private Receiving Info Profiles And Destination Snapshots

| Field | Record |
| --- | --- |
| Date | `2026-07-26` |
| Status | Accepted |
| Primary owner | `DOC-06B`, Receiving Info route; `DOC-10`, payout destination |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06B`, `DOC-06C`, `DOC-06D`, `DOC-07`, `DOC-08`, `DOC-09`, `DOC-10`, `DOC-12`, `DOC-14`, `DOC-15`, `DOC-18`, `DOC-22`, route map, glossary, status matrix, traceability |
| Substantive commit | `88c7c33` |
| Founder approval | Receiving Info proposal, alignment, and final commit scope approved on `2026-07-26` |

**Decision**

`RECEIVING-INFO` is a private payee-side library of multiple reusable, user-linked, versioned receiving profiles. It is optional and is not the sole payout source of truth. Each request, obligation, payment, and payout uses a separate destination snapshot that is not mutated by later source-profile edits or archive.

Profiles support masked list/detail display, optional nickname, add/edit, proof where required, readiness, retained versions, and archive instead of hard deletion. Payers cannot browse a payee's profile library. Payee-created requests require a selected destination before sending. Destination changes after payer acceptance follow the replacement rules in the owning documents; payer-selected changes notify a linked payee without creating a payee approval or payout-delay gate.

**Rationale**

Reusable profiles improve payee efficiency while immutable context snapshots preserve payer authorization, auditability, non-user-payee support, privacy, and payout integrity.

**Alternatives Considered**

- A single approved payout account was rejected because payees may manage multiple destinations.
- Treating the current saved profile as payout truth was rejected because edits or archive could silently redirect an accepted or authorized payment.
- Exposing a payee's library to payers was rejected for privacy and purpose-limitation reasons.

**Consequences And Handoffs**

DOC-06B owns route behavior; DOC-10 owns destination and payout rules; DOC-12/DOC-14 own proof and review; DOC-15 owns masking and access; DOC-18/DOC-22 must define final objects, events, review, configuration, and audit.

**Supersedes / Superseded By**

Supersedes singular `RECEIVING-DETAILS` as the active product model. Historical version and decision records remain unchanged.

**Remaining Open Items**

Final methods, fields, external validation capability, name matching, proof types, review SLA, failure mapping, conditional step-up, and technical/admin design.

### `DEC-2026-011` - Canonical Request Lifecycle And State-Domain Separation

| Field | Record |
| --- | --- |
| Date | `2026-07-26` |
| Status | Accepted |
| Primary owner | `DOC-06A`, request lifecycle |
| Affected documents | `DOC-01` to `DOC-12` where affected, `DOC-18`, `DOC-22`, glossary, open questions, status matrix, route register, traceability |
| Substantive commit | `88c7c33` |
| Founder approval | Canonical request-state model and repository alignment approved on `2026-07-26` |

**Decision**

The request lifecycle is `Draft`, `Pending Evidence Verification`, `Pending Receiver Action`, `Accepted`, `Rejected`, `Expired`, or `Cancelled`. While receiver action is pending, the sender sees `Reviewing` and the receiver sees `Awaiting`.

Submission, delivery, sharing, viewing, reminding, acceptance, rejection, expiry, cancellation, linking, archive, and restoration are events or visibility transitions. Evidence status, obligation readiness, payment/payout status, linked case lifecycle, and archive visibility remain separate state domains. A payer-created evidence-backed obligation may proceed without a request or payee acceptance; a payee-created request requires payer acceptance before separate payment authorization.

**Rationale**

One canonical lifecycle avoids overloaded status fields, contradictory user labels, invalid data models, and accidental treatment of request acceptance as payment authorization.

**Alternatives Considered**

- One combined request/payment status family was rejected because request, evidence, obligation, payment, payout, dispute, and archive records have different lifecycles.
- Treating sent, viewed, reminded, or archived as request states was rejected because they are events or visibility.
- Requiring every payer-created payment to use a request was rejected because payer-created evidence-backed obligations may proceed directly.

**Consequences And Handoffs**

DOC-06A owns lifecycle meaning; DOC-06B owns route display; DOC-12 owns evidence; DOC-06C owns readiness; DOC-09 to DOC-11 own payment, payout, and linked cases; DOC-18/DOC-22 must implement separate objects, projections, events, reason codes, and audit records.

**Supersedes / Superseded By**

Supersedes mixed request states such as `Viewed`, `Approved for Payment`, payment outcomes, dispute status, or archive status appearing in the request lifecycle.

**Remaining Open Items**

Final physical schema, reason codes, event payloads, idempotency, detailed case actions, and operational limits.

### `DEC-2026-012` - Sensitive Reveal And Material-Change Authentication Boundary

| Field | Record |
| --- | --- |
| Date | `2026-07-26` |
| Status | Accepted |
| Primary owner | `DOC-15`, privacy and protected-data handling |
| Affected documents | `DOC-05`, `DOC-06B`, `DOC-06C`, `DOC-06D`, `DOC-07`, `DOC-10`, `DOC-15`, `DOC-18` |
| Substantive commit | `88c7c33` |
| Founder approval | Sensitive reveal and change-authentication rules approved on `2026-07-26` |

**Decision**

Prominent reveal of approved masked sensitive values and material changes to identity, contact, security, credential, or Receiving Info data require payment passcode or approved reauthentication before route-specific OTP, provider, review, or confirmation controls. Ordinary permitted viewing or downloading of evidence, invoices, receipts, statements, and payment proof does not require an additional prompt solely because the document is opened or downloaded.

**Rationale**

Prominent full-value display and material data changes create account-takeover and shoulder-surfing risk. Ordinary controlled document access has different user intent and usability consequences and remains governed by session, role, purpose, masking, and authorization controls.

**Alternatives Considered**

- Requiring passcode for every permitted document view/download was rejected as disproportionate.
- Allowing sensitive material changes with confirmation only was rejected because an unattended or compromised device could alter identity or recovery-critical information.

**Consequences And Handoffs**

DOC-15 owns the human-readable privacy baseline. DOC-19 must define final factors, session, step-up, retry, recovery, and lockout mechanics. DOC-18 must retain audit signals without exposing sensitive values in analytics.

**Supersedes / Superseded By**

Clarifies `DEC-2026-009` by separating prominent sensitive reveal and material changes from ordinary permitted document access.

**Remaining Open Items**

Final DOC-19 implementation, risk-triggered step-up, provider requirements, session freshness, and recovery mechanics.

### `DEC-2026-013` - Change Impact And Prototype Lifecycle Governance

| Field | Record |
| --- | --- |
| Date | `2026-07-26` |
| Status | Accepted |
| Primary owner | `DOC-00`, documentation governance |
| Affected documents | `AGENTS.md`, `DOC-00`, documentation integration workflow, prototype workflow, documentation and diagram indexes, prototype registry, route register |
| Substantive commit | `88c7c33` |
| Founder approval | Workflow improvements and final audited commit scope approved on `2026-07-26` |

**Decision**

Material documentation changes begin with one task-level Change Impact Manifest, proceed owner-first through only materially affected files, synchronize parent/family/register/acceptance references, and end with one integrated validation pass. Prototypes are governed review aids, not sources of truth. Each must declare purpose, source baseline, status, scope, limitations, and validation; only one may be current for the same scope, and superseded artifacts are deleted or clearly archived.

No current prototype is registered at this baseline. Stale JPG exports, simplified user-flow diagrams, and the unvalidated mobile prototype were excluded from the substantive commit.

**Rationale**

The workflow prevents missed alignment without repeatedly scanning the full repository after every small edit. Prototype lifecycle controls prevent obsolete or exploratory artifacts from being mistaken for current product requirements.

**Alternatives Considered**

- Repeated repository-wide checks after each file were rejected as inefficient.
- Committing all visual artifacts because they exist locally was rejected because several predated the accepted source baseline.
- Treating prototypes as implementation authority was rejected because formal source documents own product behavior.

**Consequences And Handoffs**

Future agents must use the impact manifest and integrated review. Route changes update the route register and applicable diagram. Prototype work follows the dedicated workflow and returns material discoveries to the owning documents before becoming aligned.

**Supersedes / Superseded By**

Supersedes ad hoc impact checking and unregistered coexisting prototypes.

**Remaining Open Items**

The next prototype must be corrected, validated, assigned a source commit, and explicitly registered before it becomes a current reference.

### `DEC-2026-014` - Personal Archive Projection And Controlled Obligation Restore

| Field | Record |
| --- | --- |
| Date | `2026-07-26` |
| Status | Accepted |
| Primary owner | `DOC-06B`, archive navigation; `DOC-06C`, Bills/rent archive and restore behavior |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06B`, `DOC-06C`, `DOC-06D`, `DOC-08` to `DOC-12`, `DOC-14`, `DOC-15`, `DOC-18`, `DOC-22`, glossary, traceability registers, route maps |
| Substantive commit | `9dc8015` |
| Founder approval | Archive hierarchy, eligibility, evidence treatment, restoration, and status rules approved on `2026-07-26` |

**Decision**

PayPlus uses `ARCHIVED-ROOT` as the archive hub, with `ARCHIVED-BILLS-LIST` for archived bill, fee, rent, and tenancy obligations and `ARCHIVED-DOCS-LIST` for evidence archived with its parent and superseded evidence versions. Archive is a per-user visibility projection; it does not change the canonical obligation, counterparty visibility, party linkage, completed transaction history, or retained snapshots.

The sole current evidence of an active obligation cannot be archived independently. Replacing accepted evidence preserves the prior version as non-restorable. Archiving an obligation also archives its current evidence in that user's projection. An obligation may be restored only when its archive-time class is restore-eligible and current operational blockers permit restoration. Restore revalidates current evidence, recipient, compliance, and risk conditions and does not reactivate reminders, instructions, schedules, or prior payment authorization.

**Rationale**

Separating archived obligations from archived evidence preserves the distinction between an evidence-backed obligation and the documents that support it. Per-user projection avoids one party's housekeeping action changing another party's records or operational payment truth. Controlled restore prevents archived records from bypassing current evidence, identity, recipient, compliance, risk, payment, payout, refund, or dispute controls.

**Alternatives Considered**

- One combined archive list was rejected because obligations and evidence have different meaning, ownership, and restore behavior.
- Allowing the sole current evidence to be archived alone was rejected because an active obligation would become intentionally evidence-free.
- Treating `Cannot be restored` as a lifecycle status was rejected; restore eligibility is a contextual capability and explanation.
- Automatically archiving expired obligations was rejected; expiry changes status but does not change user visibility.

**Consequences And Handoffs**

`DOC-18` must define the canonical data model, projection records, audit events, version lineage, and blocker evaluation. `DOC-22` must define future admin review and restore-on-behalf controls. Prototype work must represent this route family only after alignment with the approved source documents.

**Supersedes / Superseded By**

Supersedes the singular `ARCHIVED-EVIDENCE-LIST` destination and any implication that archive changes counterparty or canonical operational state.

**Remaining Open Items**

Final visual design, technical schema and event contracts, admin workflow detail, and implementation acceptance tests remain to be completed in their owning layers.

### `DEC-2026-015` - Hierarchical Route-Diagram Governance

| Field | Record |
| --- | --- |
| Date | `2026-07-26` |
| Status | Accepted |
| Primary owner | `DOC-00`, documentation governance |
| Affected documents | `AGENTS.md`, Documentation Change Integration Workflow, diagram index, route register, DOC-06 family, route-family diagrams |
| Substantive commit | `9dc8015` |
| Founder approval | Hierarchical Mermaid approach and preservation of the prior map approved on `2026-07-26` |

**Decision**

PayPlus route diagrams use a hierarchy. The app-level map stops at direct global destinations. Each material route family owns a detailed map. Parent maps stop at child-route or documented handoff boundaries and must not duplicate another family's internal flow. The route register remains the canonical route inventory; Mermaid diagrams are visual navigation aids.

The former all-in-one route map is retained as a dated, superseded, non-authoritative snapshot. Trivial leaf screens do not require separate diagrams unless their behavior becomes materially complex.

**Rationale**

Hierarchical maps keep navigation understandable as the product grows, expose missing child destinations without creating a single unreadable graph, and preserve one canonical route inventory.

**Alternatives Considered**

- Continuing one all-in-one route map was rejected because overlapping route families and repeated handoffs obscured ownership.
- Deleting the prior map was rejected because a dated snapshot is useful for comparison and audit history.
- Creating a separate map for every leaf screen was rejected as unnecessary documentation overhead.

**Consequences And Handoffs**

Future route changes must update the route register and only the affected diagram level. New route-family maps must identify status, owner, scope, handoffs, and source documents. Superseded maps must remain clearly non-authoritative.

**Supersedes / Superseded By**

Supersedes the single-map route documentation model.

**Remaining Open Items**

Future route families may receive detailed maps as their behavior becomes materially defined. Mermaid render automation remains optional until the repository adopts a supported validation toolchain.

### `DEC-2026-016` - Pay+ Action Sheet And Request-Direction Boundary

| Field | Record |
| --- | --- |
| Date | `2026-07-27` |
| Status | Accepted |
| Primary owner | `DOC-06B`, Pay+ action-sheet behavior and route handoffs |
| Affected documents | `DOC-01` to `DOC-09` where materially affected, `DOC-12`, `DOC-18`, `DOC-22`, route diagrams, route register, traceability matrix, open-questions register |
| Substantive commit | `cd75183` |
| Founder approval | Pay+ principles, request directions, alignment scope, and commit approved on `2026-07-27` |

**Decision**

`PAYPLUS-ACTION-SHEET` is a slide-up sheet, not an independent root route. Its five MVP icon-and-label actions use two rows: `Pay a Bill` and `Pay Rent` on the first row; `Add Bill / Rent`, `Continue Payment`, and `Request Payment` on the second.

Pay+ `Request Payment` starts a payee-to-payer payment request through `REQUESTS-NEW`. A payer-to-payee request is a separate optional linking request initiated from an approved bill/rent detail or linking context. Acceptance may create shared visibility or communication but is not payment authorization and is not required for a direct payer-created obligation/payment.

The sheet creates no business object by itself. Each action hands off to its owning route, which revalidates evidence, eligibility, risk, authorization, payment, and payout gates. Exact visual design remains open.

**Rationale**

The five-action arrangement reflects PayPlus's evidence-backed payment purpose while keeping common payment, setup, continuation, and payee-request actions accessible. Separating request directions prevents payer-created direct payments from being incorrectly gated by payee acceptance and prevents the Pay+ payment-request action from being mistaken for optional party linking.

**Alternatives Considered**

- Treating every payer-created payment as a request was rejected because a payer may create and pay an evidence-backed obligation without a linked PayPlus payee.
- Combining payee-to-payer payment requests and payer-to-payee linking requests under one Pay+ action was rejected because their purpose and acceptance consequences differ.
- Finalizing exact visual measurements and motion values now was deferred; only the accepted layout and interaction principles are fixed.

**Consequences And Handoffs**

`DOC-06C` owns Bills/rent selection and setup, `DOC-09` owns checkout and payment instructions, and `DOC-06B` owns request-route and Pay+ handoffs. `DOC-18` must define privacy-safe action-sheet events, while `DOC-22` must define controlled availability and audit behavior without changing action semantics or bypassing destination gates.

**Supersedes / Superseded By**

Supersedes active wording that treats a direct payer-created obligation/payment as a payer-created payment request. Historical revision records remain unchanged.

**Remaining Open Items**

Exact iconography, dimensions, spacing, blur strength, animation duration/easing, final styling, future added-button layout, technical event payloads, and final admin UI/permission design remain open.

### `DEC-2026-017` - More Shortcut Management And Route Boundary

| Field | Record |
| --- | --- |
| Date | `2026-07-27` |
| Status | Accepted |
| Primary owner | `DOC-06B`, More route behavior and shortcut-management UX |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06A`, `DOC-06B`, `DOC-06D`, `DOC-15`, `DOC-18`, `DOC-22`, route diagrams, route register, traceability matrix, open-questions register |
| Substantive commit | `4aa7d02` |
| Founder approval | More behavior, shortcut rules, route boundary, compact diagram, alignment scope, and commit approved on `2026-07-27` |

**Decision**

`MORE-ROOT` is one route with Normal and Manage Shortcuts modes; the modes and their screen sections are not child routes. Home supports a default and maximum of 8 shortcuts: up to 7 user-configurable entries plus protected `More`, which remains visible as the final shortcut. Users may keep fewer configurable entries, reorder or remove eligible shortcuts, add approved entries, save account-level preferences, and restore the current eligible admin default.

Normal mode contains dynamic `Home Shortcuts` and `Other Shortcuts & Services` sections. Entries may move between those sections as Home placement changes. Tapping an entry hands off to its independently owned destination; More does not own destination behavior, replace `ME-ROOT`, or change route permissions or business rules.

**Rationale**

One route with two internal modes keeps shortcut discovery and management understandable without creating artificial child routes. Protected More access ensures users can recover and manage shortcuts even when they keep fewer than 7 configurable entries. Dynamic sections avoid treating Home placement as a permanent product category.

**Alternatives Considered**

- Treating Normal mode, Manage mode, shortcut sections, save, restore, and prompts as separate route nodes was rejected because those items are internal UI states or actions.
- Allowing `More` to be removed or displaced was rejected because it would remove the user's recovery and shortcut-management entry.
- Treating secondary destinations as features owned by More was rejected because each destination retains its established owner and controls.

**Consequences And Handoffs**

`DOC-15` owns shortcut-preference privacy treatment, `DOC-18` owns future data objects and privacy-safe events, and `DOC-22` owns the approved catalog, current default, availability rules, configuration versioning, and admin audit controls. The compact Mermaid presents only the route boundary, two internal modes, and generic destination handoff; detailed UI behavior remains in DOC-06B.

**Supersedes / Superseded By**

Supersedes active wording that described More detail as pending and any diagram treatment that elevated internal More actions or sections into routes.

**Remaining Open Items**

Final visual styling, exact motion and interaction design, and optional post-replacement Undo behavior remain open. Final DOC-18 implementation structures and DOC-22 admin UI and permission details remain deferred to their owning technical layers.

### `DEC-2026-018` - Notification Route Family And Signal Separation

| Field | Record |
| --- | --- |
| Date | `2026-07-27` |
| Status | Accepted |
| Primary owners | `DOC-06B` route behavior and `DOC-08` notification content, delivery, and preference rules |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06B`, `DOC-06D`, `DOC-08`, `DOC-15`, `DOC-18`, `DOC-22`, glossary, route diagrams, route register, status-display matrix, requirements traceability matrix, open-questions register |
| Substantive commit | `846c13d` |
| Founder approval | Notification route hierarchy, screen behavior, signal boundaries, identifier model, alignment scope, and commit approved on `2026-07-27` |

**Decision**

`NOTIFICATION-ROOT` is the parent route for `NOTIFICATION-INBOX`, `NOTIFICATION-DETAIL`, and `NOTIFICATION-SETTINGS`. Generic entry defaults to Inbox; the Home Inbox icon opens Inbox and Me Notification Settings opens Settings. Inbox and Settings cross-link without repeated route-stack loops and preserve a safe source-aware return. `NOTIFICATION-LIST` and `NOTIFICATION-CARD` are screen components, while Archived is an Inbox filter rather than a route.

Every notification card opens Detail before a material action. Detail displays permitted content and mapped context, then revalidates current domain state, user permission, route target, and action availability before handing off to the owning product destination. Read, unread, archive, restore, and Mark All Read change only the recipient-specific Inbox presentation and must not resolve Action Required or mutate the source domain.

Notification category (`System`, `Service`, `Transaction`, or `Promotion`), recipient presentation (`Unread`, `Read`, or `Archived`), owning-domain status, owning-domain Action Required, and per-channel delivery status are separate concepts. Each recipient message requires a unique message identifier and must remain traceable to its event, optional batch, source event/object, recipient and role, template version, registered route target, correlation/causation/deduplication references, timestamps, and channel-delivery attempts.

**Rationale**

A parent route with three child screens gives Inbox and Settings reciprocal access without placing notification ownership under Home or Me. Separating presentation, domain, and delivery states prevents reading or archiving a message from changing payment, request, evidence, payout, reward, privacy, support, or other business state. Recipient-level identifiers and source lineage support auditability, operations, delivery troubleshooting, and later implementation without exposing internal technical states to users.

**Alternatives Considered**

- Treating Archived as a separate route was rejected because it renders the same Inbox records under different selection criteria.
- Treating notification list and card as routes was rejected because they are components of Inbox.
- Executing material domain actions directly from a card was rejected because current state and permission must be revalidated in Detail.
- Storing category, read/archive, Action Required, domain status, and delivery outcome in one status field was rejected because they have different owners and lifecycles.
- Making Me the owner of Notification Settings was rejected; Me is a direct entry point while the screen remains a child of `NOTIFICATION-ROOT`.

**Consequences And Handoffs**

`DOC-06B` owns route-level behavior, entry, return, filters, and screen interaction. `DOC-08` owns event/message eligibility, category, channel, template, preference, retention, and delivery rules. `DOC-15` governs personal-data treatment and the underlying marketing, personalization, and partner-data-use choices. `DOC-18` must define the physical notification/event/message/batch/delivery-attempt model and mappings. `DOC-22` must define controlled templates, manual or campaign sends, provider operations, lookup, permissions, configuration, and audit controls.

**Supersedes / Superseded By**

Supersedes active wording that described Notification Inbox or detailed notification IA as pending, placed Notification Settings under Me ownership, or did not separate Inbox presentation from owning-domain status and delivery state.

**Remaining Open Items**

Final visual styling, search matching, archive retention and disposition, provider capabilities, templates, legally validated service classifications, quiet hours, retry/fallback thresholds, physical schema, and detailed admin workflow remain open under their identified owners.

### `DEC-2026-019` - Authentication And Account-Access Model

| Field | Record |
| --- | --- |
| Date | `2026-07-27` |
| Status | Accepted |
| Primary owners | `DOC-15` account/privacy rules and `DOC-06B` route behavior |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06A`, `DOC-06B`, `DOC-06D`, `DOC-07`, `DOC-08`, `DOC-15`, `DOC-18`, `DOC-22`, glossary, route register, requirements traceability matrix, open-questions register |
| Substantive commit | `3d8d9ec` |
| Founder approval | Authentication/account-access model, alignment scope, and commit approved on `2026-07-27` |

**Decision**

One PayPlus account has one unique verified primary email and may use explicitly enabled email/password, Google, and Apple login methods. External provider identities are linked by stable provider identifier; matching email alone never creates, links, merges, or transfers an account. A provider identity belongs to one PayPlus account.

Google/Apple registration may create a restricted account without an initial PayPlus password. The user may later select `Set Password` in `ACCOUNT-SECURITY`; after setup, the action becomes `Change Password`. Linking or unlinking Google/Apple requires an authenticated session, fresh approved reauthentication, successful provider authentication where applicable, explicit confirmation, audit, and security notification. The final usable login method cannot be removed.

A restricted account requires a unique verified primary email, at least one usable login method, and acceptance of Terms and Privacy notices. It may enter `HOME-ROOT` before phone verification, identity verification, and payment-passcode setup. Those controls remain mandatory before payment or another financially restricted action.

**Rationale**

This model reduces initial registration friction while preserving one-account identity, explicit ownership of external login methods, and strong payment activation controls. It avoids unsafe email-based account merging and allows users to add convenient login methods later without creating duplicate PayPlus accounts.

**Alternatives Considered**

- Requiring password, phone, identity verification, and payment passcode before any dashboard access was rejected because it creates unnecessary registration abandonment before a financial action.
- Treating matching provider and PayPlus emails as permission to auto-link accounts was rejected because email equality is not proof of intended account linkage.
- Requiring every social-authenticated user to set a password during registration was rejected because the provider login is already a usable authentication method.
- Allowing removal of the final login method was rejected because it could leave the account inaccessible.

**Consequences And Handoffs**

`DOC-06B` owns the route-level account-access and Account Security behavior. `DOC-15` owns unique-email, account-linking, data classification, privacy, and material-change requirements. `DOC-07` owns user-facing explanation, `DOC-08` owns security notifications, `DOC-18` must define the future objects and events, `DOC-19` must define security implementation, and `DOC-22` must define authorized support/admin handling.

**Supersedes / Superseded By**

Supersedes active wording that required a PayPlus password and SMS phone verification during initial registration for every account, treated phone/login name as general login methods, or left provider linking to email equality.

**Remaining Open Items**

Detailed `AUTH-ENTRY`, `AUTH-LOGIN`, and `AUTH-REGISTRATION` UI and failure behavior; provider-specific conflicts; recovery; retry and lockout; session/device and 2FA mechanics; protected-deeplink and post-authentication return behavior; and final technical/admin implementation remain open under their identified owners.

### `DEC-2026-020` - Entrance, Authentication, Registration, And Account Activation

| Field | Record |
| --- | --- |
| Date | `2026-07-28` |
| Status | Accepted |
| Primary owners | `DOC-06B` route behavior and `DOC-07` authentication outcome/message presentation |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06A`, `DOC-06B`, `DOC-06D`, `DOC-07`, `DOC-08`, `DOC-13`, `DOC-15`, `DOC-18`, `DOC-22`, glossary, route register, requirements traceability matrix, open-questions register, route diagrams |
| Substantive commit | `6f2bd4b` |
| Founder approval | Authentication-route proposal, outcome-message mechanism, alignment scope, commit, and push approved on `2026-07-28` |

**Decision**

`ENTRANCE-ROOT` is the sole unauthenticated app root. It provides approved public non-personalized content, language and public Support/Terms access, and Log In / Create Account actions. `ENTRANCE-CAROUSEL` is a component; a selected item may open `ENTRANCE-PROMOTION-DETAIL`.

`AUTH-LOGIN` resolves an eligible remembered account to `AUTH-LOGIN-FAST` and otherwise opens `AUTH-LOGIN-FULL`. Every successful login renews Fast Login eligibility for one month, while approved risk, device, credential, account, or security changes may end it earlier. User-enabled OS biometric authentication may be presented automatically; password remains the fallback. Log In With Another Account requires confirmation, revokes the current-device session and protected local context, and opens Full Login without unlinking account methods.

Registration uses a temporary registration-attempt record before account creation. The attempt grants no account, login, dashboard, referral-attribution, or financial rights and does not reserve proposed identifiers. Final restricted-account creation atomically rechecks uniqueness, verified email, accepted Terms/Privacy, and attempt validity before claiming identifiers. Killing or leaving the app permits an immediate new attempt; an older attempt may remain for up to 30 minutes of inactivity for cleanup and security without blocking the new attempt.

A restricted account may enter `HOME-ROOT`, but full registration requires `ACCOUNT-ACTIVATION` to complete phone verification, identity verification, and six-digit payment-passcode setup. The route is entered from the post-account setup choice, persistent Home setup banner, or a blocked financial action and returns to the originating context after revalidation.

PayPlus must preserve one canonical Authentication Outcome and Message Matrix. It separates a stable internal Outcome Type ID, an approved user-facing Message ID, and one occurrence/event and correlation reference. Multiple internal outcomes may map to one public message. Exact IDs, approved messages, disclosure levels, CTA mappings, and technical mappings remain open and must not be invented.

**Rationale**

The model reduces account-entry friction without treating a temporary attempt as a customer account or weakening payment readiness. Separating Fast and Full Login keeps routine access simple while preserving controlled fallback and revocation. A canonical outcome/message mapping prevents route-specific wording drift, information leakage, and untraceable support failures.

**Alternatives Considered**

- Treating the public entrance as `AUTH-ENTRY` was rejected because the screen also owns public content, language, Support, and Terms access.
- Reserving email, phone, or provider identifiers during a partial attempt was rejected because an incomplete attempt must not block immediate restart or another valid registration.
- Treating every login as one screen was rejected because remembered-account Fast Login and full method selection have materially different behavior.
- Allowing each route to invent authentication errors was rejected because message disclosure, recovery actions, and operational correlation require one governed matrix.
- Completing all phone, identity, and passcode steps before any dashboard access was rejected in favor of restricted-account access plus persistent, enforceable Account Activation.

**Consequences And Handoffs**

`DOC-06B` owns routes, screen behavior, entry, return, and banner placement. `DOC-07` owns Message IDs, approved wording, disclosure, and CTA presentation. `DOC-15` owns account, identifier, privacy, and sensitive-data rules. `DOC-18` must define registration-attempt, account, session, outcome, message, event, and correlation structures. `DOC-19` must define provider, credential, biometric, retry, lockout, device, and session security. `DOC-20` must define test coverage, and `DOC-22` must define permitted support/admin lookup and controls.

**Supersedes / Superseded By**

Supersedes active use of `AUTH-ENTRY`, login-name-based access, financial-activation terminology, resumable identifier-reserving partial registration, and route-local authentication error definitions.

**Remaining Open Items**

Entrance carousel configuration; exact authentication outcome and message catalogue; provider-specific behavior; Recovery, Phone Verification, Identity Verification, and Payment Passcode Settings details; and final security, data, testing, and admin implementation remain open under their identified owners.

### `DEC-2026-021` - Authentication And Account-Control Route Hierarchy

| Field | Record |
| --- | --- |
| Date | `2026-07-28` |
| Status | Accepted |
| Primary owner | `DOC-06B` |
| Affected documents | `DOC-06B`, route register, diagram index, Authentication route map, Account Activation route map, Me route map |
| Substantive commit | `27583d7` |
| Founder approval | Authentication, Account Activation, and Me route-map hierarchy approved on `2026-07-28` |

**Decision**

`ACCOUNT-ACTIVATION` is an orchestration route that invokes only incomplete account-setup requirements. It is not the canonical parent of the reusable account-control routes.

`PHONE-VERIFICATION` and `IDENTITY-VERIFICATION` are canonically under `ACCOUNT-PROFILE`. `PAYMENT-PASSCODE-SETTINGS` is canonically under `ACCOUNT-SECURITY`. Account Activation may invoke those routes contextually; an activation-originated child returns to Account Activation with refreshed completion state, while a child opened from its canonical parent returns to that parent.

The Authentication map stops at the Account Activation handoff. A separate Account Activation map shows its contextual orchestration, and the Me map retains all existing Me branches while adding the three account-control child handoffs.

**Rationale**

One canonical parent per reusable route prevents duplicate ownership and makes later route drafting and AI implementation easier to trace. Separating the diagrams keeps the authentication overview readable without hiding the activation and account-management relationships.

**Alternatives Considered**

- Keeping Phone Verification, Identity Verification, and Payment Passcode Settings under Account Activation was rejected because the same controls must remain manageable later through Account Profile or Account Security.
- Showing the full activation child tree inside the Authentication map was rejected because it duplicated the child hierarchy and made the route map difficult to read.
- Replacing the Me map with an activation-focused map was rejected because the existing Me destinations remain valid and must be preserved.

**Consequences And Handoffs**

The route register records canonical parentage only. Contextual entry points and source-aware returns belong in DOC-06B transition rules and route-family diagrams. Detailed child-screen behavior remains subject to separate founder review.

**Supersedes / Superseded By**

Supersedes route-register and diagram wording that represented Account Activation as an additional parent of Phone Verification, Identity Verification, or Payment Passcode Settings.

**Remaining Open Items**

Detailed screen behavior, failure handling, provider mapping, retry/lockout, recovery, notification, security, data/event, admin, and acceptance requirements for the three reusable child routes remain open.

### `DEC-2026-022` - Identity Verification Passcode Boundary And Child-Route Readiness

| Field | Record |
| --- | --- |
| Date | `2026-07-28` |
| Status | Accepted |
| Primary owners | `DOC-06B` route behavior and `DOC-15` sensitive-change boundary |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06B`, `DOC-06D`, `DOC-08`, `DOC-15`, `DOC-18`, glossary, status-display matrix, requirements traceability matrix, open-questions register |
| Substantive commit | `4f781c7` |
| Founder approval | First-time identity-verification exception, alignment corrections, and commit approved on `2026-07-28` |

**Decision**

First-time `IDENTITY-VERIFICATION` invoked during `ACCOUNT-ACTIVATION` does not require a pre-existing payment passcode. The user remains in an authenticated restricted-account context and must complete provider-required verification controls.

Later correction, update, or re-verification of an existing identity record requires payment passcode or approved reauthentication before provider submission. The material-sensitive-change rule applies to changes to existing records, not first-time activation.

Identity Verification uses only `Pending`, `Verified`, `Failed`, and `Update Required` as user-facing labels. Internal provider, risk, compliance, or operational suspension must map to `Failed` or `Update Required` according to domain meaning and must not create a fifth label.

`PHONE-VERIFICATION`, `IDENTITY-VERIFICATION`, and `PAYMENT-PASSCODE-SETTINGS` have confirmed route ownership, modes, and return handoffs. Their detailed screen behavior remains pending. Payment Passcode Settings must not be described as fully screen-defined until Set, Change, Reset, validation, failure, and security behavior is approved.

**Rationale**

A user completing first-time identity verification may not yet have created a payment passcode. Requiring that passcode would create a circular activation dependency. Later changes affect an established sensitive identity record and therefore require stronger confirmation. A four-label projection prevents provider and internal states from leaking into inconsistent user-facing terminology.

**Alternatives Considered**

- Requiring payment passcode before every identity-provider submission was rejected because it blocks valid first-time activation before passcode setup.
- Allowing identity correction or re-verification without passcode or approved reauthentication was rejected because it weakens protection for an established sensitive identity record.
- Adding `Suspended` as a user-facing identity label was rejected because the approved four labels already express failed verification or required user correction without exposing internal operational state.
- Treating Payment Passcode Settings as screen-complete was rejected because its detailed UI and security mechanics have not yet been drafted.

**Consequences And Handoffs**

DOC-19 must define OTP, provider, credential, retry, lockout, reset, session, storage, and reauthentication controls without adding a passcode prerequisite to first-time identity verification. DOC-20 must derive positive, negative, interruption, recovery, accessibility, and security acceptance tests. DOC-18 must preserve first-time-versus-later verification context, provider-processing deduplication, the four-label projection, and passcode Set/Change/Reset events without storing secrets in analytics.

**Supersedes / Superseded By**

Narrows `DEC-2026-012` only where its general material identity-change wording could be read to include first-time identity verification. Its rules for prominent sensitive reveal and changes to existing sensitive records remain accepted.

**Remaining Open Items**

Detailed Phone Verification, Identity Verification, and Payment Passcode Settings screen order, fields, actions, provider mapping, retry/lockout behavior, recovery, exact messages, technical security controls, admin operations, and acceptance tests remain open.

### `DEC-2026-023` - Verification, Passcode, And Additional Step-Up Baseline

| Field | Record |
| --- | --- |
| Date | `2026-07-28` |
| Status | Accepted |
| Primary owner | `DOC-06B` |
| Affected documents | `AGENTS.md`, parallel drafting workflow, `DOC-05`, `DOC-06`, `DOC-06B`, `DOC-06D`, `DOC-07`, `DOC-08`, `DOC-09`, `DOC-14`, `DOC-15`, `DOC-18`, `DOC-22`, route maps, glossary, and traceability registers |
| Substantive commit | `b120c6e` |
| Founder approval | Consolidated authentication-child proposal and cross-document alignment approved on `2026-07-28` |

**Decision**

`PHONE-VERIFICATION` is a reusable `ACCOUNT-PROFILE` child flow and may be invoked contextually by `ACCOUNT-ACTIVATION`. Hong Kong `+852` numbers are the only launch-supported numbers. Initial verification uses SMS OTP without requiring an existing payment passcode. Replacement requires payment passcode or approved reauthentication, registered-email OTP, and new-phone SMS OTP; the old phone remains authoritative until completion.

Identity Verification uses five user-facing states: `Not Verified`, `Processing`, `Verified`, `Failed`, and `Update Required`. Provider return means `Processing`, not successful verification. An authoritative provider result plus PayPlus policy checks determines final status. Duplicate identity is a PayPlus policy failure. A verified user cannot voluntarily re-verify.

An authorized administrator may set identity status to `Not Verified` or `Update Required` but cannot directly set `Verified`. Changing `Verified` to `Not Verified` requires dual approval and full audit evidence.

`PAYMENT-PASSCODE-SETTINGS` is a reusable `ACCOUNT-SECURITY` child flow. Set and Change require two matching six-digit entries. Reset requires fresh login reauthentication through password or a linked provider, OTP to the registered verified phone, two matching new entries, invalidation of sensitive pending authorization state, and mandatory security notification. Email OTP alone is insufficient.

Payment passcode and payer authorization remain mandatory for payment. Additional external or risk step-up uses an admin-configurable HK$3,000-or-above baseline. Risk, PSP/acquirer, card-network, regulatory, or other mandatory controls may require step-up below that amount and cannot be weakened by the threshold.

**Rationale**

The model separates user-facing identity state from provider and admin workflow state, prevents duplicate submissions and unsafe voluntary identity changes, and gives passcode recovery stronger protection than a single email factor. A configurable step-up threshold provides a clear MVP baseline without overriding mandatory partner or risk controls.

**Alternatives Considered**

- Retaining `Pending` for both incomplete capture and provider processing was rejected because it obscures whether submission occurred.
- Allowing voluntary re-verification after `Verified` was rejected because changes to an established verified identity require governed admin handling.
- Allowing email OTP alone for payment-passcode reset was rejected as insufficient for a payment-authorizing secret.
- Treating HK$3,000 as a universal exemption was rejected because partner, network, regulatory, and risk controls may still require step-up.

**Consequences And Handoffs**

DOC-17 must define the selected provider contract and callbacks. DOC-18 must define provider-state, policy-decision, event, correlation, and audit structures. DOC-19 must define OTP values, retry, lockout, passcode storage, recovery, and session controls. DOC-20 must derive implementation tests. DOC-22 must implement the prohibited admin actions, dual approval, threshold configuration, and support-assisted recovery controls. DOC-07 must assign exact authentication Outcome and Message IDs before AI implementation.

**Supersedes / Superseded By**

Supersedes the four-label identity projection, user-initiated later correction/re-verification behavior, and pending child-flow readiness in `DEC-2026-022`. The first-time identity-verification passcode exception and other non-conflicting protections from that decision remain accepted.

**Remaining Open Items**

- OTP length, validity, resend interval, attempts, cooldown, and velocity limits.
- Final identity-provider result and failure-reason mapping.
- Support-assisted passcode-recovery proof and waiting period.
- Exact authentication Outcome IDs, Message IDs, approved copy, actions, and destinations.
- Implementation-level positive, negative, interruption, recovery, security, and accessibility tests.

### `DEC-2026-024` - Optional Decision-Complete Behavior Pattern

| Field | Record |
| --- | --- |
| Date | `2026-07-28` |
| Status | Accepted |
| Primary owner | `docs/00-foundation/payplus-parallel-agent-drafting-workflow.md` |
| Affected documents | Parallel-agent drafting workflow |
| Substantive commit | `d2a9bfd` |
| Founder approval | Optional decision-complete drafting pattern approved on `2026-07-28` |

**Decision**

The parallel-agent workflow includes an optional decision-complete behavior pattern for material routes, screens, states, exceptions, and failure behavior that would become ambiguous if reduced to topic-only bullets.

When useful, the pattern records meaning, user-visible behavior, available actions, destinations, material system effects, preserved boundaries, interruption/failure/return behavior, and document ownership. The Orchestrator decides whether the pattern improves the task.

The pattern is not a mandatory format. Simple policy decisions, narrow wording changes, metadata updates, reference corrections, and other work that remains clear without the structure should use the shortest suitable presentation.

**Rationale**

Human-readable source documents must remain compact while preserving enough behavior for professional and AI review without relying on chat history. Making the pattern optional prevents the workflow from expanding simple changes or mechanically duplicating behavior across documents.

**Alternatives Considered**

- Keeping only topic-level bullets was rejected where material behavior could become ambiguous or incomplete.
- Requiring the full pattern for every task was rejected because many changes do not need screen, action, destination, failure, and return analysis.

**Consequences And Handoffs**

The pattern may be used in Founder Review Packs and canonical drafts where applicable. Existing source-ownership and documentation-layering rules continue to determine where exact technical values, schemas, message copy, security constants, and admin procedures belong.

**Supersedes / Superseded By**

Adds optional detail guidance without superseding the existing compact-but-decision-complete Founder Review Pack requirement.

**Remaining Open Items**

None.

### `DEC-2026-025` - Capability-Aware Outcome And Resolution Framework

| Field | Record |
| --- | --- |
| Date | `2026-07-29` |
| Status | Accepted |
| Primary owner | `docs/00-foundation/payplus-platform-design-principles.md` and `docs/00-foundation/payplus-outcome-message-notification-framework.md` |
| Affected documents | `AGENTS.md`, documentation integration workflow, `DOC-05`, `DOC-06`, `DOC-06A`, `DOC-06B`, `DOC-06D`, `DOC-07`, `DOC-08`, `DOC-15`, `DOC-18`, `DOC-22`, documentation index, glossary, route register, requirements matrix, and open-question register |
| Substantive commit | `4255f63` |
| Founder approval | Capability-aware resolution concept and AUTH-family refinement approved on `2026-07-29` |

**Decision**

Material PayPlus flows may use the canonical chain:

`Business Intent And Source Rule -> Decision/Evaluation -> Outcome -> Resolution Strategy -> Message/CTA -> Notification -> Audit Event -> Acceptance Test -> Code And Automated Test`.

The decision layer determines what is true. The resolution layer selects the permitted next handling path. `DOC-07` owns user-facing Outcome, Message, and CTA definitions; `DOC-08` owns notification behavior. Domain owners retain business logic, and future technical documents retain schemas, engines, security constants, and implementation contracts.

Capability-aware resolution must guide a user toward the safest available valid path rather than multiplying error-specific routes. A resolution, mode, state, or message is not automatically a route.

**Rationale**

Separating decisions, resolutions, outcomes, messages, notifications, and audit events prevents UX copy from becoming business logic, reduces duplicate route definitions, and creates a stable bridge from human requirements to later technical and AI-execution specifications.

**Alternatives Considered**

- Treating every failure as a dedicated error page was rejected because it produces fragmented routes and maintenance-heavy behavior.
- Letting each domain define its own message and notification semantics was rejected because it creates inconsistent user communication and weak traceability.
- Applying the framework mechanically to every simple interaction was rejected because it would over-complicate human-readable documents.

**Consequences And Handoffs**

Owning documents must define business intent, decisions, available capabilities, and permitted resolutions. `DOC-07` must assign canonical Outcome and Message records; `DOC-08` must map notifications only where justified; `DOC-18` must map correlation and audit events; `DOC-20` must test decision and resolution paths. Route diagrams remain navigation views and must not represent outcomes or resolutions as destinations unless an independently navigable screen exists.

**Supersedes / Superseded By**

Refines earlier outcome/message guidance without changing accepted domain decisions.

**Remaining Open Items**

- Exact canonical Outcome IDs, Message IDs, approved copy, disclosure levels, actions, and destinations.
- Detailed technical decision-engine and resolution-registry design in the future engineering layer.

### `DEC-2026-026` - Authentication Recovery And Safe Return Model

| Field | Record |
| --- | --- |
| Date | `2026-07-29` |
| Status | Accepted |
| Primary owner | `DOC-06B`, `AUTH-RECOVERY` |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06A`, `DOC-06B`, `DOC-06D`, `DOC-07`, `DOC-08`, `DOC-15`, `DOC-18`, `DOC-22`, Authentication and Account Activation route maps, glossary, route register, requirements matrix, and open-question register |
| Substantive commit | `4255f63` |
| Founder approval | Consolidated AUTH recovery proposal and alignment approved on `2026-07-29` |

**Decision**

`AUTH-RECOVERY` is one reusable route with internal modes and screens for recovery start, email delivery confirmation, reset-link validation, new-password entry, capability-aware resolution, Support-authorized setup, and completion. Password reset uses a single-use expiring deeplink sent to the verified primary email and applies only when a PayPlus password already exists.

A provider-only account must authenticate through its linked provider and may set its first PayPlus password only from authenticated Account Security. Provider recovery remains provider-owned. If ordinary recovery capabilities are unavailable, PayPlus evaluates permitted alternatives and may continue, restart, redirect, wait, escalate to controlled Support recovery, or stop when ownership cannot be established.

Successful password reset terminates active authentication sessions and remembered access context, does not log the user in, and returns to `AUTH-LOGIN-FULL`. PayPlus may preserve only an opaque intended destination; after login, it must revalidate the destination, permissions, and all payment controls. It must never preserve credentials, OTPs, passcodes, authorization results, or a payment-submission state.

**Rationale**

The model supports practical self-service recovery without creating an authentication bypass. Capability-aware resolution gives users the safest remaining path while allowing recovery to stop where identity or account ownership cannot be established.

**Alternatives Considered**

- Email OTP or login password alone for payment-passcode reset was rejected as insufficient for a payment-authorizing secret.
- Creating separate routes for every recovery failure was rejected because they are outcomes and resolution states within one route.
- Automatically logging in or resuming payment after reset was rejected because authentication, payment context, and authorization must be revalidated.

**Consequences And Handoffs**

`DOC-07` must define disclosure-safe recovery outcomes, messages, and CTAs. `DOC-08` distinguishes reset-link delivery from mandatory reset-completion security notification. `DOC-18` must retain attempt, link, correlation, callback, outcome, resolution, and audit records without logging secrets. `DOC-22` must provide a controlled Support recovery case interface and prohibit administrators from viewing secrets, choosing credentials, directly creating sessions, linking providers, or bypassing activation and verification controls.

**Supersedes / Superseded By**

Completes the previously pending `AUTH-RECOVERY` baseline while preserving `DEC-2026-019` through `DEC-2026-023`.

**Remaining Open Items**

- Exact reset-link validity, resend cooldown, retry limits, and security constants in `DOC-19`.
- Exact Support-assisted proof, cooling period, restricted-account treatment, and approval roles in `DOC-19` and `DOC-22`.
- Exact recovery Outcome IDs, Message IDs, approved copy, CTA records, and disclosure rules in `DOC-07`.
- Final provider-specific recovery and failure mapping after provider selection.

### `DEC-2026-027` - Documentation Operating Architecture And Canonical Lifecycle

| Field | Record |
| --- | --- |
| Date | `2026-07-29` |
| Status | Accepted |
| Primary owner | DOC-00 for governance; `AGENTS.md` for operating contract and routing; Documentation Development Workflow for lifecycle |
| Affected documents | `AGENTS.md`, DOC-00, foundation architecture documents, documentation index, DOC-07 live specialist reference, and prototype registry references |
| Substantive commit | `eb6526726f87ba2e38d99f67d69aaa602f806793` |
| Founder approval | Bounded Final Integration authorized on `2026-07-29` |

**Decision**

PayPlus documentation uses one operating architecture:

- DOC-00 is the sole documentation-governance authority and sole owner of the ranked source-of-truth hierarchy.
- `AGENTS.md` is the repository Operating Contract and Routing Layer and does not define a competing hierarchy or Documentation Lifecycle.
- `payplus-documentation-development-workflow.md` is the sole canonical owner of the Documentation Lifecycle and all lifecycle stages, roles, gates, validation authority, Git and records treatment, and completion rules.
- `payplus-parallel-agent-documentation-procedure.md` supplies optional parallel-execution mechanics only.
- `payplus-prototype-design-validation-specialist-guide.md` and `payplus-doc-07-design-specification-specialist-guide.md` supply specialist methods and checks only.
- Platform Design Principles owns durable platform and product design doctrine.
- The Outcome Framework is the detailed owner of the Outcome → Resolution Strategy → Message/CTA → Notification architecture.

The following filename migration is accepted:

- `payplus-document-change-integration-workflow.md` → `payplus-documentation-development-workflow.md`;
- `payplus-parallel-agent-drafting-workflow.md` → `payplus-parallel-agent-documentation-procedure.md`;
- `payplus-prototype-design-validation-workflow.md` → `payplus-prototype-design-validation-specialist-guide.md`;
- `payplus-doc-07-design-specification-workflow.md` → `payplus-doc-07-design-specification-specialist-guide.md`.

**Rationale**

One concept must have one owner and one authoritative definition. Separating governance, routing, lifecycle execution, specialist methods, platform doctrine, and outcome architecture reduces duplicated rules and prevents agents from selecting a competing workflow or authority.

**Alternatives Considered**

- Retaining multiple complete workflows was rejected because lifecycle gates and responsibilities could drift.
- Keeping old filenames after changing document roles was rejected because the names continued to imply competing workflows.
- Repeating DOC-00's ranked hierarchy in `AGENTS.md` was rejected because two ranked copies could diverge.
- Keeping the detailed outcome chain in both Platform Principles and the Outcome Framework was rejected because the framework is the appropriate detailed owner.

**Consequences And Handoffs**

All documentation tasks route through the canonical Documentation Development Workflow. Specialist procedures and guides are loaded only when their triggers apply and must return their outputs to a named lifecycle stage. Current repository navigation and live references use the new filenames. Historical changelog, decision-log, DOC-00 version-history, backup, and superseded wording remains unchanged as time-accurate evidence.

**Supersedes / Superseded By**

Supersedes the former architectural interpretation that Parallel, Prototype, DOC-07, or documentation-change integration could operate as separate lifecycle workflows. It does not rewrite or invalidate historical records created under their former names.

**Remaining Open Items**

None for the approved Final Integration scope.

### `DEC-2026-028` - Documentation System Directory And Architecture Map

| Field | Record |
| --- | --- |
| Date | `2026-07-29` |
| Status | Accepted |
| Primary owner | DOC-00 for governance; Documentation Architecture Map for navigation; Documentation Development Workflow for lifecycle |
| Affected documents | `AGENTS.md`, DOC-00, documentation index, Documentation System artifacts, DOC-07 live specialist reference, Outcome Framework maintenance reference, and prototype registry references |
| Substantive commit | `c7b3f23f35b6f0c32886ae37e45daa86821a4db6` |
| Founder approval | Bounded Documentation System Directory Migration authorized on `2026-07-29` |

**Decision**

Create `docs/documentation-system/` as the repository location for the operating architecture used to create, review, integrate, and maintain PayPlus documentation.

The directory contains:

- a concise directory README;
- `documentation-architecture-map.md` as the canonical navigation artifact for authority, ownership, routing, dependencies, directory rules, and operating-document classification;
- the sole canonical Documentation Development Workflow;
- the optional Parallel-Agent Documentation Procedure;
- the DOC-07 Design Specification Specialist Guide;
- the Prototype Design and Validation Specialist Guide.

The following path migrations are accepted:

- `docs/00-foundation/payplus-documentation-development-workflow.md` → `docs/documentation-system/payplus-documentation-development-workflow.md`;
- `docs/00-foundation/payplus-parallel-agent-documentation-procedure.md` → `docs/documentation-system/payplus-parallel-agent-documentation-procedure.md`;
- `docs/00-foundation/payplus-doc-07-design-specification-specialist-guide.md` → `docs/documentation-system/payplus-doc-07-design-specification-specialist-guide.md`;
- `docs/00-foundation/payplus-prototype-design-validation-specialist-guide.md` → `docs/documentation-system/payplus-prototype-design-validation-specialist-guide.md`.

DOC-00, DOC-01 through DOC-04, Platform Design Principles, and the Outcome Framework remain in `docs/00-foundation/`.

**Rationale**

Operational workflows, execution procedures, and specialist documentation guides are part of the documentation operating system rather than the product, regulatory, commercial, compliance, or subject-framework foundation. Separating them makes repository routing and future extension clearer without changing authority.

The Architecture Map provides one concise navigation owner so `AGENTS.md`, directory indexes, workflows, procedures, and specialist guides can reference the approved structure without reproducing it.

**Authority Confirmation**

- DOC-00 remains the sole documentation-governance authority and ranked source-of-truth owner.
- `AGENTS.md` remains the Operating Contract and Routing Layer only.
- The Documentation Development Workflow remains the sole owner of the complete Documentation Lifecycle and lifecycle gates.
- Platform Design Principles and the Outcome Framework retain their existing subject ownership.
- Parallel remains an optional Procedure; DOC-07 and Prototype remain Specialist Guides.
- The directory migration and Architecture Map do not create or transfer approval, lifecycle, product, or domain authority.

**Consequences And Handoffs**

Current normative references use `docs/documentation-system/`. Future documentation operating workflows, procedures, architecture maps, and specialist documentation guides belong in that directory. New artifacts require explicit concept ownership, classification, non-duplication boundaries, invocation and return rules, and governed updates to the Architecture Map and routing indexes.

Historical changelog, decision-log, DOC-00 version-history, backups, archives, and superseded snapshots retain their time-accurate former paths.

**Supersedes / Superseded By**

Refines the directory placement established by `DEC-2026-027` without changing its authority or lifecycle decisions.

**Remaining Open Items**

None for the approved directory-migration scope.

### `DEC-2026-029` - Work Command Interface And Adaptive Parallel Role Coverage

| Field | Record |
| --- | --- |
| Date | `2026-07-29` |
| Status | Accepted |
| Primary owner | PayPlus Work Command Language for command meaning and routing; Parallel-Agent Documentation Procedure for adaptive parallel-role coverage |
| Affected documents | `AGENTS.md`, documentation indexes, Documentation Architecture Map, Parallel-Agent Documentation Procedure, and PayPlus Work Command Language |
| Substantive commit | `9b5706016e69a062ab1c61962732d5cb0a1c607a` |
| Founder approval | Local documentation change and Commit/Record authorized on `2026-07-29`; Push not authorized |

**Decision**

Create `payplus-work-command-language.md` as a normative command-interface reference so the Founder can use a stable vocabulary to route work into the canonical Documentation Development Workflow.

The core commands are Explore, Proposal, Approve, Draft, Review, Edit, Align, Validate, Integrate, Commit, Record, Push, and Complete. Prototype and Specify are subject qualifiers that must be paired with, or safely interpreted as, a core command. The command reference owns command meaning, minimum inputs, expected outputs, and lifecycle routing only.

Extend the Parallel-Agent Documentation Procedure so the Orchestrator assesses domain expertise, independent review, document ownership, and integration coverage before parallel work. Compatible responsibilities may be combined with disclosed conflict controls. Temporary specialist roles may be assigned for the current task when their scope, inputs, outputs, authority boundary, handoff, and completion condition are defined.

**Authority Confirmation**

- The Documentation Development Workflow remains the sole owner of the Documentation Lifecycle and every lifecycle stage and gate.
- A work command does not independently authorize editing, approval, validation, Commit, Records Commit, Push, or Completion.
- Temporary specialist roles cannot approve Founder decisions, expand approved scope, override canonical owners, or become permanent governance roles.
- Missing specialist capability must be marked `Not performed` or `Unresolved`; full review or validation cannot be claimed.
- A permanent role-model change requires a separate proposal through the canonical workflow and Founder approval.

**Rationale**

A stable command interface reduces repeated prompting while preserving canonical lifecycle ownership. Adaptive role coverage allows the Orchestrator to match specialist capability to task risk without creating a large permanent role catalogue or allowing agents to invent expertise and authority.

**Alternatives Considered**

- Adding the commands directly to the lifecycle workflow was rejected because the vocabulary is an interface and routing concern, not a second lifecycle definition.
- Treating Prototype and Specify as standalone workflows was rejected because their specialist guides operate within the canonical lifecycle.
- Creating permanent specialist roles for every domain was rejected because most specialist needs are task-specific.
- Allowing self-review when no independent reviewer is available was rejected for material work; the review must instead remain explicitly incomplete.

**Consequences And Handoffs**

`AGENTS.md` and the Documentation Architecture Map route named work commands to the Work Command Language and then to the canonical workflow. The Documentation System README and documentation index expose the reference. Parallel work packets must record role coverage and unresolved capability gaps. Existing core roles remain available; no permanent specialist role is created by this decision.

**Supersedes / Superseded By**

Extends `DEC-2026-027` and `DEC-2026-028` without changing their governance, lifecycle, directory, or specialist-document ownership decisions.

**Remaining Open Items**

None for the approved Work Command Language and adaptive-role scope.

### `DEC-2026-030` - Documentation Workflow v2.0 Thinking Mode Separation

| Field | Record |
| --- | --- |
| Date | `2026-07-29` |
| Status | Accepted |
| Primary owner | Documentation Development Workflow |
| Affected documents | `docs/documentation-system/payplus-documentation-development-workflow.md` |
| Substantive commit | `0d5864f142844c557be2309fa00477023f0792ec` |
| Founder approval | Workflow v2.0 accepted as Production Ready and Commit authorized on `2026-07-29`; Push not authorized |

**Decision**

Adopt Documentation Workflow v2.0 as the Production Ready baseline and explicitly separate the reasoning behaviour used across documentation work:

- Explore uses Divergent Thinking to investigate, compare, expose conflicts and risks, and produce a neutral Explore Pack without selecting a solution.
- Proposal uses Convergent Thinking and is the first mode permitted to recommend architecture, terminology, ownership, lifecycle, status, object-model, or documentation changes.
- Draft uses Execution Thinking to convert an approved Proposal or equivalent explicit Founder instruction into documentation without introducing new design decisions.
- Review uses Validation Thinking to identify correctness, quality, completeness, ambiguity, inconsistency, and implementation-fidelity issues without redesigning architecture.
- Align uses Consistency Thinking to synchronize approved terminology, ownership, references, and meaning without creating requirements.
- Integrate uses Integration Thinking to merge and validate approved work across the documentation system without drafting or altering the approved design.

Each Thinking Mode has one canonical Stage Contract defining purpose, inputs, outputs, allowed actions, forbidden actions, and exit criteria. The existing 20 lifecycle stages, Founder Decision, Commit, and Push gates remain authoritative and unchanged in ownership.

Further changes to Workflow v2.0 Thinking Modes, Stage Contracts, lifecycle philosophy, or mode boundaries require evidence from real PayPlus documentation work. A hypothetical preference or speculative improvement alone is not sufficient; the change request must identify an observed task, failure or friction, affected stage, and supporting repository evidence.

**Authority Confirmation**

- The Documentation Development Workflow remains the sole owner of the Documentation Lifecycle and every lifecycle stage and gate.
- Explore cannot make recommendations, Draft cannot introduce new design decisions, and Review, Align, and Integrate cannot redesign approved architecture.
- Proposal recommendations remain subject to the existing Stage 6 Founder Decision gate.
- Commit, Records Commit, Push, and Completion authority remain governed by the existing lifecycle stages and Founder gates.
- The Work Command Language continues to interpret commands and route them into these canonical modes; it does not own or redefine the modes or lifecycle.

**Rationale**

PAYMENT-CHECKOUT exploration demonstrated that exploration output could gradually converge into hidden recommendations or draft content. Separating divergent investigation, convergent decision preparation, and documentation execution makes decision ownership visible, prevents premature architecture, and gives agents a testable behavioural boundary at every stage.

**Alternatives Considered**

- Allowing Explore to recommend a preferred architecture was rejected because it collapses investigation and decision-making into one mode.
- Allowing Proposal content to evolve directly into documentation was rejected because approved decisions must exist before execution begins.
- Creating a second workflow for Thinking Modes was rejected because the Documentation Development Workflow is already the sole lifecycle owner.
- Redesigning existing approval, Commit, Records Commit, Push, or Completion stages was rejected because the evidence concerned reasoning boundaries rather than lifecycle authority.

**Consequences And Handoffs**

Future documentation tasks must apply the Thinking Mode assigned to the current lifecycle stage. Explore produces inputs for a separate Proposal; Proposal stops for explicit Founder approval; Draft implements only the approved meaning; Review, Align, and Integrate return newly discovered material design questions to Proposal. Work Command Language compatibility and specialist invocation remain intact.

Workflow changes after this Production Ready baseline must cite real repository documentation evidence. Routine use should now focus on applying the workflow and collecting observed evidence rather than continuing speculative workflow redesign.

**Supersedes / Superseded By**

Extends `DEC-2026-027`, `DEC-2026-028`, and `DEC-2026-029` without changing their governance, lifecycle ownership, directory, command-interface, or specialist-document decisions.

**Remaining Open Items**

None for the approved Documentation Workflow v2.0 scope.

### `DEC-2026-031` - DOC-09 Payment Domain Architecture Baseline

| Field | Record |
| --- | --- |
| Date | `2026-08-01` |
| Status | Accepted |
| Primary owner | `DOC-09` Payment Domain Architecture |
| Affected documents | `DOC-00`, `DOC-01` to `DOC-15` where directly aligned, `DOC-18`, `DOC-22`, `AGENTS.md`, documentation index, route diagrams, glossary, and traceability registers |
| Mechanical rename commit | `200bc0e26e508723ae5c1fc392385e0c41460ab6` |
| Substantive commit | `0586c84d1038ba597470355d72414b70fbeff458` |
| Founder approval | Candidate Final, rename, alignment, validation, integration, and Commit grouping approved through the DOC-09 workflow ending `2026-08-01` |

**Decision**

Accept `DOC-09 - Payment Domain Architecture` version `1.1.0` as a Founder Working Baseline and canonical replacement for the superseded DOC-09 payment-request, multi-funding-source, and settlement baseline. Rename the canonical file to `doc-09-payment-domain-architecture.md` while preserving Git history and align only direct repository references and owned handoffs.

**Rationale**

The accepted document now owns the Payment Domain architecture and its boundaries more accurately than the former feature-oriented title and baseline. The validated split commits preserve rename traceability and separate the mechanical path change from the accepted substantive content.

**Alternatives Considered**

- Retaining the former filename and title was rejected because they no longer represented the accepted domain ownership.
- Combining rename, substantive content, and records into one commit was rejected in favor of the Founder-approved history-safe split grouping.

**Consequences And Handoffs**

Live documentation references use the new DOC-09 title and path. The accepted architecture replaces the superseded baseline. Direct repository alignment and validation passed, and no new architecture decision was introduced during Align or bounded correction. Downstream Settlement, adjustment, provider integration, machine-state, outcome/message, security, testing, operations, and admin details remain with their named owners.

**Supersedes / Superseded By**

Supersedes the former active DOC-09 baseline titled `Payment Request, Multi-Funding Source & Settlement` without rewriting its historical records.

**Remaining Open Items**

Downstream technical and operational TBCs remain with the owners identified by `DOC-09`; none blocks the Founder Working Baseline.

### `DEC-2026-032` - Outcome Framework And DOC-07 Specialist Authoring Method

| Field | Record |
| --- | --- |
| Date | `2026-07-28` |
| Status | Accepted; retrospectively recorded on `2026-08-01` |
| Primary owner | Outcome Framework for cross-domain result architecture; `DOC-07` for approved user-facing mappings |
| Affected documents | `docs/00-foundation/payplus-outcome-message-notification-framework.md`; original `docs/00-foundation/payplus-doc-07-design-specification-workflow.md`, now governed through the DOC-07 specialist guide under `docs/documentation-system/` |
| Substantive commit | `b3241adfd5b54a28039a365b354fe4715f36820b` |
| Founder approval | Original substantive change delivered on `2026-07-28`; retrospective records closure authorized on `2026-08-01` |

**Decision**

Establish a repository-wide architecture that keeps a business rule, operation Outcome, user-facing Message, CTA, Notification, audit evidence, acceptance coverage, and implementation mapping distinct and traceable. Establish a specialist DOC-07 authoring method for outcome, disclosure, message, and CTA records without transferring ownership from the applicable route, domain, notification, data, security, testing, support, or admin document.

**Rationale**

Stable outcome semantics and explicit ownership boundaries prevent backend logic, persistent statuses, user-facing copy, notifications, and audit evidence from collapsing into one ambiguous implementation concept. A specialist DOC-07 method makes the required mappings reviewable without creating a competing documentation lifecycle.

**Alternatives Considered**

- Embedding user-facing copy directly in backend business logic was rejected because wording and localization must not redefine business outcomes.
- Treating notifications or persistent statuses as operation outcomes was rejected because each has a different owner and lifecycle.
- Allowing the DOC-07 guide to approve product rules or operate as an independent lifecycle was rejected; later documentation-system decisions made this boundary explicit.

**Consequences And Handoffs**

Domain owners supply approved rules and decisions. `DOC-07` owns approved user-facing Outcome, Message, disclosure, and CTA mappings; `DOC-08` owns notification behavior; technical, testing, support, and admin owners retain their respective implementation and evidence responsibilities. `DEC-2026-025` later added the capability-aware Resolution layer. `DEC-2026-027` and `DEC-2026-028` later confirmed the canonical lifecycle and reclassified the DOC-07 material as a specialist guide under the Documentation System.

**Supersedes / Superseded By**

Refined by `DEC-2026-025`, `DEC-2026-027`, and `DEC-2026-028`; this retrospective record does not supersede those later decisions.

**Remaining Open Items**

None for this retrospective records closure.

### `DEC-2026-033` - Immediate Workflow Stabilisation Controls

| Field | Record |
| --- | --- |
| Date | `2026-08-02` |
| Status | Accepted |
| Primary owner | Documentation Development Workflow |
| Affected documents | `docs/documentation-system/payplus-documentation-development-workflow.md`; `docs/documentation-system/payplus-work-command-language.md` |
| Substantive commit | `a8b0c1963f71abb53cf4a7d6453f86b58555456c` |
| Founder approval | Revised Immediate Workflow Stabilisation Proposal, exact implementation scope, branch attachment, and substantive Commit authorized through the execution workflow ending `2026-08-02` |

**Decision**

Adopt six generic Immediate Workflow Stabilisation controls within the existing Documentation Development Workflow and its command interface:

- a bounded Proposal Challenge with one default cycle and a hard maximum of two;
- Proposal Decision Readiness for each material decision;
- one consolidated Founder Decision Pack wherever practical;
- a Draft Plan and Decision Coverage Matrix for material work;
- bounded Primary, Verification, and Final Verification Review convergence;
- canonical result vocabulary that separates Align execution, coordinated Validate passage, and Integrate readiness.

The controls remain internal contracts and structured outputs of existing stages. They do not create a lifecycle stage, Thinking Mode, product-specific workflow, standalone guide, template, knowledge base, automation, or migration process. The existing 20-stage lifecycle remains the canonical baseline.

**Rationale**

The DOC-09 retrospective showed that material decisions, scenario and invariant coverage, cross-document representation, review convergence, and the distinction between Align execution and coordinated validation required stronger controls at their existing lifecycle gates. Integrating bounded generic controls into the canonical workflow addresses those observed failure modes without creating a competing workflow or coupling workflow governance to a product document.

**Alternatives Considered**

- A DOC-06 `PAYMENT-CHECKOUT` Pilot Pack and document-specific workflow guidance were rejected because they would couple the generic workflow to one product family and risk becoming shadow authority.
- A new lifecycle stage or Thinking Mode was rejected because the required controls fit the existing Proposal, Draft, Review, Align, Validate, and Integrate contracts.
- Standalone templates, scripts, automation, observation files, and legacy migration rules were excluded because the immediate scope was limited to evidence-backed generic stabilisation.
- Preserving the earlier controls unchanged was rejected because observed DOC-09 execution and validation findings demonstrated material decision-timing, representation, convergence, and stage-result ambiguity.

**Consequences And Handoffs**

Future material Proposals must include the bounded challenge, Decision Readiness evidence, and consolidated material Founder escalation wherever practical. Material Draft work must use decision coverage before Primary Review. Verification and Final Verification cannot reopen accepted design through unbounded alternative preferences. Align reports `ALIGN_EXECUTED - PENDING_VALIDATE`; Validate owns coordinated passage; Integrate reports commit readiness only after validation passes.

The first evidence-producing use is the separately governed restart and completion of the DOC-06 `PAYMENT-CHECKOUT` route. Observations from that route may inform a later retrospective and Workflow Improvement Round 2 but cannot independently change this accepted workflow.

**Supersedes / Superseded By**

Extends `DEC-2026-030` without changing the existing 20 lifecycle stages, six Thinking Modes, Founder gates, lifecycle ownership, records treatment, or Push authority.

**Remaining Open Items**

The six controls require evidence-based evaluation after the complete `PAYMENT-CHECKOUT` route. Keep, Modify, Remove, Automate, or Still Unproven treatment belongs to the later Workflow Improvement Round 2; Workflow vNext remains separately governed.

### `DEC-2026-034` - PayPlus Documentation Management Roadmap

| Field | Record |
| --- | --- |
| Date | `2026-08-02` |
| Status | Accepted |
| Primary owner | `DOC-00` documentation governance |
| Affected documents | `docs/traceability/payplus-documentation-management-roadmap.md`; `docs/00-foundation/doc-00-documentation-governance.md` |
| Substantive commit | `b0f072c1d3fd60d84c51dbdc747537fe9341a1b1` |
| Founder approval | Roadmap role, boundaries, bounded corrections, DOC-00 alignment, Validate, Integrate, and conditional Commit approved through the management-roadmap workflow ending `2026-08-02` |

**Decision**

Establish the PayPlus Documentation Management Roadmap as a derived programme-level coordination and progress tracker. It may register bounded work, task assignments, canonical lifecycle position, dependencies, returned evidence, queues, and next permitted actions. It must preserve returned canonical results without reinterpretation and must not own product truth, lifecycle stages or gates, approvals, validation authority, Git actions, records treatment, or completion.

The PayPlus Documentation Development Workflow remains the sole lifecycle authority. Manager assignments embed or reference its task contract, and execution tasks return its required outputs unchanged.

**Rationale**

A persistent coordination surface makes multi-task documentation progress, dependencies, evidence, and Founder gates visible without turning task management into a competing workflow or duplicating formal requirements.

**Alternatives Considered**

- Using conversation history alone was rejected because it does not provide a stable repository-level progress and dependency record.
- Creating a separate management lifecycle or manager-owned result vocabulary was rejected because it would compete with the canonical Documentation Development Workflow.

**Consequences And Handoffs**

DOC-00 registers the roadmap as a derived traceability artifact. The roadmap references canonical owners, uses coordination-only work-item IDs and statuses, and cannot independently approve, validate, integrate, commit, push, or establish completion. Product and domain requirements remain in their formal owners.

**Supersedes / Superseded By**

None.

**Remaining Open Items**

None for the accepted roadmap and DOC-00 registration scope.

### `DEC-2026-035` - Adaptive Payment Checkout Workspace UI/UX

| Field | Record |
| --- | --- |
| Date | `2026-08-03` |
| Status | Accepted |
| Primary owner | `DOC-06B` route-level UI/UX; `DOC-09` remains authoritative for Payment Domain architecture and meaning |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06A`, `DOC-06B`, `DOC-06C`, `DOC-06D`, `DOC-13`, diagram index, Pay+ and Instructions route maps, PAYMENT-CHECKOUT route map, Open Questions Register, and Product Destination Register |
| Substantive commit | `afb4bb02b8de6e7ed63e973127a23b09435c2871` |
| Founder approval | PDM-WI-003 Explore and Proposal dispositions, Draft authorization and corrections, Stage 9 Review passage, Align and Validate authorizations, and conditional Stage 14 Commit approval activated on `2026-08-03` |

**Decision**

Define `PAYMENT-CHECKOUT` as the existing `Partially defined` flow/screen group containing one persistent adaptive Checkout Workspace. Bill/Rent Pay resolves the current Payable Basis, eligibility, and Checkout condition rather than unconditionally creating a Checkout. Eligible New Checkout, intentional Resume, protected return, funding, holistic review, applicable authorization for each Provider Submission, Funding Leg progress, condition-specific results, recovery, and safe exit are composed as replaceable presentations rather than a mandatory fixed wizard, child routes, domain states, events, or new payment objects.

Default single-card funding may progressively expand to owner-confirmed multi-card capabilities. Current-Checkout allocation and Payment Profile are distinct capabilities; Payment Profile remains a reusable ratio template rather than authorization. When exactly one capability is available, the Workspace may enter it directly without silently selecting a profile, confirming an allocation, or authorizing funding. When multiple capabilities are available, the payer selects among them and completes the applicable configuration, review, and authorization.

`DOC-06B` owns route-level Workspace UI/UX, adaptive presentation, entry, return, and handoff behavior. `DOC-09` retains ownership of Payment Domain architecture, objects, invariants, cardinality, locking, immutable confirmed Payments, Payment Application, Settlement, authoritative evidence, and historical-record meaning.

**Rationale**

The adaptive Workspace preserves payer context while keeping authoritative payment truth independent from replaceable presentation. It gives prototype and implementation work a reviewable route-level contract for first views, information hierarchy, actions, protected return, results, mobile use, and accessibility without allowing UI structure to redefine payment identity, authorization, or financial semantics.

**Alternatives Considered**

- A mandatory fixed Checkout wizard was rejected because valid New, Resume, protected-return, progress, pending-evidence, result, and recovery contexts do not share one universal screen order.
- Treating every Bill/Rent Pay action as unconditional new-Checkout creation was rejected because the resolver must respect current eligibility and any active continuable Checkout for the same Payable Basis.
- Requiring Payment Profile for multi-card funding was rejected because owner-confirmed current-Checkout allocation is a separate capability and capability availability must not silently select or authorize funding.
- Using a system decision map as the primary payer journey was rejected because route-level review also requires a concise payer-visible projection while preserving the separate decision map and normative contract.

**Consequences And Handoffs**

DOC-05, the DOC-06 family, DOC-13, route diagrams, and traceability registers now use the accepted owner split, adaptive composition, funding-capability treatment, and unresolved-entry boundaries. `PAYMENT-CHECKOUT` remains `Partially defined`; this decision does not approve final visual design, implementation, technical contracts, copy, accessibility results, or operational readiness.

`DOC-07` owns final authorization, disclosure, and payer-facing wording. `DOC-08` owns notification behavior. Payment, provider, data/audit, security, testing, support, and operations owners retain their technical and validation responsibilities. Prototype, accessibility, user-validation, implementation/UAT, and operational evidence remain pending.

**Supersedes / Superseded By**

None. This decision applies the accepted `DOC-09` v1.1.0 architecture baseline without reinterpreting it.

**Remaining Open Items**

- `OQ-XDOC-007`: whether Instruction `Pay Now` creates, activates, or resumes Checkout remains unresolved.
- `OQ-XDOC-015`: whether an instruction-related notification may bypass `NOTIFICATION-DETAIL` remains unresolved.
- Final prototype, visual design, copy, technical contract, accessibility, user-validation, implementation/UAT, acceptance, monitoring, support, and operational evidence remains with the applicable formal owners.

### `DEC-2026-036` - Instruction Pay Now Resolver And Notification Detail Entry

| Field | Record |
| --- | --- |
| Date | `2026-08-04` |
| Status | Accepted |
| Primary owner | `DOC-09` for Checkout identity and resolver meaning; `DOC-08` for notification entry and current action availability; `DOC-06B` for route-level UI/UX |
| Affected documents | `DOC-05`, `DOC-06A`, `DOC-06B`, `DOC-08`, `DOC-09`, Pay+ route map, Instructions route map, PAYMENT-CHECKOUT route map, Open Questions Register, and Product Destination Register |
| Substantive commit | `d0d35da995da1347844d11366387fbbf95774bd4` |
| Founder approval | PDM-WI-003 Instruction Pay Now and Notification Entry Contracts decisions and conditional Commit, Record, and Push authorization activated on `2026-08-04` |

**Decision**

Instruction `Pay Now` invokes the DOC-09 Checkout Resolver rather than unconditionally creating, activating, or resuming a predetermined Checkout. The resolver validates the authenticated payer, Payment Instruction, current Payable Basis, source/return context, obligation, evidence, eligibility, timing, and applicable controls. An existing Checkout takes precedence only when it remains active, eligible, and continuable; an active continuable Checkout that is currently ineligible is resolved without duplicate creation; a later eligible Checkout may be created only when no active continuable Checkout exists and current eligibility permits; otherwise the payer receives explicit Instruction or source-owner resolution. Payment Instruction and Checkout remain separate, historical Checkouts remain authoritative in their recorded condition, and resolver entry carries no stale authorization or quote and creates no silent Funding Allocation, Funding Leg, Payment Attempt, or Provider Submission.

Every instruction-related notification enters `NOTIFICATION-DETAIL`. Notification Detail revalidates current state, authenticated payer, permission, target, and action availability before an owner-approved current CTA may invoke the same Checkout Resolver. Notification content, delivery, read/archive state, and stored snapshots are non-authoritative and cannot establish Checkout eligibility, payer authorization, Provider Confirmation, Payment, or payment result. Stale, withdrawn, expired, ineligible, or unavailable targets remain in Notification Detail or use the applicable current resolution.

**Rationale**

The resolver preserves Payment Instruction and Checkout identity, respects active-Checkout precedence and retained history, and prevents duplicate or stale execution. Mandatory Notification Detail entry prevents communication convenience or historical notification evidence from bypassing current authority and eligibility checks.

**Alternatives Considered**

- Unconditionally creating a Checkout or predetermining Resume from Instruction `Pay Now` was rejected because current Payable Basis, eligibility, continuability, and retained Checkout history must be resolved first.
- Allowing an instruction-related notification to bypass `NOTIFICATION-DETAIL` was rejected because notification delivery and stored content are not authoritative evidence of current eligibility, authorization, or payment result.

**Consequences And Handoffs**

`OQ-XDOC-007` and `OQ-XDOC-015` are `Decided`, while `PAYMENT-CHECKOUT` remains `Partially defined`. DOC-09 owns Checkout identity and resolver meaning, DOC-08 owns notification entry and current action availability, and DOC-06B owns route-level UI/UX. A separate Manager-owned DOC-07 work item must define communication semantics and final user-facing message and CTA treatment. Technical contracts, prototype and visual evidence, accessibility and user validation, implementation/UAT, acceptance, monitoring, support, and operational evidence remain pending with their formal owners.

**Supersedes / Superseded By**

Completes the two entry-contract decisions left open by `DEC-2026-035` without superseding its accepted adaptive Checkout Workspace direction.

**Remaining Open Items**

- Complete the separate Manager-owned DOC-07 communication-semantic work item without changing the accepted resolver or Detail-first entry contracts.
- Complete the applicable technical, prototype, visual, accessibility, user-validation, implementation/UAT, acceptance, monitoring, support, and operational evidence under their formal owners.

### `DEC-2026-037` - DOC-07 Logical Communication Contracts And Bounded Domain Slices

| Field | Record |
| --- | --- |
| Date | `2026-08-05` |
| Status | Accepted |
| Primary owner | `DOC-07` |
| Affected documents | `AGENTS.md`, `DOC-01`, `DOC-06B`, `DOC-07`, `DOC-22`, DOC-07 Specialist Guide, and Requirements Traceability Matrix |
| Substantive commit | `eec4295bdde299d18d17bcaa6bab20a60786aa1f` |
| Founder approval | PDM-WI-004 `FDP-004-01` through `FDP-004-05`, Stage 6 Founder Decision, and Stage 14 substantive and records commit authorization on `2026-08-05` |

**Decision**

DOC-07 governs material user-facing communication through logically central Semantic, Disclosure, and CTA Contracts supported by logical Reference and Registry Contracts, non-executable Composition, and reference-only Bounded Domain Slices. Source owners retain business conditions, Outcomes, permitted Resolution Strategies, eligibility, routes, notification delivery, runtime and audit, acceptance, support, and operational authority. Reference validity does not establish current eligibility, and CTA Contracts reference action intent, capability, route, or resolver without embedding executable eligibility or business logic.

Copy, Locale Variants, and Presentation Mappings must preserve accepted meaning. AI may propose bounded expression but cannot redefine intent, approve its own output, or receive activation authority. Propose, Approve, and Activate are logical responsibility distinctions only; formal documentation approval and release remain governed by DOC-00 and the canonical Documentation Development Workflow, and no operational activation authority is granted.

Every applicable Provider Submission requires current payer authorization. The confirmed six-card MVP maximum, adaptive Checkout, Instruction `Pay Now` Checkout Resolver, and mandatory instruction-related `NOTIFICATION-DETAIL`-first entry remain preserved.

**Rationale**

This architecture enables semantic-first authoring, cross-document traceability, controlled change, localization readiness, and later technical handoff without coupling independent ownership and maturity into one wide record, duplicating domain authority, turning configuration into business logic, or prematurely selecting a runtime schema or persistent registry.

**Alternatives Considered**

- A single wide Matrix was rejected because it couples independent concerns and owner maturity and becomes difficult to maintain and audit.
- A purely layered architecture was rejected because it weakens bounded domain navigation and increases cross-layer join and runtime pressure.
- Pure federated ownership and pure Slice ownership were rejected because they increase semantic drift, duplication, and fragmented audit coverage.
- The accepted hybrid preserves logical central authority, source-owner retention, bounded navigation, non-executable composition, and reference-only integration.

**Consequences And Handoffs**

DOC-06B retains route, component, placement, destination, entry/return, and adaptive-presentation ownership. DOC-08 retains Notification identity, trigger, recipient, channel, template, delivery, retry, evidence, read/archive, and Detail-first ownership. DOC-09 retains payment, Checkout Resolver, Funding Leg, Provider Submission, and authorization-rule ownership. DOC-15 and DOC-19 retain privacy and security controls. DOC-18 retains runtime, event, audit, and persistent representation. DOC-20 retains acceptance and release evidence. DOC-21 and DOC-22 retain support and Admin operations without inferred permissions or activation authority.

Exact IDs, approved Copy, Locale Variants, Presentation Mappings, notification relationships, runtime mappings, acceptance evidence, Admin mechanisms, and prototype-dependent treatment remain Open, `TBD`, or deferred with their formal owners. TA-21 remains Open. `PAYMENT-CHECKOUT` remains `Partially defined`.

**Supersedes / Superseded By**

Supersedes only the mandatory one-wide Authentication Matrix method recorded historically in `DEC-2026-020` and refines the DOC-07 specialist method recorded in `DEC-2026-032`. It does not supersede `DEC-2026-020` authentication product meaning or the adaptive Checkout and entry contracts in `DEC-2026-035` and `DEC-2026-036`.

**Remaining Open Items**

- TA-21: boundary among DOC-07 Semantic/base Copy, DOC-08 channel-template expression, Locale/platform variants, version relationships, and approval relationships.
- Exact Outcome, Message, CTA, and Notification IDs and mappings; approved Copy and Locale Variants; and prototype-dependent Presentation Mappings.
- DOC-18 runtime, event, audit, schema, version, and persistent representation.
- DOC-20 acceptance, UAT, implementation, accessibility, localization, and release evidence.
- DOC-22 operational roles, permissions, activation, publication, enforcement, audit, and rollback.
- Narrower partner, risk, category, and reconciliation card restrictions and their configuration and enforcement.
- Monitoring, support, implementation, and operational evidence under their formal owners.

### `DEC-2026-038` - PAYMENT-CHECKOUT Defined Baseline

| Field | Record |
| --- | --- |
| Date | `2026-08-05` |
| Status | Accepted |
| Primary owner | `DOC-06B` route-level adaptive UI/UX; `DOC-09` retains authoritative Payment Domain ownership and meaning |
| Affected documents | `DOC-06`, `DOC-06A`, `DOC-06B`, Open Questions Register, and Product Destination Register |
| Substantive commit | `d1e9f550e0f49e861132a96a5e48d8cdcc0882ed` |
| Founder approval | PAYMENT-CHECKOUT Definition Closure Assessment, Definition-Status Draft, Stage 9 Review, Align, Validate, Integrate, and conditional Commit, Record, and Push authorization accepted on `2026-08-05` |

**Decision**

`PAYMENT-CHECKOUT` satisfies the unchanged `Defined baseline` route criterion: its human-readable route behavior is decision-complete enough for continued alignment, while final visual design and technical specification may remain open. It remains one existing `Flow / screen group` containing one persistent adaptive Checkout Workspace. No route, child destination, domain object, state, event, or technical contract is created by this status transition.

`DOC-06B` retains adaptive route-level UI/UX ownership. `DOC-09` retains authoritative Payment Domain architecture and meaning. `DOC-07` retains Semantic, Disclosure, CTA, and Copy ownership, and `DOC-08` retains notification identity, eligibility, delivery, and Detail-first ownership. `OQ-XDOC-007` and `OQ-XDOC-015` remain `Decided`.

**Rationale**

The accepted Checkout Workspace, resolver entry, notification entry, adaptive presentation, funding, authorization, progress, result, recovery, safe-return, mobile, and accessibility behavior now gives continued alignment a decision-complete human-readable route baseline. The status therefore no longer needs to remain `Partially defined`, while owner-controlled expression, technical, validation, implementation, and operational work remains explicitly incomplete.

**Alternatives Considered**

- Keeping `PAYMENT-CHECKOUT` `Partially defined` was rejected because the Definition Closure Assessment found no remaining Category A material route-definition blocker under the existing criterion.
- Treating `Defined baseline` as final visual, technical, implementation, validation, release, operational, or Approved-status completion was rejected because those concerns remain with their formal owners and later lifecycle evidence.

**Consequences And Handoffs**

The Product Destination Register, DOC-06 parent projection, DOC-06A dependency wording, DOC-06B route-owner status, and Open Questions Register now use the active `Defined baseline` treatment. Route identity, adaptive Checkout behavior, resolver and `NOTIFICATION-DETAIL`-first entry contracts, and the DOC-06B/DOC-07/DOC-08/DOC-09 owner split remain unchanged.

Final Bill/Rent source-owner facts, eligibility, CTA, disclosure, and return detail remain pending. Exact Copy, IDs, CTA labels, Locale Variants, and Presentation Mappings remain pending. Provider, schema, event, audit, authentication, and security mappings remain pending. Prototype, accessibility, and user-validation evidence; implementation, UAT, localization, acceptance, and release evidence; monitoring, support, Admin, and operational mechanisms; and final commercial, promotion, risk, and partner values or restrictions remain pending with their formal owners.

This decision does not claim final visual, implementation, validation, operational, release, or Approved-status completion.

**Supersedes / Superseded By**

None. `DEC-2026-038` records a later route-definition status transition and does not rewrite or invalidate `DEC-2026-035`, `DEC-2026-036`, `DEC-2026-037`, their changelog history, or the historical DOC-06B v0.1.40 revision row.

**Remaining Open Items**

- Final Bill/Rent source-owner facts, eligibility, CTA, disclosure, and return detail.
- Exact Copy, IDs, CTA labels, Locale Variants, and Presentation Mappings.
- Provider, schema, event, audit, authentication, and security mappings.
- Prototype, accessibility, user-validation, implementation, UAT, localization, acceptance, and release evidence.
- Monitoring, support, Admin, and operational mechanisms.
- Final commercial, promotion, risk, and partner values or restrictions.

### `DEC-2026-039` - HOME-ROOT Logged-In Dashboard Presentation And Navigation Contracts

| Field | Record |
| --- | --- |
| Date | `2026-08-06` |
| Status | Accepted |
| Primary owner | `DOC-06B` HOME-ROOT route-level presentation and navigation |
| Affected documents | `DOC-05`, `DOC-06`, `DOC-06A`, `DOC-06B`, `DOC-06C`, `DOC-06D`, `DOC-07`, `DOC-08`, `DOC-09`, `DOC-10`, `DOC-11`, `DOC-13`, `DOC-15`, `DOC-22`, Requirements Traceability Matrix, Open Questions Register, Home Route Map, and Offers/Rewards/Referral Route Map |
| Substantive commit | `c14fafe5ef70feedf64ee46c6451ed6e19fd402e` |
| Founder approval | PDM-WI-005 accepted Founder decisions and conditional Integrate, Commit, and Push authorization on `2026-08-06`; mandatory records treatment applied under the Documentation Development Workflow |

**Decision**

`HOME-ROOT` remains the existing logged-in root and remains `Partially defined`. Its task-first section order is Header, Important Notice, Shortcut Grid, Home Hot Offer, Upcoming Bills / Rent, and Recent Activity. Greeting has no navigation and uses the accepted local-time bands, neutral timezone fallback, and Nickname then applicable `Mr./Miss + eKYC surname` then surname-only name precedence, with DOC-07 owning exact TC, SC, and EN expression.

Important Notice presents one eligible Inbox-backed notification, consumes source-owned canonical ordering values, uses canonical-session dismissal without changing notification or business state, opens `NOTIFICATION-DETAIL` from the body, and uses only a source-provided current action destination. Home Hot Offer is an Offer-only, Admin-selected surface that may present any canonical Offer status, shows no more than five cards, hides at zero candidates, opens `OFFER-DETAIL`, uses fixed or random Admin ordering and a five-second default rotation with the accepted stop/resume and reduced-motion treatment, and does not derive Offer eligibility or validate content completeness.

Upcoming Bills / Rent consumes active payer-role HKD candidates from DOC-06C, shows up to three, and orders them by due date, amount, type, creation timestamp, and stable source record ID. Recent Activity shows up to five completed source-owned Payment, Partial Payment, Payout, Refund, or Reversal outcomes ordered by canonical timestamp, with amount sign determined by canonical funds-flow direction. HOME-ROOT applies smallest-practical-surface resilience and no separate accessibility mode.

DOC-06B owns Home presentation, selection, ordering, capacity, interaction, navigation, dismissal, and return behavior without acquiring business truth. Source domains retain canonical notification, Bill/Rent, Offer, outcome, timestamp, funds-flow, privacy, technical, acceptance, and Admin meanings. Admin controls approved presentation but cannot alter or suppress canonical business truth.

**Rationale**

The accepted contracts make the existing logged-in Home route decision-ready for later visual, technical, prototype, and validation work while preserving task-first navigation, deterministic source-value consumption, safe disclosure, graceful degradation, and one primary owner per material concept. The owner-first composition model avoids making Home or Admin a duplicate business-content authority.

**Alternatives Considered**

- A combined Featured / What's New / Hot Offer Home carousel was not selected because the accepted HOME-ROOT surface is Offer-only and announcements and notification behavior retain their existing owners.
- Home-derived display eligibility, ordering normalization, status filtering, or fallback semantics were not selected because HOME-ROOT consumes canonical values and must not reinterpret source truth.
- Duplicating Home capacity, zero-state, routing, ranking, dismissal, or interaction rules in secondary owners was rejected in favor of bounded owner handoffs.
- A random final Upcoming Bills/Rent tie-break was replaced by canonical creation timestamp and stable source record ID for deterministic behavior.
- A route-specific mandatory visible Pause/Play control was not selected; the adopted platform accessibility standard may still require one during later implementation.

**Consequences And Handoffs**

DOC-06A retains journey touchpoints; DOC-06C retains Bill/Rent candidates and source facts; DOC-07 retains exact expression; DOC-08 retains notification identity, lifecycle, Inbox, Detail, and delivery; DOC-09, DOC-10, and DOC-11 retain outcome, timestamp, amount, and funds-flow truth; DOC-13 retains Offer identity, content, status, validity, eligibility, and available-action truth; DOC-15 retains privacy and approved-purpose rules; DOC-18 retains future technical data, status, event, audit, lineage, and reporting; DOC-20 retains detailed acceptance and UAT evidence; and DOC-22 retains Admin configuration, publication quality, audit, and operational controls.

The parent product and journey documents, acceptance mapping, traceability records, open questions, and current route diagrams now reference or project this owner split. The external `for-neng` derivative and Draft Research Memo remain expressly excluded non-authoritative supporting material for this change.

**Supersedes / Superseded By**

Supersedes active HOME-ROOT combined Featured / What's New / Hot Offer terminology and the corresponding decided portions of OQ-05-017, OQ-06-024, OQ-06-025, and OQ-XDOC-011. Historical, archived, and excluded supporting occurrences remain non-operative. No earlier decision record is superseded.

**Remaining Open Items**

- Final HOME-ROOT visual design, prototype, and user-validation evidence.
- Exact DOC-07 Copy, identifiers, CTA labels, Locale Variants, and presentation mappings.
- Technical session, cache, freshness, schema, status/event/audit, analytics, retention, cross-device, authentication, security, monitoring, and operational mechanics.
- Adopted-platform accessibility implementation and detailed DOC-20 acceptance, UAT, implementation, localization, and release evidence.
- Detailed DOC-22 Admin screens, permissions, approval workflow, implementation fields, and operational evidence.

### `DEC-2026-040` - Entrance Promotion Detail, Carousel, And Placement Management

| Field | Record |
| --- | --- |
| Date | `2026-08-06` |
| Status | Accepted |
| Primary owner | `DOC-06B` Entrance Carousel and ENTRANCE-PROMOTION-DETAIL route-level behavior; `DOC-13` Promotion/Offer source truth and placement-timing boundary; `DOC-22` Feature Management and central Entrance placement workflow |
| Affected documents | `docs/01-product/doc-06b-navigation-ia-route-taxonomy.md`, `docs/04-growth-ecosystem/doc-13-promotion-engine-coupon-voucher-referral-membership-spec.md`, `docs/08-qa-release-operations/doc-22-admin-management-dashboard-operations-workflow.md`, `docs/traceability/route-register.md`, `docs/traceability/open-questions-register.md` |
| Substantive commit | `cebe5fce140e41cddfae131193d51d059e3fd424` |
| Founder approval | PDM-WI-006 accepted Founder decisions, Stage 9 review, Stages 10–12 alignment and validation, Stage 13 integration, and conditional Commit, Record, and Push authorization on `2026-08-06`; mandatory records treatment applied under the Documentation Development Workflow |

**Decision**

Entrance supports only the `Promotion` and `Feature` content classes. `Offer` is not a separate Entrance class; a Promotion may reference an applicable Offer-owned source while remaining a Promotion for Entrance placement and presentation. `Announcement` is excluded from active Entrance scope. `ENTRANCE-ROOT` remains the Defined public unauthenticated root, `ENTRANCE-CAROUSEL` remains a component, and `ENTRANCE-PROMOTION-DETAIL` remains the existing Partially defined child route.

The public contract is Header, a full-width 4:5 image-only Carousel, interactive dots, and horizontally arranged Login / Registration buttons. The Carousel uses the accepted five-second Crossfade, dot selection, horizontal swipe with a swipe-versus-tap threshold, full timer interval after manual interaction, fixed first-use swipe affordance with reduced-motion treatment, and zero, one, and multiple-item behavior. Placement allows at most five active items and one optional priority item first, with deterministic manual ordering for the remainder and no random ordering.

Detail uses one visible Back control, no separate Close control, platform Back with the same result, an image-first 4:5 presentation, name, activity date, Summary, inline Terms, one continuous vertical scroll, and same-item-and-position restoration. Detail supports zero or one source- and route-owner-approved CTA; no CTA produces informational detail and Admin placement cannot invent an action or destination.

Central Entrance Carousel Management owns placement selection, Display on Entrance, timing choice, priority, manual order, preview, publication, and removal. For a Promotion, `Use Promotion Period` checked follows the canonical Promotion period while manual placement dates are read-only; unchecked uses separately managed placement dates. Feature placement always uses manually managed dates. Feature content has an independent Feature Management source area with an identifiable reference, formal product/business-truth owner, public name, 1080 × 1350 image, accessibility description, activity/feature date value, summary, Terms content or approved reference, optional source-approved action intent and destination, locale variants, and content-readiness evidence. Placement fields are not duplicated into Feature source management.

Placement is suspended when its Promotion or Feature source is withdrawn, prohibited from public display, no longer authorized, or materially changed after approved preview/publication. Suspension removes the item from active Entrance presentation while preserving the source record and historical placement evidence; restoration requires updated preview and republication.

**Rationale**

The accepted contract preserves a simple public unauthenticated entry experience while keeping route presentation, Promotion/Offer truth, Feature truth, and Admin placement responsibilities separate. Central placement management gives one controlled location for common Entrance sequencing and publication without making DOC-06B or DOC-22 a source-truth owner.

**Alternatives Considered**

No new product alternatives were selected at the records stage. The Founder-approved Carousel, detail, timing, sequence, navigation, action, Terms, Feature Management, source-safety, and ownership decisions are recorded as the accepted direction; the substantive commit contains the bounded comparison and recommendation evidence from Proposal.

**Consequences And Handoffs**

DOC-06B owns route-level presentation, interaction, navigation, and return behavior; DOC-13 retains Promotion/Offer identity, content, validity, eligibility, entitlement, and available-action truth; and DOC-22 owns Admin workflow and configuration without becoming business-truth owner. DOC-07 retains exact Copy and CTA expression/presentation. DOC-18–DOC-21 and later DOC-22 work retain technical data, status/event/audit, security, testing, acceptance, monitoring, support, and operational mechanisms. Design, platform accessibility, validation, and implementation evidence remain deferred. No prototype, route-status advancement, technical implementation, or roadmap update is included.

**Supersedes / Superseded By**

Supersedes active traceability wording that treated Offer as a separate Entrance class and the decided portions of the broad Entrance open question that are now resolved. Historical append-only decision, changelog, and other historical records remain unchanged. No earlier decision record is renumbered or rewritten.

**Remaining Open Items**

- Exact DOC-07 Copy, CTA labels, accessibility expression, and presentation details.
- Responsive and reduced-motion implementation, gesture thresholds, cue persistence, and visual validation.
- Exact date storage, timezone, synchronization, validation, scheduler, source-change detection, permissions, audit/events, monitoring, UAT, acceptance, and release mechanisms under their later formal owners.
- Later DOC-22 operational and technical workflow detail, plus Design, platform, accessibility, validation, and implementation evidence.
- `ENTRANCE-PROMOTION-DETAIL` remains `Partially defined`; no route or document status advancement is recorded.

### `DEC-2026-041` - Workflow Draft Review Handoff And Review Convergence

| Field | Record |
| --- | --- |
| Date | `2026-08-11` |
| Status | Accepted |
| Primary owner | `docs/documentation-system/payplus-documentation-development-workflow.md` §§4.5.3, 4.5.4, and 6.3 |
| Affected documents | `docs/documentation-system/payplus-documentation-development-workflow.md` |
| Substantive commit | `9072e00fffe3f3329dbf522c8965500e78d56b21` |
| Founder approval | Founder-approved minimal Workflow-only Proposal with automatic progression through Align, Validate, Integrate, and Commit when canonical gates pass on `2026-08-11`; Push not authorized |

**Decision**

The existing Stage 8 Draft exit and handoff condition is strengthened so the Draft Review handoff and coverage materials must self-prove substantive completeness within the accepted boundary before Stage 9 Review. Stage 9 independently confirms or refutes that claim against the approved Proposal, authoritative sources, and approved coverage materials.

Each Review `FAIL` containing accepted-scope findings creates one consolidated Draft correction scope for that Review phase and its permitted finding boundary. Only corrections restoring fidelity to the approved Proposal or accepted design within the authorized Draft boundary are included. New design decisions return to Proposal, evidence gaps return to Explore, and findings outside the accepted design or scope remain in the Review result rather than being absorbed into Draft correction.

Valid owner-backed `TBD`, `Open`, and deferred items remain visible. Material uncovered, unknown, ownerless, or substantive-completeness gaps block Stage 8 exit. Mutation scope remains distinct from broader read-only assessment scope. The change creates no new lifecycle stage, gate, Evidence Pack system, numeric failure counter, expanded prompt machinery, or agent-count requirement.

**Rationale**

The accepted change closes the existing Draft-to-Review handoff ambiguity while preserving the canonical Workflow as the sole lifecycle authority. It makes completeness evidence explicit, keeps independent Review meaningful, and preserves routing for design and evidence uncertainty without expanding the approved Workflow-only boundary.

**Alternatives Considered**

- A new lifecycle stage or gate was not selected because the accepted direction strengthens the existing Stage 8 exit and Stage 9 Review contracts.
- A permanent Evidence Pack, numeric failure counter, expanded prompt system, or new agent-count rule was not selected because execution evidence and existing independent-review requirements remain sufficient.
- Supporting-document mutations were not selected because read-only impact assessment found no contradictory or materially incomplete governed reference requiring alignment.

**Consequences And Handoffs**

The canonical Workflow remains the sole owner of lifecycle stages, gates, validation authority, records treatment, and Git completion rules. Supporting references remain unchanged and continue to route to the Workflow. The substantive commit is followed by this immediate records-only commit. Push requires separate explicit authorization.

**Supersedes / Superseded By**

Supersedes the prior Stage 8 handoff wording that ended at a pre-Primary Review representation check. No product, domain, technical, route, status, ownership, or source-of-truth definition is superseded.

**Remaining Open Items**

- Push remains unauthorized and is outside this Commit executor task.
- No new unresolved product or governance decision remains from this accepted Workflow-only change.

### `DEC-2026-042` - Payer-Only Bill And Rent Architecture Alignment

| Field | Record |
| --- | --- |
| Date | `2026-08-13` |
| Status | Accepted |
| Primary owner | Existing formal owners for product, route, payment, evidence, risk, privacy, promotion, acceptance, operations, Admin, and the aligned reference artifacts |
| Affected documents | Exactly the 37 paths in substantive commit `43e35bcd86f2fd5464606d6e9213aabda1a4b794`: the 23 reviewed formal documents plus the 14 aligned artifacts listed in the corresponding changelog entry |
| Substantive commit | `43e35bcd86f2fd5464606d6e9213aabda1a4b794` |
| Founder approval | PDM-WI-008 accepted the existing Wave 1-6 architecture and explicitly authorized conditional Stage 13 Integration, Stage 15 Commit, and immediate Stage 16/17 records treatment on `2026-08-13`; Push is not authorized |

**Decision**

The existing Founder-approved PayPlus architecture is recorded as delivered and aligned. Consumer Users are Payers only; economic Payees may be individuals or institutions and need not be Users. Launch scope is exactly the twelve controlled Bill Categories plus separate Rent, acquired through Category-bound Directory or self-provided context. Request, Linking, Receive, Receiving Info, Consumer-Payee, and Payee-user runtime is rejected/superseded and remains only as explicit non-active provenance where present. The formal owner chain remains authoritative for source, Payable Basis, applicable Obligations, one-basis Checkout, allocations/Funding Legs, immutable confirmed Payment, Payment Applications, controlled zero/insufficient-Application exceptions, Payout/reconciliation, Evidence, notification, risk, privacy, promotion, acceptance, operations, Admin execution, and future representation.

Every PayPlus record remains retained indefinitely; operational expiry, access/masking restrictions, source Archive visibility, account closure, and terminal or case outcomes do not erase records. The 14 derived/reference artifacts were synchronized to this accepted meaning and formal owner boundaries. This records no new product, governance, legal, commercial, security, provider, retention, route, status, event, permission, schema, category, or implementation decision.

**Rationale**

Stage 10 impact assessment, Stage 11 alignment, Stage 12 integrated validation, and Stage 13 integration confirmed that the accepted formal baseline and its derived/reference projections agree. The alignment removes stale Request/Payee-user and broad-inventory implications while preserving owner truth, historical provenance, deferred detail, and the no-redesign boundary.

**Alternatives Considered**

- Retaining active Request, Linking, Receive, Receiving Info, or Payee-user terminology was rejected because those product paths are retired and cannot remain active in derived references.
- Treating Rent as a Bill Category or permitting broad obligations was rejected because the accepted launch inventory is fixed and Rent is a separate journey.
- Making derived artifacts new source owners or adding routes, statuses, actions, schemas, events, permissions, retention exceptions, providers, or implementation mechanisms was rejected because alignment cannot create requirements.

**Consequences And Handoffs**

The formal document owners remain the source of truth. Derived route maps, glossary, route register, status matrix, RTM, OQ register, and README indexes are aligned projections only. DOC-18/19 representation and security detail, future implementation and AI-build material, prototype work, UAT/release evidence, and operational mechanisms remain deferred to their formal owners and later lifecycle stages. No push or remote mutation occurred.

**Supersedes / Superseded By**

Supersedes active derived-reference wording that implied open Requests, Payee-user participation, broad obligations, Rent-as-Category, stale Receive/Linking/Receiving Info routes, or conflated Payment Instruction/Checkout with source Archive. Historical append-only records, revision rows, backups, and non-authoritative provenance remain unchanged. No formal owner definition is superseded.

**Remaining Open Items**

- Later owner work for technical representation/security, implementation, prototypes, AI-build conversion, UAT/release evidence, monitoring and operations remains open and is not included in this alignment record.
- Push requires separate explicit authorization.

### `DEC-2026-043` - DOC-16 Risk-Isolated Technical Architecture Baseline

| Field | Record |
| --- | --- |
| Date | `2026-08-14` |
| Status | Accepted |
| Primary owner | `DOC-16`, technical architecture |
| Affected documents | `AGENTS.md`, `docs/README.md`, `docs/glossary/glossary.md`, `DOC-16`, `DOC-18`, `DOC-20`, `DOC-21`, `DOC-22`, requirements traceability matrix, open-questions register, documentation-management roadmap |
| Substantive commit | `77144f12d6675f6305c9a96e00bc75af97702f6e` |
| Founder approval | Founder approved `DOC16-FD-01` through `DOC16-FD-05`, the bounded DOC-16 Draft and Review chain, Stage 10 impact manifest, conditional Alignment/Validation/Integration/Commit, and separate Push authorization on `2026-08-14` |

**Decision**

PayPlus adopts a risk-isolated modular architecture without pre-committing to full microservices. Each authoritative owner preserves local atomic state and invariants; cross-boundary and provider handoffs are durable, retryable, idempotent, correlated, auditable, recoverable, and reconcilable, and never replace or silently rewrite authoritative domain truth.

Provider-controlled capture and tokenization is the default payment-data boundary. PayPlus does not receive, process, transmit, or retain raw PAN or card-verification values unless a separately authorized architecture and security Proposal changes that boundary. Provider token/reference values and approved masked metadata remain distinct from raw card data.

Security & Compliance by Design applies across technical work from the outset, including applicable ISO/IEC 27001, PCI DSS, privacy, payment, regulatory, least-privilege, segregation-of-duties, auditability, reliability, recovery, reconciliation, observability, testability, and evidence considerations. Documentation alone does not establish certification or compliance. Operational expiry or invalidation does not erase the indefinitely retained record.

`DOC-16` owns architecture posture and boundaries. `DOC-17` owns future provider/API integration detail, `DOC-18` owns approved representation/status/event/audit/lineage detail, `DOC-19` owns future authentication/token/access/security implementation detail, and `DOC-20`, `DOC-21`, and `DOC-22` own acceptance evidence, operational evidence, and owner-permitted Admin execution respectively. Technical owners must consume accepted product/domain requirements and return genuine conflicts through the canonical workflow rather than reopening them implicitly.

**Rationale**

This baseline preserves professional technical ownership, limits sensitive-payment and PCI scope, supports strong transaction and recovery invariants, and avoids both premature distributed-system commitments and under-specified security, compliance, financial, and operational controls. The owner split keeps architecture normative while deferring implementation mechanisms to their formal owners.

**Alternatives Considered**

- Pre-committing PayPlus to full microservices was rejected because the accepted risk-isolated modular posture permits technical isolation only where evidence and risk justify it.
- Direct PayPlus handling or storage of raw PAN/card-verification values was rejected as the default because provider-controlled capture/tokenization reduces sensitive-data and PCI scope.
- Treating a cross-boundary handoff as one distributed atomic transaction was rejected because each owner retains local atomic authority and durable handoffs preserve recoverability and reconciliation.
- Treating operational expiry as record deletion was rejected because usability/security lifetime and indefinite record retention are separate concerns.
- Inventing provider mechanics, APIs, schemas, events, databases, security constants, routes, statuses, or implementation completion in DOC-16 was rejected in favor of explicit owner handoffs.

**Consequences And Handoffs**

DOC-18 and DOC-20 through DOC-22 now consume the architecture boundaries without redefining them. `AGENTS.md`, the documentation index, glossary, RTM, OQ register, and roadmap identify the current DOC-16 baseline and its downstream owners. DOC-17 and DOC-19 remain protected placeholders and require separate owner-first work before provider integration and security implementation can be considered fully defined. Later implementation, testing, operational evidence, and certification assessment must demonstrate the controls; this decision does not claim production or certification completion.

**Supersedes / Superseded By**

Supersedes any active implication that PayPlus is already committed to full microservices, may treat cross-boundary work as one transaction, may handle raw card data by default, or may treat operational expiry as record destruction. Historical provenance remains unchanged.

**Remaining Open Items**

- Owner-first drafting and independent review of DOC-17 provider/API integration and DOC-19 security implementation detail.
- Final approved schemas, events, persistence, security mechanisms, operational controls, implementation, tests, evidence, and any external certification remain later-owner work.

### `DEC-2026-044` - Material Workflow Fixed-Seat Review Controls

| Field | Record |
| --- | --- |
| Date | `2026-08-18` |
| Status | Accepted |
| Primary owner | `docs/documentation-system/payplus-documentation-development-workflow.md` Section 3.1 and its material Stage 5, Stage 7, and Stage 8 enforcement references |
| Affected documents | `docs/documentation-system/payplus-documentation-development-workflow.md` |
| Substantive commit | `651e739bd1d33e3068fc9e295879d5ddff4f1e79` |
| Founder approval | Founder-approved final Stage 5 Proposal and direct clarifications, followed by the authorized and gated Draft, Review, Align, Validate, Integrate, and substantive Commit chain on `2026-08-18` |

**Decision**

Material Stage 5 Proposal uses exactly four distinct participating agent seats: one Primary-owner Lead and three Manager-selected specialist reviewers whose professional profiles are selected for the actual task and document. All four independently produce Round 1 positions from a common evidence package, the same four perform Round 2 cross-challenge, and the Lead performs Round 3 consolidation. There is no separate Stage 5 Challenger. Missing or combined seats, a missing independent position, incomplete cross-challenge, or absent consolidation blocks material Stage 5 exit.

Ordinary material Stage 8 retains the same four participants. Where material Draft begins from equivalent explicit Founder authority without a preceding four-agent Stage 5 team, the Manager selects and records the four participants at Stage 7 using the same profile-selection rules. One canonical writer controls each formal document and the three specialist reviewers remain read-only.

The Manager separately appoints one additional independent, read-only, non-authoring Challenger, producing exactly five Stage 8 participants. The required sequence is canonical writer Draft, three specialist reviews, Challenger completeness and fidelity review, accepted-scope writer correction, relevant specialist reinspection, Challenger actual-final-byte reinspection, and evidence-bearing Stage 8 handoff. Missing review, independence, correction closure, specialist reinspection, final-byte reinspection, or substantive completeness blocks exit. Any later formal-document or controlling Decision Coverage Matrix change invalidates affected closure evidence and repeats the applicable reviews.

The fixed-seat contract is the canonical exception for material Stage 5 and Stage 8. Non-material exact-scoped work retains proportionate adaptive treatment. Stage 9 remains unchanged, and the Stage 8 Challenger does not approve or substitute for Stage 9 Primary Review.

**Rationale**

The fixed-seat model provides predictable professional coverage for material documentation decisions and Drafts while allowing the three specialist profiles to match the actual document, owner, and cross-owner handoffs. It preserves one accountable Lead/writer, independent specialist depth, horizontal completeness challenge, and a separate formal Stage 9 gate without creating a large permanent specialist hierarchy.

**Alternatives Considered**

- Permanently fixing the same three specialist profile names for every document was rejected because Product, UX, Payment, API, backend, security, and operations documents require different expertise.
- Retaining a fully adaptive participant count for material work was rejected because it does not guarantee the required four-seat coverage or the separate Stage 8 Challenger.

**Consequences And Handoffs**

Material work requires additional coordination and agent capacity. The Documentation Manager selects or retains task-relevant profiles, records capability and authority boundaries, issues the task contract, receives the detailed Executor Result Pack, and reports only a concise status summary without filling a counted seat or substituting for the Executor. Supporting procedures and routing references remain unchanged and subordinate to the Workflow's material-stage exception. No product, domain, technical, route, status, implementation, legal, compliance, security, privacy, provider, certification, or production-readiness decision is introduced.

**Supersedes / Superseded By**

Establishes the later material Stage 5 and Stage 8 exception to the general adaptive-role treatment recorded by `DEC-2026-029` and to the then-current no-agent-count treatment recorded by `DEC-2026-041`. Both earlier records remain unchanged and time-accurate for their substantive commits; their other command-interface, lifecycle-ownership, completeness, correction-routing, and evidence-boundary decisions remain effective.

**Remaining Open Items**

- Future operation of the fixed-seat control remains to be evidenced through later material tasks.
- Internal specialist titles do not establish external accreditation, professional approval, implementation readiness, or production readiness.
- The `3adb` Stage 8 replacement-reviewer exception remains task-local and is not a canonical replacement rule.
- Push is authorized separately but had not occurred when this record was prepared.

### `DEC-2026-045` - Material Proposal/Draft Convergence Workflow Correction

| Field | Record |
| --- | --- |
| Date | `2026-08-20` |
| Status | Accepted |
| Primary owner | `docs/documentation-system/payplus-documentation-development-workflow.md` and `docs/documentation-system/payplus-parallel-agent-documentation-procedure.md` |
| Affected documents | The two primary operating documents above |
| Substantive commit | `84656924860368e8055731175b9296fdf0912159` |
| Founder approval | Founder-approved governance direction and conditional Stage 12-20 sequence after independent Stage 9 Review and Stage 10 Align evidence |

**Decision**

Material Stage 5 uses one Lead plus three distinct task-selected Specialists by default. The Documentation Manager may add one distinct fourth Specialist only for a documented genuine material coverage gap involving an uncovered decision, interface, owner, or required capability that cannot safely be reassigned. The exception records its scope, limitation, and cost and returns to the Founder only where it requires new material scope, ownership, product or governance authority.

The same selected team normally continues into material Stage 8, with evidence-backed replacement onboarding where continuity is unavailable. One canonical Writer controls one Draft; selected Specialists inspect the complete Draft and complete diff through assigned lenses while deep source review remains proportionate. Every material cross-domain interface receives two recorded Specialist lenses. One additional independent, read-only Whole-Draft Completeness Reviewer cannot replace a Specialist or Stage 9 Primary Reviewer.

Decision Coverage remains mandatory. One logically separable task-context Draft Control Record may provide the Draft Plan, coverage, findings and dispositions, correction and closure, Acceptance Criteria and traceability, residuals, and final identity without becoming a permanent Evidence Pack, new documentation layer, or required file format. The Workflow owns lifecycle obligations and consequences; the Procedure owns task-packet, convergence, correction, and return-control mechanics.

Material Proposal preserves independent concise Decision Positions, exception-driven cross-challenge over the complete decision universe, and Lead-only consolidation. Material Draft preserves complete review universes, frozen consolidated findings, batch correction, semantic closure, supported non-semantic treatment, bounded delta closure, authoritative affected-scope routing, accepted-scope completeness, prospective transition, and a fresh independent Stage 9 gate.

**Rationale**

The correction keeps the minimum professional coverage and independent review safeguards while allowing a recorded fourth lens when a genuine material interface, owner, decision, or capability gap would otherwise remain uncovered. It removes repeated full-source reading and overlapping task-context artifacts without reducing complete-Draft inspection, Decision Coverage, correction closure, or Stage 9 independence.

**Alternatives Considered**

- Retaining the exact Lead-plus-three model was rejected because it cannot cover a demonstrated fourth material lens.
- Fully adaptive or uncapped staffing was rejected because cost, independence, continuity, and completion evidence would become unpredictable.
- A separate Stage 5 Challenger, competing Draft writers, visibility-only review, duplicate deep reading of every source, immediate piecemeal correction, a permanent Evidence Pack, and migration-only reopening of completed Stage 9 work were rejected because they weaken control, increase duplication, or expand governance unnecessarily.

**Consequences And Handoffs**

The Workflow remains the sole lifecycle authority. The Procedure implements the selected-team packet, Draft Control Record, complete-review/frozen-finding, correction, closure, supplement, and return mechanics without issuing lifecycle results or Git authority. Existing protected Work Command Language, Architecture Map, AGENTS.md, and historical records remain valid where they are subordinate or time-accurate; later alignment is required only for a verified operative contradiction. No product, domain, technical, privacy, security, provider, implementation, certification, or production decision is introduced.

**Supersedes / Superseded By**

Supersedes the active material exact-seat, same-four, separate-Draft-Plan/Decision-Coverage, and earlier Stage 8 review-expression controls established by `DEC-2026-044` where they conflict with this accepted current Workflow. `DEC-2026-044` remains unchanged as append-only historical provenance for commit `651e739bd1d33e3068fc9e295879d5ddff4f1e79`. The unaffected lifecycle-ownership, source-boundary, and historical-record principles of `DEC-2026-041` and `DEC-2026-044` remain effective.

**Remaining Open Items**

- Future material tasks must provide operational evidence that the revised responsibility and convergence controls work as intended.
- No historical Stage 9 work is reopened solely for migration; later evidence-backed findings follow the normal lifecycle.
- Push and completion depend on the separately verified records-only commit and current remote equality; neither is asserted by this decision record.

### `DEC-2026-047` - Bills Tiered Evidence, Declaration, Payment And Payout Model

| Field | Record |
| --- | --- |
| Date | `2026-08-20` |
| Status | Accepted |
| Primary owner | `DOC-05` product policy; `DOC-06C` Bills/Rent UX; `DOC-09` Payment; `DOC-10` Payout; `DOC-12` Evidence; `DOC-14` risk/control |
| Affected documents | DOC-01–05; DOC-06, DOC-06A, DOC-06B, DOC-06C, DOC-06D, DOC-07, DOC-08; DOC-09–12; DOC-14–16, DOC-18, DOC-20–22; and the aligned documentation index, glossary, traceability and governed Bills/Checkout/Archive diagrams |
| Substantive commit | `e84ce35dd0fa4687d2f98dd08191645fcffa69af` |
| Founder approval | Founder-approved consolidated Bill-only tiered Evidence, Declaration, Payment and Payout package, with explicit Stage 14–16 commit and push authorization on `2026-08-20` |

**Decision-Record Correction / Provenance**

At correction time, the locked live `main` registry already owned `DEC-2026-044` for Material Workflow Fixed-Seat Review Controls. The previously unmerged Bills branch-local use of `DEC-2026-044` therefore collided with that canonical record. `DEC-2026-047` is the canonical replacement ID for this Bills decision; the former branch-local label remains preserved only through Git history and this correction provenance. The Bills substantive commit and accepted decision text remain `e84ce35dd0fa4687d2f98dd08191645fcffa69af`; this record-only correction does not alter Bills product content.

The Phase 2 main merge-result record must cite `DEC-2026-047` for the Bills alignment while retaining distinct references to main `DEC-2026-044`, main `DEC-2026-045`, and DOC-19 `DEC-2026-046`.

**Decision**

Bills use the approved three-tier C1/G1/G2 model and highest-tier precedence. Tier 1 requires Declaration but no mandatory attached Evidence; Tier 2 requires owner-approved official Bill Evidence presence before Payment and acceptance before Payout; Tier 3 requires qualifying Evidence and authorized approval before executable Payment progression, while a prepared Checkout Workspace remains non-executable. Rent remains separate with mandatory attached Evidence accepted before Payment.

G1 is a product-semantic limit of five independent user-initiated Bill payment progressions per Hong Kong calendar month by the same receiving account/authoritative payout destination, not economic-Payee identity or a technical Payment record. G2 pre-checks confirmed monthly Bill usage plus proposed obligation-funded value and finalizes from actual confirmed value; payer fees are excluded, Refund/reversal does not restore capacity, and only confirmed duplicate/error correction does. C1 policy authority is layered: the designated product/risk owner governs policy, DOC-12 binds Category configuration, DOC-09 consumes it, and DOC-22 executes approved configuration only.

Save expresses persistence, visibility and reuse intent. Saved/current, Saved/Archived, history-only and unprojected treatment remain distinct from readiness, Checkout, Payment, Payout, Refund, case and reconciliation truth. Indefinite retention remains the accepted product/governance direction subject to lawful scope, required exceptions, restricted data classes and prohibited sensitive-data boundaries.

**Rationale**

The accepted model gives a predictable Bill-only control boundary while preserving the existing Rent gate, immutable financial facts, owner separation, and later professional/implementation decisions.

**Alternatives Considered**

- Universal Bill Evidence was rejected because Tier 1 must permit a Declaration-only Bill path when all other gates pass.
- Economic-Payee identity as the G1 key was rejected in favour of the deliberate receiving-destination simplification.
- Treating Archive as readiness, or allowing Save to imply verification, authorization or Payout readiness, was rejected.
- Invoice-only mandatory Evidence and communication-originated material as mandatory Evidence were rejected.

**Consequences And Handoffs**

DOC-12 governs official Bill Evidence qualification and examples without automatic acceptance; DOC-09/10 preserve Payment/Payout and reconciliation truth; DOC-11 retains Refund/case ownership; DOC-15 governs lawful retention and privacy; DOC-18 represents approved lineage without redefining domain truth; DOC-20–22 retain acceptance, operations and execution-only Admin responsibilities. Derived artifacts remain projections of formal owners.

**Supersedes / Superseded By**

Supersedes active universal-Evidence, stale Active-projection, invoice-only and unqualified-retention implications in the aligned scope. Historical provenance remains non-operative. No accepted formal owner rule is silently replaced outside the approved package.

**Remaining Open Items**

- C1 values, configuration representation and operating change details.
- Category-specific official Bill Evidence lists and acceptance criteria.
- Tier 3 operating roles, workflow and segregation controls.
- Declaration materiality, Tier 2 hold/Refund operation, G1 normalization/concurrency and lawful-scope confirmation.
- Later DOC-17/DOC-19, implementation, professional assessment, UAT, operational and production-readiness evidence.

### `DEC-2026-046` - DOC-19 Mechanism-Neutral Security Control Alignment

| Field | Record |
| --- | --- |
| Date | `2026-08-21` |
| Status | Accepted |
| Primary owner | `DOC-19`, Security Architecture Owner |
| Affected documents | Exactly the 29 paths in substantive commit `860fd78cbb7cc5a080e10334291b60ff8902a77d`: DOC-19 plus the 28 governing, product, domain, technical, acceptance, operations, specialist, diagram, glossary, index and traceability paths listed in the corresponding changelog entry |
| Substantive commit | `860fd78cbb7cc5a080e10334291b60ff8902a77d` |
| Founder approval | Founder authorized DOC-19 Stage 12 Validation, conditional Stage 13 Integration, substantive Commit, required append-only records treatment and exact-branch Push on `2026-08-21` |

**Decision**

PayPlus adopts the reviewed DOC-19 Draft as its mechanism-neutral cross-domain technical security-control contract. DOC-19 owns security invariants, enforcement requirements, prohibited exposure, protected-value and token/reference treatment, session/device assurance, privileged-operation protection, safe telemetry, non-sensitive evidence obligations and verification handoffs. It does not select providers, APIs, schemas, events, protocols, algorithms, keys, credentials, factors, timeouts, rate limits, statuses, routes, permissions, implementation products or final PCI scope.

Owner separation remains mandatory. DOC-06B owns route and recovery behavior; DOC-09 payer authorization and Payment; DOC-10 Payout and reconciliation; DOC-12 Evidence; DOC-14 risk triggers, thresholds, actions and outcomes; DOC-15 privacy, masking, purpose and retention; DOC-16 architecture and the provider-controlled card-data boundary; DOC-17 provider/API/tokenization mechanics; DOC-18 representation; DOC-20 acceptance evidence; DOC-21 operations; DOC-22 owner-permitted execution only; and DOC-99 ISMS policy and assurance evidence.

The 28 aligned consumers now identify DOC-19 as a Stage 9-passed Draft rather than a placeholder, preserve its seven Control Cards, ten acceptance criteria, eight enablement dependencies and seven open questions, and remove active ownership inversions without changing product behavior, routes, statuses, requirements or implementation detail.

**Rationale**

The mechanism-neutral contract makes security enforcement and evidence obligations explicit while preventing security documentation from silently deciding another owner's product, payment, risk, privacy, provider, data, operational, Admin or policy meaning. Provider-controlled card handling, least privilege, non-exposure and owner-first handoffs reduce ambiguity without claiming implementation, operating effectiveness, compliance, certification, provider approval, production readiness or launch readiness.

**Alternatives Considered**

- Leaving DOC-19 as a placeholder was rejected because the reviewed control contract now exists and active consumers must not continue to describe it as absent.
- Assigning provider mechanics, recovery behavior, payer authorization, risk decisions, privacy policy, status/event representation or Admin permissions to DOC-19 was rejected because those concerns retain their established owners.
- Selecting exact security mechanisms or values during Alignment was rejected because DOC-19 is mechanism-neutral and `OQ-19-001` through `OQ-19-007` remain open.
- Treating the Draft or validation evidence as proof of implementation, PCI scope, compliance, certification or readiness was rejected because those outcomes require later implementation, professional assessment and operating evidence.

**Consequences And Handoffs**

DOC-20 and DOC-21 can now trace later acceptance and operational evidence to existing DOC-19 controls without inventing tests, signals or runbooks. DOC-22 remains execution-only. The RTM, OQ register, status matrix, glossary, roadmap, documentation index, specialist guide and Payment Profile diagram are aligned projections, not new source owners. DOC-17, DOC-18, DOC-20, DOC-21, DOC-22 and DOC-99 retain their unresolved owner-first or evidence work.

**Supersedes / Superseded By**

Supersedes active placeholder/future-owner and ownership-inversion wording within the approved 28-path alignment scope. Historical decision records, changelog entries, backups, archived diagrams and task-specific provenance remain unchanged. No accepted product, route, status, payment, risk, privacy, provider, data, operations, Admin or policy definition is superseded.

**Remaining Open Items**

- `OQ-19-001` through `OQ-19-007` and `DEP-19-001` through `DEP-19-008` remain open.
- DOC-17 provider/API contracts, final DOC-18 representation, DOC-20 test/UAT/release evidence, DOC-21 monitoring/runbooks, owner-permitted DOC-22 actions and DOC-99 policy/supplier evidence remain separately gated.
- PCI applicability, scope, shared responsibility and assessment require professional confirmation.
- Implementation, operating-effectiveness, compliance, certification, provider-approval, production-readiness and launch-readiness evidence remain future work.
### `DEC-2026-048` - ENTRANCE-PROMOTION-DETAIL Defined Baseline

| Field | Record |
| --- | --- |
| Date | `2026-08-06` |
| Status | Accepted |
| Primary owner | `DOC-06B` route-level status and UX; `DOC-13` Promotion/Offer source truth; `DOC-22` Feature Management and central Entrance placement workflow |
| Affected documents | `docs/01-product/doc-06b-navigation-ia-route-taxonomy.md`, `docs/traceability/route-register.md`, `docs/traceability/payplus-documentation-management-roadmap.md` |
| Substantive commit | `ec9b97bb4cf9b2e5b03992f4a23c546146de97e6` |
| Founder approval | PDM-WI-006 Founder-authorized status-only transition after Stage 9 Review, corrected Align, Stage 12 validation, and Stage 13 Integration on `2026-08-06`; Commit, Record, and Push authorized |

**Decision-Record Correction / Provenance**

At main-integration time, the locked live `main` registry already owned `DEC-2026-041` for Workflow Draft Review Handoff And Review Convergence. The previously unmerged Entrance branch-local use of `DEC-2026-041` therefore collided with that canonical record. `DEC-2026-048` is the canonical replacement ID for this Entrance decision; the former branch-local label remains preserved only through Git history and this correction provenance. The Entrance substantive commit and accepted route-status decision remain `ec9b97bb4cf9b2e5b03992f4a23c546146de97e6`; this record-only correction does not alter Entrance route behavior.

The source branch's 74/69/5 inventory remains historical evidence for that original three-file change. The current main roadmap follows the canonical Route Register's 68 physical records: 61 Defined baseline, 4 Partially defined, and 3 Superseded route-family records. This integration alignment changes no route state other than the accepted `ENTRANCE-PROMOTION-DETAIL` transition.

**Decision**

The Founder-authorized status transition upgrades `ENTRANCE-PROMOTION-DETAIL` from `Partially defined` to `Defined baseline`. Its human-readable route behavior is decision-complete enough for continued alignment; final visual design and technical specification remain open and non-blocking under their formal owners.

The accepted meaning carried by this status baseline remains unchanged: Entrance supports `Promotion` and `Feature` only; `Announcement` is excluded; an Offer-owned source may be referenced beneath Promotion without creating an Offer Entrance class; and `ENTRANCE-ROOT` remains Defined while `ENTRANCE-CAROUSEL` remains a component. The accepted Carousel and detail contracts remain the image-first 4:5 presentation, five-second Crossfade, dots, swipe/tap separation, first-use cue, deterministic priority/manual sequence, Back-only navigation, same-item return, optional source-approved action, and inline Terms. Central placement retains timing, sequence, Feature Management, source-change suspension, preview, publication, and removal responsibility without taking source truth. Promotion placement uses `Use Promotion Period` when checked and read-only manual dates, or separate manual placement dates when unchecked; Feature placement always uses manual dates. Placement allows up to five active items, at most one priority item first, deterministic manual ordering for the remainder, and no random ordering. Feature Management remains an independent source area with a formal product/business-truth owner, while central Entrance placement owns common placement configuration. Withdrawn, prohibited, unauthorized, or materially changed source content is suspended from active presentation while its source and historical evidence are preserved, and restoration requires updated preview and republication.

The synchronized route inventory is 74 registered destinations, 69 Defined baseline destinations, and 5 Partially defined destinations: `HOME-ROOT`, `BILLS-LINKING`, `SUPPORT-ROOT`, `ABOUT-ROOT`, and `TERMS-ROOT`. No other route or document status changed.

**Rationale**

The reviewed route contract satisfies the Product Destination Register criterion for Defined baseline while clearly preserving downstream work. The status-only alignment keeps route presentation, Promotion/Offer truth, Feature truth, and Admin placement responsibilities separate and does not add product behavior, technical implementation, or ownership meaning.

**Consequences And Handoffs**

`OQ-06B-012` remains open and explicitly non-blocking. `OQ-XDOC-011` remains open and unchanged. DOC-07 retains exact Copy, CTA, disclosure, localization, accessibility expression, and presentation; Design and platform owners retain responsive, motion, and visual validation work; technical owners retain scheduling, synchronization, source-change detection, permissions, schemas, events, audit, monitoring, security, and implementation; DOC-20 retains testing, UAT, acceptance, and release evidence; and later DOC-22 work retains operational and technical detail. The separate pre-existing PDM-WI-002 roadmap-maintenance debt remains untouched.

**Supersedes / Superseded By**

Supersedes the active status references that treated `ENTRANCE-PROMOTION-DETAIL` as `Partially defined`. DEC-2026-040, changelog history, decision-log history, and historical DOC-06B revision rows remain preserved; no append-only historical record was rewritten.

**Remaining Open Items**

- Exact DOC-07 Copy, CTA labels, disclosure, localization, accessibility expression, and presentation.
- Responsive measurements, short-viewport treatment, reduced-motion implementation, gesture thresholds, first-use-cue persistence, animation, and visual validation.
- Technical date/time storage, scheduling, synchronization, source-change detection, permissions, schemas, events, audit, monitoring, security, and platform implementation.
- DOC-20 testing, UAT, acceptance, and release evidence, plus later DOC-22 operational and technical workflow detail.

### `Not applicable` - BTPR R2 Documentation Integration Record

| Field | Record |
| --- | --- |
| Date | `2026-08-23` |
| Status | Not applicable — post-commit provenance only; no new product or governance decision |
| Primary owner | Existing `FD-BTPR-01` owners: `DOC-05`, `DOC-06B`, `DOC-06C`, `DOC-07`, `DOC-09`, and `DOC-10` |
| Affected documents | The exact 15 paths in substantive commit `7664d339e45c6e183cb8d6a2b0b107a405200749` |
| Substantive commit | `7664d339e45c6e183cb8d6a2b0b107a405200749` |
| Founder approval | Existing `FD-BTPR-01` acceptance and Founder-authorized BTPR R2 Stage 14–19 sequence on `2026-08-23` |

**Record**

This record binds the already accepted `FD-BTPR-01` documentation contract to its substantive commit. It does not add, modify, or approve a product or governance decision. Formal source documents remain authoritative for the integrated current-context presentation, return, Payment, Evidence, Payout, Declaration, Rent, notification, and owner-boundary treatment.

**Rationale**

The required records-only follow-up provides accurate post-commit provenance using the actual substantive hash while preserving the Founder-approved source boundary.

**Alternatives Considered**

- Minting a new product or governance decision for this records-only entry was rejected because no such decision was authorized.
- Omitting the decision-log record was rejected because the workflow requires an explicit `Not applicable` result when a substantive commit implements already accepted material without a new decision record.

**Consequences And Handoffs**

All existing source owners and deferred dependencies remain unchanged. `ALIGN-BTPR-001` remains pre-existing DOC-11 historical-table debt and is not a BTPR semantic defect.

**Supersedes / Superseded By**

None.

**Remaining Open Items**

- Existing deferred owner dependencies remain unchanged; no implementation, compliance, certification, provider approval, production-readiness, or launch-readiness claim is created by this record.

### `DEC-2026-049` - DOC-17 Provider-Neutral External Interaction Contract

| Field | Record |
| --- | --- |
| Date | `2026-08-25` |
| Status | Accepted |
| Primary owner | `DOC-17`, Engineering / Integration |
| Affected documents | The exact 11 paths in substantive commit `339bd8c8dfccf60ab102aa706f04135c9aab9e36` |
| Substantive commit | `339bd8c8dfccf60ab102aa706f04135c9aab9e36` |
| Founder approval | Founder approved `DOC17-FD-01` through `DOC17-FD-08` as one coherent provider-neutral direction and authorized the chained Stage 12–19 sequence on `2026-08-25` |

**Decision**

PayPlus adopts the reviewed DOC-17 Draft as its provider-neutral External Interaction Contract. DOC-17 owns the contract, Functional-Surface Coverage, interaction-evidence obligations, candidate-evidence method, uncertainty treatment, replacement/exit evidence, and owner handoffs. An External Observation is not authoritative PayPlus truth by itself and cannot independently establish Payment, Payout, Evidence acceptance, risk outcome, payer authorization, notification decision, case consequence, privacy treatment, or privileged effect.

The contract must consume and must not weaken applicable Bill/Rent, Payment, Payout, Evidence, risk, privacy, notification, architecture, representation, security, acceptance, operations, and Admin-owner rules. Duplicate, replayed, late, missing, stale, malformed, contradictory, unknown-origin, and unavailable observations remain visible without creating a second domain, financial, notification, or privileged consequence. Candidate-specific gaps do not block the generic provider-neutral contract but continue to block candidate-specific feasibility, recommendation, selection, mapping, implementation, testing, acceptance, enablement, assurance, and launch conclusions.

Provider selection and provider-specific realisation remain separately gated. DOC-16 retains architecture, reliability, recovery, and reconciliation posture; DOC-18 retains data/event/correlation/audit/lineage representation; DOC-19 retains mechanism-neutral security treatment; DOC-20 and DOC-21 retain acceptance and operational evidence; DOC-22 remains owner-permitted execution only; and future Engineering work may map an accepted contract only after the applicable decisions. DOC-17 selects no provider, API, backend, adapter, schema, event, status, credential, language, framework, security mechanism, implementation, assurance, enablement, or launch model.

**Rationale**

A single provider-neutral contract makes the complete external-interaction universe reviewable while preventing candidate facts or transport observations from becoming product/domain truth. Functional-Surface Coverage and the Extension Rule prevent omissions and silent externalisation, while explicit owner handoffs preserve current PayPlus authority and future technical optionality.

**Alternatives Considered**

- A candidate-first contract was rejected because incomplete or provider-specific evidence cannot define generic PayPlus requirements or establish capability/readiness.
- A principles-only placeholder was rejected because it would not provide reviewable requirements, complete functional coverage, uncertainty treatment, acceptance traceability, or replacement/exit obligations.
- Multiple competing provider or profile documents were rejected in favour of one DOC-17 contract with internal provider-neutral interaction profiles and one primary owner.
- Defining provider APIs, backend/adapters, schemas/events/statuses, security mechanisms, or implementation during this decision was rejected because those matters remain with later separately authorized owners and gates.

**Consequences And Handoffs**

DOC-09 retains Payment, payer authorization, Provider Confirmation acceptance, Payment, and Payment Application meaning. DOC-10 retains Settlement, Payout, and reconciliation; DOC-11 case and financial-adjustment consequences; DOC-12 applicable Evidence/document verification; DOC-14 risk; DOC-15 privacy/vendor/retention; DOC-16 architecture; DOC-18 representation; DOC-19 security; DOC-20 acceptance; DOC-21 operations; and DOC-22 owner-permitted execution. AGENTS, the documentation index, glossary, OQ register, roadmap, RTM, and the bounded DOC-09/20/21/22 handoffs are aligned projections, not new source owners.

**Supersedes / Superseded By**

Supersedes active DOC-17 placeholder, future-owner, missing-acceptance, and representation-ownership wording within the exact aligned scope. Historical changelog/decision entries, backups, AI contexts, task snapshots, and prior protected-scope statements remain append-only or non-authoritative provenance and are not rewritten as current authority.

**Remaining Open Items**

- Formal DOC-17 reviewer and approver assignments remain `TBD`.
- Provider selection, commercial terms, provider capability/environment evidence, exact API/file/callback/report/portal/payload contracts, backend/adapters, representation, security mechanisms, professional determinations, implementation, testing, monitoring, acceptance, enablement, assurance, and launch remain separately gated.
- Candidate-specific feasibility and evidence gaps remain unresolved at their applicable gates.
- External authorized AI remains a future Founder decision. Future Backend Capability or Engineering Handoff material remains future Explore input only.

### Not applicable - DOC-18 Business-Recording Boundary Alignment

| Field | Record |
| --- | --- |
| Date | 2026-08-27 |
| Status | Not applicable — post-commit provenance only; no new product or governance decision |
| Primary owner | DOC-18, Engineering / Data; all existing formal domain owners retain their authority |
| Affected documents | The exact 27 paths in substantive commit 4464a82dbccc96116762f3877eae72990d790501 |
| Substantive commit | 4464a82dbccc96116762f3877eae72990d790501 |
| Founder approval | Founder-authorized DOC-18 Stage 14–19 Commit, Record, Push, and canonical-main integration sequence on 2026-08-27 |

**Record**

This record binds the already accepted DOC-18 business-recording and explainability boundary to substantive commit 4464a82dbccc96116762f3877eae72990d790501. It does not add, modify, or approve a product, governance, owner, technical, provider, security, implementation, assurance, enablement, or launch decision.

**Rationale**

The required records-only follow-up preserves accurate post-commit provenance and the exact delivered scope without inventing a new decision. DOC-18 remains limited to business recording and explainability; technical representation remains separately authorized.

**Alternatives Considered**

- Minting a new decision identifier was rejected because the substantive commit implements already accepted DOC-18 alignment and no new product or governance decision was authorized.
- Omitting this record was rejected because the Workflow requires an explicit Not applicable result when a substantive commit delivers accepted work without a new decision record.

**Consequences And Handoffs**

Existing owners retain their scopes: Payment and payer authorization; Payout and reconciliation; Evidence; Risk; Privacy; Security; provider interaction; acceptance; operations; and owner-permitted Admin execution. The 30 future Engineering Specification Explore inputs, 8 compatible items, and 1 provenance-only item remain unchanged and do not authorize technical design.

**Supersedes / Superseded By**

None.

**Remaining Open Items**

- Engineering Specification ownership and technical representation remain future separately authorized Explore work.
- Provider-specific capability and contracts, privacy/access/retention treatment, security mechanisms, Declaration and Category-specific Evidence treatment, Admin mechanics, testing, UAT, operations, implementation, professional assessment, enablement, and launch evidence remain separately gated.

### Not applicable - Engineering Specification Family Integration Record

| Field | Record |
| --- | --- |
| Date | 2026-08-30 |
| Status | Not applicable — post-commit provenance only; no new product or governance decision |
| Primary owner | `DOC-23` Engineering Core; `DOC-24` and `DOC-25` are bounded Engineering Specifications that consume accepted owner inputs |
| Affected documents | The exact nine paths in substantive commit `10dd64508a3c3161eaa1d4494c22c98704f43d90` |
| Substantive commit | `10dd64508a3c3161eaa1d4494c22c98704f43d90` |
| Founder authorization | User-authorized Stage 13, substantive commit, records-only follow-up, and canonical-main push chain on 2026-08-30 |

**Record**

This record binds the already accepted Engineering Specification Family documentation to substantive commit `10dd64508a3c3161eaa1d4494c22c98704f43d90`. It does not add, modify, or approve a product, governance, owner, provider, technical-representation, security-mechanism, implementation, acceptance, enablement, or launch decision.

**Rationale**

The required records-only follow-up preserves the actual substantive commit identity and delivered nine-path scope. `DOC-23` remains the Engineering Core; `DOC-24` and `DOC-25` remain bounded Engineering Specifications, and accepted source owners retain their authority.

**Alternatives Considered**

- Minting a new decision identifier was rejected because the substantive commit implements already accepted Engineering Specification Family work and no new product or governance decision was authorized.
- Omitting this record was rejected because the Documentation Development Workflow requires the immediate decision-log provenance treatment for every substantive documentation commit.

**Consequences And Handoffs**

The registry, routing, index, traceability, and `DOC-18` handoff projections are aligned to the reviewed family. Product, domain, provider, representation, security, acceptance, operations, Admin, and AI build-execution owners remain unchanged; the record selects no provider, API, schema, event taxonomy, security mechanism, implementation, acceptance, enablement, or launch outcome.

**Supersedes / Superseded By**

None.

**Remaining Open Items**

- Provider/API and bank detail, technical representation/schema/event taxonomy, security mechanisms, implementation, testing/acceptance, operations, enablement, launch, and AI build-execution conversion remain separately gated with their applicable owners.

### Not applicable - Historical source-owner correction provenance only — superseded task wording: former `DOC-10, DOC-12, And DOC-14 Technical Allocation Reconciliation`

| Field | Record |
| --- | --- |
| Date | `2026-09-01` |
| Status | Not applicable - post-commit provenance only; no new product, governance, owner, or technical decision |
| Primary owner | `DOC-10` Payments / Finance; `DOC-12` Product / Risk; `DOC-14` Risk / Compliance |
| Affected documents | The exact three paths in substantive commit `f33e3cf88e57bb22c3269d50a9fdc34258b12049` |
| Substantive commit | `f33e3cf88e57bb22c3269d50a9fdc34258b12049` |
| Founder authorization | User-authorized Stage 12, Stage 13, substantive commit, records-only follow-up, branch push, and canonical-main integration chain on `2026-09-01` |

**Record**

This record binds the already accepted `DOC-10`, `DOC-12`, and `DOC-14` technical-allocation corrections to substantive commit `f33e3cf88e57bb22c3269d50a9fdc34258b12049`. It does not add, modify, or approve a product, governance, owner, technical-representation, provider, security-mechanism, implementation, acceptance, enablement, or launch decision.

**Rationale**

The records-only follow-up preserves the exact delivered source identities and commit provenance while retaining each formal source owner's meaning. `DOC-18` remains limited to its reviewed business-recording and explainability contract; exact technical representation remains separately authorized without a selected owner.

**Alternatives Considered**

- Minting a new decision identifier was rejected because the substantive commit publishes already accepted source-owner boundary corrections and introduces no new product, governance, owner, or technical decision.
- Omitting the record was rejected because the Documentation Development Workflow requires explicit decision-log treatment for every substantive documentation commit.

**Consequences And Handoffs**

`DOC-10` retains Settlement, Payout, Finance, and reconciliation ownership; `DOC-12` retains Evidence, OCR, validation, matching, and duplicate policy; and `DOC-14` retains AML, anti-cashout, fraud, risk, and control meaning. Existing `DOC-09` and `DOC-13` technical-allocation clauses remain protected future Explore inputs. No technical owner, `DOC-26`, shared Engineering Specification, schema, data model, event taxonomy, reason-code model, API, provider, algorithm, persistence, security mechanism, implementation, acceptance, enablement, or launch outcome is selected.

**Supersedes / Superseded By**

None.

**Remaining Open Items**

- Existing `DOC-09` and `DOC-13` technical-allocation clauses require their own future owner-led Explore before any Proposal or edit.
- Exact technical representation and all provider, mechanism, implementation, acceptance, enablement, and launch detail remain separately gated with their applicable owners.

### Not applicable - Historical source-owner correction provenance only — superseded task wording: former `DOC-09 Technical Allocation Reconciliation`

| Field | Record |
| --- | --- |
| Date | `2026-09-01` |
| Status | Not applicable - post-commit provenance only; no new product, governance, owner, or technical decision |
| Primary owner | `DOC-09` Payments / Product |
| Affected documents | `docs/02-payment-domain/doc-09-payment-domain-architecture.md` |
| Substantive commit | `c11fa2e3a4807b1c601fc20d1052ff84bcf48263` |
| Founder authorization | User-authorized Stage 9 review, Stage 10 Manifest, conditional Stage 11 Alignment, Stage 12 validation, Stage 13 integration, substantive commit, records-only follow-up, branch push, and canonical-main integration chain on `2026-09-01` |

**Record**

This record binds the already accepted `DOC-09` technical-allocation correction to substantive commit `c11fa2e3a4807b1c601fc20d1052ff84bcf48263`. It does not add, modify, or approve a product, governance, owner, technical-representation, provider, security-mechanism, implementation, acceptance, enablement, or launch decision.

**Rationale**

The records-only follow-up preserves the exact delivered DOC-09 identity and commit provenance while retaining Payment, replay, Payment Application, G1, Evidence/Rent, Payout, external-observation, risk, privacy, security, and formal owner boundaries. Exact technical representation remains separately authorized without a selected recipient.

**Alternatives Considered**

- Minting a new decision identifier was rejected because the substantive commit publishes an already accepted source-owner boundary correction and introduces no new product, governance, owner, or technical decision.
- Omitting the record was rejected because the Documentation Development Workflow requires explicit decision-log treatment for every substantive documentation commit.

**Consequences And Handoffs**

`DOC-09` retains payer authorization, Funding Leg, immutable Payment, replay, Payment Application, G1 consumption, and financial non-rewrite meaning. Existing downstream owner contracts remain unchanged. The Stage 10 Manifest required no alignment edit; protected `DOC-13` and broader pre-existing technical-representation allocations remain future owner-specific Explore inputs rather than being silently treated as aligned.

**Supersedes / Superseded By**

None.

**Remaining Open Items**

- Protected `DOC-13` and broader pre-existing technical-representation allocations require their own owner-led Explore and Proposal authority before any correction.
- Exact schema, event/state model, persistence, correlation/idempotency mechanism, API, provider, algorithm, implementation, acceptance, operations, enablement, and launch detail remain separately gated without a selected technical owner.

### Not applicable - Historical source-owner correction provenance only — superseded task wording: former `DOC-13 Technical Allocation Reconciliation`

| Field | Record |
| --- | --- |
| Date | `2026-09-01` |
| Status | Not applicable - post-commit provenance only; no new product, governance, owner, or technical decision |
| Primary owner | `DOC-13` Growth / Product |
| Affected documents | `docs/01-product/doc-06b-navigation-ia-route-taxonomy.md`; `docs/01-product/doc-08-notification-receipt-communication-spec.md`; `docs/04-growth-ecosystem/doc-13-promotion-engine-coupon-voucher-referral-membership-spec.md` |
| Substantive commit | `c8b6a8d55039e6bfe9a8773e7253db073753cf13` |
| Founder authorization | User-authorized Stage 10 Manifest, conditional Stage 11 Alignment, Stage 12 validation, Stage 13 integration, substantive commit, records-only follow-up, non-force branch push, and fast-forward canonical-main integration chain on `2026-09-01` |

**Record**

This record binds the already accepted DOC-13 technical-allocation correction and its two exact downstream owner-boundary alignments to substantive commit `c8b6a8d55039e6bfe9a8773e7253db073753cf13`. It does not add, modify, or approve a product, governance, owner, technical-representation, provider, security-mechanism, implementation, acceptance, enablement, or launch decision.

**Rationale**

The records-only follow-up preserves the exact delivered DOC-13, DOC-06B, and DOC-08 identities and commit provenance while retaining DOC-13 promotion/commercial truth, DOC-06B route presentation, DOC-08 notification policy, DOC-22 owner-permitted execution, and DOC-18's reviewed business-recording boundary. Exact technical representation remains separately authorized without a selected recipient.

**Alternatives Considered**

- Minting a new decision identifier was rejected because the substantive commit publishes an already accepted source-owner boundary correction and introduces no new product, governance, owner, or technical decision.
- Omitting the two downstream alignment clauses was rejected because their active schema/event allocations would have contradicted the reviewed DOC-13/DOC-18 owner boundary.
- Omitting this record was rejected because the Documentation Development Workflow requires explicit decision-log treatment for every substantive documentation commit.

**Consequences And Handoffs**

DOC-13 retains campaign, Offer, eligibility, qualification, entitlement, benefit, quote, reservation, budget, quota, stacking, funding, reversal, fulfilment, referral, membership, reward, and promotion-commercial meaning. DOC-06B retains route and presentation ownership; DOC-08 retains notification identity, eligibility, recipient, channel, template, preference, delivery, and retry ownership; DOC-18 retains business-recording, explainability, history, lineage, audit-meaning, reporting-obligation, and owner-handoff obligations only. No technical owner, shared specification, schema, event taxonomy, API, provider, persistence, model representation, security mechanism, implementation, acceptance, enablement, or launch outcome is selected.

**Supersedes / Superseded By**

No decision record is superseded. The substantive commit replaces only the active legacy technical-allocation wording in the three affected documents; append-only historical records remain provenance.

**Remaining Open Items**

- Provider/API/file/webhook capability, exact technical representation, schema, event/state taxonomy, identifiers, persistence, analytics/model representation, security mechanisms, implementation, acceptance, operations, enablement, and launch remain separately gated with their applicable owners.
- Broader pre-existing technical-allocation wording outside the DOC-13 promotion, notification, and route-handoff boundary remains future owner-specific Explore input and was not widened into this change.

### `DEC-2026-050` - PP-MVP-20261112-R1 Canonical UX Incorporation And Bounded Consumer Alignment

| Field | Record |
| --- | --- |
| Date | `2026-11-13` |
| Status | Accepted |
| Primary owner | [DOC-05](../01-product/doc-05-master-prd-feature-requirement-index.md), [DOC-06B](../01-product/doc-06b-navigation-ia-route-taxonomy.md), [DOC-06C](../01-product/doc-06c-bills-rent-tenancy-ux-module.md), [DOC-08](../01-product/doc-08-notification-receipt-communication-spec.md), and [DOC-15](../05-risk-compliance-privacy/doc-15-privacy-data-protection-record-retention-spec.md), each for its existing owned concern |
| Affected documents | The exact 26 existing substantive files listed below |
| Substantive commit | `49782861fa0fd8a7e4b6efee5c17c497439b95ca` |
| Founder approval | Founder-authorized R1 owner incorporation, the exact DOC-01 Section 11 / glossary Notification Inbox and Fast Login selector addendum, and the controlled substantive/records/non-force publication chain on 2026-11-13; existing Docs Manager approval messages 01a1cffe-559c-79b2-9ba8-e820cef9602f, 01a1d253-bc23-7d60-a10c-6497cf93914b and 01a1d2a8-1edc-72a0-983c-cfb95892fc69. |

**Decision**

Publish the already-adopted `PP-MVP-20261112-R1` UX decisions through their existing formal owners and bounded actual consumers under the existing Payplus UIUX Refinement Roadmap. This is material canonical incorporation, not a Not-applicable provenance record. The exact selector addendum permits only the contrary DOC-01 Section 11 post-Result summary, existing glossary Notification Inbox/Fast Login definitions and necessary same-file maintenance beyond the original conditional consumers. It changes no accepted R1 decision or source owner.

**Rationale**

One current owner-backed meaning is required across definitions, summaries, caller transitions, diagrams, traceability and acceptance. Fixed adopted Design/associated Make evidence is task-scoped intake; fixtures, WIP, counts and synthetic behavior do not become financial/security/provider policy or runtime assurance. The nine reviewed sources remained byte-fixed during integration; the detected protected summary/term conflicts were returned for explicit exact-scope Founder authority rather than silently widened.

**Alternatives Considered**

- Leaving the superseded current clauses beside R1 or adding a dated appendix was rejected because it leaves opposing operational definitions.
- Reopening settled UX, changing the reviewed nine sources in Align, or broadly refreshing glossary/Archive/backend design was excluded by the accepted task and exact addendum.
- Globally retiring Rent reminder IDs because Bill preferences became inline was rejected; the same IDs retain their separately permitted Rent consumers.
- Treating optional Save/Skip as general history/list authority, using route existence to create an unadopted Me entry, or deriving metric/reference/arrival/native behavior from fixtures was rejected by the accepted owner contracts.

**Consequences And Handoffs**

DOC-05 retains actual Save/product-policy meaning; DOC-06B/06C retain route/source/reminder UX; DOC-08 retains communication/artifact/effect contracts; DOC-15 retains account/privacy/masking/access/retention. DOC-09/10/11/12/13/14 retain their financial, Evidence, promotion and risk domains; DOC-18 retains business recording/explainability only; representation, provider/security mechanisms and operating evidence remain separately authorized. No permanent destination, domain aggregate, event/status taxonomy, fee/metric formula or implementation mechanism was created. Formal statuses remain Founder Working Baseline, not Approved or launch/coding authority.

The complete Specialist/closure/WDR evidence and fresh independent Stage 9 pass bound the unchanged nine-source snapshot. The exact consumer alignment passed the existing integrated validation/pre-commit gate; this records-only follow-up binds the actual substantive commit without a recursive self-record. Canonical remote publication/convergence is verified by the publication execution result, not presumed from this entry. Manager owns the subsequent baseline handback and authorized roadmap-entry handling; this record performs neither roadmap design nor implementation.

**Supersedes / Superseded By**

Only the named contrary current R1 auth/checklist, central-Bill, unknown-Save/result-access, Inbox Archive, Me/caller and presentation meanings are replaced by their delivered formal owners. Existing historical decision/changelog prose and unrelated legacy terms remain append-only provenance; this entry does not broadly revoke prior records or change global source hierarchy.

**Affected Files**

- [docs/00-foundation/doc-01-project-charter-product-positioning.md](../00-foundation/doc-01-project-charter-product-positioning.md)
- [docs/01-product/doc-05-master-prd-feature-requirement-index.md](../01-product/doc-05-master-prd-feature-requirement-index.md)
- [docs/01-product/doc-06-user-journey-ux-flow-service-blueprint.md](../01-product/doc-06-user-journey-ux-flow-service-blueprint.md)
- [docs/01-product/doc-06a-core-user-journeys-service-blueprint.md](../01-product/doc-06a-core-user-journeys-service-blueprint.md)
- [docs/01-product/doc-06b-navigation-ia-route-taxonomy.md](../01-product/doc-06b-navigation-ia-route-taxonomy.md)
- [docs/01-product/doc-06c-bills-rent-tenancy-ux-module.md](../01-product/doc-06c-bills-rent-tenancy-ux-module.md)
- [docs/01-product/doc-06d-ux-requirements-acceptance-test-matrix.md](../01-product/doc-06d-ux-requirements-acceptance-test-matrix.md)
- [docs/01-product/doc-07-content-disclosure-user-authorization-spec.md](../01-product/doc-07-content-disclosure-user-authorization-spec.md)
- [docs/01-product/doc-08-notification-receipt-communication-spec.md](../01-product/doc-08-notification-receipt-communication-spec.md)
- [docs/05-risk-compliance-privacy/doc-15-privacy-data-protection-record-retention-spec.md](../05-risk-compliance-privacy/doc-15-privacy-data-protection-record-retention-spec.md)
- [docs/diagrams/routes/payplus-account-activation-route-map.md](../diagrams/routes/payplus-account-activation-route-map.md)
- [docs/diagrams/routes/payplus-activity-receipts-route-map.md](../diagrams/routes/payplus-activity-receipts-route-map.md)
- [docs/diagrams/routes/payplus-authentication-route-map.md](../diagrams/routes/payplus-authentication-route-map.md)
- [docs/diagrams/routes/payplus-bills-route-map.md](../diagrams/routes/payplus-bills-route-map.md)
- [docs/diagrams/routes/payplus-home-route-map.md](../diagrams/routes/payplus-home-route-map.md)
- [docs/diagrams/routes/payplus-instructions-route-map.md](../diagrams/routes/payplus-instructions-route-map.md)
- [docs/diagrams/routes/payplus-me-route-map.md](../diagrams/routes/payplus-me-route-map.md)
- [docs/diagrams/routes/payplus-notification-route-map.md](../diagrams/routes/payplus-notification-route-map.md)
- [docs/diagrams/routes/payplus-offers-rewards-referral-route-map.md](../diagrams/routes/payplus-offers-rewards-referral-route-map.md)
- [docs/diagrams/routes/payplus-payment-checkout-route-map.md](../diagrams/routes/payplus-payment-checkout-route-map.md)
- [docs/diagrams/routes/payplus-payment-profile-route-map.md](../diagrams/routes/payplus-payment-profile-route-map.md)
- [docs/glossary/glossary.md](../glossary/glossary.md)
- [docs/traceability/open-questions-register.md](../traceability/open-questions-register.md)
- [docs/traceability/requirements-traceability-matrix.md](../traceability/requirements-traceability-matrix.md)
- [docs/traceability/route-register.md](../traceability/route-register.md)
- [docs/traceability/status-display-reference-matrix.md](../traceability/status-display-reference-matrix.md)

**Remaining Open Items**

- R03: production paid/date/refund/fee/time/category/label Statistics inputs remain with financial/data/privacy owners.
- R04: public-artifact reference/date/access and native Save/WhatsApp capability remain owner-backed enablement inputs; no arrival/reference or native success is invented.
- R05: authoritative period/payment inputs, delivery/time/channel, extraction and future persistence/correlation remain owned; the material-Edit/C1 prototype gap is separate from reminder-only preferences.
- R06: Archive/growth Make/native parity gaps remain implementation limits, not policy deletion. R01's bounded manual-code window is resolved; R02 retains the configurable seven-calendar-day default.
- Provider, representation, security mechanisms, implementation, UAT/operations, professional assessment, enablement and launch evidence remain separately gated. Separate November 13 C1/Admin/Payout/CS/no-bank-feed discussions are excluded; this record does not resume roadmap work or authorize coding.


### `DEC-2026-051` - Current CardMore Product Naming And Compatibility

| Field | Record |
| --- | --- |
| Date | `2026-11-16` |
| Status | Accepted |
| Primary owner | [DOC-01](../00-foundation/doc-01-project-charter-product-positioning.md) for product identity |
| Affected documents | The 67 substantive files listed in the [changelog](../changelog/changelog.md); current title references use DOC-00 metadata governance. |
| Substantive commit | `91bbabe5372120524b5a95cd9fb6ae7435ccc7f8` |
| Founder approval | Founder approved current CardMore adoption within A+B+C, the necessary existing Archive map/index alignment, and the publication chain on 2026-11-16. |

**Decision**

Adopt CardMore as the current product name in DOC-01 and accepted current human-facing consumers, UI labels and the nine approved framework-title prefixes. The formal DOC-01 title remains Product Overview & Positioning. Preserve existing technical identifiers, filenames, paths, link destinations, task and branch identities, append-only history and historical naming; retain old generated heading anchors.

**Rationale And Alternatives**

A single current owner-backed identity avoids conflicting current product names. A global rename of identifiers, paths or historical records was excluded because it would break compatibility and rewrite provenance. The earlier PayPlus/Pay+ names remain historical or technical where applicable, not a second current product brand.

**Consequences And Handoffs**

The bounded Archive/Statement and current title-reference alignments consume existing DOC-05/06B/06C/08 and DOC-00 owners; the separately authorized map/index correction projects those owners without establishing archived-document entry or Restore/version policy. DOC-18 retains current business recording and its separately gated future representation responsibilities. No new route, policy, product boundary, approval status or implementation authority is created.

**Supersedes / Superseded By**

None at the decision-ID level. Current branding replaces prior current branding; historical decision names and provenance remain unchanged.

**Remaining Open Items**

Section 5 Payment Instruction retirement, C1/Admin gates, Payout approval, CS and bank-feed policy remain deferred with their existing owners. The sealed handoff and Figma/prototype were not changed.

### `DEC-2026-052` - Bounded Engineering Principles And Verification Evidence

| Field | Record |
| --- | --- |
| Date | `2026-11-16` |
| Status | Accepted |
| Primary owner | [DOC-16](../06-engineering/doc-16-technical-architecture-spec.md) for architecture principles; [DOC-20](../08-qa-release-operations/doc-20-testing-uat-golive-checklist.md) for acceptance evidence |
| Affected documents | DOC-16 and DOC-20; the complete 67-file substantive scope is listed in the [changelog](../changelog/changelog.md). |
| Substantive commit | `91bbabe5372120524b5a95cd9fb6ae7435ccc7f8` |
| Founder approval | Founder approved the bounded A+B+C documentation changes and publication chain on 2026-11-16. |

**Decision**

DOC-16 records inspectable module/public-contract boundaries, allowed dependency direction, reusable and testable conventions with reasoned tested exceptions, persistent versioned code-repository Coding Standard, Pattern Library and Agent Rules responsibilities, explicit safely diagnosable material effects/errors, and evolution that preserves owner-required record/history/query/Admin capability and financial effects. DOC-20 requires truthful whole-change and applicable-branch evidence, distinct evidenced/failed/unverified/genuine-not-applicable outcomes, reproducible context and non-interchangeability of UI/build/mock/HTTP results with required backend/file/external evidence.

**Rationale And Alternatives**

These principles make architecture boundaries and evidence reproducible without selecting an implementation. Creating a new formal engineering manual or mandating three separate files was excluded; code-repository guidance remains subordinate to existing formal owners. No stack, provider, schema, security mechanism, CI tool or new approval gate is chosen.

**Consequences And Handoffs**

DOC-18 retains business-recording, explainability, history and its assigned separately authorized future representation responsibilities; DOC-19 retains security controls. DOC-21/22 and applicable domain owners retain operations and permitted Admin execution. Existing formal statuses and Founder material-risk decisions remain unchanged.

The initial Lead classification of REF-A1-003 was not recorded before Manager coordination. The later current Lead assessment, fresh affected Specialist closures and independent whole-Draft and Primary reviews resolved current bounded completeness but do not certify the earlier sequence or establish a new procedure precedent.

**Supersedes / Superseded By**

None. These principles extend the existing owner baselines without superseding an earlier decision ID.

**Remaining Open Items**

Provider contracts, exact data/event representation, security mechanisms, implementation, operational evidence, acceptance, UAT and launch remain separately authorized. Section 5 product and operating choices remain deferred. No runtime, PCI, compliance or production-readiness claim is made.

### `DEC-2026-053` - Deliberate Payment Instruction Retirement And Retained Checkout

| Field | Record |
| --- | --- |
| Date | `2026-11-16` |
| Status | Accepted |
| Primary owner | [DOC-09 — Payment Domain Architecture](../02-payment-domain/doc-09-payment-domain-architecture.md) for domain meaning; [DOC-06B](../01-product/doc-06b-navigation-ia-route-taxonomy.md) for retained route behavior |
| Affected documents | DOC-01–11 including DOC-06A–D, DOC-13/14/15/18/20/21/22 and affected references/maps/AGENTS; the actual 37-file delivery is listed in the [changelog](../changelog/changelog.md). |
| Substantive commit | `d092fc3b773076bd3ef103469bc8965f6723f4e6` |
| Founder approval | Founder confirmed the five-topic bounded correction scope and execution, then approved publication of the verified 37-file result, required records follow-up and non-force publication/main pushes on 2026-11-16; stop on divergence and preserve handoff/Figma. |

**Decision**

Retire deliberate user-created pay-later Payment Instruction creation, update, cancellation, date/target edits, Instruction-origin source-add draft return, dedicated Pay Now caller/notifications and feature-specific promotion reservation, risk, reporting and acceptance requirements. Retain `INSTRUCTIONS-ROOT` and `INSTRUCTIONS-DETAIL` for existing incomplete Checkout continuation only. Preserve the common Bill/Rent resolver, global zero/one/many handling, exact existing Checkout identity, 30-day Continue/Close/Expiry, current revalidation and fresh authorization for each Provider Submission. Locked Target/Allocations, funding versions, reservations, confirmed Payments/Applications and late-confirmation treatment remain authoritative.

**Rationale**

The accepted retirement must remove active contradictory feature requirements without erasing the independently retained Checkout capability or financial history.

**Alternatives Considered**

This publication implements the direct Founder instruction; no new Proposal comparison is reconstructed. Wholesale retirement/renaming of the mixed Instructions route IDs, replacement objects/routes and conversion of incomplete Checkout into a pay-later arrangement were explicitly excluded.

**Consequences And Handoffs**

DOC-07/08 retire the dedicated communication caller while preserving general Detail-first/current-action safeguards. DOC-13 retains unrelated campaign/entitlement truth; DOC-15/18 retain conditional historical preservation. Ordinary Bill/Rent reminders remain separate. No production Instruction-data absence, migration, adapter or historical-reader authority is inferred. Existing document statuses and ownership remain unchanged.

**Supersedes / Superseded By**

Supersedes only the deliberate Instruction-specific caller/notification requirements recorded in DEC-2026-036 and the replaced current source clauses. Retained common resolver, current checks and general Notification Detail safeguards survive; DEC-2026-037 communication architecture is unchanged. Earlier entries remain historical and are not rewritten or globally retired.

**Remaining Open Items**

Exact retained expression, technical and operating evidence remain owner-backed. Any actual legacy Instruction data/access/retention/migration issue requires separate scope; existence or absence is not established here. Sealed handoff/Figma/prototype were not refreshed.

### `DEC-2026-054` - Category C1 Values, Zero Disablement And Save/Pay Comparison

| Field | Record |
| --- | --- |
| Date | `2026-11-16` |
| Status | Accepted |
| Primary owner | [DOC-05 — Master PRD & Feature Requirement Index](../01-product/doc-05-master-prd-feature-requirement-index.md) for the sole policy/value table; DOC-14 for risk meaning and DOC-12 for Category binding |
| Affected documents | DOC-05/06C/06D/07/09/12/14/18/20/22 and affected status, OQ, traceability and route-map consumers; see the [changelog](../changelog/changelog.md) for actual paths. |
| Substantive commit | `d092fc3b773076bd3ef103469bc8965f6723f4e6` |
| Founder approval | Founder confirmed the five-topic bounded correction scope and execution, then approved publication of the verified 37-file result, required records follow-up and non-force publication/main pushes on 2026-11-16; stop on divergence and preserve handoff/Figma. |

**Decision**

The unchanged twelve accepted Bill Categories each start with C1 HKD5,000 in the sole DOC-05 Section 7.2 table. C1 is backend-configurable, not hard-coded. A configured 0 disables only that Category C1 check: it is not a zero cap and does not disable the Category, G1/G2 or any other applicable gate. Save compares source Bill Amount against enabled C1; an amount above enabled C1 blocks Save, while equality stays within it. Pay compares selected obligation-funded principal, including an allowed prepayment-period aggregate, not fees, total card charge or individual Funding Legs. Rent remains separate.

**Rationale**

One owned table and explicit comparison bases prevent inconsistent thresholds, zero-as-cap interpretation and split-card or fee-based distortion of the accepted rule.

**Alternatives Considered**

No new value comparison round is reconstructed. Hard-coding the initial values, applying zero as a maximum or treating C1 disablement as waiver of other gates were excluded by the accepted instruction. Alternative ranges, precision/FX treatment, dynamic formulas and Admin grades were not selected.

**Consequences And Handoffs**

DOC-09 consumes current approved configuration; DOC-22 executes approved configuration only, without policy authority. DOC-18 preserves actor/time, old/new values, version and then-effective evaluation basis without rewriting old evaluations or financial history. DOC-06D/DOC-20 and RTM carry future boundary/regression evidence, not executed tests.

**Supersedes / Superseded By**

No decision-ID-level supersession. Resolves the initial-value/configurability/zero-meaning portion of the earlier deferred C1 scope recorded in DEC-2026-051/052 and narrows the corresponding current OQs; their unrelated branding/engineering decisions remain unchanged.

**2026-11-25 partial-supersession note:** [DEC-2026-071](#dec-2026-071---bill-addsave-and-pay-time-limit-evaluation), implemented by `88567b013a4e645c692a37d610ac416dd545c8f9`, supersedes only this record's old Save-admission comparator/restriction. The original accepted rule and then-effective rejection history remain preserved. Category names, initial C1 values, configurability, zero-disable meaning and Pay comparison are not globally superseded.

**Remaining Open Items**

Permitted adjustments, operating change mechanics, precision/FX, representation and actual configuration/acceptance/enablement evidence remain owner-defined. Official Evidence lists and other independent gates remain open where their owners require them.

### `DEC-2026-055` - Payout Evidence Release And Transaction Approval Boundaries

| Field | Record |
| --- | --- |
| Date | `2026-11-16` |
| Status | Accepted |
| Primary owner | [DOC-10 — Payout & Reconciliation](../02-payment-domain/doc-10-payout-reconciliation.md) for Payout/Evidence-hold release; [DOC-14](../05-risk-compliance-privacy/doc-14-aml-anti-cashout-fraud-dynamic-auth-risk-control-spec.md) for risk/approval policy; DOC-12 retains Evidence truth |
| Affected documents | DOC-05/06A/06C/06D/07/09/10/12/14/18/20/21/22 and affected OQ/status/RTM/map consumers; actual paths are listed in the [changelog](../changelog/changelog.md). |
| Substantive commit | `d092fc3b773076bd3ef103469bc8965f6723f4e6` |
| Founder approval | Founder confirmed the five-topic bounded correction scope and execution, then approved publication of the verified 37-file result, required records follow-up and non-force publication/main pushes on 2026-11-16; stop on divergence and preserve handoff/Figma. |

**Decision**

Normal eligible Payout has no generic manual/dual approval. If Evidence acceptance was the only blocker, actual acceptance plus passage of every other applicable gate permits normal readiness/release without another Payout approval. DOC-10 separately permits an authorized manual exception while Evidence remains not acceptable: preserve reason, supporting Evidence, authority, actor/approver identities, time, scope and history; release only the specified Evidence hold. It does not mark Evidence accepted, remove another hold, bypass Payer authorization/destination snapshot/duplicate controls or imply submission, success or arrival.

**Rationale**

Ordinary release, Evidence assessment, authorized exception and actual financial outcomes must remain separate. Human execution must not become policy-definition authority.

**Alternatives Considered**

No new Proposal alternatives are invented. Universal approval for every normal Payout, treating an exception as Evidence acceptance and using it to bypass another gate were excluded. Exact Admin grades, permissions, workflow and exception mechanisms were not selected.

**Consequences And Handoffs**

Rent retains accepted attached Evidence before Payment. Tier 3 requires accepted qualifying Evidence and per-transaction authorized human approval before executable Payment/Submission; AI preliminary assessment is neither acceptance nor human approval and creates no permanent whitelist. The applicable designated Product/Risk/Compliance/Security owner defines Tier 3 approval; Payments retains its separately owned Payment/Payout concerns. Authorized Ops/Admin may execute permitted transaction/human approval without policy authority. Designated funds exceptions require two different natural persons with Operations and Accounting capabilities; qualified Admin participation is authorization-bound and one person cannot provide both approvals by switching roles or self-approve.

**Supersedes / Superseded By**

No wholesale decision-ID supersession. Replaces the affected current release/approval ambiguity and resolves that part of the earlier DEC-2026-051/052 deferral. Historical entries and unrelated control requirements remain intact.

**Remaining Open Items**

OQ-10-015 financial/Refund/fee/liquidity/support enablement remains unresolved. Operating assignments, segregation implementation and approval evidence remain owner inputs. A complete exception-business-case list was not required for this correction; no new enumeration gate is imposed.

### `DEC-2026-056` - Case Accountability And Fee Responsibility Records

| Field | Record |
| --- | --- |
| Date | `2026-11-16` |
| Status | Accepted |
| Primary owner | [DOC-11 — Refund, Cancellation & Chargeback](../02-payment-domain/doc-11-refund-cancellation-chargeback.md) for case/fee meaning; [DOC-21 — Monitoring, Incident Response & Operational SOPs](../08-qa-release-operations/doc-21-monitoring-incident-response-operational-sops.md) for support accountability |
| Affected documents | DOC-07/11/18/20/21/22, DOC-06D and affected status/OQ/RTM consumers; actual paths are listed in the [changelog](../changelog/changelog.md). |
| Substantive commit | `d092fc3b773076bd3ef103469bc8965f6723f4e6` |
| Founder approval | Founder confirmed the five-topic bounded correction scope and execution, then approved publication of the verified 37-file result, required records follow-up and non-force publication/main pushes on 2026-11-16; stop on divergence and preserve handoff/Figma. |

**Decision**

Internal handling has no automatic case-resolution or Refund-completion deadline. Preserve who acted, when, why, responsible owner and follow-up rather than closing a case or refunding merely because time elapsed. Fee-applicability selection, amount/currency, CardMore/user responsibility and actor/time/reason are business records only: they are not an actual charge, Refund execution/confirmation or bank/partner result.

**Rationale**

Accountable support history and fee-responsibility facts must remain explainable without fabricating case closure or a financial consequence.

**Alternatives Considered**

No new option-selection round is reconstructed. Automatic internal completion and equating responsibility records with money movement were excluded. No fee rate, refundability, pro-rata, allocation or liquidity model was chosen.

**Consequences And Handoffs**

Actual partner, card-network, legal and chargeback deadlines remain applicable; OQ-14-006 remains the separate risk-review SLA/escalation question. DOC-18 owns business recording and historical explainability, not schema/event implementation. DOC-22 performs only specifically owner-permitted execution. Confirmed financial, case and audit history are not rewritten.

**Supersedes / Superseded By**

No decision-ID-level supersession. Resolves only the accepted CS/fee-record portion of the earlier DEC-2026-051/052 deferral and narrows current support questions; existing actual financial obligations remain owned and open.

**Remaining Open Items**

OQ-10-015 and actual fee/Refund/liquidity/partner treatment remain open. Detailed support arrangements, external obligations, technical representation, operating evidence and professional assessment are not supplied by this record.

### `DEC-2026-057` - MVP Bank Evidence Without Mandatory Automatic Feed

| Field | Record |
| --- | --- |
| Date | `2026-11-16` |
| Status | Accepted |
| Primary owner | [DOC-10 — Payout & Reconciliation](../02-payment-domain/doc-10-payout-reconciliation.md) |
| Affected documents | DOC-10/18/20/21/22 and affected OQ/RTM consumers; actual paths are listed in the [changelog](../changelog/changelog.md). |
| Substantive commit | `d092fc3b773076bd3ef103469bc8965f6723f4e6` |
| Founder approval | Founder confirmed the five-topic bounded correction scope and execution, then approved publication of the verified 37-file result, required records follow-up and non-force publication/main pushes on 2026-11-16; stop on divergence and preserve handoff/Figma. |

**Decision**

MVP does not require an automatic bank feed. Retain owner-permitted portal/file/manual-upload evidence routes that provide actual bank/partner evidence, individual item outcomes and reconciliation. Missing, ambiguous or unknown results are neither confirmed failure nor success and do not authorize blind resend. An operator selection cannot manufacture bank success.

**Rationale**

Operational evidence can be manual without becoming weaker financial truth or making unselected automation a prerequisite.

**Alternatives Considered**

The accepted direction removes mandatory automatic-feed dependence; it does not reject future automation or select a bank/API/file format/matching algorithm. No new provider or mechanism comparison was performed.

**Consequences And Handoffs**

DOC-17 retains external-interaction/provider-specific ownership; observations and uploads do not independently become authoritative Payout truth. DOC-18 preserves business lineage and uncertainty, DOC-21 owner routing and DOC-22 only permitted execution. Destination, duplicate, settlement, reconciliation, security and other owner gates remain.

**Supersedes / Superseded By**

No decision-ID-level supersession. Resolves the mandatory-feed-assumption portion of the earlier DEC-2026-051/052 deferral while preserving historical entries and future provider/automation options.

**Remaining Open Items**

Operating bank/provider, formats/API, matching, cutoff/calendar, accounting and actual operating/acceptance evidence remain owner-defined. No implementation, operating-effectiveness or launch-readiness claim follows.

### `DEC-2026-058` - Adopted Entrance Splash And Start Restoration

| Field | Record |
| --- | --- |
| Date | `2026-11-18` |
| Status | Accepted |
| Primary owner | [DOC-06B — Navigation, IA & Route Taxonomy](../01-product/doc-06b-navigation-ia-route-taxonomy.md), Section 5.0.1 and existing authentication entry |
| Affected documents | [DOC-06A](../01-product/doc-06a-core-user-journeys-service-blueprint.md), [DOC-06D — UX Requirements, Acceptance Criteria & Test Matrix](../01-product/doc-06d-ux-requirements-acceptance-test-matrix.md), [DOC-13 — Promotion Engine, Coupon, Voucher, Referral & Membership Specification](../04-growth-ecosystem/doc-13-promotion-engine-coupon-voucher-referral-membership-spec.md), glossary, route/requirements/OQ registers and app/authentication maps; all ten actual paths are listed in the [changelog](../changelog/changelog.md). |
| Substantive commit | `7d602f62def440ed158cd0549a193b8d4391abbd` |
| Founder approval | Founder requested correction of the adopted Splash/canonical/handoff discrepancy on 2026-11-17 and explicitly authorized the verified ten-file substantive commit, required records follow-up and safe non-force publication-branch/main pushes on 2026-11-18, with divergence stop and handoff/Figma protection. |
| Publication approval reference | Founder chat `019fc168-240e-7111-a014-87dd83e4a7ce`, turn `01a1edd6-1df5-7330-961f-c1014124bc06`, user message `01a1edd6-1efd-7833-984f-eae9a2b7915d`. |

**Decision**

Restore the already-adopted `ENTRANCE-ROOT` Splash and Start contract through its canonical owner. Public/ineligible Start opens the existing bottom-up Login/Create sheet. Only a current valid remembered signed-in session with configured Login PIN and owner-required verification uses Start directly to existing PIN, without chooser/interstitial; ordinary secure approved-session handling remains. Start works throughout the adopted one-pass three-second R8.4 artwork and final hold. Preserve language, anonymous-safe Support/Terms, dismissal to the same host, actual-caller returns and existing locked Back, Another Account, logout and protected-return controls.

The presentation grants no account, identifier reservation, session authority, entitlement or payment effect. Existing OTP/provider login, mandatory matching registration PIN before Terms/confirmed creation, purpose-bound proofs, uniqueness, unknown-result reconciliation and Recovery boundaries remain. No universal launch PIN/App Lock requirement, new lifetime, factor, recovery mechanism, permission, status, event, schema or financial policy is adopted.

Remove the obsolete current Splash Carousel/detail/placement-management build binding, not the independently retained promotion/Feature capability. Preserve source truth, existing component/detail identities and Defined baseline, configuration/history, timing/action and suspension/republication controls. No global retirement, replacement caller or relocation is selected.

**Rationale**

The October 27 PPUI Splash adoption and November 6 session/R8.4 adoption preceded the fixed R1 intake. Historical K02/canonical write scope omitted Section 5.0.1, leaving the prior Carousel definition intact in canonical incorporation; later handoff fidelity correction propagated it. The existing pinned Design already contained Splash. The required repair is faithful owner-first expression and dependent alignment, not a new design or a prototype overriding the source hierarchy.

**Alternatives Considered**

This executes existing adopted meaning and the current direct correction; no new Proposal comparison or rejected design round is reconstructed. Retaining the contradictory current Carousel binding or correcting only a derivative would leave the accepted flow inconsistent. Globally retiring/relocating public promotions, inventing another entry, repinning the whole Design or selecting new authentication/recovery policy falls outside this restoration and was not implemented.

**Consequences And Handoffs**

DOC-06B remains route/entry owner; DOC-06D owns acceptance, DOC-13 independent promotion truth and DOC-06A the journey projection. Glossary, route inventory, requirements/OQ mapping and the two hierarchical maps consume that meaning without creating another owner. DOC-07/15/19 retain communication, privacy and mechanism-neutral security responsibilities. Status/owner/reviewer/approver fields and prior history remain unchanged.

Independent Specialist, whole-Draft/final-byte, fresh Primary and integrated validation evidence supports the bounded restored source expression. The blind package-first read and then-current archive checks do not establish production authentication, provider connectivity, OS/device behavior, accessibility/UAT or professional assurance. Separately maintained handoff/ZIP and standalone Traditional Chinese engineering artifacts remain outside this commit and byte-protected during publication; later artifact versions are not represented as revalidated by earlier reports.

**Supersedes / Superseded By**

Supersedes only the old current Entrance Carousel/Splash caller and build obligations derived from DEC-2026-040 and the corresponding current clauses. It does not globally supersede DEC-2026-040, retire the independent capability or reverse DEC-2026-048's retained detail Defined-baseline decision. DEC-2026-050 and the historical K02 intake remain preserved; the omission is corrected prospectively in the owning sources rather than rewritten into history.

**Remaining Open Items**

Exact DOC-07 expression/mappings, provider/security mechanisms, platform rendering, responsive/accessibility and actual implementation/runtime/UAT/operating evidence remain owner-backed. No new promotion location/caller, recovery proof, session policy, implementation or readiness decision is inferred. Unrelated payment, Evidence, Payout, C1, fee, data and operations requirements remain unchanged.

### `DEC-2026-059` - Adopted Implementation Direction And UI-First Responsibilities

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-16 — Technical Architecture Specification](../06-engineering/doc-16-technical-architecture-spec.md), §§2.5/4.3–4.4/11 |
| Affected documents | DOC-16; DOC-20; applicable DOC-06B/DOC-07/DOC-15/DOC-19 handoffs |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Material authority: `2026-11-20` (verified bounded engineering approval). Earlier bounded Root proposal/approval: turns `01a1f4d6-0c99-7870-9713-f168b7d49b22` and `01a1f4e8-7dff-72f3-8427-bd7a6f5eae3a`, approval message `01a1f4e8-7e5b-7310-809c-3f35ff853e83`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Adopt the bounded React Native/Expo TypeScript Mobile, React/TypeScript staff Admin, Rust/Axum modular backend and PostgreSQL direction. UI-first Page, navigation, Flow/session, capability and authoritative backend responsibilities remain distinct. Actual folders, interfaces, generators and code standards stay in the implementation repository, not a second canonical code tree.

**Rationale**

Record the explicitly accepted direction while retaining source ownership and implementation-boundary discipline.

**Alternatives Considered**

No new comparison round is reconstructed. This adoption selects no hosting, provider, software version, schema, security mechanism or production posture.

**Consequences And Handoffs**

DOC-16 owns the direction and boundaries; DOC-20 carries future evidence through ARC16-AC-010. Input shape or a staff interface cannot bypass backend authority.

**Supersedes / Superseded By**

Extends the later source contract beyond DEC-2026-052. That earlier record's statement that its own change selected no stack remains historical truth; it is not rewritten or globally superseded.

**Remaining Open Items**

Concrete implementation, dependency, provider, deployment, security, acceptance and readiness evidence remains separately owned.

### `DEC-2026-060` - Flow Coordination, Session Authority And Actual-Caller Return

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-16 — Technical Architecture Specification](../06-engineering/doc-16-technical-architecture-spec.md), §§4.3–4.4 |
| Affected documents | DOC-16; DOC-06A/DOC-06B/DOC-06D; DOC-15; DOC-20; applicable DOC-19/DOC-22 handoffs |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Material authority: `2026-11-20` (verified bounded engineering approval). Earlier bounded Root proposal/approval: turns `01a1f4d6-0c99-7870-9713-f168b7d49b22` and `01a1f4e8-7dff-72f3-8427-bd7a6f5eae3a`, approval message `01a1f4e8-7e5b-7310-809c-3f35ff853e83`. Canonical-first human dispatch in The Coding Manager: turn `01a207a2-dfdc-7590-857a-4bd5ecb71855`, message `01a207a2-e071-7841-b701-470f4c216043`. Existing-Flow continuation instruction: human message `01a20711-9956-7b12-b420-2ead5dd12bde`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Use one effective Flow/navigation decision and session authority. Split Flow boundaries by functional volume, genuine reuse and total integration cost. Preserve actual-path Back, child completion/cancellation/pending return, current account/session/run/step checks and original unknown-operation recovery. Entering, resuming or animating a page does not replay an effect; Back does not undo submitted work.

**Rationale**

Preserve source-owned journeys and authority while removing competing control of progression and return.

**Alternatives Considered**

No replacement framework, route family, registration/payment sequence or technical representation is selected.

**Consequences And Handoffs**

DOC-06B retains route/caller truth; DOC-15/DOC-19 retain privacy/security controls. ARC16-AC-011 and DOC-20 require future asynchronous, branch, mounted-page and interruption evidence. Secrets do not become general Flow state.

**Supersedes / Superseded By**

Builds on existing platform principles and DEC-2026-052 without rewriting their history. The new cold/warm timing decision is recorded separately in DEC-2026-072.

**Remaining Open Items**

Exact implementation, lifecycle/native observations and operating effectiveness remain unperformed or separately gated.

### `DEC-2026-061` - One Editable Configuration Source And Effective History

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-16 — Technical Architecture Specification](../06-engineering/doc-16-technical-architecture-spec.md), §4.5 |
| Affected documents | DOC-16; DOC-22 §17.1; DOC-20; applicable setting owners and DOC-18/DOC-19 |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Material authority: `2026-11-20` (verified bounded engineering approval). Earlier bounded Root proposal/approval: turns `01a1f4d6-0c99-7870-9713-f168b7d49b22` and `01a1f4e8-7dff-72f3-8427-bd7a6f5eae3a`, approval message `01a1f4e8-7e5b-7310-809c-3f35ff853e83`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Each setting and effective scope has one editable source: controlled configuration or the authoritative operation of an expressly owner-permitted Admin capability. Published snapshots, display values and caches are readers, not second writers. Compare replacement sources read-only first and disable the former writer before enabling its replacement. Rollback publishes a new version and preserves original issued and historical bases.

**Rationale**

Keep configuration authority and the effective basis explainable without competing writers.

**Alternatives Considered**

No generic Admin editing right, new setting value/range, storage product or migration mechanism is approved.

**Consequences And Handoffs**

DOC-22 executes only specifically permitted configuration; ARC16-AC-012 and DOC-20 require permission, validation, publication/readback, real-consumer, audit and rollback evidence where applicable. Changes do not extend issued deadlines or revive revoked context.

**Supersedes / Superseded By**

Extends bounded engineering/configuration principles recorded by DEC-2026-052; no global supersession or historical rewrite.

**Remaining Open Items**

Individual setting authority, implementation, permitted adjustment mechanics and operating evidence remain with their owners.

### `DEC-2026-062` - Eligible Versioned App-Copy Publication

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-07 — Content, Disclosure & User Authorization Specification](../01-product/doc-07-content-disclosure-user-authorization-spec.md), §17.1 |
| Affected documents | DOC-07 §17.1; DOC-16 §4.6; DOC-22 §18.10; DOC-20; applicable DOC-08/DOC-15/DOC-18/DOC-19 |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Material authority: `2026-11-20` (verified bounded engineering approval). Earlier bounded Root proposal/approval: turns `01a1f4d6-0c99-7870-9713-f168b7d49b22` and `01a1f4e8-7dff-72f3-8427-bd7a6f5eae3a`, approval message `01a1f4e8-7e5b-7310-809c-3f35ff853e83`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Permit compatible, versioned publication only of eligible already owner-approved Copy/Locale expression. Preserve immutable compatible versions, safe variables, current material-content requirements, one-source offline reading, old-App compatibility and new-version rollback. Typed business Outcomes and backend domain truth remain separate from presentation publication.

**Rationale**

Return the accepted publication capability to its formal owners rather than treating a handoff folder as a universal CMS grant.

**Alternatives Considered**

Arbitrary Semantic/Disclosure/CTA-intent editing, remote workflow/policy/permission/identity/financial changes and unsupported new native actions are excluded.

**Consequences And Handoffs**

DOC-16 supplies architecture, DOC-22 permitted execution and ARC16-AC-013/DOC-20 future publication/consumer/negative-path evidence. Original material terms, consent, quotes, issued communications and history remain explainable.

**Supersedes / Superseded By**

Extends eligible publication treatment without reopening DEC-2026-037's logical communication-contract architecture or transferring source-owner meaning.

**Remaining Open Items**

Exact mappings/Copy, implementation, authorized operation detail and compatibility/native/operating evidence remain separately owned.

### `DEC-2026-063` - Phone And Email Login Proofs And Mandatory Assurance

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-06B — Navigation, IA & Route Taxonomy](../01-product/doc-06b-navigation-ia-route-taxonomy.md), §§5.0/5.17.4 |
| Affected documents | DOC-06B §5.0.2; DOC-06D §8; DOC-07 §15; DOC-15 §6; DOC-20; applicable DOC-19 |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Material authority: `2026-11-20` (verified OTP approval/delegation). Actual safe policy approval: UI message `01a1f85a-ee8d-7f63-848f-07dde04931b3`, turn `01a1f85a-ee2f-70e0-ac2d-b020402a0e75`, annotation `c4c8db1f-198b-4bfc-8cb1-941df0065d6d`; canonical delegation UI `01a1f875-d120-7a41-a953-93ced6386d16`. Canonical-first human dispatch in The Coding Manager: turn `01a207a2-dfdc-7590-857a-4bd5ecb71855`, message `01a207a2-e071-7841-b701-470f4c216043`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Ordinary Phone/Email Full Login retains independent recipient/input/code/resend bases. View-only tab switching neither sends nor invalidates/reset-times. Authorized resend replaces only its tab code; recipient revision invalidates only its relevant proof without resetting the issued resend base. Countdown limits resend, not valid-code verification. First ordinary accepted proof locks one account and voids other ordinary-tab proof; final login succeeds at most once after mandatory assurance. A new/untrusted device uses fresh separate proof for the locked account's other registered contact, not an earlier ordinary-tab code.

**Rationale**

Implement the approved independent-tab behavior without ambiguous account selection, duplicate results or weakened purpose/assurance boundaries.

**Alternatives Considered**

No email-based merge/link, automatic device unlink/removal, certified factor-class claim, provider choice or fixed resend duration is selected.

**Consequences And Handoffs**

Current authority, revision/purpose/step binding, neutral disclosure, safe early-resend refusal and original unknown-result reconciliation remain. Valid-session PIN and other proof purposes stay separate; DOC-06D/DOC-20 require future positive, concurrent and negative evidence.

**Supersedes / Superseded By**

Replaces the former view-switch proof invalidation behavior only. Routine user-choice cancellation is separately recorded in DEC-2026-066; mandatory step-up/security controls remain.

**Remaining Open Items**

Exact delivery/security mechanisms, anti-abuse implementation and handset/provider evidence remain separately gated.

### `DEC-2026-064` - Static Splash Applicability

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-06B — Navigation, IA & Route Taxonomy](../01-product/doc-06b-navigation-ia-route-taxonomy.md), §§5.0/5.17.4 |
| Affected documents | DOC-05/DOC-06/DOC-06A/DOC-06B/DOC-06D; DOC-07; DOC-20; entry projections |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Canonical-first received-dispatch authority: `2026-11-23` (verified). Underlying human/annotation pointers below are retained without assigning unverified individual dates. Actual cancellation human message `01a20439-b6b0-7372-8a1d-55e5a587d4b7`, turn `01a20439-b637-78b1-b670-670df4fae001`. Canonical-first human dispatch in The Coding Manager: turn `01a207a2-dfdc-7590-857a-4bd5ecb71855`, message `01a207a2-e071-7841-b701-470f4c216043`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Current Splash is static and usable without an animation/playback gate, R8.4 timeline or animation-only delay. Preserve public Start, language, anonymous-safe Support/Terms and genuine bootstrap/session/authority checks.

**Rationale**

Express the explicit current cancellation while preserving legitimate entry and security evaluation.

**Alternatives Considered**

No new screen, promotion placement, hide/disable choice, rendering mechanism or visual evidence is inferred.

**Consequences And Handoffs**

DOC-06D/DOC-20 preserve future entry/accessibility/platform evidence. Existing frame IDs, earlier adoption and publication history remain provenance, not proof of the separate November 24 lifecycle policy.

**Supersedes / Superseded By**

Partially replaces only DEC-2026-058's current R8.4 artwork/playback/final-hold obligation. Its earlier Splash/Start restoration and other retained contracts remain historical. DEC-2026-072 separately changes only the qualifying cold Start trigger.

**Remaining Open Items**

Applicable exact Copy, responsive/accessibility, platform and runtime evidence remains open.

### `DEC-2026-065` - Customer Update Identity Entry Cancellation

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-06B — Navigation, IA & Route Taxonomy](../01-product/doc-06b-navigation-ia-route-taxonomy.md), §§5.0/5.17.4 |
| Affected documents | DOC-05/DOC-06 family; DOC-07/DOC-08/DOC-15/DOC-22; SDM/Route Register/RTM/OQ/Glossary |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Canonical-first received-dispatch authority: `2026-11-23` (verified). Underlying human/annotation pointers below are retained without assigning unverified individual dates. Actual human `01a20439-b6b0-7372-8a1d-55e5a587d4b7`; third-batch human `01a206b7-02f3-7481-b91a-c990037b30f3`; Canonical-first human dispatch in The Coding Manager: turn `01a207a2-dfdc-7590-857a-4bd5ecb71855`, message `01a207a2-e071-7841-b701-470f4c216043`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Cancel current customer Update Identity capture and its action/pending-entry revival. Preserve all five historical/display identity labels and then-effective decisions, owner-permitted staff reset/dual control, first-time/allowed retry callers and every financial eligibility gate. No user may voluntarily re-verify or directly obtain Verified through a privacy case.

**Rationale**

Apply the explicit cancellation without erasing identity history or weakening independent controls.

**Alternatives Considered**

No new identity state, route, automatic Verified assignment or generic Admin override is authorized.

**Consequences And Handoffs**

DOC-08/SDM consume historical Update Required without a current Update Verification customer CTA; notification IDs and action-at-send history remain. DOC-15/DOC-22 preserve bounded correction/staff purposes.

**Supersedes / Superseded By**

Replaces only the customer Update Required/Verify Now capture clauses associated with DEC-2026-009. It does not supersede DEC-2026-023 staff reset/dual control or DEC-2026-022 first-time exception.

**Remaining Open Items**

Owner-permitted implementation, provider mapping, professional and acceptance evidence remains separately gated.

### `DEC-2026-066` - Routine User Two-Step Choice Withdrawal

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-06B — Navigation, IA & Route Taxonomy](../01-product/doc-06b-navigation-ia-route-taxonomy.md), §§5.0/5.17.4 |
| Affected documents | DOC-05/DOC-06 family; DOC-07/DOC-15/DOC-20; current trace/projection consumers |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Canonical-first received-dispatch authority: `2026-11-23` (verified). Underlying human/annotation pointers below are retained without assigning unverified individual dates. Actual human UI `01a20445-c71f-7052-8c04-ab3848345357`, turn `01a20445-c6c1-7963-ad67-2693d748a818`, annotation `384f6258-ad86-44d9-9e5e-e6299c8cc5aa`. Canonical-first human dispatch in The Coding Manager: turn `01a207a2-dfdc-7590-857a-4bd5ecb71855`, message `01a207a2-e071-7841-b701-470f4c216043`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Remove the routine user-selectable Two-Step option. The human clarified that this choice was an AI-expanded scope, not their selected option. Retain eligible-session PIN, known-device signed-out/expired ordinary OTP, new-device other-contact verification and independent mandatory risk/contact/payment/privacy/security gates.

**Rationale**

Correct current scope faithfully without treating removal of the optional control as removal of assurance.

**Alternatives Considered**

No weakened mandatory gate, new factor class, security value, device-trust bypass or current optional setting is selected.

**Consequences And Handoffs**

Current owner clauses and acceptance no longer predicate mandatory new-device proof on an optional control being off. DOC-06B6.0.1 records that fidelity clarification without rewriting6.0.0 history.

**Supersedes / Superseded By**

Replaces only DEC-2026-009's routine user Two-Step-toggle treatment. DEC-2026-023 mandatory financial step-up and other retained controls are not superseded; old records remain as-of history.

**Remaining Open Items**

Exact mechanisms, implementation and operating assurance remain separately owned.

### `DEC-2026-067` - Current Google And Apple Work Deferral

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-06B — Navigation, IA & Route Taxonomy](../01-product/doc-06b-navigation-ia-route-taxonomy.md), §§5.0/5.17.4 |
| Affected documents | DOC-05/DOC-06 family; DOC-07/DOC-08/DOC-15; route/trace/OQ/Glossary applicability |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Canonical-first received-dispatch authority: `2026-11-23` (verified). Underlying human/annotation pointers below are retained without assigning unverified individual dates. Actual human `01a20439-b6b0-7372-8a1d-55e5a587d4b7` and UI `01a20445-c71f-7052-8c04-ab3848345357`, annotation `c2481a6a-f66c-493d-a4aa-59c30f678ffc`. Canonical-first human dispatch in The Coding Manager: turn `01a207a2-dfdc-7590-857a-4bd5ecb71855`, message `01a207a2-e071-7841-b701-470f4c216043`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Defer current Google/Apple entry, provider registration work and linking/unlinking work/enablement. Retain future provider-neutral contracts, stable identity/no-email-merge constraints and compound current Phone/password/Support/biometric/device cases. Deferred clauses are neither current enablement nor PASS.

**Rationale**

Express the explicit present-work deferral without global feature retirement or lost future safeguards.

**Alternatives Considered**

No hidden-versus-disabled presentation, provider/API/environment or new login method is selected.

**Consequences And Handoffs**

Source owners and acceptance classify provider-dependent subcases as deferred while preserving current independent subcases and all stable IDs/history.

**Supersedes / Superseded By**

Qualifies current applicability of related DEC-2026-019/050 provider material; no global supersession or deletion of their future contracts/no-email-merge boundaries.

**Remaining Open Items**

Any later enablement requires its applicable owner/provider/security/acceptance evidence and authority.

### `DEC-2026-068` - Account Proof Revision And Original-Result Recovery

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-06B — Navigation, IA & Route Taxonomy](../01-product/doc-06b-navigation-ia-route-taxonomy.md), §§5.0/5.17.4 |
| Affected documents | DOC-06A/DOC-06B/DOC-06D; DOC-07/DOC-15/DOC-20/DOC-22; applicable DOC-18/DOC-19/DOC-21 |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Canonical-first received-dispatch authority: `2026-11-23` (verified). Underlying human/annotation pointers below are retained without assigning unverified individual dates. Actual operation humans `01a2062c-54ef-7050-bdc7-e8f18700acff`, `01a20609-4a52-7ea1-b3ba-9d110ccccf9b`, `01a2068a-8ff2-77c3-8d5b-87518679230a`; Canonical-first human dispatch in The Coding Manager: turn `01a207a2-dfdc-7590-857a-4bd5ecb71855`, message `01a207a2-e071-7841-b701-470f4c216043`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Withdraw relevant/dependent incompatible ordinary registration proof when contact facts change; reverting values does not revive it. Reopening uncertain creation reconciles the original attempt and creates at most once. Where restart recovery needs it, preserve the original operation reference before effect and query that result before a backend-permitted new write/Retry. Late/superseded replies cannot overwrite newer account/session facts. First missing-phone verification does not demand a nonexistent passcode; unavailable-channel Support cannot bypass required authority.

**Rationale**

Preserve current proof and original-operation truth through interruption without duplicate effects or false results.

**Alternatives Considered**

No new identifier/schema/storage mechanism, unconditional retry, account merge or generic Support permission is chosen.

**Consequences And Handoffs**

Field-local/neutral error treatment, actual-caller return, valid non-secret input and independent replacement/Reset/financial assurance remain. Future unchanged provider-confirmed email retains its applicable deferred exception.

**Supersedes / Superseded By**

Clarifies and extends current owner recovery/revision handling; it does not rewrite confirmed account/financial history or remove existing proof/security boundaries.

**Remaining Open Items**

Exact mechanisms, recovery proof/operations and actual client/backend/negative-path evidence remain with their owners.

### `DEC-2026-069` - Request-Centred Privacy Case Work

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-15 — Privacy, Data Protection & Record Retention Specification](../05-risk-compliance-privacy/doc-15-privacy-data-protection-record-retention-spec.md), §13 |
| Affected documents | DOC-15 §13; DOC-22 §24; DOC-06A/DOC-06B/DOC-06D; DOC-07/DOC-08/DOC-20; current SDM/RTM/OQ |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Canonical-first received-dispatch authority: `2026-11-23` (verified). Underlying human/annotation pointers below are retained without assigning unverified individual dates. Actual third-batch human `01a206b7-02f3-7481-b91a-c990037b30f3`; user-authorized received dispatch `fco_01a207a5-e475-7750-9598-3e9904c5c9e7`, Root turn `01a207a5-e474-75e3-af92-8e88a1bbcd4a`, paired with canonical-first human `01a207a2-e071-7841-b701-470f4c216043`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Within the approved privacy purpose and current authority, staff may assign/transfer/review the exact request, ask lawful supplementary questions and record correction/result and basis. Customer supplement/resubmission continues that same current request and permitted prompt. Preserve original/corrected references, actor/basis/history and partial/unable-result qualifications; reject stale/foreign work.

**Rationale**

Make the complete customer/Staff service journey reviewable without splitting or fabricating the original request.

**Alternatives Considered**

No new request type, staff grade, generic query/reveal permission, queue, machine-state taxonomy or direct Identity/Evidence/financial truth override is selected.

**Consequences And Handoffs**

DOC-15 owns purpose/access/correction, DOC-22 executes only the permitted workflow and DOC-18 retains business-history meaning. Existing display labels remain; DOC-06D/DOC-20 require future full-branch evidence, not a success-demo claim.

**Supersedes / Superseded By**

Extends current privacy service handling. It does not erase prior records, change retention direction, bypass access or revive cancelled customer identity capture.

**Dated partial supersession - 2026-11-28:** [DEC-2026-073](#dec-2026-073---privacy-shared-purpose-staff-access-and-assignment-retirement), implemented by substantive commit `a23cec62fc2196d4ea9212e2366d8888be81913c`, supersedes ONLY the active privacy-request assignment/transfer portion above. The replacement is same-purpose/current-read-scope shared reading with independent action permissions. The original Decision and approval/history remain unchanged; same-request supplement/resubmission/correction/result, historical basis, access/retention, partial/unable-result and no-Identity/Evidence/financial-shortcut meanings remain. Original replacement decision: 2026-11-27; reaffirmation and publication authorization: 2026-11-28. This note does not change DEC-2026-054 or its existing partial-supersession note.

**Remaining Open Items**

Professional/legal detail, permitted operational mechanics and implementation/decoder/branch evidence remain qualified.

### `DEC-2026-070` - Phone-Local Privacy Copy And Protected Continuation

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-15 — Privacy, Data Protection & Record Retention Specification](../05-risk-compliance-privacy/doc-15-privacy-data-protection-record-retention-spec.md), §13 |
| Affected documents | DOC-15 §13; DOC-06B §5.17.4.4; DOC-06A/DOC-06D/DOC-07/DOC-08/DOC-20/DOC-22; SDM/RTM/OQ |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Canonical-first received-dispatch authority: `2026-11-23` (verified). Underlying human/annotation pointers below are retained without assigning unverified individual dates. Actual authorized received dispatch `fco_01a207a5-e475-7750-9598-3e9904c5c9e7` expressly specifies folder, phone AND email reauthentication, then download/save; actual human annotations `cffc2727-9b89-4100-a060-a84579467bc9`/`aae860b7-c22e-44f2-9933-d01eebef6169` and messages `01a2068a-8ff2-77c3-8d5b-87518679230a`/`01a20711-9956-7b12-b420-2ead5dd12bde` supply local delivery/Flow/caller treatment. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

For a current eligible completed request/export, choose a LOCAL phone folder, complete both fresh export-purpose phone/email proofs, and only then obtain/download and save the protected file. Only actual permitted write completion reports saved. No App file viewer is required. Keep the same request/export/account/session/caller through safe offline Retry/Cancel and existing-lock PIN continuation; expired, foreign, replacement or stale callback context cannot release/copy.

**Rationale**

Express the accepted ordered release/delivery and continuation contract without implying authentication or file-write success from navigation.

**Alternatives Considered**

No new factor class, provider, file format, platform path, expiry number, copy quota, universal picker-PIN gate or ordinary email attachment is selected.

**Consequences And Handoffs**

DOC-15 3.0.1 makes the accepted before-release order explicit; it is fidelity maintenance, not a new proof choice. Ordinary login/other-operation proofs cannot silently substitute. Native actual-write and full negative-path evidence remains future work.

**Supersedes / Superseded By**

Extends DEC-2026-009's retained protected, time-limited export gate rather than removing protection/retention. Do not claim old committed DOC-06B had selected both contacts. R6 remains an immutable prior-source as-of artifact, not repinned to later fidelity-only canonical hashes.

**Remaining Open Items**

Remaining professional/technical/decoder/native/actual-file-write evidence stays owner-backed and unperformed where recorded.

### `DEC-2026-071` - Bill Add/Save And Pay-Time Limit Evaluation

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-05 — Master PRD & Feature Requirement Index](../01-product/doc-05-master-prd-feature-requirement-index.md), §§7.2–7.7 |
| Affected documents | DOC-05/06/06A/06B/06C/06D/07/09/12/14/18/20; current route/trace/OQ/Glossary projections |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Material authority: `2026-11-24` (verified Founder instruction). Founder instruction: Code turn `01a20c27-9afb-7460-ad16-f5eae0225a5a`, human message `01a20c27-9f55-75a2-816b-b468cebefae8`. Additional C1 correction dispatch: `01a20c2e-eaf5-7ea0-a194-3d06ba3c529f`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

Add/Save retains Declaration and independent source/Save requirements but has no C1/G1/G2 admission evaluation, limit-based denial or payment-value/progression-count reservation. Pay evaluates enabled C1 on selected principal/allowed prepayment aggregate, G1 on the independent receiving-destination progression and G2 on confirmed monthly Bill principal plus proposed principal not already counted. Preserve strict boundaries, highest Tier only/all reasons, twelve HKD5,000 initial values, zero disabling only C1, Tier gates, Rent and financial truth.

**Rationale**

Apply the new prospective Save/Pay separation without double-counting or misrepresenting the genuinely accepted earlier policy.

**Alternatives Considered**

No arbitrary alternative-Pay fallback for independent Save failure, per-card limit bypass, new value/range/event mechanism or waiver of other gates is authorized.

**Consequences And Handoffs**

DOC-06C/DOC-07 preserve truthful independent failure/cancel/unknown recovery; DOC-09/12/14/18 consume owner facts/history; DOC-06D/DOC-20 map future boundary evidence. Old C1 Save rejections retain their then-effective basis.

**Supersedes / Superseded By**

Partially supersedes DEC-2026-054 ONLY as to the old Save-admission comparator/restriction. Category names/initial values/backend configurability/zero meaning, Pay comparator and historical decisions remain. This is a later change to real accepted policy, not a claim the old rule never existed.

**Remaining Open Items**

Operating/representation/professional/acceptance inputs and all independently owned gates remain open where recorded.

### `DEC-2026-072` - Cold Restart And Warm Foreground Return

| Field | Record |
| --- | --- |
| Date | `2026-11-25` (record/source-commit date; material authority is separately identified below) |
| Status | Accepted |
| Primary owner | [DOC-06B — Navigation, IA & Route Taxonomy](../01-product/doc-06b-navigation-ia-route-taxonomy.md), §§5.0.1–2/5.0.6 |
| Affected documents | DOC-06A/DOC-06B/DOC-06D/DOC-20; app/authentication maps; Route Register/RTM/OQ/Glossary |
| Substantive commit | `88567b013a4e645c692a37d610ac416dd545c8f9` |
| Founder approval | Material authority: `2026-11-24` (verified Founder instruction). Founder instruction: Code turn `01a20c27-9afb-7460-ad16-f5eae0225a5a`, human message `01a20c27-9f55-75a2-816b-b468cebefae8`. Exact 23-file publication approved 2026-11-25 in Root turn `01a21177-ba0f-7da3-92bf-7f8766a95eb9`, human message `01a21177-bcc3-7783-b10d-9bd0bbb20e33`; required records included, push excluded. |

**Decision**

On a qualifying cold process restart, a still-valid signed-in session, current eligible account/device and configured Login PIN use Splash only for bootstrap/loading/authority checks, then automatically open existing PIN without Start or chooser. In a still-running process, the same eligible session backgrounded under three minutes returns after safety revalidation to its original context without routine PIN solely for that interval; at/over three minutes apply existing lock/PIN rules. Process death within three minutes remains cold.

**Rationale**

Record the explicit new lifecycle distinction, separate from earlier Splash restoration, without converting timeout into ordinary Login or default Home.

**Alternatives Considered**

No new screen, route, factor, clock/storage mechanism, session lifetime or unconditional bypass is selected.

**Consequences And Handoffs**

Invalid/revoked/expired/logout/foreign or missing-PIN context is not admitted. Independent assurance/already-locked state, masking/secret cleanup, actual caller and no-effect return remain. DOC-06D/DOC-20 require future lifecycle/native evidence; old frames do not prove new timing/routing.

**Supersedes / Superseded By**

Changes only DEC-2026-058's qualifying-session Start-trigger aspect for cold re-entry; public Start/restoration/history remains. DEC-2026-064 separately handles the animation obligation. Do not globally supersede DEC-2026-058 or attribute this new timing rule to its earlier adoption.

**Remaining Open Items**

Exact lifecycle implementation and native/accessibility/security/operating evidence remain separately owned.

### `DEC-2026-073` - Privacy Shared-Purpose Staff Access And Assignment Retirement

| Field | Record |
| --- | --- |
| Date | `2026-11-28` (Hong Kong record/source-commit date; original privacy decision `2026-11-27`, reaffirmed `2026-11-28`) |
| Status | Accepted |
| Primary owner | [DOC-15](../05-risk-compliance-privacy/doc-15-privacy-data-protection-record-retention-spec.md), Section 13; [DOC-22](../08-qa-release-operations/doc-22-admin-management-dashboard-operations-workflow.md), Section 24, for permitted execution only |
| Affected documents | DOC-15; DOC-22; DOC-06A/DOC-06B/DOC-06D; DOC-07; DOC-20; status-display reference matrix |
| Substantive commit | `a23cec62fc2196d4ea9212e2366d8888be81913c` |
| Founder approval | Original no-assignment/shared-purpose decision in Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, messages `01a21b7d-1b42-7a11-b75b-db146bffb47e` and `01a21b80-a071-7b93-b589-b1c411bda919`, on 2026-11-27; reaffirmed by exact nine-file closeout in Root turn `01a21e06-5fa4-7000-8650-cbcea3e52d8d`, human `01a21e06-6009-7770-9801-4642dd389ea7`, on 2026-11-28. Publication approved 2026-11-28 in Root turn `01a21e32-a06c-7673-9001-02f654b272f1`, human `01a21e32-a0d1-7f22-aa34-c54a37e0ba9c`. |

**Decision**

Retire active PrivacyRequest assignment and transfer. Staff with current read permission for the same approved privacy purpose/read scope share its case list and may read the exact request within the same applicable request-kind/field restrictions and masking. Read access does not grant review, supplement-prompt, correction/result or other action authority; each action requires its own current permission and context checks.

Preserve the same original request/prompt and permitted supplement/resubmission/correction/result, stale/foreign/competing denial, prior assignment and action-basis history under its existing access/retention obligations, and safe local-Copy/caller recovery. Case completion does not directly change Identity, Evidence or financial truth.

**Rationale**

Implement the Founder's explicit replacement decision while retaining purpose-bound access, independent action control, original-request continuity and explainable history. This closeout does not invent another staff model or reopen that decision.

**Alternatives Considered**

The prior active assignment/transfer treatment in DEC-2026-069 is not retained for new privacy work. Its original record is preserved as historical evidence. No new staff grade, exact permission identifier, generic query/reveal grant, queue, route or machine-state taxonomy is selected.

**Consequences And Handoffs**

DOC-15 owns privacy purpose/access/masking/retention; DOC-22 executes only permitted staff work. DOC-06A/B retain journeys and actual callers, DOC-07 protects historical-assignment/internal-note disclosure, DOC-06D/DOC-20 require equal-read-scope and independent list/detail/action-denial evidence, and SDM retains the five existing public privacy labels. DOC-18 business history and DOC-19 current enforcement remain authoritative within their boundaries.

**Supersedes / Superseded By**

Partially supersedes DEC-2026-069 ONLY for active assignment/transfer. Its same-request supplement/resubmission/correction/result, historical-basis, access/retention, partial/unable-result and no-truth-shortcut meanings remain. This does not supersede DEC-2026-070 or change local-Copy proof/return rules, DEC-2026-054 or any unrelated decision.

**Remaining Open Items**

Exact authorized roles/procedures, representation/security mechanisms, lawful-scope/professional assessment and actual implementation/branch/native/operating evidence remain separately owned. Original R6/R7 and Figma are not modified or repinned by this publication.

### `DEC-2026-074` - Bounded R7 Admin/Backend And Operational Evidence Handoffs

| Field | Record |
| --- | --- |
| Date | `2026-11-28` (Hong Kong record/source-commit and bounded canonical closeout date; supporting R7 handoff dated `2026-11-27`) |
| Status | Accepted |
| Primary owner | [DOC-16](../06-engineering/doc-16-technical-architecture-spec.md), Sections 2.5/4.7/8/12/15/16 |
| Affected documents | DOC-16; existing DOC-15/DOC-18/DOC-19/DOC-20/DOC-21/DOC-22 owner contracts are consumed, not rewritten by this architecture amendment |
| Substantive commit | `a23cec62fc2196d4ea9212e2366d8888be81913c` |
| Founder approval | Exact nine-file canonical closeout/reaffirmation on 2026-11-28 in Root turn `01a21e06-5fa4-7000-8650-cbcea3e52d8d`, human `01a21e06-6009-7770-9801-4642dd389ea7`, consumes the bounded R7 role-guide/supporting inputs. Publication approved 2026-11-28 in Root turn `01a21e32-a06c-7673-9001-02f654b272f1`, human `01a21e32-a0d1-7f22-aa34-c54a37e0ba9c`. Supporting-package date is not a blanket approval of unselected implementation choices. |

**Decision**

Record the bounded R7 common/App/Admin/Backend role-guide handoff in DOC-16: single staff-session/work coordination, Server revalidation of current actor/purpose/capability/object/allowed fields, API translation separate from responsible Rust domain operations and private database effects, and preserved App contract compatibility.

Require durable normal/error Server Log independently of business-database availability, with each classified error's human-readable report reference tied to its original safe log record and recovery preserving original reference, capture time and known actor. DOC-15 governs content/purpose/access/masking/retention, DOC-18 business-recording meaning, DOC-19 enforcement, DOC-20 future acceptance, DOC-21 consume-only operational handling and DOC-22 permitted execution.

Sections 8/15 and existing `ARC16-AC-006` explicitly map normal/error coverage, outage capture/recovery, preserved original basis and safe current access without log/report substitution for business history or authoritative truth. New Section 4.7 uses Minor `0.5.0` / `2026-11-28`; DOC-16 remains Draft, not Approved.

**Rationale**

Make the accepted responsibility and evidence obligations self-contained and traceable in their architecture owner while preserving domain/privacy/security/operations ownership. Source provenance and substantive acceptance mapping were completed through bounded fidelity corrections, not inferred from the earlier mechanical R7 integration receipt.

**Alternatives Considered**

No new architecture option is selected in this records step. The handoff is not a second canonical code tree or authority for exact APIs, schema, log carrier/format, deployment, provider or security mechanism. A historical/candidate handoff receipt is not substituted for the fresh canonical reviews.

**Consequences And Handoffs**

Existing DOC-16 modular/local-atomic/durable-handoff principles and DOC-18/19/21 owner boundaries remain. DOC-20 Sections 2–4 consumes the now-specific DOC-16 evidence obligation without a new acceptance ID or re-edit. Three fresh Specialists, consolidated correction/closures, independent WDR and fresh Stage 9 Primary passed for this bounded amendment; integrated validation is source/structure evidence, not executed operating acceptance.

**Supersedes / Superseded By**

Extends the bounded architecture handoffs associated with DEC-2026-059/060 and existing formal owners. It does not supersede their accepted stack/Flow/session choices, earlier architecture decisions or independently owned product rules. The new Minor row corrects only an uncommitted `0.4.1` draft row; no committed history is erased.

**Remaining Open Items**

Exact log carrier/format/deployment, schema/representation, provider/security mechanisms, roles/procedures, professional assessment and runtime/native/provider/DB/operating evidence remain with current owners. R6/R7/source locks stay as-of; old R7 DOC-16 `0.4.1` is not repinned or claimed current `0.5.0` equality. This publication changes no App/Figma/handoff and establishes no certification, readiness or launch acceptance.

### `DEC-2026-075` - Coupon And Voucher Lifecycle And Actual-Charge Refunds

| Field | Record |
| --- | --- |
| Date | `2026-12-03` (actual Hong Kong source-commit and record date; original decision dates are not backdated) |
| Status | Accepted |
| Primary owner | [DOC-13](../04-growth-ecosystem/doc-13-promotion-engine-coupon-voucher-referral-membership-spec.md), Sections 4.5–4.7/5.5/6/8.7–8.8/10–11; [DOC-11](../02-payment-domain/doc-11-refund-cancellation-chargeback.md), Section 11.1, for refund meaning |
| Affected documents | DOC-06A/DOC-06B/DOC-06D/DOC-07/DOC-08/DOC-09/DOC-11/DOC-13/DOC-15/DOC-18/DOC-19/DOC-20/DOC-22; six growth/financial glossary, traceability, open-question, display and diagram projections |
| Substantive commit | `83321a21c31a186fa4169824b15ad6968ebc40d0` |
| Founder approval | Founder-authorized G-C10/GR-29 product-decision handoff for canonical and Handoff conversion, plus the current explicit continuation/publication instruction. Accepted source: CardMore G-C10／GR-29 Coupon、Voucher 與折扣碼交接, complete Sections 1–13, SHA-256 `029eb33673310a8d9912b91e32a419b72b03dfbe4a57cb49d55cac55644fa067`. Current 2026-12-03 execution/record date is not asserted as the original date of every source decision. |

**Decision**

Retain three distinct routes: merchant-original codes issued for external use; CardMore-issued Checkout coupons; and merchant-distributed CardMore direct codes entered in Checkout without Entitlement/coupon issuance. Exact published Offer terms remain the authority, separate from reusable named draft settings, Message Templates, real code stock and batch provenance. A finite or count 0/unlimited code-use limit does not override period, eligibility, stock or other capacity.

Successful claim/formal issue consumes issuance quota once, including Referral; earning preserves qualification/terms but reserves no issuance place. Actual issue/usage expiry is determined under the preserved usage rule at formal issue. Route 1 deliberate confirmed activation consumes one opening opportunity and fixes the original deadline: earlier of first successful activation time plus configured display duration and original coupon expiry. Retry/reopen/concurrency returns that same activation/deadline; activation or display end is not evidenced merchant redemption.

The single selected coupon OR direct code belongs to one designated Leg and its minimum/cap, separately from the automatic per-Leg Card Offer. Actual discount is capped by the eligible fee or payment amount and is not a monetary remainder. Under G-C10, refund selected confirmed card Payments at their whole actual charge, with no within-card partial refund or generic spread across other cards. Restore the original coupon only for its effectively refunded card, or one original finite direct-code use once, preserving original expiry. External opening/use is not restored; unknown/replay resolves the original effect once.

**Rationale**

Make the accepted supply, earning, issuance, activation, actual-use and correction decisions self-contained at their owners and traceable to exact terms/original operations. Display, generation, handover, quote and notification cannot manufacture issue/use, Payment or bank results.

**Alternatives Considered**

Former entitlement-time issuance reservation, a new external display window on reopen, assumed merchant redemption from reveal/return, unused face value as transferable money, and G-C10 within-card partial/pro-rata defaults conflict with these accepted decisions. Unrelated partner/Miles, general refund, chargeback and earning-payment clawback policy is not replaced.

**Consequences And Handoffs**

DOC-09/DOC-11 own financial confirmation/correction; DOC-18 owns queryable business lineage rather than schema; DOC-15/DOC-19 protect usable credentials and current approved-purpose operations; DOC-07/DOC-08 retain owned copy/template/recipient/delivery facts; DOC-22 performs permitted configuration/import/handover/history only. DOC-20 Section 4.1 maps all 28 GC10 source cases; existing 493 Handoff criteria retain IDs/homes/order/applicability, with source-qualified portions recorded separately from test results. Section7 technical table/field candidates remain candidates.

Revision 8 is an EXTERNAL derivative, not a tracked file in this source commit: ZIP SHA-256 `0f1ba9a43612e7452a363bacf397e7d49ad9a4c72be8749427cfe0049d95caf6`,337188 bytes,39 entries. Fixed Figma/Make and M0–M8 order remain; active R7 source-lock is not activated or rewritten.

**Supersedes / Superseded By**

Replaces only the conflicting active DOC-13 entitlement-time coupon issuance quota reservation and undifferentiated opening treatment, and DOC-11 generic partial/pro-rata/TBC treatment within this settled G-C10 exception. Historical clauses/decisions remain as then-effective evidence. Existing Card Offer combination and Referral attribution/qualification decisions retain their unaffected meaning. DEC-2026-076 separately records the later settled CardMore-own actual-cost/confirmation responsibility.

G27's external three-text-site correction aligns EXISTING DEC-2026-073 purpose-shared-list/current read/action policy; it is not a new assignment, role, privacy policy or decision. Previous assignments remain history; graph/Copy/proof/PIN/offline/return rules remain unchanged. DEC-2026-069/073 historical records are not rewritten.

**Remaining Open Items**

Actual partner/merchant methods, provider/security/representation mechanisms, lawful/professional treatment, accounting/tax and native/runtime/operating evidence remain with current owners. No such evidence, certification, actual bank availability or launch readiness is passed by this documentation publication.

### `DEC-2026-076` - CardMore Own Actual Discount And Same-Leg Confirmation

| Field | Record |
| --- | --- |
| Date | `2026-12-03` (actual Hong Kong source-commit and record date) |
| Status | Accepted |
| Primary owner | [DOC-02](../00-foundation/doc-02-business-model-unit-economics.md), Section 11, for commercial cost; [DOC-13](../04-growth-ecosystem/doc-13-promotion-engine-coupon-voucher-referral-membership-spec.md), Section 6.1, for benefit meaning; [DOC-09](../02-payment-domain/doc-09-payment-domain-architecture.md), Sections 14.2/15/17.3/19.1/24, for confirmation/Applications |
| Affected documents | DOC-02/DOC-06A/DOC-06B/DOC-06D/DOC-07/DOC-09/DOC-10/DOC-11/DOC-13/DOC-18/DOC-20/DOC-22/DOC-24 and the same six shared references; DOC-08/DOC-15/DOC-19 remain unchanged reviewed ancestors of this follow-on |
| Substantive commit | `83321a21c31a186fa4169824b15ad6968ebc40d0` |
| Founder approval | Explicit current Founder decision: 「CardMore提供的折扣券，扣減的額由CardMore承擔」; canonical/Handoff alignment and commit/push/merge authorized after review/validation PASS. This records the settled responsibility, not another proposal or AI-selected funding/accounting model. |

**Decision**

CardMore bears the ACTUAL applied discount of its own accepted coupon/discount, not unused face value. Accepted published Offer source/sponsor/terms identify an own benefit; technical code generation or merchant distribution alone does not transfer merchant-original or unrelated partner-funded liabilities.

Keep original obligation principal, fee, actual company-borne discount and actual card charge separate. With original principal HK$200 / fee HK$12, a face-value HK$50 fee-only benefit costs CardMore HK$12 and charges the card HK$200; a payment-amount HK$50 benefit costs HK$50 and charges HK$162. Each genuine accepted card result plus valid then-effective own support confirms the SAME original Leg's ONE Payment with principal HK$200 and applicable principal-only Applications. Case 2 principal HK$200 is not its card charge; neither provider confirmation proves Settlement or available bank funds.

For an own HK$250 benefit against eligible HK$200 principal + HK$12 fee, actual discount/company cost HK$212 leaves card charge HK$0; unused HK$38 is neither balance nor extra cost. Eligible verified benefit plus explicit current original final confirmation supplies DOC-09's internal same-Leg one-Payment/original-principal basis without fictional Provider Submission/Confirmation/attempt or a second subsidy Leg/Payment. The first effective own-zero confirmation commits the existing Target/Obligation Allocations/authorized destination snapshot. Quote/zero alone, unknown positive result or unverified benefit is not confirmation; replay/late/unknown recovery returns the original effect once and cannot edit committed funding.

**Rationale**

Close the genuine own-cost responsibility ambiguity while preserving obligation principal, one-Payment cardinality, real provider evidence, immutable scope and explainable original/effective history. Fees/non-obligation benefit cannot become extra principal Applications; genuine Payments must not be suppressed.

**Alternatives Considered**

The former own-cost-bearer R01/OQ-13-018/OQ-XDOC-023 uncertainty is not retained under a new label. Reduced card charge does not reduce original principal; unused face value is not cash; a separate company Leg/Payment, fake provider or bank result, unprovided partner liability, or selected schema/rail/ledger/accounting-tax model is not authorized.

**Consequences And Handoffs**

[DOC-10](../02-payment-domain/doc-10-payout-reconciliation.md), Sections 3–5/9.2, still requires actual source-qualified company available funds, applicable real card Settlement and every Payout gate. Ordinary actual card-funded payments retain conditional same-day Payout expectation after upstream settlement subject to readiness/bank/calendar/hold/reserve/exception/date controls; no company-funded timing promise/SLA or fictional PSP settlement is introduced.

DOC-11 Section 11.1 refunds only actual card charge and corrects original company support/benefit once with the approved effective obligation-attributed adjustment. Preserve immutable original Payment/Applications; never cash-refund subsidy or unused face value. DOC-18 Section 4.9 separately traces principal/fee/card charge/company support, authority/terms/result and correction. DOC-24 Sections 2–4 consumes DOC-09's accepted recognition rule without defining a new recognition mechanism. DOC-20 GC10-18–21/25/27 maps positive/zero, scope lock, original-result recovery and support/refund negative evidence.

**Supersedes / Superseded By**

Closes the own-benefit commercial responsibility and supported-principal/recognition ambiguity in DOC-13 Section 6.1/OQ-13-018 and OQ-XDOC-023. Qualifies provider-only references/first-submission-only commitment where eligible own-zero confirmation applies; preserves the existing one-successful-Leg→one-Payment invariant and immutable actual facts. C1/G1/G2, Rent, Declaration, Evidence, payer authorization and other sponsor terms remain unchanged.

**Remaining Open Items**

Eligible own benefit/authority/budget, actual provider result/company available funds/Settlement/bank Payout, exact security/provider/representation/accounting-tax and merchant/native/runtime/professional evidence remain required owned controls, not an unresolved question about who bears an own coupon. No App/Figma/source-lock implementation or activation follows from this source publication.


### `DEC-2026-077` - Staff Roles, Purpose-Based Access And Account Support

| Field | Record |
| --- | --- |
| Date | `2026-12-06` |
| Status | Accepted |
| Primary owners | [DOC-19](../07-security-access-control/doc-19-security-tokenization-authentication-admin-control-spec.md) / [DOC-22](../08-qa-release-operations/doc-22-admin-management-dashboard-operations-workflow.md) |
| Substantive commit | `e3a20ae15fc055fca5f97fd96b64e3d2edb17877` |
| Founder approval | R9 adopted on 2026-12-06 with the approved source decisions and deferred items retained. |

**Decision and consequences**

One named staff account can hold several of the six approved role families, with Junior/Senior Marketing and Business actions. An authorized Management person may grant or revoke bounded access. Current permission, purpose, field and action still govern each operation. Distinct people are required only where the owning rule requires two. Approved Customer Service may read complete contact values and the permitted identity copy. The identity number remains masked until an authorized audited reveal. Retain existing account, privacy, OTP and reset controls.

### `DEC-2026-078` - Reconciliation, Payout And Transaction References

| Field | Record |
| --- | --- |
| Date | `2026-12-06` |
| Status | Accepted |
| Primary owners | [DOC-09](../02-payment-domain/doc-09-payment-domain-architecture.md) / [DOC-10](../02-payment-domain/doc-10-payout-reconciliation.md) |
| Substantive commit | `e3a20ae15fc055fca5f97fd96b64e3d2edb17877` |
| Founder approval | R9 adopted on 2026-12-06 with the approved source decisions and deferred items retained. |

**Decision and consequences**

Use bank feed or import where qualified, with file and bank-portal workflows in MVP. Manual changes to actual-receipt status require two distinct authorized people and a record of each action. Ordinary eligible Finance work can be performed by one authorized person. Execution checks applicable original funds evidence per item and identifies any blocked items. Checkout references and individual Gateway submission references remain distinct. Cheque arrangement, verified bank outcome, and any established receipt are recorded separately. Technical formats and actual provider proof remain pending.

### `DEC-2026-079` - Staff Notification Lists, Scheduling And Recovery

| Field | Record |
| --- | --- |
| Date | `2026-12-06` |
| Status | Accepted |
| Primary owners | [DOC-08](../01-product/doc-08-notification-receipt-communication-spec.md) / [DOC-22](../08-qa-release-operations/doc-22-admin-management-dashboard-operations-workflow.md) |
| Substantive commit | `e3a20ae15fc055fca5f97fd96b64e3d2edb17877` |
| Founder approval | R9 adopted on 2026-12-06 with the approved source decisions and deferred items retained. |

**Decision and consequences**

Record immediate application to a selected list, one formal evaluation for a due condition schedule, and supplied-list membership as distinct modes. Preserve the original frozen recipient list on recovery. Recheck current delivery authority, consent, channels and duplicate prevention at dispatch. Keep the adopted conditions, source cases and open channel evidence separate.

### `DEC-2026-080` - Non-Coupon Promotion And Staged Quoting

| Field | Record |
| --- | --- |
| Date | `2026-12-06` |
| Status | Accepted |
| Primary owners | [DOC-13](../04-growth-ecosystem/doc-13-promotion-engine-coupon-voucher-referral-membership-spec.md) / [DOC-09](../02-payment-domain/doc-09-payment-domain-architecture.md) |
| Substantive commit | `e3a20ae15fc055fca5f97fd96b64e3d2edb17877` |
| Founder approval | R9 adopted on 2026-12-06 with the approved source decisions and deferred items retained. |

**Decision and consequences**

Use the merged CF-0035 DESIGN for the adopted triggers, calculations, application order, numeric examples and Admin workflow. Keep the approved G-C10 coupon and code rules. Preserve original quote and payment history. The disputed defaults and all unresolved Section 8 matters remain open.

### `DEC-2026-081` - Staff Analytics Measures And Read-Only Sources

| Field | Record |
| --- | --- |
| Date | `2026-12-06` |
| Status | Accepted |
| Primary owners | [DOC-02](../00-foundation/doc-02-business-model-unit-economics.md) / [DOC-22](../08-qa-release-operations/doc-22-admin-management-dashboard-operations-workflow.md) |
| Substantive commit | `e3a20ae15fc055fca5f97fd96b64e3d2edb17877` |
| Founder approval | R9 adopted on 2026-12-06 with the approved source decisions and deferred items retained. |

**Decision and consequences**

Keep the confirmed-payment count and Checkout count as separate measures. TPV uses applicable confirmed principal. Effective-period reversals, defined audience denominators, registration-time cohort windows, source freshness and missing history are recorded explicitly. Start with approved CardMore transaction records and qualify Sheet, Meta, GA4, App Store and Google Play independently for read-only access. CAC, attribution and CRM remain deferred. Analytics CSV remains unselected.

### `DEC-2026-082` - Rent setup and changes to an existing tenancy

| Field | Record |
| --- | --- |
| Date | `2026-12-07` |
| Status | Accepted — Rent product decision; not a document-status promotion or Handoff adoption. |
| Primary owners | [DOC-05 §7.8](../01-product/doc-05-master-prd-feature-requirement-index.md#rent-setup-and-changes-to-an-existing-tenancy) (source/edits); [DOC-12 §5.2.2](../03-bill-verification/doc-12-bill-category-document-ai-ocr-payee-verification-spec.md#522-rent-negative-control) (Evidence qualification). |
| Affected documents | DOC-05, DOC-12, DOC-06A/B/C/D, DOC-07, DOC-09, DOC-18, DOC-20 and the requirements traceability matrix; [file/version detail](../changelog/changelog.md#2026-12-07---rent-setup-and-changes-to-an-existing-tenancy). |
| Substantive commit | `4bc871d9e719b1fdceaa88f6bde4e2d4e5f4f957` |
| Founder approval | Rent decisions: Founder message `01a24f77-2749-7e91-8343-a9b100e6d842` on 2026-12-07. Separate Canonical publication authority: Founder message `01a25114-d7f8-7193-9ea9-c842315ed2ff` on the same date. |

**Decision**

1. Offer early lease or other acceptable tenancy proof for reviewed prefill; prompt again near completion when absent. Allow deliberate Save and later supplement on the same tenancy. Prefill, Save, review and Pay eligibility are different outcomes; accepted applicable proof is required before Rent Payment.
2. If proposed monthly rent **≥ 1.5 ×** the last document-supported verified monthly rent for that tenancy on the same basis, explain on edit and enter supplementation on Save. Below the threshold, reuse is possible only if otherwise qualified. From verified HK$10,000, unverified HK$14,000 does not reset the baseline: both HK$15,000 and a later HK$17,000 trigger. Do not guess a missing comparable basis or use actual/split payment amounts, renewal confirmation or bank-instruction verification as a new monthly baseline.
3. For term-only renewal, the Payer confirms continued occupation and the new term. Where verified property, tenant identity, payer–tenant relationship, landlord/economic Payee and receiving arrangement are unchanged, qualifying tenancy proof may be reused without a new-term or monthly upload. Preserve the original proof and its original expiry; it does not certify the extension. Do not revive rejected, withdrawn or otherwise ineligible proof or clear an independent risk hold.
4. For the same economic Payee's changed receiving account, prompt on edit and enter supplementation on Save. A dated conversation screenshot, including WhatsApp, may support only the actual new instructions attributable to that Payee or an already verified agent. Verify before using the new details; this is not proof of the original tenancy, bank validity, payment authorization or mandatory Tier 2/3 Bill Evidence. A change of economic Payee always requires human handling: no automatic classification, approval or replacement.
5. Property address, tenant and payer–tenant relationship cannot be changed on the original tenancy. Use appropriate new setup and retain the old history. A cheque mailing address is separate.
6. A changed payment day requires no new proof. Successful Save makes it immediately effective for applicable arrangements; tell the Payer to use the new date. Do not backdate an authorized or confirmed Payment, locked destination or historical record.
7. Evaluate combined edits per item. Proposed facts may remain pending supplement or human handling; do not use unaccepted new data to pay or delay a separately valid saved day. Evaluate current source, destination, risk and authorization independently. Do not assume a previous arrangement remains usable or impose a blanket new hold.

**Rationale**

Proof should establish the fact for which it was collected. Saving a tenancy does not authorize payment; verifying one fact does not verify all the others. Keeping documentary, current, proposed and historically authorized facts distinct permits legitimate continuity without losing the original basis.

**Alternatives Considered**

Requiring fresh documents merely because a payment period advances or the original term ends would ignore a qualifying unchanged tenancy. Using the latest user-entered rent as the verified comparator would let intermediate unverified edits suppress required proof. Treating an instruction screenshot as general proof or approval of a new Payee would exceed its purpose. These readings do not govern the new policy.

**Consequences And Handoffs**

DOC-06A/B/C and DOC-07 consume the same source, caller, permitted wait/supplement, return and communication meanings. DOC-09 resolves the current payment basis separately from execution and fresh authorization; an already authorized destination is never silently redirected. DOC-18 retains source/proof/decision lineage. DOC-06D and [DOC-20 §4.7](../08-qa-release-operations/doc-20-testing-uat-golive-checklist.md#47-rent-setup-renewal-and-changes) map the eleven `RENT-01`–`RENT-11` cases.

**Supersedes / Superseded By**

Only the earlier blanket Rent expiry/material-change reuse and ambiguous Rent Save/edit treatment in the affected Canonical clauses are qualified or replaced. No earlier decision ID is superseded in full. Historical decisions and their then-effective bases, ordinary Bill gates and original financial facts remain unchanged.

**Remaining Open Items**

Purpose-specific proof sufficiency, real operating/financial evidence and implementation/UAT remain with the existing owners. The separate R10 OPEN-05 handoff and its fixed Design source do not change the active R9 implementation lock, authorize release or prove native Payment execution.

### `DEC-2026-083` - Bill Category publication and Rent receiving-data review

| Field | Record |
| --- | --- |
| Date | `2026-12-09` |
| Status | Accepted within the CardMore R11 documentation scope. |
| Primary owners | [DOC-05](../01-product/doc-05-master-prd-feature-requirement-index.md), [DOC-12](../03-bill-verification/doc-12-bill-category-document-ai-ocr-payee-verification-spec.md), [DOC-06C](../01-product/doc-06c-bills-rent-tenancy-ux-module.md) and [DOC-22](../08-qa-release-operations/doc-22-admin-management-dashboard-operations-workflow.md) |
| Substantive commit | `8f3ea0420ef2aaa6a8c974cff5f873743e6a804a` |
| Founder approval | `01a258fe-ea71-7620-8d14-edaa88d9b601` |
| Affected files and checks | [Canonical changelog](../changelog/changelog.md#2026-12-09---bill-category-publication-and-rent-receiving-data-review) |

**Decision and consequences**

- Treat the twelve categories as the initial catalogue. With the required staff authority, one confirmation publishes an add, rename or retirement to future Bill selection. Capture the actor, time, effective version and operation. Routine publication requires neither a separate saved draft nor a mandatory staff explanation. Preserve previous explanations, original operation recovery and the recorded Category version of each existing Bill.
- A material saved change to the receiving name, bank or account opens a same-tenancy human case. Equivalent formatting does not open a case. Keep the previous active arrangement pending a decision. The customer can provide and supplement information on that case. The reviewer uses the submitted details without re-entry. Activation follows the authorized decision. Purpose-limited same-Payee instruction evidence and proof of economic-Payee identity retain their distinct requirements.
- Preserving applicable lease proof retains its original expiry and verified monthly rent basis. Reopen the same Rent detail after an authorized approval. Keep financial history, earlier authorizations and independent payment checks intact.

**Rationale and alternatives**

One confirmed catalogue version records the effective change and supports recovery. Requiring a draft or staff reason for this routine action adds a step without changing its recorded authority. A single Rent case preserves the proposal and evidence through follow-up. Automatic receiver replacement or blanket expiry of otherwise applicable lease proof would lose that distinction.

**Scope and remaining inputs**

Qualifies the corresponding Bill Category and Rent receiving sections only. Earlier decisions remain available at their historical bases. Real bank verification, production evidence criteria, file/OCR work, payout and reconciliation remain outside this documentation delivery. The M3 pause and M8 Home priority are tracked in the CardMore delivery plan.

### `DEC-2026-084` - System Notification Feedback And Existing Architecture

| Field | Record |
| --- | --- |
| Date | `2026-12-10` |
| Status | Accepted within the bounded notification-documentation scope; no document-status promotion or runtime assurance. |
| Primary owners | [DOC-08 §§7.3/9.2/16/18/20](../01-product/doc-08-notification-receipt-communication-spec.md#73-operation-feedback-and-formal-communication); [DOC-16 §4.8](../06-engineering/doc-16-technical-architecture-spec.md#48-notification-and-app-feedback-responsibilities). |
| Affected documents | DOC-08 5.1.0, DOC-16 0.6.0; DOC-22's scoped operations consume the policy. R12 S26 owns the central derived contract/AC, with S13 and role-guide references. [Delivered scope](../changelog/changelog.md#2026-12-10---system-notification-feedback-scoped-content-authority-and-r12-adoption). |
| Substantive commit | `d21fa9299bd3ba71b05a46f4ae7daacc97e485bb` |
| Founder approval | Publication/adoption confirmed by direct message `01a25f84-f016-70d0-b68c-3927288e9bd1`, turn `01a25f84-ef69-70c1-92aa-638da7e7f7ae`, manager chat `019fc168-240e-7111-a014-87dd83e4a7ce`, on 2026-12-10 HKT; earlier notification scope and sequencing remain recorded in the reviewed task evidence. |

**Decision**

Present the same particular authoritative result of the original operation once in the App feedback layer. The original page/success popup wins. Only an undisplayed result after page change, in foreground, for the original account and same still-valid login may use the shared brief top hint. Field errors remain local; another genuinely later result is not suppressed by operation-only identity. Stale, background, locked/public, revoked, expired, foreign or replacement-login callbacks cannot revive the prior context.

UI feedback alone creates no formal recipient-message ID, Inbox/Read/task/business effect or delivery proof and removes no required communication. Keep stable type, actual occurrence, original operation/result, approved language/template/version, formal recipient message and per-channel attempts distinct; external-only communication does not require a fabricated Inbox. Preserve original business inquiry versus original-notification/channel retry, unknown/in-flight evidence, then-issued expression, current authority and supported old-App behavior.

The existing source backend owns the authoritative result, common notification capability owns qualified formal communication, App owns presentation and Flow owns progression/resume/actual return. A required later communication obligation remains reliable with the source effect under existing local-authority/durable-handoff rules; no outbox, table, service, worker or provider is selected. DOC-07/DOC-08/TA-21, DOC-15 and DOC-19 retain their respective meanings and boundaries.

**Rationale**

Avoid duplicate or stale UI feedback without losing formal communication, later real results, source truth or historical explanation. Preserve current scope and owner boundaries during asynchronous work.

**Alternatives Considered**

No new design selection was made during publication. Duplicate page-plus-hint feedback, operation-only suppression of later outcomes, treating a hint as delivery/Read, or requiring Inbox for every external message are incompatible readings of the accepted contract, not authorized alternatives.

**Consequences And Handoffs**

DOC-08 remains notification-policy owner and DOC-16 records only the existing architecture interface. S26-AC44–61 adds scoped future verification while all 541 original payloads remain. S13 source dates/stops, actual financial/Evidence/Promotion results and original recipient eligibility are unchanged. Three Engineering role guides reference the domain contract rather than duplicate functionality or acceptance.

**Supersedes / Superseded By**

Qualifies earlier message/Inbox and original-result shorthand only where the changed primary clauses expressly do so. No previous decision ID, G-C12 mode/audience rule, channel obligation, source status or historical fact is superseded in full.

**Remaining Open Items**

HK09:00; REM feedback-only/channel removal; extra Rent/Payout Push; Payment/receipt communication consolidation; new ACCT-003/eKYC scheduled triggers; approved expression/locales/fallback/TA-21; physical/provider/background realization and native/old-client/operating evidence remain owner-backed Open inputs. Existing policy applies meanwhile.

### `DEC-2026-085` - Scoped System-Content Actions And Sent History

| Field | Record |
| --- | --- |
| Date | `2026-12-10` |
| Status | Accepted within the existing role families and owner-approved system-content scope. |
| Primary owners | [DOC-22 §18.9](../08-qa-release-operations/doc-22-admin-management-dashboard-operations-workflow.md#189-notification-configuration-and-operations) for actors/actions; [DOC-08 §9.2](../01-product/doc-08-notification-receipt-communication-spec.md#92-notification-parameter-and-operational-configuration-boundary) for notification policy and permitted expression fields. |
| Affected documents | DOC-22 5.1.0 and DOC-08 5.1.0; the DOC-16 interface and R12 Admin/S26 references consume these exact owners. |
| Substantive commit | `d21fa9299bd3ba71b05a46f4ae7daacc97e485bb` |
| Founder approval | Direct publication/adoption message `01a25f84-f016-70d0-b68c-3927288e9bd1` on 2026-12-10 HKT. The earlier explicit role correction was accepted in message `01a25f12-9fce-7812-935c-851d7cb8999e`. |

**Decision**

Only currently and explicitly authorized Management and IT may edit an owner-approved system-push template's permitted expression fields. Management means the existing family, not all Admin accounts. Draft, preview and publish each check current actor, purpose, object, fields and applicable action independently and retain immutable version, actor/time/basis and actual original result. Membership alone grants neither every template nor policy, recipient, channel, consent, CTA, security or financial changes.

Customer Service and Operations may inspect actual sent history only through an already authorized specified user/case and necessary field projection. They receive no global recipient/template-management list, bulk export, edit or publish right. Content editing grants no all-recipient history. Direct URL/API and combined-role requests retain the same purpose/field/action limits. Existing other-purpose work, six staff families and G-C12 Marketing Junior/Senior capabilities remain.

**Rationale**

Separate approved expression maintenance from recipient data and case support. A previously opened editor or another staff purpose must not carry stale or broader authority into a later action.

**Alternatives Considered**

The earlier suggestion that Operations could publish system copy is replaced. It was a proposal, not a former formal grant. Universal Admin editing, edit-implies-read-all and hidden-menu-only protection are not the accepted scope; no new role, factor or universal two-person approval is introduced.

**Consequences And Handoffs**

DOC-22 is the role/action source, DOC-08 owns policy/content-field constraints, and existing DOC-15/DOC-19 controls govern data and enforcement. General App-Copy actors under DOC-22 §18.10 and the TA-21 relationship remain Open. R12 S26-AC57–59 supplies separate allowed, revoked, wrong-purpose/field and direct-request cases without adding a second role matrix to Engineering.

**Supersedes / Superseded By**

Supersedes only the older Operations-editor proposal. DEC-2026-077 role/purpose controls and DEC-2026-079 G-C12 campaign/list/send meanings remain; their historical text and authority are not rewritten.

**Remaining Open Items**

Exact permission identifiers, eligible per-template/field allowlists, approved content/locales/fallback, general App-Copy operational actors and actual implementation/provider/security evidence remain with their existing owners. This decision does not enable every sensitive template or new channel.

### `DEC-2026-086` - R12 Adoption And Verification-Only Coding Intake

| Field | Record |
| --- | --- |
| Date | `2026-12-10` |
| Status | Accepted — exact R12 documentary adoption; not product implementation or source-lock completion. |
| Primary owners | DOC-08, DOC-16 and DOC-22 retain their source responsibilities; Founder reserves Handoff adoption under DOC-00 and the canonical Documentation Development Workflow. |
| Affected documents | Exact R12 derivative and its external adoption/publication binding; the substantive source commit contains only DOC-08, DOC-16 and DOC-22. No implementation repository or lock is changed by this Publisher. |
| Substantive commit | `d21fa9299bd3ba71b05a46f4ae7daacc97e485bb` |
| Founder approval | Direct message `01a25f84-f016-70d0-b68c-3927288e9bd1`, turn `01a25f84-ef69-70c1-92aa-638da7e7f7ae`, manager chat `019fc168-240e-7111-a014-87dd83e4a7ce`, on 2026-12-10 HKT: adopt R12 and hand it to the existing Coding Manager to verify intake, without starting implementation. |

**Decision**

Adopt the immutable `CardMore-Rewrite-Handoff-2026-12-10-r12-review.zip`, **442981 bytes / 41 members**, SHA-256 **`39f8326c0ccc64e9253a37c07f31cac52053dcc80574b725d000eac82d07493b`**, bound to the exact reviewed three-source postimages and this actual substantive commit. Its internal pending-review wording and reviewed unpublished-postimage fields describe package preparation time; the later Founder adoption and actual publication binding are external records. Do not rewrite the reviewed ZIP/members/DCR to manufacture a new status snapshot.

Retain all 541 original AC payloads/classes/homes/order, 18 additional scoped S26-AC44–61 (559 total: 550 active, two provider-deferred and seven non-current), original supplementary cases, G-C12's 22 conditions/64 source cases, current 88-type policy, common Engineering and role-guide prefixes. Retain the fixed Design key `qR5IgCkoCRER3AQEyGGpH8`, version `2430830448777642987`, and unchanged Make. G20's reviewed text qualification/static render is not new native App/Figma proof.

**Rationale**

One exact adopted source package and its preserved ancestry provide a verifiable documentary intake while keeping publication, adoption, active lock ingestion and product implementation distinct.

**Alternatives Considered**

Mutating the approved archive to remove historical pending labels would create a different unreviewed identity. Treating its old preparation labels as current non-adoption would ignore the later direct Founder decision. Neither is used; preserve bytes and record the new authority externally.

**Consequences And Handoffs**

The Documentation Manager coordinates the authorized handoff after publication is verified. The existing Coding Manager is authorized to verify and perform the documentary intake, comparing Canonical versions, the exact ZIP/hash, existing source-lock and acceptance bindings. This Publisher neither changes nor claims to have changed the implementation source-lock. No Code-repository commit/push or product implementation is authorized by this documentation-publication task, and no Figma, roadmap, provider or native capability is changed. Do not report intake or implementation complete before its own evidence exists.

**Supersedes / Superseded By**

The package's preparation-time pending-adoption qualification is superseded only as a current delivery-state claim by the later Founder adoption. Original R11/package/lock history and all prior decision bases remain preserved; this Publisher does not switch the lock or retire historical evidence.

**Remaining Open Items**

Verified documentary intake and the controlled implementation-source binding remain work for the existing Coding Manager. All explicitly pending product/channel/template/technical choices and unperformed native/provider/old-client/operating tests remain as recorded in the adopted package. Publication/adoption does not promote any formal document to Approved, start implementation or establish production readiness.

### `DEC-2026-087` - Concise English And Readable Localization Keys

| Field | Record |
| --- | --- |
| Date | `2026-12-11` |
| Status | Accepted within the exact copy-quality scope; no language policy or implementation activation. |
| Primary owner | [DOC-07 §§5.4–5.5](../01-product/doc-07-content-disclosure-user-authorization-spec.md#54-copy-and-localization-quality) |
| Affected documents | DOC-07 5.4.0; R12-derived `data-security.md` §5.4/SEM-AC11–13 and the App guide's necessary placement/reference row. |
| Substantive commit | `08d51c201c3a11940f093a60cade9a672c051a49` |
| Founder approval | Requirement message `01a2610d-140f-7a10-8c86-18d7162a6524`; document confirmation/publication message `01a2612c-d88a-7cd2-900f-01e3ab6cae05`, turn `01a2612c-d7ae-7423-a0f0-c8ae084cfcbb`, manager chat `019fc168-240e-7111-a014-87dd83e4a7ce`. |

**Decision**

English must be concise and clear without losing required meaning, conditions, disclosure, actions or truthful known/unknown results. Prefer short English that remains single-line within existing button bounds and preserves the overall layout. If the shortest clear wording still does not fit, preserve necessary meaning and record the exact screen/button for review; an unresolved exception is not a pass or redesign permission.

Localization keys use short, plain-English descriptions of user-visible function, screen/step and text purpose, avoiding internal component/route names, excessive jargon and meaningless numbers. The three corresponding checks compare original owner meaning, exercise previously single-line buttons on a narrow supported phone and blind-review sampled copy-map keys without opening screens.

**Rationale And Alternatives Considered**

Readable wording and keys support maintenance without altering the existing interface or domain meaning. Long literal expression, shortening away disclosure, silently changing layout and names requiring internal code knowledge do not satisfy the accepted quality requirements. No library, syntax or language-selection alternative is selected from the supporting draft.

**Consequences And Handoffs**

DOC-07 retains quality ownership and ordinary copy retains its existing owner. Handoff shared requirements/acceptance carry the three checks. Engineering states only fixed-resource versus published-reader placement/responsibility and references the functional owner; no new Flow, architecture, role or functional AC is introduced there. Existing notification, publication and source-owned meaning remain unchanged.

**Supersedes / Superseded By**

None. This is a bounded addition, not a replacement of prior product, language, publication or acceptance policy.

**Remaining Open Items**

Final translations/Copy, actual narrow-phone and blind-key evidence, language options, default/precedence/fallback, persistence, additional languages and actual App/native/runtime evidence remain owned and unperformed/unselected as applicable. Document confirmation does not start extraction or implementation in this task.

### `DEC-2026-088` - Confirmed i18n Documentary Alignment And R13 Derivative

| Field | Record |
| --- | --- |
| Date | `2026-12-11` |
| Status | Accepted document delta/publication and existing Coding Manager alignment; exact derivative targeted verification and publication outcomes recorded separately. |
| Primary owners | DOC-07 retains copy-quality authority; Founder reserves documentary confirmation/publication under DOC-00 and the canonical Workflow. |
| Affected documents | One-source Canonical commit; the R13 four-member derivative/562-row companion and separate immutable confirmed plan input. No implementation-repository file is changed by this Publisher. |
| Substantive commit | `08d51c201c3a11940f093a60cade9a672c051a49` |
| Founder approval | Direct message `01a2612c-d88a-7cd2-900f-01e3ab6cae05`, turn `01a2612c-d7ae-7423-a0f0-c8ae084cfcbb`, manager chat `019fc168-240e-7111-a014-87dd83e4a7ce`: commit, push, merge and have the existing Coding Manager align the delivered scoped documents. |

**Decision**

Confirm the reviewed one-Canonical/two-Handoff-overlay/plan input and authorize its Canonical substantive plus immediate records-only publication through a normal non-force branch/PR/main merge. The existing Coding Manager performs documentary alignment after actual publication is verified. This Publisher does not change the code-repository plan, lock, index or code and does not start key extraction or new-language/fallback implementation.

The normal R13 derivative is `CardMore-Rewrite-Handoff-2026-12-11-r13.zip`, **448132 bytes / 41 members**, SHA-256 **`53df60e51017862c6cfc366a759cf4528e25d6e4d3f559b00346fc323373d858`**, bound to actual DOC-07 source commit `08d51c201c3a11940f093a60cade9a672c051a49`, its raw postimage and Git-blob hash. Its other 29 of 30 owner pins retain exact R12 objects and qualify prior capture-time labels against the published R12 source binding. Only the two reviewed overlays and necessary entry/source metadata differ; the other 37 members, 27 SVGs, other guides, fixed Design/Make and all supplementary cases remain exact. Preserve all original 559 formal payloads/classes/homes/order and add only SEM-AC11–13, totaling 562.

The complete confirmed plan input is handed over unchanged, SHA-256 `6f0781ff49629af7e1aa6143da52667060844d38eba4733cc2397914a6dd3fb4`. Its preparation-time pending wording is qualified by this later document confirmation; the Coding Manager aligns that status without adding scope, gates or dates. Pilot scope/sequence stays in that plan, not Canonical or Handoff functionality. M0–M8 scope/order/priorities and the original R12 archive/history remain.

**Rationale And Alternatives Considered**

One traceable successor and an external actual-publication binding preserve accepted content and ancestry. Rewriting R12, pretending the sealed capture already contains a future records/main SHA, changing the active lock from this documentation task, or importing the complete unapproved language draft would confuse documentary confirmation with intake or implementation; none is used.

**Consequences And Handoffs**

The R13 capture truthfully records local source commit, targeted verification/publication pending and R12 still active. Later real records/push/PR/merge and Coding Manager intake evidence supply the actual status externally without rewriting a sealed archive. The Documentation Manager coordinates the existing Coding Manager; no new chat, worktree or product implementation is created here. Source statuses remain Founder Working Baseline/Draft, not Approved.

**Supersedes / Superseded By**

The earlier scoped review-entry's pending document-confirmation state is superseded by the direct Founder instruction only for this document delta. R12/DEC-2026-086 remain valid historical/current-lock evidence until separately recorded intake; no prior ID, rule or test history is deleted or reused.

**Remaining Open Items**

Targeted package/records verification, actual records commit, push/PR checks/main merge and documentary intake must be evidenced, not inferred. Existing language/Copy/publication questions and unperformed native/runtime/translation/key-sample tests retain their owners. This decision does not itself complete active-lock alignment, begin extraction or establish readiness.

### `DEC-2026-089` - Fixed UI Locales And Business-Versioned Category Names

| Field | Record |
| --- | --- |
| Date | `2026-12-11` |
| Status | Accepted within the fixed-UI/business-content and Category scope; documentary publication and verification/intake authorized, not implementation. |
| Primary owners | [DOC-07 §5.6](../01-product/doc-07-content-disclosure-user-authorization-spec.md#56-fixed-interface-text-and-configurable-business-content); [DOC-05 §3.1.1](../01-product/doc-05-master-prd-feature-requirement-index.md#311-accepted-launch-bill-category-inventory); [DOC-22 §17.1](../08-qa-release-operations/doc-22-admin-management-dashboard-operations-workflow.md#171-execution-boundary-for-an-owner-authorized-setting). |
| Affected documents | DOC-05 9.0.0 §§3.1.1/19(2), DOC-07 6.0.0 §§5.6/17.1, DOC-22 6.0.0 §17.1; R14 `data-security.md`, `bills-rent.md`, `admin.md` and necessary existing entry/source metadata. |
| Substantive commit | `c5837376e83a0853fd79a7013d89f663a01d45c0` |
| Founder approval | Accepted A instruction in Coding Manager turn `01a263b9-5603-7063-a2f8-e6de96185142`, message `01a263b9-65d6-7332-82dd-240f5702a3e5`; exact three-source publication, substantive plus necessary records-only commit, non-force push/normal main merge and successor Handoff delivery in Documentation Manager turn `01a263fa-43c6-73c2-a941-467510bfcc40`, message `01a263fa-454e-7800-93c9-8d6d0bcfd0f7`, chat `019fc168-240e-7111-a014-87dd83e4a7ce`. |

**Decision**

Fixed interface text uses App locales. Admin-maintained configurable user-facing content uses its owner's three-language business version. User input and legal/original names retain their data rules. For new or edited Category display-name content, Traditional Chinese seeds editable Simplified Chinese, staff supplies English and all three complete variants publish together through the existing one Confirm Publish. Publish staff-edited Simplified as edited; later conversion cannot silently overwrite it. The approved example is `會計費用 / 会计费用 / Accounting fees`, not approval of translations for all initial Categories.

The App selects the corresponding variant from the same effective business version without a per-Category App translation-table update for an addition or rename. Old Bills retain Category ID, bound version and original recorded name; cross-language display uses only confirmed variants of that bound version, never the latest name. Otherwise authorized retirement-only of unchanged legacy single-language names does not require translation/backfill.

One publication still has current authorization, complete atomic effect, original receipt, audit/version history, exact replay and unknown-result recovery, with no extra Save Draft, publication-reason field or approval gate. Catalogue/language changes alone do not create a Declaration, payment eligibility or source Archive. C1/G1/G2, Evidence, risk, financial authorization and other labels/formal-Copy/notification permissions retain their owners.

**Rationale And Alternatives Considered**

Use one source for fixed interface text and one business-owned version for configurable names, rather than a second independently maintained per-Category App mapping. This permits effective business publication without a new App update for each name while preserving historical identity. Substituting today's name, silently translating/backfilling old records, forcing translation before a legacy retirement-only action, or treating this scope as a universal CMS/global fallback decision is not accepted. No library, schema, broad language-policy or implementation alternative is selected here.

**Consequences And Handoffs**

The actual substantive commit changes only the three formal owners above; statuses, owners, reviewers and approvers remain unchanged. Three selected Specialist reviews, one consolidated correction batch and affected closure, independent Whole-Draft/final-byte review, fresh independent Stage 9 and scoped Stage 10–13 validation passed before this commit. S08-AC01, S11-AC01 and S27-AC06–08 extend the agreed cases; all 562 IDs/classes/homes/order and the other 557 complete payloads remain. S27-AC09–11 and SEM-AC11–13 remain exact.

The assembled successor `CardMore-Rewrite-Handoff-2026-12-11-r14.zip` is **458250 bytes / 41 members**, SHA-256 **`89b5bc4b4c3f3e6137b3d8edb76de4c08991760c34288a58080165aad09a4c88`**. Its 562-definition companion index is SHA-256 `daf127aad16987c263a14bcd01adf2c99ac2382c023fcc5f1d3d79151f484e08`. It replaces only the three reviewed domain members and necessary `start-here.md` / `canonical-review-source.json` metadata; all other 36 members, four Engineering guides, 27 SVGs, supplemental cases and fixed Design/Make references retain exact R13 bytes. All 30 raw/Git source pins are verified, three advance and 27 pin objects retain original capture provenance. The ZIP binds only the known local source commit at seal; later actual verification, records/push/PR/main and intake outcomes are supplied externally, not invented or written back into sealed bytes.

The original adopted R13 ZIP (`53df60e51017862c6cfc366a759cf4528e25d6e4d3f559b00346fc323373d858`) and implementation lock remain intact. After verified Canonical publication, the Documentation Manager sends R14 to the existing Coding Manager for documentary verification/intake only. The Publisher changes no implementation-repository archive, lock, index, plan or code. Necessary intake must be independently recorded; implementation-repository commit/push, extraction and product implementation are not conferred by this Canonical publication instruction.

**Supersedes / Superseded By**

Qualifies the Category display-name exclusions in prior DOC-05 §§3.1.1/19(2) and extends DEC-2026-083's catalogue contract only within this scope. DOC-07 §17.1's eligible already-approved App-Copy capability remains separately bounded, not a competing editor for fixed UI or business values. DEC-2026-087 copy-quality requirements and DEC-2026-088 / immutable R13 ancestry remain intact. Earlier review-only/publication-pending authority is superseded only by the direct Founder publication instruction; capture-time package status is historical, not a claim that later publication/intake already occurred.

**Remaining Open Items**

Historical single-language versions without confirmed translations remain Open with Product / category owner and Content unless specifically evidenced original handling applies. No new global default/precedence/fallback, persistence or additional-language activation is selected. Other initial translations, real translation/narrow-phone/blind-key/runtime/enforcement/operating evidence and unrelated existing professional/technical inputs remain owned and unperformed or unconfirmed. Targeted independent package/records verification, records commit, remote publication and documentary intake are subsequent outcomes to evidence. No document is promoted to Approved; no Figma or implementation work begins.


### `DEC-2026-090` - Created Transaction Identity And Independent Confirmation

| Field | Record |
| --- | --- |
| Date | `2026-12-16` |
| Status | Accepted within adopted 4C; actual local source commit verified, remote publication not yet asserted. |
| Primary owner and handoffs | DOC-09 §§17.1–17.3; DOC-17/18 handoffs |
| Substantive commit | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| Founder approval | Founder adoption/publication: Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, turn `01a27c6c-3b77-7883-9b5d-8963b44c199c`, user `01a27c6c-4918-7970-b010-03ed398f82f6`. Date below is source-commit/record date, not an invented underlying decision date. |

**Decision**

Create CardMore 交易編號 with the concrete transaction, including eligible own-zero. Preserve Checkout 交費／交租申請編號, sent 商戶參考, returned echo and provider-native 平台參考編號 separately. Confirmed Payment uses the successful transaction number without another Payment ID, but its accepted evidence/result/amount/time/Applications remain immutable independent facts. Original query/replay retains identity; a genuine new charge needs applicable new identity and authorization. Duplicated/late/conflicting observations cannot create a second same-Leg success.

**Rationale And Alternatives Considered**

Separating identity from confirmation avoids treating the latest reference/response as success or inventing a provider submission for internal zero.

**Consequences And Handoffs**

The actual local source commit implements the reviewed 34-file scope, without formal Approved-status promotion. Domain, DOC-20 and traceability ownership and original history remain. R14/index/lock, code/Figma/roadmap and external guides are unchanged. Records verification/commit and remote push/PR/CI/normal merge/main sync remain subsequent evidence; separate 4D is neither performed nor adopted here.

**Supersedes / Superseded By**

Earlier active per-actual-Submission numbering/second-identity premise only; historical attempts, mappings and other confirmation/late/capacity controls remain.

**Remaining Open Items**

DOC-17/Engineering/Security retain provider/environment correlation, actual API/verification and execution evidence.

### `DEC-2026-091` - Confirmed Principal Volume And Cohort Analysis

| Field | Record |
| --- | --- |
| Date | `2026-12-16` |
| Status | Accepted within adopted 4C; actual local source commit verified, remote publication not yet asserted. |
| Primary owner and handoffs | DOC-02 §§17.1–17.2; DOC-22; DOC-20 §4.8 |
| Substantive commit | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| Founder approval | Founder adoption/publication: Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, turn `01a27c6c-3b77-7883-9b5d-8963b44c199c`, user `01a27c6c-4918-7970-b010-03ed398f82f6`. Date below is source-commit/record date, not an invented underlying decision date. |

**Decision**

Transaction Volume/TPV counts each applicable formally confirmed original-principal portion once by confirmation time, including qualified partial/cross-month/own-zero. Effective refunds/adjustments/bank returns remain separate. Distinguish per-confirmed-transaction, fully-completed-application-cohort and whole-period unique-payer averages; never sum monthly unique users. Retain the three adopted rates, registration-instant-based 30 days, complete-month churn and later return without rewriting old cohorts. Fees/benefits/actual charge/MDR/net/bank facts and unknown versus zero remain distinct.

**Rationale And Alternatives Considered**

One source-qualified confirmation grain supports consistent chart/table/detail and avoids excluding confirmed partial principal or substituting bank-arrival/full-application counts.

**Consequences And Handoffs**

The actual local source commit implements the reviewed 34-file scope, without formal Approved-status promotion. Domain, DOC-20 and traceability ownership and original history remain. R14/index/lock, code/Figma/roadmap and external guides are unchanged. Records verification/commit and remote push/PR/CI/normal merge/main sync remain subsequent evidence; separate 4D is neither performed nor adopted here.

**Supersedes / Superseded By**

Conflicting staff-demo full-application-only Sales expectations and average/cohort ambiguity, not Payer Statistics or accounting recognition.

**Remaining Open Items**

DOC-02/17/18/21/22 retain actual temporal eligibility/source mapping/coverage and accounting evidence; CAC/CRM and named exports remain unenabled.

### `DEC-2026-092` - Authorized Payout Arrangement And Cheque Handling

| Field | Record |
| --- | --- |
| Date | `2026-12-16` |
| Status | Accepted within adopted 4C; actual local source commit verified, remote publication not yet asserted. |
| Primary owner and handoffs | DOC-10 §§6–7.2; DOC-09 snapshot; DOC-22 §§11/21.3 |
| Substantive commit | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| Founder approval | Founder adoption/publication: Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, turn `01a27c6c-3b77-7883-9b5d-8963b44c199c`, user `01a27c6c-4918-7970-b010-03ed398f82f6`. Date below is source-commit/record date, not an invented underlying decision date. |

**Decision**

Change a permitted payout arrangement in the authorized transaction workplace after current checks and explicit Payer confirmation for specified old unpaid work. Transaction360 is read-only. Preserve original authorization and one effective arrangement per principal. Qualified partial principal may proceed independently. Actual cheque number/leading zeroes/date, sign/dispatch/pause/resume/controlled void and clearance/debit remain separate. Manual/import recognition uses the same original bank fact with qualified XLS/CSV and preserved qualified XLSX; unknown/unmatched work investigates the original rather than creating a payment.

**Rationale And Alternatives Considered**

Protect immutable destination authority without a direct 360/Add-Cheque conversion bypass or blanket rejection of independently eligible principal.

**Consequences And Handoffs**

The actual local source commit implements the reviewed 34-file scope, without formal Approved-status promotion. Domain, DOC-20 and traceability ownership and original history remain. R14/index/lock, code/Figma/roadmap and external guides are unchanged. Records verification/commit and remote push/PR/CI/normal merge/main sync remain subsequent evidence; separate 4D is neither performed nor adopted here.

**Supersedes / Superseded By**

Conflicting full-application-only and direct 360/Add-Cheque conversion expectations only; prior rent/Evidence/payment/destination rules remain.

**Remaining Open Items**

DOC-17/10/Finance retain actual bank/book/number/format/date/sign/clearance and original-cheque-ineffectiveness evidence; no bank setup or schema is invented.

### `DEC-2026-093` - Selected Transaction Refunds And Linked Payout Retry

| Field | Record |
| --- | --- |
| Date | `2026-12-16` |
| Status | Accepted within adopted 4C; actual local source commit verified, remote publication not yet asserted. |
| Primary owner and handoffs | DOC-11 §§10–12; DOC-10 §16.1; DOC-13 §11 |
| Substantive commit | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| Founder approval | Founder adoption/publication: Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, turn `01a27c6c-3b77-7883-9b5d-8963b44c199c`, user `01a27c6c-4918-7970-b010-03ed398f82f6`. Date below is source-commit/record date, not an invented underlying decision date. |

**Decision**

Authorized Finance selects the original transaction for partial/full principal-only or principal-plus-fee refund, without forced across-card pro-rata. Fee defaults proportionally with authorized adjustment bounded by remaining refundable fee. Ordinary refund waives only a separate reason input, not exceptional evidence/audit. Partial restores no coupon/code use; qualifying full retains original same-transaction/expiry/once/source conditions, other-card/external non-restoration and actual-only zero correction. Separate initial failure, post-success bank return and actual user refund. Authorized revalidated original payable may return Ready in a normal new batch, linked to its exact prior result, never another Payment/TPV or competing use of principal.

**Rationale And Alternatives Considered**

Permit the accepted selected-transaction scope while retaining actual-money limits and immutable confirmation; approval/return/unknown cannot stand in for money returned or safe retry.

**Consequences And Handoffs**

The actual local source commit implements the reviewed 34-file scope, without formal Approved-status promotion. Domain, DOC-20 and traceability ownership and original history remain. R14/index/lock, code/Figma/roadmap and external guides are unchanged. Records verification/commit and remote push/PR/CI/normal merge/main sync remain subsequent evidence; separate 4D is neither performed nor adopted here.

**Supersedes / Superseded By**

Earlier whole-card/no-within-card-partial/default-all-card-allocation qualifiers only; original text/IDs/results remain historical. No new reward/channel/restoration policy.

**Remaining Open Items**

DOC-11/10/17/Finance retain actual permitted rail/batch/manual/reconciliation evidence and other window/liquidity/accounting/chargeback/earning-clawback policy; company discount/unused face value is not cash.

### `DEC-2026-094` - Original Funds Controls And No Advance

| Field | Record |
| --- | --- |
| Date | `2026-12-16` |
| Status | Accepted within adopted 4C; actual local source commit verified, remote publication not yet asserted. |
| Primary owner and handoffs | DOC-10 §§5/10.1/13/16.1; DOC-22 |
| Substantive commit | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| Founder approval | Founder adoption/publication: Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, turn `01a27c6c-3b77-7883-9b5d-8963b44c199c`, user `01a27c6c-4918-7970-b010-03ed398f82f6`. Date below is source-commit/record date, not an invented underlying decision date. |

**Decision**

F-C01 governs manual formal money/company-receipt system-status exceptions with all affected items and two different authorized people. F-C02 permits ordinary eligible one-Finance evidence-backed work, without another bank-reviewed checkbox. F-C03 requeries each original applicable receipt or actual company-funds/readiness basis at effective-file issue and the last real CardMore-controlled relevant action. No advance: missing/conflicting funds need investigation/new evidence or a specifically authorized exception then revalidation. Qualified small platform-fee differences may use a human reason/example such as 平台差異, not a compulsory new enum or arbitrary short-receipt override.

**Rationale And Alternatives Considered**

Keep ordinary work, exceptional formal correction and original-basis checks separate; approval, discount responsibility/download or a fictional bank-site check is not cash.

**Consequences And Handoffs**

The actual local source commit implements the reviewed 34-file scope, without formal Approved-status promotion. Domain, DOC-20 and traceability ownership and original history remain. R14/index/lock, code/Figma/roadmap and external guides are unchanged. Records verification/commit and remote push/PR/CI/normal merge/main sync remain subsequent evidence; separate 4D is neither performed nor adopted here.

**Supersedes / Superseded By**

Additional ordinary bank-review tick and inferred discretionary advance/general release only. Valid independently funded own discounts and explicit distinct-human exceptions remain.

**Remaining Open Items**

DOC-10/17/Finance retain actual receipt/allocation/bank/provider and controlled-handoff/old-file evidence. Manual follow-up cannot invent bank effectiveness.

### `DEC-2026-095` - Multiple Processing Banks And Independent Payout Facts

| Field | Record |
| --- | --- |
| Date | `2026-12-16` |
| Status | Accepted within adopted 4C; actual local source commit verified, remote publication not yet asserted. |
| Primary owner and handoffs | DOC-10 §§7/10–13; DOC-07; status-display/glossary |
| Substantive commit | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| Founder approval | Founder adoption/publication: Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, turn `01a27c6c-3b77-7883-9b5d-8963b44c199c`, user `01a27c6c-4918-7970-b010-03ed398f82f6`. Date below is source-commit/record date, not an invented underlying decision date. |

**Decision**

Permit multiple enabled Processing Banks/company accounts with independently qualified formats, distinct from Receiving Banks, retaining manual files/portals. Keep confirmed Payment, applicable company receipt, issued/已出賬 at effective formal file or formal cheque issue, and arrived/已到賬 independent. Electronic arrival needs Processing Report AND company-bank evidence; cheque completion needs clearance AND debit. Issue/mail does not discharge outstanding or establish actual outflow. Preserve dates, partial/unknown/failure/return facts and original historical label meaning; normal full arrival needs no extra completion switch.

**Rationale And Alternatives Considered**

Replace a single-bank assumption and conflated issue/execution/arrival without claiming a bank/API enabled or forcing every case through one status field.

**Consequences And Handoffs**

The actual local source commit implements the reviewed 34-file scope, without formal Approved-status promotion. Domain, DOC-20 and traceability ownership and original history remain. R14/index/lock, code/Figma/roadmap and external guides are unchanged. Records verification/commit and remote push/PR/CI/normal merge/main sync remain subsequent evidence; separate 4D is neither performed nor adopted here.

**Supersedes / Superseded By**

Active single-company-bank, one-source-completion and extra-completion premises only. Historical completed Home outcomes remain actual arrival.

**Remaining Open Items**

DOC-17/10/Finance retain actual bank/account/format/reference/calendar/T-origin/cutoff/sign/tolerance/date proof; no new API/rail/SLA or App Copy.

### `DEC-2026-096` - Independent Batch IDs And Safe Regeneration

| Field | Record |
| --- | --- |
| Date | `2026-12-16` |
| Status | Accepted within adopted 4C; actual local source commit verified, remote publication not yet asserted. |
| Primary owner and handoffs | DOC-10 §10.1.1; DOC-22 §21.3; latest Generate Batch supplement |
| Substantive commit | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| Founder approval | Founder adoption/publication: Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, turn `01a27c6c-3b77-7883-9b5d-8963b44c199c`, user `01a27c6c-4918-7970-b010-03ed398f82f6`. Date below is source-commit/record date, not an invented underlying decision date. |

**Decision**

Each new batch has an independent Batch ID, not Batch Version; bank-format/rule/source versions remain. 重新生成整批 atomically activates the safely specified replacement and internally invalidates named old batches; failure preserves originals. 只生成新增交易 selects only currently Ready unoccupied items, including qualified authorized retries, preserving other batches. Preview retained/added/removed/changed scope and totals; no silent reselection, empty batch or duplicate principal. Unselected Ready stays Ready and cutoff does not release occupancy. Unknown/cannot-exclude-upload originals are queried, not replaced/resubmitted. Redownload/lost reply retrieves the original; no upload attestation/manual Submitted marker or fictional recall.

**Rationale And Alternatives Considered**

The later supplement supersedes void-first and mutable-batch proposals while preserving one effective arrangement and honest external-file limits.

**Consequences And Handoffs**

The actual local source commit implements the reviewed 34-file scope, without formal Approved-status promotion. Domain, DOC-20 and traceability ownership and original history remain. R14/index/lock, code/Figma/roadmap and external guides are unchanged. Records verification/commit and remote push/PR/CI/normal merge/main sync remain subsequent evidence; separate 4D is neither performed nor adopted here.

**Supersedes / Superseded By**

Conflicting earlier D1 payout §§2–4 void-first/same-batch-version mutation only; independent safe void, original files and legitimate source versions remain.

**Remaining Open Items**

DOC-17/Finance require real format/reference/cutoff and downloaded-old-file non-use evidence. No automatic bank API, uploaded-amount total or bank proof from download.

### `DEC-2026-097` - Purpose-Bound Staff Work Exports And Operation Audit

| Field | Record |
| --- | --- |
| Date | `2026-12-16` |
| Status | Accepted within adopted 4C; actual local source commit verified, remote publication not yet asserted. |
| Primary owner and handoffs | DOC-22 §§4–6/19/21–22; DOC-15 §9.4; DOC-19 `CTRL-19-004` |
| Substantive commit | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| Founder approval | Founder adoption/publication: Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, turn `01a27c6c-3b77-7883-9b5d-8963b44c199c`, user `01a27c6c-4918-7970-b010-03ed398f82f6`. Date below is source-commit/record date, not an invented underlying decision date. |

**Decision**

Carry all 32 PRD work groups/129 original UAT dispositions and actual operational defaults, distinct from illustrative bank/sample data. Check current actor/purpose/object/field/action, direct URL/API/count/download and actual caller return. 360 is read-only. Named operational Operations/Management reads, specified-user CS, relevant-transaction Finance and aggregate/approved-deidentified Analytics CSV are separate purposes; named cohort export/CAC/CRM remain deferred. ID is not searchable; combined last4 is not identity proof. Operation audit is expressly authorized IT/existing administrator only, not all Management/departments. Preserve six families/multi-role/Management grants, lawful CS reveal/copy, exact-three-field Marketing lists, bank files, system-content and G-C12 permissions.

**Rationale And Alternatives Considered**

Provide actual usable staff work without role combinations, summaries/360/exports/technical access expanding authority. One multi-role person is not two humans or a generic assignment system.

**Consequences And Handoffs**

The actual local source commit implements the reviewed 34-file scope, without formal Approved-status promotion. Domain, DOC-20 and traceability ownership and original history remain. R14/index/lock, code/Figma/roadmap and external guides are unchanged. Records verification/commit and remote push/PR/CI/normal merge/main sync remain subsequent evidence; separate 4D is neither performed nor adopted here.

**Supersedes / Superseded By**

Old broad department/Management audit access, blanket Analytics-CSV deferral and conflicting staff-demo write/permission expectations only. Lawful case history and existing roles/purposes remain.

**Remaining Open Items**

DOC-15/19/22 and technical owners retain exact mechanisms and actual enforcement/update/source evidence; no new role, named export, notification recipient or raw-data authority.

### `DEC-2026-098` - Declarative Clients And Reusable Engineering Contracts

| Field | Record |
| --- | --- |
| Date | `2026-12-16` |
| Status | Accepted within adopted 4C; actual local source commit verified, remote publication not yet asserted. |
| Primary owner and handoffs | DOC-16 §§4.3–4.8/6–9/15; DOC-20 §4.9; four finalized 14-Dec guides |
| Substantive commit | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| Founder approval | Founder adoption/publication: Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, turn `01a27c6c-3b77-7883-9b5d-8963b44c199c`, user `01a27c6c-4918-7970-b010-03ed398f82f6`. Date below is source-commit/record date, not an invented underlying decision date. |

**Decision**

App/Admin separately define declarative transitions and bundled local UI Schema. One shared pure TypeScript Runtime writes each independent run/visit/child/return. Composition binds; host/Renderer/components present; Module owns Query/draft/original operation/private API; Session identity and Workspace browse context stay separate. Rebuilt Admin uses Tabler only. Rust named public operations/owner-private writes govern effects; one coordinator may use bounded public participants in a necessary shared-local transaction, not private cross-owner SQL/external atomicity. Preserve Access/Staff, justified data/attribution, actual DB/function/trigger authority, correlated Queries/private transient input, safe replay versus new command and durable original work/actual-dispatch fencing. Positive/negative/reverse-writer/consumer proof is distinct from documentation CI.

**Rationale And Alternatives Considered**

Carry all four reusable guides and remove competing UI-first/Astryx/parallel-step responsibilities, retaining the cohesive modular core rather than inventing schemas/services/security constants.

**Consequences And Handoffs**

The actual local source commit implements the reviewed 34-file scope, without formal Approved-status promotion. Domain, DOC-20 and traceability ownership and original history remain. R14/index/lock, code/Figma/roadmap and external guides are unchanged. Records verification/commit and remote push/PR/CI/normal merge/main sync remain subsequent evidence; separate 4D is neither performed nor adopted here.

**Supersedes / Superseded By**

Earlier active UI-first/module-next-step/Astryx and categorical shared-local-transaction ban only. Historical provenance, old R14 guides, external handoffs and valid compatibility/product controls remain.

**Remaining Open Items**

Engineering/Data/Security/QA retain actual implementation/tool versions/DB/grants/dispatch/native/provider evidence. External guides stay unchanged; later4D is a candidate conversion, not runtime acceptance.

### `DEC-2026-099` - Retired Home Shortcuts And More Management

| Field | Record |
| --- | --- |
| Date | `2026-12-16` |
| Status | Accepted within adopted 4C; actual local source commit verified, remote publication not yet asserted. |
| Primary owner and handoffs | DOC-06B; DOC-05/06 family; DOC-15; DOC-22 §18.1; route register/maps |
| Substantive commit | `ee556f81dd62f8a845f0fb225c66793464bdd0cf` |
| Founder approval | Founder adoption/publication: Coding Manager chat `01a1e3e1-1abf-7852-8026-d2ebd7fefefe`, turn `01a27c6c-3b77-7883-9b5d-8963b44c199c`, user `01a27c6c-4918-7970-b010-03ed398f82f6`. Date below is source-commit/record date, not an invented underlying decision date. |

**Decision**

Retire active Home eight-shortcut grid/final More entry and More order/visibility/default/save/restore/preference management. Preserve MORE-ROOT, prior text/records/map tree and exact SVG/Design as historical/qualified references. Independent bottom CardMore actions, Me/Checkout/services, Home utilities/Notice/Hot Offer/Upcoming/Recent and destination gates remain, with no replacement layout or new Me Receipts row. Preserve original R14 S14-AC12–14 IDs/payload/class/history; their old effective basis is retired for the later source-qualified successor, not erased or silently adopted through the lock.

**Rationale And Alternatives Considered**

Apply the exact retirement without keeping obsolete entries, deleting destination features or inventing replacement navigation.

**Consequences And Handoffs**

The actual local source commit implements the reviewed 34-file scope, without formal Approved-status promotion. Domain, DOC-20 and traceability ownership and original history remain. R14/index/lock, code/Figma/roadmap and external guides are unchanged. Records verification/commit and remote push/PR/CI/normal merge/main sync remain subsequent evidence; separate 4D is neither performed nor adopted here.

**Supersedes / Superseded By**

Prior active Home/More part of DEC-2026-017 and identified DOC-05/06/15/22/register/map rules. Earlier records remain append-only history; other placements/targeting/services are unchanged.

**Remaining Open Items**

No replacement visual/layout is selected. Code/R14/562 index/lock/fixed Design stay unchanged; separate 4D may prepare R15 only after verified publication, not adoption or implementation.

### `DEC-2026-100` - CardMore Documentation Development Workflow

| Field | Record |
| --- | --- |
| Date | `2026-12-18` |
| Status | Accepted; actual local substantive commit verified. Remote publication remains separately evidenced. |
| Primary owner | [CardMore Documentation Development Workflow](../documentation-system/payplus-documentation-development-workflow.md), §§3.1, 6.1–6.3 |
| Affected document | [CardMore Parallel-Agent Documentation Procedure](../documentation-system/payplus-parallel-agent-documentation-procedure.md), §§5, 5.1, 6.4 |
| Substantive commit | `bbaee6386362f97b22253311e91e3294641068ac` |
| Founder approval | Founder accepted A+B+C and explicitly authorized publication of the reviewed source pair with its necessary records-only follow-up on `2026-12-18`. This records the actual source commit, not a future records or merge SHA. |

**Decision**

- Concise role-specific supplied packets retain complete original sources, accepted decisions, necessary history and actor continuity. Removing duplicated non-required narrative does not establish inherited-context/cache control, purge history, permit retained-actor replacement or authorize settings changes.
- Complete assigned reading may use bounded segments, but actual missing ranges and necessary context must be recovered. Existing receipts distinguish personal reading, qualified same-actor prior coverage, third-party support and unread scope. Prior coverage is not an automatic current verdict; a visible tail, hash, Manager summary or peer PASS cannot establish personal reading or independent judgment. No permanent reading register is introduced.
- Existing DoR and first-freeze reconciliation cover decisive owner/version/location and applicable engineering capability, format, producer-consumer and legacy-exception facts where they determine meaning, examples or acceptance. Applicability/version/decision evidence, not arrival time alone, distinguishes a previously applicable fact from a genuinely new decision. The actual final Draft must retain that reconciliation. DOC-00 precedence, current Founder authority and existing correction/closure or earlier-stage routing remain; no engineering sign-off is added. Unrelated valid owner-backed Open/TBD does not block independent authorized work, while material completeness gaps cannot be reported complete.

**Rationale And Alternatives Considered**

Reduce avoidable duplicate supplied material and late source-fidelity corrections without weakening mandatory sources, complete Draft/diff inspection, actor continuity, dual lenses, independent judgment, batched findings/corrections, affected closure, additional independent whole-Draft/final-byte review or fresh Primary Review. Unconditional duplicate packets, actor clearing/replacement for savings, a permanent reading register and an extra engineering approval gate were not adopted.

**Consequences And Handoffs**

The actual two-file source commit implements W1–W4 and P1–P3. Workflow version advances from 2.0 to 2.1 with the date updated; its Production Ready status and historical v2.0 baseline sentence remain. Procedure receives no invented metadata framework. Source titles, paths and ownership remain unchanged. Three complete selected Specialist reviews, independent whole-Draft/final-byte review, fresh Stage9 and integrated validation passed with no finding. The actual staged two-path diff and Git blobs matched the approved frozen text before commit; raw CRLF and committed LF are distinguished.

**Supersedes / Superseded By**

Expands the previous generic authoritative-input readiness bullet and clarifies packet/reading/source-reconciliation mechanics at their existing owners. No lifecycle role, gate or domain rule is retired. All earlier decision records and their historical index state remain unchanged.

**Remaining Open Items**

No accepted-scope documentation blocker remains. Operational savings, cache/truncation experiments and usage-log recomputation were not performed; no savings quota, rollback or settings authority is created. Independent records verification, the immediate records-only commit, non-force branch push, draft-to-ready PR, actual final-head Documentation validation CI, normal merge and safe local-main fast-forward remain subsequent publication evidence. Original DOC-16/DOC-20 WIP, foundation ZIP, R16/Handoff, source locks, product and settings are excluded and preserved.

### `DEC-2026-101` - DOC-19 - Security, Tokenization, Authentication & Admin Control Specification

| Field | Record |
| --- | --- |
| Date | `2026-12-21` |
| Status | Accepted bounded CF-0054 requirements; actual local source commit verified. Formal Draft/Founder Working Baseline statuses remain unchanged. |
| Primary owner | [DOC-19 - Security, Tokenization, Authentication & Admin Control Specification](../07-security-access-control/doc-19-security-tokenization-authentication-admin-control-spec.md), §§1–2, 5.1, 7–9 |
| Affected owners | DOC-05/06/06B/06D/07/09/15/16/20/22/23; AGENTS, docs README, Open Questions Register and DOC-07 Specialist Guide. Exact16 paths/versions are in the [corresponding changelog](../changelog/changelog.md#2026-12-21---doc-19---security-tokenization-authentication--admin-control-specification). |
| Substantive commit | `91e474bb1c2dbe73e821b6169c5069bae743e647` |
| Founder approval | CF-0054 execution/publication, coordinating thread `01a28a79-c504-7710-819f-ba971e1bf591`, turn `01a294ea-67be-7310-8d99-a1e31522c0a8`, user `01a294ea-683d-7463-a00b-ff338bb13c3f`; current December21 selections and later same-scope clarifications control older suggestions. |
| Publication capture | This entry follows real local C1, not a future records/merge SHA. Independent records check/commit and remote PR/CI/merge/main-transition results remain separately evidenced subsequent actions. |

**Decision**

Adopt only DOC-19 Section 5.1's recorded controls and conditions: actual protected-key use tied to current native human verification; device-key possession rather than a copied identifier; attestation required for the particular hardware/per-use property actually relied upon; all-staff new interactive password+Authenticator TOTP; short-lived device-bound mobile credentials and rotation on each successful renewal if Refresh Tokens are used; envelope encryption through a replaceable backend KMS interface with unchanged authorized query capability and zero encryption-added human actions; OIDC/equivalent short-lived identity before the first cloud deployment, including test cloud; and actual AI-tool authority isolation. Platform-integrity services and RLS remain later/conditional. No unselected provider, algorithm, numeric lifetime, physical representation or recovery entitlement is inferred.

PIN and enabled eligible biometrics are alternatives, not cumulative prompts. Ordinary eligible renewal/authority checking is silent; device possession, per-operation human proof, actual attested property, App integrity and payer consent remain distinct. Preserve current account/device/login generation, original-operation recovery, conditional successor issuance, concurrency/lost-reply versus abnormal reuse and both revocation orders. Staff authentication does not grant Staff/business permission, impose TOTP on every ordinary action or turn a one-person operation into dual control. Original privacy reveal/Copy proofs, Payment Passcode/current policy choice/applicable challenge/explicit consent and true different-human exceptions remain under their owners. No biometric payment or lost-channel self-service shortcut is created.

Common Engineering uniquely holds complete daily seven protections and R01–R06; ordinary development and ordinary independent review do not routinely read the protection appendix. Mechanism changes read the affected appendix and a full rebuild owner reads four mains plus appendix. Canonical architecture/acceptance assign responsibilities and distinguish Security Verification, Protection Verification, document-reading evidence and actual implementation/platform results; this does not replace the Documentation Development Workflow or install product check names into the documentation repository.

**Rationale And Alternatives Considered**

Replace the old unqualified security-mechanism deferral only where current Founder selections now exist, without losing neutral invariants or proper source ownership. The earlier MVP WebAuthn suggestion is replaced by adopted all-staff TOTP with post-MVP Passkey/actual external-prerequisite qualification. Conditional Refresh Token use requires binding and rotation, not an inferred either/or choice. Query narrowing, plaintext convenience copies, new decrypt workflows, extra routine prompts and an additional daily manual are not adopted. Preserve the legitimate positive, required rejection/recovery and independently observable proof/effect distinctions rather than treating a callback, signature, final page or successful report as authority.

**Consequences And Handoffs**

The actual C1 contains exactly16 reviewed source paths; all committed blobs equal the reviewed CRLF postimages after only Git-LF filtering. DOC-16 0.9.0 and DOC-20 2.7.0 publication bodies derive from published0.7/2.5 plus CF-0054 only. Prior unadopted0.8/2.6 raw work and pending semantic projection remain separately preserved, not published by this commit. All existing status/owner/reviewer/approver values and historical version rows remain.

Three same-purpose Canonical acceptance statements have explicit before/after trace: SEC19-AC-010 and the two DOC-06D Fast Login/Reset bullets. They do not authorize rewriting R16's566 original formal rows. The initial joint-review correction batch closed two findings through DOC-16's two operative scope clauses and the OQ freshness date. Separate WDR evidence-carrier and Primary history-count defects were corrected without changing those reviewed bodies or old seals. The valid314-line Domain carrier and corrected74-row evidence are external QA, not additional committed source files or test executions.

After actual normal publication, provide the registry all43 published source pins from the original40/current16 union, with actual commits/Git blobs/versions/status and separate reviewed-raw/logical-equivalence evidence. Never use physical WIP or a pending projection as published authority. Domain bodies/registry, four Engineering mains plus Protection, entry/index and the single R17 package retain their assigned disjoint ownership; no final R17 adoption/package/implementation is asserted here.

**Supersedes / Superseded By**

Partially answers OQ-19-001 and replaces the old blanket deferral only for expressly selected controls. Narrows the dependent cumulative Fast Login/current-looking deferred-provider Reset expressions without changing their original purposes. Earlier authorizations, source versions, decision records and all remaining Open boundaries stay preserved; this is not a global legacy terminology or history rewrite.

**Remaining Open Items**

HK$3000 whole/per-card and principal/actual-charge basis; unchanged Split-policy checkbox repetition; expanded no-password/lost-channel recovery; actual external anti-phishing prerequisites; DPoP/KMS/provider/protocol/parameters and real native/backend/DB/cloud/operating evidence; prior Finance/Promotion choices. No ISO/PCI/compliance, security-effectiveness, readiness, protection rebuild, cold-reader experiment, operational test or savings claim follows from this source commit. Subsequent records-only commit, non-force branch push, draft/ready PR, exact final-head Documentation validation, normal merge and guarded local-main/WIP transition need their actual evidence. Registry/index/source-lock, product/v3/code/Figma, settings, R16 and final R17 ZIP are not changed by this record.

### `DEC-2026-102` - DOC-16 - Technical Architecture Specification

| Field | Record |
| --- | --- |
| Date | `2026-12-21` |
| Status | Accepted bounded Mobile UI architecture and observable acceptance amendment; actual local substantive commit verified. Formal Draft/Founder Working Baseline statuses are unchanged. |
| Primary owner | [DOC-16 - Technical Architecture Specification](../06-engineering/doc-16-technical-architecture-spec.md), §§2.5, 4.3, 15 and 16 |
| Affected acceptance owner | [DOC-20 - Testing, UAT & Go-Live Checklist](../08-qa-release-operations/doc-20-testing-uat-golive-checklist.md), §4.9 |
| Substantive commit | `86bfc3ea7eaa3c9eb6916ba53e05ccde902f8267` |
| Founder approval | The Founder directly adopted both complete Canonical candidates and the integrated Handoff and authorized the substantive plus necessary records-only commits, non-force push, PR, successful CI and normal merge, followed by Coding Manager intake only. The Documentation Manager verified and delegated that current authority; no absent native message identifier is invented here. |
| Publication capture | C1 has parent `ad0642ad0e7997a3c7b964565039b619f4e0a978` and exactly the two owner paths. This entry records the real source SHA, not a future records/merge SHA. Push, PR, hosted CI, merge, final R18 binding/archive and intake have not been performed at this records-writing capture. |

**Decision**

- Keep one governed local Schema/Renderer per end. Mobile has one generic native presentation capability library and pure-description business assembly; Admin retains its separate Tabler, Page/table/form and private presentation responsibilities. Flow, Shared Flow Runtime, Module, Session and Server retain their decision, progression, identity and write authority. Legitimate generic component/shell and Module functions are not prohibited by descriptor purity.
- Reuse by actual purpose, protection, units/version, inputs/outputs, focus, accessibility, state and allowed/prohibited effects, not design names, counts or appearance. Screen, constrained Group/slots and optional nonempty/nonnested pure-description reuse preserve equivalent expansion, stable object identity, necessary content and real reachable users or evidenced independent maintenance. Four style responsibilities and omitted-only per-property inheritance retain named permission limits and instance isolation. Preview may use production capabilities; formal entries cannot depend on preview/test/generated presentation output or a parallel page shortcut.
- DOC-20 owns independently sourced recognizable-control to intent and actual effects: lawful baseline, isolated negative, first intended rejection/reason, allowed and forbidden effects and restoration. Equivalent language/legal ordering are positives; omissions, unjustified disablement, misbinding and wrong-object effects are negatives. Source-qualified visual/interaction/cross-instance/responsive evidence remains separate from architecture/function results, unknown Design and unverified execution. Query, command and unique-effect counts remain owner-defined.
- Concrete placement, names, syntax, numeric examples and the twelve supplemental UI counterexamples remain Engineering, not a new Canonical code tree, fixed Design value or twelve formal product ACs. Original seven protections, R01–R06/two rounds, same-version non-author/signing/four checks and existing business/security boundaries remain.

**Rationale And Alternatives Considered**

Reconcile the applicable previously pending Schema/Renderer, pure-data reuse and recognizable-control principles against the published architecture and the confirmed Mobile direction, rather than automatically adopting old pending work or copying engineering implementation details into Canonical. Reject a competing Mobile business-specific React layer, nested/executable description, screen-specific Renderer policy, parallel Preset/page path, implementation-generated oracle, arbitrary style/tolerance and extra approval/account requirement. Preserve the Admin model and all legitimate positive paths rather than enforcing a blanket component/function ban or treating every unavailable action as a defect.

**Consequences And Handoffs**

The actual C1 delivers DOC-16 **0.10.0 Draft** and DOC-20 **2.8.0 Founder Working Baseline**. Owners, reviewers, approvers, original formal criteria and all previous history rows remain; old unadopted 0.8/2.6 entries are explicitly historical. The applicable prior pending principles are now deliberately integrated under this approval, not swept into the source commit unreviewed. Full original physical-P backups remain exact; current source files are the approved publication postimages, not those old P bytes.

Three complete selected reviews and affected closures, independent whole-Draft/final-byte WDR and fresh Primary passed the substantive amendment. The original four packaging/reference findings and the later evidence-link finding were actually closed. Publication-expression normalization received its own Governance correction closure, final-byte WDR and bounded Primary verification; original failed captures remain preserved. Actual two-path staging independently matched all 128 tree entries and both reviewed source texts after the sole CRLF-to-LF transformation, not raw-byte equality. Documentation review does not prove native, visual, guard, business or hosted CI effectiveness.

Original 566 formal payloads/IDs/status/home/order, supplements, seven protections and exact Common/App guide bodies remain. The integrated Handoff content adopted from the a190 archive is source history for later closeout, not an already generated R18 release. The next existing family revision is R18; final bindings must use actual published Git streams after normal publication, keeping old ad064 and unpublished-postimage identities historical. No final R18 ZIP/hash, active source lock or intake result is asserted. The [corresponding changelog](../changelog/changelog.md#2026-12-21---doc-16---technical-architecture-specification) records the exact two delivered paths and checks.

**Supersedes / Superseded By**

Replaces only the earlier operative Mobile all-business-React-block placement and the pending no-relocation premise where incompatible with the confirmed pure-description boundary. The later explicit two-owner authority supersedes the architecture decision's earlier no-Canonical scope restriction only for this amendment. Earlier versions, records, source hierarchy, Admin responsibilities and unrelated Open matters remain; no historical record is rewritten.

**Remaining Open Items**

Unfixed Revamp/Library and final Design; two responsive arrangement candidates, 200%/support limits; App §5.2 reconfirm/return uncertainty; actual code/checker/project migration, native/visual/accessibility/business/guard/platform evidence; and all existing Finance/Promotion/security/product questions retain their owners. No new rule, permission, operating-effectiveness, certification or readiness claim resolves them. Immediate records verification/commit, non-force push, draft-to-ready PR, actual final-head Documentation validation, normal merge/main sync, real R18 binding/final ZIP and Coding Manager intake remain subsequent evidence. Product code, Figma, roadmap, settings and phase02 are not authorized or started by this record.

### `DEC-2026-103` - DOC-16 - Technical Architecture Specification

| Field | Record |
| --- | --- |
| Date | `2026-12-29` |
| Status | Accepted bounded Library qualification and acceptance amendment; actual local C1 exists. Formal Draft/Founder Working Baseline statuses are unchanged. |
| Primary owner | [DOC-16 - Technical Architecture Specification](../06-engineering/doc-16-technical-architecture-spec.md), §4.3 |
| Affected acceptance owner | [DOC-20 - Testing, UAT & Go-Live Checklist](../08-qa-release-operations/doc-20-testing-uat-golive-checklist.md), §4.9 |
| Substantive commit | `d461e7ebcf11467dae0e761933b6c5bdc43993ca` |
| Founder approval | Coding Manager turn `01a2c01b-08f1-7413-bd5c-4d43de9cefe8`, user `01a2c01b-0985-78a1-8467-e6bd8c2a45a7`: adopted the exact three Canonical sources and latest Assets Handoff, authorized source/necessary-records publication and subsequent formal R19 packaging, not product implementation or phase02. |
| Publication capture | C1 parent `3245c1657c5c1b0d0d1f3917f5e98c9e1b723386`; exactly three owner paths. Records commit, push, PR, CI, merge/main sync, final R19 and intake remain subsequent actual evidence. |

**Decision**

Block is a fixed display definition with external values and independently optional Component/Group, under one named, nonempty pure Schema/Composition/Renderer description. Preserve both ordinary actual-reuse and independent-maintenance paths with genuine formal users. Add only an independently traceable explicit Founder-designated shared-standard path before business Screens. Author registration, aliases/copies/Group wrapping, fake consumers and post-integration disconnection cannot create or downgrade qualification.

Library acceptance uses actual protected production source, the governed isolated path, build, lawful positive, specified negative, restoration and same-version non-author evidence. Later genuine business caller/data/version/object/action/effects are separate. Pure display is tested in its actual restricted parent without inventing commands or merging voucher-face and View/Claim/Redeem objects. Existing safeguards remain; these requirements are not executed results.

**Rationale And Alternatives Considered**

Permit the expressly designated Library work without opening an author-created prebuilding exception. The former exclusively formal-user prerequisite cannot satisfy the adopted early path; a broad registry waiver, preview/import-only proof or fake business Screen was not accepted. Ordinary qualified extraction remains lawful, and Library evidence cannot stand in for real business wiring.

**Consequences And Handoffs**

C1 delivers DOC-16 **0.11.0 Draft** and DOC-20 **2.9.0 Founder Working Baseline**; the separate pager decision is DEC-2026-104. Their reviewed publication labels/history qualifiers change no accepted rule, owner, status or old history row. Original material-content reviews and fresh publication-status/byte-equivalence review remain separately attributable; actual source staging passed independent three-path/tree/Git-LF verification before C1.

The adopted derivative scope includes Common/App Library and portable zero-private-repo-access delivery requirements and the latest generic Assets §5.4 clarification. Fixed local resources, authorized Server images, restricted private files and examples retain their original rights/binding/evidence boundaries. These guide bodies are not files in C1. Formal R19 must use the latest adopted Assets parent and actual published C1/C2/merge identities after publication; no final ZIP/hash or active v3 lock is asserted here. Original 566 raw criteria, supplemental identities, 2008 trace meanings, UI-01–12, daily seven/R01–R06/two rounds and same-version review/signing/check requirements remain.

**Supersedes / Superseded By**

Partially supersedes DEC-2026-102 only where its exclusive formal-user premise would forbid explicit early designation. Both ordinary paths and all other architecture, security, privacy, operation and evidence rules remain. Earlier records and their original omissions are not rewritten.

**Remaining Open Items**

Unfixed Design, 200%/support limits, actual asset rights/transferability, App §5.2 reconfirmation ambiguity and actual Library/business/native/remote-image/6C/hosted evidence remain with their owners. This record grants no implementation, access, outward distribution, v3 intake or 4C/02 authority. Subsequent C2/PR/CI/merge/R19 results require their real receipts.

### `DEC-2026-104` - DOC-06B - Navigation, IA & Route Taxonomy

| Field | Record |
| --- | --- |
| Date | `2026-12-29` |
| Status | Accepted bounded Offer/Referral pagination amendment; formal Founder Working Baseline status is unchanged. |
| Primary owner | [DOC-06B - Navigation, IA & Route Taxonomy](../01-product/doc-06b-navigation-ia-route-taxonomy.md), §5.16.2 |
| Substantive commit | `d461e7ebcf11467dae0e761933b6c5bdc43993ca` |
| Founder approval | Same verified adoption/publication authority recorded in DEC-2026-103. |
| Publication capture | Real local C1 only; no future records/PR/CI/merge/R19 or Code-intake result is asserted. |

**Decision**

Multi-item Offer/Referral carousels support page numbers/arrows and tappable dots/active pill, preferring page-number/arrows where the applicable Figma Design calls for them without inventing a new fixed Design version. Zero hides, one stays static, and multiple items retain current position/total, accessible navigation and original item/context return. The retained Entrance contract, Home/S14 timing/interaction/reduced-motion and all ranking/pricing/eligibility/entitlement truth remain unchanged.

**Rationale And Alternatives Considered**

Replace the active dots-only constraint with both adopted presentation forms. Do not force the new preference onto independent Entrance/Home contracts or treat presentation as a new business gate, motion architecture, route or benefit.

**Consequences And Handoffs**

C1 delivers DOC-06B **8.2.0 Founder Working Baseline**. Its original candidate history row is capture-qualified, not erased or presented as the current adoption state. DOC-06D K15/M67 already maps compatible zero/one/multiple and return/source boundaries without a pager-shape constraint, so no dependent owner edit is required. The approved S21 derivative adds adjacent coverage under the unchanged S21-AC01 identity; no formal criterion is added or rewritten. Normal R19 source binding follows actual publication under the same boundary as DEC-2026-103.

**Supersedes / Superseded By**

Replaces only the operative Offer/Referral dots-only presentation restriction. No independent Entrance/Home policy, business owner, route, prior historical record or unresolved Design choice is retired.

**Remaining Open Items**

Applicable final Design, actual native/accessibility/presentation evidence and all existing business/implementation limits remain unverified. Neither this record nor the future documentation package starts 4C/02 or performs Code intake.

### `DEC-2027-001` - Instance Binding Architecture And Cross-Time Acceptance

| Field | Record |
| --- | --- |
| Date | `2027-01-01` — Hong Kong publication-record date, not an inferred Founder approval timestamp |
| Status | Accepted bounded Instance Binding documentation amendment; Draft/Founder Working Baseline statuses are unchanged. |
| Primary architecture owner | [DOC-16](../06-engineering/doc-16-technical-architecture-spec.md), §4.3 |
| Observable acceptance owner | [DOC-20](../08-qa-release-operations/doc-20-testing-uat-golive-checklist.md), §4.9 |
| Affected route-presentation owner | [DOC-06B](../01-product/doc-06b-navigation-ia-route-taxonomy.md), §5.7 |
| Substantive commit | `095fed9d96e5fe8f5e754b71b5ef17046cbb643b` |
| Source identity | C1 parent `e9c54809500edc1c229def56afa2f62b6c03c28d`; tree `737337f2dcf72480e99e54c42a1adaccfe0eddae`; subject `docs: define scoped instance binding and valid activation`; exactly three Canonical paths, 42 insertions / 15 deletions. |
| Founder approval | Coding Manager turn `01a2cd96-89f6-7410-a78b-3e714f8c00f5`, user `01a2cd96-8baf-7023-b0c1-f7fd6ac53ce7`: adopted CF-0066 and the two named inherited guide corrections, authorized scoped Canonical publication followed by formal successor Handoff delivery. No product implementation, phase02, Figma or access grant follows. |
| Capture boundary | The real source C1 contains only the three owner paths. This is its necessary immediate records-only follow-up; later PR, CI, merge/main sync, formal successor package and engineering intake require actual evidence. |

**Decision**

Separate reusable definition, business record and each presentation instance. Bind each valid activation to its original authorized target and relevant visit/work/identity/content basis through the existing single Schema, Composition, host, Renderer and Shared Flow Runtime. Legal repeated records at distinct sites and same-name intents retain one receiver per activation, without parent/other-row guessing, duplicate ambiguous identity, fake display work or a new binding layer. Harmless redraw/language/order preserves local state; invalidated contacts, replies or returns cannot affect replacement work.

Authorized same-target browsing may read the latest lawful state. Original consent/confirmation/history and already-sent uncertain results retain their existing owner-defined content/version and recovery duties; no universal confirmation, background-data freeze, new API/table or authorization policy is added. DOC-20 requires independently expected visible/a11y control→object→intent→actual effects across time, with lawful neighbors, isolated relevant failure, correct first boundary and restoration. Query, command and unique-effect counts remain distinct. DOC-06B clarifies that a fresh complete existing interval starts only after the last applicable carousel pause ends; default/configuration, Offer truth, destinations, manual interaction and motion remain unchanged.

**Rationale And Alternatives Considered**

The existing record/intent and stale-work rules needed an explicit per-use/temporal contract and observable evidence. Reject array-position/global-selected-target substitution, silently transferring confirmation to new values, premature release while another pause remains, all-disabled false positives and unrelated-error interception. Preserve the existing authority and legal neighboring behaviors rather than creating another layer or reopening business decisions.

**Consequences And Handoffs**

C1 delivers DOC-16 **0.12.0 Draft**, DOC-20 **2.10.0 Founder Working Baseline** and DOC-06B **8.3.0 Founder Working Baseline**. Current publication-maintenance dates and adoption qualification are synchronized; every historical candidate row and source date remains. The accepted CF-0066 full reviews/closure/WDR/Primary and the bounded Step7 source/postimage checks retain their own actual evidence and limits. Original 566 formal payloads/IDs/classes/homes/order, 150 supplements/seven contexts, 2,008 trace homes, 27 diagrams and protected Engineering/UI rows remain; these are preservation facts, not product test passes.

The two guide corrections concern only the Admin comparison table's Mobile cell and the App Button example's platform-valid/original-binding activation wording. They are not source files in C1. The formal successor Handoff follows the actual merged Canonical Git streams and corrected guide bytes, preserving R19 and the CF-0066 history. Coding Manager owns merged engineering/Library/asset binding, v3 intake and outer reading/coding editions; unknown engineering identities are explicit pending fields, not reasons to fabricate a release pin or copy a private repo.

**Supersedes / Superseded By**

Clarifies only the affected client binding/cross-time evidence and aggregate-pause expressions. Existing domain/security authorities, formal acceptance identities and earlier decision records are not retired or rewritten. Earlier candidate wording remains capture-time history, not a competing current publication state.

**Remaining Open Items**

App §5.2 Reconfirm/review, final Design/200%/native/read-screen/provider/business evidence and other owner-backed Open remain. Local CF-0065 665/665 across 51 suites (648 old+17 new), B interruption and D's later replay are scoped local evidence, not five final signatures, hosted four-check success, native/product UAT or a merged release. Actual Canonical PR/CI/merge, successor archive integrity, final merged engineering/asset generation and receiver validation require subsequent receipts; no outward transmission or new permission is performed by this record.
