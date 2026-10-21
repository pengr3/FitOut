# Preview isolation and event-driven rollout — October 21, 2026

Engineering verification and all six guided owner acceptance checks are complete. Owner acceptance was recorded on October 21, 2026. Phase 27 remains complete; no new numbered phase, plan, requirement, or progress count is created.

## Production result

[PR #22](https://github.com/pengr3/FitOut/pull/22) was merged as b19ec758543154f2f2837de07991b3959771912a. Both production projects run the tested tree in event mode. Migration 0039 added a transactional background outbox and backfilled existing records; migration-time booking and financial fingerprints were unchanged. The six identified demo/test listings were reversibly unlisted. Final rollout readback retained four bookings, one payout ledger row, and zero published listings. Normal recovery still evaluates legitimately expired booking states.

Production web: dpl_EQvGySzQmxhSChN2u5YpFXQxNUFZ. Production Ops: dpl_BFeF1HtXzHJuNdXWoBzmHhYqnzF8. Both public domains and both separate Preview aliases were verified after promotion.

Both Inngest receivers use the rebuilt web deployment. The main receiver has 16 functions and Contact has one. Previous frequent scan triggers are manual recovery events; daily recovery/Contact/digest and Friday business schedules remain defined. Payout dispatch remains held and the Production payout-sweep is visibly Paused.

A production publisher failure was found during the first audit. Ops lacked an event key; both projects were synchronized to the existing Production event key and rebuilt. Recovery run 01M5EKZV0RK4F9AZHRW90R276H completed. All migrated planners were delivered and completed; final rollout SQL readback showed zero eligible unpublished tasks. The earlier failed run 01M5EK9QFCR1Y2S37GR7BN0ASP remains historical evidence. It is not the final rollout result.

## Compute and execution proof

At 15:24 Manila, Neon's control API reported the Production endpoint idle, with last activity at 15:04:12 and suspension at 15:09:32. Idle suspension is now verified. No timeout, compute size, or suspension toggle was changed. The observation used the control API and did not wake the database.

At approximately 15:26 Manila, Inngest's newest queued run was still the targeted background task at 14:57:25. The latest old frequent scan was Contact at 14:40:43; no later frequent cron run appeared in the loaded newest-first history. One record-specific run remains waiting on its deadline. Account usage was 37,316 of 50,000 (74.632%). This is an observed idle window, not a monthly savings estimate. Previously consumed allowance and historical failures are retained.

## Preview proof

The persistent Preview has its own database, auth secret and worker environment. PayMongo uses test credentials, payouts stay held, and mail is limited to exact approved tester addresses. Existing Didit Sandbox configuration is shared, with a separate Preview workflow and destination; the original callback is unchanged. A newly created Live application from the Sandbox UI investigation remains unused and disconnected. No support ticket was sent.

Hosted tests proved request creation/cancellation, expiry wakeup, test checkout with real PayMongo callback, duplicate callback idempotency, forged signature rejection, rejection of a live-mode payment signature, and an app-created Didit Sandbox verification approved through its real callback. The synthetic verification created no matching Production record. The final feature revision passed all CI gates including the full functional browser suite (run 39553751709).

## Owner acceptance

The owner accepted the confirmed test booking view, its date/time/total/cancellation policy, checked host-verification view, no-charge request explanation, and request cancellation on October 21. Guided request FIT-94NAWF42 created no checkout or payment. After its actual UI cancellation, Preview readback showed both expiry and pre-SLA reminder tasks cancelled and both planners completed. The existing storage representation is declined; the UI accurately says You cancelled this request. The owner also accepted the empty host-grid entry and 9-step listing-wizard entry; its new draft remains unpublished. The owner then signed into Preview Ops as the isolated staff fixture and accepted the Review queue, clear-queue state and Staff management. All six guided checks are recorded in [WALKTHROUGH.md](WALKTHROUGH.md). Engineering observations are not substituted for the owner's acceptance.

## Independent launch holds

A live payout canary already succeeded on October 7; see [the Phase 26 addendum](https://github.com/pengr3/FitOut/blob/b19ec758543154f2f2837de07991b3959771912a/.planning/phases/26-settlement-aware-host-payouts/26-FIRST-LIVE-API-PAYOUT-AND-FEE-POLICY.md). It does not prove Friday automation or authorize broad recurring release. [LAUNCH-GATES.md](LAUNCH-GATES.md) reconciles the remaining operations and terms items. No money movement or operative terms publication occurred in this closeout.

Machine-readable evidence: [RESULT.json](RESULT.json). Existing identifiers refer to synthetic fixtures or deployment/job evidence; no credentials, bypass tokens, provider signatures or bank details are retained here.

## Final owner acceptance

Accepted 2026-10-21T08:54:18.081Z (Asia/Manila date: October 21). The successful staff session was already present in the actual user tab while a separate duplicate tab displayed sign-in. The signed-in console was brought forward and the duplicate closed. No credential reset, auth implementation change, staff grant, invitation, listing approval, live transfer, or binding-terms publication occurred. This acceptance covers the six screens/actions listed in RESULT.json; full listing authoring and populated staff-decision regression remain the existing CI evidence.
