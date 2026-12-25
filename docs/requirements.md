# Better Mind – Requirements (draft, 25 Dec 2026)

Basis: proposal sections 6–7, personas and scenario-based analysis. No interviews were held.
Priority: MoSCoW. Trace: BP = business process (6.2), BR = business rule (6.3), MIS = report (6.4).

## Functional requirements

### Client
| ID | The system shall allow a client to… | Priority | Trace |
|---|---|---|---|
| FR01 | register with name, email, phone and password, rejecting duplicate emails | Must | BP2 |
| FR02 | accept the privacy and consent terms (PDPA) before the account is created, recording the date | Must | BP2 |
| FR03 | activate the account with a locally logged verification code that expires after 10 minutes, and request a new one | Must | BP2 |
| FR04 | log in and log out, with access refused to unverified or suspended accounts (applies to all roles) | Must | BP2 |
| FR05 | view and update their profile and change their password (all roles) | Should | 6.1 |
| FR06 | browse verified counsellors only, filtering by specialisation, language and fee range | Must | 6.1 |
| FR07 | view a counsellor's profile, fee, rating, reviews and available slots | Must | 6.1 |
| FR08 | request a booking for an available slot, rejecting any clash including the 15-minute buffer | Must | BP3, BR1 |
| FR09 | pay for a booking in Awaiting Payment before it expires (sandbox), which confirms the booking | Must | BP3, BR2 |
| FR10 | view the meeting link for a confirmed booking | Must | BP4 |
| FR11 | cancel a booking, seeing the calculated refund before confirming | Must | BP5, BR3 |
| FR12 | request one reschedule to a free slot, at least 24 hours before the session | Should | BP6, BR5 |
| FR13 | view booking, payment and refund history with current statuses | Must | 6.1 |
| FR14 | rate (1–5) and review a completed session, once per booking | Should | BP4 |
| FR15 | view notifications for booking, payment, cancellation, reschedule and expiry events | Should | Obj. |
| FR16 | view the 1926 helpline and a notice that the platform is not an emergency service | Must | 7.2 |
| FR30 | report a counsellor no-show after the session start time, for administrator review | Must | BP5, BR3 |

### Counsellor
| ID | The system shall allow a counsellor to… | Priority | Trace |
|---|---|---|---|
| FR17 | register and upload at least one qualification certificate (degree or diploma in counselling or psychology; PDF/JPG/PNG, max 5 MB), with optional SLMC registration or SRILNAC membership number, creating a Pending application | Must | BP1 |
| FR18 | view the application status and rejection reason, and resubmit after rejection | Should | BP1 |
| FR19 | manage profile, specialisations, languages and session fee; fee changes apply only to new bookings | Must | BP1 |
| FR20 | set and update weekly availability once verified, without altering existing bookings | Must | BP1, BR1 |
| FR21 | view booking requests and accept (to Awaiting Payment) or decline them before expiry | Must | BP3, BR4 |
| FR22 | view upcoming sessions and the meeting link for confirmed bookings | Must | BP4 |
| FR23 | mark a session Completed or client No-show, only after its start time | Must | BP4 |
| FR24 | cancel an accepted or confirmed booking with a reason, giving a 100% refund if paid | Must | BP5, BR3 |
| FR25 | accept or reject a reschedule request, with the new slot re-checked for clashes | Should | BP6, BR1 |
| FR26 | view session history, earnings and commission deducted | Must | 6.1 |
| FR27 | view payout statuses and statements | Should | BP7 |
| FR28 | view and export a monthly earnings statement | Should | MIS 4 |
| FR29 | view notifications for application, booking, cancellation, reschedule and payout events | Should | Obj. |

### Administrator (accounts created by seed script)
| ID | The system shall allow an administrator to… | Priority | Trace |
|---|---|---|---|
| FR31 | view pending applications and documents, then approve, or reject with a reason | Must | BP1 |
| FR32 | suspend or reactivate client and counsellor accounts, with a reason; suspending a counsellor cancels their future bookings with 100% refund if paid | Must | BP2, BR3 |
| FR33 | add, edit and deactivate specialisation categories | Should | 6.1 |
| FR34 | configure the commission rate, applying only to new payments | Must | BR2 |
| FR35 | configure refund percentages and notice tiers, applying only to new payments | Should | BR3 |
| FR36 | monitor and filter bookings, payments and refunds by status and date | Must | 6.1 |
| FR37 | review and approve pending refunds | Must | BP5 |
| FR38 | review counsellor no-show reports and uphold (100% refund) or dismiss them | Must | BP5, BR3 |
| FR39 | generate payouts for a period, excluding sessions already paid out, refunded or under dispute | Must | BP7, BR6 |
| FR40 | approve pending payouts and mark them Paid | Must | BP7 |
| FR41 | view the monthly revenue and commission report | Must | MIS 1 |
| FR42 | view the counsellor performance report | Must | MIS 2 |
| FR43 | view the demand by specialisation and time slot report | Should | MIS 3 |
| FR44 | export MIS reports as PDF and CSV | Should | Obj. |

## Changes from the proposal (note in the interim report)
- New status Awaiting Payment: holds the slot; expires after 24h or at session start, whichever is sooner (extends BR1, BR4).
- Cancellation sets the booking to Cancelled and releases the slot immediately; only the refund stays Pending. A 0% refund needs no approval (changes BP5).
- Counsellor no-show is reported by the client and reviewed by the administrator (FR30, FR38).
- Suspending a counsellor cancels their future bookings (FR32).

## Non-functional requirements
| ID | Category | Requirement | Priority | How to test |
|---|---|---|---|---|
| NFR01 | Usability | A first-time client can find a counsellor and request a booking within 5 minutes without help | Should | User evaluation |
| NFR02 | Usability | Overall SUS score of at least 68 | Should | SUS questionnaire |
| NFR03 | Usability | Screens work at widths from 360 px to 1920 px | Should | Browser tools |
| NFR04 | Performance | 95% of API requests respond within 1 s with 20 concurrent users on localhost, excluding report exports | Should | Load test script |
| NFR05 | Performance | Each MIS report loads within 3 s with 5,000 bookings | Should | Seeded data |
| NFR06 | Security | Passwords are stored only as bcrypt hashes (cost 10 or higher) | Must | Database check |
| NFR07 | Security | Every protected route checks the token, role and record ownership on the server | Must | API tests |
| NFR08 | Security | All input is validated with Zod and all SQL is parameterised | Must | Tests, code review |
| NFR09 | Security | Login is blocked for 15 minutes after 5 failed attempts | Should | API test |
| NFR10 | Reliability | Booking and payment writes are transactional; simultaneous requests cannot double-book a slot | Must | Concurrency test |
| NFR11 | Reliability | The whole system runs with no internet connection | Must | Run with network off |
| NFR12 | Maintainability | Business rules sit in separate modules with at least 80% Jest line coverage | Should | Coverage report |
| NFR13 | Compatibility | Works on the current versions of Chrome, Edge and Firefox | Should | Manual testing |

## Backlog by increment
| Inc. | Focus | Functional | Key NFRs |
|---|---|---|---|
| 1 | Setup, database, authentication, roles, client registration | FR01–FR05, FR16 | NFR06–NFR09, NFR11 |
| 2 | Onboarding, profiles, availability, search, account suspension | FR06, FR07, FR17–FR20, FR31–FR33 | NFR03 |
| 3 | Booking, payment, expiry, meeting links | FR08–FR10, FR21, FR22, FR34 | NFR10, NFR12 |
| 4 | Completion, reviews, cancellation, refunds, rescheduling, history | FR11–FR14, FR23–FR26, FR30, FR35, FR37, FR38 | NFR12 |
| 5 | Payouts, notifications, monitoring | FR15, FR27, FR29, FR36, FR39, FR40 | |
| 6 | MIS reports, exports, UI refinement | FR28, FR41–FR44 | NFR01–NFR05, NFR13 |

FR32's cancellation of future bookings is completed in increment 4. FR07's reviews appear once FR14 is built.
