# Threshold of success

## TOS-01

The Customer accepts a working version that takes a learner from a pasted text to studying generated cards, by the end of Week 9.

- **Status:** Achieved
- **Measure:** the Customer's recorded acceptance of `US-01`, `US-02` and `US-03`, each as a `DEC-nnn`, by the end of Week 9.
- **Outcome:** the Customer accepted `US-02` and `US-03` on 2026-10-17 ([`DEC-011`](decisions.md#dec-011)) and `US-01` on 2026-10-24 ([`DEC-030`](decisions.md#dec-030)), so the three acceptances are recorded as decisions before the end of Week 9; on 2026-11-28 the Customer ran the three user acceptance tests on the production instance and said that each one passed ([`DEC-093`](decisions.md#dec-093), [`DEC-094`](decisions.md#dec-094), [`DEC-095`](decisions.md#dec-095)), and the interface has changed since the first acceptances.

## TOS-02

A person outside the team installs and runs the product by following only `docs/setup.md`, by the end of Week 9.

- **Status:** Missed
- **Measure:** one person outside the team, in Week 9, who gets the product running from a clean checkout by following only [`setup.md`](setup.md), with the day, what they did and where they got stuck written down in the repository.
- **Outcome:** no person outside the team followed only [`setup.md`](setup.md) by the end of Week 9; on 2026-12-05 a member of the team followed the deployment instructions step by step on a freshly created virtual machine, recorded in [the deployment guide](deployment.md#verification-on-a-freshly-created-vm), and the Customer agreed to record the goal as not met as written, with that check as its evidence ([`DEC-103`](decisions.md#dec-103)); he may choose a person to follow only the setup guide later and tell the team the result.

## TOS-03

A person outside the team uses the product from a pasted text to studying the cards, by the end of Week 9.

- **Status:** Achieved
- **Measure:** one person outside the team, in Week 9, who pastes a text, marks words, gets the cards and studies them, with the day, what they did and where they got stuck written down in the repository.
- **Outcome:** on 2026-11-20 four people outside the team ran the main task of `UT-01`, from a text to the first answered card, and all four reached the end, one without help, with where they got stuck written in [the results](usability-tests/ut-01/results.md), and the Customer agreed at the Sprint Review on 2026-11-21 that the goal is achieved, per [`DEC-081`](decisions.md#dec-081).

## TOS-04

The core features are demonstrated in the working application, with no mockups, at the final project defense.

- **Status:** Achieved
- **Measure:** the demonstration of the product at the final project defense, in Week 11, run on the working application and covering `US-01`, `US-02` and `US-03`.
- **Outcome:** on 2026-12-05 the Customer said that the demonstration in the final pitch settles the goal ([`DEC-104`](decisions.md#dec-104)).

## Failure And Success Statements

| Goal              | Success statement                                                                                           | Failure statement                                                                                                                                             |
| ----------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [TOS-01](#tos-01) | The Customer accepts a working version that takes a learner from a pasted text to studying generated cards. | The project failed if, by the last week, the Customer has not accepted a working version that takes a learner from a pasted text to studying generated cards. |
| [TOS-01](#tos-01) | The Customer accepts the product as the final result of the semester.                                       | The Customer did not accept the product as the final result of the semester.                                                                                  |
| [TOS-01](#tos-01) | Users can review and edit generated sentence cards before studying them.                                    | I would consider the project unsuccessful if, by the final week, users cannot review and edit generated sentence cards before studying them.                  |
| [TOS-02](#tos-02) | A person outside the team installs and runs the product by following only `docs/setup.md`.                  | A person outside the team could not install and run the product by following only `docs/setup.md`.                                                            |
| [TOS-03](#tos-03) | A person outside the team uses the product from a pasted text to studying the cards.                        | No person outside the team managed to use the product from a pasted text to studying the cards.                                                               |
| [TOS-04](#tos-04) | The core features are demonstrated in a working application, without mockups.                               | I would also consider it unsuccessful if the core features cannot be demonstrated in a working application without relying on mockups.                        |
