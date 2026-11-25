<a id="payplus-entrance-and-authentication-route-map"></a>
# CardMore Entrance and Authentication Route Map

Status: Current discussion reference
Owner: DOC-06B
Last updated: 2026-11-24

This map projects DOC-06B Sections 5.0.1–5.0.2/5.0.4–5.0.6. Start and the temporary public choice sheet are actions/presentation, not routes; AUTH-LOGIN is the existing evaluation, not an interstitial. Public Start remains; qualifying cold restart automatically opens existing Login PIN after bootstrap/authority checks without Start/chooser. Same-eligible-session live-process background under three minutes returns to original context after safety revalidation without routine PIN; at/over three minutes existing lock rules apply. Process death within three minutes remains cold. Missing configured PIN and invalid/foreign context are not admitted; independent assurance, remasking/secret clearing, actual caller and no-effect return remain. OTP tabs, registration checks, Done and Later remain internal views/results. New Done/Home identity callers are direct; other activation callers retain their orchestration and canonical verification/passcode parentage.

```mermaid
flowchart TD
  LAUNCH["App entry / foreground / Log Out"] -->|"Cold/public entry or Log Out"| ENTRANCE["ENTRANCE-ROOT<br/>static Splash; public Start or qualifying automatic PIN; bootstrap/authority gates remain"]
  LAUNCH -. "Warm live process; same eligible session; under 3 minutes; safety revalidate original caller; no routine PIN; required lock/assurance still applies" .-> TARGET
  LAUNCH -. "Warm live process; same eligible session; at/over 3 minutes; original caller only after current authority and required existing lock/PIN handling" .-> TARGET
  ENTRANCE -->|"Start: public / ineligible context"| CHOICES["Login / Create choices<br/>temporary sheet, not a route"]
  CHOICES -. "Close / backdrop: same Splash" .-> ENTRANCE
  CHOICES -->|"Log In"| LOGIN["AUTH-LOGIN<br/>current evaluation, no interstitial"]
  CHOICES -->|"Create Account"| REGISTRATION["AUTH-REGISTRATION"]
  ENTRANCE -->|"Automatic: qualifying cold restart after bootstrap/authority checks; no Start"| LOGIN
  LOGIN -->|"Qualifying existing PIN context"| FAST["AUTH-LOGIN-FAST<br/>eligible remembered Login PIN / previously enabled biometric"]
  LOGIN -->|"Public / ineligible Log In"| FULL["AUTH-LOGIN-FULL<br/>current Phone / Email OTP; provider work deferred"]
  PROMOTION["ENTRANCE-PROMOTION-DETAIL<br/>retained independent contract; no current Splash caller"]
  FAST -. "Approved recovery context only" .-> RECOVERY["AUTH-RECOVERY"]
  FULL -. "Separately applicable approved recovery entry" .-> RECOVERY
  FAST --> RETURN["Current protected-return resolver"]
  FULL --> RETURN
  RETURN --> HOME["HOME-ROOT"]
  RETURN --> TARGET["Warm: validated original caller/context<br/>Login: permitted protected destination"]
  REGISTRATION --> REGCHECKS["Current Phone registration views<br/>verified phone; required email proof<br/>matching Login PIN then Terms<br/>future provider branches deferred"]
  REGCHECKS -->|"Confirmed account creation only"| DONE["Account Created Done<br/>internal registration result"]
  DONE -->|"Start Verification"| IDENTITY["IDENTITY-VERIFICATION<br/>shared child; canonical parent ACCOUNT-PROFILE"]
  IDENTITY -. "Actual Done caller: Back / refreshed return" .-> DONE
  DONE -->|"Later"| LATER["One confirmation"]
  LATER -->|"Confirm"| HOME
  LATER -. "Dismiss / Escape" .-> DONE
  HOME -->|"New-user identity-only prompt"| IDENTITY
  IDENTITY -. "Actual Home caller: return" .-> HOME
  PROTECTED["Blocked financial / other permitted activation caller"] --> ACTIVATION["ACCOUNT-ACTIVATION<br/>see activation map"]
```

`AUTH-RECOVERY` is one route with internal screens and states. Its capability evaluation, Outcome, and Resolution Strategy do not create additional route nodes. A permitted resolution may continue or restart Recovery, redirect to an available login method, wait for a controlled condition, hand off to Support, or stop as Recovery Not Permitted.

Current Phone/email proofs remain purpose/recipient/attempt/revision/step-bound; view-only ordinary tab switching does not invalidate them. Unknown send/create checks the original operation. Provider contracts remain deferred, not globally retired; no current routine user Two-Step or customer Update Identity entry is created by retained history. Static Splash has no animation obligation, while genuine session/bootstrap and every financial, Evidence, risk and authorization gate remains.
