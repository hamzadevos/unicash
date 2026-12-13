# UniCash – University Card-Based Cash Access System (Prototype)

ICT Semester Project – Fatima Shehzadi (BSEE26043), Electrical Engineering
Instructor: Sir Abdul Wahab · Proposal date: 30/11/2026

A web-based **simulation** of a campus cash-access kiosk. A university card ID identifies the user,
a PIN authenticates them, and a simulated wallet balance can be withdrawn within limits.
**No real money, bank accounts, cards or PINs are used.**

## Run it
Open `index.html` in any modern desktop browser. No installation or server needed.
Data is kept in the browser's localStorage (use "Reset all demo data" in the admin panel to restore the samples).

## Demo accounts
| Card ID | Role | PIN | Notes |
|---|---|---|---|
| BSEE26043 | Student | 1234 | PKR 12,000, daily limit 5,000 |
| BSEE26010 | Student | 1234 | PKR 800 (try an over-balance request) |
| TCH-0007 | Teacher | 1234 | PKR 45,000, daily limit 15,000 |
| BSEE26099 | Student | 1234 | Deactivated (lost-card demo) |
| ADM-0001 | Administrator | 9999 | Admin panel |

## Requirement coverage
| Req. | Where |
|---|---|
| FR-01 Registration | Admin → Register user |
| FR-02 Card identification | Card screen (simulated tap / typed ID) |
| FR-03 Second authentication | PIN screen; lock after 3 wrong attempts |
| FR-04 Roles | student / teacher / admin screens |
| FR-05 Balance display | User dashboard |
| FR-06, FR-07 Withdrawal and validation | Balance, daily limit and per-transaction limit checks (`DB.withdraw`) |
| FR-08, FR-09 Records and balance update | `transactions` store, updated on approval |
| FR-10 History | "My transaction history" |
| FR-11 Administration | Activate / deactivate / unlock, set limits, view all transactions |
| FR-12 Confirmation | Approved / rejected receipt with reference number |
| Auditability | Admin → Audit log (sign-ins, withdrawals, admin actions) |

## Structure
```
index.html      Screens (card, PIN, user dashboard, admin)
css/style.css   Styling, responsive layout
js/db.js        Simulated database layer (users, wallets, transactions, audit log)
js/app.js       Interface logic and workflow
tests/          Automated tests (jsdom)
docs/           System design and test report
db/schema.sql   Relational schema
```

## Documents
- `docs/system-design.md` – actors, use cases, workflow diagram, data design, security decisions
- `db/schema.sql` – SQLite/MySQL schema for the data model
- `docs/test-report.md` – results of the 24 automated test cases (`npm i jsdom && node tests/run-tests.js`)

## Extra features added beyond the base requirements
Lost-card reporting, admin PIN reset and unlock, editable per-transaction maximum, duplicate-submission protection, service-unavailable handling, audit log.

## Suggested manual test cases
1. Valid withdrawal (BSEE26043, 1000) → approved, balance falls, appears in history.
2. Amount above balance (BSEE26010, 1000) → rejected "Insufficient balance".
3. Amount above daily limit (BSEE26043, 5000 twice) → second rejected.
4. Amount above per-transaction maximum (TCH-0007, 12000) → rejected.
5. Wrong PIN three times → card locked; admin unlocks it.
6. Deactivated card (BSEE26099) → refused at card step.
7. Admin registers a new user and deactivates an account; audit log shows both.

## Out of scope / future work
Real card reader, cash dispenser, bank or payment-provider integration, server-side storage and
production-grade PIN hashing. The PIN hash here is a demo-only function. Emergency advances are a possible
future extension requiring a formal university policy.
