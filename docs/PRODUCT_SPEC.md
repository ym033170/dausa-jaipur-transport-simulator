# Product Specification

## Purpose
Create a realistic virtual transportation-company simulator for Dausa and Jaipur, operated through simple visual screens.

## Approved baseline
| Item | Setting |
|---|---|
| Company | Dausa + Jaipur Transportation Company Pvt Ltd. |
| Starting capital | ₹1,00,00,000 (simulated) |
| Currency | INR (₹) |
| Platforms | Website and mobile app |
| Booking approval | Founder or authorised human manager |
| Simulation | Realistic virtual business |

## Main modules
1. Founder dashboard: simulated cash, revenue, expenses, profit/loss and alerts.
2. Bookings: route, date, capacity, fare estimate and approval history.
3. Fleet: virtual vehicles, capacity, availability and maintenance.
4. Routes and schedules: Dausa–Jaipur service planning.
5. Finance: simulated transactions, budgets and reports.
6. 3D operations view: fleet and transport environment.
7. AI assistant: forecasts and suggestions only; human oversight remains mandatory.

## Booking rule
Every new booking begins as Pending approval. Only the Founder or an authorised human manager can approve or reject it. AI must never approve bookings autonomously. Record the decision and approver.

## Financial rules
All values are simulated and denominated in INR. Every transaction must include date, category, amount and description. Dashboard totals must eventually be calculated from transaction records. Demo values must be clearly labelled.

## First prototype scope
Responsive dashboard with company identity, simulated capital, summary cards, pending booking approvals, fleet overview and route overview. This prototype uses browser-local demo state only; it is not a production backend.

## Future requirements
Authentication, role-based permissions, persistent database, mobile packaging, 3D engine, real maps, deployment and security testing are separate future milestones.
