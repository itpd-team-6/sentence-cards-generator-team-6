# Week 9 Sprint Review meeting report

## Metadata

- **Date:** 2026-11-28
- **Duration:** about 59 minutes of recording; the first speech is at 00:01:16 and the meeting ends at 00:59:09
- **Format:** online, with the screen shared
- **Attended:** nataliamotand (moderator), Customer
- **Presented:** the three user acceptance tests `UAT-01`, `UAT-02` and `UAT-03`, which the Customer ran himself on the production instance, the expectations for the handoff, the interface changes of Week 8 and the result of the test of the meaning records
- **Reviewed build:** the production instance of the university VM, at commit `c4c6da8`
- **Recording:** permitted ("Yes.", Customer, [00:04:59])
- **Transcript publication:** permitted, asked right after the recording ("Yes.", Customer, [00:05:07]), see [the transcript](meeting-transcript.md)
- **Transcript shared privately:** not asked; the Customer allowed the publication of the transcript
- **Script:** [meeting-script.md](meeting-script.md)

## Previous action points

| Action                                                                                                                                                                                                                                                                             | Outcome                                                                                                                                                                                                                                                                                                                                                                                                                                | Decision |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| [`reports/week-08/meeting-report.md`](../week-08/meeting-report.md#action-points): "Put the sanitized session notes, the results and the findings of `UT-01` in the repository"                                                                                                    | Carried out: the notes, the results and the findings are in [`results.md`](../../docs/usability-tests/ut-01/results.md) since 2026-11-21, with [PR #332](https://github.com/itpd-team-6/sentence-cards-generator-team-6/pull/332).                                                                                                                                                                                                     | None     |
| [`reports/week-08/meeting-report.md`](../week-08/meeting-report.md#action-points): "Propose the new wording of the "Show translation" button ([DEC-086](../../docs/decisions.md#dec-086))"                                                                                         | Carried out: the team changed the text of the button in [issue #335](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/335), and told the Customer in this meeting that the name of the button changed ([00:15:40]).                                                                                                                                                                                               | None     |
| [`reports/week-08/meeting-report.md`](../week-08/meeting-report.md#action-points): "Bring design options for making a deck and adding the new cards to it ([issue #321](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/321))"                               | Not carried out: it was not discussed in this meeting, and the issue is still open.                                                                                                                                                                                                                                                                                                                                                    | None     |
| [`reports/week-08/meeting-report.md`](../week-08/meeting-report.md#action-points): "Bring design options for where a new learner pastes a text and where to go after the cards are made ([issue #322](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/322))" | Not carried out: it was not discussed in this meeting, and the issue is still open.                                                                                                                                                                                                                                                                                                                                                    | None     |
| [`reports/week-08/meeting-report.md`](../week-08/meeting-report.md#action-points): "Adjust the test of the meaning records to the six steps of the Customer's message of 2026-11-14 at 22:44, run it, and send him the results in the chat"                                        | Partly carried out: the test was adjusted and run, and its script and results are in [PR #354](https://github.com/itpd-team-6/sentence-cards-generator-team-6/pull/354). The team told the Customer the result in this meeting and said it would send him the link in the chat ([00:56:57], [00:57:17]). The message is still to be sent, see [issue #353](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/353). | None     |
| [`reports/week-08/meeting-report.md`](../week-08/meeting-report.md#action-points): "Write the stories for the Texts tab, the link between a card and its text, and the changes in Your cards, and agree their order with the Customer"                                             | Not carried out as stories: the team built the changes directly in [issue #336](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/336), showed the Texts tab in this meeting ([00:39:46]) and agreed no order of stories.                                                                                                                                                                                          | None     |
| [`reports/week-08/meeting-report.md`](../week-08/meeting-report.md#action-points): "Prepare scenarios, drawn in a visualization tool, that show for different time zones what happens to the due date of a card"                                                                   | Not carried out: no scenarios are in the repository, the task is [issue #183](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/183), which is still open, and it was not discussed in this meeting.                                                                                                                                                                                                               | None     |

## Previous open questions

| Question                                                                                                                                                          | Answer                                                                                                          | Decision |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | -------- |
| Does a card come back at the same hour of the day in the time zone where the learner is, or at the start of that day, and does the queue store and show the time? | Still unanswered: it was not discussed in this meeting. It reappears in [`## Open questions`](#open-questions). | None     |
| Should a learner make a deck first, or get the cards first and add them to decks afterwards, or should the cards be made as soon as a deck is ticked?             | Still unanswered: it was not discussed in this meeting. It reappears in [`## Open questions`](#open-questions). | None     |
| Should a new learner be sent to the Study tab after the sentences are made, or should the tab bar stay in view?                                                   | Still unanswered: it was not discussed in this meeting. It reappears in [`## Open questions`](#open-questions). | None     |

## Summary

- The Customer ran the three user acceptance tests himself, on the production instance, and said that each one passed ([DEC-093](../../docs/decisions.md#dec-093), [DEC-094](../../docs/decisions.md#dec-094), [DEC-095](../../docs/decisions.md#dec-095)), see [`## User acceptance tests`](#user-acceptance-tests).
- He said what he expects to receive at the handoff: the repository, deployment instructions verified on a freshly created VM, and a README written for people outside the project ([DEC-096](../../docs/decisions.md#dec-096)).
- He asked for one daily limit field that selects that many cards, and he did not choose between two ways of treating a number smaller or larger than the cards due today ([DEC-097](../../docs/decisions.md#dec-097)).
- He liked the idea of highlighting the word in the sentence and in its translation, and asked the team to document it and the English word in the list of cards, not to build them now ([DEC-098](../../docs/decisions.md#dec-098)).
- Asked what is missing from the product, he said "nothing too critical" ([00:41:56]), named the login, an offline mobile version and the audio ([00:42:11], [00:42:22], [00:42:39]), and said "the MVP is pretty much complete" ([00:42:39]).

## User acceptance tests

The Customer ran the three tests on the production instance of the university VM, at commit `c4c6da8`, in a private window, with a test library, and shared his screen.
The team said at the start that it would not click for him and would not explain the interface ([00:05:58]).
The tests are defined in [`user-acceptance-tests.md`](../../docs/user-acceptance-tests.md).

| Test                                                                             | Runner   | Result | Decision                                   |
| -------------------------------------------------------------------------------- | -------- | ------ | ------------------------------------------ |
| [`UAT-01`](../../docs/user-acceptance-tests.md#uat-01), [00:08:56] to [00:13:53] | Customer | Pass   | [DEC-093](../../docs/decisions.md#dec-093) |
| [`UAT-02`](../../docs/user-acceptance-tests.md#uat-02), [00:14:01] to [00:20:20] | Customer | Pass   | [DEC-094](../../docs/decisions.md#dec-094) |
| [`UAT-03`](../../docs/user-acceptance-tests.md#uat-03), [00:21:33] to [00:27:47] | Customer | Pass   | [DEC-095](../../docs/decisions.md#dec-095) |

No test was recorded as `Not run`.
The team asked for no verdict on a user story in this meeting.
His remarks on the wording of the tests:

- `UAT-01`: the order of the steps could be different, because he pastes the text first and then chooses the language ([00:10:10]).
- `UAT-02`: he asked what "each answer button shows when the card comes back" means, and read it again after the team explained ([00:15:27], [00:16:15]).
- `UAT-03`: the test joins two things that are not connected, the search and the Decks button, and he suggested one continuous flow ([00:25:45], [00:26:37]).

## Decisions

- [DEC-093: The Customer ran `UAT-01` on the production instance and it passed.](../../docs/decisions.md#dec-093)
- [DEC-094: The Customer ran `UAT-02` on the production instance and it passed.](../../docs/decisions.md#dec-094)
- [DEC-095: The Customer ran `UAT-03` on the production instance and it passed.](../../docs/decisions.md#dec-095)
- [DEC-096: At the handoff the Customer expects the repository, deployment instructions verified on a freshly created VM, and a README written for people outside the project.](../../docs/decisions.md#dec-096)
- [DEC-097: The Reorder box gets one daily limit field that selects that many cards, and how it treats a number smaller or larger than the cards due today is left to the team, which tells the Customer its choice and its reason.](../../docs/decisions.md#dec-097)
- [DEC-098: The ideas to show the English word in the list of cards and to highlight the word in the sentence and in its translation are documented and not built now.](../../docs/decisions.md#dec-098)

## Action points

| Action                                                                                                                                                                                                                           | Owner         | Due                 |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ------------------- |
| Rewrite the README for people outside the project, and keep it in the repository ([DEC-096](../../docs/decisions.md#dec-096))                                                                                                    | nataliamotand | Week 10, 2026-12-05 |
| Verify the deployment instructions on a freshly created VM, and keep them in the repository ([DEC-096](../../docs/decisions.md#dec-096))                                                                                         | nataliamotand | Week 10, 2026-12-05 |
| Record in the repository the ideas that are not built ([DEC-098](../../docs/decisions.md#dec-098)) and the login and the offline mode as future work                                                                             | nataliamotand | Week 10, 2026-12-05 |
| Decide how the number in the Reorder box selects the cards, and tell the Customer the decision and the reason ([DEC-097](../../docs/decisions.md#dec-097))                                                                       | nataliamotand | Week 10, 2026-12-05 |
| Send the Customer the link of [PR #354](https://github.com/itpd-team-6/sentence-cards-generator-team-6/pull/354) and record his answer ([issue #353](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/353)) | nataliamotand | Week 10, 2026-12-05 |

## Open questions

| Question                                                                                                                                                                              | What it would change                                                                                                               | Follow-up                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| When the learner types a number smaller than the cards due today, should the product only select that many cards, or also move the others to later, and what if the number is larger? | How the number field of the Reorder box works ([DEC-097](../../docs/decisions.md#dec-097))                                         | nataliamotand, Week 10        |
| Should the product force a login when it opens, or is the login optional, given that editing may need a connection to the server?                                                     | Whether accounts are needed for the offline mobile version, and how the product shows that the learner is not connected            | Documented as future work     |
| Does a card come back at the same hour of the day in the time zone where the learner is, or at the start of that day, and does the queue store and show the time?                     | The fix of [issue #183](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/183)                                 | Not discussed in this meeting |
| Should a learner make a deck first, or get the cards first and add them to decks afterwards, or should the cards be made as soon as a deck is ticked?                                 | The flow of making a deck, see [issue #321](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/321)             | Not discussed in this meeting |
| Should a new learner be sent to the Study tab after the sentences are made, or should the tab bar stay in view?                                                                       | Where the product leads a new learner, see [issue #322](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/322) | Not discussed in this meeting |

## Disagreements

None.
