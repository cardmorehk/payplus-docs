<a id="payplus-promotion-engine-structure"></a>
# CardMore Promotion-Engine Structure

Status: Business-structure reference

Owner: DOC-13

Last updated: 2026-12-03

This diagram duplicates the promotion-engine structure defined in DOC-13 for convenient visual reference. DOC-13 remains the authoritative source. If this file conflicts with DOC-13, DOC-13 prevails.

```mermaid
flowchart TD
    ENGINE["Unified Growth and Promotion Engine"]

    GENERAL["General Promotion"]
    REFERRAL["Referral Program"]
    MEMBERSHIP["Membership / Loyalty Program"]

    CAMPAIGNS["Each context contains Campaigns"]
    OFFERS["Each campaign contains Offers"]
    COLLECTIONS["Discovery Membership<br/>Card, CardMore and/or Partner<br/>Featured / Hot placement flag"]
    RULES["Rule Sets<br/>Eligibility, qualification, entitlement and limits"]
    DECISION{"Benefit Decision"}

    CARD_CANDIDATES["Eligible Payment-Method-Sensitive<br/>Card Offers per payment card / funding leg"]
    BEST_CARD["Auto-Select One Card Offer<br/>Highest user value"]
    USER_INSTRUMENT["One Self-Selected Checkout Slot<br/>Issued coupon or direct code on one designated Leg"]
    CHECKOUT["Promotion Quote<br/>Apply stacking, caps, quotas and final calculation"]
    REWARD["Issue Reward<br/>Coupon/voucher quota at formal issue<br/>Miles keeps its owned fulfilment"]
    PARTNER["Partner Fulfilment<br/>Configured method and verified result<br/>Opening is not merchant redemption"]

    ENGINE --> GENERAL
    ENGINE --> REFERRAL
    ENGINE --> MEMBERSHIP

    GENERAL --> CAMPAIGNS
    REFERRAL --> CAMPAIGNS
    MEMBERSHIP --> CAMPAIGNS

    CAMPAIGNS --> OFFERS
    OFFERS --> COLLECTIONS
    OFFERS --> RULES
    RULES --> DECISION

    DECISION --> CARD_CANDIDATES
    CARD_CANDIDATES --> BEST_CARD
    BEST_CARD --> CHECKOUT
    DECISION --> USER_INSTRUMENT
    USER_INSTRUMENT --> CHECKOUT
    DECISION --> REWARD
    DECISION --> PARTNER
```

Each general-promotion, referral, or membership context may contain multiple campaigns. Each campaign may contain multiple offers. An offer may combine multiple rule groups and conditions and may belong to multiple discovery collections without duplicating the underlying Offer ID.

For each payment card or split-payment funding leg, only one eligible payment-method-sensitive Card Offer applies. CardMore automatically selects the highest approved user value. DOC-13 Sections 4.5 and 6 define the separate self-selected slot: one issued route-2 coupon or route-3 direct code on one designated Leg, using that Leg's minimum/cap. Automatic Card Offers do not occupy it. CardMore bears the actual applied amount of its own accepted benefit, not unused face value; accepted Offer/sponsor/terms, not code origin, define that scope. DOC-09 Section 17.3 consumes valid benefit and genuine positive-card or eligible original own-zero confirmation for the same Leg/one Payment and principal-only Applications. A quote/discount alone is not confirmation; DOC-10 separately requires actual source-qualified funds/Settlement/Payout evidence. No company Payment duplicate or fictional provider/bank result is implied.

The three Coupon/Voucher business routes are merchant-original codes issued for external use, CardMore-issued Checkout coupons, and CardMore codes handed to merchants for direct Checkout use. Route 3 skips entitlement/issue. Earning, including Referral, preserves terms but reserves no issuance place; successful formal issue consumes that quota once and fixes actual coupon issue/expiry. Named settings only start a draft; historical results trace exact published Offer terms. Route-1 first confirmed activation fixes one original display window and consumes its opening opportunity, not evidenced merchant redemption. Existing generic paths and graph topology above are retained; this adds no service, table, machine state or merchant capability. Full rules and `GC10-01` to `GC10-28` remain with DOC-13/DOC-20, not this projection.

This is a business-structure diagram, not an app navigation map. DOC-06B and `routes/payplus-offers-rewards-referral-route-map.md` separately govern how users discover offers, manage issued rewards, and enter referral functions.
