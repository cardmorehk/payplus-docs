<a id="payplus-offers-rewards-and-referral-route-map"></a>
# CardMore Offers, Rewards, and Referral Route Map

Status: Current discussion reference
Owner: DOC-06B / DOC-13
Last updated: 2026-12-03

```mermaid
flowchart TD
  NAV["Bottom navigation Offers"] --> OFFERS["OFFERS-ROOT"]
  HOME["Home Hot Offer"] --> OFFERDETAIL["OFFER-DETAIL"]
  OFFERS --> OFFERDETAIL
  OFFERS --> CARDLIST["OFFERS-CARD-LIST"]
  OFFERS --> PAYPLUSLIST["OFFERS-PAYPLUS-LIST"]
  OFFERS --> PARTNERLIST["OFFERS-PARTNER-LIST"]
  CARDLIST --> OFFERDETAIL
  PAYPLUSLIST --> OFFERDETAIL
  PARTNERLIST --> OFFERDETAIL

  OFFERS -->|"Header My Rewards"| REWARDS["REWARDS-ROOT"]
  REWARDS --> REWARDDETAIL["REWARD-DETAIL"]
  CHECKOUT["PAYMENT-CHECKOUT"] -->|"View reward details"| REWARDDETAIL
  REWARDDETAIL -. "Return without changing checkout selection" .-> CHECKOUT

  SHORTCUT["Dashboard Referral shortcut"] --> REFERRAL["REFERRAL-ROOT"]
  ME["ME-ROOT"] --> REFERRAL
  OFFERDETAIL -. "Referral-program action" .-> REFERRAL
  REFERRAL --> REFLIST["REFERRAL-REWARDS-LIST"]
  REFLIST --> REFDETAIL["REFERRAL-ENTITLEMENT-DETAIL"]
  REFDETAIL --> CLAIM["REFERRAL-REWARD-CLAIM"]
  CLAIM --> REWARDDETAIL

  REFLINK["Referral deeplink / QR"] --> REGISTER["AUTH-REGISTRATION"]
  REGISTER -. "Post-create Done/identity/Later flow: see Authentication map" .-> AUTHFLOW["Owned authentication handoff"]
  REGISTER -. "Confirmed eligible account creation with valid code only" .-> ATTRIBUTION["Referral attribution record"]
  ATTRIBUTION -. "Progress later visible" .-> REFERRAL
```

Offers remains discovery, Rewards manages issued instruments and Referral preserves qualification/entitlement/claim identities. Current root/child composition and header/filter/search/carousel behavior follow DOC-06B Section 5.16; source/category/status remain independent. Restricted/Soon are conditions, no Rewards featured module or mandatory detailed campaign filters are added, and the seven-day default remains owner-controlled. Browse unassigned qualification differs from named issued Use/usage expiry. Ordinary access/copy/external return does not prove merchant redemption; route-1's separate confirmed activation consumes one opening opportunity and restores only its original display window, never a new one or assumed merchant `Used`.

The same existing detail hosts that confirmation; no new route/node/edge is introduced. Routes 1/2 show actually issued account coupons in My Rewards; route 3 enters one direct code in the existing Checkout and creates no entitlement/coupon. Formal claim/issue—not earning—consumes issuance quota, including Referral; show actual issued expiry under preserved usage rules. Checkout selection/Close and activation/unknown recovery preserve the actual originating caller and original operation under DOC-06B/DOC-13. This route projection supplies no pricing, confirmation, machine status or permission rule. DOC-02/DOC-13 settle CardMore's actual own-benefit cost; DOC-09 Section 17.3 owns valid same-Leg one-Payment recognition from actual positive-card or eligible original own-zero confirmation, committed Target/allocations and original-result recovery. DOC-10 separately owns actual funds/Settlement/Payout evidence; no fake provider/bank result or unprovided merchant liability follows from a route/quote/discount.

Manual optional referral code may be corrected/cleared before confirmed creation; incoming deeplink/QR stays non-editable and completed attribution immutable. Sharing alone creates no recipient/attribution. Masked friend progress is its owned child presentation, not another stable destination. `HOME-ROOT` is reached through the owned post-create/return contract, not a direct unconfirmed registration edge. Current state and original caller/claim identity are preserved; partner/native/growth parity remains an implementation limit, not new policy.
