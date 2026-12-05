# Week 10 Sprint Review and handoff meeting report

## Metadata

- **Date:** 2026-12-05
- **Duration:** not applicable; the meeting was held in writing, in the group chat of the team and the Customer, from the first message of the team at 01:39 to the last answer of the Customer at 17:40 (Moscow time)
- **Format:** written, in the group chat, because the live meeting was cancelled with the Customer's agreement ([`DEC-101`](../../docs/decisions.md#dec-101))
- **Attended:** nataliamotand, Customer
- **Presented:** the handoff package, the record of what is not built, the README for people outside the project, the check of the deployment instructions on a freshly created VM, the goals `TOS-02` and `TOS-04`, and the question of accepting the product released as `v0.5.1`
- **Reviewed build:** the product released as `v0.5.1` (commit `cb579c9`), deployed on the university VM
- **Recording:** none; the meeting was held in writing
- **Permissions:** the team did not ask the permission questions of the script, because the meeting was held in writing
- **Transcript:** none is published, because the Customer was not asked for permission to publish the chat; his words that settled each point are quoted in the decisions and in [the exchange](#the-exchange)
- **Script:** [meeting-script.md](meeting-script.md)

## Previous action points

| Action                                                                                                                                                                                                                                    | Outcome                                                                                                                                                                                                                                                                            | Decision |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| [`reports/week-09/meeting-report.md`](../week-09/meeting-report.md#action-points): "Rewrite the README for people outside the project, and keep it in the repository"                                                                     | Carried out: the [README](../../README.md) is written for people outside the project, and the team sent the Customer its link in this meeting.                                                                                                                                     | None     |
| [`reports/week-09/meeting-report.md`](../week-09/meeting-report.md#action-points): "Verify the deployment instructions on a freshly created VM, and keep them in the repository"                                                          | Carried out: a member of the team followed the instructions step by step on a freshly created VM on 2026-12-05, and the record is in [the deployment guide](../../docs/deployment.md#verification-on-a-freshly-created-vm), whose link the team sent the Customer in this meeting. | None     |
| [`reports/week-09/meeting-report.md`](../week-09/meeting-report.md#action-points): "Record in the repository the ideas that are not built ([DEC-098](../../docs/decisions.md#dec-098)) and the login and the offline mode as future work" | Carried out: the ideas that are not built are in [`future-work.md`](../../docs/future-work.md), and the team sent the Customer its link in this meeting.                                                                                                                           | None     |

## Previous open questions

| Question                                                                                                                                                          | Answer                                                                                                           | Decision |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | -------- |
| Should the product force a login when it opens, or is the login optional, given that editing may need a connection to the server?                                 | Not discussed in this meeting; it is documented as future work in [`future-work.md`](../../docs/future-work.md). | None     |
| Does a card come back at the same hour of the day in the time zone where the learner is, or at the start of that day, and does the queue store and show the time? | Still unanswered: it was not discussed in this meeting. It reappears in [`## Open questions`](#open-questions).  | None     |
| Should a learner make a deck first, or get the cards first and add them to decks afterwards, or should the cards be made as soon as a deck is ticked?             | Still unanswered: it was not discussed in this meeting. It reappears in [`## Open questions`](#open-questions).  | None     |
| Should a new learner be sent to the Study tab after the sentences are made, or should the tab bar stay in view?                                                   | Still unanswered: it was not discussed in this meeting. It reappears in [`## Open questions`](#open-questions).  | None     |

## Summary

- The team asked to hold the handoff in writing, in the group chat, and the Customer agreed ([`DEC-101`](../../docs/decisions.md#dec-101)).
- The Customer said that the handoff package is sufficient and that he relies on the results of the three acceptance tests of Week 9 ([`DEC-102`](../../docs/decisions.md#dec-102)).
- He agreed to record `TOS-02` as not met as written, with the check on a freshly created VM as its evidence ([`DEC-103`](../../docs/decisions.md#dec-103)), and said that the demonstration in the final pitch settles `TOS-04` ([`DEC-104`](../../docs/decisions.md#dec-104)).
- He accepted the product released as `v0.5.1` as handed over ([`DEC-100`](../../docs/decisions.md#dec-100)), and said that the university VM does not need to be kept running ([`DEC-105`](../../docs/decisions.md#dec-105)).
- He asked for a couple of screenshots of the most important features in the README, see [`## Action points`](#action-points).

## The exchange

| Message of the team (Moscow time)                                                                                                                                         | Answer of the Customer (Moscow time)                                                                                  | Decision                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| Asked whether the handoff could be done in the chat instead of the planned meeting (01:39)                                                                                | "Okay, this works for me" (01:41)                                                                                     | [DEC-101](../../docs/decisions.md#dec-101)     |
| Sent the handoff package, the record of what is not built and the README, and said that the deployment instructions were verified on a freshly created VM (17:04)         | "The handoff package is sufficient." (17:38)                                                                          | [DEC-102](../../docs/decisions.md#dec-102)     |
| Said that it did not ask him to run the three acceptance tests again, and offered the steps and the address of the production build if he felt the need (17:04)           | "I'll assume that there were no significant regressions and rely on the results obtained last time" (17:38)           | [DEC-102](../../docs/decisions.md#dec-102)     |
| Suggested to record `TOS-02` as not met as written, with the check on a freshly created VM as its evidence, and asked whether he agreed or had another suggestion (17:04) | "I agree with your suggestion" (17:39)                                                                                | [DEC-103](../../docs/decisions.md#dec-103)     |
| Asked whether the demonstration in the final pitch settles `TOS-04` (17:04)                                                                                               | "Yes, it has settled this goal" (17:39)                                                                               | [DEC-104](../../docs/decisions.md#dec-104)     |
| Asked whether he accepts the product released as `v0.5.1` as handed over (17:05)                                                                                          | "Yes, I accept it" (17:40)                                                                                            | [DEC-100](../../docs/decisions.md#dec-100)     |
| Said that the VM will be shut down after the handoff and asked him to say if he needed it kept running (17:05)                                                            | "No need to keep it running" (17:40)                                                                                  | [DEC-105](../../docs/decisions.md#dec-105)     |
| None                                                                                                                                                                      | "It'd be nice to include in the README a couple of screenshots that demonstrate the most important features." (17:38) | None, see [`## Action points`](#action-points) |

## User acceptance tests

The three tests were not run in this meeting.
The team told the Customer that it did not ask him to run them again, and that it would send the steps and the address of the production build if he felt the need.
He relied on the results of Week 9 ([`DEC-102`](../../docs/decisions.md#dec-102)).
The tests are defined in [`user-acceptance-tests.md`](../../docs/user-acceptance-tests.md).

| Test                                                   | Runner | Result  | Decision                                   |
| ------------------------------------------------------ | ------ | ------- | ------------------------------------------ |
| [`UAT-01`](../../docs/user-acceptance-tests.md#uat-01) | None   | Not run | [DEC-102](../../docs/decisions.md#dec-102) |
| [`UAT-02`](../../docs/user-acceptance-tests.md#uat-02) | None   | Not run | [DEC-102](../../docs/decisions.md#dec-102) |
| [`UAT-03`](../../docs/user-acceptance-tests.md#uat-03) | None   | Not run | [DEC-102](../../docs/decisions.md#dec-102) |

## Decisions

- [DEC-100: The Customer accepts the product released as `v0.5.1`, as handed over.](../../docs/decisions.md#dec-100)
- [DEC-101: The handoff of the release is given in writing in the group chat, and not in a live meeting.](../../docs/decisions.md#dec-101)
- [DEC-102: The handoff package is sufficient, and the three acceptance tests are not run again in `SPRINT-10`.](../../docs/decisions.md#dec-102)
- [DEC-103: `TOS-02` is recorded as not met as written, with the check on a freshly created virtual machine as its evidence.](../../docs/decisions.md#dec-103)
- [DEC-104: The demonstration in the final pitch settles `TOS-04`.](../../docs/decisions.md#dec-104)
- [DEC-105: The university virtual machine is shut down after the handoff and is not kept running.](../../docs/decisions.md#dec-105)

## Action points

| Action                                                                                                                                                                                                                                                                        | Owner         | Due        |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ---------- |
| Add a couple of screenshots of the most important features to the README, as the Customer asked ([issue #375](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/375), [PR #376](https://github.com/itpd-team-6/sentence-cards-generator-team-6/pull/376)) | nataliamotand | 2026-12-05 |
| Shut down the university VM after the handoff and record the date ([DEC-105](../../docs/decisions.md#dec-105))                                                                                                                                                                | nataliamotand | 2026-12-06 |

## Open questions

| Question                                                                                                                                                          | What it would change                                                                                                               | Follow-up                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| Does a card come back at the same hour of the day in the time zone where the learner is, or at the start of that day, and does the queue store and show the time? | The fix of [issue #183](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/183)                                 | Not discussed in this meeting |
| Should a learner make a deck first, or get the cards first and add them to decks afterwards, or should the cards be made as soon as a deck is ticked?             | The flow of making a deck, see [issue #321](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/321)             | Not discussed in this meeting |
| Should a new learner be sent to the Study tab after the sentences are made, or should the tab bar stay in view?                                                   | Where the product leads a new learner, see [issue #322](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/322) | Not discussed in this meeting |

## Disagreements

None.
