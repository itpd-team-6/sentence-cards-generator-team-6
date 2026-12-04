# Week 10 Sprint Review and handoff script

## Context

The product helps a learner who reads a text in a language they study to remember its words: the learner marks words, and the product makes cards for them.
The team believes that the product released as `v0.5.1` and deployed on the university VM is ready to be handed over, with its limitations written in [`handoff.md`](../../handoff.md).
The meeting has to settle whether the Customer accepts the handoff of the product released as `v0.5.1`, after he runs the three user acceptance tests on that build and goes through the handoff package.

## Agenda

1. **Permission questions (2 minutes).**
   - **Show:** nothing.
   - The moderator asks whether the team may record, whether it may publish a sanitized transcript in the repository, and whether it may share the transcript privately with the instructors if publication is refused.
2. **Action points and open questions of Week 9 (8 minutes).**
   - **Show:** the [action points](../week-09/meeting-report.md#action-points) and the [open questions](../week-09/meeting-report.md#open-questions) of the Week 9 meeting report.
   - The moderator tells the Customer the choice for the number field of the Reorder box and the reason: it follows his words that entering a number should select this number of cards in total, and it changes no other card.
   - **Questions:** 1, 2 and 3.
3. **The handoff package (12 minutes).**
   - **Show:** [`handoff.md`](../../handoff.md), read row by row, with [`docs/future-work.md`](../../docs/future-work.md).
   - **Questions:** 4, 5, 6 and 7.
4. **The first acceptance test, `UAT-01` (6 minutes).**
   - **Show:** the production build, run by the Customer; the steps are read one at a time from [`UAT-01`](../../docs/user-acceptance-tests.md#uat-01).
   - **Questions:** 8.
5. **The second acceptance test, `UAT-02` (6 minutes).**
   - **Show:** the production build, run by the Customer; the steps are read one at a time from [`UAT-02`](../../docs/user-acceptance-tests.md#uat-02).
   - **Questions:** 9.
6. **The third acceptance test, `UAT-03` (6 minutes).**
   - **Show:** the production build, run by the Customer; the steps are read one at a time from [`UAT-03`](../../docs/user-acceptance-tests.md#uat-03).
   - **Questions:** 10 and 11.
7. **The threshold goals that are still open (6 minutes).**
   - **Show:** [`TOS-02`](../../docs/threshold-of-success.md#tos-02) and [`TOS-04`](../../docs/threshold-of-success.md#tos-04).
   - **Questions:** 12 and 13.
8. **The handoff decision (8 minutes).**
   - **Show:** nothing.
   - **Questions:** 14 and 15.
9. **Read-back (6 minutes).**
   - **Show:** nothing.
   - The moderator reads back the decisions and the action points.

## Questions

1. _(closed)_ For the number field of the Reorder box, do you accept this rule: the number selects that many cards in total, and the other cards stay where they are?
2. _(open)_ You asked for a test of the meaning records in six steps, and its results are in the pull request we sent you. Does the test answer what you asked, and what is missing?
3. _(closed)_ The login at start, the time of day of a due card, the flow of making a deck and where a new learner goes are recorded as future work. Should any of them be answered before you take the product over?
4. _(open)_ What is missing in the handoff package for you to take the product over?
5. _(closed)_ The deployment instructions were not run on a freshly created VM. Do you accept this as a documented limitation, or do you need it checked before you take the product over?
6. _(open)_ What should happen to the data on the VM when the VM is shut down?
7. _(closed)_ Do you need the university VM to keep running after this meeting, for any reason?
8. _(closed)_ Do you accept `UAT-01` as passed, as failed, or can you not tell?
9. _(closed)_ Do you accept `UAT-02` as passed, as failed, or can you not tell?
10. _(closed)_ Do you accept `UAT-03` as passed, as failed, or can you not tell?
11. _(open)_ For a test that did not pass, how serious is the problem for you, and should it block the handoff?
12. _(closed)_ For `TOS-02`, would you, or a person you choose, follow only `docs/setup.md` from a clean checkout and tell us where it fails?
13. _(closed)_ For `TOS-04`, does the demonstration in our final pitch settle the goal, or do you want something else?
14. _(closed)_ Do you accept the product released as `v0.5.1` as handed over?
15. _(open)_ If you do not accept it, what must change first, and what can wait?

## Roles

- **Moderator and screen sharing:** nataliamotand.
- **Note taker:** AbdelrahmanAbdel-Aal, with the Customer's answers word for word and the time, and with the goals that are still open, each with its measure as written in the [threshold of success](../../docs/threshold-of-success.md):
  - [`TOS-02`](../../docs/threshold-of-success.md#tos-02): one person outside the team who gets the product running from a clean checkout by following only `setup.md`, in Week 9.
  - [`TOS-04`](../../docs/threshold-of-success.md#tos-04): the demonstration of the product at the final project defense, in Week 11, run on the working application and covering `US-01`, `US-02` and `US-03`.
- **Observer:** emapfff.

## Key improvements

- **Before:** "Do you want the data exported?" It is closed, and it offers the answer before the Customer says what he needs.
- **After:** "What should happen to the data on the VM when the VM is shut down?" (question 6).
- **Principle:** let the customer name the outcome before offering the options, so that what the team does with the data is the customer's decision.
- **Before:** "Do you accept the handoff?" A "yes" or a "no" does not say what would change the answer.
- **After:** "Do you accept the product released as `v0.5.1` as handed over?" and, if not, "what must change first, and what can wait?" (questions 14 and 15).
- **Principle:** ask for a verdict that can be recorded as a decision, and ask what would change it, because the first is the decision and the second sets what the team fixes first.
