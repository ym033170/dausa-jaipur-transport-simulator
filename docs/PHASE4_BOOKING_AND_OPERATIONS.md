# Phase 4 — Booking and Daily Operations

## Included in this prototype
- Booking request form with pickup/drop locations, travel date/time, service type, quantity, demo fare and preferred vehicle.
- Booking register for requests created in the current browser profile.
- Pending, Approved and Rejected states.
- Founder/authorised human manager approval controls; no automatic AI approval.
- Basic input checks and visible simulation-only notices.
- Browser-local persistence for this phase's booking register.

## Important limits
- All requests and fares are fictional. No real customer, payment, reservation, dispatch, driver notification or vehicle allocation is created.
- Data is stored locally in the browser and is not shared or synchronised across devices. It is not a secure multi-user database.
- Existing sample dashboard bookings are demonstration examples. This phase does not connect them to the new request register.
- A production release will need secure login and roles, server-side database, audit history, privacy/security review, payment and messaging integrations where appropriate, and real operational procedures.

## Human approval rule
Every new request starts as Pending. Only a person using the approval controls can change it to Approved or Rejected. AI does not make the final decision.
