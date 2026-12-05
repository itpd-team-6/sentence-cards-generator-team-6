# Week 10 Sprint Review and handoff script

## Context

The product helps a learner who reads a text in a language they study to remember its words: the learner marks words, and the product makes cards for them.
The team believes that the product released as `v0.5.1` and deployed on the university VM is ready to be handed over, with its limitations written in [`handoff.md`](../../handoff.md).
The live meeting planned for 2026-12-05 was cancelled with the Customer's agreement in the group chat, and the team holds the meeting in writing in that chat instead.
The exchange has to settle whether the Customer accepts the handoff of the product released as `v0.5.1`.

## Agenda

1. **Permissions.**
   - **Send:** the three permission questions in one message: whether the team may use this chat as the record of the meeting, whether it may publish a sanitized copy of it in the repository, and whether it may share it privately with the instructors if publication is refused.
2. **The handoff package.**
   - **Send:** [`handoff.md`](../../handoff.md), [`docs/future-work.md`](../../docs/future-work.md) and the root [`README.md`](../../README.md).
3. **The three acceptance tests.**
   - **Send:** [`UAT-01`](../../docs/user-acceptance-tests.md#uat-01), [`UAT-02`](../../docs/user-acceptance-tests.md#uat-02) and [`UAT-03`](../../docs/user-acceptance-tests.md#uat-03), and the address of the production build in a private message, never in the repository.
4. **The threshold goals that are still open.**
   - **Send:** [`TOS-02`](../../docs/threshold-of-success.md#tos-02), with the record of the check on a freshly created VM in [`docs/deployment.md`](../../docs/deployment.md#verification-on-a-freshly-created-vm).
     The message says that a person outside the team did not follow the instructions, that a member of the team did, step by step, and what that check does not cover.
     It suggests that the goal be recorded as not met as written, with that check as its evidence, and that a person the Customer chooses may follow only `docs/setup.md` later and report.
     It asks whether he agrees or has another suggestion.
   - **Send:** [`TOS-04`](../../docs/threshold-of-success.md#tos-04).
   - **Questions:** 2.
5. **The handoff decision.**
   - **Send:** the question about the handoff.
   - **Questions:** 1.
6. **Read-back.**
   - **Send:** the decisions and the action points in the order they were made, with a request to correct anything that is wrong.

## Questions

1. _(closed)_ Do you accept the product released as `v0.5.1` as handed over?
2. _(closed)_ For `TOS-04`, does the demonstration in our final pitch settle the goal, or do you want something else?

## Key improvements

- **Before:** "Is `setup.md` good enough?" It is closed, and it asks for an opinion instead of a test.
- **After:** a statement of what was checked and by whom, what it does not cover, and a concrete suggestion for the Customer to agree with or replace (the `TOS-02` message in part 4).
- **Principle:** show the evidence and say what it does not cover, then give a proposal to react to, so that the Customer decides on the measure and not on an impression.
- **Before:** "Do you accept the handoff?" It leaves open which version and which package is accepted.
- **After:** "Do you accept the product released as `v0.5.1` as handed over?" (question 1), asked after he has seen the package, the tests and the goals.
- **Principle:** ask for a verdict that can be recorded as a decision on a named release.
