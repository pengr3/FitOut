# Remaining launch decisions — reconciled October 21

This record distinguishes current engineering evidence from older checkpoints. It does not grant money-movement or terms-publication authority.

| Item | Current evidence | Remaining work |
| --- | --- | --- |
| Production demo catalogue | Six identified fixtures unlisted; zero published listings at final readback; history retained | Publish only real, approved host inventory through normal workflow |
| Compute and scheduling | Production Neon idle observed; durable delivery works; old scan triggers replaced | Closed for this rollout; observe normal workload rather than repeatedly querying for idle |
| Preview acceptance | Provider and automated checks pass; confirmed booking and checked host view accepted by owner | Finish guided request/cancel and listing/Ops review |
| First live outbound payout | October 7 addendum proves one reconciled live canary | Do not repeat that transfer; it is already Paid |
| Recurring Friday payouts | Implementation and schedule exist; production sweep remains Paused | Controlled Friday cohort/funding/settlement/duplicate/recovery proof and separate release decision |
| Money operations | Durable alert/recovery mechanisms exist | Named monitored owner, observed receipt/acknowledgement/escalation, and failed/uncertain recovery acceptance |
| Payment/return release record | Later checkout and payout evidence supplements the September release matrix | Reconcile current rail/refund or owned return procedure, provider evidence and release scope; do not turn historical HOLD rows green using sandbox evidence |
| Binding agreement and terms | User deferred full agreement; current terms remain nonbinding | Approved final agreement, timing/refund/cancellation content, publication owner and effective date; then a separate publication change |

Sources: [Phase 25.1 decision](../../phases/25.1-paymongo-production-release-readiness-controlled-proofs/25.1-RELEASE-DECISION.md), [October 7 payout addendum](https://github.com/pengr3/FitOut/blob/b19ec758543154f2f2837de07991b3959771912a/.planning/phases/26-settlement-aware-host-payouts/26-FIRST-LIVE-API-PAYOUT-AND-FEE-POLICY.md), and [terms publication decision](../../phases/26-settlement-aware-host-payouts/26-LEGAL-PUBLICATION-DECISION.md). The current Inngest UI independently confirmed the production payout sweep is Paused. No new live checkout, transfer, refund, agreement acceptance or terms publication is part of this closeout.
