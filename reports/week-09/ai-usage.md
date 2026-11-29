# Week 9 AI usage

## Tools

- Claude, a general-purpose AI assistant.
- Whisper (`faster-whisper`), run locally, to turn the recording of the Sprint Review into a text transcript.

This report covers the tools that one member used. The other two members have not reported theirs yet.

## What we used them for

- Cleaning the transcript of the Sprint Review and finding in it the Customer's decisions, answers and promises.
- Drafting the records of the week from the team's own sources: the meeting report, the decisions, the user acceptance test record, the threshold review, the changelog, the release text, the retrospective and this report.
- Writing the commands for the repository, the pull requests and the release.

## What we did with the output

- The member read every file line by line before it was committed.
- The quotations of the Customer and their times were checked against the recording.
- The facts about the build, the release and the issues were checked against the repository and the production instance.
- Every file goes to `main` through a pull request, and the other two members are requested as reviewers.
- The decisions, the verdicts and the commitments in the records are the team's and the Customer's, not the tool's.

## What worked and what did not

- It worked for turning a long transcript into a structured record and for keeping the links between the files consistent.
- It did not work without checking: the transcript has no speaker labels and has transcription errors, and an early draft attributed a remark to the wrong speaker, so each quotation was checked against the recording.
