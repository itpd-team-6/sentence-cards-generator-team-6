# Project reflection

## Lessons learned

## Lesson 1

**What happened:** The Customer's answers became decisions in [the decisions file](../../docs/decisions.md), each with his own words and the time of the answer.
In Week 9 the transcript of the meeting had no speaker labels and had errors, and an early draft attributed a remark to the wrong speaker, so each quotation was checked against the recording ([Week 9 AI usage](../week-09/ai-usage.md#what-worked-and-what-did-not)).
The written handoff of Week 10 was recorded the same way, with the time of each message ([meeting report](meeting-report.md#the-exchange)).

**Lesson:** A decision that carries the exact words and the time can be checked later and cannot be reinterpreted, and that protects the team and the Customer alike.

**Next time:** Write the time of each answer down during the meeting, and check every quotation against the recording or the chat before it enters a decision.

## Lesson 2

**What happened:** `TOS-03` asked for people outside the team, and it was achieved because the team planned the recruitment of the participants of `UT-01` in the sprint before the sessions ([UT-01 plan](../../docs/usability-tests/ut-01/README.md)).
`TOS-02` also asked for a person outside the team, to follow only the setup guide, and no such person was arranged, so the goal was recorded as `Missed` ([`TOS-02`](../../docs/threshold-of-success.md#tos-02)).

**Lesson:** A goal that depends on a person outside the team is only as certain as the plan to find that person.

**Next time:** When a threshold goal needs an outside person, put their recruitment in the sprint backlog on the day the goal is written, with the same due date as the goal.

## Lesson 3

**What happened:** The live handoff meeting was cancelled the night before it, and the handoff was held in writing in the group chat.
The handoff package already listed each item, its status and where it lives, and the questions to the Customer were closed, so he decided each point in the chat on the same day ([handoff package](../../handoff.md), [meeting report](meeting-report.md)).

**Lesson:** A handoff package that stands on its own, with closed questions, lets the handoff move to another channel without losing the decisions.

**Next time:** Schedule the handoff at least one day before the deadline, and prepare its written version in parallel as the fallback.

## Lesson 4

**What happened:** The Customer asked in Week 9 for deployment instructions verified on a freshly created VM.
Following them step by step in Week 10 led to a new section on preparing a VM and to notes for Ubuntu in the [deployment guide](../../docs/deployment.md#verification-on-a-freshly-created-vm) and in the setup guide.

**Lesson:** Instructions written by the people who know the system skip steps that only a clean machine shows.

**Next time:** Run the instructions on a clean machine when they are first written, and again after each release, and not in the last week.
