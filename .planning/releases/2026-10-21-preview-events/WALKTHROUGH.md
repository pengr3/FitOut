# Guided Preview acceptance

Use the [Preview app](https://fitout-web-git-codex-event-driven-background-pengr3s-projects.vercel.app). Synthetic fixtures are confined to Preview. The existing browser test account is already signed in. Seed identities are host@preview.fitout.invalid, booker@preview.fitout.invalid and staff@preview.fitout.invalid; their shared fixture password remains in the ignored .env.preview.local file as PREVIEW_SEED_PASSWORD and is not reproduced here.

| Check | Expected result | Owner result |
| --- | --- | --- |
| Confirmed booking | Booking FIT-8DRRHJZT, October 22 11:00–12:00, PHP 892.50 paid, clear cancellation policy | Accepted October 21 |
| Host verification | Account check says Your account is checked; listings link is available | Accepted October 21 |
| Request booking | A future slot on preview_sandbox_listing_request states that host approval precedes payment; request can be submitted without checkout | Accepted October 21 |
| Cancel unpaid request | Cancel request changes its state to cancelled; obsolete expiry/reminder work is cancelled | Accepted October 21; fresh timer-cancellation readback passed |
| Listing wizard entry | Empty host state links to the 9-step wizard; a new draft is created unpublished | Accepted October 21; full authoring regression remains CI evidence |
| Staff review surface | Dedicated Preview staff login opens the review console and fixture queue | Accepted October 21 |

Keep the paid confirmed fixture for repeatable review. Use an unpaid request to demonstrate cancellation. Use PayMongo's hosted test authorization simulator for any new test checkout; do not scan a QR to create a real transfer. No additional payment is needed to accept the existing paid booking view.

The seeded host owns the instant, request and draft fixtures. The browser-created verified host account started with no owned listings; opening the wizard created unpublished draft c1678cb8-86c4-4a9b-b5ec-af2a3c19e46c. Start the listing wizard to review its steps or sign into the seeded host for existing draft/review fixtures. Staff is a separate account on the [Preview Ops app](https://fitout-ops-git-codex-event-driven-background-pengr3s-projects.vercel.app/login); do not grant the browser booker staff capability.

Record each actual owner reply separately. A defect should include the page, action, expected result and observed result. Accepting Preview does not approve production financial release or publish binding terms.

All six guided checks were explicitly accepted by the owner on October 21. Staff console observation: authenticated as staff@preview.fitout.invalid, review queue clear, Staff management visible. No invitation, access grant/revoke or fixture approval was performed during this walkthrough.
