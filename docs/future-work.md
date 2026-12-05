# Future work

This page lists what the product does not do yet, so a person who takes it over knows what was decided and not built, and what the Customer asked the team to record.
Each item names the decision or the record that it comes from.
The open issues are on the [Issues page of the repository](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues).

## Decided and not built

- **A learner can keep their own model key in the browser.**
  A learner who does not use the key of the service may keep their own key in the browser, and the browser then asks the language model ([`DEC-040`](decisions.md#dec-040), [`ADR-004`](architecture/adr/ADR-004.md)).
  Today only the backend asks the language model, with the key in the `.env` file of the server ([`ADR-003`](architecture/adr/ADR-003.md)).
- **Audio of words and sentences.**
  The model that makes the audio runs in the backend ([`DEC-041`](decisions.md#dec-041)), and the order of the next stories puts the audio after the decks ([`DEC-047`](decisions.md#dec-047)).
  No released version includes it, as the [changelog](../CHANGELOG.md) shows.
- **Daily limits and asking for more cards.**
  The story `US-10` was not completed in `SPRINT-09` ([project plan](project-plan.md#sprint-09)), and [`DEC-047`](decisions.md#dec-047) puts it after the audio.
- **A mobile version that works offline.**
  Its first version is released as an installable file on GitHub ([`DEC-050`](decisions.md#dec-050)).
  The teacher side of the product and the teacher review (`US-05`) are not built, and this version takes their place.
- **Sign-in.**
  Whether the product asks for a login when it opens is an open question of the Week 9 review, and the follow-up recorded in the meeting report is to document it as future work ([meeting report](../reports/week-09/meeting-report.md#open-questions)).
  The answer decides whether accounts are needed for the offline mobile version, and how the product shows that the learner is not connected.
- **The number field of the Reorder box.**
  The Customer asked for a field where typing a number selects that many cards in total, with the cards due today first and then the later ones ([`DEC-091`](decisions.md#dec-091), [`DEC-097`](decisions.md#dec-097)).
  The team's choice is that the number only selects cards and moves no other card to a later day ([`DEC-099`](decisions.md#dec-099)).
  No released version has it, as the [changelog](../CHANGELOG.md) shows.
  The Reorder box does have a "Study ahead" number for the cards due later, and this field is not that one.

## Ideas to document and not to build now

The Customer said that it is important to document the ideas, and that there is no need to implement them right now, after he and the team talked about these two ([`DEC-098`](decisions.md#dec-098)).

- Show the English word in the list of cards.
- Highlight the word in the sentence and in its translation.

## Open questions that would change the product

These questions come from the [Week 9 meeting report](../reports/week-09/meeting-report.md#open-questions).

- **The time of day of a due card.**
  Does a card come back at the same hour of the day in the time zone where the learner is, or at the start of that day, and does the queue store and show the time ([issue #183](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/183))?
- **The flow of making a deck.**
  Should a learner make a deck first, or get the cards first and add them to decks afterwards, or should the cards be made as soon as a deck is ticked ([issue #321](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/321))?
- **Where the product leads a new learner.**
  Should a new learner be sent to the Study tab after the sentences are made, or should the tab bar stay in view ([issue #322](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues/322))?
