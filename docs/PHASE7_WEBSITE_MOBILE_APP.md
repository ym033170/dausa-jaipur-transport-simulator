# Phase 7 — Website and mobile app experience

## Added
- `app.html`: responsive Customer, Driver and Founder views.
- Customer request form saves pending demo bookings to the same browser storage used by the Founder dashboard.
- Driver view shows only bookings approved by the Founder/authorised manager. A sample driver can mark an approved trip On trip or Completed.
- Founder quick links to approvals, fleet, accounts and the 3D-style depot.
- Web app manifest, service worker and app icon for an installable Progressive Web App (PWA) on supported browsers.

## Try it
1. Open `app.html` on the deployed HTTPS website.
2. Submit a demo request in Customer view.
3. Open the Founder dashboard and approve or reject it.
4. Return to the app, select Driver and view approved demo trips.
5. On a supported phone, use the browser's install/add-to-home-screen option.

## Limitations
This remains a front-end prototype. Views share browser storage only in the same browser profile/device. There is no real login, secure role access, central database, multi-device sync, payment, SMS/email, dispatch, GPS or production hosting configuration. Do not enter real customer, driver or financial information. The manager retains final booking approval. PWA service workers require HTTPS; GitHub Pages provides HTTPS once configured.
