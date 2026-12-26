### UC01: Book Session
Actors: Client (primary); Counsellor (notified)
Description: The client requests a session in a free slot.
Preconditions: The client is logged in and active. The counsellor is Verified, with a fee and availability set.

Main flow

Client opens a counsellor's profile.
System shows the fee and available slots.
Client selects a slot and specialisation, then submits.
System checks for clashes («include» Check Slot Clash).
System saves the booking as Requested and sets its expiry.
System logs a notification to the counsellor.

Alternative flows

4a. Clash, or slot taken by a simultaneous request: the system rejects it and shows the current slots.
6a. Counsellor declines: the booking becomes Declined and the slot is released.
6b. No response in time: the booking becomes Expired and the slot is released.
Postconditions: A Requested booking holds the slot. Acceptance moves it to Awaiting Payment.
Business rules: BR1 (within availability, no overlap for either party, 15-minute buffer); BR4 (expires after 24h or at session start, whichever is sooner).

### UC02: Approve Counsellor
Actors: Administrator (primary); Counsellor (notified)
Description: The administrator verifies a counsellor application.
Preconditions: The administrator is logged in. A Pending application has at least one certificate.

Main flow

Administrator opens the pending applications.
System lists them.
Administrator selects one and checks the details and documents.
Administrator approves it.
System marks the counsellor Verified, recording reviewer and date.
System logs a notification to the counsellor.

Alternative flows

4a. Reject: a reason is required and the status becomes Rejected. The counsellor may resubmit, returning it to Pending.
5a. Already reviewed: the system refuses the second decision.
Postconditions: The counsellor appears in search and can set availability. Booking needs a fee and slots.
Business rules: Only administrators can view documents or decide, and rejection needs a reason.

### UC03: Cancel Booking and Refund
Actors: Client or Counsellor (primary); Administrator (approves refund)
Description: A booking is cancelled and any refund is processed.
Preconditions: The user is logged in and owns the booking. The session has not started. Status is Requested (client only), Awaiting Payment or Confirmed.

Main flow (paid booking)

User selects Cancel.
System calculates the refund («include» Calculate Refund) and shows it.
User confirms.
System marks the booking Cancelled and releases the slot.
System creates a Pending refund and logs notifications.
Administrator approves it.
System marks the refund and payment Refunded (sandbox).

Alternative flows

1a. Counsellor cancels: a reason is required and the refund is 100%.
2a. Unpaid booking: it is cancelled with no refund record.
2b. 0% refund: it is cancelled with no approval needed.
3a. User backs out: nothing changes.
Postconditions: The slot is free, and any refund due is recorded.
Business rules: BR3 (48h or more: 100%; 24h to under 48h: 50%; under 24h: 0%).