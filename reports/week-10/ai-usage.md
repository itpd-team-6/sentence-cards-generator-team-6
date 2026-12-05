# Week 10 AI usage

## Tools

- Claude, a general-purpose AI assistant.

## What it was used for

- Drafting the records of the week from the team's own sources: the meeting script, the handoff package, the future work page, the record of the check on a freshly created VM, the decisions, the meeting report, the threshold results, the release block, this week's reports and the retrospective.
- Reading the course requirements and checking the drafts against them.
- Writing the commands for the repository, the issues and the pull requests.
- Preparing the final pitch: the deck, the speech and a list of questions to expect.
- Cropping and compressing the screenshots of the README.

## What was done with the output

- Every file was read line by line before it was committed.
- The decisions, the verdicts and the commitments in the records are the team's and the Customer's, not the tool's.
- The words of the Customer and their times were copied from the group chat and checked against screenshots of it.
- The facts about the build, the release, the issues and the checks were checked against the repository and its history, with commands run in a terminal.
- Every file goes to `main` through a pull request, and the other two members are requested as reviewers.

## What worked

- It worked for turning the sources of the week into structured records and for keeping the links between the files consistent.
- Checking a draft against the text of the requirements found missing items before the pull request.

## What did not work

- A sentence of the setup guide said that the install, the build and the run were tested on the new VM, which was more than had been done.
  Checking it against what had been run showed that the install and the build were tested and the checks and tests of the guide were not, and the sentence was corrected.
- A first wording of a limitation said that the Reorder box had no field for the cards due later.
  The changelog showed the "Study ahead" control, and the limitation now says that only the field that limits the cards due today is missing.
