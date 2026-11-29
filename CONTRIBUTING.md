# Adding the next Linux problem

This repository grows through real incidents and separately documented practice. A case can be useful before every issue is resolved, provided its status and remaining questions are clear.

## Add a case study

1. Copy [the incident template](templates/incident-template.md) into `case-studies/<short-topic>/README.md`.
2. Record the symptom and environment before changing the system. Save the relevant command output locally.
3. Write each important hypothesis, the test used to investigate it, the observed result, and the decision that followed.
4. Record actual configuration changes and their backups. Include failed attempts when they explain the next decision.
5. Validate the user's original problem. A running process, a visible login, and a working session are separate results.
6. Review evidence before adding it to Git: exclude secrets, private identifiers, identifying prompts, and room photographs. Redact original evidence without inventing output, or use a clearly labeled transcription.
7. Add the new case to the main README, with its current status and the date of the last recorded check.

Use filenames without spaces so links remain easy to maintain. Keep published evidence beside the case that uses it. Raw photographs, machine logs, and private working files belong outside the repository unless they have been intentionally reviewed for publication.

## Complete a practice lab

Use a workbook from `labs/` and save your actual findings with [the lab-report template](templates/lab-report-template.md). Keep an exercise labeled as practice until it has been performed and documented. A VM result does not establish the behavior of a physical GPU or a laptop's display routing.

## Update an existing case

Add a dated follow-up rather than silently replacing the original observations. State what changed and which validation items were completed. If a previous conclusion was wrong, correct it plainly and explain what new evidence changed the assessment.

## Useful standards

- Prefer a small, relevant excerpt over a long unexplained log dump.
- Explain what each command answers before presenting it.
- Separate read-only diagnostics from commands that change state.
- Use a disposable VM for deliberate failures and include cleanup steps.
- Cite the distribution or vendor documentation behind a technical recommendation.
- Record what remains unknown. A clear limit is more useful than a confident guess.

[Return to the repository](README.md)
